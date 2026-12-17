# 面向 Claude Code 的跨平台多语言钩子

Claude Code 插件需要能在 Windows、macOS 和 Linux 上运行的钩子。本文描述 `hooks/run-hook.cmd` 中使用的单一通用分发器模式。

> **权威来源：** `hooks/run-hook.cmd` 是标准实现。本文与代码不一致时，以代码为准。

## 问题背景

Claude Code 通过 shell 执行钩子命令：
- **macOS/Linux**：bash 或 sh
- **安装了 Git Bash 的 Windows**：Git Bash
- **未安装 Git Bash 的 Windows**：PowerShell（旧版本使用 CMD.exe）

这两种 Windows 兜底 shell 都无法解析我们的命令字符串：PowerShell 会把开头带引号的路径当作字符串表达式，遇到下一个裸词就报错；CMD.exe 的 `/c` 引用规则在路径包含 `(` 这类元字符时会剥去外层引号。因此我们的钩子声明 `"shell": "bash"`（Claude Code 2.1.81 起支持；旧版本会忽略该键），强制走 Git Bash 路径；当 Git Bash 缺失时，会产生可操作的“安装 Git for Windows”错误，而不是 shell 解析失败。

这带来几个挑战：

1. **脚本执行**：Windows CMD 无法直接执行 `.sh` 文件
2. **路径格式**：Windows 使用反斜杠（`C:\path`），Unix 使用正斜杠（`/path`）
3. **环境变量**：`$VAR` 语法在 CMD 中无效
4. **`.sh` 自动前置**：Windows 上的 Claude Code 会自动在路径中包含 `.sh` 的命令前加上 `bash`——如果脚本带扩展名，会干扰分发器

## 解决方案：无扩展名脚本 + 单一通用分发器

仓库为所有钩子使用同一个通用 `run-hook.cmd` 分发器。钩子脚本**不带扩展名**（`session-start`，而非 `session-start.sh`）。这是刻意为之：可避免 Claude Code 的 Windows 自动检测在分发器命令前加上 `bash` 而破坏命令。

### 文件结构

```
hooks/
├── hooks.json          # 指向 run-hook.cmd，脚本名不带扩展名
├── run-hook.cmd        # 跨平台分发器（多语言包装器）
└── session-start       # 实际钩子逻辑——无扩展名 bash 脚本
```

### hooks.json

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|clear|compact",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}/hooks/run-hook.cmd\" session-start",
            "powershell": "& \"${CLAUDE_PLUGIN_ROOT}/hooks/run-hook.cmd\" session-start",
            "shell": "bash",
            "async": false
          }
        ]
      }
    ]
  }
}
```

路径加了引号，因为 `${CLAUDE_PLUGIN_ROOT}` 可能包含空格。

### `powershell` 键

Windows 上的 GitHub Copilot（CLI 和 VS Code）无论 `shell` 键如何设置，都通过 PowerShell 运行钩子命令（#2189）；在 PowerShell 中，开头带引号的路径解析为字符串表达式，末尾裸词报错（"Unexpected token 'session-start'"）。Copilot 在存在 `powershell` 键时使用该键而非 `command`，并通过 `&` 调用运算符完成相同分发。Claude Code 忽略该键。

## `run-hook.cmd` 的高层工作原理

`run-hook.cmd` 是一个多语言脚本：Windows 将第一个块视为批处理命令，而 Unix shell 将该块视为空操作 heredoc 并继续执行其后内容。

不要从本文复制实现。修改分发器时请直接阅读 `hooks/run-hook.cmd`，并在之后运行 `tests/hooks/test-session-start.sh`。

### 在 Windows（CMD.exe）上的工作方式

1. 批处理部分校验脚本名，并从分发器自身位置解析钩子目录。
2. 按顺序在四个位置尝试查找 bash：
   - `C:\Program Files\Git\bin\bash.exe`
   - `C:\Program Files (x86)\Git\bin\bash.exe`
   - `%LOCALAPPDATA%\Programs\Git\bin\bash.exe`（按用户安装的 Git for Windows），仅在 `LOCALAPPDATA` 已设置时查找
   - `PATH` 中的 `bash`（MSYS2、Cygwin 或非默认 Git 安装），通过运行 `%SystemRoot%\System32\where.exe $PATH:bash` 查找，确保 `where` 和 `bash` 都不从当前目录取用。跳过 WSL 启动器（`System32`、`Sysnative` 或 `%LOCALAPPDATA%\Microsoft\WindowsApps` 中的 `bash.exe`）以及无扩展名匹配项，因为未安装 Linux 发行版时这些启动器会失败。
3. 若找到 bash，从 hooks 目录运行指定的无扩展名钩子脚本，并以脚本的退出码退出。
4. 若未找到 bash，分发器静默退出 `0`——插件继续工作，只是跳过该钩子。
5. `exit /b` 在 CMD 到达 Unix 部分之前停止执行。

### 在 Unix（bash/sh）上的工作方式

1. `: << 'CMDBLOCK'` 在一个空操作命令上开启 heredoc。
2. 整个 CMD 批处理块被 heredoc 消费并忽略。
3. `CMDBLOCK` 之后，bash 解析脚本目录，直接 `exec` 指定的无扩展名脚本。

### 关键设计决策

| 决策 | 原因 |
|----------|-----|
| 无扩展名脚本 | 避免 Claude Code 在 Windows 上的 `.sh` 自动前置干扰分发器命令 |
| 不使用 `-l`（登录 shell） | 没有必要；钩子脚本应自包含，不依赖登录 shell 的 PATH 设置 |
| 不使用 `cygpath` | bash 直接接收 Windows 路径并正确处理；`cygpath` 是旧的 `-c "..."` 调用模式所需，直接 exec 不需要 |
| 无 bash 时静默退出 | 避免对未安装 Git for Windows 的用户破坏插件；钩子上下文注入被优雅跳过 |

## 编写跨平台钩子脚本

钩子逻辑放在无扩展名脚本文件中。以下是若干可移植模式：

### 应当
- 尽可能使用纯 bash 内建命令
- 使用 `$(command)` 而非反引号
- 所有变量展开都加引号：`"$VAR"`

### 应当避免
- 依赖需要 PATH 且无兜底的工具（钩子不带 `-l` 运行，因此登录 shell 的 PATH 未设置）
- 给脚本加 `.sh` 扩展名——这会触发 Claude Code 的 Windows 自动前置

### 示例：不依赖外部工具的 JSON 转义

```bash
escape_for_json() {
    local input="$1"
    local output=""
    local i char
    for (( i=0; i<${#input}; i++ )); do
        char="${input:$i:1}"
        case "$char" in
            $'\\') output+='\\' ;;
            '"') output+='\"' ;;
            $'\n') output+='\n' ;;
            $'\r') output+='\r' ;;
            $'\t') output+='\t' ;;
            *) output+="$char" ;;
        esac
    done
    printf '%s' "$output"
}
```

## 故障排查

### "bash 不是内部或外部命令"

CMD 在分发器尝试的四个位置都找不到 bash。分发器静默退出（0）而非报错，因此钩子被跳过。安装 Git for Windows（全局或按用户），或确保 `PATH` 中存在非 WSL 的 `bash`。

### 钩子在 Unix 上运行，在 Windows 上无效果

检查 `hooks.json` 中的脚本文件名是否**不带扩展名**。类似 `run-hook.cmd session-start.sh` 的命令可能触发 Claude Code 的 `.sh` 自动检测，绕过预期的 CMD 分发路径，或只是尝试运行不存在的 `session-start.sh` 脚本。

### 钩子完全不触发

确认 `hooks.json` 中的 `matcher` 与你的执行框架发出的事件类型匹配。Claude Code 使用 `startup|clear|compact`；Cursor 使用 `sessionStart`。Cursor 变体见 `hooks-cursor.json`。

## 相关 Issue

- [anthropics/claude-code#9758](https://github.com/anthropics/claude-code/issues/9758)——Windows 上 `.sh` 脚本在编辑器中打开
- [anthropics/claude-code#3417](https://github.com/anthropics/claude-code/issues/3417)——钩子在 Windows 上不工作
