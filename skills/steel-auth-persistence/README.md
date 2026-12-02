# 🌐 steel-auth-persistence (Steel 浏览器交互登录与 Profile 持久化技能)

`steel-auth-persistence` 是一个用于指导 AI 助手使用 Steel CLI 管理云端浏览器交互式登录、Profile 凭证持久化及多平台发布后台登录校验的技能。

当自动化发布任务涉及多平台（B站、微信公众号、抖音、小红书等）人工扫码登录、2FA 认证或 Token 持久化存储时，本技能规范了扩展超时配置、环境变量代理安全解构、Profile 状态刷新归档及新会话重启校验的全流程。

---

## 📁 目录结构

本技能遵循仓库统一的发布与评测分离架构：

```text
skills/steel-auth-persistence/
├── README.md                 # 技能使用与评测文档 (本文件)
├── SKILL.md                  # 核心技能指令 (含超时配置、代理解构、Live 交互与多平台断言)
└── evals/
    └── evals.json            # 自动化评测用例 (覆盖代理提取、Profile Flush、超时扩展与多平台校验)
```

---

## ⚙️ 核心规则与工作流

1. **⏱️ 长时间超时与代理解构配置 (Extended Timeout & Env Proxy Extraction)**：
   - 交互式扫码登录场景下，默认 10 分钟无操作超时极易中断操作。启动时必须配置 `--inactivity-timeout 1800000`（30 分钟）与 `--timeout 3600000`。
   - 严禁在脚本或技能中明文硬编码包含账号密码的代理 URL。强制通过 `STEEL_PROXY_URL` 环境变量动态读取并拼装 `--proxy` 选项。

2. **🔗 Live 交互控制 (Interactive Live Viewer)**：
   - 启动会话并导航至登录页后，调用 `steel browser live --session "$SESSION"` 获取控制台链接并提供给用户。

3. **💾 显式归档与会话回收 (Explicit Profile Flush & Stop)**：
   - 用户完成登录后，必须通过 `steel browser stop --session "$SESSION"` 显式关闭会话，以触发将 Cookies、LocalStorage 及 Auth Token 同步刷新至 `hermes` Profile。

4. **🧪 多平台登录持久化抽检 (Multi-Platform Verification Workflow)**：
   - 使用包含 `--profile hermes --update-profile` 的新会话抽检持久化状态：
     - **B站**：访问 `https://member.bilibili.com/platform/home`
     - **微信公众号**：访问 `https://mp.weixin.qq.com/` (断言重定向至 `cgi-bin/home`)
     - **抖音创作者中心**：访问 `https://creator.douyin.com/` (断言重定向至 `/creator-micro/home`)
     - **小红书创作平台**：访问 `https://creator.xiaohongshu.com/` (断言重定向至 `/new/home`)

---

## 🎯 触发场景与依赖

* **前置依赖**：已安装 Steel CLI (`~/.steel/bin/steel`)，且环境变量设置了 `STEEL_API_KEY`（以及可选的 `STEEL_PROXY_URL`）。
* **典型触发场景**：
  - 需要开启浏览器提供云端桌面链接供用户扫码登录多平台发布后台；
  - 需要验证 `hermes` Profile 中的 Cookies 和 LocalStorage 凭证是否跨 Session 重启依然有效。
