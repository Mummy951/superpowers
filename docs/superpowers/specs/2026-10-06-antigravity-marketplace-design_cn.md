# Antigravity 市场插件

## 目标

作为与 Google 合作的一部分，在 Google Antigravity 插件市场列出 Superpowers。这需要一份带市场展示字段的原生 Antigravity 插件清单、一个 logo，以及在原生插件路径上工作的会话引导程序。

来源：Google 的《Antigravity Plugin Marketplace Publishing Guide》（PDF），加上下方记录的对 `agy` 1.3.1 的探针。

## 现状（agy 1.3.1）

- `agy plugin install https://github.com/obra/superpowers` 成功，但仅经 agy 的 Gemini 扩展回退：`agy plugin list` 报告 `"source": "gemini-cli"`。引导程序搭 `GEMINI.md` 的 `@` 行，模型把它们当提示并以 `view_file` 跟随。验收测试在此路径通过。
- agy 把我们 Claude 格式的 `hooks/hooks.json` 复制到安装根为 `hooks.json`，每个会话解析失败：`invalid hook "hooks": command hook must specify 'command'`。
- 仓库上 `agy plugin validate .` 失败：`missing plugin.json`。

## 探针发现（agy 1.3.1）

每个探针安装一个一次性插件，跑 `agy -p`，再卸载。

1. agy 钩子事件为 `PreToolUse`、`PostToolUse`、`PreInvocation`、`PostInvocation`、`Stop`。无 `SessionStart`。agy 内置文档使用具名顶层钩子（`{"<name>": {"PreToolUse": [...]}}`），与 PDF 的 `{"hooks": {...}}` 示例不同。
2. 插件中的 `rules/AGENTS.md` 作为每次会话的常开规则加载。
3. 规则中，相对规则文件的 `@` 路径被改写为绝对安装路径（`@../skills/x/SKILL.md` 变为 `@/Users/<u>/.gemini/config/plugins/<plugin>/skills/x/SKILL.md`）。其内容不内联。规则中不替换 `${PLUGIN_ROOT}`。相对规则文件无法解析的路径按原样保留。
4. 存在 `.antigravity-plugin/plugin.json` 时，agy 以 `"source": "antigravity"` 安装插件，找到全部 15 个技能，并跳过钩子（无根 `hooks.json`），解析警告消失。
5. 带原生清单和一行 `rules/AGENTS.md`（`@../skills/using-superpowers/SKILL.md`）的仓库暂存副本通过验收测试：模型先读 `using-superpowers`，再读 `antigravity-tools.md`，再读 `brainstorming`，回复"Using superpowers:brainstorming…"并提澄清问题。无代码。
6. 仓库根 `AGENTS.md`（贡献指南）被复制进安装，但不作为规则加载。只有 `rules/AGENTS.md` 会。

## 设计

### 1. 原生清单：`.antigravity-plugin/plugin.json`

指南允许清单位于 `.antigravity-plugin/plugin.json`，与我们其他执行框架点目录一致。字段：

| 字段 | 值 |
|---|---|
| `name` | `superpowers` |
| `displayName` | `Superpowers` |
| `version` | 当前发布版本，由 `.version-bump.json` 维护 |
| `description` | `Make your coding agent a better engineer`（Jesse 文案；短于指南建议的 120-160，至多 160） |
| `logo` | `assets/antigravity-logo.png` |
| `suggestedPrompts` | `I've got an idea for something I'd like to build`、`Let's figure out why this broke`（Jesse 文案） |
| `category` | `Developer Tools` |
| `keywords` | 小写，匹配 `.claude-plugin/plugin.json` 关键词 |
| `author` | `{ "name": "Jesse Vincent", "email": "jesse@fsck.com" }`，匹配 `.claude-plugin/plugin.json` |
| `homepage`、`repository` | `https://github.com/obra/superpowers` |
| `license` | `MIT` |

无 `skills` 或 `mcpServers` 字段：默认值（`skills/`，无 MCP 配置）正是我们想要的，探针 4 确认默认发现能找到全部技能。

### 2. 引导：技能发现，无额外文件

agy 列出每个已安装技能的描述，`using-superpowers` 的"Use when starting any conversation"使模型加载它。插件不交付 `rules/`，也不交付 `hooks.json`。

这取代了第一版设计（一行 `rules/AGENTS.md` 指针），最终审查发现 Cursor 也会加载同一仓库根交付的任何 `rules/*.md`。agy 1.3.1 上探查并拒绝的备选：

- `PreInvocation` 钩子。它在每次模型调用前运行，`hooks.json` 必须位于插件根。`ephemeralMessage` 在下一次调用丢弃；`userMessage` 持久化，以 `invocationNum == 0` 和 `initialNumSteps == 1` 为门禁可每会话恰注入一次，但 agy 仍在每次调用启动钩子进程。
- 无清单字段可重定位 `hooks.json` 或 `rules/`。

无引导文件验证，12/12 运行："Let's make a react todo list"（3）和"add a settings page"（3）在任何代码前加载 brainstorming；"this test is failing, can you fix it?"（3）在任何编辑前加载 systematic-debugging；不相关首回合后的 react-todo 第二回合（3）加载 brainstorming。模型：Gemini 3.8 Flash。风险是触发依赖模型遵从技能描述；万一滑漏，每会话一次钩子是兜底。

### 3. Logo：`assets/antigravity-logo.png`

512×512 PNG，透明背景。白色圆角方块（内缩 31px，圆角半径 100）承载 `assets/superpowers-small.svg` 标记，`#1a1a1a`，缩放到方块宽约 70% 并居中。无边框；浅色主题下读作白底裸标记，可接受。

`scripts/render-antigravity-logo.sh` 从 `superpowers-small.svg` 合成 SVG 并用 `rsvg-convert` 栅格化。这是 PNG 重新生成的唯一途径；有帮助文本，`rsvg-convert` 缺失时明确失败。

### 4. 版本提升

向 `.version-bump.json` 添加 `{ "path": ".antigravity-plugin/plugin.json", "field": "version" }`。

### 5. Codex 同步

把 `/.antigravity-plugin/` 和 `/assets/antigravity-logo.png` 加入 `scripts/sync-to-codex-plugin.sh` 的 `EXCLUDES`，并在 `tests/codex-plugin-sync/test-sync-to-codex-plugin.sh` 覆盖。

### 6. README

Antigravity 安装命令保持 `agy plugin install https://github.com/obra/superpowers`。文案从"runs the plugin's session-start hook"改为描述技能发现。市场路由存在后再加；在此之前不做相关声明。

### 7. 测试：`tests/antigravity/`

- `test-plugin-manifest.sh`（CI 安全，镜像 `tests/kimi/test-plugin-manifest.sh`）：
  - 清单可解析；`name` 匹配 kebab-case 模式且等于 `superpowers`；
  - 每个市场必需字段存在且非空：`name`、`description`、`displayName`、`logo`、`suggestedPrompts`（1-3 个非空字符串）、`version`、`author`；
  - `description` 至多 160 字符；
  - `version` 等于 `.claude-plugin/plugin.json` 的版本；
  - `logo` 文件存在，为 PNG，方形且至少 128×128；
  - `.version-bump.json` 列出该清单；
  - `using-superpowers` 描述仍为"Use when starting any conversation"，引导依赖它；
  - 不存在根 `plugin.json`、`hooks.json` 或 `rules/`。
- `PATH` 上有 `agy` 时，另在仓库跑 `agy plugin validate`，要求 `[ok]` 且技能已处理。
- 更新 `test-antigravity-tools.sh` 头部注释，它仍说 agy 跑 SessionStart 钩子。

线上验收（不在 CI）：把分支树装进 agy，在干净工作区至少跑三次"Let's make a react todo list"，要求每次 brainstorming 先于任何代码触发。随后卸载。

### 8. 移植指南：单独提交

`docs/porting-to-a-new-harness.md` 描述了不存在的 `.antigravity-plugin/install.sh` 和生成的 `ANTIGRAVITY.md`。在自己的提交中修复：

- 路由表行：Antigravity 使用浮现的技能索引。
- "无 `Skill` 工具"小节：把 Antigravity 的 `contextFileName` 建议替换为技能索引引导，记录钩子和规则发现（无会话启动事件、每次调用 `PreInvocation`、钩子中无 `${PLUGIN_ROOT}`、共享插件根把 `rules/` 泄漏进 Cursor）。
- 分发表：Antigravity 从 git URL 安装（`agy plugin install <url>`）并列于其市场。
- 安装器剥离小节：去掉 `install.sh` / `ANTIGRAVITY.md` 示例。
- 执行框架索引表无 Antigravity 行；补一行（清单、引导、工具映射、测试、安装）。

## 范围外

- 市场提交机制。指南未描述如何提交；经 Jesse 的 Google 联系人走。
- Antigravity 2.0 和 IDE。本机未安装，未核实。README 不对其做声明。
- 开放 PR #2350，把 `using-superpowers` 复制进生成规则。本项落地后由 Jesse 决定如何回应；我起草回复。
- `.hermes-plugin/` 和 `.muse-plugin/` 缺失于 Codex 同步排除。无关，记为单独修复。
