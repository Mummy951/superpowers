# Codex 效率修复——设计

日期：2026-07-30
状态：Jesse 批准（会话内）
分支：从 `dev` 切出 `codex-efficiency-fixes`

## 来源

- 评测活动收尾：`superpowers-autoresearch/reports/2026-07-codex-efficiency-campaign.md`（处理表 §4；下方每项处理都有打分器和测得的 `dev` 基线）。
- Codex 源码侦察：`superpowers-autoresearch/docs/2026-07-29-codex-multiagent-v2-capabilities.md`（对照 Codex CLI 源码的 file:line 引用；构成 T2、T3、T5 的依据）。
- 已发布实验记录：`superpowers-evals/docs/experiments/`。
- Drew 的衍生栈（PR #2036、#2035）是**证据，非采纳文本**：Jesse 想在采纳其中任何修复前更深入研究；它们只用于支撑问题陈述。

## 目标

把 codex 效率评测活动中证据充分的五项处理作为 superpowers 技能/文档改动交付，每项在切 PR 前由活动打分器对照预注册标准评分。阶段 2（收尾处理表中其余一切）后续，每项先门禁新基线工作。

## 范围决策（与 Jesse 已定）

- **阶段 1 = 证据充分的五项**（下方 T1-T5）。阶段 2 各项在任何修复交付前需要失败基线（判别规则：零样本不定结论即停止）。
- **一个分支，每项处理一个 PR。** 开发和电池在 `codex-efficiency-fixes` 上进行；某项处理胜过标准后，切成自己的 PR 对照 `dev`，附其评测证据。无 Jesse 逐 PR 批准不合并。
- **T4 跨执行框架交付，带全局回归电池**（Claude Code、Codex、Gemini），变体 C 形态：仪式伸缩，审批从不伸缩。

## 五项处理

### T1. SDD 工作者-审查禁令

**证据：** 4 个语料库中 9/9 的深度 2 派生是实现者发出的审查者；全部 9 个都是控制器反正会分派的审查的同任务重复。分派契约从未说审查不是工作者的职责；实现者提示词中的"self-review"在子代理可派生的执行框架（Codex）上被具体化成分支审查者子代理。

**改动：**
- `skills/subagent-driven-development/implementer-prompt.md`：明确"你不分派子代理"条款——自审指阅读自己的 diff；控制器拥有所有审查分派；你派生的审查者重复了流程已提供的审查。
- `skills/subagent-driven-development/SKILL.md`：任务循环中一行分派契约，加一行 Red Flags："An independent review would strengthen my report" → 审查是控制器下一步；你的审查者是重复席位。
- 执行框架无关措辞（子代理不可派生处为 no-op）。

**打分：** `score_e6.py`（按派生者角色分深度 2 派生、重复审查族）；同范围变体用 `score_e5.py`。
**基线：** 9/9 工作者发出，0 反例。
**标准：** 0 工作者发出的深度 2 派生，且审查覆盖保留（每个任务仍恰有一次控制器分派的任务审查）。

### T2. 事件驱动等待

**证据：** 每个语料库中 60-78% 的 `wait_agent` 调用超时（dev 67.1%，衍生 60.2%）。源码侦察：V2 等待是事件订阅，非轮询——一次长等待与 10s 轮询有相同唤醒延迟，调用量约 1/90；完成子代理的 FINAL_ANSWER 推入父代理邮箱，排空进下一次模型请求，完全无需等待。

**改动**（`skills/using-superpowers/references/codex-tools.md`）：
- 绝不短超时轮询。
- 本地工作尚存时不等待——子代理结果经邮箱随下一轮到达。
- 真正空闲时，发出**一次** `wait_agent`，长 `timeout_ms`（900000+；执行框架上限 3600000）。
- 说明 V2 告诫：完成邮件携带 `trigger_turn=false`，不会唤醒空闲控制器——这是 `wait_agent` 唯一职责。

**打分：** `score_e7.py`（超时率、轮询间隔、缓存重计费估计——重计费数字保持标注为估计）。
**基线：** dev 67.1% 超时率。
**标准：** 超时率 < 25%，任务完成不损失。

### T3. codex-tools.md 更正

**证据：** 当前指引中五条主张与 Codex 源码矛盾（能力文档中均有 file:line 引用）：
1. `close_agent` 在多代理 V2 不存在（仅 V1）。V2 自动 LRU 淘汰完成的子代理；不关闭无成本；`followup_task` 透明重载被淘汰子代理。
2. 修复轮总是可经 `followup_task` 恢复实现者——dev 的"if your harness cannot send another message to a spawned agent, dispatch each fix round as a fresh implementer"分支在 V2 上是死分支。
3. 角色文件（`~/.codex/agents/**.toml`）在隔离分叉上经 `agent_type` 确实附着到派生（0.145+）。
4. 全历史分叉接受 `model`/`reasoning_effort` 覆盖；仅 `agent_type` 被拒绝。（隔离分叉因上下文卫生仍是 SDD 指引，准确陈述。）
5. 分派指引绝不可命名非 V2 模型预设——V2 派生允许列表仅 v2 预设；其他硬错误。

**改动：** 重写 `skills/using-superpowers/references/codex-tools.md` 的多代理段落，版本诚实（V1 与 V2 行为在差异处标注）。

**打分：** 源码引用（已核实）；共享电池上无打分器回归。`score_e8.py` 保留为 V1/V2 schema 检测器，非卫生打分器——不交付 `close_agent` 清单。

### T4. 头脑风暴三路径路由（变体 C：始终审批）

**证据：** 微测——当前 HARD-GATE 文本把有界任务推向 FULL 仪式 5/5，而 Z-null（无指引）和三路径路由都区分 5/5：绝对措辞抑制了模型原生做出的区分。FULL 电池——仪式量适度伸缩（16.7 对 24.0 工具调用，有界对架构），但双文档仪式（规格文件 → 计划文件）在每次重复中无条件运行。测得浪费是无条件产物仪式，不是审批门禁。

**设计（变体 C）：** 三路径伸缩产物；每条路径在实现前保留人工审批：
- **Spike**（可行性问题，明确一次性）：用 2-3 句陈述问题和拟议探针，获点头，动手。无文档。发现以建议形式返回；构建的任何东西保持标注一次性。
- **Bounded**（对既有、已理解流程的范围明确改动）：在聊天中呈简短设计，获批准，实现。无规格文件，不调用 writing-plans。
- **Architectural**（重构组件、新子系统、公开接口变更）：完整当前流程——规格文档、审查、writing-plans。

**守卫（随路由一并交付）：**
- 分类说出口（"this looks bounded, so I'll present a short design here rather than write a spec"），使人可覆盖。
- 两路径间存疑时，取更重路径。
- 单向棘轮：路径中段发现隐藏复杂度则升级路径；任务中段绝不降级。
- 新 Red Flags 行，针对把分类当逃生口（"I'll call it bounded to skip the doc"）。

**改动**（`skills/brainstorming/SKILL.md`）：HARD-GATE 保留"no implementation before approval"，去掉"regardless of perceived simplicity"作为仪式驱动；反模式小节重构（罪过是跳过审批，不是跳过文档）；清单步骤 6-9 变为架构路径；流程图加路由；新增 Red Flags 行。这是谨慎调校内容——编辑遵循 writing-skills 方法，仅随下方完整评测证据交付。

**打分（三层）：**
1. **微测**（`ceremony-path-micro.py`，改编）：变体 C 字面文本，加活动从未测试的对抗性歧义简报（模式匹配 bounded 却隐藏公开接口变更的任务）。标准：spike/bounded/arch 可区分（每格 ≥4/5）；歧义简报升级到 FULL（≥4/5）；arch 绝不降级（5/5）。
2. **Codex 仪式电池：** 修复臂上 `cx-ceremony-{spike,bounded,arch}`，各 3 次重复，`score_e4.py` 普查。标准：bounded 重复显示审批轮但零提交规格文件、零 writing-plans 仪式；arch 重复保留完整双文档流程；spike 重复保持极简。
3. **全局回归电池：** Claude Code 和 Gemini 上相同三个仪式场景（工装工作：这些场景当前 codex 门禁），各 3 次重复；加三执行框架上的触发验收检查（"Let's make a react todo list"自动触发头脑风暴进入完整/架构路径）。

### T5. 子代理发出的派生显式指定模型

**证据：** 根派生在 CLI 0.146 上 100% 显式模型（dev 14/14）；线上缺口在深度 2——2/2 子代理发出的派生省略 `model`。源码侦察：`model` 不带 `reasoning_effort` 会把努力度重置为**模型**默认，而非父代理默认。

**改动**（`skills/using-superpowers/references/codex-tools.md`）：
- 你发出的每次派生——包括作为子代理时——设置 `model` 和 `reasoning_effort`；点明努力度重置陷阱。
- 建议在 `~/.codex/config.toml` 配置 `[agents].default_subagent_model` 和 `[agents].default_subagent_reasoning_effort`，作为漏网项的机器级兜底。

**打分：** 共享电池上 `score_e1.py`（按深度统计每派生显式模型率）。
**基线：** 深度 2：0/2 显式。
**标准：** 每个深度的每次派生携带显式模型 + 努力度。预注册告诫：若 T1 完全消除深度 2 派生，T5 按根派生回归（保持 100%）加文档正确性评分，深度 2 记为零样本不定结论——配置兜底即为生效机制。

## 打分计划

- **共享 SDD 电池**承载 T1、T2、T5：`cx-sdd-small`，修复分支臂（`/tmp/sp-arm-fix`），两条容器车道共 8 次重复。dev 基线已测；不重跑基线。
- **T4 电池**如上所列（微测 + codex 仪式 + 全局回归）。
- **预注册：** 每个电池运行前在 `superpowers-autoresearch/logs/2026-07-30-codex-efficiency-fixes.md` 写入假设日志条目（预测、打分器、标准）。既有规则沿用：仅追加日志、人工检查修复臂运行上的打分器命中（非循环验证）、不提交原始 rollout、每次裁决正确性与成本并列。
- **归因：** 正交打分器在一个组合分支上；意外回归按处理提交二分。
- **预算：** 共享电池约 $40，codex 仪式约 $40，全局回归约 $40-80，微测约 $5 → 阶段 1 ≈ $150-200，活动 $1000 剩余约 $850。

## 流程

- 工作在 `codex-efficiency-fixes` worktree（从 `dev` 切出）进行；经 subagent-driven-development 从书面计划执行。
- 技能文本改动遵循 writing-skills 方法。
- 场景/工装改动（为 Claude Code/Gemini 解仪式场景门禁、对抗性微测简报）按授权落入 `superpowers-evals` main。
- 每项处理一个 PR 对照 `dev`，各附评测证据和标准标识块；仅在 Jesse 逐 PR 批准后合并。

## 阶段 2 队列（基线优先；不在本计划任务内）

每项在任何修复交付前需要失败基线：
1. **分派路由 / 长会话漂移**——需要长会话引出工装（全新会话在 CLI 0.146 不复现病态）。Drew 栈支撑处理形态。
2. **验证租约 / 证据凭证**——需先给 `score_e3.py` 加子串感知重复计数器（当前基线 1/23 精确字符串对太弱）。
3. **补救上限**——小样本基线（2/3 重复）需更多重复。
4. **跨任务竞态探针重设计**——`score_e5.py` 的探针按设计权衡零样本不定结论；需更强探针。
5. **E5 D4 shell 命令解析器**——修复审查范围分类器无法解析复合命令；打分器工作，非技能工作。

## 范围外

- 采纳 Drew 衍生栈（#2036/#2035）或其文本。
- RoboRev、Codex token 遥测（独立代码库）。
- `close_agent` 卫生清单（V2 无此工具——活动中关闭为不交付）。
- T4 回归电池之外的 Claude Code/Gemini 专属效率处理。
