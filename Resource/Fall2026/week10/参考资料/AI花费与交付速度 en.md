# What’s the ROI of software engineers’ spending on AI?

> Source: https://substack.com/home/post/p-221357696
> Landed title page: Gergely Orosz, *The Pragmatic Engineer*, “What’s the ROI of software engineers’ spending on AI?”, Oct 20, 2026, marked Paid.
> Retrieved: 2026-12-23. Syllabus label: “Does AI Spending Translate to Faster Shipping?”
> This archive keeps only the publicly visible portion. After the Big Tech section the page says “This post is for paid subscribers”. The paid remainder is not reconstructed. Charts were not downloaded. Copyright belongs to the author.

Subtitle on the page: AI spending has greatly increased at most companies this year, but has it actually changed shipping velocity and PR output? We analyse data from 27 companies – with some interesting findings.

## Public text through the paywall

A software engineer whose company is looking into its own spending on AI tools pinged me with a very timely question recently, asking what other companies spend on AI, per engineer. They were also keen to find out what the PR throughput was before and after the spending on AI at other places.

Spending on AI agents is ballooning at all the tech companies I talk with this year. With 2027 coming around fast, many companies are seeking to put a realistic number on how much they really spend on AI.

The change in PR throughput is a very simple metric, and one of those “readily-available” measurements at nearly all companies. It’s also one that probably has not been “gamed” by devs yet, and it’s possible to compare a “before AI” and “after AI” measurement with this metric.

To find out more and to try and answer the reader’s question, I asked around and got to talk with engineering leaders and senior+ engineers at 27 workplaces. I also gathered aggregate data from CodeRabbit and Gitar. This article summarizes what I found, covering stats from CodeRabbit and Gitar; AI spending patterns of 27 companies; high spenders ($1,000+ per month); AI spend at Big Tech; medium spenders; low spenders; and what’s the ROI of AI?

### 1. Stats from CodeRabbit and Gitar

CodeRabbit polled data engineers using the platform, anonymized it, and shared it. They saw a 113% increase in weekly PRs. On average, devs are creating more than twice as many PRs as they did a year ago. There is a 127% rise in monthly PRs. Tracking the same group of 20,000 developers, the increase is nearly identical: a 128% increase.

Gitar (Sonar’s AI code verification agent) shared PRs/week/dev across hundreds of customers, grouped into tiers of PR frequency. The author suspects company culture: new joiners pick up the local pace, whether that is ~5 PRs per week or 20–30 PRs to production per week.

### 2. AI spending patterns of 27 companies

Most names were anonymized by request.

- Company size and spend on AI are unrelated. A 2-person .NET startup spends $3,000/month/dev, and a publicly traded company with 1,500 engineers limits devs to $150 of AI spend per month.
- Spend peaked during the summer, and is falling. June and July saw peak monthly spend at nearly all companies, and costs have roughly halved for those on API plans. A mix of Opus 5.5 and moving to open models is the reason for the drop at most companies.
- Spending caps are common at medium-and-above spenders. Additional spend needs to be justified. Most people say the caps are easily avoided.
- Subscriptions conceal concrete AI costs, but some subsidies are ending. Several companies said subsidized AI subscriptions are ending, so they need to optimize costs or face a bill increase of 5–10x.
- Claude and Opus 5.5 seem to be the favorite models in this limited data. Cursor, Codex and GitHub Copilot were also mentioned.

### 3. High spenders ($1,000+ per month)

Public details include:

- Quant trading shop, ~5,000 staff (~2,000 devs): total spend $8M/month in September, a 16x increase on $500K/month in January. Average $1,600/dev/month, up from around $80 in January. Most spend goes to Claude; the biggest spenders are traders, not developers. Limit $25,000 per employee. ROI is the desk’s profit or loss.
- Small .NET startup, 2 devs, EU (Ix Technologies): $3,000/month/dev. About 60 PRs/dev/week. PR frequency up 5–10x. Cofounder quoted: Rogier van der Hee.
- Series D hospitality, ~200 engineers: $1,500/dev/month default cap. PR frequency has not much changed.
- Publicly traded SaaS, ~600 engineers: $1,200/month/dev budget limit. Fewer than 5% hit it. PR volume up, merge velocity not much changed. Human review still catches unnecessary or oversized changes. Gains named: triage, research, POC prototyping. Quote: “Overall, I personally see accelerated slop produced all around me.”
- Publicly traded company, ~5,000+ devs: average $1,000/dev/month. PR frequency 2x, from about 4 to about 8 PRs/dev/week.
- Publicly traded company, 5,000 employees: $1,000/dev/month soft cap. Backend engineers around $1,500/month; team leads / Staff+ around $2,500/month. PR frequency flat; PR size 3x.
- AI SaaS, ~100 employees: $2,000/month/dev allowance. Public #ai-limits Slack channel. Velocity unchanged.
- Multinational, 10K+ employees: $4,000/dev/month hard cap. Average spend feels like $1,000. One team: PR frequency 4x since January, skewed by one engineer; 3x more user stories closed per month since Feb/March.

### 4. AI spend at Big Tech

The public page starts this section with: “Some of the most ‘AI-pilled’ places are in Big Tech, which is also home to some of the least ‘AI-pilled’ approaches of all. Here are details about Meta, NVIDIA, and Apple:”

Then: “This post is for paid subscribers”.

The table of contents visible before the paywall also lists medium spenders ($300–500/month/dev) and low spenders (below $300/month/dev, including Lendscape, Lonestone, Paulina24). Those later sections were not in the public HTML captured here.
