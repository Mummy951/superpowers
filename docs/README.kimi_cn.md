# 面向 Kimi Code 的 Superpowers

配合 [Kimi Code](https://github.com/MoonshotAI/kimi-code) 使用 Superpowers 的完整指南。

## 安装

Superpowers 可在 Kimi Code 的插件市场中获取。

打开插件管理器：

```text
/plugins
```

进入 `Marketplace` > `Superpowers` 并安装。

也可以从本仓库安装：

```text
/plugins install https://github.com/obra/superpowers
```

若要针对 `dev` 分支验证尚未发布的版本，显式固定分支：

```text
/plugins install https://github.com/obra/superpowers/tree/dev
```

Kimi Code 的插件变更作用于新会话。安装、更新、启用、禁用或重载插件后，使用 `/new` 开启新会话。

## 工作原理

Kimi 插件清单位于 `.kimi-plugin/plugin.json`。

清单完成三件事：

1. 指向已有的 `skills/` 目录。
2. 通过 `sessionStart.skill` 在会话启动时加载 `using-superpowers`。
3. 通过 `skillInstructions` 提供 Kimi 专属的工具映射。

Kimi Code 直接从本仓库读取 Superpowers 技能。没有复制的技能、符号链接、钩子或额外的运行时依赖。

## 工具映射

技能描述的是动作，而不是硬编码某一运行时的工具名。在 Kimi Code 上，这些动作解析为：

- "Ask the user" / "ask clarifying questions" → `AskUserQuestion`
- "Create a todo" / "mark complete in todo list" → `TodoList`
- "Dispatch a subagent" → `Agent`
- "Invoke a skill" → Kimi Code 原生 `Skill` 工具
- "Read a file" / "write a file" / "edit a file" → `Read`、`Write`、`Edit`
- "Run a shell command" → `Bash`
- "Search file contents" → `Grep`
- "Find files by path or pattern" → `Glob`
- "Fetch a URL" → `FetchURL`
- "Search the web" → `WebSearch`

## 更新

使用 Kimi Code 的插件管理器：

```text
/plugins
```

选择 Superpowers 并在其中更新。更新后使用 `/new` 开启新会话。

## 故障排查

### 插件未加载

1. 运行 `/plugins info superpowers` 并查看诊断信息。
2. 确认插件已启用。
3. 安装或更新后，使用 `/new` 开启新会话。

### 直接从 GitHub 安装时使用了旧版本

当存在 GitHub release 时，Kimi Code 会为裸仓库 URL 安装最新 release。若要在下一个 Superpowers 版本发布前验证未发布的变更，请显式安装对应分支：

```text
/plugins install https://github.com/obra/superpowers/tree/dev
```

### 技能未触发

1. 确认 `/plugins info superpowers` 显示插件已启用。
2. 使用 `/new` 开启新会话。
3. 尝试验收提示词：`Let's make a react todo list`。安装正常的话，应在写代码之前加载 `brainstorming`。
