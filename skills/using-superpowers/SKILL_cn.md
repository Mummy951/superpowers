---
name: using-superpowers
description: 开始任何对话时使用——确立如何查找和使用技能，要求在任何回应（包括提出澄清性问题）之前先调用技能。
---

<SUBAGENT-STOP>
如果你是作为子代理被分派来执行特定任务的，忽略本技能。
</SUBAGENT-STOP>

<EXTREMELY-IMPORTANT>
即使你认为某个技能仅有 1% 的可能性适用于当前工作，也绝对必须调用该技能。

若技能适用于你的任务，你没有选择余地，必须使用它。

这一点没有商量余地。你不能靠找借口绕过去。
</EXTREMELY-IMPORTANT>

## 规则

**在任何回应或行动之前调用相关或被要求使用的技能**——包括提出澄清性问题、探索代码库或查看文件。若结果表明该技能不适用于当前情形，可以不使用它。

**进入计划模式之前：** 如果尚未做过头脑风暴，先调用 brainstorming 技能。

然后声明 "Using [skill] to [purpose]"，并严格遵循该技能。若技能带有检查清单，为每个条目创建一条待办事项。

## 技能优先级

多个技能同时适用时，先处理流程类技能——它们确定工作方式，再由实现类技能（frontend-design 等）执行。brainstorming 和 systematic-debugging 是 Superpowers 最常用的流程类技能，但此规则适用于其中任何技能。

- "Let's build X" → 先 superpowers:brainstorming，再用实现类技能。
- "Fix this bug" → 先 superpowers:systematic-debugging，再用领域技能。

## 危险信号

出现以下念头即意味着停止——你正在为自己找借口：

| 想法 | 实际情况 |
|---------|---------|
| "This is just a simple question" | 问题也是任务。检查是否有适用技能。 |
| "I need more context first" | 技能检查先于澄清性问题。 |
| "Let me explore the codebase first" | 技能告诉你如何探索。先检查。 |
| "I can check git/files quickly" | 文件不包含对话上下文。检查是否有技能。 |
| "Let me gather information first" | 技能告诉你如何收集信息。 |
| "This doesn't need a formal skill" | 只要存在对应技能，就使用它。 |
| "I remember this skill" | 技能会迭代。阅读当前版本。 |
| "This doesn't count as a task" | 行动即任务。检查是否有技能。 |
| "The skill is overkill" | 简单的事会变复杂。使用它。 |
| "I'll just do this one thing first" | 行动之前先检查。 |
| "This feels productive" | 无纪律的行动浪费时间。技能可避免这种情况。 |
| "I know what that means" | 知道概念 ≠ 使用技能。调用它。 |

## 平台适配

若你的执行框架出现在此处，阅读其参考文件以获取专门说明：

- Claude Code: `references/claude-code-tools.md`
- Codex: `references/codex-tools.md`
- Pi: `references/pi-tools.md`
- Antigravity: `references/antigravity-tools.md`
- Hermes Agent: `references/hermes-tools.md`
- Muse: `references/muse-tools.md`

## 用户指令

用户指令（CLAUDE.md、AGENTS.md、GEMINI.md 等，以及直接提出的要求）优先级高于技能，技能又高于默认行为。仅当你的人类伙伴明确要求跳过时，才可跳过技能工作流或指令。
