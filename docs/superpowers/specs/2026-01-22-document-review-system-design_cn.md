# 文档审查系统设计

## 概述

为 superpowers 工作流新增两个审查阶段：

1. **规格文档审查**——头脑风暴之后、撰写计划之前
2. **计划文档审查**——撰写计划之后、实现之前

两者都沿用实现审查所用的迭代循环模式。

## 规格文档审查者

**目的：** 验证规格完整、一致，可进入实现规划阶段。

**位置：** `skills/brainstorming/spec-document-reviewer-prompt.md`

**检查项：**

| 类别 | 检查内容 |
|----------|------------------|
| 完整性 | TODO、占位符、“TBD”、不完整小节 |
| 覆盖度 | 缺失的错误处理、边界情况、集成点 |
| 一致性 | 内部矛盾、相互冲突的需求 |
| 清晰度 | 含糊不清的需求 |
| YAGNI | 未被要求的功能、过度设计 |

**输出格式：**
```
## Spec Review

**Status:** Approved | Issues Found

**Issues (if any):**
- [Section X]: [issue] - [why it matters]

**Recommendations (advisory):**
- [suggestions that don't block approval]
```

**审查循环：** 发现问题 → 头脑风暴代理修复 → 重新审查 → 重复直至通过。

**分派机制：** 使用 Task 工具，`subagent_type: general-purpose`。审查者提示模板提供完整提示词。头脑风暴技能的主控代理分派审查者。

## 计划文档审查者

**目的：** 验证计划完整、与规格匹配、任务分解合理。

**位置：** `skills/writing-plans/plan-document-reviewer-prompt.md`

**检查项：**

| 类别 | 检查内容 |
|----------|------------------|
| 完整性 | TODO、占位符、不完整任务 |
| 规格对齐 | 计划覆盖规格需求，无范围蔓延 |
| 任务分解 | 任务原子、边界清晰 |
| 任务语法 | 任务和步骤上的复选框语法 |
| 分块大小 | 每块不超过 1000 行 |

**块定义：** 块是计划文档内任务的逻辑分组，以 `## Chunk N: <name>` 标题分隔。writing-plans 技能按逻辑阶段划分这些边界（如“基础”、“核心功能”、“集成”）。每个块应自包含，可独立审查。

**规格对齐验证：** 审查者同时收到：
1. 计划文档（或当前块）
2. 规格文档路径，供参考

审查者阅读两者并对比需求覆盖情况。

**输出格式：** 与规格审查者相同，但范围限于当前块。

**审查流程（逐块）：**
1. writing-plans 创建第 N 块
2. 主控代理分派计划文档审查者，附上第 N 块内容和规格路径
3. 审查者阅读块和规格，返回结论
4. 若有问题：writing-plans 代理修复第 N 块，回到步骤 2
5. 若通过：进入第 N+1 块
6. 重复直至所有块通过

**分派机制：** 与规格审查者相同——Task 工具，`subagent_type: general-purpose`。

## 更新后的工作流

```
brainstorming -> spec -> SPEC REVIEW LOOP -> writing-plans -> plan -> PLAN REVIEW LOOP -> implementation
```

**规格审查循环：**
1. 规格完成
2. 分派审查者
3. 若有问题：修复 → 回到步骤 2
4. 若通过：继续

**计划审查循环：**
1. 第 N 块完成
2. 分派审查者审查第 N 块
3. 若有问题：修复 → 回到步骤 2
4. 若通过：下一块或进入实现

## Markdown 任务语法

任务和步骤使用复选框语法：

```markdown
- [ ] ### Task 1: Name

- [ ] **Step 1:** Description
  - File: path
  - Command: cmd
```

## 错误处理

**审查循环终止：**
- 无硬性迭代上限——循环持续到审查者通过为止
- 若循环超过 5 次迭代，主控代理应上报给人类寻求指引
- 人类可选择：继续迭代、带已知问题通过、或中止

**分歧处理：**
- 审查者仅提供建议——标记问题但不阻断
- 若代理认为审查者反馈不正确，应在修复中说明原因
- 同一问题分歧持续 3 次迭代后，上报人类

**审查者输出格式错误：**
- 主控代理应校验审查者输出含必需字段（Status、Issues（如适用））
- 若格式错误，附带预期格式说明重新分派审查者
- 连续 2 次格式错误响应后，上报人类

## 待改动文件

**新建文件：**
- `skills/brainstorming/spec-document-reviewer-prompt.md`
- `skills/writing-plans/plan-document-reviewer-prompt.md`

**修改文件：**
- `skills/brainstorming/SKILL.md`——规格写完后加入审查循环
- `skills/writing-plans/SKILL.md`——加入逐块审查循环，更新任务语法示例
