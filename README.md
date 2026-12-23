# CS146S: The Modern Software Developer

**Stanford University · Fall 2026**

> Unofficial mirror of the official [Syllabus](https://themodernsoftware.dev/) (Course Schedule + Grading). Source: [https://themodernsoftware.dev/](https://themodernsoftware.dev/).
>
> See also: [中文版 README-CN.md](./README-CN.md)

## Course Schedule

### Week 1: The Internals of Coding Agents

**Topics**

- What an LLM actually is, and what the agent loop looks like under the hood
- The core tool set (read, write, edit, bash) and how tasks flow through it
- How production coding agents structure their system prompts and tool definitions

**Reading**

- [Building a Coding Agent](https://youtube.com/watch?v=s7ZzkdvCMDY)
- [Lessons from Building Claude Code](./Resource/Fall2026/week1/参考资料/Seeing%20like%20an%20Agent%20en.md) · [Original](https://x.com/trq212/status/2027463795355095314?s=20)
- [Dive into Claude Code](./Resource/Fall2026/week1/参考资料/%20深入剖析%20Claude%20Code%20en.pdf) · [Original](https://arxiv.org/pdf/2604.14228)

**Sessions**

- **Tue 9/22:** Course intro + build Claude Code in 200 lines — [Slides](./Resource/Fall2026/week1/0922-intro-and-coding-agent%20en.pptx) · [Notes](./Resource/Fall2026/week1/0922-intro-and-coding-agent%20en.md) · [Completed code](./Resource/Fall2026/week1/0922-coding-agent.py)
- **Thu 9/24:** How state-of-the-art coding agents are designed: deep dive into the system prompts that define the agent — [Slides](./Resource/Fall2026/week1/0924-agent-harness%20en.pptx) · [Notes](./Resource/Fall2026/week1/0924-agent-harness%20en.md) · [Prompts](./Resource/Fall2026/week1/0924-prompts/) · [Transcript](./Resource/Fall2026/week1/0924-transcript%20en.txt)

### Week 2: Advanced Context Engineering

**Topics**

- Advanced prompting techniques and when each applies
- RePPIT (Research, Propose, Plan, Implement, Test) and spec-driven development
- MCP fundamentals: servers, clients, tools, and transport
- Designing tools for agent ergonomics

**Reading**

- [The Context Tax: When to Compact](./Resource/Fall2026/week2/参考资料/Context%20Tax%20en.md) · [Original](https://langwatch.ai/blog/context-tax-when-to-compact)
- [OpenSpec](./Resource/Fall2026/week2/PPT引用外链/OpenSpec%20en.md) · [Original](https://openspec.dev)
- [Superpowers](./Resource/Fall2026/week2/PPT引用外链/Superpowers%20en.md) · [Original](https://github.com/obra/superpowers)
- [Enterprise MCP (Cloudflare)](./Resource/Fall2026/week2/参考资料/Enterprise%20MCP%20en.md) · [Original](https://blog.cloudflare.com/enterprise-mcp)

**Sessions**

- **Tue 9/29:** Advanced prompting + agentic dev frameworks (RePPIT, spec-driven development) — [Slides](./Resource/Fall2026/week2/0929-context-engineering%20en.pptx) · [Notes](./Resource/Fall2026/week2/0929-context-engineering%20en.md) · [Transcript](./Resource/Fall2026/week2/0929-transcript%20en.txt)
- **Thu 10/1:** Full introduction to MCP and tool-calling (theory, setup, and advanced tool design) — [Slides](./Resource/Fall2026/week2/1001-mcp-and-tools%20en.pptx) · [Notes](./Resource/Fall2026/week2/1001-mcp-and-tools%20en.md) · [Skills](./Resource/Fall2026/week2/1001-skills/) · [Transcript](./Resource/Fall2026/week2/1001-transcript%20en.txt)

### Week 3: Agent Skills and CLI

**Topics**

- What skills are and how SKILL.md + scripts encode a workflow
- Web skills and extending agent capability beyond the repo
- Working effectively from the CLI

**Reading**

- [pstack](https://github.com/cursor/plugins/tree/main/pstack)
- [Matt Pocock's Skills](https://github.com/mattpocock/skills)
- [browse.sh](https://browse.sh)

**Sessions**

- **Tue 10/6:** All about agent skills (including web skills) — [Slides](./Resource/Fall2026/week3/1006-agent-skills%20en.pptx) · [Notes](./Resource/Fall2026/week3/1006-agent-skills%20en.md)
- **Thu 10/8:** [Guest: Lee Robinson (Model Behavior @ SpaceX)](./Resource/Fall2026/week3/1008-lee-robinson%20en.md) — [Slides](https://drive.google.com/file/d/1b8WiBk_lcB3ue-jZMLijSUMLj6SDiF6Z/view?usp=drive_link) · [Site](https://leerob.com)

### Week 4: Customizing Your Agent and Repository

**Topics**

- CLAUDE.md and AGENTS.md: what to put where
- Hooks for lint gates, test runs, and guardrails
- Subagent patterns (planner / implementer / reviewer)

**Reading**

- [I Still Prefer MCP Over Skills](./Resource/Fall2026/week4/参考资料/I%20Still%20Prefer%20MCP%20Over%20Skills%20en.md) · [Original](https://david.coffee/i-still-prefer-mcp-over-skills)
- [AGENTS.md (Factory Docs)](./Resource/Fall2026/week4/参考资料/Factory%20AGENTS.md%20en.md) · [Original](https://docs.factory.com/harness/agents-md)
- [Steering Claude Code: Skills, Hooks, Rules, Subagents, and More](./Resource/Fall2026/week4/参考资料/Steering%20Claude%20Code%20en.md) · [Original](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more)
- [Writing a Good CLAUDE.md](./Resource/Fall2026/week4/参考资料/Writing%20a%20Good%20CLAUDE.md%20en.md) · [Original](https://hlyr.dev/blog/writing-a-good-claude-md)

**Sessions**

- **Tue 10/13:** Customizing your agentic setup (CLAUDE.md, AGENTS.md, hooks) — [Slides](./Resource/Fall2026/week4/1013-agent-config%20en.pptx) · [Notes](./Resource/Fall2026/week4/1013-agent-config%20en.md)
- **Thu 10/15:** [Guest: Boris Cherny (Creator of Claude Code @ Anthropic)](./Resource/Fall2026/week4/1015-boris-cherny%20en.md) — [Site](https://borischerny.com)

### Week 5: Agent-Ready Codebases

**Topics**

- What makes a repo agent-ready: structure, docs, tests, and checks
- Scoring and auditing readiness
- Common gaps that block agents in real repos

**Reading**

- [Making Codebases Agent Ready](./Resource/Fall2026/week5/参考资料/Making%20Codebases%20Agent%20Ready%20en.md) · [Original](https://www.youtube.com/watch?v=ShuJ_CN6zr4)
- [Making Ergonomic Repositories](./Resource/Fall2026/week5/参考资料/Making%20Ergonomic%20Repositories%20en.md) · [Original](https://x.com/trybasis/status/2056881705269580023)

**Sessions**

- **Tue 10/20:** Agent readiness in your repos (structure, docs, and checks that make repos agent-friendly) — [Slides](./Resource/Fall2026/week5/1020-agent-readiness%20en.pptx) · [Notes](./Resource/Fall2026/week5/1020-agent-readiness%20en.md)
- **Thu 10/22:** [Guest: Eno Reyes (CTO @ Factory)](./Resource/Fall2026/week5/1022-eno-reyes%20en.md) — [Slides (PDF)](./Resource/Fall2026/week5/1022-eno-reyes%20en.pdf) · [Notes](./Resource/Fall2026/week5/1022-eno-reyes-slides%20en.md) · [Profile](https://www.linkedin.com/in/enoreyes)

### Week 6: Agentic Code Review

**Topics**

- What AI review catches well, and what it misses
- Review architectures and custom rules
- Fitting AI review into a team's PR workflow

**Reading**

- [Layered Code Review and Risk-Based Human Oversight](./Resource/Fall2026/week6/PPT引用外链/Layered%20Code%20Review%20and%20Risk-Based%20Human%20Oversight%20en.md) · [Original](https://x.com/addyosmani/status/2114604912520921136)
- [Coordinating Specialist Review Agents at Scale](./Resource/Fall2026/week6/参考资料/Coordinating%20Specialist%20Review%20Agents%20at%20Scale%20en.md) · [Original](https://blog.cloudflare.com/ai-code-review)
- [Beyond the Diff: Context, Testing, and Model Selection](./Resource/Fall2026/week6/PPT引用外链/Beyond%20the%20Diff%20Context%20Testing%20and%20Model%20Selection%20en.md) · [Original](https://greptile.com/blog/how-to-build-a-code-review-agent)

**Sessions**

- **Tue 10/27:** Agentic code review: best practices and architectures — [Slides](./Resource/Fall2026/week6/1027-agentic-code-review%20en.pptx) · [Notes](./Resource/Fall2026/week6/1027-agentic-code-review%20en.md)
- **Thu 10/29:** [Guest: Silas Alberti (Chief Research Officer @ Cognition)](./Resource/Fall2026/week6/1029-silas-alberti%20en.md) — [Site](https://sil.as)

### Week 7: Security

**Topics**

- SAST / SCA, dependency and secret-leak vulnerabilities
- Prompt injection and agent-specific attack surfaces
- Agent-assisted triage and remediation

**Sessions**

- **Tue 11/3:** No class - University holiday
- **Thu 11/5:** [Guest: Isaac Evans (CEO @ Semgrep)](./Resource/Fall2026/week7/1105-isaac-evans%20en.md) — [LinkedIn](https://www.linkedin.com/in/isaacevans)

The syllabus title “CEO @ Semgrep” is not visible on the public LinkedIn page (the job title is redacted). There is no slides link for 11/5.

### Week 8: Background Agents

**Topics**

- Async, cloud-delegated agents
- Managing fleets of parallel agents
- Issue-to-PR pipelines and triggers (Slack, Linear, GitHub)

**Reading**

- [Spotify: From Migration Scripts to Agent Fleets](./Resource/Fall2026/week8/参考资料/Spotify%20Honk%20Part%201%20en.md) · [Original](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1)
- [Stripe: From Slack Message to Review-Ready PR](./Resource/Fall2026/week8/参考资料/Stripe%20Minions%20en.md) · [Original](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
- [Ramp: Giving Agents the Tools to Prove Their Work](./Resource/Fall2026/week8/参考资料/Ramp%20Inspect%20en.md) · [Original](https://builders.ramp.com/post/why-we-built-our-background-agent)
- [LangChain: Inside an Open-Source Software Factory](./Resource/Fall2026/week8/PPT引用外链/LangChain%20open-swe%20Robin%20en.md) · [Original](https://github.com/langchain-ai/open-swe)

**Sessions**

- **Tue 11/10:** Background agents: launching tasks asynchronously — [Slides](./Resource/Fall2026/week8/1110-background-agents%20en.pptx) · [Notes](./Resource/Fall2026/week8/1110-background-agents%20en.md)
- **Thu 11/12:** [Guest: Rajesh Bhatia (Senior Director @ Cloudflare)](./Resource/Fall2026/week8/1112-rajesh-bhatia%20en.md) — [Slides](./Resource/Fall2026/week8/1112-off-the-laptop%20en.md) · [PDF](./Resource/Fall2026/week8/1112-off-the-laptop%20en.pdf) · [LinkedIn](https://www.linkedin.com/in/rajeshbh)

The Ramp syllabus URL now points at builders.ramp.com. The article body matches the week 5 archive of the engineering.ramp.com post, so it is cross-linked rather than copied again. The open-swe README now titles the project Robin.

### Week 9: The Software Factory

**Topics**

- The software factory as an operating model
- Self-running, self-improving software systems
- Running and securing agents post-deployment

**Reading**

- [From Issue to Pull Request: A Warp Factory Example](./Resource/Fall2026/week9/参考资料/Warp%20issue%20to%20PR%20example%20en.md) · [Original](https://github.com/warpdotdev/warp-factory-examples/tree/main/examples/02-sdlc-issue-to-pr)
- [The Software Factory](./Resource/Fall2026/week9/参考资料/The%20Software%20Factory%20en.md) · [Original](https://software-factory.dev)
- [OpenInspect](./Resource/Fall2026/week9/参考资料/OpenInspect%20en.md) · [Original](https://openinspect.dev)
- [WarpBench: Evaluating Coding Agents](./Resource/Fall2026/week9/参考资料/WarpBench%20en.md) · [Original](https://warp.dev/factories/benchmarks/warpbench)

**Sessions**

- **Tue 11/17:** The Software Factory and self-improving software systems — [Slides](./Resource/Fall2026/week9/1117-software-factory%20en.pptx) · [Notes](./Resource/Fall2026/week9/1117-software-factory%20en.md)
- **Thu 11/19:** [Guest: Michele Catasta (President @ Replit)](./Resource/Fall2026/week9/1119-michele-catasta%20en.md) — [LinkedIn](https://www.linkedin.com/in/michelecatasta)

The live page at openinspect.dev is titled “Background Agents”; the body does not say “OpenInspect”. LinkedIn returned an authwall (HTTP 999) for the 11/19 profile, so the local note records that and does not invent a bio. There is no slides link for 11/19.

### Week 10: The AI-Native Team + The Future

**Topics**

- MCP portals and centralized, permissioned tool access
- LLM gateways, model routing, and cost optimization
- Org-wide adoption patterns
- Software taste and the enduring role of human judgment

**Reading**

- [SlopCodeBench: Measuring Code Quality Over Time](./Resource/Fall2026/week10/参考资料/SlopCodeBench%20en.md) · [Original](https://scbench.ai)
- [Does AI Spending Translate to Faster Shipping?](./Resource/Fall2026/week10/参考资料/AI花费与交付速度%20en.md) · [Original](https://substack.com/home/post/p-221357696)
- [Steps of AI Adoption](./Resource/Fall2026/week10/参考资料/Steps%20of%20AI%20Adoption%20en.md) · [Original](https://claude.ai/artifact/QhDZmzvWmorjQD65d1Emxa)
- [Uber Engineering: Managing AI Coding Costs](./Resource/Fall2026/week10/PPT引用外链/Uber软件工厂成本%20en.md) · [Original](https://x.com/ubereng/status/2093444169037762840)

**Sessions**

- **Tue 12/1:** Building the AI-native team (MCP portals, LLM gateways, org patterns, cost optimization, and model routing) — [Slides](./Resource/Fall2026/week10/1201-ai-native-team%20en.pptx) · [Notes](./Resource/Fall2026/week10/1201-ai-native-team%20en.md)
- **Thu 12/3:** Software taste and what's left for humans — [Slides](./Resource/Fall2026/week10/1203-software-taste%20en.pptx) · [Notes](./Resource/Fall2026/week10/1203-software-taste%20en.md)

These readings and slide links were absent on 2026-12-01 and present on the live syllabus on 2026-12-23. The Substack post is paid after the public opening; only that public portion is archived. Transcript URLs under `/materials/` still 404. See [week10/README.md](./Resource/Fall2026/week10/README.md).

## Grading

- **Final Project**: 50%
- **Weekly Assignments**: 15%
- **Open Source Contributions**: 30%
- **Class Participation**: 5%

---

*Content synced from the official Fall 2026 syllabus on [https://themodernsoftware.dev/](https://themodernsoftware.dev/). Not affiliated with Stanford University.*
