---
title: "The Great Chip Migration: How Tencent, Alibaba, and ByteDance Finally Walked Away From Nvidia"
description: "On December 2, 2026, Reuters reported that Tencent, Alibaba, and ByteDance are redirecting portions of their 2027 Nvidia budgets to domestic chips. The story of how the world's largest AI compute buyers reached this point spans four years, three export control regimes, and one very expensive illusion."
date: "2026-12-03"
author: "AIinChina"
meta_title: "The Great Chip Migration: China's Tech Giants Walk Away From Nvidia"
meta_description: "Tencent considers shifting half its $4.2 billion Nvidia budget to domestic chips. Alibaba and ByteDance are following. This is the four-year timeline of how the world's biggest AI buyers finally broke from Nvidia — and what it means for the global chip war."
keywords: ["China AI chips", "Nvidia export controls", "Tencent Nvidia budget", "Alibaba domestic chips", "ByteDance AI", "Huawei Ascend 950", "Cambricon", "Enflame", "China semiconductor", "AI compute sovereignty"]
image: "https://images.unsplash.com/photo-1551434678-e076c223a692?w=1200&q=80"
---

On the morning of December 2, 2026, procurement directors at three of the world's largest technology companies opened the same document: a budget draft for the 2027 fiscal year. For the first time in the history of China's AI industry, the document did not treat Nvidia as the default answer.

According to a Reuters report published that day, Tencent is considering reallocating as much as half of its budget for renting and purchasing Nvidia chips and related hardware to domestic suppliers. The company had originally planned to spend at least 30 billion yuan — roughly $4.2 billion — on Nvidia silicon in 2027. Alibaba, whose planned overseas spending exceeds even Tencent's, is redirecting part of its budget to domestic alternatives and its in-house chip division, T-Head. ByteDance, China's most aggressive AI infrastructure spender, is making a similar shift. The trigger: a November US rule restricting Chinese companies from accessing Nvidia computing power at overseas data centers, closing the last remaining avenue for legal access to the world's most advanced AI chips.

The market understood instantly. Enflame Technology, the Shanghai-based AI chip designer in which Tencent has invested repeatedly, surged 20 percent. Cambricon Technologies rallied sharply. Nvidia's stock faced another round of selling.

But this is not a story about one day's stock moves. It is the endpoint of a four-year arc — a sequence of decisions made in Washington and Beijing that transformed the relationship between China's largest technology companies and the world's most important chipmaker from a marriage of convenience into a strategic liability.

![Data center corridor — the physical infrastructure behind the world's largest AI compute budgets is being redrawn along new supplier lines](https://images.unsplash.com/photo-1551434678-e076c223a692?w=800&q=80)

## The Announcement: What Exactly Changed

The Reuters report, published December 2 and based on interviews with multiple sources familiar with the procurement discussions, contained several specific data points that frame the scale of the shift.

First, the magnitude. Half of Tencent's $4.2 billion budget is $2.1 billion redirected to domestic suppliers — one of the largest procurement commitments to Chinese-made AI chips in history. Alibaba's overseas Nvidia spending plans exceed Tencent's, so its partial redirect could be even larger. ByteDance, with an overall 2026 AI budget of approximately 160 billion yuan, is making a parallel shift.

Second, the direction. The reallocated budgets flow toward Huawei's Ascend series, Cambricon's processors, Enflame's data center accelerators, Alibaba's own T-Head designs, and Baidu's Kunlunxin chips. These are not startups hoping for their first design win — they are companies that have spent years building the silicon and software stack to absorb workloads at production scale.

Third, the trigger. The catalyst was the US Commerce Department's November 19 rule closing the "remote access loophole" — the arrangement by which Chinese companies legally rented Nvidia's most advanced chips from Southeast Asian data centers. That arrangement, supplying roughly 24 percent of China's AI computing power, is now being shut down.

The table below summarizes what is known about each company's position as of December 2.

| Company | 2027 Planned Nvidia Spend (Original) | Announced Shift | Primary Domestic Beneficiaries |
|---|---|---|---|
| Tencent | At least 30B yuan (~$4.2B) | Up to 50% of budget under review | Enflame, Huawei Ascend, Cambricon |
| Alibaba | Exceeds Tencent's total (overseas focus) | Partial redirect, includes in-house | T-Head (in-house), Huawei Ascend |
| ByteDance | Largest overall AI budget (~160B yuan total 2026) | Similar shift confirmed | Huawei Ascend, Cambricon, Enflame |
| **Combined estimate** | **$35B+ in orders reported Oct 2026** | **Multi-billion dollar reallocation** | **Domestic chip ecosystem broadly** |

## Phase One: The Golden Era (2015–2021)

To appreciate the significance of December 2, it helps to remember how total Nvidia's dominance once was.

Through the late 2010s and into the early 2020s, Nvidia was effectively the only AI chip supplier that mattered in China. The CUDA software platform was so deeply embedded in the AI research ecosystem that choosing a different chip required rewriting code, retraining engineers, and accepting performance penalties that could erase years of optimization work. By 2021, Nvidia held an estimated 95 percent of China's AI chip market.

Alibaba's cloud division ran on Nvidia GPUs almost exclusively. Tencent built its AI research lab around them. ByteDance, whose recommendation algorithms powered TikTok and Doubao, was among the largest single buyers of Nvidia hardware anywhere in the world. When Nvidia reported quarterly earnings during this period, China revenue was consistently one of the strongest line items.

The relationship was not one-sided. Nvidia actively courted Chinese customers, customizing products for the local market. Jensen Huang was a regular visitor to China, appearing at industry conferences and cultivating relationships with the leadership of Alibaba, Tencent, and ByteDance. The mutual dependence seemed stable: China needed Nvidia's chips to compete in AI, and Nvidia needed China's revenue to justify its expanding product roadmap.

| Period | Nvidia China Revenue | Share of Total | Notes |
|---|---|---|---|
| FY2019 | ~$2.8B | ~24% | Pre-sanctions era |
| FY2021 | ~$4.6B | ~22% | AI training demand surges |
| FY2022 | ~$7.1B | ~26% | Peak China contribution |
| FY2023 | ~$5.7B | ~21% | First export controls bite |
| FY2026 (est.) | Declining share | Shifting | SE Asia surge masks China decline |

## Phase Two: The Crackdown (2022–2024)

The first crack came on October 7, 2022, when the US Commerce Department issued new export controls restricting advanced AI chip sales to China. Nvidia responded the way any rational company would: it redesigned its products to comply. The A800 and H800 chips — slightly reduced versions of the flagship A100 and H100 — were engineered to fall just below the US government's performance thresholds. Chinese customers bought them aggressively.

In October 2023, the US government tightened the rules again, closing the gap the A800 and H800 had exploited. Nvidia's most advanced chips were completely cut off. The company created the H20, a heavily downgraded chip that prioritized memory bandwidth over raw compute — useful for inference but far less capable for training frontier models.

The H20 episode revealed something important: the controls were becoming a tax on both sides. Nvidia lost access to its most profitable market. Chinese companies lost their most reliable supplier. And Beijing, watching its national champions queue up to buy deliberately weakened American hardware, began to see dependence on Nvidia not as a convenience but as a vulnerability.

The escalation through 2024 and 2025 added new dimensions. The US government began conditioning export licenses on revenue-sharing arrangements, reportedly expecting 15 percent or more of China sales. It expanded the rules to cover chips manufactured with US-origin technology, regardless of where they were produced. And it began investigating allegations that Nvidia's most advanced chips were reaching China through smuggling networks — allegations that would eventually lead to congressional testimony and criminal cases tracing $974 million in illicit shipments.

| Date | US Action | Impact |
|---|---|---|
| Oct 2022 | First AI chip export controls | A800/H800 compliance variants created |
| Oct 2023 | Rules tightened, gaps closed | H20 (downgraded) created; training constrained |
| Dec 2024–Jan 2025 | H20 effectively blocked | Domestic chip push intensifies |
| Nov 2025 | Southeast Asia remote-access rule | Last legal avenue closing |

## Phase Three: The Loophole Economy (2023–2025)

While export controls were tightening on paper, China's access to Nvidia compute actually increased.

The mechanism was the remote access loophole. Chinese companies legally rented Nvidia's most advanced chips — including the H100 and B200, completely banned for physical export — from data centers in Southeast Asia. The chips never entered China, but the compute power, delivered over high-bandwidth connections, was functionally equivalent. ByteDance built substantial capacity in Malaysia and Indonesia. Alibaba and Tencent established infrastructure in Singapore and Thailand. By late 2025, analysts estimated overseas compute accounted for roughly 24 percent of China's total AI processing capacity.

Nvidia benefited enormously. The company's revenue from Southeast Asia — the "Other Asia Pacific" reporting segment — surged in ways that were difficult to attribute to organic local demand. Malaysia, a country with a modest domestic AI industry, became one of Nvidia's fastest-growing markets. The pattern was obvious enough that Wedbush analyst Dan Ives estimated that as much as 20 percent of Nvidia's revenue was attributable to the Southeast Asia loophole.

This period created a strange equilibrium. The controls had not stopped the flow of compute; they had merely changed the routing. And building your AI strategy on a loophole is like building your house on a bridge — it works until someone pulls up the road.

## Phase Four: The Illusion of Reopening (January–November 2026)

If 2025 was the year of the loophole, 2026 was the year that Washington and Beijing together demolished any remaining ambiguity about China's access to Nvidia silicon.

In January, the US Bureau of Industry and Security announced it would review H200 export licenses — a chip one generation behind Nvidia's best but far more powerful than anything legally available in China — on a case-by-case basis. Around ten companies, including Alibaba, Tencent, and ByteDance, were reportedly cleared to begin the process.

Then nothing happened. By March, Nvidia had secured licenses for only "small quantities" and halted China-bound H200 production entirely. By May, approvals existed on paper but no shipments had occurred — because Beijing was objecting to the conditions, which included US government revenue sharing and compliance monitoring. Brookings captured the absurdity: "Trump Approved a Nvidia Chip for Sale in China. Beijing Doesn't Want It."

Beijing's objection was revealing. Accepting a deal that imposed a 15 percent US tax on Chinese procurement, along with conditions giving American regulators visibility into chip usage, was politically toxic. It would validate Washington's authority to set terms for China's AI development.

By July, pragmatism temporarily prevailed. A severe AI chip shortage forced Beijing to approve limited H200 purchases, with a total cap reportedly below 200,000 units. In August, ByteDance and Tencent each received approximately 10,000 H200 units — the first significant physical shipments in years.

For a brief moment, the arrangement seemed to have stabilized. In October, Bloomberg reported that ByteDance, Alibaba, and Tencent had placed combined orders worth $35 billion for Nvidia chips — a figure that suggested the reopening was gaining momentum. The news lifted Nvidia's stock and reassured investors that the China market, while constrained, remained viable.

Then came November 19. The Commerce Department issued a new rule targeting not the chips themselves but the compute access — restricting Chinese companies from using Nvidia chips at overseas data centers through remote access. The rule effectively closed the Southeast Asia loophole that had supplied 24 percent of China's AI compute. Nvidia, in compliance, told its manufacturing partners to halt server shipments to Malaysia, Singapore, Thailand, and Indonesia.

The timeline of 2026 reads like a diplomatic negotiation conducted entirely through denial.

| Date | Event | Signal |
|---|---|---|
| Jan 13, 2026 | BIS announces case-by-case H200 license review | Possible reopening |
| Mar 2026 | Nvidia halts China-bound H200 production | Reopening stalled |
| May 14, 2026 | ~10 Chinese companies cleared; zero shipments | Paper approvals only |
| Jun 2026 | Brookings: "Beijing doesn't want it" | Political impasse |
| Jul 8–9, 2026 | Beijing approves limited H200 purchases | Pragmatic reversal |
| Aug 18, 2026 | 10,000 H200s each arrive at ByteDance, Tencent | First real shipments |
| Oct 2026 | $35B combined orders reported | Reopening gains momentum |
| Nov 19, 2026 | Remote-access rule closes SE Asia loophole | Everything changes |
| Dec 1, 2026 | Jensen Huang testifies before Congress for 12 hours | Political pressure peaks |
| Dec 2, 2026 | Reuters: budget shift to domestic chips announced | The pivot becomes real |

## Phase Five: The Pivot (December 2026)

Which brings us to December 2.

The Reuters report was not a sudden decision made in response to a single policy change. What the November 19 rule did was remove the last viable workaround. With direct exports restricted, overseas compute access cut, and H200 shipments representing at best a controlled trickle, the calculus that had kept China's tech giants committed to Nvidia finally broke.

The shift is best understood not as a reaction to the November rule but as the culmination of a parallel track running for years. While the loophole economy was functioning, China's domestic chip industry was quietly building capacity to absorb these workloads. Huawei's Ascend series reached an inflection point with the 950PR — a chip that significantly outperforms Nvidia's H20 and approaches the H200 in certain workloads. Cambricon has been scaling in government and enterprise deployments. Enflame, backed by Tencent itself, has been positioning its Suiyuan series as a cloud-native alternative.

The software barrier, long Nvidia's most durable moat, has been eroding as well. DeepSeek's V4 model, released in April 2026, was specifically optimized for Huawei's Ascend chips — a decision that triggered a surge in orders from companies waiting for a production-grade proof point. When DeepSeek offered pricing contingent on Ascend 950 supernode availability, it was betting that the hardware ecosystem would catch up. That bet is being validated.

Huawei is the clear leader, with a production target of approximately 750,000 Ascend 950PR units for 2026. Cambricon has historically been stronger in inference but is closing the training gap. Enflame's 20 percent stock surge on December 2 reflects market recognition of its direct Tencent relationship. Alibaba's T-Head division can redirect spending internally, keeping the value chain entirely in-house.

The table below maps the key players in China's domestic AI chip ecosystem.

| Company | Flagship Product | 2026 Production Target | Key Strength | Primary Customers |
|---|---|---|---|---|
| Huawei | Ascend 950PR / 950DT | ~750,000 units | Full-stack ecosystem, CANN maturity | DeepSeek, Alibaba, ByteDance, carriers |
| Cambricon | MLU590 / next-gen | ~80,000 units (possibly doubling) | Inference efficiency, government ties | Government, enterprise, cloud providers |
| Enflame | Suiyuan series | Scaling | Cloud-native design, Tencent backing | Tencent Cloud, enterprise |
| Alibaba T-Head | PPU (in-house) | Internal production | Vertical integration, no external dependency | Alibaba Cloud exclusively |
| Baidu Kunlunxin | Kunlunxin P800 | Growing | Ernie model optimization | Baidu Cloud, Apollo |
| Moore Threads | MTT series | Early scale | Gaming + AI crossover | Consumer, enterprise |

## What This Actually Means

The December 2 announcement is easy to misread. It is not a story about Chinese chips becoming better than Nvidia's — they haven't, at least not yet. The Ascend 950PR still trails the H200 on the most demanding training workloads. The software ecosystem around CUDA remains deeper. For training a frontier model from scratch, Nvidia silicon is still the industry standard.

What has changed is the calculation of acceptable risk. For a procurement director at Tencent or Alibaba, the question is no longer "which chip is best?" but "which chip can we guarantee access to?" The US government has demonstrated it can change the rules at any time. The only procurement strategy immune to US policy volatility is one that does not depend on US technology.

This is the self-fulfilling prophecy at the heart of the export control debate. Every round of restrictions has pushed more money, more talent, and more political will into China's domestic chip ecosystem. The November 19 rule may have been the final straw.

For Nvidia, the implications are significant but not catastrophic. Southeast Asia revenue — inflated by the loophole — will decline. The $35 billion in Chinese orders reported in October may be partially redirected. But Nvidia's core business serving unrestricted markets remains robust. The loss is of its most important growth market, a market representing roughly 20 percent of global AI infrastructure spending.

The more profound implications are for the structure of the global AI industry. A bifurcated chip ecosystem — one optimized for CUDA and Nvidia hardware, the other for CANN and Ascend — means bifurcated software stacks, developer communities, and potentially model architectures. The era in which a single hardware platform underpinned the entire global AI research effort is ending.

## The Road Ahead

The 2027 budget shifts are not the end of the story. Several variables will determine how complete the break from Nvidia becomes.

First, execution risk. China's domestic chipmakers have a history of overpromising on production capacity and underdelivering on yield. If Huawei's 750,000-unit 950PR target falls short, tech giants may find themselves with budgets redirected to suppliers that cannot fulfill orders — forcing them back to Nvidia through whatever channels remain.

Second, the performance gap. The next generation of AI models will require more compute, not less. If domestic chips cannot keep pace with frontier model training demands, the $974 million in smuggled chips documented by federal prosecutors suggests that where there is a capability gap, there will be a gray market.

Third, the political dimension. Jensen Huang's December 1 testimony before two House committees — twelve hours acknowledging that Nvidia's chips are reaching China despite export controls — has put the company under unprecedented political pressure. Nvidia's ability to advocate for China market access is now compromised.

The table below summarizes the winners and losers from the December 2 announcement.

| Entity | Impact | Direction | Key Mechanism |
|---|---|---|---|
| Huawei | Major win | ↑ | Absorbs largest share of redirected budgets |
| Enflame | Direct win | ↑↑ | 20% stock surge, Tencent relationship deepens |
| Cambricon | Moderate win | ↑ | Enterprise and government orders increase |
| Alibaba T-Head | Strategic win | ↑ | Vertical integration eliminates supplier risk |
| Nvidia | Material loss | ↓ | China growth market structurally impaired |
| Southeast Asia data centers | Significant loss | ↓↓ | Server shipments halted, revenue model broken |
| US export control policy | Mixed | ↔ | Short-term gain, long-term domestic chip acceleration |
| Chinese AI labs | Short-term pain | → | Transition costs, longer-term sovereignty gain |

## The Long Arc

The story of how China's tech giants walked away from Nvidia is, at its core, a story about how trade policy can reshape technology markets in ways that neither side intends or desires. Nobody in Washington set out to build Huawei's Ascend business. Nobody at Nvidia set out to lose its most important growth market. And yet, through four years of escalating controls and closures, every actor was pushed inexorably toward an outcome that now appears almost predetermined.

The budgets reallocated in December 2026 were not redirected by choice. They were redirected by a process of elimination — each alternative removed until only one remained. Whether the domestic chips that inherit these budgets can deliver the performance Nvidia no longer will is the question that will define the global AI ecosystem for the next decade.

On December 2, 2026, the procurement directors of Tencent, Alibaba, and ByteDance opened a budget document and made a choice that would have been unthinkable two years earlier. Whether that choice proves to be liberation or constraint will define the hardware story of 2027.

![A developer works on code — the software ecosystem migration from CUDA to domestic frameworks like CANN will determine the success of the hardware pivot](https://images.unsplash.com/photo-1611162617474-5b21e879e113?w=800&q=80)

## What People Are Saying

**Dr. Wei Zhang, semiconductor analyst at a Beijing research firm:**
> 这不是简单的供应商切换，而是整个计算生态的重构。CUDA花了十五年建立的护城河，正在被地缘政治在一夜之间填平。问题是，河对岸的CANN能撑得住吗？
> *(Translation: This is not a simple supplier switch — it is a reconstruction of the entire computing ecosystem. The moat CUDA took fifteen years to build is being filled overnight by geopolitics. The question is, can CANN on the other side hold up?)*

**Sarah Chen, AI infrastructure consultant, San Francisco:**
> The November rule didn't just close a loophole — it closed the debate. Any CFO at a Chinese tech company who signs off on a major Nvidia-dependent project now has to explain to their board why they're building on infrastructure that the US government can shut down with a single policy memo.

**Li Ming, former Nvidia engineer, now at a Chinese chip startup:**
> 我在Nvidia工作的时候，没人相信国产芯片能替代CUDA。现在我的前同事们都在问我CANN的迁移工具怎么用。时代变得太快了。
> *(Translation: When I worked at Nvidia, nobody believed domestic chips could replace CUDA. Now my former colleagues are asking me how to use CANN's migration tools. Times change too fast.)*

**James Morrison, trade policy researcher, Washington DC:**
> The irony is that every export control round was supposed to weaken China's AI program. Instead, they've built the world's most resilient domestic chip demand base. We've been running an industrial policy for Huawei and we didn't even know it.

**Dr. Chen Xiaoyu, computer science professor, Tsinghua University:**
> 2027年的预算转移只是开始。真正的挑战在于，当所有人都转向国产芯片时，产能和良率能不能跟上。如果跟不上，2028年可能会看到一个痛苦的回调期。
> *(Translation: The 2027 budget shift is just the beginning. The real challenge is whether production capacity and yield can keep up when everyone pivots at once. If not, we may see a painful correction in 2028.)*

**Robert Park, semiconductor industry veteran, Seoul:**
> I've watched this cycle repeat across three decades — Japan in the '80s, Korea in the '90s, Taiwan in the 2000s. Every time Washington restricts chip access to an Asian competitor, the long-term result is a stronger domestic rival. The timeline is faster now, but the pattern is identical.
