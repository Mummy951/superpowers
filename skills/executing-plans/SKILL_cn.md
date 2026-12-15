---
name: executing-plans
description: 以实现者身份在当前会话中亲自执行实现计划时使用——人类伙伴选择了内联执行，或当前环境无子代理工具可用
---

# 执行计划

由你自己在本次会话中逐个任务执行计划：每个任务不派实现者
子代理，也不设逐任务评审；最后对整支分支做一次全新上下文的
评审。

**为什么采用内联执行：** 子代理驱动开发要为每个任务各配一名全新实现者
和一名全新评审者，二者都要从零重新通读代码库。
内联执行只承担一份上下文（你的），外加末尾一名评审者。
它放弃的是逐任务的全新上下文和逐任务的第二双眼睛；
本技能借助其他手段保留这两样东西换来的收益：
任务简报即规格，台账即你的记忆，TDD 即逐任务关卡，
最终评审者即第二双眼睛。

**核心原则：** 计划已经完成了思考。严格按计划执行，
用一个你亲眼看着先失败、再通过的测试证明每一步，并留下一份
不会被你自己遗忘冲掉的记录。

**叙述方式：** 工具调用之间，至多叙述一行短句——
记录由台账和工具结果承载。

**持续执行：** 不要在任务之间停下来向人类伙伴请示。
他们选择内联执行是为了节省开销，而不是为了在每个任务之后回答
"should I continue?"。一口气执行计划中的所有任务，
不要停顿。

**裁定，而不是停滞。** 冲突、歧义、计划缺陷——由你决断。
规格是有约束力的权威依据，计划是它的论证；你的
判断定夺两者都未回答的问题。把每个决定记入台账，
格式为 `Ruling: <what you decided> — <why> — <what it costs if wrong>`，然后
继续推进。未在台账留下裁定便偏离计划，等于
暗中做出的决定。

只有四种情况可以让你停下，仅此而已：不可逆或破坏性
操作；安全敏感动作；本工作树之外、按规范须先请示的
副作用（合并、推送到共享分支、发布）；以及计划破损到每条前进路径
都只能靠猜测。遇到这些情况，
停下并请示。

## 何时使用

- 你有一份来自 superpowers:writing-plans 的计划，且人类伙伴
  在交接时选择了内联执行。
- 你的执行框架没有子代理工具（见各平台参考，
  `../using-superpowers/references/`）。绝不要凭空捏造一次分派；就在
  这里执行计划。
- 任务彼此基本独立——与
  superpowers:subagent-driven-development 的前置条件相同。

一份规格完备的计划，会让内联执行变成誊写加测试：
它在中档会话模型上即可良好运行；最强大的模型唯一
物有所值的环节是最终评审，本技能
会单独分派该评审。人类伙伴选择内联时，请把这一点告知他们。

如果人类伙伴希望每个任务都配评审关卡，或计划长到
后面的任务会运行在已压缩的上下文上，优先使用
superpowers:subagent-driven-development。在长计划上做内联执行仍然
可行——台账正是让它可恢复的关键——但
最后几个任务能得到的你的注意力最少。

## 流程

```dot
digraph process {
    rankdir=TB;

    subgraph cluster_per_task {
        label="每个任务";
        "task-start：任务简报 + BASE；阅读任务简报" [shape=box];
        "按顺序执行各步骤：TDD，运行每一项核验，阅读每一份输出" [shape=box];
        "步骤输出与计划的 Expected 一致？" [shape=diamond];
        "计划有误？裁定并记入台账。代码有误？systematic-debugging" [shape=box];
        "按计划提交步骤的要求提交" [shape=box];
        "完成契约已满足？" [shape=diamond];
        "task-done：运行测试，把结果记入台账；标记待办完成" [shape=box];
    }

    "准备：工作树、工作区 + 台账，阅读计划 + 规格，预检扫描" [shape=box];
    "还有剩余任务？" [shape=diamond];
    "最终整支分支评审（若有评审者，使用全新评审者）" [shape=box];
    "重新分级，然后：Critical/Important → 一轮修复，每个修复 RED→GREEN + 套件全绿；Minor → 记入台账" [shape=box];
    "最终评审通过：删除本计划的工作区" [shape=box];
    "Use superpowers:finishing-a-development-branch" [shape=box style=filled fillcolor=lightgreen];

    "准备：工作树、工作区 + 台账，阅读计划 + 规格，预检扫描" -> "task-start：任务简报 + BASE；阅读任务简报";
    "task-start：任务简报 + BASE；阅读任务简报" -> "按顺序执行各步骤：TDD，运行每一项核验，阅读每一份输出";
    "按顺序执行各步骤：TDD，运行每一项核验，阅读每一份输出" -> "步骤输出与计划的 Expected 一致？";
    "步骤输出与计划的 Expected 一致？" -> "计划有误？裁定并记入台账。代码有误？systematic-debugging" [label="no"];
    "计划有误？裁定并记入台账。代码有误？systematic-debugging" -> "按顺序执行各步骤：TDD，运行每一项核验，阅读每一份输出";
    "步骤输出与计划的 Expected 一致？" -> "按计划提交步骤的要求提交" [label="yes, last step"];
    "按计划提交步骤的要求提交" -> "完成契约已满足？";
    "完成契约已满足？" -> "按顺序执行各步骤：TDD，运行每一项核验，阅读每一份输出" [label="no - finish the task"];
    "完成契约已满足？" -> "task-done：运行测试，把结果记入台账；标记待办完成" [label="yes"];
    "task-done：运行测试，把结果记入台账；标记待办完成" -> "还有剩余任务？";
    "还有剩余任务？" -> "task-start：任务简报 + BASE；阅读任务简报" [label="yes"];
    "还有剩余任务？" -> "最终整支分支评审（若有评审者，使用全新评审者）" [label="no"];
    "最终整支分支评审（若有评审者，使用全新评审者）" -> "重新分级，然后：Critical/Important → 一轮修复，每个修复 RED→GREEN + 套件全绿；Minor → 记入台账";
    "重新分级，然后：Critical/Important → 一轮修复，每个修复 RED→GREEN + 套件全绿；Minor → 记入台账" -> "最终评审通过：删除本计划的工作区";
    "最终评审通过：删除本计划的工作区" -> "Use superpowers:finishing-a-development-branch";
}
```

## 准备工作

确保工作在隔离的工作区中进行：使用
superpowers:using-git-worktrees 创建一个工作树，或核验现有工作树。
未经人类伙伴明确同意，绝不在 main/master 分支上
开始实现。

会话记忆无法跨越上下文压缩留存。内联执行器一旦
丢失进度位置，就会重新实现那些提交已经存在的任务——这与
控制器重新分派它们是同一种失败，代价由你自己的上下文承担。
进度要记录在台账文件中，而不能只放在待办里。执行框架的待办是
实时视图；台账才是记录。

本工作区与台账与 superpowers:subagent-driven-development
共享——目录相同、格式相同——因此计划可以在中途更换执行者，
新执行者从同一份台账恢复。

- 每个计划拥有自己的工作区：技能启动时，运行
  `../subagent-driven-development/scripts/sdd-workspace PLAN_FILE`，按其
  绝对路径，在你正在执行的工作树中运行——它
  会打印出该计划被 git 忽略的目录
  （`<repo-root>/.superpowers/sdd/<plan-basename>/`），本计划的所有
  产物都存放在此：台账、任务简报、评审包。其他计划的
  目录绝不属于你，不可读写。
- 在 `<workspace>/progress.md` 检查本计划的台账。若首行
  写明了你的计划文件，则带有 `Task <N>: complete` 行的任务
  已经完成——不要重做；从第一个没有该行的任务继续。它们的
  提交存在于 git 中，即使你的上下文已不记得曾创建
  这些提交：上下文压缩之后，相信台账和 `git log`，而不是自己的
  回忆。首行写明另一个计划文件的台账属于
  其他计划：搁置它，全新建立你自己的台账。
- 创建台账，首行写明其标识：
  `# SDD ledger — plan: <plan file path>`。
- `git clean -fdx` 会销毁工作区（它是被 git 忽略的临时目录）；
  若发生这种情况，从 `git log` 恢复。

通读一遍计划，记下其上下文与全局约束，并为每个
任务创建一条待办。若计划指明了规格，也要阅读它：规格是
计划所论证的权威依据，计划内部的冲突都以规格
为准来裁决。无法关联到规格的计划，要在台账中记一笔说明——
在缺少规格情况下做出的裁决属于临时性裁决。

**必需子技能：** 在任务 1 之前，现在就加载
superpowers:test-driven-development。它统辖下文每个任务的每一步；即使计划的
步骤已经写明"先写失败的测试"，也不能免除
你阅读它的义务。

任务 1 之前，先扫描计划，排查任务之间的冲突。计划的
接口（Interfaces）块指明了排查位置：对于每个消费
早期任务产出物的任务，在台账中记一行——两个任务、一方
产出与另一方消费的对照，以及你的发现。没有共享内容的
任务不记行；任务之间毫无共享的计划，只记一行
`Pre-flight: no shared interfaces`。以规格为有约束力的
权威依据，对每行暴露出的冲突做出裁决，把裁决记在
该行旁边，然后开始任务 1。每个任务自身的文本在阅读
其任务简报时核查，不在此处核查。

## 任务循环

你打印出的一切内容，以及每一份工具结果，都会在本
会话剩余时间内驻留在你的上下文中。冗长的测试输出重定向到工作区
中的文件，再读取其尾部；只读任务简报，不要通读整个计划。

### 1. 领取任务

- 在你正在执行的工作树中按绝对路径运行本技能的
  `scripts/task-start PLAN_FILE N`。一次调用即打印任务简报
  路径与 BASE（任务范围所基于的提交）。
  每个任务都要阅读其任务简报，包括你在准备阶段记过的任务：
  你记住的只是摘要，简报里才有精确值、
  签名和测试用例。
- 把该任务的待办标记为 in_progress。

每次工具调用都是一轮会重新读取你全部上下文的回合。记账事项
与工作一并完成——台账追加与提交放在同一次调用中，
绝不为记账单独发起一次调用。

### 2. 执行步骤

计划的步骤已按 RED-GREEN 顺序排好；在
准备阶段加载的 superpowers:test-driven-development 约束下按该顺序执行。测试
步骤的代码先写、先运行。看着它失败是一个正式步骤，
不是走过场——实现代码尚不存在时就通过的测试，是
关于该测试本身的一条发现。

每个运行命令的步骤都有一行 `Expected:`。运行命令，
阅读输出并对照。结果有三种：

- **一致。** 进入下一步。
- **代码有误。** 使用 superpowers:systematic-debugging。找到
  根因；绝不为了让步骤输出对上而修补表象。
- **计划有误**——步骤与规格相矛盾，早期任务的接口与
  本任务消费的内容对不上，或命令
  根本无法生效。裁定满足规格的最小改动，以
  `Task <N>: Ruling: <finding> — <what you decided and why>` 记入台账，
  然后继续。裁决是被携带下来的，不是靠记忆：后续触及
  同一接口的任务从台账中读取它。

按计划提交步骤的要求提交。一个任务跨越多次提交
是允许的；BASE 是评审范围所基于的提交，绝不要用 `HEAD~1`。

### 3. 完成契约

写入任务台账行之前，以下各项都必须成立，且证据
就在本会话中——不能从"改动看起来没问题"推断得出：

- 简报指明的每个测试都存在、都在本任务中运行过，且你已阅读
  输出。
- 任务的最后一次测试运行通过——`task-done` 就是这次运行，
  它把命令与结果写入台账行。
- 简报中每一行 `Expected:` 都已与真实输出对照。
- 每一处偏离简报的内容都在台账中有一行 `Ruling:`。

**必需子技能：** 完成声明受
superpowers:verification-before-completion 约束。若有任何一项缺失，任务即未完成：继续做完。

### 4. 完成任务

在你正在执行的工作树中按绝对路径运行本技能的 `scripts/task-done PLAN_FILE N BASE -- <test command>`，
测试命令采用简报为整个任务指明的命令。它运行
测试，把完整输出保留在工作区，打印尾部；并且——仅当
测试通过时——向台账追加完成行：

`Task <N>: complete (commits <base7>..<head7>, tests: <command> → <result>)`

运行失败则不记录任何内容；任务尚未完成。记录成功后，
标记待办完成，领取下一个任务。

## 最终评审

在你正在执行的工作树中按绝对路径运行 `../subagent-driven-development/scripts/review-package PLAN_FILE MERGE_BASE HEAD`
（MERGE_BASE = 分支起点的提交，例如
`git merge-base main HEAD`），并基于它打印出的文件进行评审。

**有子代理工具时：** 在当前可用的最强模型上分派评审者
——整支分支评审是判断类任务——使用
superpowers:requesting-code-review 的
[code-reviewer.md](../requesting-code-review/code-reviewer.md)，带上
评审包路径、计划与规格路径；若计划有评审关注点（Review Focus）章节
原样附上（计划的测试未覆盖的输入类别与失效模式——
评审者会逐条有意识地核查）；并
指向台账中的 `Ruling:` 行，供其权衡你
做出的判断。必须显式指定模型
；省略模型会继承会话模型，而它未必是
最强的。这是整次运行换来的唯一一份全新上下文。不要
跳过它，也不要用你自己对改动（差异）的通读取代它。

**无子代理工具时：** 阅读 code-reviewer.md，对照评审包
亲自完成该评审，作为最后一条任务的
台账行之后的独立一轮。在台账中写入 `Final review: self-review (no subagent tool)`，
并在最终消息中说明这一点：作者自评审
弱于全新评审者，是否足以在
合并前通过，由你的人类伙伴决定。

处理任何发现之前，先对发现排序。评审者的严重级别
标签只是建议；关卡由你把关。其 "Declined to judge" 清单也
归你处理：清单中的每一行都是一条由你做出并记入台账的裁决，与
计划冲突完全相同——`Final: Ruling: <behavior the reviewer set aside> —
<what a reasonable person using this software gets, and why that stands
or why it is now a finding> — <cost if wrong>`。先按影响重新分级：
规格是一份愿景文档；一条发现的分级取决于它发布后合理
用户会得到什么，而不是规格是否点明了触发它的
输入——评审者因规格未提及就把发现定为 Minor
，分级的是规格本身，而不是影响。然后：

- **Critical 与 Important** 进入修复轮次。
- **Minor** 以 `Final: minor (deferred): <one-liner>`
  记入台账，并列入最终消息的 "Deferred minors" 之下。Minor 从不进入
  修复轮次，也从不成为裁决——裁决是针对冲突的
  决定，而不是一条"你婉拒了打磨建议"的记录。

Critical 与 Important 发现由你亲自修复——你在这里就是
实现者——且只做一轮。每个修复由 TDD 验证，而不是由
第二名评审者验证：编写复现该发现的测试，看着它
失败，让它通过，然后运行整个套件。每条以
`Final: fixed <finding> — <test name> RED→GREEN, suite <N>/<N>` 记入台账。修复
没有先失败过的测试支撑的，未经验证；一轮修复
之后套件未全绿，意味着这一轮尚未结束。不要分派
复审：复审会重新通读一份改动（差异），而其覆盖测试已经回答
了"已处理"，套件运行已经回答了"未破坏任何东西"。

你决定不予修复的发现是一条裁决——`Final: Ruling: <finding> —
<why the code stands> — <cost if wrong>`——并随裁决清单
送达你的人类伙伴。不存在第二轮修复轮次。

## 收尾

删除任何内容之前，把所有含
`Ruling:` 的台账行收集到最终消息的 "Rulings I made" 之下，按做出的顺序
排列，每条注明若出错代价为何；所有 `minor (deferred)`
行归入 "Deferred minors" 之下。两份清单都必须穷尽。你的最终
消息是你代人类伙伴做出的决策——以及你选择不予处理的
发现——送达对方的唯一途径。

最终评审通过且其修复已提交后，删除本
计划的工作区目录——git 历史现在就是记录。同级
目录属于其他计划，不要动它们。

使用 superpowers:finishing-a-development-branch。

## 常见的自我开脱

| 借口 | 实际情况 |
|--------|---------|
| "I remember what Task N says" | 你记住的只是摘要。简报里才有精确值。去读简报。 |
| "The plan's code is right, skip watching the test fail" | 你从未见过失败的测试证明不了任何东西。看测试失败是一个正式步骤。运行它。 |
| "I'll run the full suite at the end instead of per step" | 逐步运行才能定位是哪一步破坏了它。任务结束时的运行是完成契约，不能替代逐步运行。 |
| "The plan is wrong here, I'll just do the right thing" | 做正确的事，并把裁决记入台账。未记台账的偏离是暗中做出的决定。 |
| "I'll write the ledger lines after a few tasks" | 上下文压缩不会等一个方便的时刻。每个任务一行，与提交放在同一条消息中。 |
| "Let me check in before the next task" | 他们选择内联是为了节省开销。进度请示消耗的是他们的时间。只有那四种情形能让你停下。 |
| "I read my own diff carefully; the final reviewer is redundant" | 同一作者，同样的盲点。评审者是整次运行换来的唯一一份全新上下文。 |
| "Tests should pass, the change was trivial" | "Should" 不是证据。完成契约要求命令及其输出。 |
| "Subagents are slow and expensive, I'll skip the final review too" | 内联方式已经去掉了逐任务评审者。整支分支的一次评审是底线，不是上限。 |
| "The reviewer said Minor, so it's Minor" | 这个标签分级的是规格的沉默。要分级的是用户得到的影响。重新分级，再把关。 |
| "The fix is obvious, no need for a failing test first" | 失败测试是发现真实存在且现已消除的唯一证明。没有它，你手里只有一份改动和一份期望。 |
| "I'll fix the minors too while I'm in there" | 你修复的每一条 Minor，都是伙伴未曾要求的一次测试、一次修复和一轮套件运行。记入台账；由伙伴决定。 |
