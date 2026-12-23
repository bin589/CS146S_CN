# 合上笔记本：PDF 逐页

> **非官方中文翻译**。源文件：[1112-off-the-laptop en.pdf](./1112-off-the-laptop%20en.pdf) · [英文逐页](./1112-off-the-laptop-pdf%20en.md)
> 官方 URL：<https://off-the-laptop.rajesh.workers.dev/off-the-laptop-slides.pdf>
> 抓取：2026-12-23。2026-12-01 归档的 HTML 页脚已经链到这份 PDF；当时笔记把 PDF 写成 “soon”，那是写错了。`pypdf` 读出 35 页。页脚编号是 1–29；若干架构展开页共用 “10 / 29”。这不是口播转写。HTML 抽出文本仍在 [1112-嘉宾Rajesh-Bhatia.md](./1112-嘉宾Rajesh-Bhatia.md)。版权归原作者所有。
>
> PDF 文字抽出时字母被拉开，下面按可读句子翻译，不保留那种空格拉开。

## 第 1 页

CS146S · 第 8 周 · 后台 Agent。标题 Off the Laptop。副题：在 Cloudflare 设计后台 Agent。我们造了什么，以及留下来的原则。Rajesh Bhatia，Senior Director, Productivity Platform · Cloudflare。斯坦福，2026 年 11 月 12 日，周四。画面：笔记本合上；委派；云不睡觉。

## 第 2 页 · 我们是谁

Cloudflare 正在建造 Agent 云。基础设施：全球网络加 GPU。计算：Workers、Durable Objects、Containers。存储：KV、R2、D1。模型：Kimi、GLM、DeepSeek。自有模型：Clef、Clairic。这场演讲里的平台建在这些原语上。来源：Michelle Chen，“Cloudflare is a neolab”，AI Engineer Code Summit 2026。

## 第 3–4 页 · 课前演示

课前他把一件真活交给 Agent，然后离开。频道 `#cs146s-live-demo`：在 `github.com/bhatiarajesh/cs146s-demo-shop` 找出最不稳定的测试并修根因，开草稿 PR，再回来通知。几分钟后：草稿 PR 已开。最不稳定的测试是 `checkout.test.js`，在 main 上 50 次里失败 21 次。根因是一个共享暂存目录，每次调用都被清空；并行测试删掉了彼此的收据。修复后会话报告 50/50；他自己又跑了 20 次 checkout，0 次失败。状态：完成，草稿 PR，未合并。他没有盯着看。这就是重点。来自彩排。

## 第 5–6 页 · 转变

从辅助到委派。辅助帮你打字，委派帮你交付。工作单位：一轮 / 一个任务。产出：一份 diff / 一份带证据的 PR。跑在：你的笔记本 / 不会睡觉的基础设施。你的角色：在回路里 / 在回路上。稀缺资源：你的打字 / 你的注意力。失败时：你会发现 / 除非你设计过，否则没人发现。

## 第 7 页 · 背景

采用不是他们的问题。研发 97% 在用 AI 编码工具；过去 90 天 5,400 人在用他们的 AI 工具；3 月以来 100 万+ 次 AI 代码审查。瓶颈是笔记本。不要合上它，Agent 还在跑。“再也不用在办公室里端着半开的笔记本走来走去。”来源：Cloudflare 2026 年第一季度财报电话会、Connect 2026、以及 how-we-use-ai-with-cloudflare-os。

## 第 8 页 · 核心想法

笔记本暗中做了六件事：触发（你按回车）、状态（磁盘和回滚）、计算（CPU 和风扇）、身份（密钥和 cookie）、网络（VPN）、监督（你的眼睛）。

## 第 9–16 页 · 架构

一张图，七条原则。工作单位是一个 workspace：一段对话、一个沙箱、自己的工具和记忆。用 Workers、Durable Objects、Containers、Agents SDK 建造。Cloudflare OS v1：4 月试点，2026 年 5 月全公司。

六件事分别展开：

1. 触发：浏览器、CLI、聊天、webhook 和内置调度器都可以启动工作。它们都只是事件。
2. 状态：大脑是持久的。每个 workspace 一个 Durable Object，自带 SQLite。几乎不花钱就能休眠。
3. 计算：手是可丢弃的。OpenCode 和开发服务器跑在容器里。监督者负责恢复和备份。
4. 身份：以你的身份行动，但不拿你的密钥。用户对象保存授权和配置。OAuth 网关保存令牌，沙箱从不保存。
5. 网络：每一个出去的字节都被中介。出口代理加上凭证并记录每个请求。未知主机拿不到凭证。
6. 监督：没人盯着，所以把它做成软件。Agent 规划、分派并检查工作。每一次模型调用都经过 AI Gateway。

## 第 17–26 页 · 七条原则

1. 让等待免费。大脑在等待时几乎免费；手在运行时花钱。空闲成本决定舰队规模。
2. 从哪来的工作，就回到哪去。聊天、CLI、webhook、日程、邮件，对 Agent 都是同一个事件。线程就是 workspace。
3. 每次醒来都核对世界。来自已死沙箱的事件是历史，不是指令。
4. 密钥留在沙箱外。沙箱没有密钥，只做普通的 `git push`。代理检查授权、加上密钥并记录。拿到沙箱，不等于拿到你的密钥。页上代码：

```javascript
AgentSandbox.outboundByHost = {
  "api.github.com": (req, env, ctx) => addYourKey(req, env, ctx),
};
```

5. 在模型之外执行安全：请求、拦截、分类、防护、决定、注入、审计。假定模型会被骗，并设计成这不要紧。
6. 只为决定和失败打断。舰队收件箱。“我在第 4 步”不值得推送。每个“需要你”都应能在 30 秒内决定。其余的攒着。安静是功能。
7. 把重复工作变成代码。确定性部分写成脚本。模型只读变化了的部分。“最便宜的 token 是你从未花掉的那个。”

原则 7 用到工具上：Code Mode。普通工具调用会把每个工具定义预先放进上下文。Cloudflare API 作为原生工具：2,500+ 端点，一端点一工具，约 117 万 token。典型 MCP 服务器 GitLab：34 个工具，约 1.5 万 token。Code Mode：两个工具 `search()` + `execute()`，约 1 千 token，无论 API 多大。

原则 1 用到舰队上：一个编排者，多个会话。等待免费，所以一个人可以同时跑几十个 Agent。完成事件唤醒编排者，从不轮询。

## 第 27–29 页 · Issue 到 PR

从告警到草稿 MR，在任何人醒来之前。试点流程：检测、理解、修改、验证、交回、人工审查/合并/改方向。

好的委派听起来像：给出证据；在范围边界上询问；承认估计错了。例子按原文：“Done. Failed 7 of 50 runs before, 0 of 200 after. Cause: a shared temp dir.” “This changes a public API you didn't ask about. Proceed, or open an issue?” “Heads up: this is 4× the scope I quoted. Narrow fix, refactor, or stop?”

## 第 30–31 页 · 从工程师到所有人

Cloudflare OS，v1 到 v2：从容器里的 harness 到操作系统。默认零能力。Gatekeeper Workers 在每项能力上做策略检查。策略跟着数据走。私有数据保持私有。应用是 Workers，各自有 SQLite。

## 第 32–34 页 · 要点

如果明天就做：仍是那七条原则。

“大家都在造差不多的东西。”Justin Schroeder，Standard Agents · Cloudflare Connect 2026。对照表：持久状态、自行醒来、扛过部署、不可信代码。

开放问题：验证、打断策略、信息流控制、多人权限、恰好一次的副作用、自愈环境。

## 第 35 页 · 谢谢

后台 Agent 是一个里面有语言模型的分布式系统问题。从这里开始，它不再是助手，而开始成为系统。延伸阅读链接与 HTML 页脚相同。录像仍然没有出现在这份 PDF 里。
