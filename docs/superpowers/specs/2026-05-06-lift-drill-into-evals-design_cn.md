# 将 drill 上移到 superpowers 作为 `evals/`——设计

## 背景

Drill 是一个 Python 技能合规基准，位于独立仓库 `obra/drill`。它驱动真实 tmux 会话，运行 LLM 扮演者模拟用户，对结果会话记录运行 LLM 验证器，并按场景报告通过/失败。支持 Claude Code、Codex、Gemini CLI，以及（据近期提交）OpenCode 和 Copilot CLI。

Drill 已是 superpowers 事实上的评测框架。drill 仓库中的 PRI-1397 提交系列把约 22 个 superpowers bash 测试上移为 drill 场景；superpowers 最近一次提交（`a2292c5`）明确删除了一个冗余 bash 测试，提交信息为 *"replaced by drill behavioral coverage"*。迁移势头已存在；本规格完成迁移。

本工作把 drill 移入 superpowers 的 `evals/`，在逐文件核实 drill 场景覆盖后删除冗余 bash 测试，并更新文档，使贡献者找到新结构。

## 目标

1. `evals/` 是 superpowers 中的标准评测框架——完整 drill 源码、场景、夹具、提示词、后端配置和测试。
2. `superpowers/tests/` 中已逐一验证被 drill 场景 100% 覆盖的 bash 测试删除；其余保留。
3. `tests/`（插件基础设施：bash + node + python 集成测试）与 `evals/`（带扮演者 + 验证器的 LLM 行为）之间的划分有意义且有文档说明。
4. 顶层文档（`README.md`、`CLAUDE.md`、`docs/testing.md`）把贡献者指向正确位置。
5. 独立的 `obra/drill` 仓库继续存在（本 PR 不触碰它），并在本 PR 合并后作为单独手动步骤归档。

## 非目标

- **CI 集成。** 此处仅手动。自然后续是“分层”：每个 PR 跑快速子集，全量扫描每晚 + 按需运行。这需要 API 预算决策、GitHub Actions 密钥，以及装有 `tmux` + `node` + `python` + `claude` / `codex` / `gemini` CLI 的运行器镜像。不在范围内。
- **场景与技能共置。** 场景集中保留在 `evals/scenarios/`。若日后决定每个技能拥有自己的场景，那是路径查找并重命名的操作；YAML 格式不变。
- **重命名内部 Python 包**（`drill` → `evals`）。目录是 `evals/`（用户侧）；Python 包保留 `drill` 名以缩小 diff。`evals/README.md` 中用简短说明解释。
- **Drill 仓库归档。** 本 PR 不触碰 `obra/drill`。合并后，drill 仓库手动归档（GitHub 只读，README 指向 `obra/superpowers/evals/`）。
- **把 `tests/claude-code/analyze-token-usage.py` 上移到 `evals/bin/`。** 有用工具，不是测试代码。可稍后移动；本 PR 不要求。

## 分支

从 `dev` 切出 `f/evals-lift`。本工作与开放的 `f/cross-platform` PR 独立——除可能的 `README.md` 外无共享文件改动，冲突时合并时解决即可。

## 迁移后的架构

```
superpowers/
  evals/                              ← 新增（完整 drill 副本）
    pyproject.toml                    (Python 3.11，uv 管理)
    uv.lock
    .gitignore                        (drill 自有；results/、.venv/、.env)
    README.md                         (原 drill README；安装说明已更新)
    CLAUDE.md                         (原 drill CLAUDE.md；路径已更新)
    docs/
      design.md                       (drill 设计——逐字保留，与本规格交叉链接)
      manual-testing.md
      pressure-and-red-testing.md
    drill/                            (Python 包；保留名称；cli、engine、actor、verifier 等)
    backends/                         (claude-*.yaml、codex.yaml、gemini.yaml)
    scenarios/                        (32+ 个 YAML 场景)
    setup_helpers/                    (15 个 Python 辅助；create_base_repo、sdd_*、spec_*、worktree 等)
    fixtures/                         (template-repo、sdd-go-fractals、sdd-svelte-todo)
    prompts/                          (actor.md、verifier.md)
    bin/                              (断言辅助脚本：tool-called、tool-count 等)
    tests/                            (drill 自有 pytest 套件)

  tests/                              ← 默认保留 bash 测试
    brainstorm-server/                ← 保留（brainstorm-server JS 代码的 node 测试）
    opencode/                         ← 保留（插件加载测试）
    codex-plugin-sync/                ← 保留（同步校验）
    claude-code/                      ← 大部分保留——见删除门禁
    explicit-skill-requests/          ← 保留，除非验证被替代
    skill-triggering/                 ← 保留，除非验证被替代
    subagent-driven-dev/              ← 保留，除非验证被替代

  docs/
    testing.md                        ← 更新（拆为“Plugin tests” + “Skill behavior evals”）
    superpowers/
      specs/
        2026-05-06-lift-drill-into-evals-design.md   ← 本规格

  README.md                           ← Contributing 小节指向 evals/ 的简短指针
  CLAUDE.md                           ← 一行“Eval harness lives at evals/”指针
```

本 PR 后，`tests/` 和 `evals/` 目录职责清晰不同：

- **`tests/`**——插件的非 LLM 代码是否正常工作？brainstorm-server JS 代码、OpenCode 插件加载、codex-plugin-sync 同步校验的单元和集成测试。Bash + node + python。
- **`evals/`**——代理在真实 LLM 会话中行为是否正确？带扮演者 + 验证器的 drill 场景。纯 Python，运行真实 tmux 会话。

## 删除门禁（按 bash 测试）

仅当 drill 场景可验证地覆盖某 bash 测试的每条断言时，才删除该测试。实现计划逐文件记录此验证：阅读 bash 测试，列出检查项，找到 drill 场景，确认每条检查有对应的 `verify.assertions` 或 `verify.criteria` 条目。即使缺一条检查，选项也是扩展 drill 场景或保留 bash 测试。默认保留。

**暂定覆盖映射**（基于提交信息；删除前需逐文件验证）：

| Bash 测试 | 声称的 drill 替代 | 覆盖状态 |
|-----------|---------------------------|-----------------|
| `tests/skill-triggering/prompts/*`（6 个提示文件） | `triggering-*.yaml`（6 个场景） | 候选——删除前按提示逐一验证 |
| `tests/skill-triggering/run-test.sh`、`run-all.sh` | n/a（运行器，非测试） | **保留**——运行脚本 |
| `tests/explicit-skill-requests/prompts/please-use-brainstorming.txt` | 需验证——drill 暂无明显对应 | 大概率**保留**，除非新增 drill 场景 |
| `tests/explicit-skill-requests/prompts/use-systematic-debugging.txt` | 需验证——drill 暂无明显对应 | 大概率**保留**，除非新增 drill 场景 |
| `tests/explicit-skill-requests/run-claude-describes-sdd.sh` | 部分 → `mid-conversation-skill-invocation.yaml` | 候选——按脚本验证 |
| `tests/explicit-skill-requests/run-haiku-test.sh` | 无 drill 场景覆盖 Haiku 专属行为 | **保留** |
| `tests/explicit-skill-requests/run-multiturn-test.sh`、`run-extended-multiturn-test.sh` | 无 drill 场景覆盖多回合累积 | **保留**，除非新增 drill 场景 |
| `tests/explicit-skill-requests/run-test.sh`、`run-all.sh` | n/a（运行器） | **保留** |
| `tests/subagent-driven-dev/go-fractals/`、`tests/subagent-driven-dev/svelte-todo/` | `sdd-go-fractals.yaml`、`sdd-svelte-todo.yaml` | 候选——删除前验证（含对测试套件通过的真实断言） |
| `tests/claude-code/test-document-review-system.sh` | `spec-reviewer-catches-planted-flaws.yaml` | 候选——删除前验证 |
| `tests/claude-code/test-requesting-code-review.sh` | `code-review-catches-planted-bugs.yaml` | 候选——删除前验证 |
| `tests/claude-code/test-subagent-driven-development-integration.sh` | `sdd-rejects-extra-features.yaml`（YAGNI 子集） | **部分**——bash 测试还断言 ≥3 次提交 / `npm test` 通过 / 运行 `analyze-token-usage.py`。drill 场景断言禁止导出 + 审查者门禁。基本不相交——几乎肯定**保留 + 扩展 drill 场景**。 |
| `tests/claude-code/test-subagent-driven-development.sh` | 元/文档测试（要求代理*描述* SDD）；无 drill 场景覆盖描述测试 | **保留**，除非新增 drill 场景 |
| `tests/claude-code/test-worktree-native-preference.sh` | `worktree-creation-under-pressure.yaml` | 候选——删除前验证 |
| `tests/claude-code/test-helpers.sh`、`run-skill-tests.sh`、`analyze-token-usage.py` | n/a（工具，非测试） | **保留**——库/工具 |

## 验证协议（子代理门禁）

实现计划中的每项改动，提交前都由独立子代理交叉检查。

| 改动类别 | 子代理验证 |
|----------------|----------------------|
| 每个 bash 测试删除 | 分派子代理，提供：(a) bash 测试文件内容，(b) 候选 drill 场景 YAML，(c) 提示词：*"List every assertion the bash test makes. List every verify entry in the drill scenario. For each bash assertion, find a matching drill check or report it as unmatched. Output a per-assertion table."* 子代理输出即门禁——仅当每条 bash 断言都有匹配时才删除。 |
| 初始 `evals/` 副本 | 子代理验证：(a) 被复制的 drill SHA 记录在提升提交信息中，来源可审计；(b) 每个文件的**逐文件 SHA-256 校验和**与 drill 仓库匹配（不只文件数）；(c) 排除路径（`.git/`、`.venv/`、`results/`、`.env`、`__pycache__/`、`*.egg-info/`、任何 `.private-journal/`）在 `evals/` 中不存在；(d) 所有后端 YAML 引用的路径在迁移后存在；(e) `pyproject.toml`、`uv.lock`、`.gitignore` 完整。 |
| Drill 自有 pytest 套件 | 子代理在路径默认值变更后运行 `cd evals && uv run pytest`。drill 在 `evals/tests/` 自带 pytest 套件，含 `test_backend.py`，演练 `SUPERPOWERS_ROOT` 环境变量行为——这些测试必须更新以匹配辅助函数并继续通过。 |
| 删除后的引用清扫 | 子代理 grep 整个 superpowers 树（排除 `node_modules/`、`.venv/`、`evals/`）中对已删 bash 测试路径的引用。搜索目标：`docs/`、`docs/superpowers/plans/`、`RELEASE-NOTES.md`、`CLAUDE.md`、`GEMINI.md`、`AGENTS.md`、`README.md`、`.github/`、`scripts/`、`.opencode/INSTALL.md`、`.codex-plugin/INSTALL.md`、`lefthook.yml`。任何命中要么更新，要么暴露出遗漏的依赖。 |
| 路径默认值变更（`SUPERPOWERS_ROOT` 默认值） | 子代理在路径变更后至少运行一个低成本 drill 场景（如 `triggering-test-driven-development`），确认仍通过。真实验证，不只是代码审查。 |
| 最终 PR 前对抗性审查 | 两个子代理并行，“谁找到最多正当问题得 5 分”的框架——与跨平台 PR 同一协议。同时验证源码和行为。 |

每个子代理任务在实现计划中独立列项，附明确输入和通过标准。子代理输出汇总进相关提交信息（“Subagent verification: …”），保证链路可审计。

## 具体路径/配置改动

**撰写本规格前已核实。** `drill/cli.py` 定义 `PROJECT_ROOT = Path(__file__).parent.parent`。迁移后 `cli.py` 位于 `evals/drill/cli.py`，因此 `PROJECT_ROOT` 解析到 `evals/`，`PROJECT_ROOT.parent` 解析到 superpowers 仓库根。这就是 `SUPERPOWERS_ROOT` 默认应取的值。

**YAML 替换审计。** 仅四个 `claude*.yaml` 后端配置在 `args` 中插值 `${SUPERPOWERS_ROOT}`（用于 `--plugin-dir` 标志）；`codex.yaml` 和 `gemini.yaml` 只在 `required_env` 中列出 `SUPERPOWERS_ROOT`（由 `engine.py:233` / `setup.py:25` 的 pre/post-run 钩子中 `os.environ["SUPERPOWERS_ROOT"]` 查找消费）。辅助函数的 `os.environ` 变更覆盖两条代码路径。

| 文件 | 现状 | 此后 |
|------|---------|-------|
| `drill/cli.py` | 模块导入时 `load_dotenv(PROJECT_ROOT / ".env")`；无 `SUPERPOWERS_ROOT` 相关内容 | `load_dotenv` 之后调用新辅助函数 `_set_superpowers_root_default()`，当且仅当 `os.environ["SUPERPOWERS_ROOT"]` 未设置时设为 `str(PROJECT_ROOT.parent)`。顺序：`load_dotenv` → 设默认 → click 组定义。 |
| `drill/engine.py:233`、`drill/setup.py:25` | 直接 `os.environ["SUPERPOWERS_ROOT"]` 访问（未设置时 KeyError） | 不变。CLI 启动钩子保证引擎/setup 执行时环境变量已设置。 |
| `backends/claude*.yaml`（5 个文件） | `--plugin-dir` 的 `args` 中替换 `${SUPERPOWERS_ROOT}` | 不变。YAML 替换在后端加载时读取 `os.environ`，晚于 CLI 启动。 |
| `backends/codex.yaml`、`backends/gemini.yaml` | `SUPERPOWERS_ROOT` 仅在 `required_env` 中 | 从 `required_env` 移除（辅助函数提供）。`claude*.yaml` 保留 `required_env` 以向后兼容（环境变量可作为覆盖）。 |
| `evals/tests/test_backend.py` | 测试断言 `SUPERPOWERS_ROOT` 在 `required_env` 列表中，另有路径解析测试 | 更新测试以匹配新契约：辅助函数提供默认值，环境覆盖仍可用，codex/gemini 不再需要 `required_env`。 |
| `evals/README.md` | "export SUPERPOWERS_ROOT=/path/to/superpowers" | 移除 export 行；说明环境变量自动默认为 `evals/` 父目录；提及唯一必需配置是 `ANTHROPIC_API_KEY`（或 `OPENAI_API_KEY` / Gemini 鉴权）。 |
| `evals/CLAUDE.md` | 同上 | 同上 |
| `evals/.gitignore` | drill 既有模式（`results/`、`.venv/`、`__pycache__/`、`.env`、`*.pyc`、`*.egg-info/`、`dist/`、`build/`、`.claude/`） | 逐字复制。模式相对文件位置，在 `evals/` 下正确生效。 |
| `evals/lefthook.yml` | drill 附带 `lefthook.yml`，定义 `pre-commit: uv run ruff check && uv run ty check` | 移到 `evals/lefthook.yml`。要么 (a) 在 superpowers 根安装 lefthook 并联邦到 `evals/lefthook.yml`，要么 (b) 文档说明贡献者手动运行 `cd evals && lefthook run pre-commit`。**实现决策：选 (b)，求简**——superpowers 顶层工作流不变。 |

`.env` 放置：保留 `evals/.env`（gitignore）。贡献者从该处 source，或在 shell 环境设置 `ANTHROPIC_API_KEY`。

**需要小幅补充的 superpowers 顶层文件：**

- `superpowers/.gitignore`：添加 `evals/results/`、`evals/.venv/`、`evals/.env`（双保险；evals/.gitignore 已在本地覆盖）。
- `superpowers/CLAUDE.md`：加一行指针“Eval harness lives at `evals/` — see `evals/README.md`”，便于代理发现。
- `superpowers/docs/testing.md`：拆为“## Plugin tests”（既有 tests/ 内容，删去已删测试引用）和“## Skill behavior evals”（一段摘要 + 指向 `evals/`）。
- `superpowers/README.md`：Contributing 小节加一行，技能行为测试指向 `evals/`。

## 迁移顺序

每步为单独提交（或小提交组）。步骤 2 是最大的单次提交（drill 逐字副本）；后续步骤小而原子。

```
1. 从 `dev` 切分支（f/evals-lift）

2. 把 drill 仓库复制进 evals/（单次提交，易于回退）
   ├─ 记录复制时 drill SHA → 提交信息
   ├─ 用 `rsync -a --exclude=.git --exclude=.venv --exclude=results
   │  --exclude=.env --exclude=__pycache__ --exclude='*.egg-info'
   │  --exclude=.private-journal /path/to/drill/ evals/`
   │  （rsync 选于 `cp -r`，因为可显式排除；用
   │  `find evals -name '.git' -type d` 验证无返回）
   ├─ 子代理门禁：每个非排除文件逐文件 SHA-256 校验和匹配 drill 仓库；
   │  排除路径在 evals/ 中不存在
   └─ 冒烟检查：`cd evals && uv sync` 成功（仅证明安装可用，
      非行为测试）

3. 更新路径默认值
   ├─ 向 drill/cli.py 添加 _set_superpowers_root_default() 辅助函数
   ├─ 接线到 load_dotenv 之后、click 组定义之前
   ├─ 更新 evals/README.md 和 evals/CLAUDE.md（移除 SUPERPOWERS_ROOT 安装步骤）
   ├─ 从 codex.yaml/gemini.yaml 的 required_env 移除 SUPERPOWERS_ROOT
   │  （claude*.yaml 保留作为覆盖）
   └─ 更新 evals/tests/test_backend.py 以匹配新契约

4. 从新位置验证（两项检查）
   ├─ 运行 drill 自有 pytest：`cd evals && uv run pytest`——必须通过
   └─ 运行低成本 drill 场景：`cd evals && uv run drill run
      triggering-test-driven-development -b claude`——必须通过。
      真实行为验证，不只是代码审查。

5. Bash 测试删除阶段——逐文件，带子代理门禁
   对候选删除清单中每个文件：
   a. 子代理对比 bash 测试断言与 drill 场景 verify 块
   b. 通过标准：每条 bash 断言有匹配的 drill 检查
   c. 通过 → 删除 bash 测试文件（每文件或每连贯组一个提交）
   d. 失败 → 扩展 drill 场景（单独提交 + 验证）或保留 bash 测试（无提交）

6. 陈旧引用清扫
   ├─ 子代理 grep superpowers 树（排除 node_modules/、.venv/、evals/）
   │  查找已删文件路径
   ├─ 搜索目标：docs/、docs/superpowers/plans/、RELEASE-NOTES.md、
   │  CLAUDE.md、GEMINI.md、AGENTS.md、README.md、.github/、scripts/、
   │  .opencode/INSTALL.md、.codex-plugin/INSTALL.md、lefthook.yml
   ├─ 更新现行引用（如 docs/testing.md、README.md 安装说明）
   └─ docs/superpowers/plans/*.md 和 RELEASE-NOTES.md 中的历史引用
      保留，并加简短注记（"(test removed; behavior covered by drill scenario X)"），
      而非重写——这些是带日期的产物，不是活文档。

7. 顶层文档
   ├─ docs/testing.md 拆分
   ├─ CLAUDE.md 指针
   └─ README.md Contributing 小节

8. 重跑冒烟检查（回归门禁）
   ├─ `cd evals && uv run pytest`
   └─ `cd evals && uv run drill run triggering-test-driven-development -b claude`

9. 最终对抗性审查
   └─ 两个并行子代理，完整 diff，“谁找到最多正当问题得 5 分”框架。
      推送前处理发现。

10. 推送分支 + 向 dev 提 PR
    └─ PR 描述含：复制时固定的 drill SHA、归档行动项
       ("after merge: archive obra/drill, add README pointer to
       obra/superpowers/evals/")、每删除文件的覆盖凭证。
```

## 验证（实现后）

实现计划必须展示：

- 步骤 2 后，所有非排除 drill 源码文件位于 `evals/`（子代理**逐文件 SHA-256 校验和 diff**，对照 `obra/drill@<记录的 SHA>`）。
- 排除路径（`.git/`、`.venv/`、`results/`、`.env`、`__pycache__/`、`*.egg-info/`、`.private-journal/`）在 `evals/` 中不存在。
- 步骤 2 提交信息记录 drill 来源 SHA。
- `cd evals && uv sync` 在未设置 `SUPERPOWERS_ROOT` 时成功。
- `cd evals && uv run pytest` 通过（drill 自有 pytest 套件）。
- `cd evals && uv run drill list` 返回与记录 SHA 下独立 drill 仓库相同的场景数。
- `cd evals && uv run drill run triggering-test-driven-development -b claude` 通过（端到端证明路径默认值有效）。
- 每个删除的 bash 测试：提交信息中子代理验证表，把每条断言映射到 drill 检查。
- 在现行 superpowers 文档中 grep 已删文件路径零命中（步骤 6 后）；`docs/superpowers/plans/*.md` 和 `RELEASE-NOTES.md` 中的历史引用加注记，未重写。
- `docs/testing.md` 同时有“Plugin tests”和“Skill behavior evals”小节。
- drill 仓库历史未动；本 PR 不影响 `obra/drill`。
- PR 描述注明合并后归档 `obra/drill` 的行动项。

## 待解决问题

无。所有澄清决策已作出：

| 问题 | 决策 |
|----------|----------|
| drill 在 superpowers 中位于何处？ | `evals/`（从 drill 改名）；独立仓库作为单独步骤归档 |
| 冗余 bash 测试的去向？ | 逐文件删除，子代理验证覆盖；默认保留 |
| 场景布局？ | 集中于 `evals/scenarios/` |
| Python 工具链放置？ | `evals/` 自包含 |
| CI 集成？ | 本 PR 仅手动；记录未来路径 |
| 迁移机制？ | 普通复制；drill 仓库历史保留在归档仓库中，不入树 |
| 内部 Python 包名？ | 保留 `drill`（目录为 `evals/`） |
| 分支策略？ | 从 `dev` 独立切出（不堆叠在 `f/cross-platform` 上） |
