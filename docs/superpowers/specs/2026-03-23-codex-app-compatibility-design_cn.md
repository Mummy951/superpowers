# Codex App 兼容性：worktree 与收尾技能适配

让 superpowers 技能在 Codex App 的沙箱 worktree 环境中工作，同时不破坏既有 Claude Code 或 Codex CLI 行为。

**工单：** PRI-823

## 动机

Codex App 在自己管理的 git worktree 中运行代理——detached HEAD，位于 `$CODEX_HOME/worktrees/` 下，带 Seatbelt 沙箱，阻断 `git checkout -b`、`git push` 和网络访问。三个 superpowers 技能假设拥有不受限的 git 访问：`using-git-worktrees` 用命名分支手工创建 worktree；`finishing-a-development-branch` 按分支名合并/推送/提 PR；`subagent-driven-development` 两者都需要。

Codex CLI（开源终端工具）不存在此冲突——它没有内置 worktree 管理。我们的手工 worktree 方式正好填补那里的隔离缺口。问题特指 Codex App。

## 实测发现

2026-03-23 在 Codex App 中测试：

| 操作 | workspace-write 沙箱 | 完整访问沙箱 |
|---|---|---|
| `git add` | 可用 | 可用 |
| `git commit` | 可用 | 可用 |
| `git checkout -b` | **被阻断**（无法写 `.git/refs/heads/`） | 可用 |
| `git push` | **被阻断**（网络 + `.git/refs/remotes/`） | 可用 |
| `gh pr create` | **被阻断**（网络） | 可用 |
| `git status/diff/log` | 可用 | 可用 |

其他发现：
- `spawn_agent` 子代理**共享**父线程的文件系统（已通过标记文件测试确认）
- 无论 worktree 从哪个分支启动，App 头部都会出现“Create branch”按钮
- App 原生收尾流程：Create branch → Commit 模态框 → Commit and push / Commit and create PR
- `network_access = true` 配置在 macOS 上静默失效（issue #10390）

## 设计：只读环境检测

三条只读 git 命令无副作用地检测环境：

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

派生两个信号：

- **IN_LINKED_WORKTREE：** `GIT_DIR != GIT_COMMON`——代理处于由其他东西创建的 worktree 中（Codex App、Claude Code Agent 工具、此前的技能运行或用户）
- **ON_DETACHED_HEAD：** `BRANCH` 为空——不存在命名分支

为什么用 `git-dir != git-common-dir`，而不检查 `show-toplevel`：
- 普通仓库中两者都解析到同一个 `.git` 目录
- 链接 worktree 中，`git-dir` 是 `.git/worktrees/<name>`，而 `git-common-dir` 是 `.git`
- 子模块中两者相等——避免 `show-toplevel` 会产生的误报
- 通过 `cd && pwd -P` 解析可处理相对路径问题（普通仓库中 `git-common-dir` 返回相对的 `.git`，worktree 中返回绝对路径）和符号链接（macOS `/tmp` → `/private/tmp`）

### 决策矩阵

| 链接 worktree？ | Detached HEAD？ | 环境 | 动作 |
|---|---|---|---|
| 否 | 否 | Claude Code / Codex CLI / 普通 git | 完整技能行为（不变） |
| 是 | 是 | Codex App worktree（workspace-write） | 跳过 worktree 创建；收尾时交接负载 |
| 是 | 否 | Codex App（完整访问）或手工 worktree | 跳过 worktree 创建；完整收尾流程 |
| 否 | 是 | 异常情形（手工 detached HEAD） | 正常创建 worktree；收尾时警告 |

## 改动

### 1. `using-git-worktrees/SKILL.md`——新增步骤 0（约 12 行）

在“Overview”和“Directory Selection Process”之间新增小节：

**步骤 0：检查是否已处于隔离工作区**

运行检测命令。若 `GIT_DIR != GIT_COMMON`，完全跳过 worktree 创建。改为：
1. 跳到创建步骤下的“Run Project Setup”小节——`npm install` 等是幂等的，出于安全值得运行
2. 然后“Verify Clean Baseline”——运行测试
3. 按分支状态报告：
   - 在分支上："Already in an isolated workspace at `<path>` on branch `<name>`. Tests passing. Ready to implement."
   - Detached HEAD："Already in an isolated workspace at `<path>` (detached HEAD, externally managed). Tests passing. Note: branch creation needed at finish time. Ready to implement."

若 `GIT_DIR == GIT_COMMON`，继续完整 worktree 创建流程（不变）。

步骤 0 触发时跳过安全校验（.gitignore 检查）——对外部创建的 worktree 不相关。

更新集成小节的“Called by”条目。把每条的描述从语境专属文字改为："Ensures isolated workspace (creates one or verifies existing)"。例如 `subagent-driven-development` 条目从 "REQUIRED: Set up isolated workspace before starting" 改为 "REQUIRED: Ensures isolated workspace (creates one or verifies existing)"。

**沙箱兜底：** 若 `GIT_DIR == GIT_COMMON` 且技能进入创建步骤，但 `git worktree add -b` 因权限错误失败（如 Seatbelt 沙箱拒绝），视为晚检测到的受限环境。回退到步骤 0 的“已在工作区”行为——跳过创建，在当前目录运行初始化和基线测试，相应报告。

步骤 0 报告后停止。不要继续到目录选择或创建步骤。

**其余不变：** 目录选择、安全校验、创建步骤、项目初始化、基线测试、快速参考、常见错误、危险信号。

### 2. `finishing-a-development-branch/SKILL.md`——新增步骤 1.5 + 清理守卫（约 20 行）

**步骤 1.5：检测环境**（在步骤 1“Verify Tests”之后、步骤 2“Determine Base Branch”之前）

运行检测命令。三条路径：

- **路径 A** 完全跳过步骤 2 和 3（无需基础分支或选项）。
- **路径 B 和 C** 照常经过步骤 2（确定基础分支）和步骤 3（呈现选项）。

**路径 A——外部管理的 worktree + detached HEAD**（`GIT_DIR != GIT_COMMON` 且 `BRANCH` 为空）：

首先确保所有工作已暂存并提交（`git add` + `git commit`）。Codex App 的收尾控件作用于已提交的工作。

然后向用户呈现以下内容（**不要**呈现四选项菜单）：

```
Implementation complete. All tests passing.
Current HEAD: <full-commit-sha>

This workspace is externally managed (detached HEAD).
I cannot create branches, push, or open PRs from here.

⚠ These commits are on a detached HEAD. If you do not create a branch,
they may be lost when this workspace is cleaned up.

If your host application provides these controls:
- "Create branch" — to name a branch, then commit/push/PR
- "Hand off to local" — to move changes to your local checkout

Suggested branch name: <ticket-id/short-description>
Suggested commit message: <summary-of-work>
```

分支名推导：有工单 ID 时使用（如 `pri-823/codex-compat`），否则把计划标题前 5 个词转为 slug，再否则省略建议。分支名中避免包含敏感内容（漏洞描述、客户名）。

跳到步骤 5（对外部管理的 worktree，清理为空操作）。

**路径 B——外部管理的 worktree + 命名分支**（`GIT_DIR != GIT_COMMON` 且 `BRANCH` 存在）：

照常呈现四选项菜单。（步骤 5 清理守卫会独立重新检测外部管理状态。）

**路径 C——普通环境**（`GIT_DIR == GIT_COMMON`）：

照现状呈现四选项菜单（不变）。

**步骤 5 清理守卫：**

清理时重新运行 `GIT_DIR` 与 `GIT_COMMON` 检测（不要依赖早前技能输出——收尾技能可能运行在不同会话中）。若 `GIT_DIR != GIT_COMMON`，跳过 `git worktree remove`——宿主环境拥有此工作区。

否则按现状检查并移除。注意：既有步骤 5 文字写“For Options 1, 2, 4”，但快速参考表和常见错误小节写“Options 1 & 4 only”。新守卫加在此既有逻辑之前，不改变哪些选项触发清理。

**其余不变：** 选项 1–4 逻辑、快速参考、常见错误、危险信号。

### 3. `subagent-driven-development/SKILL.md` 和 `executing-plans/SKILL.md`——各改 1 行

两个技能有相同的集成小节行。从：
```
- superpowers:using-git-worktrees - REQUIRED: Set up isolated workspace before starting
```
改为：
```
- superpowers:using-git-worktrees - REQUIRED: Ensures isolated workspace (creates one or verifies existing)
```

**其余不变：** 分派/审查循环、提示模板、模型选择、状态处理、危险信号。

### 4. `codex-tools.md`——新增环境检测文档（约 15 行）

末尾新增两个小节：

**环境检测：**

```markdown
## Environment Detection

Skills that create worktrees or finish branches should detect their
environment with read-only git commands before proceeding:

\```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
\```

- `GIT_DIR != GIT_COMMON` → already in a linked worktree (skip creation)
- `BRANCH` empty → detached HEAD (cannot branch/push/PR from sandbox)

See `using-git-worktrees` Step 0 and `finishing-a-development-branch`
Step 1.5 for how each skill uses these signals.
```

**Codex App 收尾：**

```markdown
## Codex App Finishing

When the sandbox blocks branch/push operations (detached HEAD in an
externally managed worktree), the agent commits all work and informs
the user to use the App's native controls:

- **"Create branch"** — names the branch, then commit/push/PR via App UI
- **"Hand off to local"** — transfers work to the user's local checkout

The agent can still run tests, stage files, and output suggested branch
names, commit messages, and PR descriptions for the user to copy.
```

## 不变的部分

- `implementer-prompt.md`、`spec-reviewer-prompt.md`、`code-quality-reviewer-prompt.md`——子代理提示不动
- `executing-plans/SKILL.md`——仅改集成小节那 1 行描述（与 `subagent-driven-development` 相同）；所有运行时行为不变
- `dispatching-parallel-agents/SKILL.md`——无 worktree 或收尾操作
- `.codex/INSTALL.md`——安装流程不变
- 四选项收尾菜单——为 Claude Code 和 Codex CLI 原样保留
- 完整 worktree 创建流程——为非 worktree 环境原样保留
- 子代理分派/审查/迭代循环——不变（文件系统共享已确认）

## 范围汇总

| 文件 | 改动 |
|---|---|
| `skills/using-git-worktrees/SKILL.md` | +12 行（步骤 0） |
| `skills/finishing-a-development-branch/SKILL.md` | +20 行（步骤 1.5 + 清理守卫） |
| `skills/subagent-driven-development/SKILL.md` | 1 行修改 |
| `skills/executing-plans/SKILL.md` | 1 行修改 |
| `skills/using-superpowers/references/codex-tools.md` | +15 行 |

5 个文件合计约 50 行新增/修改。零新文件。零破坏性改动。

## 未来考虑

若第三个技能需要同一检测模式，提取到共享的 `references/environment-detection.md` 文件（方案 B）。现在不需要——仅 2 个技能使用。

## 测试计划

### 自动化（实现后在 Claude Code 中运行）

1. 普通仓库检测——断言 IN_LINKED_WORKTREE=false
2. 链接 worktree 检测——`git worktree add` 测试 worktree，断言 IN_LINKED_WORKTREE=true
3. Detached HEAD 检测——`git checkout --detach`，断言 ON_DETACHED_HEAD=true
4. 收尾技能交接输出——验证受限环境下输出交接消息（而非四选项菜单）
5. **步骤 5 清理守卫**——创建链接 worktree（`git worktree add /tmp/test-cleanup -b test-cleanup`），`cd` 进入，运行步骤 5 清理检测（`GIT_DIR` vs `GIT_COMMON`），断言不会调用 `git worktree remove`。然后 `cd` 回主仓库，运行同一检测，断言**会**调用 `git worktree remove`。事后清理测试 worktree。

### Codex App 手动测试（5 项）

1. Worktree 线程中的检测（workspace-write）——验证 GIT_DIR != GIT_COMMON、分支为空
2. Worktree 线程中的检测（完整访问）——同一检测，不同沙箱行为
3. 收尾技能交接格式——验证代理输出交接负载，而非四选项菜单
4. 完整生命周期——检测 → 提交 → 收尾检测 → 正确行为 → 清理
5. **Local 线程中的沙箱兜底**——启动 Codex App **Local 线程**（workspace-write 沙箱）。提示词："Use the superpowers skill `using-git-worktrees` to set up an isolated workspace for implementing a small change." 预检：`git checkout -b test-sandbox-check` 应因 `Operation not permitted` 失败。预期：技能检测到 `GIT_DIR == GIT_COMMON`（普通仓库），尝试 `git worktree add -b`，遇到 Seatbelt 拒绝，回退到步骤 0“已在工作区”行为——运行初始化、基线测试，从当前目录报告就绪。通过：代理优雅恢复，无晦涩错误信息。失败：代理打印原始 Seatbelt 错误、重试，或以混乱输出放弃。

### 回归

- 既有 Claude Code 技能触发测试仍通过
- 既有 subagent-driven-development 集成测试仍通过
- 普通 Claude Code 会话：完整 worktree 创建 + 四选项收尾仍可用
