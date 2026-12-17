# 可视化头脑风暴重构：浏览器展示、终端命令

**日期：** 2026-02-19
**状态：** 已批准
**范围：** `lib/brainstorm-server/`、`skills/brainstorming/visual-companion.md`、`tests/brainstorm-server/`

## 问题

可视化头脑风暴期间，Claude 把 `wait-for-feedback.sh` 作为后台任务运行，并阻塞在 `TaskOutput(block=true, timeout=600s)`。这会完全占用 TUI——可视化头脑风暴运行期间，用户无法向 Claude 输入。浏览器成了唯一输入通道。

Claude Code 的执行模型是回合制的。Claude 无法在单个回合内同时监听两个通道。阻塞式 `TaskOutput` 模式用错了原语——它模拟了平台并不支持的事件驱动行为。

## 设计

### 核心模型

**浏览器 = 交互式展示。** 展示样机，让用户点击选择选项。选择记录在服务器端。

**终端 = 对话通道。** 始终不阻塞、始终可用。用户在这里与 Claude 交流。

### 循环

1. Claude 把 HTML 文件写入会话目录
2. 服务器通过 chokidar 检测到，向浏览器推送 WebSocket 重载（不变）
3. Claude 结束回合——告知用户查看浏览器，并在终端回复
4. 用户看浏览器，可选点击选项，然后在终端输入反馈
5. 下一回合，Claude 读取 `$SCREEN_DIR/.events` 获取浏览器交互流（点击、选择），与终端文本合并
6. 迭代或推进

无后台任务。无 `TaskOutput` 阻塞。无轮询脚本。

### 关键删除：`wait-for-feedback.sh`

整体删除。它的作用是桥接“服务器把事件记录到 stdout”和“Claude 需要收到这些事件”。`.events` 文件取代了它——服务器直接写入用户交互事件，Claude 用平台提供的任何文件读取机制读取。

### 关键新增：`.events` 文件（按屏幕的事件流）

服务器把所有用户交互事件写入 `$SCREEN_DIR/.events`，每行一个 JSON 对象。这为 Claude 提供当前屏幕的完整交互流——不只是最终选择，还有用户的探索路径（先点 A，再点 B，最后定在 C）。

用户浏览选项后的内容示例：

```jsonl
{"type":"click","choice":"a","text":"Option A - Preset-First Wizard","timestamp":1706000101}
{"type":"click","choice":"c","text":"Option C - Manual Config","timestamp":1706000108}
{"type":"click","choice":"b","text":"Option B - Hybrid Approach","timestamp":1706000115}
```

- 单个屏幕内只追加。每个用户事件作为新行追加。
- 当 chokidar 检测到新 HTML 文件（推送新屏幕）时，清空（删除）该文件，防止陈旧事件带入下一轮。
- Claude 读取时若文件不存在，说明未发生浏览器交互——Claude 只使用终端文本。
- 文件仅含用户事件（`click` 等），不含服务器生命周期事件（`server-started`、`screen-added`）。保持文件小而聚焦。
- Claude 可读完整流以理解用户的探索模式，或只看最后一个 `choice` 事件获取最终选择。

## 按文件改动

### `index.js`（服务器）

**A. 把用户事件写入 `.events` 文件。**

在 WebSocket `message` 处理器中，向 stdout 记录事件之后：通过 `fs.appendFileSync` 把事件作为 JSON 行追加到 `$SCREEN_DIR/.events`。仅写入用户交互事件（带 `source: 'user-event'` 的事件），不写服务器生命周期事件。

**B. 新屏幕出现时清空 `.events`。**

在 chokidar `add` 处理器（检测到新 `.html` 文件）中，若 `$SCREEN_DIR/.events` 存在则删除。这是明确的“新屏幕”信号——比在每次重载都会触发的 GET `/` 上清空更可靠。

**C. 替换 `wrapInFrame` 内容注入。**

当前正则以 `<div class="feedback-footer">` 为锚点，该锚点将被移除。改为注释占位符：移除 `#claude-content` 内既有默认内容（`<h2>Visual Brainstorming</h2>` 和副标题段落），替换为单个 `<!-- CONTENT -->` 标记。内容注入改为 `frameTemplate.replace('<!-- CONTENT -->', content)`。更简单，模板格式变化时也不会失效。

### `frame-template.html`（UI 框架）

**移除：**
- `feedback-footer` div（textarea、发送按钮、标签、`.feedback-row`）
- 相关 CSS（`.feedback-footer`、`.feedback-footer label`、`.feedback-row` 及其内部 textarea 和按钮样式）

**新增：**
- `#claude-content` 内的 `<!-- CONTENT -->` 占位符，替换默认文本
- 原页脚位置的选择指示栏，两种状态：
  - 默认：“先点击上方选项，再回到终端”
  - 选择后：“已选中选项 B——回到终端继续”
- 指示栏 CSS（低调，视觉权重与既有标题相近）

**保持不变：**
- 带“Brainstorm Companion”标题和连接状态的标题栏
- `.main` 包装器和 `#claude-content` 容器
- 所有组件 CSS（`.options`、`.cards`、`.mockup`、`.split`、`.pros-cons`、占位符、mock 元素）
- 暗色/亮色主题变量和媒体查询

### `helper.js`（客户端脚本）

**移除：**
- `sendToClaude()` 函数和“Sent to Claude”页面接管
- `window.send()` 函数（与已移除的 Send 按钮绑定）
- 表单提交处理器——没有反馈 textarea 后无用途，只增加日志噪音
- 输入变更处理器——同理
- `pageshow` 事件监听器（原为修复 textarea 持久化而加——已无 textarea）

**保留：**
- WebSocket 连接、重连逻辑、事件队列
- 重载处理器（服务器推送时 `window.location.reload()`）
- 选择高亮的 `window.toggleSelect()`
- `window.selectedChoice` 跟踪
- `window.brainstorm.send()` 和 `window.brainstorm.choice()`——与已移除的 `window.send()` 不同。它们调用 `sendEvent`，经 WebSocket 记录到服务器。对自定义完整文档页面有用。

**收窄：**
- 点击处理器：仅捕获 `[data-choice]` 点击，不再捕获所有按钮/链接。宽泛捕获在浏览器作为反馈通道时需要；现在只用于选择跟踪。

**新增：**
- `data-choice` 点击时，更新选择指示栏文本，显示选中的是哪个选项。

**从 `window.brainstorm` API 移除：**
- `brainstorm.sendToClaude`——已不存在

### `visual-companion.md`（技能说明）

**重写“The Loop”小节**为上述非阻塞流程。移除所有对以下内容的引用：
- `wait-for-feedback.sh`
- `TaskOutput` 阻塞
- 超时/重试逻辑（600 秒超时、30 分钟上限）
- 描述 `send-to-claude` JSON 的“User Feedback Format”小节

**替换为：**
- 新循环（写 HTML → 结束回合 → 用户在终端回复 → 读取 `.events` → 迭代）
- `.events` 文件格式文档
- 指引：终端消息是主要反馈；`.events` 提供完整浏览器交互流作为补充上下文

**保留：**
- 服务器启动/关闭说明
- 内容片段 vs 完整文档指引
- CSS 类参考和可用组件
- 设计技巧（按问题规模匹配保真度、每屏 2–4 个选项等）

### `wait-for-feedback.sh`

**整体删除。**

### `tests/brainstorm-server/server.test.js`

需要更新的测试：
- 断言片段响应中存在 `feedback-footer` 的测试——改为断言选择指示栏或 `<!-- CONTENT -->` 替换
- 断言 `helper.js` 含 `send` 的测试——改为反映收窄后的 API
- 断言 `sendToClaude` CSS 变量用法的测试——移除（函数已不存在）

## 平台兼容性

服务器代码（`index.js`、`helper.js`、`frame-template.html`）完全平台无关——纯 Node.js 和浏览器 JavaScript。无 Claude Code 专属引用。已在 Codex 上通过后台终端交互验证可用。

技能说明（`visual-companion.md`）是平台适配层。各平台的 Claude 用自己的工具启动服务器、读取 `.events` 等。非阻塞模型天然跨平台，因为它不依赖任何平台专属阻塞原语。

## 带来的能力

- 可视化头脑风暴期间 TUI 始终响应
- 混合输入——浏览器点击 + 终端输入，自然合并
- 优雅降级——浏览器不可用或用户未打开？终端仍可工作
- 架构更简单——无后台任务、无轮询脚本、无超时管理
- 跨平台——同一服务器代码适用于 Claude Code、Codex 和未来任何平台

## 放弃的内容

- 纯浏览器反馈工作流——用户必须回到终端才能继续。选择指示栏引导用户，但相比旧的点击 Send 等待流程多了一步。
- 来自浏览器的内联文本反馈——textarea 已移除。所有文本反馈走终端。这是有意为之——终端比框架内的小 textarea 更适合文本输入。
- 浏览器 Send 后的即时响应——旧系统在用户点击 Send 时 Claude 立即响应。现在用户切换到终端之间有一段间隔。实际只是几秒，且用户可在终端消息中补充上下文。
