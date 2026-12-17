# 将 Superpowers 移植到新的执行框架

本指南说明如何添加对新执行框架（IDE、CLI 或代理运行器，且不是 Claude Code）的支持，使 Superpowers 技能能像在原生框架上一样自动触发。

全文分两层撰写。**第 1–3 部分**解释系统如何运作、以及某个框架是否具备可移植条件；动任何东西之前先读这几部分。**第 4–8 部分**是一套规定流程，供代理（在人类伙伴监督下）端到端执行移植直至发布。附录索引了现有参考集成，方便你复制最接近的一个。

不同框架的集成机制各不相同，且会持续变化。本指南刻意讲授**不变量**——无论机制如何都必须成立的事项——并指向一份可复制的实时参考实现。本指南与代码不一致时，以代码为准；随后修订指南。

## 开始之前

新增框架是本仓库中风险最高的贡献类型。动笔之前：

- 完整阅读 `CLAUDE.md` 和 `.github/PULL_REQUEST_TEMPLATE.md`——贡献者规则和新框架 PR 要求没有商量余地。
- 同时搜索**已关闭**和开放的 PR，看是否已有针对该框架的尝试。若有，先弄清它为何停滞，再开始你自己的工作。

---

## 第 1 部分——Superpowers 如何跨框架运作

Superpowers 在各处都是同一套内容。随框架变化的只是那层薄薄的适配：把内容送达模型，并把其中的指令翻译成框架的原生工具。共三个组成部分：

1. **技能（与框架无关）。** `skills/` 中的一切是唯一事实来源，由所有框架逐字共享。技能的写法是描述*动作*——“调用技能”“读取文件”“分派子代理”“创建待办”——从不点名某个具体工具。正因如此，同一份技能正文无需修改即可在 Claude Code、Codex、Gemini、pi 及其他框架上运行。

2. **工具映射（按框架）。** 每个框架都需要把动作词汇翻译成其真实工具名。这一翻译位于 `skills/using-superpowers/references/<harness>-tools.md`，和/或内联在框架的引导注入器中（见第 5 部分）。例如它会写明：*分派子代理* → 调用 `task`，传入 `subagent_type`。

3. **引导程序（按框架）。** 每个会话开始时，完整的 `skills/using-superpowers/SKILL.md` 被注入模型上下文，用 `<EXTREMELY_IMPORTANT>` 标签包裹，并附上工具映射。正是这份注入的技能教会模型：技能存在，且行动前必须先检查是否有相关技能。**引导程序就是集成的全部。** 没有它，技能文件只是惰性文件——躺在磁盘上，永远不会被调用。

### 两条让这套机制成立的规则

**1. 技能命名动作，不命名工具。** 不要为适配你的框架而编辑技能正文。移植只新增工具映射参考和引导注入器；绝不深入 `skills/*/SKILL.md` 替换工具名。（项目贡献指南把技能内容视为精心调校的行为塑造代码；为“合规”而改写会被当场拒绝。）

**2. 一切都通过框架自身的安装机制交付。绝不编辑用户文件。** 引导程序、技能和工具映射都作为*框架安装内容的一部分*交付——插件、扩展、市场条目、扩展内置的上下文文件。移植**绝不能**深入用户的全局或个人配置（`~/.gemini/config/AGENTS.md`、`settings.json`、`trustedFolders.json`、手工编辑的 `~/.bashrc` 等）注入任何东西。框架拥有自己加载什么的决定权；你的安装产物是唯一允许写入的东西。如果安装机制确实无法承载引导程序，那是应当如实上报的局限（第 6 部分），绝不能成为手工编辑用户配置的许可证。（形态 C **不是**例外：Gemini 的上下文文件没问题，因为它随*已安装的扩展内部*交付，并由清单的 `contextFileName` 声明——框架加载的是扩展自己的文件，而不是你在用户主目录里编辑过的文件。）

---

## 第 2 部分——这个框架能支持吗？

一个框架只有满足以下全部条件，才能支持 Superpowers。写代码之前先逐项检查——第一条不满足就停止。

### 硬性要求：会话启动时自动注入

框架必须允许你在**每个会话开始时**向模型上下文注入文本，**且无需人类伙伴逐会话手动开启**。这是唯一不可协商的能力。形式不限：

- 会话启动时运行 shell 命令并读取其 stdout 的**钩子/事件系统**（Claude Code、Cursor、Copilot CLI），或
- 具备会话启动或消息生命周期回调、可修改消息数组的**进程内插件/扩展**（OpenCode、pi），或
- 一种**指令文件**约定：框架加载由*你安装的扩展附带并声明*的上下文文件（例如 Gemini 的 `contextFileName` 指向扩展自身的 `GEMINI.md`）——而不是你在用户主目录中编辑的文件。

如果让 Superpowers 出现在模型面前的唯一方式，是让人类伙伴逐会话手动开启（粘贴提示词、运行命令、启用某种模式），那该框架**无法**获得正式支持。第 3 部分的验收测试会失败，PR 会被关闭。这是“伪移植”最常见的原因。

### 其余能力清单

| 能力 | 为什么需要 | 缺失时 |
|---|---|---|
| **技能发现 + 调用** | 模型必须能按需加载某技能的完整内容 | 若没有原生技能工具，认可的兜底方式是直接 `read` 对应的 `SKILL.md`——见第 5 部分。既无技能工具又无文件读取能力的框架无法工作。 |
| **文件读 / 写 / 改** | 几乎每个技能都会操作文件 | 必需，无变通方案。 |
| **运行 shell 命令** | TDD、验证、git 工作流 | 必需。 |
| **子代理 / 任务分派** | `dispatching-parallel-agents`、`subagent-driven-development` | 可降级：若不可用，这些特定技能会指示模型内联完成工作，或报告该能力缺失——*绝不*编造 `Task` 调用。部分框架把此能力藏在配置开关后面（例如 Codex 需要开启多代理）。 |
| **待办 / 任务跟踪** | 多个技能中的进度跟踪 | 可降级：回退到计划文件或 `TODO.md`。 |
| **网页抓取 / 搜索** | 少数技能需要 | 可降级。 |
| **shell 或多语言脚本执行（Windows）** | 仅针对 shell 钩子形态，且仅当你需要 Windows 支持时 | 见第 7 部分。进程内插件类框架可完全绕开这一点。 |

“可降级”的意思是：技能已为缺失的工具准备好兜底措辞。你在工具映射中的工作是：工具存在时指向真实工具，不存在时复用那段兜底措辞。

### 你可能根本不需要新建目录

有些“新框架”实际是既有集成换了个安装器。例如 Factory 的 Droid 通过自己的 `plugin install` 命令消费 Claude Code 插件，这里不需要新增文件。动手之前，先确认框架能否直接加载已有清单。一次移植只在 README 中增加一段话，也是完全合格的结果。

---

## 第 3 部分——完成定义

当以下**全部**成立时，移植才算完成：

1. `using-superpowers` 引导程序在会话启动时加载，每个会话都如此，无需逐会话开启。
2. 框架存在工具映射（位于 `references/<harness>-tools.md`、内联在引导程序中，或两者兼有——按第 5 部分）。
3. 技能确实可以被调用——原生调用，或通过文档记载的读取 `SKILL.md` 兜底方式——且模型遵循技能内容。
4. **验收测试通过。** 在干净会话中，用户消息：

   > Let's make a react todo list

   在*写出任何代码之前*自动触发 `brainstorming` 技能。保存完整会话记录——PR 需要它。
5. 测试覆盖集成（第 5 部分）并通过。
6. 真实用户可通过框架自身机制安装（而不是手工复制文件），并在适用时将版本记录在 `.version-bump.json` 中（第 6 部分）。注意：部分安装器在安装时会重写或剥离清单（有的只保留 `{"name": …}`），因此“*已安装*文件报告仓库版本”并非总能实现——在源清单处跟踪版本，不要把被重写的已安装清单视为失败。

正式验收测试之前先做一次冒烟检查：开启会话，让模型描述自己的 superpowers。若引导程序已注入，它知道自己拥有这些能力。（OpenCode 安装文档用 `opencode run --print-logs "hello" 2>&1 | grep -i superpowers` 达成同一目标，但机制不同——靠日志 grep 而非询问模型；`2>&1` 很关键，因为日志输出到 stderr。找到你框架的等价方式。）

---

## 第 4 部分——选择集成形态

共有三种结构形态，区别在于*引导程序如何送达模型*。选择与框架所暴露能力相匹配的一种，然后复制对应参考实现。形态决定了第 5 部分的几乎所有内容——下面的步骤据此分支。

### 如何判断你属于哪种形态

路由之前，先摸清框架的*实际*机制——不要假设它文档完善，也不要假设它行为与 fork 来源框架一致。

**找到表面接口：**

- **在网上搜索框架文档**（扩展 / 插件 / 钩子 / 技能 / MCP / “上下文文件” / “规则文件”）。厂商工具变化很快；搜索核实，不要依赖训练知识。
- **找到并阅读框架已有的第三方扩展/插件。** 真实可运行的例子胜过文档——它展示清单形态、安装命令，以及框架实际加载哪些组件。
- 查看框架启动时加载什么：设置文件？扩展目录？按项目或全局的指令文件（`AGENTS.md`、`<NAME>.md`）？

**若文档不足，通过实验逆向摸清**（真实移植者每种都做过）：

- 对二进制跑 `strings`，或在安装目录树中 grep 钩子事件名、配置路径和读取的指令文件。
- **让运行中的模型枚举自己的工具名**——例如“列出你能调用的每个工具的确切机器名，每行一个”。这是不编造工具名而获得工具名的权威方式（见步骤 4）。
- 用**唯一标记测试**证明每个假设：通过你认为可行的机制注入一个无意义标记，开启新会话，确认标记确实到达模型。

**fork 不会继承父级的行为。** 从其他框架派生而来的框架（例如派生自 Gemini 的 CLI）可能暴露父级的清单字段和 `@` 包含语法，却*仍然不以相同方式支持它们*。用标记验证；绝不要假设父级配方可以直接套用。

然后路由到形态：

- 会话启动时运行 shell 命令并读取其 stdout → **形态 A**。
- 具备生命周期回调、可在其中运行代码的插件/扩展模块 → **形态 B**。
- 仅有常驻指令文件，无钩子、无代码插件 → **形态 C**。

**形态可组合——并不互斥。** *技能发现*机制和*引导程序*机制不必是同一种形态——但**两者都仍须走安装机制**（规则 2）。分开回答两个问题：*技能在哪里被发现？* 以及*引导程序如何在每个会话到达模型？* 框架可能通过插件安装技能，但引导程序需要通过另一种随安装交付的方式送达（扩展声明的上下文文件，或——见下文——框架在会话启动时展示已安装的 `using-superpowers` 技能自身的描述）。若有多个安装机制表面可自动注入，选择最可靠的一个。你**不得**通过编辑用户全局配置来弥合缺口。

### 形态 A——shell 钩子

框架具备钩子系统，在会话启动时运行 shell 命令，并从其 stdout 读取 JSON。配置的命令运行 `run-hook.cmd`——一个多语言包装器，只负责定位 bash 并分派指定脚本；脚本（`hooks/session-start`，或框架专属变体）读取 `using-superpowers/SKILL.md`，打印一个 JSON 对象，其**字段名和嵌套结构因框架而异**。

- 参考实现：`hooks/session-start`、`hooks/run-hook.cmd`，以及按框架区分的钩子配置 `hooks/hooks.json`（Claude Code）和 `hooks/hooks-cursor.json`（Cursor）。
- 清单：`.cursor-plugin/plugin.json` 是形态 A 的清单示例，把框架指向 `./skills/` 和正确的 `hooks-*.json`。Claude Code 的 `.claude-plugin/plugin.json` 两个字段都不设置——按约定自动发现 `skills/` 和 `hooks/hooks.json`。形态 A **不要**复制 Codex 的 `.codex-plugin/plugin.json`：它声明空的 `hooks` 对象，专门用于抑制 Codex 对 `hooks/hooks.json` 的自动发现，因为 Codex 原生展示技能，不运行会话启动钩子。

> **钩子*系统*不等于会话启动*事件*。** 框架可以有 `hooks.json` 机制——二进制里甚至含有字面量 `SessionStart` 字符串——却没有任何在会话启动时触发、可注入上下文的钩子事件。（某真实框架只暴露工具前/后事件和停止事件；那些 `SessionStart` 字符串是遥测用的。）在选择形态 A 之前，确认你需要的*具体事件*确实存在，且能写入模型上下文。若不能，引导程序应改放在指令文件中（形态 C）。

### 形态 B——进程内插件 / 扩展

框架加载一个暴露生命周期回调的 JS/TS 模块。你通过框架 API 注册技能目录，并在代码中修改消息数组来注入引导程序。

- 参考实现：`.opencode/plugins/superpowers.js`（JavaScript）和 `.pi/extensions/superpowers.ts`（TypeScript）。对于**没有原生技能工具**的框架，pi 是最接近的参考。

### 形态 C——指令文件

框架既无 shell 钩子也无代码插件——其会话启动表面是一个由*你安装的扩展附带、并由清单声明*的上下文文件（例如 Gemini 的 `contextFileName` → 扩展自身的 `GEMINI.md`）。你无法运行代码或修改消息；扩展的上下文文件指向引导程序。这里没有注入器来拼装字符串或剥离 frontmatter——框架按原样加载引用内容。**此方式成立，仅仅因为文件是已安装扩展的一部分**——绝不能用“编辑用户全局 `GEMINI.md`/`AGENTS.md`”替代交付自有文件（规则 2）。

- 参考实现：`gemini-extension.json`（带 `contextFileName` 的清单）、`GEMINI.md`（两个 `@` 包含——引导技能和工具映射参考）、`skills/using-superpowers/references/gemini-tools.md`。
- 注意：`@` 包含是 Gemini 的特性。若你的框架加载指令文件但没有包含语法，必须把引导内容内联到文件中。
- **不要想当然认为 `@` 包含真的被展开——要证明。** 派生自 Gemini 的框架可能接受 `@./path` 语法，却把它当作*模型可选择阅读的提示*（它会发出文件读取工具调用），而非保证的内联展开。这就是引导程序每个会话稳定在场，与模型“可能读一下”之间的区别。跑唯一标记测试：若标记在*没有工具调用*的情况下不在上下文中，就**内联内容**，而不是 `@` 包含。

### 路由表

| 若框架…… | 使用形态 | 复制来源 |
|---|---|---|
| 会话启动时运行 shell 命令并读取 stdout | A（shell 钩子） | Cursor（`hooks/session-start` + `hooks/hooks-cursor.json` + `.cursor-plugin/`） |
| 是带会话/消息生命周期回调的 JS/TS 插件宿主 | B（进程内） | OpenCode（`.opencode/`）；若无原生技能工具则参考 pi（`.pi/`） |
| 附带一个始终加载的、由扩展声明的上下文文件 | C（指令文件） | Gemini（`gemini-extension.json` + `GEMINI.md` + `references/gemini-tools.md`） |
| 列出每个已安装技能的描述，无会话启动事件，也无上下文文件字段 | 技能索引引导（第 5 部分步骤 5，情形 2 兜底） | Antigravity（仅 `.antigravity-plugin/plugin.json` + `skills/`） |

大多数真实框架能干净地归入一行；最后一行是软情形——见步骤 5 的兜底注意事项（规则 2 仍然成立：绝不编辑用户配置）。

---

## 第 5 部分——移植流程

### 步骤 1——研读最接近的参考实现

打开第 4 部分按你的形态点名的文件，从头读到尾。下面的模式只是摘要；代码才是规格。

### 步骤 2——创建清单 / 入口点

创建框架用于识别插件所需的一切。精神上与既有实现保持一致：

- **形态 A：** 一个 `*-plugin/plugin.json`（见 `.cursor-plugin/plugin.json`），含 `name`、`version`、`description`、作者/许可证/关键词、`"skills": "./skills/"` 和 `"hooks": "./hooks/hooks-<harness>.json"`。另需 `hooks-<harness>.json` 本身，注册一个会话启动钩子，其命令调用 `run-hook.cmd`。
- **形态 B：** 框架加载的模块（例如 `.<harness>/plugins/*.js`），加上被发现所需的包元数据。已提交的包元数据是**仓库根目录的 `package.json`**：`main` 指向 OpenCode 插件；`pi` 字段（`pi.extensions`、`pi.skills`）加上 `pi-package` 关键词声明 pi 扩展。各框架的本地清单和锁文件不纳入 git——`.opencode/.gitignore` 排除 `node_modules`、`package.json` 和锁文件。为你的框架的*本地*安装产物做同样处理，避免污染仓库——但绝不要 gitignore 仓库根目录的 `package.json`，它是受版本跟踪的事实来源。
  - **构建/依赖检查。** 判断框架如何加载你的模块：是直接运行源码（pi 的 `.ts` 被 `package.json` 原样引用；OpenCode 提供普通 `.js`），还是需要转译/构建步骤？Superpowers 是零运行时依赖。pi 的 `import type { ExtensionAPI }` 之所以可行，正是因为框架直接运行 `.ts`、在加载时提供该类型，且仓库在 CI 中从不对该文件做类型检查——该 import 甚至没有声明为依赖。如果*你的*框架确实会对插件做类型检查或打包，这就会出问题：未声明的类型导入会失败；而 PR 规则只为新框架豁免*运行时*依赖，不豁免开发/类型包。若遇到此情况，与维护者确认方案，不要悄悄添加依赖。构建产物不纳入 git，并记录命令。
- **形态 C（指令文件）：** 一个小型清单（见 `gemini-extension.json`：`name`、`description`、`version`、`contextFileName`），加上上下文文件本身（`GEMINI.md` 只是两个 `@` 包含：引导技能和工具映射参考）。Gemini 清单没有 `skills` 字段——Gemini 自动发现已安装扩展内置的 `skills/` 目录。若你的框架有原生技能工具，但清单中没有注册目录的字段，必须找到其发现约定（阅读其扩展文档），然后实验验证：接线完成后让模型列出可用技能——若内置技能未出现，说明发现机制尚未生效。

### 步骤 3——接通引导注入

这是移植的核心。共同目标：会话启动时，把 `using-superpowers` 技能内容（用 `<EXTREMELY_IMPORTANT>` 标签包裹）连同框架工具映射送达模型，并注明技能已处于激活状态，以免模型再次尝试加载它。*如何*做到——以及哪些内容由你拼装、哪些由框架原样加载——完全取决于你的形态。**不要**把一种形态的配方套用到另一种上。

**形态 A——脚本读取 `SKILL.md` 并打印框架所需 JSON。** 被分派的脚本（`hooks/session-start`）`cat` 整个 `SKILL.md`（含 frontmatter——无妨，逐字发出），用“你拥有 superpowers……其他技能使用 Skill 工具”的前言包裹，转义后打印框架的 JSON 结构。形态 A 的工具映射**不**内联在这里——它位于 `references/<harness>-tools.md`（步骤 4）。JSON 输出结构必须完全正确。`hooks/session-start` 从环境变量判断框架，打印*三种*结构之一：

- Cursor（设置了 `CURSOR_PLUGIN_ROOT`）：`{ "additional_context": "…" }`
- Claude Code（设置了 `CLAUDE_PLUGIN_ROOT`，未设置 `COPILOT_CLI`）：`{ "hookSpecificOutput": { "hookEventName": "SessionStart", "additionalContext": "…" } }`
- Copilot CLI / SDK 标准（其他情况）：`{ "additionalContext": "…" }`

这是个陷阱。发出错误字段或多出一个字段，都会导致引导程序要么永不注入，要么注入两次（Claude Code 同时读取 `additional_context` 和 `hookSpecificOutput`，不去重，因此两个都发会双重注入）。弄清你的框架期望的确切字段、嵌套和事件匹配值。然后决定：在 `hooks/session-start` 中加第四个分支，或——若框架需要不同的引导消息或环境契约——新增一个专用的 `hooks/session-start-<harness>` 脚本。若新增分支，而你的框架*也*设置了更早分支所依据的环境变量（有些框架也设置 `CLAUDE_PLUGIN_ROOT`），把你的分支排在会遮蔽它的分支之前。匹配框架自身的事件匹配字符串（Claude Code 用 `startup|clear|compact`，Cursor 用 `sessionStart`）；匹配符错误意味着钩子静默不触发。

**钩子配置模式本身因框架而异**——不要假设 Claude Code 的形态是通用的。对比 `hooks/hooks.json` 和 `hooks/hooks-cursor.json`：Cursor 使用 `"version": 1`、小写 `sessionStart` 键、相对路径 `./hooks/run-hook.cmd` 命令，省略了 Claude Code 使用的 `matcher`/`type`/`async` 字段。让你的 `hooks-<harness>.json` 对齐最接近的既有文件，而不是某一套标准模板。

钩子**命令字符串引用框架提供的插件根目录变量**，其名称因框架而异：`hooks.json` 用 `${CLAUDE_PLUGIN_ROOT}`，`hooks-cursor.json` 用相对路径。使用框架导出的任何变量。（`session-start` 脚本通过 `dirname` 自行重新推导根目录，因此脚本正文不依赖它——但清单中的命令依赖。）

**摸清框架契约。** 上述三项事实——环境变量、JSON 字段/嵌套、匹配字符串——是框架的契约，不是 Superpowers 的，因此必须自行获取。阅读框架钩子文档，或实验探明：注册一个一次性的会话启动钩子，转储其环境并发出一个标记，然后观察哪个环境变量标识框架、框架是否以及如何摄取你的 stdout。写下真正的分支之前先把这些钉死。

**形态 B——在代码中拼装字符串，再作为用户消息注入。** 这里你自行构建引导程序：读取 `SKILL.md`，剥离其 YAML frontmatter，拼装 `<EXTREMELY_IMPORTANT>` + 一段简短前言（技能已加载、不得再次调用）+ 剥离后的正文 + 内联工具映射 + `</EXTREMELY_IMPORTANT>`。参考实现之间有一处分歧：OpenCode 的前言说“不要使用 skill 工具……”（假设有 `skill` 工具），而 pi 的只说“不要再次尝试加载 using-superpowers”。若你的框架没有技能工具，采用 pi 的措辞，而非 OpenCode 的。

把结果作为**用户角色消息**注入，而不是系统消息——系统消息每回合重复会膨胀 token（#750），多条系统消息还会破坏部分模型（#894）。有三点必须复刻：

- **去重守卫。** 生命周期回调可能反复触发（OpenCode 的 transform 在*每个*代理步骤运行；pi 的 `context` 每回合触发）。注入前检查引导标记是否已存在，已存在则跳过。（参考实现选用了不同标记——pi 用自定义字符串，OpenCode 用 `EXTREMELY_IMPORTANT` 标签；匹配标签更稳健，因为不需要框架专属常量。在模块级别缓存引导内容，避免每次调用都重新读取并解析 `SKILL.md`（#1202）。）
- **上下文压缩。** 若框架会压缩/摘要历史，压缩后要重新注入。pi 在每次 `context` 调用时重新注入，并把消息插入在所有开头的压缩摘要消息*之后*。OpenCode 依赖其逐步骤重注入加上去重守卫。
- **消息对象形态因框架而异——摸清你自己的，不要照抄字面量。** 两份参考使用*互不兼容*的形态：pi 构建 `{ role, content: [{ type, text }], timestamp }`；OpenCode 操作 `message.info.role` 和 `message.parts[]`。从框架 API 找到消息形态；逐字照抄参考的对象字面量会静默失败。

**形态 C——把扩展的上下文文件指向引导程序；不拼装任何内容。** 没有注入器，因此你*不*剥离 frontmatter，也不构建包裹字符串。扩展附带的上下文文件（由清单声明——*不是*用户自己的全局文件）引入两样东西：`using-superpowers` 技能和框架的工具映射参考。`GEMINI.md` 用两个 `@` 包含完成这件事（`@./skills/using-superpowers/SKILL.md` 和 `@./skills/using-superpowers/references/<harness>-tools.md`）；框架原样加载，frontmatter 一并带入，而 `SKILL.md` 内部已自带 `<EXTREMELY-IMPORTANT>` 块。若你的框架没有包含语法，改为把内容内联进指令文件。Gemini **不附带**“已加载、勿再次调用”的前言——对 `@` 包含型框架而言，内容就是激活的指令集，不是模型会重新加载的技能。若发现你的框架确实会尝试再次调用，在指令文件中加一行字面说明（你没有其他代码途径可加）。

### 步骤 4——编写工具映射

把动作词汇翻译成框架的真实工具。覆盖以下每个动作（仅省略确实不适用的）：

- 读取文件
- 创建 / 编辑 / 删除文件（是一个 `apply_patch` 风格工具，还是分离的 write/edit？）
- 运行 shell 命令
- 搜索文件内容 / 按文件名查找（grep、glob）
- 抓取 URL / 网页搜索
- **分派子代理**，包括如何传递代理类型——以及启用它所需的任何配置开关
- **创建 / 更新待办**（旧的 `TodoWrite` 引用按此动作处理）
- **调用技能**——见步骤 5

**真实工具名从框架获取，绝不编造。** 若文档未列出，权威来源是框架本身：在实时会话中让模型“列出你能调用的每个工具的确切机器名，每行一个”，采用它报告的名称。

**框架如何找到 `skills/` 目录本身也是按框架区分的**——确认它，不要假设。可能的方式：清单中的 `skills` 路径字段（Codex 的 `"skills": "./skills/"`）；框架自动扫描的*同目录* `skills/`（路径字段在此被**忽略**——某真实框架只扫描与 `plugin.json` 并排的 `skills/`）；API/注册调用（OpenCode、pi）；或你搭建一个暂存目录，把清单与指向仓库 `skills/` 的**符号链接**配对，让安装器指向暂存目录（验证安装器会*解引用*符号链接并复制真实文件——依赖前用 `agy plugin validate`/`install` 或等价方式确认）。`skills` 路径字段*不*具备可移植性。

映射存放位置取决于形态：

- **形态 A：** 放在 `skills/using-superpowers/references/<harness>-tools.md`。代理通过引导程序找到它——`SKILL.md` 的“平台适配”小节链接各框架参考文件。（形态 A 框架没有指令文件；映射*不*内联进钩子输出。）
- **形态 B：** 映射通常内联进你注入的引导字符串（见 `superpowers.js` 中的 `toolMapping` 常量）。pi 两处都维护——`piToolMapping()` 内联**和** `references/pi-tools.md`。若在两处维护，两处都要更新，否则移植只做了一半。
- **形态 C：** 放在 `references/<harness>-tools.md`，并把它引入始终加载的指令文件（例如 `GEMINI.md` `@` 包含 `gemini-tools.md`）。

你还可以在 `SKILL.md` 的“平台适配”小节加一行指向你的框架，让阅读引导程序的代理知道映射在哪里。这是移植允许对 `SKILL.md` 做的唯一一处修改——仅因为该小节是指针列表，而非行为塑造内容。它不违反“不编辑技能正文”规则（第 1 部分）；不要触碰任何技能中的其他内容。（该列表是便利指针，不是完整注册表——并非每个框架都在列。）

### 步骤 5——处理没有原生技能工具的框架

`using-superpowers/SKILL.md` 告诉模型*绝不要用文件工具手动读取技能文件——始终使用你平台的技能加载机制*。要点是“不要绕开机制”，而不是“不要使用文件读取”。什么算“你平台的机制”取决于框架——对没有技能工具的框架，文档记载的机制*就是*读取 `SKILL.md`。因此在那里读取它是遵守规则，而非违反规则。区分三种情形：

1. **原生 `Skill` 风格工具**（Claude Code、Copilot CLI、Gemini 的 `activate_skill`）：映射指向该工具。
2. **有原生技能*发现*，但无 `Skill` 工具**（pi、Antigravity）：框架能找到并列出技能，但模型无法调用工具加载。把技能安装到框架扫描的位置（pi 在包清单的 `pi.skills` 中声明；OpenCode 通过其 `config` 钩子；`agy plugin install` 复制进去），并告知模型：技能适用时，通过**文件读取工具读取其 `SKILL.md`** 来加载——这是此处认可的机制，即 `references/pi-tools.md` 中陈述的方式。

   **引导程序本身，优先选择框架每个会话都加载的东西（第 6 部分）**——清单中有 `contextFileName` 风格字段的已声明上下文文件。Antigravity 没有此类字段，其余选项付出大于收益，因此它使用下面展示的技能索引：
   - 其钩子没有会话启动事件。`PreInvocation` 在每次模型调用前运行；它注入的 `ephemeralMessage` 在下一次调用时被丢弃，`invocationNum` 每个用户回合重置。按 `invocationNum == 0` 且 `initialNumSteps == 1` 门控的 `userMessage` 每段对话恰好注入一次，但 agy 仍会在每次模型调用时启动钩子进程。钩子中不设置 `${PLUGIN_ROOT}`（它们从插件根目录运行）。`hooks.json` 必须位于插件根目录；没有清单字段可以移动它。
   - 它每个会话从插件加载 `rules/*.md`，但从 git 仓库安装的框架共享其根目录，Cursor 就是其中之一：它也会加载插件附带的任何 `rules/*.md`。共享插件根目录中的文件对读取该根的所有框架可见——添加之前先检查。

   **兜底——展示出的技能索引。** 若没有上下文文件字段，但框架在会话启动时展示每个已安装技能的名称 + 描述，那么你*既不需要*内置索引，也不需要运行时列表指令——框架就是索引，`using-superpowers` 自身展示出的描述即可触发模型加载它。这比已声明上下文文件软；与上下文文件 / 钩子 / 进程内注入器相比，它有两点*不*提供，两点都要考虑到：
   - **它引导的是*触发*，不是*工具映射*。** 注入器每个会话把 `<harness>-tools.md` 与 `using-superpowers` 一并前置。这里没有东西注入映射——模型只看到技能*描述*，需要工具名时必须*读取*你的 `references/<harness>-tools.md`。它可行是因为技能命名动作（模型行动时读取映射），但比注入软。确保映射从模型加载的内容中可达——例如从 `SKILL.md` 的平台适配小节链接，并随技能一并安装——而不是只躺在仓库里。
   - **触发是否发生没有结构性保证。** 没有 `<EXTREMELY_IMPORTANT>` 包裹，没有去重，压缩后没有重注入——触发取决于模型是否选择依据索引中看到的描述行动。这正是此处强制要求验收测试的原因：它是*唯一*的保证，因此要在用户实际使用的模型上运行，而不只是最强的那个。
3. **完全没有技能系统：** 没有可注册的东西，*唯一*机制是模型按需读取 `SKILL.md`。但模型读不到找不到的东西：`using-superpowers/SKILL.md` **不会**枚举可用技能，因此模型单凭它无法知道存在哪些技能及其触发条件。你必须提供一条发现路径。两个选项，持久性不同：(a) 生成技能索引（每个 `skills/*/SKILL.md` 的 `name` + `description` frontmatter），连同工具映射放在 `<EXTREMELY_IMPORTANT>` 包裹内部（上文形态 B 配方），使其受去重守卫覆盖——但构建时索引会随技能新增而过时；(b) 指示模型在运行时列出 `skills/*/SKILL.md`，读取其 frontmatter 找到匹配——较慢但永不过时。除非有理由不选，否则优先 (b)。两者都没有的话，无技能系统的移植加载了引导程序，却静默地从不触发任何其他技能。

在情形 2 和 3 中，在工具映射中明说读取 `SKILL.md` 是认可路径，以免模型以为自己违反了“绝不读取技能文件”规则。不要在没有技能系统的框架中寻找 `skillPaths` 风格的注册 API——情形 3 中并不存在。

### 步骤 6——添加测试

对齐既有按框架区分的测试风格：

- **形态 A：** 断言钩子 stdout 具有你的框架消费的确切 JSON 结构，且包含引导程序。见 `tests/hooks/test-session-start.sh`，它校验每个框架的输出形态。
- **形态 B：** 单元测试伪造框架插件 API，断言生命周期处理函数已注册、引导程序注入一次、去重守卫生效，以及（如相关）压缩重注入生效。见 `tests/pi/test-pi-extension.mjs`。参照 `tests/opencode/` 风格添加隔离安装集成检查。
- 若引导程序有缓存，测试文件缺失时缓存的行为（见 OpenCode 缓存测试）。

这些自动化测试覆盖接线；步骤 7 中实时 tmux 运行才证明集成确实能触发技能。

### 步骤 7——本地安装，然后驱动实时实例验证

靠读代码无法确认移植可行。你必须加载进行中的移植运行框架，观察真实会话——这也是产出 PR 所需会话记录的方式。

**本地安装。** 让框架的*本地*实例指向你的工作树，而不是已发布的构建：

- **形态 A / C：** 从本仓库本地路径安装插件/扩展（或把其目录符号链接到框架查找位置）。在框架文档中找到“从本地目录 / git 检出安装”的路径。
- **形态 B：** 注册本地模块——例如 `opencode.json` 中指向本地路径的 `plugin` 条目，或 pi 从仓库解析 `package.json` 字段。

每次修改后重新安装并重启框架，因为引导程序在启动时加载。

**用 tmux 驱动。** 多数框架是交互式 REPL/TUI，无法通过管道 stdin 驱动，因此在 detached tmux 会话中运行框架，用 `send-keys` / `capture-pane` 控制。框架可能宣传非交互的“跑一条提示词”模式（例如 `opencode run "..."`）——冒烟检查可以试试，但**不要依赖**：这些模式经常不稳定、受鉴权门控或信任门控限制（某真实框架的 `--print` 模式每次都挂起超时、无输出）。准备好在 tmux 中完成*一切*，包括冒烟检查。

**先清开门禁，否则 tmux 会静默停滞。** 许多框架在首次运行时阻塞于引导流程、“是否信任此文件夹？”提示、沙箱模式或权限门禁——detached tmux 会话只会干等，不报错。运行前，预先信任你的临时目录（在框架设置/配置中），或准备好通过 `send-keys` 回答这些提示，并在首次 `sleep` 中计入框架启动时间。

```bash
# 1. 在一次性项目目录中 detached 启动框架
mkdir -p /tmp/port-smoke
tmux new-session -d -s port-test -c /tmp/port-smoke '<harness-launch-command>'

# 2. 等待初始化——真实 TUI 比你想的慢（模型握手 10 秒以上）；自行调优。
#    然后在输入提示词之前，截取并清除任何阻塞模态框：首次运行引导和“信任此文件夹？”是模态的，
#    期间发送的按键会选中菜单项，而不是输入提示词。
sleep 12
tmux capture-pane -t port-test -p          # 是否有引导/信任提示？先用 send-keys 回答
# （例如 tmux send-keys -t port-test Enter   # 接受信任提示——先查看再假设）

# 3. 冒烟检查：模型是否知道自己拥有 superpowers？
#    文本和 Enter 作为分开的 send-keys 发送，中间留一拍——
#    一起发送在某些 TUI 上会竞态（Enter 先于文本落地）。
tmux send-keys -t port-test 'What are your superpowers?'; sleep 0.4; tmux send-keys -t port-test Enter
sleep 5
tmux capture-pane -t port-test -p          # 回复应显示它知道自己的技能

# 4. 验收测试：原样提示词（注意转义的撇号），新会话
tmux send-keys -t port-test 'Let'\''s make a react todo list'; sleep 0.4; tmux send-keys -t port-test Enter
# 轮询直到回合结束——每隔几秒重新截取，不要只截一次
sleep 8
tmux capture-pane -t port-test -p          # 通过 = 写代码之前触发 brainstorming

# 5. 为 PR 保存会话记录，然后清理
tmux capture-pane -t port-test -p > /tmp/port-smoke/transcript.txt
tmux kill-session -t port-test
```

此处容易踩的 tmux 坑：启动后等待再首次截取；提示词文本和 `Enter` 作为*分开*的 `send-keys` 调用，中间短 `sleep`（一起发送在某些 TUI 上竞态）；`Enter` 是键名，不是 `\n`；代理回合需要时间，因此**循环轮询 `capture-pane`**，而非只截一次；`capture-pane` 只显示可见面板，长对话以框架自身的会话记录/日志文件为准；完成后务必 `kill-session`。

若冒烟检查显示模型*不*知道自己拥有 superpowers，引导程序未加载——先修复这个，再考虑验收测试。

---

## 第 6 部分——分发与发布

仓库中可运行的集成，在真实用户能够安装之前都不可用。分发方式因框架生态而异——找到你的对应项：

| 渠道 | 示例 | 你要做的事 |
|---|---|---|
| 原生插件市场 | Claude Code | 注册到 `.claude-plugin/marketplace.json`；用户 `/plugin install`。外部 `superpowers-marketplace` 仓库是用户安装的事实来源——发布步骤见 `CLAUDE.md`。 |
| 脚本同步的外部市场 fork | Codex | `scripts/sync-to-codex-plugin.sh` 把受版本跟踪的插件文件 rsync 到另一个 fork 仓库并开 PR。阅读其包含/排除清单，确保发布正确的目录树（它刻意丢弃仓库内部目录和其他框架的点目录）。 |
| Git URL 扩展安装 | Gemini、Kimi Code、OpenCode | 用户通过 git URL 安装（`gemini extensions install …`；Kimi Code `/plugins install …`；`opencode.json` 的 `plugin` 数组条目）。记录确切命令。 |
| 包清单字段 | pi | 通过仓库根 `package.json` 中的字段声明；用户通过框架的包命令安装。 |
| Git URL 插件安装 + 市场 | Antigravity (`agy`) | 用户运行 `agy plugin install https://github.com/obra/superpowers`。agy 读取 `.antigravity-plugin/plugin.json`，其市场字段（`displayName`、`logo`、`suggestedPrompts`、`version`、`author`）同时驱动 Antigravity 市场列表。没有该清单时，agy 回退导入 `gemini-extension.json`。 |

随后：

- **插件安装器可能静默剥离*未声明*的文件——因此引导程序必须是安装器*认识*的文件，绝不能是用户配置编辑。** `plugin install` 通常只复制其已知组件（skills/agents/commands/mcp/hooks/context），丢弃其余内容；清单未声明的上下文文件在安装中直接消失。解决办法**不是**放弃并写入用户配置（**规则 2**）——而是把引导程序声明为受认可的组件。按升级顺序：
  - **附带清单声明的上下文文件。** 若框架有 `contextFileName` 风格字段（扩展声明、每个会话加载的文件），那是最干净的引导程序：声明它，安装器会保留它，框架也会加载它。安装时从实时 `using-superpowers/SKILL.md` + 工具映射（用 `<EXTREMELY_IMPORTANT>` 包裹）生成它，使已安装引导程序永不漂移。**用标记验证**安装器保留了该文件且框架加载了它：清单未声明的文件可能作为未识别内容被剥离。
  - **否则依靠已安装的 `using-superpowers` 技能本身。** 若框架在会话启动时展示每个已安装技能的名称 + 描述，`using-superpowers` 描述（"Use when starting any conversation…"）可提示模型加载它——安装该技能*就是*引导程序。更软（无保证包裹；携带触发但不含工具映射——见步骤 5），因此有已声明上下文文件时优先采用。
  - 两者都不可行，说明该框架暂无法干净支持——**如实说明**并上报，而不是手工编辑用户配置。
- **打包器可能剥离可执行权限位——技能正文通过解释器调用内置脚本。** 部分市场打包和安装路径会丢失 Unix 文件模式：Codex 市场缓存把 SDD 辅助脚本交付为 `0644`（#2040、#2134），MiniMax Code 市场把每个文件打包为模式 `600`。技能中裸写 `scripts/foo.sh` 或 `./foo.js`，在该框架上就会以 `Permission denied` 失败，即便仓库目录树记录为 `100755`。因此 `skills/**/*.md` 中每次脚本调用都通过解释器书写——`bash scripts/start-server.sh …`、`bash scripts/review-package …`、`node ./render-graphs.js …`；运行兄弟脚本的脚本同样处理（#2134）。不要把前缀“整理”掉，也不要诉诸打包侧 `chmod`：模式丢失发生在消费方一侧，只有调用形式能扛过去。
- **撰写安装文档。** 一份 `docs/README.<harness>.md` 和/或 `.<harness>/INSTALL.md`（见 `docs/README.opencode.md` 和 `.opencode/INSTALL.md`），加上顶层 `README.md` 中的安装小节。唯一受支持的安装动作是**运行框架自身的安装命令**（`agy plugin install`、`gemini extensions install`、`/plugin install` 等）。手工复制技能文件和编辑用户全局/个人配置*都*禁止（规则 2 / PR 规则）。若框架根本没有安装命令——唯一表面是用户自有的配置文件——则未通过“经安装机制交付”规则，应当上报，而不是附带一个编辑用户文件的安装器。
- **登记版本。** 若你的框架引入了*新的*带版本清单，把其路径和版本字段加入 `.version-bump.json`，使 `scripts/bump-version.sh` 保持同步（阅读该文件查看当前跟踪项）。未登记到该处的新清单会发布过时版本。若你的框架复用已跟踪文件——pi 自声明于仓库根 `package.json`，该文件已在列——则无需新增。
- **若没有既有渠道契合，你是在新建一个。** 四行中可能没有一行匹配你的框架。若需要 Codex 风格的外部 fork 同步，`scripts/sync-to-codex-plugin.sh` 是可克隆的模板（注意其锚定的包含/排除清单和 PR 自动化）。每次新增按框架区分的目录时，把它加入*其他*框架的同步排除列表（例如 `sync-to-codex-plugin.sh` 的 EXCLUDES 列表），避免你的点目录泄漏进它们的分发。

---

## 第 7 部分——跨平台 / Windows

仅与 shell 钩子形态相关。`hooks/run-hook.cmd` 是多语言文件：单个文件同时是合法的 Windows 批处理脚本和 Unix shell 脚本。在 Windows 上，`cmd.exe` 运行批处理部分，定位 `bash`（Git for Windows，然后是 PATH 中的 `bash`）并运行指定钩子脚本；若找不到 bash，干净退出，框架仍可工作，只是没有注入。在 Unix 上，开头的 `:` 使批处理块成为空操作，shell 直接运行脚本。

它强制两条规则，你必须遵守：

- **钩子脚本不带扩展名**（`session-start`，而非 `session-start.sh`）。Claude Code 在 Windows 的处理会给任何含 `.sh` 的命令前置 `bash`，导致双重调用。钩子脚本命名不带扩展名。
- 不要为各操作系统编写钩子脚本变体。一个无扩展名 bash 脚本加多语言包装器即可覆盖三个平台。

`hooks/run-hook.cmd` 本身是权威实现——阅读它。分发器模式的背景和原理见 `docs/windows/polyglot-hooks.md`。

---

## 第 8 部分——提交 PR

- 目标分支为 **`dev`**。每个 PR 一个框架。
- 填好 PR 模板的 **"New harness support"** 小节，粘贴完整验收测试会话记录（展示 `brainstorming` 自动触发的 "Let's make a react todo list" 会话）。没有这份证明的 PR 将被关闭。
- Superpowers 是零依赖插件。不要添加第三方运行时依赖。新增框架是贡献规则允许的唯一豁免，即便如此也只保留集成严格所需的内容——编译时消除的纯类型导入可以；运行时包不行。
- 不要触碰技能正文（第 1 部分）。若你发现自己在编辑某个 `SKILL.md` 才能让移植工作，修复应放在工具映射中。

---

## 附录 A——参考集成（当前）

以此为实时索引；存疑时读文件，而不是看这张表。

| 框架 | 入口点 | 引导机制 | 工具映射 | 测试 | 分发 |
|---|---|---|---|---|---|
| Antigravity (`agy`) | `.antigravity-plugin/plugin.json` | 展示出的技能索引：`using-superpowers` 的描述触发它（不存在会话启动钩子事件） | `references/antigravity-tools.md` | `tests/antigravity/` | `agy plugin install` git URL；Antigravity 市场 |
| Claude Code | `.claude-plugin/plugin.json` + `hooks/hooks.json` | shell 钩子 → `hooks/session-start`（`hookSpecificOutput.additionalContext`） | 原生 `Skill` 工具；无需适配文件 | `tests/hooks/` | 市场 |
| Codex | `.codex-plugin/plugin.json`（声明空 `hooks`） | 原生技能发现（无会话启动钩子） | `references/codex-tools.md` | `tests/codex/`、`tests/codex-plugin-sync/` | fork 同步（`scripts/sync-to-codex-plugin.sh`） |
| Cursor | `.cursor-plugin/plugin.json` + `hooks/hooks-cursor.json` | shell 钩子 → `hooks/session-start`（`additional_context`） | 无需（与 Claude Code 兼容的工具表面） | `tests/hooks/` | 手工维护 |
| Copilot CLI |（共享 Claude Code 钩子路径；`COPILOT_CLI` 环境变量） | shell 钩子 → `hooks/session-start`（`additionalContext`） | 无需（与 Claude Code 兼容的工具表面） | `tests/hooks/` | — |
| Gemini CLI | `gemini-extension.json` + `GEMINI.md` | 指令文件 `@` 包含引导程序 + 映射 | `references/gemini-tools.md` | — | `gemini extensions install` |
| Kimi Code | `.kimi-plugin/plugin.json` | 清单 `sessionStart.skill` 加载 `using-superpowers` | 清单中内联 `skillInstructions` | `tests/kimi/` | 市场或 `/plugins install` GitHub URL |
| OpenCode | `.opencode/plugins/superpowers.js`（包安装时为根 `package.json` 的 `main`；V2 目录形式为根 `index.js` 再导出） | 进程内：`config` 钩子注册技能目录；`experimental.chat.messages.transform`（V1）/ `session.hook` 挂钩 `context`/`compaction`/`generate`（V2）注入用户消息 | 内联于 `superpowers.js` | `tests/opencode/` | `opencode.json` 的 `plugin`（V1）/ `plugins`（V2）git URL |
| pi | `.pi/extensions/superpowers.ts` | 进程内：包清单注册技能；`context` 事件注入用户消息；生命周期标记 + 压缩感知 | `piToolMapping()` 内联**和** `references/pi-tools.md` | `tests/pi/` | 仓库根 `package.json` 字段 |

## 附录 B——曾让移植者踩坑的事项

- **手动开启不算移植。** 若人类伙伴必须逐会话做任何操作才能获得 Superpowers，验收测试失败。重读第 2 部分。
- **JSON 字段错误 → 静默失败或双重注入。** 仅形态 A。确认确切字段/嵌套；Claude Code 读取两个字段且不去重。
- **钩子配置模式因框架而异。** 形态 A。Cursor 的 `hooks-cursor.json` 与 Claude Code 的完全不同（`version`、小写 `sessionStart`、相对命令、无 `matcher`/`type`/`async`）。对齐最接近的既有文件。
- **插件根目录环境变量因框架而异。** 形态 A。钩子命令使用 `${CLAUDE_PLUGIN_ROOT}`（Claude）或相对路径（Cursor）。使用框架导出的变量；脚本自行重新推导根目录。
- **系统消息注入。** 形态 B 刻意注入*用户*消息（#750、#894）。不要“改成”系统消息。
- **首次提示词后解除注入。** 若框架的 transform 输出不保存到会话历史（pi 的 `context` 结果不保存），引导程序必须注入每次 provider 请求。在 pi 的 `agent_end` 这类按提示词事件上清除的标记，会在首个提示词后丢弃引导程序（#2083）。
- **消息对象形态因框架而异。** 形态 B。pi 和 OpenCode 使用互不兼容的形态；摸清你自己的，不要照抄参考的对象字面量。
- **寻找不存在的技能注册 API。** 没有技能系统（不只是没有 `Skill` 工具）的框架没有可注册的东西——模型按需读取 `SKILL.md`。不要假设存在 `skillPaths` 等价物。
- **映射在两处维护。** 进程内插件的映射可能既在内联处、又在 `references/` 文件中（pi）。两处都要更新。
- **“绝不读取技能文件”那句话。** 它的意思是“不要绕开你平台的技能加载机制”，不是“不要使用文件读取”。在无技能工具的框架上，该机制*就是*读取 `SKILL.md`——在映射中明说（第 5 部分）。
- **Windows 上的 `.sh`。** 钩子脚本保持无扩展名（第 7 部分）。
- **技能正文中裸写 `scripts/foo.sh`。** 打包器可能剥离执行位（第 6 部分）。内置脚本以 `bash scripts/foo.sh` / `node scripts/foo.js` 调用。
- **版本未登记。** 未加入 `.version-bump.json` 的新清单发布过时版本（第 6 部分）。
- **为适配框架而编辑技能。** 绝不可以。修复放在工具映射中。
