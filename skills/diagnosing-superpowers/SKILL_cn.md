---
name: diagnosing-superpowers
description: 当 superpowers 会话出现问题、人类伙伴想查明原因时使用——重复劳动、计划被忽略、屡屡磕绊、结果不佳、某个技能未触发、"It took too long"、"why is it so expensive"、"what is it doing"——或需要为 superpowers 维护者整理一份缺陷报告，可针对当前会话，也可针对按 id 或路径定位的历史会话，适用任意执行框架（harness）。
---

# 诊断 Superpowers

## 概览

与人类伙伴一起查明会话中出了什么问题，读取磁盘上的
会话记录，基于证据报告发生了什么。你只负责报告；
不诊断 superpowers。对打包件或工单进行分诊的人，才
决定是否需要改动 superpowers。

**核心原则：** 每条结论必须引用 `path:line`。没有引用，
就没有结论。每个数字都必须来自会话记录或你运行过的命令，
绝不来自记忆。

## 工作流程

为每一步创建一条待办。第 5–7 步仅在其所述条件满足时执行。

1. **问题接收。** 一次只问一个问题，直到能够写出一段
   陈述：指明涉及的会话、已知的轮次范围、人类伙伴的预期、
   实际发生的情况，以及人类伙伴关注的可观测指标
   （实际耗时、token 数、重复动作、某个具体动作）。"It took
   too long" 只是抱怨，不是问题陈述。注明目标是否为
   superpowers 缺陷报告。
2. **定位。** 依据 `references/session-discovery.md`，把每个会话解析为已核实的文件系统绝对路径。
   通过引用历史会话的首条提示词和时间戳来确认它，并列出你排除的
   每个候选及其原因，若没有排除则写 "none"。枚举子代理记录。创建
   `~/.superpowers/diagnosing-superpowers/<session-id>/`，告知
   人类伙伴路径，并在其中填写 `templates/case.md`，
   遵循其关于环境与技能观察项的
   来源记录规则。
3. **分诊。** 亲自阅读所报告问题周边的记录区域。然后
   按每个分析维度并行分派一个分析子代理，每个子代理获得
   案例文件路径、`prompts/analyst-common.md`，以及 `prompts/`
   下的一个维度文件：`skill-timeline.md`、
   `plan-adherence.md`、`repeated-work.md`、`stumbles.md`、
   `quality-evidence.md`、`request-conflicts.md`、`cost-and-time.md`。
   记录较长时，按轮次范围拆分维度。丢弃
   任何缺少 `path:line` 的返回结论。
4. **报告。** 按顺序填写 `templates/report.md` 的每一节，写入
   工作区，展示出来并给出路径。核查所引用内容
   实际能证明什么，并保留支撑案例；符号链接别名
   不算冗余副本。
5. **GitHub 工单** — 当报告 §7 判定为可能或很可能，或人类伙伴
   提出要求时。按 `references/github-issues.md` 在开放和已关闭的工单中
   搜索对应症状。展示匹配项，并建议把
   报告补充到最接近的工单中。若无匹配，填写 `templates/issue.md`，写入
   工作区，展示确切文本，仅在
   批准后创建工单。`gh` 无法附加文件；如果存在打包件，把
   其路径交给人类伙伴，由其在浏览器中附加。
6. **导出** — 仅当人类伙伴要求打包件时执行；绝不主动构建
   打包件。如果接收阶段的目标是缺陷报告，说明一次：
   可按需提供脱敏后的打包件，然后等待。询问脱敏
   级别，说明各级别包含的内容：骨架（不含工具结果正文）、
   证据（仅被引用事件的正文）、完整。按 `templates/bundle-README.md`
   构建打包件，分派 `prompts/scrub.md`，再执行
   `prompts/scrub-audit.md`，两者反复进行直到审计返回 CLEAN。
   在展示最终脱敏日志、文件清单以及隐私与证据结果之前，
   完成打包件模板的证据核查与核对。
   仅在批准后归档（`zip -r` 或 `tar -czf`）。给出归档
   路径时，说明其包含内容，指明脱敏日志中记录的替换项，并
   说明脱敏可能有遗漏：分享前必须由他们逐文件复核。
7. **相似会话** — 被要求时执行。把已确认的结论提炼为
   特征签名，按修改时间（mtime）和大小列出候选，找到标记行号，
   按候选并行分派 `prompts/similar-session.md`，并
   追加到报告 §9。

## 快速参考

七个分析维度始终全部运行。本表说明第 3 步中你亲自阅读
哪个区域，以及在结论中优先采用哪些结论。

| 抱怨 | 先阅读、优先采用 |
|---|---|
| "It took too long" | cost-and-time、stumbles |
| "Why did it do this extra work?" | repeated-work、plan-adherence |
| "Why is it so expensive?" | cost-and-time |
| "What the hell is it doing?"（仍在运行） | skill-timeline；在覆盖范围中注明进行中 |
| "It ignored the plan" | plan-adherence，先看上下文压缩相关行 |
| "Skill X never fired" | skill-timeline |

## 硬性规则

- **上下文安全。** 一条记录行可能有 1 MB。每次
  处理每个会话文件都遵循 `references/context-safety.md`。
- **只读。** 绝不修改、移动或删除会话文件。
- **给子代理准确路径。** 子代理的"当前会话"是它
  自己的会话。传递绝对路径和 id。
- **仅采用人类提示词。** 钩子输出、系统提醒和工具结果
  不是人类伙伴的原话。在子代理记录中，"user" 是
  父代理。
- **不诊断 superpowers。** 报告 §7 陈述涉及情况即止。
  绝不点名某个技能的缺陷，也不提议改动。人类伙伴
  催促修复不能免除这一限制；指向工单步骤，并
  说明可按需提供打包件。也不给人类伙伴提供任何
  建议。
- **批准关卡。** 人类伙伴看过脱敏日志和文件清单之前，不得
  归档。未经其批准确切文本，不得创建工单或评论，
  且不得使用占位摘要。
- **先接收再分析。** 第 2–7 步中的任何内容都不得在人类伙伴
  作答之前启动。如果他们不在，写下问题并停止。
  你替他们重构出来的陈述不算作答。
  已经明确范围的请求——某个具体事件、当前正在运行的内容，或
  要执行的分析——本身就是陈述：先作答，再提问。
  针对整个会话的"为什么"只是抱怨。

## 危险信号

| 想法 | 实际情况 |
|---------|---------|
| "The problem is obvious, skip intake" | 问题陈述限定了一切范围。先询问。 |
| "They're away, so I'll reconstruct the statement" | 你无法重构他们想要什么。写下问题并停止。 |
| "I'll sweep everything now and ask at the end" | 无范围的扫描会把他们的预算花在错误的问题上。先问。 |
| "They want a bug report, so I'll build the bundle now" | 打包件是被打包的会话数据。仅在他们索要时构建。 |
| "Small, targeted edit, no restructuring needed" | 再小也不由你决定。报告证据；由分诊者决定。 |
| "The price per token is well known" | 不是从记录中计算出来的数字都是编造的。要么引用，要么丢弃。 |
