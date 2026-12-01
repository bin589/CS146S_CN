# 《现代软件开发者》第 8 周周二：后台 Agent

> **非官方中文翻译**，仅供学习参考，不代表原作者或斯坦福大学。
> 源幻灯片：[`1110-background-agents en.pptx`](./1110-background-agents%20en.pptx)
> 抓取日期：2026-12-01
> 说明：按原 pptx 逐页全文翻译，保留原始 URL、代码、专名与数字。内嵌图片提取到 [`images/1110/`](images/1110/)，图中英文在图片下方给出对照。课程网站给这个链接加了订阅确认弹窗；文件来自同一演示文稿的公开 `/export/pptx`。

## 第 1 页：现代软件开发者

**现代软件开发者**

CS146S

斯坦福大学，2026 年秋季

Mihail Eric

themodernsoftware.dev

## 第 2 页：课程事务

**课程事务**

- 第 3 次开源贡献周日截止。
- 客座讲座在 STLC 111（此后所有周四课都在这里）。
- Rajesh Bhatia，Senior Director @ Cloudflare

![嘉宾照片](images/1110/slide02-01.png)

图中说明：一张人物照片。图中没有文字。

## 第 3 页：后台 Agent

**后台 Agent**

themodernsoftware.dev

## 第 4 页：回顾

**回顾……**

- 编码 Agent 能力的进展
  - Tab 补全（2021）
    - 效率大约提升 15%
  - 同步、单任务完成（2024）
    - 效率大约提升 25–35%
  - 后台、多任务完成（2026 及以后）
    - 解锁：2 倍以上的效率提升
- 在异步场景里同时拉起多个任务 → 大规模并行
- 这一点在 Agent 驱动的代码审查里已经见过

**为什么**

## 第 5 页：Localhost 的终结

**Localhost 的终结**

- 不再有依赖安装的混乱（“在我机器上能跑”）。
- 一切可复现、可控制。
- 测试放在专用实例上。
- “无限”可并行。

## 第 6 页：自己搭后台 Agent 平台

**自己搭后台 Agent 平台**

- 一套系统：接任务，拉起接近生产的开发环境，把工作流从头跑到尾，交回一个 pull request。
- 已经是许多公司里的流行做法。
- 有的完全自主地每周合并 1000 个以上 PR。
- 组成部分
  - 短暂、可复现的开发环境
  - 能碰到完整代码库、服务、构建系统、文档、代码搜索、日志、指标，以及经常是只读的、从生产派生的数据
  - 构建、lint、跑测试、推送改动都隐含完成
- 这是大规模 Agent 并行的关键

> **演讲者备注**
>
> - 可以用 https://coder.com/ 作为沙箱底座
> - https://github.com/gitpod-io/gitpod 以前也是一个选项
> - https://github.com/langchain-ai/open-swe

## 第 7 页：图（open-swe）

themodernsoftware.dev

![Managed Deep Agents 运行时](images/1110/slide07-01.png)

图中文字：标题 “Managed Deep Agents runtime”。左侧 Triggers：Slack、Linear、GitHub @mention、Dashboard、CLI / desktop（未沙箱）、Schedules。中间是 `open-swe` 的 run kinds，标成一张 MDA 图：agent（实现、测试、开 PR）、reviewer（只读 GitHub 审查）、review-scout（给人做 walkthrough），另有 Threads & checkpoints、Inbox（中途跟进）、Model loop。右侧 LangSmith sandbox：每线程 Linux、4 vCPU · 16 GiB、GitHub 凭证代理、持久、空闲 2 小时 / 7 天删除、从不静默替换。图注写 “Reviewer & scout may replace”。底部：Context、AGENTS.md、Skills、Memory / curator、Cached system prompt，以及护栏（工作流文件批准、只允许 `open_pull_request`、draft-ready gate、不可信内容隔离）。输出路径：GitHub PR → reviewer run → Slack 人工审查 · `/baby-sit` CI。

> **演讲者备注**：https://github.com/langchain-ai/open-swe

## 第 8 页：沙箱提供方

**沙箱提供方**

- Coder
- Vercel sandboxes
- Daytona
- E2B、Modal 等

页上链接：https://coder.com/ · https://vercel.com/sandbox · https://www.daytona.io/ · https://e2b.dev/ · https://modal.com/

> **演讲者备注**：与第 6 页相同的三条（Coder、Gitpod、open-swe）。

## 第 9 页：一个 Slackbot 的架构

**一个 Slackbot 的架构**

![Slackbot 架构](images/1110/slide09-01.png)

图中文字：顶部 “Claude via Amazon Bedrock”。中间 “HAL RUNTIME / OpenClaw on AWS EC2”：Slack（提及、私信、线程回复）发起一轮，进入 agent loop（推理 → 用工具 → 观察 → 重复），旁边是 Context + skills、Workspace（仓库克隆 + 每线程 worktree）、Durable memory（OpenViking · recall + store）。持久状态在 EFS。右侧 “CONNECTED SYSTEMS”，经工具层（MCP + CLI）连到：Knowledge + work（GitHub · Linear · Notion）、Production context（Datadog · Postgres · Judgment · PostHog，只读）、Delivery（Slack 回复 · 报告 · 分支链接）。页脚：范围受限的凭证、隔离的代码 worktree、代码改动要人审。图注：“Persistent runtime + durable context + tools = work beyond a single chat turn”。

## 第 10 页：多 Agent 模式

**多 Agent 模式**

## 第 11 页：Agent 团队

**Agent 团队**

- 用例
  - 用户报告应用在一条消息之后就退出，而不是保持连接。拉起 5 个队友去查不同假说。让他们互相交谈，试着推翻对方的理论，像一场科学辩论。把达成的共识写进发现文档。
  - 建一个 Agent 团队审查 PR #142。拉起三个审查者：1）看安全影响 2）看性能影响 3）核对测试覆盖。各自审查并报告发现。

> **演讲者备注**：https://code.claude.com/docs/en/agent-teams
>
> 这篇文档已在 [第 5 周 PPT 引用外链](../week5/PPT引用外链/Claude%20Code%20Agent%20Teams%20en.md) 归档，这里不重复存一份。

## 第 12 页：图（子 Agent 与 Agent 团队）

![子 Agent 对比 Agent 团队](images/1110/slide12-01.png)

图中文字：左栏 “Subagents”：Main Agent 拉起三个 Subagent，各自工作并交回 Result，再汇总回主 Agent。右栏 “Agent Teams”：Main Agent (Team Lead) 组队并把任务分到 Shared Task List；三个 Teammate 彼此沟通并认领任务，同时也各自工作。

## 第 13 页：生成者–验证者

**来源**

**生成者–验证者**

链接：https://x.com/walden_yan/status/2047054401341370639

![上下文腐烂与审查回路](images/1110/slide13-01.png)

图中文字：左侧一列标着向下的 “CONTEXT ROT”：PLANNING、CODE、ERRORS、TESTING、CREATE PR、DEBATE BUGS。CREATE PR 指向 GITHUB。右侧从 GitHub 分出 CODE 与 BUGS，BUGS 再指回 DEBATE BUGS。

## 第 14 页：主模型与聪明的朋友

**来源**

**主模型与聪明的朋友**

链接：同上。

![主模型向更强模型要上下文](images/1110/slide14-01.png)

图中文字：左列 CONTEXT、ASK、READ/GREP、ASK、ANSWER。右列是虚线框的 CONTEXT、橙色 “REQUEST FOR MORE CONTEXT”、绿色 ANSWER。蓝色箭头从两次 ASK 指向右侧；橙色箭头从请求框回到第一次 ASK；绿色箭头从右侧 ANSWER 回到左侧 ANSWER。

## 第 15 页：多 Agent 编排的元技能

**多 Agent 编排的元技能**

- 委派与多线程
- 规划、划定范围、做架构
  - 把任务的控制权和上下文留在手里
  - 开工前先花时间判断任务有多复杂
  - 规划窗口 + 短任务窗口
- 读代码 / 读计划
  - 代码审查成了新的瓶颈
- 逐步加到多 Agent（迭代地增加 Agent 数量）

## 第 16 页：提问

**提问？**
