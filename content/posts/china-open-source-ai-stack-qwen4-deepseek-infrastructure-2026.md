---
title: "The Infrastructure Takeover: How China's Open-Source AI Stack Quietly Became the World's Default"
date: "2026-12-20"
author: "AIinChina"
meta_title: "China Open-Source AI Stack: Qwen4, DeepSeek V4.1 Global Dominance"
description: "Qwen4, DeepSeek V4.1, Tencent Hy4: how China's open-source AI models captured 60% of global routing market share and became the default infrastructure for the world's developers."
image: "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1200&q=80"
tags: ["Open Source AI", "Qwen4", "DeepSeek", "Tencent Hy4", "AI Infrastructure", "Apache 2.0", "Hugging Face", "OpenRouter"]
---

*While the world watches the compute blockade and the chip war, something quieter and arguably more consequential has happened: China's open-source AI models didn't just catch up — they became the plumbing. A comparative look at the stack that now powers the majority of the world's AI workloads.*

---

## The Comparison Setup

On December 2, something remarkable appeared in OpenRouter's daily rankings. The two most-used AI models on the planet — measured by actual token volume, not press releases — were **DeepSeek V4.1 Flash** and **Tencent Hy4 Flash**. Both Chinese. Both open-weight. Both available to any developer on earth for pennies per million tokens.

That snapshot wasn't an anomaly. In the week of October 5, open-weight models of all origins carried roughly **72% of all tokens** routed through OpenRouter — and five Chinese labs (DeepSeek, Z.ai, Xiaomi, Tencent, StepFun) captured **60% of total market share** between them. The world's developers, it turns out, aren't choosing between American and Chinese AI. They're choosing between *open and closed* — and the open side is overwhelmingly Chinese.

This article puts the two pillars of that ecosystem side by side: **Alibaba's Qwen4** — the most widely deployed open model family in history — and **DeepSeek's V4.1** — the single most-used model on earth. Then it widens the lens to the challengers nipping at their heels, and asks what this shift means for the global AI stack.

![Server racks carrying the world's AI inference workloads](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=800&q=80)
*China's open-source models now carry the majority of global AI inference traffic. Photo: Unsplash*

---

## Subject A: Qwen4 — The Foundation Layer

Alibaba didn't set out to build the world's AI plumbing. When the Qwen team shipped their first open-weight model in August 2023, it was a modest 7B-parameter experiment — a side project from the company's cloud division. Few outside China noticed.

Three years later, the Qwen family has become the closest thing to a universal AI substrate the industry has ever produced. By the end of 2024, Qwen models accounted for **more than 30% of all model downloads on Hugging Face** — not Chinese models, *all* models. By August 2025, Qwen derivatives made up over **40% of new language-model variants** published on the platform, against roughly 15% for Meta's Llama. In February 2026, Qwen's consumer app crossed **100 million monthly active users**. In March, Alibaba unified its entire AI brand under the Qwen name, folding Tongyi and a half-dozen internal projects into a single identity.

The latest generation, Qwen4, launched in two acts. **Qwen4-Max** arrived November 16 as a proprietary API model accepting text, image, and video input — Alibaba's answer to GPT-6 and Gemini 4. Sixteen days later, on December 4, Alibaba dropped **Qwen4-35B-A3B**: the first open-weight Qwen4 model, released under Apache 2.0, the most permissive license in the industry.

| Specification | Qwen4-35B-A3B | Qwen4-Max |
|---|---|---|
| Release date | Dec 4, 2026 | Nov 16, 2026 |
| License | Apache 2.0 (fully permissive) | Proprietary (API only) |
| Architecture | Sparse MoE | Unknown (likely dense/MoE hybrid) |
| Main parameters | ~35B | Undisclosed |
| N-gram embedding params | ~20.5B (SSD/RAM-resident) | — |
| Active parameters | ~3.8B | — |
| Routed experts | 256 | — |
| Context length | 1M tokens | Undisclosed |
| Input modalities | Text, image, video | Text, image, video |
| Attention mechanism | Hybrid Gated DeltaNet / Sparse Attention | — |
| Drafting | MTP (Multi-Token Prediction) | — |
| Reasoning effort | Adjustable (user-controlled) | — |
| Target hardware | Consumer GPUs (20B params offloaded to SSD) | Cloud API |

*Source: Alibaba Qwen team, llm-releases.com*

The architecture deserves a closer look. Qwen4-35B-A3B stores approximately **20 billion of its parameters in n-gram lookup tables** — a mechanism that keeps them on SSD or in system RAM rather than GPU memory. At inference time, only ~3.8 billion parameters activate per token. The result: a frontier-class multimodal model that runs on hardware a hobbyist can afford. This isn't a toy. It processes text, images, and video with a native 1-million-token context window, uses hybrid Gated DeltaNet and Sparse Attention layers for efficiency, and ships with adjustable reasoning effort — users can dial "thinking" up or down depending on task complexity.

The strategic logic is clear. Qwen4-Max monetizes through Alibaba Cloud's API. Qwen4-35B-A3B colonizes the world.

---

## Subject B: DeepSeek V4.1 — The Volume Engine

If Qwen is the foundation, DeepSeek is the flood.

The V4.1 family — released in iterative drops throughout late 2026 — has become the single most-used AI model on the planet. DeepSeek V4.1 Flash processed an estimated **83.8 trillion calls per week** on OpenRouter alone, roughly **five times the volume** of the second-most-used model. At peak, the API fielded **70 million requests per minute**.

Those numbers don't come from benchmark dominance. They come from a ruthlessly simple value proposition: near-frontier capability at a price that makes American APIs look like luxury goods. DeepSeek V4.1 Flash handles the bulk of this traffic — a lightweight, blazing-fast variant optimized for high-throughput inference. The **1214 update**, released December 14, added notable improvements: it was the first V4.1 version to include **Huawei Ascend 950DT chips in its training mix**, not just inference, and it shipped alongside DeepSeek's open-sourced DeepInfer optimization stack for Ascend deployment.

| Metric | DeepSeek V4.1 Flash | DeepSeek V4.1 (Standard) |
|---|---|---|
| Primary use case | High-volume inference | Complex reasoning |
| OpenRouter rank | #1 (as of Dec 2) | Top 10 |
| Weekly call volume (OpenRouter) | ~83.8 trillion | — |
| Peak throughput | 70M requests/minute | — |
| Training chips | NVIDIA + Ascend 950DT (1214) | NVIDIA (original) |
| Release cadence | Iterative (1017, 1214) | Base + updates |
| Context | Long-context capable | Extended context |
| Price tier | Ultra-low-cost | Low-cost |
| License | Open-weight (model-specific) | Open-weight (model-specific) |

*Source: OpenRouter data, DeepSeek official releases, Epoch AI*

The architectural philosophy differs sharply from Qwen's. Where Alibaba optimized for *deployment flexibility* — a model that runs anywhere, from data center to laptop — DeepSeek optimized for *throughput economics*. V4.1 Flash is designed to serve millions of concurrent users at the lowest possible cost per token. It achieves this through aggressive quantization, efficient MoE routing, and — as of the 1214 release — a hybrid training infrastructure that mixes NVIDIA GPUs with Huawei's domestic silicon.

The pricing tells the story. DeepSeek's API costs a fraction of OpenAI's equivalent tiers, and the open-weight release means large operators can bypass the API entirely and self-host at commodity cloud rates. For developers in Southeast Asia, Latin America, Africa, and Eastern Europe — markets American AI companies have largely ignored — DeepSeek isn't a Chinese model. It's *the* model.

---

## The Challengers: Five Labs, One Playbook

Qwen and DeepSeek may dominate the headlines, but the comparative picture isn't a duopoly. At least five other Chinese labs are executing the same playbook — open weights, permissive (or near-permissive) licenses, aggressive pricing — and collectively they've turned China's model ecosystem into the most competitive AI market on earth.

**Tencent Hy4** is the most direct challenger. The preview shipped August 28 with **770 billion parameters** (49 billion active), a 1-million-token context, and a plain Apache 2.0 license — a statement of intent that made Silicon Valley notice. The final version launched November 4 with image understanding and computer-use capabilities at $0.834 per million input tokens (discounted 50% through December 31). A lighter **Hy4 Flash** followed on November 18 and, by December 2, had climbed to the #2 spot on OpenRouter — ahead of every American model.

**Xiaomi MiMo-V2.6-Pro** took a different route. Released September 21 under the MIT license — even more permissive than Apache 2.0 — it **topped Artificial Analysis's open-weight intelligence index** at 46.3 (v4.3.2), the highest score ever recorded for a Chinese open model at the time. Xiaomi, a company best known for smartphones, had quietly built one of the most efficient AI research teams in the country.

**StepFun Step 5** ranked second on OpenRouter by token volume in mid-October and shipped its final API-only version on November 30. **Zhipu GLM-5.3** and **Moonshot's Kimi K3.1 Pro** round out the frontier tier — Kimi K3.1 Pro, released October 23, scored **55 on Artificial Analysis's v4.3.2 index**, placing it above Google's Gemini 4 Argon (52.6) and OpenAI's GPT-6.1 Sol (51.8) in head-to-head comparisons.

| Model | Lab | Release | Params | License | OpenRouter Rank (Dec 2) |
|---|---|---|---|---|---|
| DeepSeek V4.1 Flash 1017 | DeepSeek | Oct 17 | MoE (undisclosed) | Open-weight | #1 |
| Tencent Hy4 Flash | Tencent | Nov 18 | ~49B active | Apache 2.0 | #2 |
| DeepSeek V4.1 Flash 1214 | DeepSeek | Dec 14 | MoE (undisclosed) | Open-weight | Top 5 |
| Qwen4-35B-A3B | Alibaba | Dec 4 | ~3.8B active | Apache 2.0 | Rising |
| Xiaomi MiMo-V2.6-Pro | Xiaomi | Sep 21 | Undisclosed | MIT | Top 10 |
| StepFun Step 5 | StepFun | Nov 30 | Undisclosed | Conditional open | Top 15 |
| Kimi K3.1 Pro | Moonshot AI | Oct 23 | Undisclosed | Open-weight | Top 20 |
| GLM-5.3 | Zhipu AI | Nov 2026 | Undisclosed | Conditional license | Top 25 |

*Source: OpenRouter, Artificial Analysis, llm-releases.com*

---

## Head-to-Head: The Numbers That Matter

Put the two pillars side by side, and the contrast becomes instructive. Qwen and DeepSeek aren't competing for the same developers — they've carved out complementary positions that together form a near-comprehensive stack.

| Dimension | Qwen4 (Alibaba) | DeepSeek V4.1 | Winner |
|---|---|---|---|
| **Openness** | Apache 2.0 (35B-A3B) | Open-weight (model-specific terms) | Qwen |
| **Consumer reach** | 100M+ MAU (app) | Primarily API/developer | Qwen |
| **Developer volume** | #1 HF downloads (30%+) | #1 OpenRouter tokens | DeepSeek |
| **Multimodality** | Text + image + video (native) | Text (primary), multimodal variants | Qwen |
| **Consumer hardware** | Runs on SSD-offloaded GPUs | Cloud/API optimized | Qwen |
| **Cost per token** | Low (self-host) / Medium (API) | Ultra-low (API) / Low (self-host) | DeepSeek |
| **Peak throughput** | — | 70M requests/minute | DeepSeek |
| **Context window** | 1M tokens | Long-context | Tie |
| **Enterprise features** | Alibaba Cloud integration | DeepInfer + Ascend optimization | Tie |
| **Frontier benchmark** | Competitive (v5 index) | Competitive (v4.3.2) | Context-dependent |
| **License flexibility** | Full commercial, no restrictions | Some usage restrictions | Qwen |
| **Ecosystem lock-in** | Alibaba Cloud | OpenRouter + self-host | DeepSeek |

*Sources: OpenRouter, Hugging Face, Artificial Analysis, company disclosures*

The pattern is clear. Qwen wins on *breadth* — multimodal capability, consumer deployment, license flexibility, and ecosystem reach. DeepSeek wins on *economics* — raw throughput, cost efficiency, and developer volume. For a startup building a consumer AI app, Qwen4-35B-A3B is the obvious choice: it runs on their hardware, handles images and video, and carries no license restrictions. For a company serving millions of API calls, DeepSeek V4.1 Flash is the only rational option: nothing else comes close on price-performance at scale.

And that's the point. China's open-source ecosystem isn't winning because one model is better than everything else. It's winning because it offers the *right model for every use case*, at a price point that makes closed alternatives hard to justify.

![Lines of code powering the open-source AI revolution](https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?w=800&q=80)
*The comparative advantage isn't just price — it's the breadth of options across every deployment scenario. Photo: Unsplash*

---

## The Gap That Remains

Honesty requires a caveat. Chinese open models dominate on volume and value, but a genuine capability gap persists at the absolute frontier.

Artificial Analysis's v5 intelligence index (released October 27) shows the top open-weight Chinese model — Xiaomi's MiMo-V2.6-Pro — scoring **46.3**, against **57.6 for Claude Opus 5.5**, **56.0 for Claude Sonnet 5.5**, **52.6 for Gemini 4 Argon**, and **51.8 for GPT-6.1 Sol**. Even Moonshot's Kimi K3.1 Pro, the highest-scoring Chinese model on v4.3.2 at 55, trails the frontier on the stricter v5 methodology. The gap isn't enormous — roughly 10-15% — but it's real, and it's consistent across reasoning, coding, and agentic benchmarks.

| Model | AA v4.3.2 Score | AA v5 Score | Price (Input/M) | Origin |
|---|---|---|---|---|
| Claude Opus 5.5 | — | 57.6 | $4/$20 | US (Anthropic) |
| Claude Sonnet 5.5 | — | 56.0 | $2/$10 | US (Anthropic) |
| Kimi K3.1 Pro | 55.0 | — | Open-weight | China (Moonshot) |
| Gemini 4 Argon | 52.6 | — | $2→$4/$10→$20 | US (Google) |
| GPT-6.1 Sol | 51.8 | — | $2/$10 | US (OpenAI) |
| Xiaomi MiMo-V2.6-Pro | 46.3 | — | Open-weight | China (Xiaomi) |
| StepFun Step 5 | 44.0 (v4.3.2) | 40.0 (v5) | API-only | China (StepFun) |

*Source: Artificial Analysis Intelligence Index, Oct-Nov 2026. Note: v4.3.2 and v5 scores are not directly comparable.*

But here's what the benchmark gap doesn't capture: **volume follows value, not prestige**. The overwhelming majority of AI workloads in production — chatbots, document processing, code completion, translation, summarization — don't require frontier-level reasoning. They require *good enough* intelligence at *unbeatable* cost. That's precisely where Chinese open models have built their empire. When DeepSeek V4.1 Flash processes 83.8 trillion calls per week, those aren't researchers pushing the boundaries of AI capability. They're businesses shipping products, and they've voted with their API calls.

---

## The Regulatory Layer

One more comparison worth making — one that most international coverage misses entirely.

While China's open models sweep the globe, the domestic regulatory apparatus continues to tighten. As of December 2026, **more than 1,300 generative AI services** had completed filing with the Cyberspace Administration of China (CAC), according to the agency's director writing in Qiushi. The CAC's 19th batch of registered deep-synthesis algorithms was published this month, and a unified filing system (beian.cac.gov.cn) went live in November, consolidating what were previously separate algorithm and generative AI registries.

| Regulatory Milestone | Date | Impact |
|---|---|---|
| Generative AI filing system live | Aug 2023 | Pre-launch registration required |
| AI content labeling measures | Sep 2025 | Explicit + implicit labels mandatory |
| Labeling enforcement campaign | Feb 2026 | 13,421 accounts penalized; 543K+ items removed |
| Unified filing portal (beian.cac.gov.cn) | Nov 9, 2026 | Single system for all AI filings |
| 1,300+ services filed | Dec 2026 | Scale of regulatory coverage |
| 19th deep-synthesis batch | Dec 2026 | Continued expansion of registry |
| Comprehensive AI law | Pending | On legislative agenda since 2023 |

*Source: CAC, Qiushi, Deep-Lex AI Regulation Tracker*

The juxtaposition is striking: the most aggressively open AI ecosystem in the world operates inside one of the most tightly regulated domestic markets. Chinese labs open-source their weights globally while filing every algorithm with the CAC domestically. They ship Apache 2.0 licenses internationally while implementing mandatory AI-content labeling at home. The result is a two-tier system — *open to the world, controlled at home* — that has so far proven remarkably stable.

Whether it remains stable as Chinese open models become increasingly critical to global infrastructure is an open question. Washington has already taken notice: DeepSeek's models were banned from US federal systems in October, and similar restrictions are under consideration in several allied countries. But for the millions of developers who simply need an affordable, capable model, politics is secondary to economics.

---

## What the Comparison Reveals

Step back, and the pattern is unmistakable.

**First: the center of gravity has shifted.** Two years ago, open-weight AI meant Meta's Llama and a handful of European experiments. Today it means Qwen, DeepSeek, Hy4, MiMo, GLM, and Kimi. Chinese labs haven't just joined the open-source movement — they've *become* it. The 40% Hugging Face share, the 72% OpenRouter token volume, the 60% market share across five labs — these aren't projections. They're December 2026 reality.

**Second: differentiation matters more than dominance.** Qwen and DeepSeek don't compete head-on. Qwen owns deployment flexibility and multimodality. DeepSeek owns throughput economics. Tencent targets enterprise. Xiaomi targets efficiency. Moonshot targets the frontier. The ecosystem's diversity is its strength — no single model needs to beat GPT-6 on every benchmark when the *collective* covers every use case at a lower price.

**Third: open is winning.** The fundamental driver isn't nationalism or government subsidy. It's the economics of openness itself. Open-weight models can be self-hosted, fine-tuned, quantized, and deployed without licensing fees, API dependencies, or vendor lock-in. For the vast majority of the world's developers — who don't have $200/month to spend on ChatGPT Enterprise and don't need frontier reasoning to build a customer-service bot — Chinese open models are simply the rational choice.

The frontier gap will likely close. Chinese labs have demonstrated they can reach or approach the bleeding edge (Kimi K3.1 Pro's 55 on v4.3.2 proves it). When it does, the question won't be whether Chinese models can compete with American ones. It will be whether American closed models can justify their premium over infrastructure that is free, open, and already running the majority of the world's AI workloads.

---

## Social Voices

> **@AI架构师陈默** (Zhihu, Dec 19):
> 这么说吧，我们公司上个月把GPT-4o全部迁到了DeepSeek V4.1 Flash，API成本降了85%，用户根本感知不到差别。为什么不用？又不是傻子。
>
> *"Let me put it this way: last month we migrated everything from GPT-4o to DeepSeek V4.1 Flash. API costs dropped 85%. Users can't tell the difference. Why wouldn't we? We're not stupid."*

> **@FrontierRealist** (X/Twitter, Dec 18):
> Everyone celebrating the OpenRouter numbers should remember: 83.8 trillion calls ≠ 83.8 trillion *smart* calls. Volume dominance at the commodity tier is real, but let's not confuse plumbing with the penthouse. Claude Opus still wins on every hard eval that matters.

> **@开源爱好者小李** (Weibo, Dec 17):
> 通义千问4的开源策略太聪明了。35B-A3B放在Apache 2.0下面，等于告诉全世界：你们随便用，用出感情了自然会来阿里云付费。这就是互联网时代的免费策略，只不过这次玩的是AI模型。
>
> *"Qwen4's open-source strategy is brilliant. Putting 35B-A3B under Apache 2.0 is like telling the world: use it freely, and once you're hooked, you'll pay Alibaba Cloud. It's the freemium internet playbook, except this time the product is an AI model."*

> **@infra_engineer_kate** (Hacker News, Dec 16):
> We evaluated Qwen4-35B-A3B for on-prem deployment last week. The SSD-offloaded parameter trick actually works — we got it running on a single A100 with 80GB. Not the fastest inference, but for internal tooling it's perfectly adequate. No American model offers this flexibility at this quality level.

> **@腾讯AI观察** (WeChat, Dec 15):
> 混元Hy4 Flash冲到OpenRouter第二名，很多人意外，其实不意外。腾讯的优势从来不在技术最前沿，而在渠道和生态。微信十几亿用户，随便导点流量就够任何模型起飞。
>
> *"Hy4 Flash hitting #2 on OpenRouter surprised a lot of people, but it shouldn't. Tencent's advantage has never been the tech frontier — it's distribution. WeChat has over a billion users. Siphon a fraction of that traffic and any model takes off."*

> **@数据分析师老白** (Xiaohongshu, Dec 14):
> 我在东南亚做电商SaaS，我们整个技术栈都建在Qwen和DeepSeek上面。不是因为我爱国或者反美，纯粹是因为便宜、好用、而且不怕被封。美国模型说切断就切断，开源模型谁也切不断。
>
> *"I run an e-commerce SaaS in Southeast Asia, and our entire stack is built on Qwen and DeepSeek. Not because I'm patriotic or anti-American — purely because it's cheap, capable, and can't be cut off. American models can shut you down overnight. Open models can't."*

---

## Sources

- **OpenRouter** — Daily model rankings and token volume data (Oct-Dec 2026)
- **GEO Toolbox** — "Best Chinese AI Models (2026): DeepSeek, Qwen, GLM, Kimi" comparative analysis (Dec 2, 2026)
- **llm-releases.com** — Model release tracker and technical specifications (Dec 2026)
- **Wikipedia / Qwen** — Qwen model family development history and release timeline (Dec 2026)
- **Artificial Analysis** — Intelligence Index v4.3.2 and v5 scores (Oct-Nov 2026)
- **Baidu Baike** — Qwen development history, consumer MAU milestones (2026)
- **Deep-Lex AI Regulation Tracker** — China AI regulatory status, CAC filing statistics (Dec 2026)
- **China Briefing** — "China's AI Regulation in 2026: New Laws, Rules, and Compliance Requirements" (Oct 24, 2026)
- **Reg-Intel** — CAC AI Rules Tracker and enforcement campaign database (Dec 2026)
- **Alibaba / DeepSeek / Tencent / Xiaomi** — Official model release documentation (Sep-Dec 2026)

---

*This article was researched and written on December 20, 2026. All benchmark scores, market share figures, and pricing data are drawn from publicly available sources as of that date. Artificial Analysis index scores from different versions (v4.3.2 vs v5) are not directly comparable and are labeled accordingly.*
