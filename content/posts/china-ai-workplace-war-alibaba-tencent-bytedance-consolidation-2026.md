---
title: "Three Armies, One Desk: How China's AI Giants Stopped Fighting for Users and Started Fighting for Workdays"
date: "2026-12-19"
author: "AIinChina"
meta_title: "China's AI Office War Enters Consolidation Phase"
description: "On Dec 9 Alibaba merged Qwen Office, DingTalk, Qoder and Lingyang into one unit — completing a six-month restructuring race with Tencent and ByteDance. Inside the 193-million-user workplace AI war."
image: "https://images.unsplash.com/photo-1519389950473-47ba0277781c?w=1200&q=80"
tags: ["China AI", "Alibaba Qwen", "DingTalk", "Tencent WorkBuddy", "ByteDance Doubao", "AI Agents", "Enterprise AI", "QuestMobile", "AI Office", "Workplace Automation"]
---

The internal announcement went out on the morning of December 9, 2026, and by lunch it had been screenshotted across every tech group chat in Hangzhou. Alibaba was establishing a new Enterprise AI Business Unit inside its Alibaba Token Hub group, folding four previously independent teams — Qwen Office, DingTalk, the AI coding tool Qoder, and the enterprise data-intelligence unit Lingyang — into a single organization. The man in charge would be Arthur Chen: 34 years old, DingTalk's chief executive since June, and now the youngest division-level CEO in Alibaba's history.

It was, on its face, an org-chart story. The kind of news that normally dies within a news cycle. But inside Alibaba, and inside the research departments of the brokerages that cover it, the move was read as something larger: the final move in a six-month chess match that also involved Tencent and ByteDance. With the December 9 reorganization, all three of China's internet giants had now completed group-level consolidations of their business-facing AI operations. The era in which each company let a dozen AI products compete freely for attention — the "traffic dividend" phase, as one brokerage report called it — had officially ended.

The prize they are now organizing to capture is not the chatbot user. It is the workday itself. And the numbers suggest the prize is enormous: according to QuestMobile, China's AI workplace tools reached 193 million monthly active users in October 2026, up 84.4% in just four months. That is a user base roughly the size of Russia's population, assembled in the time between summer and the first frost.

![Team of knowledge workers collaborating with laptops in a modern Chinese tech office](https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?w=800&q=80)
*Chinese knowledge workers at shared desks: the 193-million-user market the three giants are now reorganizing to capture. (Image: Unsplash)*

## The Present Moment: A Market That Appeared in Four Months

The most striking thing about China's AI office sector is how young it is. As recently as July 2026, the combined monthly active user base of AI-powered workplace tools in China stood at roughly 105 million. By October, it had nearly doubled to 193 million. Three products now dominate the leaderboard, and all three belong to the internet establishment: Alibaba, Tencent, and ByteDance.

| Rank | Product | Company | MAU (Oct 2026) | Core Surface |
|---|---|---|---|---|
| 1 | Qwen Office | Alibaba | 46.71M | Cross-app office agent suite |
| 2 | WorkBuddy | Tencent | 36.67M | WeCom-WeChat workflow bridge |
| 3 | Doubao Work | ByteDance | 19.26M | General-purpose workplace agent |
| — | Total sector | All vendors | 193M | +84.4% vs. July 2026 |

Source: QuestMobile, December 1, 2026 report. Tencent separately disclosed that WorkBuddy passed 10 million daily active users in November, and ByteDance opened its "Doubao Work AI Colleague" feature to all enterprise customers on December 3 — four days before Alibaba's reorganization. The sequence was not a coincidence. This is a market where the players watch each other's org charts as closely as their product releases.

To understand why three companies that spent 2025 drowning the market with free consumer chatbots suddenly pivoted to enterprise workflows — and why they all concluded that independent product teams were no longer viable — you have to rewind the tape. The consolidation of December 2026 was the fourth act of a drama that began almost two years earlier.

## Phase One: The Chatbot Gold Rush (2025)

For most of 2025, the Chinese AI industry's center of gravity was the consumer chatbot war. After DeepSeek's January 2025 breakthrough collapsed API prices and put open-weight models into every developer's hands, ByteDance, Alibaba, Baidu, Tencent, and a dozen challengers spent the year buying users at a rate the industry had never seen. Free tiers, subsidized inference, super-app distribution through WeChat and Douyin — the playbook was the internet-era one: acquire the largest possible user base first, and figure out monetization later.

It worked, in a sense. ByteDance's Doubao became one of the world's most-used AI assistants, and Chinese models collectively came to process several times the token volume of American ones. But by the end of 2025, the limits of the model were visible to anyone inside the companies. Chatbots answered questions. They did not finish jobs. A knowledge worker's day is not a sequence of questions — it is a chain of tasks across documents, spreadsheets, slide decks, approval flows, and messaging threads. A chatbot that can draft one email does not transform a workday. And user counts, however spectacular, were not converting into the kind of enterprise revenue that justified the compute being burned.

The next major battle in Chinese AI, as one widely read year-end review put it, would not be for the chatbot. It would be for the desktop.

## Phase Two: When Agents Learned to Finish the Job (Early 2026)

Through the first half of 2026, the technology quietly caught up with the ambition. Three things matured at roughly the same time, and their combination changed what an "AI product" could be.

On the model side, computer control evolved from calling APIs to directly manipulating software interfaces. Multi-step reasoning and sequential tool invocation made it possible to run long pipelines of actions, and million-token context windows let an agent hold an entire project — multiple files, many turns, sprawling requirements — in working memory. On the engineering side, the "harness" layer came of age: sandboxed execution, long-task state management, and standardized MCP and connector protocols that let agents plug into real enterprise systems instead of merely talking about them. And on the economic side, Chinese inference costs had fallen so far through the 2025 price war that running an agent on a white-collar worker's task list cost a fraction of what the same white-collar worker cost per hour.

Shenwan Hongyuan, the brokerage whose September 2026 report became the canonical framework for this shift, summarized it in one line: AI's value is moving from "generating content" to "delivering work." A chatbot generates answers. A copilot assists individual steps. An office agent is expected to complete tasks across applications inside a complex enterprise context — and hand back finished Word documents, Excel models, PowerPoint decks, and emails.

| Capability Layer | Chatbot (2025) | Copilot (Early 2026) | Office Agent (Late 2026) |
|---|---|---|---|
| Unit of work | A question | A single step | A finished deliverable |
| Context | One conversation | Current document | Whole project, multi-file, multi-turn |
| Tool use | None | Suggested actions | Direct software manipulation |
| Runtime | Stateless | Editor-bound | Harness loop: plan → act → verify → replan |
| Success metric | User retention | Feature adoption | Task completion rate |

The harness point deserves emphasis because it explains the reorganizations that followed. Under a mature harness, a model cycles continuously through planning, tool invocation, execution, validation, and re-planning. The same base model, wired into different runtime stacks, can produce dramatically different outcomes in task success rate, latency, token consumption, and the number of times a human has to intervene. The model sets the ceiling of capability; the harness determines the completion rate and the unit economics. Product teams that had been organized around models discovered they now needed to be organized around runtimes, connectors, and workflows — a completely different engineering culture.

## Phase Three: The Great Consolidation (June–December 2026)

Once agents crossed the production line, scattered experimentation became a liability. Dispersed teams duplicated connectors, burned duplicated compute, and — most dangerously — built products that competed with one another for the same enterprise customer. Beginning in the spring, each of the three giants began pulling its AI-to-business operations under single roofs. The timeline below reconstructs the race.

| Date | Company | Move |
|---|---|---|
| Mar 16, 2026 | Alibaba | Creates Alibaba Token Hub (ATH) business group under CEO Eric Jing, with the mission of "creating, delivering, and applying tokens"; Wukong unit established as a B2B AI-native work platform |
| Apr 2026 | Tencent | Tencent Cloud establishes its sixth cloud products division, with CTO Wang Huixing overseeing CodeBuddy and WorkBuddy commercialization |
| Jun 2026 | Alibaba | Arthur Chen becomes DingTalk CEO and concurrently Wukong CEO; June–July: Wukong, MuleRun, and QoderWork teams begin merging |
| Jul 2026 | ByteDance | Feishu product team merged into the Doubao team; Feishu GTM + Volcano Engine form the "Creativity Service Platform" B2B sales organization |
| Aug 24, 2026 | ByteDance | TRAE (AI IDE) and the Kouzi platform team fully absorbed into Doubao |
| Aug 25, 2026 | ByteDance | Unified workplace-agent brand "Doubao Work" launched |
| Sep 2026 | Industry | Shenwan Hongyuan frames the shift: "from competing with standalone products to platform integration" |
| Nov 16, 2026 | Tencent | Executive management issues "re-entrepreneurship" directive; all core businesses must restructure around AI |
| Dec 3, 2026 | ByteDance | "Doubao Work AI Colleague" opened to all enterprise customers |
| Dec 9, 2026 | Alibaba | Enterprise AI Business Unit formed under ATH, merging Qwen Office, DingTalk, Qoder, Lingyang under Arthur Chen — completing the trio's consolidation |

The people involved tell their own story. Arthur Chen founded the cybersecurity firm Changting Technology at age 22, sold it to Alibaba Cloud, made Forbes Asia's 30 Under 30 list, and in 2025 built the MuleRun agent inside Alibaba Cloud before being handed DingTalk in June. At Alibaba's new unit, Ding Yu runs Qwen Office and Qoder product R&D while reporting technically to group CTO Wu Zeming, and Peng Xinyu stands up a new technical services team. Tencent's counterpart, Wang Huixing, is a CTO running a commercial division. ByteDance went the furthest in collapsing boundaries — it dissolved the organizational line between Feishu, its Slack-like collaboration suite, and the Doubao consumer AI team entirely.

![Lines of code on a screen representing the agent harness runtime layer](https://images.unsplash.com/photo-1526379095098-d400fd0bf935?w=800&q=80)
*The harness layer — planning loops, sandboxes, and connectors — is now valued as highly as the models it runs. (Image: Unsplash)*

## The Scoreboard: Three Armies, Three Theories of the Case

With the dust settling, the three competitors have converged on the same battlefield with noticeably different weapons.

| Dimension | Alibaba: Qwen Office + DingTalk | Tencent: WorkBuddy | ByteDance: Doubao Work |
|---|---|---|---|
| Flagship MAU | 46.71M | 36.67M (10M+ DAU in Nov) | 19.26M |
| Model strategy | Qwen ecosystem first, open/customizable enterprise integrations | Hunyuan core, multi-model support, enterprise-customized models | Doubao/Seed focus; TRAE supports broad third-party models |
| Distribution moat | DingTalk's 100M+ user enterprise footprint | WeCom ↔ WeChat bridge into client conversations and mini-programs | Feishu merger; Volcano Engine cloud GTM |
| Agent portfolio | Office agents + Qoder coding + data intelligence (Lingyang) | WorkBuddy office + CodeBuddy coding, QClaw integrated | Doubao Work + TRAE IDE + Kouzi platform |
| Organizational logic | One business unit under a single P&L owner | Cloud division with CTO-commercial dual leadership | Full product-line merger, brand unification |
| Leadership | Arthur Chen (b. 1992), youngest division CEO in Alibaba history | Wang Huixing, Tencent Cloud CTO | Doubao team leadership under group Seed restructure |

The strategic logic diverges most clearly on model openness. WorkBuddy supports multiple models because task completion rates demand it; Qwen Office is built on the Qwen ecosystem precisely because Alibaba wants enterprises to customize open weights; Doubao Work bets on ByteDance's in-house Seed models while letting TRAE cater to developers who want everything else. But all three agree on one belief, articulated most clearly by the analysts: as Chinese foundation models go open-source and capability leadership rotates between labs, no single model will dominate for long. The durable advantage lies elsewhere — in the context layer.

## Why the Moat Is Context, Not Intelligence

Here is the argument that Shenwan Hongyuan and a growing chorus of Chinese analysts make, and it is worth taking seriously because it inverts the Western framing of the AI race. In the West, much of a knowledge worker's digital context lives in fragmented Office suites and vertical SaaS tools, and enterprise agents must be stitched across them. In China, the context is concentrated: instant messaging, group chats, collaborative documents, meetings, approvals, and entire organizational charts live inside a handful of super-app ecosystems — DingTalk, WeCom, Feishu.

A horizontal, general-purpose agent that can read the org chart, the approval chain, the customer chat, and the shared document in one motion is not a nice-to-have in that environment. It is the natural form of the product. And that means the migration cost for a customer is not chat history — it is everything that accumulates once an agent goes into production: project knowledge, collaboration relationships, permission structures, workflow integrations, third-party connectors. Those assets are slow to build and painful to abandon. The companies that spent the 2010s building collaboration software discovered, almost by accident, that they had been building agent infrastructure all along.

Which is why the real battle metric for 2027 will not be MAU. It will be production deployments — agents wired into live workflows with real permission scopes — and their measured ROI.

## The Money Question: A Market Worth a Wall of Tokens

If context is the moat, what is the castle worth? Shenwan Hongyuan's September report produced some of the largest numbers ever attached to office software. The brokerage projects the global AI office revenue pool growing from roughly $42.8 billion in 2026 to about $336.8 billion by 2030, with a steady-state total addressable market near $648 billion. Traditional copilots, remarkably, account for only about 31% of that future pool; the remaining 69% comes from standalone AI workspaces, task agents, and enterprise collaboration scenarios.

| Metric | Figure | Note |
|---|---|---|
| Global AI office revenue pool, 2026 | ~$42.8B | Early stage |
| Global pool, 2030E | ~$336.8B | ~8x growth in four years |
| Steady-state global TAM | ~$648B | Long-run ceiling |
| Copilot share of pool | ~31% | The rest: agents, workspaces, collaboration |
| China office-agent TAM (narrow) | ~RMB 72B | Domestic narrow-sense estimate |
| High-value knowledge-worker share | ~RMB 47.6B (~66%) | Early growth concentrated in high-value roles |

The China-specific estimate is deliberately conservative: a narrow-sense office agent TAM of about 72 billion yuan, of which high-value knowledge workers contribute roughly 47.6 billion, or 66%. The report stresses that the TAM is not evenly distributed. Early growth will come from expensive roles — the finance analysts, the lawyers, the engineers — where an agent that saves hours pays for itself in weeks.

And that surfaces the actual constraint, which is not affordability. Chinese white-collar labor costs far exceed the annual fee any vendor is charging for agents. The constraint is attribution: an enterprise will only pay for an agent whose contribution to departmental output is measurable. Office software in China has historically monetized through individual memberships, licenses, and generic subscriptions — categories with shallow enterprise budgets. Moving agents beyond generic IT-tool status into business-unit workflows requires converting "employees feel faster" into quantifiable output gains. The early evidence is promising: Kingsoft's WPS 365 has posted sustained high revenue growth, and WPS AI's average daily token calls were on track to exceed 200 billion in 2025, a more than twelvefold year-over-year increase. Token consumption, at least, is auditable.

The macro backdrop adds fuel. Chinese telecom operators are converting data-center clusters into token production and trading hubs — China Telecom reported monthly AI token calls above 120 trillion — while Guangdong Province has embraced the token economy as industrial policy. The workplace war is unfolding on top of an infrastructure layer that treats tokens as a utility like electricity.

## The Rear-Guard Action: DeepSeek and the API Economists

No account of this market is complete without the company sitting outside all three org charts. DeepSeek, the lab whose open models power half the industry's products, has built its own agent framework — the DeepSeek Harness — which drew an estimated 1.54 million daily users, and in December it added token fee estimation windows to its app along with its first safety standards for delaying weight releases by performance tier. Moonshot AI, which relies on API sales for roughly 70% of its enterprise revenue, is fighting the same ground; the late-November departure of its developer-relations head Tang Feihu, coming the same week Qwen publicly denied rumors that its post-training lead Zhou Hao was leaving, underscored how tight the talent market around agent runtimes has become.

The labs' strategy differs from the giants' in one crucial respect: DeepSeek and Moonshot sell the engine, not the desk. If the consolidation thesis is right — that the moat is context and distribution — then model labs face a strategic squeeze, and their best counter is to make their harnesses and open-weight releases so ubiquitous that no consolidated desk can ignore them. It is a debate now playing out in real time, and the 2027 answers will shape whether China's enterprise AI market consolidates into three walled gardens or stays permeable to outside engines.

## What Comes Next: Five Milestones to Watch in 2027

The consolidation is complete, but the war is barely beginning. Five checkpoints will indicate who is actually winning it:

1. **Production penetration, not MAU.** Watch for disclosed counts of agents running inside live enterprise workflows — permissioned, audited, and paid for by business units rather than IT departments. Whichever vendor publishes this number first is signaling confidence.
2. **Qwen Office as DingTalk's default AI gateway.** The single most-watched integration inside Alibaba. If Qwen Office becomes the automatic entry point for DingTalk's enterprise base, the 46.7M MAU is a floor, not a ceiling.
3. **Enterprise pricing innovation.** Expect tiered pricing tied to completed tasks or verified output, not seats — the first vendor to make agent ROI auditable on an invoice will reset the market's economics.
4. **Paid-conversion rates in the high-value verticals.** Finance, legal, and software engineering are where the 66% high-value TAM lives. The first credible disclosure of conversion in these segments will draw capital the way Doubao's consumer numbers once did.
5. **The global echo.** The conditions that produced this war — concentrated super-app context, collapsed inference costs, open-weight ubiquity — exist only in China today. But the agent-runtime insight is universal. Watch whether Western collaboration suites begin absorbing agent teams and products the way DingTalk just absorbed Qwen Office, and whether Chinese workplace agents follow TikTok's path into Southeast Asian enterprises.

## Social Voices

**Zhihu — @数字化老炮 (Digitalization veteran):**
"Merge complete on paper. The hard part is next: Qwen Office has been its own brand with its own PM culture, and DingTalk is a sales-driven organization. If the AI gateway decision gets made by quota-carrying sales managers, the product will die in three quarters. If Chen Yusen protects the product side, Alibaba wins the enterprise decade." (纸面合并完成了，难的在后面：通义办公有自己的产品经理文化，钉钉是销售组织。如果AI入口由背指标的销售经理决定，产品撑不过三个季度。)

**Xiaohongshu — @互联网女工日记:**
"Day 2 after our company rolled out Doubao Work AI Colleague. It booked my meeting room, summarized a 40-page report, and scheduled three interviews while I drank coffee. I spent the morning checking its work like a nervous intern's supervisor. My job is becoming quality inspection." (公司上线豆包工作AI同事第二天。它订了会议室、总结了一份40页报告、排了三场面试。我整个上午都在像检查实习生一样检查它的工作。我的工作正在变成质检。)

**Weibo — @财经冷眼:**
"193 million MAU in four months and the three families finished restructuring within six months. Speed like this means one thing: everyone saw the same window at the same time. The next two years won't be about who has the best model — it'll be about who has the deepest workflows. Model is the bullet, workflow is the position." (四个月193M月活，三家半年内完成重组。这种速度说明一件事：所有人同时看到了同一个窗口。未来两年不是比谁模型好，是比谁的工作流深。模型是子弹，工作流是阵地。)

**Hacker News — throwaway_zhou:**
"Interesting that the Chinese giants concluded the moat is context, while US labs are still arguing the moat is capability. If they're both right about their own markets, we end up with two incompatible definitions of what an 'AI company' even is. The DingTalk case will be studied for years."

**Weibo — @科技战略观察:**
"Everyone's cheering the consolidation, but remember: ByteDance dissolved the boundary between Feishu and Doubao. Feishu was the only product there with genuine independent product DNA. Now it's a feature of the model team. That's not consolidation, that's absorption. We'll know in 18 months whether it was digestion or strangulation." (都在为整合欢呼，但别忘了：字节把飞书和豆包的边界拆了。飞书是那里唯一有独立产品基因的产品。现在它成了模型团队的一个功能。这不是整合，是吞并。)

**Zhihu — @EnterpriseArchitecture:**
"Wrote enterprise software for ten years. The brokerage report's 31% copilot figure is the most important number in the whole story. It means the entire SaaS category as we know it — seats, licenses, subscriptions — is the minority end state. If you're building seat-based software anywhere in the world in 2027, you're building the minority product." (做了十年企业软件。券商报告里31%的Copilot占比是整个故事最重要的数字。它意味着我们所知的整个SaaS品类——席位、许可、订阅——是终局的少数派。2027年还在世界各地做席位制软件的人，做的是少数派产品。)

---

*Related reading: [China's Token Economy Crosses 500 Trillion Daily Tokens](/blog/china-token-economy-500-trillion-daily-infrastructure-reshaping-2026/), [China AI's Monetization Gap: Anthropic Banks 45.6%](/blog/china-ai-monetization-gap-anthropic-revenue-q3-2026/), [Alibaba's HappyWan Takes on ByteDance's Seedance](/blog/alibaba-happywan-45-second-video-bytedance-seedance-war-2026/), and [DeepSeek Flash-1214: The 13-Cent Coding Frontier](/blog/deepseek-flash-1214-thirteen-cent-coding-frontier-2026/).*
