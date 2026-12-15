---
name: finishing-a-development-branch
description: 实现完成、全部测试通过后使用，用于决定如何集成这份工作。
---

# 收尾开发分支

## 概览

**核心原则：** 核实测试 → 检测环境 → 给出选项 → 执行选择 → 清理。

**开始时声明：** "I'm using the finishing-a-development-branch skill to complete this work."

## 第 1 步：核实测试

运行项目的完整测试套件（`npm test` / `cargo test` / `pytest` / `go test ./...`）。

**若测试失败**，报告失败情况并停止——菜单要在测试套件全绿之后才给出：

```
Tests failing (<N> failures). Must fix before completing:

[Show failures]
```

**若测试通过：** 继续第 2 步。

## 第 2 步：检测环境

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
# 趁仍在工作区内时捕获——第 5 步会切换目录，
# 清理（第 6 步）需要此值
WORKTREE_PATH=$(git rev-parse --show-toplevel)
```

这决定展示哪个菜单以及清理方式：

| 状态 | 菜单 | 清理 |
|-------|------|---------|
| `GIT_DIR == GIT_COMMON`（普通仓库） | 标准 3 个选项 | 没有需要清理的 worktree |
| `GIT_DIR != GIT_COMMON`，命名分支 | 标准 3 个选项 | 按来源处理（见第 6 步） |
| `GIT_DIR != GIT_COMMON`，detached HEAD | 精简 2 个选项（无合并） | 外部管理——保持原样 |

## 第 3 步：确定基准分支

基准分支是本工作分叉自的分支——通常在计划、
对话或分支的上游中已写明。若尚未
确定，询问："This branch split from <your best guess> - is that correct?"
合并之前先确认：合并到错误的基准分支，撤销成本很高。

## 第 4 步：给出选项

**普通仓库和命名分支 worktree——严格给出以下 3 个选项：**

```
Implementation complete. What would you like to do?

1. Merge back to <base-branch> locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)

Which option?
```

**detached HEAD——严格给出以下 2 个选项：**

```
Implementation complete. You're on a detached HEAD (externally managed workspace).

1. Push as new branch and create a Pull Request
2. Keep as-is (I'll handle it later)

Which option?
```

菜单严格按原文呈现——简洁，每个选项都来自
上述列表。只有在你的人类伙伴明确要求丢弃
工作时（见下文"若你的人类伙伴要求丢弃工作"），
才可丢弃。等待其答复；集成决策
由其作出。

## 第 5 步：执行选择

### 选项 1：本地合并

```bash
# 获取主仓库根目录，保证当前目录安全
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"

# 先合并——确认成功之后再删除任何内容
git checkout <base-branch>
git pull
git merge <feature-branch>

# 在合并结果上核实测试
<test command>
```

若合并结果上测试失败：停止，保留 worktree 和分支
原地不动，进行调查——尚未推送任何内容，合并是
本地的，可恢复。

合并结果全绿后：清理 worktree（第 6 步），然后
删除分支：

```bash
git branch -d <feature-branch>
```

### 选项 2：推送并创建 PR

```bash
git push -u origin <feature-branch>
# 在 detached HEAD 上，在远端为新分支命名：
# git push origin HEAD:refs/heads/<new-branch>
```

然后用 forge 工具针对 <base-branch> 创建拉取/合并请求
——有 CLI 就用 CLI，否则用多数 forge 推送时
打印的创建 URL；若仓库有 PR 模板和惯例，遵循
它们，并把 URL 报告给你的人类伙伴。

保留 worktree——你的人类伙伴在那里迭代 PR 反馈。

### 选项 3：保持原样

报告："Keeping branch <name>. Worktree preserved at <path>."

### 若你的人类伙伴要求丢弃工作

此路径仅作为对明确丢弃工作请求的回应而存在。
先确认：

```
This will permanently delete:
- Branch <name>
- All commits: <commit-list>
- Worktree at <path>

Type 'discard' to confirm.
```

等待这一确切确认。确认到达后：

```bash
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
```

然后清理 worktree（第 6 步），并强制删除分支：

```bash
git branch -D <feature-branch>
```

## 第 6 步：清理工作区

**适用于选项 1 和已确认的丢弃。** 选项 2、3 始终
保留 worktree。两个调用方都已切换目录到
主仓库根目录——worktree 移除必须从 worktree 外部运行——
并使用第 2 步在目录切换之前捕获的
`GIT_DIR`/`GIT_COMMON`/`WORKTREE_PATH` 值。

**若 `GIT_DIR == GIT_COMMON`：** 普通仓库，没有需要清理的 worktree。完成。

**若 `WORKTREE_PATH` 位于 `.worktrees/` 或 `worktrees/` 之下：** Superpowers
创建了此 worktree——清理由我们负责：

```bash
git worktree remove "$WORKTREE_PATH"
git worktree prune  # 自愈：清理任何失效的注册记录
```

**若移除被拒绝**（`contains modified or untracked files`）：该
worktree 持有别处不存在的文件——未提交的计划、笔记
或草稿工作。绝不要主动使用 `--force`。向你的人类伙伴
说明利害并询问：

```bash
git -C "$WORKTREE_PATH" status --porcelain -uall
```

```
Worktree removal refused — these files were never committed:

<file list>

1. Commit them to <branch> before cleanup
2. Move them into <main repo root>
3. Delete them (unrecoverable)

Which?
```

执行所选操作，然后移除 worktree。

**否则：** 此工作区归宿主环境所有——保持
原样。若你的平台提供工作区退出工具，使用它。

## 快速参考

| 选项 | 合并 | 推送 | 保留 worktree | 清理分支 |
|--------|-------|------|---------------|----------------|
| 1. 本地合并 | 是 | - | - | 是 |
| 2. 创建 PR | - | 是 | 是 | - |
| 3. 保持原样 | - | - | 是 | - |
| 丢弃（仅明确请求） | - | - | - | 是（强制） |

## 常见借口

| 借口 | 实际情况 |
|--------|---------|
| "Tests passed earlier this session" | 在你即将集成的代码树上运行测试套件。一次全绿只证明它所运行的那棵树。 |
| "They obviously want it merged" | 集成是你人类伙伴的决策。给出菜单并等待。 |
| "They seem done with this feature — I'll offer to discard it" | 菜单按原文即为完整。只有你的人类伙伴明确说出丢弃要求时才丢弃。 |
| "'Yeah, get rid of it' counts as confirmation" | 只有输入的 `discard` 一词才授权删除。 |
| "The PR is up, so the worktree is clutter now" | PR 反馈要在该 worktree 中修复。工作落地之前它都保留。 |
| "This other worktree looks stale — I'll clean it too" | 只清理 `.worktrees/` 或 `worktrees/` 之下的 worktree。其余一切归宿主所有。 |
| "Removal refused — `--force` is just finishing the cleanup" | 拒绝意味着文件只存在于该 worktree 中。`--force` 会永久销毁它们。向你的人类伙伴说明并询问。 |
| "The merged-result failure is probably flaky" | 合并结果失败即停止一切。调查期间分支和 worktree 保持原地不动。 |
| "The base branch is obviously main" | 确认分叉点或询问。合并到错误的基准分支，撤销成本很高。 |
| "The push was rejected — force-push will fix it" | 推送被拒绝意味着远端已变动。先调查；仅在你的人类伙伴明确要求时才强制推送。 |
