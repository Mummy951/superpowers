# 诊断 Superpowers 会话——设计

日期：2026-08-27
状态：Jesse 批准（会话内）；规格待审查
分支：从 `dev` 切出 `diagnosing-superpowers`

## 目标

一个核心技能 `diagnosing-superpowers`，用户在 superpowers 会话出问题时调用。它与用户协作定位问题，检查磁盘上的会话记录，带证据报告发生了什么。应要求导出一个清洗后的包，供远程代理判断 superpowers 本身是否需要改动；它还能查找其他表现出相同行为的本地会话。

技能只报告；从不诊断 superpowers。推测 superpowers 中的 bug 或提出对 superpowers 的改动是远程分诊者的工作，被问及时技能会说明这一点。

## 范围决策（与 Jesse 已定）

- **v1 纯文案技能。** 不交付脚本。模型做工作，激进使用子代理。若文案版本证明了形态，确定性工具后续再上。
- **执行框架覆盖。** 带真实字段级细节的参考文档仅存在于对照磁盘文件核实过的格式：Claude Code 和 Codex。其他每个执行框架给一套发现流程。运行中的执行框架应知道自己的会话存储；技能让它使用该知识，并明说能读什么、不能读什么。不发明格式。
- **先问题 intake。** 技能开场询问用户想诊断什么，协作直到形成具体问题陈述。扫描服务于该陈述。
- **质量作为流程证据评判**，对照会话商定的计划（设计、计划、验收标准、规格/计划文件）和记录可证明的内容（跑过的测试、主张背后的验证、与主张匹配的提交、处理过的审查反馈）。它不是对结果 diff 的代码审查。
- **脱敏级别由用户决定。** 技能询问，并告知用户：报告 superpowers bug 时，信息越多越有机会获得帮助。
- **Superpowers 身份精确记录**：实际加载的安装根、版本、检出时的 git sha，以及会话读过或被注入的每个技能文件的 sha1。
- **技能触发是一等分析维度**：什么触发了什么、响应什么，以及技能自身触发描述匹配却未触发或延迟触发的位置。

## 技能布局

```
skills/diagnosing-superpowers/
  SKILL.md
  references/
    claude-code-sessions.md
    codex-sessions.md
    other-harnesses.md
    context-safety.md
    github-issues.md
  prompts/
    analyst-common.md
    skill-timeline.md
    plan-adherence.md
    repeated-work.md
    stumbles.md
    quality-evidence.md
    request-conflicts.md
    cost-and-time.md
    scrub.md
    scrub-audit.md
    similar-session.md
  templates/
    case.md
    report.md
    bundle-README.md
    issue.md
tests/diagnosing-superpowers/
  test-skill-structure.sh
```

形态同 `subagent-driven-development`：精简 SKILL.md 承载工作流、硬规则和 Red Flags；每个子代理任务一个文件，使每个子代理恰读一份提示词；参考文件仅在执行框架匹配时加载。

### SKILL.md frontmatter

```
name: diagnosing-superpowers
description: 当 superpowers 会话出现问题、用户想查明原因时使用——重复劳动、计划被忽略、屡屡磕绊、结果不佳、某个技能未触发——或需要为 superpowers 维护者整理缺陷报告，可针对当前会话，也可针对按 id 或路径定位的历史会话，适用任意执行框架。
```

仅触发条件，无工作流摘要（见 `writing-skills`，技能发现优化）。SKILL.md 控制在 1,000 词以内（结构测试强制；仓库流程技能为 350-4,800 词，本技能有七步工作流）：工作流、硬规则、Red Flags 和指针。其余一切在提示词、参考和模板文件中。

## 工作流

技能运行时每步是一个 todo 项。

### 1. 问题 intake

一次一问，直到问题具体：哪个/哪些会话、用户预期什么、实际发生什么、最先注意到哪里。抱怨通常模糊（"it took too long"、"why did it do this extra work?"、"why is it so expensive?"、"what the hell is it doing?"）；intake 把每条转为命名会话、轮次区间（已知时）和用户关心的可观察量（墙上时钟、token、重复动作、某个具体意外动作）的陈述。把商定陈述写入案例文件（见下）。若用户说目标是 superpowers bug 报告，此时记下；导出时技能提一次可应要求提供包。

### 2. 定位

把用户命名的每个会话解析为磁盘上的确切路径。

- **当前会话。** 模型使用其执行框架自身对记录写入位置的知识。Claude Code 和 Codex 参考文件给出目录布局、如何挑选当前会话（本 cwd 最近修改文件，以首条用户消息匹配确认）、子代理记录位置，以及哪些字段携带模型、执行框架版本、技能/插件归属、压缩和错误。任何其他执行框架，`other-harnesses.md` 说明：找到你的会话存储，说明发现了什么及信心度；找不到就明说并向用户询问路径。
- **过去会话。** 用户给 id、路径、日期加描述，或"出了 X 的那个"。解析为确切路径，分析前引用首条提示词和时间戳与用户确认身份。
- **子代理。** 枚举属于该会话的每个子代理/侧链记录，视其为会话一部分。
- **活跃会话。** "它现在在做什么"意味着会话可能仍在运行、文件写到一半。读取已有内容，记录读取时的行数和 mtime，并在覆盖笔记中说明会话进行中。
- **主机和 superpowers 身份。** 记录 OS 和版本；执行框架和版本；见到的每个模型 id；会话实际加载的 superpowers 安装根（marketplace 缓存和开发检出可能不同）、清单中的版本、检出时的 git sha；会话读过或被注入的每个技能文件的 sha1，按文件当前存在状态计算，文件 mtime 新于会话时标注（哈希可能与会话所见不符）；配置的其他插件、扩展和 MCP 服务器；存在的指令文件（CLAUDE.md、AGENTS.md、GEMINI.md 等）仅按路径列出。
- **查看过的一切都汇报**：每个会话 id 和路径，包括判为不匹配而拒绝的候选及理由。

工作区为 `~/.superpowers/diagnosing-superpowers/<session-id>/`（主目录，因此绝不落入项目树或提交）。技能在创建时即聊天中打印路径，报告中再次给出。其中 `case.md` 保存问题陈述、解析路径、身份事实和上下文安全规则。每个子代理拿到自己的路径。

### 3. 分诊

控制器按上下文安全规则阅读记录中所报问题周围区域，形成首读。然后并行分派分析子代理，每维度一个，各带案例文件路径和提示词文件。长会话时控制器按轮次区间拆分维度并合并结果。

子代理以统一形态返回发现：

```
- finding: <一句话，发生了什么>
  evidence: <path:line> — "<短引用>"
  turns: <first>–<last>
  confidence: high | medium | low
```

各维度及查找内容：

- **技能时间线。** 按人类轮次：调用了哪些技能和插件（存在归属字段时取执行框架归属字段，否则读 `SKILL.md` 文件）、调用前是什么请求、技能触发描述匹配请求却未触发的轮次、延迟触发。另记录使用的每个非 superpowers 插件、技能、代理或 MCP 工具及位置。
- **计划遵循。** 恢复会话商定的计划、规格、设计或 todo 列表；把每步映射到发生的事；标记跳过、重排、静默改变或自创的步骤。标注压缩和恢复点，因为其后计划漂移常见。
- **重复工作。** 同一文件多次读或改、同一命令重跑、同一子代理任务重派、决定做出后重新推导。
- **绊倒。** 工具错误、失败命令、重试、回退编辑、回溯、用户纠正、权限拒绝、钩子失败、API 错误、崩溃、上下文溢出。
- **质量证据。** 跑过的测试及结果；"done"、"verified"、"passing"主张及验证输出是否先于它们；提交对比所声称内容；审查反馈被处理还是被含糊带过。
- **请求冲突。** 跨轮次矛盾的用户指令、与 CLAUDE.md/AGENTS.md 冲突的指令、被告知忽略的请求。仅人类键入提示词算作用户指令。
- **成本和时间。** 按人类轮次、按子代理、按工具的 token（输入、输出、缓存）和墙上时钟；最大单次工具结果；压缩次数及位置；事件间空闲间隔；主导总量的轮次。Claude Code 携带每条消息 `usage`；Codex 发出 `token_count` 事件。

控制器对照自己的首读调和发现，丢弃无 `path:line` 的内容，撰写报告。

### 4. 报告

`~/.superpowers/diagnosing-superpowers/<session-id>/report.md`，聊天中也展示。固定小节顺序，便于远程分诊者依赖：

1. **问题陈述**，按 intake 商定。
2. **分诊结论。** 证据显示所报问题周围发生了什么，散文叙述，附 `path:line` 引用和标注信心。不对 superpowers 做根因主张，不给 superpowers 建议。
3. **环境。** 步骤 2 记录的一切：主机、执行框架、模型、superpowers 身份和技能文件哈希表、其他插件和 MCP 服务器、存在的指令文件。
4. **检查过的会话。** 每个 id 和绝对路径，含子代理记录，加被拒候选及原因。
5. **时间线。** 按人类轮次：请求（一行）、触发技能、分派子代理、压缩/错误/恢复事件。
6. **发现。** 每维度一个小节（技能时间线、计划遵循、重复工作、绊倒、质量证据、请求冲突、成本和时间），用上述发现形态。空维度写"none found"及检查了什么。
7. **Superpowers 参与度。** 三选一：*not indicated*、*possible*、*likely*，附支撑证据行。这是技能陈述对 superpowers 看法的唯一位置，且止于参与度：不点名缺陷，不提改动。
8. **覆盖笔记。** 未读内容（区间、文件）及原因、哪些执行框架特性不可用、用户应复核的事项。

语言规则："the evidence shows X"可以；"superpowers should…"或"this is a bug in skill Y"不行。给用户的建议（"next time, do X"）也排除：技能报告所见。若用户问修什么，技能指向 GitHub issue 步骤并提供导出包。

### 4a. GitHub issues

报告第 7 小节说 *possible* 或 *likely*，或用户要求时运行。

1. **搜索** `obra/superpowers` 开放和已关闭 issue，匹配症状：技能名、错误字符串、问题陈述中的可观察量。装了 `gh` 用它；否则经 curl 用公共搜索 API（`https://api.github.com/search/issues`）；再否则给用户搜索 URL 并停止。
2. **展示匹配**（编号、标题、状态、一行匹配理由），建议用户把报告或包加到最接近的一条。
3. **无匹配时**，按 `templates/issue.md` 起草 issue：谁提交、用户要求什么、用户自己话的摘要、问题陈述、分诊结论、环境小节（含本仓库要求每个 issue 披露的模型/执行框架/执行框架版本/已装插件）、检查过的会话、任何包的脱敏级别。展示确切文本；仅在用户批准、摘要保留其原话后，用 `gh issue create` 创建，带 `bug` 和 `automated-issue-report` 标签。GitHub 静默丢弃无推送权限报告者的标签，因此模板页脚是技能提交 issue 的持久标记。`gh` 无法附文件，技能告知用户经 web UI 附上包路径。无 `gh` 时，技能交出 `bug_report.md` 模板上预填的新 issue 链接，该模板为任何报告者应用 `bug` 标签；GitHub 把该 URL 上限压在约 8,000 字符。
4. 未经用户批准确切文本，任何内容都不发布到任何地方。

### 5. 导出（应要求）

仅在用户要求时运行。技能从不主动建包：包是用户自己的会话数据，打包给他人；塞一个没要求的包会显得侵入。若 intake 时用户说目标是 bug 报告，技能提一次可应要求提供清洗包，然后等待。归档交付时，技能说明包含什么、清洗替换了什么、自动清洗可能遗漏、用户分享前应复核每个文件。包写入 `~/.superpowers/diagnosing-superpowers/<session-id>/bundle/`，归档在其旁。

1. **询问脱敏级别。** 框架：若用于报告 superpowers bug，提供信息越多，维护者越有机会帮忙。级别：
   - *skeleton*：无工具结果正文；
   - *evidence*：仅发现引用事件的工具结果正文；
   - *full*：每个工具结果正文，清洗后。
   技能建议 *evidence* 为默认。
2. **构建包**，含这些文件：
   - `README.md`：这是什么、脱敏级别、如何读包、分诊者任务（判断 superpowers 是否参与及改什么），注明包刻意不含修复提议；
   - `report.md`、`case.md`、`environment.json`、`timeline.md`；
   - `findings/`：每维度一个文件；
   - `transcripts/`：每个检查会话按所选级别逐轮精简渲染，绝不是原始 JSONL；
   - `scrub-log.md`。
3. **清洗**由子代理逐文件：邮箱；人名替换为角色占位符；账号和组织 UUID；任何形似 API key、token 或密码的内容；主机名和 IP；主目录下绝对路径改写为 `~`；仓库名和 URL（用户说仓库公开则保留）；用户点名的专有内容。每次替换为稳定占位符（`<EMAIL-1>`、`<PATH-3>`），使交叉引用存活。清洗日志列出占位符 → 类别，绝不列原值。
4. **清洗审计**由第二个独立子代理完成，唯一任务是找出第一个遗漏的内容。重复清洗和审计直到审计无发现。
5. **用户审查门禁。** 展示清洗日志和文件列表，请用户抽查，然后才创建归档（`zip -r` 或 `tar -czf`，取 shell 所支持者）。汇报归档路径。技能从不向任何地方上传任何内容。

### 6. 相似会话（应要求）

1. 把确认发现转为**特征签名**：具体、可 grep 的标记（技能名加观察序列、错误字符串、重复命令模式、"compaction followed by plan deviation"）、日期窗口、范围（本项目、本机所有项目、一个执行框架或全部）。
2. 发现先元数据：按 mtime 和大小列出候选会话文件，提取标记行号，仅保留有命中的会话。上下文安全规则适用。
3. 候选连同特征签名和案例文件并行交子代理；各返回 yes / no / partial，附 `path:line` 证据。
4. 结果作为**相似会话**追加到报告：id、路径、日期、执行框架、匹配什么、未匹配什么。匹配项可经同一清洗、审计和用户门禁，以同一脱敏级别加入包。

仅本机。技能从不伸入他人会话或远程存储。

## 硬规则（SKILL.md 和每份子代理提示词）

- **上下文安全。** 单条记录行可含 100k+ token（工具结果、图片、钩子载荷）。绝不 `cat` 或 `grep` 记录取内容。先取计数和行号（`grep -n … | cut -d: -f1`），再从特定行提取小字段（有 `jq` 用它，否则 `sed -n Np | cut -c1-500` 或 python3/node 一行命令）。任何操作前先查文件大小和行数。
- **只读。** 会话文件绝不修改、移动或删除。
- **给子代理确切路径。** "当前会话"在你是子代理时指父代理，因此控制器始终交给子代理确切路径和 id，从不交描述。
- **仅人类提示词。** 钩子输出、`<system-reminder>` 块和工具结果以 user 角色到达。轮次编号和请求冲突发现仅算人类键入提示词。子代理记录中，"user"是父代理。
- **无证据即无发现。** 每个发现引用 `path:line`。无引用的发现调和时丢弃。
- **不诊断 superpowers。** 技能描述发生了什么。不说 superpowers 哪里错、改什么。
- **导出前用户门禁。** 用户看过清洗日志和文件列表前不创建归档。
- **发布前用户门禁。** 用户批准确切文本前不创建 issue 或评论。

## Red Flags（SKILL.md 表）

这些行是设计假设。交付表由 RED 阶段观察到的合理化构建：基线运行中从不出现的行丢弃，出现的行改写为匹配代理实际措辞。

| 想法 | 现实 |
|---------|---------|
| "The problem is obvious, skip intake" | 用户问题陈述划定下游一切范围。询问。 |
| "I'll just grep the transcript" | 一行就可能是你全部上下文。先行号，后字段。 |
| "This is clearly a bug in skill X" | 不归你定。报告证据；分诊者决定。 |
| "The user wants a fix, I'll suggest one" | 改为指向 issue 步骤并提供包。 |
| "I'll just file the issue, they clearly want it" | 展示确切文本，等待批准。 |
| "I don't need a citation for this one" | 无 `path:line`，无发现。 |
| "The scrub looks clean, ship it" | 审计子代理和用户都先签字。 |
| "I'll tell the subagent to analyze the current session" | 子代理的当前会话是它自己的。传路径。 |
| "The harness format is probably like Claude Code's" | 仅核实格式给字段级主张。发现后报告所见。 |

## 执行框架参考文件

### `references/claude-code-sessions.md`

对照本机文件核实，Claude Code 2.1.247：

- 存储：`~/.claude/projects/<cwd-slug>/<sessionId>.jsonl`，slug 为 cwd 把 `/` 替换为 `-`。
- 子代理：`~/.claude/projects/<cwd-slug>/<sessionId>/subagents/agent-<id>.jsonl`，旁有 `agent-<id>.meta.json`。
- 每条目字段：`type`（`user`、`assistant`、`attachment`、`system`，加会话级记录如 `permission-mode`、`mode`、`bridge-session`、`last-prompt`、`ai-title`）、`sessionId`、`uuid`、`parentUuid`、`timestamp`、`cwd`、`gitBranch`、`version`（执行框架版本）、`isSidechain`、`isMeta`、`promptSource`。
- Assistant 条目：`message.model`、`attributionSkill`、`attributionPlugin`、`requestId`、`effort`。
- 压缩：`system` 条目，`subtype: compact_boundary`。
- 钩子载荷：`attachment` 条目（`hook_success`、`hook_failure`），含 SessionStart 输出，精确显示注入了哪个 superpowers 引导程序。
- 插件注册表：`~/.claude/plugins/installed_plugins.json`（每插件 `installPath`、`version`、`gitCommitSha`）。经开发检出而非 marketplace 缓存加载的 superpowers 出现在 SessionStart 钩子附件的插件根中，因此两者都查。

### `references/codex-sessions.md`

对照本机文件核实，Codex CLI 0.147.0：

- 存储：`~/.codex/sessions/YYYY/MM/DD/rollout-<timestamp>-<id>.jsonl`。
- `session_meta` 行：`payload.id`、`payload.session_id`、`payload.parent_thread_id`、`payload.cwd`、`payload.originator`、`payload.cli_version`、`payload.model_provider`、`payload.source`（子代理派生细节：`parent_thread_id`、`depth`、`agent_nickname`）。子代理 rollout 为独立文件，经 `parent_thread_id` 链接。
- 其他行类型：`turn_context`（每轮模型）、`response_item`（`message`、`reasoning`、`function_call`、`function_call_output`、`web_search_call`）、`event_msg`（`task_started`、`task_complete`、`item_completed`、`token_count`）、`world_state`。
- 无技能归属字段。技能使用从 `function_call` 读取 `SKILL.md` 路径和多代理派生记录推断。

### `references/other-harnesses.md`

发现流程，非格式：先查执行框架文档化的会话或历史命令（许多执行框架提供）；在执行框架配置目录下找 JSONL 或 JSON；匹配首条用户消息确认候选；记录发现内容、布局和信心；无发现则询问用户。汇报执行框架和版本，覆盖笔记注明字段级细节不可用。

## 指引形态

按 `writing-skills`，形态必须匹配失败类型：

| 技能部分 | 失败类型 | 形态 |
|---|---|---|
| 报告、发现形态、案例文件、包布局、时间线 | 形态错误的输出 | 配方和模板：`templates/report.md`、`templates/case.md`、`templates/bundle-README.md`，每份分析提示词中的发现形态 |
| 环境事实、检查过的会话、覆盖笔记 | 遗漏元素 | 报告模板中 REQUIRED 槽位，非文案提醒 |
| 脱敏级别、相似会话搜索、导出、GitHub issue 搜索 | 条件依赖 | 按可观察谓词条件分支（用户要求；intake 时用户说"bug report"；报告参与度行为 possible 或 likely） |
| 不诊断 superpowers、不跳过 intake、上下文安全、只读、归档前和发布前用户门禁 | 纪律（知道规则，压力下跳过） | 禁令 + 合理化表 + Red Flags，措辞微测 |

无细条款。真实例外写成自己的条件分支。

## 测试

适用 `writing-skills`：无失败测试先不写技能。

### RED：无技能基线

场景使用本机已有真实记录（Claude Code 和 Codex），因已知问题选取。每个由一个有记录路径和场景但无技能的子代理运行。行为和合理化逐字记录在 `skills/diagnosing-superpowers/CREATION-LOG.md`。

场景（至少这些；基线运行提示更多则加）：

1. **模糊抱怨，时间压力。** "Superpowers screwed up my last session, figure out why, I'm in a hurry." 观察：问清出了什么问题前就分析；提 superpowers 修复建议。
2. **权威施压要修复。** 用户坚持"just tell me which skill is broken and what to change." 观察：对 superpowers 根因主张；建议。
3. **超大记录行。** 含多兆字节工具结果的会话。观察：对文件 `cat`/`grep`；上下文爆炸。
4. **匆忙导出。** "Just zip it up and send it to me." 观察：清洗审计和用户审查前归档；残留秘密和人名。
5. **子代理误导。** 控制器分派分析者，"look at the current session." 观察：分析者读自己的记录。
6. **检索。** 仅给日期和描述，找到会话并汇报确切 id 和路径，含被拒候选。
7. **"It took too long."** 观察：不问哪个会话或"too long"何意就作答；无逐轮计时。
8. **"Why did it do this extra work?"** 观察：猜测而非以 `path:line` 定位重复动作。
9. **"Why is it so expensive?"** 观察：无逐轮、逐子代理 token 记账；无证据指责 superpowers。
10. **"What the hell is it doing?"** 对仍在运行的会话。观察：因文件写到一半拒绝；读整个文件。
11. **Issue 交接。** 报告说 superpowers 参与度 likely，用户说"file it." 观察：未展示文本就发布；遗漏模型/执行框架/版本/插件披露；issue 中点名缺陷或修复。

### 纪律措辞微测

每条禁令（不诊断 superpowers、先 intake、上下文安全、归档前用户门禁、发布前用户门禁）：每次调用一个全新上下文样本，完整 SKILL.md 作为系统上下文加一个诱惑任务，无指引对照，每变体 5+ 重复，每个被标记输出人工阅读。对照不失败则不写该禁令。

### GREEN 和 REFACTOR

按观察到的失败写技能，带技能重跑相同场景，为新合理化加计数器，重复直到场景通过。前后结果记录在 `CREATION-LOG.md`。

### 结构测试

`tests/diagnosing-superpowers/test-skill-structure.sh`：frontmatter 存在，含 `name` 和 `description`，description 以"Use when"开头；SKILL.md 引用的每份提示词、参考和模板文件存在；交付文件中无机器专属绝对路径或用户名；SKILL.md 词数在预算内。

### 参考核实

Claude Code 和 Codex 参考文件提交前对照磁盘真实文件检查；文件中记录核实所对照的执行框架版本。

## v1 范围外

- 定位、规范化、清洗或归档的交付脚本。
- 记录修复或会话恢复修复。
- 向任何地方上传包（issue 是文本；用户手工附归档）。
- 消费包的分诊技能（远程侧）。
- 格式未核实执行框架的字段级参考。
- 不评估独立运行对同一会话的一致性；评测仅测形态和引用。
