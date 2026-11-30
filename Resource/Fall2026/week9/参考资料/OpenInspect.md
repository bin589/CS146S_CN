# openinspect.dev

> 课程阅读标题：OpenInspect
> 原文：<https://openinspect.dev/>
> 抓取时间：2026-12-01
> **非官方中文整理**。当日公开页的标题是 “Background Agents”，正文没有出现 “OpenInspect” 这几个字。下面只译页面上的话，不把大纲名字写进产品描述。版权归原站点所有。

页面说这是后台编码 Agent 的开源框架：从代码到测试到合并的 PR，自动完成。午夜开一个会话，早餐时审 PR。开源、可自托管。示例界面写着 3 个 Agent 在跑。

主张是让整个团队发代码，不只是工程师。PM 可以自己修 bug 而不是建工单；设计师可以改 UI 而不等工程排期。页面上的例子是 Slack 里 PM 说移动端结账按钮太小，Agent 回复并开出 PR #847。

几段营销文案：

- 零设置。贡献者不需要本地环境、包管理器或数据库。每个会话预配置完整栈。示例写 “Ready in 8 seconds”。
- 跳过工单队列。请求变成 PR，不是积压。
- 无限并发。每个成员可以并行开会话，不需要本地机器。
- 在你已经工作的地方工作：Slack、Chrome 扩展、基于网页的 VS Code、手机。会话保持同步。
- 会话自带多人。把会话 URL 分享给同事。
- “它只需要为你的代码工作。”现成 Agent 试图到处工作，结果哪里都不出色。页面上的数字：使用后台 Agent 的团队里 30% 的 PR 来自非工程师；从想法到 PR 是分钟不是冲刺；任何贡献者零本地设置。
- 异步：临睡前发现 bug，开一个会话，明天早上看 PR。

架构一节写的是：

- 控制面：Cloudflare Workers + Durable Objects，做会话管理、WebSocket 流和 GitHub 集成。
- 数据面：Modal 驱动的沙箱环境，跑带完整开发工具的自主编码 Agent。
- Web 客户端：Next.js，用 GitHub OAuth 监控和管理 Agent。

页脚是 MIT License，并链到 GitHub。
