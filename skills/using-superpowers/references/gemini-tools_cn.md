# Gemini CLI 工具映射

技能以行动表述（"dispatch a subagent"、"create a todo"、"read a file"）。在 Gemini CLI 中，这些行动对应以下工具。

| 技能要求的行动 | Gemini CLI 对应项 |
|----------------------|----------------------|
| 读取文件 | `read_file` |
| 一次性读取多个文件 | `read_many_files` |
| 创建新文件 | `write_file` |
| 编辑文件 | `replace` |
| 运行 shell 命令 | `run_shell_command` |
| 搜索文件内容 | `grep_search` |
| 按文件名查找文件 | `glob` |
| 列出文件和子目录 | `list_directory` |
| 抓取 URL | `web_fetch` |
| 网络搜索 | `google_web_search` |
| 调用技能 | `activate_skill` |
| 分派子代理（`Subagent (general-purpose):` 模板） | `invoke_agent`，带 `agent_name: "generalist"`（可通过 `@generalist` 聊天语法调用——见[子代理支持](#subagent-support)） |
| 并行分派多个 | 在同一响应中发起多次 `invoke_agent` 调用 |
| 任务跟踪（"create a todo"、"mark complete"） | `write_todos`（状态：pending、in_progress、completed、cancelled、blocked） |

## 指令文件

当技能提到"your instructions file"时，在 Gemini CLI 上指 **`GEMINI.md`**。Gemini CLI 按层级加载 `GEMINI.md`：全局位于 `~/.gemini/GEMINI.md`；项目级文件位于工作区目录及其上级目录；当工具访问子目录中的文件时，再加载该子目录的 `GEMINI.md`。

## 个人技能目录

用户级技能位于 **`~/.gemini/skills/`**，**`~/.agents/skills/`** 作为跨执行框架别名（与 Codex 和 Copilot CLI 共享）。两个目录在同一作用域同时存在时，`.agents/skills/` 优先。每个技能是一个子目录，内含一份 `SKILL.md`（带 `name` 和 `description` frontmatter）。

## 子代理支持

Gemini CLI 通过 `invoke_agent` 工具分派子代理，该工具接受 `agent_name` 和 `prompt` 参数。同一分派也以聊天语法快捷方式提供：输入 `@generalist <prompt>` 等价于调用 `invoke_agent` 并传入 `agent_name: "generalist"`。内置代理名包括 `generalist`、`cli_help`、`codebase_investigator`，以及（启用浏览器工具后）`browser_agent`。

技能以 `Subagent (general-purpose):` 形式分派，要么引用提示词模板文件（例如 `superpowers:subagent-driven-development` 的 `./implementer-prompt.md`），要么提供内联提示词。在 Gemini CLI 上：

| 技能分派形式 | Gemini CLI 对应项 |
|---------------------|----------------------|
| 引用 `*-prompt.md` 模板（实现者、任务评审者、代码评审者等） | 填充模板，然后 `invoke_agent`，传入 `agent_name: "generalist"` 和填充后的提示词 |
| 引用 `superpowers:requesting-code-review` 的 `./code-reviewer.md` | `invoke_agent`，传入 `agent_name: "generalist"` 和填充后的评审模板 |
| 内联提示词（未引用模板） | `invoke_agent`，传入 `agent_name: "generalist"` 和你的内联提示词 |

### 提示词填充

技能提供的提示词模板带有 `{WHAT_WAS_IMPLEMENTED}` 或 `[FULL TEXT of task]` 等占位符。将完整提示词传给 `invoke_agent` 之前，填满所有占位符。提示词模板本身包含代理的角色、评审标准和预期输出格式——子代理会遵循它。

### 并行分派

Gemini CLI 支持并行分派子代理。在同一响应中发起多次 `invoke_agent` 调用（或在一条提示词中多次调用 `@generalist`），即可并行运行相互独立的子代理工作。有依赖关系的任务保持顺序执行；但不要为了保留更简单的历史记录而把相互独立的子代理任务串行化。

## 其他 Gemini CLI 工具

以下工具为 Gemini CLI 独有：

| 工具 | 用途 |
|------|---------|
| `save_memory`（旧版） | 在 `experimental.memoryV2 = false` 时跨会话持久化事实 |
| `get_internal_docs` | 查询 Gemini CLI 自带的文档 |
| `ask_user` | 向用户提出结构化问题（文本 / 单选 / 多选） |
| `enter_plan_mode` / `exit_plan_mode` | 进入和退出只读计划模式 |
| `update_topic` | 更新当前会话的主题 / 战略意图元数据 |
| `complete_task` | 标记 Gemini 子代理已完成，并将其结果返回给父代理 |
| `tracker_create_task`、`tracker_update_task`、`tracker_get_task`、`tracker_list_tasks`、`tracker_add_dependency`、`tracker_visualize` | 支持依赖关系和可视化的富任务跟踪器 |
| `read_mcp_resource`、`list_mcp_resources` | MCP 资源访问 |
