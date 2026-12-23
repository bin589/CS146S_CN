# Week 8 · 后台 Agent（Fall 2026）

> 对应课程：**11/10（周二）** 后台 Agent：异步启动任务；**11/12（周四）** 嘉宾 Rajesh Bhatia（Senior Director @ Cloudflare）。
> 抓取时间：2026-12-01。2026-12-23 复核：大纲、阅读、11/10 幻灯片文字和公开 HTML 未改；补收了页脚早已链接、上次未下载的 PDF。原文版权归各作者／课程方所有。

幻灯片、嘉宾页及中文译文的对照表见 [Fall 2026 课程资料索引](../README.md)。

## 参考资料

> 与 PPT 重叠的篇目只存放在 `PPT引用外链/`，本表直接链过去。

| # | 大纲上的名称 | 原文 | 英文存档 | 中文翻译 |
|---|---|---|---|---|
| 1 | Spotify: From Migration Scripts to Agent Fleets | [engineering.atspotify.com](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1) | [en.md](./参考资料/Spotify%20Honk%20Part%201%20en.md) | [zh.md](./参考资料/Spotify后台编码Agent-Honk上.md) |
| 2 | Stripe: From Slack Message to Review-Ready PR | [stripe.dev](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) | [en.md](./参考资料/Stripe%20Minions%20en.md) | [zh.md](./参考资料/Stripe的Minions.md) |
| 3 | Ramp: Giving Agents the Tools to Prove Their Work | [builders.ramp.com](https://builders.ramp.com/post/why-we-built-our-background-agent) | [交叉链接](./参考资料/Ramp%20Inspect%20en.md) | [交叉链接](./参考资料/Ramp自建后台Agent.md) |
| 4 | LangChain: Inside an Open-Source Software Factory | [github.com/langchain-ai/open-swe](https://github.com/langchain-ai/open-swe) | [en.md](./PPT引用外链/LangChain%20open-swe%20Robin%20en.md) | [zh.md](./PPT引用外链/LangChain的Robin.md) |

## 各篇要点

1. **Spotify Honk，第一篇**（2025-11-06，Max Charas、Marc Bruggmann）— 从迁移脚本走到后台编码 Agent。文中：1,500 多个已合并 PR，省下 60–90% 的时间，2024 年中以来大约一半的 Spotify PR 由自动化完成。第二篇、第四篇没有顺着抓。
2. **Stripe Minions**（Alistair Gray，2026-02-09）— 正文取自页面 `__NEXT_DATA__`。一周 1,000 多个 PR；goose 的分叉；Toolshed 400 多个 MCP 工具；devbox 约 10 秒；最多两轮 CI；300 万测试。第二篇没有抓。
3. **Ramp** — 大纲现在指向 builders.ramp.com。该站是一个 JS 壳。包里的正文与第 5 周已经归档的 engineering.ramp.com 文章相同，开头是 “We built our own background coding agent: Inspect.” 作者元数据：Zach Bruggeman、Jason Quense、Rahul Sengottuvelu，2026-01-12。全文不重复，只交叉链接。
4. **open-swe** — 大纲仍用这个仓库名。抓到的 README 标题是 Robin，“an open-source software factory built on Deep Agents”。只收了 README。11/10 幻灯片第 6–8 页也引用它，所以放在 `PPT引用外链/`。

## 课时

- **11/10** [英文逐页](./1110-background-agents%20en.md) · [中文](./1110-后台Agent.md) · [PPTX](./1110-background-agents%20en.pptx)。16 页。课程事务：第 3 次开源贡献周日截止；嘉宾 Rajesh Bhatia，STLC 111。内容从补全 / 同步 / 后台的效率数字，到自建平台（一周 1,000 多个 PR）、沙箱、Slackbot 架构图、Agent 团队、生成者–验证者。Agent 团队文档不重复，链到第 5 周 [Claude Code Agent Teams](../week5/PPT引用外链/Claude%20Code%20Agent%20Teams%20en.md)。
- **11/12** 公开幻灯片页 [英文抽出](./1112-off-the-laptop%20en.md) · [中文](./1112-嘉宾Rajesh-Bhatia.md) · [HTML](./1112-off-the-laptop%20en.html)。2026-12-23 补收 PDF：[PDF](./1112-off-the-laptop%20en.pdf) · [英文逐页](./1112-off-the-laptop-pdf%20en.md) · [中文](./1112-嘉宾Rajesh-Bhatia幻灯片PDF.md)。`pypdf` 读出 35 页，页脚编号 1–29。PDF 元数据 CreationDate 是 2026-11-12。页脚只有 Recording 标着 “soon”；2026-12-01 笔记把 PDF 也写成 “soon”，那是写错了。当天重下的 HTML 与已归档快照 SHA-256 相同。LinkedIn 公开页另存：[英文](./1112-rajesh-bhatia%20en.md) · [中文](./1112-嘉宾Rajesh-Bhatia-LinkedIn.md)。职位字段被打码；“Senior Director” 来自大纲和幻灯片卡片，没有回填进 LinkedIn 职位栏。2026-11-27 帖子里的 lnkd.in 短链没有解析成这份 workers.dev 幻灯片，两份分开存。

## 没有收录的内容

- `11-10-26-transcript.txt`、`11-12-26-transcript.txt` 及补零、`-2026-transcript.txt` 变体，2026-12-01 和 2026-12-23 均为 HTTP 404。
- 11/12 页脚的 Recording 在 2026-12-23 仍是 “soon”。没有公开录像文件。

## PPT 引用外链

> 抓取：2026-12-01。只收 11/10 PPTX 里的外链。YouTube 本周幻灯片没有单独视频。产品首页只收标题和描述。

| 主题 | 原文 URL | 英文存档 | 中文版 |
|---|---|---|---|
| LangChain / Robin（大纲阅读，也在幻灯片里） | [github.com/langchain-ai/open-swe](https://github.com/langchain-ai/open-swe) | [en.md](./PPT引用外链/LangChain%20open-swe%20Robin%20en.md) | [zh.md](./PPT引用外链/LangChain的Robin.md) |
| Coder / Vercel Sandbox / Daytona / E2B / Modal | 各产品首页 | 见各 `* homepage en.md` | [沙箱站点快照.md](./PPT引用外链/沙箱站点快照.md) |
| Gitpod（README：已更名为 Ona） | [github.com/gitpod-io/gitpod](https://github.com/gitpod-io/gitpod) | [en.md](./PPT引用外链/Gitpod%20README%20en.md) | 中文要点在 [沙箱站点快照.md](./PPT引用外链/沙箱站点快照.md) |
| Claude Code Agent 团队（第 5 周已有） | [code.claude.com/docs/en/agent-teams](https://code.claude.com/docs/en/agent-teams) | [第 5 周](../week5/PPT引用外链/Claude%20Code%20Agent%20Teams%20en.md) | [第 5 周](../week5/PPT引用外链/Claude-Code-Agent团队.md) |
| Walden Yan：多 Agent 什么真的有效 | [x.com/walden_yan/status/2047054401341370639](https://x.com/walden_yan/status/2047054401341370639) | [en.md](./PPT引用外链/Walden%20Yan%20Multi-Agents%20en.md) | [zh.md](./PPT引用外链/Walden-Yan多Agent什么真的有效.md) |

11/12 幻灯片页脚的 `blog.cloudflare.com/internal-ai-engineering-stack` 已在第 6 周：[英文](../week6/PPT引用外链/Cloudflare%20Internal%20AI%20Engineering%20Stack%20en.md) · [中文](../week6/PPT引用外链/Cloudflare内部AI工程栈.md)。同页其余链接（how-we-use-ai-with-cloudflare-os、code-mode-mcp、agents/harnesses、sandbox、cloudflare-os、演示仓库）写在中文讲义里，这次没有再各做一份快照。
