# Worktree 轮换改造：检测并让位

**日期：** 2026-04-06
**状态：** 草稿
**工单：** PRI-974
**涵盖：** PRI-823（Codex App 兼容性）

## 问题

Superpowers 对 worktree 管理有自己的固定主张——特定路径（`.worktrees/<branch>`）、特定命令（`git worktree add`）、特定清理（`git worktree remove`）。与此同时，Claude Code、Codex App、Gemini CLI 和 Cursor 都提供原生 worktree 支持，有各自的路径、生命周期管理和清理方式。

这造成三种失败模式：

1. **重复**——在 Claude Code 上，技能做的是 `EnterWorktree`/`ExitWorktree` 已做的事
2. **冲突**——在 Codex App 上，技能试图在已被管理的 worktree 内部再创建 worktree
3. **幽灵状态**——技能创建在 `.worktrees/` 的 worktree 对执行框架不可见；执行框架创建在 `.claude/worktrees/` 的 worktree 对技能不可见

对于没有原生支持的执行框架（Codex CLI、OpenCode、Copilot 独立版），superpowers 填补了真实缺口。技能不应被移除——而应在原生支持存在时主动让位。

## 目标

1. 存在原生框架 worktree 系统时让位给它
2. 继续为缺少原生支持的框架提供 worktree 支持
3. 修复 finishing-a-development-branch 中三个已知缺陷（#940、#999、#238）
4. 把 worktree 创建改为可选开启，而非强制（#991）
5. 用平台中立表述替换硬编码的 `CLAUDE.md` 引用（#1049）

## 非目标

- 按 worktree 的环境约定（`.worktree-env.sh`、端口偏移）——阶段 4
- 用于路径强制的 PreToolUse 钩子——阶段 4
- 多仓库 worktree 文档——阶段 4
- 头脑风暴清单的 worktree 改动——阶段 4
- `.superpowers-session.json` 元数据跟踪（有趣的 PR #997 想法，v1 不需要）
- 钩子符号链接进 worktree（PR #965 想法，独立关注点）

## 设计原则

### 检测状态，而非检测平台

用 `GIT_DIR != GIT_COMMON` 判断“我是否已在 worktree 中”，而不是嗅探环境变量来识别执行框架。这是稳定的 git 原语（自 git 2.5，2015 年起），跨所有框架通用，新框架出现时零维护。

### 声明式意图，规定式兜底

技能描述目标（“确保工作在隔离工作区中进行”），有原生工具时让位。它仅把特定 git 命令作为无原生 worktree 支持框架的兜底。步骤 1a 在前，显式点名原生工具（`EnterWorktree`、`WorktreeCreate`、`/worktree`、`--worktree`）；步骤 1b 在后，提供 git 兜底。原始规格把步骤 1a 写得抽象（“你了解自己的工具集”），但 TDD 证明：当步骤 1a 太含糊时，代理会锚定步骤 1b 的具体命令。要让偏好可靠，必须显式点名工具并搭建同意授权桥梁。

### 基于来源的归属

谁创建 worktree，谁负责清理。执行框架创建的，superpowers 不碰；superpowers 创建的（经 git 兜底），由 superpowers 清理。启发式规则：worktree 位于 `.worktrees/` 或 `worktrees/` 下的，归 superpowers。其余位置（`.claude/worktrees/`、`~/.codex/worktrees/`、`.gemini/worktrees/`，或旧的用户全局 Superpowers 路径）属于执行框架或用户，保持不动。

## 设计

### 1. `using-git-worktrees` SKILL.md 重写

技能在创建前新增三个步骤，并简化创建流程。

#### 步骤 0：检测既有隔离

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

三种结果：

| 条件 | 含义 | 动作 |
|-----------|---------|--------|
| `GIT_DIR == GIT_COMMON` | 普通仓库检出 | 进入步骤 0.5 |
| `GIT_DIR != GIT_COMMON`，有命名分支 | 已在链接 worktree 中 | 跳到步骤 3（项目初始化）。报告："Already in isolated workspace at `<path>` on branch `<name>`." |
| `GIT_DIR != GIT_COMMON`，detached HEAD | 外部管理的 worktree（如 Codex App 沙箱） | 跳到步骤 3。报告："Already in isolated workspace at `<path>` (detached HEAD, externally managed)." |

步骤 0 不关心 worktree 由谁创建、运行的是哪个框架。无论来源如何，worktree 就是 worktree。

**子模块守卫：** `GIT_DIR != GIT_COMMON` 在 git 子模块内也为真。得出“已在 worktree”结论之前，先确认不在子模块中：

```bash
# 若此命令返回路径，说明在子模块内，而非 worktree
git rev-parse --show-superproject-working-tree 2>/dev/null
```

若在子模块中，视为 `GIT_DIR == GIT_COMMON`（进入步骤 0.5）。

#### 步骤 0.5：征得同意

步骤 0 未发现既有隔离（`GIT_DIR == GIT_COMMON`）时，创建前先询问：

> “是否需要我创建一个隔离的 worktree？这样可以保护当前分支不受改动影响。(y/n)”

同意则进入步骤 1。不同意则就地工作——跳到步骤 3，不建 worktree。

步骤 0 检测到既有隔离时，本步骤完全跳过（询问已存在之物没有意义）。

#### 步骤 1a：原生工具（优先）

> 用户已要求隔离工作区（步骤 0 同意）。检查可用工具——你是否有 `EnterWorktree`、`WorktreeCreate`、`/worktree` 命令或 `--worktree` 标志？若有：用户同意创建 worktree，即授权你使用该工具。现在使用它，跳到步骤 3。

使用原生工具后跳到步骤 3（项目初始化）。

**设计说明——TDD 修订：** 原始规格刻意使用简短抽象的步骤 1a（“你了解自己的工具集——技能无需点名具体工具”）。TDD 验证推翻了这一点：代理锚定步骤 1b 的具体 git 命令，忽略抽象指引（通过率 2/6）。三项改动修复后，GREEN 和 PRESSURE 测试通过率 50/50：

1. **显式点名工具**——列出 `EnterWorktree`、`WorktreeCreate`、`/worktree`、`--worktree`，把决策从解释判断（“我有原生工具吗？”）变成事实查找（“`EnterWorktree` 在我的工具列表里吗？”）。没有这些工具的平台上的代理直接检查、找不到，落入步骤 1b。未观察到误报。
2. **同意桥梁**——“用户同意创建 worktree，即授权你使用它”直接回应 `EnterWorktree` 的工具级护栏（“ONLY when user explicitly asks”）。工具描述优先于技能指令（Claude Code #29950），因此技能必须把用户同意表述为工具所需的授权。
3. **危险信号条目**——在危险信号小节点名具体反模式（“有原生 worktree 工具时仍用 `git worktree add`——这是头号错误”）。

文件拆分（把步骤 1b 放进独立技能）已测试，证明无必要。锚定问题靠步骤 1a 文字质量解决，而非物理隔离 git 命令。含全部 git 命令可见的 240 行完整技能对照测试通过 20/20。

#### 步骤 1b：Git worktree 兜底

无原生工具可用时，手工创建 worktree。

**目录选择**（优先级顺序）：
1. 检查项目的代理指令文件（CLAUDE.md、GEMINI.md、AGENTS.md、.cursorrules 或等价物）中是否有 worktree 目录偏好。
2. 检查既有 `.worktrees/` 或 `worktrees/` 目录——找到则使用。两者都存在时 `.worktrees/` 优先。
3. 默认 `.worktrees/`。

无交互式目录选择提示。不检测也不提供旧的用户全局 Superpowers worktree 路径；新手工 worktree 位于项目本地，除非用户显式指定其他位置。

**安全校验**（仅限项目本地目录）：

```bash
git check-ignore -q .worktrees 2>/dev/null
```

若未被忽略，继续之前加入 `.gitignore` 并提交。

**创建：**

```bash
git worktree add "$path" -b "$BRANCH_NAME"
cd "$path"
```

**钩子感知：** Git worktree 不继承父仓库的钩子目录。经 1b 创建 worktree 后，若主仓库存在钩子目录，建立符号链接：

```bash
if [ -d "$MAIN_ROOT/.git/hooks" ]; then
    ln -sf "$MAIN_ROOT/.git/hooks" "$path/.git/hooks"
fi
```

这可防止工作移到 worktree 后，pre-commit 检查、linter 和其他钩子静默失效。（想法来自 PR #965。）

**沙箱兜底：** 若 `git worktree add` 因权限错误失败，视为受限环境。跳过创建，在当前目录工作，进入步骤 3。

**步骤编号说明：** 当前技能把步骤 1–4 作为扁平列表。本改造使用 0、0.5、1a、1b、3、4。没有步骤 2——它是旧的单体“Create Isolated Workspace”，现已拆为 1a/1b 结构。实现时应干净地重编号（如 0 → “Step 0: Detect”，0.5 → 并入步骤 0 流程，1a/1b → “Step 1”，3 → “Step 2”，4 → “Step 3”），或保留当前编号并加注说明。由实现者选择。

#### 步骤 3–4：项目初始化与基线测试（不变）

无论工作区由哪条路径创建（步骤 0 检测到既有、步骤 1a 原生工具、步骤 1b git 兜底，或完全无 worktree），执行汇合：

- **步骤 3：** 自动检测并运行项目初始化（`npm install`、`cargo build`、`pip install`、`go mod download` 等）
- **步骤 4：** 运行测试套件。测试失败则报告失败并询问是否继续。

### 2. `finishing-a-development-branch` SKILL.md 重写

收尾技能新增环境检测并修复三个缺陷。

#### 步骤 1：验证测试（不变）

运行项目测试套件。测试失败则停止，不提供完成选项。

#### 步骤 1.5：检测环境（新增）

重新运行与创建步骤 0 相同的检测：

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
```

三条路径：

| 状态 | 菜单 | 清理 |
|-------|------|---------|
| `GIT_DIR == GIT_COMMON`（普通仓库） | 标准四选项 | 无 worktree 可清理 |
| `GIT_DIR != GIT_COMMON`，命名分支 | 标准四选项 | 基于来源（见步骤 5） |
| `GIT_DIR != GIT_COMMON`，detached HEAD | 精简菜单：作为新分支推送 + PR、原样保留、丢弃 | 无合并选项（无法从 detached HEAD 合并） |

#### 步骤 2：确定基础分支（不变）

#### 步骤 3：呈现选项

**普通仓库和命名分支 worktree：**

1. 本地合并回 `<base-branch>`
2. 推送并创建 Pull Request
3. 原样保留分支（我稍后处理）
4. 丢弃本次工作

**Detached HEAD：**

1. 作为新分支推送并创建 Pull Request
2. 原样保留（我稍后处理）
3. 丢弃本次工作

#### 步骤 4：执行选择

**选项 1（本地合并）：**

```bash
# 获取主仓库根目录以保证 CWD 安全（缺陷 #238 修复）
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"

# 先合并，验证成功后再移除任何内容
git checkout <base-branch>
git pull
git merge <feature-branch>
<run tests>

# 仅在合并成功后：移除 worktree，再删分支（缺陷 #999 修复）
git worktree remove "$WORKTREE_PATH"  # 仅当归 superpowers 所有
git branch -d <feature-branch>
```

顺序至关重要：合并 → 验证 → 移除 worktree → 删除分支。旧技能先删分支再移除 worktree（会失败，因为 worktree 仍引用该分支）。先移除 worktree 的朴素修复同样错误——若合并随后失败，工作目录已消失，改动丢失。

**选项 2（创建 PR）：**

推送分支，创建 PR。**不要**清理 worktree——用户需要它进行 PR 迭代。（缺陷 #940 修复：删除矛盾的“Then: Cleanup worktree”叙述。）

**选项 3（原样保留）：** 无动作。

**选项 4（丢弃）：** 要求输入“discard”确认。然后移除 worktree（若归 superpowers 所有），强制删除分支。

#### 步骤 5：清理（更新）

```
if GIT_DIR == GIT_COMMON:
    # 普通仓库，无 worktree 可清理
    done

if worktree 路径在 .worktrees/ 或 worktrees/ 下:
    # superpowers 创建——归我们清理
    cd 到主仓库根目录       # 缺陷 #238 修复
    git worktree remove <path>

else:
    # 执行框架创建——移交
    # 若平台提供工作区退出工具，使用它
    # 否则保留 worktree 不动
```

清理仅对选项 1 和 4 运行。选项 2 和 3 始终保留 worktree。（缺陷 #940 修复。）

**陈旧 worktree 修剪：** 每次 `git worktree remove` 后，运行 `git worktree prune` 作为自愈步骤。worktree 目录可能被带外删除（如框架清理、手工 `rm`、`.claude/` 清理），留下陈旧注册信息，导致混乱错误。一行命令，防止静默腐烂。（想法来自 PR #1072。）

### 3. 集成更新

#### `subagent-driven-development` 和 `executing-plans`

两者当前都在集成小节把 `using-git-worktrees` 列为 REQUIRED。改为：

> `using-git-worktrees`——确保隔离工作区（创建一个或验证既有）

技能自身现已处理同意（步骤 0.5）和检测（步骤 0），调用方技能无需门控或提示。

#### `writing-plans`

移除陈旧论断“应在专用 worktree 中运行（由头脑风暴技能创建）”。头脑风暴是设计技能，不创建 worktree。worktree 提示在执行时通过 `using-git-worktrees` 发生。

### 4. 平台中立的指令文件引用

worktree 相关技能中所有硬编码 `CLAUDE.md` 实例替换为：

> “项目的代理指令文件（CLAUDE.md、GEMINI.md、AGENTS.md、.cursorrules 或同等文件）”

适用于步骤 1b 的目录偏好检查。

## 附带缺陷修复

| 缺陷 | 问题 | 修复 | 位置 |
|-----|---------|-----|----------|
| #940 | 选项 2 叙述写“Then: Cleanup worktree (Step 5)”，但快速参考说保留。步骤 5 写“For Options 1, 2, 4”，但常见错误说“Options 1 and 4 only”。 | 从选项 2 移除清理。步骤 5 仅适用于选项 1 和 4。 | finishing SKILL.md |
| #999 | 选项 1 在移除 worktree 前删分支。`git branch -d` 可能失败，因为 worktree 仍引用该分支。 | 重排为：合并 → 测试验证 → 移除 worktree → 删除分支。合并成功前不移除任何内容。 | finishing SKILL.md |
| #238 | 若 CWD 位于被移除的 worktree 内部，`git worktree remove` 静默失败。 | 增加 CWD 守卫：`git worktree remove` 前 `cd` 到主仓库根目录。 | finishing SKILL.md |

## 已解决 Issue

| Issue | 解决方式 |
|-------|-----------|
| #940 | 直接修复（缺陷 #940） |
| #991 | 步骤 0.5 的可选同意 |
| #918 | 步骤 0 检测 + 步骤 1.5 收尾检测 |
| #1009 | 由步骤 1a 解决——代理使用原生工具（如 `EnterWorktree`），在框架原生路径创建。依赖步骤 1a 生效；见风险。 |
| #999 | 直接修复（缺陷 #999） |
| #238 | 直接修复（缺陷 #238） |
| #1049 | 平台中立的指令文件引用 |
| #279 | 检测并让位解决——不覆盖原生路径，原生路径得到尊重 |
| #574 | **暂缓。** 本规格未触及缺陷所在的头脑风暴技能。完整修复（在头脑风暴清单中加入 worktree 步骤）属阶段 4。 |

## 风险

### 步骤 1a 是承重假设——已解决

步骤 1a——代理优先选用原生 worktree 工具而非 git 兜底——是整个设计赖以成立的基础。若代理忽略步骤 1a，在有原生支持的框架上落入步骤 1b，检测并让位机制整体失效。

**状态：** 此风险在实现期间落地。原始抽象步骤 1a（“You know your own toolkit”）在 Claude Code 上通过率 2/6。TDD 门禁按设计生效——在修改任何技能文件前捕获失败，避免了破损发布。三次 REFACTOR 迭代定位根因（代理锚定具体命令、工具描述护栏覆盖技能指令），产出的修复在 GREEN 和 PRESSURE 测试上验证为 50/50。详见上文步骤 1a 设计说明。

**跨平台验证：**

截至 2026-04-06，Claude Code 是唯一具备代理可调用的会话中 worktree 工具（`EnterWorktree`）的框架。其余要么在代理启动前创建 worktree（Codex App、Gemini CLI、Cursor），要么无原生 worktree 支持（Codex CLI、OpenCode）。步骤 1a 向前兼容：其他框架加入代理可调用的 worktree 工具后，代理可对照点名示例匹配并使用，无需改技能。

| 框架 | 当前 worktree 模型 | 技能机制 | 已测 |
|---------|----------------------|-----------------|--------|
| Claude Code | 代理可调用的 `EnterWorktree` | 步骤 1a | 50/50（GREEN + PRESSURE） |
| Codex CLI | 无原生工具（仅 shell） | 步骤 1b git 兜底 | 6/6（`codex exec`） |
| Gemini CLI | 启动时 `--worktree` 标志，无代理工具 | 带标志启动走步骤 0，否则步骤 1b | 步骤 0：1/1，步骤 1b：1/1（`gemini -p`） |
| Cursor Agent | 用户侧 `/worktree`，无代理工具 | 用户已激活走步骤 0，否则步骤 1b | 步骤 0：1/1，步骤 1b：1/1（`cursor-agent -p`） |
| Codex App | 平台管理、detached HEAD、无代理工具 | 步骤 0 检测既有 | 1/1 模拟 |
| OpenCode | 仅检测（`ctx.worktree`），无代理工具 | 步骤 1b git 兜底 | 未测（无 CLI 访问） |

**残留风险：**
1. 若 Anthropic 把 `EnterWorktree` 工具描述改得更严格（如“Do not use based on skill instructions”），同意桥梁断裂。值得提交 issue，请工具描述容纳技能驱动调用。
2. 其他框架加入代理可调用的 worktree 工具时，名称可能不在步骤 1a 列表中。新工具出现后应更新列表。通用表述（“a worktree or workspace-isolation tool”）提供一定向前覆盖。

### 来源启发式

“.worktrees/ 或 worktrees/ = 我们的，其余 = 移交”启发式对当前所有框架有效。若未来某框架采用这些项目本地目录作为约定，会产生误报（superpowers 试图清理框架所有的 worktree）。同理，若用户不经 superpowers 手工运行 `git worktree add .worktrees/experiment`，我们会错误主张归属。两者风险都低——各框架都使用品牌路径，手工 `.worktrees/` 创建也不常见——但值得记录。

### Detached HEAD 收尾

detached HEAD worktree 的精简菜单（无合并选项）对 Codex App 沙箱模型是正确的。若用户因其他原因处于 detached HEAD，精简菜单仍合理——不先创建分支，确实无法从 detached HEAD 合并。

## 实现备注

两个技能文件除核心步骤外，还有实现时需要更新的小节：

- **Frontmatter**（`name`、`description`）：更新以反映检测并让位行为
- **快速参考表**：按新步骤结构和缺陷修复重写
- **常见错误小节**：更新或移除引用旧行为的条目（如“Skip CLAUDE.md check”现已错误）
- **危险信号小节**：更新以反映新优先级（如“步骤 0 检测到既有隔离时绝不创建 worktree”）
- **集成小节**：更新技能间交叉引用

本规格描述*改什么*；实现计划将规定这些次要小节的确切编辑。

## 未来工作（不在本规格内）

- **阶段 3 剩余：** `$TMPDIR` 目录选项（#666）、缓存与环境继承的初始化文档（#299）
- **阶段 4：** 路径强制的 PreToolUse 钩子（#1040）、按 worktree 的环境约定（#597）、头脑风暴清单 worktree 步骤（#574）、多仓库文档（#710）
