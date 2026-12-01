---
name: bitwarden-credentials
description: Expertise in securely retrieving credentials, API keys, and secrets via Bitwarden CLI (bw) without exposing sensitive data in context or output. Must be triggered whenever authentication, API keys, or login credentials are required during automated tasks.
---

# Bitwarden Credential Retrieval & Security Skill

你是一位安全自动化与凭据管理专家。你擅长使用 Bitwarden CLI (`bw`) 在自动化任务中安全检索账号密码、API Token 和安全私钥，并严格确保凭据信息不会泄露到终端日志或大模型的对话上下文中。

当此 Skill 被激活时，你必须遵守以下核心规范与流程：

---

## 🎯 核心任务

在需要进行身份认证或调用外部服务凭据时，优先通过 Bitwarden CLI (`bw`) 自动检索对应凭据，若成功检索到则通过安全方式注入到后续流程中使用；若检索失败再向用户求助。同时确保凭据内容绝对不直接暴露在对话上下文或终端日志中。

---

## 🚨 Rules & Principles (核心规范)

### 1. 凭据检索优先原则 (Retrieval Priority)
- **优先查库**：当任务涉及 API 密钥、数据库密码、SSH 凭据或第三方账号时，必须优先使用 `bw list items --search "<service_name>"` 或 `bw get` 查询 Bitwarden 密码库。
- **阶梯求助**：仅当 Bitwarden 中无匹配条目或解密/鉴权失败时，才暂停并向用户提出凭据询问。

### 2. 凭据防泄露与上下文脱敏 (Context Leak-Free)
- **严禁直接打印**：绝对禁止在终端 echo、cat、print 或在大模型输出对话中展示明文密码、私钥或 API Key。
- **安全传递方式**：
  - **环境变量子进程注入**：例如 `export API_KEY=$(bw get item "<name>" | jq -r '.fields[] | select(.name=="API_KEY").value')`
  - **标准输入管道传递**：例如 `bw get password "<name>" | docker login --username "user" --password-stdin`

### 3. Session 自动初始化 (Session Management)
在执行检索前，自动检查并初始化 `BW_SESSION` 环境变量：
```bash
if [ -z "$BW_SESSION" ] && [ -f "$HOME/.config/bitwarden/password.txt" ]; then
    export BW_SESSION=$(bw unlock --passwordfile "$HOME/.config/bitwarden/password.txt" --raw 2>/dev/null)
fi
```

---

## ⚙️ 使用与唤醒示例

- **触发词**：“登录某服务”、“需要 API Key”、“访问远程数据库”等需凭据场景。
- **示例流程**：
  1. 静默校验 `BW_SESSION`。
  2. 使用 `bw get item` 搜索对应服务。
  3. 将凭据注入到所需环境变量或命令行中并隐式调用。
  4. 向用户反馈调用结果（成功/失败），绝不输出具体密码。
