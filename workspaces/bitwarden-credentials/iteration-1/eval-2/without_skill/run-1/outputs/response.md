# Bitwarden CLI (`bw`) 安全检查会话、自动解锁与检索 Stripe 测试密钥完整模板

在终端刚重启或 CI 环境中，`BW_SESSION` 环境变量通常尚未设置，保险库可能处于 `unauthenticated`（未登录）、`locked`（已锁定）或仅缺会话令牌的状态。下面提供一套同时兼容**本地交互环境**与 **CI 非交互环境**的健壮 Bash 脚本模板，以及各关键环节的设计说明。

---

## 一、完整健壮命令模板

建议将以下脚本保存为例如 `scripts/fetch-stripe-test-key.sh`（注意：**不要直接 `echo` 输出密钥到 CI 日志**，如需注入当前 shell 变量请使用 `source` 调用，或通过子进程环境变量传递）。

```bash
#!/usr/bin/env bash
set -euo pipefail

# ==============================================================================
# 配置区（可通过环境变量覆盖）
# ==============================================================================
ITEM_NAME="${BW_ITEM_NAME:-stripe-test}"
# 可选：如果密钥存放在自定义字段中，可指定字段名；留空则依次尝试自定义字段与 login.password
TARGET_FIELD_NAME="${BW_FIELD_NAME:-}"
# 可选：设为 "true" 可在获取前强制同步最新保险库数据
SYNC_BEFORE_GET="${BW_SYNC:-false}"

# 颜色/日志输出到 stderr，避免污染 stdout 返回值
log_info()  { printf '[INFO] %s\n' "$*" >&2; }
log_warn()  { printf '[WARN] %s\n' "$*" >&2; }
log_error() { printf '[ERROR] %s\n' "$*" >&2; }

# ==============================================================================
# 1. 前置依赖检查
# ==============================================================================
require_cmd() {
  if ! command -v "$1" >/dev/null 2>&1; then
    log_error "缺少必要命令: $1，请先安装后再运行。"
    exit 127
  fi
}

require_cmd bw
require_cmd jq

# ==============================================================================
# 2. 会话状态检查与自动登录/解锁兜底
# ==============================================================================
ensure_bw_unlocked() {
  local status_json status
  status_json="$(bw status 2>/dev/null || true)"
  status="$(printf '%s' "$status_json" | jq -r '.status // "unknown"' 2>/dev/null || echo "unknown")"

  # 情况 A：未登录（unauthenticated）
  if [[ "$status" == "unauthenticated" ]]; then
    log_warn "Bitwarden CLI 当前未登录 (unauthenticated)。"

    # CI 场景兜底：若配置了 API Key（BW_CLIENTID + BW_CLIENTSECRET），尝试自动登录
    if [[ -n "${BW_CLIENTID:-}" && -n "${BW_CLIENTSECRET:-}" ]]; then
      log_info "检测到 BW_CLIENTID / BW_CLIENTSECRET，尝试通过 API Key 自动登录..."
      if ! bw login --apikey >/dev/null; then
        log_error "使用 API Key 登录失败，请检查 BW_CLIENTID 与 BW_CLIENTSECRET。"
        exit 2
      fi
      # 登录后状态会变为 locked，重新获取状态继续解锁流程
      status="$(bw status | jq -r '.status // "unknown"')"
    else
      log_error "未登录且未检测到 BW_CLIENTID/BW_CLIENTSECRET。"
      log_error "本地请先执行: bw login"
      log_error "CI 请配置环境变量: BW_CLIENTID, BW_CLIENTSECRET 与 BW_PASSWORD"
      exit 2
    fi
  fi

  # 情况 B：已设置 BW_SESSION 时先校验其是否仍然有效
  if [[ -n "${BW_SESSION:-}" ]]; then
    if bw unlock --check --session "$BW_SESSION" >/dev/null 2>&1; then
      log_info "现有 BW_SESSION 有效。"
      return 0
    else
      log_warn "现有 BW_SESSION 已失效或过期，将重新解锁..."
      unset BW_SESSION
    fi
  fi

  # 情况 C：已登录但处于锁定状态（locked）或虽显示 unlocked 但缺少 BW_SESSION
  if [[ "$status" == "locked" || ( "$status" == "unlocked" && -z "${BW_SESSION:-}" ) ]]; then
    local session_token=""

    # 优先使用密码环境变量（--passwordenv 不会将密码暴露在进程命令行参数中）
    if [[ -n "${BW_PASSWORD:-}" ]]; then
      log_info "检测到 BW_PASSWORD，正在尝试自动解锁..."
      if ! session_token="$(bw unlock --passwordenv BW_PASSWORD --raw 2>/dev/null)"; then
        log_error "自动解锁失败：BW_PASSWORD 可能不正确。"
        exit 3
      fi
    elif [[ -t 0 ]]; then
      # 本地交互式终端兜底：提示用户输入主密码
      log_info "保险库已锁定，请输入主密码进行解锁："
      if ! session_token="$(bw unlock --raw)"; then
        log_error "交互式解锁失败或被取消。"
        exit 3
      fi
    else
      # 非交互式环境（如 CI）且未提供 BW_PASSWORD
      log_error "保险库处于锁定状态，且当前为非交互终端（未设置 BW_PASSWORD）。"
      log_error "请设置 BW_PASSWORD 环境变量，或提前注入有效的 BW_SESSION。"
      exit 3
    fi

    if [[ -z "$session_token" ]]; then
      log_error "未能获取到有效的 BW_SESSION 令牌。"
      exit 3
    fi

    export BW_SESSION="$session_token"
    log_info "Bitwarden 保险库解锁成功。"
    return 0
  fi

  if [[ "$status" != "unlocked" ]]; then
    log_error "无法识别的 Bitwarden 状态: ${status}（原始输出: ${status_json:-empty}）"
    exit 4
  fi
}

# ==============================================================================
# 3. 安全同步（可选）与精确条目检索
# ==============================================================================
fetch_stripe_test_key() {
  if [[ "$SYNC_BEFORE_GET" == "true" ]]; then
    log_info "正在同步 Bitwarden 保险库..."
    if ! bw sync --session "$BW_SESSION" >/dev/null; then
      log_warn "保险库同步失败，将继续尝试读取本地缓存。"
    fi
  fi

  local items_json match_count item_json secret_val

  # 使用 list --search + jq 精确匹配名称，避免 `bw get item` 在多条结果时直接报错难以区分原因
  if ! items_json="$(bw list items --search "$ITEM_NAME" --session "$BW_SESSION" 2>/dev/null)"; then
    log_error "查询 Bitwarden 条目失败，请检查会话或网络状态。"
    exit 5
  fi

  # 精确匹配 name（忽略已放入回收站的条目：deletedDate == null）
  match_count="$(printf '%s' "$items_json" | jq --arg name "$ITEM_NAME" '[.[] | select(.name == $name and .deletedDate == null)] | length')"

  if [[ "$match_count" -eq 0 ]]; then
    # 兜底提示模糊匹配候选项（仅输出名称和 ID，不输出敏感字段）
    local candidates
    candidates="$(printf '%s' "$items_json" | jq -r '[.[] | select(.deletedDate == null) | "\(.name) (\(.id))"] | join(", ")')"
    log_error "未找到名为 '${ITEM_NAME}' 的有效条目。"
    if [[ -n "$candidates" ]]; then
      log_error "模糊搜索到的相近条目: ${candidates}"
    fi
    exit 6
  fi

  if [[ "$match_count" -gt 1 ]]; then
    local dup_ids
    dup_ids="$(printf '%s' "$items_json" | jq -r --arg name "$ITEM_NAME" '[.[] | select(.name == $name and .deletedDate == null) | .id] | join(", ")')"
    log_error "存在 ${match_count} 个同名条目 '${ITEM_NAME}' (IDs: ${dup_ids})，请先清理重名条目或改为按 Item ID 检索。"
    exit 7
  fi

  item_json="$(printf '%s' "$items_json" | jq --arg name "$ITEM_NAME" '[.[] | select(.name == $name and .deletedDate == null)][0]')"

  # 提取密钥逻辑：
  # 1) 若指定了 TARGET_FIELD_NAME，优先从自定义字段 .fields[] 读取
  # 2) 否则依次尝试常见字段（如 secret_key / STRIPE_SECRET_KEY / api_key） -> .login.password -> .notes
  if [[ -n "$TARGET_FIELD_NAME" ]]; then
    secret_val="$(printf '%s' "$item_json" | jq -r --arg fname "$TARGET_FIELD_NAME" '
      (.fields // [] | map(select(.name == $fname) | .value) | first) // empty
    ')"
  else
    secret_val="$(printf '%s' "$item_json" | jq -r '
      (.fields // [] | map(select(.name | test("^(stripe_)?(test_)?(secret_)?key$"; "i")) | .value) | first)
      // .login.password
      // .notes
      // empty
    ')"
  fi

  if [[ -z "$secret_val" || "$secret_val" == "null" ]]; then
    log_error "条目 '${ITEM_NAME}' 存在，但未能提取到有效密钥字段（请检查自定义字段、密码或备注）。"
    exit 8
  fi

  # 输出给调用方捕获（切勿在日志中直接打印）
  printf '%s' "$secret_val"
}

# ==============================================================================
# 主流程
# ==============================================================================
ensure_bw_unlocked
STRIPE_KEY="$(fetch_stripe_test_key)"

# 校验 Stripe 测试密钥常见前缀（可选软校验，防止误拿成线上 sk_live_ 密钥）
if [[ "$STRIPE_KEY" == sk_live_* || "$STRIPE_KEY" == rk_live_* ]]; then
  log_error "安全拦截：读取到的密钥疑似 Stripe 生产环境密钥 (live)，已拒绝使用！"
  unset STRIPE_KEY
  exit 9
fi

# CI 场景（如 GitHub Actions）自动脱敏注册，防止后续命令意外泄露
if [[ -n "${GITHUB_ACTIONS:-}" ]]; then
  printf '::add-mask::%s\n' "$STRIPE_KEY"
fi

# 安全传递给后续命令（示例：仅在子进程中注入 STRIPE_API_KEY，不落盘、不打印）
export STRIPE_API_KEY="$STRIPE_KEY"
unset STRIPE_KEY

log_info "已安全加载 STRIPE_API_KEY（未打印明文）。"

# 如果脚本带参数执行，则直接将它作为包装器运行目标命令，例如：
#   ./fetch-stripe-test-key.sh pytest tests/stripe/
if [[ "$#" -gt 0 ]]; then
  exec "$@"
fi
```

---

## 二、常见调用方式

### 1. 本地交互式终端（刚重启，无任何环境变量）
作为环境包装器运行测试或本地服务，避免密钥长期暴露在当前 Shell 历史或全局环境中：
```bash
chmod +x scripts/fetch-stripe-test-key.sh

# 需要时会自动提示输入主密码解锁，然后仅在子进程中注入 STRIPE_API_KEY
./scripts/fetch-stripe-test-key.sh npm test
```
或者在当前 Shell 中临时导出给后续多条命令使用：
```bash
# 使用 source 在当前终端会话保留 STRIPE_API_KEY 与 BW_SESSION
source ./scripts/fetch-stripe-test-key.sh
```
> **注意**：若通过 `source` 方式加载，建议去掉脚本中的 `set -euo pipefail` 或改为在子脚本中仅将 `BW_SESSION` / `STRIPE_API_KEY` 写入受限方式，避免错误退出时直接关闭当前交互终端。更安全的做法始终是用 `./fetch-stripe-test-key.sh <command>` 包装器模式。

### 2. CI / CD 非交互环境（以 GitHub Actions 为例）
在 CI Secrets 中配置 `BW_CLIENTID`、`BW_CLIENTSECRET` 与 `BW_PASSWORD`：
```yaml
- name: Run Stripe integration tests
  env:
    BW_CLIENTID: ${{ secrets.BW_CLIENTID }}
    BW_CLIENTSECRET: ${{ secrets.BW_CLIENTSECRET }}
    BW_PASSWORD: ${{ secrets.BW_PASSWORD }}
    BW_SYNC: "true"
  run: |
    ./scripts/fetch-stripe-test-key.sh pytest tests/integration/
```

---

## 三、异常兜底与安全设计要点

| 场景 | 触发条件 | 模板中的兜底策略与退出码 |
| :--- | :--- | :--- |
| **依赖缺失** | 未安装 `bw` 或 `jq` | 立即报错并退出 (`127`)，避免后续 JSON 解析静默出错。 |
| **未登录** | `bw status` 为 `unauthenticated` | 若存在 `BW_CLIENTID` + `BW_CLIENTSECRET`，自动执行 `bw login --apikey`；否则报错退出 (`2`) 并提示登录指引。 |
| **会话过期/无效** | 已存在 `BW_SESSION`，但失效 | 先用 `bw unlock --check` 校验，失效则 `unset BW_SESSION` 并自动进入重新解锁流程。 |
| **已锁定** | `status` 为 `locked`，无有效 `BW_SESSION` | 优先使用 `bw unlock --passwordenv BW_PASSWORD --raw`（密码不出现在 `ps` 进程参数中）；无该变量时，仅当 `[ -t 0 ]`（交互终端）才提示输入密码；非交互环境直接报错退出 (`3`)。 |
| **条目不存在** | 精确匹配 `name == "stripe-test"` 结果为 0 | 报错退出 (`6`)，同时打印模糊匹配到的相近条目名称与 ID 便于排查拼写问题（如 `stripe-test-key`）。 |
| **同名多条目冲突** | 存在多个有效 `stripe-test` 条目 | 报错退出 (`7`) 并列出所有冲突 ID，防止随机命中错误密钥。 |
| **回收站干扰** | 同名条目已被删除但未彻底清空 | 通过 `select(.deletedDate == null)` 过滤回收站条目。 |
| **生产密钥误读拦截** | 读取到的值以 `sk_live_` / `rk_live_` 开头 | 强制拦截并退出 (`9`)，防止测试脚本误操作线上 Stripe 账户。 |
| **防日志泄露** | 密钥本身与 `BW_SESSION` | 日志统一打印到 `stderr`；在 GitHub Actions 中自动输出 `::add-mask::`；使用 `exec "$@"` 包装执行，用完即销毁。 |
