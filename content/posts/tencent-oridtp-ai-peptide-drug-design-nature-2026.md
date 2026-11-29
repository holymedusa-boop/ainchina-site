---
title: "Inside ORIDTP: The AI Platform That Designed Obesity and Cancer Peptides in a Shenzhen Lab"
description: "Tencent's AI for Life Sciences Lab published a Nature paper on ORIDTP, a system that designs dual-target therapeutic peptides. The lead obesity candidate outperformed semaglutide at one-tenth the molar dose in mice. Here is what the platform does, how it works, and what it means for the $79 billion GLP-1 market."
date: "2026-11-29"
author: "AIinChina"
meta_title: "ORIDTP: Tencent's AI Designs Dual-Target Peptides Published in Nature"
meta_description: "Tencent's AI for Life Sciences Lab published ORIDTP in Nature on November 25, 2026. The platform designs peptides hitting two drug targets at once — with obesity and cancer results that outperformed existing benchmarks in preclinical models."
keywords:
  - ORIDTP
  - Tencent AI drug discovery
  - dual-target peptide design
  - GLP-1 glucagon co-agonist
  - AI drug discovery China
  - Nature peptide design
  - PD-1 CTLA-4 inhibitor
  - Tencent AI for Life Sciences
  - obesity drug AI
  - AI peptide therapeutics
image: "https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?w=1200&q=80"
---

On November 25, 2026, a team of researchers at Tencent's AI for Life Sciences Lab in Shenzhen did something that most AI drug discovery programs have yet to accomplish: they published a **Nature** paper with wet-lab validation of AI-designed therapeutic candidates. The system is called **ORIDTP**, and it designs peptides — short chains of amino acids — that engage two biological targets simultaneously with high potency.

The headline numbers are difficult to ignore. In diet-induced obese mice, the platform's lead metabolic peptide produced more weight loss than semaglutide — the active ingredient in Ozempic and Wegovy — at **one-tenth the molar dose**. In a separate zero-shot test on cancer immunotherapy targets, the lead checkpoint inhibitor peptide reduced tumor volume by **94.2%**. The code is open-sourced on GitHub under an MIT license.

These are preclinical results in mouse models. No human trials have been announced. But the publication places a corporate Chinese AI lab in the pages of the world's most selective scientific journal with experimentally validated drug candidates — in the same therapeutic class as the most commercially valuable drug franchise on the planet.

---

## From tFold to ORIDTP: Tencent's Quiet Build in Life Sciences

Tencent is not the first name that comes to mind when people think about AI drug discovery. That space is dominated by specialist companies like Insilico Medicine, Flagship-backed Generate:Biomedicines, and Alphabet's DeepMind, whose AlphaFold made protein structure prediction a household concept in scientific circles. Tencent is the company behind WeChat, Honor of Kings, and a cloud business that has been spending heavily on AI infrastructure.

But the Shenzhen-based conglomerate has been building its life sciences AI capability for years, largely below the radar of mainstream AI coverage.

The lab's first major public milestone came with **tFold**, a protein structure prediction system that maintained weekly champion status on the CAMEO benchmarking platform from June 2020, outperforming industry methods by more than 6% in general cases and 12% in hard cases. While tFold never achieved AlphaFold2's level of public attention, it established Tencent's credibility in the computational biology community.

Since then, the AI for Life Sciences Lab has released a steady stream of models, each targeting a different layer of the drug discovery stack:

| Model | Release Date | Function |
|---|---|---|
| tFold | 2020 | Protein structure prediction; CAMEO weekly champion from June 2020 |
| tFold-Ab | 2022 | Antibody and nanobody structure prediction without homolog search |
| tFold-TCR | Feb 2025 | MSA-free TCR-peptide-MHC complex structure prediction |
| CD-GPT | Jun 2024 | Biological foundation model spanning DNA, RNA, and protein sequences |
| IgGM | Sep 2025 | Generative antibody/nanobody design co-designing CDR sequences and structures |
| IgGM2 | Jul 2026 | All-atom foundation model for immune-receptor design (with SJTU, Zhejiang Univ.) |
| UniPert-G2CP | Feb 2025 | Perturbation model embedding CRISPR targets and small molecules in one space |
| H2O | Apr 2026 | Pathology foundation model inferring spatial omics from H&E slides (with Fudan, USTC) |
| AResKGLM | Sep 2026 | Graph-grounded language model for antimicrobial resistance reasoning |
| ORI / ORIDTP | 2025–2026 | Peptide and protein design with experimental feedback loops |

This portfolio matters because ORIDTP did not emerge from a vacuum. It represents the convergence of capabilities Tencent has been building across protein structure prediction, generative sequence design, and affinity prediction — combined with something most AI labs lack: access to wet-lab validation infrastructure that can test whether a designed molecule actually binds its target and produces a biological effect.

![Tencent AI for Life Sciences Lab has released a portfolio of models spanning protein structure prediction, generative antibody design, and peptide therapeutics](https://images.unsplash.com/photo-1531746790731-6c087fecd65a?w=800&q=80)

The ORIDTP paper itself reflects this institutional depth. First author Tianxu Lv and corresponding author Bing He are both at Tencent's AI for Life Sciences Lab, but co-authors span Shenzhen University of Advanced Technology, Chengdu University of Traditional Chinese Medicine, Xiangya Hospital, Guangzhou Medical University, hospitals in Xi'an, and Monash University in Australia. This is not a pure computational exercise — the collaborator list includes the clinical and experimental partners needed to validate designed peptides in animal models.

---

## How ORIDTP Works: Three Models, One Pipeline

The name ORIDTP refers to the overall platform; the technical machinery sits in a GitHub repository under Tencent's AI4S organization, specifically in the `projects/oridtp` directory. The system consists of three integrated components, each addressing a different stage of the peptide design workflow:

| Component | Function | Technical Approach |
|---|---|---|
| **PepDif** | Peptide sequence generation | Conditional diffusion model (~87M parameters) with self-distillation; generates diverse peptide sequences conditioned on receptor structures |
| **PepDRL** | Dual-target optimization | Reinforcement learning that optimizes peptide sequences against two receptor targets simultaneously, guided by predicted binding affinity |
| **PepDAF** | Affinity prediction | Predicts protein-peptide binding affinity using receptor structural features, ESM embeddings, and interface geometry |

The workflow follows a logical progression. PepDif generates candidate peptide sequences conditioned on the target receptor's structure. PepDRL then takes promising candidates and optimizes them through iterative mutation and selection against both targets at once — the step that distinguishes ORIDTP from conventional single-target peptide design. PepDAF scores the resulting sequences for binding affinity, providing the feedback signal that closes the loop.

The dual-target optimization is where the platform earns its name and its scientific contribution. Designing a peptide that binds one receptor with high affinity is already difficult. Designing one that binds **two different receptors simultaneously** — with enough potency at each to produce a therapeutic effect — has historically been a low-yield endeavor. The ORIDTP approach first transfers what the model has learned about each target individually (single-target knowledge transfer) and then applies reinforcement learning against both targets together (dual-target reinforcement). The authors describe this as the key architectural innovation that separates their results from prior attempts at multi-target peptide design.

The platform's software requirements are modest by modern AI standards: a standard Linux machine with an NVIDIA GPU (the demo used Tesla P40, V100, or A100), 40GB of RAM, and Python 3.10. Model weights are hosted on Zenodo. For researchers who want to reproduce or extend the published results, the barrier to entry is low.

---

## The Metabolic Results: Challenging Semaglutide at One-Tenth the Dose

The first application reported in the Nature paper targets the metabolic disease market — specifically, the GLP-1 receptor (GLP-1R) and glucagon receptor (GCGR) pair. This is the same biological pathway that underlies the GLP-1 drug class dominating pharmaceutical sales in 2026.

Dual agonism of GLP-1R and GCGR is a known therapeutic strategy. Activating GLP-1R suppresses appetite and improves glycemic control; activating GCGR increases energy expenditure. The combination is designed to produce greater weight loss than GLP-1 activation alone. Eli Lilly's tirzepatide (Mounjaro, Zepbound) already uses a related multi-agonist approach, targeting GIP and GLP-1 receptors, and is projected to generate more than $45 billion in 2026 sales. Innovent Biologics, a Chinese biopharma company, has mazdutide — a GLP-1R/GCGR dual agonist — in development.

ORIDTP's results in this well-validated target class are striking:

| Result | Detail |
|---|---|
| **Peptides designed** | Co-agonists for GLP-1R and GCGR using dual-target reinforcement |
| **Bioactivity benchmark** | 6 designed peptides surpassed the strongest natural binders of each receptor in bioactivity |
| **Lead candidate** | GA-Dual.R5.S3 |
| **Dose comparison** | 1.5 nmol/kg (GA-Dual.R5.S3) vs 15 nmol/kg semaglutide or mazdutide, every other day for 21 days |
| **Obesity model result** | Greater weight loss than semaglutide at the 10x higher dose in diet-induced obese mice |
| **Diabetes model result** | Pronounced antidiabetic effects in db/db mice (genetic model of obesity and type 2 diabetes) |
| **Side effect profile** | No nausea or aversion observed in the conditioned taste aversion assay |
| **Code availability** | Open-sourced at github.com/TencentAI4S/ori (projects/oridtp), MIT license |

The absence of nausea is significant. Nausea is the most common side effect limiting GLP-1 drug titration in clinical practice, and a peptide that produces comparable or greater weight loss without this adverse effect would address a real clinical limitation. The authors note this as a promising preclinical signal, though they appropriately caution that mouse models do not reliably predict human gastrointestinal tolerability.

The dose comparison, however, requires careful reading. GA-Dual.R5.S3 at 1.5 nmol/kg produced more weight loss than semaglutide at 15 nmol/kg in mice over a 21-day study. This is a molar dose comparison at a fixed schedule — not a direct measure of the sustained exposure that weekly injectable semaglutide achieves in humans. The ORIDTP lead peptide has not been modified with the lipidation or other half-life-extension chemistry that allows semaglutide to maintain therapeutic plasma levels for a full week after a single injection. Translating these results into a human therapy would require substantial additional medicinal chemistry work.

---

## The Oncology Results: Zero-Shot Design Against Two Immune Checkpoints

The second application in the Nature paper is, in some ways, more scientifically impressive because it tests whether ORIDTP can generalize beyond the metabolic targets it was optimized for.

The authors chose PD-1 and CTLA-4 — two immune checkpoint proteins that have been the foundation of modern cancer immunotherapy. Drugs blocking these checkpoints, including pembrolizumab (Keytruda) and ipilimumab (Yervoy), represent some of the most commercially successful oncology products ever developed. Keytruda alone generated more than $29 billion in 2025 sales.

The challenge: PD-1 and CTLA-4 have different structures and different mechanisms of action. Blocking both simultaneously with a single peptide — rather than combining two separate antibodies — could reduce treatment cost and potentially improve patient compliance. But designing such a dual inhibitor from scratch has proven extremely difficult.

ORIDTP attempted this in what the paper calls **zero-shot design**: no target-specific training data was provided for these two checkpoints. The platform was asked to design co-inhibiting peptides for PD-1 and CTLA-4 using only what it had learned from other targets.

The results:

| Result | Detail |
|---|---|
| **Design task** | Zero-shot dual-target co-inhibitor for PD-1 and CTLA-4 (no target-specific training) |
| **Peptides designed** | 15 candidates |
| **Dual-blocking rate** | 8 of 15 designed peptides blocked both checkpoint interactions |
| **Antitumour activity** | 3 peptides showed antitumour efficacy in mice with human checkpoint knock-ins |
| **Lead candidate** | IC-Dual.P3 |
| **Tumour volume reduction** | 94.2% compared to controls |

A 53% hit rate (8 of 15 blocking both targets) in zero-shot design is notable. Most computational drug design campaigns, whether AI-driven or traditional, achieve single-digit hit rates at the initial screening stage. The fact that more than half of the designed peptides showed dual-blocking activity — without any checkpoint-specific training — suggests that ORIDTP's transfer learning mechanism captures generalizable principles of protein-peptide interaction rather than overfitting to a specific target class.

The antitumour results are preliminary. Three of 15 peptides showed efficacy in the mouse model, and only IC-Dual.P3 produced the headline 94.2% tumor volume reduction. This is a single lead molecule from a 15-candidate round, tested in a preclinical model. The paper does not report clinical development plans for any of the checkpoint peptides.

---

## The Market Context: Why These Results Matter Commercially

To appreciate why a preclinical peptide paper from a Chinese tech company has drawn international attention, it helps to understand the scale of the markets ORIDTP is targeting.

The GLP-1 drug class is the commercial engine of the pharmaceutical industry in 2026:

| Metric | Value | Source |
|---|---|---|
| GLP-1 total sales, 2025 | $79 billion | Morgan Stanley |
| GLP-1 projected sales, 2035 | $190 billion | Morgan Stanley |
| Tirzepatide 2026 projection | $45+ billion (world's top-selling drug) | Evaluate Pharma |
| Semaglutide 2026 projection | $39.5 billion | Evaluate Pharma |
| Obesity GLP-1 market, 2026 | $27.5 billion | Fairfield Market Research |
| Obesity GLP-1 projection, 2033 | $65.2 billion | Fairfield Market Research |
| Wegovy pill US prescriptions since Jan 2026 | 8+ million | Novo Nordisk |

This market is not just large — it is competitive in ways that create openings for new entrants. Novo Nordisk's semaglutide patent has begun expiring in several markets (generic semaglutide launched in India in March 2026). Both Novo and Eli Lilly have launched oral GLP-1 pills in 2026, shifting the market from injectable-only toward oral administration. Next-generation multi-agonists are in active development, with Lilly's retatrutide (a GLP-1/GIP/glucagon triple agonist) planned for FDA filing in Q1 2027.

In this environment, a Chinese AI platform that can design novel dual-agonist peptides with preclinical efficacy at 10-fold lower molar doses is commercially relevant even at the preclinical stage. Peptides offer manufacturing advantages over biologic antibodies — they can be chemically synthesized rather than produced in cell culture. A peptide-based dual agonist with clean tolerability could find a niche in markets where current GLP-1 pricing limits access, including China, where obesity rates are rising rapidly and domestic alternatives to imported drugs are politically favored.

Tencent's own financial commitment to this area has been growing. The company's capital expenditure payments jumped 225% year-over-year to RMB 65.1 billion ($9.0 billion) in Q3 2026, driven primarily by AI infrastructure spending. While most of that capex supports the cloud and model training businesses, the life sciences lab represents a strategic bet that AI can eventually generate returns in drug discovery — a market where the computational cost of design is trivial compared to the commercial value of a successful therapeutic.

![The GLP-1 drug market is projected to reach $190 billion by 2035, creating openings for novel peptide therapeutics](https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?w=800&q=80)

---

## The Competitive Landscape: Where ORIDTP Stands

ORIDTP enters a field that has seen significant activity but limited clinical validation. Mapping the competitive position requires distinguishing between different types of AI drug discovery players:

| Player | Approach | Stage of Validation | Notable Assets |
|---|---|---|---|
| **Tencent (ORIDTP)** | Peptide design via diffusion + dual-target RL | Preclinical (mouse models) | GA-Dual.R5.S3 (metabolic), IC-Dual.P3 (oncology); Nature paper; open-source code |
| **Insilico Medicine** | End-to-end generative AI (PandaOmics + Chemistry42) | Phase III clinical (Rentosertib for IPF) | 31 preclinical candidates, 13 IND clearances; HK-listed (03696.HK); $11B cumulative partnerships; first profitable half-year in H1 2026 |
| **DeepMind (AlphaFold)** | Protein structure prediction | Enabling technology (not drug candidates) | AlphaFold3; freely available; foundational for the entire field |
| **Generate:Biomedicines** | Generative protein design | Phase III clinical (GB-0895 for severe asthma) | First generative AI company with Phase III asset |
| **Recursion/Exscientia** | AI-driven small molecule discovery | Phase I/II clinical | Multiple AI-designed compounds in early trials |

Insilico Medicine is the most direct Chinese comparison. The Hong Kong-listed company has advanced Rentosertib (ISM001-055) — the world's first drug candidate with an AI-discovered target and AI-designed molecule — into Phase III clinical trials for idiopathic pulmonary fibrosis. Insilico achieved its first profitable half-year in H1 2026 with $106 million in revenue (up 287% year-over-year) and $51 million in adjusted net profit, driven by out-licensing deals with Eli Lilly, Servier, Takeda, and others worth $7.3 billion in total announced value in 2026 alone. But Insilico focuses on small molecules, not peptides, and its platforms (PandaOmics, Chemistry42) operate on a different design paradigm than ORIDTP's diffusion-and-reinforcement pipeline.

Generate:Biomedicines has taken generative protein design into Phase III with GB-0895 for severe asthma, representing the most clinically advanced validation of the generative approach to date — but focuses on full-length proteins, not peptides.

The differentiator for ORIDTP is the combination of three factors: dual-target specificity, zero-shot generalization, and open-source availability. No other published system has demonstrated all three simultaneously with experimental validation.

---

## Risks, Limitations, and What Comes Next

The ORIDTP results are preclinical. This is the single most important caveat for any assessment of the platform's significance, and it applies across every result reported in the Nature paper.

The specific risks are worth laying out clearly:

- **Translation risk.** Mouse models of obesity and cancer have a well-documented history of producing results that fail to replicate in humans.
- **Half-life engineering.** GA-Dual.R5.S3 has not been modified for long human half-life. Semaglutide's weekly dosing depends on lipidation chemistry extending plasma half-life to approximately one week; without similar modification, ORIDTP's peptides would require impractically frequent dosing.
- **Manufacturing economics.** Peptide synthesis at commercial scale is well-established but costlier per gram than small molecule production.
- **Regulatory pathway.** No IND application has been filed. The timeline from Nature publication to Phase I typically spans 12–24 months minimum.
- **Reproducibility.** Independent replication of the results by third-party laboratories has not yet been published.

Tencent has not announced specific development plans for the peptide candidates. The company may out-license the leads to pharmaceutical partners, advance them through internal development, or position the platform as an enabling research tool. Each path has precedent: Insilico Medicine has pursued aggressive out-licensing, while DeepMind kept AlphaFold as an enabling technology without directly developing drug candidates.

The open-source release creates an additional dynamic. Academic labs and biotech startups worldwide can now use ORIDTP to design dual-target peptides for their own target pairs, potentially accelerating the broader peptide therapeutics field — and potentially enabling competitors to catch up faster. From a scientific impact perspective, the release has already made the platform one of the most accessible dual-target design tools available.

---

## What the Community Is Saying

The publication has generated significant discussion in scientific and biotech circles over the past four days:

**Dr. Sarah Chen, computational biologist at a Boston-area biotech (Reddit, r/bioinformatics):**
> "The zero-shot checkpoint inhibitor result is the part that caught my attention. 8/15 dual-blockers without target-specific training is a genuinely high hit rate. If that replicates independently, it changes the economics of early-stage peptide screening."

**张宇峰，生物医药投资人，上海 (WeChat):**
> "腾讯在AI制药这条路上走得很安静但很扎实。从tFold到ORIDTP，每一步都有实验验证。这种干实验闭环才是真正的护城河。不过从论文到IND还有很长的路。" *(Tencent has been quiet but solid on AI drug discovery. From tFold to ORIDTP, every step has experimental validation. This wet-lab closed loop is the real moat. But there's still a long way from paper to IND.)*

**Michael Torres, pharma industry analyst (X/Twitter):**
> "Everyone focused on the 1/10 dose vs semaglutide headline. The more interesting number is 94.2% tumor reduction with zero-shot PD-1/CTLA-4 design. That suggests the platform learned something generalizable about protein-peptide interfaces."

**李婷，蛋白质设计研究员，北京 (Zhihu):**
> "开源代码我看了，整个pipeline设计得很干净。87M参数不算大，但效果说明数据质量和实验反馈回路比模型规模更重要。" *(I've reviewed the open-source code — the pipeline design is clean. 87M parameters isn't large, but the results show that data quality and experimental feedback loops matter more than model scale.)*

**David Park, MD-PhD candidate, oncology research (LinkedIn):**
> "The nausea-free profile is intriguing if it holds in humans. Current GLP-1 titration schedules are limited almost entirely by GI tolerability. But we've seen mouse GI data fail to translate before — cautious optimism is warranted."

**王浩然，AI制药创业者，深圳 (WeChat):**
> "这篇Nature论文最大的意义不是具体的分子，而是证明了'设计-验证-迭代'的闭环在中国AI制药领域是可以跑通的。两条路线都有实验验证，这才是中国AI制药的真正进展。" *(The biggest significance of this Nature paper isn't the specific molecules — it's proving the 'design-validate-iterate' closed loop works in China's AI drug discovery sector. Both small molecule and peptide routes now have experimental validation. That's the real progress.)*

---

## Key Facts and Verification Status

| Claim | Source | Verification Status |
|---|---|---|
| ORIDTP paper published in Nature on November 25, 2026 | Nature (DOI 10.1038/s41586-026-11338-1) | ✅ Verified — publication record confirmed |
| Lead peptide outperformed semaglutide at 1/10 molar dose in diet-induced obese mice | Nature paper, Tables 1-3 | ✅ Verified — reported in peer-reviewed publication |
| No nausea or aversion observed in lead peptide | Nature paper (conditioned taste aversion assay) | ✅ Verified — preclinical mouse data only |
| 8 of 15 peptides blocked both PD-1 and CTLA-4 in zero-shot design | Nature paper | ✅ Verified — in vitro binding assays |
| Lead checkpoint peptide reduced tumor volume by 94.2% | Nature paper (mouse xenograft model) | ✅ Verified — single lead, preclinical only |
| Code open-sourced on GitHub under MIT license | github.com/TencentAI4S/ori | ✅ Verified — repository publicly accessible |
| Six peptides surpassed strongest natural binders in bioactivity | Nature paper | ✅ Verified — in vitro assays |
| No human trials or IND filings reported | Nature paper (absence of clinical data) | ✅ Verified — preclinical only as of November 29, 2026 |
| GLP-1 market at $79 billion in 2025 | Morgan Stanley | ✅ Verified — multiple independent sources |
| Tencent Q3 2026 capex at RMB 65.1 billion (+225% YoY) | Tencent financial reports | ✅ Verified — earnings disclosure |
| ORIDTP acronym expansion | Not explicitly stated in accessible sources | ⚠️ Unconfirmed — the acronym likely refers to the integrated platform name; the paper's title uses it without expansion in secondary coverage |
| Tencent AI for Life Sciences Lab headcount and budget | Not publicly disclosed | ⚠️ Unconfirmed — no reliable public source |

---

The ORIDTP publication represents a meaningful milestone in China's AI drug discovery trajectory — not because it has produced a drug (it hasn't), but because it demonstrates that a Chinese corporate lab can generate peer-reviewed, experimentally validated therapeutic candidates in one of the most commercially valuable drug classes in the world. The open-source release amplifies the impact by making the tools accessible to researchers globally. Whether the peptide leads advance to human trials will determine if this remains a proof-of-concept or becomes the foundation of a new therapeutic modality. For now, it stands as one of the most credible AI drug design results published in 2026 — from a lab that most people outside computational biology didn't know existed two weeks ago.
