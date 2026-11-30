# Minions：Stripe 的一次性、端到端编码 Agent

> 课程阅读标题：Stripe: From Slack Message to Review-Ready PR
> 作者：Alistair Gray（Stripe Leverage 团队）
> 原文：<https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents>（2026-02-09）
> 抓取时间：2026-12-01
> **非官方中文翻译**。数字与专名按原文保留。三张图未下载。Part 2 不在大纲链接里，不在这里展开。版权归 Stripe / 原作者所有。

整个行业里，Agent 式编码已经从新鲜事变成标配。底层模型继续变好，无人值守的编码 Agent 也从可能变成现实。

Minions 是 Stripe 自己的编码 Agent。它们完全无人值守，目标是一次性做完任务。Stripe 每周合并的 pull request 里，有一千个以上完全由 minion 产出；它们经过人审，但里面没有人写的代码。

开发者仍然可以和 Claude、Cursor 这类 Agent 一起计划和协作。但在开发者注意力是最紧的资源之一的世界里，无人值守 Agent 让任务可以并行。

一次典型的 minion 运行从一条 Slack 消息开始，到一个通过 CI、可以给人审的 pull request 结束，中间没有交互。我们经常看到工程师并行拉起多个 minion，以便同时做完许多不同任务。值班轮换里处理许多小问题，这一点特别有用。

这个迷你系列的第一篇讲工程师怎么用 minion、它们能做什么。第二篇会讲实现。

## 为什么自己做

从零 vibe coding 一个原型，和往 Stripe 的代码库里交代码，是根本不同的事。

Stripe 的代码库有几亿行，分布在少数几个大仓库里。后端大多是 Ruby（不是 Rails），加上 Sorbet 类型，这个栈相对少见。代码里大量使用 Stripe 自己的库，LLM 天生不熟悉。

利害很大：这些代码在生产里每年推动远超过 1 万亿美元的支付量。同时 Stripe 对金融机构、监管和合规有很多精细的现实依赖，代码必须遵守。

约束少的时候，LLM Agent 从零做软件非常强。但在 Stripe 这种规模、复杂度和成熟度的代码库上迭代，本来就难得多。人必须建立复杂的心智模型才能有效改这些仓库；让 Agent 在上下文窗口的限制里形成正确直觉、用对工具，是难的。

这些年 Stripe 在开发者生产力的基础上投了很多，覆盖我们独特约束下的整个开发生命周期：源码控制、环境、代码生成、CI，以及更多。自定义的 minion harness 和这套工具紧耦合。Minion 用的是同一套也让人类工程师能在这个规模上工作的开发工具：对人好用的，对 LLM 也好用。

## 用起来是什么感觉

Minion 有几个入口，尽量贴着 Stripe 员工已经在的地方。我们提供 CLI 和网页来发起，但工程师最常从 Slack 开始。在讨论改动的线程里 @ 我们的 Slack 应用，就能直接拉起一个 minion，它能看到整段线程和里面的链接，当作上下文。

做内部工具的工程师可能会发这样一条消息。（图 1 未下载：一条唤起 minion 的 Slack 消息。）

Minion 也可以从 Stripe 的其他内部应用里唤起。内部文档平台、功能开关平台、内部工单 UI 都接了 minion。例如 CI 发现不稳定测试时，会自动建工单，提示用户用 minion 去修。（图 2 未下载：带“用 minion 修”按钮的不稳定测试工单。）

minion 工作中或事后，工程师可以在网页 UI 里看它做了哪些决定和动作。（图 3 未下载：管理 minion 运行的网页界面。）

任务做完后，minion 建分支、推到 CI，并按 Stripe 的 PR 模板准备 pull request。代码看着行，工程师就打开 PR，请另一位 Stripe 工程师审查。不行的话，可以再给指示，它做完会把更新推到同一分支。

一次运行结束后，工程师也可以手工接着改。北极星是一份没有人写代码的 pull request；但一次不完全正确的运行，也常常是工程师接着专注工作的很好起点。

## Minion 怎么工作

一个 minion 有很多阶段。第二篇会讲更多实现细节。很多细节是 Stripe 特有的，但我们认为有一些可以推广。按时间简单走一遍。

一次运行从一个隔离的开发环境——“devbox”——开始。这和 Stripe 工程师写代码用的是同一类机器。Devbox 预先热好，10 秒就能拉起，Stripe 的代码和服务已经装好。它们和生产资源、互联网隔离，所以我们可以在没有人工许可检查的情况下在 devbox 上跑 minion。这也带来并行，而不必承受 git worktree 那种在 Stripe 规模上扩不出去的开销。

核心 Agent 循环跑在 Block 的编码 Agent [goose](https://github.com/block/goose) 的一个分叉上。goose 是最早被广泛使用的编码 Agent 之一，我们很早分叉了它。我们按自己的意见改了编排：把 Agent 循环和确定性代码交错起来——git 操作、linter、测试等等——让 minion 既有 Agent 的创造性，又保证总会完成 Stripe 要求的步骤，比如 linter。

一般而言，minion 读的是人操作的 Cursor、Claude Code 也读的那些编码 Agent 规则文件，能消费几种规则格式。但 Stripe 不可能有很多无条件规则，所以几乎所有 Agent 规则都按子目录有条件地应用。

Minion 接了 MCP，这是可联网的 LLM 函数调用的共同语言。它们靠这个收集内部文档、工单细节、构建状态、经 Sourcegraph 搜索的代码智能，等等。实际上，在一次运行开始之前，我们就会对看起来像链接的东西确定性地先跑相关 MCP 工具，把上下文灌好。

因为 MCP 是 Stripe 所有 Agent 的共同语言，不只是 minion，我们建了一个中心内部 MCP 服务器，叫 Toolshed，托管 400 多个 MCP 工具，覆盖内部系统和我们用的 SaaS。Minion 和其他 Agent 连的是完整工具面里可配置、但经过挑选的子集。

Minion 的目标是一次性做完任务。做不到时，给 Agent 反馈就很关键。我们用几层自动测试让 minion 可以对着迭代。第一道是一个本地可执行文件，用启发式在每次 git push 时选择并自动跑选定的 lint。这不到五秒。

我们谈开发者生产力时想“把反馈往左移”。也就是说，任何会在 CI 里失败的 lint，最好在 IDE 里或 git push 时就强制，并立刻呈现给工程师。这对人和 Agent 都更好。

本地测试没抓住的话，CI 会在 push 时从 Stripe 的测试库里有选择地跑——那里有三百多万个测试。很多测试对失败有自动修复，我们会自动应用。没有自动修复的失败，会送回 minion 试着修。

CI 要花 token、算力和时间，所以我们最多只跑两轮 CI。第一次 push 之后测试失败，我们提示 minion 去修并再 push 一次，然后就停。速度和完整性之间要平衡，让 LLM 把完整 CI 环跑很多轮，边际收益在下降。我们觉得“常常一轮、最多两轮 CI，而且只在本地能修的都修完之后”是一个好的平衡。

简言之，minion 配的是我们给人的同一套工具，以及遵循 Stripe 代码实践所需的上下文。工程师可以、也确实把它们嵌进日常工作里唤起。

## 下一步

Minion 已经改变了在 Stripe 写代码的感觉。行业仍在探索 Agent 式编码的未来，但我们确定，无人值守编码 Agent 会继续是 Agent 最令人兴奋的用途之一。

[第二篇](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)会更深入讲我们怎么实现 minion。

想和 minion 一起工作，或参与做 minion？[他们在招人](https://stripe.com/jobs)。
