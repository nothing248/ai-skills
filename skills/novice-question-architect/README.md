# 🎯 novice-question-architect (新手科学提问架构师 v2.0)

> **意图驱动与动态路由版认知脚手架技能：先解码新手模糊问题背后的真实潜在意图，再将其路由至 5 类专属方法论之一，编译为可直接驱使 Agent 高精度执行的追问矩阵与提示词。**

---

## 🎯 解决的核心痛点

新手向大模型或人类专家提问时，往往面临两大结构性障碍：
1. **无意识的不胜任 (Unconscious Incompetence)**：不知道某个陌生领域有哪些关键维度值得去追问，只能问出“什么是 X？”，导致 AI 只能给出浅层、百科词条式的“AI Slop（套话/废话）”。
2. **意图与表达断层 (Intent-Expression Gap)**：字面问法与实际诉求（扫盲防坑 vs 实操决策 vs 排障调优）高度脱节。

`novice-question-architect` 拒绝一刀切的万能提问模板，通过 **冰山意图解码器 (Latent Intent Decoder)** + **五类问题动态路由 (Question Type Router)**，把模糊的初级问题瞬间升级为专家级提问矩阵与可直接复制执行的 Agent 指令。

---

## 📁 目录结构

本技能遵循项目统一的发布与评测分离架构：

```text
skills/novice-question-architect/
├── README.md                 # 技能使用与评测文档 (本文件)
├── SKILL.md                  # 核心技能指令 (含意图解码器、5类题型专属方法论与5段式输出契约)
└── evals/
    └── evals.json            # 自动化评测用例 (覆盖量化指标 A、技术系统 B、归因排障 E 路由)
```

> [!TIP]
> 运行评测生成的数据、打分详情和可视化评审网页文件存放在根目录的：
> **[workspaces/novice-question-architect/](file:///Users/nickyang/Documents/projetcs/self/ai-skills/workspaces/novice-question-architect/)** 中。

---

## ⚙️ 核心机制与五类动态路由 (Workflow & Router)

### Phase 1: 冰山意图解码器 (Latent Intent Decoder)
在生成任何追问前，先剖析字面问题背后的 3 个潜在意图分支：
- **Branch 1 `[A: 扫盲防坑]`** (Defensive / Literacy)：快速抓本质，防止被黑话或虚假数据忽悠。
- **Branch 2 `[B: 实操落地]`** (Execution / Decision)：直接用于项目计算、选型、搭建或决策。
- **Branch 3 `[C: 进阶诊断]`** (Diagnostic / Advanced)：排查故障、优化瓶颈或应对高阶评审/面试。

### Phase 2: 五类问题动态路由 (5 MECE Archetypes)
将问题精准分类并加载对应的五维（D1–D5）科学方法论：
- **Archetype A — 量化指标与账本模型** (`Goodhart's Econometric Anatomy`)：如翻台率、ROI、LTV/CAC。
- **Archetype B — 技术组件与系统架构** (`First-Principles & CAP Trade-off Engineering`)：如 Redis、Kafka、Docker、向量库。
- **Archetype C — 思维模型与认知方法论** (`Cognitive Operationalization & Anti-Formality`)：如第一性原理、OKR、卡片盒笔记法。
- **Archetype D — 实操策略与行动指南** (`Reverse-Engineered MVP & Red-Line Decision Tree`)：如产品冷启动、谈薪、重构遗留代码。
- **Archetype E — 归因诊断与排障解惑** (`MECE Hypothesis Tree & Falsification Triage`)：如留存暴跌、服务变慢、学完就忘。

### 严格五段式输出契约 (Output Contract)
1. **意图解码与类型路由**（表层问题 + 3 分支解码 + 锁定主意图 + 匹配题型与方法论）
2. **直问盲区诊断**（解释为什么直接问会产生 3 类具体 AI 废话）
3. **专属方法论追问矩阵**（基于匹配原型 D1–D5 的结构化追问表格）
4. **5W3H 场景参数与意图切换器**（默认参数 + 一句话切换其他意图分支的微调指南）
5. **可直接发给 Agent 的高精指令**（开箱即用、高信噪比的 Markdown Prompt 代码块）

---

## 🎯 触发场景与使用方法 (Triggers)

本技能已被项目配置引用加载。当您需要从零理解陌生概念、设计追问清单或优化提问 Prompt 时，可以直接输入：

* **量化商业指标扫盲**：
  > *"我刚做独立 SaaS，老听人聊 LTV/CAC，到底什么是 LTV/CAC？我该怎么向 AI 提问才不会被忽悠？"*
* **技术中间件架构学习**：
  > *"什么是 Kafka？公司后端天天聊削峰填谷，我是刚转全栈的新人，帮我升级成一套科学的追问清单和 Agent Prompt。"*
* **指标异常与排障追问**：
  > *"为什么我们小程序上周的次日留存率突然掉了一半？我是运营新人，不知道从哪开始问 AI，帮我梳理排查框架。"*

---

## 📈 基准评测结果 (Iteration 1)

我们使用 3 个典型场景评测用例（分别测试量化指标 `Archetype A`、技术系统 `Archetype B` 与归因排障 `Archetype E`）进行了 `with_skill` 与 `without_skill` 并行对照评测。

### 量化指标对比

| 指标 | With Skill (技能组) | Without Skill (对照组) | 提升幅度 (Delta) |
| :--- | :---: | :---: | :---: |
| **断言通过率 (Pass Rate)** | **100% ± 0%** | 0% ± 0% | **+1.00 (+100%)** |
| **平均耗时 (Time)** | 42.0s ± 8.2s | 34.3s ± 5.8s | +7.7s |
| **Token 消耗 (Tokens)** | 88732 ± 871 | 61744 ± 1066 | +26988 |

### 📊 评审与左右对比

评测中生成的完整输出、断言打分证据与对照指标已编译为本地可视化 HTML 审查网页：

👉 **[点击打开 Iteration 1 可视化评审页面 (review.html)](file:///Users/nickyang/Documents/projetcs/self/ai-skills/workspaces/novice-question-architect/iteration-1/review.html)**

---

## 📄 许可证

本项目基于 [MIT License](../../LICENSE) 协议开源。
