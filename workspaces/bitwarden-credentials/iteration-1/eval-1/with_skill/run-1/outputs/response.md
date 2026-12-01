为了在不将密码暴露到终端日志、标准输出或对话上下文中的前提下，完成私有镜像仓库 `registry.example.com`（用户名 `deploy-bot`）的凭据核查与自动化登录，建议按以下遵循 **Bitwarden CLI (`bw`) 最小暴露原则** 的流程操作（前置依赖：`bw` 与 `jq`）。

---

### 一、检查金库状态与会话解锁

在检索条目之前，先确认 `bw` 会话是否可用。如果环境存在受保护的密码文件（`$HOME/.config/bitwarden/password.txt`），可自动解锁；否则检测状态并按状态分支处理：

```bash
# 1. 若未设置 BW_SESSION 且存在密码文件，尝试静默自动解锁
if [ -z "${BW_SESSION:-}" ] && [ -f "$HOME/.config/bitwarden/password.txt" ]; then
    export BW_SESSION=$(bw unlock --passwordfile "$HOME/.config/bitwarden/password.txt" --raw 2>/dev/null)
fi

# 2. 检查当前金库状态
bw status | jq -r '.status'
```

* **`unlocked`**：可直接进入下一步检索（若怀疑缺失近期新增条目，可先执行 `bw sync >/dev/null 2>&1` 同步）。
* **`locked` / `unauthenticated`**：停止后续操作，按第四部分说明处理（严禁在对话或日志中明文输入主密码）。

---

### 二、安全确认账号凭据是否存在（仅检索元数据）

`bw list items --search` 默认返回包含明文密码和敏感字段的完整 JSON。**切勿直接输出该命令的原始结果**，必须通过 `jq` 仅过滤非敏感标识字段（`id`、`name`、`username` 及自定义字段名）进行排查：

```bash
# 按仓库域名检索（仅查看非敏感元数据）
bw list items --search "registry.example.com" \
  | jq '[.[] | {id, name, username: .login.username, fields: [.fields[]?.name]}]'
```

如果未命中（可能条目名称未使用完整域名），可更换关键词继续做**元数据检索**，并结合用户名 `deploy-bot` 筛选：

```bash
# 按用户名或泛关键词检索并过滤出匹配的元数据
bw list items --search "deploy-bot" \
  | jq '[.[] | select(.login.username == "deploy-bot") | {id, name, username: .login.username, fields: [.fields[]?.name]}]'
```

* **多条结果消歧**：若返回多个匹配条目，请记录目标条目精确的 **`id`**（优先于可能重名的 `name`），或根据非敏感的 `name` / `username` 确认目标条目。

---

### 三、安全完成仓库登录（管道直传与防泄露）

确认目标条目的 `<item_id>` 后，使用标准输入管道（`--password-stdin`）直接将密码送入 `docker login`，避免密码出现在命令行参数（`ps` 可见）、终端回显、环境变量残留或临时明文文件中：

```bash
# 直接通过 stdin 管道登录，密码不经过 stdout / 命令行参数 / 磁盘文件
bw get password "<item_id>" | docker login registry.example.com -u "deploy-bot" --password-stdin
```

#### 自动化部署脚本参考（含防泄露保护）

如果需要将该流程固化到自动化部署脚本中，可使用如下模板（注意：**禁止启用 `set -x`**，禁止运行裸 `bw get password`、`bw get item`、`echo "$SECRET"` 或 `printenv`）：

```bash
#!/usr/bin/env bash
set -euo pipefail

REGISTRY="registry.example.com"
USERNAME="deploy-bot"
SEARCH_KEY="registry.example.com"

# 1. 自动会话初始化与状态校验
if [ -z "${BW_SESSION:-}" ] && [ -f "$HOME/.config/bitwarden/password.txt" ]; then
    export BW_SESSION="$(bw unlock --passwordfile "$HOME/.config/bitwarden/password.txt" --raw 2>/dev/null)"
fi

VAULT_STATUS="$(bw status | jq -r '.status')"
case "$VAULT_STATUS" in
    unlocked)
        ;;
    locked)
        echo "错误：Bitwarden 金库处于锁定状态。请在终端执行 'export BW_SESSION=\$(bw unlock --raw)' 解锁后重试。" >&2
        exit 1
        ;;
    unauthenticated)
        echo "错误：Bitwarden 尚未登录。请在终端先执行 'bw login' 登录后再解锁。" >&2
        exit 1
        ;;
    *)
        echo "错误：未知的金库状态（$VAULT_STATUS）。" >&2
        exit 1
        ;;
esac

# 2. 仅检索元数据以定位条目 ID（不提取密码）
MATCHES="$(bw list items --search "$SEARCH_KEY" \
  | jq -c --arg user "$USERNAME" '[.[] | select(.login.username == $user) | {id, name, username: .login.username}]')"

COUNT="$(echo "$MATCHES" | jq 'length')"
if [ "$COUNT" -eq 0 ]; then
    # 尝试同步后重试一次
    bw sync >/dev/null 2>&1
    MATCHES="$(bw list items --search "$SEARCH_KEY" \
      | jq -c --arg user "$USERNAME" '[.[] | select(.login.username == $user) | {id, name, username: .login.username}]')"
    COUNT="$(echo "$MATCHES" | jq 'length')"
fi

if [ "$COUNT" -eq 0 ]; then
    echo "错误：未在 Bitwarden 中找到用户名为 '$USERNAME' 的相关条目，请核对条目信息。" >&2
    exit 1
elif [ "$COUNT" -gt 1 ]; then
    echo "错误：找到多条匹配记录，请根据以下元数据确认具体 item_id 后显式指定：" >&2
    echo "$MATCHES" | jq '.' >&2
    exit 1
fi

ITEM_ID="$(echo "$MATCHES" | jq -r '.[0].id')"

# 3. 管道注入密码完成登录（密码不落盘、不进日志）
bw get password "$ITEM_ID" | docker login "$REGISTRY" -u "$USERNAME" --password-stdin
```

> **若后续步骤确实需要环境变量形式传递密钥**：建议限定在子 shell 中执行并在结束后失效（例如 `( export REGISTRY_PASS=$(bw get password "$ITEM_ID"); <命令> )`），或使用后立即 `unset`；尽量不要写入临时明文文件，若外部工具强制依赖凭证文件，必须创建 `0600` 权限文件并在使用后立即删除。

---

### 四、异常情况处理指南

| 场景 | 现象 / 状态 | 处理方式 |
| :--- | :--- | :--- |
| **会话未解锁** | `bw status` 返回 `locked`，且无自动解锁密码文件 | 不要尝试绕过或在聊天中粘贴主密码。请在终端中手动执行：<br>`export BW_SESSION=$(bw unlock --raw)`<br>然后再重新执行查询与登录命令。 |
| **尚未登录账号** | `bw status` 返回 `unauthenticated` | 请先在终端执行 `bw login` 完成 Bitwarden 账号认证，再使用 `bw unlock --raw` 获取 `BW_SESSION` 后重试。 |
| **找不到凭据** | 元数据搜索返回 `[]` | 1. 先执行 `bw sync >/dev/null 2>&1` 同步最新金库后再检索。<br>2. 尝试改用更宽泛的关键词（如 `registry`、`docker`、`deploy`）做元数据过滤：`bw list items --search "registry" \| jq '[.[] \| {id, name, username: .login.username}]'`。<br>3. 若确认金库中确实没有该条目或 `bw` 不可用，再由用户补充创建条目或提供临时凭据。 |
| **匹配到多个条目** | 返回多条元数据记录 | 切勿盲目使用 `name` 提取密码（可能重名冲突），应依据非敏感的 `name` 与 `username` 人工确认，并在后续脚本中固定使用唯一的 `id`（`bw get password "<item_id>"`）。 |
