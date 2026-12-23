# Week 9 · 软件工厂（Fall 2026）

> 对应课程：**11/17（周二）** 软件工厂与自改进软件系统；**11/19（周四）** 嘉宾 Michele Catasta。大纲职称是 President @ Replit。
> 抓取时间：2026-12-01。2026-12-23 再核：11/17 幻灯片文字未改；11/19 LinkedIn 仍是 HTTP 999 登录墙，没有幻灯片链接。原文版权归各作者／课程方所有。
>
> 这一周的大纲已经换过。2026-11-05 本地大纲里的 “Building an AI-Native Team”、Elad Gil、Amjad Masad 不在现在的公开大纲上。

对照表见 [Fall 2026 课程资料索引](../README.md)。

## 参考资料

| # | 大纲上的名称 | 原文 | 英文存档 | 中文翻译 |
|---|---|---|---|---|
| 1 | From Issue to Pull Request: A Warp Factory Example | [warp-factory-examples](https://github.com/warpdotdev/warp-factory-examples/tree/main/examples/02-sdlc-issue-to-pr) | [en.md](./参考资料/Warp%20issue%20to%20PR%20example%20en.md) | [zh.md](./参考资料/Warp从Issue到PR.md) |
| 2 | The Software Factory | [software-factory.dev](https://software-factory.dev) | [en.md](./参考资料/The%20Software%20Factory%20en.md) | [zh.md](./参考资料/软件工厂站点.md) |
| 3 | OpenInspect | [openinspect.dev](https://openinspect.dev) | [en.md](./参考资料/OpenInspect%20en.md) | [zh.md](./参考资料/OpenInspect.md) |
| 4 | WarpBench: Evaluating Coding Agents | [warp.dev](https://warp.dev/factories/benchmarks/warpbench) | [en.md](./参考资料/WarpBench%20en.md) | [zh.md](./参考资料/WarpBench.md) |

## 各篇要点

1. **Issue 到 PR 示例** — 只收了该目录的 README。Agent：FOREMAN、TRIAGE、SPEC、IMPLEMENT、REVIEW，外加自定义的 mobile-build。Runner 规格按 README 保留。过滤是 AND；标签 `factory:Acme`；处理 `warp` 和 `warp-factory`。
2. **software-factory.dev** — 跳到 www。页面上同时有两套数字，不合并：688 个 PR / 88% 自主 / 77,424 行 / 100% CI 绿；以及收官数字 375 个 PR / 5 万行以上 / 16 个自动化 / 1,067 个测试 / 87% 自主 / PR 到合并中位 4.9 分钟。Ona / Memo 直播写的是 4 月 13–24 日。
3. **OpenInspect** — 大纲用这个名字。打开的页面标题是 “Background Agents - Let Your Whole Team Ship Code”。正文没有出现 “OpenInspect” 这几个字，归档不补回去。技术栈按页面：Cloudflare Workers 与 Durable Objects 做控制面，Modal 做数据面，Next.js 客户端，MIT。
4. **WarpBench** — Zach Lloyd，页面日期 2026-09-02。每个 PR 的成本从 80 美元到 30 美元。基准：3 小时 46 分，2,130.57 美元。页面上的模型名按原文保留：Opus 5、GPT-5 Sol、Gemini 3.7、Grok 4.6、GLM 5.3 flash。任务符合度从 69% 到 87%。后文认为 GPT 5.6 Sol 更好，并预期大约再改善 25%。帕累托图没有下载。

## 课时

- **11/17** [英文逐页](./1117-software-factory%20en.md) · [中文](./1117-软件工厂.md) · [PPTX](./1117-software-factory%20en.pptx)。17 页。课程事务：作业 6 本周日截止；嘉宾 Michele Catasta，President @ Replit。讲者备注里的工厂流程从 1 数到 10 时跳过了 7，pptx 里就是这样，译文保留这个空档。备注还说 Zach 的成本数字在不同来源里不一致，只当趋势讲。
- **11/19** 大纲只有 LinkedIn：<https://www.linkedin.com/in/michelecatasta>。抓取得到 HTTP 999 的登录墙，1,530 字节，不是资料页。[英文说明](./1119-michele-catasta%20en.md) · [中文](./1119-嘉宾Michele-Catasta.md) · [HTML](./1119-michele-catasta%20en.html)。没有幻灯片链接。不补写简介。

## 没有收录的内容

- `11-17-26-transcript.txt`、`11-19-26-transcript.txt` 及补零、`-2026-transcript.txt` 变体，2026-12-01 和 2026-12-23 均为 HTTP 404。
- 11/19 没有公开幻灯片、录像或讲义。LinkedIn 在 2026-12-23 仍返回 HTTP 999、1,530 字节，SHA-256 与 2026-12-01 快照相同。

## PPT 引用外链

> 抓取：2026-12-01。YouTube 只记元数据，没有下视频，也没有逐句字幕。爬–走–跑的 X Article 与 warp.dev 上的同题博客是同一篇，只存一份。

| 主题 | 原文 URL | 英文存档 | 中文版 |
|---|---|---|---|
| Spotify Honk 第三篇 | [engineering.atspotify.com](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3) | [en.md](./PPT引用外链/Spotify%20Honk%20Part%203%20en.md) | [zh.md](./PPT引用外链/Spotify-Honk第三篇.md) |
| 爬、走、跑 | [X](https://x.com/zachlloydtweets/status/2099941244063432720) · [博客](https://www.warp.dev/blog/adopting-the-software-factory-model-crawl-walk-run) | [en.md](./PPT引用外链/Crawl%20walk%20run%20en.md) | [zh.md](./PPT引用外链/爬走跑.md) |
| 我们现在是工厂工程师 | [X](https://x.com/zachlloydtweets/status/2069789929073262945) | [en.md](./PPT引用外链/Factory%20engineers%20memo%20en.md) | [zh.md](./PPT引用外链/我们现在是工厂工程师.md) |
| 推出软件工厂 | [warp.dev](https://www.warp.dev/blog/rolling-out-software-factories) | [en.md](./PPT引用外链/Rolling%20out%20software%20factories%20en.md) | [zh.md](./PPT引用外链/推出软件工厂的策略.md) |
| 三则视频（Eric Zakariasson；Zach Lloyd 两场） | YouTube | 三个 `en.md` | [三则视频.md](./PPT引用外链/三则视频.md) |

第 12 页引用的 Honk 第三篇写：评判者否决大约四分之一的会话，否决时 Agent 大约一半时候能改回来；最常见的触发是走出提示。这是文章里的内部指标，不是课堂转写。
