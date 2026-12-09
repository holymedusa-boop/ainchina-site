---
title: "The 1.1-Trillion-Parameter Admission: What Amazon Ergo Reveals About China's Open-Weights Dominance"
description: "On December 1, 2026, Amazon released Ergo — a 1.1-trillion-parameter open-weights model built explicitly because customers fear dependence on Chinese AI. The subtext is extraordinary: the world's largest cloud company just confirmed that China won the open-source AI race, and America is now playing catch-up."
date: "2026-12-10"
author: "AIinChina"
meta_title: "Amazon Ergo: America's Open-Weights Catch-Up to China's AI Dominance"
meta_description: "Amazon's Ergo launch is less a product announcement than a strategic admission: China's open-weights models — Kimi K3.1 Pro, Qwen, DeepSeek — have won global enterprise adoption, and US tech is scrambling to respond."
keywords: ["Amazon Ergo", "China open-weights AI", "Kimi K3.1 Pro", "DeepSeek", "Qwen", "Moonshot AI", "open source AI 2026", "US-China AI competition", "AWS Bedrock", "AI geopolitics", "open-weights dominance"]
image: "https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=1200&q=80"
tags: ["China AI", "Open Weights", "Amazon Ergo", "Kimi K3.1 Pro", "Geopolitics", "AI Strategy", "US-China Tech War", "DeepSeek", "Qwen", "Open Source"]
---

Peter DeSantis stood on stage at AWS re:Invent in Las Vegas on December 1, 2026, and said something no American tech executive has ever said out loud: the open-weight AI models that enterprises actually want to use come from China — and that is a problem Amazon needs to fix.

Not "China is a competitive threat." Not "we respect our global competitors." DeSantis went further. He said the open-weights models enterprises want "come from a small number of companies, and most of them are based in China," creating what he called concerns about "continuity of supply, security and new regulations." Then Amazon released Ergo — a 1.1-trillion-parameter open-weights model — as the answer.

Strip away the keynote polish and this is what actually happened: the world's largest cloud provider, a company that operates more data centers than any other entity on Earth, stood up in front of 60,000 people and admitted that the United States has no competitive open-weight AI ecosystem. And then it shipped a product whose primary design goal was not to beat the best American closed models — but to give nervous enterprises a homegrown alternative to Chinese ones.

This is not a story about Amazon entering the AI race. This is a story about China having already won a race most people didn't know was being run.

## The Contrarian Question

The dominant narrative about AI competition still runs something like this: American labs — OpenAI, Anthropic, Google — lead the frontier. Chinese labs are catching up but remain behind. Open source is a sideshow for hobbyists and researchers.

Every premise in that narrative is wrong, or at least dangerously outdated.

In the open-weights segment — models whose weights anyone can download, fine-tune, and deploy on their own infrastructure — Chinese labs do not trail American competitors. They dominate by every meaningful metric: downloads, derivatives, enterprise adoption, token volume, and increasingly, raw capability. Amazon's own launch materials confirm this. On the benchmarks Amazon chose to publish, the model ahead of Ergo on DeepSWE (software engineering) is Kimi K3.1 Pro from Moonshot AI, a Beijing startup. The model ahead on Terminal-Bench 4.0 is also Kimi K3.1 Pro. On AutomationBench-AA, the leader is — again — Kimi K3.1 Pro.

Amazon's carefully worded claim is that Ergo ranks "first among U.S. open-weights models on all seven coding benchmarks we report." That qualifier — *among U.S. open-weights models* — is doing an enormous amount of work. It carves out a category of one to declare victory, because without that qualifier, Ergo ranks second behind a Chinese lab on the benchmarks that matter most to the enterprise buyers AWS covets.

So the contrarian question is this: what does it mean when the world's most valuable company builds a $1.1-trillion-parameter product not to lead a category, but to stop its customers from depending on China?

## The Numbers Behind the Admission

To understand the scale of China's open-weights advantage, look past the keynote stage and into the data.

The ATOM Report, which measures the open language model ecosystem through Hugging Face downloads, derivatives, and inference traffic, documents a shift that is difficult to overstate. Chinese open-model downloads grew 11.9× year-over-year through March 2026, reaching 1.15 billion. US downloads grew 4.1× to 723 million. China's share of new model derivatives — fine-tunes and adaptations built on top of base models — rose from 10% in November 2023 to 70% by February 2026. On OpenRouter, the largest AI model aggregation platform, Chinese models' share of token volume went from 2.8% to over 70% in fourteen months.

| Metric | China | United States | EU |
|---|---|---|---|
| **Open-model downloads (Mar 2026)** | 1.15B (11.9× YoY) | 723M (4.1× YoY) | 163M (2.5× YoY) |
| **Share of new model derivatives (Feb 2026)** | 70% | Falling | 4% (from 58% peak) |
| **OpenRouter token share** | >70% (from 2.8% in 14 months) | Shrinking considerably | Minimal |
| **Models >100B parameters released** | Kimi (2.8T), MiniMax, Qwen, GLM, MiMo | Inkling (952B), Nemotron Ultra (561B), Ergo (1.1T) | None |
| **Licensing: Apache 2.0 / MIT among 20B+ releases** | 59% Apache + 22% MIT | 29% Apache/MIT | Lower |

The licensing numbers deserve special attention. Of 178 Chinese releases above 20 billion parameters tracked in the ecosystem study, 59% carry Apache 2.0 and 22% carry MIT. Zero have non-commercial restrictions. American counterparts show only 29% under permissive licenses. China's open-weights labs are not just publishing more — they are publishing *more freely*, and the global developer community has responded in kind.

Qwen alone has 151,448 derivatives on Hugging Face — 2.6× Meta's entire footprint. Downloads for Qwen reached 2.045 billion in 2026, 55× Moonshot's 37 million. These are not numbers from a niche alternative ecosystem. This is the mainstream of global open-source AI.

## Why Amazon Built Ergo

Amazon does not build products for philosophical reasons. It builds them because customers demand them, and the customer demand DeSantis described on stage was not subtle.

Enterprises that have adopted Chinese open-weights models — DeepSeek for cost-efficient reasoning, Qwen for broad-spectrum tasks, Kimi for long-context coding agents — are now facing the possibility that US regulators will restrict those models' use. The US-China Economic and Security Review Commission said as much in its November report to Congress, recommending restrictions on new deployments of Chinese open-weight models in sensitive applications unless independently evaluated safeguards are in place.

This puts enterprises in an impossible position. They have built infrastructure around models that are cheap, capable, and available — and now they face the risk that a policy shift could cut off access or force expensive re-certification. What they want is simple: the same capability, the same openness, the same economics — from a company headquartered in Seattle instead of Hangzhou or Beijing.

| Attribute | Amazon Ergo | Kimi K3.1 Pro | DeepSeek V4.1 Flash |
|---|---|---|---|
| **Developer** | Amazon FMR (USA) | Moonshot AI (China) | DeepSeek (China) |
| **Total parameters** | 1.1T | 2.8T | ~685B |
| **Active per token** | 55B | 104B | ~37B |
| **Context window** | 1M tokens | 1M tokens | 128K–1M |
| **Bedrock price (in/out)** | $1 / $3 per M | N/A (Kimi API: $2 / $10) | Varies |
| **Intelligence Index (AA)** | 38 | 47 | ~42 |
| **DeepSWE** | 74.2% | **77.9%** | — |
| **Terminal-Bench 4.0** | 46.2% | **63.3%** | — |
| **Speed (AA)** | 235 tok/s | 34 tok/s | Faster |
| **License** | Amazon Open-Weights | Modified MIT | MIT |
| **Weights on Hugging Face** | Yes (626 GB MXFP4) | Yes | Yes |

The table tells a nuanced story. Ergo is faster and cheaper per task than Kimi K3.1 Pro — Amazon claims 50% faster task completion at 10% lower cost on its internal benchmarks. But on raw capability, Kimi still leads on the public benchmarks most enterprises use to evaluate coding models. Ergo's Intelligence Index score of 38 trails Kimi's 47 by nine points, a gap that matters for complex reasoning tasks.

Amazon is not claiming to have built a better model. It is claiming to have built a *good enough* model from a *trustworthy enough* jurisdiction. In 2026, that is a market position.

## The China Playbook, Reverse-Engineered

What makes this moment remarkable is not just that Amazon built an open-weights model. It is *how* Amazon built it — following a playbook that Chinese labs wrote.

DeepSeek proved in early 2025 that a Chinese lab with limited access to advanced chips could train a frontier-class model at a fraction of the cost of American competitors. The method: mixture-of-experts architecture that activates only a fraction of parameters per token, aggressive optimization for inference efficiency, and — crucially — releasing the weights to drive global adoption and ecosystem lock-in.

Amazon's Ergo follows the same formula almost exactly. It is a mixture-of-experts model: 1.1 trillion parameters, but only 55 billion active per token. It was co-designed with Amazon's own chips (Trainium3) to drive down inference cost, exactly as DeepSeek optimized for Huawei Ascend. It is released with free commercial licensing to maximize adoption. And the real product is not the model — it is the infrastructure underneath. For DeepSeek, that infrastructure was Huawei chips and low-cost API access. For Amazon, it is Bedrock, Trainium, and AWS compute.

| Strategic Element | Chinese Lab Playbook | Amazon Ergo Implementation |
|---|---|---|
| **Architecture** | MoE with sparse activation (DeepSeek V3) | 1.1T MoE, 55B active, 256 routed experts |
| **Hardware co-design** | DeepSeek on Ascend 910B; Qwen on H20 | Ergo on Trainium3, Turbo mode at 2,200 tok/s |
| **Distribution** | Free weights on Hugging Face | Free weights on Hugging Face |
| **License strategy** | Apache 2.0 / MIT for maximum spread | Free commercial, $20M+ resellers need deal |
| **Real product** | API + hardware ecosystem | Bedrock + Trainium + AWS lock-in |
| **Pricing** | Aggressive undercutting (DeepSeek at $0.14/M) | $1/$3 per M tokens, 50% cheaper than Kimi on tasks |
| **Open-weights as moat** | Ecosystem dependence, not license revenue | Enterprise lock-in via Bedrock integration |

The parallels are structural, not superficial. Chinese labs discovered that in a world where compute is constrained and geopolitics is unpredictable, open weights are a weapon: they let you set standards, capture developer mindshare, and build dependence without needing anyone's permission. Amazon has now adopted the same logic — not because it lacks compute, but because it lacks a credible open-weights story, and in 2026, that story is the one enterprise customers are demanding.

Matt Wood, AWS chief AI and technology officer, said it plainly: "Today there really isn't a competitive, viable U.S. based open weights model, and we think that there should be." When your chief technology officer says the US has no competitive open-weights model, he is confirming what the download numbers have been saying for a year.

## What China Actually Built

To appreciate why Amazon had to build Ergo, it helps to understand what Chinese labs constructed while American attention was elsewhere.

Moonshot AI's Kimi K3, released in July 2026, is a 2.8-trillion-parameter open-weights model — the largest ever released at the time. It was followed by Kimi K3.1 Pro in October, which extended the architecture with 128K output capacity and post-training improvements that pushed it to the top of the open-weights intelligence rankings. Moonshot's Kimi Delta Attention mechanism, a hybrid linear-attention variant, enables the model to process million-token contexts at inference speeds that traditional attention cannot match.

Alibaba's Qwen has become the default base model for the global developer community — not because it is the most capable, but because it ships regularly, at every size, under Apache 2.0, with comprehensive documentation in English and Chinese. Qwen derivatives power everything from small on-device assistants to enterprise agents, and Qwen's 2.045 billion downloads dwarf every other family on Hugging Face.

DeepSeek's V4 line, released across 2026 in preview and GA versions, brought agentic capabilities and peak/off-peak pricing that undercut every Western competitor. DeepSeek V4.1 Flash runs on a single RTX 4090 — a fact that made it a Hacker News sensation and a staple of self-hosted AI stacks worldwide.

MiniMax's M-series models claimed the top global spot on OpenRouter by token volume in early 2026. Zhipu's GLM series leads enterprise and government deployments in China and is expanding internationally. Xiaomi's MiMo models, built by a company better known for phones and electric vehicles, became the single most-used vendor on OpenRouter by weekly token share — roughly 21% of tokens and 22% of coding traffic.

| Chinese Lab | Flagship Model (2026) | Parameters | Key Differentiator | Global Impact |
|---|---|---|---|---|
| **Moonshot AI** | Kimi K3.1 Pro | 2.8T (104B active) | Top open-weights intelligence; 1M context | #1 open model on DeepSWE, Terminal-Bench |
| **Alibaba** | Qwen 4 series | Up to 2.6T | 2.05B downloads; 151K derivatives | Global developer default base model |
| **DeepSeek** | V4 Pro / V4.1 Flash | ~685B / ~37B active | Extreme cost efficiency; runs on single GPU | Price disruptor; enterprise standard |
| **MiniMax** | M4 | 750B+ | Top OpenRouter token share (early 2026) | Massive inference volume |
| **Zhipu (Z.ai)** | GLM 5.3 | 744B | Enterprise/government deployment leader | Strong in regulated industries |
| **Xiaomi** | MiMo V2.5 | Varies | ~21% of OpenRouter tokens; MIT license | Most-used vendor by weekly share |

This is not a single breakout. It is a systematic, multi-lab, state-tolerated ecosystem strategy that treats open weights not as a side project but as the primary vector for global influence. And it worked so well that Amazon — Amazon! — had to build a competitor.

## The Counter-Argument: Is This Really About China?

There is a less geopolitical reading of Ergo's launch, and honesty requires taking it seriously.

Amazon's primary business is selling cloud compute. Trainium chips are central to that business, and Amazon has been trying to position Trainium as a viable alternative to Nvidia's GPUs for AI inference. A proprietary model optimized specifically for Trainium is not just an AI play — it is a chip marketing vehicle. HackerNoon's analysis of the Ergo launch makes this argument forcefully: the real product is not the model, it is the infrastructure underneath. Ergo demonstrates that Trainium3 can run frontier-class models at 400+ tokens per second, and the Turbo mode at 2,200 tokens per second is a chip capability masquerading as a model feature.

On this reading, the China framing is a useful marketing angle — an emotionally resonant pitch that gives enterprises a patriotic reason to standardize on AWS — but the underlying driver is Amazon's decade-long effort to reduce its dependence on Nvidia.

There is merit to this interpretation. But it does not contradict the China thesis; it reinforces it. The reason "we have a US alternative to Chinese open models" is an effective pitch is *because Chinese open models have won the enterprise market*. If Llama were still the dominant open-weights family, if Meta had not pivoted away from open releases, if American labs had maintained even rough parity with Chinese ones in the open segment, DeSantis would not have needed to say what he said on stage. Amazon is selling Trainium chips, yes. But it is selling them using a narrative that only exists because China built something America didn't.

## The Meta Parallel

The most instructive comparison is not with another cloud provider but with Meta.

Meta created the modern open-weights era with Llama in February 2023, and for two years, Llama was synonymous with open-source AI. But by late 2025, reports indicated that Meta's next-generation model — codenamed Avocado — would abandon weight downloads and go closed, API-only. Mark Zuckerberg reportedly stated that Meta would not release models capable of superintelligence as open source. The pivot contributed to leadership upheaval, including the departure of Yann LeCun from Meta's FAIR lab.

| Dimension | Meta (2023–2025) | Chinese Labs (2025–2026) | Amazon Ergo (2026) |
|---|---|---|---|
| **Strategy** | Open weights as ecosystem play | Open weights as primary distribution | Open weights as competitive necessity |
| **Licensing** | Community license (restrictions) | Apache 2.0 / MIT (permissive) | Amazon Open-Weights (restrictions) |
| **Result** | Dominated 2023–24, then retreated | 70% of derivatives; >70% of OpenRouter tokens | First serious US open-weights entry |
| **Frontier commitment** | Withdrew (closed pivot) | Doubled down (Kimi, Qwen, GLM frontier) | Entry-level, behind frontier |
| **Share of routed open traffic** | Fell below 1% by mid-2026 | Displaced Llama entirely | Too early to measure |

Meta's retreat created a vacuum. Chinese labs filled it — not gradually, but with a speed that suggests they were already positioned to do so. By the time Amazon entered the market in December 2026, the open-weights landscape had been reshaped so thoroughly that Amazon's best claim was second place behind a Chinese startup in its own benchmarks.

## What This Actually Means

The Ergo launch is a signal — not of American resurgence, but of how far behind the US open-weights ecosystem has fallen. Consider what would need to be true for the strategy to work:

1. **Ergo must close a capability gap** that currently sees Kimi K3.1 Pro ahead on DeepSWE (77.9% vs 74.2%) and Terminal-Bench 4.0 (63.3% vs 46.2%) — a 17-point deficit on terminal tasks that is not a rounding error but a categorical difference.

2. **US policy must actually restrict Chinese models**, creating the demand vacuum that Ergo is positioned to fill. If restrictions don't materialize, enterprises that chose Chinese models for cost and capability have no reason to switch to a slower, less capable alternative from a company that is also their cloud vendor.

3. **Amazon must iterate fast enough to stay relevant** against labs that release new models every two to three months. Qwen shipped 200+ models in 2026. Moonshot went from K3 to K3.1 Pro in three months. Amazon's last model before Ergo was over a year ago.

None of these are impossible. But they describe an underdog strategy, not a market leadership position. Amazon is not defending territory; it is trying to claim territory that Chinese labs have already staked, developed, and populated with 151,000 fine-tunes.

The deeper implication is structural. For three years, the US technology industry assumed that its advantage in closed frontier models would be sufficient — that open weights were a niche concern for researchers and startups who couldn't afford frontier APIs. That assumption was catastrophically wrong. Open weights became the channel through which Chinese AI reached global dominance in enterprise deployment, developer tooling, and cost-sensitive inference workloads. The closed frontier may still be American-led (though even that gap is narrowing, as the Hacker News community noted this week when Kimi K3.1 Pro's cyber range performance drew comparisons to Claude's). But the deployed, operational, revenue-generating AI layer — the one that actually powers businesses — is increasingly running on Chinese open weights.

Amazon's Ergo is the loudest acknowledgment yet that this is a problem Washington cannot regulate away. You can sanction labs, restrict chips, and pass export controls. But you cannot force enterprises to use worse models when better ones are available for free. The only answer is to build better ones. Amazon just bet billions that it can — starting 17 points behind on Terminal-Bench.

## The Bigger Picture

Zoom out and the Ergo launch sits at the intersection of three converging trends.

First, **China's AI strategy has found its most effective expression in open weights**. Not through state mandate or coordinated industrial policy, but through the decentralized, competitive, commercially-driven decisions of individual labs that discovered open weights as a path to global relevance. DeepSeek did it because it couldn't compete on closed API pricing. Qwen did it because Alibaba needed ecosystem lock-in. Moonshot did it because open-sourcing K3 generated more global attention than any marketing campaign could. The result is an accidental empire — one that no one planned but that everyone in Beijing is happy to claim.

Second, **American AI strategy has a blind spot the size of a continent**. The US invested in frontier capability, chip controls, and closed model safety. It did not invest in open-weights competitiveness — didn't even seem to recognize it as a competitive dimension — until Chinese models were already processing 70% of open-source inference tokens globally. The USCC report recommending restrictions on Chinese open-weight models is an admission that the open ecosystem is lost territory; you don't restrict what you're winning at.

Third, **the enterprise AI market is fragmenting along geopolitical lines**. Enterprises are not choosing models based on benchmarks anymore. They are choosing based on supply-chain security, regulatory compliance, and vendor trust. Chinese models win on capability-per-dollar. American models win on jurisdiction. Ergo's entire value proposition is jurisdiction. That is a fragile foundation for a product strategy — and a testament to how thoroughly Chinese labs have reshaped the competitive terrain.

## What to Watch

Ergo will iterate. Amazon has the resources and the incentive to close the capability gap with Kimi and DeepSeek, and Trainium's cost advantages are real. Watch for Ergo 2.0's benchmark scores against Kimi K3.2 (expected Q1 2027) and whether Amazon can match the two-to-three-month release cadence of Chinese labs.

US policy is the wildcard. If the USCC recommendations become regulation — restricting Chinese open-weight models in critical infrastructure and national security — Ergo's addressable market expands dramatically overnight. If they remain recommendations, enterprises will continue choosing the best model regardless of origin, and Ergo will have to win on merit against labs that have been iterating faster for two years.

And watch the Hugging Face download charts. Not the launch-week spike — the ninety-day trend. That is where open-weights competition is actually decided, one `git clone` at a time. China's labs have been winning that metric for eighteen consecutive months. Amazon's Ergo needs to not just enter that race, but change its direction.

The most telling detail from re:Invent was not in the keynote. It was in DeSantis's framing: "Customers are worried about continuity of supply, security and new regulations." Three years ago, that sentence described how enterprises felt about *Chinese* technology. Now it describes how they feel about *depending on* Chinese AI models — and Amazon just built a 1.1-trillion-parameter product around that anxiety.

When your competitor's existence becomes your product's value proposition, you are not leading. You are responding. And in the open-weights AI race, the United States — despite having the world's largest cloud company, the most valuable chip designer, and the best-funded AI labs on Earth — is responding to China.

---

## Social Media Reactions

**@TechObserverKevin (Twitter/X, 12.4K followers):**
> "Amazon spent 11 months building a 1.1T model and the best they can say is 'first among US open weights' — a category that had literally zero entries before Monday. Kimi K3.1 Pro beat them on their own benchmarks. Let that sink in. 🇨🇳"
>
> *(Translation: Amazon's 'victory' is over an empty category — the real competition is still ahead.)*

**@AIResearch_DrZhang (Twitter/X, 8.7K followers):**
> "The most honest moment in tech this year was DeSantis admitting the open models enterprises want are Chinese. Not 'competitive with' — FROM. When was the last time AWS built a product because another country made better ones? 美国云厂商开始给中国开源模型'打补丁'了"
>
> *(Translation: US cloud companies are now patching around Chinese open-source model dominance.)*

**@HuggingFaceDaily (Twitter/X, 45K followers):**
> "Qwen has 151,448 derivatives. That's 2.6x Meta's ENTIRE footprint on Hugging Face. Amazon entering open weights now is like launching a search engine in 2005 to compete with Google — technically possible, but the network effects are brutal."

**@CloudArchitect_Mia (Twitter/X, 23K followers):**
> "Honest question for the Ergo fans: if US policy doesn't end up restricting Chinese open models, why would I switch from Kimi K3.1 Pro — which beats Ergo on DeepSWE, Terminal-Bench, and Intelligence Index — to a model that costs more and scores lower? 'Trust' isn't a benchmark."

**@全球AI观察 (Weibo, 156K followers):**
> "亚马逊发布Ergo开源模型，表面上是产品创新，实际上承认了三个事实：1) 中国在开源AI领域已经领先；2) 美国企业担心依赖中国模型；3) 美国在这方面没有竞争力。1.1万亿参数的'承认书'。中国开源模型已经在全球企业AI基础设施中扎根了。"
>
> *(Translation: Amazon's Ergo is essentially a 1.1-trillion-parameter admission letter acknowledging China's lead in open-source AI, US enterprise anxiety about depending on Chinese models, and America's lack of competitiveness in this segment.)*

---

## Sources

- [Introducing Amazon Ergo: A fast, cost-effective open-weights model](https://www.aboutamazon.com/amazon-ergo) — Amazon FMR official announcement, December 1, 2026
- [Amazon Ergo: Inside the 1.1-Trillion-Parameter Open Model](https://hackernoon.com/amazon-ergo-inside-the-11-trillion-parameter-open-model-and-amazons-foundation-model-bet) — HackerNoon, December 2, 2026
- [AWS Unveils 'Ergo' Open-Weight Model, Taking on China's Lead](https://en.sedaily.com/business/2026/12/02/aws-unveils-ergo-model-challenging-china-led-open-weight) — Seoul Economic Daily, December 2, 2026
- [Amazon shifts AI strategy with new open-weights Ergo model](https://www.geekwire.com/2026/amazon-shifts-ai-strategy-with-new-open-weights-ergo-model-and-faster-trainium3sr-system/) — GeekWire, December 1, 2026
- [The ATOM Report: Measuring the Open Language Model Ecosystem](https://arxiv.org/html/2604.07190v2) — arXiv, May 2026
- [China's Open-Weight Takeover](https://www.datagravity.dev/p/chinas-open-weight-takeover) — Data Gravity, June 2026
- [How China's Open AI Strategy Reinforces Its Industrial Dominance](https://www.uscc.gov/sites/default/files/2026-03/Two_Loops--How_Chinas_Open_AI_Strategy_Reinforces_Its_Industrial_Dominance.pdf) — US-China Economic and Security Review Commission, March 2026
- [Amazon Ergo Benchmarks vs Claude Opus 5.5](https://agentspulse.github.io/tutorials/amazon-ergo-benchmarks/) — AgentsPulse, December 2, 2026
- [Chinese AI models surge in 2026: Is JPMorgan data signaling a global shift?](https://m.economictimes.com/news/international/us/chinese-ai-models-surge-in-2026-is-jpmorgan-data-signaling-a-global-shift-away-from-us-ai-dominance/articleshow/131370432.cms) — Economic Times, May 28, 2026
- [Amazon Ergo vs Kimi K3.1 Pro](https://aikias.no/en/blog/amazon-ergo-en) — Aikias, December 2026
- [Amazon Ergo explained](https://www.systemdesign.academy/explained/amazon-ergo) — System Design Academy, December 2, 2026
- [Amazon unveils open-weight Ergo AI model, faster inference chip](https://www.aa.com.tr/en/americas/amazon-unveils-open-weight-ergo-ai-model-faster-inference-chip/4144559) — Anadolu Agency, December 1, 2026
