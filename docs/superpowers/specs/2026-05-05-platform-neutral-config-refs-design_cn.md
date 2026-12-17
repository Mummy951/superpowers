# 平台中立的配置文件引用——阶段 B 设计

## 背景

阶段 A（见 `2026-05-05-platform-neutral-prose-design.md`）把通用第三人称“Claude”叙述替换为框架中立的表述。本阶段处理下一类：技能中对各平台指令文件（CLAUDE.md、AGENTS.md、GEMINI.md）的引用。

插件运行在多个执行框架上，每个框架读取自己的指令文件。当某技能把 CLAUDE.md 当作唯一文件点名时，就是以 Claude Code 为中心的假设，在 Codex / Gemini CLI / OpenCode 上不成立。

## 范围内

现行技能中的两处具体文字：

1. **`skills/writing-skills/SKILL.md:58`**——`Project-specific conventions (put in CLAUDE.md)`
2. **`skills/receiving-code-review/SKILL.md:30`**——`"You're absolutely right!" (explicit CLAUDE.md violation)`

## 范围外

- **`skills/using-superpowers/SKILL.md:22, 26`**——指令优先级列表。该列表已以包容方式并列列出三者（CLAUDE.md、GEMINI.md、AGENTS.md），这是正确的：该小节是在多平台插件上对“什么算作用户指令”作出真实论断。无需改动。
- **历史 / 示例产物**：
  - `skills/systematic-debugging/CREATION-LOG.md`——归属路径（`~/.claude/CLAUDE.md`）是历史事实。
  - `skills/writing-skills/examples/CLAUDE_MD_TESTING.md`——整个文件是测试 CLAUDE.md 内容变体的完整示例。文件名、正文以及 `testing-skills-with-subagents.md` 中的引用都保留；中立化会破坏示例意义。
- **平台工具引用**——阶段 D 候选：
  - `skills/using-superpowers/SKILL.md:40`（关于 GEMINI.md 的 Gemini CLI 工具映射说明）
  - `skills/using-superpowers/references/gemini-tools.md`（`save_memory` 持久化到 GEMINI.md）

## 替换规则

两处独立改动，各对应一条范围内文字。

### 规则 1：“项目专属约定放在哪里”

`writing-skills/SKILL.md:58`：

- **此前：** `Project-specific conventions (put in CLAUDE.md)`
- **此后：** `Project-specific conventions (put in your instructions file)`

使用通用表述，而不是选定某个文件名。不同框架读取不同文件（CLAUDE.md、AGENTS.md、GEMINI.md 等），技能不应假设某一个。各平台偏好文件的正确落点是平台工具参考文档（`references/{codex,copilot,gemini}-tools.md`）。

### 规则 2：“(explicit CLAUDE.md violation)” 括注

`receiving-code-review/SKILL.md:30`：

- **此前：** `"You're absolutely right!" (explicit CLAUDE.md violation)`
- **此后：** `"You're absolutely right!" (explicit instruction-file violation)`

这个括注承担着实际作用——它表明这句话不只是风格不佳，而是主动违反了许多用户写在指令文件中的规则。“指令文件”是覆盖 AGENTS.md / CLAUDE.md / GEMINI.md 的自然跨平台术语，保留了原有信号，又不选定某个文件名，也不弱化为“常见”。

## 提交计划

按顺序原子提交：

1. **`writing-skills/SKILL.md`**——在“项目约定放在哪里”一行把 CLAUDE.md 改为“your instructions file”
2. **`receiving-code-review/SKILL.md`**——违规括注中的 CLAUDE.md 改为 instruction-file
3. **平台工具参考文档**——在每个 `references/{codex,copilot,gemini}-tools.md` 中补充各平台偏好的指令文件名（CLAUDE.md、AGENTS.md、GEMINI.md 等），使读者能把“your instructions file”对应到真实文件名。

每个提交信息注明“阶段 B”和所属切片。

## 验证

每次提交后：

- 阅读所在段落，确认语法和语义仍可解析。
- `grep -n "CLAUDE\.md" <改动文件>`——现行叙述中无残留命中（豁免项已记录）。

两次提交完成后：

- `grep -rn "CLAUDE\.md" skills/` 应只返回已记录的豁免项（CREATION-LOG、CLAUDE_MD_TESTING 及其入站引用、using-superpowers 中的优先级列表）。

## 非目标

- 不改动 `using-superpowers/SKILL.md` 中优先级列表的顺序。重排 CLAUDE.md / GEMINI.md / AGENTS.md 是审美调整，不是替换，不在本范围内。
- 不重命名 `examples/CLAUDE_MD_TESTING.md` 或改动其内容。
- 不修改 Gemini CLI 专属的工具引用（阶段 D 候选）。

## 实现备注

本文件所写的阶段 B 覆盖三个提交和三份非 Claude Code 平台工具参考。实现更进一步：第四个参考 `references/claude-code-tools.md` 在提交 `8505703` 中为对称性补上，使 Claude Code 的指令文件约定和工具名清单与其他参考并列，而非隐式存在于技能叙述中。该补充未在本规格中预见，但与本规格意图一致。
