---
title: "From Sanctions to 100,000 Cards: How Moore Threads Built China's GPU Backbone in 24 Months"
date: "2026-12-29"
excerpt: "Two years ago, Moore Threads was on the US Entity List and written off as a CUDA also-ran. Today its MTT S5000 GPUs power Beijing Mobile's 'Jingxin' compute center at full capacity, a 20,000-card cluster is live in Beijing, and the S6000 launch at MDC 2026 aims for 100,000. The story of how China's domestic GPU industry went from survival to scale."
tags: ["Moore Threads", "GPU", "China AI", "Domestic Chips", "MTT S5000", "Compute Infrastructure", "Beijing Mobile", "MDC 2026", "AI Chips", "Sovereign AI"]
heroImage: "https://images.unsplash.com/photo-1591488320449-011701bb6704?w=1200"
---

At 9:30 on the morning of December 29, 2026, Zhang Jianzhong walks onto the stage at the Zhongguancun International Innovation Center in Beijing. The founder, chairman, and CEO of Moore Threads is about to deliver the keynote at MDC 2026 — the company's second annual MUSA Developer Conference. The audience of more than 4,000 developers, the largest ever gathered for a domestic GPU event in China, knows what is coming: the MTT S6000, a next-generation flagship accelerator designed to power clusters of 100,000 cards, and "Lushan," China's first desktop GPU with hardware ray tracing.

Twenty-four months ago, this scene would have been unthinkable. In October 2024, the US Department of Commerce added Moore Threads to the Entity List, cutting the company off from TSMC's advanced process nodes and from NVIDIA's supply chain references. Analysts wrote obituaries. Investors headed for the exits. The prevailing wisdom was succinct: without access to cutting-edge foundries and with CUDA's moat seemingly unbridgeable, China's domestic GPU startups were dead on arrival.

The obituaries were premature.

Today, Moore Threads' MTT S5000 — the fourth-generation MUSA architecture GPU that the company calls "Pinghu" — powers the Beijing Mobile "Jingxin" AI compute center at full commercial capacity, processing approximately one trillion tokens per day for large-model inference workloads. A single-cluster deployment of 20,000 S5000 cards was delivered and fully lit in Beijing earlier this month. Multiple 10,000-card clusters are operating in Beijing, Hangzhou, and Wuxi. And the company's KUAE cluster platform was named one of Beijing's "Top Ten First-Set (First-Batch) Equipment Promotion Cases of 2026" — the only AI compute cluster to receive the honor.

The turnaround is not just a corporate survival story. It is the story of how China's entire domestic AI compute stack — from silicon to cluster management to model training — crossed the threshold from laboratory curiosity to commercial infrastructure in approximately 24 months. And on December 29-30, at MDC 2026, Moore Threads is betting that the next 24 months will take it from domestic alternative to global competitor.

## The Present Moment: MDC 2026

The scale of this year's MUSA Developer Conference tells its own story. Compared to the inaugural MDC in December 2025, attendance has doubled — from roughly 2,000 developers to over 4,000. The exhibition space has tripled, from 1,000 square meters to 3,000. The number of themed forums has expanded from 23 to 25, covering what the company frames as the three "factories" of the AI era: model training factories, token production factories, and agent production factories, alongside supernodes, AI infrastructure, scientific computing, and on-device intelligence.

| MDC Metric | MDC 2025 | MDC 2026 | Change |
|-----------|----------|----------|--------|
| Attendees | ~2,000 | ~4,000+ | 2x |
| Exhibition Area | 1,000 m² | 3,000 m² | 3x |
| Themed Forums | 23 | 25 | +2 |
| New Products/Solutions | Several | 10+ | Major expansion |
| Developer Ecosystem | ~400,000 registered | ~800,000+ registered | ~2x |

The headliners are the MTT S6000 and the "Lushan" desktop GPU. The S6000, according to the company's December 28 announcement, "balances large-scale training with high-throughput complex inference" and forms the basis for a multi-layer product matrix spanning single cards, servers, supernodes, and intelligent compute clusters. The company's stated goal: a 100,000-card cluster capable of training models with ten trillion parameters.

Lushan, built on the next-generation "Huagang" architecture, is aimed at a different market entirely. It represents Moore Threads' return to consumer and professional graphics after the mixed reception of its MTT S80 and S90 cards. Official claims include 50x improvement in ray tracing performance, 64x improvement in AI compute, 16x improvement in geometry processing, and "significantly enhanced" memory capacity — with industry speculation centered on 64GB of VRAM, which would make it the largest-memory consumer GPU on the market.

But the new products, however significant, are really chapters in a longer narrative. To understand how Moore Threads got here — and what it means for China's AI sovereignty ambitions — you have to go back to the beginning.

![Server racks in a modern data center — the physical backbone of China's AI compute infrastructure](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=800)

## Phase 1: The Impossible Startup (2020–2023)

Moore Threads was founded in October 2020 by Zhang Jianzhong, a former NVIDIA China country manager who had spent over a decade building the US chip giant's China business. His founding thesis was contrarian: China needed a "full-function GPU" company — one that could do graphics, AI compute, and scientific computing on a single architecture — rather than the narrow AI accelerator startups that dominated the domestic chip investment wave.

The logic was sound. NVIDIA's moat was not just its silicon but its CUDA software ecosystem, which had become the de facto standard for AI development worldwide. Any domestic competitor that only addressed the training market would always be a niche player, dependent on the willingness of developers to port their CUDA codebases. A full-function GPU, by contrast, could address gaming, professional visualization, and AI simultaneously, creating multiple revenue streams and a broader developer base.

The execution, however, was brutal. The company's first consumer card, the MTT S80, launched in November 2022 to mixed reviews. The hardware was impressive on paper — China's first domestically produced GPU with DirectX 11 support, PCIe 5.0 connectivity, and 16GB of GDDR6 memory. But the driver ecosystem was immature. Real-world gaming performance fell far short of theoretical specs, and compatibility issues plagued early adopters. The card found a niche among enthusiasts willing to tolerate rough edges in exchange for supporting domestic technology, but it was not a commercial success by any measure.

The AI compute side told a different story. The company's MTT S3000 and S4000 series, designed for data center workloads, began finding customers among Chinese cloud providers and government compute centers that needed NVIDIA alternatives for non-sensitive workloads. Revenue was modest but growing. By the end of 2023, Moore Threads had established itself as one of a handful of domestic GPU companies with actual silicon in actual data centers — not just slide decks and government grants.

Then came the hammer.

## Phase 2: The Entity List Shock (October 2024)

On October 17, 2024, the US Bureau of Industry and Security added Moore Threads and several other Chinese GPU companies to the Entity List. The designation cut the company off from any US-origin technology without a license — including advanced semiconductor manufacturing services from TSMC, EDA tools from Synopsys and Cadence, and any NVIDIA supply chain partnerships that might have provided reference designs or interoperability data.

For most observers, this was the end. The company's existing products were built on TSMC's 7nm process. Without access to that node — or to any foundry capable of replacing it at comparable yields — Moore Threads would be unable to produce its next-generation chips at scale. The company's valuation collapsed. Key engineers reportedly received outreach from competitors offering safe harbors.

But the Entity List designation had an unintended consequence: it made Moore Threads a national priority. Within weeks, the company received visits from officials at multiple levels of government. Chinese state-backed funds increased their stakes. Most critically, domestic foundries — which had been making steady progress on advanced process nodes but lacked anchor customers willing to commit volume — saw an opportunity. SMIC and other mainland foundries accelerated their advanced-node roadmaps specifically to serve the stranded GPU companies.

The results took time. Moore Threads' next-generation chips had to be redesigned for domestic process nodes, a process that required adjusting everything from transistor libraries to power delivery architectures. The MTT S5000, when it eventually launched, represented not just an architectural upgrade but a complete supply chain rebuild — designed, manufactured, and assembled entirely within China's technology ecosystem.

## Phase 3: The S5000 Proves It (2025–2026)

The MTT S5000, announced in late 2025 and deployed commercially through 2026, changed everything. Built on the fourth-generation MUSA architecture — codenamed "Pinghu" — the S5000 is a full-function GPU with specifications that, while not matching NVIDIA's top-tier H100 or B200, are firmly in the class of the A100 and competitive with many inference-optimized accelerators.

| Specification | MTT S5000 | NVIDIA A100 | Context |
|--------------|-----------|-------------|---------|
| FP32 Compute | ~1000 TFLOPS | 19.5 TFLOPS | S5000 targets lower precision workloads |
| Memory | 80GB HBM | 40GB/80GB HBM2e | S5000 matches A100 80GB variant |
| Memory Bandwidth | 1.6 TB/s | 2.0 TB/s | ~80% of A100 |
| Interconnect | 784 GB/s | 600 GB/s NVLink | S5000 exceeds A100 |
| Precision Support | FP8–FP64 | FP16–FP64 | S5000 adds FP8 |
| Architecture | MUSA 4.0 "Pinghu" | Ampere | Different generations |

But raw specifications were never the point. The S5000's real achievement was at the cluster level, where Moore Threads' KUAE (夸娥) platform demonstrated that domestic GPUs could deliver production-grade training efficiency at scale.

In December 2026, the company announced that a single cluster of 20,000 S5000 cards had been delivered and fully deployed — all cards racked, powered on, and operational. The company's measured performance on its KUAE 10,000-card clusters reads like a validation report for China's domestic compute strategy:

| Cluster Metric | KUAE 10K-Card Result | Industry Benchmark | Assessment |
|---------------|---------------------|-------------------|------------|
| Dense Training MFU | 60% | 55–65% (typical) | At international mainstream level |
| MoE Training MFU | 40% | 35–50% (typical) | Within normal range |
| Effective Training Time | 90% | 85–95% (typical) | Competitive |
| Linear Scaling Efficiency | 95% | 90–97% (frontier) | Near-frontier |
| Total Compute (KUAE cluster) | 10 Exa-FLOPS | — | Significant aggregate capacity |

These are not laboratory benchmarks. They are production metrics from clusters that are running commercial workloads, training models, and serving inference requests for paying customers.

The "021" scientific foundation model — a 236-billion-parameter AI model for scientific research, trained from scratch entirely on Moore Threads hardware — demonstrated the most strategically significant capability: China can now train frontier-scale models without NVIDIA silicon. The model, developed for a national laboratory, was the first 100-billion-plus parameter scientific foundation model trained entirely on domestic chips. Trillion-parameter training is reportedly underway.

Beyond training, the S5000's inference performance has made it the backbone of several commercial deployments. The most visible is Beijing Mobile's "Jingxin" (京芯) AI compute center, which came online in November 2026 and reached full capacity within its first month of operation.

## The Jingxin Center: Commercial Validation

Beijing Mobile's Jingxin compute center is the clearest evidence yet that domestic GPUs have crossed from government-subsidized pilot projects to commercially viable infrastructure. The center, built on MTT S5000 GPUs with a total compute capacity of 1,500 PFLOPS (1.5 Exa-FLOPS), processes approximately one trillion tokens per day for large-model inference workloads — roughly equivalent to serving a GLM-5.4-class model continuously across thousands of concurrent enterprise customers.

| Jingxin Center Metric | Value | Significance |
|----------------------|-------|--------------|
| Total Compute | 1,500 PFLOPS | 1.5 Exa-FLOPS aggregate |
| Daily Token Processing | ~1 trillion | GLM-5.4-class inference at scale |
| Models Adapted | 10,000+ | Broad ecosystem compatibility |
| Training Workload Share | 65% | Majority training, not just inference |
| Status | Full commercial capacity | Lit November 2026, at capacity within 1 month |
| Recognition | Beijing "Top Ten First-Set" 2026 | Only AI compute cluster honored |

The training workload share — 65% of the center's capacity is dedicated to model training rather than inference — is particularly significant. Training is the harder problem. It requires sustained high utilization over weeks or months, tolerance for the checkpoint-and-recover cycles that large training runs inevitably require, and software stability that can handle the complexity of multi-node, multi-card gradient synchronization. The fact that a domestic GPU cluster is running production training workloads at this scale, for a paying commercial customer, is the strongest possible signal that the technology has matured.

Beijing Mobile is not the only customer. Wuxi's Huishan district AI compute center, also built on S5000 hardware, reached full capacity within two months of going live. Multiple 10,000-card clusters are now operating across Beijing, Hangzhou, and Wuxi. The customer list includes major cloud providers, telecommunications operators, government compute programs, and an increasing number of private AI companies seeking to reduce their dependence on NVIDIA hardware.

The revenue numbers reflect this commercial traction. Moore Threads reported ¥3.289 billion in revenue for the first three quarters of 2026 — more than four times the same period in 2025. The company achieved profitability in Q3 2026, with a net profit of ¥37.7 million, compared to a ¥724 million loss in the same period a year earlier. R&D spending reached ¥1.34 billion, or 40.75% of revenue — a ratio that would be unsustainable without the revenue growth to support it, but that is now funded by actual commercial traction rather than venture capital or government subsidies alone.

## Phase 4: The S6000 and the 100,000-Card Bet

Everything that has come before — the S5000, the 20,000-card cluster, the Jingxin center, the "021" model — is prologue to what Moore Threads will unveil at MDC 2026. The MTT S6000 is not an incremental upgrade. It is the company's bid to move from domestic alternative to global competitor.

The S6000's stated mission is to enable 100,000-card intelligent compute clusters — a scale that, if achieved, would place Moore Threads in a category that currently only NVIDIA and a handful of hyperscalers occupy. A 100,000-card cluster running at the S5000's demonstrated efficiency levels would deliver approximately 50 Exa-FLOPS of compute — enough to train models with tens of trillions of parameters, the class of models that OpenAI, Google DeepMind, and Anthropic are currently racing to build.

The company has already laid the groundwork for this scale. In September 2026, Moore Threads announced a partnership with JD Cloud to jointly plan a 100,000-card cluster. The C128 and C256 supernodes — rack-scale systems that interconnect GPUs with higher bandwidth than traditional server-to-server connections — were demonstrated at previous events and are expected to receive significant attention at MDC 2026.

But the company is careful — unusually careful for a Chinese tech firm — to manage expectations. Its December 28 announcement explicitly states that the S6000 and other new products "have not yet generated sales revenue" and are "in the customer technical alignment and order demand communication phase." The company warns that the 100,000-card cluster technology solution "awaits commercialization validation" and that there are risks of "market promotion and customer procurement falling short of expectations."

This transparency is itself notable. It reflects Moore Threads' status as a publicly traded company on the STAR Market (securities code 688795) — China's NASDAQ-equivalent exchange for technology companies — which imposes disclosure requirements that private AI chip startups do not face. It also reflects a maturing of China's AI chip industry, where bombastic claims and vaporware announcements have increasingly given way to measured progress reports backed by verifiable deployments.

The broader product lineup announced for MDC 2026 reveals the company's full-function strategy in action:

| Product | Segment | Purpose |
|---------|---------|---------|
| MTT S6000 | Flagship AI Training | Large-scale training + high-throughput inference |
| MTT T1000 | Data Center Inference | Large-model inference, video generation, data synthesis |
| MTT S180 | Consumer Graphics | Personal AI computing, creative entertainment |
| MTT X500 | Professional Graphics | CAD/CAE simulation, BIM, workstation inference |
| "Lushan" Desktop GPU | Gaming + AI | Hardware ray tracing, large VRAM, local model deployment |

Each product addresses a different slice of the GPU market, and together they form a matrix that no other Chinese GPU company has attempted. Huawei's Ascend chips dominate AI training but do not address graphics. Cambricon focuses on AI inference. Biren and others are primarily training-focused. Only Moore Threads is attempting to compete across the full spectrum.

![Microprocessor architecture — the silicon foundation of China's AI sovereignty push](https://images.unsplash.com/photo-1518770660439-4636190af475?w=800)

## The Bigger Picture: A Domestic GPU Ecosystem Emerges

Moore Threads' rise is not happening in isolation. It is part of a broader wave of domestic GPU commercialization that has accelerated dramatically through 2026.

Sugon's scaleX supernode, unveiled at the HAIC 2026 conference in December, provides an alternative large-scale training platform built on Hygon (海光) processors. New Unigroup's "Tiansheng-1" 3D near-memory GPGPU was successfully lit up on December 23, offering a fundamentally different architectural approach to the memory bandwidth problem that constrains many AI workloads. Cambricon's latest inference accelerators are shipping in volume to major cloud providers. And Huawei's Ascend 950 series, while facing its own supply constraints, continues to anchor the largest government-backed compute projects.

The cumulative effect is that China's AI compute stack now has multiple credible suppliers at every layer:

| Layer | Primary Vendors | Status (December 2026) |
|-------|----------------|----------------------|
| Advanced AI Training | Huawei (Ascend), Moore Threads (S5000/S6000), Sugon (scaleX) | Commercial production at 10K-20K card scale |
| AI Inference | Cambricon, Moore Threads, Huawei, multiple startups | Volume deployment, competitive pricing |
| Consumer/Professional GPU | Moore Threads (Lushan upcoming) | First hardware ray tracing GPU imminent |
| Cluster Management | Moore Threads (KUAE), Huawei (MindSpore/MindCluster), open-source frameworks | Production-validated |
| Foundry | SMIC (advanced nodes), others | Yield improving, capacity constrained |

This redundancy matters. In 2024 and 2025, a single supply chain disruption — a TSMC yield issue, an export control clarification, a foundry capacity allocation decision — could have crippled China's AI training capacity. By the end of 2026, that single-point-of-failure risk has been substantially mitigated. The ecosystem is not yet self-sufficient — advanced HBM memory remains a bottleneck, and some manufacturing equipment is still imported — but the trajectory is clear.

The developer ecosystem has kept pace. Moore Threads reports over 800,000 registered developers on its MUSA platform, up from approximately 400,000 a year ago. The MoMA (Moore Threads MUSA Architecture) software platform has achieved substantial CUDA compatibility, allowing many existing AI frameworks and models to run with minimal modification. And the company's physical simulation engine AlphaCore, platform MT Lambda, and support for open-source engines like MuJoCo position it for the emerging embodied AI and robotics training market.

## The Challenges That Remain

None of this means Moore Threads — or China's domestic GPU industry — has arrived. Significant challenges remain, and intellectual honesty requires acknowledging them.

**Process node gap.** The S5000 and its successors are manufactured on domestic process nodes that remain one to two generations behind TSMC's leading edge. This means that for any given transistor budget, Moore Threads chips are larger, hotter, and less power-efficient than their NVIDIA counterparts. The company has compensated through architectural innovation and by focusing on memory capacity and interconnect bandwidth — but the process gap will constrain single-chip performance for the foreseeable future.

**Software maturity.** MUSA has come a long way, but CUDA's ecosystem advantage — two decades of accumulated libraries, tools, developer knowledge, and production battle-testing — remains enormous. The 800,000 registered developers are impressive, but registration is not the same as active production use. Porting complex, performance-critical CUDA codebases to MUSA remains a non-trivial engineering effort, and many Chinese AI companies still prefer to run their most important workloads on NVIDIA hardware when they can get it.

**Memory bottleneck.** High-bandwidth memory (HBM) is the most constrained input for AI accelerators worldwide, and China's domestic HBM production remains in early stages. Moore Threads, like every other GPU maker, depends on a small number of HBM suppliers, and geopolitical tensions could tighten this constraint further. The company's "Lushan" strategy of maximizing GDDR memory capacity for consumer GPUs is partially a response to this — GDDR is more available than HBM, and large GDDR capacities can substitute for HBM in many inference workloads.

**Competition from NVIDIA's China strategy.** NVIDIA has not abandoned the Chinese market. The company continues to develop China-specific chip variants that comply with export control thresholds while offering performance that, in many inference workloads, remains competitive with domestic alternatives. The H20 and its successors create a moving target that domestic chipmakers must continuously chase. If US export controls loosen — a scenario that some analysts consider possible under a new US administration — the competitive pressure on domestic GPUs would intensify dramatically.

**Valuation risk.** Moore Threads' stock has surged on the STAR Market, and at various points in 2026, the company's market capitalization has implied valuations that some analysts consider stretched relative to current revenue and profitability. The company itself has cautioned investors about risks in its December 28 announcement. A correction in AI-related stock valuations — which has happened before in China's STAR Market — could complicate the company's ability to raise capital for its ambitious expansion plans.

## What Comes Next

The next 12 months will determine whether Moore Threads' 100,000-card ambition is achievable or aspirational. Several milestones will serve as progress markers:

**Q1 2027: S6000 customer commitments.** The company needs to convert the "customer technical alignment" phase into firm orders. Watch for announcements from major cloud providers, telecommunications operators, and government compute programs. JD Cloud's commitment will be the first and most closely watched.

**Q2 2027: First S6000 cluster deployment.** A pilot deployment of even 5,000–10,000 S6000 cards would validate the new architecture at scale and provide the data needed to project 100,000-card feasibility. The MFU and linear scaling efficiency numbers from this pilot will be the key metrics.

**Q3 2027: Lushan retail availability.** The consumer GPU's success or failure will determine whether Moore Threads can build the brand recognition and developer loyalty that NVIDIA enjoys among individual creators and small teams. The 64GB VRAM speculation, if confirmed, would give Lushan a unique selling proposition even if raw gaming performance lags NVIDIA's RTX 50-series.

**Throughout 2027: Export control evolution.** Any change in US export control policy — in either direction — will have profound implications. Tighter controls would accelerate domestic GPU adoption but also constrain access to advanced manufacturing equipment. Looser controls would increase competitive pressure but also validate the domestic ecosystem's commercial viability by forcing it to compete on merit rather than on regulatory protection.

The broader significance of Moore Threads' trajectory extends beyond any single product or quarterly earnings report. The company has demonstrated that a Chinese GPU startup, written off after Entity List designation, can rebuild its supply chain, deliver commercially competitive products, and scale to tens of thousands of production deployments — all within 24 months. That proof of resilience has implications for every other Chinese technology company facing similar constraints, from semiconductor equipment makers to EDA tool developers to AI model builders.

When Zhang Jianzhong steps off the MDC 2026 stage on December 30, the applause will be genuine. But the real test begins the following morning: delivering on the promises, shipping the products, and proving that China's domestic GPU industry can not only survive without NVIDIA but eventually compete with it on a level playing field.

The first 24 months produced a company that China needs. The next 24 months need to produce a company that the world wants.

---

## Voices from the Community

> **@芯片产业观察** (Weibo)
> 从实体清单到两万卡集群交付，摩尔线程用了不到两年。这不是励志故事，这是中国半导体产业链被逼出来的进化速度。S6000如果真能撑起十万卡，那英伟达在中国的日子就真不好过了。
> *"From Entity List to 20,000-card cluster delivery in under two years. This isn't an inspirational story — it's the speed of evolution that China's semiconductor supply chain was forced into. If the S6000 can really support 100,000 cards, NVIDIA's days in China will get genuinely difficult."*

> **@GPU_arch_watcher** (X / Twitter)
> "Everyone focuses on the 100K-card headline. The real story is the 65% training workload at Beijing Mobile's Jingxin center. Training is the hard problem — inference is easy. If domestic GPUs can run production training at scale, the competitive calculus changes completely."

> **@庐山显存党** (Zhihu)
> 庐山如果真是64GB显存，那绝对爆杀RTX 5090。32GB的5090跑70B模型还得量化，64GB直接全精度。游戏性能先不提，本地AI这块就是降维打击。关键是驱动能不能跟上，S80的教训不能忘。
> *"If Lushan really has 64GB VRAM, it absolutely destroys the RTX 5090. The 32GB 5090 needs quantization for 70B models; 64GB runs them at full precision. Gaming performance aside, for local AI this is a dimensional reduction attack. The key question is whether drivers can keep up — we can't forget the S80 lesson."*

> **@ai_infra_daily** (LinkedIn)
> "Moore Threads' Q3 profitability is the most underreported story in AI hardware. A Chinese GPU company went from ¥724M loss to profitable in 12 months while on the Entity List. The domestic compute market in China is clearly large enough to sustain at least one GPU company at scale. The question is whether it can sustain three or four."

> **@国产芯片 skeptic** (Weibo)
> MFU 60%这个数据要仔细看——是单次测试的峰值还是生产环境的持续值？有效训练时长90%确实不错，但跟英伟达DGX集群的95%+比还有差距。别急着开香槟，等S6000的客户实测数据出来再说。
> *"Take the 60% MFU number with a grain of salt — is it a single-test peak or sustained production environment value? 90% effective training time is indeed good, but there's still a gap vs NVIDIA DGX clusters at 95%+. Don't pop the champagne yet — wait for S6000 customer benchmark data."*

> **@cuda_port_engineer** (V2EX)
> 从CUDA迁移到MUSA的体验比想象中好，大部分PyTorch代码改几行就能跑。但遇到自定义CUDA kernel就麻烦了，文档不够全，有些底层API行为不一致。80万注册开发者听起来多，真正在上面写生产的估计不到5万。
> *"Migrating from CUDA to MUSA is better than expected — most PyTorch code runs with a few lines changed. But custom CUDA kernels are painful, documentation is incomplete, and some low-level API behaviors are inconsistent. 800K registered developers sounds impressive, but probably fewer than 50K are writing production code on it."*

---

## Related Articles

- [NVIDIA's China Retreat: How Huawei's 2 Million Chip Gamble Changed Everything](/blog/nvidia-china-retreat-huawei-2-million-chip-gamble-2026/)
- [China's AI Compute Crunch: The Chip Squeeze and the Ascend Pivot](/blog/china-ai-compute-crunch-chip-squeeze-ascend-pivot-2026/)
- [DeepSeek DeepInfer: The Open-Source Challenge to CUDA Hegemony](/blog/deepseek-deepinfer-ascend-software-cuda-hegemony-2026/)
- [China's Chip Renaissance: Q1 2026 Domestic AI Silicon Surge](/blog/china-ai-chip-renaissance-q1-2026/)
