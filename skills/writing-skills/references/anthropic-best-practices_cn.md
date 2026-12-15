# 技能编写最佳实践

> 了解如何编写高效技能，使代理能够发现并顺利使用。

好的技能简洁、结构清晰，并经过真实使用检验。本指南给出编写层面的实用决策，帮助你写出代理能够发现并有效使用的技能。

如需了解技能工作原理的概念背景，参见 [Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)。

## 核心原则

### 简洁是关键

[上下文窗口](https://platform.claude.com/docs/en/build-with-claude/context-windows) 是公共资源。你的技能要与代理需要了解的其他所有内容共享上下文窗口，包括：

* 系统提示词
* 对话历史
* 其他技能的元数据
* 你的实际请求

技能中的每个 token 并不会立刻产生成本。启动时，只会预加载所有技能的元数据（name 和 description）。代理只有在技能变得相关时才会读取 SKILL.md，并且只在需要时才读取额外文件。尽管如此，SKILL.md 保持简洁仍然重要：代理一旦加载它，其中的每个 token 都要与对话历史和其他上下文竞争空间。

**默认假设**：代理本身已经非常聪明

只补充代理尚不具备的上下文。对每一条信息都追问：

* "Does the agent really need this explanation?"
* "Can I assume the agent knows this?"
* "Does this paragraph justify its token cost?"

**正面示例：简洁**（约 50 个 token）：

````markdown  theme={null}
## 提取 PDF 文本

使用 pdfplumber 提取文本：

```python
import pdfplumber

with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
````

**反面示例：过于冗长**（约 150 个 token）：

```markdown  theme={null}
## 提取 PDF 文本

PDF（Portable Document Format）文件是一种常见的文件格式，包含
文本、图像和其他内容。要从 PDF 中提取文本，需要
使用一个库。PDF 处理可用的库有很多，但我们
推荐 pdfplumber，因为它易于使用，且能很好地处理大多数情况。
首先需要用 pip 安装它，然后就可以使用下面的代码……
```

简洁的版本假定代理知道 PDF 是什么、库是如何工作的。

### 设定恰当的自由度

具体程度要与任务的脆弱性和可变性相匹配。

**高自由度**（基于文本的指令）：

适用情形：

* 多种做法都可行
* 决策取决于上下文
* 依靠经验法则指导做法

示例：

```markdown  theme={null}
## 代码评审流程

1. 分析代码结构与组织方式
2. 检查潜在缺陷或边界情况
3. 就可读性和可维护性提出改进建议
4. 核验是否遵循项目约定
```

**中等自由度**（带参数的伪代码或脚本）：

适用情形：

* 存在一种推荐模式
* 允许一定程度的变化
* 配置会影响行为

示例：

````markdown  theme={null}
## 生成报告

使用以下模板，并按需定制：

```python
def generate_report(data, format="markdown", include_charts=True):
    # 处理数据
    # 按指定格式生成输出
    # 可选地包含可视化内容
```
````

**低自由度**（具体脚本，参数很少或没有参数）：

适用情形：

* 操作脆弱、容易出错
* 一致性至关重要
* 必须遵循特定顺序

示例：

````markdown  theme={null}
## 数据库迁移

严格运行以下脚本：

```bash
python scripts/migrate.py --verify --backup
```

不要修改命令，也不要添加额外标志。
````

**类比**：可以把代理想象成探索路径的机器人：

* **两侧都是悬崖的窄桥**：只有一条安全的前进路径。给出明确的护栏和精确指令（低自由度）。示例：必须按严格顺序执行的数据库迁移。
* **没有障碍的开阔场地**：多条路径都能通向成功。只给出大致方向，相信代理能找到最佳路线（高自由度）。示例：评审方式由上下文决定的代码评审。

### 用计划搭配的所有模型测试

技能是模型能力的补充，因此效果取决于底层模型。要用计划搭配使用的所有模型分别测试你的技能。

**按模型区分的测试关注点**：

* **Claude Haiku**（快速、经济）：技能提供的指引是否足够？
* **Claude Sonnet**（均衡）：技能是否清晰高效？
* **Claude Opus**（强推理）：技能是否避免了过度解释？

在 Opus 上表现完美的内容，对 Haiku 可能需要更多细节。如果计划让技能跨多个模型使用，目标应是写出对所有模型都适用良好的指令。

## 技能结构

<Note>
  **YAML frontmatter**：SKILL.md 的 frontmatter 需要两个字段：

  * `name` - 人类可读的技能名称（最多 64 个字符）
  * `description` - 一行说明技能做什么以及何时使用（最多 1024 个字符）

  完整的技能结构细节参见 [Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#skill-structure)。
</Note>

### 命名约定

使用一致的命名模式，便于引用和讨论技能。我们建议技能名称采用**动名词形式**（动词 + -ing），因为它能清晰描述技能所提供的活动或能力。

**正面命名示例（动名词形式）**：

* "Processing PDFs"
* "Analyzing spreadsheets"
* "Managing databases"
* "Testing code"
* "Writing documentation"

**可接受的替代形式**：

* 名词短语："PDF Processing"、"Spreadsheet Analysis"
* 动作导向："Process PDFs"、"Analyze Spreadsheets"

**应避免**：

* 模糊名称："Helper"、"Utils"、"Tools"
* 过于宽泛："Documents"、"Data"、"Files"
* 技能集合内命名模式不一致

一致的命名有助于：

* 在文档和对话中引用技能
* 一眼看懂技能的用途
* 组织和检索多个技能
* 维护专业、连贯的技能库

### 撰写有效的描述

`description` 字段用于技能发现，应同时说明技能做什么、何时使用。

<Warning>
  **始终使用第三人称**。description 会被注入系统提示词，视角不一致会导致发现问题。

  * **正面**："Processes Excel files and generates reports"
  * **避免**："I can help you process Excel files"
  * **避免**："You can use this to process Excel files"
</Warning>

**具体明确，包含关键术语**。同时说明技能做什么，以及使用它的具体触发条件/上下文。

每个技能恰好只有一个 description 字段。description 对技能选择至关重要：代理要借助它在可能多达 100 多个可用技能中选出合适的技能。description 必须提供足够细节，让代理知道何时选择本技能；其余实现细节由 SKILL.md 正文提供。

有效示例：

**PDF 处理技能：**

```yaml  theme={null}
description: 从 PDF 文件中提取文本和表格、填写表单、合并文档。处理 PDF 文件，或用户提到 PDF、表单、文档提取时使用。
```

**Excel 分析技能：**

```yaml  theme={null}
description: 分析 Excel 电子表格、创建数据透视表、生成图表。分析 Excel 文件、电子表格、表格数据或 .xlsx 文件时使用。
```

**Git 提交信息辅助技能：**

```yaml  theme={null}
description: 通过分析 git diff 生成描述性提交信息。用户请求帮忙撰写提交信息或评审已暂存改动时使用。
```

避免这类模糊的描述：

```yaml  theme={null}
description: 处理文档相关事务
```

```yaml  theme={null}
description: 处理数据
```

```yaml  theme={null}
description: 对文件做各种操作
```

### 渐进式披露模式

SKILL.md 充当概览，在需要时指引代理查阅详细材料，类似于入门指南中的目录。渐进式披露的工作原理说明，参见概览文档中的 [How Skills work](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#how-skills-work)。

**实操指引**：

* 为获得最佳性能，SKILL.md 正文控制在 500 行以内
* 接近该上限时，把内容拆分到独立文件
* 使用以下模式有效组织指令、代码和资源

#### 可视化概览：从简单到复杂

基础技能只包含一个 SKILL.md 文件，其中有元数据和指令：

<img src="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=87782ff239b297d9a9e8e1b72ed72db9" alt="Simple SKILL.md file showing YAML frontmatter and markdown body" data-og-width="2048" width="2048" data-og-height="1153" height="1153" data-path="images/agent-skills-simple-file.png" data-optimize="true" data-opv="3" srcset="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?w=280&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=c61cc33b6f5855809907f7fda94cd80e 280w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?w=560&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=90d2c0c1c76b36e8d485f49e0810dbfd 560w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?w=840&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=ad17d231ac7b0bea7e5b4d58fb4aeabb 840w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?w=1100&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=f5d0a7a3c668435bb0aee9a3a8f8c329 1100w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?w=1650&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=0e927c1af9de5799cfe557d12249f6e6 1650w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?w=2500&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=46bbb1a51dd4c8202a470ac8c80a893d 2500w" />

随着技能扩展，你可以打包额外内容，供代理在需要时才加载：

<img src="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=a5e0aa41e3d53985a7e3e43668a33ea3" alt="Bundling additional reference files like reference.md and forms.md." data-og-width="2048" width="2048" data-og-height="1327" height="1327" data-path="images/agent-skills-bundling-content.png" data-optimize="true" data-opv="3" srcset="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?w=280&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=f8a0e73783e99b4a643d79eac86b70a2 280w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?w=560&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=dc510a2a9d3f14359416b706f067904a 560w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?w=840&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=82cd6286c966303f7dd914c28170e385 840w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?w=1100&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=56f3be36c77e4fe4b523df209a6824c6 1100w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?w=1650&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=d22b5161b2075656417d56f41a74f3dd 1650w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?w=2500&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=3dd4bdd6850ffcc96c6c45fcb0acd6eb 2500w" />

完整的技能目录结构可能如下所示：

```
pdf/
├── SKILL.md              # 主指令（触发时加载）
├── FORMS.md              # 表单填写指南（按需加载）
├── reference.md          # API 参考（按需加载）
├── examples.md           # 用法示例（按需加载）
└── scripts/
    ├── analyze_form.py   # 实用脚本（执行，不加载）
    ├── fill_form.py      # 表单填写脚本
    └── validate.py       # 校验脚本
```

#### 模式 1：带参考文件的高层指南

````markdown  theme={null}
---
name: PDF Processing
description: 从 PDF 文件中提取文本和表格、填写表单、合并文档。处理 PDF 文件，或用户提到 PDF、表单、文档提取时使用。
---

# PDF Processing

## 快速上手

使用 pdfplumber 提取文本：
```python
import pdfplumber
with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```

## 高级功能

**表单填写**：完整指南见 [FORMS.md](FORMS.md)
**API 参考**：全部方法见 [REFERENCE.md](REFERENCE.md)
**示例**：常见模式见 [EXAMPLES.md](EXAMPLES.md)
````

代理只在需要时才加载 FORMS.md、REFERENCE.md 或 EXAMPLES.md。

#### 模式 2：按领域组织

对于包含多个领域的技能，按领域组织内容，避免加载无关上下文。用户询问销售指标时，代理只需阅读销售相关的表结构，而不需要财务或市场数据。这样可以保持低 token 消耗和聚焦的上下文。

```
bigquery-skill/
├── SKILL.md（概览与导航）
└── reference/
    ├── finance.md（收入、账单指标）
    ├── sales.md（商机、销售管线）
    ├── product.md（API 用量、功能）
    └── marketing.md（营销活动、归因）
```

````markdown SKILL.md theme={null}
# BigQuery 数据分析

## 可用数据集

**财务**：收入、ARR、账单 → 见 [reference/finance.md](reference/finance.md)
**销售**：商机、管线、客户 → 见 [reference/sales.md](reference/sales.md)
**产品**：API 用量、功能、采用情况 → 见 [reference/product.md](reference/product.md)
**市场**：营销活动、归因、邮件 → 见 [reference/marketing.md](reference/marketing.md)

## 快速检索

使用 grep 查找特定指标：

```bash
grep -i "revenue" reference/finance.md
grep -i "pipeline" reference/sales.md
grep -i "api usage" reference/product.md
```
````

#### 模式 3：按条件提供细节

展示基础内容，链接到高级内容：

```markdown  theme={null}
# DOCX 处理

## 创建文档

新建文档使用 docx-js。见 [DOCX-JS.md](DOCX-JS.md)。

## 编辑文档

简单修改直接编辑 XML。

**修订痕迹**：见 [REDLINING.md](REDLINING.md)
**OOXML 细节**：见 [OOXML.md](OOXML.md)
```

代理只有在用户需要这些功能时才会读取 REDLINING.md 或 OOXML.md。

### 避免过深的引用嵌套

当文件经由其他被引用文件间接引用时，代理可能只读取部分内容。遇到嵌套引用，代理可能使用 `head -100` 之类的命令预览内容，而不读取完整文件，导致信息不完整。

**参考文件距 SKILL.md 保持一层深度**。所有参考文件都应直接从 SKILL.md 链接，确保代理在需要时读取完整文件。

**反面示例：嵌套过深**：

```markdown  theme={null}
# SKILL.md
见 [advanced.md](advanced.md)……

# advanced.md
见 [details.md](details.md)……

# details.md
以下是实际信息……
```

**正面示例：一层深度**：

```markdown  theme={null}
# SKILL.md

**基础用法**：[SKILL.md 中的说明]
**高级功能**：见 [advanced.md](advanced.md)
**API 参考**：见 [reference.md](reference.md)
**示例**：见 [examples.md](examples.md)
```

### 较长的参考文件用目录组织

超过 100 行的参考文件，应在开头包含目录。这样即使代理以部分读取的方式预览，也能看到可用信息的完整范围。

**示例**：

```markdown  theme={null}
# API 参考

## 目录
- 认证与初始化
- 核心方法（创建、读取、更新、删除）
- 高级功能（批量操作、webhook）
- 错误处理模式
- 代码示例

## 认证与初始化
...

## 核心方法
...
```

代理随后可以读取完整文件，或按需跳转到特定小节。

关于这种基于文件系统的架构如何实现渐进式披露，详见下文进阶部分的 [运行环境](#runtime-environment) 小节。

## 工作流与反馈循环

### 复杂任务使用工作流

把复杂操作拆成清晰、有序的步骤。对于特别复杂的工作流，提供一份检查清单，供代理复制到回复中，并在推进过程中逐项勾选。

**示例 1：调研综合工作流**（适用于不含代码的技能）：

````markdown  theme={null}
## 调研综合工作流

复制本检查清单并跟踪进度：

```
调研进度：
- [ ] 第 1 步：阅读所有源文档
- [ ] 第 2 步：识别关键主题
- [ ] 第 3 步：交叉核对论断
- [ ] 第 4 步：撰写结构化摘要
- [ ] 第 5 步：核验引用
```

**第 1 步：阅读所有源文档**

通读 `sources/` 目录中的每一份文档。记录主要论点和支撑证据。

**第 2 步：识别关键主题**

在各来源之间寻找规律。哪些主题反复出现？来源之间在哪些地方一致或分歧？

**第 3 步：交叉核对论断**

对每一项主要论断，核实其在源材料中出现过。记录每个观点由哪份来源支撑。

**第 4 步：撰写结构化摘要**

按主题组织发现，包括：
- 主要论断
- 来自来源的支撑证据
- 相互冲突的观点（如有）

**第 5 步：核验引用**

检查每一项论断引用的源文档是否正确。引用不完整则回到第 3 步。
````

本示例展示工作流如何适用于不需要代码的分析任务。检查清单模式适用于任何复杂的多步骤流程。

**示例 2：PDF 表单填写工作流**（适用于含代码的技能）：

````markdown  theme={null}
## PDF 表单填写工作流

复制本检查清单，完成一项勾选一项：

```
任务进度：
- [ ] 第 1 步：分析表单（运行 analyze_form.py）
- [ ] 第 2 步：建立字段映射（编辑 fields.json）
- [ ] 第 3 步：校验映射（运行 validate_fields.py）
- [ ] 第 4 步：填写表单（运行 fill_form.py）
- [ ] 第 5 步：核验输出（运行 verify_output.py）
```

**第 1 步：分析表单**

运行：`python scripts/analyze_form.py input.pdf`

该步骤提取表单字段及其位置，保存到 `fields.json`。

**第 2 步：建立字段映射**

编辑 `fields.json`，为每个字段添加值。

**第 3 步：校验映射**

运行：`python scripts/validate_fields.py fields.json`

继续之前修复所有校验错误。

**第 4 步：填写表单**

运行：`python scripts/fill_form.py input.pdf fields.json output.pdf`

**第 5 步：核验输出**

运行：`python scripts/verify_output.py output.pdf`

核验失败则回到第 2 步。
````

清晰的步骤可防止代理跳过关键校验。检查清单帮助你和代理双方跟踪多步骤工作流的进度。

### 实现反馈循环

**常见模式**：运行校验器 → 修复错误 → 重复

该模式能显著提升产出质量。

**示例 1：风格指南符合性**（适用于不含代码的技能）：

```markdown  theme={null}
## 内容评审流程

1. 按照 STYLE_GUIDE.md 中的指南起草内容
2. 对照检查清单评审：
   - 检查术语一致性
   - 核验示例遵循标准格式
   - 确认所有必需小节都在
3. 发现问题时：
   - 记录每个问题及其对应小节
   - 修改内容
   - 再次对照检查清单评审
4. 全部要求满足后再继续
5. 定稿并保存文档
```

本示例展示用参考文档而非脚本实现的校验循环模式。“校验器”是 STYLE\_GUIDE.md，代理通过阅读和比对来执行检查。

**示例 2：文档编辑流程**（适用于含代码的技能）：

```markdown  theme={null}
## 文档编辑流程

1. 编辑 `word/document.xml`
2. **立即校验**：`python ooxml/scripts/validate.py unpacked_dir/`
3. 校验失败时：
   - 仔细阅读错误信息
   - 在 XML 中修复问题
   - 重新运行校验
4. **只有校验通过后才继续**
5. 重新打包：`python ooxml/scripts/pack.py unpacked_dir/ output.docx`
6. 测试输出文档
```

校验循环可以尽早发现错误。

## 内容准则

### 避免时效性信息

不要包含会随时间过时的信息：

**反面示例：时效性强**（会变成错误内容）：

```markdown  theme={null}
如果在 2025 年 8 月之前执行此操作，使用旧 API。
2025 年 8 月之后，使用新 API。
```

**正面示例**（使用“旧模式”小节）：

```markdown  theme={null}
## 当前方法

使用 v2 API 端点：`api.example.com/v2/messages`

## 旧模式

<details>
<summary>旧版 v1 API（2025-08 弃用）</summary>

v1 API 使用：`api.example.com/v1/messages`

该端点已不再受支持。
</details>
```

旧模式小节提供历史背景，又不会干扰主体内容。

### 使用一致的术语

选定一个术语，并在整个技能中统一使用：

**正面——一致**：

* 始终用 "API endpoint"
* 始终用 "field"
* 始终用 "extract"

**反面——不一致**：

* 混用 "API endpoint"、"URL"、"API route"、"path"
* 混用 "field"、"box"、"element"、"control"
* 混用 "extract"、"pull"、"get"、"retrieve"

一致性有助于代理理解并遵循指令。

## 常见模式

### 模板模式

为输出格式提供模板。严格程度要与需求相匹配。

**严格要求的场景**（如 API 响应或数据格式）：

````markdown  theme={null}
## 报告结构

始终使用以下确切模板结构：

```markdown
# [分析标题]

## 执行摘要
[用一段话概述关键发现]

## 关键发现
- 发现 1 及支撑数据
- 发现 2 及支撑数据
- 发现 3 及支撑数据

## 建议
1. 具体、可执行的建议
2. 具体、可执行的建议
```
````

**灵活指引的场景**（需要因地制宜调整时）：

````markdown  theme={null}
## 报告结构

以下是合理的默认格式，但应根据分析内容自行判断：

```markdown
# [分析标题]

## 执行摘要
[概述]

## 关键发现
[根据发现调整各小节]

## 建议
[结合具体上下文裁剪]
```

根据具体分析类型按需调整各小节。
````

### 示例模式

对于产出质量依赖示例参照的技能，像常规提示词那样提供输入/输出成对示例：

````markdown  theme={null}
## 提交信息格式

参照以下示例生成提交信息：

**示例 1：**
输入：Added user authentication with JWT tokens
输出：
```
feat(auth): implement JWT-based authentication

Add login endpoint and token validation middleware
```

**示例 2：**
输入：Fixed bug where dates displayed incorrectly in reports
输出：
```
fix(reports): correct date formatting in timezone conversion

Use UTC timestamps consistently across report generation
```

**示例 3：**
输入：Updated dependencies and refactored error handling
输出：
```
chore: update dependencies and refactor error handling

- Upgrade lodash to 4.17.21
- Standardize error response format across endpoints
```

遵循以下风格：type(scope)：简短描述，然后是详细说明。
````

相比单纯描述，示例能帮助代理更清楚地理解期望的风格和详细程度。

### 条件工作流模式

引导代理走过各个决策节点：

```markdown  theme={null}
## 文档修改工作流

1. 判断修改类型：

   **创建新内容？** → 遵循下文“创建工作流”
   **编辑已有内容？** → 遵循下文“编辑工作流”

2. 创建工作流：
   - 使用 docx-js 库
   - 从零构建文档
   - 导出为 .docx 格式

3. 编辑工作流：
   - 解包已有文档
   - 直接修改 XML
   - 每次改动后校验
   - 完成后重新打包
```

<Tip>
  如果工作流变得庞大、步骤繁多且复杂，可以考虑把它们拆到独立文件中，并告知代理根据当前任务读取相应文件。
</Tip>

## 评估与迭代

### 先构建评估

**先创建评估，再撰写大量文档。** 这能确保技能解决的是真实问题，而不是为想象中的问题写文档。

**评估驱动开发**：

1. **识别缺口**：不带技能，让代理处理有代表性的任务。记录具体的失败或缺失的上下文
2. **创建评估**：构建三个测试这些缺口的场景
3. **建立基线**：度量不带技能时代理的表现
4. **撰写最小指令**：只创建刚好弥补缺口、通过评估所需的内容
5. **迭代**：执行评估，与基线比较并改进

这种方式确保你解决的是实际问题，而不是预判可能永远不会出现的需求。

**评估结构**：

```json  theme={null}
{
  "skills": ["pdf-processing"],
  "query": "从该 PDF 文件中提取全部文本，并保存到 output.txt",
  "files": ["test-files/document.pdf"],
  "expected_behavior": [
    "使用合适的 PDF 处理库或命令行工具成功读取 PDF 文件",
    "提取文档所有页面的文本内容，不遗漏任何页面",
    "将提取的文本以清晰可读的格式保存到名为 output.txt 的文件中"
  ]
}
```

<Note>
  本示例展示基于数据的评估，配一套简单的测试评分标准。我们目前没有提供运行这些评估的内置方式。用户可以自建评估体系。评估是衡量技能有效性的事实依据。
</Note>

### 与代理一起迭代开发技能

最有效的技能开发过程会让代理自身参与进来。与一个实例（"Agent A"）协作创建技能，供其他实例（"Agent B"）使用。Agent A 帮你设计和打磨指令，Agent B 在真实任务中测试这些指令。之所以可行，是因为底层模型既懂得如何写出有效的代理指令，也清楚代理需要什么信息。

**创建新技能：**

1. **不带技能完成一项任务**：用常规提示词与 Agent A 一起解决一个问题。过程中你会自然地提供上下文、解释偏好、分享流程性知识。留意哪些信息是你反复提供的。

2. **识别可复用模式**：任务完成后，找出你提供过的、对未来类似任务有用的上下文。

   **示例**：如果完成过一次 BigQuery 分析，你可能提供了表名、字段定义、过滤规则（如 "always exclude test accounts"）以及常见查询模式。

3. **请 Agent A 创建技能**："Create a Skill that captures this BigQuery analysis pattern we just used. Include the table schemas, naming conventions, and the rule about filtering test accounts."

   <Tip>
     现代代理原生理解技能的格式和结构。你不需要特殊的系统提示词，也不需要一个“编写技能”的技能来协助创建技能。只需让代理创建技能，它就会生成结构正确、frontmatter 与正文齐全的 SKILL.md 内容。
   </Tip>

4. **评审简洁性**：检查 Agent A 是否加入了不必要的解释。可以要求："Remove the explanation about what win rate means - the agent already knows that."

5. **改进信息架构**：请 Agent A 更有效地组织内容。例如："Organize this so the table schema is in a separate reference file. We might add more tables later."

6. **在类似任务上测试**：把技能交给 Agent B（加载了技能的新实例）用于相关用例。观察 Agent B 是否能找到正确信息、正确应用规则并成功完成任务。

7. **根据观察迭代**：如果 Agent B 吃力或遗漏了内容，带着具体情况回到 Agent A："When the agent used this Skill, it forgot to filter by date for Q4. Should we add a section about date filtering patterns?"

**改进已有技能：**

改进技能时沿用同一套分层模式。在以下环节之间交替：

* **与 Agent A 协作**（帮助打磨技能的专家）
* **用 Agent B 测试**（使用技能执行真实工作的代理）
* **观察 Agent B 的行为**，并把发现带回 Agent A

1. **在真实工作流中使用技能**：交给 Agent B（已加载技能）真实任务，而不是测试场景

2. **观察 Agent B 的行为**：记录它在何处吃力、何处成功，或做出了意外选择

   **观察示例**："When I asked Agent B for a regional sales report, it wrote the query but forgot to filter out test accounts, even though the Skill mentions this rule."

3. **回到 Agent A 寻求改进**：分享当前 SKILL.md，描述观察到的情况。询问："I noticed Agent B forgot to filter test accounts when I asked for a regional report. The Skill mentions filtering, but maybe it's not prominent enough?"

4. **评审 Agent A 的建议**：Agent A 可能建议重新组织内容以突出规则，使用更强的措辞（如 "MUST filter" 代替 "always filter"），或重构工作流小节。

5. **应用并测试改动**：按 Agent A 的改进更新技能，再用 Agent B 在类似请求上重新测试

6. **根据使用情况重复**：遇到新场景时持续这个观察—打磨—测试循环。每一轮迭代都基于代理的真实行为而非假设来改进技能。

**收集团队反馈：**

1. 把技能分享给同事，观察他们的使用情况
2. 询问：技能是否在预期时被触发？指令是否清晰？还缺什么？
3. 吸收反馈，弥补自身使用模式中的盲区

**这种方式为何有效**：Agent A 理解代理需求，你提供领域专长，Agent B 通过真实使用暴露缺口，迭代改进则基于观察到的行为而非假设来完善技能。

### 观察代理如何浏览技能

迭代技能时，留意代理在实践中实际如何使用它们。注意以下迹象：

* **意外的探索路径**：代理是否以你未曾预料的顺序读取文件？这可能说明你的结构并不像设想的那样直观
* **错过的关联**：代理是否没有顺着引用找到重要文件？你的链接可能需要更明确或更突出
* **过度依赖某些小节**：如果代理反复读取同一文件，考虑该内容是否应放进主 SKILL.md
* **被忽略的内容**：如果代理从不访问某个打包文件，它可能是不必要的，或在主指令中提示不足

基于这些观察而非假设进行迭代。技能元数据中的 'name' 和 'description' 尤为关键。代理判断是否针对当前任务触发技能时，依赖这两项内容。务必让它们清楚说明技能做什么、何时使用。

## 应避免的反模式

### 避免 Windows 风格路径

即使在 Windows 上，文件路径也始终使用正斜杠：

* ✓ **正面**：`scripts/helper.py`、`reference/guide.md`
* ✗ **避免**：`scripts\helper.py`、`reference\guide.md`

Unix 风格路径跨所有平台可用，而 Windows 风格路径会在 Unix 系统上引发错误。

### 避免给出过多选项

除非必要，不要罗列多种做法：

````markdown  theme={null}
**反面示例：选择过多**（令人困惑）：
"You can use pypdf, or pdfplumber, or PyMuPDF, or pdf2image, or..."

**正面示例：给出默认方案**（保留兜底退路）：
"使用 pdfplumber 提取文本：
```python
import pdfplumber
```

对于需要 OCR 的扫描版 PDF，改用 pdf2image 搭配 pytesseract。"
````

## 进阶：含可执行代码的技能

以下小节聚焦包含可执行脚本的技能。如果你的技能只使用 markdown 指令，可跳至 [高效技能检查清单](#checklist-for-effective-skills)。

### 自己解决，不要甩给代理

为技能编写脚本时，要自行处理错误情况，而不是把问题甩给代理。

**正面示例：显式处理错误**：

```python  theme={null}
def process_file(path):
    """处理文件，文件不存在时创建它。"""
    try:
        with open(path) as f:
            return f.read()
    except FileNotFoundError:
        # 用默认内容创建文件，而不是报错退出
        print(f"File {path} not found, creating default")
        with open(path, 'w') as f:
            f.write('')
        return ''
    except PermissionError:
        # 提供替代方案，而不是报错退出
        print(f"Cannot access {path}, using default")
        return ''
```

**反面示例：甩给代理**：

```python  theme={null}
def process_file(path):
    # 直接报错，让代理自己想办法
    return open(path).read()
```

配置参数同样应有依据、有说明，避免“巫术常量”（Ousterhout 定律）。如果你都不知道正确取值，代理又如何确定？

**正面示例：自带说明**：

```python  theme={null}
# HTTP 请求通常在 30 秒内完成
# 较长超时以应对缓慢连接
REQUEST_TIMEOUT = 30

# 三次重试在可靠性与速度之间取得平衡
# 多数间歇性故障在第二次重试时即可解决
MAX_RETRIES = 3
```

**反面示例：魔术数字**：

```python  theme={null}
TIMEOUT = 47  # 为什么是 47？
RETRIES = 5   # 为什么是 5？
```

### 提供实用脚本

即使代理能够自己编写脚本，预先做好的脚本仍有优势：

**实用脚本的优势**：

* 比生成的代码更可靠
* 节省 token（无需把代码纳入上下文）
* 节省时间（无需生成代码）
* 确保多次使用之间的一致性

<img src="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=4bbc45f2c2e0bee9f2f0d5da669bad00" alt="Bundling executable scripts alongside instruction files" data-og-width="2048" width="2048" data-og-height="1154" height="1154" data-path="images/agent-skills-executable-scripts.png" data-optimize="true" data-opv="3" srcset="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?w=280&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=9a04e6535a8467bfeea492e517de389f 280w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?w=560&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=e49333ad90141af17c0d7651cca7216b 560w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?w=840&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=954265a5df52223d6572b6214168c428 840w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?w=1100&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=2ff7a2d8f2a83ee8af132b29f10150fd 1100w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?w=1650&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=48ab96245e04077f4d15e9170e081cfb 1650w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?w=2500&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=0301a6c8b3ee879497cc5b5483177c90 2500w" />

上图展示可执行脚本如何与指令文件配合工作。指令文件（forms.md）引用脚本，代理无需把脚本内容加载进上下文即可执行。

**重要区分**：在指令中明确代理应当：

* **执行脚本**（最常见）："Run `analyze_form.py` to extract fields"
* **作为参考阅读**（用于复杂逻辑）："See `analyze_form.py` for the field extraction algorithm"

对于大多数实用脚本，优先采用执行方式，因为它更可靠、更高效。脚本执行的工作原理详见下文 [运行环境](#runtime-environment) 小节。

**示例**：

````markdown  theme={null}
## 实用脚本

**analyze_form.py**：从 PDF 提取全部表单字段

```bash
python scripts/analyze_form.py input.pdf > fields.json
```

输出格式：
```json
{
  "field_name": {"type": "text", "x": 100, "y": 200},
  "signature": {"type": "sig", "x": 150, "y": 500}
}
```

**validate_boxes.py**：检查边界框是否重叠

```bash
python scripts/validate_boxes.py fields.json
# 返回："OK" 或列出冲突项
```

**fill_form.py**：将字段值填入 PDF

```bash
python scripts/fill_form.py input.pdf fields.json output.pdf
```
````

### 借助视觉分析

当输入可以渲染为图像时，让代理分析这些图像：

````markdown  theme={null}
## 表单版式分析

1. 将 PDF 转换为图像：
   ```bash
   python scripts/pdf_to_images.py form.pdf
   ```

2. 分析每一页图像，识别表单字段
3. 代理可以从视觉上看到字段位置和类型
````

<Note>
  本示例中，`pdf_to_images.py` 脚本需要你自己编写。
</Note>

代理的视觉能力有助于理解版式和结构。

### 创建可验证的中间产物

代理执行复杂、开放式任务时可能出错。“计划—校验—执行”模式通过让代理先以结构化格式创建计划，再用脚本校验计划，然后才执行，从而尽早发现错误。

**示例**：设想让代理根据电子表格更新 PDF 中的 50 个表单字段。缺少校验时，它可能引用不存在的字段、生成相互冲突的值、遗漏必填字段，或错误地应用更新。

**解决方案**：沿用上述工作流模式（PDF 表单填写），但增加一个中间文件 `changes.json`，在应用改动前先校验它。工作流变为：分析 → **创建计划文件** → **校验计划** → 执行 → 核验。

**该模式为何有效：**

* **尽早发现错误**：在校验阶段、改动应用之前找出问题
* **机器可验证**：脚本提供客观核验
* **计划可回退**：代理可以在不改动原始内容的前提下迭代计划
* **调试清晰**：错误信息指向具体问题

**适用场景**：批量操作、破坏性改动、复杂校验规则、高风险操作。

**实现提示**：校验脚本要输出详尽的具体错误信息，如 "Field 'signature\_date' not found. Available fields: customer\_name, order\_total, signature\_date\_signed"，帮助代理修复问题。

### 包依赖

技能在代码执行环境中运行，各平台存在特定限制：

* **claude.ai**：可以从 npm 和 PyPI 安装包，并从 GitHub 仓库拉取
* **Anthropic API**：无网络访问，也不能在运行时安装包

在 SKILL.md 中列出所需包，并对照 [code execution tool documentation](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool) 确认它们可用。

### 运行环境

技能运行在具备文件系统访问、bash 命令和代码执行能力的代码执行环境中。该架构的概念说明参见概览文档中的 [The Skills architecture](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#the-skills-architecture)。

**这对编写工作的影响：**

**代理如何访问技能：**

1. **元数据预加载**：启动时，所有技能 YAML frontmatter 中的 name 和 description 被载入系统提示词
2. **文件按需读取**：代理在需要时使用文件读取工具从文件系统访问 SKILL.md 及其他文件
3. **脚本高效执行**：实用脚本可通过 bash 执行，无需把全部内容加载进上下文。只有脚本输出消耗 token
4. **大文件不占用上下文**：参考文件、数据或文档在真正被读取之前不消耗上下文 token

* **文件路径很重要**：代理像浏览文件系统一样浏览你的技能目录。使用正斜杠（`reference/guide.md`），不要用反斜杠
* **文件名要有描述性**：使用能表明内容的名称：`form_validation_rules.md`，而不是 `doc2.md`
* **按便于发现的方式组织**：按领域或功能组织目录
  * 正面：`reference/finance.md`、`reference/sales.md`
  * 反面：`docs/file1.md`、`docs/file2.md`
* **打包全面资源**：纳入完整 API 文档、大量示例、大型数据集；在访问之前不占用上下文
* **确定性操作优先用脚本**：编写 `validate_form.py`，而不是让代理生成校验代码
* **明确执行意图**：
  * "Run `analyze_form.py` to extract fields"（执行）
  * "See `analyze_form.py` for the extraction algorithm"（作为参考阅读）
* **测试文件访问方式**：用真实请求验证代理能够浏览你的目录结构

**示例：**

```
bigquery-skill/
├── SKILL.md（概览，指向参考文件）
└── reference/
    ├── finance.md（收入指标）
    ├── sales.md（管线数据）
    └── product.md（用量分析）
```

用户询问收入时，代理读取 SKILL.md，看到指向 `reference/finance.md` 的引用，再调用 bash 只读取该文件。sales.md 和 product.md 仍留在文件系统中，在被需要之前消耗零上下文 token。正是这种基于文件系统的模型实现了渐进式披露：代理可以浏览并选择性加载每个任务恰好需要的内容。

技术架构的完整细节参见 Skills 概览文档中的 [How Skills work](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#how-skills-work)。

### MCP 工具引用

如果技能使用 MCP（Model Context Protocol，模型上下文协议）工具，务必使用全限定工具名，避免出现 "tool not found" 错误。

**格式**：`ServerName:tool_name`

**示例**：

```markdown  theme={null}
使用 BigQuery:bigquery_schema 工具检索表结构。
使用 GitHub:create_issue 工具创建议题。
```

其中：

* `BigQuery` 和 `GitHub` 是 MCP 服务器名称
* `bigquery_schema` 和 `create_issue` 是这些服务器内的工具名

缺少服务器前缀时，代理可能找不到工具，尤其是在存在多个 MCP 服务器的情况下。

### 不要假定工具已安装

不要假定包已经可用：

````markdown  theme={null}
**反面示例：假定已安装**：
"Use the pdf library to process the file."

**正面示例：明确依赖**：
"安装所需包：`pip install pypdf`

然后使用它：
```python
from pypdf import PdfReader
reader = PdfReader("file.pdf")
```"
````

## 技术说明

### YAML frontmatter 要求

SKILL.md frontmatter 需要 `name`（最多 64 个字符）和 `description`（最多 1024 个字符）字段。完整结构细节参见 [Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#skill-structure)。

### Token 预算

为获得最佳性能，SKILL.md 正文控制在 500 行以内。内容超过该限制时，使用前文所述的渐进式披露模式拆分到独立文件。架构细节参见 [Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#how-skills-work)。

## 高效技能检查清单

分享技能之前，核验以下各项：

### 核心质量

* [ ] 描述具体明确，包含关键术语
* [ ] 描述同时说明技能做什么、何时使用
* [ ] SKILL.md 正文在 500 行以内
* [ ] 额外细节放在独立文件中（如有需要）
* [ ] 不含时效性信息（或已放入“旧模式”小节）
* [ ] 术语前后一致
* [ ] 示例具体，而非抽象
* [ ] 文件引用为一层深度
* [ ] 渐进式披露使用得当
* [ ] 工作流步骤清晰

### 代码与脚本

* [ ] 脚本自行解决问题，而非甩给代理
* [ ] 错误处理显式且有帮助
* [ ] 没有“巫术常量”（所有取值均有依据）
* [ ] 所需包已在指令中列出，并确认可用
* [ ] 脚本有清晰的说明文档
* [ ] 无 Windows 风格路径（全部使用正斜杠）
* [ ] 关键操作设有校验/核验步骤
* [ ] 质量关键任务包含反馈循环

### 测试

* [ ] 至少创建了三个评估
* [ ] 已用 Haiku、Sonnet、Opus 测试
* [ ] 已在真实使用场景中测试
* [ ] 已吸收团队反馈（如适用）

## 后续步骤

<CardGroup cols={2}>
  <Card title="开始使用 Agent Skills" icon="rocket" href="https://platform.claude.com/docs/en/agents-and-tools/agent-skills/quickstart">
    创建你的第一个技能
  </Card>

  <Card title="在 Claude Code 中使用技能" icon="terminal" href="https://code.claude.com/docs/en/skills">
    在 Claude Code 中创建和管理技能
  </Card>

  <Card title="通过 API 使用技能" icon="code" href="https://platform.claude.com/docs/en/build-with-claude/skills-guide">
    以编程方式上传和使用技能
  </Card>
</CardGroup>
