# Pi 工具映射

技能以行动表述（"dispatch a subagent"、"create a todo"、"read a file"）。在 Pi 中，这些行动对应以下工具。

| 技能要求的行动 | Pi 对应项 |
| --- | --- |
| 分派子代理（`Subagent (general-purpose):` 模板） | 若可用，使用已安装的子代理工具，例如 `pi-subagents` 提供的 `subagent` |
| 任务跟踪（"create a todo"、"mark complete"） | 若可用，使用已安装的待办/任务工具；否则在计划或 `TODO.md` 中跟踪任务 |

## 子代理

Pi 核心不附带标准的子代理工具。`pi-subagents` 包是功能强大的可选配套组件，提供 `subagent` 工具，支持单代理、链式、并行、异步、分叉上下文以及恢复/状态查询等工作流。若没有可用的子代理工具，不要编造 `Task` 调用；在当前会话中顺序执行，或说明可选的子代理能力尚未安装。

## 任务列表

Pi 核心不附带标准的任务列表工具。若已安装待办/任务扩展，使用其文档记载的工具；否则使用 Superpowers 计划文件、Markdown 检查清单或仓库本地的 `TODO.md` 进行任务跟踪。旧版 Superpowers 文档可能提到 `TodoWrite`；将其视为上述任务跟踪行动。
