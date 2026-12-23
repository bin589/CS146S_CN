# Off the Laptop — PDF page text

> Source PDF: [`1112-off-the-laptop en.pdf`](./1112-off-the-laptop%20en.pdf)
> Official URL: https://off-the-laptop.rajesh.workers.dev/off-the-laptop-slides.pdf
> Retrieved: 2026-12-23. The HTML deck archived on 2026-12-01 already linked this PDF; the earlier notes that called the PDF “soon” were wrong. `pypdf` reads **35 pages**. Numbered slides on the pages run 1–29; several architecture builds share the footer “10 / 29”. Unofficial text extraction, one section per PDF page. This is not a spoken transcript. Copyright belongs to the author.

## Page 1

C S 146 S  ·  W E E K  8  ·  B AC KG R O U N D  AG E N T S
Off the
Laptop
Architecting background agents at Cloudflare
What we built and the principles that survived
Rajesh Bhatia
Senior Director, Productivity Platform · Cloudflare
Stanford · Thursday, November 12, 2026
Z
Z
Z
your laptop, closed
delegate
the cloud never sleeps
running needs you done asleep

## Page 2

W H O  W E  A R E  ·  C LO U D F L A R E , 2026
Cloudflare is building the agent cloud
Infrastructure
A global network, plus
GPUs
Compute
Workers, Durable
Objects, Containers
Storage
KV, R2, D1
Models
Kimi, GLM, DeepSeek
Our models
Clef, Clairic
The platform in this talk is built on these primitives.
Source: Michelle Chen, “Cloudflare is a neolab”, AI Engineer Code Summit 2026 · aie26.mchen.workers.dev
Off the Laptop · CS146S · Stanford 2 / 29

## Page 3

B E F O R E  C L A S S
I handed an agent a
real job.
Then I left it alone.
# cs146s-live-demo
RB Rajesh today
/code In github.com/bhatiarajesh/cs146s-demo-shop : find
the flakiest test and fix its root cause. Open a draft PR, then ping
me here.
AI Background agent today
On it. Provisioning a sandbox and cloning cs146s-demo-shop to
find the flakiest test. This will take a few minutes.
running
sent before class
Off the Laptop · CS146S · Stanford 3 / 29

## Page 4

A  F E W  M I N UT E S  L AT E R
Let's check the
thread.
# cs146s-live-demo
AI Background agent 10:52 PM
Draft PR open on cs146s-demo-shop
Flakiest test: checkout.test.js  failed 21 of 50 runs on main
Root cause: one shared scratch folder, wiped on every call. Tests
running at once deleted each other's receipts.
Results: the session reports 50 of 50 after the fix. I ran 20 checkout
runs myself: 0 failures.
done · draft PR, not merged
I didn't watch it.
That's the point.
from the dry run
Off the Laptop · CS146S · Stanford 4 / 29

## Page 5

0101
The shift
From assisted to delegated
Off the Laptop · CS146S · Stanford 5 / 29

## Page 6

T H E  S H I F T
Assisted helps you type. Delegated helps you ship.
ASSISTED DELEGATED
Unit of work A turn A task
Output A diff A PR, with evidence
Runs on Your laptop Infrastructure that doesn't sleep
Your role In the loop On the loop
Scarce resource Your typing Your attention
When it fails You notice Nobody does, unless you design for it
Off the Laptop · CS146S · Stanford 6 / 29

## Page 7

S O M E  C O N T E XT  ·  C LO U D F L A R E , 2026
Adoption wasn't our problem.
97%
of R&D using AI coding tools
5,400
people using our AI tools in the last 90 days
1M+
AI code reviews since March
The bottleneck
was the laptop.
don't close it!
the agent's still running
“ No more walking around the office with a laptop cracked open.”
Sources: Cloudflare Q1 2026 earnings call (May 2026) · cloudflare.com/connect/2026 (Oct 2026) · blog.cloudflare.com/how-we-use-ai-with-cloudflare-os (Aug 2026)
Off the Laptop · CS146S · Stanford 7 / 29

## Page 8

T H E  C O R E  I D E A
The laptop was secretly doing six jobs
1 · TRIGGER
You press Enter.
2 · STATE
Your disk and scrollback.
3 · COMPUTE
Your CPU and fans.
4 · IDENTITY
Your keys and cookies.
5 · NETWORK
Your VPN.
6 · SUPERVISION
Your eyeballs.
Off the Laptop · CS146S · Stanford 8 / 29

## Page 9

0202
Architecture
One diagram, seven principles
Off the Laptop · CS146S · Stanford 9 / 29

## Page 10

C LO U D F L A R E  O S  V1  ·  B AC KG R O U N D -AG E N T  A R C H I T E CTU R E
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
Port
routing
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
Sandbox
Supervisor
OAuth Gateway
Egress Proxy
AI Gateway
Internet
OVERVIEW
Three ways in.
One control plane.
Disposable hands.
The unit of work is a
workspace: one
conversation, one sandbox,
its own tools and memory.
BUILT WITH
Workers · Durable Objects ·
Containers · Agents SDK
Cloudflare OS v1: pilot in
April, company-wide in
May 2026
Off the Laptop · CS146S · Stanford 10 / 29

## Page 11

C LO U D F L A R E  O S  V1  ·  B AC KG R O U N D -AG E N T  A R C H I T E CTU R E
One diagram, six jobs
Control Plane
Routing
Workspace Agent
User Object
Sandbox
Port
routing
Task
MCPs
Code Mode
Webfetch
Integrations
Config
Workspace Management
OpenCode
Dev server
Sandbox
Supervisor
OAuth Gateway
Egress Proxy
AI Gateway
Internet
1 · TRIGGER
Anything can
start work
Browser, CLI, chat,
webhooks, and a built-in
scheduler. All of them are
just events.
BUILT WITH
Workers routing · webhooks ·
Agents SDK schedule()
Off the Laptop · CS146S · Stanford 10 / 29

## Page 12

C LO U D F L A R E  O S  V1  ·  B AC KG R O U N D -AG E N T  A R C H I T E CTU R E
One diagram, six jobs
Interactions
Control Plane
Routing
User Object
Sandbox
Browser
CLI
Chat Thread
Port
routing
Webapp
Hooks
Scheduler
MCPs
Code Mode
Webfetch
Integrations
Config
Workspace Management
OpenCode
Dev server
Sandbox
Supervisor
OAuth Gateway
Egress Proxy
AI Gateway
Internet
2 · STATE
The brain is
durable
One Durable Object per
workspace, with its own
SQLite. It hibernates for
almost nothing.
BUILT WITH
Durable Objects · Agents SDK ·
this.sql
Off the Laptop · CS146S · Stanford 10 / 29

## Page 13

C LO U D F L A R E  O S  V1  ·  B AC KG R O U N D -AG E N T  A R C H I T E CTU R E
One diagram, six jobs
Interactions
Control Plane
Routing
Workspace Agent
User Object
Browser
CLI
Chat Thread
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
OAuth Gateway
Egress Proxy
AI Gateway
Internet
3 · COMPUTE
The hands are
disposable
OpenCode and your dev
servers run in a container. A
supervisor restores it and
backs it up.
BUILT WITH
Containers · Sandbox SDK · R2
Off the Laptop · CS146S · Stanford 10 / 29

## Page 14

C LO U D F L A R E  O S  V1  ·  B AC KG R O U N D -AG E N T  A R C H I T E CTU R E
One diagram, six jobs
Interactions
Control Plane
Routing
Workspace Agent
Sandbox
Browser
CLI
Chat Thread
Port
routing
Webapp
Hooks
Task
Scheduler
MCPs
Code Mode
Webfetch
OpenCode
Dev server
Sandbox
Supervisor
Egress Proxy
AI Gateway
Internet
4 · IDENTITY
Acts as you,
without your keys
A user object holds grants
and config. An OAuth
gateway holds the tokens,
never the sandbox.
BUILT WITH
Durable Objects · Cloudflare
Access · OAuth · GitHub App
Off the Laptop · CS146S · Stanford 10 / 29

## Page 15

C LO U D F L A R E  O S  V1  ·  B AC KG R O U N D -AG E N T  A R C H I T E CTU R E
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
Port
routing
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
Sandbox
Supervisor
OAuth Gateway
AI Gateway
5 · NETWORK
Every byte out is
mediated
An egress proxy adds
credentials and logs every
request. Unknown hosts
never get credentials.
BUILT WITH
Sandbox SDK outbound
handlers · Workers
Off the Laptop · CS146S · Stanford 10 / 29

## Page 16

C LO U D F L A R E  O S  V1  ·  B AC KG R O U N D -AG E N T  A R C H I T E CTU R E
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
Port
routing
 Webapp
 Hooks
Task
 Scheduler
Integrations
 Config
Workspace Management
OpenCode
Dev server
Sandbox
Supervisor
OAuth Gateway
Egress Proxy
Internet
Jobs
Trigger
State
Compute
Identity
Network
Supervision
6 · SUPERVISION
Nobody's
watching, so
make it software
The agent plans,
dispatches, and checks the
work. Every model call goes
through AI Gateway.
BUILT WITH
Agents SDK · MCP · Code Mode ·
AI Gateway
Off the Laptop · CS146S · Stanford 10 / 29

## Page 17

T H E  P R I N C I P L E S  B E H I N D  T H E  D I AG R A M
Seven principles that survived
11 Make waiting free
22 Reply where the work came from
33 Check the world on every wake
44 Keep keys out of the sandbox
55 Enforce security outside the model
66 Interrupt only for decisions and failures
77 Turn repeat work into code
Off the Laptop · CS146S · Stanford 11 / 29

## Page 18

P R I N C I P L E  1  O F  7
Make waiting free
THE BRAIN
Almost free while it waits
Holds the conversation, the plan, the events
BUILT WITH Durable Objects
THE HANDS
Costs money while it runs
Holds the repo, the tools, the dev server
BUILT WITH Containers
Idle cost sets fleet size.
Off the Laptop · CS146S · Stanford 12 / 29

## Page 19

P R I N C I P L E  2  O F  7
Reply where the work came from
Anything can
start work
Chat · CLI · webhook ·
schedule · email
To the agent,
it's all one event
It wakes, plans, and acts
The answer goes
back the same way
The same thread, the PR,
your inbox
The thread is the workspace.
Off the Laptop · CS146S · Stanford 13 / 29

## Page 20

P R I N C I P L E  3  O F  7
Check the world on every wake
Events from a dead sandbox are history, not instructions.
BRAIN sends task 41 to sandbox 7 checks: no result yet → sends task 41 again
HANDS sandbox 7 ✕
crashed, replaced
sandbox 8
EVENTS
 result for task 41 · from sandbox 7
late, from a dead sandbox: ignore
result for task 41 · from sandbox 8 ✓
Off the Laptop · CS146S · Stanford 14 / 29

## Page 21

P R I N C I P L E  4  O F  7
Keep keys out of the sandbox
The sandbox
has no keys
It runs a plain git push
The proxy
adds your key
Checks your grant, adds the
key, logs it
GitHub sees you
A normal request, made as you
// runs in a Worker, outside the sandbox
AgentSandbox.outboundByHost = {
  "api.github.com": (req, env, ctx) => addYourKey(req, env, ctx),
};
Owning the sandbox gets you a sandbox. Not your keys.
simplified · full code on B6
Built with Sandbox SDK outbound handlers · developers.cloudflare.com/sandbox/sdk/guides/outbound-traffic/
Off the Laptop · CS146S · Stanford 15 / 29

## Page 22

P R I N C I P L E  5  O F  7
Enforce security outside the model
1
Request
2
Intercept
3
Classify
4
Guard
5
Decide
6
Inject
7
Audit
Assume the model will be tricked.
Design so it doesn't matter.
Off the Laptop · CS146S · Stanford 16 / 29

## Page 23

P R I N C I P L E  6  O F  7
Interrupt only for decisions and failures
FLEET INBOX 2 need you · 3 running · 4 done
NEEDS YOU Approve push to payments-api Review
BLOCKED Needs grant: Drive write Grant once
DONE Flaky test fixed, PR open Open PR
“I'm on step 4” isn't worth a ping.
Every “needs you” is decidable
in 30 seconds.
Batch the rest. Quiet is a feature.
RUNNING Dependency upgrade Peek
Off the Laptop · CS146S · Stanford 17 / 29

## Page 24

P R I N C I P L E  7  O F  7
Turn repeat work into code
BEFORE
The same report,
rebuilt every morning
Same tokens, every day
AFTER
A script for the
deterministic part
The model reads only what changed. Cheaper, faster,
same answer.
“The cheapest token is the one you never spend.”
Off the Laptop · CS146S · Stanford 18 / 29

## Page 25

P R I N C I P L E  7, A P P L I E D  TO  TO O L S
Code Mode: the model writes the API calls
Normal tool calling puts every tool's definition in context up front.
Cloudflare API as native tools
2,500+ endpoints, one tool each
A typical MCP server
GitLab: 34 tools
Code Mode
2 tools: search() + execute()
const mrs = await gitlab.mergeRequests.list({ state: "opened" });
return mrs.filter(mr => daysSince(mr.updated_at) > 14 && !mr.draft);
// runs in an isolate: 6 stale MRs come back, not 400
≈ 1.17M tokens
≈ 15K tokens
≈ 1K tokens, however big the API gets
Source: blog.cloudflare.com/code-mode-mcp (Feb 2026) · token counts measured with tiktoken · GitLab MCP figure from our internal stack
Off the Laptop · CS146S · Stanford 19 / 29

## Page 26

P R I N C I P L E  1, A P P L I E D  TO  F L E E T S
One orchestrator, many sessions
Waiting is free, so one person can run dozens of agents at once.
THE ORCHESTRATOR
Plans, dispatches,
steers, verifies
One session per piece of work
dispatch
done event
running
Migrate API client
needs you
Approve schema
change?
asleep
Waiting on CI
done
Docs fix
Completion wakes the orchestrator. Never a poll.
Off the Laptop · CS146S · Stanford 20 / 29

## Page 27

0303
Issue-to-PR
Pipelines, patterns, and what good delegation sounds like
Off the Laptop · CS146S · Stanford 21 / 29

## Page 28

A N  I S S U E -TO - P R  P I P E L I N E
From alert to draft MR, before anyone's awake
from our pilot
1
Detect
An alert wakes
a workspace
2
Understand
Trace, deploys,
owning code
3
Change
Reproduce, fix,
add a test
4
Verify
Tests, lint, AI
review
5
Hand back
Draft MR +
summary
6
Human
Review, merge,
or redirect
Off the Laptop · CS146S · Stanford 22 / 29

## Page 29

T R U S T  I S  E A R N E D  I N  T H E  T R A N S C R I P T
What good delegation sounds like
paraphrased from pilot sessions
SHOWS EVIDENCE
“Done. Failed 7 of 50 runs
before, 0 of 200 after.
Cause: a shared temp dir.”
ASKS AT SCOPE BOUNDARIES
“This changes a public API
you didn't ask about.
Proceed, or open an
issue?”
ADMITS ESTIMATE ERRORS
“Heads up: this is 4× the
scope I quoted. Narrow fix,
refactor, or stop?”
Off the Laptop · CS146S · Stanford 23 / 29

## Page 30

0404
Engineers → everyone
Cloudflare OS, v1 to v2
Off the Laptop · CS146S · Stanford 24 / 29

## Page 31

C LO U D F L A R E  O S  ·  V1  →  V2
From a harness in a container to an operating system
Start with nothing
Zero capabilities by default
Gatekeeper Workers
Policy check on every capability
Policy follows data
Private data stays private
Apps are Workers
Each with its own SQLite
BUILT WITH Dynamic Workers · Durable Object Facets · Gatekeepers · open source
Source: blog.cloudflare.com/how-we-use-ai-with-cloudflare-os (Aug 2026)
Off the Laptop · CS146S · Stanford 25 / 29

## Page 32

05  ·  TA K E AWAYS
If you're building this tomorrow
11 Make waiting free
22 Reply where the work came from
33 Check the world on every wake
44 Keep keys out of the sandbox
55 Enforce security outside the model
66 Interrupt only for decisions and failures
77 Turn repeat work into code
Off the Laptop · CS146S · Stanford 26 / 29

## Page 33

TA K E AWAYS  ·  I T' S  N OT  J U S T  U S
“Everybodyʼs building roughly the same stuff.”
Justin Schroeder, Standard Agents · Cloudflare Connect 2026
NEED STANDARD AGENTS CLOUDFLARE OS V1
Durable state A Durable Object per thread An agent per workspace
Wake on its own An alarm queue in SQLite schedule() on one alarm
Survive deploys A watchdog re-fires alarms Reconcile on every wake
Untrusted code Dynamic Workers Code Mode, sandboxes
Source: “Building durable agents with Durable Objects”, Cloudflare Connect 2026 · youtube.com/watch?v=VBsqp3NutAE
Off the Laptop · CS146S · Stanford 27 / 29

## Page 34

TA K E AWAYS
Open problems: come work on these
Verification
Right, without reading every line?
Interrupt policy
When to ask, when to decide?
Information-flow control
Where is data allowed to go?
Multiplayer authority
Three people, one agent: whose
permissions?
Exactly-once side effects
Safe retries for emails and
deploys
Self-healing environments
Workspaces that fix themselves
Off the Laptop · CS146S · Stanford 28 / 29

## Page 35

T H A N K  YO U
Background agents are a distributed-systems
problem with a language model inside.
That's where this stops being an assistant and starts becoming a system.
R E A D  M O R E
blog.cloudflare.com/internal-ai-engineering-stack
blog.cloudflare.com/how-we-use-ai-with-cloudflare-os
blog.cloudflare.com/code-mode-mcp
developers.cloudflare.com/agents/harnesses
developers.cloudflare.com/sandbox
github.com/cloudflare/cloudflare-os
SAY  H I
Rajesh Bhatia · linkedin.com/in/rajeshbh
Slides: off-the-laptop.rajesh.workers.dev
We're hiring interns: cloudflare.com/careers
Scan for the slides
Questions?
Off the Laptop · CS146S · Stanford 29 / 29
