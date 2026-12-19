---
title: "The Chip Squeeze: How America's Compute Blockade Slowed China's AI Boom — and Forced a Huawei Pivot"
date: "2026-12-20"
author: "AIinChina"
meta_title: "China AI Chip Crunch 2026: 10.8x Compute Gap and the Ascend Pivot"
description: "From June's weekly model drops to December's silence: how the US compute blockade created a 10.8x gap, slowed China's AI labs, and triggered a race onto Huawei Ascend chips."
image: "https://images.unsplash.com/photo-1518770660439-4636190af475?w=1200&q=80"
tags: ["Huawei Ascend", "Export Controls", "Compute Gap", "DeepSeek", "AI Chips", "Semiconductors"]
---

*From June's weekly model drops to December's near-silence: how Washington's tightening compute blockade created a 10.8x capability gap, forced China's AI labs to ration GPUs, and triggered the largest domestic chip adaptation effort in the country's history.*

---

## The Present Moment: An Industry Waiting for Silicon

On December 18, China's most influential business magazine made an unusual editorial choice. Caixin Weekly, the country's premier financial publication, dedicated its entire cover story to a single image and four characters: **国模等芯** — *China's models are waiting for chips.*

The story landed one week after the most consequential geopolitical dinner of the year. On December 15, President Trump and President Xi Jinping met at Trump's Doral golf estate in Miami on the sidelines of the G20. According to China's official readout, Trump "vowed to cooperate" on chip supply chains. Trump himself told reporters the US was "willing to export more chips to China." The White House offered no immediate confirmation.

Between those two events sits a story that has been building for six months — one that reframes everything we thought we knew about the global AI race. It is not a story about model architectures or benchmark scores. It is a story about *silicon scarcity*, and about what happens when the world's most prolific AI ecosystem runs out of the one resource it cannot algorithmically optimize its way around.

The numbers, compiled by the Center for Technology and Statecraft (COTSA) in a December report that lit up Chinese policy circles, are stark. Convert every available compute source into NVIDIA B300-equivalent units, and the top five American model teams control an average of roughly **1.4 million B300e**. The top five Chinese teams? Approximately **130,000**. A gap of **10.8x** — and that is the *optimistic* reading, assuming every domestic chip performs as advertised.

| Metric | US Top-5 Model Teams | China Top-5 Model Teams | Gap |
|---|---|---|---|
| Avg B300-equivalent compute | ~1,400,000 | ~130,000 | 10.8x |
| Primary chip source | NVIDIA B200/B300, Google TPU | NVIDIA H20 (legacy), Huawei Ascend, rental | Controlled vs. constrained |
| Chip cost environment | Wholesale domestic pricing | 2-4x markup via intermediaries | Structural disadvantage |
| Supply stability | High | Vulnerable to policy shifts | Existential risk |
| Rental fallback | Domestic cloud surplus | Southeast Asia (now blocked) | Rapidly closing |
| Compute futures hedge | CME contracts (launched May 2026) | No equivalent market | No price hedge |

*Source: COTSA December 2026 report; Guotai Haitong Securities; Caixin*

And yet — paradoxically — December has also produced some of China's most impressive engineering achievements of the year. DeepSeek shipped a model trained partially on domestic silicon. MiniMax scaled a 2.74-trillion-parameter system across heterogeneous chips. Kimi deployed day-one inference on Huawei hardware.

To understand how both things can be true at once, you have to go back to the beginning.

---

## Phase 1: The Golden Age (June–October 2026)

If you were watching Chinese AI in mid-2026, the pace felt almost unreal.

Between June and October, the country's leading labs shipped frontier-class models at a cadence that made American release schedules look glacial. Zhipu dropped GLM-5. Kimi shipped K3. DeepSeek iterated through V4.1. MiniMax launched M3. Qwen pushed major updates. Tencent's Hunyuan, ByteDance's Seed, Xiaomi's MiMo, StepFun — the list went on and on. Chinese media described it as "你方唱罢我登场" — *one takes the stage as another exits* — a rotating cast of releases that kept developers in a permanent state of pleasant whiplash.

The user response was enormous. By February 2026, China was consuming an estimated **180 trillion tokens per day** across all AI services — a figure that had grown **1,800x in two years**. DeepSeek's V4.1-Flash alone was processing **83.8 trillion calls per week** on OpenRouter, roughly five times the volume of the second-most-used model. At its peak, the API was fielding **70 million requests per minute**.

China's labs weren't just keeping pace with American frontier models. In several categories — coding, mathematical reasoning, agentic tool use — they were matching or beating them at a fraction of the cost.

But beneath the surface, the fuel gauge was already drifting toward empty.

| Period | Release Cadence | Flagship Drops | Market Energy |
|---|---|---|---|
| Jun 2026 | Weekly | GLM-5, Kimi K3, Qwen-3 Max | Explosive |
| Jul 2026 | Weekly | DeepSeek V4.1, MiniMax M3 | Sustained |
| Aug 2026 | 2-3 per week | Hunyuan-Large 2, Seed 2.0, MiMo-7B | Peak velocity |
| Sep 2026 | Multiple | StepFun-5, GLM-5.1, Qwen-3.5 | Still accelerating |
| Early Oct 2026 | Pre-holiday burst | Kimi K3.1 preview, MiniMax M4 preview | Final surge |
| Post-Oct holiday | Dramatic slowdown | Flash-tier updates only | Quiet |
| Nov 2026 | Sparse | Small updates, no major frontier drops | Concerning |
| Dec 2026 (to date) | Selective | DeepSeek 1214, MiniMax M4, Kimi K3.1 Pro | Precision over volume |

The warning signs were there for anyone who knew where to look. NVIDIA's H200 — the most advanced chip Washington had permitted for China export — was already under case-by-case licensing since January 2026, capped at 50% of US customer volume. Every Chinese lab knew the pipeline was narrowing. But the full implications wouldn't become clear until the calendar turned to October.

---

## Phase 2: The Crackdown (October–November 2026)

When it came, it came from multiple directions at once.

**October 2026.** The US government moved to close what it saw as the last three doors. First: **transshipment rules** that designated Indonesia, Malaysia, Singapore, Thailand, and Brazil as high-risk routing destinations — effectively treating any chip shipment touching those countries with the same suspicion as a direct China delivery. Chinese labs had been renting compute capacity in Southeast Asian data centers as a workaround; that channel was now surveilled and choked.

Second: **overseas foundry restrictions** targeting Chinese AI chip designers who had been using foreign contract manufacturers for advanced packaging and production. Even domestic chip companies could no longer reliably access global manufacturing capacity.

Third: **licensing ratchets** that converted administrative discretion into something approaching a hard ceiling. The numbers tell the story: of **3.4 million** advanced AI chip applications submitted, only **880,000** were approved — a **25.5% approval rate** that Guotai Haitong Securities warned could soon be locked into legislation via the FY2027 NDAA. Four provisions in the compromise text — OVERWATCH, MATCH, Chip Security, and BLEED — threatened to codify the restrictions permanently.

**November 2026.** NVIDIA confirmed a **full halt to H200 sales to China**, closing even the case-by-case licensing channel that had been operating since January. The company's export-compliant chip lines — L20, RTX Pro 5000, RTX Pro 5500, and RTX Pro 6000D — were quietly discontinued for the Chinese market in December, with RTX Pro 5500 December deliveries cancelled outright.

The market effects were immediate and brutal.

| Date | Event | Impact |
|---|---|---|
| Jan 13, 2026 | BIS moves H200/MI325X to case-by-case licensing | 50% volume cap, end-use certifications required |
| May 2026 | BIS clarifies rules reach Chinese-controlled entities *anywhere* | Overseas rental workaround narrowed |
| Jun 16, 2026 | BIS "is informed" letter under EAR Part 744 | Military-intelligence end-use control activated |
| Oct 2026 | Transshipment rules: 5 Southeast Asian countries + Brazil | Rental compute channel blocked |
| Oct 2026 | Overseas foundry restrictions | Chinese chip designers cut off from foreign manufacturing |
| Nov 2026 | NVIDIA halts all H200 China sales | Last NVIDIA high-performance channel closes |
| Dec 2026 | NVIDIA halts export-compliant chip lines | L20, RTX Pro 5000/5500/6000D discontinued |
| Dec 2026 | FY2027 NDAA provisions (OVERWATCH, MATCH, BLEED) advance | 25.5% approval rate may become legal baseline |

*Source: Bureau of Industry and Security, Guotai Haitong Securities (Dec 11 call), The Register, Reuters*

Inside China, the impact was felt within weeks. After Golden Week, the torrent of model releases slowed to a trickle. Updates that did ship were predominantly "Flash" or "turbo" variants — smaller, faster, cheaper iterations of existing models rather than new frontier architectures. One large-model provider, speaking to Caixin anonymously, described the situation bluntly: *"购买、租赁、芯片代工，这是全方位的封堵"* — *"Purchasing, renting, chip foundry services — it's a blockade on every front."*

The B200 and B300 rental market — where Chinese labs had been paying premium prices for access to American silicon through third-party clouds — saw prices collapse **30-40%** as demand imploded. Not because compute became plentiful, but because Chinese companies could no longer reliably access the facilities offering it.

For the first time since ChatGPT ignited the global AI race in late 2022, China's model engine was visibly sputtering.

---

## Phase 3: The Pivot (November–December 2026)

But if the story ended there, it wouldn't be the story of Chinese AI.

What happened next was arguably more significant than the slowdown itself: the entire industry — model labs, cloud providers, chip designers, and the government — executed a coordinated pivot to domestic silicon at a speed that surprised even optimistic observers.

The destination: **Huawei's Ascend ecosystem**.

Huawei had been preparing for this moment since 2019, when US sanctions first cut it off from TSMC and Google. Seven years of forced self-reliance had produced a chip architecture, a software stack (CANN/MindSpore), and a supernode interconnect fabric that were about to get their ultimate stress test.

**December 1.** DeepSeek open-sourced **DeepInfer** — production-grade inference optimization code for Ascend chips, lowering the barrier for every Chinese lab to migrate. The same day, DeepSeek's API suffered a brief outage under heavy load, a reminder of how strained existing capacity had become.

**December 3.** MiniMax launched **M4**, a 2.74-trillion-parameter sparse Mixture-of-Experts model that trained across **both NVIDIA and Ascend 950DT silicon** — plus Alibaba's T-Head Zhenwu M890 — in a single heterogeneous cluster. It was a technical flex that simultaneously acknowledged the new reality: Chinese labs could no longer rely on homogeneous NVIDIA fleets.

**December 4.** China Telecom deployed a **285-billion-parameter** open-source model trained entirely on a single cluster of **8,192 Ascend 910C chips**. No NVIDIA hardware involved.

**December 12.** Moonshot AI shipped **Kimi K3.1 Pro** with **day-one inference adaptation** on Huawei's supernode architecture.

**December 14.** DeepSeek released **V4.1-Flash-1214** — the first version in the V4.1 family to include Ascend 950DT chips in its *training* mix, not just inference. And Huawei's rotating chairman Eric Xu revealed that the company's 2026 revenue would exceed **1 trillion yuan** (~$138 billion), surpassing its pre-sanctions record, with Ascend chip shipments topping **1 million units** for the year.

| Date | Milestone | Chips Involved | Significance |
|---|---|---|---|
| Dec 1 | DeepSeek open-sources DeepInfer | Ascend 910C/950 | Lowers migration barrier for all labs |
| Dec 3 | MiniMax M4 (2.74T MoE) | Ascend 950DT + NVIDIA + T-Head M890 | First heterogeneous training at scale |
| Dec 4 | China Telecom 285B model | 8,192x Ascend 910C | Pure-domestic training proof point |
| Dec 12 | Kimi K3.1 Pro | Ascend supernodes (inference) | Day-one domestic hardware support |
| Dec 14 | DeepSeek V4.1-Flash-1214 | NVIDIA + Ascend 950DT (training) | Domestic chips enter training pipeline |
| Dec 14 | Huawei: revenue >¥1T, Ascend >1M units | — | Domestic silicon reaches commercial scale |

The hardware itself had improved dramatically. The **Ascend 950PR**, designed for inference, delivers 1.56 PFLOPS in FP4 precision with 112GB of custom HBM — priced around $16,000 per unit. The **Ascend 950DT**, built for training, pushes 1 PFLOPS in FP8 with 144GB of HiZQ 2.0 memory at 4TB/s bandwidth. At the system level, the **Atlas 950 SuperPoD** links 8,192 950DT chips across 160 liquid-cooled cabinets into a single 8-ExaFLOPS FP8 machine using Huawei's UnifiedBus 2.0 interconnect.

| Spec | Ascend 950PR | Ascend 950DT | NVIDIA B200 (ref) |
|---|---|---|---|
| Precision focus | Inference | Training | General |
| FP4 compute | 1.56 PFLOPS | — | ~2.5 PFLOPS (est) |
| FP8 compute | — | 1 PFLOPS | ~1.25 PFLOPS (est) |
| Memory | 112GB HiBL | 144GB HiZQ 2.0 | 192GB HBM3e |
| Memory bandwidth | — | 4 TB/s | ~8 TB/s |
| System scale | Atlas 950 SuperPod | 8,192 chips / 160 cabinets | NVL72 rack |
| Cluster FP8 | — | 8 EFLOPS | — |
| Unit price | ~$16,000 | — | ~$40,000+ (China markup) |

*Source: Huawei Connect (Sep 2025), Huawei Cloud Summit (Sep 2026), industry estimates*

Production estimates from Epoch AI suggest Huawei will manufacture approximately **1.5 million Ascend chips in 2026**, up from roughly 800,000 in 2025. Huawei's R&D spending — already above 20% of revenue (25.9% in H1 2026) — exceeds $25 billion annually, more than most national semiconductor programs.

The SuperPods are already shipping. ByteDance and Alibaba received initial Atlas 950 units in the fourth quarter. The next generation — Ascend 960 — is targeted for Q4 2027 with further interconnect improvements.

---

## Phase 4: What's Next (2027 and Beyond)

Three scenarios are competing for 2027.

**The optimistic case.** Domestic chips continue improving at the current pace. Ascend 960 delivers meaningful performance gains. The CITIC Securities forecast — that domestic silicon will meet a growing share of both training and inference demand — proves correct. The Trump-Xi thaw opens a limited channel for NVIDIA's export-compliant chips. China's labs return to regular frontier releases by mid-2027, now running on a mixed domestic-foreign compute base that is resilient to further shocks.

**The base case.** Domestic chips are adequate for inference and mid-scale training but cannot yet support the largest frontier runs. The compute gap persists at roughly current levels. Chinese labs focus on efficiency — sparse architectures, distillation, smaller models — rather than brute-force scaling. Progress continues, but at a measured pace. The gap with American frontier labs widens incrementally but does not become a chasm.

**The pessimistic case.** The NDAA provisions codify the 25.5% approval rate. Domestic chip production hits manufacturing bottlenecks — the advanced packaging and HBM constraints that ByteDance already encountered in September. Model updates remain small and incremental. The 10.8x gap becomes structural.

| Milestone | Expected Date | What to Watch |
|---|---|---|
| DeepSeek IPO filing (STAR Market) | Feb 2027 | $250B valuation; prospectus reveals compute assets |
| FY2027 NDAA final passage | Q1 2027 | Whether 25.5% approval rate becomes law |
| Ascend 960 launch | Q4 2027 | Performance jump vs 950 series |
| NVIDIA China policy | Ongoing | Any H200/B300 licensing revival post-summit |
| China model release cadence | Q1-Q2 2027 | Return to frontier-class drops vs Flash-only |
| Huawei revenue report | Mar 2027 | Full-year 2026 numbers confirm ¥1T+ |
| Domestic HBM progress | 2027 | CXMT advanced memory yields |
| US-China chip negotiations | Q1 2027 | Follow-through from Dec 15 dinner |

One number to anchor expectations: even in the optimistic scenario, China's top labs would still control roughly **one-tenth** the compute of their American counterparts. The question is whether China's efficiency advantages — which DeepSeek demonstrated so dramatically in January 2025 — can continue to compensate for raw hardware scarcity.

The answer will define the next phase of the global AI race.

---

## Social Voices

> **@量子位QbitAI** (Zhihu, Dec 19):
> 国模等芯这四个字，背后是180万亿token的日消耗量和130万张B300等效算力的现实。模型可以一周一个，芯片不能一周一造。
>
> *"Four characters — 'models waiting for chips' — behind them: 180 trillion daily tokens and 130K B300-equivalent compute. You can ship a model every week. You can't fab a chip every week."*

> **@AI_Watcher** (X/Twitter, Dec 18):
> The 10.8x compute gap is actually the *good* news for China. Two years ago it was 23.6x on paper. The bad news is that the remaining gap is the hardest to close — it's not about buying chips anymore, it's about manufacturing them.

> **@半导体的浪漫** (Weibo, Dec 17):
> 七年前的制裁逼出了昇腾生态，现在的全面封锁正在逼出异构训练方案。MiniMax M4在三种不同芯片上训练，这在工程上简直疯狂。封锁从来没能阻止中国的技术进步，只是改变了路径。
>
> *"Sanctions seven years ago forced the Ascend ecosystem. Today's full blockade is forcing heterogeneous training. MiniMax M4 training across three different chip architectures — that's engineering madness. Blockades have never stopped China's technological progress; they've only changed the path."*

> **@compute_realist** (Hacker News, Dec 15):
> Let's be honest: 1.5M Ascend chips at ~60-70% of B200 performance is not 130K B300e. The math doesn't close the 10.8x gap unless production triples. But for inference — which is where the revenue is — it's already sufficient. Training is the bottleneck, not deployment.

> **@财经老周** (WeChat, Dec 16):
> 特朗普说愿意出口更多芯片，但白宫没有确认。这种信号在去年12月也出现过——然后1月13日BIS就出了更严的许可规则。听其言不如观其行。
>
> *"Trump says he's willing to export more chips, but the White House hasn't confirmed. We saw this signal last December too — then BIS dropped stricter licensing rules on January 13. Watch actions, not words."*

> **@ascend_engineer** (Zhihu, Dec 14):
> The DeepInfer open-source release is the real story this month. DeepSeek just gave every Chinese lab a production-tested Ascend inference stack. That's not a workaround — that's infrastructure. The 118 yuan/GPU-hour pricing makes domestic inference cost-competitive with anything NVIDIA offers through legal channels.

---

## Sources

- **Caixin Weekly** — Cover story "国模等芯" (Dec 18, 2026) and follow-up "国产大模型急缺算力" (Dec 19, 2026)
- **COTSA (Center for Technology & Statecraft)** — December 2026 compute capacity estimates
- **Guotai Haitong Securities** — Policy conference call, December 11, 2026 (880K/3.4M approval figures; NDAA provisions)
- **Bloomberg / Yahoo Finance** — "China says Trump vowed to 'cooperate' on chips at Xi dinner" (Dec 15, 2026)
- **The Register** — Huawei Ascend sales claims (Sep 30, 2026); NVIDIA export-compliant chip halts (Dec 2026)
- **Aitra AI Infra Newsfeed** — NVIDIA shipment halts, RTX Pro cancellations (Dec 19, 2026)
- **Epoch AI** — Ascend production estimates (~1.5M units for 2026)
- **Reuters / Economic Times** — NVIDIA Q4 earnings, China revenue guidance
- **Huawei Connect (Sep 2025) / Huawei Cloud Summit (Sep 2026)** — Ascend 950PR/950DT specifications, Atlas 950 SuperPoD architecture
- **DeepSeek / MiniMax / Moonshot AI** — Official model release documentation (Dec 2026)
- **arXiv** — "How Much Progress Has There Been in NVIDIA Datacenter GPUs?" (Jan 2026)

---

*This article was researched and written on December 20, 2026. All facts cited are drawn from publicly available sources as of that date. The compute gap figures represent estimates that vary by methodology; readers are encouraged to consult primary sources for the most current data.*
