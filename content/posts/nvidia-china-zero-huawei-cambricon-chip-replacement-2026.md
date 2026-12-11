---
title: "The Chip Replacement: How China Built a Domestic Empire on NVIDIA's Exit"
date: "2026-12-12"
author: "AIinChina"
meta_title: "NVIDIA's China Collapse: From 95% to Zero, Who Took the Market"
description: "NVIDIA's China AI chip market share went from 95% to near zero. We compare how Huawei, Cambricon, and China's domestic chip ecosystem replaced the world's most valuable semiconductor company."
image: "https://images.unsplash.com/photo-1591488320449-011701bb6704?w=1200&q=80"
tags: ["China AI", "NVIDIA", "Huawei Ascend", "Cambricon", "AI Chips", "Semiconductor", "Export Controls", "Domestic Replacement"]
---

In January 2024, NVIDIA CEO Jensen Huang walked onto a Las Vegas stage and declared China a "vibrant and important market" for the company's AI chips. He was being diplomatic. The reality was that NVIDIA still controlled roughly 95% of China's AI accelerator market, a position built over a decade of CUDA ecosystem lock-in that seemed almost unassailable.

Less than two years later, Huang stood before investors and said something no semiconductor executive had ever admitted: his company's share of China's AI chip market had fallen to **near zero**. Not because Chinese customers preferred alternatives. Not because of pricing. Because the United States government had decided that NVIDIA's best products could not be sold to the world's largest AI market — and China had responded by building the alternative Washington feared most.

This is a story with two subjects. On one side: NVIDIA, the most valuable semiconductor company in history, which wrote down billions in China revenue and watched the world's largest AI compute market disappear from its income statement. On the other side: a domestic Chinese chip industry that went from "fallback option" to "primary supplier" in less than 24 months. The question these two stories answer together is simple: **what actually happened to China's AI compute after NVIDIA left, and does the replacement hold up?**

---

## Subject A: The NVIDIA Collapse — Anatomy of a 95-to-Zero Descent

The numbers behind NVIDIA's China exit remain staggering when laid out end to end. The company went from commanding an effective monopoly to statistical irrelevance in the span of eight quarters.

| Period | NVIDIA China AI Chip Share | Key Event |
|--------|---------------------------|-----------|
| 2019–2022 | ~95% | CUDA ecosystem dominance, A100/H100 unrestricted |
| October 2022 | ~85% | First US export controls (A100, H100 banned) |
| November 2023 | ~75% | A800/H800 compliance chips banned; H20 introduced |
| April 2025 | ~55% | H20 sales halted under expanded rules |
| January 2026 | ~34% | H200 cleared for China but "effectively not sold" |
| May 2026 | Near 0% (enterprise) | Jensen Huang confirms zero market share in AI accelerators |
| December 2026 | ~8% (projected FY) | Morgan Stanley models residual legacy GPU sales only |

*Sources: Morgan Stanley, IDC, Bernstein Research, company earnings*

The intermediate years were defined by a cat-and-mouse game. Each time Washington expanded its export rules, NVIDIA engineered a new compliance SKU: first the A800, then the H800, then the H20 — each progressively weaker, each buying a few more quarters of market access. The H20, designed to fall just under the performance thresholds in the October 2023 rules, became China's best-selling AI chip in 2024, generating an estimated $12 billion for NVIDIA in a single year.

Then the rules changed again. In April 2025, the US effectively halted H20 sales, catching NVIDIA in a trap of its own design: it had built a compliance product, Washington decided compliance products were still too capable, and the H20 joined the banned list alongside everything else. The H200 was technically cleared in January 2026 through a quota system that capped sales at 75,000 units, but by then something fundamental had shifted. Chinese buyers had stopped waiting for the next NVIDIA workaround. They had spent two years building around NVIDIA entirely.

![Macro photograph of semiconductor wafer showing intricate circuit patterns](https://images.unsplash.com/photo-1518770660439-4636190af475?w=800&q=80)

The financial damage is visible in NVIDIA's Greater China revenue, which collapsed from a peak of roughly $15 billion annually to a fraction of that. But the strategic damage runs deeper. Every quarter that Chinese customers spent engineering their infrastructure around domestic chips was a quarter they were not deepening their CUDA dependency. NVIDIA's moat was never just silicon — it was the accumulated years of developer tooling, optimization libraries, and institutional knowledge built on CUDA. That moat only matters if customers keep standing inside it.

---

## Subject A, Continued: Why the Compliance Strategy Failed

NVIDIA's approach to China followed a rational playbook: comply with the letter of export controls while lobbying against their expansion, and engineer products that maximized performance within whatever rules Washington set. The approach failed for three reasons that, in hindsight, look inevitable.

**First, the goalposts kept moving.** Every compliance SKU NVIDIA produced became a target for the next round of restrictions. The company spent engineering resources building A800s, H800s, and H20s that each had a shelf life measured in quarters. By the time H20 was banned, Chinese buyers had learned not to trust the longevity of any NVIDIA product line — a trust problem no chip specification could solve.

**Second, China stopped waiting.** The 2022 controls were initially viewed inside China as a crisis. Companies stockpiled banned chips, gray-market prices for A100s hit $20,000 per unit, and research labs rewrote training pipelines to squeeze more from limited hardware. But by 2024, the crisis response had evolved into a deliberate substitution strategy. The government's directive to state-owned enterprises to source domestic chips in data centers, combined with massive procurement programs, created a guaranteed revenue floor for Chinese chipmakers regardless of their performance relative to NVIDIA.

**Third, the performance gap stopped mattering as much as it used to.** AI inference — running trained models to serve users — became the dominant workload as China's consumer AI market exploded. Daily token consumption across Chinese AI services hit **140 trillion in March 2026**, an order of magnitude above where it sat in early 2025. Inference workloads are more tolerant of hardware variation than training runs. A chip that delivers 60% of NVIDIA's training performance but costs half as much and is available in unlimited quantities wins the inference economics. China's domestic chips were always going to be competitive there first.

---

## Subject B: The Replacement — Huawei Ascend and the New Core

If NVIDIA's exit is the demand-side shock, Huawei is the supply-side answer. The company that the US tried hardest to isolate — cut off from TSMC's leading-edge fabs, restricted from American software tools, locked out of the global semiconductor supply chain — has become the default provider of AI compute for the world's most demanding AI market.

The Ascend trajectory tells the story in numbers:

| Metric | 2024 | 2025 | 2026 (Projected) |
|--------|------|------|-------------------|
| Ascend cards shipped | ~350,000 | ~810,000 (IDC) | 1.6M+ dies |
| Huawei AI chip revenue | ~$3B | ~$7.5B | ~$12B (+60%) |
| Ascend 950PR units | — | — | 150,000–200,000 |
| Market share (China) | ~3% | ~20% | ~62% (Morgan Stanley) |
| Major customer commitments | Pilot programs | Government, telecom | ByteDance $5.6B, Alibaba, Tencent, Baidu |

*Sources: IDC, Morgan Stanley, Counterpoint, Bloomberg*

The Ascend 950 series, which entered mass production in mid-2026, represents the pivot point. The 950PR delivers inference performance roughly **three times that of NVIDIA's H20** — the compliance chip that was, until recently, the most capable AI accelerator legally sold in China. That comparison matters less than it once did, because the H20 itself is now banned. But it reframes the question Chinese buyers ask: not "is Ascend as good as H100?" but "is Ascend better than the best thing we can actually buy from NVIDIA?" The answer, since April 2025, has been yes.

Huawei's real advantage, however, is not any single chip. It is the full-stack integration that NVIDIA itself pioneered and that Washington inadvertently forced China to replicate. Huawei controls the chip design (HiSilicon), the manufacturing partner (SMIC), the interconnect hardware, the cluster management software (CANN, its CUDA equivalent), and the server systems (Atlas). When DeepSeek released V4, every major domestic chip achieved **"Day-0" adaptation** — meaning the model ran on Huawei, Cambricon, Hygon, and Moore Threads hardware on launch day, without extended debugging. That ecosystem coordination is not something a single chip company can replicate; it requires national-scale industrial policy.

The co-design trend has accelerated further. A teardown analysis published in June 2026 found that parts of DeepSeek V4's architecture were specifically designed for the Ascend 950DT inference chip — the model and the silicon are being built for each other, in the same way Google designs TPUs alongside its model teams. This is a structural advantage that compounds over time: every new Chinese model that launches with Day-0 domestic chip support makes the domestic ecosystem slightly harder to leave.

---

## Subject B, Continued: The Broader Ecosystem Beyond Huawei

Huawei's dominance, while impressive, is not the whole story. The most strategically significant development in China's chip industry during 2026 is not that one company replaced NVIDIA — it is that **an entire competitive tier** emerged behind Huawei, creating redundancy and specialization that a single-vendor ecosystem could never provide.

Cambricon is the clearest example. The company, founded by brothers Chen Tianshi and Chen Yunji from the Chinese Academy of Sciences, spent years as a money-losing also-ran. In 2025, something shifted. Revenue surged more than 4,000% year-on-year in the first half. By Q1 2026, the company posted **¥2.885 billion in quarterly revenue (up 159.6% YoY) and ¥1.013 billion in net profit (up 185% YoY)** — the first sustained profitability for a pure-play Chinese AI chip designer. In June 2026, Cambricon became the first domestic AI chip company to cross the **¥1 trillion market capitalization** threshold on the STAR Market.

Cambricon's Siyuan 690, which began shipping to internet customers in 2026, targets NVIDIA H100-class inference performance at a fraction of the cost. The company plans to ship approximately 500,000 units in 2026, constrained primarily by SMIC's 7-nanometer-class foundry capacity rather than demand. Its ASIC-based architecture — purpose-built for AI inference rather than general-purpose GPU computing — gives it a cost advantage in the workload that dominates Chinese AI deployment.

| Company | 2026 Projected Share | Key Product | Target Segment | Status |
|---------|---------------------|-------------|----------------|--------|
| Huawei (Ascend) | 62% | Ascend 950PR/DT | Full-stack, training + inference | Mass production |
| Cambricon | 14% | Siyuan MLU690 | Internet inference, data centers | Shipping |
| Alibaba T-Head | ~5% | Zhenwu PPU | Alibaba Cloud internal workloads | In deployment |
| Baidu Kunlunxin | ~5% | Kunlun P800 | Baidu infrastructure, search/AI | In deployment |
| Hygon (DCU) | ~3% | Shensuan No.2 | Enterprise, lowest migration cost | Shipping |
| Moore Threads | ~1% | MTT S5000 | General-purpose GPU, graphics + AI | Sampling |
| MetaX | ~1% | Xiyun C600 | Cloud inference | Shipping |
| NVIDIA (residual) | ~8% | Legacy A100/H100 stock | Existing installations only | Declining |

*Sources: Morgan Stanley May 2026, Goldman Sachs, IDC, TrendForce*

The capital markets have responded accordingly. MetaX's shares rose **700% on its Shanghai STAR Market debut**. Iluvatar CoreX became China's first GPU company listed on the Hong Kong Stock Exchange in January 2026. Moore Threads, Biren Technology, and Enflame have all signaled IPO intentions. The combined market capitalization of China's listed AI chip companies now exceeds the annual revenue of NVIDIA's entire China business at its peak.

The manufacturing layer is scaling too. SMIC's advanced-node production line is targeting approximately **2.6 million AI chips in 2026**, and Chinese chipmakers collectively plan to triple the country's AI chip output compared to 2025 levels. China IC exports — a broader category covering all integrated circuits, not just AI accelerators — **doubled to $103.5 billion in the first four months of 2026 alone**, driven by AI chip demand, memory price surges, and mature-process capacity expansion.

---

## Head-to-Head: NVIDIA's Stack vs. China's Domestic Stack

Comparing NVIDIA's remaining China presence against the domestic replacement requires looking past raw chip specifications to the full system: silicon, software, manufacturing, ecosystem, and strategic freedom.

| Dimension | NVIDIA in China (2026) | China Domestic Stack |
|-----------|----------------------|---------------------|
| **Market share** | ~8% (legacy sales only) | ~90%+ combined |
| **Best available chip** | H20 (banned) / H200 (quota-capped, 75K units) | Ascend 950PR, Cambricon MLU690 |
| **Chip performance (inference)** | H20: baseline | Ascend 950PR: ~3× H20 |
| **Chip performance (training)** | H100-class (unavailable); H200 (quota) | 1–2 generations behind H100-class |
| **Software ecosystem** | CUDA (mature, global standard) | CANN, Neuware, MLU-Link (rapidly maturing, China-only) |
| **Manufacturing** | TSMC 4nm/3nm (leading edge) | SMIC 7nm-class (N+2/N+3), capacity-constrained |
| **Supply chain security** | Subject to US export rules, unpredictable | Fully domestic, policy-protected |
| **Cost per inference token** | Premium pricing, quota-limited | 30–50% lower at equivalent throughput |
| **Model compatibility** | Universal (all frameworks) | Day-0 support for all major Chinese models |
| **Ecosystem lock-in** | CUDA dependency (high exit cost) | CANN/CANN-equivalent (growing exit cost) |
| **Global scalability** | Worldwide | Rarely deployed outside China |

*Sources: IDC, Morgan Stanley, SemiAnalysis, TrendForce, company disclosures*

The table reveals an asymmetry that defines the current competitive landscape. NVIDIA retains decisive advantages in raw training performance and software maturity. China's domestic stack has already won on availability, cost, supply chain security, and inference economics. The strategic question is which of these advantages compounds faster.

NVIDIA's CUDA advantage erodes every time a Chinese engineer writes code for CANN instead. China's manufacturing constraint relaxes every quarter as SMIC improves yields and expands capacity. On current trajectories, the domestic stack closes the training gap by 2028 while NVIDIA's ability to sell into China shows no sign of recovering — regardless of future policy changes, because the substitution has already happened and reversal costs are now prohibitive.

![Data center server racks illuminated in blue light](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=800&q=80)

The global semiconductor context amplifies the stakes. The World Semiconductor Trade Statistics (WSTS) projects the global chip market to more than double to **$1.8 trillion in 2026**, with AI infrastructure as the primary growth driver. China's AI chip market alone consumed approximately 4 million accelerator cards in 2025. If domestic vendors capture 90% of that volume going forward — as Morgan Stanley, TrendForce, and Bernstein all project — the revenue pool available to fund next-generation R&D becomes self-sustaining. This is the flywheel that export controls inadvertently created: by forcing Chinese buyers to pay domestic premiums, Washington gave China's chip industry the guaranteed revenue it needed to invest through the performance gap.

---

## The Synthesis: What the Comparison Reveals

The comparison between NVIDIA's exit and China's domestic rise yields three conclusions that should reshape how the global AI industry thinks about compute sovereignty.

**The substitution is permanent, not cyclical.** Even if the United States lifted all AI chip export restrictions tomorrow, Chinese buyers would not return to NVIDIA in meaningful numbers. The re-engineering costs of migrating back to CUDA, the supply chain risk of depending on a vendor subject to unilateral government action, and the political imperatives of state-directed procurement all argue against reversal. NVIDIA's China business is not paused. It is over, except for whatever residual legacy sales persist as old installations age out.

**The inference-first strategy is working.** China's chip industry did not try to beat NVIDIA at its own game — building general-purpose training GPUs that match CUDA's flexibility. Instead, it optimized for the workload that actually dominates Chinese AI consumption: inference at massive scale. With 140 trillion daily tokens and climbing, the economics favor chips that deliver the lowest cost per million tokens, not the highest theoretical FLOPS. Cambricon's ASIC approach, Huawei's full-stack integration, and Baidu/Alibaba's custom silicon all reflect this insight. It is a fundamentally different product philosophy from NVIDIA's, and it happens to align with where the entire global AI industry is heading.

**The global market is bifurcating.** China's domestic chips will dominate inside China. NVIDIA and AMD will dominate everywhere else. The overlap — Chinese chips exported internationally, or NVIDIA chips freely sold into China — will remain negligible. This creates two largely separate AI compute ecosystems with incompatible software stacks, different supply chains, and minimal interoperability. For multinational companies, AI labs, and cloud providers, this means maintaining parallel infrastructure or choosing a side. The era of a single global AI compute standard is ending.

---

## What's Next: The 2027 Horizon

Three developments will determine whether China's domestic chip ecosystem can close the remaining training-performance gap and extend its influence beyond China's borders.

**SMIC's manufacturing ramp.** The binding constraint on every domestic chipmaker is foundry capacity at advanced nodes. SMIC's N+3 process — its most sophisticated without EUV lithography — currently yields at rates that limit total AI chip output to roughly 2.6 million units annually. If SMIC can improve yields or add capacity in 2027, the supply ceiling lifts for everyone. If it cannot, domestic chip allocation becomes a zero-sum game between Huawei, Cambricon, and the rest.

**HBM memory.** High-bandwidth memory is the second bottleneck, and it is one where China has almost no domestic production. CXMT has announced HBM2 ambitions, but the gap to SK Hynix and Samsung's HBM3E — let alone the HBM4 entering production in 2027 — remains severe. Huawei's decision to develop self-designed HBM for the Ascend 950 series is a stopgap, not a solution. Memory, not logic, may be the harder wall.

**Software ecosystem maturity.** CANN and its equivalents have improved rapidly, but the depth of CUDA's developer tooling — profiling, debugging, optimization libraries, and the accumulated knowledge of millions of engineer-hours — cannot be replicated quickly. The domestic ecosystem's ability to attract independent developers, not just state-directed enterprise deployments, will determine whether it becomes a genuine platform or remains a collection of government-mandated substitutes.

The global market context, meanwhile, keeps expanding. WSTS projects semiconductor industry revenue to reach **$2.6 trillion in 2027**, with AI accelerators and memory as the primary growth engines. China's share of that market — both as consumer and producer — will shape the industry's structure for the rest of the decade.

---

## Social Voices: The Debate

The chip replacement has generated intense discussion across Chinese and international tech communities. Here is what people are saying:

**@硅谷挖掘机 on Zhihu** (科技话题优秀回答者):
> "出口管制第一天我就说，这不会是中国的冬天，而是中国芯片行业的春天。三年时间，从0到62%的市场占有率，这不是'国产替代'，这是产业重构。最讽刺的是，如果不是美国把H20也禁了，很多互联网公司根本不会认真测试昇腾。真正的竞争压力从来不是来自补贴，而是来自'你买不到别的了'。"
>
> *"I said on day one of the export controls: this won't be China's winter, it will be spring for China's chip industry. Three years, from 0 to 62% market share — this isn't 'domestic substitution,' it's industrial restructuring. The most ironic part: if the US hadn't banned even the H20, most internet companies would never have seriously tested Ascend. Real competitive pressure never comes from subsidies — it comes from 'you can't buy anything else.'"*

**@SemiRealist on X (Twitter):**
> "People keep framing this as 'China replaced NVIDIA' but that's not quite right. NVIDIA was *removed* by its own government, and China built around the gap. The performance gap is still real — Cambricon's best chip is H100-class on inference, not training. The question is whether inference economics matter more than training peak performance. For 90% of deployed AI, they do."
>
> *[English original]*

**@芯片小妹 on Xiaohongshu** (半导体行业从业者):
> "在寒武纪实习过半年，感受最深的是2024年之前公司里大家都很迷茫，觉得性能比不过英伟达，不知道路在哪里。2025年之后完全不一样了，订单多到产线排不过来，HR每天都在疯狂招人。不是说我们的产品突然变好了，而是市场突然不等你'变好'了。这种被需求推着走的感觉，可能是中国芯片行业第一次经历。"
>
> *"I interned at Cambricon for six months. What struck me most was that before 2024, everyone in the company was lost — our performance couldn't match NVIDIA and we didn't know where we were headed. After 2025, everything changed. Orders overwhelmed production lines and HR was hiring frantically every day. It's not that our product suddenly got better — it's that the market suddenly stopped waiting for you to 'get better.' Being pushed forward by demand like this is probably a first for China's chip industry."*

**@老石谈芯 on Weibo** (半导体博主，58万粉丝):
> "冷静一下。国产芯片市占率62%听着很燃，但要看清两个事实：一是SMIC的产能天花板就在那，7nm没有EUV，良率和产能都受限；二是HBM基本靠进口，长江存储的HBM还在实验室阶段。如果2027年美国把HBM也卡死，现在的繁荣可能是虚胖。不要被情绪带节奏，芯片是马拉松，不是百米冲刺。"
>
> *"Let's be calm. 62% domestic chip market share sounds exciting, but two facts matter: one, SMIC's capacity ceiling is right there — 7nm without EUV, with constrained yields and output; two, HBM relies almost entirely on imports, and YMTC's HBM is still in the lab stage. If the US restricts HBM in 2027, today's prosperity could be hollow. Don't get swept up by emotion — chips are a marathon, not a sprint."*

**@neutrino_c on Douban** (科技小组):
> "本质上这是一场豪赌。美国赌中国造不出替代品，中国赌自己能在被掐死之前造出来。目前看中国赌赢了上半场，但下半场才刚开始。CUDA生态不是一朝一夕能复制的，CANN现在的开发者体验我试用过，跟CUDA的差距大概相当于2016年的Android对比iOS——能用，但难受。不过这个差距在缩小，而且中国有全世界最多的工程师来填这个坑。"
>
> *"Essentially this is a high-stakes bet. The US bet China couldn't build alternatives; China bet it could build them before being choked. Right now China has won the first half, but the second half is just beginning. The CUDA ecosystem can't be replicated overnight. I've tried CANN's developer experience — compared to CUDA, it's like Android in 2016 versus iOS: usable, but painful. That gap is closing, though, and China has the world's largest engineer workforce to fill it."*

**@DrMando on GitHub** (Discussion: DeepSeek-V4 Ascend compatibility):
> "Day-0 support for Ascend 950PR on DeepSeek V4 is genuinely impressive. We migrated our inference pipeline from NVIDIA A100s to a mixed cluster (Ascend + Cambricon) in about three weeks. Performance is roughly 80% of what we had per-dollar, but we can actually buy the hardware, which matters more than benchmarks when you're capacity-constrained. The CANN documentation has improved dramatically since 2024."
>
> *[English original]*

---

## Final Assessment

The chip replacement is not a story about one company beating another. It is a story about industrial policy, market dynamics, and geopolitical miscalculation producing an outcome that neither side fully intended. Washington wanted to slow China's AI progress. It succeeded in removing NVIDIA from the equation but inadvertently funded and accelerated the domestic industry that replaced it. Beijing wanted self-sufficiency. It achieved it faster than anyone predicted, but at the cost of locking itself into a separate ecosystem with its own constraints.

The numbers heading into 2027 are clear: Huawei at 62% projected share, Cambricon at 14%, a domestic ecosystem worth trillions of yuan, and NVIDIA at 8% and falling. The world's largest AI market now runs on chips that did not exist three years ago. Whether those chips can compete globally — or whether they need to — is the question that will define the next chapter.
