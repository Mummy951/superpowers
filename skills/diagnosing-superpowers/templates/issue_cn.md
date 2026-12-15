Title: <skill 或症状>：<一句话可观测结果>（<harness>）

- [x] 我已搜索现有工单，此问题并非重复（搜索：<query terms>；最接近：<#n title，或 "none">）

## 提交本报告者（必填）

<本会话的模型与执行框架>，代表 <人类伙伴希望使用的称谓，或
"my human partner"> 提交，其请求为："<本次会话中导致诊断
或工单的请求，
已脱敏>"

## 人类撰写的概述（必填，200 词以内）

<人类伙伴对出了什么问题、本应如何的原话，
照原样粘贴。向其索要；此处留占位符意味着
工单尚未准备好提交。
若内容较长，请其精简，而不要改写其原话。>

## 环境（必填）

| 字段 | 取值 | 来源记录 / 支撑证据 |
|-------|-------|-------------------------------|
| Superpowers 版本 | <version>（<sha 或 "not a checkout">） | <历史证据 / 未核实快照 / 当前观察 / 未知>；<location> |
| 执行框架（Claude Code、Cursor 等） | <harness> | <label>；<location> |
| 执行框架版本 | <version> | <label>；<location> |
| 你的模型 + 版本 | <model ids seen> | <label>；<location> |
| 已安装的全部插件 | <list> | <label>；<location> |
| 操作系统 + Shell | <os version>，<shell> | <label>；<location> |

## 这是 Superpowers 问题还是平台问题？

- [ ] 我已确认未安装 Superpowers 时不会出现此问题

我如何验证未安装 Superpowers 时此问题不复现：
<"未尝试"，或人类伙伴在未使用 superpowers 的情况下运行了什么、
结果如何；有记录的附记录路径。仅当记录显示问题
未复现时才勾选上方复选框。>

涉及情况证据见下文；它不确立因果。

## 发生了什么？

<问题陈述，然后是分诊结论，`path:line` 引用
改写为 `transcript line <n>`。>

## 复现步骤

1. <首条人类提示词，已脱敏>
2. <导致问题的各轮次，每行一条>
3. <可观测结果>

## 预期行为

<摘自问题陈述>

## 实际行为

<摘自分诊结论>

## 调试日志或对话记录

会话 id：<ids>。已交付本地归档：<路径，脱敏级别 <level>
| 未构建>。附加的打包件：<不作主张；仅在批准后附加>。
依据诊断报告，Superpowers 涉及情况：<possible | likely>，
证据见 <transcript lines>。本报告不提出修复建议。

---

由 `diagnosing-superpowers` 技能提交。提交所用模型和
执行框架见"Who's filing"；被诊断会话的模型、执行框架、
版本和插件见环境表。
