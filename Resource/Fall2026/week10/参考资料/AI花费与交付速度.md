# 软件工程师的 AI 花费，回报是什么？

> **非官方中文整理**。大纲链接：<https://substack.com/home/post/p-221357696>
> 落地页标题：Gergely Orosz，《The Pragmatic Engineer》，“What’s the ROI of software engineers’ spending on AI?”，2026-10-20，标为 Paid。
> [英文存档](./AI花费与交付速度%20en.md)
> 抓取：2026-12-23。大纲名称是 “Does AI Spending Translate to Faster Shipping?”。这里只保留公开可见部分。Big Tech 一节之后页面写 “This post is for paid subscribers”。付费后文不补写。图表未下载。版权归原作者所有。

副题：今年多数公司的 AI 花费大幅上升，但它真的改变了交付速度和 PR 产出吗？作者分析了 27 家公司的数据。

## 付费墙之前的公开文字

一位工程师的公司正在核查自己的 AI 工具花费，问作者其他公司每位工程师花多少，以及花 AI 前后的 PR 吞吐。作者访谈了 27 个工作场所的工程负责人和资深以上工程师，并收集了 CodeRabbit 与 Gitar 的汇总数据。

### 1. CodeRabbit 与 Gitar

CodeRabbit：周 PR 增加 113%；开发者平均每周创建的 PR 超过一年前的两倍。月 PR 增加 127%。同一组 20,000 名开发者，增加几乎一样，为 128%。

Gitar（Sonar 的 AI 代码核验 Agent）给出数百家客户的每周每人 PR，并按频率分层。作者怀疑这和文化有关：新人会跟上当地节奏，无论当地把每周约 5 个 PR 当高产，还是每周向生产交付 20–30 个 PR。

### 2. 27 家公司的花费模式

多数名称按要求匿名。

- 公司规模和 AI 花费无关。一家 2 人 .NET 创业公司花 3,000 美元/月/人；一家有 1,500 名工程师的上市公司把上限设在 150 美元/月。
- 花费在夏天见顶，之后下降。六七月几乎所有公司月花费最高；走 API 套餐的，成本大约腰斩。多数公司把原因归于 Opus 5.5 和转向开源模型。
- 中高花费者普遍有上限，追加需要说明。多数人说上限容易绕开。
- 订阅掩盖了具体成本，但部分补贴正在结束。有公司说账单可能涨 5–10 倍。
- 在这份有限数据里，Claude 和 Opus 5.5 最常被提到。Cursor、Codex、GitHub Copilot 也被提到。

### 3. 高花费者（每月 1,000 美元以上）

公开细节包括：

- 量化交易公司，约 5,000 人（约 2,000 名开发者）：9 月总花费每月 800 万美元，相对 1 月的每月 50 万美元是 16 倍。人均从约 80 美元升到 1,600 美元。花费主要去 Claude；最大花费者是交易员，不是开发者。每人上限 25,000 美元。回报按交易台盈亏算。
- 欧洲 2 人 .NET 创业公司 Ix Technologies：3,000 美元/月/人。约 60 PR/人/周。PR 频率上升 5–10 倍。联合创始人 Rogier van der Hee。
- D 轮酒店业，约 200 名工程师：默认上限 1,500 美元/人/月。PR 频率变化不大。
- 上市 SaaS，约 600 名工程师：预算上限 1,200 美元/月/人。不到 5% 的人碰到上限。PR 量上升，合并速度变化不大。人工审查仍能抓住不必要或过大的改动。收益被点名为分诊、调研、POC。原话：“Overall, I personally see accelerated slop produced all around me.”
- 上市公司，约 5,000 名以上开发者：平均 1,000 美元/人/月。PR 频率约 2 倍，从每周约 4 个到约 8 个。
- 上市公司，5,000 人：软上限 1,000 美元/人/月。后端工程师约 1,500；团队负责人 / Staff+ 约 2,500。PR 频率持平；PR 体积 3 倍。
- AI SaaS，约 100 人：每人每月 2,000 美元额度。公开的 #ai-limits Slack 频道。速度不变。
- 跨国企业，1 万人以上：硬上限 4,000 美元/人/月。平均花费感觉像 1,000。其中一个团队：1 月以来 PR 频率 4 倍，被一名工程师拉高；2/3 月以来每月关闭的用户故事 3 倍。

### 4. 大型科技公司的 AI 花费

公开页这样开头：“Some of the most ‘AI-pilled’ places are in Big Tech, which is also home to some of the least ‘AI-pilled’ approaches of all. Here are details about Meta, NVIDIA, and Apple:”

然后是：“This post is for paid subscribers”。

付费墙前可见的目录还列了中等花费者（300–500 美元/月/人）和低花费者（低于 300 美元/月/人，包括 Lendscape、Lonestone、Paulina24）。这些后文不在这次抓到的公开 HTML 里。
