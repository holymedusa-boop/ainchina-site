---

title: "Qwen-Audio-4: How Alibaba Taught Its Own Chip to Speak — and Topped the World's Voice Leaderboards"
slug: "qwen-audio-4-alibaba-voice-ai-zhenwu-chip-2026"
heroImage: "https://images.unsplash.com/photo-1589903308904-1010c2294adc?w=1200&q=80"
image: "https://images.unsplash.com/photo-1589903308904-1010c2294adc?w=800&q=80"
date: "2026-12-31"
excerpt: "On December 30, 2026, Alibaba released Qwen-Audio-4 — a family of three voice AI models that top global speech-synthesis leaderboards, understand 153 languages, and hold a conversation well enough to control a code editor. The detail that matters most isn't in the model card: all three were post-trained partly on Alibaba's own Zhenwu 810 silicon, the chip the company hopes will free it from Nvidia's China-market leash. Here is the full story of the voice stack China just built in-house."
keywords: ["Qwen-Audio-4", "Alibaba", "voice AI", "TTS", "ASR", "speech recognition", "Zhenwu 810", "T-Head", "chip sovereignty", "Qwen", "Artificial Analysis", "voice cloning", "China AI"]
related: [
  "/blog/alibaba-zhenwu-v900-chip-nvidia-china-ai-silicon-2026/",
  "/blog/alibaba-qwen4-35b-a3b-open-weights-paradox-2026/",
  "/blog/china-us-export-controls-mirror-walls-2026/",
  "/blog/moonshot-kimi-k3-2-flash-speed-cost-war-china-ai-2026/"
]
category: "AI"
tags: ["Qwen-Audio-4", "Alibaba", "Voice AI", "TTS", "ASR", "Zhenwu Chip", "T-Head", "Chip Sovereignty", "Speech Synthesis", "China AI"]
---

On the morning of December 30, 2026 — the second-to-last working day of a year that had already delivered Qwen4, DeepSeek V4, and Kimi K3 — Alibaba's Tongyi Lab published three model cards that almost nobody outside the speech-research community was watching for. By evening, the leaderboard watchers had noticed. By the next morning, the voice AI industry's pricing assumptions were being quietly recalculated.

Qwen-Audio-4 is not one model. It is a family of three: a full-duplex conversational engine called **Qwen-Audio-4-Live**, a text-to-speech synthesizer called **Qwen-Audio-4-TTS** that supports 138 languages and 24 dialects, and a speech-recognition model called **Qwen-Audio-4-ASR** that handles 153 languages and can separate multiple speakers talking over each other in real time. The TTS model posted a voice-cloning Elo score of 1,274 on the Artificial Analysis leaderboard — roughly 60 points clear of its nearest rival — and topped the provider-voice board. The Live model outscored OpenAI's GPT-Live-1.2 and ByteDance's SeedDuplex on five of six full-duplex metrics in Alibaba's head-to-head evaluation. The ASR model cut word-error rates by 42.2% across 16 languages compared with its predecessor.

And then there is the sentence that appeared near the bottom of Alibaba's announcement, the one that matters more for China's technology trajectory than any benchmark: **all three models were post-trained partly on the Zhenwu 810, Alibaba's homegrown AI accelerator.**

A single Zhenwu 810 card, Alibaba said, sustained 4.65 million tokens of text and 60 hours of audio per hour during post-training, with stable convergence. The company did not disclose what share of the total post-training compute the 810 handled, or what hardware did the rest. Pre-training, notably, ran elsewhere. But the direction is unmistakable: the same company that spent 2026 re-engineering its cloud around Nvidia's export-compliant H20s is now teaching its own silicon to train its most commercially valuable models.

## The Subject: A Voice Stack, Not a Model

To understand why Qwen-Audio-4 matters, it helps to understand what it actually is. Voice AI in 2026 is not a single technology. It is a pipeline of three distinct problems, each with its own research lineage and its own competitive dynamics.

First, **understanding**: taking the messy, overlapping, accent-laden audio of human speech and turning it into text. That is ASR — automatic speech recognition. Second, **generation**: taking text and producing speech that sounds like a specific person, in a specific emotional register, in a specific language. That is TTS — text-to-speech. Third, **conversation**: holding a real-time dialogue where the system can hear you while it is speaking, interrupt you gracefully, pause when you pause, and adjust its tone on the fly. That is full-duplex dialogue — the hardest problem of the three, and the one that separates a voice assistant from a voice-activated search box.

Western users know this stack primarily through OpenAI's Advanced Voice Mode, Google's Gemini Live, and a wave of specialist startups led by ElevenLabs. Chinese users know it through ByteDance's Seed Audio family, MiniMax's speech models, and — increasingly — through the Qwen audio line. Qwen-Audio-4 is Alibaba's attempt to win all three layers simultaneously, and to price them low enough that voice becomes a default interface rather than a premium feature.

The family looks like this:

| Model | Function | Headline Specs | Pricing |
|-------|----------|----------------|---------|
| Qwen-Audio-4-Live | Full-duplex real-time conversation | Interruption handling, emotional tone adaptation, voice-controlled task execution | RMB 0.18 (~$0.027) per minute |
| Qwen-Audio-4-TTS | Text-to-speech synthesis | 138 languages, 24 dialects, 7 new Chinese/English accents, voice cloning | CNY 1.4 per 10,000 characters (~$19.70/M chars) |
| Qwen-Audio-4-ASR | Speech recognition | 153 languages, real-time multi-speaker separation, 42.2% error reduction in 16 languages | Metered via Qwen API |

All three are available exclusively through the Qwen API on Alibaba Cloud, served from Beijing and Singapore workspaces. There are no open weights — a deliberate break from the Qwen text-model tradition that made Alibaba's name in the open-source community. Artificial Analysis currently tags the offering as unavailable in the United States, which means the world's best voice-cloning model, by at least one independent measure, cannot legally be purchased by the world's largest voice-AI market.

## Origin Story: From Qwen-Audio to a Silicon Bet

Alibaba's voice research did not begin this week. The original Qwen-Audio arrived in December 2023 as an academic proof-of-concept — a large audio-language model that could handle speech, music, and environmental sound through a single interface. Qwen2-Audio followed in 2024 with separate chat and audio-captioning tracks. Through 2025, the Audio 3 and 3.1 releases narrowed the gap with specialist rivals, adding better multilingual coverage and streaming recognition. Each iteration closed distance; none seized the lead.

What changed between Audio 3.1 and Audio 4 was not just modeling technique. It was the emergence of an internal compute alternative.

On January 29, 2026 — eleven months before the Qwen-Audio-4 launch — Alibaba's chip subsidiary T-Head quietly listed the **Zhenwu 810E** on its website. The 810E is the first product in the Zhenwu series: a 96-gigabyte HBM2e accelerator with 700 GB/s of inter-chip bandwidth, roughly 400 watts of board power, and a PCIe 5.0 x16 interface. Domestic technology outlet IT Home benchmarked it as comparable to Nvidia's H20 — the export-compliant variant Nvidia sells into China under U.S. licensing rules. It is not a frontier-class training chip. It is a workhorse inference and fine-tuning part, designed for the workloads Chinese cloud providers actually run at scale.

The 810E spent most of 2026 as an inference story. In April, T-Head disclosed cumulative shipments of 560,000 units across the broader Zhenwu family, with 400-plus customers in more than 20 industries and annualized revenue exceeding RMB 10 billion — more than 60% of it to external customers rather than Alibaba itself. By June, over 100,000 cards were deployed in China's financial sector alone; by autumn, 130,000-plus were running autonomous-driving workloads for more than 30 automakers. IDC's 2025 China AI-accelerator ranking put Huawei first among domestic suppliers with 812,000 units and T-Head second with 265,000. On September 22, at Alibaba's Apsara conference, T-Head unveiled the V900 — a 216-GB, 1,200-GB/s part with three times the M890's memory bandwidth, entering mass production in Q1 2027 — and sketched a roadmap out to the J900 in Q3 2028. In November, Alibaba confirmed T-Head would spin off for a Hong Kong Stock Exchange Main Board listing, with a confidential A1 filing submitted in September.

Then, on December 4, the story shifted from inference to training-adjacent work: Alibaba launched Qwen4-35B-A3B with large-scale inference demonstrated on Zhenwu silicon. Twenty-six days later, Qwen-Audio-4 went further — the first flagship-model launch where homegrown chips contributed to the training process itself, specifically the post-training stage where models are aligned, tuned, and specialized.

Post-training is a telling choice. It is less compute-intensive than pre-training, more latency-tolerant, and increasingly where the commercial value of a model is created. A model that can be post-trained on domestic silicon is a model that can be customized, localized, and compliance-tuned without touching an export-controlled GPU. For Chinese enterprises that have spent three years navigating Nvidia availability uncertainty, that is not a technical detail. It is procurement insurance.

## The Technology: What the Benchmarks Actually Say

Alibaba's benchmark claims for Qwen-Audio-4 are aggressive — and they come with the caveat that most of them are vendor-run. That distinction matters, and we will return to it. First, the numbers.

### Full-duplex conversation

On the **FDB (Full-Duplex Bench)** evaluation, Qwen-Audio-4-Live ranked first in five of six metrics against OpenAI's GPT-Live-1.2 and ByteDance's SeedDuplex — the two strongest publicly benchmarked competitors. The FDB suite tests the capabilities that make a voice agent feel human rather than robotic: whether the model can be interrupted mid-sentence and recover gracefully, whether it can handle a user who changes their mind three times in one breath, whether it knows when to stay silent.

The most striking demonstration, shown in Alibaba's launch materials, is **voice programming**: a developer speaking to Qwen-Audio-4-Live while it modifies, adds, and cancels tasks in a code editor in real time — "speak, and the code follows." Full-duplex dialogue that can drive tool use mid-conversation moves the product category from assistant toward agent, and it is the clearest sign that Alibaba intends voice to be a control interface for its broader Qwen-agent stack, not merely a chat endpoint.

![Backlit keyboard glowing in the dark — voice-controlled coding arrives](https://images.unsplash.com/photo-1547394765-185e1e68f34e?w=800&q=80)

### Speech synthesis

Qwen-Audio-4-TTS is where the leaderboard story gets interesting. On Artificial Analysis's **voice-cloning Elo board**, the model scored 1,274 — roughly 60 points ahead of the nearest competitor, a margin that in Elo terms is decisive. It also topped the **provider-voice synthesis board** with a score around 1,370 (interval 1,347–1,399), earning the No. 1 ranking in the category.

But the honest picture requires reading both boards. On the preset-voice segment of the provider board, independent trackers noted that Qwen-Audio-4-TTS sits third — behind ByteDance's **Seed TTS 3.0** (1,413) and a model labeled **MOSS** (1,394) — and is statistically tied with its own predecessor. The claim "best TTS in the world" is true for voice cloning specifically, and contested for stock voices. Chinese coverage of the launch generally led with the No. 1 ranking; the more granular board composition got less airtime.

| Benchmark | Qwen-Audio-4 Result | Context |
|-----------|--------------------:|---------|
| Artificial Analysis voice-cloning Elo | 1,274 (~+60 over nearest) | No. 1, decisive margin |
| Artificial Analysis provider-voice Elo | ~1,373 (interval 1,347–1,399) | No. 1 overall; 3rd on preset-voice segment behind Seed TTS 3.0 (1,413) and MOSS (1,394) |
| FDB full-duplex (vendor-run) | 1st in 5 of 6 metrics | vs. GPT-Live-1.2, SeedDuplex |
| DRAMA-Eval speech recognition (vendor-run) | Chinese CER 2.16%, English WER 3.69% | Lowest error among evaluated models |
| ASR improvement vs. prior generation | 42.2% error reduction | Across 16 languages |

The language-coverage numbers are worth pausing on. TTS at 138 languages and 24 dialects — including seven new accent variants across Chinese and English — and ASR at 153 languages puts Alibaba ahead of every Western provider on raw linguistic breadth. OpenAI's speech models handle roughly 60 languages; ElevenLabs, historically strongest in European languages, expanded aggressively through 2025 but does not match 138. For the markets that actually buy Alibaba Cloud — Southeast Asia, the Middle East, Africa, Latin America — that breadth is a distribution strategy disguised as a research result.

### Speech recognition

Qwen-Audio-4-ASR's headline capability is **real-time multi-speaker separation**: the model can listen to several people talking simultaneously and transcribe each speaker's words separately, in real time, across 153 languages. The 42.2% error-rate reduction across 16 languages means the model's worst-case performance — the languages where speech recognition has historically been barely usable — improved more than its best-case performance. That is the kind of improvement that changes what products get built, not just how well existing ones work.

## The Business Model: Voice as a Utility

Alibaba's pricing for Qwen-Audio-4 is designed to make voice economically unremarkable.

Qwen-Audio-4-Live costs RMB 0.18 per minute — about $0.027. For comparison, a human customer-service agent in a Chinese tier-two city costs an employer roughly RMB 0.50–0.80 per minute in fully loaded wages. Even at list price, the model undercuts human labor by a factor of three to four, before accounting for the fact that it speaks 138 languages and never resigns.

Qwen-Audio-4-TTS costs CNY 1.4 per 10,000 characters — approximately $19.70 per million characters. That is essentially flat versus its predecessor (Qwen-Audio-3.1-TTS-Plus ran about $19.31 per million), which tells you something important: Alibaba is not using the quality jump as a price-increase vehicle. It is using it as a volume-capture weapon.

| Cost Item | Qwen-Audio-4 | Comparator |
|-----------|-------------:|------------|
| Live conversation | RMB 0.18/min (~$0.027) | Human agent in tier-2 Chinese city: ~RMB 0.50–0.80/min fully loaded |
| TTS synthesis | CNY 1.4/10K chars (~$19.70/M) | Prior-gen Qwen-Audio-3.1-TTS-Plus: ~$19.31/M |
| Voice cloning | Included in TTS tier | ElevenLabs professional clone: ~$22–99/month subscription + character limits |
| ASR | Metered via API | Whisper API: $0.006/min (~$0.36/hr) historical reference point |

The strategic logic becomes clear when you map the pricing against Alibaba's cloud business. Voice AI at commodity prices drives API call volume; API call volume drives cloud compute consumption; cloud compute consumption — increasingly on Zhenwu silicon — drives margin recovery on the infrastructure layer. Every minute of Qwen-Audio-4-Live dialogue is a minute of inference that Alibaba would prefer to run on its own chips at its own cost structure rather than on Nvidia parts whose China pricing sits under U.S. licensing uncertainty.

The API-only, no-open-weights posture reinforces the flywheel. Unlike Qwen's text models — which Alibaba releases as open weights partly to shape the research community and partly to standardize its formats — Qwen-Audio-4 is a pure cloud service. You cannot download it, fine-tune it locally, or run it on your own hardware. For a capability as dual-use-sensitive as voice cloning, the closed posture also simplifies Alibaba's regulatory exposure under China's deep-synthesis rules, which require labeling of AI-generated audio and consent of the voice being cloned.

## The Competitive Position: A Crowded Field, Sharply Contested

Qwen-Audio-4 does not launch into a vacuum. It launches into the most contested corner of applied AI in China, where ByteDance has spent 2025 and 2026 converting its Seed audio research into Douyin-native voice products, where MiniMax builds speech into its consumer companion apps, where iFlytek — China's original speech-AI champion — still holds dominant share in education and government transcription, and where ElevenLabs remains the default choice for Western creators and developers.

| Provider | Flagship | Strength | Qwen-Audio-4 Threat Level |
|----------|----------|----------|--------------------------:|
| OpenAI | GPT-Live-1.2 (voice mode) | Brand, ChatGPT distribution, English-first quality | High — FDB head-to-head loss is a narrative problem |
| ByteDance | Seed TTS 3.0, SeedDuplex | Preset-voice Elo leader (1,413), Douyin integration | High — leads Qwen on stock voices, trails on cloning |
| ElevenLabs | Eleven v3 family | Creator ecosystem, latency, voice library | Moderate — Qwen undercuts on price, lags on English polish |
| MiniMax | Speech-02 / Hailuo audio | Consumer app integration, emotional range | Moderate — MiniMax distribution is consumer-native |
| iFlytek | Spark speech series | Government/education contracts, on-prem deployment | Low near-term — entrenched in procurement channels Qwen doesn't serve |
| MOSS | TTS (community/institutional) | Open-research preset voices at 1,394 Elo | Niche — strong on one board, limited commercial stack |

Two observations stand out. First, **ByteDance is the real rival**. The preset-voice Elo gap — Seed TTS 3.0 at 1,413 versus Qwen-Audio-4's roughly 1,373 — means that for the most common commercial TTS use case (a brand voice, not a clone), ByteDance still leads. ByteDance's Seed audio family also benefits from a distribution channel no competitor can replicate: Douyin's creator tools. Second, **the U.S. availability gap is a two-edged sword**. American developers cannot access Qwen-Audio-4 through official channels, which protects ElevenLabs' home market — but it also means the global south, where Alibaba Cloud is investing aggressively and where 138-language support matters most, is being contested with essentially no American presence.

The open-source community's reaction has been more ambivalent than the benchmark numbers would suggest. Qwen's text models built enormous goodwill among developers who downloaded, fine-tuned, and deployed them freely. Qwen-Audio-4 offers none of that. Alibaba's own CosyVoice open-source TTS line still exists, but it is now clearly a generation behind the commercial offering. The message to the community is: the frontier is in the cloud, and the cloud is a business.

## The Zhenwu Layer: Where This Story Stops Being About Voice

Strip away the speech-science framing and Qwen-Audio-4's launch is a chip story.

The sentence in Alibaba's announcement is carefully worded: post-training for all three models ran **partly** on the Zhenwu 810. Not mostly. Not entirely. The company disclosed throughput — 4.65 million text tokens and 60 hours of audio per card per hour, with stable convergence — but not share-of-total-compute. Pre-training ran on other hardware. What the 810 handled was the alignment and specialization stage: the phase where a base model becomes a product.

That precision matters, because the temptation in domestic Chinese coverage is to read "trained on our own chip" as "independent of Nvidia." It does not mean that. What it means is more interesting: Alibaba has crossed the threshold from running Zhenwu chips for customer inference to trusting them inside its own flagship model-development pipeline. A company does not put its most launch-critical models on silicon it does not trust. The fact that the post-training converged stably — that the loss curves behaved — is the technical signal. The fact that Alibaba chose to disclose it is the strategic signal.

| Chip | Specs | Status |
|------|-------|--------|
| Zhenwu 810E | 96 GB HBM2e, 700 GB/s inter-chip, ~400 W, PCIe 5.0 x16 | Listed January 29, 2026; in production; ~H20-class per IT Home |
| Zhenwu M890 | 144 GB HBM3, 800 GB/s, ~3× 810E capability | Launched May 20, 2026; 560K cumulative shipments as of April 2026 |
| Zhenwu V900 | 216 GB HBM, 1,200 GB/s, ~3× M890 bandwidth | Unveiled September 22, 2026 (Apsara); mass production Q1 2027 |
| Zhenwu J900 | Next-generation part | Roadmap: Q3 2028 |

The numbers behind the Zhenwu program explain why Alibaba is willing to put its name behind partial-training claims:

| Metric | Figure | Date |
|--------|--------|------|
| Cumulative Zhenwu-family shipments | 560,000 units | April 2026 |
| Customers / industries | 400+ / 20+ | 2026 |
| Annualized revenue | >RMB 10 billion; 60%+ external | 2026 |
| IDC China AI-accelerator ranking (domestic) | Huawei #1 (812K units, 2025); T-Head #2 (265K) | 2025 full year |
| Financial-sector deployment | 100,000+ cards | June 16, 2026 |
| Autonomous-driving deployment | 130,000+ cards, 30+ automakers | Late 2026 |
| T-Head spin-off | HKEX Main Board; A1 filed confidentially | Filed September 11; announced November 10, 2026 |

![Circuit components and development boards — the silicon layer beneath the voice stack](https://images.unsplash.com/photo-1603732551658-5fabbafa84eb?w=800&q=80)

Context sharpens the picture further. Qwen-Audio-4 arrived the same week that U.S.–China export controls escalated to statute-level permanence — the Export Controls Modernization Act took effect January 1 with a 50% volume cap on China chip sales and a statutory Blackwell ban. Huawei's Ascend line leads domestic training silicon; T-Head is the clear No. 2. Every Qwen model that can be partially trained on Zhenwu is a data point in a national argument that China's AI industry can survive American hardware restrictions. Alibaba, as both China's largest cloud provider and the owner of its second-most-important chip designer, is uniquely positioned to make that argument convincingly — or to be most damaged if it fails.

## Future and Risks

The near-term roadmap is visible. T-Head's V900 enters mass production in Q1 2027 with three times the M890's memory bandwidth; if the 810E could handle post-training, the V900 is built to target larger fractions of the training pipeline. Alibaba's December release cadence — Qwen4-35B-A3B on December 4, HappyWan on December 8, HappyShrimp on December 25, and Qwen-Audio-4 plus Qwen-Image-3.5 on December 30 — shows an organization shipping at a pace that suggests internal chip capacity is not the bottleneck. The question is whether the Zhenwu family's software stack, not its hardware, can keep up with what Tongyi Lab's researchers want to build.

The risks are equally legible.

**Vendor-run benchmarks.** Nearly every headline number above comes from Alibaba's own evaluation. Independent replication will take weeks. The FDB and DRAMA-Eval results may hold up — Alibaba's recent models have generally been honest about their capabilities — but the preset-voice Elo gap behind Seed TTS 3.0 is a reminder that "No. 1" is always category-dependent.

**Deepfake exposure.** A voice-cloning model with a 60-point Elo lead is also a fraud engine with a 60-point lead. On the same day Qwen-Audio-4 launched, Chinese state media reported that several major banks had resumed manual verification checks after detecting AI-assisted voice-fraud attempts sophisticated enough to defeat automated systems. China's deep-synthesis regulations require AI-audio labeling and voice-owner consent, but enforcement at API scale — especially for a model supporting 138 languages — is an unsolved problem. One high-profile fraud incident traced to Qwen-Audio-4 clones would trigger exactly the regulatory response Alibaba's cloud business fears.

**Geographic lockout.** The model's unavailability in the United States protects domestic rivals and confines Qwen-Audio-4's commercial ceiling to non-U.S. markets. For a model whose most natural customers — global customer-service platforms, call-center operators, cross-border e-commerce sellers — are disproportionately American-headquartered, that is a real constraint on the TAM.

**Open-weights backlash.** The Qwen community's goodwill was built on downloadable models. Qwen-Audio-4's cloud-only posture is a bet that enterprise voice revenue matters more than community adoption. If a credible open-source voice model — from ByteDance's Seed open releases, or a community effort built on CosyVoice — closes half the quality gap at zero price, Alibaba's moat narrows.

And beneath all of it sits the deepest risk: that the Zhenwu training story is, at this stage, more narrative than scale. One partial post-training run on 810E cards does not constitute independence from Nvidia. It constitutes a beginning. The V900's mass-production ramp in Q1 2027 will be the first real test of whether that beginning becomes a trajectory.

## Social Voices

**@阿里云服务老客户** · 3 hours ago
> 今天凌晨试了Audio-4的语音编程，我说"把登录逻辑改成手机号+验证码"，它一边问我要不要保留第三方登录，一边已经把代码改了。说实话有点震撼。但0.18元一分钟，跑一个8小时的客服班次要86块钱，比三四线城市的人工还是贵。规模效应还没到。

Translation: "Tested Audio-4's voice programming early this morning. I said 'change the login logic to phone-number plus verification code' — while asking whether to keep third-party login, it had already modified the code. Honestly shocked. But at 0.18 yuan a minute, an 8-hour customer-service shift costs 86 yuan, which is still pricier than human labor in tier-3/4 cities. Scale hasn't kicked in yet."

**@ElevenLabsBetaTester** · 5 hours ago
> Everyone's sharing the 1,274 Elo number. What they're not sharing: that's the *cloning* board. On preset voices Qwen is third, behind Seed TTS 3.0 by 40 points and statistically tied with its own previous model. The cloning lead is real and impressive. The "best TTS in the world" framing is not.

**@语音合成研究员Leo** · 8 hours ago
> 1370的Elo、138种语言、24种方言——这些数字背后是TTS从"能用"到"好用"的拐点。但请大家注意一个细节：这次没有开源。Qwen文本模型靠开源建立了生态，语音模型选择了封闭。这个转变说明阿里认为语音的商业价值远大于生态价值。可能是对的，但社区会记住。

Translation: "1,370 Elo, 138 languages, 24 dialects — behind those numbers is the inflection point where TTS goes from 'usable' to 'good.' But note one detail: no open weights this time. Qwen's text models built an ecosystem on open-source; the voice model chose closed. This shift shows Alibaba believes voice's commercial value far exceeds its ecosystem value. Maybe they're right — but the community will remember."

**@安全工程师阿May** · 12 hours ago
> 同一天，多家银行恢复人工核验，因为AI语音诈骗已经能骗过自动风控。然后阿里发布了一个语音克隆Elo领先60分的模型。这两件事放在一起看，我的心情很复杂。技术是中立的，但138种语言的克隆能力，落到黑产手里就是138种语言的诈骗工具。标注和同意机制能不能跟上，是明年最大的问号。

Translation: "On the same day, multiple banks resumed manual verification because AI voice fraud can already defeat automated risk controls. Then Alibaba released a model with a 60-point Elo lead in voice cloning. Seeing these two stories together, I have mixed feelings. Technology is neutral, but 138-language cloning capability in the hands of fraud operations is a 138-language fraud tool. Whether labeling and consent mechanisms can keep up is the biggest question mark for next year."

**@独立开发者Kevin** · 1 day ago
> Migrated my audiobook side-project from ElevenLabs to Qwen-Audio-4-TTS today. 1.4 yuan per 10K characters is roughly 60% cheaper at my volume, and the Mandarin quality is noticeably better than ElevenLabs' attempt at it. The API is standard OpenAI-compatible, so migration took an afternoon. Not looking back for Chinese content. Still using ElevenLabs for English — the emotional range on English voices isn't there yet.

**@芯片产业观察** · 1 day ago
> 11个月前810E上架天猫平头哥官网，11个月后它参与了三个旗舰模型的后训练。这个速度在大芯片行业是罕见的。但冷静看：后训练只是训练的一小段，真正的考验是V900明年量产后能不能承担预训练。如果能，中国AI算力故事就要改写；如果不能，今天的新闻就只是一次成功的公关。

Translation: "Eleven months ago the 810E appeared on T-Head's website; eleven months later it participated in post-training three flagship models. That speed is rare in the chip industry. But stay calm: post-training is just a small slice of training. The real test is whether the V900, in mass production next year, can handle pre-training. If it can, China's AI compute story gets rewritten. If not, today's news was just successful PR."

---

*Sources: Alibaba Qwen-Audio-4 launch announcement via Qwen blog and Aliyun (December 30, 2026); Artificial Analysis Text-to-Speech Leaderboard (December 2026); Artificial Analysis Qwen-Audio-4-TTS capability profile; agentlocker.ai coverage of Zhenwu 810 post-training (December 30, 2026); aiintelreport.com Qwen-Audio-4/Zhenwu 810 release analysis (December 30, 2026); ai-tech-blog Qwen-Audio-4 global rankings report (December 30, 2026); IT Home Zhenwu 810E specifications and H20 comparison (2026); T-Head Zhenwu product pages (810E, M890, V900); IDC China AI Accelerator Tracker 2025 full-year; Alibaba Apsara Conference T-Head announcements (September 22, 2026); T-Head HKEX spinoff disclosures (September–November 2026); Chinese state media reporting on bank manual-verification measures (December 30, 2026); Golem.de and ad-hoc-news.de leaderboard analysis (December 2026).*
