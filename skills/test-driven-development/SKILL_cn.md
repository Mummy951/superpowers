---
name: test-driven-development
description: 实现任何功能或缺陷修复时使用，用于编写实现代码之前。
---

# 测试驱动开发（TDD）

## 概览

先写测试，看它失败，再写最少的代码让它通过。

**核心原则：** 若没有亲眼看到测试失败，你就无法确定它测的是正确的东西。

**违反规则的字面规定，就是违背规则的精神。**

## 适用时机

**始终适用：**
- 新功能
- 缺陷修复
- 重构
- 行为变更

**例外（需询问你的人类伙伴）：**
- 一次性原型
- 生成的代码
- 配置文件

想着"就这一次跳过 TDD"？停下。那是自我合理化。

## 铁律

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

先写了实现代码再补测试？删掉重来。

**没有例外：**
- 不要把它留作"参考"
- 不要在写测试时"改造"它
- 不要看它
- 删除就是删除

从测试出发重新实现。到此为止。

## 红-绿-重构

```dot
digraph tdd_cycle {
    rankdir=LR;
    red [label="RED\nWrite failing test", shape=box, style=filled, fillcolor="#ffcccc"];
    verify_red [label="Verify fails\ncorrectly", shape=diamond];
    green [label="GREEN\nMinimal code", shape=box, style=filled, fillcolor="#ccffcc"];
    verify_green [label="Verify passes\nAll green", shape=diamond];
    refactor [label="REFACTOR\nClean up", shape=box, style=filled, fillcolor="#ccccff"];
    next [label="Next", shape=ellipse];

    red -> verify_red;
    verify_red -> green [label="yes"];
    verify_red -> red [label="wrong\nfailure"];
    green -> verify_green;
    verify_green -> refactor [label="yes"];
    verify_green -> green [label="no"];
    refactor -> verify_green [label="stay\ngreen"];
    verify_green -> next;
    next -> red;
}
```

### 红——编写失败测试

编写一个最小测试，说明应当发生什么。

<Good>
```typescript
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```
命名清晰，测试真实行为，只覆盖一件事
</Good>

<Bad>
```typescript
test('retry works', async () => {
  const mock = jest.fn()
    .mockRejectedValueOnce(new Error())
    .mockRejectedValueOnce(new Error())
    .mockResolvedValueOnce('success');
  await retryOperation(mock);
  expect(mock).toHaveBeenCalledTimes(3);
});
```
命名含糊，测的是 mock 而非代码
</Bad>

**要求：**
- 一个行为
- 命名清晰
- 真实代码（除非万不得已，不用 mock）

### 验证红——观察它失败

**必须执行。不得跳过。**

```bash
npm test path/to/test.test.ts
```

确认：
- 测试失败（而非报错）
- 失败信息符合预期
- 因功能缺失而失败（而非拼写错误）

**测试通过了？** 你测的是既有行为。修改测试。

**测试报错？** 修复错误，重新运行，直到它正确失败。

### 绿——最少代码

编写最简单的代码让测试通过。

<Good>
```typescript
async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
  for (let i = 0; i < 3; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === 2) throw e;
    }
  }
  throw new Error('unreachable');
}
```
刚好够通过
</Good>

<Bad>
```typescript
async function retryOperation<T>(
  fn: () => Promise<T>,
  options?: {
    maxRetries?: number;
    backoff?: 'linear' | 'exponential';
    onRetry?: (attempt: number) => void;
  }
): Promise<T> {
  // YAGNI
}
```
过度设计
</Bad>

不要超出测试范围添加功能、重构其他代码或做"改进"。

### 验证绿——观察它通过

**必须执行。**

```bash
npm test path/to/test.test.ts
```

确认：
- 测试通过
- 其他测试仍然通过
- 输出干净（无错误、无警告）

**测试失败？** 修改代码，不要改测试。

**其他测试失败？** 立即修复。

**"其他测试"指项目测试套件，而不只是你这个文件。**
 你写的测试单次跑绿，不等于整套套件跑绿。
在宣布改动完成之前，
即使任务只点名了一个测试文件，
也要运行项目的测试命令（直接 `pytest`、
`npm test`、`cargo test`
——视仓库所用而定）。
任务中的范围说明约束的是交付物，
而不是你的验证范围。那次运行暴露的任何失败——包括不是你引入的——都要在报告中按名称列出；看到红色测试滚动过去却未提及，属于以遗漏方式伪造报告。

### 重构——清理

仅在转绿之后：
- 消除重复
- 改进命名
- 提取辅助函数

保持测试通过，不添加行为。

### 重复

为下一个功能编写下一个失败测试。

## 好测试

| 质量 | 好 | 差 |
|---------|------|-----|
| **最小化** | 只覆盖一件事。命名中出现 "and"？拆开。 | `test('validates email and domain and whitespace')` |
| **清晰** | 命名描述行为 | `test('test1')` |
| **体现意图** | 展示期望的 API | 掩盖代码应当做什么 |

编写或修改任何测试时，阅读 [writing-good-tests.md](writing-good-tests.md)，了解保持测试可信的规则：
- 在编写测试之前，先想好会让该测试失败的生产改动是什么
- 断言真实行为，绝不断言 mock 行为
- 仅测试使用的代码放在测试工具中，不要进入生产类
- mock 某个依赖之前，先弄清它的副作用

## 常见的自我合理化

| 借口 | 事实 |
|--------|---------|
| "Too simple to test" | 简单代码也会出错。测试只需 30 秒。 |
| "I'll test after" | 事后补写的测试立刻通过——证明不了任何东西。它们可能测错了对象，把实现当成行为来测，或漏掉你忘记的边界情况。你从未见过它失败，因此从未证明它能抓住缺陷。测试先行才能逼出那次失败。 |
| "Tests after achieve same goals (spirit not ritual)" | 事后测试回答"这段代码在做什么"；先行测试回答"这段代码应当做什么"。事后写出的测试会被你已经写好的代码带偏——你验证的是自己记得的情况，而非本该发现的情况。覆盖率有了，却没有证明测试有效。 |
| "Already manually tested" | 手工测试是临时性的：没有记录覆盖了什么，代码变更后无法重跑，压力下容易遗漏情况。"我试过的时候是好的" ≠ 覆盖全面。自动化测试每次都以相同方式运行。 |
| "Deleting X hours is wasteful" | 沉没成本谬误——那几个小时无论如何已经花掉。真正的选择是：用 TDD 重写（高信心），还是保留原代码事后补测试（低信心，很可能有缺陷）。保留不可信的代码才是浪费。 |
| "Keep as reference, write tests first" | 你会忍不住改造它。那就变成了事后测试。删除就是删除。 |
| "Need to explore first" | 可以。探索产物丢弃，再从 TDD 开始。 |
| "Test hard = design unclear" | 倾听测试的声音。难测即难用。 |
| "TDD will slow me down" | TDD 正是务实之路：提交前抓住缺陷、防止回归，让你放心重构。"务实"的捷径意味着在生产环境调试——更慢，而不是更快。 |
| "Manual test faster" | 手工测试证明不了边界情况。每次改动你都要重测。 |
| "Existing code has no tests" | 你正在改进它。为既有代码补充测试。 |

## 危险信号——停下并重头开始

- 先写实现后写测试
- 实现之后再补测试
- 测试立刻通过
- 说不清测试为何失败
- "以后"再补测试
- 为"就这一次"找借口
- "I already manually tested it"
- "Tests after achieve the same purpose"
- "It's about spirit not ritual"
- "Keep as reference" 或 "adapt existing code"
- "Already spent X hours, deleting is wasteful"
- "TDD is dogmatic, I'm being pragmatic"
- "This is different because..."

**以上所有情形都意味着：删除代码，用 TDD 重头开始。**

## 实例：缺陷修复

**缺陷：** 接受了空邮箱

**红**
```typescript
test('rejects empty email', async () => {
  const result = await submitForm({ email: '' });
  expect(result.error).toBe('Email required');
});
```

**验证红**
```bash
$ npm test
FAIL: expected 'Email required', got undefined
```

**绿**
```typescript
function submitForm(data: FormData) {
  if (!data.email?.trim()) {
    return { error: 'Email required' };
  }
  // ...
}
```

**验证绿**
```bash
$ npm test
PASS
```

**重构**
如有需要，提取多字段共用的校验逻辑。

## 验证检查清单

在标记工作完成之前：

- [ ] 每个新函数/方法都有测试
- [ ] 实现前见过每个测试失败
- [ ] 每个测试都因预期原因失败（功能缺失，而非拼写错误）
- [ ] 为通过每个测试只写了最少代码
- [ ] 全部测试通过
- [ ] 输出干净（无错误、无警告）
- [ ] 测试使用真实代码（除非万不得已，不用 mock）
- [ ] 边界情况与错误已覆盖

无法全部勾选？说明你跳过了 TDD。重头开始。

## 受阻时

| 问题 | 解决办法 |
|---------|----------|
| 不知道怎么测试 | 写出期望的 API。先写断言。询问你的人类伙伴。 |
| 测试过于复杂 | 设计过于复杂。简化接口。 |
| 不得不 mock 一切 | 代码耦合过重。使用依赖注入。 |
| 测试初始化过于庞大 | 提取辅助函数。仍然复杂？简化设计。 |

## 与调试流程衔接

发现缺陷？编写复现它的失败测试，遵循 TDD 循环。测试证明修复有效，并防止回归。

绝不在没有测试的情况下修复缺陷。

## 最终规则

```
Production code → test exists and failed first
Otherwise → not TDD
```

未经你的人类伙伴允许，没有例外。
