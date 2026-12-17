# 可视化伴随应用最终加固修复设计

**日期：** 2026-06-11
**状态：** 草稿，待 Drew 审查

## 目标

完成 PR #1720 可视化伴随应用加固一轮，使分支可交 Jesse 审查：安全行为干净、测试确定性、PR diff 只含伴随应用工作。

本修复在既有鉴权加固设计之上。不重新设计伴随应用，也不扩展功能表面。

## 背景

前一轮加固加入了带密钥会话、同源 WebSocket 检查、URL 密钥剥离、`/files/*` 路径范围约束、减泄漏响应头、IPv6 URL 格式化、Windows 生命周期覆盖和 PR 证据更新。

最终审查一轮发现五个遗留问题：

1. 根 `GET /` 屏幕选择路径仍可能提供 `content/` 下指向内容目录之外的符号链接或硬链接。
2. 首选端口被占时，回退服务器可能复用持久化的 `.last-token`，形成两个同项目、同 bearer 密钥的活跃伴随服务器。
3. 强归属证明不可用时，`stop-server.sh` 可能向无关的 `node server.cjs` 进程发信号。
4. 部分测试可能在错误的回退进程上通过、失败时泄漏后台进程，或在类 Windows 主机上假设符号链接支持。
5. PR 当前冲突，因为分支含一个已单独处理的旧 `evals` 子模块版本提升。

## 非目标

- 本轮不加入 HTTPS 隧道或 `wss://` 源语义。
- 不实现 opt-out、自由文本或对比度辅助伴随功能。
- 不打包 Alpine、Three.js 或任何其他 JavaScript 库。
- 不尝试沙箱化代理撰写的恶意屏幕 HTML。
- 不为陈旧 stop-server PID 文件加向后兼容，除非 Drew 明确批准该权衡。

## 继承的安全不变量

本修复保留已设计并实现的鉴权加固：

- `.last-token` 和 `state/server-info` 仍是敏感的仅属主状态。
- 回退令牌可出现在启动 JSON 和 `state/server-info` 中，但不得写入 `.last-token`。
- cookie 仍按端口命名、`HttpOnly`、`SameSite=Strict`、作用域 `/`。
- WebSocket 升级仍要求有效密钥或 cookie。
- 浏览器提供 `Origin` 头时，WebSocket `Origin` 检查仍强制。
- 无 `Origin` 的直连客户端仅在携带会话密钥时允许。
- 生成的同源屏幕 JavaScript 和未来同源第三方打包库受信。沙箱化恶意屏幕 HTML 仍延后。

## 设计

### 1. 基于当前 `dev` 变基

实现工作前，把 `brainstorming-companion` 变基到当前 `origin/dev`。通过取 `dev` 解决 `evals` 子模块冲突。

变基后：

- `evals` 不得出现在 PR diff 中。
- PR #1720 仍可提及在别处跑过的评测证据，但必须包含确切外部证据：评测仓库提交、场景路径、命令、结果产物路径或 id、RED/GREEN 结果。
- PR 正文不得暗示 evals 子模块提升是本 PR 一部分。
- 任何暗示包含子模块提升的早期 PR 正文文本或评论，必须被最终 PR 正文证据取代。

### 2. 根屏幕路径范围约束

根屏幕路由必须使用与 `/files/*` 相同的路径范围约束边界。

`getNewestScreen()` 应忽略未通过"内容目录内常规文件"守卫的任何 `.html` 候选。该守卫必须解析真实路径，确保提供的文件在 `CONTENT_DIR` 内。还必须保留既有硬链接保护：平台报告链接数时，拒绝链接数恰不为一的文件。

预期行为：

- `content/` 下指向 `content/` 之外的符号链接被忽略。
- `content/` 下指向 `state/server-info` 的硬链接，在 `fs.linkSync` 成功且 `lstat.nlink > 1` 时被忽略。
- 若无安全屏幕文件保留，则提供等待页。
- 既有 `/files/*` 路径范围约束行为不变：空名、点文件、符号链接、硬链接和目录仍返回 404。

### 3. 回退令牌隔离

端口回退不得复用从持久化 `.last-token` 加载的令牌。

代码中令牌来源必须明确：

- 环境中的 `BRAINSTORM_TOKEN` 是有意的操作者/测试覆盖。若设置了显式环境令牌而首选端口被占，服务器必须失败关闭，而非回退，因为被占服务器可能正在使用同一显式令牌。
- `.last-token` 是为同端口重连便利而持久化的状态。若服务器因首选端口被占而回退，丢弃该加载令牌，为回退进程生成新的不持久化令牌。
- 未从 `.last-token` 加载的新生成令牌可在同一进程内复用，因为没有其他活跃进程已知持有它。

回退服务器必须继续避免覆盖 `.last-port` 和 `.last-token`。

### 4. Stop-Server 归属证明

`start-server.sh` 应创建每次启动的服务器实例 id，作为惰性命令行参数传给 Node，例如：

```text
node server.cjs --brainstorm-server-id=<id>
```

该 id 不是鉴权凭证。它只是本地生命周期脚本的进程归属证据。`server.cjs` 可忽略该参数。

id 必须使用 shell/MSYS 安全字符集，如 `^[A-Za-z0-9_-]{32,64}$`。以仅属主权限存入 `state/server-instance-id`。

`stop-server.sh` 应从状态读取预期 id，仅在目标进程 argv 含完整 argv token `--brainstorm-server-id=<id>`（非松散子串）时才向 PID 发信号。优先用 `/proc/<pid>/cmdline`，不可用时回退到宽 `ps` 输出。即使 `server-info` 缺失或 `lsof` 不可用，匹配的实例 id 即充分证明。既有端口到 PID 检查可作为附加证据保留。

无法证明归属时失败关闭：

- PID 文件缺失
- 服务器 id 缺失或畸形
- 目标命令行不可用
- 目标命令行不含预期 id
- 无新 id 的旧/陈旧会话元数据

这有意优先保留陈旧进程运行，而非杀死无关进程。

操作者可见结果必须明确：

- PID 文件缺失返回 `not_running`
- 服务器 id 缺失或畸形返回 `stale_pid`
- 命令行不可用返回 `stale_pid`
- argv id 错误或缺失返回 `stale_pid`
- 成功停止返回 `stopped`

`stale_pid` 和 `stopped` 结果时，移除 `server.pid` 和 `server-instance-id`，使后续停止尝试不再持续瞄准同一歧义进程。不移除持久会话内容。

### 5. 测试加固

测试一轮在 macOS 和用于验证的 Windows Git Bash 主机上应确定。

必需改动：

- 固定端口套件要么在服务器报告回退端口时快速失败，要么从报告的启动端口驱动所有客户端。
- `stop-server.test.sh` 在任何后台进程启动前需顶层清理 trap。
- 符号链接专属断言应探测符号链接能力，主机无法创建可用测试符号链接时仅跳过该断言。
- 创建冒名进程的测试必须断言：生命周期元数据缺失或不足时冒名进程存活。
- Windows/MSYS start-server 测试必须断言类 Windows 检测仍清除 `BRAINSTORM_OWNER_PID`、适当时仍自动前台化、实例 id argv 仍精确传递。

### 6. 文档与 PR 一致性

Jesse 审查前，协调审查者可见文档和 PR 元数据：

- 更新问题目录，使处置与本 PR 实际交付一致。
- 自动打开文档与已实现的 `--open` 行为保持一致。
- 各处文档默认空闲超时保持 4 小时。
- 变基后对照模板审查 PR 正文。
- 在 PR 正文中记录 macOS、Windows、浏览器/手动和外部评测证据，附具体命令和结果。

## 测试策略

每项行为改动用 TDD：

1. 添加或收紧聚焦回归测试。
2. 运行并确认因预期原因失败。
3. 实现最小修复。
4. 重跑聚焦测试。
5. 重跑完整 brainstorm-server 套件。

必需聚焦回归：

| 行为 | 测试文件 | 聚焦命令 | 预期 RED | 预期 GREEN |
| --- | --- | --- | --- | --- |
| 根路由忽略符号链接逃逸 | `tests/brainstorm-server/server.test.js` | `node tests/brainstorm-server/server.test.js` | 已鉴权 `GET /` 提供链接到内容之外的文件 | 响应提供等待页或安全屏幕 |
| 根路由忽略受支持硬链接逃逸 | `tests/brainstorm-server/server.test.js` | `node tests/brainstorm-server/server.test.js` | 已鉴权 `GET /` 提供硬链接的 `server-info` | `nlink > 1` 时硬链接候选被忽略 |
| `/files/*` 路径范围约束不变 | `tests/brainstorm-server/server.test.js` | `node tests/brainstorm-server/server.test.js` | 既有路径范围约束测试回退 | 空名、点文件、目录、符号链接、硬链接用例仍 404 |
| 持久令牌回退轮换令牌 | `tests/brainstorm-server/lifecycle.test.js` | `node tests/brainstorm-server/lifecycle.test.js` | 回退 URL 密钥等于持久首选端口密钥 | 回退 URL 密钥不同且未写入 `.last-token` |
| 显式令牌回退失败关闭 | `tests/brainstorm-server/lifecycle.test.js` | `node tests/brainstorm-server/lifecycle.test.js` | 设置 `BRAINSTORM_TOKEN` 时服务器回退 | 进程非零退出且不启动回退 |
| 回退密钥无法向原始服务器鉴权 | `tests/brainstorm-server/lifecycle.test.js` | `node tests/brainstorm-server/lifecycle.test.js` | 回退密钥从原始端口收到 200 | 原始端口拒绝回退密钥 |
| 正确实例 id 允许停止 | `tests/brainstorm-server/stop-server.test.sh` | `bash tests/brainstorm-server/stop-server.test.sh` | 真实 start-server 启动的服务器存活 | 停止返回 `stopped`，进程退出 |
| 错误、缺失、畸形或陈旧 id 安全 | `tests/brainstorm-server/stop-server.test.sh` | `bash tests/brainstorm-server/stop-server.test.sh` | 冒名进程被发信号 | 停止返回 `stale_pid`，冒名进程存活 |
| 固定端口套件不能通过回退通过 | `tests/brainstorm-server/server.test.js`、`tests/brainstorm-server/auth.test.js` | 各自 `node` 命令 | 测试静默与回退端口通信 | 测试明确失败或有意使用报告端口 |
| 失败时 shell 清理 trap 运行 | `tests/brainstorm-server/stop-server.test.sh` | `bash tests/brainstorm-server/stop-server.test.sh` | 失败遗留子进程 | trap 回收后台子进程 |
| Windows/MSYS 启动行为保持生命周期不变量 | `tests/brainstorm-server/start-server.test.sh`、`tests/brainstorm-server/windows-lifecycle.test.sh` | macOS 上 `bash` 测试命令，`ballmer` 上同理 | 属主 PID 或 argv 处理回退 | 属主 PID 清除、前台检测保持、id argv 存在 |

每个 RED/GREEN 循环应为 PR 正文留下简短证据笔记：聚焦命令、修复前失败断言、修复后通过断言、证据在 macOS 还是 Windows 收集。

## 验证

宣布修复完成前，运行：

- `git fetch origin dev && git rebase origin/dev`
- `git diff --quiet origin/dev...HEAD -- evals`
- `gh pr view 1720 --json mergeStateStatus,statusCheckRollup,headRefOid`
- `cd tests/brainstorm-server && npm test`
- TDD 期间使用的相关聚焦测试命令
- `git diff --check`
- 涉及 JavaScript 文件的 Node 语法检查
- 涉及 shell 文件的 shell lint
- `ballmer` 上 Windows 验证：完整可运行 brainstorm-server 套件加独立 Windows 生命周期探针

手动/浏览器测试仅在自动化一轮全绿后进行。

## 验收标准

- PR #1720 干净变基到当前 `dev`。
- PR diff 中无 `evals`。
- 根屏幕提供无法通过符号链接或受支持硬链接逃逸读取 `content/` 之外。
- `/files/*` 路径范围约束保护不变。
- 无回退服务器使用可能与被占首选端口服务器共享的令牌运行。
- 归属证明缺失或歧义时，`stop-server.sh` 不向无关进程发信号。
- `server-info` 或 `lsof` 不可用时，`stop-server.sh` 仍可停止实例 id 匹配的合法服务器。
- 每个回归记录聚焦 RED/GREEN 证据。
- PR 正文记录 macOS 和 Windows 验证证据。
- PR 正文准确描述分支内容和外部收集的证据。
