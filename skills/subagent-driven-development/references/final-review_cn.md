# 最终评审与收尾

隶属于 superpowers:subagent-driven-development。计划中的每个任务
均已完成。

最终的整支分支评审同样要有评审包：在你正在执行的
工作树中按绝对路径运行
`bash scripts/review-package PLAN_FILE MERGE_BASE HEAD`
（MERGE_BASE = 分支起点的提交，例如 `git merge-base main HEAD`），并把
打印出的路径放进最终评审分派，使最终评审者
读取一份文件，而不是用 git 命令重新推导分支改动。分派给
当前可用的最强模型（见 SKILL.md 的模型选择一节），使用
superpowers:requesting-code-review 的
[code-reviewer.md](../../requesting-code-review/code-reviewer.md)。把它
指向台账中延后的 Minor 项与搁置条目，以便分诊哪些必须在
合并前修复。

若最终的整支分支评审返回发现，分派一名修复子代理，
带上完整发现清单——不要每条发现配一名修复者。
逐条修复者各自重建上下文并重跑套件；真实
会话中，最终评审的修复浪潮花费的成本超过其所有任务之和。
然后对该修复浪潮恰好做一次限定范围复审
（在你正在执行的工作树中按绝对路径运行
`bash scripts/review-package PLAN_FILE FIX_BASE HEAD`，
覆盖修复范围，见
[re-review-prompt.md](../re-review-prompt.md)）。
按修复循环的熔断规则裁决残留发现
（references/fix-loop.md）：连同裁决搁置，或对承重项
做出裁决并记录你的决定。只有能让运行中计划停下的四种情形
（见 SKILL.md 顶部）能在此处让你停下。不存在第二轮修复浪潮——
残留的承重发现会在 finishing-a-development-branch 给出选项时
呈现给你的人类伙伴。

### 收尾

删除任何内容之前，把所有包含 `Ruling:` 的台账行收集起来——
预检裁决、搁置发现、熔断裁决，无一遗漏——按做出的顺序
写入你的最终消息，置于 "Rulings I made" 之下，每条
注明若出错代价为何。清单必须穷尽：台账中有一条裁决，
清单中就有它。这份清单是你代人类伙伴做出的决策
到达对方的唯一途径——他们读它，并返工
你做错的部分。随工作区一同消亡的裁决，等于秘密做出的决定。

最终的整支分支评审通过且其修复已合并后，
删除本计划的工作区（`rm -rf <workspace>`）——git 历史
现在就是记录。同级目录属于其他计划，
不要动它们。

使用 superpowers:finishing-a-development-branch。
