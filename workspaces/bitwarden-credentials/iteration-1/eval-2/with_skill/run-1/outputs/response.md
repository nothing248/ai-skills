以下是在终端刚重启、未设置任何会话环境变量的背景下，严格遵循 **Bitwarden (`bw`) 凭据安全检索规范** 设计的完整命令模板与异常处理方案（适用于本地开发与 CI 脚本）。

---

## 一、完整健壮 Bash 命令模板

该模板包含：**依赖检查 -> 自动解锁与状态检查 -> 仅元数据检索与同步兜底 -> 多条目消歧 -> 子 Shell 安全注入与自动清理**，全链路不向 `stdout`、`stderr` 或日志输出任何明文密钥。

```bash
#!/usr/bin/env bash
# 严禁使用 set -x，防止命令展开时将 BW_SESSION 或密钥打印到终端/CI 日志中
set -euo pipefail

ITEM_SEARCH_NAME="${1:-stripe-test}"
CUSTOM_FIELD_NAME="${2:-STRIPE_SECRET_KEY}" # 若密钥存放在自定义字段，可按需修改

# 退出时自动清理敏感环境变量（如在 CI 或子脚本中按需决定是否保留 BW_SESSION）
cleanup() {
  unset STRIPE_API_KEY
}
trap cleanup EXIT

# ---------------------------------------------------------
# 1. 前置依赖检查 (bw & jq)
# ---------------------------------------------------------
for cmd in bw jq; do
  if ! command -v "$cmd" >/dev/null 2>&1; then
    echo "错误: 缺少必要依赖 '$cmd'，请先安装后重试。" >&2
    exit 127
  fi
done

# ---------------------------------------------------------
# 2. 自动会话解锁与状态检查
# ---------------------------------------------------------
# 当 BW_SESSION 未设置且本地/受保护目录存在密码文件时，尝试静默自动解锁
if [ -z "${BW_SESSION:-}" ] && [ -f "$HOME/.config/bitwarden/password.txt" ]; then
  export BW_SESSION
  BW_SESSION="$(bw unlock --passwordfile "$HOME/.config/bitwarden/password.txt" --raw 2>/dev/null || true)"
fi

# 检查当前 vault 状态（不输出敏感信息）
VAULT_STATUS="$(bw status 2>/dev/null | jq -r '.status // "unknown"')"

case "$VAULT_STATUS" in
  unlocked)
    ;;
  locked)
    echo "错误: Bitwarden 宝库处于锁定状态 (locked)，且无法自动解锁。" >&2
    echo "请在当前终端手动执行以下任一方式后重试（切勿将主密码粘贴到对话或明文日志中）：" >&2
    echo "  方式 A (交互解锁): export BW_SESSION=\$(bw unlock --raw)" >&2
    echo "  方式 B (密码文件): 将密码安全存入 ~/.config/bitwarden/password.txt (权限 0600) 后重跑脚本" >&2
    exit 1
    ;;
  unauthenticated)
    echo "错误: Bitwarden 尚未登录 (unauthenticated)。" >&2
    echo "请先在终端完成登录后重试：" >&2
    echo "  本地交互登录: bw login" >&2
    echo "  CI 非交互登录: 先配置 BW_CLIENTID / BW_CLIENTSECRET 后执行 bw login --apikey" >&2
    exit 1
    ;;
  *)
    echo "错误: 无法识别 Bitwarden 状态 ($VAULT_STATUS)，请检查 bw CLI 配置或网络状态。" >&2
    exit 1
    ;;
esac

# ---------------------------------------------------------
# 3. 仅元数据安全搜索（严禁将完整条目 JSON 暴露到 stdout）
# ---------------------------------------------------------
search_metadata() {
  bw list items --search "$1" 2>/dev/null | jq -c \
    '[.[] | {id, name, username: .login.username, fields: [.fields[]?.name]}]'
}

ITEMS_META="$(search_metadata "$ITEM_SEARCH_NAME")"
MATCH_COUNT="$(printf '%s' "$ITEMS_META" | jq 'length')"

# 若未找到条目，先执行一次静默同步（仅在近期新增条目可能缺失时同步），再重新检索
if [ "$MATCH_COUNT" -eq 0 ]; then
  bw sync >/dev/null 2>&1 || true
  ITEMS_META="$(search_metadata "$ITEM_SEARCH_NAME")"
  MATCH_COUNT="$(printf '%s' "$ITEMS_META" | jq 'length')"
fi

# 异常兜底：条目不存在
if [ "$MATCH_COUNT" -eq 0 ]; then
  echo "错误: 在 Bitwarden 中未找到匹配 '$ITEM_SEARCH_NAME' 的条目。" >&2
  echo "请确认条目名称是否正确，或先在 Bitwarden 中创建该条目后再试。" >&2
  exit 2
fi

# ---------------------------------------------------------
# 4. 消歧与精确条目 ID 定位
# ---------------------------------------------------------
if [ "$MATCH_COUNT" -gt 1 ]; then
  # 优先尝试按 name 精确匹配，避免模糊搜索命中多个近似条目
  EXACT_META="$(printf '%s' "$ITEMS_META" | jq -c --arg exact "$ITEM_SEARCH_NAME" '[.[] | select(.name == $exact)]')"
  EXACT_COUNT="$(printf '%s' "$EXACT_META" | jq 'length')"

  if [ "$EXACT_COUNT" -eq 1 ]; then
    ITEMS_META="$EXACT_META"
  else
    echo "错误: 搜索 '$ITEM_SEARCH_NAME' 匹配到多条记录，无法自动确定唯一条目。" >&2
    echo "以下是仅包含非敏感元数据的候选列表，请改用精确的条目 id 或更具体的名称：" >&2
    printf '%s\n' "$ITEMS_META" | jq '.' >&2
    exit 3
  fi
fi

ITEM_ID="$(printf '%s' "$ITEMS_META" | jq -r '.[0].id')"
ITEM_NAME="$(printf '%s' "$ITEMS_META" | jq -r '.[0].name')"

# ---------------------------------------------------------
# 5. 安全提取密钥并注入受控作用域（不打印、不落盘）
# ---------------------------------------------------------
# 优先提取指定的自定义字段；若不存在则回退提取标准登录密码 (.login.password)
STRIPE_API_KEY="$(
  bw get item "$ITEM_ID" 2>/dev/null | jq -r --arg field "$CUSTOM_FIELD_NAME" '
    (.fields[]? | select(.name == $field) | .value) // .login.password // empty
  '
)"

if [ -z "$STRIPE_API_KEY" ]; then
  echo "错误: 已定位条目 '$ITEM_NAME' (id: $ITEM_ID)，但自定义字段 '$CUSTOM_FIELD_NAME' 与标准密码字段均为空。" >&2
  exit 4
fi

# ---------------------------------------------------------
# 6. 在子 Shell 中执行下游命令（使用完毕自动销毁变量）
# ---------------------------------------------------------
# 提示：下游如使用 curl 传递 Authorization 头，切勿开启 -v / --verbose，防止请求头泄露
(
  export STRIPE_API_KEY
  # 示例 1：调用自定义业务/CI 命令
  # ./scripts/run_stripe_tests.sh

  # 示例 2：调用 Stripe API 验证（静默请求且不回显请求头）
  # curl -fsS -H "Authorization: Bearer ${STRIPE_API_KEY}" https://api.stripe.com/v1/balance >/dev/null

  echo "已成功安全加载条目 '$ITEM_NAME' (id: $ITEM_ID) 的密钥并在子 Shell 中执行任务（密钥未输出）。"
)
```

---

## 二、如果只需在当前 Shell 中一次性使用（轻量版片段）

若你希望直接在交互式终端临时运行一条命令（无需单独保存脚本），可使用子 Shell 隔离作用域：

```bash
# 1. 自动解锁并检查状态
if [ -z "${BW_SESSION:-}" ] && [ -f "$HOME/.config/bitwarden/password.txt" ]; then
  export BW_SESSION="$(bw unlock --passwordfile "$HOME/.config/bitwarden/password.txt" --raw 2>/dev/null)"
fi
[ "$(bw status | jq -r '.status')" = "unlocked" ] || { echo "Vault 未解锁或未登录，请先执行 bw status 排查" >&2; exit 1; }

# 2. 仅查看非敏感元数据以确认目标 id（不会泄露密钥）
bw list items --search "stripe-test" | jq '[.[] | {id, name, username: .login.username, fields: [.fields[]?.name]}]'

# 3. 确认唯一 <ITEM_ID> 后，在子 Shell 中提取并注入环境变量执行任务（结束后不污染父 Shell）
(
  export STRIPE_API_KEY="$(bw get password "<ITEM_ID>")"
  # 若存储在自定义字段（例如 API_KEY），则改为：
  # export STRIPE_API_KEY="$(bw get item "<ITEM_ID>" | jq -r '.fields[]? | select(.name=="API_KEY").value')"
  your_command_here
)
```

---

## 三、异常场景与兜底逻辑说明

| 异常场景 | 触发条件 | 模板兜底行为与建议处理方式 |
| :--- | :--- | :--- |
| **缺少工具依赖** | `bw` 或 `jq` 未安装 | 立即返回退出码 `127` 并提示缺失的工具名称。 |
| **未登录 (`unauthenticated`)** | 终端重启且从未登录过 `bw` | 阻止继续检索，提示本地运行 `bw login` 或 CI 中通过 `BW_CLIENTID`/`BW_CLIENTSECRET` 执行 `bw login --apikey`。 |
| **已锁定 (`locked`)** | 无 `BW_SESSION` 且无 `$HOME/.config/bitwarden/password.txt`（或文件密码无效） | 不中断为脏状态，明确提示用户当前处于 `locked`，引导执行 `export BW_SESSION=$(bw unlock --raw)`；**绝不**要求将主密码输入聊天或明文日志。 |
| **条目不存在 (0 条匹配)** | 本地缓存未同步或条目名有误 | 先静默执行一次 `bw sync >/dev/null 2>&1` 再复查；若仍为 0 条，退出码 `2` 并提示核对名称或手动提供。 |
| **匹配多条记录 (>1 条)** | 模糊搜索命中多个相关条目 | 优先尝试 `name == "stripe-test"` 精确匹配；若仍不唯一，仅打印含 `id / name / username / fields 名称` 的脱敏元数据列表（退出码 `3`），避免错误读取或泄露密文。 |
| **目标字段为空** | 条目存在但密码及指定自定义字段均为 `null`/空 | 拒绝注入空凭据进入下游流程，返回退出码 `4` 并打印条目非敏感信息（`name` 与 `id`）。 |

---

## 四、关键安全与 CI 实践约束

1. **严禁明文泄露路径**：禁止使用 `set -x`、裸运行 `bw get item` / `bw get password`（不赋值直接输出到终端）、`echo "$STRIPE_API_KEY"`、`printenv` 或 `curl -v`（会打印 `Authorization` 头）。
2. **禁止不安全落盘**：不要将密钥写入临时明文文件；若某些 CLI 强制要求文件读取凭据，必须设置 `umask 077` / `chmod 0600` 并在 `trap` 中第一时间 `rm -f` 删除。
3. **CI 密码文件权限**：在 CI Runner 上若采用 `--passwordfile` 自动解锁，应由 CI Secret 挂载为仅当前用户可读的文件（权限 `0400` 或 `0600`），避免硬编码在代码库或镜像层中；且在任务结束后通过 `bw lock` 或清理 `BW_SESSION` 收尾。
