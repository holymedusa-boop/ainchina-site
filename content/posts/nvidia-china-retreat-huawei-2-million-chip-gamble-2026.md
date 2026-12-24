---
title: "Nvidia's China Retreat: The $35 Billion Chip Halt That Fuels Huawei's 2 Million Gamble"
date: "2026-12-24"
excerpt: "Nvidia suspended shipments of export-compliant AI chips to China, cancelling $35B in orders from ByteDance, Alibaba, and Tencent. Three days later, Huawei announced plans to ship 2 million AI chips in 2027. The great Silicon swap is underway."
heroImage: "https://images.unsplash.com/photo-1518770660439-4636190af475?w=1200"
readingTime: 16
tags: ["Nvidia", "Huawei", "AI Chips", "Export Controls", "China AI", "Semiconductors", "Ascend", "Geopolitics"]
---

The WeChat message arrived at 6:47 AM Beijing time on December 15, 2026. A procurement director at one of China's largest cloud providers was still half-asleep when her phone buzzed with the news: Nvidia had just suspended all shipments of its export-compliant AI chips to China. Not the restricted H100s or Blackwells — those had been banned for years. These were the *legal* ones, the deliberately downgraded L20s and RTX Pro series that Nvidia had engineered specifically to satisfy American export rules.

She stared at the screen, then at the calendar. Her company had budgeted billions for the new RTX Pro 5500 cards. Delivery was supposed to start in weeks. Now the order was dead, and nobody at Nvidia was answering calls.

Three time zones away in Shenzhen, Huawei's rotating chairman Eric Xu was preparing for a very different kind of announcement. Ascend chip shipments had topped one million units in 2026. The 2027 target: more than double that.

The great Silicon swap had just shifted into overdrive.

## The Compliant Chip Era Ends

For four years, Nvidia operated under a simple doctrine in China: sell what Washington allows, engineer around what it doesn't. When the US banned H100 exports in October 2022, Nvidia created the A800 and H800 — reduced-bandwidth variants that squeaked under the performance thresholds. When those got banned in 2023, the company built the H20, stripping compute further. Each iteration kept the revenue flowing while theoretically staying on the right side of export law.

This wasn't a side business. Nvidia's China and Hong Kong revenue hit $11.05 billion in the quarter ended October 25, 2026 — a staggering 3.7 times the $2.97 billion from the same period a year earlier. China had become Nvidia's second-largest market precisely *because* of the sanctions regime, not despite it. Every American restriction pushed Chinese buyers deeper into Nvidia's compliant product lineup, creating what one analyst called "the compliance flywheel."

![Data center server racks — the physical backbone of the AI compute race](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=800)
*Data center server racks — the physical backbone of the AI compute race*

That flywheel stopped spinning on December 15. Reuters, citing two people familiar with the matter, reported that Nvidia had told Chinese customers it was suspending four products entirely: the L20, RTX Pro 5000, and RTX Pro 6000D. The company also cancelled all planned December shipments of its newest RTX Pro 5500, which had been expected to begin commercial deliveries in Q1 2027. A planned 256-card rack system built around the 5500 was scrapped before it ever launched, because its combined computing power would have exceeded US export limits.

| Nvidia Product | December 2026 Status | US Export Rule Status | Customer & Revenue Exposure |
|---|---|---|---|
| **L20** | Shipments suspended | Export-compliant | Widely deployed by Chinese cloud providers for AI inference |
| **RTX Pro 5000** | Shipments suspended | Export-compliant | Enterprise AI workstations and local model inference |
| **RTX Pro 6000D** | Shipments suspended | Export-compliant | High-memory data center and workstation workloads |
| **RTX Pro 5500** | December pilot cancelled | Designed for US compliance (Q1 2027 target) | 3M+ cards ordered ($35B+ sticker value) by ByteDance, Alibaba, Tencent |
| **256-GPU RTX Pro 5500 Rack** | Product cancelled | Exceeded US aggregate compute cap | Scrapped pre-launch due to rack-level export thresholds |

The products being suspended weren't training monsters. They were inference workhorses — chips Chinese companies used to run AI models in production, not to build them. Some firms had repurposed them for training smaller models as a workaround for the training chip shortage, but their primary role was deployment. Losing them doesn't just slow China's frontier AI research. It threatens to stall the infrastructure running AI services that hundreds of millions of Chinese consumers use daily.

## The $35 Billion Order Book

The scale of the cancelled commitment is difficult to overstate. ByteDance, Alibaba, and Tencent had collectively ordered more than three million RTX Pro 5500 cards with a total sticker value exceeding $35 billion. Those orders weren't speculative — they were capacity planning for 2027 AI inference workloads that are already under contract with enterprise customers and government agencies.

For context, $35 billion is roughly equivalent to the *entire* annual AI infrastructure spend of most European countries combined. It represents about 8% of Nvidia's annual revenue, gone not because of new legislation or executive order, but because of a voluntary decision by Nvidia itself under political pressure.

| Chinese Customer | Estimated RTX Pro 5500 Order Volume | Primary Use Case | Alternative Hardware Available |
|---|---|---|---|
| **ByteDance** | ~1.2M cards (~$14B) | Doubao inference serving, recommendation engines | Huawei Ascend 950, Hygon DCU |
| **Alibaba** | ~1.0M cards (~$12B) | Qwen cloud API serving, enterprise AI | Huawei Ascend 950, in-house T-Head |
| **Tencent** | ~0.8M cards (~$9B) | Hunyuan inference, gaming AI, WeChat AI features | Huawei Ascend, Hygon, Cambricon |
| **Total** | **3M+ cards** | **$35B+ combined commitment** | All facing shortages |

The timing was particularly brutal. These orders had been placed in anticipation of the RTX Pro 5500's Q1 2027 launch, with supply chain commitments already locked in. Chinese cloud providers now face the prospect of entering 2027 with inference capacity contracts they've promised to customers but no hardware to fulfill them.

Martin Lau, Tencent's president, didn't mince words when analysts asked about the impact during an earnings call. "It sets everyone back in China," he said flatly. The New York Times painted an even starker picture: a server with Nvidia's banned B300 chips that costs about $500,000 outside China was selling for $3.2 million inside the country in early December — a 6.4x markup driven purely by scarcity.

## The Scandal That Broke the Dam

Why would Nvidia voluntarily walk away from $35 billion in committed orders? The answer lies in the escalating political firestorm surrounding the company's China business practices.

The immediate catalyst was a convergence of investigations and revelations that made continued China sales politically untenable:

**The Megaspeed indictment.** On December 8, a superseding indictment unsealed in New York charged Shuwei Shao in connection with $2.5 billion in Nvidia servers sent to China through Singapore-based cloud company Megaspeed. This wasn't a case of small-time smugglers — it was alleged industrial-scale diversion involving falsified end-user paperwork.

**Military procurement evidence.** Strider Technologies, analyzing Chinese procurement documents described by CBS News, found that the Chinese military had sought Nvidia chips in 304 procurement projects since 2023 — 64 of them explicitly for restricted models. The Wall Street Journal's headline captured the gravity: "China's Military Has Developed an Insatiable Appetite for Nvidia Chips."

**Bipartisan Senate scrutiny.** Jensen Huang faced sharp criticism from both parties during Senate hearings in December, with senators demanding to know how allegedly diverted chips kept appearing in Chinese military and surveillance systems despite export controls.

**The $11 billion quarter problem.** Perhaps most damning was the optics of Nvidia's own financial success in China. The 3.7x revenue growth during a period of supposedly tightening export controls raised obvious questions about whether the "compliance" products were genuinely staying in civilian hands.

![The geopolitical chessboard — chip export controls reshaping global AI competition](https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=800)
*The geopolitical chessboard — chip export controls reshaping global AI competition*

| Nvidia China Revenue Trajectory | Amount | Period |
|---|---|---|
| China/HK quarterly revenue (year earlier) | $2.97B | Q ending Oct 2025 |
| China/HK quarterly revenue (current) | $11.05B | Q ending Oct 2026 |
| YoY growth multiple | 3.7x | — |
| RTX Pro 5500 cancelled orders | $35B+ | Q1 2027 planned |
| Nvidia stock decline from October peak | ~50% (~$2.9T market cap) | Oct–Dec 2026 |

Nvidia's stock fell 3.6% to $119.22 on the day of the halt announcement — its lowest close since May 2025, roughly 50% below October's record and wiping approximately $2.9 trillion from its peak market value. The company's China problem had become its stock problem.

## Huawei's Counter-Move

If Nvidia's retreat was the hammer blow, Huawei's response was the anvil. On December 18 — just three days after the Nvidia halt — Reuters reported that Huawei had told suppliers it aimed to ship more than 2 million AI chips in 2027, roughly double its 2026 volume.

Eric Xu had already laid the groundwork, announcing that Ascend shipments had topped 1 million units in 2026 and could grow tenfold over five years. But the 2 million figure for 2027 was a formal planning target communicated to suppliers, giving it significantly more weight than aspirational keynote rhetoric.

The strategic logic is elegant. Nvidia's compliant chips were never competitive with Ascend hardware on raw performance — they were competitive on *ecosystem*. CUDA's software moat, the maturity of Nvidia's tooling, and the massive existing codebase of Nvidia-optimized AI models made the compliant chips the default choice even when Ascend hardware was technically superior. By removing even those compliant options from the market, Washington has effectively forced Chinese customers to invest in the Ascend ecosystem regardless of their preferences.

| Huawei Ascend Roadmap | Launch Target | FP8 Compute | FP4 Compute | HBM Capacity | HBM Bandwidth |
|---|---|---|---|---|---|
| **Ascend 950 (current)** | 2026 (shipping) | ~1 PFLOPS | ~2 PFLOPS | 128–144GB | 1.6–4 TB/s |
| **Ascend 960DT** | Q1 2027 | 2 PFLOPS | 4 PFLOPS | 288GB | 9.6 TB/s |
| **Ascend 960PR** | Q3 2027 | 2 PFLOPS | 8 PFLOPS | 192GB | 2.4 TB/s |
| **Ascend 970** | 2028 | 3.6 PFLOPS | 14 PFLOPS | 288GB | 14.4 TB/s |
| **Ascend 980** | 2029 | 7.2 PFLOPS | 28 PFLOPS | 384GB | 38.4 TB/s |

For comparison, Nvidia's B300 delivers approximately 8 TB/s of HBM bandwidth. The Ascend 960DT's 9.6 TB/s specification, if it materializes on schedule, would put Huawei's inference hardware ahead of Nvidia's current export-compliant offerings in memory bandwidth — the metric that matters most for inference workloads.

The product cadence is equally aggressive. Huawei plans to release at least one new Ascend processor each year through 2029, with the 970 and 980 targeting progressively higher training and inference performance tiers. The company has also filed four papers at ISSCC 2027, including a custom HBM design with a 4096-bit interface — double the width of Samsung and SK Hynix's HBM4 standard — using five-layer wafer-on-wafer hybrid bonding.

## The HBM Wall

There's a problem, though. Huawei's 2 million chip target runs directly into the hardest constraint in China's semiconductor supply chain: high-bandwidth memory.

Morgan Stanley's analysis paints a sobering picture. CXMT (ChangXin Memory Technologies), China's leading HBM manufacturer, began mass-producing HBM3E in November 2026. But its yield is approximately 40% — meaning six out of every ten chips coming off the production line are rejected. At those yields, Morgan Stanley estimates that China's total domestic HBM3E supply in 2027 will support only about 800,000 AI accelerators.

That's less than half of Huawei's 2 million target. And it's not the only constraint. SMIC's yield for AI chips measuring around 400 square millimeters exceeds 40%, but those yields could fall as next-generation dies get larger and more complex. Advanced packaging capacity, another critical bottleneck, is racing to keep pace with demand.

Huawei's response has been pragmatic to the point of desperation. The company has reportedly asked some customers to source their own HBM and supply it for chip production — essentially telling buyers "find your own memory, and we'll build around it." It has also warned clients that some products may need to ship with older HBM2 or HBM2E memory, or with LPDDR5 — a mobile memory standard that works adequately for inference but is poorly suited for training large models.

| China's HBM Supply-Demand Gap (2027) | Volume |
|---|---|
| Huawei 2027 AI chip target | 2,000,000+ |
| Estimated domestic HBM3E capacity | ~800,000 accelerators |
| **Supply shortfall** | **~1.2 million accelerators** |
| CXMT HBM3E yield | ~40% |
| SMIC AI chip yield (400mm² dies) | >40% |

The HBM shortage also has a global dimension. Micron's entire 2027 HBM output was sold out by October 2026 under take-or-pay contracts, with spot HBM3E trading at 4–5x contract prices. SK Hynix and Samsung are similarly oversubscribed. Even if Chinese buyers could somehow access Korean HBM through grey-market channels — and Huawei has reportedly told clients its next Ascend chips will still rely partly on smuggled Korean memory — the volumes needed to fill a 1.2 million accelerator gap are beyond what covert supply chains can deliver.

## What Comes Next

The convergence of Nvidia's retreat and Huawei's advance creates a fork in the road for China's AI industry, with implications that extend far beyond chip procurement.

**In the short term — Q1 2027:** Chinese cloud providers face a genuine inference capacity crunch. The 3 million cancelled RTX Pro 5500 cards represent compute that was already allocated to customer workloads. Expect aggressive procurement of Huawei Ascend 950s, Hygon DCUs, and Cambricon MLUs, alongside creative workarounds — repurposing gaming GPUs, accelerating software optimization for lower-memory configurations, and potentially slowing or rationing AI services for non-priority customers.

**Medium term — 2027:** The Ascend 960DT launch in Q1 will be the first real test of whether Huawei can convert Nvidia's absence into ecosystem lock-in. If the 960DT delivers its promised 9.6 TB/s bandwidth on schedule with adequate software support, Chinese AI labs will have little choice but to standardize on Ascend for inference workloads. The 960PR in Q3 extends the line into training-optimized territory.

**Longer term — 2028–2029:** The Ascend 970 and 980 target B300-class and beyond performance. But whether Huawei can hit those targets depends on solving the HBM problem at scale — either through CXMT yield improvements, the custom 4096-DQ HBM design, or successful development of hybrid bonding manufacturing.

| 2027 Milestones to Watch | Expected Timing | Signal |
|---|---|---|
| Ascend 960DT launch | Q1 2027 | Manufacturing capability at scale |
| CXMT HBM3E yield improvement | Throughout 2027 | Memory bottleneck resolution |
| US-China trade truce expiration | January 10, 2027 | Whether chip cooperation survives |
| Huawei custom HBM ISSCC paper | February 2027 | Technical viability of 4096-DQ design |
| Ascend 960PR launch | Q3 2027 | Training hardware competitiveness |
| Customer-sourced HBM model | Ongoing 2027 | How desperate the memory shortage gets |

The political dimension adds another layer of uncertainty. The US-China trade truce expires on January 10, 2027 — barely two weeks away. Xinhua's readout of the recent Trump-Xi dinner suggested both sides agreed to "cooperate in the chip sector," but Congress is pushing in the opposite direction with tighter controls. Whether that cooperation materializes or collapses will determine whether Nvidia's halt is a temporary pause or a permanent exit.

## Social Voices

> **@硅谷观察员 on Zhihu:**
> 英伟达这是被两党议员逼的，自己不主动停，国会就要立法禁了。与其被动等死不如主动断供，还能落个"配合调查"的好名声。
> *"Nvidia did this because it was cornered by bipartisan senators. If it didn't stop voluntarily, Congress would have legislated a ban. Better to cut supply proactively and get credit for 'cooperating with the investigation.'"*

> **@GPU矿工001 on Twitter/X:**
> $35B in cancelled orders for Chinese tech giants. That's more than most countries' entire annual AI infrastructure budget. The compliance chip era is officially over. What comes next will be chaotic.
> *Independent analysis of the Nvidia halt's financial impact*

> **@技术宅不宅 on Weibo:**
> 华为说要出货200万块AI芯片，但国产HBM只能撑80万块。剩下的120万块用啥？LPDDR5跑推理还行，训练大模型就是笑话。这个缺口比想象中大得多。
> *"Huawei says it wants to ship 2 million AI chips, but domestic HBM only supports 800K. What about the other 1.2 million? LPDDR5 works for inference but is a joke for training. This gap is much bigger than people realize."*

> **@ByteBender on GitHub:**
> As someone who ports models between CUDA and Ascend, the hardware gap is closing fast but the software gap is still massive. CANN has improved a lot in 2 years but CUDA's 15-year head start doesn't disappear because of export controls. We need 3-5 more years of tool-chain maturation.
> *Developer perspective on the ecosystem transition challenge*

> **@半导体老兵 on Douban:**
> 别忘了长江存储(YMTC)也在做HBM相关研发。CXMT良率40%是现在的数字，2027年中可能会到60%。国产替代的速度总是比外媒预测的快。
> *"Don't forget YMTC is also doing HBM-related R&D. CXMT's 40% yield is the current number; by mid-2027 it could reach 60%. Domestic substitution always happens faster than foreign media predicts."*

> **@CathyAILab on Xiaohongshu:**
> 我们实验室刚收到华为的邮件，说960DT的货期要提前到明年Q1，但是HBM要自己想办法。这是什么魔幻操作😂 感觉回到了计划经济时代
> *"Our lab just received an email from Huawei saying the 960DT delivery is being moved up to Q1 next year, but we need to source our own HBM. What kind of surreal arrangement is this 😂 Feels like we've gone back to the planned economy era."*

---

The great Silicon swap is not a clean transfer of power. It's a messy, painful transition in which both sides lose something. Nvidia loses its most explosive growth market and faces a potential existential question about its China strategy. Chinese AI companies lose access to the hardware ecosystem they've built their infrastructure around. And Huawei inherits an opportunity wrapped inside a memory shortage that could cap its ambitions at 40% of its target.

But if history is any guide, necessity breeds innovation. The same export controls that were designed to slow China's AI progress have now eliminated the last reason for Chinese developers to stay in Nvidia's ecosystem. The compliance chips were a bridge — imperfect but functional. Now that bridge is gone. What gets built in its place will define the next decade of AI competition.

---

*Related articles:*
- [Nvidia's $35 Billion China Freeze: How Export Controls Backfired](/blog/nvidia-35-billion-freeze-china-cloud-pivot-2026/)
- [Huawei Ascend 950 Supernode: China's Answer to Nvidia's Blackwell](/blog/huawei-ascend-950-supernode-deepseek-nvidia-export-controls-2026/)
- [China's Counterstrike: The Chip Law and Rare Earth Arsenal](/blog/china-counterstrike-chip-law-rare-earth-arsenal-2026/)
- [The US-China Chip War: December Escalation](/blog/us-china-chip-war-december-escalation-huang-testimony-2026/)
