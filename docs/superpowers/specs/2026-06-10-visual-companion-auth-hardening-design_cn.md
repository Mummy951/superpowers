# 可视化伴随应用鉴权加固设计

**日期：** 2026-06-10
**状态：** 草稿，待 Drew 审查

## 目标

修复 PR #1720 头脑风暴可视化伴随应用中发现的安全和可靠性缺口，不改变伴随应用核心工作流，也不新增运行时依赖。

修复必须测试先行，并留下清晰的自动化证据证明：

- 跨源浏览器标签页无法借助 cookie 注入伴随应用事件
- 重启重连有效，不只依赖浏览器 cookie 行为
- 引导程序完成后，bearer key 不再留在可见 URL 中
- `/files/*` 不能提供内容目录之外的文件
- 未来同源的第三方打包 UI 库仍可工作

## 威胁模型

伴随应用为单次头脑风暴会话提供代理生成的本地 UI。重要资产：

- 伴随应用提供的屏幕内容
- 会话密钥
- `state/events`，代理将其作为用户反馈读取
- 伴随会话目录下的本地文件

范围内攻击者：

- 另一 `localhost` 端口上的恶意浏览器标签页
- 能向伴随应用发请求、但不应能以伴随应用 UI 身份鉴权的浏览器页面
- 服务器绑定到非回环接口时的直连远程客户端
- 通过 URL 历史、referrer 或已提交本地状态的意外泄漏
- 逃逸 `/files/*` 的内容目录符号链接或路径技巧

本次修复范围外：

- 代理撰写的恶意屏幕 HTML
- 伴随屏幕加载的恶意同源第三方打包 JavaScript

此范围外边界是有意为之。伴随屏幕是代理 UI 表面的一部分。它们如今可用内联脚本，未来可能用 Alpine、Three.js 等同源第三方库。防范恶意屏幕 HTML 需要更大的沙箱 iframe 架构和窄消息桥；不在本 PR 加固范围内。

## 现有失败

自动化和有头浏览器测试在 PR 分支发现以下失败：

1. 跨源 localhost 页面可在真实伴随页面设置 cookie 后，打开经 cookie 鉴权的 WebSocket，并把攻击者控制的选择写入 `state/events`。
2. `/files/*` 提供指向 `content/` 之外的符号链接，包括指向含带密钥 URL 的 `state/server-info` 的符号链接。
3. 会话密钥留在实际屏幕页面的 URL 中，同源屏幕 JavaScript 和意外 referrer/历史都能看到。
4. 辅助脚本以无密钥 `ws://host` URL 重连。在有头 Chrome 中，同端口/同 token 重启后，浏览器不再向重启后的服务器提交 cookie，打开的标签页卡在墓碑页，直到手动刷新。
5. Shell lint 和生命周期测试需清理，使测试通过在 Codex 中稳定。

## 设计

### 1. 引导密钥加载

`GET /?key=<token>` 变为引导程序响应，而非屏幕响应。

密钥有效时，服务器：

1. 按现状设置 HttpOnly 会话 cookie
2. 返回一个小型 HTML 引导页面
3. 引导页面把密钥存入标签页作用域的 `sessionStorage`
4. 引导页面用 `location.replace('/')` 导航到 `/`

此后，可见屏幕 URL 为裸 `/`，而非 `/?key=...`。

带有效 cookie 的 `GET /` 提供当前屏幕。无有效 cookie 的 `GET /` 仍返回友好 403 页面。`GET /?key=<wrong>` 返回 403。

为何用 `sessionStorage`：辅助脚本需要能跨同端口重启存活、且不只依赖 cookie 行为的重连凭证。屏幕 HTML 是受信同源 UI，因此在此威胁模型下把密钥存入标签页作用域存储是可接受的。比把密钥留在地址栏、历史和 referrer 表面实质更好。

### 2. WebSocket 同源强制

WebSocket 升级必须通过两项检查：

1. 有效会话鉴权（查询密钥或 cookie）
2. 若存在 `Origin` 头，必须匹配请求目标源

源检查应比较：

```text
Origin === "http://" + req.headers.host
```

浏览器攻击者页面示例：

```text
Origin: http://localhost:9999
Host: localhost:58088
```

即使浏览器发送伴随 cookie，也必须拒绝。

合法伴随页面示例：

```text
Origin: http://localhost:58088
Host: localhost:58088
```

密钥或 cookie 有效时应接受。

直连非浏览器客户端可省略 `Origin`；仍需会话密钥。

### 3. 辅助脚本重连凭证

`helper.js` 应从 `sessionStorage` 读取标签页作用域密钥，并追加到 WebSocket URL：

```text
ws://<host>/?key=<stored-key>
```

若无存储密钥，辅助脚本回退到当前仅 cookie 的 `ws://<host>` 行为。这为已加载、有有效 cookie 但无存储条目的页面保留兼容性。

### 4. `/files/*` 路径范围约束

文件服务器应继续拒绝空名和点文件。还必须确保文件是 `CONTENT_DIR` 内的真实常规文件。

以 realpath 路径范围约束为边界：

- 计算 `realContentDir = fs.realpathSync(CONTENT_DIR)`
- 计算 `realFilePath = fs.realpathSync(filePath)`
- 仅当 `realFilePath` 是 `realContentDir` 的后代时才提供
- 符号链接和内容目录之外的任何内容以 404 拒绝

服务器应继续用 `path.basename`，因此嵌套路径仍不支持。

### 5. 减少泄漏的响应头

添加保守响应头，不阻断内联脚本或未来同源第三方打包库：

```text
Referrer-Policy: no-referrer
Cache-Control: no-store
X-Frame-Options: DENY
Content-Security-Policy: frame-ancestors 'none'
Cross-Origin-Resource-Policy: same-origin
```

本轮不添加限制性 `script-src` CSP。伴随应用当前注入内联辅助 JavaScript，未来屏幕可能加载同源第三方打包库。

### 6. Gitignore 持久会话状态

向仓库根 `.gitignore` 添加 `.superpowers/`，使持久化伴随状态和 `.last-token` 在使用 `--project-dir` 时不被意外提交。

### 7. 测试稳定性与 Lint

清理涉及的启停脚本中的 shell lint 警告。

更新调用 `start-server.sh --idle-timeout-minutes` 的生命周期测试，使其在 Codex 的 `CODEX_CI` 前台自动检测下不会挂起。测试预期脚本返回启动 JSON 时，应以 `--background` 强制后台模式。

## 测试策略

所有行为改动应 TDD：

1. 写失败的聚焦测试
2. 运行并确认因预期原因失败
3. 实现最小修复
4. 重跑聚焦测试
5. 重跑完整 brainstorm-server 套件

必需的聚焦回归：

- 有效密钥 `/` 返回引导程序，非屏幕内容
- 引导程序把密钥存入 `sessionStorage` 并剥离 URL
- 仅 cookie 的 `/` 仍提供屏幕内容
- 辅助脚本对 WebSocket URL 使用 `sessionStorage` 密钥
- 同源 cookie WebSocket 打开
- 跨源 cookie WebSocket 被拒绝且不写事件
- 无 `Origin` 时直连密钥 WebSocket 仍可打开
- `content/` 下指向 `state/server-info` 的符号链接返回 404
- 普通 HTML、引导程序、403 和文件响应上存在安全响应头
- 同端口/同 token 重启可用存储密钥鉴权重连
- 涉及的 shell 脚本通过 shell lint
- 生命周期套件在 Codex 下不挂起

## 验收标准

- `cd tests/brainstorm-server && npm test` 反复通过，不挂起。
- 先前从另一 localhost 源写入 `attacker-injected` 的安全探针现在无法打开 WebSocket，`state/events` 保持不变。
- 指向 `server-info` 的符号链接探针返回 404。
- 有头或无头浏览器密钥加载结束于裸 `/` URL，状态指示牌到达 Connected。
- 同端口/同 token 重启自动重连，无需手动刷新。
- 涉及的 shell 脚本通过 `scripts/lint-shell.sh`。

## 延后工作

若项目日后需把屏幕 HTML 视为不可信，另行设计沙箱 iframe 架构。那应把生成屏幕隔离在独立源或沙箱帧上，仅暴露窄 `postMessage` 桥供用户选择。不要并入本修复。
