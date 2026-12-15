---
name: dispatching-parallel-agents
description: "面对两个及以上互不共享状态、也无先后依赖、可并行处理的独立任务时使用。"
---

# 分派并行子代理

## 概述

你将任务分派给具备隔离上下文的专门子代理。通过精心拟定其指令与上下文，确保它们保持聚焦并完成任务。它们绝不应继承你当前会话的上下文或历史——你只构建它们所需的内容。这也能保留你自己的上下文，用于协调工作。

当存在多个互不相关的失败（不同测试文件、不同子系统、不同缺陷）时，逐一排查会浪费时间。每项排查相互独立，可以并行进行。

**核心原则：** 每个独立问题域分派一个子代理，让它们并发工作。

## 适用场景

```dot
digraph when_to_use {
    "Multiple failures?" [shape=diamond];
    "Are they independent?" [shape=diamond];
    "Single agent investigates all" [shape=box];
    "One agent per problem domain" [shape=box];
    "Can they work in parallel?" [shape=diamond];
    "Sequential agents" [shape=box];
    "Parallel dispatch" [shape=box];

    "Multiple failures?" -> "Are they independent?" [label="yes"];
    "Are they independent?" -> "Single agent investigates all" [label="no - related"];
    "Are they independent?" -> "Can they work in parallel?" [label="yes"];
    "Can they work in parallel?" -> "Parallel dispatch" [label="yes"];
    "Can they work in parallel?" -> "Sequential agents" [label="no - shared state"];
}
```

**适用情形：**
- 3 个以上测试文件失败，且根因各不相同
- 多个子系统各自独立出问题
- 理解每个问题都不需要其他问题的上下文
- 各项排查之间无共享状态

**不适用情形：**
- 失败相互关联（修复一个可能顺带修复其他）
- 需要理解完整系统状态
- 子代理之间会相互干扰

## 模式

### 1. 识别独立域

按出问题的部分归类失败：
- 文件 A 测试：工具批准流程
- 文件 B 测试：批量完成行为
- 文件 C 测试：中止功能

每个域相互独立——修复工具批准问题不会影响中止测试。

### 2. 拟定聚焦的子代理任务

每个子代理获得：
- **明确范围：** 一个测试文件或一个子系统
- **清晰目标：** 使这些测试通过
- **约束：** 不改动其他代码
- **预期产出：** 所发现与修复内容的摘要

### 3. 并行分派

在同一条回复中发出全部三个子代理分派——它们并行运行：

```text
Subagent (general-purpose): "Fix agent-tool-abort.test.ts failures"
Subagent (general-purpose): "Fix batch-completion-behavior.test.ts failures"
Subagent (general-purpose): "Fix tool-approval-race-conditions.test.ts failures"
# 三个子代理并发运行。
```

一条回复中的多个分派调用 = 并行执行；每条回复一个 = 串行。

### 4. 评审与集成

子代理返回后：
- 阅读每份摘要
- 核实修复之间无冲突
- 运行完整测试套件
- 集成全部改动

## 子代理提示词结构

好的子代理提示词具备：
1. **聚焦** —— 一个明确的问题域
2. **自包含** —— 包含理解问题所需的全部上下文
3. **产出明确** —— 子代理应返回什么

```markdown
修复 src/agents/agent-tool-abort.test.ts 中 3 个失败的测试：

1. "should abort tool with partial output capture" —— 期望消息中包含 'interrupted at'
2. "should handle mixed completed and aborted tools" —— 快速工具被中止而非完成
3. "should properly track pendingToolCount" —— 期望 3 个结果，实际得到 0 个

这些是时序/竞态条件问题。你的任务：

1. 阅读测试文件，理解每个测试验证什么
2. 识别根因——是时序问题还是真实缺陷？
3. 通过以下方式修复：
   - 用基于事件的等待替换随意设置的超时
   - 若发现中止实现中的缺陷，予以修复
   - 若测试的行为已发生变化，调整测试预期

不要只是加大超时——找到真正的问题。

返回：所发现问题与所做修复的摘要。
```

## 常见错误

**❌ 范围过宽：** "Fix all the tests" —— 子代理会迷失
**✅ 范围具体：** "Fix agent-tool-abort.test.ts" —— 范围聚焦

**❌ 缺少上下文：** "Fix the race condition" —— 子代理不知从何入手
**✅ 提供上下文：** 粘贴错误信息与测试名称

**❌ 缺少约束：** 子代理可能重构全部代码
**✅ 明确约束：** "Do NOT change production code" 或 "Fix tests only"

**❌ 产出模糊：** "Fix it" —— 你无从知道改了什么
**✅ 产出明确：** "Return summary of root cause and changes"

## 何时不应使用

**关联失败：** 修复一个可能顺带修复其他——先一并排查
**需要完整上下文：** 理解问题必须查看整个系统
**探索性调试：** 尚不清楚哪里出了问题
**共享状态：** 子代理会相互干扰（编辑同一文件、使用同一资源）

## 会话中的真实示例

**场景：** 大规模重构后，3 个文件中共 6 个测试失败

**失败项：**
- agent-tool-abort.test.ts：3 个失败（时序问题）
- batch-completion-behavior.test.ts：2 个失败（工具未执行）
- tool-approval-race-conditions.test.ts：1 个失败（执行计数 = 0）

**决策：** 各域相互独立——中止逻辑、批量完成、竞态条件三者分开

**分派：**
```
Agent 1 → Fix agent-tool-abort.test.ts
Agent 2 → Fix batch-completion-behavior.test.ts
Agent 3 → Fix tool-approval-race-conditions.test.ts
```

**结果：**
- 子代理 1：用基于事件的等待替换超时
- 子代理 2：修复事件结构缺陷（threadId 位置错误）
- 子代理 3：增加对异步工具执行完成的等待

**集成：** 各项修复相互独立、无冲突，完整测试套件全部通过

## 验证

子代理返回后：
1. **评审每份摘要** —— 理解改动内容
2. **检查冲突** —— 子代理是否编辑了同一代码
3. **运行完整套件** —— 验证所有修复协同生效
4. **抽查** —— 子代理可能犯系统性错误
