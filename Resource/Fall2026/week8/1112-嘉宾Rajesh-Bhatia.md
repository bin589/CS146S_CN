# 合上笔记本：在 Cloudflare 设计后台 Agent

> **非官方中文翻译**。来源：<https://off-the-laptop.rajesh.workers.dev>
> [英文抽出文本](./1112-off-the-laptop%20en.md) · [HTML 快照](./1112-off-the-laptop%20en.html)
> 抓取：2026-12-01。这是 11/12 大纲所链接的公开幻灯片页，不是口播转写。2026-12-01 的笔记写页脚把 PDF 和 Recording 都标成 “soon”。2026-12-23 复核已归档 HTML：页脚已经链到 `/off-the-laptop-slides.pdf`，只有 Recording 标着 “soon”。PDF 现收在 [1112-嘉宾Rajesh-Bhatia幻灯片PDF.md](./1112-嘉宾Rajesh-Bhatia幻灯片PDF.md)。当天重新下载的 HTML，SHA-256 仍与 2026-12-01 快照一致。版权归原作者所有。
>
> 大纲职称为 Senior Director @ Cloudflare。这套幻灯片卡片上写的是 “Senior Director, Productivity Platform · Cloudflare”。LinkedIn 公开页是另一份文件，职位字段被打码，见 [1112-嘉宾Rajesh-Bhatia-LinkedIn.md](./1112-嘉宾Rajesh-Bhatia-LinkedIn.md)。
>
> 页脚里的 `blog.cloudflare.com/internal-ai-engineering-stack` 已在第 6 周归档：[Cloudflare内部AI工程栈.md](../week6/PPT引用外链/Cloudflare内部AI工程栈.md)。这里不重复正文。

封面：CS146S · Week 8 · Background Agents。标题 Off the Laptop。副题：在 Cloudflare 设计后台 Agent。我们造了什么，以及留下来的原则。Rajesh Bhatia。斯坦福，2026 年 11 月 12 日，周四。

开场的四格：笔记本合上；委派；云不睡觉；跑着 / 需要你 / 做完 / 睡着。

## 我们是谁

Cloudflare 在造 Agent 云。基础设施：一张全球网络，加上 GPU。计算：Workers、Durable Objects、Containers。存储：KV、R2、D1。模型：Kimi、GLM、DeepSeek。他们自己的模型：Clef、Clairic。这场讲的平台建在这些原语上。来源写的是 Michelle Chen，“Cloudflare is a neolab”，AI Engineer Code Summit 2026，aie26.mchen.workers.dev。

课前他把一个真任务交给 Agent，然后离开。频道 `# cs146s-live-demo`，课前发出：在 `github.com/bhatiarajesh/cs146s-demo-shop` 里找出最不稳定的测试，修根因，开一个草稿 PR，再在这里 ping 他。Agent 回：正在做。配置沙箱，克隆仓库，找最不稳定的测试，要几分钟。几分钟后他去看线程。他没有看着它跑。这就是要点。演练记录：草稿 PR 开在 cs146s-demo-shop。最不稳定的测试是 `checkout.test.js`，在 main 上 50 次里失败 21 次。根因：一个共享的临时目录，每次调用都被清掉。同时跑的测试互相删掉收据。会话报告修好后 50/50。他自己又跑了 20 次结账：0 次失败。状态：草稿 PR，没有合并。

## 从辅助到委派

辅助帮你打字。委派帮你发出去。

| | 辅助 | 委派 |
|---|---|---|
| 工作单位 | 一轮 | 一个任务 |
| 产出 | 一份 diff | 一个带证据的 PR |
| 跑在 | 你的笔记本 | 不睡觉的基础设施 |
| 你的角色 | 在环里 | 在环上 |
| 稀缺资源 | 你的打字 | 你的注意力 |
| 失败时 | 你注意到 | 没人注意到，除非你为此设计 |

采用不是他们的问题。页上的数字：研发里 97% 在用 AI 编码工具；过去 90 天有 5,400 人用他们的 AI 工具；3 月以来 100 万次以上 AI 代码审查。引文：“No more walking around the office with a laptop cracked open.” 瓶颈是笔记本。旁边的字：别合上，Agent 还在跑。来源写在页上：Cloudflare 2026 年一季报电话会（2026 年 5 月）；cloudflare.com/connect/2026（2026 年 10 月）；blog.cloudflare.com/how-we-use-ai-with-cloudflare-os（2026 年 8 月）。

## 笔记本偷偷在做六件事

1. 触发：你按回车。
2. 状态：你的磁盘和回滚缓冲。
3. 计算：你的 CPU 和风扇。
4. 身份：你的钥匙和 cookie。
5. 网络：你的 VPN。
6. 监督：你的眼睛。

## 一张图，七条原则

Cloudflare OS v1 的后台 Agent 架构。三条进来的路，一个控制面，用完即弃的手。工作单位是一个 workspace：一段对话，一个沙箱，自己的工具和记忆。用 Workers、Durable Objects、Containers、Agents SDK 建造。Cloudflare OS v1：4 月试点，2026 年 5 月全公司。

图上的块包括：Interactions、Control Plane、Routing、Workspace Agent、User Object、Sandbox、Browser、CLI、Chat Thread、Webapp、Hooks、Task Scheduler、MCPs、Code Mode、Webfetch、Integrations、Config、Workspace Management、OpenCode、Dev server、SandboxSupervisor、OAuth Gateway、Egress Proxy、AI Gateway、Internet。六项工作仍是 Trigger、State、Compute、Identity、Network、Supervision。

1. 触发：什么都能开工。浏览器、CLI、聊天、webhook，还有内建调度器。对系统来说都只是事件。Workers routing、webhook、Agents SDK 的 `schedule()`。
2. 状态：脑子是持久的。每个 workspace 一个 Durable Object，自带 SQLite。休眠时几乎不花钱。Durable Objects、Agents SDK、`this.sql`。
3. 计算：手是一次性的。OpenCode 和开发服务器跑在容器里。一个监督者把它恢复并备份。Containers、Sandbox SDK、R2。
4. 身份：以你的身份行事，但不用你的钥匙。一个 user object 持有授权和配置。OAuth 网关持有 token，沙箱永远不持有。Durable Objects、Cloudflare Access、OAuth、GitHub App。
5. 网络：出去的每一个字节都被中介。出口代理加上凭证并记录每个请求。未知主机拿不到凭证。Sandbox SDK 的 outbound handler、Workers。
6. 监督：没人在看，所以把它做成软件。Agent 计划、分派、检查工作。每一次模型调用都经过 AI Gateway。Agents SDK、MCP、Code Mode、AI Gateway。

## 留下来的七条原则

1. 让等待免费。脑子（Durable Objects）等待时几乎不花钱，拿着对话、计划和事件。手（容器）跑的时候花钱，拿着仓库、工具和开发服务器。空闲成本决定舰队能有多大。
2. 在工作来的地方回复。聊天、CLI、webhook、日程、邮件都能开工。对 Agent 都是一个事件。它醒来，计划，行动。回答从同一条路回去：同一条线程、那个 PR、你的收件箱。线程就是 workspace。
3. 每次醒来都核对世界。脑子把任务 41 发给沙箱 7；还没结果，就再发一次。手那边沙箱 7 崩了，换成沙箱 8。来自已死沙箱 7 的迟到结果是历史，不是指令，丢掉。沙箱 8 的结果才算数。
4. 钥匙不进沙箱。沙箱没有钥匙。它做的是一次普通的 `git push`。代理检查你的授权，加上钥匙，记日志。GitHub 看到的是你。页上的简化代码跑在沙箱外面的 Worker 里：`AgentSandbox.outboundByHost` 把 `api.github.com` 交给 `addYourKey`。注明是简化的，完整代码在 B6。拥有沙箱，你得到的是一个沙箱，不是你的钥匙。文档：developers.cloudflare.com/sandbox/sdk/guides/outbound-traffic/
5. 在模型外面执行安全。请求、拦截、分类、守卫、决定、注入、审计。假定模型会被骗。设计成这无所谓。
6. 只在需要决定和失败时打断。舰队收件箱的例子：2 个需要你、3 个在跑、4 个做完。需要你的是“批准推到 payments-api”“需要 Drive 写权限，批准一次”。做完的是“不稳定测试修好了，PR 开着”。在跑的是依赖升级，可以看一眼。“我在第 4 步”不值得 ping。每一个“需要你”都要能在 30 秒内决定。其余的成批。安静是一种功能。
7. 把重复的工作变成代码。以前：同一份报告每天早上重做，每天同样的 token。以后：确定性的部分写成脚本。模型只读变了的部分。更便宜、更快、答案一样。“最便宜的 token 是你从未花掉的那个。”

原则 7 用在工具上，就是 Code Mode：模型写出 API 调用。普通工具调用把每个工具的定义事先放进上下文。Cloudflare API 当原生工具：2,500 多个端点，每个一个工具，约 117 万 token。一个典型的 MCP 服务器，GitLab 34 个工具，约 1.5 万 token。Code Mode 两个工具：`search()` 和 `execute()`，约 1,000 token，API 再大也一样。示例是列出打开的 merge request，滤出更新超过 14 天且不是草稿的，在隔离环境里跑，回来的是 6 个过期 MR，不是 400 个。来源：blog.cloudflare.com/code-mode-mcp（2026 年 2 月）；token 数用 tiktoken 测；GitLab MCP 的数字来自他们的内部栈。

原则 1 用在舰队上：一个编排者，很多会话。等待是免费的，所以一个人可以同时跑几十个 Agent。编排者计划、分派、掌舵、验证。一块工作一个会话。完成会唤醒编排者。从不轮询。例子：迁移 API 客户端（在跑）、批准 schema 变更（需要你）、等 CI（睡着）、文档修复（做完）。

## 从告警到草稿 MR

试点里的一条 issue 到 PR 流水线，在任何人醒来之前：发现（告警唤醒一个 workspace）→ 理解（追踪、部署、拥有这段代码的人）→ 改（复现、修复、加测试）→ 验证（测试、lint、AI 审查）→ 交回（草稿 MR 加摘要）→ 人（审查、合并或改方向）。信任是在记录里赚来的。

好的委派听起来像什么（从试点会话改写）：

- 给出证据：“做完了。之前 50 次失败 7 次，之后 200 次失败 0 次。原因：共享临时目录。”
- 在范围边界上问：“这改了一个你没要求的公开 API。继续，还是开一个 issue？”
- 承认估计错了：“提醒：这是我报价的 4 倍范围。收窄修复、重构，还是停？”

## 从 v1 到 v2

从容器里的一个 harness，到一个操作系统。默认零能力。Gatekeeper Workers 在每项能力上做策略检查。策略跟着数据走，私有数据保持私有。应用是 Workers，各自有 SQLite。建造块：Dynamic Workers、Durable Object Facets、Gatekeepers，开源。来源仍是 2026 年 8 月那篇 how-we-use-ai-with-cloudflare-os。

如果明天就造：把七条原则再列一遍。

不只是他们。“Everybody’s building roughly the same stuff.” Justin Schroeder，Standard Agents，Cloudflare Connect 2026。对照表：

| 需要 | Standard Agents | Cloudflare OS v1 |
|---|---|---|
| 持久状态 | 每个线程一个 Durable Object | 每个 workspace 一个 agent |
| 自己醒来 | SQLite 里的闹钟队列 | 一个闹钟上的 `schedule()` |
| 熬过部署 | 看门狗重新触发闹钟 | 每次醒来都对账 |
| 不可信代码 | Dynamic Workers | Code Mode、沙箱 |

来源：“Building durable agents with Durable Objects”，Cloudflare Connect 2026，youtube.com/watch?v=VBsqp3NutAE。

公开问题，欢迎来做：验证（不读每一行也能对吗？）；打断策略（何时问，何时自己决定？）；信息流控制（数据允许去哪？）；多人权威（三个人，一个 Agent，用谁的权限？）；恰好一次的副作用（邮件和部署的安全重试）；自愈环境（自己修好自己的 workspace）。

结束：后台 Agent 是一个里面放了语言模型的分布式系统问题。到这里，它不再是一个助手，而开始成为一个系统。

继续读（页脚原样）：

- blog.cloudflare.com/internal-ai-engineering-stack（第 6 周已有全文）
- blog.cloudflare.com/how-we-use-ai-with-cloudflare-os
- blog.cloudflare.com/code-mode-mcp
- developers.cloudflare.com/agents/harnesses
- developers.cloudflare.com/sandbox
- github.com/cloudflare/cloudflare-os

Rajesh Bhatia · linkedin.com/in/rajeshbh。幻灯片：off-the-laptop.rajesh.workers.dev。实习招聘：cloudflare.com/careers。页脚：PDF 链到 `/off-the-laptop-slides.pdf` · Recording soon · LinkedIn · X。
