# WarpBench

> 课程阅读标题：WarpBench: Evaluating Coding Agents
> 原文：<https://warp.dev/factories/benchmarks/warpbench>（抓取时为 <https://www.warp.dev/factories/benchmarks/warpbench>）
> 作者署名：Zach Lloyd · September 2nd, 2026
> 抓取时间：2026-12-01
> 说明：公开页可读正文。导航和页底二进制装饰已去掉。帕累托图未下载。文中的模型名按页面原文保留，未另行核实。版权归 Warp / 原作者所有。

WarpBench — Measuring Coding Agents | Warp Factories | Warp
Thursday Dec 3 - Live session: Trust coding agents with formal verification. Register →
Productsnav/Products12 links
Products
Warp FactoriesOpen infrastructure for software factoriesWarp TerminalA modern terminal for agentic codingWarp Agent CLIA powerful coding agent that works in any terminal
Features
Factories as codeBenchmarksScorersAutomationsSelf-improvement
Platform
Agents & ModelsCompute & InfrastructureIntegrationsAPIs & SDKs
Enterprisenav/Enterprise12 links
Enterprise
Overview
Security & Trust
Trust CenterSecurityPrivacy & DataBring your own LLM
Deployment
Warp-HostedSelf-HostedHybrid
Administration
Identity & AccessAgent GovernanceAdmin ControlsRoles & Permissions
Resourcesnav/Resources13 links
Explore
BlogLearnCustomer StoriesResearch & ReportsEvents
Developers
DocsChangelogGithubCommunitySupport
Company
AboutCareersPress
Pricing
Sign inSign in2 links
Warp TerminalWarp Factories
Book a demoGet startedGet started2 links
Build a software factoryRun fleets of coding agents across your SDLCDownload Warp TerminalA modern terminal designed for working with agents
$ factories benchmarksWarpBench
Measuring, testing and improving coding agents on your own codebase
# The setup## The results### Towards more specialized benchmarks#### Future steps##### Request accessRequest access
Set up your own Benchmark with Warp Factories
work email*Request access
Using Benchmarks, we reduced Warp’s internal factory cost per PR from $80 to $30
Zach Lloyd · September 2nd, 2026
With Warp Factories Benchmarking it’s now possible to build custom coding agent benchmarks on your team’s real data and workflows with a few clicks.
The advantage of internal benchmarking is grading agent performance on your real workflows, not on the typical random set of tasks that comprise public benchmarks like SWEBench and Terminal Bench. In addition, public benchmarks tend to be saturated and unreliable because their task sets have leaked into the training data of most models.
Warp Factories makes it easy to set up these benchmarks based on actual past agent runs; it has all the infra for curating task sets, replaying them, varying model and harness mix, presenting results and feeding those back into the factory as custom model routers.
Below is a deep dive on how we used this infrastructure to create an internal benchmark we call WarpBench that we used to set our default model mix and lower our internal cost per PR from $80 to $30.
# The setup
In order to optimize the default implementation model we use in our factory, we created an internal benchmark called WarpBench. To build the task set, we asked our foreman agent to search over our corpus of past agent runs looking for a representative set of 30 tasks at different levels of scope; roughly S, M, L, XL. The tasks span both our server codebase (golang, react) and our client (rust), and represent a range of coding tasks - from UI changes to database updates, server business logic, and systems programming tasks.
Once the task set was curated, we picked a set of models to test, with a mix of lab and open-weight (Opus 5, GPT-5 Sol, Gemini 3.7, and Grok 4.6, GLM 5.3 flash). We used Warp Agent as the harness, although in future iterations we plan on also testing Claude Code and Codex directly, since our infra supports other agents.
It took less than 30 minutes of setup work to create the benchmark using the built-in primitives in Warp Factories. The same method works out of the box for any factory on our platform.
The actual benchmarks run by recreating the state of the curated tasks and re-launching them in sandboxes with the original environment. We achieve this by using git to rehydrate not just the original code, but also fix the factory configuration at a point in time. Since our factories are defined as code, this ensures that agent definitions, skills, etc. are all constant across tests. We then use our built-in scorers (LLM-as-a-judge) to score the runs along different dimensions like cost, quality, verbosity and custom dimensions.
Without these primitives it would have taken months of engineering work to gather the traces, build the replay and LLM-as-a-judge functionality, build the data analysis, generate the pareto charts, etc. We know from experience testing our harness on public benchmarks like Terminal-Bench (previously #1) and SWE-bench (#3) how much work this is, but also how valuable benchmarking is for improving harness performance.
## The results
The benchmarks took 3h 46m to run and cost $2,130.57. We don’t recommend running benchmarks often because of the cost, but rather running them when new models come out or when you make significant changes to other inputs like your code, skills, MCPs, etc. You also can make very targeted benchmark sets for specific types of tasks, which tend to cost less. I’ll cover how we do this in another article.
We’ve iterated on the benchmarks over the last two weeks, and applied the results to save a bunch of money so far.
Our first iteration was on a set of targeted simple UI and backend tasks - these showed that Grok 4.6 (high) was the best model (at the same quality, but half the cost) so about a week ago we made that the primary implementation agent (note that developers can deviate from this if they want). Prior to Grok 4.6 (high) we were using Warp’s “auto (genius)” routed model, which for complex tasks routes most frequently to Opus 5. The result was a drop from about $80 to $30 per completed PR, with no measured or anecdotal drop in agent quality.
As a quality check, we looked not only at merge rate (which stayed constant), but also at our internal scorer agents that rate agent runs using LLM-as-a-judge on quality and correctness, amongst other dimensions. Our task compliance scores went up after the change, from 69% to 87%.
We expanded the benchmarks earlier this week, and now believe that GPT 5.6 Sol is even better from a cost/quality tradeoff. Here’s the pareto graph from the more comprehensive benchmark run:
We just made this the default implementation agent yesterday and are letting the results bake, but we expect about another 25% improvement (there’s some variance here).
### Towards more specialized benchmarks
The next steps are to try to refine these benchmarks into different task sets that we can effectively model-route on. It’s relatively simple to come up with a good default model by doing a wide benchmark across various tasks (and we might have guessed that Grok 4.6 and Sol would be more cost-effective than Opus 5).
Next we will try to slice tasks and see if there are model-routing rules that we can confidently deploy to get even more benefit, e.g. slicing by language, or task complexity, or client/server, etc.
The idea is to build up more task sets, measure what model is best, and then use Warp’s custom router feature to route work accordingly.
#### Future steps
We are exploring a couple of directions, namely benchmarking across harnesses and A/B testing different configs.
Cross-harness benchmarking (e.g. comparing Warp Agent vs. Claude Code vs. Codex) is particularly interesting and not yet fully supported on our platform, but coming soon. I’m eager to see how the different harnesses fare on the same tasks.
A second improvement we are exploring is A/B testing. Right now, our benchmarks only support retroactive measurements of quality. When you make changes based on them, you are assuming future tasks will be similar to past ones. You can gain confidence by actually A/B testing model routing rules, making sure the benchmarking results hold.
##### Request access
Build and run benchmarks on your own code with Warp Factories.
>_[ request access ]⌗
Request access to Warp Factories
work email*Request access
