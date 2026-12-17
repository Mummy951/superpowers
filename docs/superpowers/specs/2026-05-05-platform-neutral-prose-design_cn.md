# 平台中立叙述——阶段 A 设计

## 背景

Superpowers 交付给多个代理运行时（Claude Code、Codex、Cursor、OpenCode、Copilot CLI、Gemini CLI）。技能内容和配套文档先为 Claude Code 编写，在任何运行时代理都适用的地方仍使用“Claude”。OpenAI 的 vendored fork（openai/plugins#217）曾尝试整段重写，部分内容 actively 错误——改写了历史归属路径、模型名和平台专属安装说明；我们要避免重蹈覆辙，同时移除真正属于附带性的、以平台为中心的叙述。

整体工作按引用类别分阶段。**本规格仅覆盖阶段 A：** 在非平台专属语境中提及“Claude”的通用第三人称叙述。后续阶段（配置文件引用、营销文案、工具名引用）不在本范围内，将另有规格。

## 范围内

以下位置对“Claude”的通用叙述提及：

- `skills/*/SKILL.md` 及现行技能目录中的配套 `.md` 文件
- `skills/writing-skills/anthropic-best-practices.md`
- `README.md`（仅限通用叙述提及，不含平台营销内容）

外加一处自造术语更名：`skills/writing-skills/SKILL.md` 中的 **Claude Search Optimization (CSO) → Skill Discovery Optimization (SDO)**。

## 范围外

- **平台/运行时陈述**——“In Claude Code:”、安装说明、工具映射引用。（阶段 D 候选。）
- **配置文件引用**——CLAUDE.md、AGENTS.md、GEMINI.md 优先级列表及“项目约定放在哪里”的提示。（阶段 B。）
- **工具名引用**——`Skill`、`Bash`、`Read`、`Task`、`TodoWrite`。技能以 Claude Code 工具词汇书写；既有 `references/{codex,copilot,gemini}-tools.md` 文件负责映射。（撰写本规格时，计划是推迟或跳过这些；阶段 E 最终完成了它们——在现行技能中用动作语言替换工具名，并围绕同一词汇统一平台工具参考。）
- README 中的**营销文案**——“Superpowers for Claude Code”、以平台命名的安装小节。（阶段 C。）
- **历史产物**——`docs/plans/*.md`、`docs/superpowers/specs/*.md`、`CREATION-LOG.md`。这些是带日期的时点文档；改写它们就是改写历史。
- **模型标识符**——Claude Haiku / Sonnet / Opus。这些是真实产品名。
- **文件名 / URL 引用**——`CLAUDE.md`、`claude.com`、`claude-plugin/`、`~/.claude/` 下的路径。
- **`anthropic-best-practices.md` 文件名**——尽管重写内部叙述，文件仍以其来源命名。

## 替换风格

采用混合写法，读起来自然：

- **第二人称——“your agent”**，向技能作者谈论*其*运行时
  - “your agent reads the description”
- **第三人称——“the agent” / “agents” / “an agent”**，泛化描述系统行为
  - “Future agents find your skills”
  - “Use words an agent would search for”
  - “Agents read SKILL.md only when the skill becomes relevant”

选择贴合所在句子的写法；不要为强行一致而牺牲语句自然。自然时用复数（“future agents”、“agents read”），不要总说“the agent”。

### 保留为“Claude”的豁免项

- 模型名：Claude Haiku、Claude Sonnet、Claude Opus
- 文件名和 URL：`CLAUDE.md`、`claude.com`、`~/.claude/`
- 品牌平台名“Claude Code”，凡指代该运行时本身之处（后续阶段处理）

### 自造术语更名

- **Claude Search Optimization (CSO) → Skill Discovery Optimization (SDO)**
  - 出现在 `skills/writing-skills/SKILL.md` 的小节标题和附近叙述中。更名标题、缩写及文件内所有交叉引用。

## 受影响文件

基于过滤掉豁免项的 `grep` 的近似计数：

| 文件 | 通用叙述提及 |
|------|------------------------|
| `skills/writing-skills/SKILL.md` | 约 12 处（含 CSO 标题 + 正文） |
| `skills/writing-skills/anthropic-best-practices.md` | 约 30 处 |
| `skills/writing-skills/examples/CLAUDE_MD_TESTING.md` | 约 1 处——文件名保留（它是 CLAUDE.md 测试产物）；“Variant C: Claude.AI Emphatic Style”标题也保留（它是命名特定风格的标签） |
| `README.md` | 约 1 处 |

最终清单在实现时通过重跑过滤 grep 确认。

## 提交计划

四个原子提交，按顺序：

1. **CSO → SDO 更名**，在 `skills/writing-skills/SKILL.md`。机械、孤立，若改变主意易于回退术语。
2. **现行技能叙述**——跨 `skills/*/SKILL.md` 和配套 `.md`，通用“Claude” → “agent” 表述，排除 `anthropic-best-practices.md`。
3. **`anthropic-best-practices.md` 叙述**——相同替换规则。单独提交，因为该文件是外部文档的 vendored 改编；隔离改动便于日后与上游对账。
4. **README.md 叙述**（*仅当过滤后仍有通用叙述提及*）。为空则跳过。

每个提交信息注明阶段（“Phase A”）和切片（“rename CSO to SDO”、“agent prose in active skills”等），使系列自文档化。

## 验证

每次提交后：

- `grep -rn "Claude" <改动路径>`——每个残留命中都必须落在已记录的豁免项内（模型名、文件名、URL、“Claude Code”平台名、历史产物）。
- 通读改动文件——替换不得破坏句子流畅度、代词一致或列表平行结构。
- 无需运行测试；纯叙述改动。

最终提交后：

- 在实时会话中浏览各改动技能，确认读起来不生硬。

## 非目标

- 不改变行为、结构、标题（CSO→SDO 除外）、示例、代码块或 YAML frontmatter。
- 不新增小节、提示框或兼容性说明。
- 编辑时不超出替换范围“润色”叙述。
