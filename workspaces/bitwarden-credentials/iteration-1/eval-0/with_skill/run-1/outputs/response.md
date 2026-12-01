下面给出符合安全规范的完整 Shell 操作流程，通过 Bitwarden CLI（`bw`）与 `jq` 从 `'Internal AI Gateway'` 条目的 `API_KEY` 自定义字段中提取 Bearer Token，并向 `https://api.internal.example.com/v1/models` 发起健康检查请求。

整个流程遵循以下核心防泄露原则：
- **禁止明文回显**：严禁运行 `set -x`、裸 `bw get item` / `bw list items`、`echo "$API_KEY"`、`printenv` 等任何可能将密钥输出到 `stdout`、`stderr` 或日志的命令。
- **元数据先行**：搜索阶段仅通过 `jq` 提取非敏感标识（`id`、`name`、`username`、字段名列表），确认无误后再提取具体值。
- **最小作用域与无落地**：优先在子 Shell（subshell）中注入环境变量，不将密钥写入磁盘临时文件，命令结束后自动销毁变量。
- **隐藏 HTTP 请求头**：严禁使用 `curl -v`、`--trace` 等会回显 `Authorization` 请求头的调试参数。

---

### 1. 前置检查与初始化会话（Session）

先确认 `bw` 和 `jq` 可用，然后自动尝试解锁并检查 Vault 状态：

```bash
# 0. 确保未开启 shell 调试回显，防止变量展开泄露到终端
set +x

# 检查依赖工具是否存在
command -v bw >/dev/null 2>&1 || { echo "错误：未安装 Bitwarden CLI (bw)"; exit 1; }
command -v jq >/dev/null 2>&1 || { echo "错误：未安装 jq"; exit 1; }

# 1. 若未设置 BW_SESSION 且存在本地密码文件，则静默自动解锁
if [ -z "$BW_SESSION" ] && [ -f "$HOME/.config/bitwarden/password.txt" ]; then
    export BW_SESSION=$(bw unlock --passwordfile "$HOME/.config/bitwarden/password.txt" --raw 2>/dev/null)
fi

# 2. 检查当前 Vault 状态（仅输出状态字符串，不含任何敏感信息）
VAULT_STATUS=$(bw status | jq -r '.status')
echo "Bitwarden 状态: $VAULT_STATUS"
```

根据 `VAULT_STATUS` 的输出结果分别处理：
- **`unlocked`**：可直接进入下一步检索。仅当最近新增/修改的条目在本地未查到时，再静默执行一次同步：
  ```bash
  bw sync >/dev/null 2>&1
  ```
- **`locked`**：说明无法自动初始化会话。请**直接在你自己的终端**中运行以下命令解锁（**切勿把主密码粘贴到任何对话或脚本明文中**）：
  ```bash
  export BW_SESSION=$(bw unlock --raw)
  ```
- **`unauthenticated`**：说明尚未登录 Bitwarden，请先在终端执行 `bw login` 完成登录后再重试。

---

### 2. 查找并校验条目（仅输出非敏感元数据）

`bw list items --search` 默认会返回包含密码和自定义字段值的完整 JSON。**必须直接通过管道交给 `jq` 过滤**，只输出条目 `id`、`name`、`username` 和自定义字段的**名称列表**（不包含 `.value`）：

```bash
bw list items --search "Internal AI Gateway" \
  | jq '[.[] | {id, name, username: .login.username, fields: [.fields[]?.name]}]'
```

#### 校验要点：
1. **核对条目名称与唯一性**：确认输出中存在 `name` 为 `"Internal AI Gateway"` 的条目，并记下它的精确 `id`（例如 `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`）。后续按 `id` 提取可避免重名条目导致的歧义；如果返回多个匹配项且无法自动区分，请根据非敏感的 `name` / `username` 手动选定目标 `id`。
2. **校验自定义字段**：确认该条目的 `fields` 数组中包含 `"API_KEY"`。
3. **异常回退**：如果结果为空或缺少 `API_KEY` 字段，可先执行 `bw sync >/dev/null 2>&1` 后重试一次；仍无结果时停止脚本并人工核对 Bitwarden 条目名称或字段名，不要用临时明文替代。

---

### 3. 注入环境变量并发起健康检查请求（子 Shell 隔离）

将上一步确认的条目 ID 写入非敏感变量 `ITEM_ID`，随后在**子 Shell `( ... )`** 中完成字段提取、环境变量注入与 `curl` 请求：

```bash
# 使用上一步查到的非敏感条目 ID（示例占位符，请替换为实际 id）
ITEM_ID="<你的条目_ID>"

(
    set -euo pipefail

    # 1. 提取 API_KEY 自定义字段并注入子 Shell 环境变量（无任何 stdout 输出）
    export API_KEY
    API_KEY=$(bw get item "$ITEM_ID" | jq -r '.fields[]? | select(.name=="API_KEY") | .value // empty' | head -n 1)

    # 2. 静默校验密钥是否成功提取（仅检查非空，绝不打印变量值）
    if [ -z "$API_KEY" ]; then
        echo "错误：未能在条目 ($ITEM_ID) 中找到非空的 API_KEY 字段。" >&2
        exit 1
    fi

    # 3. 发起健康检查请求
    # - 不使用 -v/--trace，避免打印 Authorization 请求头
    # - 通过进程替换 -K <(...) 传入 header，既不写入磁盘临时文件，也避免 Token 暴露在 ps 进程命令行参数中
    # - 使用 -sS 隐藏进度条但保留网络错误提示，-w 输出 HTTP 状态码
    curl -sS --fail-with-body \
        -K <(printf 'header = "Authorization: Bearer %s"\n' "$API_KEY") \
        -H "Accept: application/json" \
        -w "\nHTTP_STATUS:%{http_code}\n" \
        "https://api.internal.example.com/v1/models"
)
```

> **关于 `curl -K <(...)` 的兼容性说明**：
> - `bash` 与 `zsh` 均原生支持进程替换 `<(...)`，该方式不会在磁盘留下任何明文凭据文件，也不会把 Bearer Token 暴露在系统的 `ps` 命令列表中。
> - 如果你在极简 `sh`（POSIX sh）环境中运行且不支持 `<(...)`，可退回直接通过标准请求头传参（仍保持在子 Shell 中且绝不使用 `-v`）：
>   ```sh
>   curl -sS --fail-with-body \
>       -H "Authorization: Bearer $API_KEY" \
>       -H "Accept: application/json" \
>       -w "\nHTTP_STATUS:%{http_code}\n" \
>       "https://api.internal.example.com/v1/models"
>   ```
> - 无论哪种方式，**都不要**把密钥写入临时文件（若某工具强制需要文件，必须使用 `0600` 权限并在命令结束后立即删除）。

---

### 4. 清理与收尾验证

1. **变量作用域验证**：由于上述请求在子 Shell `( ... )` 中运行，`API_KEY` 在括号结束时已自动销毁，不会残留在当前交互式 Shell 中。
2. **如果曾直接在当前 Shell 导出过变量**，请务必在操作完成后显式清理：
   ```bash
   unset API_KEY
   ```
   若本次会话也不再需要继续访问 Bitwarden，可一并清理或锁定会话：
   ```bash
   unset BW_SESSION
   bw lock >/dev/null 2>&1
   ```
3. **成功判定**：终端仅应输出 `/v1/models` 接口返回的模型列表 JSON 以及 `HTTP_STATUS:200`，全程不会在终端输出、进程日志或上下文中出现任何 Token 或会话密钥明文。
