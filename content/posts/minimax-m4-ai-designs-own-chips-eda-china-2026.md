---
title: "AI Is Designing Its Own Chips: MiniMax's EDA Breakthrough"
date: "2026-12-27"
excerpt: "MiniMax M4 went from a 6% pass rate on chip-design tasks to 88.7% in six months, then laid out a 4.27-million-gate accelerator using only Chinese EDA tools. Inside the most consequential AI story of December — and the gaps nobody mentions."
metaDescription: "MiniMax M4 went from 6% to 88.7% on chip-design benchmarks and laid out a 4.27M-gate accelerator using only Chinese EDA tools. What it means, and the gaps."
heroImage: "https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?w=1200"
readingTime: 16
tags: ["MiniMax M4", "AI chip design", "EDA", "China semiconductor", "Empyrean Technology", "MSA accelerator", "LLM agents", "Huawei Ascend", "Analog Design Bench", "AI in China"]
---

On a December evening in Shanghai, a large language model finished reading its own research paper. The paper described MSA — a sparse attention algorithm the model's creator, MiniMax, had developed to cut attention computation by 28.4 times on a 109-billion-parameter model with a million-token context. Handed the paper plus a hardware architecture specification, the model opened a coding environment, wrote register-transfer level code in Verilog, invoked seven Chinese electronic design automation tools one after another, studied the timing analysis reports when they came back unsatisfactory, revised, rerouted, and iterated until the numbers closed.

The result: a complete physical layout for an accelerator containing 4.275 million logic gates, produced on a 55-nanometer process using EDA software written in China, validated bit-for-bit on FPGA hardware, and then plugged into the inference pipeline of a real video-generation model that produced a 960-by-544 clip with stereo audio.

The model that did this was MiniMax M4, released on December 3. Three weeks later, the company announced it had signed strategic partnerships with four of China's leading EDA firms — Empyrean Technology, Primarius Technologies, Giga Design Automation, and Xpeedic. The announcement did not get the attention of a frontier-model benchmark launch. It should have. Because buried inside it is a plausible answer to one of the most strategically fraught questions in global technology: what happens when the AI labs that need chips get good enough to design them?

## A Benchmark That Went From 6% to 88.7% in Six Months

The first thing MiniMax built was not a chip. It was a test — because the company discovered that nobody could reliably measure whether a model could design chips at all.

General-purpose coding benchmarks turned out to be nearly useless predictors. MiniMax found that models with identical scores on software engineering leaderboards could differ by nearly 30 percentage points on analog circuit design tasks. The reason is philosophical as much as technical: software either passes unit tests or it does not, while a circuit must simultaneously satisfy device physics models, process-voltage-temperature variations, and competing electrical specifications. A netlist can be logically perfect and electrically worthless.

Working with researchers from twelve academic institutions, MiniMax's 10x Team built **Analog Design Bench**: 50 original problems across six circuit families — power management, operational amplifiers and OTAs, signal chains, data conversion, RF and high-speed circuits, and interface drivers. The problems range from a five-transistor OTA to a 6-bit 100-MS/s asynchronous SAR ADC, a 28 Gb/s CML driver, and a 2.4 GHz low-noise amplifier. The hardest items require more than 2,000 electrical checks across multiple PVT corners plus Monte Carlo mismatch simulation. Agents work in a sandbox with the open-source SKY130 process design kit and the ngspice simulator, and submit only a plain SPICE netlist, graded by an isolated hidden verifier. Idealized shortcuts are prohibited. The associated paper has been accepted at ICLR 2027.

Then the company ran its own models against it, and the curve that emerged is worth staring at:

| Model (release generation) | Evaluation date | Single-attempt pass rate |
|---|---|---|
| MiniMax M3 | June 2026 | 6.0% |
| MiniMax M3.1-Flash | October 2026 | 24.0% |
| MiniMax M4 | December 2026 | 88.7% |

For context on how fast the frontier itself is moving: when these 50 problems were authored between June and August, the best model in the world scored 78.0%, and most models landed between 10% and 30%. Within four months, frontier models were hitting a perfect 100%, forcing MiniMax to plan a harder second version of the benchmark.

The training recipe behind the jump matters as much as the number. The team built a pipeline generating tens of thousands of long-horizon design tasks, with domain experts and algorithm researchers analyzing model failures and synthesizing new tasks targeting the weaknesses — kept strictly separate from benchmark problems to avoid contamination. Analyzing more than 3,600 hour-scale simulation runs produced three findings that read like a field guide to where AI engineering actually stands:

- **Over 98% of failures came from multi-constraint electrical convergence**, not syntax errors or misuse of tools, which accounted for under 1%. The models already know how to operate the software; what they lack is intuition about physical systems.
- **Reinforcement learning with verifiable electrical rewards added more than 30 percentage points over supervised fine-tuning**, and cut average time per problem from 97 minutes to about 66 — the model learned better simulation and diagnostic strategies, not just pattern matching.
- **Written design manuals barely helped; circuit IP reuse helped enormously.** Handing the model reference topologies with parameters stripped raised pass rates by nearly 20 points, while supplementary manuals moved results by only a few points — and could even interfere with judgment.

That last finding has a quiet implication the industry should sit with: at long horizons, a model's ceiling is set by its base capability and the engineering knowledge it can absorb, not by prompt engineering or clever scaffolding. Tested across five different agent frameworks, the two-hour performance gap was about 16 percentage points; extend the time budget to six hours and it narrowed below six. Agent scaffolding buys speed. The base model buys convergence.

## The 55nm Experiment: From a Research Paper to a Layout

Benchmarks measure. The question that decides whether any of this matters is whether a model can survive contact with commercial tooling and real silicon constraints. MiniMax's answer came in the form of the MSA accelerator — a project that is, in effect, an AI model designing hardware to run its own descendants more efficiently.

Sparse attention like MSA saves enormous compute on paper, but the savings are hostage to memory behavior: scattered accesses and block-selection scheduling map poorly onto general-purpose GPUs. Dedicated hardware is the way to convert algorithmic savings into energy efficiency. So MiniMax's 10x Team set its own inference workload as the design target and handed the problem to M4.

The division of labor is the interesting part. The ChipGPT team at the Institute of Computing Technology, Chinese Academy of Sciences, performed the architectural exploration — evaluating the algorithm and translating it into a hardware design. M4 did the rest: writing RTL code and test programs through MiniMax Code, autonomously invoking the EDA toolchain, and refining the design against verification and timing reports. Seven Empyrean-developed tools covering simulation, logic synthesis, placement and routing, timing analysis, and physical verification were integrated into the training loop, so the model learned from real execution logs rather than synthetic environments.

The final design, produced on ICsprout's 55nm CMOS process ePDK with an open-source standard cell library:

| Specification | Value |
|---|---|
| Logic gates | ~4.275 million |
| Standard cells | 2.127 million |
| Memory macros | 184 |
| Total equivalent gate count | 7.406 million |
| Layout area | 12.05 mm² |
| Core utilization | 72.35% |
| Power | 308 mW at 1.2 V / 100 MHz |

Hardware validation went beyond paper. On FPGA platforms including HyperS2C's VeriTiger-QV19P running at 100 MHz, the accelerator passed 49.2 million sets of test stimuli with bit-for-bit identical outputs. A single attention layer with a 32K-token context completed in 136 microseconds. In the applied test, an FPGA prototype handled part of the attention computation while a GPU handled the rest, jointly generating a 960-by-544 video clip of about 5.17 seconds with stereo audio through MiniMax's H3 video model.

The headline number: under a matched latency constraint with 32K context, the accelerator reached up to **7.86 times the energy efficiency of the CUDA implementation running on an NVIDIA RTX PRO 6000 Blackwell GPU** — for this specific sparse-attention workload.

![Circuit board macro photography — the physical substrate that AI-designed layouts eventually target](https://images.unsplash.com/photo-1504868584819-f8e8b4b6d7e3?w=800)

*A 55nm test chip is nowhere near the cutting edge — and that is precisely what makes the experiment honest. Photo: Unsplash*

That specificity caveat is not fine print; it is the correct way to read the result. The comparison holds for a particular sparse-attention workload at a specific context length under a defined latency constraint, shaped by the process library and prototype configuration. Generalizing it to "AI-designed chips beat NVIDIA GPUs" would be precisely the kind of benchmark inflation MiniMax's own methodology is built to prevent. What it demonstrates is narrower and more profound: a frontier model can carry a real design from research paper to verified layout, and the loop closes — the model designs hardware that makes models like itself cheaper to run.

## The Research Wave Nobody Ordered

MiniMax is not alone in this, and the timing across the field is eerie. On December 21 — one day before MiniMax's EDA announcement — a preprint appeared on arXiv titled, with unusual directness, *"LLM Agents Can Beat Commercial EDA Tool from Scratch."* The paper demonstrates an agent scaffold that autonomously builds and iteratively improves a place-and-route tool in C++, processing public chip designs in sequence, accumulating an engineering guide as it goes — then transfers that accumulated scaffold to open-weight models including MiniMax M4, Kimi K3.1-Pro, MiMo-V2.6-Pro, Tencent's Hy4, and DeepSeek V4.1-Flash-1214, which adapt the tool to new held-out designs in hours. The work directly cites the lineage that began with Google's AlphaChip graph-placement research published in *Nature* in 2021.

The distinction from that lineage matters. AlphaChip and successors like Synopsys's DSO.ai — running in production since 2020 — attacked well-defined subproblems inside the flow, primarily placement optimization, where reward functions are clean and the search space, while vast, is structured. The new wave attacks the *whole workflow*: writing RTL, driving commercial tools, reading reports, converging multi-objective constraints. Chinese press reports in the same week described a Nanjing University and Huawei collaboration using LLM agents to write EDA algorithms themselves, at the tool level rather than the design level.

| Effort | Actor(s) | Scope | Status (Dec 2026) |
|---|---|---|---|
| AlphaChip lineage | Google (Mirhoseini et al., 2021) | Floorplan placement | Research; widely cited |
| DSO.ai | Synopsys | Design-space optimization inside commercial flow | In production since 2020 |
| Analog Design Bench + M4 | MiniMax, 12 academic partners, Empyrean et al. | Analog design benchmark; full digital flow to layout | Benchmark at ICLR 2027; 55nm FPGA-validated |
| EDA tool from scratch | arXiv preprint (Dec 21, 2026) | Agent-built place-and-route tool, transferable to open models | Preprint; 45nm experiments |
| Agent-written EDA algorithms | Nanjing University + Huawei (press reports) | EDA algorithm generation | Research collaboration |

The table is lopsided in one telling way: the two left-hand rows are American incumbents optimizing inside a tool ecosystem they already own, while the three right-hand rows are Chinese teams building capability in a tool ecosystem they have been explicitly cut off from. The research wave is not happening despite the EDA embargo. In significant part, it is happening because of it.

## Why This Matters Strategically

To understand the stakes, consider what EDA software is. Chip design without it is not difficult; it is impossible at modern complexity. Three American companies — Synopsys, Cadence, and Siemens EDA — have long supplied the overwhelming majority of the world's chip-design toolchain, and Washington has repeatedly used that chokepoint, restricting advanced-node EDA exports to China as early as 2022 and layering on further controls since. Chinese domestic EDA has grown quickly but still covers a minority of the domestic market and a thinner slice of advanced-node flows.

MiniMax's December 22 announcement, in that light, is less a product launch than a coalition photograph. Four named partners, each with a defined lane:

| EDA partner | Focus of collaboration |
|---|---|
| Empyrean Technology (华大九天) | AI agents for chip design; 10+ tools integrated into training |
| Primarius Technologies (概伦电子) | Analog chip design |
| Giga Design Automation | Digital chip design advancement |
| Xpeedic (芯和) | Chip packaging solutions |

Note what the coalition structure implies. MiniMax did not build an EDA suite, and it is not trying to. It is building the *agent layer* that sits across domestic tools — reading their logs, driving their low-level APIs headlessly, converting their constraint systems into reinforcement-learning signal. The analog workflow demo makes the shape concrete: M4 calls PyAether APIs directly to create libraries, place components, reproduce orientations, and wire connections, with mandatory database readback verification gating every step, then hands off to ALPS for DC, AC, and transient simulation. Batch-converting 200 classic open-source analog topologies — op-amps, current mirrors, LDOs, comparators, oscillators, DACs, filters, SRAM — into verifiable engineering schematics took an average of 8.5 seconds per circuit. Tasks that historically meant an engineer redrawing a schematic by hand now take seconds, turning scattered community knowledge into reusable training and design assets inside a commercial platform.

![A developer workspace — the interface layer where AI agents now operate EDA tools headlessly](https://images.unsplash.com/photo-1488590528505-98d2b5aba04b?w=800)

*The agent layer: models invoking industrial tools through low-level APIs, rather than humans clicking through GUIs. Photo: Unsplash*

Stack this on top of the hardware context and the picture sharpens further. Bloomberg reported on December 22 that MiniMax, Alibaba, and Tencent are all rewriting their 2027 capital-expenditure plans to shift chip purchases from NVIDIA toward domestic silicon — with M4 explicitly tuned for Huawei's Ascend 950DT and Alibaba's T-Head Zhenwu M890, and Huawei's rotating chairman Eric Xu saying Ascend 950DT-based supernodes should enter large-scale supply around the turn of 2026 into 2027. The same week, the second Export Controls Act in Washington was prompting fresh assessments of how far the US tool embargo reaches. The strategic logic of the MiniMax coalition is: if you cannot buy the best tools, make the model smart enough that adequate tools suffice — and then make the tools better through the loop.

## The Honest Gaps

None of the above should be read as "China has solved EDA." The gaps are real, and several are structural.

**The process node is 55nm — and 65nm-class silicon is not where the war is.** Taiwan's leading edge is at 2nm-class production; SMIC's most advanced shipping logic is several generations behind that. A 4.27-million-gate 55nm accelerator is a meaningful engineering proof, but advanced-node design involves parasitic effects, variability, and physical-verification complexity that the current benchmark explicitly does not cover. MiniMax says so itself: Analog Design Bench evaluates pre-layout simulation on an open 130nm PDK and does not yet cover advanced-node device effects, physical layout, or post-parasitic-extraction signoff.

**The benchmark is already saturating.** When frontier models hit 100% within four months of the benchmark's creation, the metric stopped differentiating at the top — which is either a triumph of model progress or a reminder that any static benchmark in this field has a half-life measured in weeks. MiniMax plans a harder version. It will saturate too.

**Pass rates are not production.** An 88.7% single-attempt pass rate on constrained benchmark problems is a genuinely impressive number, but production chip design involves thousands of interacting decisions, signoff responsibility, and yield economics. MiniMax's own framing is the correct one: engineers remain responsible for top-level architecture, task boundaries, acceptance criteria, and final tapeout signoff. What changes is how many architectural ideas a fixed engineering team can explore per development cycle.

**The energy-efficiency comparison is scoped.** The 7.86× figure applies to a specific sparse-attention workload at 32K context under a latency constraint, influenced by the process library and prototype configuration. It does not generalize.

**And one open question sits over the whole effort.** M4's open weights — promised "within the next few weeks" of the December 3 release — had still not appeared by mid-December pending safety evaluations. For a company pitching an ecosystem play built on open-weight models driving domestic tooling, the weights are the ecosystem.

## What to Watch in 2027

| Signal | What it would confirm |
|---|---|
| First tapeout signoff of an AI-assisted design on a Chinese EDA flow | The loop reaches production, not just validation |
| Analog Design Bench v2 and advanced-node extensions | Whether the benchmark treadmill stays ahead of model progress |
| M4 open-weight release and third-party chip-design results | Whether the capability replicates outside MiniMax's walls |
| Empyrean-class tools gaining agent-native APIs across the industry | The real prize: EDA software rebuilt for machine customers |
| Scale-up beyond 55nm — 28nm, 14nm, 7nm-class flows | Whether the methodology survives parasitic-rich advanced nodes |
| US response: further EDA or IP-core export restrictions | How much Washington reads this as a chokepoint leak |

The last row deserves emphasis, because the second-order effect may be the most important one. If Chinese AI labs convert model capability into design productivity fast enough, the EDA embargo starts to look less like a wall and more like a forcing function — the constraint that pushed the ecosystem to build the agent layer first. If the agent layer generalizes, it does not stay in China: every EDA vendor on Earth, including Synopsys and Cadence, now has a reason to expose programmable low-level APIs to machine customers rather than guarding GUI workflows. The coalition assembled in Shanghai in December could end up dragging the entire industry, willing or not, into the agent-native era.

## What People Are Saying

The reaction across Chinese engineering communities and global semiconductor circles split less along nationality lines than along a simpler fault: people who have taped out chips, and people who have not.

> **@silicon_watch (semiconductor analyst, 41K followers)**: "Everyone's quoting the 88.7%. The number that matters is 8.5 seconds per schematic. If batch conversion of classic topologies is that cheap, the training-data flywheel for analog AI is already spinning. The benchmark is marketing. The conversion pipeline is the product." — "所有人都在引用88.7%。真正重要的数字是每个原理图8.5秒。如果经典拓扑的批量转换成本这么低，模拟AI的训练数据飞轮已经在转了。基准测试是营销，转换管道才是产品。"

> **老白 (20-year analog designer, Zhihu)**: "说句泼冷水的话，55nm、130nm工艺上做模拟设计，我带的实习生也能闭环一部分任务。真正难的是16nm以下，寄生效应和失配会把现在的agent全部打回原形。但我也得承认，六个月从6%到88.7%，这个斜率我从来没见过。我们当年学模拟电路是十年出师，它六个月。" — "A dose of cold water: at 55nm and 130nm, some of what the agent does, my interns can close too. The real fight is below 16nm, where parasitics and mismatch will send every one of these agents back to square one. But I'll admit — from 6% to 88.7% in six months is a slope I've never seen. It took us ten years to train an analog designer. It took M4 six months."

> **@dr.eda.researcher (compute researcher)**: "The arXiv place-and-route paper and the MiniMax announcement landing within 24 hours of each other is not a coincidence. Multiple groups are hitting the same wall from different directions and reporting the same finding: scaffolding buys you hours, base-model capability buys you convergence. The EDA incumbents should be taking notes." — "arXiv的布局布线论文和MiniMax的 announcement 在24小时内相继发布并非巧合。多个团队从不同方向撞上同一堵墙，得出相同结论：脚手架买到的是时间，基座模型的能力买到的是收敛。EDA巨头们该做笔记了。"

> **Maya Chen (VC, hard-tech fund)**: "The capex angle is the sleeper story. If model-driven design lets Chinese labs extract 2-3x more architectural exploration per engineer, the effective talent shortage in semiconductors partially disappears. We underwrite teams, not tools. This changes what we underwrite." — "资本开支角度才是被忽视的故事。如果模型驱动的设计让中国芯片团队每位工程师的建筑探索效率提升2-3倍，半导体人才短缺就部分消失了。我们投资的是团队而非工具，这将改变我们的投资逻辑。"

> **@fpga_dude (hardware engineer)**: "Bit-for-bit identical across 49.2 million stimuli on FPGA is quietly the most impressive claim in the whole announcement. Anyone can generate a layout. A layout that provably computes what the algorithm says, on real hardware, at 100MHz — that's engineering." — "FPGA上4920万组测试激励逐位一致，是整个发布中最令人印象深刻却最不起眼的说法。生成布局谁都会，但一个能在真实硬件上以100MHz确定性运行的布局，这才是工程。"

> **晶圆上的猫 (Weibo user)**: "大模型设计芯片，芯片跑大模型，大模型再设计更好的芯片。这个循环跑起来的话，人类工程师的位置在哪里？答案可能在MiniMax自己那句话里：生成越便宜，验证越值钱。以后最贵的不是写代码的人，是签核的人。" — "Models design chips, chips run models, models design better chips. If this loop spins up, where do human engineers sit? The answer may be in MiniMax's own line: the cheaper generation gets, the more valuable verification becomes. The most expensive person won't be the one writing code — it'll be the one signing off."

## The Bottom Line

Strip away the benchmark theater and the strategic symbolism, and the December announcements reduce to one durable insight, stated plainly in MiniMax's own write-up: *the cheaper generation becomes, the more valuable verification becomes.* Models are getting good at proposing — design spaces explored at machine speed, topologies churned out in seconds, RTL drafted and revised against real tool feedback. The scarce resource is shifting to the deterministic discipline of proving that a proposal is correct, closed in timing, and safe to manufacture. That is EDA's deepest moat, and it is why the company insists agents will not replace the toolchain but will, instead, finally give the toolchain a reason to evolve.

For two decades the question hanging over Chinese semiconductors was how to replicate Synopsys. The answer arriving from Shanghai looks nothing like a replica. It looks like a bet that the next EDA will not be designed for human engineers at all — and that the first ecosystem to make that transition, adequate tools plus frontier models plus a closed reinforcement loop, might matter more than the best tools plus no models at all. The 55nm accelerator on an FPGA board in a Shanghai lab is a small chip with a large message: the loop already closes. The only open question is how fast it scales.

---

*Related reading: [China's Looped Model Revolution: When Architecture Became a Policy Weapon](/blog/china-looped-model-revolution-nvidia-recurrent-depth-architecture-2026/) · [NVIDIA's China Retreat and Huawei's 2-Million-Chip Gamble](/blog/nvidia-china-retreat-huawei-2-million-chip-gamble-2026/) · [Trump Signs the Export Controls Act: China's Chip Stimulus](/blog/export-controls-act-trump-signs-china-chip-stimulus-2026/) · [China Telecom's 285B Xing4.1-Preview and the Ascend Frontier](/blog/china-telecom-xing41-285b-ascend-frontier-model-2026/)*
