# 🔐 bitwarden-credentials (Bitwarden 安全凭据检索技能)

`bitwarden-credentials` 是一个专为 AI 编码助手设计的**安全凭据检索与防泄露技能**（原始规范源于 Hermes Agent，基于 MIT 协议集成与增强）。

当开发或运维任务需要登录凭据、API Key、访问令牌（Token）或密码时，该技能约束 AI 助手**优先通过 Bitwarden CLI (`bw`) 安全检索**，并在全链路中通过元数据过滤、子 Shell 环境变量注入与标准输入管道直传，彻底杜绝明文密钥泄露到标准输出、终端日志或大模型对话上下文中。

---

## 📁 目录结构

本技能遵循项目统一的发布与评测分离架构：

```text
skills/bitwarden-credentials/
├── README.md                 # 技能使用与评测文档 (本文件)
├── SKILL.md                  # 核心技能指令 (含触发条件、自动解锁、元数据检索与防泄露红线)
└── evals/
    └── evals.json            # 自动化评测用例 (覆盖 API Key 注入、Docker 登录、锁定/缺失异常兜底)
```

> [!TIP]
> 运行评测生成的数据、打分详情和可视化评审页面已存放在根目录的：
> **[workspaces/bitwarden-credentials/](file:///Users/nickyang/Documents/projetcs/self/ai-skills/workspaces/bitwarden-credentials/)** 中。

---

## ⚙️ 核心规则与工作流

1. **🔄 自动会话与状态处理 (Automatic Session & Status Handling)**：
   - 检索前自动检查 `$BW_SESSION`；若未设置且存在 `$HOME/.config/bitwarden/password.txt`，自动执行静默解锁（`bw unlock --passwordfile ... --raw 2>/dev/null`）。
   - 通过 `bw status | jq -r '.status'` 区分 `unlocked`、`locked`、`unauthenticated` 状态。若无法自动解锁或未登录，安全引导用户在终端手动执行 `bw unlock` 或 `bw login`，**严禁要求用户在对话中发送主密码**。
2. **🔍 检索优先级与仅元数据搜索 (Search & Retrieval Priority)**：
   - 需要任何凭据时优先检索 Bitwarden，仅在无匹配条目或认证失败时向用户升级询问。
   - **关键防泄露改造**：`bw list items --search` 默认会输出包含密码和密文字段的完整 JSON。检索阶段必须通过 `jq` 仅提取 `id`、`name`、`login.username` 和自定义字段名（`.fields[]?.name`），避免检索过程本身把明文密码打印进上下文。
3. **🛡️ 密钥防泄露保护 (Secret Protection)**：
   - 严禁运行 `set -x`、裸 `bw get item` / `bw get password`、`echo "$SECRET"`、`printenv` 或 `curl -v` 等会回显密文的命令。
   - 强制使用子 Shell 环境变量注入（`( export API_KEY=$(bw get item ... | jq -r ...); ... )`）或 `stdin` 管道直传（`bw get password ... | docker login ... --password-stdin`），并在用毕清理变量。

---

## 🎯 触发场景与依赖

* **前置依赖**：需要本地环境已安装 `bw`（Bitwarden CLI）和 `jq`。
* **典型触发场景**：
  - 需要调用带 Bearer Token / API Key 的内部或第三方服务（如 OpenAI、Stripe、内部网关）；
  - 需要执行 `docker login`、`npm`、`gh` 等 CLI 认证登录；
  - 在本地终端刚重启或 CI 脚本中需要安全检查 `bw` 会话状态并检索密钥。

---

## 📈 基准评测结果 (Iteration 1)

我们使用 3 个真实工程场景评测用例（`api-key-env-injection`、`docker-registry-stdin-login`、`locked-vault-and-missing-secret`）对本技能进行了并行对照评测。

### 量化指标对比

| 指标 | With Skill (技能组) | Without Skill (对照组) | 提升幅度 (Delta) |
| :--- | :---: | :---: | :---: |
| **断言通过率 (Pass Rate)** | **100% ± 0%** | 80% ± 20% | **+20.0%** (完整覆盖自动解锁与防泄露约束) |
| **平均耗时 (Time)** | 38.3s ± 8.0s | 33.3s ± 6.5s | +5.0s |
| **Token 消耗 (Tokens)** | 84842 ± 1514 | 63873 ± 2756 | +20969 |

### 📊 评审与左右对比

评测中生成的完整输出、断言打分证据与对照指标已编译为本地可视化 HTML 审查网页：

👉 **[点击打开 Iteration 1 可视化评审页面 (review.html)](file:///Users/nickyang/Documents/projetcs/self/ai-skills/workspaces/bitwarden-credentials/iteration-1/review.html)**
