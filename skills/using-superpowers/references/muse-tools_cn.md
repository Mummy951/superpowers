# Muse 工具映射

技能以行动表述（"dispatch a subagent"、"create a todo"、"read a file"）。在 Muse 中，这些行动对应以下工具。

| 技能要求的行动 | Muse 对应项 |
|----------------------|----------------|
| 读取文件 | `read_file` |
| 读取多个文件 | `read_file`（多次调用）或 `search` |
| 创建新文件 | `write_file` |
| 编辑文件 | `edit_file` |
| 运行 shell 命令 | `bash` |
| 搜索文件内容 | `search` |
| 按文件名查找文件 | `search`，配合 `glob` |
| 抓取 URL | `web_fetch` |
| 网络搜索 | `web_search` |
| 调用技能 | 对 `skills/<name>/SKILL.md` 使用 `read_file`，或使用原生技能工具 |
| 分派子代理（`Subagent (general-purpose):` 模板） | `subagent_spawn`，先填充提示词 |
| 任务跟踪（"create a todo"、"mark complete"） | `write_todos` 或 `bash` 任务文件 |
| 向用户提问 | `request_user_input` |

## 指令文件

当技能提到"your instructions file"时，在 Muse 上指项目根目录下的 **`CLAUDE.md`** 或 **`AGENTS.md`**。Muse 在已配置的位置按层级加载这些文件。

## 技能调用

Muse 通过 `muse skills` 提供原生技能支持。调用 Superpowers 技能时，阅读其 `SKILL.md` 并遵循其中说明。引导技能（`using-superpowers`）已在 `SessionStart` 通过插件钩子自动注入——你已在遵循它，无需重新加载。

## 子代理分派

使用 `subagent_spawn` 将工作委派给隔离的子代理。分派之前填充提示词模板（例如 `implementer-prompt.md`、`task-reviewer-prompt.md`）。若没有可用的子代理工具，就内联完成工作，不要编造工具调用。

## 任务跟踪

使用 `write_todos` 跟踪检查清单。为技能检查清单的每个条目创建一条待办事项，随进展标记 in_progress/completed。若 `write_todos` 不可用，通过 `write_file`/`edit_file` 维护一份 markdown 任务文件。
