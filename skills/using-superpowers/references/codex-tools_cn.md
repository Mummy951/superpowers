## 子代理分派需要多智能体支持

添加到你的 Codex 配置（`~/.codex/config.toml`）：

```toml
[features]
multi_agent = true
```

这会启用 `dispatching-parallel-agents`、
`subagent-driven-development` 等技能所使用的多智能体工具。
可用工具取决于模型预设所选择的多智能体版本
（当前预设运行 V2，旧预设运行 V1）。当任何表格
（包括本表）与你的实际工具列表不一致时，
以实际工具列表为准。

- **生成子代理：** 用 `spawn_agent {fork_turns: "none"}` 给子代理一份
  干净的上下文；默认的 `"all"` 会把你的完整会话记录
  复制到子代理中。在 Codex 0.145+ 上，
  `~/.codex/agents/` 下的角色文件通过 `agent_type` 挂载到
  隔离的分叉。全历史分叉接受 `model` 和 `reasoning_effort`
  覆盖（那里只拒绝 `agent_type`）——出于上下文整洁考虑，
  SDD（子代理驱动开发）默认使用隔离分叉，并非因为覆盖参数必须依赖隔离分叉。
- **修复轮次：** 用 `followup_task` 恢复实现者——它会
  送达你的消息、触发一轮运行，并在执行框架驱逐了某个
  子代理后透明地重新加载它。不要抱着"已生成的代理
  无法再次接收消息"的想法重新分派一个实现者；
  在 V2 上始终可以再次发消息。
- **生命周期：** V2 没有 `close_agent`。完成的子代理
  在需要槽位时会被自动驱逐；不关闭它们没有任何
  成本。只有 V1 会话有 `close_agent`——在 V1 中，
  评审者返回评审结果后即关闭，每个实现者
  在其任务通过评审后关闭。
- **模型名称：** 切勿把来自技能、表格或旧会话的模型名
  直接复制到 `spawn_agent`，必须先对照当前的
  生成允许名单核对——V2 只接受支持 V2 的预设，
  其余情况会直接硬报错。

## 等待子代理

`wait_agent` 是事件订阅，而不是轮询：长时间等待
会在子代理产生邮箱活动的那一刻被唤醒，延迟与
短等待相同。短超时轮询毫无收益，每次轮询都要付出
一次工具调用——以及一次上下文额度重新计费。
在实测会话中，约三分之二的等待调用都是超时结束的短轮询。

- 只要你还有本地工作要做，就完全不要等待。
  完成的子代理的最终答复会推入你的邮箱，随
  下一轮运行送达。
- 当你确实处于空闲状态、且尚有子代理未完成时，
  按有界时段等待：`wait_agent`，`timeout_ms` 取
  300000-600000（5-10 分钟）。每个时段结束后——
  无论被唤醒还是超时——发布一行状态，运行
  `list_agents`，追查任何已完成却未上报的子代理。
  不要堆叠短于五分钟的轮询；事件订阅唤醒有界时段
  的速度与短时段一样快。
- 完成邮件无法唤醒空闲的控制器（它在送达时
  不会触发一轮运行）；覆盖这段空闲窗口
  正是 `wait_agent` 的唯一职责。某个时段在无活动
  情况下超时，是提示你进行对账核对，而不是缩短下一个时段。

## 生成时的模型路由

你发出的每一次 `spawn_agent`——包括你自己作为
已生成的子代理在运行扇出时——都要按所执行技能
的模型选择规则，显式设置 `model` 和 `reasoning_effort`。
只设置 `model` 是一个陷阱：子代理的推理强度
会被静默重置为该模型的默认值，而不是你的设置。

请让你的人类伙伴在 `~/.codex/config.toml` 中添加
机器级兜底措施，使任何漏网的生成仍然路由到
经过选择的档位，而不是静默继承会话中成本
最高的模型：

```toml
[agents]
default_subagent_model = "<a mid-tier model from your spawn allowlist>"
default_subagent_reasoning_effort = "medium"
```

## 环境检测

创建 worktree 或收尾分支的技能，在继续之前
应先用只读 git 命令检测所处环境：

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

- `GIT_DIR != GIT_COMMON` → 已处于链接的 worktree 中（跳过创建）
- `BRANCH` 为空 → detached HEAD（无法从沙箱创建分支/推送/发起 PR）

各技能如何使用这些信号，见 `using-git-worktrees`
第 0 步和 `finishing-a-development-branch` 第 1 步。

## Codex App 收尾

当沙箱阻止分支/推送操作（外部管理的
worktree 中处于 detached HEAD）时，代理提交全部工作，
并告知用户使用 App 的原生控件：

- **"Create branch"** —— 为分支命名，然后通过 App UI 提交/推送/发起 PR
- **"Hand off to local"** —— 将工作移交到用户的本地检出

代理仍可运行测试、暂存文件，并输出建议的分支名、
提交信息和 PR 描述，供用户复制。
