# Hermes Agent 工具映射

技能以行动表述（"dispatch a subagent"、"create a todo"、"read a file"）。在 Hermes Agent 中，这些行动对应以下工具。

## 工具

| 技能要求的行动 | Hermes 工具 |
|---|---|
| 读取文件 | `read_file` |
| 创建新文件 | `write_file` |
| 编辑文件（定向补丁） | `patch` |
| 运行 shell 命令 | `terminal` |
| 搜索文件内容 | `search_files` |
| 按文件名查找文件 | `terminal`，配合 `find` |
| 抓取 URL / 读取网页 | `web_extract(urls=[...])` |
| 网络搜索 | `web_search(query=...)` |
| 分派子代理 | `delegate_task(goal=..., context=..., toolsets=[...], role="leaf")` |
| 任务跟踪 | `todo` 工具 |
| 调用技能 | `skill_view("skill-name")` |

## 指令文件

当技能提到"your instructions file"时，在 Hermes Agent 上指项目目录中的 **`AGENTS.md`**，或全局位于 `~/.hermes/SOUL.md` 的 **`SOUL.md`**。

## 调用技能

Hermes Agent 有一个 `skills` 工具集，包含
`skill_view` 和 `skills_list` 工具。调用 superpowers 技能时使用：

```
skill_view("brainstorming")
skill_view("test-driven-development")
```

如果 `skill_view` 找不到某个 superpowers 技能（在插件
完全注册之前，它可能不会出现在目录中），回退为直接读取 SKILL.md：

```
read_file(path="~/.hermes/plugins/superpowers/skills/<skill-name>/SKILL.md")
```

此回退方式与其他不具备原生技能加载能力的执行框架所用机制相同。

## 子代理分派

使用 `delegate_task` 生成隔离的子代理，用于并行或顺序的工作流：

```
delegate_task(goal="...", context="...", toolsets=[...], role="leaf")
```

如果 `delegate_task` 不可用，就内联完成工作，不要编造工具调用。

## 任务跟踪

会话内的任务跟踪使用 `todo` 工具。多代理任务看板，若有 `hermes kanban` CLI 则使用它。将旧文档中对 `TodoWrite` 的引用视为上述任务跟踪行动。
