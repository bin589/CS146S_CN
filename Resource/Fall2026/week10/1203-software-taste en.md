# 1203-software-taste — slide transcript

> Unofficial English text extraction from the source `.pptx`, one section per slide, in presentation order.

> Source: [`1203-software-taste en.pptx`](./1203-software-taste%20en.pptx) · extracted 2026-12-23 · images in `images/1203/`

> The course site wraps this deck in a newsletter confirmation dialog (`gated: true`). The file below is the public Google Slides `/export/pptx` of the same presentation id. Speaker-note URLs are copied from the pptx, not invented.

## Slide 1

- The Modern Software Developer
- CS146S
- Stanford University, Fall 2026
- Mihail Eric
- themodernsoftware.dev

## Slide 2

- Logistics
- OSS contribution due this Sunday
- Final project due 12/10
  - Expo 12/10 - 7-10pm
  - Invite your friends!
- themodernsoftware.dev

## Slide 3

- Software Taste and the Future of Engineering
- themodernsoftware.dev

## Slide 4

- Why
- themodernsoftware.dev
- We are living through the greatest shift in software engineering of the last 60 years
- Where do humans sit in all of this?

## Slide 5

- Course Recap
- themodernsoftware.dev
- Coding Agent Internals
- The Modern 10x Developer
- AI-Native Teams
- AI-Native Orgs
- How to Build a Coding Agent
- Modern Agent Harnesses
- MCP Fundamentals
- Advanced Context Engineering (RePPIT and Beyond)
- Advanced Skill Usage
- Customizing your Agents
- Secure Development
- Agent Ready Codebases
- Agentic Code Review
- Multi-Agent Management
- Background Agents Platforms
- Software Factory
- Org Infrastructure and Efficient Coding Agent Usage at Scale

## Slide 6

- Software taste
- themodernsoftware.dev
- Taste: the ability to make sound architecture decisions that lead to long-term resilient, scalable, maintainable software
  - What database should you use now vs later?
  - Do you need a DB migration / schema update?
  - What core components can be refactored because they will be used later?
  - What are one-way doors?
    - Writes state, destroys data, parties beyond you depend on it
    - Examples
      - ID format
      - Data representations
      - Public API and webhook shapes

## Slide 7

- Software taste
- themodernsoftware.dev
- Software written by agents doesn’t seem great at this yet which necessitates a human-in-the-loop to steer at the right time
- But remember humans aren’t perfect at this either

## Slide 8

- How to Develop Taste
- themodernsoftware.dev
- Build A LOT
- Go deeper when an LLM gives you a suggestion
  - Ask it “why” when it gives an architecture
  - Slower in the short-term, faster in the long-term
- Study architectures
  - Read good company blogs (Ramp, Cognition, Cloudflare, etc)
  - Some online repos collect these
- Get a more experienced mentor
  - Get your specs and code reviewed

## Slide 9

- Software taste is a data problem
- themodernsoftware.dev
- Benchmark ecosystem
  - SWE-Bench Pro
    - ~1800 tasks across 41 repos
    - Given a repo + an issue make some hidden tests pass
    - 99%+ SOTA
  - Terminal Bench 4.1
    - 66 tasks across software + other domains
    - Continuous benchmark (saturated tasks get thrown out)
    - ~75% SOTA

## Slide 10

- Software taste is a data problem
- themodernsoftware.dev
- Benchmark ecosystem
  - Frontier Code 2.0
    - 132 private long horizon software tasks built by 20 OSS maintainers
    - Would the maintainer merge the PR?
    - 50% SOTA
  - SlopCodeBench
    - 36 problems across 196 checkpoints with agent repeatedly extending its own work
    - Evaluate correctness AND erosion (complexity) + verbosity (redundancy)
    - 16.3% SOTA

## Slide 11

- Software taste is a data problem
- themodernsoftware.dev
- Agents acquiring taste is not a fundamental capability issue
- We need better evals to assess progress and better training data to climb the frontier
- Where will this data come from?
  - Expert data market is ripping
  - Buy the private repositories of bankrupt companies
    - Learn the good/bad outcomes of software architecture decisions over time

## Slide 12

- Open Problems in Agents
- themodernsoftware.dev
- Long-running, multi-agent systems are the future and still have many open questions
  - Infrastructure
    - Agents are stateful, single-instance, and often idle
    - We need new runtimes, filesystems, and sandboxes
  - Identity and access
    - Authenticating agent tasks as humans or as themselves, authorizing permissions
  - Security and isolation
    - Agents read and write a lot of untrusted code so blast radius of security compromises is larger
  - Monitoring
    - Tracing across agents and mechanisms like kill-switches

Speaker notes:

- https://x.com/katelyn_lesse/status/2114542280535318557?s=20

## Slide 13

- Remaining Roles
- themodernsoftware.dev
- Forward deployed engineering
  - Product sense x engineering

![Slide 13 image 1](images/1203/slide13-01.png)

Line chart titled “Monthly postings with “forward deployed engineer” in the title, per 100,000 job postings”. The series starts at 6.6 in Oct 2025 and ends at 49.7 in Oct 2026, with a peak above 50 around mid-2026.

## Slide 14

- Remaining Roles
- themodernsoftware.dev
- Agent infrastructure engineer
  - Solve the remaining hard problems in agent infra
- Platform engineering
  - Execution speed in most organizations is a moat and hence those orgs with that best agentic development platforms will win
    - Agent-optimized CI/CD
    - Agentic review systems
    - Organizational memory systems
    - Factory infrastructure
- Product engineer / member of technical staff (MTS)
  - Rebuild the world’s software systems

## Slide 15

- The Engineer’s Moat
- themodernsoftware.dev
- We exercised three categories of skills
  - Agentic engineering
    - Skills, MCP, context engineering, etc
    - Shelf-life: 1-2 years
  - Software architecture
    - OSS contributions
    - Shelf-life: 2-5 years
  - What to build
    - Capstone projects: build something you care about
    - Shelf-life: 10+ years
- DISCLAIMER: Predictions have massive error bars

## Slide 16

- The Future
- themodernsoftware.dev
- Agents are getting really good (duh…)
- Lean into the bitter lesson

![Slide 16 image 1](images/1203/slide16-01.png)

Screenshot of Rich Sutton’s essay “The Bitter Lesson”, dated March 13, 2019. The visible highlighted sentence begins: “The biggest lesson that can be read from 70 years of AI research is that general methods that leverage computation are ultimately the most effective, and by a large margin.”

## Slide 17

- The Future
- themodernsoftware.dev
- There will always be a place for thoughtful, critical thinking builders
- Languages come and go but systems of thinking remain
- Change is the only constant
- Be curious, solve problems you see in the world!

## Slide 18

- themodernsoftware.dev
- mihail@themodernsoftware.dev
