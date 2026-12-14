---
title: "The Dark Horse Nobody Picked: How StepFun Step 5 Topped China's AI Rankings"
date: "2026-12-14"
author: "AIinChina"
meta_title: "StepFun Step 5: The Dark Horse Topping China's AI Rankings"
description: "In December 2026, a Shanghai lab most Western developers have never heard of released a model that tops China's agentic rankings on speed and task cost. StepFun Step 5 outruns Kimi, Qwen and DeepSeek — and its rise says something profound about where China's AI race is heading."
image: "https://images.unsplash.com/photo-1517649763962-0c623066013b?w=1200&q=80"
tags: ["China AI", "StepFun", "Step 5", "Agentic AI", "AI Benchmarks", "LLM Speed", "Coding Agents", "AI Rankings", "MoE Architecture", "AI Ecosystem"]
---

If you ask a developer in San Francisco or Berlin to name China's leading AI labs, you will get the same three names almost every time: DeepSeek, the efficiency-obsessed disrupter from Hangzhou. Qwen, Alibaba's open-weight juggernaut with 150,000 derivative models on Hugging Face. Kimi, Moonshot AI's long-context darling valued at $20 billion.

You will almost never hear the name StepFun.

Yet in the first week of December 2026, the independent ranking compiled by BenchLM — refreshed on December 13 — placed a StepFun model at number one among Chinese AI systems, ahead of Qwen4 Max and DeepSeek V4.1 Flash. The model is called Step 5. It comes from a Shanghai startup founded in 2023 that has raised a fraction of what its rivals have burned. And while it does not beat China's giants on raw capability, it beats all of them — and every open-weights model in its class, and even the maximum-effort flagships from OpenAI, Google, and Anthropic — on the two metrics that decide whether an AI agent is economically deployable at scale: time per task and cost per task.

The story of Step 5 is not just a benchmark story. It is a story about what happens when a lab decides that the next frontier is not a smarter model but a faster, cheaper, more disciplined one — and about what its rise reveals concerning an ecosystem that the Western narrative has flattened into a three-horse race.

---

## The Ranking That Broke the Script

The December 2026 Chinese model ranking from BenchLM, published on December 13, reads like a deliberate provocation to conventional wisdom. Step 5 sits at the top with a point estimate of 72.4. Qwen4 Max — Alibaba's flagship, the most-hyped Chinese release of November — follows at 70.7. DeepSeek V4.1 Flash, the model that the world's cost-conscious developers migrated to en masse this autumn, takes third.

| Rank | Model | Lab | Point Estimate | Note |
|------|-------|-----|----------------|------|
| 1 | Step 5 | StepFun | 72.4 | API-only; weights promised later |
| 2 | Qwen4 Max | Alibaba | 70.7 | Flagship since Nov 16, 2026 |
| 3 | V4.1 Flash 1017 | DeepSeek | — | Open weights, lowest cost tier |
| — | Kimi K3.1 Pro | Moonshot AI | — | Strong on docs, long context |
| — | Hy4 | Tencent | — | Enterprise/office lane |

The ranking is an ensemble estimate, and it does not mean Step 5 is the strongest Chinese model at everything — Kimi K3.1 Pro still demolishes it on document-heavy workloads, and Qwen4 Max carries a broader capability surface. But the headline is real: a lab that raised its Series B in early 2025 and employs a few hundred people shipped a model that the independent aggregator now considers China's best overall.

To understand how that happened, you have to look past the leaderboard and into the engineering.

---

## The Lab Nobody Watches

StepFun — 阶跃星辰, "Step Star" — is headquartered in Shanghai's Xuhui district, a few metro stops from where Moonshot AI keeps its offices. Founded in 2023 by Jiang Daxin, a former Microsoft executive who led the company's speech and natural language teams in Asia, StepFun took a deliberately different path from the capital-fueled land grab that defined Chinese AI in 2023 and 2024.

While DeepSeek burned prestige on open-weight releases and Moonshot chased record valuations, StepFun raised comparatively modest rounds — including strategic backing from Shanghai's state-owned AI fund — and focused on a single, unglamorous thesis: that the winning model of the agentic era will not be the one with the highest exam score, but the one that completes real tasks fastest and cheapest without embarrassing itself.

Step 5 is the clearest expression of that thesis yet. And the engineering numbers behind it explain both its speed and its sudden appearance at the top of the rankings.

![StepFun's rise represents a new lane in China's AI race — efficiency engineering over raw scale](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?w=800&q=80)

---

## An Architecture Built for Speed, Not Vanity

Step 5 is a mixture-of-experts model with 600 billion total parameters, of which only 27 billion are active per token. That is a remarkably lean activation ratio — roughly 4.5% — and it is the foundation of the model's economics. The context window stretches to one million tokens, putting it in the same long-context club as DeepSeek V4 and MiniMax M3.

But the interesting decisions are inside the stack.

| Property | Specification |
|----------|---------------|
| Total parameters | 600B (MoE) |
| Active parameters per token | 27B |
| Context window | 1M tokens |
| Transformer blocks | 92 |
| Attention pattern | Hybrid: sliding window in 3 of 4 layers; sparse global attention every 4th layer |
| Sparse attention | Indexer selects 512 blocks × 8 tokens from full context |
| Multi-token prediction | Next 3 tokens predicted simultaneously (~30% faster generation) |
| Max output | 64,000 tokens |
| Reasoning effort | 5 levels, from low to max |

In three out of every four layers, attention only looks at nearby tokens within a short sliding window — cheap and fast. In every fourth layer, a learned indexer picks 512 blocks of eight tokens from the entire context, and the model attends only to those. The result: key-value cache memory and compute grow far more slowly as context length increases than they would in a vanilla full-attention transformer. A multi-token prediction head guesses the next three tokens at once, adding roughly 30% to generation speed.

This is not a novel research direction in isolation — sparse and hybrid attention patterns have circulated in the literature for years. What is notable is that StepFun productized the approach at 600-billion-parameter scale and paired it with a post-training regime in which token usage became an explicit optimization target alongside quality. The model was trained to think longer on hard problems and — critically — to stop thinking once it has enough information to act.

That last behavior, which sounds trivial, is where most reasoning models quietly bleed money. Step 5's average task cost on the Artificial Analysis Intelligence Index is $2.53 per task. Its Chinese rivals, all more famous, all more expensive.

---

## The Token Discipline Numbers

When StepFun released Step 5 in early December, it published a comparison against its own Step 5 Preview that reads like a case study in aggressive efficiency engineering.

| Metric | Step 5 Preview | Step 5 | Change |
|--------|---------------|--------|--------|
| AA Intelligence Index | 29 | 40 | +38% |
| Minutes per task | 23.6 | 8.3 | −65% |
| Output tokens per task | baseline | −53% | fewer |
| Cost per task | baseline | −36% | cheaper |
| AA-Briefcase Elo | 1421 | 1479 | +58 |
| Tokens per doc task | baseline | −47% | fewer |

The 53% reduction in output tokens per task is the single most important number in this table. Reasoning models have a well-documented pathology: they ramble. They re-derive, second-guess, and over-verify, burning thousands of tokens of "thinking" that do not change the answer. StepFun's post-training explicitly penalized this. The model learned a stopping discipline that most competitors have not bothered to teach.

The result is a model that scores 40 on the AA Intelligence Index — respectable, not class-leading — but delivers that capability at 8.3 minutes per task. On speed, the December 1 Artificial Analysis data shows Step 5 beating every Chinese rival and every flagship model from the American labs running at maximum reasoning effort.

| Model | AA Index | Minutes/Task | Cost/Task |
|-------|----------|--------------|-----------|
| Step 5 | 40 | **8.3** | $2.53 |
| DeepSeek V4.1 Flash (max) | 32 | 13.9 | $0.60 |
| Tencent Hy4 | 35 | 12.8 | $1.03 |
| Qwen4 Max | 43 | 21.0 | $3.27 |
| Kimi K3.1 Pro | 47 | 34.4 | $3.68 |
| GPT-6.2 Sol (max) | 57 | 10.6 | $1.01 |
| GPT-6.2 Astra | — | 17.0 | — |
| Gemini 4 Neon (max) | — | 23.1 | — |
| Claude Opus 5.5 (max) | — | 25.2 | — |

The only models that finish faster are the US flagships dialed down to low-effort modes — which, as StepFun's data points out, also sacrifices most of their capability. At matched high effort, Step 5 is the fastest serious model on the index.

Speed is not a vanity metric. In agentic deployments — the workloads that actually generate revenue — a model that finishes in 8 minutes versus 25 minutes changes the economics of the entire pipeline. Parallel agent swarms become affordable. Human-in-the-loop review becomes practical. Latency-sensitive products become possible.

---

## Where Step 5 Actually Wins Tasks

Efficiency numbers mean nothing if the model cannot do the work. Here the picture is more nuanced — and more interesting.

### Agentic coding

On Terminal-Bench 4.1, where an agent completes real command-line tasks, Step 5 solves 44.4% versus the Preview's 33.8%, while using 63% fewer tokens and dropping average cost per task from $8.69 to $5.30. On FrontierCode-AA 2.0 — extending real open-source repositories — the solve rate more than doubled, from 11.6% to 25.1%. On DeepSWE's long engineering tasks, the model went from 62.0% to 74.8%.

| Benchmark | Preview | Step 5 | Delta |
|-----------|---------|--------|-------|
| Terminal-Bench 4.1 | 33.8% | 44.4% | +10.6 pts |
| FrontierCode-AA 2.0 | 11.6% | 25.1% | +13.5 pts |
| DeepSWE (mini-swe-agent) | 62.0% | 74.8% | +12.8 pts |
| AutomationBench-AA | 51.0% | 65.5% | +14.5 pts |

These are vendor-published numbers, and they should be treated with the skepticism any self-reported benchmark deserves. But the independent Artificial Analysis measurements — which showed the same direction of improvement on the Intelligence Index — suggest the gains are real.

### Science and security

The most striking jumps came in two domains that matter enormously for enterprise and government buyers. On Terminal-Bench-Science 0.1, which tests autonomous scientific computing in a terminal environment, Step 5 solves 22.9% of tasks versus the Preview's 2.4% — nearly a tenfold improvement — while using 59% fewer tokens. StepFun also reports that the model translated seven main results of a forthcoming number theory paper into Lean, the machine-proof language, producing about 31,000 lines of formally checkable code.

On SEC-bench Pro, which tests a model's ability to reproduce already-disclosed vulnerabilities in complex software, Step 5 reaches 64.48% — statistically indistinguishable from Claude Opus 5's 64.50%, and within sight of GPT-6 Sol's 68.85%. It trails only Gemini 4 Neon (90.50%) and GPT-6 Cyber (87.02%), both far larger and far more expensive systems.

| Security/Science Benchmark | Preview | Step 5 | Reference Models |
|----------------------------|---------|--------|------------------|
| Terminal-Bench-Science | 2.4% | 22.9% | — |
| SEC-bench Pro | 19.67% | 64.48% | Claude Opus 5: 64.50% |
| ExploitGym | 5.64% | 19.91% | GPT-6 Sol ~22% |

For a 600B-parameter model with 27B active, matching Claude Opus 5 on vulnerability reproduction is a genuinely significant result — one that security teams building AI-assisted audit pipelines will notice.

---

## Where It Still Loses — and Why Honesty Matters

The contrarian case for Step 5 has limits, and pretending otherwise would repeat the mistake that makes leaderboard discourse useless.

Step 5 is not China's best model. On raw capability, Kimi K3.1 Pro (AA Index 47) and Qwen4 Max (43) both outscore it. On document work — the AA-Briefcase professional-document benchmark — the gap is stark: Kimi and Qwen lead Step 5 by roughly 200 Elo points, and on the GDP.pdf document suite they solve 31.4% and 26.2% of tasks versus Step 5's 17.8%. If your workload is contracts, reports, and long PDFs, Step 5 is the wrong tool.

On the flagship agentic coding benchmark Terminal-Bench 4.1, Kimi K3.1 Pro's 68.2% dwarfs Step 5's 44.4%. The two models are not playing the same game: Kimi optimizes for maximum solve rate on hard agentic tasks, StepFun optimizes for the capability-per-dollar-per-minute frontier.

| Dimension | Step 5 | Kimi K3.1 Pro | Qwen4 Max |
|-----------|--------|---------------|-----------|
| AA Intelligence Index | 40 | 47 | 43 |
| Terminal-Bench 4.1 | 44.4% | 68.2% | 47.5% |
| AA-Briefcase Elo | 1479 | 1672 | 1685 |
| Minutes per task | **8.3** | 34.4 | 21.0 |
| Cost per task | **$2.53** | $3.68 | $3.27 |
| AA-Omniscience (honesty) | 32 | 30 | 28 |
| Open weights | No (promised) | Yes | No |

There is also the trust dimension. Step 5's weights are not yet public — StepFun says they will come, and the Step 5 Preview weights are already on Hugging Face under the StepFun Model License 1.0, an Apache-2.0-style license with commercial carve-outs for hardware makers and large API resellers. But a promised open-weight release is not an open-weight release, and developers burned by labs that changed their licensing minds have learned to wait for the actual upload.

---

## The Bigger Signal: China's Race Has More Than Three Horses

StepFun's rise is not an anomaly. It is a data point in a pattern that has become impossible to ignore by December 2026.

The Western map of Chinese AI has been frozen since early 2025: DeepSeek for efficiency, Alibaba for open weights, Moonshot for long context, with Zhipu's GLM and MiniMax filling out the also-ran tier. That map is now badly out of date. Xiaomi's MiMo-V2.6-Pro scores approximately 46 on the Artificial Analysis Intelligence Index — ahead of GLM-5.3 and Kimi K3. Tencent's Hy4 has carved out a profitable enterprise office lane. StepFun just topped the ensemble ranking.

| Lab | 2026 Flagship | Niche | Distinctive Edge |
|-----|---------------|-------|------------------|
| Alibaba | Qwen4 Max | Open-weight ecosystem | 151K+ HF derivatives, broadest portfolio |
| DeepSeek | V4.1 Flash | Price-disruptive API | $0.30/1M input, open weights |
| Moonshot AI | Kimi K3.1 Pro | Agentic docs, long context | Best-in-class document work |
| StepFun | Step 5 | Speed/cost frontier | 8.3 min/task, token discipline |
| Xiaomi | MiMo-V2.6-Pro | Edge + strong single model | 46 AA Index, open weights |
| Tencent | Hy4 | Enterprise office | $1.03/task, 1M context |
| Z.ai | GLM-5.3 | Cost efficiency | 10x cost-efficiency claims |

Chinese laboratories released 178 models above 20 billion parameters in the first seven months of 2026 alone. The ecosystem's depth — not any single lab's dominance — is the structural story. When a StepFun can leap from obscurity to the top of the rankings in one release cycle, it means the talent, capital, and infrastructure to build frontier-adjacent models have diffused well beyond the marquee names.

For international buyers, that diffusion is good news: more competitors, sharper pricing, faster iteration. For anyone still mapping Chinese AI as a three-horse race, the December 13 ranking is a correction.

---

## What Step 5 Costs and How to Try It

Step 5 is available now through the StepFun API and through partners including OpenRouter, Alibaba Cloud Bailian, and Tencent Cloud — a distribution strategy that rides the existing cloud channels rather than fighting them.

| Item | Price |
|------|-------|
| Input (per 1M tokens) | $1.00 |
| Cached input (per 1M tokens) | $0.10 |
| Output (per 1M tokens) | $2.70 |
| Context window | 1M tokens |
| Access | StepFun API, OpenRouter, Alibaba Cloud, Tencent Cloud |
| Weights | API-only for now; Step 5 Preview weights on Hugging Face |

At $1.00 per million input tokens with $0.10 cached, Step 5 slots between DeepSeek's aggressively cheap V4.1 Flash ($0.30 input) and Kimi's premium tier. The pitch is not lowest price — it is best total economics per completed task, which after token discipline is the metric that actually shows up in an invoice.

For developers already routing through OpenRouter, switching is a one-line model-string change.

---

## Conclusion

Step 5 will not become the next DeepSeek. It does not have the open-weights story, the viral pricing, or the mythos. What it has is a specific, defensible claim: on the capability-per-dollar-per-minute frontier, it is currently the most efficient serious model in China — and faster at maximum effort than anything OpenAI, Google, or Anthropic ship.

The deeper significance is what StepFun's ranking says about the ecosystem itself. China's AI race in 2024 was a sprint between a few famous labs. By December 2026, it is a depth game — one where a mid-size Shanghai startup can, on a focused engineering bet, leapfrog the country's most celebrated names on the metrics that decide production deployments.

The leaderboard will shuffle again within weeks. Qwen will release something. DeepSeek will cut prices. Moonshot will extend context further. But the lesson of Step 5 will persist: in the agentic era, the winners will not only be the smartest models, but the ones that know when to stop thinking and get to work.

---

## Social Voices

**@魔都算法狗 on Zhihu** — 阶跃星辰这家公司很有意思，不声不响把token消耗优化了53%。现在大模型行业最大的隐性成本就是模型的"胡思乱想"，Step 5直接把这个问题当成训练目标了。比起刷榜，这才是真正的工程能力。
*"StepFun is a fascinating company — quietly optimizing token consumption down 53%. The biggest hidden cost in this industry is models 'thinking nonsense.' Step 5 made fixing that a training objective. That's real engineering, not benchmark-chasing."*

**@agent_wen on Twitter/X** — Everyone talks about DeepSeek's pricing disruption. StepFun is doing something arguably harder: disrupting reasoning discipline. 53% fewer output tokens per task at HIGHER benchmark scores. The model literally learned when to stop thinking. That's a post-training breakthrough nobody's pricing in.
*Comment in English as posted.*

**@AI扫地僧 on Weibo** — 一看又是" vendor-reported numbers"，先别激动。等独立复现再说。但8.3分钟/task如果是真的，对agent产品化太关键了。用户不会等你25分钟，8分钟刚好是一杯咖啡的时间。
*"Here we go again with 'vendor-reported numbers' — let's not get excited until independent replication. But if 8.3 minutes per task is real, it's game-changing for agent productization. Users won't wait 25 minutes. 8 minutes is exactly one coffee."*

**@infra_pam on V2EX** — 600B参数只激活27B，这个激活率比DeepSeek V4还激进。滑窗+稀疏注意力能扛住1M context吗？KV cache增长曲线怎么样？论文没细看，但架构方向我很看好——省显存就是省钱。
*"600B total with only 27B active — even more aggressive than DeepSeek V4. Can sliding-window + sparse attention really handle 1M context? How does KV cache scale? Haven't dug into the paper, but the architecture direction is promising — saving VRAM is saving money."*

**@硅谷前线喵 on Xiaohongshu** — 西方媒体天天DeepSeek DeepSeek，结果榜单第一是个他们没听过的名字。中国AI的可怕不是某一家公司强，是你根本不知道下一家黑马在哪。178个20B+参数的模型，这不是竞争，是生态。
*"Western media repeats DeepSeek DeepSeek all day, and the top of the ranking turns out to be a name they've never heard. The scary thing about Chinese AI isn't any single company — it's that you never know where the next dark horse comes from. 178 models above 20B parameters isn't competition. It's an ecosystem."*

**@cynical_cat on Douban** — SEC-bench Pro 64.48%接近Claude Opus 5，这个比跑分第一更有含金量。安全领域的agent应用需要的就是"便宜+快+不漏报"。Step 5如果权重真开源，渗透测试行业的成本结构要改写。
*"64.48% on SEC-bench Pro, near Claude Opus 5 — that matters more than being rank #1. Security agent applications need 'cheap + fast + no misses.' If Step 5's weights really go open, the cost structure of the pentest industry gets rewritten."*

---

## Related Reading

- [DeepSeek's $250 Billion Question: What the Largest AI IPO in History Tells Us About China's Model Economics](/blog/deepseek-250-billion-shanghai-star-ipo-2026/)
- [The 4 AM Standard: How DeepSeek's Pricing Rewired the Global AI Market](/blog/deepseek-4am-pricing-standard-china-ai-market-2026/)
- [China's AI Labs End the Price War: Why Doubling Prices Doubled Trust](/blog/chinese-ai-labs-price-war-pricing-power-2026/)
