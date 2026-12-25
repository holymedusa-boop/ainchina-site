---
title: "The 93% Solution: How China Telecom Trained a 285B Frontier Model Without a Single Nvidia GPU"
date: "2026-12-26"
excerpt: "China Telecom's Xing4.1-Preview matches 93% of Nvidia-equivalent training efficiency using 8,192 Huawei Ascend 910C chips and the MindSpore framework. Open-sourced under Apache 2.0 with 1M context and agentic coding capabilities, it marks the moment China's domestic AI stack became reproducible engineering rather than aspirational policy."
heroImage: "https://images.unsplash.com/photo-1601506521937-0121a7fc2a6b?w=1200"
readingTime: 15
tags: ["China Telecom", "Xing4.1", "Huawei Ascend", "AI Models", "Domestic Chips", "MindSpore", "Open Source", "China AI", "Semiconductors", "Agent Models"]
---

On December 4, at China Telecom's annual Digital Intelligence Technology Ecosystem Conference in Guangzhou, chairman Ke Ruiwen walked onto a stage in front of more than a thousand government officials, enterprise executives, and researchers. He did not announce a new 5G plan or a cloud partnership. He announced that his company — a state-owned telecommunications carrier — had trained a 285-billion-parameter frontier AI model on 8,192 Huawei Ascend 910C chips, achieving 93% of the training efficiency of an equivalent Nvidia-based system.

The model is called Xing4.1-Preview. It was open-sourced three weeks before the conference under the Apache 2.0 license. And its technical report, published on arXiv, documents something that Western observers have long doubted was possible outside Nvidia's CUDA ecosystem: a reproducible, end-to-end engineering pipeline for training frontier-scale models entirely on non-American hardware.

This is not a research demo. It is not a proof of concept. It is a production-ready model that ranks third on China's SuperCLUE benchmark for both agentic tasks and code generation, available to any developer on Hugging Face, ModelScope, and GitHub, with weights totaling 286.55 gigabytes across 46 shards.

The implications reach far beyond one model. Xing4.1-Preview is the most detailed public account of what co-designing a frontier model for non-Nvidia hardware actually involves — and it suggests that the gap between China's domestic AI stack and the American-led ecosystem is narrower than almost anyone outside Beijing believed.

## The Model: What China Telecom Actually Built

The specifications alone would attract attention regardless of the hardware story. Xing4.1-Preview uses a sparse Mixture-of-Experts architecture with 285 billion total parameters but only 17 billion active per token — a ratio that delivers frontier-level capability at inference costs closer to a mid-size model. It supports a native 1 million token context window, extended from a 32K base through YaRN positional interpolation with a scaling factor of 32. Its architecture implementation references DeepSeekV32ForCausalLM, incorporating Multi-head Latent Attention and DeepSeek Sparse Attention for efficient long-sequence processing.

The model is text-to-text, non-multimodal, and purpose-built for two high-value scenarios: code generation and long-horizon agentic tasks. It ships with FP8 and NVFP4 quantized versions for deployment efficiency. Recommended inference frameworks include vLLM through an official out-of-tree plugin, SGLang, and Transformers, with vLLM-Ascend available for Huawei NPU deployment.

On benchmarks, the results are competitive with China's leading open-weight models. Xing4.1-Preview scored 96.2 on SuperCLUE's November 2026 agent leaderboard, tying for third place, and 73.3 on the code generation leaderboard, also third. These are not top-of-the-world numbers — DeepSeek and Qwen models still lead — but they place a state-owned telecom carrier's model firmly in China's second tier of frontier AI systems, ahead of many well-funded startups.

China Telecom is pricing the API aggressively: 0.3 yuan per million input tokens, 1.2 yuan per million output tokens, and 0.015 yuan for cache hits. During the launch period, the company gave away 1 billion free tokens per user on its Tianyi AI platform. Third-party inference provider SiliconFlow listed the model as completely free during its initial availability window.

## The Engineering: Eight Thousand Chips, One MindSpore Framework

The technical report — titled "TeleChat to Xing4: Advancing Frontier Agentic Models on Domestic Chips and Frameworks" and published as arXiv:2611.22115 — is where the story gets interesting for engineers. The document does not gloss over the challenges of training on Ascend hardware. It quantifies them and explains how the team systematically solved each one.

The first problem was architectural. Ascend 910C chips have different performance characteristics than Nvidia's H100 or B200 series. Memory bandwidth, interconnect topology, and operator support all differ. Where Nvidia's NVLink delivers seamless high-bandwidth communication between GPUs within a node, Ascend uses a different interconnect fabric. Where CUDA provides mature, battle-tested kernels for every conceivable operation, MindSpore's operator library, while growing rapidly, still has gaps that require custom implementation.

The team's response was co-design: reshape the model architecture to fit the hardware rather than force the hardware to emulate Nvidia. This is a fundamentally different approach from simply porting an existing model to new silicon. Instead of treating hardware as a fixed constraint and software as an adapter, the China Telecom and Huawei teams jointly optimized both sides of the equation — a methodology that Western AI labs, comfortably entrenched in the CUDA ecosystem, have rarely needed to practice.

The most consequential decision was going wide and shallow. Instead of the standard approach of stacking many narrow transformer layers, the team used 45 layers with wider expert configurations, compared to a more conventional 60-layer narrow design. This single change improved large-scale training throughput by approximately 10%, because wider layers map more efficiently onto the Ascend's parallel processing units and reduce the inter-layer communication overhead that would otherwise expose the interconnect's relative weakness.

The second problem was parallelism strategy. Conventional large-model training uses pipeline parallelism to distribute work across thousands of chips. But pipeline parallelism introduces idle "bubble" time where chips wait for data from earlier stages — time that translates directly into wasted compute and extended training schedules. The team replaced it with HSDP — Hybrid Sharding Data Parallel — a strategy that combines data parallelism with selective tensor sharding to eliminate pipeline stalls entirely. This delivered a 16.1% throughput improvement on its own, a remarkable gain from a single systems-level change.

The third problem was optimizer overhead. Large-batch training at the 285B scale requires optimizer states that consume enormous memory and communication bandwidth. Standard AdamW-style optimizers maintain two full sets of auxiliary parameters, doubling effective memory requirements. The team implemented a distributed Muon optimizer variant that eliminates redundant state across parallel dimensions, recovering additional memory and communication headroom without destabilizing convergence — a result they validated across multiple training runs to ensure the optimizer's approximations did not degrade model quality.

The fourth challenge was long-context efficiency. Training with 1M token sequences creates quadratic attention costs that can dominate compute time. The team applied DeepSeek Sparse Attention with fine-grained selective recomputation — a technique that recomputes certain intermediate values on demand rather than storing them — to keep memory usage manageable without sacrificing training stability. The DSA mechanism reduces attention complexity from quadratic to near-linear by focusing computation on the most relevant tokens, while selective recomputation trades a modest amount of extra computation for significant memory savings during the backward pass.

Stacked together, these four engineering efforts produced a 15% to 30% cumulative improvement in end-to-end training throughput. That is how the team arrived at the 93% figure: a fully-optimized Ascend 910C system, running MindSpore and Huawei's HyperParallel distributed training framework, delivers 93% of the training throughput of an equivalent Nvidia-based system running CUDA and PyTorch.

That last 7% matters — it represents real remaining gap in software maturity, operator coverage, and single-chip raw performance. But 93% is not a rounding error. It is close enough that for cost-sensitive, sovereignty-conscious buyers, the calculus has changed fundamentally.

## The Ecosystem Context: Telecom Carriers as AI Powerhouses

Xing4.1-Preview does not exist in isolation. It is the product of a deliberate, well-funded strategy by China's state-owned telecommunications carriers to become the anchor customers and ecosystem builders for domestic AI compute.

China Telecom chairman Ke Ruiwen has been explicit about the doctrine, using the phrase "guoxin xun guomo" — domestic chips train domestic models. The company has built six 10,000-card domestic AI compute clusters across China's national data center hubs and operates the Xirang integrated compute network, which connects eight national computing hubs via 400G optical fiber and has adapted 12 domestic AI chip brands.

The procurement numbers are staggering. In December, China Telecom completed its 25.3-billion-yuan intelligent computing super-node cluster procurement, with six domestic manufacturers — Baode, Kunlun Technology, Huakun Zhenyu, Baixin, Changjiang Computing, and Softstone — shortlisted as candidate suppliers. China Mobile has run a parallel procurement of approximately 30 billion yuan for its own super-node infrastructure.

IDC data confirms the market shift. In the first half of 2026, total AI accelerator shipments in China reached 2.008 million units. Nvidia held 34% market share. Huawei Ascend shipped 572,000 units for 28%. The gap between the two — 31 percentage points a year ago — has compressed to just 6 points. Telecom carriers' capital expenditure is the primary driver, pushing domestic chips from a "backup option" to a "primary choice" for Chinese enterprises.

The deployment footprint extends beyond telecom. Ascend 910C clusters are running at China Unicom's Hohhot data center in Inner Mongolia — one of the ten national data center clusters under the East Data West Computing initiative — inside a cave-computing facility at 2,800 meters altitude in Sichuan's Yalong River valley, where 48 training-inference servers provide 215 PFLOPS of FP16 compute in a naturally cooled mountain tunnel, and at Shenzhen's Hetao Institute, where researchers used them for full post-training of DeepSeek-V4-Pro, a 1.6-trillion-parameter model. Metax Technology completed Day 0 adaptation of Xing4.1-Preview to its own C-series GPUs within hours of the open-source release, demonstrating that the model is not locked to Huawei hardware. The fact that a third domestic GPU vendor can run the model immediately suggests the domestic ecosystem is developing the kind of cross-hardware compatibility that CUDA has long provided for Nvidia.

The market numbers behind this shift are worth examining in detail:

| Metric | H1 2025 | H1 2026 |
|--------|---------|--------|
| Total China AI accelerator shipments | ~1.8M units | 2.008M units |
| Nvidia market share | ~65% | 34% |
| Huawei Ascend shipments | ~150K units | 572,000 units |
| Ascend market share | ~8% | 28% |
| Nvidia-Ascend gap | ~57pp | 6pp |

These figures represent a tectonic shift in the world's largest AI compute market. A year ago, domestic chips were a niche concern for Chinese companies worried about supply chain security. Today, they are the default choice for state-owned enterprises and increasingly for private companies as well. The 6-percentage-point gap between Nvidia and Ascend could close entirely within two quarters if current procurement trends continue.

China Telecom's AI ambitions go beyond model training. The company has deployed 1,681 AI-powered digital employee applications across its operations, covering network maintenance, customer service, and enterprise workflows. Its TeleAgent 3.0, launched alongside Xing4.1 at the conference, supports multi-agent coordination across mobile, desktop, and web platforms with full audit trails and high-risk behavior interception. These are not experimental prototypes — they are production systems serving hundreds of millions of telecom subscribers, giving China Telecom a distribution channel for AI that no pure-play AI lab can match.

The carrier's Xirang compute network adds another layer of strategic depth. By connecting compute resources across eight national hubs with unified scheduling, China Telecom can offer AI inference and training capacity as a utility service, similar to how it already sells bandwidth. The Xing model family plugs directly into this infrastructure, creating a vertically integrated AI service that spans silicon procurement, cluster operation, model development, and end-user delivery. No Western telecom carrier — not Verizon, not Deutsche Telekom, not NTT — has built anything comparable at this scale.

## Why Open Source Changes the Equation

China Telecom's decision to release Xing4.1-Preview under Apache 2.0 is strategically significant. This is not a research lab publishing a paper. This is a state-owned enterprise releasing production-grade model weights that anyone can download, deploy, fine-tune, and commercialize without licensing fees or usage restrictions.

The open-weights release includes the full technical report, training configurations, and recommended sampling parameters for different task types — 0.8 temperature for agent and code tasks, 1.0 for reasoning, 0.6 for general use. The transparency is deliberate: China Telecom wants developers worldwide to adopt this model, adapt it to their needs, and in doing so, validate the Ascend-MindSpore training pipeline as a viable alternative to the Nvidia-CUDA duopoly.

The move follows a pattern that Chinese AI companies have been perfecting throughout 2026. DeepSeek, Qwen, and GLM releases have collectively demonstrated that open-weight Chinese models can match or exceed closed American models on specific benchmarks. Xing4.1-Preview adds a new dimension to this pattern: it proves that Chinese companies can train frontier models on Chinese hardware using Chinese frameworks — and still give the results away for free.

For the global developer community, this creates an option that did not exist twelve months ago. A company or government that wants to deploy a capable agentic coding model without depending on American cloud infrastructure or Nvidia hardware now has a concrete, documented path. The 286GB of weights, the vLLM integration, the FP8 and NVFP4 quantized variants, and the detailed engineering report collectively lower the barrier to building a non-American AI stack from "theoretical possibility" to "weekend project."

Consider the perspective of a Southeast Asian bank, a Middle Eastern government agency, or a Latin American healthcare provider. These organizations increasingly want AI capability but are wary of dependency on American infrastructure that could be disrupted by export controls, sanctions, or shifting political winds. For them, Xing4.1-Preview offers something no American model can: a complete stack — hardware reference designs, training framework, model weights, inference engine, and deployment guide — that can be replicated entirely outside US jurisdiction.

This does not mean the model will displace GPT-5 or Claude in Western markets. The benchmark gap remains real, and the English-language capability of Chinese models, while improving rapidly, still trails American frontier models on nuanced tasks. But for a large and growing segment of the global market — organizations prioritizing sovereignty and cost over absolute peak capability — the Chinese stack is becoming genuinely competitive. The Apache 2.0 license eliminates legal friction. The published engineering details eliminate technical mystery. And the 93% efficiency figure eliminates the assumption that domestic hardware cannot produce frontier models.

## The Competitive Landscape: Xing4.1 Among Its Peers

To understand Xing4.1-Preview's position in China's model ecosystem, it helps to compare it with other leading open-weight models released in late 2026:

| Model | Parameters | Active | Context | Hardware | License |
|-------|-----------|--------|---------|----------|--------|
| DeepSeek-V4-Pro | 1.6T | — | — | Mixed | Open weights |
| Qwen4-235B | 235B | ~22B | 256K | Mixed | Apache 2.0 |
| Xing4.1-Preview | 285B | 17B | 1M | Ascend 910C only | Apache 2.0 |
| GLM-5 | ~200B | — | 128K | Mixed | Open weights |

Xing4.1-Preview's key differentiators are its 1M context window — the longest among comparable open-weight Chinese models — and its exclusive use of domestic hardware for training. While other models in this tier trained on mixed infrastructure that included Nvidia chips obtained before export controls tightened or through cloud providers in third countries, Xing4.1-Preview is the only one that can claim a fully documented, fully domestic training pipeline. For Chinese government and enterprise customers who must demonstrate supply chain sovereignty, this distinction matters more than marginal benchmark advantages.

The model also benefits from a broader industry trend toward agentic AI. China's AI application layer has been rapidly adopting agent frameworks — systems where AI models autonomously execute multi-step tasks by calling tools, browsing the web, and writing code. Xing4.1-Preview's architecture, with its long context and tool-calling optimization, is purpose-built for this use case. The SuperCLUE agent benchmark result — 96.2 points, third place — reflects genuine capability in a category that is becoming the primary battleground for enterprise AI adoption.

## The Broader Signal

Xing4.1-Preview arrives at a moment when the geopolitical stakes of AI chip competition have never been higher. The Export Controls Modernization Act, passed by the US Congress days ago with unanimous consent, represents the most aggressive attempt yet to sever China's access to advanced AI compute. Yet the model that China Telecom just released was trained under exactly the conditions that act seeks to make permanent — no Nvidia chips, no CUDA, no PyTorch.

The counterargument, of course, is that 93% efficiency with enormous engineering effort is still 93%. The last 7% of performance gap, compounded across thousands of chips and months of training, represents real costs in time, money, and capability. Nvidia's B200 and future Rubin platforms will push further ahead. And a single model from a telecom carrier does not constitute an ecosystem.

But ecosystems start somewhere. The fact that a state-owned telecommunications company — an organization type not traditionally associated with frontier AI research — can now train a model competitive with well-funded AI startups using entirely domestic hardware suggests that the capability has been institutionalized. It is no longer the province of a few genius researchers at DeepSeek. It is a documented, repeatable process that a telecom carrier can execute.

That institutionalization is the real story. The Export Controls Modernization Act assumes that restricting access to American chips will slow China's AI development. Xing4.1-Preview suggests the opposite has happened: the restrictions forced China's AI ecosystem to build competence across the entire stack, from silicon to framework to model, in a way that would never have been economically rational without external pressure.

China Telecom is now planning its next step. The technical report mentions that training at the 1-trillion-parameter scale is already underway. The Xing 4 series roadmap includes a 29B MoE member that was open-sourced alongside the preview. The company's six 10,000-card clusters are operational and expanding.

The question for 2027 is no longer whether China can train frontier AI models without American chips. Xing4.1-Preview answered that. The question is whether the remaining 7% efficiency gap closes faster than Nvidia's next-generation platforms can widen it — and whether the rest of the world, watching from outside both ecosystems, finds the Chinese stack increasingly difficult to ignore.

## What We Read

- [TeleChat to Xing4: Advancing Frontier Agentic Models on Domestic Chips and Frameworks (arXiv:2611.22115)](https://arxiv.org/abs/2611.22115) — Technical report documenting the 285B model's architecture, training system, and engineering optimizations
- [China Telecom open-sources Xing4.1-Preview (GetAIBook)](https://getaibook.com/news/china-telecom-xing4-1-preview-285b-ascend-910c-open-weights/) — Analysis of the model's hardware co-design approach
- [Xing4.1-Preview on MindStudio](https://www.mindstudio.ai/blog/xing41-preview-ascend-chip-model) — Deployment requirements and capabilities overview
- [China Telecom 2026 Digital Intelligence Technology Ecosystem Conference (ChinaTelecom.com)](https://www.chinatelecom.com.cn/ct/news/jtxw/169832.html) — Official conference coverage with product announcements
- [Telecom Xing4.1-Preview 285B Ascend Training Infrastructure Practice (MindSpore Blog)](https://www.mindspore.cn/technology-blogs/zh/2026-12-16) — Detailed engineering write-up from the MindSpore team
- [QbitAI Hands-on Testing of Xing4.1-Preview (Chinese)](https://www.qbitai.com/2026/12/515753.html) — Seven-scenario practical evaluation of the model

## Social Media Reactions

> **@量子位 (QbitAI)**："那个纯用8192张昇腾训出来的285B大模型，正式发布了" (That 285B model trained purely on 8,192 Ascend chips has been officially released)

> **@AI Daily**："给国产芯片与国产框架训练千亿级 MoE 提供了一条可复现的工程路径" (Provides a reproducible engineering path for training hundred-billion-parameter MoE models on domestic chips and frameworks)

> **@国盛通信**："星辰大模型285B全部基于国产算力和国产框架，训练效能达到了N卡的93%" (The Xing 285B model is entirely based on domestic compute and domestic frameworks, achieving 93% of Nvidia training efficiency)

> **@证券时报**："中国电信253亿元智算超节点集采落地，六家国产厂商入围" (China Telecom's 25.3 billion yuan super-node procurement completed, six domestic manufacturers shortlisted)

---

*Xing4.1-Preview is available on [Hugging Face](https://huggingface.co/XingChenAGI/Xing4.1-Preview), [ModelScope](https://modelscope.cn/models/XingChenAGI/Xing4.1-Preview), and [GitHub](https://github.com/XingChenAGI/Xing4.1-Preview). The technical report is on [arXiv](https://arxiv.org/abs/2611.22115).*
