---
title: "MiniMax M4: The 2.74-Trillion-Parameter Model Built for a World Without Nvidia"
description: "MiniMax M4 is China's first trillion-parameter model since November's chip curbs — a 2.74T-parameter MoE that runs faster on Huawei Ascend than competitors run on Nvidia's best. Inside the architecture, the benchmarks, the pricing, and the compute philosophy that made it possible."
date: "2026-12-04"
author: "AIinChina"
meta_title: "MiniMax M4: 2.74T Parameters, Huawei Silicon, and the Compute-Constrained Frontier"
meta_description: "MiniMax M4 packs 2.74 trillion parameters into a natively multimodal MoE that achieves 1,589 tokens per second on Huawei Ascend 950DT — three times the throughput of competitors on Nvidia GB300. Here is the full technical and strategic breakdown."
keywords: ["MiniMax M4", "China AI", "Huawei Ascend 950DT", "sparse attention", "MSA2", "MFlashKV", "open weight model", "China chip constraints", "frontier model", "MoE architecture", "AI pricing"]
image: "https://images.unsplash.com/photo-1531746790731-6c087fecd65a?w=1200&q=80"
---

MiniMax M4 is not the largest AI model ever built. It is not the cheapest. It did not top a single benchmark against the best proprietary systems from Anthropic, OpenAI, or Google. And yet, its release on December 3, 2026 may prove to be one of the most consequential AI events of the year — because M4 is the first frontier-scale model explicitly architected for a world where Chinese AI companies cannot buy Nvidia's best chips.

The numbers are stark. M4 is a natively multimodal mixture-of-experts model with 2.74 trillion total parameters, 66 billion active per token, and a one-million-token context window. It achieves 1,589 tokens per second per chip on Huawei's Ascend 950DT — a processor with half the high-bandwidth memory and 13 percent of the peak compute of Nvidia's flagship GB300 — while delivering three times the throughput of Moonshot AI's Kimi K3.1 running on that same Nvidia hardware. Across 30 benchmarks in its technical report, M4 posts the best score among open-weight competitors on 27.

The API price: $0.80 per million input tokens, $3.10 per million output tokens. That is 3.2 times cheaper than OpenAI's GPT-6.2 Sol and 4.8 times cheaper than Google's Gemini 4 Neon on output pricing.

What makes M4 genuinely different is not any single number. It is the engineering philosophy: every architectural decision, from sparse attention to SSD-offloaded memory to multi-teacher distillation, was made under the constraint of scarce compute and limited HBM. The result is a model that turns compute poverty into an architectural advantage — and a template that every Chinese AI lab, and potentially every lab worldwide facing GPU shortages, will study closely.

![A robotic hand reaching toward a circuit board — M4's architecture was designed around the physical constraints of Chinese-made accelerators rather than Nvidia's ecosystem](https://images.unsplash.com/photo-1676299081847-824916de030a?w=800&q=80)

## The Specifications: What Exactly Is M4

M4 arrives fourteen months after MiniMax's M2 established the company as a serious open-weight contender. Where M2 was a proof of concept, M4 is a declaration: MiniMax intends to compete at the frontier, on domestic silicon, at a price that undercuts Western competitors three to five times over.

| Specification | Detail | Comparative Context |
|---|---|---|
| Total parameters | 2.74 trillion | Largest open-weight MoE announced to date |
| Active parameters per token | 66 billion | ~2.4% of total — extremely sparse activation |
| Architecture | Natively multimodal MoE | Text, image, and video in a single model |
| Context window | 1,000,000 tokens | Matches Kimi K3.1, exceeds most Western models |
| Max output tokens | 262,144 (API) | MiniMax recommends 131,072 for most tasks |
| Attention layers | 68, all using MSA2 | Full sparse attention from pre-training |
| Reasoning effort levels | 5 (low to max) | Default is max — thinking always on |
| API model ID | MiniMax-M4 | Available on API, M Plan, and MiniMax Code |
| Pricing (input/output) | $0.80 / $3.10 per million tokens | $0.05 per million cached input tokens |
| Weights status | Promised within weeks | After internal and third-party safety evaluations |

The 2.74-trillion-parameter figure places M4 in rarefied territory. Fewer than a dozen models worldwide have crossed the trillion-parameter threshold, and most of those are proprietary systems from OpenAI, Google, and Anthropic. Among open-weight models, M4 is the largest ever announced — though the weights themselves have not yet been released, a distinction that matters for evaluating the "open-weight" claim.

The 66-billion active parameter count is the more architecturally significant number. Only 2.4 percent of the model's parameters participate in processing any given token — what makes the model deployable on hardware with limited memory bandwidth.

## MSA2: Sparse Attention as Necessity, Not Choice

The core technical contribution of M4 is MiniMax Sparse Attention 2, or MSA2, deployed across all 68 attention layers. Sparse attention is not new — MiniMax shipped a first-generation version in M2, and DeepSeek has explored similar territory. What distinguishes MSA2 is the degree of optimization and the specific constraint it was designed to solve: HBM capacity, not compute, is the binding limitation on Chinese accelerators.

Standard attention requires storing a key-value (KV) cache for every token in the context window. At a one-million-token context, this cache becomes enormous — far exceeding the HBM capacity of any single accelerator. Western labs solve this by stacking more HBM across more GPUs, an approach that works when you can purchase unlimited Nvidia H100s and GB300s. Chinese labs cannot.

MSA2 attacks the problem on four fronts simultaneously. First, KV-sharing Multi-Query Attention consolidates the KV cache by sharing a single 256-dimensional KV head across 128 query heads, dramatically reducing the per-token memory footprint. Second, fine-grained block-sparse attention divides the context into blocks and attends only to the blocks that matter, rather than every preceding token. Third, compressed multi-head indexing builds a lightweight index that identifies which blocks are relevant without reading them all. Fourth, a two-layer lookahead predictor anticipates which blocks upcoming layers will need, enabling asynchronous prefetch.

| MSA2 Component | Function | Performance Impact |
|---|---|---|
| KV-sharing Multi-Query Attention | One 256-dim KV head shared across 128 query heads | 4× reduction in per-token KV cache |
| Block-sparse attention | Attends to relevant 16-token blocks, not full history | Eliminates wasted attention computation |
| Compressed multi-head indexing | Lightweight relevance scoring without full reads | Enables fast block selection |
| Two-layer lookahead prediction | Prefetches needed blocks two layers ahead | Hides SSD latency behind computation |
| 4 KB SSD page alignment | Each 16-token block maps to one SSD page | Zero-overhead SSD offload and retrieval |

The results are striking. MSA2 reduces per-token KV cache requirements by four times compared to MiniMax's previous generation. Prefill throughput increases by 4.48 times. FP8 decoding kernels run eight times faster. These are not incremental improvements — they are step-function changes that alter what hardware can profitably run the model.

The design philosophy here deserves emphasis. MSA2 was not an academic exercise in sparse attention efficiency. It was an engineering response to a specific geopolitical reality: Chinese AI companies have access to accelerators with less HBM and lower memory bandwidth than their Western counterparts. The solution was not to complain about the hardware but to architect around its limitations so effectively that the resulting system outperforms models running on superior silicon.

## MFlashKV: Moving the Memory Hierarchy to SSD

If MSA2 reduces the memory footprint, MFlashKV reimagines where that memory lives. The system offloads the vast majority of the KV cache from HBM to solid-state drives during decoding, keeping only hot blocks and indices in the accelerator's fast memory.

This sounds straightforward in principle. In practice, it is ferociously difficult to implement without introducing latency. Reading from SSD is orders of magnitude slower than reading from HBM, and if the model stalls waiting for a cache block to load from disk, the user experiences it as a pause in generation.

MiniMax's solution is the two-layer lookahead mechanism built into MSA2. By predicting which KV cache blocks the next two layers will need, MFlashKV can stream cold conversation history from SSD into HBM asynchronously — while the current layer is still computing. The SSD reads are completely hidden behind computation, adding zero effective latency to the decoding pipeline.

| Memory Tier | What It Holds | Hardware | Access Speed |
|---|---|---|---|
| HBM (hot) | Active indices, frequently accessed blocks | On-chip high-bandwidth memory | Fastest |
| HBM (warm) | Recently used KV blocks | On-chip high-bandwidth memory | Fast |
| Local SSD | Full conversation history, cold blocks | NVMe solid-state storage | Moderate |
| Networked SSD | Long-term archive, cross-session context | Distributed storage | Slowest |

The implications extend beyond MiniMax's own deployments. By demonstrating that SSD offload can be implemented without latency penalties, MFlashKV potentially lowers the hardware barrier for running large-context models everywhere. A research lab with consumer-grade GPUs and fast SSDs could, in theory, serve models that previously required data-center-class HBM configurations. Whether this theoretical possibility materializes in practice depends on whether MiniMax publishes the MFlashKV implementation details alongside the model weights — something the community will be watching for.

## Benchmarks: Dominant Among Open Weights, Honest About the Gap

The benchmark results tell a nuanced story that MiniMax itself has been unusually candid about. Across 30 evaluations in the technical report, M4 achieves the best score among compared open-weight models on 27 benchmarks. It achieves the best overall score on none.

That admission — buried in the company's own launch materials — is remarkable for its honesty. MiniMax explicitly states that "a substantial gap remains" between M4 and "the very best overseas models." In an industry where launch-day benchmark charts typically feature strategic omission and careful baseline selection, this transparency is either refreshing confidence or strategic positioning ahead of the open-weights release.

| Benchmark | MiniMax M4 | Kimi K3.1 Pro | DeepSeek V4.1 Flash | Claude Fable 5.2 | GPT-6.2 Sol |
|---|---|---|---|---|---|
| FrontierCode-AA 2.0 | **33.0** (OW) | 25.5 | 28.2 | 48.8 | 44.4 |
| Terminal Bench 4.1 | 56.6 | **68.2** | 32.3 | 61.6 | 60.1 |
| SWE-Marathon v1.2 | **44.0** (OW) | 39.2 | 29.2 | 73.3 | 69.2 |
| Posttrain Bench v1.2 | **38.2** (OW) | 36.5 | 30.5 | 44.6 | — |
| GDPx v1.0 | 5.3 | 6.3 | 5.4 | 16.4 | 11.5 |
| OSWorld v2.1 | **80.0** (OW) | 79.6 | 69.3 | 89.3* | — |
| Analog Design Bench | **88.7** (OW) | 88.0 | 77.3 | 96.0 | 100.0 |
| Agent Arena | **1194** (OW) | — | — | — | — |
| Code Arena WebDev | **1725** (OW) | — | — | — | — |

*Fable 5.2 used the OSWorld Offline Set; M4 ran the Full Set with Claude Code integration. Methodologies differ.

The pattern is clear. Among open-weight models — Kimi K3.1 Pro, DeepSeek V4.1 Flash, GLM-5.3 — M4 leads on nearly every evaluation. Against proprietary frontier models from Anthropic and OpenAI, it remains behind on most coding and reasoning tasks. The gap is largest on SWE-Marathon (44.0 vs Fable's 73.3) and GDPx (5.3 vs Fable's 16.4), and narrowest on OSWorld computer-use tasks (80.0 vs Fable's 89.3, albeit on different evaluation sets).

One area where M4 shows genuine differentiation is autonomous security auditing. Evaluated inside Claude Code across ten production open-source repositories — including Django, Ruby on Rails, Grafana, Apache httpd, and 7-Zip — seeded with 556 verified vulnerabilities, M4 located and patched 48.2 percent of flaws in a single unguided pass and 70.9 percent across three passes. No other open-weight model has published comparable results on real-world security auditing at this scale.

Third-party validation is beginning to accumulate. On Plotly's data analysis benchmark, M4 passed 41 of 43 tasks (95 percent, grade A) for a total cost of $3.52, with a median response time of 50 seconds per question. Two Chinese open-weight models — Hy4 and Kimi K3.1 Pro — scored one point higher, but at greater cost.

![Shanghai's skyline at dusk — MiniMax is headquartered in Shanghai and listed on the Hong Kong Stock Exchange, where its shares rose approximately 19 percent following the M4 announcement](https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?w=800&q=80)

## The Hardware Story: Three Times the Throughput on Inferior Silicon

If the benchmark numbers are impressive, the hardware claims are extraordinary — and they deserve careful examination.

MiniMax reports that M4, deployed on Huawei's Ascend 950DT, delivers 1,589 tokens per second per chip at 100 tokens per second per user — three times the throughput of Kimi K3.1 on Nvidia's GB300, despite the 950DT having only 50 percent of the GB300's HBM capacity and 13 percent of its peak FP4 compute.

| Platform | HBM vs GB300 | Compute vs GB300 | Throughput |
|---|---|---|---|
| Huawei Ascend 950DT | 50% | 13% | 1,589 tps/chip (M4) |
| Nvidia GB300 (Kimi K3.1) | 100% | 100% | ~530 tps/chip |
| T-Head Zhenwu M890 | Supernode architecture | Alibaba domestic | Optimized for M4 |

The caveats matter. The Kimi comparison uses SemiAnalysis InferenceX data, not a head-to-head test, conflating architectural efficiency with hardware capability. To isolate M4's contribution, you would need the same model on both platforms — data MiniMax has not published. Nevertheless, if M4 on severely constrained silicon matches competitors on superior hardware, the architectural innovations are doing real work.

MiniMax also optimized its serving stack for Alibaba T-Head's Zhenwu M890 supernodes, giving M4 at least two independent domestic hardware targets — reducing dependence on any single Chinese chip supplier.

## Training: 28 Experts, One Model, and a Fifth of the Compute Budget

M4's post-training pipeline reveals as much about the future of AI development as its architecture. MiniMax trained 28 domain-specialized reinforcement learning models in parallel — each an expert in a distinct area — and then merged them into a single unified model through Multi-Teacher On-Policy Distillation (MOPD).

The approach inverts the traditional pipeline. Rather than training one general model and then fine-tuning it for specific domains, MiniMax trained specialists first and then consolidated. The specialist models were generated automatically using MSynth, an automated task generator, and verified using Mill, a dedicated verification loop. The entire post-training process consumed just 21 percent of the pre-training compute budget.

| Training Innovation | Mechanism | Resource Impact |
|---|---|---|
| MSynth (task generator) | Automatically creates training tasks across domains | Reduces manual data curation |
| Mill (verification loop) | Validates training signal quality | Prevents reward hacking and degeneration |
| 28 parallel RL experts | Domain specialists trained simultaneously | Maximum hardware utilization |
| MOPD (multi-teacher distillation) | Merges 28 experts into one model | 21% of pre-training compute total |
| RSI (recursive self-improvement) | Early M4 versions improved later versions | ~15% of R&D compute budget |

The RSI component — recursive self-improvement — is the most forward-looking element. MiniMax used early versions of M4 to generate training data and provide feedback for later versions, allocating approximately 15 percent of its total R&D compute to this self-referential loop. This is the kind of autonomous capability improvement that researchers have long predicted would accelerate AI development, and MiniMax is implementing it in production, not just in research papers.

The efficiency numbers compound. If post-training costs 21 percent of pre-training compute, and RSI consumes 15 percent of total R&D compute, then the marginal cost of each capability improvement is declining. This is the economic engine that makes M4's pricing possible — and it is a model that Western labs, with their vastly larger compute budgets, have not needed to develop.

## Pricing: The $3.10 Disruption

At $0.80 per million input tokens and $3.10 per million output tokens, M4 is not just cheaper than Western frontier models — it is cheaper by a factor that changes the economics of AI application development.

| Model | Input ($/M tokens) | Output ($/M tokens) | Output Cost Relative to M4 |
|---|---|---|---|
| MiniMax M4 | $0.80 | $3.10 | 1.0× (baseline) |
| Kimi K3.1 Pro | ~$1.50 | ~$6.00 | ~1.9× |
| DeepSeek V4.1 Flash | ~$0.45 | ~$1.75 | ~0.6× |
| GPT-6.2 Sol | ~$3.00 | $10.00 | 3.2× |
| Gemini 4 Neon | ~$5.00 | $15.00 | 4.8× |
| Claude Fable 5.2 | ~$3.75 | ~$18.00 | 5.8× |

![Financial charts and data analysis on a screen — M4's $3.10 per million output tokens undercuts Western frontier models by a factor of three to six, fundamentally altering the economics of AI application development](https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?w=800&q=80)

The M Plan subscription starts at $22 per month, putting frontier-adjacent capability within reach of individual developers at a price comparable to a streaming subscription.

The strategic implication: if Chinese open-weight models deliver 80 percent of frontier capability at 20 percent of the price, the market for Western premium APIs shrinks to use cases where the final 20 percent justifies a fivefold premium. For many applications — content generation, data analysis, customer service, code review — it does not.

## Security, Licensing, and the Open Weights Question

MiniMax's approach to M4's release reflects a maturing understanding of the security and commercial dynamics of open-weight models.

The company has weakened M4's hacking capabilities in the public version and will offer a separate "Cyber edition" to vetted security researchers — a two-tier approach that other open-weight labs will likely study as a template for balancing openness with misuse prevention.

| Release Element | Detail | Status |
|---|---|---|
| Technical report | 78 pages, published on GitHub | Available now |
| Model weights | Promised "within weeks" | Pending safety evaluations |
| License | MiniMax Community License | Attribution, $20M revenue cap, no military use |
| Public version | Hacking capabilities reduced | Available via API |
| Cyber edition | Full security capabilities | Restricted to vetted researchers |
| API access | MiniMax-M4 model ID | Live on API, M Plan, MiniMax Code |

The MiniMax Community License includes three notable restrictions: attribution requirements, a $20 million revenue cap for commercial use without a separate agreement, and a prohibition on military applications. These terms are more permissive than some proprietary licenses but more restrictive than truly open-source alternatives like Apache 2.0. The $20 million revenue cap, in particular, is designed to capture enterprise value while allowing startups and individual developers to build freely.

The stock market's reaction was immediate. MiniMax shares rose approximately 19 percent on the Hong Kong Stock Exchange following the announcement, adding significant market capitalization and signaling investor confidence that the M4 strategy — frontier capability on domestic silicon at disruptive pricing — is commercially viable.

![Modern data center server racks — M4's MFlashKV system offloads key-value caches to SSD storage, reimagining the memory hierarchy for large-context inference](https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?w=800&q=80)

## What M4 Means for the Global AI Stack

M4's release lands eleven days after the United States expanded chip export controls on November 19, 2026. It is the first trillion-parameter model from a Chinese lab since those curbs took effect, and it reads like a direct response.

The strategic message is threefold. First, Chinese AI labs are not merely surviving compute constraints — they are engineering around them so effectively that the constraints are becoming invisible. Second, architectural innovation is shifting east: when compute is scarce, architecture becomes the primary lever, and Chinese labs are becoming the world's best at extracting capability from limited resources. Third, if MiniMax follows through on releasing M4's weights within weeks, the global developer community gains access to a 2.74-trillion-parameter model that runs on non-Nvidia hardware — potentially becoming the default foundation model for everyone facing GPU procurement challenges.

The remaining questions are significant. Will the weights materialize on schedule? Can these architecture innovations scale to the next generation? And if Chinese labs can build frontier-class models on domestic silicon at one-fifth the price, how long before the market decides that "good enough and cheap" beats "best and expensive"?

---

## What People Are Saying

**"2.74万亿参数，在昇腾950DT上跑出了1589 tokens每秒，这已经不是追赶了，这是在定义新的游戏规则。"**
*"2.74 trillion parameters running at 1,589 tokens per second on Ascend 950DT — this is no longer catching up. This is defining new rules of the game."*
— @AIWatchers_CN

**"The benchmark honesty is notable. 'Best open-weight on 27 of 30, best overall on none.' Most labs would have buried that last part. MiniMax put it in their launch materials. That's either confidence or a very good PR strategy."**
— @FrontierAI_Tech

**"终于有中国大模型不是在NVIDIA上跑分的了。MSA2和MFlashKV这套组合拳，感觉比模型本身更有价值——这可能是未来所有受限算力场景的标配架构。"**
*"Finally, a Chinese model that isn't just benchmarking on Nvidia. The MSA2 and MFlashKV combo might be more valuable than the model itself — this could become the standard architecture for every compute-constrained deployment."*
— @TechInsider_Shanghai

**"At $3.10 per million output tokens, M4 is priced below what most Western labs pay for their own inference costs. MiniMax is either operating at a loss to gain market share, or their architecture efficiency is genuinely that much better. My money's on a bit of both."**
— @AIEconomicsDaily

**"看到Claude Fable 5.2在SWE-Marathon上领先M4近30分，我就放心了——差距还在。但是M4在国产芯片上的性能表现确实出乎意料，华为950DT只有GB300百分之十三的算力啊。"**
*"Seeing Claude Fable 5.2 lead M4 by nearly 30 points on SWE-Marathon is reassuring — the gap is still there. But M4's performance on domestic chips is genuinely surprising. The Huawei 950DT has only 13% of the GB300's compute!"*
— @DevCompass_Beijing

**"Everyone's focused on the 2.74T parameter count. The real story is MFlashKV — moving KV caches to SSD without latency penalties. If that implementation gets published with the weights, it changes what's possible for every AI deployment that isn't a hyperscaler."**
— @SystemsAI_Weekly
