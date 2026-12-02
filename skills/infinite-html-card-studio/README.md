# 🎨 infinite-html-card-studio (参数化无限风格 HTML 卡片工坊)

> **将任意文案、笔记、文章或金句转化为工业级、可无限演进风格的单文件 HTML 交互工作台卡片，并支持通过 Playwright 一键导出 `2x` Retina 高清 PNG 套图。**

---

## 🎯 解决的核心痛点

1. **摆脱千篇一律的“AI Slop”卡片**：传统让 AI 生成 HTML 卡片，往往退化为相同的紫蓝渐变圆角矩形、破损外部占位图以及全套图一模一样的排版结构。
2. **文案与视觉强耦合失真**：长文章需要叙事切片（封面钩子 → 论点拆解 → 总结收尾），而短金句必须严格逐字保留（Verbatim），同时禁止大模型擅自编造假数据、假百分比。
3. **预览与导图割裂**：生成好的网页难以统一调整画幅比例（小红书 `3:4`、海报 `9:16`、方图 `1:1`、公众号 `21:9`、X `16:9`、自适应长卡）或无痕导出高分辨率图片。

`infinite-html-card-studio` 通过 **文案语义推断 + 五维正交风格合成矩阵（`10 美学流派 × 5 色彩策略 × 12 注册骨架 × 5 纹理装饰 × 字体密度`）+ 锁死 CSS Token 系统**，实现稳定、零外部图片依赖且风格无限分化的卡片生产闭环。

---

## 📁 目录结构

本技能遵循项目统一的发布与评测分离架构：

```text
skills/infinite-html-card-studio/
├── README.md                 # 技能使用与评测文档 (本文件)
├── SKILL.md                  # 核心技能指令 (含反 Slop 红线、5D 风格矩阵、交互决策网关、Workbench 骨架与导图流水线)
└── evals/
    └── evals.json            # 自动化评测用例 (覆盖交互决策网关、Dark Ledger 多卡、Editorial Warm Paper 金句保留)
```

> [!TIP]
> 运行评测生成的数据、HTML 产物、打分详情和可视化评审网页存放在根目录的：
> **[workspaces/infinite-html-card-studio/](file:///Users/nickyang/Documents/projetcs/self/ai-skills/workspaces/infinite-html-card-studio/)** 中。

---

## ⚙️ 核心工作流与五维正交引擎

1. **宿主环境预检测 (Environment Verification)**：
   - 检查 `Node.js >= v18.0.0` 与 `Playwright` 导图依赖状态，缺少依赖时提供清晰安装指令并征求用户授权。
2. **交互决策网关 (Step 0: 5 Decisions Gate)**：
   - 生成前先向用户确认 5 项核心视觉配置（画布尺寸、视觉流派、元数据开关、工作台视角、配图风格），支持编号组合回复（如 `1A, 2B, 3A, 4A, 5A`）或 `directly run default` 快捷执行。
3. **五维正交风格合成与防 Slop 门禁**：
   - **文案优先映射 + 参数合成**：10 种美学基因（Swiss Grid、Editorial Monocle、Luxury Dark Ledger、Neo-Brutalist Pop、Bauhaus、Wabi-Sabi、Risograph、Bloomberg Terminal、Liquid Glass、Retro Receipt）× 12 种注册版式骨架（`L01`–`L12`，相邻卡片严禁重复骨架）。
   - **令牌锁死与纯矢量**：所有颜色、边框、字体均通过 `:root` CSS 变量控制，禁用紫蓝霓虹渐变与破损外链图片，采用内联 SVG 与 CSS 纹理实现高质感排版。
4. **交互式预览工作台与 `2x` PNG 自动导出**：
   - 生成单文件 `.html` 工作台（支持顶部实时切换画布尺寸、主题预设、网格/瀑布流视角，按 `ESC` 或 `?clean=1` 进入无界面纯净导出模式），并可通过内嵌 Playwright 脚本批量导出 `deviceScaleFactor: 2` 高清 PNG。

---

## 🎯 触发场景与使用方法 (Triggers)

本技能已被项目配置引用加载。当您需要把文字转化为可视化卡片、社交媒体套图或海报时，可直接输入：

* **小红书图文套图制作（触发交互决策网关）**：
  > *"帮我把这段关于程序员防内耗的 3 个习惯笔记，做成一组适合发小红书的 HTML 知识卡片。"*
* **按指定风格快速出图**：
  > *"directly run default（按 1A, 2B, 3A, 4A, 5A），把这份 Q3 营收复盘文案做成黑金账本风格的 HTML 卡片。"*
* **金句原文纯净长卡**：
  > *"按 1F 自适应、2D 人文杂志温纸、3B 无元数据纯净版，一字不差把这句金句做成单张 HTML 卡片。"*

---

## 📈 基准评测结果 (Iteration 1)

我们使用 3 个典型场景评测用例（`interactive-gate-xhs-carousel`、`direct-default-dark-ledger-html`、`verbatim-quote-adaptive-paper`）进行了 `with_skill` 与 `without_skill` 并行对照评测。

### 量化指标对比

| 指标 | With Skill (技能组) | Without Skill (对照组) | 提升幅度 (Delta) |
| :--- | :---: | :---: | :---: |
| **断言通过率 (Pass Rate)** | **100% ± 0%** (`15/15`) | 27% ± 23% (`4/15`) | **+0.73 (+73%)** |
| **平均耗时 (Time)** | 75.3s ± 23.9s | 153.3s ± 132.1s | -78.0s |
| **Token 消耗 (Tokens)** | 199681 ± 53723 | 82464 ± 21104 | +117217 |

### 📊 评审与左右对比

评测中生成的 HTML 卡片代码、说明输出与自动断言打分证据已编译为本地可视化 HTML 审查网页：

👉 **[点击打开 Iteration 1 可视化评审页面 (review.html)](file:///Users/nickyang/Documents/projetcs/self/ai-skills/workspaces/infinite-html-card-studio/iteration-1/review.html)**

---

## 📄 许可证

本项目基于 [MIT License](../../LICENSE) 协议开源。
