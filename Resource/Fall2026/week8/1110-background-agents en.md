# 1110-background-agents — slide transcript

> Unofficial English text extraction from the source `.pptx`, one section per slide, in presentation order.

> Source: [`1110-background-agents en.pptx`](./1110-background-agents%20en.pptx) · extracted 2026-12-01 · images in `images/1110/`

> The course site wraps this deck in a newsletter confirmation dialog (`gated: true`). The file below is the public Google Slides `/export/pptx` of the same presentation id. Speaker-note URLs are copied from the pptx, not invented.

## Slide 1

- The Modern Software Developer
- CS146S
- Stanford University, Fall 2026
- Mihail Eric
- themodernsoftware.dev

## Slide 2

- Logistics
- OSS Contribution #3 due Sunday
- Guest lecture - STLC 111 (all Thursday lectures moving forward)
- Rajesh Bhatia, Senior Director @ Cloudflare
- themodernsoftware.dev

![Slide 2 image 1](images/1110/slide02-01.png)

Portrait photo. No text on the image.

## Slide 3

- Background Agents
- themodernsoftware.dev

## Slide 4

- Recall…
- Progression of coding agent capabilities
  - Tab complete (2021)
    - ~15% efficiency gains
  - Synchronous single-task completion (2024)
    - ~25-35% efficiency gains
  - Background multi-task completion (2026+)
    - Unlock: 2x+ efficiency gains
- Spawning multiple concurrent tasks in asynchronous contexts → massive parallelism
- We’ve already seen this in agentic code review
- Why
- themodernsoftware.dev

## Slide 5

- End of Localhost
- themodernsoftware.dev
- No more dependency setup mess (“works on my machine”)
- Everything is reproducible and controllable
- Testing handled on dedicated instances
- “Infinitely” parallelizable

## Slide 6

- Roll Your Own Background Agent Platform
- themodernsoftware.dev
- System that can take a task, spin up a production-like development environment, execute the full workflow end-to-end, and return a pull request
- Become a popular trend among many companies
- Shipping 1000+ PRs/week fully autonomously
- Components
  - Ephemeral, reproducible dev environment
  - Access to full codebase, services, build system, documentation, code search, logs, metrics, and often production-derived (read-only) data
  - Building, linting, running tests, pushing changes are handled implicitly
- Key to massive agentic parallelism

**Speaker notes:**

- Can use https://coder.com/ as the foundation sandbox building block
- https://github.com/gitpod-io/gitpod also used to be an option
- https://github.com/langchain-ai/open-swe

## Slide 7

- themodernsoftware.dev

![Slide 7 image 1](images/1110/slide07-01.png)

Diagram title: Managed Deep Agents runtime. Left column “Triggers”: Slack, Linear, GitHub @mention, Dashboard, CLI / desktop (unsandboxed), Schedules. Center: open-swe / run kinds inside one MDA graph — agent (“Implement, test, open a PR”), reviewer (“Read-only GitHub review”), review-scout (“Walkthrough for a human”), plus Threads & checkpoints, Inbox (mid-run follow-ups), Model loop. Right: LangSmith sandbox — per-thread Linux, 4 vCPU · 16 GiB, GitHub credential proxy, persistent, idle 2h / delete 7d, never silently replaced. Note on the figure: “Reviewer & scout may replace”. Bottom row: Context, AGENTS.md, Skills, Memory / curator, Cached system prompt; guardrails (workflow-file approval, `open_pull_request` only, draft-ready gate, untrusted-content fencing). Output path: GitHub PR → reviewer run → Slack human review · `/baby-sit` CI.

**Speaker notes:**

- https://github.com/langchain-ai/open-swe

## Slide 8

- Sandbox Providers
- themodernsoftware.dev
- Coder
- Vercel sandboxes
- Daytona
- E2B, Modal, etc

Linked from the slide: https://coder.com/ · https://vercel.com/sandbox · https://www.daytona.io/ · https://e2b.dev/ · https://modal.com/

**Speaker notes:**

- Same three URLs as slide 6 (Coder, Gitpod, open-swe).

## Slide 9

- Architecture of a Slackbot
- themodernsoftware.dev

![Slide 9 image 1](images/1110/slide09-01.png)

Diagram. Top: “Claude via Amazon Bedrock”. Center “HAL RUNTIME / OpenClaw on AWS EC2”: Slack (mentions, DMs, thread replies) starts a turn into an agent loop (“Reason → use tools → observe → repeat”), with Context + skills, Workspace (repo clone + per-thread worktrees), Durable memory (OpenViking · recall + store). Persistent state on EFS. Right “CONNECTED SYSTEMS” via a tool layer (MCP + CLI): Knowledge + work (GitHub · Linear · Notion), Production context (Datadog · Postgres · Judgment · PostHog, read-only), Delivery (Slack replies · reports · branch links). Footer: scoped credentials, isolated code worktrees, human review for code changes. Caption: “Persistent runtime + durable context + tools = work beyond a single chat turn”.

## Slide 10

- Multi-Agent Patterns
- themodernsoftware.dev

## Slide 11

- Agent teams
- themodernsoftware.dev
- Use-cases
  - Users report the app exits after one message instead of staying connected. Spawn 5 agent teammates to investigate different hypotheses. Have them talk to each other to try to disprove each other's theories, like a scientific debate. Update the findings doc with whatever consensus emerges.
  - Create an agent team to review PR #142. Spawn three reviewers: 1) One focused on security implications 2) One checking performance impact 3) One validating test coverage. Have them each review and report findings.

**Speaker notes:**

- https://code.claude.com/docs/en/agent-teams

## Slide 12

- themodernsoftware.dev

![Slide 12 image 1](images/1110/slide12-01.png)

Two-panel comparison. Left “Subagents”: Main Agent spawns three subagents; each works and returns a result; results report back to the main agent. Right “Agent Teams”: Main Agent (Team Lead) spawns a team and assigns tasks onto a shared task list; three teammates communicate with each other and claim tasks, and each also works on its own.

## Slide 13

- Source
- Generator-verifier
- themodernsoftware.dev

Link: https://x.com/walden_yan/status/2047054401341370639

![Slide 13 image 1](images/1110/slide13-01.png)

Left stack labeled “CONTEXT ROT” (arrow downward): PLANNING, CODE, ERRORS, TESTING, CREATE PR, DEBATE BUGS. CREATE PR points at GITHUB. Right side, fed from GitHub: a CODE box and a BUGS box. BUGS points back to DEBATE BUGS.

## Slide 14

- Source
- Primary Model with Smart Friend
- themodernsoftware.dev

Link: https://x.com/walden_yan/status/2047054401341370639

![Slide 14 image 1](images/1110/slide14-01.png)

Left column: CONTEXT, ASK, READ/GREP, ASK, ANSWER. Right column: a dashed CONTEXT box, an orange “REQUEST FOR MORE CONTEXT”, and a green ANSWER. Blue arrows go from each ASK to the right; an orange arrow returns from the request box to the first ASK; a green arrow returns from ANSWER to the left ANSWER.

## Slide 15

- Meta skills for multi-agent orchestration
- themodernsoftware.dev
- Delegation & multi-threading
- Planning, scoping, architecting
  - Keep control and context on tasks
  - Spend time deciding complexity of tasks to be done before starting
  - Planning windows + quick task windows
- Code/plan reading
  - Code review is the new bottleneck
- Build up to multi-agent (scale your agent count iteratively)

## Slide 16

- Questions?
- themodernsoftware.dev
