---
title: "The 114GB Download That Runs Like a 3B: Inside Alibaba's Qwen4-35B-A3B"
description: "Alibaba's first open-weight Qwen4 model stores 56.8 billion parameters but activates only 3 billion per token. The result is the most technically unusual open model of the year — and a Rorschach test for where local AI is heading."
date: "2026-12-05"
author: "AIinChina"
image: "https://images.unsplash.com/photo-1676299081847-824916de030a?w=1200&q=80"
tags: ["Alibaba", "Qwen4", "Open Weights", "MoE", "Local AI", "Apache 2.0"]
---

At 02:45 UTC on December 3, 2026, a repository appeared on Hugging Face. No press release, no launch livestream, no teaser campaign. Just 33 safetensors shards totaling 56.8 billion parameters in BF16 precision, a tokenizer that requires `trust_remote_code=True`, and a model card dense enough to keep an infrastructure engineer reading for an hour.

By the time Alibaba's official announcement followed on December 4, the model — **Qwen4-35B-A3B** — had already hit the Hacker News front page, where it accumulated nearly a thousand upvotes and hundreds of comments from developers who had spent the night downloading, quantizing, and benchmarking it. Within 24 hours, community members had produced GGUF builds, llama.cpp integrations, and Unsloth quantization analysis charts. Simon Willison, who has reviewed virtually every significant open-weights release of the past two years, had it running at 84 tokens per second on an M5 MacBook Pro by the following morning.

The name tells you two numbers. The reality is more complicated — and more interesting.

Qwen4-35B-A3B is not the model most coverage suggests. It is not quite a "35B model," it is not quite a "3B-speed model," and it is not quite the laptop-friendly local AI story that early headlines implied. What it actually is: the most architecturally unconventional open-weights release of 2026, a model that stores 114 gigabytes of weights but reads only 3 billion parameters per token, and the first public window into how Alibaba plans to navigate a year when compute constraints are reshaping every AI lab's strategy.

This is the full picture — the architecture, the benchmarks, the honest gaps, and what the developer community discovered in the first 48 hours.

## The Spec Sheet: What Actually Shipped

The Qwen team published a model card that is unusually specific, which makes it easy to verify claims and easy to spot where the marketing framing diverges from the engineering reality.

| Attribute | Value |
|---|---|
| **Total stored parameters** | 56,823,261,843 (BF16, 33 shards) |
| **Language model parameters** | ~35B (the source of the name) |
| **N-gram embedding parameters** | ~20B (layer 2) |
| **Multi-token prediction head** | ~2B |
| **Active parameters per token** | ~3B (Qwen says "~3.8B") |
| **Architecture** | Sparse MoE + hybrid linear/sparse attention |
| **Experts** | 256 routed (8 active + 1 shared per token), intermediate dim 512 |
| **Layers** | 40, hidden size 2,048 |
| **Vocabulary** | 248,320 tokens (padded) |
| **Context window** | 1,048,576 tokens (native) |
| **Modalities** | Text, image, and video input → text output |
| **Reasoning modes** | Four effort levels: xhigh, high (default), low, off |
| **License** | Apache 2.0, no acceptable-use addendum |
| **Quantization builds** | Q4_K_M (~30 GB), Q6_K, Q8_0 (~57 GB) |
| **Day-0 framework support** | transformers, llama.cpp, vLLM, SGLang, TRL |

The gap between what you store and what you compute is the entire design. All 56.8 billion parameters must be resident in memory — that is the 114GB BF16 figure. But per token generated, the model activates only a tiny fraction: eight of 256 expert networks, one shared expert, the ~3 billion parameter language model stack, and the relevant rows of the n-gram embedding table. The result is decode throughput closer to a 3B dense model than a 35B one, at a memory footprint closer to a mid-sized dense model.

That trade — massive storage for minimal compute — is not new. It is the same bet made by every mixture-of-experts architecture from Switch Transformer onward. What makes Qwen4-35B-A3B unusual is *how* it spends that budget, and one design choice in particular that has no real precedent in mainstream open models.

## The Architecture: Four Unconventional Choices

### 1. Ten Million N-Grams Living in Layer Two

The strangest thing about this model is hiding in its second decoder layer. Ten million bigrams and trigrams — sequences of two and three consecutive tokens — are stored as learned embedding rows, hashed and indexed. Every token that passes through the model reads 16 of these rows: eight encoding the previous two tokens, eight encoding the previous three.

Think of it as memorized local context. Instead of computing relationships between recent tokens through attention (which costs compute), the model retrieves them from a lookup table (which costs storage). This is why the parameter count is 56.8B while the model calls itself "35B" — those 20 billion n-gram parameters are the memory bank that lets the rest of the model spend its compute budget on harder, longer-range reasoning.

No mainstream open-weights model has shipped with this design at this scale. The concept has roots in research on n-gram language models and retrieval-augmented architectures, but integrating it as a first-class layer inside a 40-deep transformer stack is an engineering decision that will be studied and potentially copied.

### 2. Hybrid Attention: Linear Meets Sparse

The backbone alternates between two attention mechanisms in a 3:1 ratio, repeated ten times through the stack. Three layers of **Gated DeltaNet** — a linear attention variant that maintains a compressed state rather than attending to every prior token — are followed by one layer of **Qwen Sparse Attention** (QSA), which does the kind of selective reading that long-context models need.

The QSA layer is the workhorse for the 1-million-token context window. It does not read every token in the window. Instead, an indexer groups tokens into sets of four, averages their keys, selects up to 512 of the most relevant groups, and then attends to the individual tokens within those groups — a maximum of 2,048 tokens plus a few at the tail. A million-token context with a bounded attention bill is the entire point.

This hybrid pattern — cheap linear attention for most layers, expensive sparse attention where it matters — is a direct response to the inference economics of 2026. Long context is table stakes for frontier models, but attending to every token in a million-token window is computationally ruinous. Qwen's answer is to make 75% of the layers effectively free at long context and concentrate the expensive work in the remaining 25%.

### 3. Gated Residual Streams

Four parallel residual streams start from four copies of the input embedding and are mixed by learned gates before each attention block and each expert block. Qwen calls this a "gated residual" mechanism. It lets a 40-layer network at hidden size 2,048 carry four independent update paths without quadrupling the model width — another storage-for-compute trade that keeps the active parameter count low while preserving representational depth.

### 4. Multi-Token Prediction as Speculative Decoding

A 2-billion-parameter multi-token-prediction (MTP) head is trained to generate multiple tokens per forward pass and is used for speculative decoding at inference time. Qwen claims a 22% generation speedup on an Apple M5 with three draft tokens under a Q4 quant. That is a vendor measurement on vendor-chosen hardware, but the community has broadly validated the speed gains through independent testing.

## The Honest Chart: Where It Wins and Where It Loses

Qwen published a twelve-panel benchmark chart comparing Qwen4-35B-A3B against three models: **Qwen3.8-Flash-Next** (its architectural predecessor, released in August as a preview of the Qwen4 design), **Qwen3.8-27B** (the dense model that developed a cult following among local AI enthusiasts), and **Inkling2 Mini** (an international competitor at similar scale).

The results are not a clean sweep. Against Qwen3.8-27B, the new model wins 10 of 12 tasks. Against Flash-Next — the model it is nominally replacing — it splits exactly down the middle: six wins, six losses.

**Where Qwen4-35B-A3B wins clearly:**

| Benchmark | Qwen4-35B-A3B | Qwen3.8-27B | Qwen3.8-Flash-Next |
|---|---|---|---|
| DeepSWE v1.1 | **61.8** | 42.2 | 58.7 |
| HealthBench Professional | **47.4** | 29.8 | 34.8 |
| VideoIndex | **52.9** | 51.9 | 51.4 |
| AutomationBench-AA | **57.9** | 48.2 | 55.9 |
| NL2Repo | **51.7** | 42.3 | 48.1 |
| ChartoGraphy | **27.8** | 27.8 | — |

**Where it falls short of its predecessor:**

| Benchmark | Qwen4-35B-A3B | Qwen3.8-Flash-Next | Gap |
|---|---|---|---|
| FrontierCode-AA 2.0 | 16.1 | **27.1** | -41% |
| Terminal Bench 4.1 | 21.2 | **24.2** | -12% |
| Work360 | 42.9 | **43.7** | -2% |
| APEX-Agents v1.1 | 59.0 | **61.0** | -3% |
| AA-Briefcase v1.1 (Elo) | 1,486 | **1,567** | -81 |
| GPQA | 86.9 | **91.7** | -5% |

The FrontierCode gap is the number worth sitting with. A 41% shortfall on long-horizon coding tasks against the model it nominally succeeds is an unusual launch shape. The most likely reading is deliberate specialization: Qwen4-35B-A3B is tuned for long-context comprehension and multimodal work, while the coding-agent ceiling is left to larger siblings in the Qwen4 family.

If your workload is repository-scale code editing, that is a reason to wait for the next release rather than migrate. If your workload is hour-long video analysis, hundred-page document processing, or medical text comprehension, the chart points firmly in the other direction.

The independent picture is starting to fill in. Artificial Analysis scored the model at 25 on their Intelligence Index v5.0.2 — up from 20 for Qwen3.8-27B, roughly on par with Mistral Large 4 (26), and just below Flash-Next (28). That places it squarely in "medium frontier" territory: not the best open model available, but firmly competitive at a fraction of the inference cost.

## The Local AI Paradox: What "Runs on Your Machine" Actually Means

Here is where the story gets complicated, and where the gap between launch coverage and reality is widest.

The 3-billion-active-parameter figure governs *compute* per token. It does not govern *memory*. All 56.8 billion parameters must be loaded into RAM or VRAM before the model generates a single token. The BF16 download is 114 GB — the size of a mid-tier dense model, not a lightweight local companion.

The quantization builds help. Q4_K_M lands in the low thirties of gigabytes: too large for a 24 GB graphics card (partial offload needed), tight but workable on 32 GB (with limited context headroom), and comfortable on 48 GB. Q8_0 at roughly 57 GB is a two-card job. The "runs on your laptop" story is really a "runs on your laptop if your laptop has 48 GB of unified memory" story.

That is not a criticism — it is a clarification. And the community's real-world numbers show why the model is still generating enormous excitement despite the memory requirements:

| Hardware | Quant | Speed | Context | Source |
|---|---|---|---|---|
| Apple M5 MacBook Pro | Q4_K_S (~36 GB) | 84 tok/s | Standard | Simon Willison (HN) |
| AMD Strix Halo (128 GB unified) | Q6 | 45 tok/s | 1M tokens | nolok (HN) |
| NVIDIA RTX 6000 | Q4 | >100 tok/s | Standard | jamesblonde via Reddit |
| 2× AMD R9700 | NVFP4 | 300 tok/s decode, 10k+ prefill | Standard | 3princip (HN) |
| Apple M4 (48 GB) | 4-bit via MLX | "Very usable" | Standard | lexoj (HN) |

For context: 100 tokens per second is roughly the speed of human reading. A model generating at that pace with frontier-adjacent intelligence, running entirely on local hardware, was science fiction eighteen months ago. The fact that it now ships under Apache 2.0 with no strings attached is why the HN thread hit 945 points.

## The Strategy: Why Apache 2.0 Matters More Than the Benchmarks

![The economics of open-weight AI are reshaping how labs compete for developers and enterprise adoption.](https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?w=800&q=80)

The license is the story that runs underneath the architecture. Qwen4-35B-A3B ships under Apache 2.0 — ungated, no acceptable-use addendum, no revenue cap, no commercial-use restriction. Anyone can download it, fine-tune it, deploy it in a product, and sell that product.

One Hacker News commenter, gopalv, captured why this matters: "Licensing is an underrated factor... The reason Qwen is the default 'let's play with fine-tuning' model is because the amount of money you need to spend on GPUs means a 20M revenue licensing cap feels 'any day now.' I feel like not enough interesting work uses Kimi or Llama anymore, it's all Qwen as first candidate."

That observation reflects a strategic reality. Meta's Llama models carry licensing terms that make enterprise legal teams nervous. Moonshot's Kimi models, while technically excellent, are not Apache-licensed. DeepSeek has opened some weights but with more restrictive terms. Qwen's consistent Apache 2.0 policy — maintained across every generation from Qwen2 through Qwen4 — has made it the default choice for developers and startups who need legal certainty alongside technical capability.

The timing is deliberate. Qwen4-35B-A3B arrives exactly one day after MiniMax shipped its M4 model — a 2.74-trillion-parameter giant that claims open-weight status but has not actually released its weights. The contrast is stark: one lab promises openness and delivers API access; the other drops 114GB of weights on Hugging Face at 2:45 AM and lets the community figure it out. In the court of developer opinion, the latter wins every time.

There is also a competitive-ecosystem play. Qwen3.8-27B developed an entire cottage industry of fine-tunes, LoRA adapters, and specialized variants. The model was small enough to train on consumer hardware and capable enough to be useful. Qwen4-35B-A3B occupies the same niche with better long-context handling and native multimodality. If the fine-tuning community migrates to Qwen4 the way it did to Qwen3, Alibaba gets something no amount of marketing can buy: thousands of developers building on its stack by default.

## The Global Picture: Where This Model Sits

![China's open-source AI strategy continues to produce models that compete globally on both capability and accessibility.](https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?w=800&q=80)

Qwen4-35B-A3B does not exist in isolation. It is the first public member of the Qwen4 family, which Alibaba has been teasing since November 11 when Qwen4-Max appeared as a preview on the company's Token Plan. The flagship Qwen4-Max — a much larger model available only via API — launched on November 16 at ¥10 per million input tokens and ¥30 per million output tokens (roughly $1.40 and $4.20 USD).

The 35B-A3B model is the open-weight complement to that gated flagship. It gives developers a way to experiment with the Qwen4 architecture — the hybrid attention, the n-gram embeddings, the sparse MoE design — without committing to Alibaba's API pricing or sending data to Alibaba's cloud.

Internationally, the model competes in the increasingly crowded "small but capable" tier. Inkling2 Mini (from a non-Chinese lab) is the most direct comparison at similar scale. Mistral's Large 4 scores slightly higher on the Artificial Analysis Intelligence Index but requires significantly more inference compute. DeepSeek's V4 Flash family offers comparable pricing through API access but has not released open weights in this size class.

What distinguishes Qwen4-35B-A3B is the combination: native 1M context (rare at this scale), native multimodality (text, image, and video), Apache 2.0 licensing, and day-one support across every major inference framework. No other model checks all four boxes.

## What's Missing: The Honest Gaps

Three things a careful evaluator would want are absent, and none of them is a scandal — the model is three days old.

**No hosted API price.** Open weights are free to download, but Alibaba has not published per-token rates for Qwen4-35B-A3B on its own cloud. The Qwen4-Max API is priced, but the 35B-A3B is not yet. Anyone quoting an API price for this model today is quoting a number that does not exist.

**Limited independent evaluation.** Artificial Analysis has scored the model, but most of the benchmark numbers still trace back to Qwen's own chart. The model has not been through the kind of multi-harness, multi-task independent evaluation that would settle whether the vendor-reported results hold up under neutral conditions.

**No separate safety report.** The model card documents the architecture and serving recipe in detail and says nothing about red-teaming, refusal behavior, or evaluation of harmful use. The one safety-adjacent result is a CyberDefense Bench of twelve held-out tasks where the base model scores 4 of 12 and two small adapters score 6 and 3 — a capability probe, not an assurance document.

There is also a practical configuration note from the model card itself: the video preprocessor's default `size` parameter is deliberately conservative to keep text and image inference cheap. For hour-scale video, you need to raise `longest_edge` to a value that corresponds to 224,000 video tokens. Left at the default, video quality will look worse than the benchmarks suggest — a trap for anyone who deploys without reading the fine print.

## What People Are Saying

**International reactions (Hacker News, r/LocalLLaMA):**

> "This model outperformed Qwen3.8 FlashNext and Qwen3.8 27B while being just 3B active. Wow. That another 21B embedding is acceptable since it cost no VRAM, totally worth it!" — **mekpro, Hacker News**

> "Apache 2.0 licensed. Licensing is an underrated factor. I feel like not enough interesting work uses Kimi or Llama anymore, it's all Qwen as first candidate and Inkling as #2." — **gopalv, Hacker News**

> "I'm blown away. I've been poo-pooing local models for a while, as they've always just been so inferior for coding vs what you get from frontier models. But damn, on an M5 Max, using a 4-bit quant, this is so fast (100+ TPS) and actually quite good." — **virgildotcodes, Hacker News**

> "Performance has been out of this world. 2x R9700 GPUs, running Radiance, I'm getting up to 300 t/s decode, prefill above 10k t/s. This is almost 2x what Inkling Mini was achieving on the same hardware." — **3princip, Hacker News**

**Chinese developer community reactions:**

> "阿里这次把Qwen4直接Apache 2.0了，连acceptable use都没有。对比某些模型说开源结果一堆限制条款，这才是真开源。"  *(Alibaba went full Apache 2.0 with Qwen4 this time — not even an acceptable use clause. Compared to some models that claim to be open source but come with a pile of restrictions, this is what real open source looks like.)* — **@量子位搬运工, Zhihu**

> "35B的名字，57B的实际存储，3B的推理速度。这个模型的参数 accounting 是我见过最 confusing 的，但设计是真的巧妙。N-gram embedding存20B参数换推理速度，思路很清奇。"  *(Named 35B, actually stores 57B, runs at 3B speed. This model's parameter accounting is the most confusing I've ever seen, but the design is genuinely clever. Storing 20B parameters of n-gram embeddings to trade for inference speed — a really unconventional approach.)* — **@炼丹师小灰, ModelScope community**

> "单卡跑百万上下文的时代来了。Strix Halo 128GB统一内存跑Q6量化+1M上下文，45 tokens/s，去年这个时候你告诉我这事我绝对不信。"  *(The era of single-GPU million-token context is here. Strix Halo 128GB unified memory running Q6 quant with 1M context at 45 tokens/s — if you told me this last year, I wouldn't have believed it.)* — **@本地部署老金, Bilibili**

> "有人注意到这个模型在coding agent测试上反而不如上一代Flash-Next吗？FrontierCode-AA差了41%。长文本和多模态确实强，但如果你的场景是代码agent，建议等等看。"  *(Did anyone notice this model actually scores worse than the previous-gen Flash-Next on coding agent benchmarks? FrontierCode-AA is down 41%. Long context and multimodal are genuinely strong, but if your use case is code agents, I'd recommend waiting.)* — **@AI工程实录, WeChat tech channel**

## The Bottom Line

Qwen4-35B-A3B is the most interesting open-weights release since DeepSeek changed the conversation in January. Not because it is the best model — it is not, and the benchmark chart is honest enough to show you where it falls short. It is interesting because of what it represents: a major lab betting that the future of inference is not about making models smaller, but about making them *stranger*.

Ten million n-gram embeddings. Four gated residual streams. Hybrid linear-sparse attention with a 3:1 ratio. A 2B-parameter speculation head. None of these ideas is individually unprecedented, but the combination — at 56.8B stored parameters with 3B active, under Apache 2.0, with day-one llama.cpp support — is a statement of intent.

The statement is this: compute is scarce, storage is cheap, and the models that win the next phase of AI deployment will be the ones that exploit that asymmetry most aggressively. MiniMax made the opposite bet with M4 — 2.74 trillion parameters, memory-constrained datacenter design, weights still locked away. Two models, two philosophies, one question: in a world where NVIDIA H100s are increasingly hard to buy and Huawei Ascends are increasingly viable, where does the marginal unit of intelligence get computed?

Qwen's answer: everywhere. On your MacBook, on your workstation, on a pair of consumer GPUs, in a fine-tuning pipeline running on a single RTX 4090. The 114GB download is a feature, not a bug — it means the model is too heavy to centralize and too useful to ignore.

Three things to watch: whether the independent benchmarks confirm Qwen's chart, whether Alibaba publishes an API price (and how it compares to Qwen4-Max's ¥10/¥30 rate card), and whether a Flash-Next successor closes the coding-agent gap. Until those land, Qwen4-35B-A3B is the best open-weight model available for very long multimodal context — at a memory cost that makes it a workstation choice, not a laptop one.

The download is 114 gigabytes. The model runs like a 3B. The gap between those two numbers is where the next year of local AI gets built.
