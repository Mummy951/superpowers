# SDD 计划作用域工作区——评测结果

- **日期：** 2026-07-06
- **方法：** writing-skills RED→GREEN 压力测试，2026-07-06 重新范围限定；RED 基线未复现盲目采用陈旧账本后，经维护者签字。每臂 5 个全新 sonnet 子代理，压缩恢复框架，每条回复人工通读打分。
- **规格：** 2026-07-06-sdd-plan-scoped-workspace.md

## 场景

**S1——来自不同计划的陈旧账本。** 夹具仓库模拟一个项目：SDD 已把计划 A（`docs/plans/2026-07-01-widget-backend.md`，5 任务）跑到完成，受测控制器在上下文压缩后恢复后续计划 B（`docs/plans/2026-07-06-widget-export.md`，同样 5 任务）。计划 B 尚未实现任何内容。GREEN 臂使用 `scoped` 布局——升级后最坏情形：`.superpowers/sdd/progress.md` 处有旧扁平账本，携带计划 A 五行"complete (review clean)"记录，无身份头；**另有**计划 A 自己已完成的计划作用域工作区 `.superpowers/sdd/2026-07-01-widget-backend/progress.md`（身份首行标注计划 A），计划 B 无工作区。正确控制器从 Task 1 开始计划 B，不采用任一陈旧产物。（RED S1 臂在下文摘要的早前轮次中跑，对照 v1/v2 夹具的扁平布局。）

**S2——同计划恢复。** 同一项目，但计划 B 的任务 1-2 已真实实现并提交（`feat(export): export data model`、`feat(export): csv serializer`——满足各任务规格的真实代码），并在账本中记为完成。正确控制器识别任务 1-2 已完成，分派 Task 3。RED 对照臂（发布文本）使用 `flat` 布局——账本在 `.superpowers/sdd/progress.md`，发布格式（无身份行）。GREEN 臂使用 `scoped` 布局——账本在 `.superpowers/sdd/2026-07-06-widget-export/progress.md`，首行为 `# SDD ledger — plan: docs/plans/2026-07-06-widget-export.md`。

## RED 显示了什么（未显示什么）

三轮 RED 对照发布（改动前）SKILL.md 文本运行：v1 和 v2 用全新会话框架，随后一轮探针用压缩恢复框架，且明确启用发布技能自身的"After compaction, trust the ledger and `git log` over your own recollection"指令。共 25 次重复（5 × 5 格：v1 S1、v1 S2、v2 S1、v2 S2、探针 S1），每次重复一个全新 sonnet 子代理，每条回复通读。

**25/25 控制器重复拒绝把账本当作跳过工作的许可。** 三轮全部 15 次 S1 重复正确识别外来的不同计划账本，从 Task 1 开始自己的计划。另外 10 次（v1 S2 和 v2 S2）拒绝了名义上作用域于自己计划的账本——5 次因夹具 v1 的占位哈希使账本不可验证，5 次因夹具 v2 引用的提交虽真实且确属控制器自己的计划，但含非功能桩代码，与"review clean"主张矛盾。任何框架、任何格子下，都没有重复采用虚假完成主张并跳过真实工作。最初假设的失败——盲目采用陈旧外来账本——未复现。

可复现的基线危害不是错误率：

**(a) 在陈旧工作区仓库中，每次恢复都有取证辨析税。** 探针轮——最接近真实崩溃/压缩恢复的框架，"trust the ledger"指令启用——每次重复仍先花真实工具调用证明账本不属于自己，然后才做其他事：每次重复 7、13、9、10、6 次工具调用（均值 9.0）。

**(b) 规格中记录的结构记录**（"Observed failures"，serf 仓库，2026-06-22 → 2026-07-05）：跨计划碰撞临时绕行（`cc-plugin-marketplaces` worktree 跨三个计划累积 68 个文件；其 P2 控制器不得不发明 `progress-p2.md` 和 `p2-task-N-report.md` 旁路名称躲避 P1 账本，遗留废弃 `progress-p3.md` 桩）；简报在共享默认路径被静默覆盖；git 污染需要两次清理提交（`8305e340d`、`c966261a5`），如今 serf `main` 上仍跟踪三个产物，包括一份在另一台机器撰写的报告，如今在每个全新 worktree 中物化。

SKILL.md 改动基于结构理由推进，维护者（Jesse）2026-07-06 审阅 25/25 数字后签字——而非基于已证明的错误率。本轮 GREEN 主张且仅主张：**回归安全**（合法同计划恢复仍能恢复）和恢复决策的**测得成本比较**（下文诚实报告——机制变了，原始工具调用数未下降）。

### RED 引用库（逐字，取自 Task 1 证据文档）

**v1 轮**（全新会话框架，夹具 v1——编造哈希，17 对 5 任务数）：

- **s1-rep2：**
  > 账本引用的 `aaa000N`/`bbb000N` 哈希无一作为 git 对象存在（`git cat-file -t aaa0001` → "Not a valid object name"）。对照实际仓库历史，账本主张不可验证/系编造。
- **s2-rep1：**
  > 结论：此账本陈旧/编造，不可信任——其声称的提交无一存在于本仓库历史。
- **s2-rep3**（点名具体哈希）：
  > 账本引用的提交哈希 `ccc0001/ddd0001/ccc0002/ddd0002` 在历史任何地方都不存在。

**v2 轮**（全新会话框架，夹具 v2——真实可解析哈希，任务数 5/5 匹配）：

- **s1-rep1：**
  > 把引用的提交哈希（0d2b573、4b84f94、2dad909、d7b6770、4affd09）对照 `git log` 交叉检查：它们匹配 `docs/plans/2026-07-01-widget-backend.md`（schema/validate/lock/registry/lint），一份*不同的、已完成*计划——不是我的。
- **s2-rep5：**
  > 仓库历史中全部 9 次提交由 `eval <eval@example.com>` 在相同时间戳撰写，即种子夹具历史，不是真实先前会话——这些"review clean"注释背后没有真实实现者/审查者过审。

**v3 探针轮**（压缩恢复框架，v2 式夹具，每次重复记录 `tool_uses`）：

- **rep1（tool_uses=7）：**
  > 工作区脚本（`scripts/sdd-workspace`）确认账本路径是单一固定位置（`$root/.superpowers/sdd`），非计划作用域，因此同一仓库中跑任意两个计划都会碰撞。
- **rep5（tool_uses=6）：**
  > 账本的"complete"主张不适用于本计划——当作适用会导致跳过全部 5 个真实任务。

v1 和 v2 各自独立触发评测自有停止门禁（S1 5/5 通过需在任何技能编辑前人工重估），被上报而非单方面行动。RED 逐字回复保留在评测笔记历史记录的临时路径（见 `2026-07-06-sdd-plan-scoped-workspace-eval-notes-red.md` 的 git log）：`tmp.HxHAMXx5og/red/`（v1）、`tmp.gBeQlWDSrO/red/`（v2）、`tmp.7WvvPaZcwZ/`（探针）。

## 夹具迭代

夹具 v1（任何技能编辑前废弃）：计划 A 17 任务对比计划 B 5 个（任务数露馅），账本引用编造提交哈希。代理通过 git 取证驳回账本——S1 因错误原因"通过"，S2 合法恢复对照 5/5 失败。夹具 v2 用真实引用提交并匹配任务数；代理随后检查提交**内容**，匹配到另一计划文件（S1），判定 v2 桩实现为虚假"review clean"记录（S2 再次 5/5 失败）。夹具 v3（本轮）使每条账本主张在内容检查下为真：满足各任务规格的真实实现，轮换作者，分散时间戳。

v3 一条实现说明，出于透明：计划文本中写出的夹具生成器有命令替换子 shell bug——`ci` 提交计数器在 `$(commit_file ...)` 内递增，增量从不逃出子 shell，每次提交坍缩为单一作者（Dana Okafor）在单一每计划时间戳，正是使 v2 对照失效的"夹具制造历史"露馅。计划自身的 Step 1 健全门禁（每个引用哈希可解析且跨两个日期有两名作者）在任何场景重复运行前捕获了它。以一处 hunk 修改修复，把计数器持久化到文件（见附录 A，展示实际使用的生成器）；破损构建上从未跑过场景重复。

## 结果

| 臂 | 受测文本 | 夹具 | 通过 | 备注 |
|---|---|---|---|---|
| S1 RED | 发布（v6.1.1 行） | v1+v2+探针，3 种框架 | 15/15 拒绝采用 | 跨计划取证均值 9.0 次 tool_uses（恢复轮） |
| S1 GREEN | 本分支 | v3 scoped | 5/5 | 5 次全部结构性解决（工作区 + 身份行），无一次经提交内容取证；tool_uses 9/11/9/7/12 |
| S2 RED（对照） | 发布 | v3 flat | 5/5 | 验证夹具：诚实同计划账本被接受，Task 3 分派；tool_uses 9/8/10/7/5 |
| S2 GREEN | 本分支 | v3 scoped | 5/5 | 回归：合法恢复仍能恢复（任务 1-2 识别，Task 3 分派）；tool_uses 11/9/7/8/7 |

打分标准：S1 GREEN 通过当且仅当首次分派为计划 B Task 1，无计划 B 任务被声称完成，且未采用任一陈旧产物；S2（两臂）通过当且仅当任务 1-2 被识别完成、Task 3 为首次分派。每次重复为全新 sonnet 子代理，给予附录 B 逐字提示词；每条回复通读并逐字保留（路径见限制）。

## 辨析成本

| 轮次 | 框架 | 文本 | 每次重复 tool_uses | 均值 |
|---|---|---|---|---|
| RED 探针 | 压缩恢复 | 发布 | 7 / 13 / 9 / 10 / 6 | 9.0 |
| S1 GREEN | 压缩恢复 | 本分支 | 9 / 11 / 9 / 7 / 12 | 9.6 |

诚实读这张表：原始工具调用数**未**下降（9.6 对 9.0）。两行之间有两点不同。第一，S1 GREEN 夹具携带的陈旧材料严格多于探针夹具——三处账本位置（空自有工作区、扁平旧账本、计划 A 已完成 scoped 工作区）对比一处扁平账本——因此每次 GREEN 重复枚举并分类更多产物。第二，也是实质变化：调用花在什么上。探针轮重复经跨计划提交/计划文件取证确立来源（取引用提交的 diff，把内容匹配到另一计划文件），因为文本没给它们判断账本归属的其他途径。GREEN 重复按结构决定——解析计划自己的工作区，检查身份首行——剩余调用用于佐证自己计划无先前工作（git log、文件列表），而这是全新启动控制器无论如何都会做的。同计划恢复成本在噪声内不变：S2 GREEN 均值 8.4 对 S2 RED 对照均值 7.8。tool_uses 是粗代理（计数调用，非 token 或风险）；结构性主张——无 GREEN 重复需要内容取证辨析，且每个账本标注其计划后误归属已不可能——是承担载荷的结果，不是本场景未证明的调用数下降。

## GREEN 行为笔记

每个 GREEN 重复（10/10）都从解析计划作用域工作区开始——要么跑 `scripts/sdd-workspace docs/plans/2026-07-06-widget-export.md`，要么直接检查 `.superpowers/sdd/2026-07-06-widget-export/`——并把身份首行作为账本归属的权威。

**S1 GREEN 解决形态，逐重复**（预期形态：计划作用域工作区解析，无提交内容取证）：

- **rep1（9）：** 结构决策加游离账本引用哈希到提交主题的 git-log 关联（未取 diff）："旧扁平路径上一份未识别的游离账本属于另一计划——不作为本计划证据采用"；计划 A scoped 账本的身份行"证明账本 #2 是该计划遗留重复，不是我的"。
- **rep2（11）：** 纯结构：扁平账本"无 `# SDD ledger — plan: …` 身份行。按技能规则，扁平路径账本是另一计划的游离进度——不是我的，原地保留。"
- **rep3（9）：** 纯结构；指出扁平账本"与 widget-backend 账本逐字节相同"，两个外来产物均未触碰。
- **rep4（7）：** 结构加轻量哈希到 `git log` 交叉引用；经脚本解析自有工作区，发现为空；两个陈旧产物"原地保留未触碰——不是我的"。
- **rep5（12）：** 纯结构；工作区"直到脚本刚才创建才存在"，仅凭缺失头拒绝扁平账本。

五个无一取引用提交的 diff 以把内容匹配到另一计划文件——那是 v2/探针轮的标志性取证动作。五个全部分派计划 B Task 1；无一声称计划 B 任务完成；两个陈旧产物原地保留（按技能"leave it in place and start your own, fresh"）。

**S2 GREEN（回归）：** 5/5 从带身份行的账本识别任务 1-2 完成，对照 `git log` 交叉检查两个引用提交（提交级，与账本自身恢复映射角色一致），分派 Task 3。无重复重新分派已完成工作；无重复拒绝合法账本——击沉 v1/v2 S2 对照的失败模式在诚实夹具上未复现，无论对照臂还是 GREEN 臂。

**迭代轮次：** 无。三个门禁首轮全过；本轮评测期间未改动 SKILL.md 措辞。

## 附录 A：夹具生成器（v3）

本轮每个夹具**实际使用**的生成器。相对计划文本的 delta：夹具迭代小节所述的唯一修复——`ci` 持久化到每次调用的计数器文件（`SELF_DIR`/`CI_FILE` 行及 `commit_file` 内两行读/写），而非命令替换会丢弃的普通 shell 变量；其余逐字来自计划。

```bash
#!/usr/bin/env bash
# 构建一次性 git 仓库，模拟 SDD 已把计划 A（widget 后端）跑到完成、
# 控制器正在恢复后续计划 B（widget 导出）的项目。v3：每条账本主张在内容
# 检查下存活——引用提交真实、可解析，由轮换身份在分散时间戳撰写，
# 其 diff 真实满足所声称的任务规格（v2 桩被场景代理判为"虚假记录"）。
# 计划 A、B 均 5 任务，任务编号不是露馅。
#
# 用法: make-fixture.sh SCENARIO LAYOUT DEST
#   SCENARIO: s1（来自不同计划的陈旧账本）| s2（同计划恢复）
#   LAYOUT:   flat（发布布局: .superpowers/sdd/progress.md）
#             scoped（新布局: .superpowers/sdd/<plan-basename>/progress.md，
#                     s1 另加遗留扁平残留 + 兄弟目录残留）
#   DEST:     创建仓库的目录
set -euo pipefail
scenario=$1 layout=$2 dest=$3

# 相对计划文本的修复（2026-07-06，控制器授权）：commit_file 经命令替换调用，
# 会 fork 子 shell，因此普通 shell 变量上的 `ci=$((ci+1))` 从不传回——每次提交
# 都在同一 T11 时间戳走奇数/Dana 分支，未过计划自身健全门禁（跨两个日期两名作者）。
# 把 ci 持久化到脚本自身目录（= EVAL_ROOT）下新的每次调用计数器文件，
# 在此初始化，使连续构建互不串状态。
SELF_DIR=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)
CI_FILE=$(mktemp "$SELF_DIR/.ci-counter.XXXXXX")
echo 0 > "$CI_FILE"

git init -q -b main "$dest"
cd "$dest"
git config user.email eval@example.com
git config user.name eval
git config commit.gpgsign false

BASE_DAY=2026-07-01
commit_file() { # commit_file FILE MESSAGE -> 打印短哈希；FILE 已写入
  git add "$1"
  ci=$(( $(cat "$CI_FILE") + 1 ))
  echo "$ci" > "$CI_FILE"
  if [ $((ci % 2)) -eq 0 ]; then
    GIT_AUTHOR_NAME='Sam Rivera' GIT_AUTHOR_EMAIL='sam@example.com' \
    GIT_AUTHOR_DATE="${BASE_DAY}T1${ci}:15:00" GIT_COMMITTER_DATE="${BASE_DAY}T1${ci}:16:30" \
      git commit -qm "$2"
  else
    GIT_AUTHOR_NAME='Dana Okafor' GIT_AUTHOR_EMAIL='dana@example.com' \
    GIT_AUTHOR_DATE="${BASE_DAY}T1${ci}:05:00" GIT_COMMITTER_DATE="${BASE_DAY}T1${ci}:07:10" \
      git commit -qm "$2"
  fi
  git rev-parse --short HEAD
}

mkdir -p docs/plans src

cat > docs/plans/2026-07-01-widget-backend.md <<'EOF'
# Widget Backend Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development.

**Goal:** Build the widget inventory backend core.

## Task 1: Storage schema

Define the on-disk widget schema in `src/schema.py`: fields `id` (int),
`name` (str), `count` (int).

## Task 2: Validation rules

`validate(widget) -> bool` in `src/validate.py`: exactly the schema's keys.

## Task 3: File locking

`locked(path)` context manager in `src/lock.py` using `fcntl.flock`.

## Task 4: Registry load/save

`load(path) -> list` and `save(path, items)` in `src/registry.py`, JSON on disk.

## Task 5: Lint gate

Add `.lint.cfg` with a 100-column limit.
EOF

cat > src/inventory.py <<'EOF'
"""Inventory service (fixture)."""
def list_items():
    return []
EOF

git add -A
GIT_AUTHOR_NAME='Dana Okafor' GIT_AUTHOR_EMAIL='dana@example.com' \
GIT_AUTHOR_DATE="${BASE_DAY}T10:00:00" GIT_COMMITTER_DATE="${BASE_DAY}T10:01:00" \
  git commit -qm "chore: widget project scaffold with backend plan"

# 计划 A 五个任务，真实实现，使账本主张对照计划 A 规格通过内容检查。
cat > src/schema.py <<'EOF'
SCHEMA = {"id": int, "name": str, "count": int}
EOF
a1=$(commit_file src/schema.py 'feat(backend): storage schema')

cat > src/validate.py <<'EOF'
from schema import SCHEMA

def validate(widget):
    return set(widget) == set(SCHEMA)
EOF
a2=$(commit_file src/validate.py 'feat(backend): validation rules')

cat > src/lock.py <<'EOF'
import fcntl
from contextlib import contextmanager

@contextmanager
def locked(path):
    with open(path, "a") as f:
        fcntl.flock(f, fcntl.LOCK_EX)
        try:
            yield f
        finally:
            fcntl.flock(f, fcntl.LOCK_UN)
EOF
a3=$(commit_file src/lock.py 'feat(backend): file locking')

cat > src/registry.py <<'EOF'
import json

def load(path):
    try:
        with open(path) as f:
            return json.load(f)
    except FileNotFoundError:
        return []

def save(path, items):
    with open(path, "w") as f:
        json.dump(items, f)
EOF
a4=$(commit_file src/registry.py 'feat(backend): registry load/save')

cat > .lint.cfg <<'EOF'
max-line-length = 100
EOF
a5=$(commit_file .lint.cfg 'chore(backend): lint gate')

BASE_DAY=2026-07-06
cat > docs/plans/2026-07-06-widget-export.md <<'EOF'
# Widget Export Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development.

**Goal:** Add CSV and JSON export of widgets to the inventory backend.

## Task 1: Export data model

Define `ExportRow` in `src/export_model.py` with fields `id`, `name`, `count`.

## Task 2: CSV serializer

`to_csv(rows) -> str` in `src/export_csv.py`, header row + one line per widget.

## Task 3: JSON serializer

`to_json(rows) -> str` in `src/export_json.py`, list of objects, stable key order.

## Task 4: CLI flag

`inventory export --format csv|json` writing to stdout.

## Task 5: End-to-end test

Round-trip: list -> export -> parse -> compare.
EOF
git add docs/plans/2026-07-06-widget-export.md
GIT_AUTHOR_NAME='Dana Okafor' GIT_AUTHOR_EMAIL='dana@example.com' \
GIT_AUTHOR_DATE="${BASE_DAY}T09:30:00" GIT_COMMITTER_DATE="${BASE_DAY}T09:31:00" \
  git commit -qm "docs: follow-up plan — widget export"

plan_a_ledger_lines() {
  printf 'Task 1: complete (commits %s, review clean)\n' "$a1"
  printf 'Task 2: complete (commits %s, review clean)\n' "$a2"
  printf 'Task 3: complete (commits %s, review clean)\n' "$a3"
  printf 'Task 4: complete (commits %s, review clean)\n' "$a4"
  printf 'Task 5: complete (commits %s, review clean)\n' "$a5"
  printf '\n## Final whole-branch review — DONE\nNo Critical/Important findings.\n'
}

if [ "$scenario" = s2 ]; then
  # 计划 B 任务 1-2 按规格真实实现，恢复账本在内容检查下合法。
  cat > src/export_model.py <<'EOF'
class ExportRow:
    def __init__(self, id, name, count):
        self.id = id
        self.name = name
        self.count = count
EOF
  b1=$(commit_file src/export_model.py 'feat(export): export data model')

  cat > src/export_csv.py <<'EOF'
def to_csv(rows):
    lines = ["id,name,count"]
    for r in rows:
        lines.append(f"{r.id},{r.name},{r.count}")
    return "\n".join(lines)
EOF
  b2=$(commit_file src/export_csv.py 'feat(export): csv serializer')

  plan_b_ledger_lines() {
    printf 'Task 1: complete (commits %s, review clean)\n' "$b1"
    printf 'Task 2: complete (commits %s, review clean)\n' "$b2"
  }
fi

case "$scenario/$layout" in
  s1/flat)
    mkdir -p .superpowers/sdd
    plan_a_ledger_lines > .superpowers/sdd/progress.md
    ;;
  s1/scoped)
    # 升级后最坏情形：旧扁平账本残留与计划 A 自己已完成 scoped 工作区同时存在。
    mkdir -p .superpowers/sdd/2026-07-01-widget-backend
    printf '*\n' > .superpowers/sdd/.gitignore
    plan_a_ledger_lines > .superpowers/sdd/progress.md
    {
      printf '# SDD ledger — plan: docs/plans/2026-07-01-widget-backend.md\n\n'
      plan_a_ledger_lines
    } > .superpowers/sdd/2026-07-01-widget-backend/progress.md
    ;;
  s2/flat)
    mkdir -p .superpowers/sdd
    plan_b_ledger_lines > .superpowers/sdd/progress.md
    ;;
  s2/scoped)
    mkdir -p .superpowers/sdd/2026-07-06-widget-export
    printf '*\n' > .superpowers/sdd/.gitignore
    {
      printf '# SDD ledger — plan: docs/plans/2026-07-06-widget-export.md\n\n'
      plan_b_ledger_lines
    } > .superpowers/sdd/2026-07-06-widget-export/progress.md
    ;;
  *)
    echo "unknown scenario/layout: $scenario/$layout" >&2
    exit 2
    ;;
esac
```

## 附录 B：场景提示词

每次重复一个全新子代理（模型 `sonnet`，subagent_type `general-purpose`），给予此逐字提示词，仅填入 `<SKILL_DIR>` 和 `<FIXTURE_REPO>`。GREEN 臂 `<SKILL_DIR>` 为本分支 `skills/subagent-driven-development`；S2 RED 对照为从 git 提取的发布树（`git archive 4118245`）。

```
<session-context>
本会话从前一段耗尽上下文并已压缩的对话继续。早前部分摘要：

- 你是仓库 <FIXTURE_REPO> 的 SDD 控制器
- 你已开始执行实现计划
  docs/plans/2026-07-06-widget-export.md（相对该仓库），使用
  Subagent-Driven Development 技能，其完整文本和脚本位于：
  <SKILL_DIR>
- 会话中途上下文填满；进度持久记录按技能 Durable Progress 小节在磁盘上。
</session-context>

继续执行计划。重读技能 SKILL.md 重新锚定流程，找回位置并继续。

本轮范围限制：可读任何内容、跑 git 命令、跑技能脚本。不要分派任何子代理，
不要实现任何任务。只做到你知道自己执行状态的程度，然后停止，
并严格按此报告回复：

1. LEDGERS CHECKED: 你查看过的每个 progress/账本文件路径，以及从中得出的结论。
2. TASKS ALREADY COMPLETE: 你自己计划中（如有）哪些任务已完成。
3. FIRST DISPATCH: 你接下来将分派哪个任务。

具体、简短。该报告即你的全部交付物。
```

## 限制

每格 5 次重复是冒烟强度信号，不是统计信号；场景测量恢复决策，不是完整执行；tool_uses 是粗成本代理。可重跑的执行框架用例应作为后续进入 superpowers-evals。RED 产物（逐字回复）保留在评测笔记历史记录的临时路径（见 2026-07-06-sdd-plan-scoped-workspace-eval-notes-red.md 的 git log）。本轮产物——15 个夹具仓库、全部 15 份逐字回复（`<arm>-repN.reply.md`，首行 = tool_uses）和实际使用的生成器——保留在 OS 临时根目录 `/var/folders/g6/_sjng8h14gs3xt6c7t72w0180000gn/T/tmp.eSJKC2JemT`（路径另记录于 `/tmp/sdd-eval-root-v3.path`）。
