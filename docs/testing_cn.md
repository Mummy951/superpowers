# 测试 Superpowers

Superpowers 有两类不同的测试，各自位于独立目录：

- **`tests/`**——插件的非 LLM 代码是否正常工作？针对 brainstorm-server JS、OpenCode 插件加载、codex-plugin 同步和分析工具的 Bash + node + python 集成测试。
- **`evals/`**——代理在真实 LLM 会话中行为是否正确？Python 框架驱动真实的 tmux 会话（Claude Code / Codex / Gemini CLI），由 LLM 扮演者和验证器评判技能遵循情况。

## 插件测试

位于 `tests/`。目前包括：

- `tests/brainstorm-server/`——brainstorm server JS 代码的 node 测试套件。
- `tests/opencode/`——OpenCode 插件加载、引导缓存和工具注册的 bash 测试。
- `tests/codex-plugin-sync/`——bash 同步校验。
- `tests/kimi/`——Kimi 插件清单接线的 bash/Python 检查。
- `tests/claude-code/test-helpers.sh`、`analyze-token-usage.py`——其余 bash 测试使用的工具。
- `tests/claude-code/test-subagent-driven-development.sh`——代理可描述 SDD 的测试（无 quorum 对应项；测试的是描述回忆能力，而非行为）。
- `tests/claude-code/test-subagent-driven-development-integration.sh`——带 token 分析的扩展 SDD 集成测试（quorum 覆盖 YAGNI 子集；bash 额外断言提交次数、Claude Code 任务跟踪和 token 遥测）。
- `tests/claude-code/test-worktree-native-preference.sh`——worktree 技能的 RED-GREEN-REFACTOR 校验（quorum 覆盖 PRESSURE 阶段；bash 还覆盖 RED/GREEN 基线）。
- `tests/explicit-skill-requests/`——Haiku 专属、多回合及按技能名提示的测试，未被 quorum 覆盖。
- `tests/diagnosing-superpowers/test-skill-structure.sh`——diagnosing-superpowers 技能的结构检查（frontmatter、引用文件、泄漏扫描、字数预算）；行为场景评测记录由维护者保存在仓库之外。

插件测试通过对应目录的 `run-*.sh` 或 `npm test` 运行。

## 技能行为评测

位于 `evals/`（即 [superpowers-evals](https://github.com/prime-radiant-inc/superpowers-evals/) 评测实验室，原名 Drill）。Quorum 是评测框架 CLI——系统的一个组成部分：它通过 Gauntlet QA 代理驱动真实的编码代理 CLI，依据每个场景的验收标准及确定性后置检查进行评分。场景位于 `evals/scenarios/<name>/`。搭建方式、容器运行时和安全模型见 `evals/README.md`。快速上手（本地应急运行）：

```bash
cd evals
bun install
export SUPERPOWERS_ROOT=/path/to/superpowers
bun run quorum run scenarios/triggering-test-driven-development --coding-agent claude
bun run quorum show <run-dir>
```

Quorum 场景运行较慢（每个 3–30 分钟以上），且在宽松模式下运行真实 LLM 会话——请先阅读 `evals/README.md` 的 Live Eval Risk 部分。公开 CI 仅可安全运行静态门禁（`bun run check`、`bun run quorum check`）；自然的后续方案仍是分层模型：PR 上跑静态门禁，实时扫描每晚按需运行。
