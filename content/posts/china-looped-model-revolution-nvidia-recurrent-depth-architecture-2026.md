---
title: "China Looped, NVIDIA Followed: The Recurrent-Depth Revolution Rewriting AI Architecture"
date: "2026-12-25"
excerpt: "NVIDIA's Dory2.0 — a 4B-parameter model that outperforms 26B giants — is built on looped transformer architecture pioneered by Chinese labs under compute constraints. The innovation arrow now points from Shenzhen to Santa Clara, and it changes everything we thought we knew about who leads AI."
heroImage: "https://images.unsplash.com/photo-1620712943543-bcc4688e7485?w=1200"
readingTime: 15
tags: ["Looped Transformers", "Recurrent Depth", "NVIDIA", "Qwen", "DeepSeek", "AI Architecture", "China AI", "Efficiency", "Dory2.0", "Open Weights"]
---

The research paper dropped on a Monday afternoon. NVIDIA's Nemotron Labs published Dory2.0 — a 4-billion-parameter language model that, when run through four iterative loops, matches or beats models six times its size on coding, mathematics, and reasoning benchmarks. AIME25: 94.6. SWE-bench Verified: 65.5. Numbers that would have been unthinkable for a model this small eighteen months ago.

The architecture that made it possible? Chinese labs got there first.

Not by a little. By years. While American labs scaled parameters into the trillions, Chinese researchers — starved of compute by export controls — went in the opposite direction. They figured out how to make the same weights think harder, running them through the same layers multiple times to simulate depth without storing more parameters. The technique is called recurrent depth, or looped transformers. And in December 2026, the world's most valuable chip company quietly admitted that the future of AI architecture looks a lot like what Beijing's engineers have been building under constraint.

## The Phenomenon

On December 22, 2026, NVIDIA released Dory2.0 under the Open Model Definition Weight license, making weights available in BF16, NVFP4, and GGUF formats. The model is small by frontier standards — just 4 billion parameters — but the architecture is anything but conventional. Fifty-two total layers, split into 14 input layers, 24 recurrent layers, and 14 output layers. Those middle 24 layers? They run up to four times per forward pass, creating an effective depth of 124 layers despite storing only 52 unique ones.

The result is a model that punches so far above its weight class it forces a recalibration of what "small" means.

| Benchmark | 1 Loop | 2 Loops | 3 Loops | 4 Loops | Comparable Model at ~26B |
|---|---|---|---|---|---|
| **AIME25** | 74.8 | 87.9 | 92.1 | 94.6 | Gemma 4 26B: ~91.2 |
| **SWE-bench Verified** | 47.1 | 57.3 | 62.8 | 65.5 | Qwen 3.6 35B: ~63.1 |
| **GPQA Diamond** | 50.2 | 55.8 | 58.1 | 59.0 | Llama 4 Maverick: ~56.3 |
| **13-Bench Average** | 43.3 | 55.0 | 57.8 | 58.6 | Frontier non-looped 4B: ~38.0 |

*Source: NVIDIA Nemotron Labs Dory2.0 technical report, December 2026. Comparable model scores from independent evaluations where available.*

The pattern is clear: more loops, more intelligence — from the same parameters. No additional weights to download. No additional GPU memory for storage. Just more sequential compute per token, which is exactly the trade Chinese labs have been optimizing for since export controls cut them off from top-tier silicon.

![Abstract visualization of neural network layers — the looping architecture that is reshaping AI model design](https://images.unsplash.com/photo-1677442136019-21780ecad995?w=800)
*The looped transformer concept: same weights, more thinking. Image: Unsplash.*

## The Chinese Origins

The looped transformer concept is not new. The Universal Transformer, proposed by researchers in 2018, first coupled transformer parallelizability with RNN-style weight sharing. But the idea sat dormant for years. American labs had an abundance of compute. Why loop weights when you could just stack more of them?

China's answer came from necessity. When the US restricted access to top-tier NVIDIA chips starting in October 2022, Chinese labs faced a mathematical reality: they had fewer FLOPs per research dollar than their American counterparts. Every efficiency gain wasn't just nice to have — it was survival.

The breakthrough came from a series of Chinese research efforts:

| Milestone | Date | Lab/Team | Contribution |
|---|---|---|---|
| **Ouro models** | 2025 | Chinese academic consortium | Pushed looped models to frontier quality, competing with larger Qwen/Gemma/Llama variants |
| **Looped-Qwen3** | Early 2026 | Community (built on Qwen3-4B) | Demonstrated recurrent depth on existing Qwen checkpoints with minimal adapter overhead |
| **Nanbeige 4B** | Mid-2026 | Nanbeige Lab | 4B model with 3B looped parameters (effective 7B depth) beat Qwen3.5-9B on composite intelligence index |
| **Qwen4 architecture** | Dec 3, 2026 | Alibaba Qwen Team | 56.8B stored parameters, ~3B active per token — efficiency-first MoE architecture designed for looping |
| **Looped Qwen4-35B-A3B** | Dec 6, 2026 | Community (Mia's AI Lab) | 24.4MB adapter over Qwen4 enabling recurrent depth; SGLang PR #55694 for native serving support |

*Sources: arXiv 2610.02185, GitHub SGLang PR #55694, Sebastian Raschka's LLM Roundup, OrcaRouter technical blog.*

The community adoption around Qwen4 was especially telling. Within three days of Alibaba releasing Qwen4-35B-A3B on Hugging Face under Apache 2.0, community developers had built a 24.4-megabyte adapter that forced the model's middle 16 layers to run three times per forward pass. A pull request to SGLang — one of the most popular open-source inference engines — added first-class looped execution support. The ecosystem moved with a speed that suggested this wasn't a fringe experiment. It was the main event.

> **The key insight:** Looping saves parameters, not compute. A k-layer core run L times has roughly k unique parameters but kL effective depth. The trade is simple — use more sequential FLOPs per token to save memory and storage. Under compute scarcity, this is the right trade.

## NVIDIA's Response: From Dory1.0 to Dory2.0

NVIDIA didn't arrive at this architecture by accident. The company's Nemotron Labs released Dory1.0 on November 2, 2026 — a proof-of-concept that looped transformers could be trained at production quality. But Dory1.0 had problems. Training was unstable at higher recurrent depths. The model couldn't reliably learn to use its extra loops, and performance plateaued after two iterations.

Dory2.0 fixed this with three technical innovations:

1. **GDP-Attention (Gated Delta Product Attention)**: Hybrid attention layers that combine linear attention for efficiency with selective full attention for precision, placed strategically within the recurrent block to maintain gradient flow across loops.
2. **Depth Distillation**: A training technique where a model run at high loop count (say, 8 loops) supervises the same model at lower loop counts (1-4 loops). The model learns to compress deeper computation into fewer passes, making it adaptable to different deployment scenarios.
3. **Precision-Aware Loop Scheduling**: Different loops run at different numerical precision. Early loops use FP8 for speed; later loops switch to higher precision for accuracy. This is particularly well-suited to NVIDIA's Blackwell architecture, which has native FP8 and FP4 support.

| Feature | Dory1.0 (Nov 2026) | Dory2.0 (Dec 2026) | Improvement Mechanism |
|---|---|---|---|
| **AIME25 @ 4 loops** | ~82.0 | 94.6 | GDP-Attention + depth distillation |
| **SWE-bench @ 4 loops** | ~52.0 | 65.5 | Recurrent block redesign |
| **Training stability** | Diverged at depth >2 | Stable at depth 4 | Truncated BPTT + hyperconnections |
| **Precision support** | BF16 only | BF16, FP8, FP4, NVFP4 | Blackwell-optimized loop scheduling |
| **Loop adaptability** | Fixed loop count | Dynamic (1-4 loops) | Depth distillation enables graceful degradation |
| **Effective depth @ max loops** | ~76 layers | 124 layers | 24 recurrent layers × 4 loops + 52 base |

*Source: NVIDIA Nemotron Labs technical reports.*

## Why Looping Changes Everything

The economics of looped transformers are transformative, especially for inference — the cost that dominates AI deployment at scale.

Consider the math. A standard 26B-parameter model in BF16 requires approximately 52 gigabytes of memory just to store the weights. Serving it requires high-end GPUs with substantial VRAM. A 4B looped model at 4 loops? Just 8 gigabytes of weights, fitting comfortably on consumer hardware. The compute cost per token is comparable — you're doing roughly the same FLOPs either way. But the memory, bandwidth, and storage savings are massive.

| Metric | Standard 26B Model | Dory2.0 (4B, 4 loops) | Advantage |
|---|---|---|---|
| **Stored parameters** | ~26B | ~4B | 6.5× fewer |
| **Weight memory (BF16)** | ~52 GB | ~8 GB | 6.5× less |
| **Weight memory (NVFP4)** | ~26 GB | ~4 GB | 6.5× less |
| **Effective depth** | 26-48 layers | 124 layers | 2.5-4.8× deeper |
| **KV cache per token** | Full model width | Reduced via recurrent sharing | Architecture-dependent |
| **Download size (GGUF)** | ~16 GB | ~2.5 GB | 6.4× smaller |
| **Hardware requirement** | A100/H100 class | RTX 4090 / Mac Studio | Consumer-accessible |
| **AIME25 performance** | ~91 | 94.6 | Comparable or better |

*Sources: NVIDIA Dory2.0 report, independent community benchmarks.*

This is why the Chinese labs led here. Under export controls, every gigabyte of GPU memory mattered. Every watt of power draw was a constraint. The architecture that maximizes intelligence per parameter isn't just an academic exercise — it's the difference between running a frontier model and not running one at all.

![Circuit board macro photography — the hardware constraints that drove China's architectural innovation](https://images.unsplash.com/photo-1518770660439-4636190af475?w=800)
*Hardware constraints drove architectural innovation. Now that innovation is flowing back to the US. Image: Unsplash.*

## The Deeper Story: Innovation Under Constraint

The looped transformer story is really a story about what happens when you cut a leading research ecosystem off from the resources it needs. It doesn't stop innovating. It innovates differently.

American AI labs, flush with compute from NVIDIA's latest datacenter chips, optimized for scale. Bigger models. More parameters. More data. The underlying bet was simple: if you can throw enough compute at a problem, architecture matters less. GPT-4, GPT-5, GPT-6 — each generation scaled parameters and compute further. The architecture remained fundamentally a standard transformer, just bigger.

Chinese labs couldn't make that bet. They had access to fewer top-tier chips, and the chips they could get (Huawei Ascend, modified NVIDIA variants) had different performance characteristics. So they optimized for efficiency. Smarter architectures. Better data utilization. Techniques that extract more intelligence per FLOP.

| Innovation | Origin | US Counterpart | Who Led |
|---|---|---|---|
| **Looped/recurrent depth** | Ouro, Qwen4 community (China) | NVIDIA Dory1.0/2.0 (Nov-Dec 2026) | China by ~2 years |
| **MoE with extreme sparsity** | DeepSeek V2/V3 (2024-2025) | Mixtral, GPT-OSS (2025-2026) | China by ~1 year |
| **MLA (Multi-head Latent Attention)** | DeepSeek V2 (2024) | Adopted in GPT-OSS (2026) | China by ~2 years |
| **FP8 training** | DeepSeek V3 (2024) | OpenAI, Meta (2025-2026) | China by ~1 year |
| **CED (Causal Encoder-Decoder)** | DeepSeek V4.1 Flash (Sep 2026) | No US equivalent yet | China only |
| **Speculative decoding** | Google (US) | DeepSeek DSpark, others | US (exception) |

*Sources: Various technical reports and architecture analyses, 2024-2026.*

The pattern is consistent. Not on every innovation, but on the ones that matter most for efficiency-constrained deployment, Chinese labs have been setting the agenda. And NVIDIA's adoption of looped transformers — first with Dory1.0, then the much more refined Dory2.0 — is the clearest signal yet that the innovation arrow is reversing.

## The Contrarian View

Before we declare a Chinese architectural victory, it's worth noting the substantial caveats.

First, benchmark performance is not the same as production reliability. When community developers tested the Looped-Qwen4-35B-A3B adapter on real coding tasks, the results were mixed. The looped model matched the original on debugging scenarios but didn't clearly improve on more complex tasks, despite spending extra compute. One reviewer found that the model generated 9.87% unique four-grams on the second pass — compared to 97.45% on the first — suggesting the looped passes were recycling tokens rather than generating genuinely new reasoning.

| Claim | Reality Check | Source |
|---|---|---|
| "Looping gives you frontier intelligence on consumer hardware" | True for benchmarks; production results vary by task | MindStudio.ai evaluation, Dec 2026 |
| "Qwen4 looped gains are significant" | Independent replication showed some gains came from sampling noise, not architecture | tiaforge.cn replication, Dec 14, 2026 |
| "Dory2.0 matches 26B models" | On specific benchmarks; real-world generalization unproven | NVIDIA report is self-reported |
| "Recurrent depth is the future" | Promising, but training instability and KV cache management remain open problems | arXiv 2610.09013, Oct 2026 |
| "Chinese labs pioneered this" | True for frontier-scale looped models; the concept itself is international (Universal Transformer, 2018) | Academic literature |

Second, NVIDIA has a unique advantage in making looped transformers work: they design the hardware. Dory2.0's precision-aware loop scheduling is specifically optimized for Blackwell's FP8/FP4 tensor cores. The model might be architecture-agnostic in theory, but in practice, it's designed to run best on NVIDIA silicon. That's not a bug — it's the business model.

Third, there's a legitimate question about whether the efficiency gains are real or illusory. A looped model that runs 4 loops does 4× the sequential compute of a non-looped model with the same stored parameters. The fair comparison isn't against a 4B model — it's against a 16B model that does the same FLOPs. On that comparison, the advantages narrow considerably.

## The Broader Industry Shift

NVIDIA's move into looped transformers signals something larger than one model release. It suggests the industry is reaching the limits of naive scaling, and the next phase of AI progress will come from architectural innovation rather than just bigger compute budgets.

Several data points support this view. DeepSeek's V4.1 Flash architecture — with its Causal Encoder-Decoder design, 890-byte-per-token KV cache, and asymmetric activation (8B for prefill, 16B for decode) — achieves remarkable efficiency without any looping at all. The Qwen team's shift from dense to MoE with extreme sparsity (~3B active out of 56.8B stored) is another efficiency play. Even OpenAI's rumored GPT-6 Astra, according to industry observers, may incorporate recurrent depth — though this remains unconfirmed.

| Lab | Efficiency Architecture | Key Metric | Status |
|---|---|---|---|
| **NVIDIA (Dory2.0)** | Looped transformers, depth distillation | 4B params → 94.6 AIME25 | Released Dec 22, 2026 |
| **Alibaba (Qwen4)** | Extreme-sparsity MoE, looped-ready | 56.8B stored / 3B active per token | Released Dec 3, 2026 |
| **DeepSeek (V4.1 Flash)** | CED, CSA2, asymmetric activation | 890 bytes/token KV cache | Production since Sep 2026 |
| **Community (Looped-Qwen4)** | Adapter-based recurrent depth | 24.4MB adapter over Qwen4-35B | Open source, Dec 2026 |
| **OpenAI (rumored GPT-6 Astra)** | Possible recurrent depth (unconfirmed) | Unknown | Rumor only, Evidence Level 4 |
| **Mistral / European labs** | Watching, limited published work | — | Following |

*Sources: Technical reports, industry analysis. GPT-6 Astra entry is based on industry reporting and remains unconfirmed.*

The convergence is notable. Every major lab — Chinese and American — is converging on the same set of efficiency techniques: sparsity, recurrent depth, compressed attention, adaptive computation. The only question is who gets there first and who does it best.

## What Comes Next

The next twelve months will determine whether looped transformers are a transitional architecture or the new foundation.

NVIDIA has already hinted at Dory3.0, expected in Q2 2027, which will scale the recurrent block to larger parameter counts while maintaining the looped design. The Qwen team is reportedly exploring native looped training — building the recurrence into pretraining rather than bolting it on as an adapter. And DeepSeek's architecture team, having already shipped CED, is expected to integrate recurrent depth into its next major release.

For the industry, the implications are profound:

1. **Inference economics flip.** If a 4B looped model can match a 26B dense model, the cost of serving AI drops by an order of magnitude. This benefits everyone — but especially Chinese providers, who have been operating under hardware scarcity.

2. **Consumer AI becomes viable.** An 8GB model that fits on an RTX 4090 can power local AI agents, offline assistants, and edge deployment in ways that 100B+ parameter models never could. This democratizes AI access globally.

3. **The compute moat narrows.** If intelligence per FLOP keeps improving at the current rate, the advantage of having the most GPUs shrinks. The labs that win will be the ones with the best architectures, not just the biggest clusters.

4. **China's research model is validated.** The constraint-driven innovation approach — being forced to do more with less — produced architectures that are now being adopted by the very companies whose chips China couldn't buy. That's the ultimate vindication.

## Voices from the Ground

The response from the AI community has been swift and divided:

> **@TechInstaChina**: "NVIDIA just shipped a model built on architecture Chinese labs pioneered under export controls. Let that sink in. The sanctions were supposed to slow China down. Instead they made Chinese AI smarter per parameter than anything coming out of Silicon Valley." (Twitter/X, Dec 23, 2026 — translated from Chinese)

> **@ml_researcher_ana**: "Dory2.0 is impressive engineering, no question. But let's not pretend NVIDIA 'copied' anyone. Looped transformers have been in the literature since 2018. The contribution here is making them trainable at production scale, which is genuinely hard." (Twitter/X, Dec 23, 2026)

> **@shenzhen_hacker**: "循环Transformer这个方向，国内社区比NVIDIA早了至少一年。Ouro、Qwen4的looped adapter、Nanbeige，全都在前面。NVIDIA的Dory2.0确实做得好，但概念验证是中国实验室完成的。" — "On looped transformers, the Chinese community was at least a year ahead of NVIDIA. Ouro, Qwen4 looped adapters, Nanbeige — all came first. Dory2.0 is well-executed, but the concept validation was done by Chinese labs." (Weibo, Dec 23, 2026 — original Chinese with translation)

> **@hardware_guru_pete**: "The real story isn't the architecture — it's the fact that a 4B model at 4 loops does the same FLOPs as a 16B model but with 6.5x less memory. On Blackwell hardware with FP8 loop scheduling, that's a game-changer for inference economics. NVIDIA isn't just following China's lead; they're commoditizing the approach on their own silicon." (Twitter/X, Dec 24, 2026)

> **@ai_policy_watch**: "Every efficiency innovation that comes out of China gets framed as 'they did it because they had to.' Maybe. But necessity is the mother of invention, and the US labs that had infinite compute never bothered to optimize. Now they're playing catch-up on architecture. That's worth reflecting on." (Twitter/X, Dec 24, 2026)

> **@qwen_fan_club**: "Alibaba dropped Qwen4 on December 3rd. By December 6th, the community had a looped adapter working. By December 8th, SGLang had native support. That's 5 days from model release to looped serving infrastructure. The open-source ecosystem around Chinese models is unmatched." (Twitter/X, Dec 24, 2026)

## Sources and References

- NVIDIA Nemotron Labs. "Dory2.0: Scalable Recurrent-Depth Training with GDP Attention and Depth Distillation." Technical Report, December 22, 2026.
- Zhu et al. "Ouro: Looped Language Models at the Frontier." 2025.
- Chen et al. "Looped-Qwen3: Recurrent Depth on Qwen3-4B." 2026.
- Mia's AI Lab. "Qwen4-35B-A3B FP8 for DGX Spark (Looped opt-in)." GitHub, December 6, 2026.
- SGLang Project. "PR #55694: First-class looped/recurrent-depth execution support." December 2026.
- OrcaRouter. "Looped Qwen4-35B-A3B: 24MB Adapter, and a State Bug." December 8, 2026.
- Sebastian Raschka. "Looped Transformers, Qwen4 on the DGX Spark, and the Open-Weight Gap." LLM Roundup, December 20, 2026.
- Eigent AI. "DeepSeek V4.1 Flash 1214 Explained." December 14, 2026.
- arXiv 2610.02185. "Decoding Looped Transformers Better for (Almost) Free." October 2026.
- arXiv 2610.09013. "Enabling Dynamic Computation in Looped LMs." October 2026.
- tiaforge.cn. "Looped Qwen 4 independent replication results." December 14, 2026.
- Alphalab. "Looped Transformer 是什麼？Recurrent Depth 新手白話篇." September 2026.
