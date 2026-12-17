---
title: "The $35 Billion Freeze: How China's Cloud Giants Are Rewiring AI Spending Away From NVIDIA"
date: "2026-12-18"
author: "AIinChina"
meta_title: "The $35B Freeze: China's Cloud Giants Abandon NVIDIA"
description: "Nvidia froze $35B in China chip orders this week. Now Tencent, Alibaba and ByteDance are redirecting their 2027 budgets to Huawei, Enflame and T-Head."
image: "https://images.unsplash.com/photo-1553877522-43269d4ea984?w=1200&q=80"
tags: ["China AI", "NVIDIA", "Huawei", "Tencent", "Alibaba", "ByteDance", "AI Chips", "Export Controls", "Cloud Computing", "Semiconductors"]
---

The message arrived on a Tuesday morning, Beijing time, in the way these things always arrive: not as an announcement, but as a silence. Procurement teams at three of China's largest technology companies — Tencent, Alibaba, and ByteDance — had been tracking a shipment schedule for more than three million RTX Pro 5500 accelerator cards, an order worth over $35 billion at list prices. It was, by a wide margin, the largest single AI hardware order ever placed in China. Then, on December 15, Reuters reported what the silence meant: NVIDIA had halted China shipments of several AI chips that US rules still allowed it to sell. No warning call. No revised delivery window. The schedule simply stopped updating.

In a Beijing data-center procurement office — the kind of room that exists inside all three companies, staffed by people whose entire careers have been built around NVIDIA roadmap cycles — the implications had to be worked out in real time. Every model-training cluster planned for 2027 had assumed a mix of imported accelerators and domestic spares. Every capacity contract signed with enterprise customers had been priced against that assumption. And every one of those assumptions had just been invalidated not by a new law, not by a new regulation, but by a unilateral corporate decision made 11 time zones away.

This is the story of what happens next. Not the story of why NVIDIA left — that has been told, most thoroughly in the collapse from 95% to near-zero market share traced in [our earlier coverage of NVIDIA's China exit](/blog/nvidia-china-zero-huawei-cambricon-chip-replacement-2026/). This is the demand side of that story: how the world's largest pool of AI buyers is reallocating the biggest hardware budget in the industry's history, in roughly ninety days, and what the resulting map of Chinese AI compute looks like when the dust settles.

---

## Fourteen Days That Froze an Order Book

The December shipment halt did not come out of nowhere. It was the fourth move in an escalating sequence that has defined the final quarter of 2026 — and understanding the sequence matters, because each step removed a different kind of option from the table.

| Date | Event | What It Removed |
|------|-------|-----------------|
| Nov 2026 | NVIDIA stops shipping H200 to China; declines to seek licenses for a successor | The high-end training path |
| Dec 2, 2026 | Reuters reports Tencent, Alibaba, and ByteDance are weighing redirection of 2027 NVIDIA budgets to domestic suppliers after US remote-access curbs | The confidence to plan around imports |
| Dec 8, 2026 | DOJ unseals superseding indictment in the $2.5 billion smuggling case, adding a Singapore intermediary linked to Chinese military buyers | The gray-market escape route |
| Dec 15, 2026 | Reuters reports NVIDIA has halted China shipments of several chips US rules still permit, including the RTX Pro 5500 line | The compliant-workaround path |
| Dec 17, 2026 | Commerce Secretary Howard Lutnick appears before the Senate Banking Committee over NVIDIA and chip exports | Any expectation of near-term policy relief |

The pattern is the point. For three years, Chinese AI labs operated with a rolling set of workarounds: compliance chips, Hong Kong routing, overseas cloud capacity, and — where necessary, as the [Megaspeed smuggling indictment](/blog/us-china-chip-smuggling-doj-superseding-indictment-megaspeed-2026/) alleged — outright deception. Each workaround was individually fragile, but collectively they formed a system. December's events did not break one link in that system. They broke all of them within a fortnight.

The numbers frame the stakes. Huawei already held 28% of China's data-center AI accelerator market in the first half of 2026, against NVIDIA's 34%, according to IDC data reported by Reuters. Non-GPU AI accelerators actually surpassed GPUs in shipment volume during the same period — a statistic that would have been unthinkable two years ago. The $35 billion frozen order does not represent the beginning of China's domestic chip transition. It represents the moment the transition stopped being reversible.

---

## Anatomy of the Freeze: What Was Actually on the Books

The frozen order book is worth examining in detail, because its composition explains why the halt hurt so much — and why the replacement market is structured the way it is.

The RTX Pro 5500 is not a training flagship. It is a high-volume inference and workstation-class accelerator, the kind of silicon that powers the vast majority of day-to-day AI serving: chatbot queries, recommendation engines, code-completion APIs, and the agent workloads that have driven China's token consumption past 500 trillion per day. When ByteDance, Alibaba, and Tencent placed orders exceeding three million units, they were not buying capability for frontier-model training. They were buying the substrate for the commercial AI economy — the part that actually generates revenue.

This is what distinguishes December 2026 from the earlier export-control rounds. The 2022 and 2023 controls targeted training. The 2025 controls targeted the H20-class compliance tier. The December halt targets the volume layer, the workhorse silicon that keeps inference economics viable. A lab can defer a frontier training run. It cannot defer serving four hundred million daily active users.

| Segment | What Was Ordered | Estimated Value | Primary Buyer Logic | Domestic Replacement Status |
|---------|-----------------|-----------------|--------------------|------------------------------|
| Frontier training | H200 (Nov 2025 licenses) + successor | ~$8–10B (cumulative pipeline) | Peak-performance clusters | Ascend 950PR-class systems, CloudMatrix architectures |
| Volume inference | 3M+ RTX Pro 5500 cards | $35B+ at list | Serving economy at scale | Huawei Ascend 310P/910C, Cambricon MLU590, Enflame S60 |
| Overseas workaround | Cloud instances on foreign GPU capacity | ~$4–6B/yr (est.) | Training when domestic insufficient | Being dismantled by US remote-access curbs |
| Gray market | Diverted flagship GPUs | ~$2.5B (indicted scheme) | Gap-filling under scarcity | Prosecution risk now concentrated on individuals |

![A procurement cycle that once ran on NVIDIA roadmap slides now runs on contingency whiteboards](https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?w=800&q=80)
*Budget re-planning sessions like this one have replaced product launches as the defining meetings of China's AI infrastructure teams this quarter.*

The third and fourth rows matter more than their dollar values suggest. The overseas workaround — renting capacity on Southeast Asian and Middle Eastern clouds stocked with NVIDIA hardware — had become the standard escape valve for Chinese frontier labs. The US remote-access restrictions reported in early December deliberately squeezed that valve, requiring case-by-case review of cloud access for Chinese entities. Combined with the [December 8 superseding indictment](/blog/us-china-chip-smuggling-doj-superseding-indictment-megaspeed-2026/), which moved enforcement from seizing products to prosecuting people, the message to anyone operating in the gray zone was unmistakable.

For the procurement teams in Beijing, the spreadsheet math changed overnight. An imported accelerator now carried not just a price, but an unquantifiable delivery risk premium. In enterprise infrastructure planning, unquantifiable risk is the one thing no architecture review board will sign off on.

---

## How the Big Three Are Rewiring Their 2027 Budgets

The three companies are responding to the freeze with strategies that look similar from a distance and diverge sharply under magnification. Each is, in effect, placing a different bet on what the domestic supply chain will look like in 2028.

ByteDance is betting on vertical integration. According to the Reuters reporting from December 2, two sources indicated the company will increase spending on its own chip designs while continuing purchases from Huawei and Cambricon. This is consistent with ByteDance's long-running silicon program, and with its position as Cambricon's largest customer — a relationship that has already absorbed over 200,000 pre-sold accelerator units. ByteDance's logic is Amazon-like: if you serve enough inference volume, custom silicon pays for itself in eighteen months regardless of what the merchant market does.

Alibaba is betting on its own foundry-adjacent stack. The company's T-Head unit has been mass-producing inference accelerators since 2025, and its PPU chips — designed for AI data centers — have already been deployed in the China Unicom Sanjiangyuan green-power computing center, where they reportedly outperform the NVIDIA A800 and match the H20 on key specs while consuming less energy. Alibaba can also do something neither of its rivals can: finance the transition through cloud contracts, bundling domestic-silicon compute into enterprise deals at prices that make the hardware question invisible to the customer.

Tencent is betting on optionality. Historically the most multi-vendor of the three — it has deployed stockpiled silicon, purchased from Enflame, and experimented with everything from Kunlun to Ascend — Tencent appears to be pursuing a deliberate strategy of keeping at least three domestic suppliers qualified for every workload tier. It is the least efficient approach in the short term and potentially the most resilient one over a five-year horizon.

| Company | 2027 Bet | Key Domestic Partners | In-House Silicon | Structural Advantage |
|---------|----------|----------------------|------------------|---------------------|
| ByteDance | Vertical integration | Huawei, Cambricon | Inference ASICs (expanding) | Scale economics: custom silicon amortizes across massive serving volume |
| Alibaba | Full-stack ownership | T-Head (internal), SMIC | PPU series, mass production since 2025 | Can hide hardware costs inside cloud contracts |
| Tencent | Multi-vendor optionality | Huawei, Enflame, Cambricon | Minimal (deliberately) | Flexibility: never locked into one supplier's roadmap |

All three declined to comment on the Reuters reporting, and none of the budget redirection figures have been confirmed in filings. Every yuan number circulating in press reports should be treated as sourced from unnamed insiders until earnings calls repeat them. But the strategic direction — away from NVIDIA, toward a portfolio of domestic suppliers — is visible in every public signal the three companies have sent this quarter.

---

## The Domestic Bench: Six Vendors, One Decade-Defining Opportunity

The freeze transfers what may ultimately be $40–60 billion in annual demand to a domestic bench that, eighteen months ago, was widely dismissed as years from readiness. The dismissal was not baseless. But the bench has changed, and the most important change is not any single chip — it is the portfolio.

Huawei is the anchor, and its numbers no longer need qualifiers. Ascend shipments surpassed one million units in 2026, revenue is on track to exceed one trillion yuan, and the roadmap — 950PR now, 950DT in the fourth quarter of 2026, 960 in 2027, 970 by 2028 — has become an annual cadence rather than an aspiration. [Huawei's own projections of tenfold growth over five years](/blog/huawei-ascend-million-chips-tenfold-growth-china-ai-sovereignty-2026/) were dismissed as bravado when Eric Xu articulated them on December 11. After December 15, they look like a demand forecast.

Cambricon has quietly become the volume second source. Its record first-half profit, 200,000-unit presales, and ByteDance anchor relationship give it something no other domestic vendor has: a guaranteed volume customer that doubles as a product feedback engine.

Then there is the long tail, and the long tail is where the December freeze does something more interesting than enrich incumbents. Moore Threads — China's first publicly traded full-function GPU company, listed on the STAR Market in December 2025 — swung to its first quarterly profit in Q1 2026 on revenue up 155% year over year, and its MTT S5000 achieved day-zero compatibility with DeepSeek V4. Biren, which doubled at the open of its Hong Kong IPO on January 2, 2026, holds more than 1,200 patents and is shipping its Bili 20X series with strengthened FP8 and FP4 support. Enflame, MetaX, and Moore Threads collectively give the cloud giants something they have never had in the NVIDIA era: negotiating leverage.

| Vendor | Flagship Line | 2026 Milestone | Best-At | Watch Item |
|--------|--------------|----------------|---------|------------|
| Huawei Ascend | 910C / 950PR / 950DT | 1M+ units shipped in 2026; trillion-yuan revenue | Full-stack systems, training clusters | HBM supply; SMIC capacity |
| Cambricon | MLU590 series | Record H1 profit; 200k+ presales | Volume inference, ByteDance ecosystem | Customer concentration |
| Moore Threads | MTT S5000 | First profit (Q1 2026), +155% YoY revenue | General-purpose GPU, Day-0 DeepSeek compat | Scale-out beyond single nodes |
| Biren | Bili 20X series | HK IPO +76% day one; 12k+ telecom units | Chiplet architecture, optical interconnect | Software ecosystem maturity |
| Enflame | S60 series | Tencent-qualified supplier | Datacenter inference, power efficiency | Funding runway |
| MetaX | N-series | Revenue doubling amid domestic push | Gaming-adjacent compute, graphics | Export-adjacent revenue exposure |

![The software migration teams moving CUDA workloads to CANN, Neuware, and MUSA have become some of the most sought-after engineers in Beijing and Shenzhen](https://images.unsplash.com/photo-1551434678-e076c223a692?w=800&q=80)
*Porting a production inference stack between hardware ecosystems is unglamorous work that decides whether procurement pivots succeed.*

The software question — the one that has anchored every skeptical analysis of Chinese silicon since 2019 — has shifted in a way that deserves its own section, because it is the section most observers are still getting wrong.

---

## The Contrarian Case: Why Less Silicon Could Mean More Intelligence

The conventional reading of December's freeze is straightforward: China loses access to cutting-edge accelerators, its AI progress slows, the gap widens. This reading has been conventional for three years, and for three years it has been consistently, predictably wrong in one specific way: it treats compute as a fixed input rather than a constraint that forces architectural innovation.

The evidence for the contrarian case is not theoretical. DeepSeek's V3.1 release added an FP8 precision format explicitly described as "optimized for soon-to-be-released next-generation domestic chips" — software designed for silicon that did not yet exist, which is the opposite of how dependency is supposed to work. When the US blocked NVIDIA's best products, the Chinese ecosystem's response was not merely to replace the hardware but to redesign the workloads around the replacement. Training efficiency gains that American labs had little incentive to pursue — because unlimited H100s made efficiency optional — became existential engineering problems in China.

There is a precedent that should make Washington uncomfortable. In August 2025, DeepSeek reportedly delayed a model launch because training attempts on Huawei chips failed to meet performance standards. At the time, this was widely cited as proof that domestic silicon could not support frontier work. Fifteen months later, DeepSeek runs production training on domestic hardware and releases models that benchmark within striking distance of the global frontier at a fraction of the serving cost. The failure was real. So was the response to it.

The efficiency argument compounds at the system level. Huawei's SuperPoD architectures, Cambricon's cluster software, and the broader domestic ecosystem have been forced to extract more intelligence per watt and per yuan than their American counterparts for years. The $35 billion frozen order will not reduce China's AI compute. It will redistribute it toward vendors whose entire business model is built on doing more with constrained silicon — and toward customers who have spent three years learning to optimize precisely because they could not afford not to.

None of this means the transition is painless. The risks are real, quantifiable, and underpriced by the triumphant narrative currently circulating in domestic Chinese media.

---

## What Could Break: The Risks Nobody Is Pricing

The optimistic scenario assumes the domestic bench can absorb demand that was sized for NVIDIA's manufacturing scale. That assumption deserves scrutiny, because the bottlenecks are not where the press releases point.

The first bottleneck is memory. China's AI chip prices rose roughly 50% during 2026 on an HBM shortage that shows no sign of easing, and the same shortage affects every domestic vendor simultaneously. Huawei's Xu Zhijun himself conceded that supply — not demand — is the binding constraint on Ascend growth, with SMIC running at 93.7% utilization and CXMT's HBM3 ramp nowhere near the volume required for a tenfold expansion. The [SMIC manufacturing bottleneck](/blog/smic-china-ai-chip-manufacturing-bottleneck-2026/) is not a solvable 2027 problem; fab capacity has a half-decade lead time regardless of how many purchase orders arrive.

The second bottleneck is software maturity. The domestic ecosystem's CUDA-equivalent stacks — CANN, Cambricon's Neuware, Moore Threads' MUSA — have improved dramatically and remain, by most independent estimates, at 60–70% of CUDA's maturity. For inference workloads, that gap is increasingly manageable. For frontier training with exotic parallelism requirements, it remains a daily tax on engineering productivity that no amount of procurement volume eliminates.

The third bottleneck is stranded cost. The three giants have spent billions over three years stockpiling NVIDIA hardware, building NVIDIA-compatible infrastructure, and training teams on NVIDIA tooling. Some of that investment retains value — CUDA expertise transfers imperfectly but not zero. Some of it is simply sunk. The 2027 budgets being redirected were not abstractions; they were line items with depreciation schedules.

| Risk | Severity | Timeline | Mitigation Path | Honest Assessment |
|------|----------|----------|-----------------|-------------------|
| HBM supply | High | 2027–2028 | CXMT ramp, YMTC adjacent capacity | Tight through at least 2028 |
| SMIC 7nm capacity | High | 2027–2029 | Capacity doubling already planned | Utilization already above 90% |
| Software ecosystem | Medium | Ongoing | CANN open-source, developer migration | Closing for inference; gap persists in training |
| Stranded NVIDIA investment | Medium | Sunk | Workload migration over 24 months | Real but manageable |
| Secondary sanctions on domestic vendors | Low-Medium | Unpredictable | Stockpiling, design diversification | Would accelerate, not reverse, the pivot |

The final row deserves emphasis. If the US extends export-control logic to target Huawei's supply chain more aggressively — HBM from non-Chinese sources, EDA tools, EUV-adjacent equipment — the likely effect is not to slow domestic silicon but to harden the commitment to it. Three years of policy have demonstrated this pattern reliably: every restriction has produced a counter-capability that outlasts the restriction itself.

---

## 2027: Four Scenarios for the World's Largest AI Compute Market

The honest answer to where this lands is that it depends on variables no one controls — US policy volatility, HBM supply, SMIC yield trajectories, and whether domestic vendors can hold their aggressive roadmaps. But the scenario space is narrowing, and four paths cover most of the probability mass.

| Scenario | Probability | Trigger | 2028 Market Structure |
|----------|------------|---------|----------------------|
| Managed transition | 45% | Freeze holds; domestic ramps on schedule | Huawei 40–45%, NVIDIA <15%, long tail splits remainder |
| Accelerated decoupling | 30% | US extends controls to HBM, software | Huawei 50%+, near-total domestic lock-in, efficiency forced upward |
| Partial thaw | 15% | US policy reversal under industry pressure | NVIDIA recovers to 25–30%; domestic share plateaus |
| Supply-chain crunch | 10% | HBM/SMIC shortfall compounds | Growth stalls industry-wide; efficiency becomes only lever |

The managed-transition scenario is the modal outcome and, in a sense, the most consequential. A Chinese AI compute market where Huawei holds 40–45%, NVIDIA holds under 15%, and six domestic vendors split the rest is not a degraded version of the old market. It is a structurally different one — with two competing hardware ecosystems, two software stacks, and a global AI industry that must either bridge both or build twice.

For the procurement director whose Tuesday morning opened this story, the spreadsheet has already been rewritten. The question that matters now is not whether the order comes back. It is whether, by the time anyone could deliver it, China still needs it.

---

## Voices from the Ecosystem

> **@云服务架构师 (Cloud Architect)** — "我在这个行业干了八年，从来没见过这么大的采购单说停就停。三百万张卡，三千多亿人民币。我们周一还在对交付排期，周二整个表就作废了。这不是供应链风险，这是供应链现实。"
>
> *(Translation: "I've been in this industry eight years and never seen an order this large stop overnight. Three million cards, over 300 billion yuan. We were aligning delivery schedules on Monday; the whole spreadsheet was void by Tuesday. This isn't supply-chain risk anymore — it's supply-chain reality.")*

> **@SemiAnalysis视角** — "Everyone keeps framing this as China losing access to NVIDIA. Flip it: NVIDIA just lost the world's largest volume customer segment, permanently. The RTX Pro 5500 order wasn't going to be repeated in 2028 anyway — by then the domestic inference stack would have been cheaper. The freeze just accelerated the inevitable by about eighteen months."

> **@芯片老兵 (Chip Veteran)** — "2019年说中国做不了AI芯片，2023年说只能做推理不能做训练，2025年说生态不行软件不行。现在昇腾一年出货一百万颗，摩尔线程都盈利了，壁仞上市第一天涨76%。每一次'不行'，最后都变成了路线图上的下一个节点。"
>
> *(Translation: "In 2019 they said China couldn't make AI chips. In 2023, only inference, not training. In 2025, no ecosystem, no software. Now Ascend ships a million units a year, Moore Threads is profitable, and Biren rose 76% on day one. Every 'impossible' keeps turning into the next node on the roadmap.")*

> **@DC_Economics** — "The 50% HBM-driven chip price hike is the sleeper story here. The freeze reallocates demand to domestic vendors who are all competing for the same CXMT memory supply. The winners won't just be the best chip designers — they'll be whoever locked in HBM allocation two years ago. Watch the memory contracts, not the press releases."

> **@科技政策笔记 (Tech Policy Notes)** — "卢特尼克12月17日去参议院银行委员会作证，说明华盛顿终于意识到一件事：出口管制打了三年，中国最大的三家互联网公司2027年的预算却第一次完全没有英伟达。管制的目标是中国买不到芯片，结果是中国的芯片产业被需求推着跑。这个逻辑错在哪，国会应该问问。"
>
> *(Translation: "Lutnick testifying before the Senate Banking Committee on December 17 shows Washington finally realizing something: after three years of export controls, the 2027 budgets of China's three largest internet companies are — for the first time — completely NVIDIA-free. The goal was to keep chips from China; the result was China's chip industry being propelled by guaranteed demand. Congress should ask where that logic went wrong.")*

> **@FrontierInference** — "Migration cost is real. We spent nine months moving inference from A100s to a mixed domestic stack. Throughput per card is 15% lower; cost per token is 20% lower; and the delivery schedule is something you can actually plan around. At hyperscale, certainty beats peak benchmarks every single time."

---

## Sources

- [Yahoo Finance / bne IntelliNews: Nvidia freeze hands China's AI chip market to Huawei, local rivals](https://finance.yahoo.com/technology/ai/articles/nvidia-freeze-hands-chinas-ai-042126919.html), December 16, 2026
- [ExplainX: China Big Three Redirect 2027 Nvidia Budget (Dec 2026)](https://explainx.ai/blog/tencent-alibaba-bytedance-2027-nvidia-budget-domestic-chips-december-2026), December 2026
- [Informax Prime: Nvidia vs Huawei — China AI Chip Market Share in 2026](https://www.informaxprime.com/2026/10/nvidia-huawei-china-ai-chip-market-share.html?m=1), October 2026
- [EliteAI: NVIDIA Chip Export Controls 2026 — China Rules and Supply Impact](https://eliteai.tools/blog/nvidia-chip-export-controls-news-2026), September 2026
- [Shattered.io: China AI Chip Prices Jump 50% on HBM Shortage](https://shattered.io/china-ai-chip-price-hikes-hbm-shortage-2026/), September 2026
- [UniBetter: 16 Top AI Chip Makers in 2026](https://en.unibetter-ic.com/16-top-ai-chip-makers-in-2026/), May 2026
- [TokenHeart: 2026 China AI Chip Industry Watch](https://www.tokenheart.ai/article/china-chip-industry-watch-latest-analysis-computing-power), July 2026
- [TMTPost: From Nvidia to DeepSeek — How AI Chips Are Shaping the US-China Tech Rivalry](https://www.tmtpost.com/7719105.html), October 2025
