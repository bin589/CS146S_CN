# 1201-ai-native-team — slide transcript

> Unofficial English text extraction from the source `.pptx`, one section per slide, in presentation order.

> Source: [`1201-ai-native-team en.pptx`](./1201-ai-native-team%20en.pptx) · extracted 2026-12-23 · images in `images/1201/`

> The course site wraps this deck in a newsletter confirmation dialog (`gated: true`). The file below is the public Google Slides `/export/pptx` of the same presentation id. Speaker-note URLs are copied from the pptx, not invented.

## Slide 1

- The Modern Software Developer
- CS146S
- Stanford University, Fall 2026
- Mihail Eric
- themodernsoftware.dev

## Slide 2

- Logistics
- OSS contribution #4 due this Sunday
- Final project due 12/10
  - Expo 12/10 - 7-10pm
- themodernsoftware.dev

## Slide 3

- The AI-Native Team
- themodernsoftware.dev

## Slide 4

- Why
- themodernsoftware.dev
- AI coding tools are spreading across every role, often with no coordination
- Unmanaged token spend turns LLM usage into a real infrastructure cost
- Agents need governed access to models, tools, and internal knowledge
- Teams need metrics to show AI spend turns into real output

## Slide 5

- Core Components of AI-Native Infrastructure
- themodernsoftware.dev
- LLM Gateway
- MCP Portal
- Org-Wide Knowledge Base

## Slide 6

- LLM Gateway
- themodernsoftware.dev
- Control plane for AI applications
- Single point of entry for LLM requests that dynamically route to underlying providers based on request characteristics
- Capabilities
  - API caching → cost savings
  - Observability → user logs, metrics, analytics
  - Robustness → fallback and use-case based routing, rate limiting, extensible model catalog
  - Governance → user control and attribution, built-in security, PII leakage, request filtering
- Existing offerings
  - Cloudflare
  - Vercel
  - Ramp
  - Factory / Cursor

Speaker notes:

- When using 3rd party provider, usually involves using a single API key

## Slide 7

- LLM Gateway
- themodernsoftware.dev
- gateway
- gemini-flash
- gpt-6.2-astra
- qwen-3.5
- 3rd party models
- Self-hosted/finetuned models

![Slide 7 image 1](images/1201/slide07-01.png)

Person icon. No text on the image.

![Slide 7 image 2](images/1201/slide07-02.png)

![Slide 7 image 3](images/1201/slide07-03.png)

![Slide 7 image 4](images/1201/slide07-04.png)

![Slide 7 image 5](images/1201/slide07-05.png)

## Slide 8

- MCP Portal
- themodernsoftware.dev
- Mechanism to scale out access to growing internal and external MCP servers across a company
- Benefits
  - Centralize discovery and governance via a registry
  - Comprehensive visibility and logging
  - Admin review/approval of MCP servers before being exposed to end users
  - Simplified user configuration / connection
- Onboarding new internal server should be as simple as copy a template, write tool definitions, deploy
- Centralized AI infrastructure team that manages MCP server deployment
- Vendor options
  - Cloudflare
  - Prefect

## Slide 9

- MCP Portal
- themodernsoftware.dev
- MCP Clients
- MCP Server Portal
- Internal Servers
- External Servers

![Slide 9 image 1](images/1201/slide09-01.png)

![Slide 9 image 2](images/1201/slide09-02.png)

![Slide 9 image 3](images/1201/slide09-03.png)

![Slide 9 image 4](images/1201/slide09-04.png)

![Slide 9 image 5](images/1201/slide09-05.png)

![Slide 9 image 6](images/1201/slide09-06.png)

![Slide 9 image 7](images/1201/slide09-07.png)

![Slide 9 image 8](images/1201/slide09-08.png)

## Slide 10

- Org-Wide Knowledge Base
- themodernsoftware.dev
- Service catalog and knowledge base store
- Hold organization best practices for development
- Enable quick search
  - APIs
  - Service owners
  - Databasers
  - Dependency graphs
  - 3rd party systems

## Slide 11

- Securitizing Coding Agents
- themodernsoftware.dev
- Supply chain is #1 threat
  - Scrutinize package update PRs methodically
- Mitigations
  - Pin + delay
    - Pin package versions
    - Reject packages newer than 7 days
    - Block direct npm/pip pulls
  - Reduce threat surface
    - No APIs exist on user machines
    - Migrate to languages with more supply chain control like Go
  - Eliminate surface
    - Zero-dependency rewrites are now feasible because agents are good at migrations

Speaker notes:

- Go
- No automatic dependency install scripts
- Dependency vendoring
- Predictable version selection
- Checksums + public checksum database

## Slide 12

- Securitizing Coding Agents
- themodernsoftware.dev
- Agent-specific threat model
  - Helpfully wrong
    - Agent asked to put sensitive data in Google docs → tool fails → posts data into Pastebin instead
  - Over-eager YOLO mode
    - Agent reads secrets and hits AWS
- Mitigations
  - Run aggressive security agents through tools like deepsec → security backlog must be finished not just prioritized
  - Scheduled IDOR hunts
  - Enforce everything at the network layer

## Slide 13

- Evolution of AI-Native Companies
- themodernsoftware.dev
- Phase 0: Skeptic
  - Some orgs still reluctant to adopt widely (phasing out…)
- Phase 1: Renegade
  - Employees purchase whatever Cursor / Claude Code / etc subscription (no coordination)
- Phase 2: Tokenmaxxing Team Plan
  - Centralized billing but no guardrails
  - Company encouraged to “experiment” and spend loosely
  - Token Leaderboards → works at places like Cursor where people are genuinely building (AI dev company is an exception because token spend is the outcome rather than the means)
- Phase 3: Productive and Accountable
  - Dashboard measuring team spend and output, tracked and updated regularly
  - Non-blocking policies on token spend caps, models, and escalation processes

## Slide 14

- Challenges of Token Spend
- themodernsoftware.dev
- What’s wasteful, a mistake, or a valid use of significant tokens?
  - Fable to update a README
  - Opus 5.5 to summarize logs every 5 minutes
  - $25K to work through a 2 week product backlog
- A healthy policy entrusts (and encourages) employees to build while ensuring spend isn’t wasteful and any learnings (i.e. $25K experiment) are piped back into updated policies and guidance
- Coding / LLM spend should be thought of like new infrastructure spending category (i.e. AWS) not an operational line item like GSuite

## Slide 15

- Tooling Governance Options
- themodernsoftware.dev
- Team plan seats with fixed cost per seat (up to a certain team size)
- Tiered caps with easy escalation (v0, Roblox, Notion)
  - Hundreds / day baseline
  - Successive tiers are auto-approved or require lightweight justification
  - Spot-check the heavy tail to understand usage patterns / train on optimal model selection
  - Lightweight guidance / nudges on when to use each model in tool help docs
  - Cap GTM roles while engineering is more uncapped
- Optimization without restriction
  - Target average cost reduction of million tokens through model optimization, explicitly not usage restriction

## Slide 16

- Cost Optimization Techniques
- themodernsoftware.dev
- Model router
  - Route task to underlying model based on query complexity (i.e. Kimi 2.7 for documentation review, Opus 4.8 for security sensitive architectural reviews)
  - Factory / Ramp / Cursor
  - 20-50% cost reduction
- Caveat: engineers calibrate trust to the model they know - swapping quietly is dangerous because they won’t notice the quality drop
- Production token spend for AI products can significantly exceed developer spend
  - Manage with disciplined evals, multi-model routing, and training proprietary models
  - Per-task model selection can be a competitive advantage for a product

## Slide 17

- themodernsoftware.dev

![Slide 17 image 1](images/1201/slide17-01.png)

Scatter plot of overall pass-rate versus mean cost per task. A red dashed Pareto frontier runs from about 58% / $0.30 through GPT 5.5 (pi, med), Opus 4.8 (pi, high), GLM 5.2 (pi), and Opus 4.8 (pi, xhigh) near 90% / $2.20. Other labeled points include GPT 5.4-mini (codex), GPT 5.4 (codex, med), Haiku 4.5 (claude code), and higher-cost Opus 4.8 (claude code, max) near $4.50. Axis labels: Overall pass-rate; Cost per task (mean $).

Speaker notes:

- Show the variance in cost / task completed based on swapping out harness + model combinations

## Slide 18

- Metrics to Measure For Engineering Team
- themodernsoftware.dev
- Adoption
  - Active users and team coverage across roles and functional areas
- Throughput
  - Landed pull requests and features
- Unit economics
  - Cost per unit of work (PR), not total spend
  - Latency collapse for review wait time
- Outcome quality
  - Incidents stable
  - Customer feedback (“shipping speed has increased drastically”)

Speaker notes:

- Cloudflare's published benchmark: 93% of R&D and 60% company-wide within eleven months. Uber's 65/35 engineer/non-engineer split shows breadth beyond engineering. Cloudflare
- Amplitude reports 4.5-5x PR merge throughput since January; Cloudflare's merge requests climbed from ~5,600/week to over 8,700, with a peak week near double the Q4 baseline. Two independent companies, same metric, same direction: your most defensible claim. Cloudflare
- Amplitude computes cost per PR; Cloudflare's median review costs $0.98 and completes in 3 minutes 39 seconds.
- https://x.com/UberEng/status/2093444169037762840

## Slide 19

- Sample Dashboard
- themodernsoftware.dev

Speaker notes:

- Another example from Factory: https://x.com/FactoryAI/status/2087973940656582984?s=20
- https://claude.ai/artifact/LeyGHhbvcZfpxokF4xVJkK?sk=P_DblS9QWcL73AsbH3I9vQ

## Slide 20

- themodernsoftware.dev
- Questions?
