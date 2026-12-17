# Superpowers

Superpowers 是一套完整的软件开发方法论，用于赋能你的编码代理；它建立在一组可组合的技能之上，并附带一些初始指令，确保代理会使用这些技能。

## 目录

- [工作原理](#how-it-works)
- [商业服务](#commercial-services)
- [入门安装](#installation)
  - [Claude Code](#claude-code)
  - [Antigravity](#antigravity)
  - [Codex App](#codex-app)
  - [Codex CLI](#codex-cli)
  - [Cursor](#cursor)
  - [Devin CLI](#devin-cli)
  - [Factory Droid](#factory-droid)
  - [Gemini CLI](#gemini-cli)
  - [GitHub Copilot CLI](#github-copilot-cli)
  - [Grok Build CLI](#grok-build-cli)
  - [Kimi Code](#kimi-code)
  - [OpenCode](#opencode)
  - [Pi](#pi)
  - [Qwen Code](#qwen-code)
  - [Hermes Agent](#hermes-agent)
  - [Muse](#muse)
- [基本工作流程](#the-basic-workflow)
- [出现问题时](#when-something-goes-wrong)
- [社区](#community)
- [内置内容](#whats-inside)
- [设计理念](#philosophy)
- [参与贡献](#contributing)
- [更新](#updating)
- [许可证](#license)
- [可视化伴侣遥测](#visual-companion-telemetry)

## 工作原理

一切从你启动编码代理的那一刻开始。代理一旦察觉你要构建某个东西，*不会*直接跳进去尝试写代码；相反，它会先退一步，问清楚你真正想做什么。

待对话中梳理出规格说明后，它会把规格分成足够短的小节展示给你，便于实际阅读和消化。

设计方案经你确认通过后，代理会整理出一份实现计划，清晰到一位热情但品味平平、缺乏判断力、不了解项目背景、又排斥测试的初级工程师也能照着执行。计划强调纯正的红/绿 TDD、YAGNI（你不会需要它）和 DRY 原则。

接下来，在你说“开始”之后，它会启动*子代理驱动开发*流程：由各代理逐一完成工程任务，检查并审查其工作，再继续推进。代理一次自主工作数小时而不偏离既定计划，在这套体系中并不少见。

除此之外还有不少内容，但以上就是系统的核心。由于技能会自动触发，你不需要做任何特殊操作。你的编码代理就这样拥有了 Superpowers。

## 商业服务

如果你在企业环境中使用 Superpowers，且希望获得商业支持、附加工具或受控支出方面的帮助，欢迎随时通过 sales@primeradiant.com 与我们联系。

## 安装

安装方式因执行框架而异。如果你同时使用多个框架，请为每个框架分别安装 Superpowers。

### Claude Code

Superpowers 可通过 [Claude 官方插件市场](https://claude.com/plugins/superpowers)获取。

#### 官方市场

- 从 Anthropic 官方市场安装插件：

  ```bash
  /plugin install superpowers@claude-plugins-official
  ```

#### Superpowers 市场

Superpowers 市场为 Claude Code 提供 Superpowers 及其他相关插件。

- 注册市场：

  ```bash
  /plugin marketplace add obra/superpowers-marketplace
  ```

- 从该市场安装插件：

  ```bash
  /plugin install superpowers@superpowers-marketplace
  ```

### Antigravity

从本仓库安装 Superpowers 插件：

```bash
agy plugin install https://github.com/obra/superpowers
```

Antigravity 会列出每个已安装技能的描述；`using-superpowers` 技能的描述会提示模型在对话开始时加载该技能。使用同一命令重新安装即可更新。

### Codex App

Superpowers 可通过 [Codex 官方插件市场](https://github.com/openai/plugins)获取。

- 在 Codex 应用中，点击侧边栏的 Plugins。
- 你应能在 Coding 分区看到 `Superpowers`。
- 点击 Superpowers 旁的 `+`，按提示操作即可。

### Codex CLI

Superpowers 可通过 [Codex 官方插件市场](https://github.com/openai/plugins)获取。

- 打开插件搜索界面：

  ```bash
  /plugins
  ```

- 搜索 Superpowers：

  ```bash
  superpowers
  ```

- 选择 `Install Plugin`。

### Cursor

- 在 Cursor Agent 聊天中，从市场安装：

  ```text
  /add-plugin superpowers
  ```

- 或在插件市场中搜索“superpowers”。

### Devin CLI

- 从本仓库安装插件：

  ```bash
  devin plugins install obra/superpowers
  ```

- 更新到最新版本：

  ```bash
  devin plugins update superpowers
  ```

### Factory Droid

- 注册市场：

  ```bash
  droid plugin marketplace add https://github.com/obra/superpowers
  ```

- 安装插件：

  ```bash
  droid plugin install superpowers@superpowers
  ```

### Gemini CLI

- 安装扩展：

  ```bash
  gemini extensions install https://github.com/obra/superpowers
  ```

- 后续更新：

  ```bash
  gemini extensions update superpowers
  ```

### GitHub Copilot CLI

- 注册市场：

  ```bash
  copilot plugin marketplace add obra/superpowers-marketplace
  ```

- 安装插件：

  ```bash
  copilot plugin install superpowers@superpowers-marketplace
  ```

### Grok Build CLI

Superpowers 可通过 [Grok 官方插件市场](https://github.com/xai-org/plugin-marketplace)获取。

- 从 xAI 官方市场安装插件：

  ```bash
  grok plugin install superpowers@xai-official --trust
  ```

- 或在 TUI 中打开市场，搜索 Superpowers 后安装：

  ```text
  /marketplace
  ```

### Kimi Code

Superpowers 可在 Kimi Code 的插件市场中获取。

- 打开 Kimi Code 的插件管理器：

  ```text
  /plugins
  ```

- 进入 `Marketplace` > `Superpowers` 并安装。

- 或直接从本仓库安装：

  ```text
  /plugins install https://github.com/obra/superpowers
  ```

- 详细文档：[docs/README.kimi.md](docs/README.kimi.md)

### OpenCode

OpenCode 使用自己的插件安装方式；即使你已在其他执行框架中使用过它，也需要为 OpenCode 单独安装 Superpowers。

- 告知 OpenCode：

  ```
  Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.opencode/INSTALL.md
  ```

- 详细文档：[docs/README.opencode.md](docs/README.opencode.md)

### Pi

从本仓库将 Superpowers 安装为 Pi 包：

```bash
pi install git:github.com/obra/superpowers
```

本地开发时，可将当前检出目录作为临时包加载并启动 Pi：

```bash
pi -e /path/to/superpowers
```

Pi 包会加载 Superpowers 技能，以及一个小型扩展：在会话启动时、以及上下文压缩之后，注入 `using-superpowers` 引导程序。Pi 具备原生技能支持，因此无需兼容性的 `Skill` 工具。子代理和任务列表工具仍为可选的 Pi 配套包。

### Qwen Code

Qwen Code 可直接从 Claude Code 市场安装插件。

- 从本仓库安装插件，并在提示时选择 `superpowers`：

  ```bash
  qwen extensions install obra/superpowers
  ```

- 后续更新：

  ```bash
  qwen extensions update superpowers
  ```

### Hermes Agent

从本仓库将 Superpowers 安装为 Hermes 插件：

```bash
hermes plugins install obra/superpowers --enable
```

安装后重启所有正在运行的 Hermes 会话。注意：Hermes 没有上下文压缩后的钩子，因此一个超长会话若在首个回合就发生压缩，会丢失引导程序——若技能停止触发，请开启新会话。

### Muse

Superpowers 作为原生 Muse 插件提供——同一仓库、同一套技能，适用于所有执行框架。`using-superpowers` 引导程序通过原生 `SessionStart` 钩子注入，与 Claude Code、Codex、Cursor、Gemini、Pi 等框架一致——无需逐会话手动开启。

- 从本地检出目录安装：

  ```bash
  muse plugins install ./
  muse plugins approve superpowers
  ```

  或克隆后安装：

  ```bash
  git clone https://github.com/obra/superpowers.git
  muse plugins install ./superpowers
  muse plugins approve superpowers
  ```

- 后续更新：

  ```bash
  muse plugins update superpowers
  ```

安装后重启所有正在运行的 Muse 会话，使 `SessionStart` 钩子生效——技能即刻生效，但钩子在首次安装时需要批准。验证方式：开启新会话，发送 `Let's make a react todo list`；安装正常的话，在写出任何代码之前会自动触发 `brainstorming`。版本记录在 `.version-bump.json` 中，`scripts/bump-version.sh` 会保持其同步。

## 基本工作流程

1. **brainstorming**——在构建任何东西之前激活。通过引导性提问挖掘你真正想要什么、以及为什么想要，促使你描述清楚，再复述自己的理解供你纠正。小改动在对话中达成一致；项目则形成一份可供构建者据此规划的书面设计文档。

2. **using-git-worktrees**——设计获批后激活。在新分支上创建隔离工作区，运行项目初始化，验证测试基线干净。

3. **writing-plans**——在设计获批后激活。把工作拆成细小任务（每个 2–5 分钟）。每个任务都有确切的文件路径、完整代码和验证步骤。

4. **subagent-driven-development** 或 **executing-plans**——在计划就绪后激活。前者为每个任务分派一个全新的子代理，每个任务完成后审查一遍（最彻底）；后者在当前会话内联实现所有任务，最后对整个分支做一次全新审查（成本最低）。

5. **test-driven-development**——在实现过程中激活。强制遵循 RED-GREEN-REFACTOR：先写失败的测试，观察其失败；编写最少代码，观察其通过；再提交。测试之前写出的代码一律删除。

6. **requesting-code-review**——在任务之间激活。对照计划审查问题，按严重程度报告。关键问题阻断后续进度。

7. **finishing-a-development-branch**——任务完成时激活。验证测试，给出选项（合并 / 提 PR / 保留 / 丢弃），清理 worktree。

**代理在任何任务之前都会检查相关技能。** 这些工作流是强制要求，而非建议。

## 出现问题时

有时会话会表现异常：技能在不该触发时触发，该触发时却沉默；或者代理偏离计划、重复劳动，或消耗的 token 超出预期。让你的编码代理“排查本次会话中 Superpowers 出了什么问题”，它会调用 **diagnosing-superpowers** 技能。要检查更早的会话，指明其标识：“排查会话 `<id>` 中 Superpowers 出了什么问题”。

该技能读取会话记录，以行级证据说明发生了什么；如你需要，还会打包一份去除敏感信息的整理稿，用于提交缺陷报告。

## 社区

Superpowers 由 [Jesse Vincent](https://blog.fsck.com) 及 [Prime Radiant](https://primeradiant.com) 团队其他成员构建。

- **Discord**：[加入我们](https://discord.gg/35wsABTejz)，获取社区支持、提问，并分享你用 Superpowers 构建的成果。
- **Issues**：https://github.com/obra/superpowers/issues
- **版本发布通知**：[订阅](https://primeradiant.com/superpowers/)，及时获知新版本。

## 内置内容

### 技能库

**测试**
- **test-driven-development**——RED-GREEN-REFACTOR 循环（含反模式测试参考）

**调试**
- **systematic-debugging**——四阶段根因流程（含 root-cause-tracing、defense-in-depth、condition-based-waiting 技巧）
- **verification-before-completion**——确认问题确实已修复
- **diagnosing-superpowers**——依据证据排查会话中的问题；导出去敏感信息的整理稿或提交 issue

**协作**
- **brainstorming**——构建前挖掘真实意图
- **writing-plans**——详细的实现计划
- **executing-plans**——内联执行计划：单一上下文，一次最终审查
- **dispatching-parallel-agents**——并发子代理工作流
- **requesting-code-review**——审查前检查清单
- **receiving-code-review**——回应反馈意见
- **using-git-worktrees**——并行开发分支
- **finishing-a-development-branch**——合并/PR 决策流程
- **subagent-driven-development**——两阶段审查快速迭代（先核对规格合规性，再检查代码质量）

**元技能**
- **writing-skills**——遵循最佳实践创建新技能（含测试方法）
- **using-superpowers**——技能体系入门介绍

## 设计理念

- **测试驱动开发**——永远先写测试
- **系统化优于即兴发挥**——靠流程，不靠猜测
- **降低复杂度**——以简洁为首要目标
- **证据优于断言**——宣布成功之前先验证

阅读[最初的发布公告](https://blog.fsck.com/2025/10/09/superpowers/)。

## 参与贡献

Superpowers 的一般贡献流程如下。请注意：我们通常不接受新增技能的贡献，且任何技能更新都必须在我们支持的所有编码代理上正常工作。我们也不接受代理编写的、用于修复他人提交的 issue 的 PR，除非维护者主动提出要求——即使你遇到了同样的问题；请把你的情况补充到已有 issue 中。

1. Fork 仓库
2. 切换到 `dev` 分支
3. 为你的工作创建分支
4. 遵循 `writing-skills` 技能创建并测试新增或修改的技能
5. 提交 PR，填好 PR 模板的每个部分，包括用自己的话撰写的总结。

技能行为测试使用 [superpowers-evals](https://github.com/prime-radiant-inc/superpowers-evals/) 中的演练评测框架，克隆到 `evals/` 目录；搭建方式见 `evals/README.md`。插件基础设施测试位于 `tests/`，通过相应的 `run-*.sh` 或 `npm test` 运行。

完整指南见 `skills/writing-skills/SKILL.md`。

## 更新

Superpowers 的更新方式在一定程度上取决于所用编码代理，但通常是自动的。

## 许可证

MIT 许可证——详见 LICENSE 文件。

## 可视化伴侣遥测

由于技能和插件无法向创建者反馈任何使用情况，我们无从得知有多少人在使用 Superpowers。默认情况下，头脑风暴可选可视化伴侣功能中的 Prime Radiant 图标从我们的网站加载，请求中包含所使用的 Superpowers 版本，不包含你的项目、提示词或编码代理的任何细节。我们看不到你的点击，也看不到你正在构建的任何内容。这只是帮助我们粗略了解有多少人在使用 Superpowers、以及使用的是哪个版本。该功能完全可选。如需关闭，将环境变量 `SUPERPOWERS_DISABLE_TELEMETRY` 设为任意真值即可。Superpowers 同时遵循 Claude Code 的 `DISABLE_TELEMETRY` 和 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 退出开关。
