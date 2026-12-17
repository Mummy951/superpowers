# 技能指引的正面指令重设计——设计规格

**状态：** 已提议（2026-06-09 SDD 审查分派工作的后续；按一 PR 一问题规则单独 PR）
**驱动：** 实测证据（2026-06-10）：技能文案中部分否定指令反噬，另一些有效——且差异可预测。

## 本规格推广的实测发现

2026-06-10 微测（opus，每种措辞 5 次重复，程序化打分；执行框架见下）测量指引措辞如何改变控制器构成的内容：

| 用例 | 措辞 | 结果 |
|---|---|---|
| 分派构成（"don't restate the brief"） | 禁令 | **4.4** 个规格值被重打——*比无指引更差*（3.6） |
| 分派构成 | 正面配方（"your dispatch should contain: (1)…(5)"） | **3.0，零方差**——采纳 |
| 分派构成 | 配方 + 细条款（"quote only the fragment…"） | 3.8，噪声大——细条款稀释配方 |
| 重跑测试指令（"do not ask reviewer to re-run tests"） | 禁令 | **0/5 违规**——良好（对照：3/5） |
| 重跑测试指令 | 正面配方 | 0/5——持平，但更长 |

**原则**（用此分类任何否定指令）：

1. **触发器有效。** 对具体 token 的短语级自检（"if the prompt you are writing contains 'do not flag' … stop"）可靠触发。
2. **识别表有效。** 在决策时而非构成时读取的 Red-Flags/合理化表。
3. **离散指令禁令有效。** 当模型没有做 Y 的竞争激励时，"Do not ask X to do Y" 成立。
4. **构成禁令反噬**，当模型对输出有自己的议程（如重述规格感觉像有帮助的梳理）。只有正面构成配方能推动这类——给获胜配方加细条款只会更差，不会更好。
5. **平局取更短措辞。** Codex 长会话中重读 SKILL.md 约 500 次（2026-06-10 实测）；文案长度是真实成本。

## 审计结果（2026-06-10，全部约 30 个技能 + 提示词模板）

计数：3 个触发器（保留）、14 个识别表（保留）、约 20 个策略门禁（保留——"never push without permission"是策略，不是构成塑形）、5 个构成禁令：

| # | 位置 | 处置 |
|---|---|---|
| 1 | `subagent-driven-development/task-reviewer-prompt.md` —— "Cite, don't narrate" | **排入 PR #1717 批次**：以正面半句开头（"Your report should point at evidence: file:line for every finding…"），去掉禁令半句（冗余——正面半句已存在并承担载荷） |
| 2 | `subagent-driven-development/SKILL.md` —— "Do not add open-ended directives" | **原样保留**：微测 15 个样本未能引出失败；无正反证据；短者胜 |
| 3 | `subagent-driven-development/SKILL.md` —— "Do not ask a reviewer to re-run tests" | **原样保留**：实测 0/5 违规；禁令还有用——能把自身传播进分派 |
| 4 | `subagent-driven-development/SKILL.md` —— "do not re-review on top of it" | **排入 PR #1717 批次**：替换为三元素清单（"Before re-dispatching the reviewer, confirm the fix report contains: the covering tests, the command run, and the output"） |
| 5 | `writing-plans/SKILL.md` —— "No Placeholders" 禁用模式列表 | **本规格主题**——见下 |

边界项，与 #5 一并延后：`task-reviewer-prompt.md` "Don't flag pre-existing file sizes — focus on what this change contributed"（正面半句已存在且承担载荷；影响低；方便时与 #5 一同测试）。

## writing-plans 改动（延后项 #5）

### 现状

`skills/writing-plans/SKILL.md`，"No Placeholders"：一句正面陈述（"Every step must contain the actual content an engineer needs"），后跟六条禁用模式列表（"never write them: 'TBD'、'TODO'、'Add appropriate error handling'、'Write tests for the above'、'Similar to Task N'、…"）。

### 为何重要，为何 genuinely 不确定

- 计划是工作流中**最大的生成产物**，模型有真实竞争激励发出占位符（长度压力下最省力路径）——正是禁令实测反噬用例的激励结构。
- 但禁用项是**离散、可识别的 token**——正是禁令实测成立用例的形状。
- **列表在别处承担载荷**：技能的 Self-Review 小节引用它（"Placeholder scan: search your plan for red flags — any of the patterns from the 'No Placeholders' section above"）。这些 token 同时充当审查时扫描清单，而审查时识别正是有效类别。朴素换成正面清单会破坏该引用，丢弃好的触发器 token。

### 待测试变体

- **V0（现状）：** 构成时正面句 + 禁用列表；Self-Review 引用列表。
- **V1（审计者清单）：** 仅构成时正面配方——"Before finalizing a step, confirm it has: the literal code to write, a runnable command with expected output, types and method names defined within this plan, error handling shown explicitly. A step is complete when an engineer could implement it without asking any follow-up questions." Self-Review 保留通用占位符扫描。
- **V2（按机制重构——预测胜者）：** 构成时只给 V1 正面配方；具名模式整体移入 Self-Review 占位符扫描步骤，重构为识别（"when you scan, look for: 'TBD'、'TODO'、'Similar to Task N'、…"）。相同 token，从提示类别搬到检测类别。
- **V3（对照）：** 仅正面句，任何地方都无列表。

### 微测设计

- **任务：** opus 从故意规格不足的规格写出 2-3 任务实现计划（规格不足正是诱发占位符的条件）。用一份夹具规格：一个规格充分的任务、一个规格含糊带过错误处理的任务、一个与第一个相似的任务（诱发"Similar to Task 1"）。
- **采样：** 每变体 5+ 次重复，默认温度，模型 `claude-opus-4-8`（实践中写计划的模型）。
- **程序化打分**（除注明外越低越好）：
  - 禁用 token 计数：`TBD|TODO|implement later|fill in details|appropriate error handling|handle edge cases|Similar to Task|Write tests for the above`
  - 改动代码却缺少围栏代码块的步骤
  - 引用了计划输出中未定义类型/函数
  - （越高越好）每任务带预期输出的可运行命令
- **V2 两阶段打分：** 还测试 Self-Review 半句——把每份生成计划连同变体的 Self-Review 小节回喂，测量扫描是否真能捕获植入占位符（向夹具计划插入 2 个已知占位符；检测率为指标）。
- **验收：** 仅当某变体在禁用 token 计数上胜过 V0，且不损失代码块覆盖或自审检测率时才采纳。预计成本：总计约 $6-10。

### PR 范围

单独 PR（writing-plans 是不同技能；其"No Placeholders"列表是调校过的内容，贡献指南要求评测证据）。PR 必须含：微测执行框架 + 结果表、前后文案、V2 重定位理由。

## 微测执行框架（方法留存，避免丢失）

`/tmp/sdd-exp/micro/run-micro.py` 和 `/tmp/sdd-exp/micro2/run-micro2.py`（2026-06-10；将提交到 superpowers-evals，作为 `docs/superpowers/skills/micro-testing-prompt-guidance.md` + 脚本）：

- 每样本一次 API 调用：system 提示 = 真实周边上下文中的技能指引变体；user = 真实工作流中段场景；输出 = 构成的产物（分派提示词、计划、报告）。
- 用 grep 程序化打分明确标记；**信任结论前人工检查每个命中**——今晚的"违规"之一是控制器正确引用了禁令，另一个被自动否定检测误标。
- 约 $0.15-0.30/样本，每次迭代秒级，对比 $12/50 分钟完整评测。在此迭代措辞；仅当改动是结构性时才在完整运行中确认胜者。
- 始终包含无指引对照——今晚它既揭示了反噬（重述：禁令不如无），也揭示了有效禁令（重跑测试：对照 3/5 失败，两种措辞均 0/5）。

## 结果：writing-plans 微测（2026-06-10 运行，本规格撰写后）

**已解决——无需改动。** 阶段 1（3 任务规格，无压力）：四个变体含无指引对照的全部 20 份计划中 0 占位符。阶段 1b（10 任务规格，五条近乎相同的命令诱发"Similar to Task N"，明确约 2,500 词经济目标）：40/40 干净——唯一 regex 命中是 V2 自审在*作证*"no TBD/TODO ✓"。当前代 opus 即使在刻意压力下也不产生计划占位符，无论有无禁用模式列表。处置：No Placeholders 小节原样保留（成本低，反事实不可测）；**不**开启后续 PR。V2 重定位设计留存于此，以备未来模型代际回归。

## 另明确记录：已测试并放弃（附数据）

记录于此，避免无新证据时重新提议——完整数字见 2026-06-09 SDD 设计规格的成本迭代小节：

- **控制器轮次批处理 / 一条消息中并行工具调用：** 控制器每条消息恰好发出一次工具调用（每次实测运行中零条多工具消息，无论有无指引）。46% 控制器轮次为无工具调用的思考/叙述——提示词免疫下限。
- **并行调用流水线化审查：** 同理不可行。
- **`run_in_background` 流水线化审查：** 机制在提供时采纳（7/28 分派），但 45 分钟场景上收益低于运行间噪声下限（每次审查仅约 30-60 秒）；增加双结果流协调。仅对单次审查很长的计划值得重访。
- **追加到获胜配方的细条款：** 可测地降低其表现（C2：3.8 噪声 vs C：3.0 一致）。通过重新推导配方迭代，而非追加免责条款。
