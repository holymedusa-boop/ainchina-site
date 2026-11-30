---
title: "The Chip Declaration: How Alibaba's Decision to Train Qwen on Its Own Silicon Changes China's AI Calculus"
description: "On November 19, Alibaba CEO Eddie Wu said something no Chinese tech giant had ever said publicly: the next Qwen is training on chips Alibaba designed itself. Behind that sentence lies a two-year silicon program, a 500,000-card supernode architecture, and a direct response to US export controls that just traced $974 million in smuggled Nvidia hardware to China. This is what the chip declaration actually means."
date: "2026-12-01"
author: "AIinChina"
meta_title: "Alibaba Trains Next-Gen Qwen on T-Head Chips: China's Silicon Independence Moment"
meta_description: "Alibaba is training its next-generation Qwen model on T-Head's Zhenwu chips, with mass production of the V900 accelerator scheduled for Q1 2027. Here's what the announcement confirms, what it doesn't, and why it matters for the global AI supply chain."
keywords:
  - Alibaba T-Head chips
  - Qwen training domestic silicon
  - Zhenwu V900
  - China AI chip independence
  - US export controls AI
  - Eddie Wu earnings call
  - Chinese AI 2026
  - Nvidia China smuggling
  - full-stack AI Alibaba
  - semiconductor self-sufficiency
image: "https://images.unsplash.com/photo-1518770660439-4636190af475?w=1200&q=80"
---

On November 19, 2026, during Alibaba Group's third-quarter earnings call, CEO Eddie Wu made a disclosure that reordered the strategic picture of Chinese artificial intelligence in a single sentence. The next generation of Qwen — Alibaba's flagship AI model family and the most-downloaded open-weight model series in the world — is being trained on chips designed by Alibaba itself.

The chips come from **T-Head**, the semiconductor unit Alibaba established years ago and kept deliberately quiet while it built out its cloud business. The announcement was not a product launch. There was no keynote, no benchmark table, no staged demo. It was a passing comment in an earnings call, reported by AFP and Nikkei Asia, that landed with the force of a policy statement: *Alibaba no longer needs to wait for permission to train its most important technology.*

Within twenty-four hours, the implications rippled outward. Alibaba's Hong Kong-listed shares moved on the news. Chip analysts scrambled to parse the specifications of the **Zhenwu V900**, T-Head's next-generation AI accelerator that had been unveiled at the Apsara Conference in September but only confirmed for mass production this week. US trade publications connected the dots to a simultaneous federal investigation that had just traced **$974 million in Nvidia chips and servers to China** through four separate smuggling cases. And across China's AI industry, the question shifted from "Can Chinese labs survive without Nvidia?" to something more revealing: "How long have they been planning for this?"

The answer, it turns out, is years. And the architecture of that planning — technical, commercial, and geopolitical — is one of the most consequential stories in global AI right now.

---

## What Eddie Wu Actually Said

Precision matters here, because the coverage cycle around Chinese AI announcements tends to inflate carefully worded statements into claims the original speaker never made. So let us be precise about what was confirmed on November 19.

Wu, speaking to investors on the quarterly earnings call, made three distinct points. First, Alibaba is **currently training** its next-generation Qwen model on chips from T-Head. Not planning to train. Not testing feasibility. Training, present tense, already underway. Second, after 2027, "the vast majority of our new AI chip supply should consist primarily of our own domestic T-Head chips." Third, Alibaba would also purchase **other domestic Chinese chips** for inference workloads — a separate supply chain from the training silicon, sourced from competitors and partners in China's growing accelerator ecosystem.

| Claim | Status | Source Detail |
|---|---|---|
| Next-gen Qwen training on T-Head chips | **Confirmed** | Eddie Wu, Q3 earnings call, Nov 19, 2026 |
| Post-2027 chip supply "primarily" T-Head | **Confirmed** | Same call; refers to new supply, not existing fleet |
| Other domestic chips for inference | **Confirmed** | Separate from training; no vendor names specified |
| Zhenwu V900 specs and Q1 2027 mass production | **Confirmed** | Apsara Conference, Sept 2026; reiterated on call |
| V900 already deployed at scale | **Not confirmed** | M890 is deployed; V900 is sampling/pre-production |
| Specific model version being trained | **Not disclosed** | "Next generation" only; no version number named |
| Absolute FLOPS figures for V900 | **Not disclosed** | Only relative performance (3x M890) published |
| Cost savings from chip transition | **Not quantified** | Wu said "improve computing costs" without figures |

*Sources: Alibaba Group Q3 2026 earnings call (Nov 19), AFP, Nikkei Asia, TechNode.*

What was conspicuously absent from the announcement is as important as what was present. No model version number was attached to the training run — the statement refers only to "next-generation Qwen." No absolute compute benchmarks were published for the T-Head chips. No cost comparison was offered between training on domestic silicon versus the Nvidia hardware Alibaba has used historically. And no timeline was given for when the model currently in training would be released.

These omissions are not evasions. They are commercially rational disclosures from a publicly traded company that has learned, through hard experience, that the market punishes overpromising on AI timelines. What the statement does establish, with clarity that brooks no ambiguity, is that Alibaba has crossed the threshold from *evaluating* domestic training silicon to *using* it for its most important model. That is a qualitative shift, not an incremental one.

![Silicon sovereignty — the Zhenwu V900 represents Alibaba's most aggressive bet on in-house AI hardware](https://images.unsplash.com/photo-1625314887424-9f190599bd56?w=800&q=80)
*Silicon sovereignty: T-Head's Zhenwu series is moving from inference workhorse to training-class accelerator. Photo: Unsplash*

---

## Meet the Silicon: Zhenwu M890 and V900

To understand what Alibaba is actually training on, you need to understand the two chips at the center of this story. The **Zhenwu M890** is the current-generation accelerator, already deployed in Alibaba's cloud infrastructure and serving more than 650 enterprise customers through the Bailian model platform. It is a capable inference chip with 144 GB of high-bandwidth memory and 800 GB/s of inter-chip communication bandwidth, and Alibaba has built a 128-card "Supernode" architecture around it that links the chips through a custom interconnect switch — the ICN Switch 1.0 — reducing communication latency to the hundred-nanosecond level.

The M890 is real, deployed, and revenue-generating. But it is the **Zhenwu V900**, announced at the September Apsara Conference and confirmed for mass production in Q1 2027, that represents the training-class part of the story.

| Specification | Zhenwu M890 (Current) | Zhenwu V900 (Next-Gen) | Change |
|---|---|---|---|
| **Performance** | Baseline (reference) | 3x M890 | +200% |
| **HBM memory** | 144 GB | 216 GB | +50% |
| **Inter-chip bandwidth** | 800 GB/s | 1,200 GB/s | +50% |
| **Max cluster scale** | 128-card Supernode | Up to 500,000 cards | ~3,900x |
| **Deployment status** | Commercial (650+ customers) | Mass production Q1 2027 | Pre-production |
| **Commercial clusters** | Live in Alibaba Cloud | Q2 2027 (projected) | Pipeline |
| **Primary workload** | Inference + fine-tuning | Training + inference | Expanded scope |

*Sources: Alibaba Apsara Conference (September 22, 2026), Alibaba Group Q3 earnings call (November 19, 2026), TechNode, Enera Labs.*

The 500,000-card cluster figure deserves scrutiny. It is an architectural ceiling — the maximum scale the V900's interconnect fabric can theoretically support — not a description of hardware that exists or has been ordered. For context, the largest known AI training clusters in the world today run in the tens of thousands of accelerators. A 500,000-card cluster would be an order of magnitude beyond anything currently operational anywhere. Whether Alibaba ever builds at that scale depends on factors — power availability, customer demand, capital expenditure appetite — that have nothing to do with chip architecture.

But the specification sheet tells its own story even without the headline cluster number. A 50% increase in memory capacity and inter-chip bandwidth, combined with a claimed 3x performance improvement, puts the V900 in the class of hardware that can genuinely train frontier-scale models. Wu's statement that the chips "are already capable of fully supporting the training of large-scale, including ultra-large-scale, models" — reported by Fortune — is the kind of claim that would be immediately falsifiable if the model trained on these chips underperformed. Alibaba is, in effect, staking Qwen's next generation on this silicon working.

---

## The Export Control Squeeze

To appreciate why this announcement landed when it did, you need to understand the pressure that produced it. US export controls on advanced AI chips to China have been tightening on a roughly annual cadence, and the most recent iteration — codified in January 2026 — extended restrictions to include Nvidia hardware rented through overseas cloud providers. This closed the loophole that had allowed Chinese companies to access restricted compute by renting GPU capacity from data centers in Southeast Asia and the Middle East.

The practical effect was to cut Alibaba, and every other major Chinese AI lab, off from the two hardware paths they had been using: direct purchase of Nvidia accelerators (blocked by export rules) and cloud rental of Nvidia capacity overseas (blocked by the January 2026 extension). What remained was domestic Chinese silicon — from T-Head, from Huawei's HiSilicon division, from Cambricon, and from a growing cohort of newer entrants — plus whatever stockpiles of older Nvidia hardware Chinese companies had accumulated before the restrictions took full effect.

| Date | Policy Action | Impact on Chinese AI Labs |
|---|---|---|
| **Oct 2022** | First BIS export controls on advanced chips | Blocks direct purchase of top-tier Nvidia GPUs |
| **Oct 2023** | BIS expansion to A800/H800 "China-specific" variants | Closes performance-threshold workaround |
| **Dec 2024** | H20 and lower-tier restrictions | Blocks remaining Nvidia China-market SKUs |
| **Jan 2026** | Cloud rental extension codified | Blocks overseas GPU rental workaround |
| **Nov 2026** | Four federal smuggling cases ($974M) | Signals enforcement escalation |

*Sources: US Bureau of Industry and Security, federal court filings (Nov 2026), HN Discussion thread (Nov 30, 2026).*

The November 2026 federal cases added a enforcement dimension that changed the risk calculus for Chinese companies. Four separate cases, collectively tracing $974 million in Nvidia chips and servers to Chinese end users, demonstrated that the gray-market supply chain Chinese labs had relied on was under active investigation. The message from Washington was unambiguous: acquiring restricted AI hardware through intermediaries is now treated as a law enforcement matter, not a regulatory gray area.

Wu, on the earnings call, did not mince words about the impact. He said the new US rules would affect Alibaba's products and services in 2027 and create "**very big uncertainty**" for the global supply chain. That phrasing — unusually direct for a CEO speaking on a recorded investor call — reflects the reality that export controls are no longer a background constraint on Chinese AI. They are the defining variable shaping every major technology decision Alibaba makes.

---

## The Full-Stack Logic: Why Vertical Integration Now

Alibaba's chip pivot is not merely a defensive reaction to export controls. It is the culmination of a full-stack strategy that Alibaba has been assembling — deliberately, and with increasing公开 visibility — since at least 2023. The logic of that strategy is straightforward: in a world where compute is constrained, the company that controls the most layers of the AI stack captures the most value from every unit of computation.

The stack, from bottom to top, looks like this: T-Head designs the silicon. Alibaba Cloud operates the data centers that house it. The Zhenwu Supernode architecture links individual chips into training-class clusters. Qwen provides the model layer — the actual intelligence that customers interact with. Bailian (known internationally as Model Studio) provides the platform layer where developers build applications. And Alibaba's enterprise sales force delivers those applications to customers.

| Stack Layer | Product | Role in Full-Chain Strategy |
|---|---|---|
| **Silicon design** | T-Head (Zhenwu M890/V900) | Eliminates dependence on foreign chip supply |
| **Data centers** | Alibaba Cloud infra | 20+ GW capacity target by 2032 |
| **Cluster architecture** | Zhenwu Supernode (128-card / 500K-card) | Custom interconnect for scale-out training |
| **Model** | Qwen family (open-weight + hosted Max tier) | Intelligence layer; global developer ecosystem |
| **Platform** | Bailian / Model Studio | Developer tools, agent framework, deployment |
| **Inference marketplace** | Bailian on domestic chips | Customer-facing inference using Chinese silicon |
| **Distribution** | Alibaba Cloud enterprise sales | Direct channel to Chinese enterprise customers |

*Source: Alibaba Group disclosures, Apsara Conference presentations, TechNode analysis.*

The economic logic of this integration is compelling. Wu explicitly stated on the earnings call that coordination between Alibaba's own chips and its own models would "improve computing costs and application development efficiency." In practice, this means T-Head can optimize the V900's architecture for Qwen's specific computational patterns — the attention mechanisms, mixture-of-experts routing, and memory access patterns that define how Qwen models train and inference. Nvidia, designing for a global market of diverse workloads, cannot offer that level of co-optimization. A chip designed for one model family can extract performance that a general-purpose accelerator leaves on the table.

There is also a margin argument that matters enormously for a publicly traded company. Alibaba has been spending aggressively on AI infrastructure — the 20+ GW data center target by 2032 implies capital expenditure in the tens of billions of dollars annually. Every percentage point of that spend that flows to T-Head instead of Nvidia is margin that stays inside the Alibaba ecosystem. Wu acknowledged in earlier earnings discussions that T-Head's deployment ratio within Alibaba Cloud remains constrained by domestic semiconductor manufacturing capacity, but noted that this capacity "is in continuous expansion." As that manufacturing capacity grows, the cost advantage compounds.

---

## The Broader Ecosystem: Beyond Alibaba

Alibaba's chip declaration does not exist in isolation. It is the most visible signal of a broader movement across China's AI industry toward what analysts are calling "compute sovereignty" — the ability to train and serve frontier AI models without dependence on hardware subject to foreign export controls.

The landscape of domestic Chinese AI silicon has matured rapidly. Huawei's **Ascend 910B** has been the workhorse of state-aligned AI projects and was used to train DeepSeek's earlier models. **Cambricon**, once dismissed as a niche player, has seen its valuation surge as export controls made domestic alternatives strategically critical. Startups like **Biren Technology**, **Moore Threads**, and **Enflame** have each raised significant capital to build GPU-class accelerators. And Alibaba's own T-Head competes in this market alongside its internal supply role, selling Zhenwu chips and Supernode clusters to external customers through Alibaba Cloud.

| Company / Chip | Target Segment | Key Deployment | 2026 Status |
|---|---|---|---|
| **T-Head Zhenwu M890/V900** | Cloud training + inference | Alibaba Cloud, 650+ customers | V900 in pre-production; Q1 2027 mass production |
| **Huawei Ascend 910B/910C** | Training + inference | DeepSeek (earlier models), state projects | Volume production; constrained by SMIC capacity |
| **Cambricon Siyuan series** | Training + inference | Cloud providers, government | Revenue surging; profitable in 2026 |
| **Biren BR100** | Training | Select cloud deployments | Post-sanctions redesign complete |
| **Moore Threads MTT series** | Inference + graphics | Gaming, edge AI | IPO-bound; consumer GPU pivot |
| **Enflame S60** | Training | Cloud inference clusters | Growing commercial traction |

*Sources: Company disclosures, TrendForce, industry reporting (November 2026).*

The key bottleneck is not design — multiple Chinese companies have demonstrated capable chip architectures. It is manufacturing. The most advanced Chinese AI accelerators are fabricated by **SMIC** (Semiconductor Manufacturing International Corporation) using its N+2 process, a 7-nanometer-class technology that lags TSMC's most advanced nodes by several generations. SMIC's capacity at these advanced nodes is finite, and it serves multiple competing customers simultaneously: Huawei's HiSilicon, T-Head, Cambricon, and others all draw from the same fab capacity.

This is why Wu's acknowledgment that T-Head deployment is "mainly constrained by domestic semiconductor production capacity" is perhaps the most honest and most important part of the entire announcement. The chips are designed. The architecture works. What limits how fast Alibaba can replace Nvidia is not engineering talent or capital — it is how many wafers SMIC can push through its most advanced lithography lines per month. That is a constraint that no amount of corporate ambition can overcome on a quarterly earnings timeline.

---

## What We Know vs. What We're Guessing

The information asymmetry around Alibaba's chip program is significant. On one side, we have confirmed facts from regulatory filings, earnings calls, and conference presentations. On the other, we have inference, extrapolation, and the gap-filling that characterizes coverage of Chinese AI. Separating the two is essential for any serious analysis.

| Category | Confirmed Facts | Informed Inference | Pure Speculation |
|---|---|---|---|
| **Training status** | Next-gen Qwen training on T-Head chips (Nov 19) | Training likely on M890 Supernodes, not V900 (V900 not in mass production until Q1 2027) | Claims that Qwen 4.x is "fully trained on V900" |
| **Chip performance** | V900 is 3x M890; 216 GB HBM; 1,200 GB/s | V900 performance likely approaches A100-class but below H100 | Claims that V900 "matches H100" or "beats B200" |
| **Supply timeline** | "Vast majority" of new supply post-2027 from T-Head | Transition likely gradual; existing Nvidia fleet still in use through 2027+ | Claims of total Nvidia elimination by 2027 |
| **Model timeline** | Next-gen Qwen in training; no release date | Release likely H1 2027, aligned with V900 mass production | Specific Q1/Q2 launch dates attributed to sources |
| **Cost advantage** | Wu: chip-model coordination improves costs | Savings likely 15-30% on training compute vs. imported alternatives at current scale | Precise cost-per-token comparisons without data |
| **Ecosystem impact** | Bailian offers inference on domestic chips | Enterprise customers increasingly defaulting to domestic silicon for compliance | Claims that foreign chips will be "banned" in Chinese cloud |

*Confirmed sources: Alibaba Group Q3 earnings call (Nov 19, 2026), Apsara Conference (Sep 22, 2026), TechNode, AFP, Nikkei Asia. Inference and speculation categories are the author's analysis.*

The distinction between "training on T-Head" and "training exclusively on T-Head" is particularly important. Wu's statement confirms that T-Head silicon is involved in the training run. It does not confirm that Nvidia hardware plays no role. Most analysts believe Alibaba is using a mixed fleet — T-Head Supernodes for a significant portion of the training compute, with any remaining accessible Nvidia hardware contributing alongside. The transition is real but not absolute, and framing it as a clean break oversimplifies a complex, multi-year infrastructure migration.

---

## Why This Matters Beyond China

The significance of Alibaba's chip declaration extends well beyond China's borders. It has implications for the global AI industry, for US technology policy, and for every company — in every country — that is trying to figure out what the future of AI compute looks like when the assumption of universal Nvidia access can no longer be made.

**For the global AI industry**, Alibaba's move is a proof of concept for vertical integration as a response to supply chain risk. If the next Qwen — trained substantially on domestic Chinese silicon — matches or approaches the performance of models trained on frontier Nvidia hardware, it will demonstrate that the Nvidia monopoly on training-class compute is not permanent. That proof would accelerate similar efforts in other countries — India, Saudi Arabia, the European Union — that have their own strategic motivations for reducing dependence on American chip suppliers.

**For US technology policy**, the announcement creates an awkward feedback loop. Export controls were designed to slow Chinese AI progress by restricting access to the hardware needed to train frontier models. But those same controls created the commercial imperative that pushed Alibaba to invest billions in domestic silicon — investment that would have been harder to justify when Nvidia chips were freely available. The policy is working, in the sense that Chinese labs no longer have access to the best hardware. But it is also working, in the unintended sense that Chinese labs are building the capacity to replace that hardware entirely.

**For Nvidia**, the long-term threat is not the loss of Chinese market revenue — that is already largely priced in. The threat is the precedent. If Chinese domestic silicon can train frontier models at competitive cost, other markets will take notice. Nvidia's moat has always been the combination of hardware performance and software ecosystem (CUDA). Alibaba's counter is full-stack integration: when you control the model, the platform, and the cloud, you do not need CUDA. You need only the narrow software stack that serves your specific models, and that is a much easier problem.

**For enterprise AI buyers**, the practical implication is that the global compute market is bifurcating. Chinese enterprises will increasingly buy AI infrastructure built on domestic silicon, both for compliance reasons and because the co-optimized Alibaba stack will likely offer better price-performance for Qwen-based workloads. Non-Chinese enterprises will continue on the Nvidia ecosystem for the foreseeable future. The two ecosystems will run in parallel, with translation layers (open-weight model formats, standardized APIs) providing limited interoperability at the margins.

---

## The Road Ahead

The timeline from here is defined by three milestones, all of which are visible on the horizon. The first is **V900 mass production in Q1 2027**, which will determine whether T-Head can actually deliver the volumes Alibaba needs to shift the majority of its training compute to domestic silicon. Manufacturing yield at SMIC's advanced nodes is the variable to watch — not the chip design, which appears sound.

The second is the **release of the next-generation Qwen model** currently in training. If it performs at or near the level of contemporaneous frontier models from OpenAI, Anthropic, or Google, the "trained on domestic chips" story becomes a validation of China's compute sovereignty strategy. If it underperforms, the narrative shifts to "domestic silicon is not yet sufficient for frontier training" — a setback that would slow but not reverse the overall trajectory.

The third is the **US policy response**. The current export control framework assumes that restricting hardware access slows Chinese AI development. If Alibaba demonstrates that the restriction is merely redirecting Chinese compute investment toward self-sufficiency, the policy rationale will face renewed scrutiny — both from those who think it is not restrictive enough and from those who think it is accelerating the emergence of a parallel AI ecosystem that the US cannot influence.

![The compute bifurcation — two parallel AI hardware ecosystems are emerging, with Alibaba's T-Head at the center of the Chinese stack](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=800&q=80)
*Two stacks, one industry: the global AI compute market is bifurcating into parallel ecosystems. Photo: Unsplash*

Wu set a target of more than 20 GW of Alibaba Cloud data-center capacity by 2032. At current accelerator power densities, that capacity implies millions of AI chips. The question is not whether Alibaba will deploy them. The question is who designs them, who fabricates them, and whether the silicon can keep pace with the ambition of the models it is meant to serve.

---

## How the Community Is Reading It

**Hacker News:**

> "Everyone's treating this as a chip story but it's really a supply chain story. Alibaba didn't decide to train Qwen on T-Head chips because T-Head chips are better. They did it because the $974M smuggling case just proved that the gray-market Nvidia pipeline is under active federal investigation. The earnings call was Alibaba saying 'we see the same news you do, and we've been planning for it since 2023.'" — *supplychain_realist*

**知乎 (Zhihu):**

> "很多人忽略了一个细节：吴永明说2027年之后'新增'AI芯片供应主要来自平头哥，没说现有的Nvidia集群要淘汰。这意味着至少到2028年，阿里可能还是混合部署。真正的全量切换取决于中芯国际的先进制程产能能不能跟上。芯片设计已经不是瓶颈了，制造才是。" — *知乎用户 半导体行业观察* ("Many people are missing a detail: Eddie Wu said new AI chip supply after 2027 would primarily come from T-Head — he didn't say existing Nvidia clusters would be retired. This means mixed deployment through at least 2028. The full transition depends on whether SMIC's advanced process capacity can keep up. Chip design is no longer the bottleneck. Manufacturing is.")

**X / Twitter:**

> "The most important number in Alibaba's earnings call wasn't a revenue figure. It was '500,000 cards.' That's the V900's theoretical cluster ceiling. Nobody in the world is building training clusters at that scale — not OpenAI, not Google, not xAI. Whether Alibaba ever gets there is beside the point. The fact that the architecture supports it changes what 'frontier compute' means." — *@compute_scout*

**微博 (Weibo):**

> "平头哥这次的V900芯片最让人意外的不是性能参数，而是阿里第一次公开承认自己在用自研芯片训练旗舰模型。之前所有国产芯片的'训练能力'都是实验室数据或者小规模验证，这次是动真格的。如果下一代Qwen在V900上训出来的效果不输用Nvidia训练的版本，那整个中国AI产业的算力焦虑就能缓解一大半。" — *@科技芯片君* ("The most surprising thing about T-Head's V900 isn't the performance specs — it's Alibaba publicly admitting for the first time that it's using its own chips to train flagship models. Before this, all 'training capability' claims for domestic chips were lab data or small-scale validation. This is the real deal. If next-gen Qwen trained on V900 matches what Nvidia-trained versions could achieve, it would relieve more than half of the Chinese AI industry's compute anxiety.")

**Reddit (r/MachineLearning):**

> "The 3x performance claim for V900 over M890 is interesting but without absolute FLOPS numbers it's impossible to benchmark against Nvidia hardware. What's more telling is the 216 GB HBM figure — that's 50% more than the H100's 80 GB and competitive with the H200's 141 GB. Memory capacity is often the binding constraint for large-model training. If the V900 delivers that memory at scale, the performance-per-dollar calculus changes significantly." — *u/SiliconAnalyst*

**GitHub / developer community:**

> "As someone who deploys Qwen models in production, this announcement matters less for the hardware and more for what it implies about Qwen's future availability. If Alibaba can train on its own chips without Nvidia dependence, the open-weight Qwen releases become more sustainable — they won't be constrained by export-control-related compute shortages. That's good for everyone building on Qwen outside China too." — *qwen-deployer, Hugging Face community discussion*

---

## Related Articles

- [China's Post-NVIDIA Era: How Domestic Chips Reached the Frontier](/blog/china-ai-post-nvidia-domestic-chip-frontier-2026/)
- [US Sanctions Built China's AI Chip Industry: The Cambricon-SMIC Story](/blog/us-sanctions-built-china-ai-chip-industry-cambricon-smic-2026/)
- [YMTC's $49 Billion IPO: The Sanctions Reversal Nobody Predicted](/blog/ymtc-49-billion-ipo-nand-sanctions-reversal-2026/)
- [The Model That Thinks Twice: How Z.AI's GLM-5.4 Plans to Beat Three-Trillion-Parameter Rivals With 750 Billion](/blog/zai-glm-5-4-loop-transformer-750b-frontier-2026/)
