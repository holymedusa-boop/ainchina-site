---
title: "The SVG Gambit: How China's AI Labs Are Betting That Code Beats Pixels"
date: "2026-12-11"
author: "AIinChina"
meta_title: "Qwen-SVG vs Baidu Unlimited-SVG: China's Vector AI Race"
description: "Alibaba's Qwen-SVG and Baidu's Unlimited-SVG are racing to make AI output pure SVG code. We break down the tech, the release gap, and what it means."
image: "https://images.unsplash.com/photo-1611162617474-5b21e879e113?w=1200&q=80"
tags: ["China AI", "Qwen-SVG", "Baidu", "SVG", "Vector Graphics", "Code Generation", "Alibaba", "Multimodal AI", "Open Source"]
---

The GitHub notification arrived at 3:47 PM Beijing time on December 10, 2026. A developer in Hangzhou — let's call her Lin — had been watching the repository since a cryptic teaser appeared on the Qwen team's X account the previous evening. She clicked through, expecting the usual drill: model weights on Hugging Face, an inference script, maybe a Gradio demo.

Instead, she found three files. A 23-page technical report. A README in English. Another in Chinese. That was it.

No weights. No code. No license. The repository for Qwen-SVG — Alibaba's audacious bid to unify image, video, text, and audio generation into a single format — contained, on launch day, nothing you could actually run. And yet within hours, the project was trending on Hacker News with 66 points and a heated comment thread, Chinese tech Twitter was alight with screenshots of animated Doraemon scenes encoded in markup, and researchers from London to Berkeley were downloading the paper.

Ten days earlier, Baidu had done the opposite. On December 1, its ERNIE multimodal team quietly dropped Unlimited-SVG onto Hugging Face with full MIT-licensed weights, inference code, and a live demo — a compact 3-billion-parameter mixture-of-experts model that redraws raster images as structured, editable SVG. No fanfare. No teaser campaign. Just code you could download and run.

Two Chinese tech giants. Two radically different release strategies. One converging bet: that the future of AI-generated media is not pixels and waveforms rendered in opaque latent space, but readable, editable, version-controllable code. Whether that bet pays off could reshape how a generation of creators, developers, and AI agents produce visual and auditory content.

---

## What Qwen-SVG Actually Does

The premise behind Qwen-SVG is deceptively simple. Today's multimodal AI systems — diffusion models for images, autoregressive transformers for video, codec-based architectures for audio — all convert media into numerical latent representations that humans cannot read, inspect, or directly modify. You prompt a model, it generates something, and if you want to change a single detail, you regenerate and hope.

Qwen-SVG asks: what if the output were code instead?

Specifically, what if a single AI model could write Scalable Vector Graphics — the XML-based format that has powered web icons, logos, and illustrations since 2001 — so that every element of a scene, from shapes to motion to sound, existed as named, editable, human-readable elements in one file?

The technical report, authored by eight researchers from Alibaba's Qwen-Image team (Zekai Zhang, Yanran Zhang, Shengming Yin, Kun Yan, Xiao Xu, Dayiheng Liu, Bo Zheng, and Chenfei Wu), defines four "code forms" that together can describe an entire multimedia experience:

| Code Form | What It Holds | Primary SVG Elements |
|-----------|---------------|---------------------|
| CodeImage | Shapes, lighting, materials | `path`, `linearGradient`, `g` groups |
| CodeVideo | Motion over time | `animateTransform`, CSS keyframes |
| CodeLanguage | Typeset or calligraphic text | `text`, traced letter paths |
| CodeAudio | Speech, sound effects, music | `cosine`, `band` elements |

The README is direct about the motivation: pixels and waveforms are usually mapped into latent spaces that stay implicit and hard to read. Qwen-SVG writes them as explicit code that people can read, edit, and run.

In practice, this means a single SVG file could contain a drawing, its animation, its subtitles, and its voiceover — all as text elements that any developer could open, understand, and modify with a text editor. Change one control point and a curve moves. Change one gradient stop and the lighting shifts. Change one subtitle element and the text updates everywhere it appears.

The examples in the report border on whimsical. A photograph of lilacs and a teacup, translated into layered paths and gradients with opacity creating the glass's translucent look. An animated Doraemon tea scene where one file holds the drawing, the cup-lifting animation, the subtitles, and the voice. An English poem — Emily Dickinson's "Hope is the thing with feathers" — with each line as its own text element. A Chinese poem, Meng Haoran's "Spring Dawn," rendered in vertical calligraphy with every character in its own group and strokes traced in writing order.

![Lines of code on a screen representing SVG generation as a new AI paradigm](https://images.unsplash.com/photo-1574717024653-61fd2cf4d44d?w=800&q=80)
*Qwen-SVG's central bet: that readable, editable code can replace opaque latent representations for AI-generated media. (Image: Unsplash)*

## The Audio Trick Nobody Saw Coming

If the image and video capabilities sound like an incremental extension of existing vector-generation work — Recraft V4.1 and GPT Image 2.6 can already produce SVG from prompts, and general coding models can write SVG by hand — the audio component is something genuinely new.

CodeAudio, as the Qwen team calls it, encodes sound using a modified discrete cosine transform (C-DCT), the same mathematical family that underpins MP3 and AAC compression. The system cuts audio into short overlapping windows and stores a small number of quantized cosine coefficients per window as XML elements. A `<band>` element describes low-level background noise. A tiny JavaScript decoder — shipped alongside the SVG — synthesizes each window and adds the overlaps back together when the file is opened in a browser.

The published speech example reveals the compactness:

| Parameter | Value |
|-----------|-------|
| Sample rate | 16 kHz |
| Window length | 64 ms |
| Hop between windows | 32 ms |
| Example file size | 107 lines of SVG code |
| Audio samples reconstructed | 73,168 |
| Approximate duration | 4.6 seconds |

One line in the README reads `<cosine at="9.536s" gainOffsetDb="-20" bins="50:-9" />` — a window 20 decibels quieter than its surrounding block, with one frequency bin set to minus nine. That is sound you could, in principle, edit with a text editor. Adjust a gain value and the volume changes. Remove a cosine element and a frequency disappears.

No previous SVG-based AI system has attempted to embed audio. The format's original designers never intended it. Whether the approach scales — minutes of music would produce enormous files — remains an open question. But as a proof of concept, it reframes what "multimodal" generation could mean when the output medium itself is the unifying layer.

## Nine Tasks, One Formulation

The report's most ambitious claim is architectural. Rather than training separate models for image generation, video synthesis, text rendering, and audio production, Qwen-SVG frames every task as the same problem: write the code.

| # | Task | Input → Output | Code Form(s) |
|---|------|----------------|--------------|
| 1 | Text to typeset text | Prompt → rendered text | CodeLanguage |
| 2 | Text to image | Prompt → static image | CodeImage |
| 3 | Image to image-as-code | Raster image → SVG | CodeImage |
| 4 | Text to video | Prompt → animated scene | CodeVideo + CodeImage |
| 5 | Image to video | Static image → animation | CodeVideo + CodeImage |
| 6 | Video to video-as-code | Video clip → coded scene | All visual forms |
| 7 | Text to audio | Prompt → speech/SFX/music | CodeAudio |
| 8 | Text to video with audio | Prompt → scene + soundtrack | All four forms |
| 9 | Image to video with audio | Image → animated scene + sound | All four forms |

In the report's own words: "Across nine tasks, we demonstrate how a common code-generation formulation supports unified multimodal generation."

This is significant because it points toward a fundamentally different paradigm than the current industry standard, where multimodal output requires stitching together separate specialized models — one for images, one for speech, one for video — with a language model coordinating the handoffs. Each transition between models passes through latent representations that no human can inspect. When the final output has a wrong color, a mistimed subtitle, or a flat voice, there is no single place to fix it.

A unified code format eliminates the handoffs. If the picture, timing, subtitles, and sound are all elements in one file, an edit in one place propagates everywhere. The Qwen team explicitly links this to agentic AI: code can be run, tested, and revised by an AI agent in a loop. Pixels cannot.

## What's Missing From the Release

Here is where Lin's GitHub experience becomes instructive. The gap between announcement and deliverability is stark:

| Item | Status (December 10, 2026) |
|------|---------------------------|
| Technical report (23 pages) | ✅ Published |
| README (English + Chinese) | ✅ Published |
| Example SVG/PNG/MP4 files | ✅ Linked from README |
| Model weights | ❌ Not released |
| Inference code | ❌ Not released |
| License file | ❌ Not present |
| Model size | ❌ Not disclosed |
| Training data details | ❌ Not disclosed |
| Benchmark scores | ❌ None reported |

The repository itself was created on December 8 — two days before the announcement — and initially contained only those three files. No license means that, legally, no one can build on the work commercially even if weights arrive. No benchmarks mean there is no way to compare output quality against existing tools. No model size or training data disclosure means the research community cannot assess reproducibility.

Alibaba is characteristically candid about the limitations. The README states: "The expressive limits of SVG mean that Qwen-SVG cannot yet capture the full complexity of the real world; it is an initial exploration." The announcement post on X ends with the same sentiment: "Qwen-SVG is just a starting point."

This is a research disclosure, not a product launch. And in the current Chinese AI landscape — where DeepSeek conditioned the world to expect fully open-weight releases alongside every paper — the absence of runnable code is notable. The community noticeboard is already filling with "waiting for weights" comments, a phenomenon that would have been unthinkable for a Qwen release even six months ago.

## The Rival That Got There First

Ten days before Qwen-SVG's announcement, on December 1, 2026, Baidu's ERNIE multimodal team released Unlimited-SVG on Hugging Face. The contrast in approach could hardly be sharper.

Unlimited-SVG is, at its core, an OCR model that draws. Built on DeepSeek-OCR's architecture — Baidu explicitly credits DeepSeek's work in its acknowledgments — the model takes a raster image and redraws it as structured, editable SVG code. It compresses a 2,048×2,048 pixel image into just 1,024 vision tokens using its DeepEncoder component, then deploys a sparse mixture-of-experts decoder with only ~500 million active parameters per token to generate SVG outputs exceeding 10,000 tokens.

The total parameter count is approximately 3 billion, with weights available in bfloat16 at roughly 6.7 GB — small enough to run on a single consumer GPU with 12 GB of VRAM. The license is MIT, permitting unrestricted commercial use. Weights, inference code, and a Hugging Face demo space are all publicly available.

| Attribute | Alibaba Qwen-SVG | Baidu Unlimited-SVG |
|-----------|-----------------|---------------------|
| Release date | December 10, 2026 | December 1, 2026 |
| Team | Qwen-Image (Alibaba) | ERNIE Multimodal (Baidu) |
| Primary function | Text-to-everything (image, video, audio) | Image-to-SVG conversion |
| Architecture | Not disclosed | 3B MoE (~0.5B active), DeepEncoder |
| SVG output length | Not disclosed | >10,000 tokens supported |
| Input compression | Not disclosed | 2048×2048 → 1,024 vision tokens |
| Model weights | Not released | ✅ MIT-licensed, Hugging Face |
| Inference code | Not released | ✅ Available |
| Audio support | ✅ CodeAudio (C-DCT coefficients) | ❌ None |
| Animation support | ✅ animateTransform / CSS keyframes | ❌ Static vectors |
| Benchmark scores | None reported | None reported |
| Weight file size | Unknown | ~6.7 GB (BF16) |
| Hardware | Unknown | Single 12GB+ GPU |

The differences crystallize a strategic divergence. Baidu shipped a working, lightweight, permissively licensed tool that solves a specific, valuable problem: converting existing images into editable vectors. It does one thing, runs locally, and gives everything away. Qwen published an ambitious research vision spanning four media types with no way to test it — but with a scope that, if realized, would eliminate the need for separate image, video, and audio models entirely.

By December 6, Unlimited-SVG had accumulated approximately 2,400 likes on Hugging Face, placing it among the platform's top-trending models. Developers have already begun integrating it into design workflows and testing it on everything from flat icons to dense UI screenshots. Meanwhile, Qwen-SVG's repository has become a watching brief — bookmarked by thousands, runnable by no one.

## Code vs. Pixels: Why This Matters

Strip away the corporate rivalry and a deeper question emerges: why would anyone want AI-generated media as code in the first place?

The answer rests on structural advantages that code has over raster and latent outputs:

| Property | SVG Code Output | Pixel/Latent Output |
|----------|----------------|---------------------|
| Editability | Change one element, targeted result | Regenerate entire output and hope |
| Resolution | Scales infinitely without loss | Fixed resolution, upscaling degrades |
| Version control | Diffs, merges, code review | Binary blobs, no granular diffing |
| Agent compatibility | Parsed, validated, modified by AI agents | Opaque to programmatic manipulation |
| Renderer | Any web browser (universal) | Specialized decoders required |
| File size | Compact for simple/medium graphics | Consistent but large at high fidelity |

For designers and motion graphics professionals, editability is transformative. Professional creative tools have worked with editable layers for decades — the ability to click an element and change it is not a luxury but the baseline expectation for production work. Current AI image tools treat output as final; SVG-based generation could treat output as a starting point.

For front-end developers, the implications are equally concrete. A generated SVG can live in a Git repository, be reviewed in a pull request, be optimized by build tools, and render natively in a browser without any decoder. An AI agent that writes SVG as part of a web application can validate its own output, test it in a headless browser, and iterate — a workflow that is impossible with raster images.

And for the broader AI research community, the unified code formulation points toward a future where "multimodal" does not mean gluing together specialists but training a single model to speak one language across media types. That language being code — something AI models are already extraordinarily good at producing — is the intuitive leap that makes Qwen-SVG's vision compelling even in its current embryonic state.

## The Limits Nobody's Talking About

Honesty requires noting that the SVG approach carries real constraints that no amount of architectural elegance eliminates.

**Expressiveness.** SVG paths approximate shapes. A photograph contains millions of subtle tonal gradations that would each require a path element or gradient definition. The lilac-and-teacup example in the Qwen-SVG report is beautiful — and visibly stylized, not photorealistic. For high-fidelity photographic output, diffusion models remain unchallenged.

**File size.** Every SVG element is text. A simple icon might be 50 lines. But a complex scene with hundreds of objects, layered animations, and minutes of cosine-encoded audio would balloon to megabytes — potentially larger than an equivalent MP4. The 4.6-second speech example at 107 lines extrapolates to roughly 1,400 lines per minute of audio alone, and that is without any visual content.

**Playback support.** SVG animation and JavaScript audio decoders work in browsers. But design tools that import SVG — Figma, Sketch, Adobe products — often ignore or strip animation elements and block script execution as a security measure. A Qwen-SVG file opened outside a browser may render as a static image with audio data embedded invisibly.

**Benchmark opacity.** Neither Alibaba nor Baidu has published quantitative benchmarks comparing SVG outputs against established baselines. Baidu's README claims real-time generation of complex graphics, but independent verification is absent. For Qwen-SVG, there are no numbers at all. The gap between compelling demos and reliable production quality is exactly where AI products go to die — or thrive.

![Server hardware representing the deployment gap between research papers and runnable AI models](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=800&q=80)
*The deployment gap: Baidu's Unlimited-SVG runs on a single consumer GPU today, while Qwen-SVG exists only as a paper and a promise. (Image: Unsplash)*

## What Comes Next

The SVG race is young — barely ten days old at the time of writing — but several milestones will determine whether code-native media generation becomes a viable paradigm or a research curiosity:

| Milestone | What to Watch | Timeline Signal |
|-----------|---------------|-----------------|
| Qwen-SVG weights | Model size, license terms, quality benchmarks | Weeks to months |
| Baidu technical report | Quantitative fidelity metrics for Unlimited-SVG | Baidu says report is coming |
| Benchmark emergence | Standardized SVG quality comparisons | Community-driven, likely Q1 2027 |
| Tooling integration | Figma/Adobe support for AI-generated SVG | Depends on demand signals |
| Agent workflows | Coding agents autonomously generating SVG assets | Already emerging with general models |
| Audio scaling | C-DCT encoding beyond short speech clips | Research-dependent |

The most important near-term signal is whether Alibaba follows its own Qwen4-35B-A3B precedent from December 4 — when the first open-weight Qwen4 model appeared on Hugging Face under Apache 2.0 within days of announcement — or whether Qwen-SVG remains paper-only for an extended period. Qwen's brand equity in open-source circles has been built on shipping weights, not just papers. Prolonged silence would represent a break from that pattern and a quiet admission that the unified code formulation needs more incubation.

On the Baidu side, the promised technical report will be the first real test of whether Unlimited-SVG's MIT-licensed release reflects genuine capability or a strategically timed open-source maneuver designed to claim territory before Alibaba's more ambitious vision matures.

And on the industry level, watch whether Western labs engage directly. Recraft's V4.1 already produces SVG output as its primary mode, and GPT Image 2.6 returned SVG for 9 of 48 prompts in independent testing — evidence that the format is gaining traction beyond China's labs. But no Western lab has attempted the unified multimodal scope that Qwen-SVG proposes. The first lab to combine Baidu's shipping discipline with Qwen's architectural ambition will own this space.

The race is not just between Alibaba and Baidu. It is between two philosophies of what AI-generated media should be: opaque, high-fidelity output that you consume, or transparent, editable code that you own. China's labs are running hard in the second lane — one shipping the tool, the other drawing the map.

---

## Social Voices

The announcement generated immediate reactions across Chinese and international tech communities:

> **@aisupernova** (Twitter/X, AI researcher): "Qwen-SVG is the most interesting AI research direction I've seen all year. A unified code representation for ALL media types? If this works at scale, it changes the entire multimodal stack. But... no weights?? Come on Alibaba."
>
> "Qwen-SVG 是我今年见过的最有意思的 AI 研究方向。如果这能规模化，整个多模态技术栈都要改写。但没权重？阿里快点啊。"

> **知乎用户 @图形学老陈** (Zhihu, computer graphics veteran): "SVG 表达照片级内容确实有限制，但在图标、插画、UI 设计这些场景里，可编辑性比逼真度重要得多。这个方向选得很准。"
>
> *"SVG has real limits for photorealistic content, but for icons, illustrations, and UI design, editability matters far more than fidelity. This direction is precisely targeted."*

> **小红书 @AI工具测评姬** (Xiaohongshu, AI tool reviewer): "实测了百度的 Unlimited-SVG，效果惊艳！UI 截图转矢量图几乎完美。已经跑在本地了，推荐。阿里的还没开源，只能看 PPT 😂"
>
> *"Tested Baidu's Unlimited-SVG — genuinely stunning! UI screenshots to vector graphics are nearly perfect. Already running locally. Recommended. Alibaba's isn't open-sourced yet, we can only look at slides 😂"*

> **GitHub @vector-enthusiast** (GitHub, Qwen-SVG repository discussion): "The C-DCT audio encoding is genuinely novel — nobody has put audio in SVG before. But without weights or benchmarks, this is a beautifully illustrated hypothesis, not a tool. Waiting for the real release."
>
> *"C-DCT 音频编码确实很新颖，以前没人把音频放进 SVG。但没有权重和基准测试，这只是一个配图精美的假设，不是工具。等真正的发布。"*

> **微博 @量子位** (Weibo, AI media account): "十天之内，阿里和百度先后押注 SVG 代码生成。一个是全能型选手，一个是专精型选手。中国 AI 的竞争已经从'谁的模型大'进化到'谁的路线对'。"
>
> *"Within ten days, Alibaba and Baidu both bet on SVG code generation. One is the all-rounder, the other the specialist. China's AI competition has evolved from 'whose model is bigger' to 'whose approach is right.'"*

> **豆瓣 @代码诗人** (Douban, frontend developer): "作为前端，我太想要这个了。AI 生成的 SVG 直接进 Git，代码审查、版本控制、增量修改全都顺理成章。这比生成一张 PNG 然后祈祷要好太多了。"
>
> *"As a frontend developer, I want this so badly. AI-generated SVG goes straight into Git — code review, version control, incremental editing all work naturally. This is infinitely better than generating a PNG and praying."*

---

*Related reading: [DeepSeek's $250 Billion STAR Market IPO Gambit](/blog/deepseek-250-billion-shanghai-star-ipo-2026/) · [Alibaba Qwen4-35B-A3B: The Open-Weights Paradox](/blog/alibaba-qwen4-35b-a3b-open-weights-paradox-2026/) · [Amazon Ergo and the US Open-Weights Catch-Up](/blog/amazon-ergo-us-catches-up-china-open-weights-2026/) · [China's Robot Export Controls](/blog/china-robot-export-controls-announcement-63-2026/)*
