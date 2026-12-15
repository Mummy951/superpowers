---
name: requesting-code-review
description: 完成任务、实现重大功能或合并之前使用，用于核验工作是否满足要求。
---

# 请求代码评审

分派一个代码评审者子代理，在问题扩散之前捕捉它们。评审者获得为评估精心准备的上下文——绝不是你的会话历史。

**核心原则：** 尽早评审，经常评审。

## 何时请求评审

**强制：**
- 子代理驱动开发中每个任务完成后
- 完成重大功能后
- 合并到 main 之前

**可选但有价值：**
- 卡住时（获得新视角）
- 重构之前（基线检查）
- 修复复杂缺陷后

## 如何请求

**1. 获取 git SHA：**
```bash
BASE_SHA=$(git rev-parse HEAD~1)  # 或：git merge-base origin/main HEAD
HEAD_SHA=$(git rev-parse HEAD)
```

**2. 分派代码评审者子代理：**

分派一个 `general-purpose` 子代理，填写 [code-reviewer.md](code-reviewer.md) 中的模板

**占位符：**
- `{DESCRIPTION}` — 你所构建内容的简要摘要
- `{PLAN_OR_REQUIREMENTS}` — 它应当实现的内容
- `{BASE_SHA}` — 起始提交
- `{HEAD_SHA}` — 结束提交

**3. 根据反馈采取行动：**
- 立即修复 Critical 问题
- 继续之前修复 Important 问题
- 记录 Minor 问题，留待后续处理
- 评审者有误时提出反驳（附理由）

## 示例

```
[Just completed Task 2: Add verification function]

You: Let me request code review before proceeding.

BASE_SHA=$(git log --oneline | grep "Task 1" | head -1 | cut -d' ' -f1)
HEAD_SHA=$(git rev-parse HEAD)

[Dispatch code reviewer subagent]
  DESCRIPTION: Added verifyIndex() and repairIndex() with 4 issue types
  PLAN_OR_REQUIREMENTS: Task 2 from docs/superpowers/plans/deployment-plan.md
  BASE_SHA: a7981ec
  HEAD_SHA: 3df7661

[Subagent returns]:
  Strengths: Clean architecture, real tests
  Issues:
    Important: Missing progress indicators
    Minor: Magic number (100) for reporting interval
  Assessment: Ready to proceed

You: [Fix progress indicators]
[Continue to Task 3]
```

## 常见借口

| 借口 | 实际情况 |
|--------|---------|
| "I'll just review the diff myself instead of dispatching a reviewer" | 你是协调者——内联评审差异会烧掉你继续推进工作所需的上下文窗口。分派评审者子代理：差异和评估都留在它的上下文中，只有发现项返回给你。 |
| "The reviewer needs my whole session history to understand the change" | 交给它精心准备的上下文，绝不要给会话历史。这样评审者聚焦于工作产物，而不是你的思考过程。 |

## 危险信号

**绝不：**
- 因"很简单"而跳过评审
- 忽略 Critical 问题
- 带着未修复的 Important 问题继续推进
- 与合理的技术反馈争执

**评审者有误时：**
- 用技术理由提出反驳
- 展示证明其可行的代码/测试
- 请求澄清

模板见：[code-reviewer.md](code-reviewer.md)
