# AI 采用的步骤

> **非官方中文翻译**。来源：<https://claude.ai/artifact/QhDZmzvWmorjQD65d1Emxa>
> [英文存档](./Steps%20of%20AI%20Adoption%20en.md)
> 抓取：2026-12-23。第 10 周大纲阅读。curl / WebFetch 只拿到 Claude artifact 外壳。下表来自当天在浏览器里渲染出的 artifact iframe。作者行：Boris Cherny，2026-07-16。这是公开 artifact 正文，不是课堂转写。版权归原作者所有。

列：步骤与你的角色；Agent 数量；看起来像什么；瓶颈是什么；每一步有帮助的产品；护栏。

## 0：受限（Gated）

Agent：0。

只有较旧或更轻、更快的模型获批。延迟在 AI 网关和自定义认证里叠加。没有 MCP 治理。内部使用 AI 工具被卡住，或流程很重。没有托管 Claude 生成的代码或 artifact 的 IT 基础设施或审批路径；产出只存在本地。

瓶颈：遗留的安全与审批流程；关注按 token 控成本，而不是结果；决策里缺少真正的技术声音。

产品：Claude.ai 聊天。

护栏：SSO/SCIM 加基于角色的访问；组织级预算上限；在现有审批 / IAM 里部署；数据治理包。

从 0 到 1：高管 / 采购对齐，并升级阻塞项；安全上线 Claude 的框架。

## 1：辅助（Assisted）

角色：你 + 一个 Agent（一对）。Agent：约 1。

一名工程师、一个 Agent，大多有人看着——很快的结对程序员。一次跑一个会话，几乎每一处改动合并前都审查。

解锁：以前要占一下午的改动，变成会议间隙就能做完。

瓶颈：你的注意力，以及必须检查每一次回复和代码编辑。因为不信任模型输出、也缺少自我验证，你觉得必须全读，所以从不把视线移开。工作是同步的：你坐着看 Claude 干活，而不是去做下一件事。

产品：桌面、CLI 或 IDE 里的 Claude Code；Claude Cowork、Claude Design；经 Anthropic API、Bedrock、Vertex 或 Microsoft Foundry 使用；Claude Code 分析仪表盘 + Analytics API；Claude Enterprise 的 Compliance API；编辑前用计划模式审查意图。

护栏：按席位花费上限；集中管理的模型 / 力度设置；集中管理的策略；把 OpenTelemetry 导出到现有 SIEM / 可观测性栈。

从 1 到 2：同时跑不止一个 Agent；你信任的自我验证回路（测试 + 构建 + lint + 在真实开发环境里做端到端测试）；自动模式，避免卡住的权限提示；自动化代码审查。

## 2：并行（Parallel）

角色：编排者。Agent：约 10。

一名工程师同时编排 5–10 个 Agent，各自在自己的 worktree 或 git checkout 上，在它们之间切换。Claude 在你看到之前检查自己的工作——测试、构建、lint、安全扫描。自动模式一直开着。自动化代码审查和安全审查默认开启。产出成倍增加，你审查最终 diff 而不是每一次击键，维护积压开始缩小。Claude 写大部分代码。

解锁：以前要团队几周的积压，变成一名工程师一个下午的编排。

瓶颈：审查产出。你手写的代码变少，改去检查六路输出，这占去更多时间。一边切换会话，一边提示和引导模型。

产品：自动模式；Agent 视图；Claude Code Review；Claude Security Review；移动端 Claude Code、桌面端云执行；经 Claude Teams 或 Claude Enterprise 使用；Claude Tag（做单个任务）；CLI 和桌面端的 worktree 隔离；远程控制，以便用手机盯着 Agent。

护栏：用分析监控团队用量；自动执行代码质量：lint、自动化测试、类型检查；Claude 驱动的端到端验证（例如 Claude Chrome 扩展或 iOS/Android 模拟器 MCP）；人工代码审查、合并和安全审查。对人写的和 Agent 写的代码用同一质量标准。在 settings.json 里预批准常见的安全 bash 和 MCP 命令。

从 2 到 3：让 Claude 能拉进上下文（读代码、wiki、讨论）；自主权和代码审查速度（Agent 可能碰到其他团队拥有的代码）；把工作拆成循环和例程；让 Claude 启动 Claude。

## 3：受监督的自主（Supervised autonomy）

角色：管理者的管理者（一棵组织树）。Agent：约 100。

Claude 写全部或几乎全部代码。“你读过代码吗？”变成“模型缺了什么上下文，下次怎么补上？”

解锁：Claude 主动做以前必须由你手动启动的工作。以前要等人有空才做的维护和清理，现在在后台持续跑。

瓶颈：回路里的信任，以及团队的决策吞吐。Agent 树太深，没法盯着看；陷阱是在回路获得广泛信任之前就扩大 Agent 数量。用量上升时还要保证 token 用得有效。需要监控（OTel 或 Analytics），以及一种文化：鼓励试验，并在内部用例找到产品市场契合之后控制成本。问自己：这件事如果是工程师，会去做吗？

产品：带 worktree 隔离的子 Agent（并行 Agent 不互相碰撞）；Routines、/loop、/batch、/goal，用来扇出重复工作；动态工作流；Claude Tag（让它监控频道或数据源，并主动启动任务）。

护栏：自动代码审查；自动安全审查；Agent 沙箱；用 CLAUDE.md 和 Skills 编码标准；按团队用量调整自动模式分类器；用模型选择、顾问、LSP，以及把 CLAUDE.md 拆成按需加载的 Skills 来管理 token。

从 3 到 4：规模化自动化领域专用用例（例如代码迁移、模糊测试、功能开发、反馈修复）。

## 4：AI 原生（AI-native）

角色：VP 按意图掌舵。Agent：约 1,000+。

回路完全闭合，大多数 Agent 由 Claude 启动。数百到数千个 Agent 在跑；你按意图掌舵，按例外监控。

解锁：一个季度的迁移，变成你启动并抽查的工作流。

瓶颈：在规模上识别并自动化工作，并为每类工作执行正确的护栏。

产品：用 Claude Agent SDK 以编程方式构建和调度 Agent；Claude Tag（活跃在大多数 Slack 频道，自动回复帖子）。

护栏：自动化的成本控制；自动化的模型选择。
