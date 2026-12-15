---
name: using-git-worktrees
description: 启动需要与当前工作区隔离的功能开发时，或执行实现计划之前使用；通过原生工具或 git worktree 兜底确保存在隔离的工作区。
---

# 使用 Git Worktree

## 概览

确保工作在隔离的工作区中进行。优先使用平台原生的 worktree 工具；仅在没有原生工具可用时，回退到手工 git worktree。

**核心原则：** 先检测既有隔离状态，再使用原生工具，最后回退到 git。绝不与执行框架对抗。

**开始时声明：** "I'm using the using-git-worktrees skill to set up an isolated workspace."

## 步骤 0：检测既有隔离状态

**创建任何内容之前，先检查是否已处于隔离工作区中。**

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

**子模块守卫：** `GIT_DIR != GIT_COMMON` 在 git 子模块内同样成立。在得出"已处于 worktree 中"的结论之前，先确认自己不在子模块内：

```bash
# 若此命令返回路径，说明你在子模块内，而非 worktree——按普通仓库处理
git rev-parse --show-superproject-working-tree 2>/dev/null
```

**若 `GIT_DIR != GIT_COMMON`（且不在子模块内）：** 你已处于关联 worktree 中。跳到步骤 2（项目设置）。不要再创建另一个 worktree。

按分支状态汇报：
- 处于分支上："Already in isolated workspace at `<path>` on branch `<name>`."
- 分离 HEAD："Already in isolated workspace at `<path>` (detached HEAD, externally managed). Branch creation needed at finish time."

**若 `GIT_DIR == GIT_COMMON`（或处于子模块内）：** 你处于普通仓库检出中。

用户是否已在你的指令中表明 worktree 偏好？若没有，创建 worktree 前先征得同意：

> "Would you like me to set up an isolated worktree? It protects your current branch from changes."

既有明确偏好的，直接遵循，不再询问。若用户拒绝同意，则就地工作，跳到步骤 2。

## 步骤 1：创建隔离工作区

**有两种机制，按此顺序尝试。**

### 1a. 原生 worktree 工具（优先）

用户已要求隔离工作区（步骤 0 已征得同意）。你是否已有创建 worktree 的途径？可能是名为 `EnterWorktree`、`WorktreeCreate` 的工具、`/worktree` 命令或 `--worktree` 参数。若有，直接使用并跳到步骤 2。

原生工具自动处理目录放置、分支创建和清理。已有原生工具时再用 `git worktree add`，会产生执行框架无法查看或管理的幽灵状态。

仅在没有可用的原生 worktree 工具时，才进入步骤 1b。

### 1b. git worktree 兜底

**仅在步骤 1a 不适用时使用**——即没有可用的原生 worktree 工具。用 git 手工创建 worktree。

#### 目录选择

按以下优先级顺序选择。用户明确偏好始终高于观察到的文件系统状态。

1. **检查指令中是否声明了 worktree 目录偏好。** 用户已指定的，直接使用，不再询问。

2. **查找既有的项目本地 worktree 目录：**
   ```bash
   ls -d .worktrees 2>/dev/null     # 首选（隐藏）
   ls -d worktrees 2>/dev/null      # 备选
   ```
   找到则使用。两者同时存在时，`.worktrees` 优先。

3. **若没有其他依据**，默认使用项目根目录下的 `.worktrees/`。

#### 安全校验（仅限项目本地目录）

**创建 worktree 前必须确认目录已被忽略：**

```bash
git check-ignore -q .worktrees 2>/dev/null || git check-ignore -q worktrees 2>/dev/null
```

**若未被忽略：** 加入 .gitignore，提交该改动，再继续。

**为何关键：** 防止误将 worktree 内容提交到仓库。

#### 创建 worktree

```bash
# 根据所选位置确定路径
path="$LOCATION/$BRANCH_NAME"

git worktree add "$path" -b "$BRANCH_NAME"
cd "$path"
```

**沙箱兜底：** 若 `git worktree add` 因权限错误失败（沙箱拒绝），告知用户沙箱阻止了 worktree 创建，改为在当前目录工作。然后就地执行环境准备和基线测试。

## 步骤 2：项目设置

自动识别并运行相应的准备：

```bash
# Node.js
if [ -f package.json ]; then npm install; fi

# Rust
if [ -f Cargo.toml ]; then cargo build; fi

# Python
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
if [ -f pyproject.toml ]; then poetry install; fi

# Go
if [ -f go.mod ]; then go mod download; fi
```

## 步骤 3：验证干净基线

运行测试，确保工作区起点干净：

```bash
# 使用适合项目的命令
npm test / cargo test / pytest / go test ./...
```

**测试失败：** 报告失败情况，询问是继续还是调查。

**测试通过：** 报告已就绪。

### 汇报

```
Worktree 已就绪：<full-path>
测试通过（<N> 个测试，0 失败）
准备实现 <feature-name>
```

## 速查表

| 情形 | 动作 |
|-----------|--------|
| 已处于关联 worktree | 跳过创建（步骤 0） |
| 处于子模块内 | 按普通仓库处理（步骤 0 守卫） |
| 有可用的原生 worktree 工具 | 使用它（步骤 1a） |
| 没有原生工具 | 回退到 git worktree（步骤 1b） |
| `.worktrees/` 存在 | 使用它（确认已被忽略） |
| `worktrees/` 存在 | 使用它（确认已被忽略） |
| 两者都存在 | 使用 `.worktrees/` |
| 两者都不存在 | 检查指令文件，再默认使用 `.worktrees/` |
| 目录未被忽略 | 加入 .gitignore + 提交 |
| 创建时权限错误 | 沙箱兜底，就地工作 |
| 基线测试失败 | 报告失败情况 + 询问 |
| 无 package.json/Cargo.toml | 跳过依赖安装 |

## 常见的自我合理化

| 借口 | 事实 |
|--------|---------|
| "I'm obviously not in a worktree — no need to check" | 运行步骤 0。执行框架创建的隔离和子模块都会骗过肉眼；检测命令才能定论。 |
| "`git worktree add` is quicker than hunting for a native tool" | 原生工具（如 `EnterWorktree`）负责目录放置、分支和清理。绕过它是头号错误——会产生执行框架无法查看或管理的幽灵状态。 |
| "The worktree directory is surely ignored already" | 运行 `git check-ignore`。未被忽略的 worktree 目录会把整棵树提交进仓库。 |
| "Any directory name works" | 明确指令优先于既有项目本地目录，后者又优先于 `.worktrees/` 默认值。 |
| "The workspace is fresh — baseline tests can wait" | 不干净的基线会让今后每次失败都无法判断。现在就跑测试；是否带着失败继续由你的人类伙伴决定。 |
