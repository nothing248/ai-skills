# 🧠 AI Skills Collection (AI 技能库)

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/LLM--Ready-Yes-blueviolt.svg" alt="LLM Ready">
  <img src="https://img.shields.io/badge/Obsidian--Ready-Yes-purple.svg" alt="Obsidian Ready">
</p>

> **这是一个专为 AI 编码助手（如 Gemini/Claude Code 等）设计的自定义技能库（Custom Skills Collection），用于辅助科学自学、结构化笔记大纲的定制生成以及 Obsidian 笔记的脱敏优化。**

---

## 📁 仓库结构

该仓库采用多 Skill 存储架构，目前包含以下核心技能及开发测试工作区：

```text
ai-skills/
├── README.md                      # 仓库主文档（本文件）
├── skills/                        # 技能存放目录（各技能含各自的 README.md, SKILL.md, evals.json）
│   ├── agents-init/               # 技能 1: 项目级 Agent 规则初始化工具
│   ├── notes-create-template/     # 技能 2: 学习笔记与大纲架构师
│   ├── notes-optimize/            # 技能 3: Obsidian & RAG 笔记优化专家
│   ├── deconstruct/               # 技能 4: 信息解构与脱水阅读器
│   ├── deconstruct-interview/     # 技能 5: 面试问题解构器
│   ├── bitwarden-credentials/     # 技能 6: Bitwarden 安全凭据检索与防泄露助手
│   ├── idea-to-execution/         # 技能 7: 从想法到落地的全生命周期架构师 (IDEA)
│   ├── novice-question-architect/ # 技能 8: 新手科学提问架构师 v2.0 (意图驱动与动态路由)
│   └── steel-auth-persistence/    # 技能 9: Steel 浏览器交互登录与 Profile 持久化助手
│   └── infinite-html-card-studio/ # 技能 9: 参数化无限风格 HTML 卡片工坊
└── workspaces/                    # 技能开发与测试工作区（包含运行产物及评测数据）
    ├── agents-init/               # agents-init 评测与开发工作目录
    ├── deconstruct/               # deconstruct 评测与开发工作目录
    ├── deconstruct-interview/     # deconstruct-interview 评测与开发工作目录
    ├── bitwarden-credentials/     # bitwarden-credentials 评测与开发工作目录
    ├── idea-to-execution/         # idea-to-execution 评测与开发工作目录
    ├── novice-question-architect/ # novice-question-architect 评测与开发工作目录
    └── infinite-html-card-studio/ # infinite-html-card-studio 评测与开发工作目录
```

---

## 🛠️ 技能介绍

### 1. [agents-init](skills/agents-init/README.md) (项目级 Agent 规则初始化)
*   **核心功能**：通过自动分析和提取项目中的 `prd.md`（产品需求）和 `tech-stack.md`（技术架构），整合并生成一套专门约束和引导后续开发 Agent 的行为守则及项目规范（写在 `.agents/AGENTS.md` 中）。
*   **内置方法**：自动识别核心业务逻辑实体限制（如文件大小限制、过期时间限制）以及硬性技术规范（如数据库框架选用、错误返回及日志打印限制），并格式化为标准规则模块。
*   **适用场景**：新项目初始化时需要划定 Agent 行为准则，或需求设计文档变动后需要一键同步规则给后续 Agent 时。

### 2. [notes-create-template](skills/notes-create-template/README.md) (学习笔记与大纲架构师)
*   **核心功能**：根据具体的**学习事物**及**应用目标**，为用户量身定制纯净空白、高启发性的 Markdown 笔记大纲模板。
*   **内置方法**：深度融入了 SQ3R 提问法、康奈尔双栏笔记法、费曼测试以及蔡格尼克悬案箱，促进用户深度加工与主动学习，同时设计了双向代码路由以便后期维护。
*   **适用场景**：想要系统化学习某个新协议、新工具或手写核心项目时。

### 3. [notes-optimize](skills/notes-optimize/README.md) (Obsidian & RAG 笔记优化专家)
*   **核心功能**：将凌乱的技术草稿、日常随手记，一键转化为对大模型 RAG（检索增强生成）友好且安全脱敏的 Obsidian 笔记。
*   **内置方法**：自动识别并过滤隐私信息（IP地址、私钥、公司名、真实姓名等）为占位符；提取高信息密度的笔记摘要（summary）放入 YAML 中以提升向量数据库的检索召回精度。
*   **适用场景**：发布笔记前需要安全脱敏，或者想将笔记存入 Obsidian 并实现向量检索时。

### 4. [deconstruct](skills/deconstruct/README.md) (信息解构与脱水阅读器)
*   **核心功能**：剥离文章、链接或长文本中的噪音、故事和主观说教包装，以极高的信噪比拆解为一句话核心、核心事实、客观因果算法、主观价值倾向和已跳过细节的故事，并提供一句话脱水精读建议。
*   **内置方法**：严格的结构化四要素分类（💡核心、📊事实、⚙️因果、⚠️主观、📦故事、🎯建议），对名人案例自动进行 `[已跳过细节]` 过滤，提供对情绪渲染性文章的避坑提示。
*   **适用场景**：想要快速过滤长篇大论的废话、提取学术论文机制或识别商业分析软性偏见并做脱水阅读时。

### 5. [deconstruct-interview](skills/deconstruct-interview/README.md) (面试问题解构器)
*   **核心功能**：输入任何维度的面试题，从技术背景与底层原理、10分制量化回答评估体系、面试官深层目的及问题复杂度 4 个模块对其进行系统化、深度的拆解。
*   **内置方法**：建立包含明确得分点与扣分项的 10 分制评分表格，剖析初中级与专家级候选人回答的区分度，自动引入 Mermaid 展示其底层工作机制。
*   **适用场景**：面试官建立标准化面试题评估模型时，或求职候选人需要对高频及复杂技术/行为面试题进行无死角演练复习时。

### 6. [bitwarden-credentials](skills/bitwarden-credentials/README.md) (Bitwarden 凭据安全检索专家)
*   **核心功能**：基于 Bitwarden CLI (`bw`) 实现自动化会话处理、非敏感元数据检索及零泄露凭据注入，确保 API Key、密码和 Token 绝不暴露到终端日志或大模型对话上下文中。
*   **内置方法**：自动检测 `$HOME/.config/bitwarden/password.txt` 静默解锁、通过 `jq` 仅检索非敏感元数据（`id`/`name`/`username`/字段名）、采用子 Shell 环境变量注入或 `--password-stdin` 管道传密，并提供清晰的锁定/未登录升级协议。
*   **适用场景**：AI 助手需要获取内部 API Token、登录私有 Docker/NPM 仓库、读取数据库凭据或编写 CI/CD 安全取密脚本时。

### 7. [idea-to-execution](skills/idea-to-execution/README.md) (IDEA 灵感落地全生命周期架构师)
*   **核心功能**：通过系统化的 7 阶段 33 项原子自问矩阵（灵感萌芽、市场可行性、竞品对标、战略 ROI、架构防崩盘、敏捷节奏、复盘演进），将模糊灵感打磨为可验证、可落地的项目蓝图。
*   **内置方法**：坚持“不一次倾倒全部问题”的交互引导节奏，围绕**意义、输入、产出、实施方法、评估标准 + 领域实战示例**五维结构输出切实交付物（痛点原话表、生态位与 Wedge 矩阵、数据流与 SPOF Plan B、`<30 分钟` 每日任务）。
*   **适用场景**：从零评估新产品点子真伪、寻找红海竞品差异化切入点（Wedge）、拆解 MVP 系统架构防烂尾，或规划每日敏捷执行节奏时。

### 8. [novice-question-architect](skills/novice-question-architect/README.md) (新手科学提问架构师 v2.0)
*   **核心功能**：通过“冰山意图解码器”与“五类问题动态路由（量化指标、技术系统、思维模型、实操策略、归因排障）”，将新手模糊粗糙的初级问题升级为直击领域本质的追问矩阵与可直接发给 Agent 的高精提示词。
*   **内置方法**：先解码 `[A: 扫盲防坑]`、`[B: 实操落地]`、`[C: 进阶诊断]` 三重潜在意图，再匹配专属 5 维方法论（Goodhart 解剖、CAP 权衡、反形式主义SOP、逆向MVP决策树、MECE 假设树），严格按 5 段式契约交付盲区诊断、D1–D5 追问矩阵与 5W3H 意图切换器。
*   **适用场景**：面对陌生领域不知从何问起（“什么是 X / 怎么学 X”）、或想把低效的自然语言提问编译为高密度 Agent 执行指令时。

### 9. [steel-auth-persistence](skills/steel-auth-persistence/README.md) (Steel 浏览器交互登录与 Profile 持久化助手)
*   **核心功能**：指导 AI 助手使用 Steel CLI 管理云端浏览器交互式扫码登录、30 分钟长超时管理、环境变量代理安全解构及多发布平台凭据持久化抽检。
*   **内置方法**：自动从 `STEEL_PROXY_URL` 动态解构 `--proxy` 选项（拒绝硬编码明文密码）；配置 `inactivity-timeout=1800000` 防止扫码超时；共享 Live 控制台；显式 Stop 触发凭据刷新至 `hermes` Profile，并提供 B站、微信公众号、抖音和小红书 4 大平台的自动化抽检断言。
*   **适用场景**：人工扫码或 2FA 登录多平台发布后台，以及验证浏览器 Profile 凭证在 Session 重启后是否依然持久生效时。

### 9. [infinite-html-card-studio](skills/infinite-html-card-studio/README.md) (参数化无限风格 HTML 卡片工坊)
*   **核心功能**：将文案、笔记、文章或金句转化为可无限演进风格的单文件 HTML 交互工作台卡片（支持小红书 3:4、海报 9:16、方图 1:1、公众号 21:9、X 16:9 与自适应长卡），并支持通过 Playwright 一键导出 `2x` Retina 高清 PNG 套图。
*   **内置方法**：采用“文案语义映射 + 五维正交风格合成引擎（10 美学流派 × 5 色彩策略 × 12 注册骨架 × 5 纹理装饰 × 字体密度）”，锁死 `:root` CSS Token 系统与反 AI Slop 门禁（禁用紫蓝渐变与破损外链、相邻卡片零重复骨架），附带 Step 0 交互决策网关与双模式文案处理（结构化切片 / Verbatim 原文保真）。
*   **适用场景**：将技术笔记、财务复盘或金句快速转化为小红书图文套图、社交分享卡、知识海报并批量导图时。

---

## 🚀 安装与集成

### 1. gh skill 安装
如果你配置了 `gh skill` 扩展，可以直接在终端运行以下命令来安装对应的技能：

```bash
# 安装项目规则初始化技能
gh skill install nothing248/ai-skills agents-init

# 或者一键集成此仓库内的所有技能
gh skill install nothing248/ai-skills
```

### 2. npx skills 安装
你也可以使用官方的 `npx skills` 工具从 GitHub 远程仓库或本地路径添加并管理技能：

```bash
# 远程安装：从 GitHub 仓库远程安装指定的单个技能
npx skills add nothing248/ai-skills --skill agents-init

# 或者一键集成此仓库内的所有技能
npx skills add nothing248/ai-skills --all
```

---

## 📄 许可证

本项目基于 [MIT License](LICENSE) 协议开源。
