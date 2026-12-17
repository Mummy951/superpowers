# 面向 OpenCode 的 Superpowers

配合 [OpenCode.ai](https://opencode.ai) 使用 Superpowers 的完整指南。

## 安装

OpenCode V2 需要 2.0.4 或更高版本。

### OpenCode V1

使用既有 V1 插件配置：

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git"]
}
```

### OpenCode V2（2.0.4 或更高版本）

使用 V2 插件配置：

```json
{
  "plugins": ["superpowers@git+https://github.com/obra/superpowers.git"]
}
```

本地 V2 安装时，配置包含 `index.js` 的仓库目录。OpenCode 2.0.4 和 2.0.7 会拒绝直接指向 JavaScript 文件的路径配置；已发现的插件符号链接仍受支持。

重启 OpenCode。V2 使用 `opencode` 命令；`opencode2` 可能作为别名提供。插件通过 OpenCode 的插件管理器安装，并注册全部技能。

可通过提问验证："Tell me about your superpowers"

### 从旧的符号链接安装方式（V1）迁移

如果你此前通过 `git clone` 加符号链接的方式安装过 superpowers，请先移除旧配置：

```bash
# 移除旧符号链接
rm -f ~/.config/opencode/plugins/superpowers.js
rm -rf ~/.config/opencode/skills/superpowers

# 可选：移除克隆的仓库
rm -rf ~/.config/opencode/superpowers

# 若曾为 superpowers 在 opencode.json 中添加过 skills.paths，一并移除
```

然后按上述安装步骤操作。

## 使用方式

### 查找技能

使用 OpenCode 原生 `skill` 工具列出所有可用技能：

```
使用 skill 工具列出技能
```

### 加载技能

```
使用 skill 工具加载 brainstorming
```

### 个人技能

在 `~/.config/opencode/skills/` 中创建自己的技能：

```bash
mkdir -p ~/.config/opencode/skills/my-skill
```

创建 `~/.config/opencode/skills/my-skill/SKILL.md`：

```markdown
---
name: my-skill
description: 在 [condition] 时使用——[what it does]
---

# 我的技能

[在此填写技能内容]
```

### 项目技能

在项目内的 `.opencode/skills/` 中创建项目专属技能。

**V2 技能优先级：** 项目技能 > 个人技能 > Superpowers 技能。在已测试的 V1 1.18.31 上，当个人技能或项目技能与内置 Superpowers 技能同名时，以内置 Superpowers 技能为准；个人技能和项目技能请使用不同名称。该行为在迁移后保持不变。

## 更新

OpenCode 通过 git 支持的包规格安装 Superpowers。部分 OpenCode 和 Bun 版本会在锁文件或缓存中固定解析后的 git 依赖，因此重启后可能未拉取到最新的 Superpowers 提交。若更新未生效，请清理 OpenCode 的包缓存或重新安装插件。

要固定特定版本，在规格中追加标签或提交（V1 的 `plugin` 键与 V2 的 `plugins` 键形式相同）：

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git#v7.0.2"]
}
```

V2 上请固定 `v6.4.1` 或更高版本；`v6.3.0` 及更早版本只能在 V1 上加载。

## 工作原理

插件使用宿主平台专属 API 完成两件事：

1. **注册技能目录**，使 OpenCode 无需符号链接或手工配置即可发现全部 superpowers 技能。
    - **V1：** 通过 `config` 钩子注入 `config.skills.paths`
    - **V2：** 通过 `setup()` 函数使用 `ctx.skill.transform()`（V2 原生 API，已在运行时确认生效）
2. **注入引导上下文**，附带平台专属的工具映射：V1 会话获得下面的 V1 工具名，V2 会话获得 V2 工具名。
    - **V1：** 通过 `experimental.chat.messages.transform` 钩子
    - **V2：** 通过 `ctx.session.hook()` 挂钩 `context`、`compaction` 和 `generate`——V2 对应机制（已在运行时确认生效）。在这三个事件上都注册，可让压缩请求与普通回合使用相同的缓存提示词前缀。

主控会话在临时模型上下文中收到 using-superpowers 引导程序。委派的子会话保留对原生技能的访问，但不接收主控引导程序。不带父会话的手动 fork 保留主控行为。当 V2 原生压缩保留较早的用户消息（默认 `compaction.keep.tokens` 预算）时，引导程序进入检查点之前保留下来的第一条用户消息，与未压缩会话一致。当压缩移除全部用户消息时，插件在检查点之后追加一条临时引导消息。无论哪种情况，已保存的历史都不受影响。

若会话查找失败，插件会为该请求保留引导程序，并在下一次请求时重试。失败的查找结果不会被缓存为主控决策。

### 工具映射

技能以动作表述，不指定任何一种运行时的工具名。引导程序将这些动作映射到你的 OpenCode 版本实际暴露的工具。

**V1（`opencode` 1.x）：**

- "Create a todo" / "mark complete in todo list" → `todowrite`
- `Subagent (general-purpose):` 模板 → OpenCode 的 `task` 工具，`subagent_type: "general"`（代码库探索时用 `"explore"`）
- "Invoke a skill" → OpenCode 原生 `skill` 工具，使用裸技能名（`superpowers:brainstorming` → `name: "brainstorming"`）
- "Read a file" → `read`
- "Create a file" / "edit a file" / "delete a file" → `apply_patch`
- "Run a shell command" → `bash`
- "Search file contents" / "find files by name" → `grep`、`glob`
- "Fetch a URL" → `webfetch`

**V2（`opencode` 2.0.4 或更高版本；`opencode2` 可能作为别名提供）：**

- "Create a todo" → V2 没有任何待办工具；映射改为指示模型在 markdown 文件（或执行框架的计划功能）中跟踪计划
- `Subagent (general-purpose):` 模板 → OpenCode 的 `subagent` 工具，`agent: "general"`（或 `"explore"`）；传入 `sessionID` 可延续此前的子代理
- "Invoke a skill" → OpenCode 原生 `skill` 工具，使用裸技能 id（`superpowers:brainstorming` → `id: "brainstorming"`）
- "Read a file" → `read`
- "Create, edit, or delete files" → 可用时使用带 `patchText` 的 `patch`；否则用 `write` 创建或覆盖文件，`edit` 做定点修改，`shell` 执行删除
- "Run a shell command" → `shell`（`command`、`workdir`、`timeout`、`background`）
- "Search file contents" / "find files by name" → `grep`、`glob`
- "Fetch a URL" → `webfetch`
- "Search the web" → `websearch`

简而言之，V2 将 `task` 改名为 `subagent`（代理名从 `subagent_type` 移到 `agent`，延续会话通过重新调用并传入 `sessionID` 实现），`apply_patch` 改为 `patch`，`bash` 改为 `shell`，并彻底移除了待办工具。可用的修改类工具取决于所选模型：选定的 GPT 模型 id 可用 `patch`，其他模型使用 `write` 和 `edit`。

（V1 列表依据已安装的 OpenCode 1.18.x CLI 工具清单核对；V2 列表依据 OpenCode 2.0.4 和 2.0.7 的宿主契约核对。）

## 故障排查

### 插件未加载

**V1：** 查看 OpenCode 日志：

```
opencode run --print-logs "hello" 2>&1 | grep -i superpowers
```

**V2：** 插件在后台服务器中加载，其日志只有加上 `--standalone` 时 `--print-logs` 才会显示：

```
opencode run --standalone --print-logs "hello" 2>&1 | grep -i superpowers
```

也可以检查 `~/.local/share/opencode/log/opencode.log`，过滤 `role=server`。

同时确认 `opencode.json` 中的插件路径正确，并确认你运行的是较新的 OpenCode 版本。

### Windows 安装问题

部分 Windows 版 OpenCode 的上游安装器在处理 git 支持的插件规格时存在问题，包括 `git+https` URL 的缓存路径，以及 Bun 找不到 `git.exe`（即便在普通终端中可用）。如果 OpenCode 无法安装插件，尝试用系统 npm 安装，并让 OpenCode 指向本地包：

```powershell
npm install superpowers@git+https://github.com/obra/superpowers.git --prefix "$HOME\.config\opencode"
```

然后在 `opencode.json` 中按你的 OpenCode 版本使用已安装包的绝对路径。OpenCode 不会展开 `~`；`~/...` 条目会被视为包名，而不是本地目录。

**V1：**

```json
{
  "plugin": ["C:\\Users\\<you>\\.config\\opencode\\node_modules\\superpowers"]
}
```

**V2（2.0.4 或更高版本）：**

```json
{
  "plugins": ["C:\\Users\\<you>\\.config\\opencode\\node_modules\\superpowers"]
}
```

### 技能找不到

1. 使用 OpenCode 的 `skill` 工具列出可用技能
2. 检查插件是否正在加载（见上文）
3. 每个技能都需要一个带有效 YAML frontmatter 的 `SKILL.md` 文件

### 引导程序未出现

- **V1：** 检查 OpenCode 版本是否支持 `experimental.chat.messages.transform` 钩子。配置变更后重启 OpenCode。
- **V2：** 插件通过 `ctx.session.hook()` 挂钩 `context`、`compaction` 和 `generate` 注入引导程序。通过 `opencode api get /api/plugin` 确认插件已加载。配置变更后用 `opencode service restart` 重启。`opencode2` 命令可能作为别名提供。

## 获取帮助

- 提交问题：https://github.com/obra/superpowers/issues
- 主文档：https://github.com/obra/superpowers
- OpenCode V2 文档：https://opencode.ai/v2/docs/
- OpenCode V1 文档：https://opencode.ai/docs/
