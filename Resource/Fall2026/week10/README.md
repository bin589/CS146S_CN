# Week 10 · AI 原生团队与未来（Fall 2026）

> 对应课程：**12/1（周二）** 建设 AI 原生团队；**12/3（周四）** 软件品味，以及还留给人的是什么。
> 核对时间：2026-12-23。原文以课程官网为准。
>
> 2026-12-01 时这一周没有阅读列表，周二、周四也没有幻灯片链接。2026-12-23 的公开大纲补上了四篇阅读和两份幻灯片。没有嘉宾链接。

对照表见 [Fall 2026 课程资料索引](../README.md)。

## 大纲上的主题

- MCP 门户，以及集中的、带权限的工具访问
- LLM 网关、模型路由与成本优化
- 组织级落地模式
- 软件品味，以及人的判断仍然在的位置

2026-11-05 本地大纲把这一周叫 “The Software Factory + The Future”。公开大纲现在把软件工厂放在第 9 周。

## 参考资料

> 与 PPT 重叠的篇目只存放在 `PPT引用外链/`，本表直接链过去。

| # | 大纲上的名称 | 原文 | 英文存档 | 中文翻译 |
|---|---|---|---|---|
| 1 | SlopCodeBench: Measuring Code Quality Over Time | [scbench.ai](https://scbench.ai) | [en.md](./参考资料/SlopCodeBench%20en.md) | [zh.md](./参考资料/SlopCodeBench.md) |
| 2 | Does AI Spending Translate to Faster Shipping? | [substack.com](https://substack.com/home/post/p-221357696) | [en.md](./参考资料/AI花费与交付速度%20en.md) | [zh.md](./参考资料/AI花费与交付速度.md) |
| 3 | Steps of AI Adoption | [claude.ai/artifact](https://claude.ai/artifact/QhDZmzvWmorjQD65d1Emxa) | [en.md](./参考资料/Steps%20of%20AI%20Adoption%20en.md) | [zh.md](./参考资料/AI采用的步骤.md) |
| 4 | Uber Engineering: Managing AI Coding Costs | [x.com/ubereng](https://x.com/ubereng/status/2093444169037762840) | [交叉链接](./参考资料/Uber工程-管理AI编码成本%20en.md) | [交叉链接](./参考资料/Uber工程-管理AI编码成本.md) |

## 各篇要点

1. **SlopCodeBench** — 首页快照。v1.0，36 个问题，196 个检查点，22 个模型。首页前十的孤立解题率最高是 GPT 5.6 SOL / Codex 的 32.1%。12/3 幻灯片写 “16.3% SOTA”，这个数字不在首页前十表里，两处按原文分别保留。论文和题库没有下载。
2. **AI 花费与交付速度** — 大纲链接落到 Gergely Orosz 2026-10-20 的付费文 “What’s the ROI of software engineers’ spending on AI?”。公开部分写到 Big Tech 一节开头，随后是 “This post is for paid subscribers”。付费后文不补写。公开部分：CodeRabbit 周 PR +113%；27 家公司里规模和花费无关；高花费者从量化公司到 2 人 .NET 店。
3. **Steps of AI Adoption** — Boris Cherny，2026-07-16。curl 只拿到外壳；表是浏览器渲染后读出的。五步：Gated、Assisted、Parallel、Supervised autonomy、AI-native。Agent 数量从 0 到约 1,000+。
4. **Uber** — 大纲阅读，也出现在 12/1 第 18 页备注，所以全文在 `PPT引用外链/`。文章标题是 “Running a Software Factory Efficiently at Uber Scale”。超过 70% 的 PR 归因于 Agent；2 月到 8 月周活 7 倍、请求 9.4 倍；每会话成本比 6 月峰值低 52%。正文来自 FxTwitter 聚合，插图未下载。

## 课时

- **12/1** [英文逐页](./1201-ai-native-team%20en.md) · [中文](./1201-AI原生团队.md) · [PPTX](./1201-ai-native-team%20en.pptx)。20 页。课程事务：第 4 次开源贡献本周日截止；期末项目 12/10；展览 12/10 晚上 7–10 点。内容是 LLM 网关、MCP 门户、组织知识库、供应链与 Agent 威胁、token 治理、模型路由，以及采用 / 吞吐 / 单位成本 / 质量四类指标。第 17 页是成本–通过率散点图。
- **12/3** [英文逐页](./1203-software-taste%20en.md) · [中文](./1203-软件品味与工程的未来.md) · [PPTX](./1203-software-taste%20en.pptx)。18 页。课程事务：开源贡献本周日截止；期末和展览日期同上，并写 Invite your friends。内容是课程回顾、软件品味、基准（含 SlopCodeBench）、Agent 开放问题、仍留下的角色、技能保质期，以及 Sutton 的苦涩教训。

## 没有收录的内容

- `12-1-26-transcript.txt`、`12-3-26-transcript.txt`，以及补零、`-2026-transcript.txt`、`-26.txt` 等邻近命名，2026-12-01 和 2026-12-23 均为 HTTP 404。
- `/materials/`、`/sitemap.xml`、`/robots.txt`、`/syllabus` 也是 404。大纲仍在首页 Syllabus 标签对应的前端数据里。
- 12/1 备注里的 Claude artifact `LeyGHhbvcZfpxokF4xVJkK` 在 2026-12-23 是登录墙，没有正文。
- 没有嘉宾页。这里不编造转写或未公开幻灯片。

## PPT 引用外链

> 抓取：2026-12-23。产品页只收标题和页上说法。GitHub 只收 README。X Article 正文来自 FxTwitter 聚合。

| 主题 | 原文 URL | 英文存档 | 中文版 |
|---|---|---|---|
| Cloudflare / Vercel / Ramp / Factory / Cursor 网关与路由器；MCP 门户；Prefect Horizon | 各产品页，见快照 | [en.md](./PPT引用外链/网关与路由器站点快照%20en.md) | [zh.md](./PPT引用外链/网关与路由器站点快照.md) |
| vercel-labs/deepsec（第 6 周已有） | [github.com/vercel-labs/deepsec](https://github.com/vercel-labs/deepsec) | [第 6 周](../week6/PPT引用外链/vercel-labs-deepsec仓库%20en.md) | [第 6 周](../week6/PPT引用外链/vercel-labs-deepsec仓库.md) |
| Cloudflare Internal AI Engineering Stack（第 6 周已有；12/1 备注引用） | [blog.cloudflare.com](https://blog.cloudflare.com/internal-ai-engineering-stack/) | [第 6 周](../week6/PPT引用外链/Cloudflare%20Internal%20AI%20Engineering%20Stack%20en.md) | [第 6 周](../week6/PPT引用外链/Cloudflare内部AI工程栈.md) |
| Uber 软件工厂成本（大纲阅读，也在 12/1 备注） | [x.com/ubereng](https://x.com/ubereng/status/2093444169037762840) | [en.md](./PPT引用外链/Uber软件工厂成本%20en.md) | [zh.md](./PPT引用外链/Uber软件工厂成本.md) |
| Factory：Introducing Agent Effectiveness | [x.com/FactoryAI](https://x.com/FactoryAI/status/2087973940656582984) | [en.md](./PPT引用外链/Factory%20Agent%20Effectiveness%20en.md) | [zh.md](./PPT引用外链/Factory的Agent%20Effectiveness.md) |
| 12/1 备注里的 Claude artifact | [claude.ai/artifact](https://claude.ai/artifact/LeyGHhbvcZfpxokF4xVJkK?sk=P_DblS9QWcL73AsbH3I9vQ) | [登录墙说明](./PPT引用外链/Claude%20artifact%20登录墙%20en.md) | [中文](./PPT引用外链/Claude-artifact登录墙.md) |
| awesome-scalability | [github.com/binhnguyennus/awesome-scalability](https://github.com/binhnguyennus/awesome-scalability) | [en.md](./PPT引用外链/awesome-scalability%20README%20en.md) | [zh.md](./PPT引用外链/awesome-scalability.md) |
| Katelyn Lesse：工程师的新问题 | [x.com/katelyn_lesse](https://x.com/katelyn_lesse/status/2114542280535318557) | [en.md](./PPT引用外链/Katelyn%20Lesse%20工程师的新问题%20en.md) | [zh.md](./PPT引用外链/Katelyn-Lesse工程师的新问题.md) |

Factory 产品页上的 63% 生产节省，和 6 月新闻稿里的 20–25%，是两份页面各自印出的数字，快照里分开写。`https://www.prefect.io/horizon` 在 2026-12-23 跳到 FastMCP Gateway 页。
