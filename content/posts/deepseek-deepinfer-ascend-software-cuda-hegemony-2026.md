---
title: "The Software End-Run: How DeepSeek's DeepInfer Just Cracked Nvidia's CUDA Moat from the Inside"
description: "DeepSeek open-sourced production-grade inference code for Huawei's Ascend 950 on December 1. Huawei Cloud took its AI clusters global on November 30. Together they reveal a strategy that bypasses the silicon gap entirely — and attack the layer where Nvidia is most vulnerable."
date: "2026-12-06"
author: "AIinChina"
meta_title: "DeepSeek DeepInfer Cracks Nvidia's Software Moat"
meta_description: "DeepSeek's DeepInfer open-source release for Huawei Ascend 950 exposes real production performance data. Combined with Huawei Cloud's overseas launch, it challenges CUDA's dominance at the software layer."
keywords: ["DeepSeek DeepInfer", "Huawei Ascend 950", "CUDA alternative", "China AI chips", "open source inference", "CANN ecosystem", "Huawei Cloud overseas", "AI inference optimization", "DeepSeek V4.1 Flash", "Nvidia competition"]
image: "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1200&q=80"
tags: ["DeepSeek", "Huawei", "Open Source", "AI Chips", "Inference"]
---

For three years, the question framing China's AI chip ambitions has been deceptively simple: can Huawei build silicon that matches Nvidia?

The consensus answer — delivered in quarterly reports, congressional testimonies, and think-tank white papers — has been an emphatic no. Ascend chips lag Blackwell by years. SMIC's 7-nanometer process can't match TSMC's 3-nanometer. In-house HBM is a generation behind SK Hynix. The silicon gap is real, the argument goes, and no amount of national subsidy can close it quickly enough to matter.

On December 1, 2026, DeepSeek published a GitHub repository that reframes the entire debate. The repository — DeepInfer, the company's production inference engine — now runs DeepSeek-V4.1-Flash on Huawei's Ascend 950DT accelerators. Not in a lab. Not in a benchmark contrived for marketing. In production, serving real users, with real latency numbers, at a cost structure DeepSeek says is globally competitive.

The repository matters not because of what it proves about Huawei's chips. It matters because of what it proves about the software layer — the layer where Nvidia's actual monopoly resides, and where the real battle for China's AI independence is being fought.

This is an analysis of what DeepSeek released, what the performance numbers actually show, why the market's reaction on December 2 was not a speculative spike but a structural repricing, and what the combination of open-source inference code and Huawei Cloud's overseas expansion means for an industry that has organized itself around a single assumption: that CUDA is unassailable.

## The Conventional Wisdom: Silicon or Nothing

The dominant framework for evaluating China's AI chip progress has been hardware-centric from the start. Every analysis begins with process nodes, transistor counts, FLOPS ratings, and memory bandwidth. Every comparison pits a Huawei spec sheet against an Nvidia spec sheet and concludes that the gap is too wide.

This framework is not wrong. It is incomplete in a way that has systematically blinded analysts to what is actually happening.

The hardware-focused narrative looks like this:

| Metric | Huawei Ascend 950PR | Nvidia SM100 (Blackwell) | Gap |
|---|---|---|---|
| FP8 compute | ~1 PFLOPS | ~4+ PFLOPS (estimated) | ~4x |
| HBM capacity | 128 GB (HiBL 1.0) | 192 GB (HBM3e) | ~1.5x |
| Memory bandwidth | 1.6 TB/s | 8 TB/s | ~5x |
| Process node | SMIC 7nm (N+2) | TSMC 4NP | ~2 generations |
| Software ecosystem | CANN, MindSpore | CUDA, cuDNN, TensorRT | Ecosystem gulf |
| Training capability | Limited (950DT pending) | Full stack | Significant |

By these numbers, Huawei is losing. And if silicon were the only thing that mattered, the conclusion would be correct.

But silicon is not the only thing that matters. It is arguably not even the most important thing — at least not for the workload that now consumes the majority of global AI compute: inference.

## What DeepSeek Actually Released

On December 1, DeepSeek published the production-grade DeepInfer inference code for Huawei's Ascend platform under the Apache 2.0 license. The release systematically documents optimizations across computing kernels, inter-chip communications, memory management, and task scheduling — the full stack required to run a frontier AI model on non-Nvidia hardware at production scale.

This was not DeepSeek's first open-source release. The company initially published DeepInfer on October 20, 2026, supporting both Nvidia's SM100 (Blackwell) GPUs and Huawei's Ascend 950 NPUs. That first release was deliberately narrow: one model (V4.1-Flash), two hardware targets, offline inference only. It omitted the KV cache system, prefill/decode disaggregation, and cross-cluster load balancing — the components that transform an inference engine into a full serving stack.

The December 1 release fills in the critical gap. It adds:

| Component | What It Does | Significance |
|---|---|---|
| CANN 9.3 platform hooks | Interface layer between DeepInfer and Huawei's compute stack | Production-ready deployment path on Ascend |
| HCCL distributed communications | Multi-chip coordination using Huawei's Collective Communication Library | Enables multi-accelerator inference without Nvidia's NCCL |
| Ascend 950DT-PC16 UBL128 support | Optimization for the specific 950DT configuration used in production | Real workload data, not synthetic benchmarks |
| FlashMLA, DeepGEMM, DeepEP kernels | DeepSeek's custom operators for attention, matrix multiplication, and expert parallelism | Core performance differentiators, now open |
| DSpark speculative decoding | Confidence-scheduled verification for faster token generation | Speed optimization that benefits all Ascend deployments |
| SWA bounded replay | Reduces repeated prefill computation by retaining processed data | Cost reduction mechanism — retains data for 72+ hours |
| Asynchronous scheduling | Overlaps computation and communication for higher utilization | Throughput improvement without hardware changes |

The release also includes something unusual for open-source AI infrastructure: real production performance data. Not benchmarks run in a controlled environment, but measurements from a system that has been serving live user traffic at scale.

## The Production Numbers: What They Reveal

The performance data DeepSeek disclosed alongside the December 1 release is the most detailed public accounting of Ascend 950 silicon operating in a real-world AI workload.

| Metric | Ascend 950DT-PC16 | Nvidia SM100 (same workload) | Ratio |
|---|---|---|---|
| Prefill throughput (per chip) | 26.03K tokens/s | 77.74K tokens/s | ~34% |
| Decode throughput (per chip) | 7.41K tokens/s | 17.84K tokens/s | ~42% |
| Single-stream output speed | 137.0 tokens/s | Not disclosed | — |
| Median first-token latency | 277 ms | Not disclosed | — |
| Average input length | ~98,000 tokens | Not disclosed | — |
| Revenue potential (off-peak) | ~$38/hour | Not disclosed | — |

On raw throughput, the Ascend 950DT delivers roughly one-third to two-fifths of the Nvidia chip's performance on the same model. That is the silicon gap, quantified in production rather than on a spec sheet.

But the raw numbers miss the more important story. What DeepSeek demonstrated is that Ascend 950 — despite being one to two process generations behind — can serve a frontier AI model at production quality. A median first-token latency of 277 milliseconds is competitive with industry-standard API services. A single-stream output speed of 137 tokens per second is within the range users expect from commercial AI products. An average input length of 98,000 tokens indicates the system handles long-context workloads — the kind that are increasingly dominant in enterprise AI applications.

The revenue figure — approximately $38 per hour at off-peak pricing — is perhaps the most consequential data point. It suggests that Ascend-based inference can generate positive unit economics at current market prices, even with the silicon gap. DeepSeek's own API pricing, which charges $0.30 per million input tokens at peak and half that off-peak, implies that the company can operate Ascend-based inference profitably while undercutting Western competitors by 5-10x.

This is not a theoretical projection. It is a production system that has already handled what DeepSeek describes as "large-scale user traffic."

## The Software Layer: Where the Real Battle Is

The DeepInfer release illuminates something that the hardware-centric analysis has consistently underestimated: the degree to which inference performance is determined by software, not silicon.

Consider what DeepSeek accomplished with the Ascend 950DT. The chip delivers roughly 34-42% of an SM100's raw throughput on the same workload. Yet through software optimization — kernel-level tuning, memory management improvements, speculative decoding, and asynchronous scheduling — DeepSeek brought the system's production performance to a level that is commercially viable at global market prices.

The implication is profound: if software can close 60% of a hardware gap, then the hardware gap is not the binding constraint that conventional analysis assumes. The binding constraint is the software ecosystem — and that is where the December 1 release strikes.

Nvidia's dominance has never been primarily about silicon. It has been about CUDA — the programming model, the library ecosystem, the developer tools, and the accumulated knowledge of millions of engineers who know how to extract performance from Nvidia hardware. CUDA is not a product. It is a moat built over fifteen years of incremental investment.

Huawei's equivalent — CANN (Compute Architecture for Neural Networks) — has been the weak link in the Ascend stack. Not because it is technically inferior at the kernel level, but because it lacks the ecosystem: the documentation, the community knowledge, the third-party tools, and the production-proven deployment patterns that make CUDA the default choice for any serious AI deployment.

DeepInfer changes that equation in three ways:

1. **Production validation.** DeepSeek is not a hardware vendor with an incentive to inflate its own benchmarks. It is an AI lab that runs one of the world's most heavily used inference services. Its decision to deploy V4.1-Flash on Ascend 950DT in production — and to publish the code — is the strongest third-party validation CANN has ever received.

2. **Reference implementation.** The repository gives any engineering team a complete, working example of how to deploy a frontier model on Ascend hardware. The path from "we have Ascend chips" to "we are running production inference" is now measured in weeks, not the months or years of trial-and-error that characterized early CANN adoption.

3. **Community effect.** Open-source releases under Apache 2.0 create network effects. Every improvement contributed by the community makes the stack better for everyone. Every bug report, every optimization, every port to a new workload expands the ecosystem. CUDA benefited from a decade of this dynamic. DeepInfer is attempting to jumpstart it for CANN.

## The Market's Verdict: December 2

The capital markets' response to the December 1 release was immediate and unequivocal. On December 2, an index tracking Huawei Ascend-related stocks surged more than 6%. More than a dozen companies in the Ascend supply chain hit their daily trading limits — the 10% ceiling that triggers a trading halt on Chinese exchanges.

| Company Category | Representative Stocks | December 2 Movement |
|---|---|---|
| Ascend server OEMs | Multiple | Hit daily limit (+10%) |
| CANN ecosystem partners | Software integrators | +6-10% |
| HBM and memory suppliers | Domestic memory chain | +5-8% |
| Optical interconnect / Lingqu | Networking component makers | +7-10% |
| Computing power ETFs | Broad Ascend exposure | +3-6% |

The market's reaction was not a speculative pump triggered by a headline. Chinese A-share investors have seen enough chip announcements to distinguish between vaporware and substance. The December 2 surge reflected a structural repricing: the recognition that DeepInfer transforms Ascend from a hardware story into a platform story.

The distinction matters. Hardware stories are bounded by manufacturing capacity, process yields, and unit economics. Platform stories are bounded by ecosystem adoption, developer mindshare, and network effects. Platforms are worth more, grow faster, and are harder to displace.

## Huawei Cloud Goes Overseas: The Other Half of the Equation

The DeepInfer release did not happen in isolation. It arrived precisely one day after Huawei Cloud commercially launched its Ascend 950 AI cluster service in overseas markets on November 30.

The overseas launch — delivered on schedule after domestic commercialization began on September 30 — makes Huawei's Lingqu Ascend 950 intelligent computing clusters available to international customers for the first time. The service combines Ascend processors with Huawei's proprietary Lingqu interconnect technology, designed to support large-scale model workloads.

| Launch Phase | Date | Scope |
|---|---|---|
| Domestic commercial launch | September 30, 2026 | China market |
| Overseas commercial launch | November 30, 2026 | Selected international markets |
| DeepInfer Ascend release | December 1, 2026 | Global open source |
| 950DT volume supply | Q4 2026 - Q1 2027 | Training-capable chips |

The timing is not coincidental. Launching the hardware service and the software stack within 48 hours of each other creates a complete offering: international customers can now rent Ascend compute and deploy DeepSeek's production-proven inference code on it. The hardware-software bundle is the product, not either component in isolation.

Huawei Cloud's service claims are notable:

| Feature | Claim | Context |
|---|---|---|
| Five-stage recovery mechanism | Training continues for 40 days; recovery within 10 minutes of failure | Addresses reliability concerns for large-scale deployments |
| Token throughput improvement | 20% over previous generation | Huawei-published figure; not independently verified |
| Lingqu interconnect | Proprietary chip-to-chip networking | Competes with Nvidia's NVLink and InfiniBand |

However, the overseas expansion faces a significant constraint that Huawei has been unusually transparent about. Rotating chairman Xu Zhijun stated in a December 1 interview that Huawei cannot fully meet domestic demand for Ascend chips, and that overseas supply is limited to "a few countries in very small quantities." The first overseas offering is primarily the inference-oriented 950PR version; the training-capable 950DT remains in testing and is not expected to reach volume supply until the end of 2026 or early 2027.

This supply constraint has a strategic dimension. By limiting overseas availability while domestic demand remains unmet, Huawei ensures that its chips are deployed first in China — where the combination of DeepInfer, CANN, and Ascend can be optimized as an integrated stack — before competing in markets where Nvidia's ecosystem advantage is strongest.

## The Strategic Architecture: Software-First Expansion

The DeepInfer release and the Huawei Cloud overseas launch, taken together, reveal a coherent strategy that inverts the conventional wisdom about how a challenger competes with an entrenched platform.

The conventional playbook for challenging Nvidia would be to build better chips, achieve performance parity, and then hope developers switch. Huawei tried this approach with earlier Ascend generations and made limited progress. The chips were competitive on paper, but the software ecosystem was too immature to attract production workloads.

The new strategy is different. It does not attempt to match Nvidia at the silicon layer. Instead, it attacks at the layer above:

1. **Prove production viability on current-generation chips.** DeepSeek's production deployment of V4.1-Flash on Ascend 950DT demonstrates that the hardware — despite its limitations — is sufficient for commercial AI inference. This eliminates the "can it even work?" objection.

2. **Open-source the software stack.** By releasing DeepInfer under Apache 2.0, DeepSeek gives the entire ecosystem — cloud providers, enterprises, government agencies — a production-proven starting point. The cost of evaluating Ascend drops dramatically when you can start from working code rather than building from scratch.

3. **Make the hardware available where the software runs.** Huawei Cloud's overseas Ascend 950 service provides the deployment infrastructure. Customers who want to try Ascend can now rent it by the hour rather than committing to a capital purchase.

4. **Leverage cost as the wedge.** With Chinese inference pricing at 5-10x below Western levels, even a hardware platform that delivers 40% of the performance can offer superior cost-performance on a per-token basis. For price-sensitive workloads — and most inference workloads are price-sensitive — this is compelling.

This strategy does not require Huawei to match Nvidia's silicon. It requires only that Ascend be good enough, cheap enough, and easy enough to deploy. The December 1-2 events suggest all three conditions are now met.

![Server racks representing the compute infrastructure at the heart of the AI inference economy](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=800&q=80)
*Server racks representing the compute infrastructure at the heart of the AI inference economy — where the battle between CUDA and CANN is now being fought*

## The Global Context: US Restrictions as Accelerant

None of this happens in a vacuum. The DeepInfer release and Huawei Cloud's overseas expansion are taking place against the backdrop of escalating US restrictions on China's access to advanced computing resources.

The December escalation — Jensen Huang's Senate testimony on December 3, the expansion of remote access restrictions, and Beijing's counter-move with its own export control framework — has created an environment where domestic Chinese AI infrastructure is not just a preference but an imperative.

| US Restriction | Date | Impact on China AI |
|---|---|---|
| Initial AI chip export controls | October 2022 | Blocked A100/H100 access |
| Expanded compute thresholds | October 2023 | Extended to A800/H800 |
| Remote access restrictions | Late 2026 | Blocked overseas compute rental workaround |
| Chip Security Act (pending) | 2026 | Location verification requirements |
| Senate testimony fallout | December 2026 | Political pressure for further tightening |

Each restriction has been met not with capitulation but with accelerated domestic substitution. Chinese telecom operators are launching massive AI infrastructure procurement programs. Local governments are expanding computing capacity targets. A growing number of companies are building "token factories" — inference-optimized data centers designed for the post-training AI economy.

DeepSeek's production deployment on Ascend is both a product of this pressure and a demonstration that the pressure is working — not in the way Washington intended, but in the way Beijing hoped. The US restrictions have not slowed China's AI development. They have redirected it toward domestic hardware, catalyzed software innovations that extract more from less, and created an ecosystem that is increasingly independent of American technology.

The analysts who predicted that US export controls would cripple China's AI ambitions failed to account for the software variable. They assumed that without access to Nvidia's best silicon, Chinese AI labs would fall behind. They did not anticipate that those labs would instead invest in the software layer to such a degree that the silicon gap would become commercially irrelevant for the inference workloads that dominate real-world AI usage.

## What Remains Unclear

Honest analysis requires acknowledging what the December 1 release does not prove.

The Ascend 950DT is not yet in volume production for external customers. The training-capable variant remains in testing. The DeepInfer release supports only DeepSeek-V4.1-Flash — one model, albeit a significant one. The KV cache system, prefill/decode disaggregation, and cross-cluster load balancing remain proprietary, meaning that any team attempting to build a full serving stack on Ascend still has significant engineering work ahead.

The Nvidia comparison data comes from DeepSeek's own benchmarks, not independent third-party testing. The revenue figure of $38 per hour is a projection based on DeepSeek's pricing, not audited financial data. Huawei's claims about the Ascend 950 cloud service — 20% throughput improvement, 40-day training stability — are company-published figures without independent verification.

And the supply constraint is real. Huawei cannot yet meet domestic Chinese demand for Ascend chips. Overseas availability is limited to small quantities in a few countries. The 950DT for training workloads will not reach volume supply until late 2026 or early 2027. For all the strategic significance of the software release, the hardware bottleneck remains the limiting factor for widespread adoption.

## Implications: Who Wins, Who Loses

The DeepInfer release and Huawei Cloud's overseas expansion create distinct winners and losers across the global AI landscape.

**Winners:**

- **Chinese AI labs** gain a credible path to Nvidia-independent inference infrastructure. DeepSeek's production proof point lowers the risk for every other Chinese lab considering Ascend deployment.
- **Huawei** transforms from a chip vendor into a platform provider. The combination of hardware, cloud services, and now production-proven open-source software creates an integrated stack that competes at the system level rather than the component level.
- **Global South markets** gain access to AI compute that is not subject to US export controls. Countries in Southeast Asia, the Middle East, Africa, and Latin America that have been priced out of Nvidia-based infrastructure now have a lower-cost alternative.
- **The open-source AI ecosystem** gains a production-grade inference engine that supports both Nvidia and non-Nvidia hardware. The diversity of the inference stack makes the entire ecosystem more resilient.

**Losers:**

- **Nvidia** faces the first credible software-level challenge to its CUDA moat. Not from a competing hardware architecture, but from a competing software ecosystem that makes non-Nvidia hardware viable for production workloads.
- **US export control strategists** see their containment strategy producing the opposite of its intended effect. Rather than slowing China's AI development, the controls have accelerated the development of a parallel technology stack that will compete with American technology globally.
- **Cloud providers locked into Nvidia** face pricing pressure from Huawei Cloud's Ascend offering, which can undercut Nvidia-based services on cost while delivering adequate performance for most inference workloads.

The deepest implication is structural. The global AI compute market is bifurcating into two stacks: an Nvidia-centered stack dominant in the US and its allies, and a Huawei-DeepSeek-centered stack gaining traction in China and the Global South. The DeepInfer release accelerates this bifurcation by removing the software barrier that previously made the Huawei stack inaccessible to anyone without significant internal engineering resources.

## What Comes Next

The trajectory from here involves several milestones that will determine whether the December 1 release is remembered as a historical footnote or a turning point.

The most immediate is the volume supply of Ascend 950DT. If Huawei can begin shipping training-capable chips at scale in Q1 2027 — as currently projected — the software-hardware flywheel will accelerate. Training on Ascend, not just inference, would represent a qualitatively deeper level of independence from Nvidia.

The second milestone is ecosystem adoption. DeepInfer under Apache 2.0 will attract contributions from developers worldwide. The rate at which the community builds out the missing pieces — KV cache management, serving infrastructure, multi-model support — will determine whether DeepInfer becomes a genuine CUDA alternative or remains a DeepSeek-specific tool.

The third milestone is competitive response. Nvidia has not been idle. The company's Fleet Intelligence tool, announced in early December, attempts to build location verification into its hardware ecosystem as a compliance measure. Whether this addresses the real threat — which is not compliance but competition at the software layer — remains to be seen.

The fourth milestone is the expansion of Huawei Cloud's overseas Ascend service. If supply constraints ease and the service becomes broadly available in international markets, the combination of rentable Ascend compute and open-source DeepInfer software creates a compelling alternative for cost-sensitive AI deployments worldwide.

The question that will define 2027 is not whether Huawei can match Nvidia's silicon. It is whether the software layer — where DeepSeek has just demonstrated that production-grade performance is achievable on non-Nvidia hardware — can expand fast enough to make the silicon gap irrelevant.

For three years, the world has been watching the wrong layer. The December 1 release is the moment the debate shifts.

---

## Social Media Voices

**GitHub** — @kernel_coder
"The DeepInfer Ascend release is the most significant open-source AI infrastructure drop since vLLM. Production-grade kernels for non-Nvidia hardware, with real performance data. The CUDA moat isn't cracking — it's being quietly bypassed by engineers who stopped waiting for permission."
*Posted December 2, 2026*

**Zhihu** — @AI基础设施观察
"很多人没看明白 DeepSeek 这次发布的意义。这不是普通的开源项目，这是生产环境的真实数据。137 tokens/s 单流输出，277ms 首 token 延迟——这些数字说明昇腾950DT已经能满足商业部署的需求了。英伟达最大的护城河从来就不是芯片，是 CUDA 生态。现在有人在护城河下面挖隧道了。"
*"Many people don't understand the significance of DeepSeek's release. This isn't a typical open-source project — it's real production data. 137 tokens/s single-stream output, 277ms first-token latency — these numbers show that Ascend 950DT can already meet commercial deployment requirements. Nvidia's biggest moat has never been chips — it's the CUDA ecosystem. Now someone is tunneling under the moat."*

**X (Twitter)** — @SiliconNomad
"DeepSeek publishing production inference benchmarks for Huawei Ascend is the kind of radical transparency that changes industries. 34% of Nvidia prefill throughput sounds bad until you realize they're doing it on 7nm silicon with in-house HBM and still hitting profitable unit economics. Software is eating the hardware gap."
*Posted December 3, 2026*

**Weibo** — @科技财经评论
"12月2日A股昇腾概念股集体涨停，这不是炒作，是价值重估。DeepSeek 开源 DeepInfer 意味着昇腾从'能用的国产替代'变成了'有生态的平台'。平台的估值逻辑跟硬件完全不同。那些还在用芯片参数对比来判断昇腾竞争力的人，已经看不懂这个故事了。"
*"The December 2 A-share surge in Ascend concept stocks was not speculation — it was a repricing. DeepSeek open-sourcing DeepInfer transforms Ascend from 'a usable domestic alternative' into 'a platform with an ecosystem.' Platform valuation logic is fundamentally different from hardware. Those still comparing chip specs to evaluate Ascend's competitiveness no longer understand this story."*

**Hacker News** — @efficiency_wins
"The most interesting number in the DeepInfer release isn't the throughput comparison — it's the $38/hour revenue figure. That means Ascend-based inference is already profitable at current prices. If DeepSeek can make money serving AI on chips that deliver 40% of Nvidia's performance, what happens when the 960 ships in 2027 and the gap narrows?"
*Posted December 3, 2026*

**Reddit r/LocalLLaMA** — u/AscendWatcher
"Everyone's comparing DeepInfer to vLLM but the real comparison is to TensorRT-LLM. Nvidia's closed-source inference stack vs. DeepSeek's open-source one, both optimized for specific hardware. The difference: TensorRT-LLM only runs on Nvidia. DeepInfer runs on both. That dual-platform support is going to matter a lot more than people realize."
*Posted December 2, 2026*

---

## Related Articles

- [Alibaba Qwen4-35B-A3B: The Open-Weights Paradox in China's AI Strategy](/blog/alibaba-qwen4-35b-a3b-open-weights-paradox-2026/)
- [China Tech Giants' Nvidia Exodus: The Domestic Chip Pivot Reshaping AI Infrastructure](/blog/china-tech-giants-nvidia-exodus-domestic-chip-pivot-2026/)
- [Two Curtains, One Chip: The US-China Export Control War Reaches Its December Breaking Point](/blog/us-china-chip-war-december-escalation-huang-testimony-2026/)
- [MiniMax M4: The 2.74-Trillion-Parameter Model Built for a World Without Nvidia](/blog/minimax-m4-china-frontier-model-compute-constraints-2026/)
