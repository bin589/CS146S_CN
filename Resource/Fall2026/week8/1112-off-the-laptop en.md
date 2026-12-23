# Off the Laptop — extracted text of the public deck

> Source: https://off-the-laptop.rajesh.workers.dev
> Retrieved: 2026-12-01. [Original HTML snapshot](1112-off-the-laptop%20en.html).
> This is the readable text of the public slide page linked from the Fall 2026 syllabus for Thu 11/12. It is **not** a spoken transcript. The 2026-12-01 note said the footer marked both “PDF” and “Recording” as “soon”. Rechecking the archived HTML on 2026-12-23: the footer already linked `/off-the-laptop-slides.pdf`, and only Recording was marked “soon”. The PDF is now archived as [`1112-off-the-laptop en.pdf`](./1112-off-the-laptop%20en.pdf). The live HTML SHA-256 still matches the 2026-12-01 snapshot. Copyright belongs to the author.
>
> The syllabus lists the guest as Senior Director @ Cloudflare. That title is also on this deck (slide card: “Senior Director, Productivity Platform · Cloudflare”). The LinkedIn public page is a separate file and redacts the job title.

Off the Laptop: Architecting Background Agents at Cloudflare · CS146S Week 8
CS146S · Week 8 · Background Agents
Off the
Laptop
Architecting background agents at Cloudflare
What we built and the principles that survived
Rajesh Bhatia
Senior Director, Productivity Platform · Cloudflare
Stanford · Thursday, November 12, 2026
Z
your laptop, closed
delegate
the cloud never sleeps
running
needs you
done
asleep
Who we are · Cloudflare, 2026
Cloudflare is building the agent cloud
Infrastructure
A global network, plus GPUs
Compute
Workers, Durable Objects, Containers
Storage
KV, R2, D1
Models
Kimi, GLM, DeepSeek
Our models
Clef, Clairic
The platform in this talk is built on these primitives.
Source: Michelle Chen, “Cloudflare is a neolab”, AI Engineer Code Summit 2026 · aie26.mchen.workers.dev
Before class
I handed an agent a real job.
Then I left it alone.
# cs146s-live-demosent before class
RB
Rajesh today
/code In github.com/bhatiarajesh/cs146s-demo-shop: find the flakiest test and fix its root cause. Open a draft PR, then ping me here.
AI
Background agent today
On it. Provisioning a sandbox and cloning cs146s-demo-shop to find the flakiest test. This will take a few minutes.
running
A few minutes later
Let's check the thread.
I didn't watch it.
That's the point.
# cs146s-live-demofrom the dry run
AI
Background agent 10:52 PM
Draft PR open on cs146s-demo-shop
Flakiest test: checkout.test.js failed 21 of 50 runs on main
Root cause: one shared scratch folder, wiped on every call. Tests running at once deleted each other's receipts.
Results: the session reports 50 of 50 after the fix. I ran 20 checkout runs myself: 0 failures.
done · draft PR, not merged
01
The shift
From assisted to delegated
The shift
Assisted helps you type. Delegated helps you ship.
AssistedDelegated
Unit of workA turnA task
OutputA diffA PR, with evidence
Runs onYour laptopInfrastructure that doesn't sleep
Your roleIn the loopOn the loop
Scarce resourceYour typingYour attention
When it failsYou noticeNobody does, unless you design for it
Some context · Cloudflare, 2026
Adoption wasn't our problem.
97%
of R&D using AI coding tools
5,400
people using our AI tools in the last 90 days
1M+
AI code reviews since March
“No more walking around the office with a laptop cracked open.”
The bottleneck was the laptop.
don't close it!
the agent's still running
Sources: Cloudflare Q1 2026 earnings call (May 2026) · cloudflare.com/connect/2026 (Oct 2026) · blog.cloudflare.com/how-we-use-ai-with-cloudflare-os (Aug 2026)
The core idea
The laptop was secretly doing six jobs
1 · TriggerYou press Enter.
2 · StateYour disk and scrollback.
3 · ComputeYour CPU and fans.
4 · IdentityYour keys and cookies.
5 · NetworkYour VPN.
6 · SupervisionYour eyeballs.
02
Architecture
One diagram, seven principles
Cloudflare OS v1 · background-agent architecture
One diagram, six jobs
Interactions
Control Plane
Routing
Workspace Agent
User Object
Sandbox
Browser
CLI
Chat Thread
Portrouting
Webapp
Hooks
Task
Scheduler
MCPs
Code Mode
Webfetch
Integrations
Config
Workspace Management
OpenCode
Dev server
SandboxSupervisor
OAuth Gateway
Egress Proxy
AI Gateway
Internet
Jobs
Trigger
State
Compute
Identity
Network
Supervision
Overview
Three ways in.
One control plane.
Disposable hands.
The unit of work is a workspace: one conversation, one sandbox, its own tools and memory.
Built withWorkers · Durable Objects · Containers · Agents SDK
Cloudflare OS v1: pilot in April, company-wide in May 2026
1 · Trigger
Anything can start work
Browser, CLI, chat, webhooks, and a built-in scheduler. All of them are just events.
Built withWorkers routing · webhooks · Agents SDK schedule()
2 · State
The brain is durable
One Durable Object per workspace, with its own SQLite. It hibernates for almost nothing.
Built withDurable Objects · Agents SDK · this.sql
3 · Compute
The hands are disposable
OpenCode and your dev servers run in a container. A supervisor restores it and backs it up.
Built withContainers · Sandbox SDK · R2
4 · Identity
Acts as you, without your keys
A user object holds grants and config. An OAuth gateway holds the tokens, never the sandbox.
Built withDurable Objects · Cloudflare Access · OAuth · GitHub App
5 · Network
Every byte out is mediated
An egress proxy adds credentials and logs every request. Unknown hosts never get credentials.
Built withSandbox SDK outbound handlers · Workers
6 · Supervision
Nobody's watching, so make it software
The agent plans, dispatches, and checks the work. Every model call goes through AI Gateway.
Built withAgents SDK · MCP · Code Mode · AI Gateway
The principles behind the diagram
Seven principles that survived
1Make waiting free
2Reply where the work came from
3Check the world on every wake
4Keep keys out of the sandbox
5Enforce security outside the model
6Interrupt only for decisions and failures
7Turn repeat work into code
Principle 1 of 7
Make waiting free
The brain
Almost free while it waits
Holds the conversation, the plan, the events
Built withDurable Objects
The hands
Costs money while it runs
Holds the repo, the tools, the dev server
Built withContainers
Idle cost sets fleet size.
Principle 2 of 7
Reply where the work came from
Anything can start work
Chat · CLI · webhook · schedule · email
To the agent, it's all one event
It wakes, plans, and acts
The answer goes back the same way
The same thread, the PR, your inbox
The thread is the workspace.
Principle 3 of 7
Check the world on every wake
Brain
sends task 41 to sandbox 7
checks: no result yet → sends task 41 again
Hands
sandbox 7
✕
crashed, replaced
sandbox 8
Events
result for task 41 · from sandbox 7
late, from a dead sandbox: ignore
result for task 41 · from sandbox 8 ✓
Events from a dead sandbox are history, not instructions.
Principle 4 of 7
Keep keys out of the sandbox
The sandbox has no keys
It runs a plain git push
The proxy adds your key
Checks your grant, adds the key, logs it
GitHub sees you
A normal request, made as you
// runs in a Worker, outside the sandbox
AgentSandbox.outboundByHost = {
"api.github.com": (req, env, ctx) => addYourKey(req, env, ctx),
};
simplified · full code on B6
Owning the sandbox gets you a sandbox. Not your keys.
Built with Sandbox SDK outbound handlers · developers.cloudflare.com/sandbox/sdk/guides/outbound-traffic/
Principle 5 of 7
Enforce security outside the model
1Request
2Intercept
3Classify
4Guard
5Decide
6Inject
7Audit
Assume the model will be tricked.
Design so it doesn't matter.
Principle 6 of 7
Interrupt only for decisions and failures
FLEET INBOX2 need you · 3 running · 4 done
needs youApprove push to payments-api
Review
blockedNeeds grant: Drive write
Grant once
doneFlaky test fixed, PR open
Open PR
runningDependency upgrade
Peek
“I'm on step 4” isn't worth a ping.
Every “needs you” is decidable in 30 seconds.
Batch the rest. Quiet is a feature.
Principle 7 of 7
Turn repeat work into code
Before
The same report, rebuilt every morning
Same tokens, every day
After
A script for the deterministic part
The model reads only what changed. Cheaper, faster, same answer.
“The cheapest token is the one you never spend.”
Principle 7, applied to tools
Code Mode: the model writes the API calls
Normal tool calling puts every tool's definition in context up front.
Cloudflare API as native tools2,500+ endpoints, one tool each
≈ 1.17M tokens
A typical MCP serverGitLab: 34 tools
≈ 15K tokens
Code Mode2 tools: search() + execute()
≈ 1K tokens, however big the API gets
const mrs = await gitlab.mergeRequests.list({ state: "opened" });
return mrs.filter(mr => daysSince(mr.updated_at) > 14 && !mr.draft);
// runs in an isolate: 6 stale MRs come back, not 400
Source: blog.cloudflare.com/code-mode-mcp (Feb 2026) · token counts measured with tiktoken · GitLab MCP figure from our internal stack
Principle 1, applied to fleets
One orchestrator, many sessions
Waiting is free, so one person can run dozens of agents at once.
The orchestrator
Plans, dispatches, steers, verifies
One session per piece of work
dispatch
done event
runningMigrate API client
needs youApprove schema change?
asleepWaiting on CI
doneDocs fix
Completion wakes the orchestrator. Never a poll.
03
Issue-to-PR
Pipelines, patterns, and what good delegation sounds like
An issue-to-PR pipeline
From alert to draft MR, before anyone's awake
from our pilot
1Detect
An alert wakes a workspace
2Understand
Trace, deploys, owning code
3Change
Reproduce, fix, add a test
4Verify
Tests, lint, AI review
5Hand back
Draft MR + summary
6Human
Review, merge, or redirect
Trust is earned in the transcript
What good delegation sounds like
paraphrased from pilot sessions
Shows evidence
“Done. Failed 7 of 50 runs before, 0 of 200 after. Cause: a shared temp dir.”
Asks at scope boundaries
“This changes a public API you didn't ask about. Proceed, or open an issue?”
Admits estimate errors
“Heads up: this is 4× the scope I quoted. Narrow fix, refactor, or stop?”
04
Engineers → everyone
Cloudflare OS, v1 to v2
Cloudflare OS · v1 → v2
From a harness in a container to an operating system
Start with nothing
Zero capabilities by default
Gatekeeper Workers
Policy check on every capability
Policy follows data
Private data stays private
Apps are Workers
Each with its own SQLite
Built withDynamic Workers · Durable Object Facets · Gatekeepers · open source
Source: blog.cloudflare.com/how-we-use-ai-with-cloudflare-os (Aug 2026)
05 · Takeaways
If you're building this tomorrow
1Make waiting free
2Reply where the work came from
3Check the world on every wake
4Keep keys out of the sandbox
5Enforce security outside the model
6Interrupt only for decisions and failures
7Turn repeat work into code
Takeaways · it's not just us
“Everybody’s building roughly the same stuff.”
Justin Schroeder, Standard Agents · Cloudflare Connect 2026
NeedStandard AgentsCloudflare OS v1
Durable stateA Durable Object per threadAn agent per workspace
Wake on its ownAn alarm queue in SQLiteschedule() on one alarm
Survive deploysA watchdog re-fires alarmsReconcile on every wake
Untrusted codeDynamic WorkersCode Mode, sandboxes
Source: “Building durable agents with Durable Objects”, Cloudflare Connect 2026 · youtube.com/watch?v=VBsqp3NutAE
Takeaways
Open problems: come work on these
Verification
Right, without reading every line?
Interrupt policy
When to ask, when to decide?
Information-flow control
Where is data allowed to go?
Multiplayer authority
Three people, one agent: whose permissions?
Exactly-once side effects
Safe retries for emails and deploys
Self-healing environments
Workspaces that fix themselves
Thank you
Background agents are a distributed‑systems problem with a language model inside.
That's where this stops being an assistant and starts becoming a system.
READ MORE
blog.cloudflare.com/internal-ai-engineering-stack
blog.cloudflare.com/how-we-use-ai-with-cloudflare-os
blog.cloudflare.com/code-mode-mcp
developers.cloudflare.com/agents/harnesses
developers.cloudflare.com/sandbox
github.com/cloudflare/cloudflare-os
SAY HI
Rajesh Bhatia · linkedin.com/in/rajeshbh
Slides: off-the-laptop.rajesh.workers.dev
We're hiring interns: cloudflare.com/careers
Scan for the slides
Questions?
‹ Back
Next ›
Off the Laptop · Rajesh Bhatia · Stanford CS146S
PDF·
Recording soon·
LinkedIn·
X
Present