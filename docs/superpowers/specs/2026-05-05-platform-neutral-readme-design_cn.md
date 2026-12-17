# 平台中立的 README 排序——阶段 C 设计

## 背景

阶段 A 和阶段 B（见 `2026-05-05-platform-neutral-prose-design.md` 和 `2026-05-05-platform-neutral-config-refs-design.md`）已把 README 中通用的 Claude 叙述和配置文件引用中立化。剩余的平台倾向信号在于布局：README 的两处平台列表把 Claude Code 排在前面，其余位置也并非严格按字母序。

本阶段修复排序，不改动叙述文字。

## 范围内

1. **快速上手平台列表**（`README.md:7`）——受支持框架的内联链接列表
2. **安装小节排序**（`README.md:35–152`）——按框架区分的安装子小节

## 范围外

- 叙述文字、市场名称、插件 ID、URL——现状均事实正确。
- Claude Code 小节的视觉权重（它有两个子小节——Anthropic 官方市场和 Superpowers 市场）。两者都是真实安装路径；合并会隐藏准确信息。
- 各安装块内部的小节标题和内容——只改变块的顺序。

## 替换方案

两处列表都重排为严格字母序：

| 旧顺序 | 新顺序 |
|-----------|-----------|
| Claude Code | Claude Code |
| Codex CLI | Codex App |
| Codex App | Codex CLI |
| Factory Droid | Cursor |
| Gemini CLI | Factory Droid |
| OpenCode | Gemini CLI |
| Cursor | GitHub Copilot CLI |
| GitHub Copilot CLI | OpenCode |

三处移动：Codex App 与 Codex CLI 互换；Cursor 上移两位；GitHub Copilot CLI 上移一位。

Claude Code 排在首位纯属字母序巧合（`Cl…` 先于 `Co…`）。

## 提交计划

一个原子提交覆盖两处列表，因为只改一处会导致快速上手与安装小节之间不一致。

## 验证

- 快速上手锚点（`#claude-code`、`#codex-app` 等）仍可解析到既有 `### …` 标题——标题未重命名。
- 各安装子小节正文前后逐字节一致，仅位置变化。
- `git diff README.md` 只显示小节移动，无内容编辑。
