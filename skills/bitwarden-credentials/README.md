# 🔐 bitwarden-credentials (Bitwarden 凭据安全检索与脱敏专家)

> **专为 AI 编码助手与自动化 Agent 设计的凭据检索与脱敏管理技能，实现安全优先的免打扰身份认证。**

---

## 🎯 解决的核心痛点

1. **频繁询问用户**：在自动化运维、部署或 API 调用时，Agent 频繁中断向用户索要密码或 Token。
2. **凭据泄露风险**：检索到的明文密码被直接打印在终端日志或大模型上下文中，导致凭据泄露。
3. **Session 频繁锁死**：没有自动化维护 Bitwarden CLI 的 `BW_SESSION`，导致命令频繁因锁死而报错。

`bitwarden-credentials` 能在需要凭据时优先自动检索 Bitwarden 密码库，通过管道与子进程传递密文，绝不暴露在日志或对话上下文中。

---

## 📁 规范的技能结构

```text
bitwarden-credentials/
├── README.md                                     # 本技能主说明文档
└── SKILL.md                                      # 核心 AI 技能行为规范文件
```

---

## 💻 运行与唤醒示例

启动您的 AI 代理，执行需要身份认证的命令：
> **我输入**：
> 帮我部署服务到服务器 / 帮我调用 GitHub API 获取数据

> **AI 代理将依据 SKILL 规范为您输出**：
> 自动检查 `BW_SESSION` -> 检索 Bitwarden 中对应条目 -> 隐式注入凭据 -> 完成调用并返回结果（敏感凭据全流程未在日志/对话中出现）。

---

## 📄 许可证

本项目基于 [MIT License](LICENSE) 协议开源。
