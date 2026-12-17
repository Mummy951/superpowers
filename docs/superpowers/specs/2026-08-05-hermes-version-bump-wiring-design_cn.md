# Hermes 版本同步接线设计

**日期：** 2026-08-05
**修订：** 2026-08-06
**状态：** 已批准

## 目标

通过把 `.hermes-plugin/plugin.yaml` 登记到 `.version-bump.json`，并让 `scripts/bump-version.sh` 学会在不使用 Bash 实现 YAML 解析器的前提下处理 YAML，使清单与仓库版本保持同步。

## 设计

- 在 `.version-bump.json` 中添加 `{ "path": ".hermes-plugin/plugin.yaml", "field": "version" }`。
- `.json` 走既有 `jq` 辅助流程，`.yaml` 走 Mike Farah 的 `yq` v4。YAML 键和值作为数据传入，不插值进表达式。
- 仅支持存在的顶层 YAML 字符串字段。嵌套字段和 `.yml` 不在范围内。
- `--check`、`--audit` 和版本更新都走同一个小型读/写分发器。
- 在版本升级写入任何清单之前，运行一次只读预检：校验所需工具，并通过分发器读取每个已声明且存在的清单。这可避免早期 JSON 文件已更新之后才发生确定性的 YAML 失败。文件缺失行为保持不变；`--help` 仍可在无 `jq` 或 `yq` 时工作。

预检是唯一的可靠性增强。它不把脚本变成事务性的，也不重新设计既有的审计和错误状态行为。

## 测试

三项聚焦的行为测试用隔离的临时夹具运行真实脚本，证明：

- 对齐的 JSON 和 YAML 通过 `--check` 和 `--audit`，一次升级同时更新两种格式；
- 一次真实升级中，JSON 先声明、后续 YAML 清单的顶层 `version` 不是字符串时，进程以非零退出，且每个清单逐字节保持不变；
- 真实的 `.version-bump.json` 登记了 Hermes 清单。

验证还包括对仓库运行 shell lint 和 `scripts/bump-version.sh --check`。

## 非目标

- 不手写 YAML 解析器。
- 不支持 `.yml` 或嵌套 YAML。
- 不改动 Hermes 运行时。
- 不提供回滚框架、通用配置 schema 层、审计/状态重构或 exhaustive 失败矩阵。
- 不改动评审中发现的独立版本校验和 JSON 表达式问题。
