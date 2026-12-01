# If you can verify it, an agent can solve it

> Source PDF: [`1022-eno-reyes en.pdf`](./1022-eno-reyes%20en.pdf)
> Official link: https://drive.google.com/file/d/1Nbi1QEdiLXFBFAu1lRKkTkd85QRGpWOx/view?usp=drive_link
> Retrieved: 2026-12-01. The Drive file is a PDF, not a Google Slides presentation (`/export/pptx` returned HTTP 400). `pypdf` reads **30 pages**. `file(1)` reported 8 pages; the extracted text below follows pypdf.
> Unofficial text extraction, one section per page. This is the guest deck newly linked on the syllabus for Thu 10/22. It is not a transcript of what was said. The LinkedIn snapshot stays in [`1022-eno-reyes en.md`](./1022-eno-reyes%20en.md). Copyright belongs to the author.

## Page 1

STANFORD · ENO REYES, FACTORY

If you can verify it, an agent can solve it.

Agent Readiness, and why the world matters more than the brain.

## Page 2

QUICK POLL

Hands up if you used an agent this week. Keep it up if it did exactly what you asked.

## Page 3

THE USUAL DIAGNOSIS

When agents fail, we blame the brain.

- “The model is dumb.” — EVERYONE, AT 2 AM
- “Wait for the next model.” — THE OPTIMIST
- “It doesn’t get our codebase.” — THE SENIOR ENGINEER

Today’s claim: it’s mostly the environment.

## Page 4

01 · A short history of being smart

What 3 million years of humans teach us about agents.

## Page 5

01 · HUMANS

Brains grew slowly. Then the world exploded.

- Brain size: ~450 cc → ~1,350 cc · about 3×
- What we can do / people alive: ~4M → 8B
- Timeline labels: 3 million years ago, 2M, 1M, Today; Homo sapiens, 300k years ago
- Note on the page: Brain size: approximate fossil averages. Population: common estimates, ~4M people around 10,000 BCE. Not to scale.

## Page 6

01 · HUMANS

If 3 million years were one day:

- 12:00 am Midnight, today
- 9:36 pm Homo sapiens. The brain is basically done.
- 11:50 pm The last 20,000 years begin.
- 11:54 pm Farming.
- 11:57 pm Writing.
- 11:59:43 pm The printing press.
- 11:59:58 pm The transistor.
- Last 0.1 sec ChatGPT.

## Page 7

SO WHAT CHANGED?

Same brain. New world.

The hardware barely moved in 300,000 years. The environment changed everything.

## Page 8

01 · HUMANS

We built tools that make things checkable.

- ~3200 BCE Writing — “Is that what we agreed?”
- ~3000 BCE Weights & measures — “Is this a fair amount?”
- 1494 Bookkeeping — “Does it balance?”
- 1600s The experiment — “Is it true?”
- 1990s The unit test — “Does it work?”

Each one made it cheap to tell right from wrong.

## Page 9

THE LESSON

We didn’t get smarter. We got checkable.

Progress came from feedback, not from bigger brains.

## Page 10

02 · Now do it again, for agents

Same story, compressed into about five years.

## Page 11

02 · AGENTS

On benchmarks, agents look brilliant.

- ~2%* Oct ’23
- 49% Oct ’24
- 62% Feb ’25
- 73% May ’25
- 77% Sep ’25
- 81% Nov ’25

“2 years. From solving almost no real GitHub issues to solving most of them.”

“Real GitHub issues resolved. SWE-bench Verified, vendor-reported. *Oct ’23 is the original, harder SWE-bench set.”

## Page 12

02 · AGENTS

Every benchmark ships with a grader. How a SWE-bench task works:

1. A real GitHub issue, from a popular open-source repo
2. The agent writes a patch. No peeking at the answer
3. Hidden tests run, from the PR that really fixed it
4. Pass or fail. No partial credit, no vibes

Benchmarks are the most agent-ready codebases on Earth.

## Page 13

02 · AGENTS

An agent is a guess-and-check machine. Every step it can check is a chance to catch a mistake early.

Read → Plan → Edit → Run → Check → Fix

The model does the guessing. The environment does the checking.

## Page 14

If you can verify it, an agent can solve it.

## Page 15

02 · AGENTS

Two knobs: verifiability and granularity.

| | Long shot | Autopilot | Coin flip | Coached |
|---|---|---|---|---|
| How precise is the check? | Precise | Precise | Vibes | Vibes |
| How often can you check? | Check once | Check every step | Check once | Check every step |
| In school | One all-or-nothing final | A problem set with an autograder | “Write something great.” | A writing class with weekly feedback |
| In software | A huge migration, tested once at the end | A bug fix with a fast test suite | “Make the product better.” | UI polish with a designer reviewing |

## Page 16

Why small, checked steps win.

A 20-step task. The agent gets each step right 90% of the time.

- Check once, at the end: **12%**. The extracted glyphs are `0.920 ≈ 0.12`. pypdf dropped the exponent. `0.9^20` is about 0.12, which matches the printed 12%.
- Check every step, retry up to 3×: **98%**. The extracted glyphs are `(1 − 0.13)20 ≈ 0.98`. `(1 − 0.1^3)^20` is about 0.98, which matches the printed 98% and the “retry up to 3×” line.

## Page 17

02 · AGENTS

Fast checks buy more tries. Attempts per hour, if every attempt waits for the check.

120× more tries per hour with a 5-second check than with a 10-minute one.

- Pre-commit hook · 5 sec · 720 / hr
- Local tests · 1 min · 60 / hr
- CI pipeline · 10 min · 6 / hr
- Code review · 1 day · < 1 / hr

## Page 18

03 · Agent Readiness

How checkable is your codebase?

## Page 19

03 · AGENT READINESS

Most agent failures are environment failures.

1. No pre-commit hooks. Waits 10 minutes for CI to say what a linter says in 5 seconds.
2. Undocumented setup. Guesses which environment variables exist. Fails. Guesses again.
3. Build steps live in Slack. No written way to check its own work, so it can’t.

A new hire would struggle with all three, too.

## Page 20

03 · AGENT READINESS

Nine pillars, nine questions. Each pillar is something an agent needs to check for itself.

- Style & validation — Is it well-formed?
- Build system — Does it compile?
- Testing — Does it work?
- Documentation — How do we do it here?
- Dev environment — Can I reproduce it?
- Observability — What actually happened?
- Security — Is it safe to ship?
- Task discovery — What should I do next?
- Product & experiments — Did it help anyone?

The slide text says nine. This archive does not reconcile that count with other Factory pages.

## Page 21

03 · AGENT READINESS

Five levels of readiness. Pass 80% of a level’s criteria to unlock the next one.

| Level | Name | What the page says |
|---|---|---|
| 01 | Functional | Level 1: the code runs. Checking is manual. |
| 02 | Documented | |
| 03 | Standardized | Level 3: checks are automated and enforced. |
| 04 | Optimized | Level 4+: fast feedback, ready for long solo runs. |
| 05 | Autonomous | |

What changes: more checks, more autonomy. The arrow on the page: CODE RUNS → WRITTEN → ENFORCED → MEASURED → HANDS-OFF.

## Page 22

03 · AGENT READINESS

Great projects, different readiness.

- CockroachDB — Level 4 · Optimized. Extensive CI and comprehensive tests.
- Express — Level 2 · Documented. Clear docs and security scanning. Hugely popular and battle-tested. Missing several foundational signals.

Popular is not the same as checkable.

Public reports at factory.ai/agent-readiness, January 2026.

## Page 23

03 · AGENT READINESS

Readiness compounds: better checks → agents do more → engineers get time back → reinvest it.

Helps every agent, not just ours. And every human. It’s the same stuff a new teammate needs on day one.

## Page 24

03 · AGENT READINESS

Homework: make your project agent-ready. Time required: one afternoon.

- Write an AGENTS.md. How to build, test and run it, in plain words.
- Add .env.example. No guessing which variables exist.
- One command runs the tests. Just one. Put it in the AGENTS.md.
- Write the failing test first. Then let the agent fix the bug.
- Lint and format on commit. A pre-commit hook: five-second feedback.
- Run /readiness-report. See your level. Fix the top gap.

## Page 25

04 · WISDOM FROM AN UNLIKELY SOURCE

“Everything’s computer.”

Donald Trump, 2025, sitting in a Tesla.

He was more right than he knew.

## Page 26

04 · BEYOND CODE

Code is just one kind of formalization. Any field gets agent-ready by moving its work left (from expensive to check toward cheap to check).

- Cheap to check: Math (proof checkers), Code (tests and types), Accounting (the books balance), Chips (simulation)
- Expensive to check: Law (review and precedent), Medicine (clinical trials), Taste (your gut)

## Page 27

04 · BEYOND CODE

Where checking is cheap, agents arrive first.

- Math — a proof checker grades every step. AlphaProof used the Lean proof checker to reach Math Olympiad silver in 2024. Gold-level followed in 2025. Cheap check.
- Code — tests and types grade every change. From ~2% to ~80% of real GitHub issues in about two years. Cheap check.
- Medicine — the final check is a clinical trial. Each check takes years. The opportunity is faster checks people can trust. Slow check.

## Page 28

FOR EVERYONE IN THIS ROOM

Your job: build the checker.

The scarce skill is turning “good” into something a machine can verify.

## Page 29

RECAP

1. The bottleneck is the environment, not the brain.
2. If you can verify it, an agent can solve it.
3. Make checks cheap, fast and small.

## Page 30

THANK YOU · QUESTIONS

Don’t wait for a smarter brain. Build a smarter world.

@EnoReyes · factory.ai
