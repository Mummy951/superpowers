# 纵深防御校验

## 概览

修复由非法数据引起的缺陷时，只在一处添加校验会让人觉得足够了。但这一处检查可能被不同代码路径、重构或 mock 绕过。

**核心原则：** 在数据经过的每一层都做校验，从结构上让该缺陷不可能发生。

## 为何需要多层

单层校验："We fixed the bug"
多层防御："We made the bug impossible"

不同层级捕捉不同情况：
- 入口校验捕捉大多数缺陷
- 业务逻辑捕捉边界情况
- 环境守卫防范特定上下文中的危险
- 其他层级失效时，调试日志提供帮助

## 四个层级

### 第 1 层：入口校验
**目的：** 在 API 边界拒绝明显非法的输入

```typescript
function createProject(name: string, workingDirectory: string) {
  if (!workingDirectory || workingDirectory.trim() === '') {
    throw new Error('workingDirectory cannot be empty');
  }
  if (!existsSync(workingDirectory)) {
    throw new Error(`workingDirectory does not exist: ${workingDirectory}`);
  }
  if (!statSync(workingDirectory).isDirectory()) {
    throw new Error(`workingDirectory is not a directory: ${workingDirectory}`);
  }
  // ... 继续处理
}
```

### 第 2 层：业务逻辑校验
**目的：** 确保数据对本操作而言合理

```typescript
function initializeWorkspace(projectDir: string, sessionId: string) {
  if (!projectDir) {
    throw new Error('projectDir required for workspace initialization');
  }
  // ... 继续处理
}
```

### 第 3 层：环境守卫
**目的：** 在特定上下文中阻止危险操作

```typescript
async function gitInit(directory: string) {
  // 测试中，拒绝在临时目录之外执行 git init
  if (process.env.NODE_ENV === 'test') {
    const normalized = normalize(resolve(directory));
    const tmpDir = normalize(resolve(tmpdir()));

    if (!normalized.startsWith(tmpDir)) {
      throw new Error(
        `Refusing git init outside temp dir during tests: ${directory}`
      );
    }
  }
  // ... 继续处理
}
```

### 第 4 层：调试埋点
**目的：** 采集上下文，供事后排查

```typescript
async function gitInit(directory: string) {
  const stack = new Error().stack;
  logger.debug('About to git init', {
    directory,
    cwd: process.cwd(),
    stack,
  });
  // ... 继续处理
}
```

## 应用该模式

发现缺陷时：

1. **追踪数据流**——错误值从何而来？在何处被使用？
2. **梳理所有检查点**——列出数据经过的每一处
3. **在每一层添加校验**——入口、业务、环境、调试
4. **逐层测试**——尝试绕过第 1 层，验证第 2 层能否拦截

## 会话中的实例

缺陷：空的 `projectDir` 导致 `git init` 在源代码目录中执行

**数据流：**
1. 测试初始化 → 空字符串
2. `Project.create(name, '')`
3. `WorkspaceManager.createWorkspace('')`
4. `git init` 在 `process.cwd()` 中执行

**补充的四个层级：**
- 第 1 层：`Project.create()` 校验非空/存在/可写
- 第 2 层：`WorkspaceManager` 校验 projectDir 非空
- 第 3 层：测试中 `WorktreeManager` 拒绝在 tmpdir 之外执行 git init
- 第 4 层：git init 前记录堆栈跟踪

**结果：** 全部 1847 个测试通过，缺陷无法复现

## 关键认识

四个层级都是必要的。测试期间，每一层都捕捉到了其他层级遗漏的缺陷：
- 不同代码路径绕过了入口校验
- mock 绕过了业务逻辑检查
- 不同平台上的边界情况需要环境守卫
- 调试日志识别出结构性误用

**不要止步于一个校验点。** 在每一层都添加检查。
