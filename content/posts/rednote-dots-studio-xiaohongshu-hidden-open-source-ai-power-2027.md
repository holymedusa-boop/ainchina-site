---
title: "The 11 Million Download AI Lab Nobody Saw Coming: RedNote's Dots Studio"
description: "While the world watched DeepSeek and Alibaba, Xiaohongshu's Dots Studio quietly built an open-source AI empire. 11 million downloads, a perfect IMO score, and a full model family — inside a lifestyle app."
date: "2027-01-02"
author: "AIinChina"
meta_title: "RedNote Dots Studio: The Sleeper AI Lab Inside Xiaohongshu"
meta_description: "Xiaohongshu's Dots Studio amassed 11M Hugging Face downloads, scored 42/42 at IMO 2026, and built a full open-source model family. Meet China's sleeper AI lab."
keywords:
  - RedNote AI
  - Xiaohongshu Dots Studio
  - dots3-note model
  - China open source AI
  - dots llm1
  - IMO 2026 AI
  - Chinese AI labs
  - lifestyle app AI
  - rednote-hilab
  - China AI ecosystem
image: "https://images.unsplash.com/photo-1551818255-e6e10975bc17?w=1200&q=80"
---

On January 1, 2027, the South China Morning Post published a story that landed quietly even by the standards of a holiday news cycle. RedNote — the international face of Xiaohongshu, China's Instagram-meets-Pinterest lifestyle platform — had amassed nearly 11 million downloads for its open-source AI models on Hugging Face. The number placed the Shanghai-based company, a firm most Western readers associate with travel itineraries and skincare routines, in the same conversation as DeepSeek, Alibaba, and Moonshot AI in the global open-weights race.

The disclosure did not come with a product launch or a founder keynote. There was no dramatic demo, no benchmark chart waved at a developer conference. RedNote's AI division, Dots Studio, had simply been releasing models for eighteen months — steadily, without fanfare — and the accumulated weight of those releases had become impossible to ignore. A 142-billion-parameter language model here. A multimodal model that scored a perfect 42 out of 42 at the International Mathematical Olympiad there. A document-parsing tool, a text-to-speech model, a sparse-attention speedup that cuts inference latency in half. Each one open-source. Each one downloaded hundreds of thousands of times.

The story of how a lifestyle app became one of China's most consequential AI laboratories is not a story about a sudden pivot or a talent raid. It is a story about patient, deliberate construction — an eighteen-month arc that began with a quiet open-source release in June 2025, passed through a radical corporate reorganization in April 2026, and accelerated through a summer and autumn of technical milestones that most of the industry overlooked. Understanding that arc matters because RedNote represents something the China AI discourse has been missing: a company that is neither a frontier-model moonshot factory nor a cloud giant, but a consumer platform that has chosen to build AI as infrastructure — and then give much of it away.

## The Platform Beneath the Lab

To understand why Dots Studio exists, it helps to understand what Xiaohongshu actually is. The platform serves more than 300 million monthly active users who come to post and consume "notes" — short, image-heavy posts covering everything from restaurant reviews to hiking routes to university application essays. It is, in effect, a massive multimodal content graph: billions of images, videos, and text fragments connected by social relationships, search behavior, and commercial intent. Domestically, it is one of China's most influential consumer platforms, shaping purchasing decisions across beauty, fashion, travel, and education.

That content graph is the raw material from which Dots Studio's models are built. Unlike a standalone AI lab that must scrape the web or license training data from third parties, Xiaohongshu owns a corpus of high-quality, human-curated, multimodal content that reflects how hundreds of millions of people actually live, shop, and make decisions. The company calls its research organization "hi lab" — short for Humane Intelligence Lab — and the name is instructive. The thesis is that AI trained on real human expression, rather than synthetic text or scraped web pages, will be better at the tasks that actually matter for consumer applications: understanding images in context, parsing documents, reasoning about everyday problems, and generating responses that feel helpful rather than robotic.

Dots Studio's model family, built across 2025 and 2026, reflects that thesis:

| Model | Parameters | Modality | License | Released |
|-------|-----------|----------|---------|----------|
| dots.llm1 | 142B total / 14B active | Text | MIT | June 2025 |
| dots.vlm1 | 1.2B vision encoder + LLM backbone | Vision-Language | Open source | 2025 |
| dots.ocr | ~3B | Document parsing | MIT | 2025 |
| dots.mocr | ~3B | Multilingual document + SVG | MIT | March 2026 |
| dots.tts | 2B | Text-to-speech | Open source | June 2026 |
| dots3-note preview | 280B total / 16B active | Text + image + video + audio | Apache 2.0 | August 2026 |

Six releases spanning language, vision, documents, speech, and multimodal reasoning. None of them chased headline benchmark supremacy. All of them shipped with open weights and permissive licenses. And the aggregate — nearly 11 million downloads as of early January 2027 — has made RedNote one of the most widely used open-source AI providers in the world, even as most coverage of Chinese AI focused elsewhere.

## Phase One: The Quiet Release That Started It All

The first signal came on June 6, 2025, when the hi lab published dots.llm1 to Hugging Face under an MIT license. The model was a Mixture-of-Experts architecture: 142 billion total parameters, but only 14 billion activated per token. That sparse activation design — the same fundamental architecture DeepSeek had used to dramatic effect with its V3 model — meant the model could deliver performance comparable to dense models several times its effective size while keeping inference costs manageable.

The training approach was notable in its own right. dots.llm1 was pretrained on 11.2 trillion tokens, and the team emphasized that the corpus contained no synthetic data — no AI-generated text used to bulk up the training set. In an era when benchmark contamination and synthetic data quality had become endemic concerns in the industry, the decision to train exclusively on real-world text was both a technical statement and a brand positioning. The resulting model achieved performance comparable to Alibaba's Qwen2.5-72B on standard evaluations — a strong result for a debut release from a company with no public track record in foundation model research.

| Training Detail | Specification |
|----------------|---------------|
| Total parameters | 142B |
| Active parameters per token | 14B |
| Training tokens | 11.2 trillion |
| Synthetic data | None |
| Performance reference | Comparable to Qwen2.5-72B |
| License | MIT |
| Open-source checkpoints | Every 1 trillion tokens |

The release attracted modest attention at the time. A lifestyle app open-sourcing a large language model was a curiosity, not a story. But inside Xiaohongshu, dots.llm1 was the visible output of a much larger conviction: that AI would eventually touch every part of the platform, from search and recommendation to content moderation to commerce — and that the company needed to own the full stack, from model weights to serving infrastructure, to control its own trajectory.

## Phase Two: The Organizational Bet

The internal conviction became visible to the outside world on April 30, 2026, when Xiaohongshu sent an all-hands letter announcing the most significant corporate reorganization in its history. The company established Dots as a first-level AI department — placing it at the same organizational altitude as the community, e-commerce, and commercialization divisions that constituted the company's revenue engine. Alongside Dots, it created an Enterprise Intelligence Department to drive AI adoption across internal operations.

The reorganization went beyond structural boxes on an org chart. The company promoted Conan (Ding Ling) to President, giving her responsibility for core businesses and direct oversight of Dots. AI training was extended to all employees, and AI capability was formally incorporated into performance reviews — a move that effectively made AI fluency a job requirement across the company, not just within the research lab. The following month, the company consolidated its three major business lines — community, e-commerce, and commercialization — and their associated technology stack under the new structure, with Dots positioned as the connective tissue.

| Change | Effective Date | Scope |
|--------|---------------|-------|
| dots.llm1 open-sourced | June 2025 | External — Hugging Face / GitHub |
| Dots elevated to first-level department | April 30, 2026 | Internal — all-staff announcement |
| Enterprise Intelligence Dept created | April 30, 2026 | Internal operations |
| Conan promoted to President | April 30, 2026 | Executive leadership |
| AI training for all staff | May 2026 | Company-wide |
| AI in performance reviews | May 2026 | Company-wide |
| Diandian AI search startup acquired | December 2025 | External — talent + product |

The Diandian acquisition, which closed in December 2025, added an AI-native search product and its founding team to the portfolio — a signal that Xiaohongshu intended to compete not just in model quality but in the search and discovery experiences that models enable. For a platform whose core value proposition is helping users discover things — restaurants, products, travel destinations, life decisions — the strategic logic was direct: AI search is the future of the platform, and owning the models behind it is the future of AI search.

## Phase Three: The Summer of Proofs

If the reorganization announced ambition, the summer of 2026 delivered evidence. On July 24, Xiaohongshu made a claim that reframed how the industry thought about the company: its dots-note 3.0 model had scored a perfect 42 out of 42 at the 67th International Mathematical Olympiad, becoming the first AI system in the competition's history to achieve both a flawless score and a gold-medal-level result.

The IMO is not a typical AI benchmark. The problems are newly written each year, unavailable online before the competition, and require complete, rigorous proofs — not just final answers. A solution loses points if any step is unsupported, making the contest a test of abstract reasoning and the consistency of a model's argument, not just pattern matching. In 2025, Google DeepMind's Gemini Deep Think had earned the first officially graded gold medal with a score of 35 out of 42, solving five of six problems. dots-note 3.0 went further: full marks.

| AI System | IMO Year | Score | Notes |
|-----------|----------|-------|-------|
| Gemini Deep Think (Google DeepMind) | 2025 | 35/42 | First officially graded gold medal |
| dots-note 3.0 (Xiaohongshu) | 2026 | 42/42 | First perfect score, human contestants also present |
| Celia / Xiaoyi (Huawei) | 2026 | 42/42 | Announced alongside dots-note 3.0 |
| Human gold medalists (7 contestants) | 2026 | 42/42 | 666 total contestants |

The result was validated by the IMO's organizing committee, and it placed Xiaohongshu in a two-company Chinese vanguard at the top of mathematical reasoning — alongside Huawei, whose Celia system also achieved a perfect score. Other frontier models, including OpenAI's GPT-5.6 Sol and Anthropic's Claude Fable 5, were reported by outside evaluators to have solved all six problems, but those results were not submitted for official grading. The verified record, as of mid-2026, belonged to two Chinese companies.

Three weeks later, on August 14, Dots Studio released the model weights for dots3-note preview — the first open-weights release in the dots3 series, and the sibling of the model that had aced the IMO. The specifications were substantial: 280 billion total parameters with 16 billion active, a 512,000-token context window, and native multimodal understanding across text, images, video, and audio.

| Specification | dots3-note preview |
|---------------|-------------------|
| Architecture | Sparse MoE (DSA + SWA attention) |
| Total parameters | 280B |
| Active parameters | 16B per token |
| Context window | 512K tokens |
| Modalities | Text, image, video, audio → text |
| Decoding | MTP speculative decoding |
| Serving | vLLM and SGLang same-day recipes |
| License | Apache 2.0 |
| API availability | Free via API since August 2026 |

The architecture choices reflected the same efficiency philosophy that had defined dots.llm1. The combination of DSA (dense-sparse attention) and SWA (sliding window attention) in a 1:3 ratio balanced the need to attend to distant context against the computational cost of full attention. MTP (multi-token prediction) speculative decoding accelerated inference by predicting multiple tokens per forward pass. And the same-day availability of serving recipes for both vLLM and SGLang — the two dominant open-source inference frameworks — meant practitioners could deploy the model immediately without writing custom infrastructure.

The benchmark results were competitive with leading Chinese models of similar scale, particularly in visual understanding, though the Dots team was careful to frame the release not as a frontier claim but as a foundation. The positioning was consistent: dots3-note was designed for real-world, long-horizon tasks — the kind of complex, multi-step problems that arise in commerce, content creation, and everyday decision-making — rather than for topping leaderboards.

## The Engineering Beneath the Models

What separates a model release from an AI platform is the infrastructure layer, and here Dots Studio's work in late 2026 revealed the depth of the operation. In October, the team published DoSA — a method for accelerating the indexer in sparse-attention models. Sparse attention works by having each query attend only to the most relevant tokens rather than the full context, and a lightweight "indexer" module selects those tokens. But the indexer itself scans the entire context, and at very long sequence lengths it becomes the bottleneck.

DoSA attacked that bottleneck directly. By using upper and lower bounds on attention scores to discard candidates that cannot possibly make the Top-K cut, the method filtered out approximately 97% of candidates before scoring, left the final token selection identical to the original algorithm, and cut time-to-first-token by roughly half at contexts near one million tokens. For a platform serving hundreds of millions of users against long, multimodal contexts — a product review video, a thread of comment replies, a shopping comparison across dozens of listings — that kind of latency reduction is the difference between AI that feels instant and AI that feels broken.

| DoSA Metric | Result |
|-------------|--------|
| Candidates pruned | ~97% |
| Top-K selection quality | Identical to original |
| TTFT reduction at ~1M tokens | ~50% |
| Applies to | Sparse-attention indexers (e.g., DeepSeek V3.2 family) |

This was not a research curiosity. It was production engineering, published openly, applicable beyond Dots' own models to the broader sparse-attention ecosystem. And it reinforced a pattern: Dots Studio was building not just models but the tooling and techniques that make models usable at scale — then sharing those too.

## Why Give It All Away?

The open-source posture is the defining strategic choice, and it rewards careful analysis. Dots Studio releases under MIT and Apache 2.0 licenses — the most permissive in the industry — with no commercial restrictions. Competitors can download the weights, fine-tune them, deploy them in products, and charge for the results. Why would a consumer platform give away its AI crown jewels?

The answer lies in the distinction between model weights and platform data. Dots Studio's models are trained on a content graph that no competitor can replicate: billions of human-curated notes, search patterns, and commercial interactions that reflect real consumer behavior in real time. The models are the artifact; the data pipeline and the distribution are the moat. Open-sourcing the models costs Xiaohongshu nothing it considers proprietary, while buying three things the company needs: developer mindshare, ecosystem goodwill, and a hedge against being locked out of the infrastructure layer if the AI landscape consolidates around closed providers.

| Lab | Flagship Open Model | Total Parameters | License | Consumer Platform |
|-----|--------------------|--------------------|---------|-------------------|
| DeepSeek | V4 series | ~700B+ | MIT | None |
| Alibaba (Qwen) | Qwen4 series | Up to 400B+ | Apache 2.0 | Taobao, Alipay |
| Moonshot AI | Kimi K3 series | ~300B+ | Modified MIT | None |
| Zhipu AI | GLM-5 series | ~750B | Apache 2.0 | None |
| RedNote (Dots) | dots3-note | 280B | Apache 2.0 | Xiaohongshu (300M+ MAU) |
| MiniMax | M4 | ~100B | Apache 2.0 | Talkie, Hailuo |

The comparison reveals RedNote's unique position. Every other major open-source AI lab in China either has no consumer platform or is a cloud giant whose AI strategy serves enterprise customers. RedNote is the only lab whose models are trained on, and deployed against, a massive consumer content platform — and that dual identity shapes everything about how Dots Studio operates. The models are optimized for the tasks that matter to the platform: understanding user-generated content, parsing documents, reasoning about visual information, generating natural-sounding speech. And because the platform provides immediate feedback at scale, the loop from model release to production deployment to user impact is tighter than at any standalone lab.

## The Compute Shadow

No honest analysis of RedNote's AI ambitions can ignore the infrastructure constraint. Training a 280-billion-parameter multimodal model requires clusters of high-bandwidth accelerators that are, under current US export controls, increasingly difficult for Chinese companies to access at scale. And in late 2026, a previously obscure corner of the financial system highlighted just how precarious the situation had become.

Private credit lenders — reportedly including Brookfield Asset Management and Tor Investment Management — moved to press neocloud operators to evict Xiaohongshu from GPU clusters in Japan and South Korea, citing US Bureau of Industry and Security rules on restricted end users. The reported pressure, which covered a $255 million closed facility in Japan and a pending $600 million arrangement in South Korea, illustrated the extraterritorial reach of American export controls: even compute located outside China, rented from third-party providers, could be pulled if lenders decided the regulatory risk outweighed the revenue.

| Risk Factor | Impact on Dots Studio | Severity |
|-------------|----------------------|----------|
| GPU access outside China | Eviction pressure from lenders on Japan/Korea clusters | High |
| Domestic chip transition | Models must port to Huawei Ascend and domestic alternatives | Medium |
| Training at 280B+ scale | Increasingly dependent on domestic clusters with lower interconnect bandwidth | High |
| Inference serving | More manageable — smaller clusters, domestic chips viable | Low |
| Talent competition | Top researchers recruited by DeepSeek, Alibaba, ByteDance at premium salaries | Medium |

Xiaohongshu has not disclosed its total compute footprint, but the scale of its model releases implies access to tens of thousands of accelerators, a mix of NVIDIA hardware secured before controls tightened and domestic alternatives from Huawei and others. The dots3 series was architected with efficiency in mind — sparse activation, speculative decoding, optimized serving — partly because compute efficiency is not an abstract virtue but a hard operational necessity for Chinese labs in 2026 and 2027. Whether Dots Studio can continue training frontier-scale models as export controls tighten further will be one of the defining questions of China's open-source AI ecosystem this year.

## What Comes Next

Dots Studio enters 2027 with momentum, a full model family, and a platform that gives it feedback loops no standalone lab can match. The dots3 series is expected to expand with additional open-weight releases — the dots3-note preview was explicitly positioned as a preview, implying more complete checkpoints to come. The free API for dots3-note, available since August, has lowered the barrier for developers to experiment with the model, and the 11 million cumulative downloads suggest a developer base that rivals established players.

The strategic questions for the year ahead are threefold. First, can Dots Studio maintain its open-source credibility while simultaneously differentiating the platform experience on Xiaohongshu? The company has so far navigated this by giving away the models while keeping the data pipeline, the recommendation system, and the user experience proprietary — but as the models become more capable, the line between what is shared and what is held will face increasing pressure from both directions.

Second, can a consumer platform retain research talent against poaching from DeepSeek, Alibaba, and ByteDance, all of which can offer salaries that a lifestyle app company may struggle to match at scale? The IMO result suggests Dots Studio has already assembled a world-class reasoning team; keeping it intact through 2027 will test whether mission and platform ownership can compete with compensation.

Third, and most fundamentally, does the "AI for everyday life" thesis scale? Dots Studio's bet is that models trained on real human expression and optimized for practical, multimodal tasks will outperform models trained for leaderboard prestige when deployed in consumer applications. If that thesis is correct, the 11 million downloads are just the beginning. If it is wrong, Dots Studio will remain a fascinating footnote — the lifestyle app that built serious AI and could not quite convert it into strategic advantage.

The early evidence tilts toward the optimists. A perfect IMO score. Six open-source models across every major modality. An organizational restructuring that put AI at the center of a 300-million-user platform. And a download count that says, quietly but definitively, that the world is paying attention.

## Voices From the Community

**Zhihu — @深度学习调参侠**
> 小红书做AI这件事，圈内人其实早就知道了，但11M下载量还是吓人。dots3-note的DSA+SWA架构设计很扎实，不是赶工出来的东西。IMO满分那波确实出了圈。
>
> *"People in the circle knew Xiaohongshu was doing AI, but 11 million downloads is still shocking. The DSA+SWA architecture in dots3-note is solid — not a rushed job. The perfect IMO score really broke through to the mainstream."*

**Xiaohongshu — @科技笔记**
> 作为小红书重度用户，我能感觉到AI搜索在变聪明。以前搜"秋季穿搭"全是广告，现在 dots 引擎能理解我想要的是"通勤-friendly的性价比搭配"。这就是训练数据的优势吧。
>
> *"As a heavy Xiaohongshu user, I can feel the AI search getting smarter. Before, searching 'fall outfits' gave all ads. Now the Dots engine understands I want 'commuter-friendly, cost-effective combinations.' That's the training data advantage."*

**Twitter/X — @mlicusg**
> Everyone tracks DeepSeek and Qwen but RedNote's dots studio is the most interesting sleeper in Chinese AI. 11M HF downloads, perfect IMO score, Apache 2.0 weights. A lifestyle app shipping better open models than most dedicated AI labs. Wild.

**GitHub — issue comment on rednote-hilab/dots-ocr**
> dots.mocr handles complex table layouts better than anything else I've tested in the open-source space, including models 3x its size. Would love to see more documentation on the SVG conversion pipeline.
>
> *"dots.mocr handles complex table layouts better than anything else I've tested in the open-source space, including models 3x its size."*

**Weibo — @AI前沿观察**
> 小红书把AI部门升为一级部门那天我就说过，这家公司不是玩票的。从dots.llm1到dots3-note，每一步都踩在点上。imo满分更是直接证明了中国AI的推理能力已经不输美国。
>
> *"I said it the day Xiaohongshu elevated its AI department to first level: this company is not dabbling. From dots.llm1 to dots3-note, every step has landed. The perfect IMO score directly proves China's AI reasoning capability is no longer behind the US."*

**Douban — @算法社畜**
> 11M下载听起来多，但大部分是ocr和tts这种小模型撑起来的。dots3-note真正在生产的部署案例还很少。不过能把280B MoE开源出来，态度就值得尊敬。
>
> *"11 million downloads sounds like a lot, but most are from small models like OCR and TTS. There are very few production deployment cases for dots3-note yet. Still, open-sourcing a 280B MoE earns respect for the attitude alone."*

---

*Related reading:* [DeepSeek's Compute Rationing and China's AI Famine](/blog/deepseek-compute-rationing-china-ai-famine-2026/) · [China's Open Source AI Stack: Qwen4 and DeepSeek Infrastructure](/blog/china-open-source-ai-stack-qwen4-deepseek-infrastructure-2026/) · [Moonshot Kimi K3.2 Flash: The Speed-Cost War in China AI](/blog/moonshot-kimi-k3-2-flash-speed-cost-war-china-ai-2026/) · [China's AI Labs and the Physical AI Robot Brain Race](/blog/china-ai-labs-physical-ai-robot-brain-race-2026/)
