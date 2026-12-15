# 为可发现性编写 SKILL.md

隶属于 superpowers:writing-skills：SKILL.md 模板，以及如何命名、
描述和控制技能篇幅，使子代理能够找到并阅读它。

## SKILL.md 结构

**frontmatter（YAML）：**
- 两个必填字段：`name` 和 `description`（所有支持字段见 [agentskills.io/specification](https://agentskills.io/specification)）
- 总计最长 1024 字符
- `name`：仅使用字母、数字和连字符（不含括号、特殊字符）
- `description`：第三人称，仅描述何时使用（不描述它做什么）
  - 以 "Use when..." 开头，聚焦触发条件
  - 包含具体症状、情境和上下文
  - **绝不概括技能的流程或工作方式**（原因见下文"技能发现优化"）
  - 尽量控制在 500 字符以内

```markdown
---
name: Skill-Name-With-Hyphens
description: Use when [specific triggering conditions and symptoms]
---

# 技能名称

## 概述
这是什么？用 1-2 句话写明核心原则。

## 何时使用
[若决策不显而易见，放置小型内联流程图]

列出症状与用例的项目符号清单
何时不应使用

## 核心模式（用于技术/模式类）
改造前后的代码对比

## 快速参考
用于速览常见操作的表格或项目符号

## 实现
简单模式用内联代码
大型参考资料或可复用工具链接到文件

## 常见错误
会出什么问题 + 修复方法

## 实际影响（可选）
具体成果
```


## 技能发现优化（SDO）

**对可发现性至关重要：** 后续子代理必须能找到你的技能

### 1. 充实的 description 字段

**用途：** 子代理阅读 description，以决定为给定任务加载哪些技能。description 要能回答："我现在是否应该阅读这个技能？"

**格式：** 以 "Use when..." 开头，聚焦触发条件

**关键：description = 何时使用，而非技能做什么**

description 只应描述触发条件。不要在 description 中概括技能的流程或工作方式。

**为何重要：** 测试表明，当 description 概括了技能的工作流程时，子代理可能照 description 执行，而不去阅读技能全文。一条写着 "code review between tasks" 的 description 导致子代理只做了一次评审，尽管技能流程图明确显示应做两次评审（先规格符合性，再代码质量）。

把 description 改为仅 "Use when executing implementation plans with independent tasks"（无流程概要）后，子代理正确阅读了流程图，并遵循了两阶段评审流程。

**陷阱：** 概括流程的 description 会形成一条子代理会走的捷径。技能正文则沦为子代理跳过的文档。

```yaml
# ❌ 差：概括了流程——子代理可能照此执行，而不去阅读技能
description: Use when executing plans - dispatches subagent per task with code review between tasks

# ❌ 差：流程细节过多
description: Use for TDD - write test first, watch it fail, write minimal code, refactor

# ✅ 好：仅触发条件，无流程概要
description: Use when executing implementation plans with independent tasks in the current session

# ✅ 好：仅触发条件
description: Use when implementing any feature or bugfix, before writing implementation code
```

**内容要点：**
- 使用表明本技能适用的具体触发条件、症状和情境
- 描述*问题*（竞态条件、行为不一致），而非*语言特定症状*（setTimeout、sleep）
- 除非技能本身与特定技术相关，否则触发条件保持技术中立
- 若技能与特定技术相关，应在触发条件中明确写出
- 采用第三人称撰写（会注入系统提示词）
- **绝不概括技能的流程或工作方式**

```yaml
# ❌ 差：过于抽象、含糊，未说明何时使用
description: For async testing

# ❌ 差：第一人称
description: I can help you with async tests when they're flaky

# ❌ 差：提及技术，但技能并非特定于该技术
description: Use when tests use setTimeout/sleep and are flaky

# ✅ 好：以 "Use when" 开头，描述问题，无流程
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently

# ✅ 好：特定技术技能，触发条件明确
description: Use when using React Router and handling authentication redirects
```

### 2. 关键词覆盖

使用子代理会检索的词：
- 错误信息："Hook timed out"、"ENOTEMPTY"、"race condition"
- 症状："flaky"、"hanging"、"zombie"、"pollution"
- 同义词："timeout/hang/freeze"、"cleanup/teardown/afterEach"
- 工具：实际命令、库名、文件类型

### 3. 具描述性的命名

**使用主动语态，动词前置：**
- ✅ `creating-skills`，而非 `skill-creation`
- ✅ `condition-based-waiting`，而非 `async-test-helpers`

### 4. token 效率（关键）

**问题：** 入门级和被频繁引用的技能会加载到每一次对话中。每个 token 都至关重要。

**目标词数：**
- 入门流程：每个 <150 词
- 高频加载技能：总计 <200 词
- 其他技能：<500 词（仍需简洁）

**技巧：**

**把细节移到工具帮助信息中：**
```bash
# ❌ 差：在 SKILL.md 中记录全部参数
search-conversations supports --text, --both, --after DATE, --before DATE, --limit N

# ✅ 好：引用 --help
search-conversations supports multiple modes and filters. Run --help for details.
```

**使用交叉引用：**
```markdown
# ❌ 差：重复流程细节
检索时，使用模板分派子代理……
[20 行重复指令]

# ✅ 好：引用其他技能
始终使用子代理（节省 50-100 倍上下文）。流程 REQUIRED：使用 [other-skill-name]。
```

**压缩示例：**
```markdown
# ❌ 差：冗长示例（42 词）
your human partner: "How did we handle authentication errors in React Router before?"
You: I'll search past conversations for React Router authentication patterns.
[分派子代理，检索查询："React Router authentication error handling 401"]

# ✅ 好：最小示例（20 词）
Partner: "How did we handle auth errors in React Router?"
You: Searching...
[分派子代理 → 汇总]
```

**消除冗余：**
- 不要重复交叉引用技能中已有的内容
- 不要解释命令中显而易见的内容
- 同一模式不要给多个示例

**核验：**
```bash
wc -w skills/path/SKILL.md
# 入门流程：目标每个 <150 词
# 其他高频加载：目标总计 <200 词
```

**按所做之事或核心洞察命名：**
- ✅ `condition-based-waiting` > `async-test-helpers`
- ✅ `using-skills`，而非 `skill-usage`
- ✅ `flatten-with-flags` > `data-structure-refactoring`
- ✅ `root-cause-tracing` > `debugging-techniques`

**动名词（-ing）很适合流程类名称：**
- `creating-skills`、`testing-skills`、`debugging-with-logs`
- 主动，描述你正在执行的动作

### 5. 与其他技能交叉引用

**编写引用其他技能的文档时：**

仅使用技能名，并标注明确的要求标记：
- ✅ 好：`**REQUIRED SUB-SKILL:** Use superpowers:test-driven-development`
- ✅ 好：`**REQUIRED BACKGROUND:** You MUST understand superpowers:systematic-debugging`
- ❌ 差：`See skills/testing/test-driven-development`（未说明是否强制）
- ❌ 差：`@skills/testing/test-driven-development/SKILL.md`（强制加载，消耗上下文）

**为何不用 @ 链接：** `@` 语法会立即强制加载文件，在你尚未需要之前就消耗 200k+ 上下文。
