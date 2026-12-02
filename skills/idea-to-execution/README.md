# 🚀 idea-to-execution (Idea-to-Execution Lifecycle Architect)

`idea-to-execution`（简称 **IDEA**）是一个专为 AI 编码/产品助手设计的**从模糊灵感到严谨落地的全生命周期架构师技能**。

在独立开发或新项目启动时，人们常常陷入两个极端：要么凭一腔热情直接写代码，最后做出“自己很感动但没人用”的伪需求；要么被宏大愿景压垮，在中途陷入完美主义或精力耗尽而弃坑。本技能通过系统化的 **7 阶段、33 个原子自省问题矩阵**，用证据替代情绪、以竞品提升视野、以微任务保障执行，帮助用户把粗糙的点子打磨成可验证、抗风险、可执行的项目蓝图。

---

## 📁 目录结构

本技能遵循项目规范的发布与测试分离架构：

```text
skills/idea-to-execution/
├── README.md                 # 技能使用与评测文档 (本文件)
├── SKILL.md                  # 核心技能指令 (含触发条件、7阶段33问方法论、5维结构与操作准则)
└── evals/
    └── evals.json            # 自动化评测用例 (覆盖模糊灵感孵化、竞品与切入点审计、MVP架构与执行规划)
```

> [!TIP]
> 运行评测生成的数据、打分详情和可视化评审网页文件存放在根目录的：
> **[workspaces/idea-to-execution/](file:///Users/nickyang/Documents/projetcs/self/ai-skills/workspaces/idea-to-execution/)** 中。

---

## ⚙️ 七阶段方法论与核心准则 (Methodology)

本技能将项目从 0 到 1 再到复盘演进拆解为 **7 个阶段、共 33 个原子问题**：

1. **Phase 1: Inception & Essence（灵感萌芽与本质洞察）**：痛点真伪（1.1）、现有替代方案（1.2）、核心原始价值（1.3）、MVP 最小可行性边界（1.4）。
2. **Phase 2: Market Size & Strategic Viability（市场空间与战略可行性评估）**：核心目标人群（2.1）、市场体量 TAM（2.2）、进入门槛（2.3）、长期成长潜力（2.4）。
3. **Phase 3: Competitive Ecosystem & Benchmark Learning（竞品生态与高阶对标）**：全景扫描（3.1）、生态位分析（3.2）、行业头部天花板（3.3）、高阶功能拆解（3.4）、失败教训挖掘（3.5）、失败核心归因与红线（3.6）、差异化切入点 Wedge（3.7）、差异化对比矩阵（3.8）。
4. **Phase 4: Value & Strategy（价值评估与战略对齐）**：投入确定性回报 ROI（4.1）、机会成本（4.2）、北极星愿景（4.3）、成功状态具象化（4.4）。
5. **Phase 5: Architecture & Execution Path（架构规划与路径设计）**：核心模块拆解（5.1）、数据/价值流转路径（5.2）、潜在瓶颈（5.3）、致命崩盘点 SPOF（5.4）、应急预案 Plan B（5.5）。
6. **Phase 6: Execution & Continuous Discovery（敏捷构建与深度打磨）**：深度工作时间承诺（6.1）、`<30分钟` 原子化每日待办（6.2）、外部反馈里程碑（6.3）、定期复盘校准（6.4）。
7. **Phase 7: Evaluation & Evolution（效果评估、复盘与演进）**：定量成效指标（7.1）、定性体验标准（7.2）、资产沉淀与复用（7.3）、方法论提炼与复利（7.4）。

### 操作三大铁律
- **不一次倾倒全部问题（Interactive Guidance）**：先诊断用户所处阶段，每轮聚焦 1–3 个最关键的原子问题逐步推进。
- **五维结构 + 实战示例**：每个问题严格按 **Meaning（意义）/ Input（输入）/ Output（产出）/ Implementation（实施方法）/ Evaluation（评估标准）** 展开，并结合用户当前项目领域给出具体案例。
- **产物驱动（Action-Oriented）**：每个环节都产出可填写或可落地的真实产物（如价值主张公式、MoSCoW 清单、生态位矩阵、数据流时序图、Plan B 对照表、逐日原子任务表）。

---

## 🎯 触发场景与使用方法 (Triggers)

本技能已被项目配置引用加载。当您的需求涉及创意推敲、竞品分析或项目规划时，可直接对助手输入：

* **模糊灵感验证**：
  > *"我想做一个帮程序员自动整理微信群技术文章的 AI 助手，帮我一步步推敲一下值不值得做。"*
* **竞品分析与破局切入点**：
  > *"我想做个开源本地 RAG 工具，但已有 Obsidian Copilot、AnythingLLM 和 Dify，帮我找差异化切入点（Wedge）。"*
* **MVP 架构与防烂尾规划**：
  > *"我准备用 2 周业余时间做一个极简独立开发者记账 SaaS，帮我拆解模块、数据流、致命风险 Plan B 和每日执行节奏。"*

---

## 📈 基准评测结果 (Iteration 1)

我们使用 3 个真实场景评测用例（`raw-idea-interactive-start`、`competitor-and-wedge-audit`、`architecture-and-execution-plan`）对本技能进行了 `with_skill` 与 `without_skill` 对照测试。

### 量化指标对比

| 指标 | With Skill (技能组) | Without Skill (对照组) | 提升幅度 (Delta) |
| :--- | :---: | :---: | :---: |
| **断言通过率 (Pass Rate)** | **93% ± 12%** | 27% ± 12% | **+0.67 (+67%)** |
| **平均耗时 (Time)** | 83.0s ± 28.2s | 79.0s ± 33.3s | +4.0s |
| **Token 消耗 (Tokens)** | 188507 ± 33469 | 115804 ± 45232 | +72704 |

> 注：`eval-2`（with_skill）全面遵循五维结构并输出了完整的独立开发者记账实战蓝图，仅因小标题使用了“实战落地产出”而非字面量“示例/Example”，在严格正则断言下计为 4/5（80%）。

### 📊 评审与左右对比

评测中生成的完整输出和自动断言打分证据，已编译为本地可视化 HTML 审查网页：

👉 **[点击打开 Iteration 1 可视化评审页面 (review.html)](file:///Users/nickyang/Documents/projetcs/self/ai-skills/workspaces/idea-to-execution/iteration-1/review.html)**

---

## 📄 许可证

本项目基于 [MIT License](../../LICENSE) 协议开源。
