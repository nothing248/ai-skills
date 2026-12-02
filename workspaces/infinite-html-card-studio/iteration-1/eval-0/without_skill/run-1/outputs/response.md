为你将这段笔记设计成了一套 **4 页 3:4 比例（小红书黄金竖屏尺寸）** 的程序员主题知识卡片，包含 **1 张封面主卡 + 3 张核心习惯内容卡**。

### 设计亮点
- **小红书信息流友好排版**：严格采用 `3:4` 比例（预览尺寸 `420×560px`，对应高清截图 `1260×1680px`），字号层级清晰，手机端无需放大即可轻松阅读。
- **程序员专属视觉隐喻**：融入终端状态栏、代码注释（`// TODO`）、Git 提交状态、内存泄漏 `Memory Leak` 等元素，既专业又有共鸣。
- **双主题实时切换**：内置 **「极简纸感白」**（小红书高点击率清爽风）与 **「极客终端黑」**（深夜编码氛围感）两套主题，点击页面顶部按钮即可一键切换。

---

### 完整 HTML 代码

将下方代码保存为 `programmer-anti-burnout-cards.html`，直接用 Chrome / Safari / Edge 浏览器打开即可预览和截图：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>程序员防内耗的 3 个习惯 - 小红书知识卡片</title>
  <style>
    :root {
      --page-bg: #eef0f3;
      --card-bg: #fafaf8;
      --card-border: #e4e4df;
      --text-main: #18181b;
      --text-secondary: #52525b;
      --text-muted: #8b8b95;
      --accent: #2563eb;
      --accent-soft: rgba(37, 99, 235, 0.08);
      --green: #059669;
      --green-soft: rgba(5, 150, 105, 0.1);
      --orange: #d97706;
      --orange-soft: rgba(217, 119, 6, 0.1);
      --purple: #7c3aed;
      --purple-soft: rgba(124, 58, 237, 0.1);
      --code-bg: #f1f1ed;
      --grid-color: rgba(0, 0, 0, 0.035);
      --shadow: 0 20px 40px -15px rgba(0, 0, 0, 0.08);
    }

    body.dark {
      --page-bg: #0b0d11;
      --card-bg: #13161d;
      --card-border: #232834;
      --text-main: #f4f4f5;
      --text-secondary: #a1a1aa;
      --text-muted: #71717a;
      --accent: #60a5fa;
      --accent-soft: rgba(96, 165, 250, 0.12);
      --green: #34d399;
      --green-soft: rgba(52, 211, 153, 0.12);
      --orange: #fbbf24;
      --orange-soft: rgba(251, 191, 36, 0.12);
      --purple: #a78bfa;
      --purple-soft: rgba(167, 139, 250, 0.12);
      --code-bg: #1c212c;
      --grid-color: rgba(255, 255, 255, 0.03);
      --shadow: 0 24px 48px -15px rgba(0, 0, 0, 0.55);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Hiragino Sans GB",
        "Microsoft YaHei", "Helvetica Neue", sans-serif;
      background-color: var(--page-bg);
      color: var(--text-main);
      padding: 36px 24px 64px;
      transition: background-color 0.25s ease, color 0.25s ease;
    }

    .mono {
      font-family: "JetBrains Mono", "SFMono-Regular", Menlo, Monaco, Consolas, monospace;
    }

    /* 顶部工具栏 */
    .toolbar {
      max-width: 1760px;
      margin: 0 auto 32px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      padding: 14px 20px;
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 16px;
      box-shadow: var(--shadow);
    }

    .toolbar-info h1 {
      font-size: 16px;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .toolbar-info p {
      font-size: 13px;
      color: var(--text-secondary);
    }

    .toolbar-actions {
      display: flex;
      gap: 10px;
    }

    .btn {
      border: 1px solid var(--card-border);
      background: var(--code-bg);
      color: var(--text-main);
      padding: 8px 14px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      transition: transform 0.15s ease, opacity 0.15s ease;
    }

    .btn:hover {
      opacity: 0.88;
      transform: translateY(-1px);
    }

    .btn-primary {
      background: var(--accent);
      color: #ffffff;
      border-color: transparent;
    }

    /* 卡片展示网格 */
    .cards-grid {
      max-width: 1760px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 28px;
    }

    /* 小红书 3:4 标准卡片容器 */
    .xhs-card {
      width: 420px;
      height: 560px;
      background-color: var(--card-bg);
      background-image:
        linear-gradient(to right, var(--grid-color) 1px, transparent 1px),
        linear-gradient(to bottom, var(--grid-color) 1px, transparent 1px);
      background-size: 24px 24px;
      border: 1px solid var(--card-border);
      border-radius: 22px;
      box-shadow: var(--shadow);
      padding: 28px 28px 22px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      position: relative;
      overflow: hidden;
      flex-shrink: 0;
    }

    /* 顶部状态栏 */
    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 12px;
      color: var(--text-muted);
      padding-bottom: 14px;
      border-bottom: 1px dashed var(--card-border);
    }

    .window-dots {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
    }
    .dot-r { background: #ff5f56; }
    .dot-y { background: #ffbd2e; }
    .dot-g { background: #27c93f; }

    .page-badge {
      padding: 3px 9px;
      border-radius: 999px;
      background: var(--code-bg);
      font-weight: 600;
      font-size: 11px;
      letter-spacing: 0.04em;
    }

    /* 卡片主体 */
    .card-body {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 16px 0;
    }

    /* 封面卡专属样式 */
    .cover-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      align-self: flex-start;
      padding: 6px 12px;
      border-radius: 999px;
      background: var(--accent-soft);
      color: var(--accent);
      font-size: 12px;
      font-weight: 700;
      margin-bottom: 20px;
    }

    .cover-title {
      font-size: 38px;
      line-height: 1.24;
      font-weight: 800;
      letter-spacing: -0.02em;
      margin-bottom: 18px;
    }

    .cover-title .highlight {
      color: var(--accent);
      position: relative;
      display: inline-block;
    }

    .cover-subtitle {
      font-size: 16px;
      line-height: 1.65;
      color: var(--text-secondary);
      margin-bottom: 26px;
    }

    .cover-preview-list {
      background: var(--code-bg);
      border: 1px solid var(--card-border);
      border-radius: 14px;
      padding: 16px 18px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .cover-preview-item {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 13.5px;
      font-weight: 600;
      color: var(--text-main);
    }

    .cover-preview-item span.num {
      font-size: 11px;
      padding: 2px 7px;
      border-radius: 6px;
      background: var(--card-bg);
      color: var(--accent);
      border: 1px solid var(--card-border);
    }

    /* 内容卡样式 */
    .habit-tag {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      align-self: flex-start;
      padding: 5px 12px;
      border-radius: 8px;
      font-size: 12px;
      font-weight: 700;
      margin-bottom: 14px;
    }

    .tag-blue { background: var(--accent-soft); color: var(--accent); }
    .tag-green { background: var(--green-soft); color: var(--green); }
    .tag-purple { background: var(--purple-soft); color: var(--purple); }

    .habit-title {
      font-size: 26px;
      line-height: 1.35;
      font-weight: 800;
      margin-bottom: 18px;
      letter-spacing: -0.01em;
    }

    .code-quote {
      background: var(--code-bg);
      border-left: 4px solid var(--accent);
      border-radius: 0 12px 12px 0;
      padding: 14px 16px;
      font-size: 14px;
      line-height: 1.65;
      color: var(--text-secondary);
      margin-bottom: 18px;
    }

    .code-quote.green-border { border-left-color: var(--green); }
    .code-quote.purple-border { border-left-color: var(--purple); }

    .compare-box {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .compare-row {
      padding: 12px 14px;
      border-radius: 12px;
      border: 1px solid var(--card-border);
      background: var(--card-bg);
    }

    .compare-label {
      font-size: 11.5px;
      font-weight: 700;
      margin-bottom: 4px;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .label-bad { color: var(--orange); }
    .label-good { color: var(--green); }

    .compare-text {
      font-size: 13.5px;
      line-height: 1.55;
      color: var(--text-secondary);
    }

    /* 底部脚注栏 */
    .card-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding-top: 14px;
      border-top: 1px dashed var(--card-border);
      font-size: 12px;
      color: var(--text-muted);
    }

    .footer-cta {
      font-weight: 600;
      color: var(--text-secondary);
    }

    /* 装饰角标 */
    .bg-number {
      position: absolute;
      right: 20px;
      top: 56px;
      font-size: 84px;
      font-weight: 900;
      line-height: 1;
      color: var(--text-main);
      opacity: 0.04;
      pointer-events: none;
      user-select: none;
    }

    /* 截图模式：隐藏顶部栏 */
    body.capture-mode .toolbar {
      display: none;
    }
    body.capture-mode {
      padding: 24px;
    }
  </style>
</head>
<body>

  <div class="toolbar">
    <div class="toolbar-info">
      <h1>小红书知识卡片预览 · 程序员防内耗的 3 个习惯</h1>
      <p>单张尺寸 420×560px（标准 3:4 比例），建议使用浏览器自带元素截图或系统区域截图导出。</p>
    </div>
    <div class="toolbar-actions">
      <button class="btn" onclick="toggleTheme()">切换 深色/浅色 主题</button>
      <button class="btn btn-primary" onclick="toggleCaptureMode()">隐藏顶部栏（按 Esc 恢复）</button>
    </div>
  </div>

  <div class="cards-grid">

    <!-- 卡片 1：封面卡 -->
    <article class="xhs-card">
      <div class="card-header">
        <div class="window-dots">
          <span class="dot dot-r"></span>
          <span class="dot dot-y"></span>
          <span class="dot dot-g"></span>
          <span class="mono" style="margin-left: 6px;">mindset.config.ts</span>
        </div>
        <span class="page-badge mono">01 / 04</span>
      </div>

      <div class="card-body">
        <div class="cover-pill mono">● ANTI-BURNOUT GUIDE</div>
        <h2 class="cover-title">
          程序员<span class="highlight">防内耗</span>的<br />3 个底层习惯
        </h2>
        <p class="cover-subtitle">
          写代码最累的往往不是工作量本身，而是“卡在完美主义里”、改完代码心里没底、以及下班后脑子还在空转。
        </p>

        <div class="cover-preview-list">
          <div class="cover-preview-item">
            <span class="num mono">01</span>
            <span>先跑通最小闭环，再追求代码洁癖</span>
          </div>
          <div class="cover-preview-item">
            <span class="num mono">02</span>
            <span>用自动化测试代替反复人工焦虑</span>
          </div>
          <div class="cover-preview-item">
            <span class="num mono">03</span>
            <span>写下明天第一行待办，切断内存泄漏</span>
          </div>
        </div>
      </div>

      <div class="card-footer">
        <span class="mono">#程序员成长 #反内耗</span>
        <span class="footer-cta">右滑查看实践指南 →</span>
      </div>
    </article>

    <!-- 卡片 2：习惯 1 -->
    <article class="xhs-card">
      <div class="bg-number mono">01</div>
      <div class="card-header">
        <div class="window-dots">
          <span class="dot dot-r"></span>
          <span class="dot dot-y"></span>
          <span class="dot dot-g"></span>
          <span class="mono" style="margin-left: 6px;">habit_01.sh</span>
        </div>
        <span class="page-badge mono">02 / 04</span>
      </div>

      <div class="card-body">
        <div class="habit-tag tag-blue mono">HABIT 01 // 破除完美主义</div>
        <h2 class="habit-title">
          先跑通最小闭环，<br />再追求代码洁癖
        </h2>

        <div class="code-quote mono">
          // 工程三部曲<br />
          1. Make it work（先跑通）<br />
          2. Make it right（再重构）<br />
          3. Make it fast（最后调优）
        </div>

        <div class="compare-box">
          <div class="compare-row">
            <div class="compare-label label-bad">✕ 内耗陷阱</div>
            <div class="compare-text">
              功能还没跑通，就陷入目录命名、过度抽象和设计模式纠结，迟迟拿不到正反馈，越写越焦虑。
            </div>
          </div>
          <div class="compare-row">
            <div class="compare-label label-good">✓ 破局动作</div>
            <div class="compare-text">
              允许第一版代码“丑一点”。先把数据流从头到尾串通，看到真实结果后，重构反而更有全局视角。
            </div>
          </div>
        </div>
      </div>

      <div class="card-footer">
        <span class="mono">Done &gt; Perfect</span>
        <span class="footer-cta">下一条：告别发布焦虑 →</span>
      </div>
    </article>

    <!-- 卡片 3：习惯 2 -->
    <article class="xhs-card">
      <div class="bg-number mono">02</div>
      <div class="card-header">
        <div class="window-dots">
          <span class="dot dot-r"></span>
          <span class="dot dot-y"></span>
          <span class="dot dot-g"></span>
          <span class="mono" style="margin-left: 6px;">habit_02.test.ts</span>
        </div>
        <span class="page-badge mono">03 / 04</span>
      </div>

      <div class="card-body">
        <div class="habit-tag tag-green mono">HABIT 02 // 确定性安全感</div>
        <h2 class="habit-title">
          用自动化测试代替<br />反复人工焦虑
        </h2>

        <div class="code-quote green-border mono">
          ✓ 124 tests passed (0.82s)<br />
          // 绿灯亮起，心理负担瞬间清零
        </div>

        <div class="compare-box">
          <div class="compare-row">
            <div class="compare-label label-bad">✕ 内耗陷阱</div>
            <div class="compare-text">
              每次改完老逻辑都心惊胆战，全靠手动点一遍，生怕漏测边界条件导致线上背锅，上线前反复怀疑自己。
            </div>
          </div>
          <div class="compare-row">
            <div class="compare-label label-good">✓ 破局动作</div>
            <div class="compare-text">
              给核心路径和高频 Bug 补上单测或集成测试。把“我觉得没问题”变成“机器验证全通过”，把精力留给创造。
            </div>
          </div>
        </div>
      </div>

      <div class="card-footer">
        <span class="mono">Trust Tests, Not Memory</span>
        <span class="footer-cta">下一条：下班断舍离 →</span>
      </div>
    </article>

    <!-- 卡片 4：习惯 3 -->
    <article class="xhs-card">
      <div class="bg-number mono">03</div>
      <div class="card-header">
        <div class="window-dots">
          <span class="dot dot-r"></span>
          <span class="dot dot-y"></span>
          <span class="dot dot-g"></span>
          <span class="mono" style="margin-left: 6px;">shutdown.md</span>
        </div>
        <span class="page-badge mono">04 / 04</span>
      </div>

      <div class="card-body">
        <div class="habit-tag tag-purple mono">HABIT 03 // 卸载上下文</div>
        <h2 class="habit-title">
          下班前写下明天第一行待办，<br />切断内存泄漏
        </h2>

        <div class="code-quote purple-border mono">
          // 下班前 3 分钟执行：<br />
          TODO(tomorrow): 检查 auth.ts 第 42 行 token 刷新逻辑
        </div>

        <div class="compare-box">
          <div class="compare-row">
            <div class="compare-label label-bad">✕ 精神内存泄漏</div>
            <div class="compare-text">
              合上电脑了，大脑后台还在持续挂起“明天要接着改哪、刚才那个 Bug 怎么回事”，导致休息质量极差。
            </div>
          </div>
          <div class="compare-row">
            <div class="compare-label label-good">✓ 显式释放内存</div>
            <div class="compare-text">
              把未完事项外化到纸上或待办里，给大脑发送明确的“已安全保存”信号；第二天还能 10 秒进入心流。
            </div>
          </div>
        </div>
      </div>

      <div class="card-footer">
        <span class="mono">gc() // 准时下班，好好生活</span>
        <span class="footer-cta">点赞收藏 · 随时复盘 ★</span>
      </div>
    </article>

  </div>

  <script>
    function toggleTheme() {
      document.body.classList.toggle('dark');
    }

    function toggleCaptureMode() {
      document.body.classList.toggle('capture-mode');
    }

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && document.body.classList.contains('capture-mode')) {
        document.body.classList.remove('capture-mode');
      }
    });
  </script>
</body>
</html>
```

---

### 高清导出建议（发小红书不糊）
1. 在 Chrome 中打开保存好的 HTML 文件，按 `F12`（或 `Cmd + Option + I`）打开开发者工具。
2. 点击页面右上角「**隐藏顶部栏**」按钮，进入纯净预览视图。
3. 使用开发者工具左上角的 **选择元素工具** 选中单个 `<article class="xhs-card">`，按 `Cmd + Shift + P`（Windows 为 `Ctrl + Shift + P`），输入 `Capture node screenshot` 回车，即可直接导出 **高清无边框单张卡片 PNG**（如果把浏览器缩放调成 `200%` 再执行节点截图，可直接获得 `840×1120` 或更高分辨率的清晰大图）。
