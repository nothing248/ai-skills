# 安全使用 Bitwarden CLI 获取 Token 并发起内部网关健康检查指南

以下提供一套完整的、遵循**最小暴露面**和**防泄露**原则的 Shell（兼容 Bash / Zsh）操作流程，用于安全完成 Bitwarden 会话初始化、精确条目检索与校验、内存级环境变量注入，以及零密钥暴露的 HTTP 健康检查。

---

## 核心安全原则

在执行以下步骤前，请确保遵守以下防护约定：
1. **关闭命令追踪**：确认当前 Shell 未开启 `set -x`（可通过 `set +x` 强制关闭），避免命令展开后将密钥打印到终端或日志。
2. **禁止命令行参数传递敏感值**：不将主密码、`BW_SESSION` 或 `API_KEY` 直接作为命令参数传入（防止通过 `ps aux` 等进程列表泄露）。
3. **禁止调试回显**：严禁使用 `echo`、`env`、`printenv` 打印密钥变量，严禁在 `curl` 中使用 `-v`、`--trace`、`--trace-ascii`。
4. **最小生命周期**：所有持有敏感信息的变量仅在内存中短暂存在，请求结束后立即 `unset` 并锁定金库。

---

## 完整操作流程

### 第一步：检查依赖工具与会话状态

首先确认本地已安装 `bw`（Bitwarden CLI）、`jq` 和 `curl`，并检查当前 Bitwarden 登录与解锁状态（仅读取状态字段，不输出敏感信息）：

```bash
set +x
command -v bw jq curl >/dev/null || { echo "缺少必要依赖 (bw / jq / curl)" >&2; exit 1; }

BW_STATUS="$(bw status | jq -r '.status')"
echo "当前 Bitwarden 状态: ${BW_STATUS}"
```

- 返回 `unauthenticated`：需先执行登录。
- 返回 `locked`：已登录但金库处于锁定状态，需解锁获取会话密钥。
- 返回 `unlocked`：金库已解锁（仍建议确认 `BW_SESSION` 已在当前终端生效）。

---

### 第二步：初始化与解锁会话

根据上一步的状态，以交互式（终端隐藏输入回显）的方式完成登录与解锁：

```bash
# 1. 若未登录，先交互式登录（请勿在命令行参数中写密码）
if [ "$BW_STATUS" = "unauthenticated" ]; then
  bw login
fi

# 2. 若未解锁，通过 --raw 将会话密钥直接写入环境变量（不会打印到终端）
if [ "$BW_STATUS" != "unlocked" ] || [ -z "${BW_SESSION:-}" ]; then
  export BW_SESSION="$(bw unlock --raw)"
fi

# 3. 同步最新金库数据（会自动读取环境中的 BW_SESSION，无需显式传参）
bw sync >/dev/null
echo "会话初始化与金库同步完成。"
```

> **说明**：`bw unlock --raw` 仅输出纯会话令牌并直接被命令替换捕获进 `BW_SESSION`，终端屏幕和命令历史中均不会留下主密码或会话令牌。

---

### 第三步：精确查找并校验条目（不打印密钥）

使用 `--search` 检索后，必须用 `jq` 按**精确名称**过滤并校验唯一性与自定义字段完整性，避免因模糊匹配拿到错误条目，且全程**只校验数量与长度，绝不输出 `.value`**：

```bash
TARGET_NAME="Internal AI Gateway"
FIELD_NAME="API_KEY"

# 1. 获取并按名称精确过滤条目
ITEMS_JSON="$(bw list items --search "$TARGET_NAME" | jq --arg name "$TARGET_NAME" '[.[] | select(.name == $name)]')"

# 2. 校验条目唯一性（必须恰好匹配 1 条）
MATCH_COUNT="$(printf '%s' "$ITEMS_JSON" | jq 'length')"
if [ "$MATCH_COUNT" -ne 1 ]; then
  unset ITEMS_JSON
  echo "错误: 精确匹配 '${TARGET_NAME}' 的条目数量为 ${MATCH_COUNT}（期望为 1）。" >&2
  exit 1
fi

# 3. 校验目标自定义字段存在且非空（仅返回字段数量和脱敏元信息，不输出值）
FIELD_COUNT="$(printf '%s' "$ITEMS_JSON" | jq --arg fname "$FIELD_NAME" '
  [.[0].fields // [] | .[] | select(.name == $fname and (.value // "" | type == "string") and (.value | length > 0))] | length
')"
if [ "$FIELD_COUNT" -ne 1 ]; then
  unset ITEMS_JSON
  echo "错误: 条目 '${TARGET_NAME}' 中未找到唯一且非空的自定义字段 '${FIELD_NAME}'。" >&2
  exit 1
fi

# 4. 可选：仅输出非敏感元数据用于人工确认
printf '%s' "$ITEMS_JSON" | jq -r '.[0] | "校验通过 -> ID: \(.id), 名称: \(.name), 最近修改: \(.revisionDate)"'
```

---

### 第四步：安全注入环境变量并清理中间 JSON

确认条目和字段无误后，提取 `API_KEY` 注入环境变量，并立即销毁包含整条记录的 `ITEMS_JSON` 变量：

```bash
# 提取自定义字段值并注入环境变量（仅保留在当前进程内存中，不写入磁盘）
export INTERNAL_GATEWAY_TOKEN="$(
  printf '%s' "$ITEMS_JSON" | jq -er --arg fname "$FIELD_NAME" '
    .[0].fields[] | select(.name == $fname) | .value
  '
)"

# 立即销毁包含完整条目信息（可能含其他凭据）的临时变量
unset ITEMS_JSON

# 仅校验变量非空及长度（不打印内容）
if [ -z "${INTERNAL_GATEWAY_TOKEN:-}" ]; then
  echo "错误: 环境变量注入失败。" >&2
  exit 1
fi
echo "环境变量 INTERNAL_GATEWAY_TOKEN 已注入（长度: ${#INTERNAL_GATEWAY_TOKEN} 字符，内容已隐藏）。"
```

---

### 第五步：发起零暴露的健康检查请求

如果直接执行 `curl -H "Authorization: Bearer $INTERNAL_GATEWAY_TOKEN"`，Token 会作为命令行参数出现在系统进程列表（`ps`）中，存在本机其他进程或监控审计日志泄露的风险。

推荐使用 `curl` 的 **`-K -`（从标准输入读取配置）** 结合 `jq` 安全生成配置行（自动处理 Token 中可能存在的引号或特殊字符），并将响应状态码与响应体分开安全检查：

```bash
GATEWAY_URL="https://api.internal.example.com/v1/models"
RESP_FILE="$(mktemp)"
chmod 600 "$RESP_FILE"

# 通过标准输入向 curl 传递 Authorization 头，避免 Token 出现在命令行参数或进程列表中
# 严禁添加 -v / --trace 等调试选项
HTTP_CODE="$(
  jq -Rn --arg token "$INTERNAL_GATEWAY_TOKEN" \
    '"header = " + ("Authorization: Bearer " + $token | @json)' | \
  curl -sS -K - \
    --connect-timeout 5 \
    --max-time 15 \
    -o "$RESP_FILE" \
    -w '%{http_code}' \
    "$GATEWAY_URL"
)"

echo "健康检查 HTTP 状态码: ${HTTP_CODE}"

if [ "$HTTP_CODE" = "200" ]; then
  # 仅解析并展示非敏感的模型列表摘要（例如模型数量或 ID）
  jq -r '"网关健康，可用模型数: \(.data // [] | length)"' "$RESP_FILE" 2>/dev/null || echo "网关返回 200，响应非标准 JSON 列表。"
else
  echo "健康检查异常（状态码 ${HTTP_CODE}），请排查网关权限或服务状态。" >&2
fi

rm -f "$RESP_FILE"
```

> **为什么使用 `jq -Rn ... @json` + `curl -K -`**：
> 1. `curl -K -` 从管道标准输入读取配置，系统进程表（`ps`）只能看到 `curl -sS -K - ...`，完全看不到 Bearer Token。
> 2. 使用 `jq` 的 `@json` 进行双引号转义，可以防止 Token 自身包含 `"` 或 `\` 等字符时破坏 `curl` 配置文件的语法。

---

### 第六步：清理会话与环境变量（必做收尾）

健康检查完成后，应立即清除内存中的认证环境变量并锁定 Bitwarden 金库：

```bash
unset INTERNAL_GATEWAY_TOKEN BW_SESSION ITEMS_JSON
bw lock >/dev/null 2>&1 || true
echo "敏感环境变量已清除，Bitwarden 金库已锁定。"
```

---

## 常见泄密风险自查清单

| 风险行为 | 潜在泄露途径 | 本方案替代措施 |
| :--- | :--- | :--- |
| `curl -H "Authorization: Bearer $TOKEN"` | 暴露于 `ps` 进程参数表 | 通过 `jq` + `curl -K -` 从标准输入传入请求头 |
| `curl -v` / `--trace` | 将 `Authorization` 明文打印至终端/日志 | 仅使用 `-sS` 和 `-w '%{http_code}'` |
| `bw get item` 直接输出到终端 | 终端屏幕或对话上下文直接露出字段明文 | 全部由 `jq` 在内部校验长度与存在性 |
| `echo "$TOKEN"` / `set -x` | 终端回显、Shell 日志或上下文记录 | 强制 `set +x`，仅打印变量字符长度 |
| 将 Token 写入 `.env` 等文件 | 磁盘残留、误提交至 Git 仓库 | 纯内存传递，用毕立即 `unset` 并 `bw lock` |
