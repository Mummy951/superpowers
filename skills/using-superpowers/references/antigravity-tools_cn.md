# Antigravity CLI（`agy`）工具映射

技能以行动表述（"dispatch a subagent"、"create a todo"、"read a file"）。在 Antigravity CLI（`agy`）中，这些行动对应以下工具。

| 技能要求的行动 | Antigravity CLI 对应项 |
|----------------------|----------------------|
| 分派子代理（`Subagent (general-purpose):` 模板） | 使用内置 `TypeName` 的 `invoke_subagent`——`self` 用于全能力工作，`research` 用于只读工作 |
| 任务跟踪（"create a todo"、"mark complete"） | 一个**任务产物**——`write_to_file`，带 `IsArtifact: true` 和 `ArtifactType: "task"`（见[任务跟踪](#task-tracking)）。**不是** `manage_task`，后者管理后台进程。 |

## 任务跟踪

Antigravity **没有待办事项工具**（`manage_task` 管理后台
进程——`list`/`kill`/`status`/`send_input`——它*不是*检查清单）。当
技能要求创建待办事项列表或跟踪任务时，维护一个**任务产物**：一份
用 `write_to_file` 保存的 markdown 检查清单（`IsArtifact: true`、
`ArtifactMetadata.ArtifactType: "task"`），并随进展用 `replace_file_content` /
`multi_replace_file_content` 编辑。

在任何多步骤任务开始时，创建任务产物，列出计划中的
每一步。完成每一步后，编辑该产物将其标记为完成（`- [x]`）。
计划有变更时，更新检查清单。保持清单为最新——它是判断
剩余工作的唯一依据；对话变长后，开始每一步之前
重新阅读它。
