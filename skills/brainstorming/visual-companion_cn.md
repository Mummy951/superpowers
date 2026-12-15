# 可视化辅助工具指南

基于浏览器的可视化头脑风暴辅助工具，用于展示原型稿、图示与备选项。

## 何时使用

逐题判断，而非按整场会话判断。判断标准：**用户看见它是否比阅读它理解得更好？**

**使用浏览器**：内容本身具有视觉性时：

- **UI 原型稿** —— 线框图、布局、导航结构、组件设计
- **架构图示** —— 系统组件、数据流、关系图
- **并排视觉对比** —— 对比两种布局、两套配色、两个设计方向
- **设计打磨** —— 问题关乎观感、间距、视觉层级时
- **空间关系** —— 状态机、流程图、以图示呈现的实体关系

**使用终端**：内容为文本或表格时：

- **需求与范围问题** —— "what does X mean?"、"which features are in scope?"
- **概念性 A/B/C 选择** —— 在以文字描述的方案之间做选择
- **取舍清单** —— 优缺点、对比表
- **技术决策** —— API 设计、数据建模、架构方案选择
- **澄清问题** —— 答案是文字而非视觉偏好的任何问题

围绕 UI 主题的问题并不自动等同于可视化问题。"What kind of wizard do you want?" 属于概念问题——使用终端。"Which of these wizard layouts feels right?" 属于可视化问题——使用浏览器。

## 工作原理

服务器监视一个目录中的 HTML 文件，并将最新的一份提供给浏览器。你把 HTML 内容写入 `screen_dir`，用户在浏览器中查看并可点击选择。选择结果记录到 `state_dir/events`，供你在下一轮读取。

**内容片段与完整文档：** 若 HTML 文件以 `<!DOCTYPE` 或 `<html` 开头，服务器按原样提供（仅注入辅助脚本）。否则，服务器会自动把内容包进框架模板——加入页头、CSS 主题、连接状态及全部交互基础设施。**默认编写内容片段。** 仅当需要对页面完全控制时才编写完整文档。

## 启动会话

```bash
# 在用户同意使用本辅助工具之后再启动。--open 会在首个屏幕出现时自动打开浏览器；
# --project-dir 持久保存原型稿，并支持同端口重启。
bash scripts/start-server.sh --project-dir /path/to/project --open

# 返回：{"type":"server-started","port":52341,
#        "url":"http://localhost:52341/?key=ab12…",
#        "screen_dir":"/path/to/project/.superpowers/brainstorm/12345-1706000000/content",
#        "state_dir":"/path/to/project/.superpowers/brainstorm/12345-1706000000/state"}
```

从返回结果中保存 `screen_dir` 与 `state_dir`。使用 `--open` 时，推送首个屏幕后浏览器会自行打开——无需请用户手动打开，但仍应把 URL 一并告知作为备用（无头/远程环境不会自动打开）。

**URL 中包含会话密钥（`?key=…`）。** 服务器会拒绝任何未携带
该密钥的请求，因此务必把 `url` 字段中的**完整** URL 给用户——
不要去掉查询字符串，也不要只给一个裸 `http://host:port`。该
密钥管控 HTTP 与 WebSocket 访问，避免无关浏览器标签页或网络上的
其他机器读取屏幕内容或注入事件。首次加载后，浏览器通过 cookie
记住密钥，因此刷新页面与 `/files/*` 资源无需
重复携带密钥。

**查找连接信息：** 服务器把启动 JSON 写入 `$STATE_DIR/server-info`。若以后台方式启动服务器且未捕获 stdout，读取该文件获取 URL 与端口。使用 `--project-dir` 时，在 `<project>/.superpowers/brainstorm/` 下查找会话目录。

**注意：** 把项目根目录作为 `--project-dir` 传入，使原型稿持久保存在 `.superpowers/brainstorm/` 中，在服务器重启后仍然保留。不传该参数时，文件进入 `/tmp` 并会被清理。若 `.gitignore` 中尚未包含 `.superpowers/`，提醒用户添加。

**按平台启动服务器：**

**Claude Code:**
```bash
# 默认模式即可——脚本自行将服务器转入后台。
bash scripts/start-server.sh --project-dir /path/to/project --open
```

在 Windows 上，脚本会自动检测并切换到前台模式（会阻塞工具调用）。在 Bash 工具调用中设置 `run_in_background: true`，使服务器在对话轮次之间持续存活，然后在下一轮读取 `$STATE_DIR/server-info` 获取 URL 与端口。

**Codex:**
```bash
# Codex 会回收后台进程。脚本自动检测 CODEX_CI 并切换到前台模式。
# 正常运行即可——无需额外参数。
bash scripts/start-server.sh --project-dir /path/to/project --open
```

**Gemini CLI:**
```bash
# 使用 --foreground，并在 shell 工具调用中设置 is_background: true，
# 使进程在轮次之间持续存活
bash scripts/start-server.sh --project-dir /path/to/project --open --foreground
```

**Copilot CLI:**
```bash
# 用 Copilot CLI 的非阻塞/后台 shell 机制启动，使服务器在
# 轮次之间持续存活。保留 --foreground，由 harness 而非脚本
# 负责后台化。启动器是 .sh 脚本，因此通过 bash 调用
# （在 Windows 上，从 PowerShell 工具调用 Git Bash 的 bash.exe）。
bash scripts/start-server.sh --project-dir /path/to/project --open --foreground
```

**其他环境：** 服务器必须在对话轮次之间持续后台运行。若环境会回收脱离终端的进程，使用 `--foreground`，并通过所在平台的后台执行机制启动命令。

若浏览器无法访问该 URL（常见于远程/容器化环境），绑定非回环主机：

```bash
bash scripts/start-server.sh \
  --project-dir /path/to/project \
  --host 0.0.0.0 \
  --url-host localhost
```

使用 `--url-host` 控制返回的 URL JSON 中打印的主机名。

## 循环流程

1. **确认服务器存活**，然后**写入 HTML**：在 `screen_dir` 中新建一个文件：
   - **必要：在引用 URL 或推送屏幕之前确认服务器存活。** 检查 `$STATE_DIR/server-info` 存在、且 `$STATE_DIR/server-stopped` 不存在。若服务器已关闭，用 `start-server.sh` 按**相同的 `--project-dir`** 重启——它会复用同一端口，因此用户打开的标签页会自行重连（服务器下线期间显示 "paused" 遮罩），无需发送新 URL。服务器空闲 4 小时后自动退出（可用 `--idle-timeout-minutes` 配置）。
   - 使用语义化文件名：`platform.html`、`visual-style.html`、`layout.html`
   - **绝不复用文件名**——每个屏幕都使用全新文件
   - 使用文件创建工具——**绝不使用 cat/heredoc**（会向终端灌入冗余内容）
   - 服务器自动提供最新文件

2. **告知用户预期内容并结束本轮：**
   - 提醒 URL（每一步都要，不仅是第一步）
   - 用简短文字概括屏幕内容（例如 "Showing 3 layout options for the homepage"）
   - 请他们在终端回复："Take a look and let me know what you think. Click to select an option if you'd like."

3. **下一轮**——在用户于终端回复之后：
   - 若 `$STATE_DIR/events` 存在则读取——其中以 JSON 行记录用户的浏览器交互（点击、选择）
   - 与用户的终端文字合并，形成完整判断
   - 终端消息是主要反馈；`state_dir/events` 提供结构化交互数据

4. **迭代或推进**——若反馈改变当前屏幕，写入新文件（例如 `layout-v2.html`）。当前步骤得到确认后，才进入下一个问题。

5. **回到终端时卸载屏幕**——下一步无需浏览器时（例如澄清问题、取舍讨论），推送一个等待屏幕以清除旧内容：

   ```html
   <!-- 文件名：waiting.html（或 waiting-2.html 等） -->
   <div style="display:flex;align-items:center;justify-content:center;min-height:60vh">
     <p class="subtitle">正在终端中继续……</p>
   </div>
   ```

   这避免用户在对话已经推进后仍盯着已解决的备选项。下一个可视化问题出现时，照常推送新的内容文件。

6. 重复直至完成。

## 编写内容片段

只编写放入页面内部的内容。服务器会自动将其包进框架模板（页头、主题 CSS、连接状态及全部交互基础设施）。

**最小示例：**

```html
<h2>哪种布局更合适？</h2>
<p class="subtitle">考虑可读性与视觉层级</p>

<div class="options">
  <div class="option" data-choice="a" onclick="toggleSelect(this)">
    <div class="letter">A</div>
    <div class="content">
      <h3>单栏</h3>
      <p>简洁、聚焦的阅读体验</p>
    </div>
  </div>
  <div class="option" data-choice="b" onclick="toggleSelect(this)">
    <div class="letter">B</div>
    <div class="content">
      <h3>双栏</h3>
      <p>侧边导航搭配主内容区</p>
    </div>
  </div>
</div>
```

就这些。无需 `<html>`、CSS 或 `<script>` 标签，全部由服务器提供。

## 可用 CSS 类

框架模板为内容提供以下 CSS 类：

### 备选项（A/B/C 选择）

```html
<div class="options">
  <div class="option" data-choice="a" onclick="toggleSelect(this)">
    <div class="letter">A</div>
    <div class="content">
      <h3>标题</h3>
      <p>描述</p>
    </div>
  </div>
</div>
```

**多选：** 在容器上添加 `data-multiselect`，允许用户选择多个备选项。每次点击切换该项的选中样式。

```html
<div class="options" data-multiselect>
  <!-- 备选项标记同上——用户可多选/取消选择 -->
</div>
```

### 卡片（可视化设计）

```html
<div class="cards">
  <div class="card" data-choice="design1" onclick="toggleSelect(this)">
    <div class="card-image"><!-- 原型稿内容 --></div>
    <div class="card-body">
      <h3>名称</h3>
      <p>描述</p>
    </div>
  </div>
</div>
```

### 原型稿容器

```html
<div class="mockup">
  <div class="mockup-header">预览：仪表盘布局</div>
  <div class="mockup-body"><!-- 你的原型稿 HTML --></div>
</div>
```

### 分屏视图（并排）

```html
<div class="split">
  <div class="mockup"><!-- 左 --></div>
  <div class="mockup"><!-- 右 --></div>
</div>
```

### 优缺点

```html
<div class="pros-cons">
  <div class="pros"><h4>优点</h4><ul><li>益处</li></ul></div>
  <div class="cons"><h4>缺点</h4><ul><li>不足</li></ul></div>
</div>
```

### 模拟元素（线框图构件）

```html
<div class="mock-nav">Logo | 首页 | 关于 | 联系</div>
<div style="display: flex;">
  <div class="mock-sidebar">导航</div>
  <div class="mock-content">主内容区</div>
</div>
<button class="mock-button">操作按钮</button>
<input class="mock-input" placeholder="输入框">
<div class="placeholder">占位区域</div>
```

### 排版与分区

- `h2` —— 页面标题
- `h3` —— 分区标题
- `.subtitle` —— 标题下方的辅助文字
- `.section` —— 带底边距的内容块
- `.label` —— 小号大写标签文字

## 浏览器事件格式

用户在浏览器中点击备选项时，交互记录到 `$STATE_DIR/events`（每行一个 JSON 对象）。推送新屏幕时，该文件自动清空。

```jsonl
{"type":"click","choice":"a","text":"Option A - Simple Layout","timestamp":1706000101}
{"type":"click","choice":"c","text":"Option C - Complex Grid","timestamp":1706000108}
{"type":"click","choice":"b","text":"Option B - Hybrid","timestamp":1706000115}
```

完整事件流展示用户的探索路径——在最终确定前可能点击多个备选项。最后一个 `choice` 事件通常是最终选择，但点击模式也可能透露出犹豫或值得询问的偏好。

若 `$STATE_DIR/events` 不存在，说明用户未与浏览器交互——只使用其终端文字。

## 设计要点

- **按问题匹配保真度**——布局问题用线框图，打磨问题用高保真效果
- **每页说明问题**——用 "Which layout feels more professional?"，而不只是 "Pick one"
- **先迭代再推进**——若反馈改变当前屏幕，写出新版本
- 每个屏幕最多 **2–4 个备选项**
- **重要时使用真实内容**——摄影作品集使用真实图片（Unsplash）。占位内容会掩盖设计问题。
- **原型稿保持简单**——聚焦布局与结构，而非像素级精确设计

## 文件命名

- 使用语义化名称：`platform.html`、`visual-style.html`、`layout.html`
- 绝不复用文件名——每个屏幕必须是新文件
- 迭代版本：追加版本后缀，如 `layout-v2.html`、`layout-v3.html`
- 服务器按修改时间提供最新文件

## 清理

```bash
bash scripts/stop-server.sh $SESSION_DIR
```

若会话使用了 `--project-dir`，原型稿文件保留在 `.superpowers/brainstorm/` 中以备后续查阅。只有 `/tmp` 会话在停止时被删除。

## 参考

- 框架模板（CSS 参考）：`scripts/frame-template.html`
- 辅助脚本（客户端）：`scripts/helper.js`
