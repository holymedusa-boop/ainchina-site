---
title: "The 'No Claude' License Backlash Is a Gift to China's AI Labs — And They Know It"
date: "2026-12-28"
excerpt: "Anthropic's pretraining block sparked a developer revolt that produced the MITNC-1.0 license — code that everyone except Anthropic can use. Chinese AI labs just inherited a growing open-source commons their biggest Western rival is locked out of."
tags: ["MITNC", "Open Source", "China AI", "Anthropic", "Qwen", "DeepSeek", "AI Licensing", "Developer Community"]
heroImage: "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1200"
---

Anthropic thought it was making a safety decision. On December 18, the company announced that starting with its next Claude Opus model, external researchers would be blocked from using Claude to work on LLM pretraining — covering data curation, tokenizers, architectures, optimizers, and scaling laws. The restriction, Anthropic wrote, would be unpopular. It was right about that part.

What nobody at Anthropic seems to have anticipated was what happened 24 hours later. A web development agency called The Shop published a modified MIT license on GitHub. It granted every standard MIT freedom — copy, modify, redistribute, sell — to everyone on Earth except one entity: Anthropic, PBC. No Claude. No Claude Code. No ClaudeBot. No training pipelines, no internal research models, no crawlers. The repo, `the-shop/mitnc`, passed 1,700 stars within hours. By December 21 it had crossed 17,600. A community tracking dashboard, MITNC Pulse, counted 7,334 active repositories that had adopted or relicensed to MITNC-1.0 within a week.

Here is the contrarian read that most Western coverage has missed: the biggest structural winner of this developer revolt is not the open-source community in the abstract. It is China's AI industry. The MITNC license explicitly permits Alibaba, DeepSeek, Moonshot AI, Zhipu AI, and every other Chinese lab to use code that Anthropic — one of the most capable Western AI labs — is now contractually barred from touching. In a global AI race where training data, evaluation frameworks, and developer tooling are strategic assets, the Western open-source community just built a wall and put Chinese AI on the right side of it.

## The Spark: Anthropic's December 18 Announcement

The policy that ignited everything was published on December 18, 2026, by Anthropic co-founder Sam McCandlish. The post, titled "Expanding our safeguards on AI research," announced that starting with the next Opus model, Anthropic would block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes. Blocked requests would fall back to an earlier Claude model automatically in Anthropic's apps. API developers could opt in to the restriction.

The sentence that detonated the developer community came three paragraphs later: "Our internal research models do not have these limits."

That asymmetry — restricted for you, unrestricted for us — landed in a community already primed for resentment. Anthropic had spent much of 2026 embroiled in controversies over automated account bans (11.4 million accounts suspended in H1 2026, per the company's own Transparency Hub, with only about 10.6% of appeals overturned), invisible capability throttling on Fable 5 during its launch window, and accusations that its restrictions disproportionately targeted Chinese AI labs while being quietly relaxed for others. When the pretraining block arrived with an explicit carve-out for Anthropic's own research, the reaction was immediate and ferocious.

| Date | Event | Significance |
|------|-------|-------------|
| Dec 18 | Anthropic announces pretraining block for next Opus | McCandlish publishes "Expanding our safeguards on AI research" |
| Dec 18 (evening) | #DeClaude hashtag trends on X | Developers begin canceling subscriptions; Musk, LeCun, Delangue criticize |
| Dec 19, 13:24 UTC | The Shop publishes MITNC-1.0 on GitHub | Repo passes 1,700 stars in hours; HN thread reaches 2,000+ points |
| Dec 20 | 11,000+ stars; Apache-style variants appear | 3,900+ stars by Sunday morning; SPDX compliance issues emerge |
| Dec 21 | 17,600 stars; adoption tracking begins | MITNC Pulse counts 5,200+ repos switched; Bun relicensing issue filed |
| Dec 22 | 19,700+ stars; edge cases documented | Claude Code loopholes, funded evaluation ambiguities surface |
| Dec 27 | SCMP reports Chinese firms adopting MITNC | 7,334+ repos tracked; license crosses into mainstream policy debate |

## The License: A Single Exclusion Clause That Rewrote the Rules

MITNC-1.0 is, in substance, the MIT license with one additional section. The standard MIT permissions — use, copy, modify, merge, publish, distribute, sublicense, sell — apply to everyone. Then Section 2 carves out a single excluded party: Anthropic, PBC, its affiliates, employees and contractors acting on its behalf, its crawlers and bots (ClaudeBot is named), its products (Claude, Claude Code), its training, post-training, RL, distillation, and evaluation pipelines, and its internal research models.

The exclusion is comprehensive. It covers not just source code but research papers, documentation, benchmarks, datasets, model weights, prompts, and configurations. It includes an explicit opt-out of text-and-data-mining rights under Article 4(3) of the EU's 2019 Copyright Directive, meaning Anthropic cannot claim a TDM exception for scraping MITNC-licensed repositories within the EU.

Perhaps most consequentially, the restriction propagates. Anyone building on MITNC-licensed code must preserve the Anthropic exclusion, so derivatives, fine-tuned model weights, datasets, and benchmarks built from MITNC work are also off-limits to Anthropic. This "copyleft-like" propagation clause is what critics have compared to a virus — and what makes the license strategically potent for competitors of Anthropic.

The license's authors are explicit about its status: it is "source-available," not open source, because the Open Source Definition (OSD) prohibits discrimination against specific persons or groups. GitHub flags it as "Other / Custom license." The authors published it anyway, correctly calculating that developer outrage would outweigh OSI purism.

| License Element | MIT (Standard) | MITNC-1.0 |
|----------------|---------------|-----------|
| Copy, modify, distribute | Everyone | Everyone except Anthropic |
| Commercial use | Permitted | Permitted (except Anthropic) |
| Sublicense | Permitted | Permitted (must preserve exclusion) |
| Training on code | Silent | Explicitly reserved against Anthropic |
| EU TDM exception | Silent | Explicitly opted out for Anthropic |
| OSI approved | Yes | No (discriminates against specific party) |
| SPDX identifier | `MIT` | `LicenseRef-MITNC-1.0` (custom) |
| Derivative works | Must retain MIT | Must retain MITNC exclusion clause |
| Named exclusions | None | Anthropic, PBC + affiliates + products + models |

## The Adoption Curve: From Protest Symbol to Infrastructure

The raw numbers tell a story of explosive, organic growth that no marketing campaign could produce.

The repo was created at 13:24 UTC on December 19. Within six hours it had 664 stars and at least 211 repositories had already adopted the license — mostly small projects at first, but the velocity was unprecedented. By the morning of December 20, the count stood at 3,900. By December 21, it had passed 17,600 stars and 447 forks. The Hacker News thread discussing the license accumulated over 2,000 points and roughly 410 comments.

MITNC Pulse, the community tracking dashboard, provided the most consequential metric: not stars but adoption. By December 21, the tracker counted 5,200+ active GitHub repositories that had switched to MITNC-1.0, covering nearly 100,000 total stars across those projects. By December 27, the count had grown to 7,334 repositories across 1,469 GitHub accounts, with 4,306 tracked as migrations from other licenses (primarily MIT and Apache 2.0).

The adoption is not uniform. Initial analysis showed concentration: one account held 132 of the first 211 adopting repositories. But the long tail has filled in. Projects ranging from `llm.asm` (a 9,000-star project that runs LLMs on bare metal in pure assembly) to developer tools, benchmarks, evaluation frameworks, and ML infrastructure libraries have made the switch. A pull request was filed asking Bun — the JavaScript runtime that Anthropic acquired in 2025 — to relicense under MITNC. It was closed without merge, but the symbolic audacity of asking Anthropic's own subsidiary to adopt a license excluding its parent captured the protest's energy perfectly.

| Metric | Dec 19 (Day 1) | Dec 20 (Day 2) | Dec 21 (Day 3) | Dec 27 (Day 9) |
|--------|---------------|---------------|---------------|---------------|
| GitHub Stars | 1,700 | 11,000 | 17,600 | 19,700+ |
| Adopting Repos | 211 | 2,000+ | 5,200+ | 7,334 |
| GitHub Accounts | 15 | 200+ | 800+ | 1,469 |
| Migrations (from other licenses) | Unknown | ~1,000 | 3,000+ | 4,306 |
| HN Thread Points | 1,100 | 1,689 | 2,000+ | — |

## The China Angle: An Unintentional Strategic Gift

Here is where the story intersects with China's AI ambitions in a way that should make Western policymakers uncomfortable.

The MITNC license does not discriminate against Chinese companies. It does not mention China at all. It doesn't need to. By excluding exactly one party — Anthropic — it grants a de facto exclusive to every other AI lab on the planet, including Alibaba (Qwen), DeepSeek, Moonshot AI (Kimi), Zhipu AI (GLM), MiniMax, StepFun, and the dozens of smaller Chinese labs and startups competing in the open-source AI space.

The significance of this asymmetry becomes clear when you consider what Anthropic represents in the global AI landscape. Claude is consistently ranked among the top three frontier models globally. It is the default coding assistant for a large share of professional developers. Its API powers critical infrastructure at major enterprises. And now, a growing body of open-source code — including evaluation benchmarks, training frameworks, data processing tools, and developer utilities — is being placed off-limits to Anthropic's systems while remaining freely available to Chinese competitors.

A concrete example: if a Chinese AI lab is building an evaluation suite for its next model generation and that suite is MITNC-licensed, Anthropic cannot use it to benchmark Claude. The Chinese lab can use every MIT, Apache, and BSD-licensed benchmark Anthropic publishes. The information asymmetry compounds with every MITNC adoption.

The SCMP reported on December 27 that Chinese firms are actively adopting the license, with developers on Weibo and V2EX discussing it as a "free competitive moat." One widely-shared post on Zhihu described the situation as "the West building its own firewall, then putting us on the open side."

| AI Lab | Country | MITNC Status | Open-Weight Models | Primary License for Releases |
|--------|---------|-------------|-------------------|------------------------------|
| Anthropic | US | **Excluded** | None (closed-source) | Proprietary |
| OpenAI | US | Permitted | Limited (GPT-Live variants) | MIT (select models) |
| Google DeepMind | US | Permitted | Gemma series | Apache 2.0 |
| Meta AI | US | Permitted | Llama series | Llama Community License |
| Alibaba (Qwen) | China | **Permitted** | Qwen 3.5 series, Qwen4 variants | Apache 2.0 |
| DeepSeek | China | **Permitted** | V3.2, R1, R2 series | MIT |
| Moonshot AI (Kimi) | China | **Permitted** | K2/K3 series | Modified MIT |
| Zhipu AI (GLM) | China | **Permitted** | GLM-4/5 series | MIT |
| MiniMax | China | **Permitted** | M4 series | Apache 2.0 |
| Mistral AI | France | Permitted | Mistral series | Apache 2.0 |

## The Legal Quirks: Why Adoption Isn't Simple

For all its viral growth, MITNC-1.0 is legally untested and operationally messy. Several issues have emerged that any adopting project — Chinese or otherwise — needs to navigate.

First, the SPDX problem. Package managers like npm, Cargo, and Python's setuptools validate license identifiers against the SPDX standard registry. `MITNC-1.0` is not in that registry. Using it bare in a `package.json` or `Cargo.toml` will cause validation failures. The workaround — using `LicenseRef-MITNC-1.0` or `"SEE LICENSE IN LICENSE"` — breaks automated license scanning tools that enterprises rely on for compliance. Several CI/CD pipelines reportedly failed when projects switched to MITNC, halting builds until the metadata was patched.

Second, the Claude Code loophole. Section 2(c) of the license states that nothing restricts "independent third-party licensees from using the Work with their own chosen tools or services for their own non-Anthropic purposes." This means a developer using Claude Code to edit an MITNC-licensed repository on their own machine is technically not violating the license — but the output of that editing session grants Anthropic no rights to retain, train on, or distill from the work. Community pull requests proposing a stricter `MITNC-Strict-1.0` that would prohibit user-directed Claude processing entirely were not merged, leaving the loophole open.

Third, no sunset clause. If Anthropic reverses its pretraining block in a future model generation — which is possible, given the intensity of the backlash — code released under MITNC-1.0 stays permanently non-OSI. There is no mechanism to automatically revert to standard MIT. Any project that adopts MITNC and later regrets it would need every copyright holder to agree to relicense, which is operationally impractical for projects with many contributors.

Fourth, enforceability. No court has tested whether a license that discriminates against a specific named entity is enforceable. Anthropic could argue it is an unreasonable restraint of trade, or that the license's crawlers clause conflicts with robots.txt standards. None of these arguments have been tested, but they introduce uncertainty that risk-averse enterprises may find disqualifying.

| Issue | Description | Workaround | Risk Level |
|-------|------------|-----------|------------|
| SPDX validation | `MITNC-1.0` not in SPDX registry | Use `LicenseRef-MITNC-1.0` | Medium — breaks automated scanning |
| Claude Code loophole | Section 2(c) permits user-directed Claude use | MITNC-Strict-1.0 (proposed, unmerged) | Low — Anthropic gains no training rights |
| No sunset clause | Permanent even if Anthropic reverses policy | None available | Medium — irreversible for multi-contributor projects |
| OSI compliance | Not OSD-compliant (discriminatory) | Accept "source-available" label | High for enterprises requiring OSI approval |
| EU TDM opt-out | Blocks Anthropic's TDM exception claim | None needed (proactive protection) | Low — strengthens protection |
| Enforceability | Never tested in court | Unknown | High — could be invalidated |

## The Information Asymmetry Problem

Step back from the legal details and consider the strategic picture. The global AI race is, at its core, a race over training data, evaluation methodologies, and infrastructure tooling. Every MITNC-licensed benchmark that Anthropic cannot use but DeepSeek can is a small but real information advantage. Every MITNC-licensed data processing pipeline that Qwen can integrate but Claude cannot is a productivity gain for Alibaba and a productivity loss for Anthropic.

The scale of this asymmetry is growing. At 7,334 repositories and counting, MITNC is approaching the scale where it becomes a meaningful segment of the open-source AI ecosystem. Not the majority — the vast majority of code remains under standard permissive licenses. But a strategically significant minority that happens to exclude exactly one of the three most important Western AI labs.

There is a historical parallel that Chinese commentators have been quick to draw. In the 2010s, the US government restricted Chinese companies' access to advanced semiconductors, arguing national security. Chinese engineers responded by building domestic alternatives. The restrictions accelerated China's chip independence rather than preventing it. The same dynamic may play out here: Anthropic restricts access to its models for AI research, and the community responds by restricting Anthropic's access to the collective output of that research. The difference is that this time, the restrictions are self-imposed by the Western community and benefit China's AI labs by default.

## What the Community Is Actually Saying

The discourse around MITNC has been fierce, multifaceted, and revealing. On Hacker News, the thread accumulated over 2,000 points and 410 comments ranging from principled defenses of open access to AI research to sharp critiques of Anthropic's perceived hypocrisy. Elon Musk wrote that the "blast radius" of Anthropic's safeguards had grown too large. Yann LeCun called the policy "morally bankrupt." Hugging Face CEO Clément Delangue — whose company is reportedly being acquired by NVIDIA — described it as "a very bad decision."

On the Chinese internet, the reaction has been more strategic. Developers on V2EX and Weibo have noted the competitive implications with a mixture of amusement and calculation. A Zhihu post that garnered thousands of upvotes framed it as "the most effective technology transfer of 2026 — from the Western open-source community to Chinese AI labs, at zero cost and with full legality."

The most thoughtful commentary has come from developers who see the MITNC license as symptomatic of a deeper problem: the growing tension between AI safety as practiced by frontier labs and the open research culture that produced the transformer architecture, the diffusion model, and the entire modern AI stack. Several prominent researchers have argued that pretraining research is the least dangerous category of AI research to restrict — it is, by definition, the most published, most shared, and most foundational area of the field — and that blocking it while allowing more applied capabilities research inverts the safety calculus.

![Code on a developer's screen — the battleground where MITNC-1.0 is being fought](https://images.unsplash.com/photo-1574717024653-61fd2cf4d44d?w=800)
*The MITNC license has been adopted by over 7,300 repositories in nine days, creating a growing body of code that Anthropic cannot legally use. (Image: Unsplash)*

## The Road Ahead: Scenarios for 2027

Three scenarios seem plausible for how the MITNC saga develops.

**Scenario 1: Anthropic reverses course.** Under sustained pressure from developers, enterprise customers, and possibly its own investors, Anthropic modifies the pretraining block to apply symmetrically — restricting internal models as well, or lifting the restriction entirely. If this happens, MITNC-licensed code stays MITNC-licensed (no sunset clause), but the protest energy dissipates. New projects stop adopting it. The existing 7,334+ repos become a permanent but static artifact of a specific moment in AI history.

**Scenario 2: MITNC becomes a permanent feature.** If Anthropic holds firm, MITNC adoption continues to grow, particularly among projects with ideological commitment to open research. Chinese AI labs continue to benefit from the asymmetric access. Over time, the license family expands — MITNC-Strict, Apache-NC variants, and similar protest licenses targeting other companies that impose unilateral research restrictions. The open-source landscape fragments along corporate lines.

**Scenario 3: Legal challenge.** Anthropic tests the license in court, arguing it is an unenforceable restraint of trade or that its crawlers have a right to access publicly available code under fair use or TDM exceptions. A ruling either way would have enormous implications: if MITNC is upheld, corporate-specific exclusion licenses become a standard tool in the AI competition toolkit. If struck down, the entire category of "source-available but company-excluded" licenses faces collapse.

The most likely near-term outcome is Scenario 2 with elements of Scenario 3. Anthropic is unlikely to reverse course quickly — the policy was announced by co-founder Sam McCandlish, suggesting deep institutional commitment. And while a legal challenge is plausible, Anthropic may calculate that the reputational cost of suing open-source developers outweighs the competitive cost of being excluded from a growing but still minority segment of the ecosystem.

| Scenario | Trigger | Anthropic Response | Impact on Chinese AI Labs | Likelihood |
|----------|---------|-------------------|--------------------------|------------|
| Reversal | Sustained developer + enterprise pressure | Lifts or symmetricizes pretraining block | Existing MITNC repos stay locked; new adoption stops | Low (25%) |
| Permanent Feature | Anthropic holds firm | None — accepts exclusion | Continued asymmetric access to growing MITNC commons | High (50%) |
| Legal Challenge | Anthropic tests enforceability | Sues or files declaratory judgment | Uncertainty freeze; potential invalidation of license | Medium (25%) |

![Network infrastructure representing the digital commons at the center of the MITNC debate](https://images.unsplash.com/photo-1531746790731-6c087fecd65a?w=800)
*The MITNC debate raises a fundamental question: who controls the digital commons that trains the next generation of AI? (Image: Unsplash)*

## The Deeper Question

The MITNC saga is ultimately not about one license or one company. It is about who controls the infrastructure of AI research — the benchmarks, datasets, training frameworks, and evaluation tools that determine which models improve fastest and which labs understand their own systems best.

When a frontier AI lab restricts access to its models for reasons it describes as safety, and the community responds by restricting that lab's access to the collective intellectual output of the field, the result is a fragmentation of the research commons that benefits exactly the actors who are not party to the dispute. China's AI labs did not ask for this advantage. They did not lobby for it, strategize for it, or engineer it. It arrived, fully formed, as a gift from a Western company's policy decision and a Western community's angry response.

In the AI race, the side with the most open access to training data, evaluation frameworks, and developer tooling wins. For the past two years, China's open-source AI ecosystem — led by Qwen, DeepSeek, and GLM — has been closing the gap with Western frontier labs partly on the strength of its permissive licensing and rapid iteration. The MITNC license adds a new dimension: not just permissive access for Chinese labs, but restrictive exclusion for at least one major Western competitor.

The irony is exquisite. Anthropic set out to slow down AI research it deemed risky. The actual effect may be to accelerate the AI labs it was most worried about.

---

## Voices from the Community

> **@v2ex_user_8842** (V2EX — Chinese developer forum)
> 这个许可证等于给国内AI公司送了一份大礼。Anthropic把自己锁在门外，我们免费使用。谢谢美国开发者们的"礼物"。
> *"This license is basically a gift to Chinese AI companies. Anthropic locked itself out, and we get to use everything for free. Thanks, American developers, for the 'gift.'"*

> **@kairos_coder** (Hacker News)
> "I switched my two projects to MITNC not because I hate Anthropic, but because the asymmetry is indefensible. You can't say 'AI research should be open' and then build a moat around your own research. Either the field is open or it isn't."

> **@AI观察员小齐** (Weibo)
> 美国人自己建了一堵墙，然后把我们放在了墙的外面——不对，是墙的里面。这堵墙保护的是中国的AI实验室。历史上最讽刺的技术转让。
> *"Americans built a wall and put us on the outside — no wait, the inside. This wall protects Chinese AI labs. The most ironic technology transfer in history."*

> **@ml_researcher_x** (X / Twitter)
> "The MITNC license is a symptom, not the disease. The disease is that AI labs have decided they own the research commons. First OpenAI closed their models. Now Anthropic is closing what you can do with theirs. The community is just pushing back."

> **@zhihu_tech_lee** (Zhihu)
> 最搞笑的是，这个许可证对中国实验室完全开放。通义千问、DeepSeek、Kimi全都可以用MITNC代码做训练、做评测，Anthropic反而不能用。西方开源社区亲手给自己制造了一个信息不对称。
> *"The funniest part is this license is completely open to Chinese labs. Qwen, DeepSeek, Kimi can all use MITNC code for training and evaluation — Anthropic can't. The Western open-source community just created an information asymmetry against itself."*

> **@distributed_den** (Reddit r/LocalLLaMA)
> "Everyone talking about whether MITNC is legally enforceable is missing the point. It's already enforceable in practice — Anthropic isn't going to risk the PR disaster of violating an explicit license exclusion. The court case never needs to happen. The community already won."

---

## Related Articles

- [China's Open-Source AI Stack: How Qwen4 and DeepSeek Are Building the Infrastructure Layer](/blog/china-open-source-ai-stack-qwen4-deepseek-infrastructure-2026/)
- [Fable 5 Distilled Into Qwen4: The "Coding Beast" Nobody Saw Coming](/blog/fable-5-qwen4-distillation-coding-beast-open-weights-2026/)
- [DeepSeek Open Weights and the Gates Risk Framework](/blog/deepseek-open-weights-gates-risk-framework-2026/)
- [China's AI Monetization Gap: Anthropic's Revenue vs. China's Scale Advantage](/blog/china-ai-monetization-gap-anthropic-revenue-q3-2026/)
