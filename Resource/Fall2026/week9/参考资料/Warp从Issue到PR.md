# Warp 工厂示例：从 Issue 到 Pull Request

> 课程阅读标题：From Issue to Pull Request: A Warp Factory Example
> 原文：<https://github.com/warpdotdev/warp-factory-examples/tree/main/examples/02-sdlc-issue-to-pr>
> 抓取时间：2026-12-01
> **非官方中文整理**。只归档该目录 README 的说明。路径、YAML、型号保持原文。未克隆整个仓库。版权归 Warp / 原作者所有。

这个例子是一条完整的工程工厂：请求从 Slack、Linear 和 GitHub 进来，必要时经过分诊和规格，再实现。另一个 Agent 在工厂把 pull request 交给人之前审查改动。

它把 Warp 为新工厂设置的默认 Agent 和自动化，重现成可以读、可以改的文件，并额外加了一个自定义 Agent。

## 这个例子展示什么

- 五个默认 Agent 都在：`FOREMAN`、`TRIAGE`、`SPEC`、`IMPLEMENT`、`REVIEW`，另有一个 `CUSTOM` Agent 处理默认 Agent 不管的工作。`triage` 和 `reviewer` 覆盖了默认 `model`。审查者用和实现者不同的模型，以减少共同盲点。
- 三个 runner 在规格、镜像和操作系统上不同，每个 Agent 可以选适合自己阶段的那个。
- 请求来自 Slack、Linear 和 GitHub；一个后续自动化处理已关闭或已合并的 pull request。
- `integrations` 声明了 `slack` 和 `linear`，工厂覆盖多个仓库。
- `skills/` 下的 skill 对每个 Agent 可用；`agents/<name>/skills/` 下的只对该 Agent 可用。

## 目录（按 README）

- `factory.yaml`
- `agents/foreman`、`triage`（model: auto-efficient）、`spec`、`implementer`（runner: linux-build，自带 `skills/testing-standards`）、`reviewer`（model: auto-genius）、`mobile-build`（CUSTOM，runner: macos-build）
- 自动化：Slack app mention、Slack DM、Linear agent session、GitHub mention/assign、GitHub PR 关闭或合并
- runners：`linux-standard`（4 vCPU / 8 GB，ubuntu:24.04）、`linux-build`（8 vCPU / 16 GB，golang:1.24-bookworm）、`macos-build`（6 vCPU / 14 GB，macos/aarch64）
- scorers：`task-compliance`（给实现者运行打分，selfImprovement 开）、`review-quality`
- 共享 skill：`skills/repository-conventions`

## Runner

每个 Agent 自己选算力。`linux-standard` 是 `agentDefaults`，foreman、分诊、规格、审查继承它，这些阶段读代码、写文字。`linux-build` 跑实现，要编译和测试；镜像里已经有工具链，`setupCommands` 只补镜像没有的，而且要写得防御：非零退出会让整个沙箱失败。`macos-build` 跑 `mobile-build`。macOS 沙箱是虚拟机不是容器，所以这个 runner 不声明 `dockerImage`，可选 `mac.version`，只接受固定的几种规格，并且只有 `aarch64`。Linux 规格必须是 2 的幂。Agent 点名的 runner 覆盖 `agentDefaults` 里的 runner。

## GitHub 入口怎么路由

提及和指派自动化只看 `acme/api-service` 和 `acme/webapp`，所以 `acme/ios-app` 里的提及和指派不会开工。过滤键用 AND 组合。`mentioned` 和 `assignees` 限制在 Warp Factories 会应答的 GitHub 账号：当前是 `warp`，较早的 `warp-factory` 仍然匹配，两者是产品常量不是占位符。没有 `mentioned` 键时，仓库里任何人被 @ 都会触发 `issue_mentioned`。`labels: ["factory:Acme"]` 是路由标签 `factory:<alias>`。因为是 AND，issue 或 PR 上必须先有这个标签，提及或指派才会触发工厂。没有标签的 `@warp` 会被静默丢掉。之后 foreman 会把标签留在它碰过的东西上。

关闭或合并的后续自动化同时看三个仓库，因为 `mobile-build` 的 PR 落在 `acme/ios-app`。放宽过滤要小心：去掉 `labels`，任何 `@warp` 都会开工；再去掉 `mentioned`，任何人被提及都会触发。

## 改成自己的

README 的步骤是：换成你的安装能访问的仓库名；没有 macOS 工作就同时删掉 `mobile-build`、`macos-build` runner，以及 factory.yaml 和关闭/合并自动化里的 ios-app 项；把 Slack 和 Linear 接到 Warp 团队（`integrations` 列表只声明用哪些，并不完成连接）；用真实约定替换两个 skill 占位；可选地收窄入口。Linear 的 `teams` / `projects` 过滤是纯名字列表，Warp 在应用定义时解析，所以要在接上 Linear 之后再加，否则未解析的名字会让应用失败。`agent_session_created` 接受 `labels`、`keywords`、`creator_ids`，拒绝 `states`；`states` 要配 `issue_state_changed`。

可以用 Jira 代替 Linear，但不能两个都挂。把集成改成 `jira`，用 `project_keys` 而不是团队名，并改分诊提示里的 Linear 字样。

额外触发器可以不改 Agent。例如把人开的 PR 直接路由给审查者：`agent: reviewer`，事件 `pull_request_opened`，过滤仓库、目标分支，并用 `labels.not_in: [wip]` 控制量。`pull_request_synchronized` 在对打开的 PR 每次 push 时触发，`pull_request_opened` 对草稿也会触发。一次投递里即使多个触发器匹配，自动化也只发一次。不从人的请求开始的重复工作（例如依赖清扫）见同仓库的 `06-common-automations`。
