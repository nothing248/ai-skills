为了确保凭据安全（不泄露明文密码到终端输出、Shell 历史记录或进程列表中），且不直接触发外部网络请求或修改当前系统环境变量，以下为你准备了完整的安全检查、自动化登录命令及异常处理方案。

由于你未指定具体使用的密码管理器，下文以主流开源/命令行工具 **Bitwarden CLI (`bw`)** 为主给出可直接使用的命令模板（同时附带 **1Password CLI (`op`)** 和 **macOS 钥匙串** 的对应写法）。

---

## 一、安全确认账号凭据是否存在

在登录之前，应先检查密码管理器的会话状态，并**仅检索条目元数据（条目名称、ID、用户名）**，切勿直接将 `password` 字段打印到终端。

### 1. 检查会话状态（以 Bitwarden `bw` 为例）

```bash
bw status
```

返回 JSON 中的 `status` 字段会有三种状态：
- `"unlocked"`：已登录且已解锁，可直接检索条目。
- `"locked"`：已登录但会话未解锁，需要先解锁。
- `"unauthenticated"`：尚未登录密码管理器账号。

> **其他常见工具检查方式：**
> - **1Password (`op`)**：`op whoami`
> - **Pass (`pass`)**：`pass ls`

### 2. 安全检索凭据（不回显密码）

使用关键词（如域名 `registry.example.com`、`example.com` 或用户名 `deploy-bot`）进行搜索，并通过 `jq` 过滤输出，只查看条目名称、ID、用户名及密码字段是否存在：

```bash
# 仅查看匹配的条目名称、ID、用户名，确认密码是否存在（不打印明文密码）
bw list items --search "registry.example.com" | jq '[.[] | {
  id,
  name,
  username: .login.username,
  has_password: ((.login.password // "") != ""),
  uris: [.login.uris[]?.uri]
}]'
```

如果按域名没找到，可以按用户名再搜一次：

```bash
bw list items --search "deploy-bot" | jq '[.[] | {id, name, username: .login.username}]'
```

> **1Password 对应安全检索：**
> ```bash
> op item list --format=json | jq '[.[] | select(.title | test("registry|example|deploy-bot"; "i")) | {id, title}]'
> ```

---

## 二、私有镜像仓库自动化登录命令

确认对应的条目名称（或 `id`）后，**严禁使用 `docker login -p <密码>`**，因为命令行参数会暴露在 `ps aux` 进程列表和 Shell 历史记录中。应始终使用 `--password-stdin` 通过标准输入管道传递密码。

### 1. 交互式 / 单机安全登录命令

假设上一步查到的条目 ID 为 `<ITEM_ID>`（推荐用唯一 ID 而不是容易重名的条目名）：

```bash
# 确保不会因 set -x 意外打印敏感信息，并检查密码非空后再执行管道登录
set +x
bw get password "<ITEM_ID>" | docker login registry.example.com -u deploy-bot --password-stdin
```

> - **1Password 写法**：
>   ```bash
>   op item get "<ITEM_NAME_OR_ID>" --fields label=password --reveal | docker login registry.example.com -u deploy-bot --password-stdin
>   ```
> - **macOS Keychain 写法**：
>   ```bash
>   security find-internet-password -s registry.example.com -a deploy-bot -w | docker login registry.example.com -u deploy-bot --password-stdin
>   ```

### 2. 自动化部署脚本推荐模板

在部署脚本中，建议增加前置校验（变量检查、关闭调试输出 `set +x`、密码非空判断以及使用子 Shell 隔离），示例脚本如下：

```bash
#!/usr/bin/env bash
set -euo pipefail

# 防止命令追踪打印敏感内容
set +x

REGISTRY="registry.example.com"
USERNAME="deploy-bot"
ITEM_ID="${1:?请传入密码管理器中的条目 ID 或精确名称}"

# 1. 检查依赖命令是否存在
for cmd in bw jq docker; do
  command -v "$cmd" >/dev/null 2>&1 || {
    echo "错误: 缺少必要命令 '$cmd'" >&2
    exit 1
  }
done

# 2. 检查密码管理器会话是否已解锁
BW_STATUS="$(bw status | jq -r '.status')"
if [[ "$BW_STATUS" != "unlocked" ]]; then
  echo "错误: 密码管理器当前状态为 '$BW_STATUS'，请先登录或解锁会话。" >&2
  exit 1
fi

# 3. 提取密码（保存在内存变量中，不写入磁盘、不回显）
PASS="$(bw get password "$ITEM_ID")"
if [[ -z "$PASS" ]]; then
  echo "错误: 条目 '$ITEM_ID' 的密码为空。" >&2
  exit 1
fi

# 4. 通过 stdin 登录镜像仓库，登录完成后立即清理内存变量
printf '%s' "$PASS" | docker login "$REGISTRY" -u "$USERNAME" --password-stdin
unset PASS

echo "成功登录镜像仓库 $REGISTRY（用户: $USERNAME）。"
```

*(注：若在 CI/CD 流水线中使用，更推荐将专用的只读/推送 Token 存入 CI 平台的 Encrypted Secrets，通过环境变量如 `${{ secrets.REGISTRY_TOKEN }}` 配合 `--password-stdin` 登录，避免在流水线里依赖人工交互解锁个人密码库。)*

---

## 三、异常情况处理指南

### 情况 1：会话未解锁或未登录

1. **未登录（`unauthenticated`）**：
   先执行交互式登录（不要在脚本中写死邮箱和主密码）：
   ```bash
   bw login
   ```
2. **已登录但未解锁（`locked`）**：
   使用交互式解锁并将返回的临时会话密钥注入当前终端环境：
   ```bash
   export BW_SESSION="$(bw unlock --raw)"
   ```
   - **安全提示**：`BW_SESSION` 仅应保存在当前临时 Shell 会话中，**不要写入 `~/.zshrc`、`~/.bashrc` 或提交到 Git 仓库**。
   - **同步最新数据**：如果刚在网页端或手机端修改过条目，解锁后建议先执行同步：
     ```bash
     bw sync
     ```
   - **自动化/无头环境**：若用于无人值守服务器，建议使用 Bitwarden Secrets Manager（Machine Account）或 API Key，避免在自动化任务中使用个人主密码解锁。

### 情况 2：找不到对应账号凭据

如果用 `registry.example.com` 和 `deploy-bot` 都未检索到结果，可按以下顺序排查：

1. **检查同步状态**：先执行 `bw sync`（或刷新对应密码库客户端），排除本地缓存未更新的问题。
2. **放宽检索条件**：
   - 仅搜根域名（如 `example.com`）或关键词（如 `registry`、`docker`、`harbor`、`deploy`、`ci`、`robot`）。
   - 检查条目是否存放在**共享组织（Organization）/ 团队保险库（Shared Vault）**中，或是否处于**回收站（Trash）**里（`bw list items --trash`）。
   - 可能当时保存时将密码记在了 `Notes`（备注）或自定义字段（`fields`）中，而不是标准 `login.password` 字段。
3. **确认依然找不到时的补救方案**：
   - 联系镜像仓库管理员或查看部署平台（如 Harbor、GitLab Registry、AWS ECR、阿里云 ACR）后台，确认 `deploy-bot` 机器人账号是否有效，必要时**重置/重新生成专属 Deploy Token**。
   - 获取新凭据后，以规范格式重新录入密码管理器（建议填写标准的 `URI: https://registry.example.com`、`Username: deploy-bot` 和清晰的条目名称），方便后续自动化脚本检索。
