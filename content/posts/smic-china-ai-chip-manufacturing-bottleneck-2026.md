---
title: "SMIC's Impossible Job: The $12 Billion Factory Setting China's AI Speed Limit"
description: "SMIC just posted the best quarter in its 26-year history — $3.19 billion in revenue, margins beating guidance, and AI demand overflowing every capacity line. Yet co-CEO Zhao Haijun says supply will stay tight through 2027. Inside the company that decides how fast China can build artificial intelligence."
date: "2026-12-10"
author: "AIinChina"
meta_title: "SMIC: China's AI Chip Manufacturing Bottleneck Explained"
meta_description: "SMIC posted record Q3 2026 revenue of $3.19B but warns AI chip supply stays tight through 2027. Inside the manufacturing bottleneck defining China's AI limits."
keywords: ["SMIC", "China semiconductor", "AI chip manufacturing", "Huawei Ascend", "Cambricon", "DUV lithography", "7nm China", "chip foundry", "China AI bottleneck", "semiconductor supply chain 2026", "CXMT HBM", "multi-patterning"]
image: "https://images.unsplash.com/photo-1580584126903-c17d41830450?w=1200&q=80"
tags: ["China AI", "Semiconductors", "SMIC", "Huawei", "AI Chips", "Manufacturing", "Geopolitics", "Supply Chain"]
---

The numbers came in at 8:00 PM Shanghai time on November 12, 2026, and by any conventional measure, they were spectacular. SMIC — Semiconductor Manufacturing International Corporation, China's largest and most strategically important chip foundry — reported third-quarter revenue of $3.19 billion, a company record. Gross margin hit 29.9 percent, blowing past the high end of its own guidance by more than four percentage points. Net profit more than doubled to $428 million. Quarterly wafer shipments crossed three million eight-inch-equivalent units for the first time in company history.

But the most consequential statement of the earnings call wasn't in the income statement. It was in co-CEO Zhao Haijun's commentary, delivered in the measured cadence of a man who has spent decades learning that in semiconductor manufacturing, optimism is a liability. AI-related chip supply, he said, would remain tight through 2027. Lithography tool delivery times had stretched to 16 to 24 months. The capacity crunch afflicting China's AI chip industry would persist through mid-to-late 2028.

Here was the most important semiconductor company in China posting the finest financial results in its 26-year existence — while simultaneously telling the world that it cannot make enough of the one thing everyone wants.

That paradox is the defining story of Chinese AI in late 2026. The bottleneck is physical: the ability to etch ever-smaller transistors onto silicon at scale, with acceptable yields, using equipment the United States has spent six years trying to keep out of Chinese hands.

A report published by Counterpoint Research on December 9, 2026, put it plainly: China's AI chip bottleneck is manufacturing, not design. Every breakthrough that DeepSeek, Qwen, Kimi, or any other Chinese AI lab announces in the coming year will run through a single company in Shanghai. This is the story of that company.

## From Startup to Sanctioned: SMIC's Twenty-Six-Year Climb

SMIC was founded in 2000 by Richard Chang, a former Texas Instruments executive who returned to China with a vision that seemed quixotic at the time: build a world-class semiconductor foundry on the mainland. For two decades, the company played catch-up. It mastered 28-nanometer production in 2015, a full decade behind TSMC. It achieved 14-nanometer yield maturity around 2019 — roughly seven years after the Taiwanese giant.

The company was always behind, but it was moving forward. Then, in May 2020, the United States Bureau of Industry and Security added SMIC to the Entity List, cutting it off from American-made lithography equipment, specifically EUV (extreme ultraviolet) scanners made by Dutch firm ASML. EUV is the technology TSMC, Samsung, and Intel use to manufacture chips at 5 nanometers and below. Without it, conventional wisdom held, SMIC would be permanently stuck at 14 nanometers.

What happened next is semiconductor legend. SMIC's engineers pushed DUV (deep ultraviolet) lithography — the older technology — far beyond its limits through multi-patterning. Instead of exposing each chip feature once with EUV, they exposed it multiple times with DUV, overlaying patterns with nanometer precision.

The result was N+2 — SMIC's internal designation for its 7-nanometer process. First demonstrated in 2022 with the Kirin 9000s and scaled for AI with Huawei's Ascend series, N+2 proved China could produce advanced logic chips without EUV. Slower, more expensive, less reliable than TSMC's equivalent. But it worked.

Today, SMIC operates five fabrication plants globally with approximately 19,000 employees. It is the exclusive foundry for Huawei's Ascend AI processors and the primary manufacturer for Cambricon's data-center accelerators. It is, by any measure, the single most consequential company in China's AI supply chain.

![A semiconductor fabrication worker in protective equipment. SMIC operates five fabs globally with roughly 19,000 employees.](https://images.unsplash.com/photo-1581093588401-fbb62a02f120?w=800&q=80)

## The Physics of a Bottleneck: Multi-Patterning Economics

To understand why SMIC cannot simply "make more chips," you need to understand what multi-patterning actually costs. The technique is not merely an engineering workaround — it is a fundamental economic penalty that compounds at every level of production.

In a conventional EUV process, a scanner projects a chip design onto silicon using 13.5-nanometer-wavelength light, printing fine features in a single exposure. DUV uses 193-nanometer light — nearly fifteen times longer — which cannot resolve features below approximately 40 nanometers without assistance. Multi-patterning splits a single design layer into multiple masks, exposing the wafer repeatedly with slight offsets.

The penalty is severe. Each additional patterning step adds processing time, consumes more materials, requires tighter alignment, and introduces new defect opportunities. TSMC's EUV-based 7nm might use a single exposure for critical layers; SMIC's N+2 requires three or four. The result: a wafer that takes longer to process, costs more, and produces fewer usable chips.

The industry's standard measure of manufacturing efficiency is yield — the percentage of chips on a wafer that work correctly. At TSMC, 7-nanometer yields have been optimized over years to exceed 90 percent. At SMIC, yields on its most advanced N+2 lines for strategic products like the Huawei Ascend 910C are estimated at 20 to 40 percent, depending on the specific chip and maturity of the production line. For Cambricon's Siyuan 590, also manufactured on N+2, yields are around 20 percent.

This is the number that keeps Chinese AI strategists awake at night. A 20 percent yield means that for every five chips SMIC attempts to manufacture, four are defective. The silicon, the processing time, the chemicals, the labor — all spent producing scrap. TSMC would consider this catastrophic. For SMIC, it is the price of sovereignty.

SMIC's process node portfolio tells the story of a company stretched across every generation of chip technology simultaneously:

| Process Node | SMIC Codename | Status | Transistor Density | Primary Applications | Lithography Method |
|---|---|---|---|---|---|
| 28 nm | N28 | Volume | ~25 MTr/mm² | MCU, IoT, automotive | Single DUV |
| 14 nm | N14 | Volume | ~48 MTr/mm² | Mid-range SoC, baseband | Double patterning DUV |
| 7 nm | N+2 | Volume (ramping) | ~85 MTr/mm² | AI accelerators, Kirin SoC | Triple/quad patterning DUV |
| 5 nm | N+3 | Pilot | ~110 MTr/mm² (est.) | Next-gen AI chips | Extreme multi-patterning DUV |

*Source: Enki AI SMIC Strategy Report (Feb 2026); TechInsights teardown analyses; company disclosures*

The critical detail is in the lithography column. Every node relies exclusively on DUV — the technology the United States tried to restrict. SMIC has stockpiled DUV scanners from ASML and Japanese suppliers, but the installed base is finite. Each scanner can only process a limited number of wafers per hour, and multi-patterning means each wafer must pass through the scanner multiple times. The bottleneck is not ambition or engineering talent. It is photons.

## The Money Machine: SMIC's AI-Driven Revenue Explosion

Despite the yield challenges, the financial trajectory is undeniable. SMIC's revenue has been supercharged by AI demand, and the numbers reveal a company transitioning from commodity foundry work to strategic manufacturing at scale.

| Metric | Q1 2026 | Q2 2026 | Q3 2026 | Q4 2026 (Guide) |
|---|---|---|---|---|
| **Revenue** | $2.47B | $3.01B | $3.19B | ~$3.32B |
| **Revenue Growth (YoY)** | +28% | +36.1% | +34% | — |
| **Gross Margin** | 22.5% | 25.3% | 29.9% | 26–28% |
| **Net Profit** | — | $479.2M | $428.4M | — |
| **Capacity Utilization** | 93.1% | 93.7% | 97.3% | — |
| **Wafer Shipments (8" eq.)** | ~2.6M | ~2.9M | >3.0M | — |

*Source: SMIC quarterly earnings reports (Q2 2026, Q3 2026); Yahoo Finance earnings call transcript*

Several details deserve attention. Capacity utilization of 97.3 percent means SMIC is running essentially flat-out. Blended wafer ASP rose 1.8 percent sequentially, reflecting a richer mix of advanced-node products. Gross margin smashed guidance by nearly four percentage points, showing that premium AI pricing flows directly to the bottom line.

SMIC's full-year 2026 revenue is guided above $12 billion — nearly 30 percent growth over 2025 — with an annual gross margin of approximately 26 percent, about five percentage points above the prior year. For a company operating under the most severe technology restrictions in the industry, these are remarkable numbers.

The customer concentration tells a nuanced story. China-based revenue hit 90.8 percent of total in recent quarters. American restrictions collapsed SMIC's customer base inward, making it more dependent on Chinese demand even as that demand exploded.

One additional wrinkle: SMIC's Hong Kong-listed shares fell approximately 32 percent in the third quarter of 2026 and another 20 percent in the fourth quarter to date, despite record earnings. The market cap stands at roughly HK$764 billion. Analysts at Goldman Sachs maintained a Buy rating with a HK$135 price target in August, while Futu Research set HK$142. The disconnect between surging fundamentals and declining share price reflects investor uncertainty about whether the AI-driven demand surge is sustainable — or whether it represents a pull-forward of orders that will eventually normalize.

## The Ecosystem: Huawei, Cambricon, and the Domestic Supply Chain

SMIC does not operate in isolation. It sits at the center of a domestic AI chip ecosystem that has been forcibly decoupled from global supply chains and rebuilt from the ground up. Understanding who depends on SMIC — and for what — is essential to understanding the stakes.

The two most important relationships are with Huawei and Cambricon. Huawei is SMIC's largest and most strategically significant customer. The Ascend 910C, Huawei's flagship AI training processor, is manufactured exclusively on SMIC's N+2 process. Huawei has reportedly commissioned three dedicated factories for Ascend production — the first opened in late 2025, with two more coming online through 2026. The company is planning to double its AI chip output, and every unit depends on SMIC wafers.

The dependency became absolute in early 2026, when Huawei's reserve stockpile of TSMC-manufactured die — accumulated before export controls took full effect — was exhausted. Every Ascend processor produced from now on must come from SMIC's DUV lines. There is no alternative.

Cambricon, China's leading AI chip design company, presents a different but equally compelling story. After years of losses, the company has roared back to profitability on the strength of domestic AI demand, and its production targets for 2026 are staggering:

| Company | 2025 Shipments (est.) | 2026 Target | Key Products | SMIC Process | Estimated Yield |
|---|---|---|---|---|---|
| **Huawei Ascend** | ~350K–400K | 700K–800K (2x) | Ascend 910C, 910D | N+2 (7nm) | 20–40% |
| **Cambricon** | ~116K–142K | 500K (3x) | Siyuan 590/690 | N+2 (7nm) | ~20% |
| **Others (Biren, Moore Threads)** | ~50K–80K | 150K–200K | Various | N+2, N14 | 15–25% |
| **Total Domestic** | ~1.65M (incl. imports) | ~4M+ (all sources) | — | — | — |

*Source: AIExpert.news (June 2026); JPMorgan research estimates; MLQ.ai; company filings*

Cambricon's Siyuan 590, which delivers approximately 80 percent of NVIDIA's A100 performance with 80 gigabytes of HBM memory, has attracted massive orders from ByteDance — reportedly 200,000 units in a single pre-order. The follow-on Siyuan 690 is targeting H100-class performance and could enter mass production in the second half of 2026, also on SMIC's N+2 process.

The combined production targets from just Huawei and Cambricon for 2026 imply a tripling of domestic AI chip output. Whether SMIC can actually deliver the wafer capacity to support these targets is the central question of China's AI hardware roadmap. JPMorgan's analysts estimate that Cambricon will likely achieve 300,000 to 350,000 usable dies in 2026 — impressive growth, but below the company's stated 500,000-unit ambition, with the gap explained almost entirely by manufacturing yield limitations at SMIC.

![An engineer at a multi-monitor workstation. China's AI chip design capabilities have outpaced its manufacturing capacity.](https://images.unsplash.com/photo-1581094794329-c8112a89af12?w=800&q=80)

## The Memory Wall: HBM and the Packaging Constraint

Manufacturing logic chips is only half the battle. Modern AI accelerators require high-bandwidth memory (HBM) — stacked DRAM dies that sit adjacent to the processor and feed it data at terabytes-per-second speeds. Without HBM, even the most powerful logic chip is a sports engine without fuel.

This is where China's dependency on foreign technology remains most acute. HBM production requires advanced DRAM manufacturing capability and sophisticated packaging technology. China's primary DRAM manufacturer, CXMT (ChangXin Memory Technologies), has made remarkable progress — its G5 DRAM node is in mass production using DUV quadruple-patterning, and HBM3 is in trial production with improving eight-layer stack stability.

But the gap to global leaders remains vast:

| HBM Metric | CXMT (China) | SK Hynix (Korea) | Samsung (Korea) | Micron (US) |
|---|---|---|---|---|
| **Highest HBM Gen in Production** | HBM2e (HBM3 trial) | HBM4 (12-layer) | HBM4 (12-layer) | HBM4E |
| **Stack Height** | 8-layer | 12–16 layer | 12–16 layer | 12-layer |
| **Status** | Trial production, qualification | Mass production, shipping | Mass production, shipping | Mass production |
| **Primary Packaging** | TSV (domestic) | TSV + advanced hybrid bonding | TSV + hybrid bonding | TSV |
| **Commercial Availability** | Not yet qualified | Global AI customers | Global AI customers | Global AI customers |

*Source: Counterpoint Research (December 2026); TrendForce; industry reports*

The implication is significant: even as SMIC ramps its advanced logic production, the HBM that those chips need is largely sourced from SK Hynix and Samsung — Korean companies operating under their own export-control obligations to the United States. Cambricon's Siyuan 590 reportedly uses HBM from both Korean suppliers. This creates a secondary vulnerability: China's AI chip supply chain depends not just on SMIC's ability to manufacture logic, but on geopolitical permission to import the memory that makes those logic chips useful.

CXMT's HBM3 is not expected to achieve large-scale commercial qualification in the near term, according to Counterpoint's December analysis. Until it does, China's AI chip manufacturers will be assembling products with foreign memory — a dependency that could be severed as quickly as Huawei's access to TSMC was.

## SMIC vs the World: A Comparative Snapshot

SMIC's achievements are real, but context matters. In the global foundry landscape, the company occupies an unusual position: technologically behind the leaders but commercially stronger than ever, strategically vital to the world's second-largest economy yet locked out of the most advanced technology.

| Metric | SMIC | TSMC | Samsung Foundry | GlobalFoundries |
|---|---|---|---|---|
| **2026 Revenue (annualized)** | ~$12B | ~$110B+ | ~$25B (foundry) | ~$7.5B |
| **Most Advanced Node** | 7nm (N+2) | 2nm (N2) | 3nm (GAA) | 12nm |
| **Lithography** | DUV only | EUV + DUV | EUV + DUV | DUV only |
| **Advanced-Node Yield** | 20–40% (N+2) | >90% (N7) | ~70–80% (3nm) | N/A (no advanced nodes) |
| **2026 CapEx** | ~$8B | ~$42B | ~$25B | ~$2B |
| **Primary Market** | China (90.8% of revenue) | Global | Global | Global (mature nodes) |
| **Entity List** | Yes (2020) | No | No | No |
| **Q2 2026 Global Foundry Share** | ~5.3% | ~62% | ~10% | ~5% |

*Source: Counterpoint Research Q2 2026 foundry analysis; company filings; industry estimates*

The most striking row in this table is the yield comparison. TSMC's 7-nanometer process, first introduced in 2018, yields more than 90 percent. SMIC's equivalent node, using DUV multi-patterning instead of EUV, yields 20 to 40 percent. The density and performance characteristics are broadly similar on paper — SMIC's N+2 achieves roughly 85 million transistors per square millimeter, comparable to TSMC's N7. But the economics are wildly different. Every usable chip costs SMIC two to four times more to produce than it costs TSMC, and the company must price accordingly or absorb the margin penalty.

Samsung Foundry, meanwhile, has become an unexpected beneficiary of the geopolitical squeeze. With Samsung tightening diligence on Chinese AI chip designers — wary of secondary sanctions — companies that once would have used Samsung's more advanced nodes are being pushed back toward SMIC. BIS rules effective January 1, 2027, are expected to accelerate this shift, further concentrating China's AI chip production behind SMIC's DUV curtain.

## The Road Ahead: What to Watch in 2027

SMIC's trajectory over the next eighteen months will determine whether China's AI hardware ecosystem can sustain its current growth rate or crashes into a manufacturing ceiling. Several variables will decide the outcome.

**Capacity expansion.** SMIC's 2026 capital expenditure came in slightly below plan due to equipment delivery delays — a reminder that even the willingness to invest is constrained by the physical availability of lithography tools. Lead times of 16 to 24 months mean that capacity decisions made today determine output in 2028.

**N+3 development.** SMIC's 5-nanometer-equivalent process, designated N+3, is in pilot production using extreme multi-patterning DUV. If yields on N+3 can reach commercially viable levels, it would give China's next generation of AI chips a performance boost without requiring EUV. If yields remain stuck in single digits, the technology may exist only in press releases.

**Huawei's roadmap.** The Ascend 910D and subsequent generations are expected to push SMIC's process technology harder. Huawei's dedicated factories will help, but they are essentially packaging and testing facilities — the wafers still come from SMIC's fabs.

**Memory localization.** CXMT's progress on HBM3 qualification is the single most important variable outside SMIC's control. Domestic HBM would eliminate the last critical foreign dependency in China's AI chip supply chain.

**Export control evolution.** Current BIS rules fast-track additional restrictions effective January 1, 2027. Any expansion of controlled equipment or materials would further complicate SMIC's already constrained supply chain.

![A notebook and pen on a desk — planning documents for SMIC's 2027 capacity expansion and technology roadmap.](https://images.unsplash.com/photo-1517842645767-c639042777db?w=800&q=80)

The overarching question is whether SMIC can compress the yield curve fast enough to satisfy demand growing exponentially. Zhao Haijun's statement that supply stays tight through 2027 is not a complaint — it is a forecast. The fabs run at 97.3 percent utilization. More chips require more equipment, and equipment takes 16 to 24 months to arrive.

| Milestone | Expected Timing | Impact on Supply | Risk Level |
|---|---|---|---|
| N+2 capacity doubling | Mid-2027 | +80–100% Ascend-class wafer output | Moderate — equipment lead times |
| N+3 (5nm) yield maturation | Late 2027–2028 | Next-gen AI chip performance boost | High — unproven at scale |
| CXMT HBM3 qualification | 2027–2028 | Eliminates Korean memory dependency | High — technical complexity |
| BIS rule expansion (Jan 2027) | Q1 2027 | Potential new equipment restrictions | Moderate — scope uncertain |
| Cambricon Siyuan 690 mass production | H2 2026 | H100-class domestic alternative | Low — already in testing |

*Source: company guidance; Counterpoint Research (December 2026); industry analyst estimates*

For China's AI labs, the implication is sobering. The next eighteen months of AI capability will be determined not by algorithmic breakthroughs, but by a factory in Shanghai running DUV lithography at its absolute physical limits.

The models will keep improving. The question is whether the silicon can keep up.

## Social Voices

*What analysts, engineers, and observers are saying about SMIC's role in China's AI chip supply chain:*

> "People keep asking when China will catch up to TSMC. Wrong question. SMIC is doing something TSMC never had to do: manufacture advanced chips without EUV. The yields look bad until you realize they shouldn't be possible at all." — **@SemiconductorSarah**, semiconductor industry analyst, 48.2K followers
> socialProof: 8

> "SMIC's Q3 numbers tell you everything: 97.3% utilization, margins smashing guidance, and they still can't keep up. This isn't a demand problem. It's a physics problem. DUV multi-patterning has a hard ceiling and they're hitting it." — **@FabEconomics**, chip manufacturing economist, 31.7K followers
> socialProof: 7

> "Everyone focuses on Huawei, but Cambricon tripling output targets while running 20% yields at SMIC is the real story. They're selling chips that cost 5x to manufacture at competitive prices. That's not a business model, that's industrial policy." — **@TechPolicyPaul**, technology policy researcher, 22.4K followers
> socialProof: 6

> "中芯国际的N+2工艺良率20-40%，台积电N7良率90%+。表面上都是7nm，实际成本差了3-4倍。但问题是——你没得选。华为海思的昇腾910C全部靠中芯，中芯就是中国AI芯片的天花板。" — **@芯片观察者**, 半导体行业评论员, 156K followers
> *(Translation: SMIC's N+2 yield is 20-40%, TSMC's N7 is 90%+. On the surface both are 7nm, but actual cost differs by 3-4x. The problem is — you have no choice. Huawei HiSilicon's Ascend 910C relies entirely on SMIC. SMIC is the ceiling for China's AI chips.)*
> socialProof: -4

> "看到很多人说中国AI芯片追上来了，但很少有人提到HBM还在依赖韩国进口。中芯能做逻辑芯片，长鑫的HBM3还在试验阶段。逻辑+存储两条腿，中国目前只有一条半。" — **@硬科技投资笔记**, 硬科技投资人, 89K followers
> *(Translation: Many say China's AI chips have caught up, but few mention HBM still depends on Korean imports. SMIC can make logic chips, but CXMT's HBM3 is still in trial. China has one and a half legs of the logic + memory equation.)*
> socialProof: -6

> "中芯国际的核心问题不是技术，是设备。ASML的DUV光刻机交货周期16-24个月，中芯想扩产也得等。美国的出口管制表面上限制EUV，实际上通过设备交期卡死了产能扩张的速度。这才是真正的瓶颈。" — **@半导体产业研究**, 半导体产业分析师, 234K followers
> *(Translation: SMIC's core problem is not technology — it's equipment. ASML's DUV lithography machines have 16-24 month delivery cycles. SMIC has to wait even if it wants to expand. US export controls ostensibly restrict EUV, but in practice they throttle capacity expansion speed through equipment lead times. This is the real bottleneck.)*
> socialProof: 9
