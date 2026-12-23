# CS146S：现代软件开发者（The Modern Software Developer）

**斯坦福大学 · Fall 2026**

> 非官方镜像：对应官网 [Syllabus](https://themodernsoftware.dev/)（课程日程 + 评分）。原文来源：[https://themodernsoftware.dev/](https://themodernsoftware.dev/)。
>
> 英文原版见：[README.md](./README.md)

## 课程日程（Course Schedule）

### 第 1 周：Coding Agent 内部机制

**主题（Topics）**

- LLM 实际是什么，以及 Agent Loop 在底层如何运转
- 核心工具集（read / write / edit / bash）以及任务如何在其中流转
- 生产级 Coding Agent 如何组织系统提示词与工具定义

**阅读（Reading）**

- [Building a Coding Agent](https://youtube.com/watch?v=s7ZzkdvCMDY)
- [Lessons from Building Claude Code](./Resource/Fall2026/week1/参考资料/像Agent一样观察.md) · [原文](https://x.com/trq212/status/2027463795355095314?s=20)
- [Dive into Claude Code](./Resource/Fall2026/week1/参考资料/深入剖析Claude-Code.md) · [原文](https://arxiv.org/pdf/2604.14228)

**课时（Sessions）**

- **Tue 9/22:** 课程导论 + 用约 200 行代码构建 Claude Code — [幻灯片](./Resource/Fall2026/week1/0922-导论与编码Agent.md) · [PPTX](./Resource/Fall2026/week1/0922-intro-and-coding-agent%20en.pptx) · [完成代码](./Resource/Fall2026/week1/0922-coding-agent.py)
- **Thu 9/24:** 顶尖 Coding Agent 如何设计：深入拆解定义 Agent 的系统提示词 — [幻灯片](./Resource/Fall2026/week1/0924-现代编码Agent解剖.md) · [PPTX](./Resource/Fall2026/week1/0924-agent-harness%20en.pptx) · [提示词](./Resource/Fall2026/week1/0924-prompts/) · [讲稿记录](./Resource/Fall2026/week1/0924-课堂转写精编.md) · [全文](./Resource/Fall2026/week1/0924-课堂转写.md)

### 第 2 周：高级上下文工程

**主题（Topics）**

- 高级提示技巧及各自适用场景
- RePPIT（Research / Propose / Plan / Implement / Test）与规格驱动开发
- MCP 基础：server、client、tools 与 transport
- 面向 Agent 可用性的工具设计

**阅读（Reading）**

- [The Context Tax: When to Compact](./Resource/Fall2026/week2/参考资料/上下文税.md) · [原文](https://langwatch.ai/blog/context-tax-when-to-compact)
- [OpenSpec](./Resource/Fall2026/week2/PPT引用外链/OpenSpec中文.md) · [原文](https://openspec.dev)
- [Superpowers](./Resource/Fall2026/week2/PPT引用外链/Superpowers中文.md) · [原文](https://github.com/obra/superpowers)
- [Enterprise MCP (Cloudflare)](./Resource/Fall2026/week2/参考资料/企业级MCP.md) · [原文](https://blog.cloudflare.com/enterprise-mcp)

**课时（Sessions）**

- **Tue 9/29:** 高级提示 + Agent 开发框架（RePPIT、规格驱动开发） — [幻灯片](./Resource/Fall2026/week2/0929-上下文工程.md) · [PPTX](./Resource/Fall2026/week2/0929-context-engineering%20en.pptx) · [讲稿记录](./Resource/Fall2026/week2/0929-课堂转写精编.md) · [全文](./Resource/Fall2026/week2/0929-课堂转写.md)
- **Thu 10/1:** MCP 与工具调用全解（理论、搭建与进阶工具设计） — [幻灯片](./Resource/Fall2026/week2/1001-MCP与工具调用.md) · [PPTX](./Resource/Fall2026/week2/1001-mcp-and-tools%20en.pptx) · [Skills 材料](./Resource/Fall2026/week2/1001-skills/) · [讲稿记录](./Resource/Fall2026/week2/1001-课堂转写精编.md) · [全文](./Resource/Fall2026/week2/1001-课堂转写.md)

### 第 3 周：Agent Skills 与 CLI

**主题（Topics）**

- Skill 是什么，以及 SKILL.md + 脚本如何编码工作流
- Web skills，以及把 Agent 能力扩展到仓库之外
- 在 CLI 中高效工作

**阅读（Reading）**

- [pstack](https://github.com/cursor/plugins/tree/main/pstack)
- [Matt Pocock's Skills](https://github.com/mattpocock/skills)
- [browse.sh](https://browse.sh)

**课时（Sessions）**

- **Tue 10/6:** Agent Skills 全解（含 web skills） — [幻灯片](./Resource/Fall2026/week3/1006-Agent技能.md) · [PPTX](./Resource/Fall2026/week3/1006-agent-skills%20en.pptx)
- **Thu 10/8:** [嘉宾：Lee Robinson（Model Behavior @ SpaceX）](./Resource/Fall2026/week3/1008-嘉宾Lee-Robinson主页.md) — [幻灯片](https://drive.google.com/file/d/1b8WiBk_lcB3ue-jZMLijSUMLj6SDiF6Z/view?usp=drive_link) · [官网](https://leerob.com)

### 第 4 周：定制 Agent 与仓库

**主题（Topics）**

- CLAUDE.md 与 AGENTS.md：各自放什么
- 用于 lint 门禁、测试运行与护栏的 Hooks
- 子 Agent 模式（planner / implementer / reviewer）

**阅读（Reading）**

- [I Still Prefer MCP Over Skills](./Resource/Fall2026/week4/参考资料/仍然更喜欢MCP而不是Skills.md) · [原文](https://david.coffee/i-still-prefer-mcp-over-skills)
- [AGENTS.md (Factory Docs)](./Resource/Fall2026/week4/参考资料/Factory的AGENTS-md.md) · [原文](https://docs.factory.com/harness/agents-md)
- [Steering Claude Code: Skills, Hooks, Rules, Subagents, and More](./Resource/Fall2026/week4/参考资料/驾驭Claude-Code.md) · [原文](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more)
- [Writing a Good CLAUDE.md](./Resource/Fall2026/week4/参考资料/写好一份CLAUDE-md.md) · [原文](https://hlyr.dev/blog/writing-a-good-claude-md)

**课时（Sessions）**

- **Tue 10/13:** 定制你的 Agent 配置（CLAUDE.md、AGENTS.md、hooks） — [幻灯片](./Resource/Fall2026/week4/1013-定制Agent配置.md) · [PPTX](./Resource/Fall2026/week4/1013-agent-config%20en.pptx)
- **Thu 10/15:** [嘉宾：Boris Cherny（Claude Code 创建者 @ Anthropic）](./Resource/Fall2026/week4/1015-嘉宾Boris-Cherny博客.md) — [官网](https://borischerny.com)

### 第 5 周：Agent 友好的代码库

**主题（Topics）**

- 怎样的仓库才算 Agent-ready：结构、文档、测试与检查
- 就绪度评分与审计
- 真实仓库里阻碍 Agent 的常见缺口

**阅读（Reading）**

- [Making Codebases Agent Ready](./Resource/Fall2026/week5/参考资料/让代码库为Agent做好准备.md) · [原文](https://www.youtube.com/watch?v=ShuJ_CN6zr4)
- [Making Ergonomic Repositories](./Resource/Fall2026/week5/参考资料/让仓库对Agent更顺手.md) · [原文](https://x.com/trybasis/status/2056881705269580023)

**课时（Sessions）**

- **Tue 10/20:** 仓库的 Agent 就绪度（结构、文档与检查项） — [幻灯片](./Resource/Fall2026/week5/1020-仓库Agent就绪度.md) · [PPTX](./Resource/Fall2026/week5/1020-agent-readiness%20en.pptx)
- **Thu 10/22:** [嘉宾：Eno Reyes（CTO @ Factory）](./Resource/Fall2026/week5/1022-嘉宾Eno-Reyes.md) — [幻灯片](./Resource/Fall2026/week5/1022-嘉宾Eno-Reyes幻灯片.md) · [PDF](./Resource/Fall2026/week5/1022-eno-reyes%20en.pdf) · [LinkedIn](https://www.linkedin.com/in/enoreyes)

### 第 6 周：Agent 驱动的代码审查

**主题（Topics）**

- AI 审查擅长发现什么、容易漏掉什么
- 审查架构与自定义规则
- 把 AI 审查嵌入团队的 PR 流程

**阅读（Reading）**

- [Layered Code Review and Risk-Based Human Oversight](./Resource/Fall2026/week6/PPT引用外链/分层代码审查与按风险的人类把关.md) · [原文](https://x.com/addyosmani/status/2114604912520921136)
- [Coordinating Specialist Review Agents at Scale](./Resource/Fall2026/week6/参考资料/大规模协调专项审查Agent.md) · [原文](https://blog.cloudflare.com/ai-code-review)
- [Beyond the Diff: Context, Testing, and Model Selection](./Resource/Fall2026/week6/PPT引用外链/超越Diff：上下文测试与模型选择.md) · [原文](https://greptile.com/blog/how-to-build-a-code-review-agent)

**课时（Sessions）**

- **Tue 10/27:** Agent 驱动的代码审查：最佳实践与架构 — [幻灯片](./Resource/Fall2026/week6/1027-Agent驱动的代码审查.md) · [PPTX](./Resource/Fall2026/week6/1027-agentic-code-review%20en.pptx)
- **Thu 10/29:** [嘉宾：Silas Alberti（Chief Research Officer @ Cognition）](./Resource/Fall2026/week6/1029-嘉宾Silas-Alberti主页.md) — [官网](https://sil.as)

### 第 7 周：安全

**主题（Topics）**

- SAST / SCA、依赖与密钥泄露类漏洞
- 提示注入与面向 Agent 的攻击面
- Agent 辅助的分诊与修复

**课时（Sessions）**

- **Tue 11/3:** 不上课（大学假日）
- **Thu 11/5:** [嘉宾：Isaac Evans（大纲写作 CEO @ Semgrep）](./Resource/Fall2026/week7/1105-嘉宾Isaac-Evans.md) — [LinkedIn](https://www.linkedin.com/in/isaacevans)

公开 LinkedIn 页的职位被打码，看不到 “CEO”。11/5 没有幻灯片链接。

### 第 8 周：后台 Agent

**主题（Topics）**

- 异步、云端委派的 Agent
- 管理并行 Agent 集群
- Issue 到 PR 的流水线与触发器（Slack、Linear、GitHub）

**阅读（Reading）**

- [Spotify：从迁移脚本到 Agent 舰队](./Resource/Fall2026/week8/参考资料/Spotify后台编码Agent-Honk上.md) · [原文](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1)
- [Stripe：从 Slack 消息到可审查的 PR](./Resource/Fall2026/week8/参考资料/Stripe的Minions.md) · [原文](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
- [Ramp：让 Agent 有工具证明自己的工作](./Resource/Fall2026/week8/参考资料/Ramp自建后台Agent.md) · [原文](https://builders.ramp.com/post/why-we-built-our-background-agent)
- [LangChain：一个开源软件工厂的内部](./Resource/Fall2026/week8/PPT引用外链/LangChain的Robin.md) · [原文](https://github.com/langchain-ai/open-swe)

**课时（Sessions）**

- **Tue 11/10:** 后台 Agent：异步启动任务 — [幻灯片](./Resource/Fall2026/week8/1110-后台Agent.md) · [PPTX](./Resource/Fall2026/week8/1110-background-agents%20en.pptx)
- **Thu 11/12:** [嘉宾：Rajesh Bhatia（Senior Director @ Cloudflare）](./Resource/Fall2026/week8/1112-嘉宾Rajesh-Bhatia-LinkedIn.md) — [幻灯片](./Resource/Fall2026/week8/1112-嘉宾Rajesh-Bhatia.md) · [PDF](./Resource/Fall2026/week8/1112-嘉宾Rajesh-Bhatia幻灯片PDF.md) · [LinkedIn](https://www.linkedin.com/in/rajeshbh)

Ramp 的大纲链接现在是 builders.ramp.com。正文与第 5 周已归档的 engineering.ramp.com 文章相同，所以只做交叉链接。open-swe 仓库的 README 现在把项目写成 Robin。

### 第 9 周：软件工厂

**主题（Topics）**

- 软件工厂作为一种运作方式
- 可自运行、自改进的软件系统
- 部署之后怎样运行和加固 Agent

**阅读（Reading）**

- [从 Issue 到 Pull Request：一个 Warp 工厂示例](./Resource/Fall2026/week9/参考资料/Warp从Issue到PR.md) · [原文](https://github.com/warpdotdev/warp-factory-examples/tree/main/examples/02-sdlc-issue-to-pr)
- [软件工厂站点](./Resource/Fall2026/week9/参考资料/软件工厂站点.md) · [原文](https://software-factory.dev)
- [OpenInspect](./Resource/Fall2026/week9/参考资料/OpenInspect.md) · [原文](https://openinspect.dev)
- [WarpBench：评估编码 Agent](./Resource/Fall2026/week9/参考资料/WarpBench.md) · [原文](https://warp.dev/factories/benchmarks/warpbench)

**课时（Sessions）**

- **Tue 11/17:** 软件工厂与自改进软件系统 — [幻灯片](./Resource/Fall2026/week9/1117-软件工厂.md) · [PPTX](./Resource/Fall2026/week9/1117-software-factory%20en.pptx)
- **Thu 11/19:** [嘉宾：Michele Catasta（大纲写作 President @ Replit）](./Resource/Fall2026/week9/1119-嘉宾Michele-Catasta.md) — [LinkedIn](https://www.linkedin.com/in/michelecatasta)

openinspect.dev 打开后的标题是 “Background Agents”，正文没有 “OpenInspect” 这几个字。11/19 的 LinkedIn 返回登录墙（HTTP 999），本地说明只记录这件事，不编造简介。这一格没有幻灯片。

### 第 10 周：AI 原生团队与未来

**主题（Topics）**

- MCP 门户与集中、带权限的工具访问
- LLM 网关、模型路由与成本优化
- 组织级落地模式
- 软件品味，以及人的判断仍然在的位置

**阅读（Reading）**

- [SlopCodeBench：测量代码质量如何随时间变化](./Resource/Fall2026/week10/参考资料/SlopCodeBench.md) · [原文](https://scbench.ai)
- [AI 花费是否换成了更快交付？](./Resource/Fall2026/week10/参考资料/AI花费与交付速度.md) · [原文](https://substack.com/home/post/p-221357696)
- [AI 采用的步骤](./Resource/Fall2026/week10/参考资料/AI采用的步骤.md) · [原文](https://claude.ai/artifact/QhDZmzvWmorjQD65d1Emxa)
- [Uber Engineering：管理 AI 编码成本](./Resource/Fall2026/week10/PPT引用外链/Uber软件工厂成本.md) · [原文](https://x.com/ubereng/status/2093444169037762840)

**课时（Sessions）**

- **Tue 12/1:** 建设 AI 原生团队（MCP 门户、LLM 网关、组织模式、成本优化与模型路由） — [幻灯片](./Resource/Fall2026/week10/1201-AI原生团队.md) · [PPTX](./Resource/Fall2026/week10/1201-ai-native-team%20en.pptx)
- **Thu 12/3:** 软件品味，以及还留给人的是什么 — [幻灯片](./Resource/Fall2026/week10/1203-软件品味与工程的未来.md) · [PPTX](./Resource/Fall2026/week10/1203-software-taste%20en.pptx)

这些阅读和幻灯片链接在 2026-12-01 还不在大纲上，2026-12-23 的公开大纲已经挂上。Substack 文章在公开开头之后是付费墙，只归档了公开部分。`/materials/` 下的转写路径仍是 404。见 [week10/README.md](./Resource/Fall2026/week10/README.md)。

## 评分（Grading）

- **期末项目**：50%
- **每周作业**：15%
- **开源贡献**：30%
- **课堂参与**：5%

---

*内容同步自官网 Fall 2026 Syllabus：[https://themodernsoftware.dev/](https://themodernsoftware.dev/)。与斯坦福大学无隶属关系。*
