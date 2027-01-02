---
title: "The Agent War: How Tencent, ByteDance, and Alibaba Are Spending Billions to Own China's Work Desktop"
date: "2027-01-02"
excerpt: "Three companies. One billion yuan in marketing for H1 2027 alone. WorkBuddy, Doubao Work, and QwenWork are fighting for the same desk, and the winner gets more than subscription revenue — it gets the enterprise AI gateway. The conventional wisdom says this is a cash incinerator. The unit economics tell a different story."
tags: ["AI Agents", "Tencent", "ByteDance", "Alibaba", "Enterprise AI", "WorkBuddy", "Doubao", "QwenWork", "China AI", "AI Office", "Token Economics"]
heroImage: "https://images.unsplash.com/photo-1497366216548-37526070297c?w=1200&q=80"
---

On the morning of January 2, 2027, commuters on the Shenzhen Metro passed through a 96-meter advertising tunnel at Chegongmian Station. Every panel belonged to Tencent's WorkBuddy. A few stops away, Alibaba's QwenWork had wrapped entire train cars on three separate lines. ByteDance's Doubao Work had gone broader — metro stations across multiple cities plus elevator screens in office towers, a carpet-bombing strategy targeting the exact moment office workers check their phones between floors.

Three companies. One subway system. Billions of yuan. All fighting for the same desk.

The numbers behind this campaign are staggering on their face. According to LatePost, Tencent, Alibaba, and ByteDance have collectively budgeted more than one billion yuan — roughly $140 million — for AI office marketing in the first half of 2027 alone. Alibaba and ByteDance each allocated approximately 400 million yuan. A single AI office product review video on Bilibili now commands over 600,000 yuan from major sponsors.

The conventional reading of this spending is dismissive: another subsidy war, another round of cash incineration in China's technology sector, another race to the bottom where three deep-pocketed giants burn shareholder money to buy market share in a market that may never be profitable. That reading is wrong. Not because the spending isn't real — it very much is — but because the economics underneath it have quietly changed in ways that most outside observers haven't noticed.

The question isn't whether these companies are spending too much. It's what they're actually buying with that money. And the answer suggests this is less a price war than a land grab for the most valuable real estate in enterprise software: the AI gateway through which all other work flows.

## The Three Contenders at a Glance

The current conflict didn't exist eighteen months ago. In early 2026, the phrase "AI office agent" was barely in the vocabulary. What changed was OpenClaw — the open-source agent framework that exploded globally in January 2026 and, for the first time, showed hundreds of millions of non-programmers what an AI agent could actually do. Not chat. Not suggest. *Do things.* Write documents, schedule meetings, process invoices, manage files across applications.

The Chinese tech giants moved with characteristic speed, but each arrived at a different answer for how to capture the opportunity.

| Dimension | Tencent WorkBuddy | ByteDance Doubao Work | Alibaba QwenWork |
|-----------|-------------------|----------------------|------------------|
| Launch | March 2026 | August 2026 | August 2026 (public beta) |
| Origin | CodeBuddy team pivot, clean-sheet build | Doubao consumer app + Feishu enterprise merger | QoderWork + MuleRun + Wukong consolidation |
| Model strategy | Multi-model: Hunyuan, DeepSeek, GLM, Kimi, MiniMax, Qwen4-Max | Doubao family, deeply integrated with Volcano Engine | Qwen family, tightly coupled with Alibaba Cloud |
| Ecosystem anchor | WeChat Work, Tencent Docs, Tencent Meeting | Feishu, Douyin traffic engine | DingTalk, Alibaba Cloud, Bailian platform |
| November 2026 MAU | 61.39 million | 86.28 million | 53.72 million |
| Enterprise ARR | ~3.5 billion yuan (~$500M annualized) | ~6.5 billion yuan (with Feishu) | Part of 30 billion yuan Alibaba MaaS ARR |
| DAU milestone | 10+ million (Q3 2026) | 12 million (113 days post-launch) | Integrated with DingTalk's 200M+ MAU base |
| Token consumption | 100+ trillion tokens/day | 400 trillion tokens/day (Doubao model family) | Part of Alibaba Cloud's MaaS volume |

The table captures three fundamentally different bets. Tencent built the most open product — WorkBuddy lets users switch between six different foundation models, including competitors' models, a decision that looked eccentric in March 2026 but now appears prescient. ByteDance leveraged its consumer AI dominance (the Doubao app family already serves hundreds of millions of users) and fused it with Feishu's enterprise DNA. Alibaba played the vertical integration card, coupling its agent product to what is now the most commercially successful model family in China — one whose MaaS revenue just blew past 30 billion yuan in annualized recurring revenue, three months ahead of schedule.

## The First-Mover Advantage That Wasn't Supposed to Exist

Tencent's lead in this race surprised almost everyone, including people inside Tencent.

For most of 2025, the company was widely perceived as lagging in AI. Its Hunyuan models were respectable but unremarkable. Its consumer AI assistant Yuanbao gained initial traction through Spring Festival red envelope promotions but failed to retain users after the campaign ended. Meanwhile, ByteDance's Doubao was consolidating its position as China's dominant consumer AI platform, and Alibaba was riding the Qwen wave in both open-source credibility and cloud revenue.

The turning point came from an unexpected corner: CodeBuddy, Tencent's AI coding tool. Engineers at Tencent Research discovered something interesting — non-programmers were using it. Operations staff were writing weekly reports in it. Marketing teams were using it to check research papers. The tool designed for a developer population of seven to ten million in China had attracted an audience orders of magnitude larger.

When OpenClaw went viral in January 2026, the CodeBuddy team's small size became an advantage. Unencumbered by legacy product decisions or political constraints, they built a prototype over a single weekend — beating the entire market to public beta by approximately two weeks. By March 9, when WorkBuddy launched, more than 2,000 non-technical Tencent employees had already tested it internally. By May, the team was recruiting channel agents to sell to small and medium enterprises.

The results were dramatic. In June 2026, WorkBuddy recorded 20.97 million monthly visits across 17 mainstream desktop AI office agents — more than second and third place combined. In July, it led all AI office agents with 11.15 million monthly active users. By Q3 earnings, daily active users had surpassed 10 million, consuming over 100 trillion tokens per day. The annualized revenue run rate crossed $500 million by November. By early December, 500,000 paid seats had been sold.

The lesson isn't that Tencent out-engineered its rivals. It's that it out-*positioned* them. By refusing to bind WorkBuddy exclusively to its own Hunyuan models — supporting DeepSeek, GLM, Kimi, and MiniMax from day one — Tencent turned a potential weakness (its models weren't yet best-in-class) into a structural strength (users could always access the best available model). In December 2026, Tencent went further, integrating Alibaba's brand-new Qwen4-Max flagship into WorkBuddy as a built-in option. The walls between model providers, it turned out, were lower than the walls between ecosystem gateways.

## The ByteDance Counterattack

If Tencent's story is about a team that wasn't supposed to win, ByteDance's is about a giant that took its time — and then moved everything at once.

ByteDance had all the raw ingredients for enterprise AI dominance: the Doubao consumer app with its massive user base, the Volcano Engine cloud platform whose model-serving business had just crossed 50 billion yuan in ARR, and Feishu, the collaboration suite widely considered China's most polished enterprise productivity tool. But the ingredients weren't coordinated. Doubao, TRAE (the coding IDE), and Feishu each had their own AI initiatives, and the company spent the first half of 2026 in the same internal horse-race mode that characterized all three giants.

The reorganization came in two waves. In late July 2026, ByteDance merged the Feishu product team into Doubao, creating a unified product group. In August, Doubao Work launched as the company's answer to WorkBuddy, leveraging Feishu's enterprise architecture — role-based access control, organizational hierarchies, workflow integrations — while tapping into the Doubao app's consumer-scale distribution.

The acceleration since then has been extraordinary. On December 16, ByteDance CEO Liang Rubo announced that Doubao Work had crossed 12 million daily active users just 113 days after launch — a pace that makes even WorkBuddy's early growth look measured. Combined with Feishu, enterprise customer ARR had surpassed 6.5 billion yuan. More than 2,000 companies were using Doubao Work's AI collaborator feature, which gives teams shared AI agents with independent identities and access permissions.

The numbers behind the numbers are even more telling. The Doubao model family now processes 400 trillion tokens per day, up sixfold year-on-year. That figure matters because tokens are the raw material of the agent economy: every document drafted, every meeting summarized, every invoice processed consumes tokens. ByteDance's strategy is to make Doubao Work the front end through which enterprise users consume tokens at industrial scale, with the inference running on Volcano Engine infrastructure in the back.

The traffic engine is Douyin — known internationally as TikTok. No other AI office product in the world has access to a consumer short-video platform with hundreds of millions of daily users as a distribution channel. ByteDance hasn't fully exploited this yet, but the integration potential — imagine AI-generated meeting summaries shared via Douyin-style short videos, or enterprise training content produced and distributed through the same pipeline — is unique in the global market.

## Alibaba's Platform Play

Alibaba arrived at the agent war from a different direction entirely. While Tencent and ByteDance built products, Alibaba built infrastructure — and the infrastructure has become so successful that it now funds and powers the product layer.

The Qwen model family's commercial performance has been nothing short of remarkable. In December 2026, Alibaba disclosed that its Model-as-a-Service business had crossed 30 billion yuan in annualized recurring revenue, hitting the target three months ahead of its fiscal year-end goal. The Qwen family has released over 300 open-source models, is the most-downloaded open-source model family globally, and has become the default choice for Chinese enterprises deploying generative AI. Qwen4-Max, the latest flagship, was impressive enough that Tencent chose to integrate it into WorkBuddy — a decision that tells you everything about where Alibaba's model stack stands competitively.

On the product side, QwenWork emerged in August 2026 from the consolidation of three separate agent products: QoderWork, MuleRun, and Wukong. The merger eliminated internal redundancy and unified the product under the Qwen brand, with DingTalk — Alibaba's enterprise collaboration platform with over 200 million monthly active users — serving as the distribution backbone.

QwenWork's November MAU of 53.72 million trails both WorkBuddy and Doubao Work, but Alibaba's advantage isn't in the standalone agent product. It's in the stack. Alibaba Cloud holds the largest share of China's AI cloud market (which grew 123% year-on-year to 60.97 billion yuan in H1 2026, according to IDC). QwenWork users don't just buy an AI assistant — they buy into a vertically integrated pipeline from model to cloud to application. When IDC says Alibaba Cloud and Volcano Engine together control 52.8% of China's AI cloud market, it's describing the foundation on which QwenWork and Doubao Work are built.

Alibaba's challenge is coordination. The company is simultaneously running QwenWork, DingTalk AI, and its MaaS platform, and the seams occasionally show. But if the platform play works — if QwenWork becomes the default agent front end for the hundreds of thousands of enterprises already running on Alibaba Cloud — the product-level MAU comparison becomes almost irrelevant.

## The Marketing War Nobody Budgeted For

The most visible sign of this three-way conflict isn't in any product demo. It's in China's subways.

LatePost's reporting on 2027 H1 marketing budgets revealed that the three companies plan to spend over one billion yuan combined on AI office marketing — a figure that dwarfs anything previously seen in Chinese enterprise software. Alibaba and ByteDance each allocated roughly 400 million yuan for the half. Tencent's WorkBuddy took over the 96-meter Chegongmian transfer corridor in Shenzhen. QwenWork wrapped themed trains on multiple metro lines in Shenzhen, Hangzhou, and Guangzhou. Doubao Work bought nationwide metro coverage plus elevator media in office buildings.

The Bilibili economy around AI office products has become a cottage industry. Single sponsored videos from top creators command over 600,000 yuan. Standard product review deals run 30,000 to 50,000 yuan. Content creators who six months ago were making consumer app reviews are now AI office product specialists, publishing detailed comparison videos that drive enterprise procurement decisions.

| Marketing Channel | Tencent | Alibaba | ByteDance |
|-------------------|---------|---------|-----------|
| Metro advertising | Shenzhen Chegongmian 96m corridor | Themed trains: Shenzhen, Hangzhou, Guangzhou | Nationwide metro + elevator media |
| Bilibili creator deals | Product reviews, tutorials | Product reviews, enterprise case studies | Scale creator partnerships |
| Top-tier video sponsorship | Yes | Yes | Yes |
| Single video sponsorship cost | 600,000+ yuan | 600,000+ yuan | 600,000+ yuan |
| Standard review deal | 30,000–50,000 yuan | 30,000–50,000 yuan | 30,000–50,000 yuan |
| H1 2027 marketing budget | Undisclosed (est. 200M+ yuan) | ~400 million yuan | ~400 million yuan |

On the surface, this looks like the subsidy wars of China's past — ride-hailing, food delivery, community group buying — where companies burned billions to buy market share at unsustainable prices. But there's a crucial difference. In those wars, the product was the product: a ride from point A to point B, a meal delivered in thirty minutes. The only lever was price. In the agent war, the product is a *gateway*. Every user acquired doesn't just generate subscription revenue — they generate token consumption, data flywheel effects, and lock-in to an ecosystem where switching costs compound over time.

An employee who has configured WorkBuddy to access their company's documents, approve expenses through WeChat Work, and generate weekly reports in Tencent Docs isn't going to switch to Doubao Work because of a 20-yuan price difference. The switching cost is measured in hours of reconfiguration, retraining, and workflow disruption. That's fundamentally different from switching ride-hailing apps.

## The Consolidation That Preceded the War

What's easy to miss in the current marketing blitz is how much *died* to make it possible.

In 2025 and early 2026, all three companies operated multiple competing agent products simultaneously. Tencent had QClaw, WorkBuddy, CodeBuddy, and several internal initiatives. Alibaba was running QoderWork, MuleRun, and Wukong in parallel. ByteDance had TRAE, Doubao, and Feishu's separate AI efforts. Baidu was managing Wenxin Kuaima and dodo. The industry called it "horse-racing" (赛马) — a venture-capital-flavored approach where multiple internal teams compete and the winner absorbs the losers.

The horse-racing phase is over. What replaced it was a ruthless consolidation that saw more products shut down than launched:

| Company | Product Killed | Date | Absorbed Into |
|---------|---------------|------|---------------|
| Tencent | Yuanqi (元器) agent platform | Nov 9, 2026 shutdown | WorkBuddy |
| Tencent | QClaw | Dec 24, 2026 shutdown | WorkBuddy |
| Alibaba | QoderWork | July 2026 merged | QwenWork |
| Alibaba | MuleRun | July 2026 merged | QwenWork |
| Alibaba | Wukong | July 2026 merged | QwenWork |
| ByteDance | TRAE (standalone) | Aug 2026 reorganized | Doubao ecosystem |
| ByteDance | Feishu (standalone team) | July 2026 merged | Doubao product group |
| Baidu | Wenxin Kuaima + dodo | 2026 consolidated | Baidu Dazi (搭子) |

The QClaw shutdown in particular deserves attention. Based on OpenClaw's open-source technology, QClaw represented Tencent's bet that technical users would want a locally-running, self-hosted agent. By December, Tencent concluded that the locally-hosted model — which requires dedicated hardware and technical configuration — was too complex for the mass market. WorkBuddy, a cloud-first product with an easier learning curve, was better positioned for the hundreds of millions of office workers who constitute the real market. The resources saved went directly into WorkBuddy's enterprise expansion.

This pattern — kill the technically sophisticated product in favor of the accessible one — has repeated across the industry. The message is consistent: the enterprise agent market isn't won by the product that impresses developers. It's won by the product that a mid-level HR manager can use without reading a manual.

## What the Losses Actually Look Like

The bear case for China's agent war is easy to construct. Alibaba and Tencent each reported quarterly AI-related losses in the vicinity of 15 billion yuan in Q3 2026. The marketing budgets are escalating. Gartner predicts that over 40% of agentic AI projects will be cancelled by end-2027, and that 86–89% of enterprise pilots never reach meaningful production scale. If the agent market follows the pattern of previous Chinese tech subsidy wars, the endgame is consolidation, write-downs, and a handful of survivors operating at thin margins.

But this analysis misses three structural differences.

**First, the revenue is real and growing fast.** WorkBuddy's $500 million annualized run rate isn't a projection — it's a trailing seven-day measure extrapolated forward. Doubao Work's 6.5 billion yuan enterprise ARR represents contracted, recurring revenue from businesses that have integrated the product into their operations. Alibaba's 30 billion yuan MaaS ARR is the infrastructure equivalent — token consumption that grows as agent usage grows. These aren't subsidies buying unprofitable growth. They're investments in revenue streams with high switching costs and strong network effects.

**Second, the token economics create a natural flywheel.** When a WorkBuddy user drafts a document, the tokens consumed generate revenue for the model provider. When the model provider improves its models, the agent product gets better. When the agent product gets better, more users adopt it, consuming more tokens. IDC projects China's enterprise token consumption will grow 20-fold in 2026 alone, and the MaaS market will reach 40 quadrillion token calls with 18.6 billion yuan in revenue. The agent products are the demand-generation engines for what is becoming China's most important cloud workload.

**Third, the market size supports the investment.** IDC forecasts China's AI cloud market will approach one trillion yuan by 2030, growing at a 57% CAGR. The enterprise agent market specifically is projected to exceed 80 billion yuan in 2026, with the broader AI application layer growing at over 85% annually. Against a market of that size, one billion yuan in H1 marketing spend isn't profligate — it's approximately 0.6% of the addressable market. For comparison, Salesforce historically spent 45–50% of revenue on sales and marketing. The Chinese giants are spending a fraction of that to capture what may become the enterprise software gateway of the AI era.

None of this guarantees that all three contenders will succeed. The market may consolidate to one or two winners. Some of the marketing spend will prove wasteful. The Gartner cancellation predictions will likely prove directionally correct for the broader agentic AI category, even if the major Chinese platforms' deeper integrations and distribution advantages insulate them from the worst of it. But the framing of this as a subsidy-driven cash burn fundamentally misunderstands what is being built.

## The Bigger Picture

Zoom out, and the agent war becomes visible as one front in a much larger conflict: the battle for the AI-era enterprise stack.

The traditional enterprise software stack — CRM, ERP, HRM, collaboration tools — was built around human users clicking through graphical interfaces. The AI-era stack is being built around agents that execute tasks through natural language instructions. Whoever controls the agent layer controls the interface through which all other enterprise software is accessed. This is why the three giants are willing to spend billions on what looks, from the outside, like a simple productivity tool.

The strategic stakes were articulated clearly in a widely-shared Chinese industry analysis from mid-2026: "When agents become the unified entry point, whoever holds this entry point holds the user's attention for eight hours a day, holds the richest and highest-value work behavior data, and stands at the source of the entire enterprise services market." Every enterprise service — approvals, expense management, CRM, ERP — can be sold through the agent gateway without separate customer acquisition. The agent isn't a product. It's a distribution channel for everything else.

This is also why the three companies' different strategies matter. Tencent is betting that openness — multi-model support, cross-ecosystem integration, WeChat's ubiquitous connectivity — will win over users who want flexibility. ByteDance is betting that consumer-scale distribution plus enterprise-grade architecture (via Feishu) creates an unbeatable combination. Alibaba is betting that vertical integration from chip to cloud to model to agent provides cost and performance advantages that independent products can't match.

All three bets have merit. All three have meaningful traction. And all three are about to be stress-tested by a market that, despite its explosive growth, still has most of its adoption ahead of it.

## What Comes Next

Several markers will indicate how this war evolves through 2027.

**Agent-to-agent interoperability.** WorkBuddy already integrates Qwen4-Max, a competitor's model. If this pattern extends — if enterprise agents from different vendors begin interoperating, sharing tasks, and passing workflows between ecosystems — the gateway metaphor becomes literal. The first platform to establish an agent-to-agent protocol standard could set the terms for the entire industry.

**Unit economics disclosure.** Currently, the companies report ARR and MAU but not per-user profitability. As the market matures, expect pressure to disclose customer acquisition cost, churn rates, and gross margins per user. The first company to demonstrate positive unit economics at scale will reframe the entire narrative — from "subsidy war" to "profitable growth."

**International expansion.** All three products are currently China-focused. But QwenWork's Alibaba Cloud infrastructure has global reach, and Doubao Work benefits from ByteDance's international TikTok operations. The first move to take a Chinese enterprise agent product to Southeast Asia, the Middle East, or Latin America could open a second front in this war with even higher stakes.

**The Gartner reckoning.** If Gartner's prediction that 40% of agentic AI projects get cancelled by end-2027 proves accurate, the shakeout will hit smaller vendors and custom deployments hardest. The three giants — with their distribution advantages, infrastructure scale, and deep pockets — are best positioned to absorb the customers of failed smaller players. The subsidy war, in other words, may actually accelerate consolidation in the giants' favor.

## Voices from Chinese Social Media

**@企业IT采购老李** · 3 hours ago
> 我们公司在WorkBuddy和豆包工作之间选了一个多月。最后选了豆包工作，不是因为功能，是因为飞书我们已经用了三年，组织架构都在里面。AI办公产品说到底还是生态产品，单独的产品再好也打不过生态。

Translation: "Our company spent over a month choosing between WorkBuddy and Doubao Work. We picked Doubao Work, not because of features, but because we've been using Feishu for three years and our entire organizational structure is in it. AI office products are ultimately ecosystem products — a standalone product, no matter how good, can't beat an ecosystem."

**@AI产品经理橙子** · 5 hours ago
> 三家加一起上半年营销预算超过10亿，这个数字放在全球AI办公市场来看都不小。但你知道吗？B站上一条60万的商单，ROI可能还不如一个产品经理在知乎写的一篇深度对比。这个行业的获客成本模型还没跑通。

Translation: "The three companies' combined H1 marketing budget exceeds one billion yuan — that's substantial even by global AI office market standards. But you know what? A 600,000-yuan sponsored video on Bilibili might have worse ROI than a product manager writing a detailed comparison on Zhihu. The customer acquisition cost model for this industry hasn't been figured out yet."

**@硅谷科技评论** · 7 hours ago
> Everyone frames this as a Chinese story. It isn't. Microsoft has Copilot. Google has Gemini for Workspace. Salesforce has Agentforce. The difference is that in China, the competitive intensity is 10x because three companies of roughly equal scale are fighting for the same market simultaneously. In the US, it's mostly Microsoft running away with it. Competition produces better products faster — the Chinese agent market will leapfrog the American one within 18 months.

**@深圳地铁通勤族** · 10 hours ago
> 每天在车公庙换乘都要走那个96米的WorkBuddy通道，说实话广告做得挺有质感的。但我更关心的是：这些公司花了这么多钱打广告，产品本身真的好用吗？我们公司的WorkBuddy经常在我写周报的时候卡住，体验还有很大提升空间。

Translation: "I transfer through that 96-meter WorkBuddy corridor at Chegongmian every day. Honestly, the ads are well-produced. But what I care about more is: with all this money spent on advertising, is the product actually good? Our company's WorkBuddy often freezes when I'm writing my weekly report. There's still a lot of room for improvement."

**@投行分析师王敏** · 1 day ago
> 关键数据不是MAU，是ARR。腾讯WorkBuddy年化5亿美元、字节65亿人民币、阿里MaaS 300亿人民币——这些才是真实收入。 compared to美国同类产品的ARR增速，中国市场虽然起点低但增速更快。我预计2027年底三家合计ARR会超过1000亿人民币。

Translation: "The key metric isn't MAU, it's ARR. Tencent WorkBuddy at $500M annualized, ByteDance at 6.5 billion yuan, Alibaba MaaS at 30 billion yuan — these are real revenues. Compared to American peers' ARR growth, the Chinese market starts lower but grows faster. I expect the three companies' combined ARR to exceed 100 billion yuan by end-2027."

**@科技史研究员赵博士** · 2 days ago
> 2026年中国AI办公市场最重要的转折不是某款产品发布，而是QClaw的停运。它标志着"技术极客驱动"路线的终结和"大众可用性驱动"路线的确立。这个转变和1995年Netscape让位于IE的过程惊人地相似——浏览器 wars教会我们的不是谁的技术更好，而是谁的入口更大众。

Translation: "The most important turning point in China's 2026 AI office market wasn't a product launch — it was QClaw's shutdown. It marked the end of the 'tech enthusiast-driven' approach and the establishment of the 'mass accessibility-driven' approach. This shift eerily parallels Netscape giving way to IE in 1995 — the browser wars taught us that what matters isn't whose technology is better, but whose gateway is more accessible to the masses."

---

*Sources: LatePost marketing budget report (December 2026); Tencent Q3 2026 earnings call (November 18, 2026); ByteDance Volcano Engine FORCE Conference (December 16, 2026); Alibaba MaaS ARR disclosure via Xinhua (December 17, 2026); QuestMobile AI Office Agent Industry Data Report (2026); IDC China AI Cloud Market Semi-Annual Tracker 2026H1; 爱分析 China AI Office Rankings (December 16, 2026); Gartner Agentic AI Predictions 2026; CAICT Artificial Intelligence Industry Development Report 2025; 36Kr (December 2026); Analysys China Office Agent Platform Market Insight Report Q2 2026; China Daily/IDN Financials on QClaw shutdown (December 25, 2026); 津滨AI on WorkBuddy-Qwen4 integration (December 21, 2026).*
