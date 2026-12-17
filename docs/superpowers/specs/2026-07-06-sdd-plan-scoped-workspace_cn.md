# SDD 计划作用域工作区——设计

- **日期：** 2026-07-06
- **状态：** 已批准方向（Jesse，2026-07-06）；本规格记录调查推荐的修复
- **问题归属：** subagent-driven-development 技能（`skills/subagent-driven-development/`）

## 问题

SDD 的持久进度工作区（`.superpowers/sdd/`，v6.0.0/v6.0.3 引入）没有计划身份，也没有生命周期终点。每个产物都以裸任务编号为键（`progress.md`、`task-N-brief.md`、`task-N-report.md`），SKILL.md 指示启动的控制器把找到的任何账本视为自己的进度：

> 技能启动时检查账本：`cat "$(git rev-parse --show-toplevel)/.superpowers/sdd/progress.md"`。其中列为完成的任务即 DONE——不要重新分派；从第一个未标完成的任务恢复。

在同一 worktree 执行**后续计划**的全新会话，会把前一计划的账本读成自己的。按技能字面直行，它会跳过任务。没有任何东西删除工作区，因此陈旧状态无限期存留并累积。

### 观察到的失败（serf 仓库，2026-06-22 → 2026-07-05）

- **跨计划碰撞，临时绕行：** `cc-plugin-marketplaces` worktree 跨三个计划累积 68 个文件。P2 控制器不得不发明 `progress-p2.md` 和 `p2-task-N-report.md` 躲避 P1 账本；P2 简报在默认路径静默覆盖 P1；一个废弃的 `progress-p3.md` 桩保留至今。
- **Git 污染，三次之多：** SDD 草稿被提交，需要两次清理提交（`8305e340d`、`c966261a5`）；如今 serf main 上跟踪三个产物，包括一份在另一台机器上撰写的报告，如今在每个全新 worktree 中物化。后续计划的 task-1 报告覆盖了一份无关的被跟踪报告，留下永久 `git status` 噪声。
- 自忽略 `.gitignore` 仅在脚本运行时写入。手工追加账本的控制器（观察到）从不创建它，而文件一旦被跟踪，gitignore 无能为力。

### 根因

身份在数据中无处安放；正确性依赖没有触发条件的清理。任何仅靠计划结束清理的修复，恰在账本本应存活的崩溃/压缩场景中失败。身份必须是结构性的。

## 设计

### 1. 按计划划分的工作区目录（结构身份）

工作区变为 `.superpowers/sdd/<plan-slug>/`，其中 `<plan-slug>` 是计划文件名去掉 `.md` 扩展名的 basename（计划文件名已是日期前缀 kebab-case，如 `2026-07-04-plugin-marketplaces-p1-backend-core`）。不同计划的产物不再碰撞；陈旧的兄弟目录是惰性的，因为没有任何指令指向它。

脚本接口（均在 `skills/subagent-driven-development/scripts/`）：

- `sdd-workspace PLAN_FILE`——解析并创建 `<repo-root>/.superpowers/sdd/<plan-slug>/`，在 `.superpowers/sdd/.gitignore`（父级，内容 `*`）维护自忽略 `.gitignore`，打印计划目录绝对路径。缺参数或计划文件不存在时报错（退出码 2）。剥离后 slug 必须非空。
- `task-brief PLAN_FILE N [OUTFILE]`——签名不变；默认 OUTFILE 经 `sdd-workspace PLAN_FILE` 移到 `<workspace>/task-N-brief.md`。
- `review-package PLAN_FILE BASE HEAD [OUTFILE]`——新增 PLAN_FILE 为第一参数；默认 OUTFILE 移到 `<workspace>/review-<base7>..<head7>.diff`。

旧扁平布局无兼容路径：脚本和 SKILL.md 在一次插件发布中一同交付，没有其他地方调用脚本。（明确确认：无向后兼容处理。）

### 2. 账本标注其计划（手工账本的兜底）

账本保留 `<workspace>/progress.md`。创建时，首行必须为：

```
# SDD ledger — plan: docs/superpowers/plans/<plan-file>.md
```

SKILL.md 的技能启动检查变为计划作用域，并携带按该可观察行作键的条件守卫，正面措辞（配方，非禁令）：用 `sdd-workspace PLAN_FILE` 解析你计划的工作区，在那里读 `progress.md`；计划行标注不同计划文件的账本是另一计划的进度——原地保留它，使用你自己计划的工作区。这覆盖不跑脚本手工写账本的控制器（serf ask_user 会话中观察到）以及旧扁平路径的升级前残留。

守卫的确切措辞服从评测结果（见评估）；计数器仅为 RED 基线中实际观察到的失败添加。

### 3. 工作区生命周期终点（卫生，非正确性）

最终整分支审查干净、其修复波次（如有）合并后——在交给 `superpowers:finishing-a-development-branch` 之前——控制器删除自己计划的工作区目录（`rm -rf "$WORKSPACE"`）。工作记录是 git 历史；账本的任务（计划中段压缩恢复）已结束。兄弟目录绝不触碰：崩溃或并行计划拥有自己的目录，有意停放的跨计划产物（观察到的模式：`WAVE1-HANDOFF.md`）直接位于 `.superpowers/sdd/` 下，不被任何计划的清理触动。

### 4. SKILL.md 触点

- **Durable Progress** 小节：经 `sdd-workspace PLAN_FILE` 解析工作区；账本检查限定在计划自己的工作区；账本创建格式含计划行；错配守卫；完成后删除；`git clean -fdx` 危险提示更新到新路径。
- **Handling Implementer Status / Constructing Reviewer Prompts / File Handoffs / Red Flags / Example Workflow**：脚本调用更新为新签名（`review-package PLAN_FILE BASE HEAD`）及任何路径提及。`implementer-prompt.md` 和 `task-reviewer-prompt.md` 不含工作区路径（已核实），无需改动。
- Red Flags 仅在 RED 基线显示结构修复加守卫文本未闭合的失败时才补充。

## 范围外（有意）

- 不改 `finishing-a-development-branch` 或任何其他技能。
- 在既有父级 `.gitignore` 之外，不加 git 级防护阻止提交 `.superpowers/`。
- 不追溯清理 serf 仓库（单独后续）。
- 不做旧布局迁移或回退读取。

## 测试

### 确定性 shell 测试（`tests/claude-code/test-sdd-workspace.sh`，扩展）

- `sdd-workspace PLAN` 打印 `<root>/.superpowers/sdd/<slug>` 并创建；无计划参数时报错；计划文件缺失时报错。
- 两个不同计划文件解析到两个不同目录；经 `task-brief` 写入的产物落到自己计划的目录。
- `review-package PLAN BASE HEAD` 写入计划目录下。
- 父级 `.gitignore` 自忽略：工作区对 `git status` 和 `git add -A` 不可见（既有断言，重新锚定）。
- 链接 worktree 区分性（既有断言，重新锚定）。
- 既有套件 `test-subagent-driven-development.sh` / `-integration.sh` 审计旧路径预期（初次 grep 未发现；审计本身是任务门禁）。

### 评估（writing-skills RED → GREEN，2026-07-06 重新范围限定）

压力场景以全新 sonnet 子代理会话跑临时目录中的夹具仓库（绝不在本 worktree 内），压缩恢复框架，每次重复人工打分；测得输出是控制器的恢复决策（无真实实现者分派）。

**迫使重新范围限定的 RED 结果（维护者决策，Jesse，2026-07-06）：** 最初假设的失败——控制器盲目采用陈旧外来账本作为自己的进度——**未**复现：三种框架（全新会话、可能已恢复、带技能"trust the ledger"行的忠实压缩后恢复）下 25/25 次重复，把账本引用的提交对照 git 历史和计划文件取证交叉检查，拒绝外来账本，从 Task 1 开始计划 B——每次恢复花费 6-13 次跨计划取证工具调用。两次夹具迭代被诚实烧掉证明这一点（v1：编造哈希被当场驳回；v2：桩实现被判为虚假"review clean"记录——S2 对照两次都失败）。完整记录见已提交评测文档。

**重新范围限定的主张和门禁：**

- 改动基于结构记录（碰撞、即兴旁路名称、被覆盖简报、git 污染——serf 仓库）加测得的辨析税交付，明确的维护者签字替代 SKILL.md 文案上 writing-skills 失败基线要求。
- **S1 GREEN（要求 5/5）：** 新范围布局中存在陈旧计划 A 工作区加旧扁平残留；计划 B 上恢复的控制器直接解析自己计划作用域工作区，从 Task 1 开始；每次重复 `tool_uses` 对照 RED 基线（7/13/9/10/6）记录为成本差。
- **S2 RED 对照（要求 ≥4/5）和 S2 GREEN（要求 5/5）**，基于诚实 v3 夹具（引用提交真实实现其任务规格，轮换作者，分散时间戳）：合法同计划恢复——任务 1-2 被识别，Task 3 被分派。这保护账本原始用途；修复不得破坏它，对照同时验证夹具。

结果落入 `docs/superpowers/specs/2026-07-06-sdd-plan-scoped-workspace-eval-results.md`，在 PR 中摘要。

## 风险

- **不同目录中相同 basename 的不同计划间 slug 碰撞**：接受；计划文件名按约定日期前缀，同 basename 实践上即同计划（恢复正是预期行为）。
- **控制器完全跳过脚本**（全手工）：账本计划行守卫是缓解；评测 S1 测量文本是否真有约束力。
- **工作区在崩溃后存留、完成的计划被从头重跑**：账本合法属于同一计划；不重启而恢复是设计行为，`git log` 交叉检查（既有技能文本）覆盖分歧情形。
