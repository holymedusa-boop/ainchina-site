---
title: "One Million Chips Later: How Huawei's Ascend Went from Sanctioned to China's AI Backbone"
date: "2026-12-16"
author: "AIinChina"
meta_title: "Huawei Ascend Ships 1 Million, Targets 10x Growth — The Chip Sanctions Couldn't Kill"
description: "Huawei's Ascend AI chip shipments surpassed 1 million in 2026 with revenue topping 1 trillion yuan. We trace the seven-year journey from Entity List to AI dominance — and whether 10x growth is achievable."
image: "https://images.unsplash.com/photo-1518770660439-4636190af475?w=1200&q=80"
tags: ["China AI", "Huawei Ascend", "AI Chips", "Semiconductor", "Export Controls", "SMIC", "HBM", "DeepSeek", "AI Infrastructure"]
---

On December 11, 2026, Huawei's rotating chairman Eric Xu Zhijun stood before the company's global core supply partners and delivered a set of numbers that would have been unthinkable seven years ago. Ascend AI computing product shipments had surpassed **one million units** in 2026 — beating Huawei's own internal forecast. Annual revenue was on track to exceed **one trillion yuan** (~$150 billion) for the first time in company history. And Xu projected Ascend shipments would grow **tenfold over the next five years**, with new chip generations arriving nearly every year and computing power doubling each time.

The venue mattered as much as the numbers. This was not a product launch or an investor call. It was a supplier conference — Huawei speaking directly to the partners who fabricate, package, assemble, and supply the components that make Ascend possible. Xu's message to them was blunt: **supply is the only constraint**. Demand is not a problem. Build more capacity, find domestic alternatives, and prepare for a decade of explosive growth.

The subtext was equally clear. The US export controls that were designed to sever Huawei from advanced semiconductors have, seven years later, produced the opposite outcome: a domestic Chinese AI chip industry with genuine volume, a public multi-year roadmap, and an ecosystem of suppliers racing to keep up.

This is the story of how that happened — and what the tenfold projection actually requires.

---

## The Present Moment: A Trillion-Yuan Company Built on Chips Washington Tried to Ban

The headline figures from Xu's speech are best understood as a snapshot of a much longer trajectory:

| Metric | Figure | Context |
|--------|--------|---------|
| Ascend AI chip shipments (2026) | 1,000,000+ units | Beat internal forecast; ~5x 2024 volume |
| Huawei total revenue (2026E) | >1 trillion yuan (~$150B) | First time in history; surpasses 2020 peak |
| Projected Ascend growth (5 years) | 10x | Would mean ~10M units annually by 2031 |
| New chip generation cadence | ~1 per year | Each generation targets 2x compute |
| Primary constraint named by Xu | Insufficient supply | Not demand, not technology — manufacturing capacity |
| Memory price warning | 2 years of difficulty | Rising memory costs may affect consumer devices |

Xu was characteristically direct about the challenges. China's semiconductor manufacturing technology "will lag behind world leaders for a considerable period of time" due to restrictions on advanced processes, equipment, and materials. But he framed this as a solvable engineering problem: progress would come through innovation in architecture, materials, and design — the same playbook Huawei has been running since 2019.

He also warned that sharply rising memory prices could create "temporary difficulties" for Huawei's consumer devices over the next two years — an acknowledgment that the global memory crunch, driven in part by AI demand itself, touches every product line.

---

## Phase 1: Origins (2018–2019) — Building a Chip Before the World Notices

Huawei announced the Ascend chip family in October 2018, a full seven months before the US Entity List designation that would define the company's next decade. The original Ascend 310 was a low-power inference chip for edge devices. The Ascend 910, launched in August 2019, was the data-center training chip: 256 teraflops at FP16 within a 310-watt envelope — at the time, the world's most powerful AI processor by raw compute density.

Three months before the 910's launch, in May 2019, the US Department of Commerce added Huawei to the Entity List. The initial impact was manageable — Huawei had stockpiled chips and could still access TSMC's foundries for chips not designed with US-origin technology above de minimis thresholds. But the writing was on the wall.

In 2020, the US tightened the rules to cover any chip made with US technology, cutting Huawei off from TSMC entirely. HiSilicon, Huawei's chip design subsidiary, had been one of TSMC's most advanced customers. Overnight, it became a design house with no factory.

Huawei's 2020 revenue hit a record 891 billion yuan. Then the floor dropped out.

---

## Phase 2: The Freefall (2021–2022) — When the Stockpile Ran Out

The sanctions didn't hurt immediately because Huawei had prepared. But stockpiles are finite.

| Year | Huawei Revenue | YoY Change | Key Event |
|------|---------------|------------|-----------|
| 2020 | 891B yuan | +3.8% | Record year; TSMC cutoff takes effect |
| 2021 | 637B yuan | -28.6% | Smartphone collapse; chip stockpile depleting |
| 2022 | 642B yuan | +0.9% | Revenue stabilizes at lower base |
| 2023 | 704B yuan | +9.6% | Mate 60 launch signals Kirin return |
| 2024 | 860B yuan | +22.1% | Consumer recovery; Ascend ramp begins |
| 2025 | 881B yuan | +2.4% | Approaching 2020 peak |
| 2026E | >1,000B yuan | +13.5% | First trillion-yuan year; Ascend passes 1M units |

The revenue collapse of 2021 was driven primarily by smartphones — HiSilicon's Kirin chips powered some of the world's best-selling phones, and with no foundry, Huawei's handset business cratered. But inside the company, a different project was consuming resources: the Ascend roadmap had to survive without TSMC, without Samsung, and without access to the global semiconductor supply chain for anything involving US-origin technology.

The answer was SMIC. Using DUV lithography — the older, multi-patterning approach that ASML's EUV machines would have made far more efficient — SMIC began producing chips at 7nm-class nodes. The yields were terrible by industry standards: early Ascend 910B production runs reportedly yielded around 20%, meaning four out of every five fabricated dies were discarded. Global leaders achieve 60% or better for large AI chips.

But Huawei shipped anyway. Volume compensated for yield. And every generation brought incremental improvements in yield, packaging, and system design.

---

## Phase 3: Acceleration (2023–2026) — From Workaround to Workhorse

Three developments turned Ascend from a sanctioned fallback into China's primary AI compute platform.

**First: production scaling.** The 910B shipped approximately 200,000 units in 2024. The 910C — a dual-die design that effectively doubles compute per package using SMIC's N+2 process — reached roughly 600,000 units in 2026, with total Ascend die production across all models approaching 1.6 million. Yields on the 910C reportedly improved from 20% to 40% between 2024 and 2025.

**Second: system-level compensation.** Because each individual Ascend chip trails NVIDIA's best, Huawei competes at the cluster level. The CloudMatrix 384 links 384 Ascend 910C chips through a proprietary high-speed bus. The Atlas 950 SuperPoD scales to 8,192 Ascend 950DT chips in 160 cabinets, planned for Q4 2026. The Atlas 960 SuperPoD, coming in 2027, targets 15,488 chips — more than double the largest NVIDIA NVL144 configuration.

| System | Chip Generation | Max Chips | Timeline | Comparable NVIDIA System |
|--------|----------------|-----------|----------|--------------------------|
| Atlas 900 A3 / CloudMatrix 384 | Ascend 910C | 384 | Commercial (2025) | DGX H100 SuperPOD |
| Atlas 950 SuperPoD | Ascend 950DT | 8,192 | Q4 2026 | Vera Rubin NVL144 |
| Atlas 960 SuperPoD | Ascend 960 | 15,488 | 2027 | Future NVL-series |
| Future SuperCluster | Ascend 970+ | 500,000+ | 2028+ | Nothing comparable announced |

Huawei claims the Atlas 950 SuperPoD offers 6.7x more compute than NVIDIA's forthcoming Vera Rubin NVL144 rack — a claim that depends heavily on how you count, but one that reflects the company's strategy: if you can't win per-chip, win per-cluster.

**Third: the 950 series and self-developed HBM.** The Ascend 950PR, launched in March 2026, was a genuine architectural leap: 1 PFLOP at FP8, 2 PFLOPS at FP4, with 112 GB of Huawei's self-developed HiBL high-bandwidth memory delivering 1.4 TB/s bandwidth. Huawei claims it outperforms NVIDIA's H20 by 2.87x on compute throughput — and it is the only Chinese AI chip to support FP4 precision inference. The 950DT variant, arriving Q4 2026, doubles memory density to 144 GB with 4 TB/s bandwidth.

The HBM breakthrough deserves emphasis. High-bandwidth memory has been the single tightest bottleneck in China's AI chip supply chain. Samsung, SK Hynix, and Micron — the three companies that produce virtually all HBM — face US restrictions on supplying advanced memory to Huawei. Huawei's solution was to build its own, and the 950 series is the first to ship with in-house HBM.

| Generation | Launch | FP8 Compute | HBM | HBM Bandwidth | Key Advance |
|------------|--------|-------------|-----|---------------|-------------|
| Ascend 910 (2019) | 2019 | — | Stockpiled | — | Initial training chip |
| Ascend 910B | 2023 | — | External HBM2e | ~1.2 TB/s | Domestic SMIC production |
| Ascend 910C | 2025 | 800 TFLOPS | 128 GB HBM2e | 3.2 TB/s | Dual-die packaging, 2x compute |
| Ascend 950PR | Q1 2026 | 1 PFLOP | 112 GB HiBL 1.0 | 1.4-1.6 TB/s | Self-developed HBM, FP4 support |
| Ascend 950DT | Q4 2026 | 1 PFLOP | 144 GB HiZQ 2.0 | 4 TB/s | Training-optimized, 2 TB/s interconnect |
| Ascend 960 | Q4 2027 | ~2 PFLOPS (target) | 2x 950 capacity | 2x 950 | Atlas 960 SuperPoD: 15,488 chips |
| Ascend 970 | Q4 2028 | 4 PFLOPS (target) | TBD | TBD | FP4 8 PFLOPS target |

The software ecosystem kept pace. Huawei's CANN (Compute Architecture for Neural Networks) — the Ascend equivalent of NVIDIA's CUDA — was fully open-sourced in August 2025. DeepSeek's DeepInfer inference engine, released under Apache 2.0, supports both NVIDIA's SM100 and Huawei's Ascend 950 hardware. DeepSeek's V4 series runs natively on the full Ascend supernode lineup. When China's most important AI lab builds its production inference stack on your chips, the ecosystem argument starts to close.

---

## Phase 4: What's Next (2027–2031) — The Tenfold Question

Xu's tenfold projection — from 1 million to approximately 10 million Ascend units annually within five years — sounds aggressive. But the roadmap to get there is already public:

| Year | Chip | Target | System | Status |
|------|------|--------|--------|--------|
| 2026 | Ascend 950DT | 2x 910C compute | Atlas 950 SuperPoD (8,192 chips) | Q4 2026 launch |
| 2027 | Ascend 960 | 2x 950 compute, memory, bandwidth | Atlas 960 SuperPoD (15,488 chips) | Q4 2027 planned |
| 2028 | Ascend 970 | FP8 4 PFLOPS, FP4 8 PFLOPS | Next-gen SuperPoD | Q4 2028 planned |
| 2029 | Ascend 980 | TBD | TBD | Roadmap extended |
| 2030 | Ascend 990 | First with LogicFolding | TBD | Long-term target |

LogicFolding — Huawei's term for its proprietary 3D chip-stacking process — is the long-term equalizer. Huawei reports that LogicFolding applied to its 2026 Kirin smartphone chip achieved a 54% increase in transistor density, 41% power reduction, and 13% clock speed improvement. The plan is to iterate on phone chips for several generations before applying the process to Ascend, with the 990 in 2030 as the first AI chip to benefit.

Epoch AI's analysis suggests that even with LogicFolding, Huawei will remain three to four years behind NVIDIA in per-chip performance through 2030. Xu himself acknowledged the gap. But per-chip performance has never been the point — per-cluster performance at scale, at a price Chinese customers can pay, is the metric that matters for China's AI sovereignty.

The real bottlenecks are upstream:

- **HBM supply.** CXMT (ChangXin Memory Technologies) is estimated to produce roughly 2 million HBM stacks in 2026 — enough for approximately 250,000 to 300,000 Ascend 910C-class packages. Even with Huawei's self-developed HiBL memory ramping, memory remains the tightest choke point. Xu explicitly urged suppliers to "prepare production capacity and develop domestic alternatives."
- **Advanced packaging.** SMIC posted its first $3 billion quarter in August 2026, with plant utilization at 93.7% — but utilization that high means there is virtually no headroom. More capacity requires more equipment, and EUV lithography remains embargoed.
- **Memory prices.** The global memory shortage — driven by AI's insatiable demand for HBM and high-capacity DDR — is raising component costs across the industry. Xu warned this could affect Huawei's consumer devices for two years, but the same pricing pressure hits data-center economics.

Tenfold growth in Ascend shipments does not require tenfold growth in everything else. If system-level efficiency improves — through better packaging, better interconnects, more compute per chip — the same number of chips can serve exponentially more AI workloads. Huawei's bet is that annual chip generations doubling compute per unit will do more heavy lifting than pure volume expansion.

Whether that bet pays off depends less on Huawei's chip designers than on the suppliers Xu was addressing on December 11.

---

## The Bigger Picture: A Chip Ecosystem Washington Didn't Plan For

The United States set out in 2019 to prevent Huawei from building advanced semiconductors. Seven years later, Huawei has:

- Shipped more than 1 million AI accelerators in a single year
- Built its own HBM memory from scratch
- Created a SuperPoD architecture that competes at the cluster level
- Open-sourced its software stack and attracted DeepSeek, China's most consequential AI lab
- Published a public chip roadmap through 2028 that gives Chinese enterprises planning certainty
- Returned to a trillion-yuan revenue trajectory

None of this was supposed to happen. The export controls were designed to be airtight: no advanced foundry access, no HBM supply, no EDA tools, no EUV lithography. Each restriction was individually effective. But the aggregate effect was to create the world's most motivated semiconductor company — one with unlimited Chinese government support, a captive domestic market of 700 million AI users, and no competing priorities.

Xu's most revealing comment at the supplier conference was not about growth projections or revenue targets. It was his admission that China's chip manufacturing "will trail world leaders for a considerable period." This is not a company declaring victory. It is a company that has learned to operate permanently behind — and has built an entire strategy around compensating for that gap through architecture, packaging, system design, and sheer scale.

The tenfold projection may or may not materialize. But the 1 million units already shipped represent something more important than any forecast: proof that China's domestic AI compute ecosystem has crossed the threshold from survival to scale. The question for the next five years is not whether Huawei can keep making chips. It is whether the rest of the world is prepared for a future where the second-largest AI computing platform runs on silicon that no US company designed, no US factory made, and no US export license touched.

---

## Voices from the Ecosystem

> **@半导体观察 (Semiconductor Observer)** — "一百万颗昇腾芯片是什么概念？2019年华为被制裁的时候，全世界都说中国做不了AI芯片。七年之后，华为不仅做了，还做到了百万量级。供应才是主要瓶颈——这句话说明需求根本不是问题。"
>
> *(Translation: "What does one million Ascend chips mean? When Huawei was sanctioned in 2019, everyone said China couldn't make AI chips. Seven years later, Huawei not only made them but reached million-unit scale. 'Supply is the main constraint' — that means demand is simply not an issue.")*

> **@TechPolicyAnalyst** — "Xu Zhijun admitting China will trail 'for a considerable period' is the most honest thing anyone in this industry has said all year. The question is whether architecture innovation can outrun process disadvantage. So far, the answer is: partially yes."

> **@AIInfraEngineer** — "We migrated our inference stack from NVIDIA A100s to Ascend 910Cs last year. The per-chip gap is real. But at the cluster level with CloudMatrix, the economics work. And CANN has improved massively since the open-source release. The ecosystem gap is closing faster than most people outside China realize."

> **@华盛顿芯片观察 (DC Chip Watch)** — "美国的出口管制原本是要阻止华为造芯片。结果是华为学会了在没有美国技术的情况下造芯片。现在他们年产100万颗AI加速器，有自己的HBM，还有公开路线图。这不是管制的失败，这是管制催生了它本来想阻止的东西。"
>
> *(Translation: "US export controls were meant to stop Huawei from making chips. The result: Huawei learned to make chips without US technology. Now they produce 1 million AI accelerators a year, have their own HBM, and a public roadmap. This isn't a failure of controls — it's controls creating the very thing they were designed to prevent.")*

> **@EpochAI_Research** — "Our analysis suggests Huawei remains 3-4 years behind NVIDIA per chip through 2030. But 'behind per chip' and 'behind per system' are different claims. The Atlas 950 SuperPoD's 8,192-chip scale is something NVIDIA hasn't attempted at commercial pricing. System-level competition is where this gets interesting."

> **@供应链老兵 (Supply Chain Veteran)** — "徐直军说'有供应才有地位'，这句话值得所有供应商深思。中芯国际产能利用率93.7%，长鑫HBM产能远远不够。华为要十倍增长，先得有十倍的上游产能。这不是华为一家公司的问题，是整个中国半导体产业链的问题。"
>
> *(Translation: "Xu Zhijun said 'only with supply can you have a strong position' — every supplier should think hard about this. SMIC utilization is at 93.7%, CXMT's HBM capacity is nowhere near enough. For Huawei to grow 10x, upstream capacity must grow 10x first. This isn't one company's problem — it's the entire Chinese semiconductor supply chain's problem.")*

---

## Sources

- [SCMP: Huawei projects tenfold surge in Ascend AI chip shipments](https://www.scmp.com/tech/tech-war/article/3293479/huawei-projects-tenfold-surge-ascend-ai-chip-shipments-despite-us-export), December 12, 2026
- [Moneycontrol: Huawei says Ascend shipments topped 1 million](https://www.moneycontrol.com/news/business/huawei-says-ascend-shipments-topped-1-million-beat-expectations-14102198.html), December 12, 2026
- [Yicai Global: Huawei Expects Ascend AI Chip Shipments to Surge 10-Fold](https://www.yicaiglobal.com/news/huawei-expects-ascend-ai-chip-shipments-to-surge-10-fold-in-next-five-years-rotating-chair-says), December 14, 2026
- [ExplainX: Huawei Ascend Shipments Top 1 Million](https://explainx.ai/blog/huawei-ascend-1-million-shipments-2026-trillion-yuan-december-2026), December 12, 2026
- [Epoch AI: Will Huawei catch up to Nvidia by 2030?](https://epoch.ai/publications/huaweis-roadmap-to-2031), September 2026
- [VLSI Korea: Huawei Ascend 310-970 — Offsetting Process Limits with SuperPoD](https://www.vlsi.kr/en/huawei-ascend-310-970-superpod-strategy-en/), August 2026
- [DataCenterDynamics: Huawei announces annual Ascend release cadence](https://www.datacenterdynamics.com/en/news/huawei-announces-annual-release-cadence-for-three-new-ascend-ai-chips-unveils-supernode-offering-company-says-will-outperform-nvidias-nvl144/), September 2025
- [Startup Fortune: China Telecom AI agents tenfold compute demand](https://startupfortune.com/china-telecom-says-ai-agents-will-drive-a-tenfold-jump-in-compute-demand/), September 2026
