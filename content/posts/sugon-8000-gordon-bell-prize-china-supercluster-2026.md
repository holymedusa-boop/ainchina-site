---
title: "The 100,000-Card Experiment: How China's First All-Domestic AI Supercluster Won Computing's Nobel Prize"
description: "Four months after going live, the Sugon 8000 (Dengfeng) supercluster powered the simulation that captured the 2026 ACM Gordon Bell Prize at SC26. Inside the architecture, the science, and the industrial strategy behind China's most ambitious computing project."
date: "2026-12-04"
author: "AIinChina"
meta_title: "Sugon 8000 Wins Gordon Bell Prize: China's 100K-Card Supercluster Delivers"
meta_description: "China's first fully domestic 100,000-card AI supercluster, the Sugon 8000, powered the FeMo-cofactor quantum chemistry simulation that won the 2026 ACM Gordon Bell Prize at SC26. Here is what the system does, how it works, and why it matters."
keywords: ["Sugon 8000", "Dengfeng supercluster", "Gordon Bell Prize 2026", "FeMo cofactor", "SC26", "China supercomputing", "Hygon DCU", "scaleFabric", "exascale computing", "China AI infrastructure", "National Supercomputing Internet"]
image: "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1200&q=80"
---

On the evening of November 19, 2026, in a convention hall in Chicago, the Association for Computing Machinery announced the winner of the 2026 Gordon Bell Prize — the award widely regarded as the Nobel Prize of high-performance computing. A ten-member team drawn from Chinese research institutions had won for a paper with a title that would have read as science fiction a decade ago: "Closing the FeMo-Cofactor 'Quantum-Advantage' Gap with Exascale Supercomputers."

The simulation at the heart of the paper — a quantum chemistry calculation of the iron-molybdenum cofactor in nitrogenase, the enzyme that converts atmospheric nitrogen into ammonia — was made possible by computing infrastructure that did not exist five months ago. The Sugon 8000, commercially branded "Dengfeng" (Summit), is China's first fully domestic 100,000-card AI supercluster. It went live on July 10, 2026. By November, it had helped produce the first exascale classical solution to a problem that quantum computing researchers had claimed as their own.

In the same week, a second project running on the Sugon 8000 — the SD3 global kilometer-scale weather model — reached the finals of the ACM Gordon Bell Prize for Climate Modelling. Two heavyweight scientific results from one system, in the same conference, within four months of going operational.

For an industry that has spent three years asking whether China can build competitive AI infrastructure without American chips, the Sugon 8000 just provided its most consequential answer yet.

![Server racks in a modern data center — the physical scale of the Sugon 8000's 100,000-card deployment represents one of the largest homogeneous clusters ever built](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=800&q=80)

## The Machine: What Exactly Is the Sugon 8000

The Sugon 8000 is not a single supercomputer in the traditional sense. It is a supercluster — a networked collection of compute units designed to function as one coherent system. The distinction matters, because the engineering challenge of making 100,000 accelerator cards behave as a single machine is categorically different from the challenge of building a fast individual processor.

Sugon, formally known as Dawning Information Industry, announced the system's completion at the Photon Ecology Organization 2026 Intelligent Computing Application Conference in Zhengzhou on July 10. The specifications that emerged over the following weeks paint a picture of a machine built for both scientific precision and AI throughput — a design philosophy Sugon calls "super-intelligent fusion."

The system's core architectural decision is its support for full-precision computing, from FP64 double-precision arithmetic (required for scientific simulation) down to INT8 integer operations (used in AI inference). Most large-scale clusters are optimized for one regime or the other. The Sugon 8000 was designed from the outset to handle both in the same physical infrastructure, without partitioning the machine into separate HPC and AI zones.

| Specification | Detail | Significance |
|---|---|---|
| Accelerator cards | 100,000+ domestic accelerators (Hygon DCU series) | Largest homogeneous all-domestic deployment |
| AI compute (FP16) | 50 exaflops class | Comparable to top-tier global systems |
| Precision range | FP64 to INT8, full-precision tensor cores | HPC-AI fusion without partitioning |
| Compute density | 20x improvement per unit vs. previous designs | Compact footprint for 100K-card scale |
| Interconnect | scaleFabric, IB-class native RDMA, 400G NICs | 110,000+ cards on a single subnet |
| Network latency | As low as 0.9 microseconds | Critical for collective communication |
| All-reduce time | 3.87ms across 100,000 cards | Enables effective large-model training |
| Storage | ParaStor distributed storage | IO500 double champion (production + 10-node) |
| Cooling | Immersion phase-change liquid cooling | MW-class per-rack power density, PUE below 1.1 |
| Daily workload | 150,000+ jobs average; 500,000+ peak | Full-load operation within first week |
| Token capacity | 5-10% of China's total token access demand | Significant share of national inference needs |

The accelerator cards are Hygon DCUs — specifically the BW1000 series in the configurations described in technical papers — each carrying 64GB of HBM2e memory. Hygon, a separate listed company from Sugon, provides the underlying silicon. The DCU programming environment is HIP-compatible, meaning code written for AMD's ROCm ecosystem can be ported with relatively modest modifications. This compatibility is not accidental: it represents a deliberate strategy to leverage the existing software ecosystem rather than build one from zero.

Six domestically produced chips run across the system, according to Sugon's September 8 release, though the company has not named all of them publicly. What is clear is that every layer — compute, interconnect, storage, cooling, system software — was designed to operate without a single American component.

## The Science: A Problem Quantum Computing Claimed as Its Own

To understand why the Gordon Bell Prize matters, it helps to understand the problem it solved.

The iron-molybdenum cofactor — FeMoco — sits at the catalytic center of nitrogenase, the enzyme that bacteria use to convert atmospheric nitrogen into ammonia at room temperature and standard pressure. Industrial fertilizer production does the same chemistry through the Haber-Bosch process, but at enormous energy cost: roughly 1-2 percent of global energy consumption goes into making ammonia. If scientists could understand exactly how the FeMoco cofactor performs this conversion so efficiently, the implications for agriculture, energy, and industrial chemistry would be transformative.

The challenge is that FeMoco's electronic structure is ferociously complex. The standard benchmark model involves 113 electrons distributed across 76 orbitals — a configuration chemists write as CAS(113e, 76o). Simulating this system requires tracking the quantum mechanical interactions of every electron with every other electron, a computation that scales exponentially with system size.

For nearly a decade, FeMoco has occupied a special place in the computing world: it was the canonical example of a problem that classical computers could not solve but quantum computers eventually would. Microsoft used it as the showcase problem in a 2016 paper arguing for quantum computing's practical value. Quantum computing startups cited it in investor presentations. Resource estimates for fault-tolerant quantum computers routinely used FeMoco as the benchmark for when quantum advantage would arrive.

The Gordon Bell Prize-winning team took that claim head-on. By extending neural-network quantum state methods to handle larger strongly correlated electron systems, they developed a classical algorithm capable of reaching the ground-state energy of the FeMoco CAS model at quantum-mechanical accuracy. The simulation ran on two Chinese exascale systems — LineShine, a CPU-only supercomputer, and the New-generation Intelligent Super-computer — with the Sugon 8000 providing critical computing support for algorithm development, application optimization, and large-scale validation.

| Performance Metric | Result | Context |
|---|---|---|
| Sustained FP64 performance | 1.456 exaflops | 58.9% of LineShine's peak across 20,480 nodes |
| Mixed-precision performance | 5.626 exaflops | BF16 configuration for neural-network components |
| Production run (1,280 nodes) | 105 minutes | Complete ground-state energy calculation |
| Best quantum projection | ~8.6 hours | Published fault-tolerant quantum estimate for same model |
| Speed advantage | ~5x faster | Classical exascale vs. projected quantum |
| Active space | CAS(113e, 76o) | 113 electrons, 76 orbitals |
| Team institutions | USTC, CAS, Sun Yat-sen, NHPCECR | 10 researchers across 4 organizations |
| China's Gordon Bell count | 4th win since 2016 | Growing HPC application track record |

The 105-minute production run — producing the FeMoco ground-state energy on 1,280 LineShine nodes — was approximately one-fifth the time of the best published projection for a fault-tolerant quantum computer on the same problem. That does not mean quantum computing is dead; the quantum projection is for a future machine that does not yet exist, while the classical result was achieved on hardware running today. But it fundamentally reframes the timeline. The gap between classical and quantum computing just narrowed in a way that surprised researchers on both sides.

"It is tempting to read this as 'classical wins, quantum loses,'" wrote one quantum information analyst. "That reading is wrong in both directions. The interesting part is what kind of number each side is reporting." The classical result is measured. The quantum estimate is projected. Both are pushing the frontier.

## The Team Behind the Prize

The ten-member winning team spans four of China's most capable research institutions. Honghui Shang of the University of Science and Technology of China's State Key Laboratory of Precision and Intelligent Chemistry served as first author, working under the leadership of academician Jinlong Yang. USTC's Hefei National Laboratory provided the primary institutional home for the quantum chemistry research.

Zhiyu Xiao contributed from the Institute of Physics at the Chinese Academy of Sciences. Yongqing Chen and Bin Li represented the National High Performance Computer Engineering Technology Research Center — the organization responsible for turning theoretical algorithms into production code on real hardware. Yutong Lu of Sun Yat-sen University, who also serves as director of the National Supercomputing Center in Shenzhen, rounded out the cross-institutional collaboration.

Lu's presence on the team carries particular significance. She is one of China's most respected HPC architects, having designed systems that have competed at the highest levels of global supercomputing. Her dual role — designing the machines and co-authoring the science they produce — illustrates the tight integration between hardware engineering and scientific application that characterizes China's current approach to supercomputing.

This was the team's third attempt at the prize, having been finalists in 2021 and 2024. The win brings China's total Gordon Bell count to four since 2016, placing it alongside the United States as the only countries with sustained presence at the top of HPC application achievement.

| Institution | Contributors | Role |
|---|---|---|
| USTC / Hefei National Lab | Honghui Shang, Zhuozhao Xia, Hao Wu, Huan Ma, Zhenyu Li, Jinlong Yang | Quantum chemistry algorithm, neural-network quantum states |
| CAS Institute of Physics | Zhiyu Xiao | Electronic structure methods |
| National HPC Engineering Center | Yongqing Chen, Bin Li | System optimization, production deployment |
| Sun Yat-sen University | Yutong Lu | HPC architecture, exascale system design |

## The Engineering: Why 100,000 Cards Is a Networking Problem

At the scale of 100,000 accelerators, the compute chips themselves are almost the easy part. The hard part is the infrastructure that keeps them fed with data and synchronized with each other.

Consider what happens during a large AI training run. Every accelerator must repeatedly exchange gradients and parameters with every other accelerator — a pattern called collective communication. If the network connecting them is slow, the accelerators spend their time waiting rather than computing. At 100,000-card scale, even microseconds of latency compound into hours of wasted compute time across a single training run.

Sugon's answer is scaleFabric, the company's proprietary high-speed interconnect. Described as an "IB-class native RDMA" network — meaning it provides InfiniBand-class performance with native remote direct memory access — scaleFabric uses 400G network cards and switching chips rated at 880 gigabits per second. The system supports more than 110,000 accelerator cards on a single subnet with latency as low as 0.9 microseconds. A full all-reduce operation across all 100,000 cards completes in 3.87 milliseconds.

These are not laboratory numbers. The Sugon 8000 has been running production workloads since its first week, processing an average of 150,000 jobs per day and peaking above 500,000. The network, storage, and cooling systems have been validated under sustained full-load conditions — the ultimate test that no benchmark can replicate.

On the storage side, ParaStor — Sugon's distributed parallel file system — claimed dual first-place rankings on the 2026 Global IO500 benchmark, winning both the Production Full System and 10-Node categories. For large-model training, which requires writing terabyte-scale checkpoint files rapidly enough to avoid stalling the compute, storage bandwidth is as critical as network speed. ParaStor's performance addresses this directly: a 10TB checkpoint write completes in approximately 21 seconds.

Thermal management relies on immersion phase-change liquid cooling, which supports megawatt-class power density per rack. The system uses domestically produced coolant and year-round free cooling, achieving a power usage effectiveness (PUE) ratio below 1.1 — among the most energy-efficient figures recorded for a deployment of this scale.

| Subsystem | Technology | Key Metric | Benchmark Position |
|---|---|---|---|
| Interconnect | scaleFabric RDMA, 400G | 0.9μs latency, 3.87ms all-reduce | Largest single-subnet deployment |
| Storage | ParaStor distributed | 10TB checkpoint in 21 seconds | IO500 #1 (production + 10-node) |
| Cooling | Immersion phase-change | PUE < 1.1, MW-class per rack | Leading efficiency at scale |
| System software | DTK (HIP-compatible) | Full ROCm ecosystem compatibility | Native AI + HPC toolchain |
| Chip supply | Hygon DCU (BW1000), 6 domestic chips | 64GB HBM2e per card | Full-stack domestic |

## The Ecosystem: More Than One Machine

The Sugon 8000 was not designed to sit in a single facility serving a single research group. From the day it went live, it was connected to the National Supercomputing Internet — a national service platform intended to distribute computing capacity across institutional and geographic boundaries. The platform is operated by Sugon Intelligent Computing, a wholly owned subsidiary, and represents China's most ambitious attempt to make supercomputing capacity a utility rather than a scarce resource.

The adoption numbers suggest the strategy is working. Within four months of launch, the Sugon 8000 had completed adaptation and optimization for nearly 1,000 super-intelligent integrated applications. More than 300 of those optimizations cover converged HPC-AI workloads across over 20 domains, including large language models, robotics, new materials, quantum computing, astronomy, and automotive engineering. Over 70 applications have been validated at 10,000-card scale, and more than 20 have achieved full-machine operation — meaning they can productively use the entire 100,000-card cluster simultaneously.

The system's inference capacity alone can support an estimated 5 to 10 percent of China's total token access demand — a figure that, given the scale of China's AI application ecosystem, represents a substantial share of the national AI workload.

Sugon is already building what comes next. In July, the company entered a strategic partnership with the Beijing Academy of Artificial Intelligence to develop a second domestically produced 100,000-card super-intelligent integrated computing system. The Jiangsu provincial government signed a separate agreement with Sugon in Nanjing, and the Suzhou National Laboratory entered its own collaboration. Multiple second-generation systems are now in various stages of planning and construction.

| Deployment Metric | Value | Timeframe |
|---|---|---|
| Applications adapted | ~1,000 total | First 4 months |
| HPC-AI converged optimizations | 300+ across 20+ domains | First 4 months |
| 10,000-card scale applications | 70+ validated | First 4 months |
| Full-machine (100K) applications | 20+ | First 4 months |
| Daily jobs | 150,000 average / 500,000 peak | Sustained since launch |
| National token capacity | 5-10% of China total | Current inference capacity |
| Second 100K system | In development with BAAI | Announced July 2026 |
| Additional partnerships | Jiangsu Province, Suzhou Lab | Signed July 2026 |

## The Context: A Trillion-Yuan Industry Finds Its Infrastructure

The Sugon 8000's Gordon Bell Prize arrives at a moment when China's AI industry is hitting macro-scale milestones that provide essential context for understanding what this machine represents.

On December 3 — two weeks after the SC26 award — the Global Times reported that China's core AI industry has surpassed 1.2 trillion yuan ($180.1 billion) in total value, with more than 6,600 AI enterprises operating across the country. The figures came from the 2026 "AI Plus" Industrial Ecosystem Conference in Beijing, jointly hosted by the Internet Society of China and the World Data Organization.

Wei Wei, deputy director general of the Ministry of Industry and Information Technology's Department of Science and Technology, framed the moment at the conference: "The Chinese government has attached great importance to the development of the AI industry and regards AI as a strategic technology leading a new round of technological revolution and industrial transformation."

The supporting metrics are striking. Shipments of smart devices embedded with AI capabilities exceeded 100 million units in the first half of 2026. The penetration rate of AI applications in China's manufacturing sector has surpassed 30 percent. Over 400 humanoid robot models are currently in development by Chinese companies.

| Industry Metric | Value | Period |
|---|---|---|
| Core AI industry value | 1.2 trillion yuan (~$180.1B) | 2026 cumulative |
| AI enterprises | 6,600+ | Active nationally |
| AI smart device shipments | 100M+ units | H1 2026 |
| Manufacturing AI penetration | >30% | Current |
| Humanoid robot models in development | 400+ | Current |
| Computing infrastructure | 100K-card domestic supercluster operational | Since July 2026 |

These numbers tell a coherent story. China is not merely investing in AI research as a scientific endeavor — it is building the industrial infrastructure to deploy AI at a scale that no other country is attempting. The Sugon 8000, with its connection to the National Supercomputing Internet and its capacity to serve thousands of applications simultaneously, is the physical backbone of that strategy.

## The Global Comparison: Where the Sugon 8000 Stands

Placing the Sugon 8000 in global context requires care, because direct comparisons between superclusters are notoriously misleading. Peak FLOPS numbers, card counts, and precision levels vary across systems in ways that make apples-to-apples ranking nearly impossible. But several reference points help frame the picture.

The United States operates Frontier at Oak Ridge National Laboratory (1,353 petaflops on the 68th TOP500) and El Capitan at Lawrence Livermore, both of which use AMD and Intel processors rather than Nvidia GPUs for their primary compute. Europe's pre-exascale systems, including LUMI in Finland and Leonardo in Italy, round out the conventional top tier.

The Sugon 8000's distinguishing feature is not raw performance — its 50-exaflop FP16 figure is competitive but not unprecedented — but its architecture and supply chain. It is, to date, the largest single deployment of domestically produced accelerators operating as a homogeneous cluster. No American or European system at this scale relies exclusively on non-American, non-European silicon.

| System | Location | Primary Compute | Peak (published) | Distinction |
|---|---|---|---|---|
| Sugon 8000 (Dengfeng) | China | Hygon DCU (domestic) | 50 EF FP16 class | Largest all-domestic 100K cluster |
| Frontier | USA (ORNL) | AMD EPYC + Instinct | 1,353 PF (TOP500) | Gordon Bell Climate Prize host |
| El Capitan | USA (LLNL) | AMD + HPE | ~1.7 EF FP16 | Nuclear simulation focus |
| LineShine | China | Domestic CPU-only | Exascale class | Gordon Bell main prize host |
| LUMI | Finland | AMD | ~0.5 EF FP16 | Europe's pre-exascale flagship |

The relationship between the Sugon 8000 and LineShine — the CPU-only system that hosted the actual Gordon Bell production run — deserves clarification. LineShine and the Sugon 8000 are separate systems with different architectures. LineShine is a CPU-based supercomputer that topped the November TOP500 rankings. The Sugon 8000 is a GPU/DCU-accelerated supercluster. The Gordon Bell code was tuned for both architectures, with the headline FP64 performance measured on LineShine and the Sugon 8000 providing critical infrastructure for algorithm development, optimization, and large-scale validation. The climate modeling finalist, SD3, ran directly on the Sugon 8000.

Together, the two systems demonstrate something strategically significant: China now operates multiple independent paths to exascale-class performance, one CPU-based and one accelerator-based, both using domestic silicon. Redundancy at this level is not accidental. It is the computational equivalent of not putting all your eggs in one architectural basket.

## Caveats: What We Still Don't Know

Intellectual honesty requires acknowledging what remains unclear about the Sugon 8000 and the Gordon Bell result.

First, Sugon has not published an aggregate FP64 LINPACK result or per-chip FP64 rate for the Sugon 8000. The company's communications emphasize FP16 AI compute (50 exaflops) and system-level metrics (job throughput, all-reduce latency) rather than traditional HPC benchmarks. Without a published LINPACK figure, direct comparison with TOP500-ranked systems is impossible.

Second, the exact accelerator configuration remains partially opaque. While technical papers reference the Hygon BW1000 DCU with 64GB HBM2e, and Sugon has confirmed six domestic chips across the system, the company has not released a complete bill of materials. The 100,000-card figure refers to accelerator cards, but the split between different DCU variants has not been disclosed.

Third, the Gordon Bell Prize production run was hosted on LineShine, not the Sugon 8000. The Sugon 8000's role was in algorithm development, application optimization, and large-scale validation — critical contributions, but not the same as hosting the measured production run. The SD3 climate model, which reached the Climate Modelling Prize finals, did run on the Sugon 8000, but the Climate Modelling Prize itself went to a team running STORM on Frontier at Oak Ridge.

Fourth, "fully domestic" is a claim about the supply chain, not about the technology's origin. The Hygon DCU's instruction set architecture is licensed from AMD (via the company's x86 joint venture heritage), and the HIP-compatible programming environment is derived from AMD's ROCm ecosystem. The chips are manufactured and assembled in China, and the system contains no American components subject to export controls. But the architectural lineage traces to licensed technology.

None of these caveats diminish the achievement. They do, however, define the boundary between what has been demonstrated and what has been claimed.

## What's Next: The Replication Phase

The most consequential question about the Sugon 8000 is not what it has done, but whether it can be repeated.

Sugon's own answer appears to be yes — emphatically. The company has already begun developing a second 100,000-card system with the Beijing Academy of Artificial Intelligence. Provincial governments are signing agreements to host additional installations. The company's public statements describe the transition from pilot project to "large-scale replication" as the natural next phase.

The economic logic is straightforward. If a fully domestic 100,000-card cluster can produce Gordon Bell-quality science while processing 150,000 jobs a day, then the model is validated. The remaining questions are cost, supply chain capacity, and whether Hygon's DCU roadmap can keep pace with the growing demands of AI training workloads.

Meanwhile, the competitive landscape is not standing still. Huawei is pursuing its own SuperPod strategy, combining large numbers of domestic accelerators to compensate for individual chip limitations. Baidu has built clusters using its Kunlun accelerators. Alibaba operates 10,000-card systems on its in-house silicon. The Sugon 8000 may be the largest, but it is one node in a rapidly expanding network of Chinese supercluster deployments.

What the Gordon Bell Prize adds to this picture is validation. Before November 19, the Sugon 8000 was a hardware story — impressive specifications, ambitious scale, uncertain practical value. After November 19, it is a science story. The machine produces results that the global HPC community recognizes as the best in the world. That transformation — from infrastructure to instrument — is the hardest transition any supercomputing project must make.

The next milestone to watch is the TOP500 submission. If Sugon chooses to submit a LINPACK result for the Sugon 8000 or its successor systems, the global supercomputing community will finally have the standardized benchmark data needed for direct comparison. Until then, the Gordon Bell Prize serves as the most credible evidence that China's all-domestic computing infrastructure has arrived at the frontier.

---

## 💬 Community Voices

*What readers are saying about China's supercomputing breakthrough*

> **@TechObserver_Global**: "Everyone focused on the chip export controls missed the real story. China didn't just replace the chips — they rebuilt the entire system around them. The interconnect, storage, and cooling are all domestic now. That's a much deeper moat than anyone expected."

**@TechObserver_Global** (中文): "所有人都在关注芯片出口管制，却错过了真正的故事。中国不只是替换了芯片——他们围绕芯片重建了整个系统。互连、存储、冷却全部国产化了。这是一道比任何人预期都更深的护城河。"

> **@HPC_Researcher_DrChen**: "The FeMoco result is genuinely impressive, but let's be precise: the production run was on LineShine, not Sugon 8000. Sugon provided development and validation infrastructure. Both matter, but they're different things. The SD3 climate model is the one that actually ran on Dengfeng."

**@HPC_Researcher_DrChen** (中文): "FeMoco结果确实令人印象深刻，但我们要精确一点：生产运行是在LineShine上，不是曙光8000。曙光提供的是开发和验证基础设施。两者都重要，但性质不同。SD3气候模型才是真正在曙光8000上运行的。"

> **@QuantumSkeptic_2026**: "FeMoco was supposed to be the problem that proved quantum computers were necessary. Now a classical machine solved it in 105 minutes. I'm not saying quantum computing is dead — I'm saying the timeline just got a lot longer and the bar a lot higher."

**@QuantumSkeptic_2026** (中文): "FeMoco本该是证明量子计算机必不可少的问题。现在一台经典机器用105分钟就解决了。我不是说量子计算已死——我是说时间线变得更长了，门槛变得更高了。"

> **@SupplyChainAnalyst**: "Six domestic chips. Not one. Six. That's the detail that gets lost in the headline. China didn't find a single replacement for Nvidia — they built an entire ecosystem of replacements that work together. That's vastly harder and vastly more resilient."

**@SupplyChainAnalyst** (中文): "六款国产芯片。不是一款。是六款。这个细节在标题中丢失了。中国没有找到Nvidia的单一替代品——他们建立了一整套协同工作的替代生态系统。这难度大得多，也韧性强得多。"

> **@ClimateModeler_EU**: "SD3 reaching the Climate Modelling finals is arguably more significant long-term than the main prize. Global kilometer-scale weather modeling on domestic Chinese hardware means China can now run weather and climate simulations independently of Western systems. That's strategic sovereignty in action."

**@ClimateModeler_EU** (中文): "SD3入围气候建模决赛，从长远来看可能比主奖更有意义。国产硬件上实现全球公里级天气建模意味着中国现在可以独立于西方系统运行天气和气候模拟。这就是战略主权的实际体现。"

> **@AIInfrastructure_Investor**: "150,000 jobs a day. Average. The utilization numbers are what convinced me this is real. Hardware specs can be inflated, but sustained production workload at that scale doesn't lie. The Sugon 8000 is being used, not just displayed."

**@AIInfrastructure_Investor** (中文): "每天15万个任务。平均值。利用率数据让我相信这是真的。硬件规格可以被夸大，但如此规模的持续生产负载不会说谎。曙光8000在被使用，而不仅仅是被展示。"

---

*Sources: ACM Gordon Bell Prize announcement (November 19, 2026), SC26 conference proceedings, CGTN (November 22, 2026), HPCwire, Supercomputing News, Sugon official releases, China Science Daily, Global Times (December 3, 2026), USTC news release, arXiv technical papers.*
