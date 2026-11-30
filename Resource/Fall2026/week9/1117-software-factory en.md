# 1117-software-factory — slide transcript

> Unofficial English text extraction from the source `.pptx`, one section per slide, in presentation order.

> Source: [`1117-software-factory en.pptx`](./1117-software-factory%20en.pptx) · extracted 2026-12-01 · images in `images/1117/`

> The course site wraps this deck in a newsletter confirmation dialog (`gated: true`). The file below is the public Google Slides `/export/pptx` of the same presentation id. Speaker-note URLs are copied from the pptx.

## Slide 1

- The Modern Software Developer
- CS146S
- Stanford University, Fall 2026
- Mihail Eric
- themodernsoftware.dev

## Slide 2

- Logistics
- Assignment 6 due this Sunday
- Guest lecture - STLC 111 (all Thursday lectures moving forward)
- Michele Catasta, President @ Replit
- themodernsoftware.dev

![Slide 2 image 1](images/1117/slide02-01.png)

Portrait photo. No text on the image.

## Slide 3

- The Software Factory
- themodernsoftware.dev

## Slide 4

- Why
- themodernsoftware.dev
- As coding agents have gotten incredibly good, we’re moving toward a world of orchestrating software tasks with humans on the loop rather than in the loop
- Most software takes a relatively predictable format of work so this is the next evolution of automation workflows

## Slide 5

- Definitions
- themodernsoftware.dev
- A production line. A fleet of cloud-based background agents that take work from wherever it originates (an issue, a Slack thread, a Sentry alert, a cron schedule), do it in an isolated environment, and return a pull request
- Quality control. CI, static analysis, tests, and an AI reviewer that inspect every artifact against the same standard, regardless of who or what prompted it
- A feedback loop. When a defect gets through, the system captures why and turns it into a doc, a skill, a lint rule, or a tool so the defect rate falls over time
- Humans move from execution toward intent, judgment, governance, and system design

## Slide 6

- Factory Prerequisites
- themodernsoftware.dev
- Tool access
- Isolated control plane
- Agent readiness

**Speaker notes:**

- Runnable: can an agent start your dev environment "without… any human in the loop?" (0:08:58). Then you can scale it out on separate VMs.
- Accessible: can the agent reach the external context and tools relevant to the task?
- Verifiable: can it verify its own changes? Eric: people "should be spending a lot more time… building verifiable systems" (0:09:57).
- Source: Eric Zakariasson (Cursor), AIE Europe 2026: https://www.youtube.com/watch?v=rnDm57Py54A

## Slide 7

- The Software Factory
- themodernsoftware.dev

![Slide 7 image 1](images/1117/slide07-01.png)

A circle labeled “A cloud software factory”. Around the circle, clockwise from the top: New product idea or bug reported → Triage → Spec → Implement → Reviewing the code → Verify → Ship → Reviewing the product → Monitor, back to the top. Three dashed callouts: “Reviewing the spec”, “Reviewing the code”, “Reviewing the product”.

**Speaker notes:**

- Source: https://x.com/zachlloydtweets/status/2099941244063432720

## Slide 8

- Anatomy of a software factory
- themodernsoftware.dev

![Slide 8 image 1](images/1117/slide08-01.png)

Top bar: Factory definition (code) — Skills, Rules · AGENTS.md, Automations config — “governs every stage”. Left triggers: Slack, Linear, GitHub issues, Schedules, Alerts. Orchestrator loop: Triage → Spec → Implement → Review → Verify, then Ship (Pull request → Merge → Deploy) and Monitor (errors · alerts · usage). Human gates under Spec (“Approve spec”), Review (“Risk-tiered review”), Verify (“Product check”). Boxes: Isolated sandbox (one per agent run, no prod credentials, isolation = permissions) and Verification (AI judges · scorers, tests · CI, computer-use checks). Dashed loop: “new issues feed triage”. Bottom: Telemetry & metrics — Cost per PR, Cycle time, Human touches per PR — “observer agents PR the factory”.

**Speaker notes:**

- Read it left to right: work arrives from Slack, Linear, GitHub issues, schedules or alerts; the orchestrator runs triage, spec, implement, review, verify; then ship (PR, merge, deploy) and monitor.
- Everything is governed by the factory definition in code: skills, rules / AGENTS.md, automations config. Each agent runs in its own isolated sandbox; verification is tests/CI, AI judges and computer-use checks.
- Humans sit at three gates: approve the spec, risk-tiered review, product check. Two dashed loops: monitoring files new issues back into triage, and telemetry (cost per PR, cycle time, human touches) lets observer agents PR improvements to the factory definition, which humans merge.

## Slide 9

- themodernsoftware.dev

![Slide 9 image 1](images/1117/slide09-01.jpg)

Flowchart. New task or issue → Triage agent runs → Triage outcome. Branches: “Needs specs due to scope or ambiguity” → Spec agent runs → Human reviews specs (Needs revision loops back; Approved continues); “Automatable” skips to Implementation agent runs; “Needs human clarification” → Human provides input, back to triage; “Park for now” → Park issue for now, back to triage. Then Implementation agent runs → Code review agent runs → Verification agent runs → Human reviews code and verification output → Ready to ship? “Not ready” returns to code review. Approved → CI / CD → Ship it → Monitoring agent runs → Issue detected? Yes, create issue → Create issue → Factory loop continues; No → Continue monitoring.

**Speaker notes:**

- https://x.com/zachlloydtweets/status/2069789929073262945
- 1. Triage agent runs and tries to understand and repro issue
- If it determines the task is automatable → hand it to the implementation agent
- If it needs specs because of ambiguity or scope → have the spec agent spec it
- If it’s ambiguous → get human input and re-run, or just decide to park the issue for now
- 2. [If necessary] Spec agent runs
- Human reviews specs and then passes to implementation agent
- 3. Implementation agent writes code
- 4. Code review agent reviews code
- 5. Verification agent does computer-use or other verification
- 6. Human reviews code and verification output
- If necessary, go back to step 2, 3, 4 or 5
- 8. CI / CD
- 9. Ship it
- 10. Monitor agent runs and creates issues if need be completing the loop

The notes skip a step numbered 7. That gap is in the pptx.

## Slide 10

- Tasks in the Factory
- themodernsoftware.dev
- PR reviews
- CI failures
- Merge conflicts
- First pass investigation into production incidents
- Security vulnerabilities

## Slide 11

- What humans do
- themodernsoftware.dev
- Worker to manager: plan synchronously, execute asynchronously
- Review is routed by risk: humans own security, data and payments
- An agent going off the rails is a signal to improve the factory
- Humans stay accountable for what ships

## Slide 12

- Judges score every run
- themodernsoftware.dev
- An AI judge grades each run against the spec

![Slide 12 image 1](images/1117/slide12-01.png)

Agent run (diff · trace · spec) → scorers: Tests · CI (“does it build and pass?”), Spec adherence (“LLM judge vs. the spec”), Custom checks (“e.g. redundant tests”) → Score every run → Pass (“open the PR”), Repeated failure (“improve the factory”), Fail (“veto · agent retries”). A dashed arrow labeled “agent course-corrects” returns from Fail to the agent run.

**Speaker notes:**

- Score runs, not vibes: an LLM judge grades each whole run. Zach's demo shows scorers such as one that catches agents writing redundant tests (AIE NYC, 0:12:45).
- Spotify's Honk judge checks the diff against the original prompt. It vetoes about a quarter of agent sessions, and the agent course-corrects about half the time after a veto. Most common trigger: going outside the prompt.
- Spotify Honk, part 3: https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3

## Slide 13

- Benchmark on your own history
- themodernsoftware.dev
- Private benchmarks beat public ones: replay your own past PRs to compare models and setups

![Slide 13 image 1](images/1117/slide13-01.png)

“Your past PRs / real tasks, known outcomes” enter “hermetic replay”. Config A and Config B (each “model + harness”) are each scored for Quality and Cost, then compared: “quality vs. cost on your work”. Example box: “Adversarial review / +140% cost / +7.5% quality / ‘So, probably not’”.

**Speaker notes:**

- Private benchmarks > public benchmarks: replay your own past tasks to compare models and harnesses on cost vs. quality (chart: correctness vs. average cost per model).
- Zach Lloyd, AIE NYC: https://www.youtube.com/watch?v=nKjPBAw_N_0

## Slide 14

- Factory metrics
- themodernsoftware.dev
- Cost per PR and cycle time
- Human touches per PR
- Share of merged PRs that went through the factory
- Not lines of code or tokens

**Speaker notes:**

- Measure cost and throughput per shipped change: cost per PR, cycle time, human touches per PR, and the share of merged PRs that went through the factory. Not lines of code or tokens.
- Zach reports cost per PR trending down as Warp moved to a factory approach. His exact figures vary across sources, so present it as a trend only.
- Sources: https://www.warp.dev/blog/rolling-out-software-factories
- Zach Lloyd, AIE World's Fair: https://www.youtube.com/watch?v=tUPPVhBBcoM

## Slide 15

- Factory modes
- themodernsoftware.dev
- Frankenstein
- Stitch together your existing workflow (Claude automations, Devin, etc)
- Infrastructure-as-code
  - The full factory definition exists in code like Terraform (see Warp)
  - The factory is a versioned file in the repo: diff it, review it, roll it back

## Slide 16

- Crawl, walk, run
- themodernsoftware.dev
- Start with chores and repos that have good tests
- Meet people where they work: Slack, Linear, GitHub
- Encourage it, don’t require it
- Risk tiers decide what still needs human review

**Speaker notes:**

- Crawl: point automations on chores (triage, review, Sentry fixes, CI self-heal), in standardized repos with good tests. Walk: one end-to-end factory on a simple surface. Run: complex repos.
- Meet people where they work: prompt from Slack, Linear or GitHub, not a new portal. "Encourage but don't require it."
- Risk tiers: auto-approve low-risk changes and route high-risk ones to people.
- Sources: https://www.warp.dev/blog/adopting-the-software-factory-model-crawl-walk-run
- https://www.warp.dev/blog/rolling-out-software-factories

## Slide 17

- Questions?
- themodernsoftware.dev
