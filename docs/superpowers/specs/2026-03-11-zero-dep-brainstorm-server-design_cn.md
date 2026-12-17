# 零依赖头脑风暴服务器

把头脑风暴伴侣服务器的 vendored node_modules（express、ws、chokidar——714 个受版本跟踪文件）替换为单一零依赖 `server.js`，仅使用 Node.js 内建模块。

## 动机

把 node_modules 纳入 git 仓库会带来供应链风险：冻结的依赖收不到安全补丁，714 个第三方代码文件未经审计即提交，对 vendored 代码的修改看起来像普通提交。虽然实际风险较低（仅限 localhost 的开发服务器），但消除它很直接。

## 架构

单一 `server.js` 文件（约 250–300 行），使用 `http`、`crypto`、`fs`、`path`。该文件承担两种角色：

- **直接运行**（`node server.js`）：启动 HTTP/WebSocket 服务器
- **被 require**（`require('./server.js')`）：导出 WebSocket 协议函数供单元测试

### WebSocket 协议

仅实现文本帧的 RFC 6455：

**握手：** 用 SHA-1 + RFC 6455 魔法 GUID，从客户端的 `Sec-WebSocket-Key` 计算 `Sec-WebSocket-Accept`。返回 101 Switching Protocols。

**帧解码（客户端到服务器）：** 处理三种掩码长度编码：
- 小：载荷 < 126 字节
- 中：126–65535 字节（16 位扩展长度）
- 大：> 65535 字节（64 位扩展长度）

用 4 字节掩码密钥对载荷做 XOR 去掩码。返回 `{ opcode, payload, bytesConsumed }`；缓冲区不完整时返回 `null`。拒绝未掩码帧。

**帧编码（服务器到客户端）：** 无掩码帧，同样三种长度编码。

**处理的操作码：** TEXT（0x01）、CLOSE（0x08）、PING（0x09）、PONG（0x0A）。未识别操作码返回状态 1003（Unsupported Data）的关闭帧。

**刻意不实现：** 二进制帧、分片消息、扩展（permessage-deflate）、子协议。localhost 客户端之间的小型 JSON 文本消息用不到这些。扩展和子协议在握手阶段协商——不主动声明即永不启用。

**缓冲区累积：** 每个连接维护一个缓冲区。收到 `data` 时追加，并循环 `decodeFrame`，直到返回 null 或缓冲区为空。

### HTTP 服务器

三条路由：

1. **`GET /`**——按 mtime 提供屏幕目录中最新的 `.html`。识别完整文档与片段，把片段包入帧模板，注入 helper.js。返回 `text/html`。无 `.html` 文件时，提供硬编码等待页（“等待 Claude 推送屏幕……”），同样注入 helper.js。
2. **`GET /files/*`**——从屏幕目录提供静态文件，MIME 类型来自硬编码扩展名映射（html、css、js、png、jpg、gif、svg、json）。未找到返回 404。
3. **其他所有路径**——404。

WebSocket 升级通过 HTTP 服务器的 `'upgrade'` 事件处理，与请求处理器分离。

### 配置

环境变量（全部可选）：

- `BRAINSTORM_PORT`——绑定端口（默认：49152–65535 随机高端口）
- `BRAINSTORM_HOST`——绑定网卡（默认：`127.0.0.1`）
- `BRAINSTORM_URL_HOST`——启动 JSON 中 URL 使用的主机名（主机为 `127.0.0.1` 时默认 `localhost`，否则与主机相同）
- `BRAINSTORM_DIR`——屏幕目录路径（默认：`/tmp/brainstorm`）

### 启动序列

1. 若 `SCREEN_DIR` 不存在则创建（`mkdirSync` 递归）
2. 从 `__dirname` 加载帧模板和 helper.js
3. 在配置的主机/端口上启动 HTTP 服务器
4. 对 `SCREEN_DIR` 启动 `fs.watch`
5. 监听成功后，向 stdout 记录 `server-started` JSON：`{ type, port, host, url_host, url, screen_dir }`
6. 把同一 JSON 写入 `SCREEN_DIR/.server-info`，使 stdout 被隐藏（后台执行）时代理仍能找到连接信息

### 应用层 WebSocket 消息

收到来自客户端的 TEXT 帧时：

1. 解析为 JSON。解析失败则记录到 stderr 并继续。
2. 以 `{ source: 'user-event', ...event }` 记录到 stdout。
3. 若事件含 `choice` 属性，把该 JSON 追加到 `SCREEN_DIR/.events`（每行一个事件）。

### 文件监视

`fs.watch(SCREEN_DIR)` 取代 chokidar。HTML 文件事件时：

- 新文件（已存在文件的 `rename` 事件）：若存在 `.events` 文件则删除（`unlinkSync`），向 stdout 记录 `screen-added` JSON
- 文件变更（`change` 事件）：向 stdout 记录 `screen-updated` JSON（**不要**清空 `.events`）
- 两种事件：向所有已连接 WebSocket 客户端发送 `{ type: 'reload' }`

按文件名做约 100ms 超时防抖，防止重复事件（macOS 和 Linux 上常见）。

### 错误处理

- WebSocket 客户端发来格式错误的 JSON：记录到 stderr，继续
- 未处理操作码：以状态 1003 关闭
- 客户端断开：从广播集合移除
- `fs.watch` 错误：记录到 stderr，继续
- 无优雅关闭逻辑——shell 脚本通过 SIGTERM 处理进程生命周期

## 改动对照

| 此前 | 此后 |
|---|---|
| `index.js` + `package.json` + `package-lock.json` + 714 个 `node_modules` 文件 | `server.js`（单文件） |
| express、ws、chokidar 依赖 | 无 |
| 无静态文件服务 | `/files/*` 从屏幕目录提供 |

## 保持不变

- `helper.js`——无改动
- `frame-template.html`——无改动
- `start-server.sh`——一行更新：`index.js` 改为 `server.js`
- `stop-server.sh`——无改动
- `visual-companion.md`——无改动
- 所有既有服务器行为和外部契约

## 平台兼容性

- `server.js` 仅使用跨平台 Node 内建模块
- `fs.watch` 在 macOS、Linux、Windows 的单一扁平目录上可靠
- shell 脚本需要 bash（Windows 上为 Git Bash，Claude Code 已要求）

## 测试

**单元测试**（`ws-protocol.test.js`）：通过 require `server.js` 导出，直接测试 WebSocket 帧编码/解码、握手计算和协议边界情况。

**集成测试**（`server.test.js`）：测试完整服务器行为——HTTP 服务、WebSocket 通信、文件监视、头脑风暴工作流。使用 `ws` npm 包作为仅测试用客户端依赖（不交付给最终用户）。
