<!-- Generated from data/papers.json by scripts/catalog.py. Do not edit directly. -->

<div align="center">

# Text Measurement Papers

研究定义驱动的文本变量构建与测量验证

Constructs → Text Variables → Measurement Validation

**126 篇主目录 · 35 篇补充 · 0 条待核验 · 基线检索日期 2026-11-09**

</div>

## Scope

围绕研究者给定的构念定义、编码规则和文本语料，整理从标注与小模型适配到独立验证及下游推断的方法。面向IS、营销与社会科学实证研究者，保留专门的CS方法入口。

优先关注2022年以来的方法，并保留必要的早期测量基础；当前已收录年份为 **1991–2026**。期刊按首次正式在线发表年归档，卷期差异在条目中说明；会议按会议年。

**纳入：** 构念操作化、文本标注与分歧、合成训练和轻量适配、测量效度与等值、误分类修正、与测量任务直接相关的人机协作。正式期刊、主会、Findings、Industry及Demo可进主目录；官方已接收稿单独标明状态。Workshop、预印本／工作论文与辅助背景单列补充，证据不足单列待核验。

**排除：** 仅展示通用预测性能、模型压缩或分类榜单且无法说明测量相关性的研究；普通AI采用效果、完整科研Agent系统和无方法贡献的应用。金融或ESG文本只是可用场景，不作为独立收录理由。

后续定向增补见主数据incremental_updates及逐篇核验日期，不代表全库重新核验。精选文献目录，不声称系统综述或完整venue-year覆盖。仅发布元数据、原创短评与来源链接；阅读摘要、部分正文和全文分别记录，未独立复现实验。

## At a Glance

| 统计口径 | 数量 |
| --- | ---: |
| 主目录 | 126 |
| 补充 | 35 |
| 待核验（不计入收录） | 0 |
| 去重收录总数 | 161 |
| EDITH基线检索返回的唯一库记录 | 180 |
| EDITH命中后累计收录的研究 | 77 |

## How to Use

- [中文研究地图](docs/research-map.zh.md) · [建议阅读路线](docs/reading-routes.md)
- [CS Related Work](docs/cs-related-work.md) · [20个研究候选与文献对应](docs/candidate-map.md)
- [补充文献](docs/supplementary.md) · [待核验候选](docs/pending.md) · [与现有repos的关系](docs/related-repositories.md)
- [来源与检索边界](docs/sources.md) · [数据字段](docs/metadata.md)
- [JSON主数据](data/papers.json) · [CSV](exports/papers.csv) · [BibTeX](exports/references.bib)

## Browse by Topic

每篇仅有一个主展示主题，以下主目录与补充数分别可相加；交叉标签和阅读路线不重复计数。

| 研究主题 | 主目录 | 补充 |
| --- | ---: | ---: |
| [构念定义与操作化](topics/construct-operationalization.md) | 53 | 5 |
| [文本标注与人工判断](topics/annotation-and-judgment.md) | 17 | 5 |
| [合成数据与小模型适配](topics/synthetic-data-and-adaptation.md) | 14 | 4 |
| [测量验证与可比性](topics/validation-and-comparability.md) | 27 | 11 |
| [测量误差与下游推断](topics/measurement-error-and-inference.md) | 13 | 5 |
| [人机协作与使用条件](topics/human-ai-workflows.md) | 2 | 5 |

## Paper Index

主目录简表；完整作者、方法、适用条件和本轮核验来源在主题详情中。

### 构念定义与操作化

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · MIS Quarterly · 期刊 | [AI-Augmented Content Validation in Behavioral Research: Development and Evaluation of the RATER System](https://aisel.aisnet.org/misq/vol50/iss1/7/)<br>[解读与来源](topics/construct-operationalization.md#pillet-2026-rater) | 直接对应构念定义与语言表述之间的内容效度检验，可为文本测量的操作化设计提供参照。 |
| 2026 · ACL · Industry | [Beyond Instruction Optimization: Multi-Agent Error-Driven Class Description Refinement for LLM-Based Classification](https://aclanthology.org/2026.acl-industry.137/)<br>[解读与来源](topics/construct-operationalization.md#dev-2026-class-description-refinement) | 直接连接概念定义、标签规则和分类误差，适合讨论编码手册如何转为模型可执行的测量规则。 |
| 2026 · ICLR · 主会 | [Counterfactual LLM-based Framework for Measuring Rhetorical Style](https://proceedings.iclr.cc/paper_files/paper/2026/hash/085b4b5d1f81ad9e057ad2b3de922ad4-Abstract-Conference.html)<br>[解读与来源](topics/construct-operationalization.md#qiu-2026-rhetorical-style) | 示范怎样为抽象的文风构念建立相对标尺，并检查量表在多大程度上受内容影响。 |
| 2026 · Management Science · 期刊 | [Intangible Liabilities](https://pubsonline.informs.org/doi/10.1287/mnsc.2023.03619)<br>[解读与来源](topics/construct-operationalization.md#boustanifar-2026-intangible-liabilities) | 把定性披露中的潜在义务转为企业层面的风险变量，并用后续事件检验它是否包含有用信息。 |
| 2026 · Behavior Research Methods · 期刊 | [Measuring complex constructs in large-scale text with computational social mixed methods](https://link.springer.com/article/10.3758/s13428-026-03046-5)<br>[解读与来源](topics/construct-operationalization.md#herderich-2026-complex-constructs) | 直接回答如何从研究构念和编码规则构造文本变量，并让变量误差进入后续分析，而不只优化分类分数。 |
| 2026 · EMNLP · 主会 | [PReMISE: Policy Rubrics as Measurement Specifications for LLM Judges](https://aclanthology.org/2026.emnlp-main.2653/)<br>[解读与来源](topics/construct-operationalization.md#roy-2026-premise) | 把评分细则当作测量定义的一部分，可追踪某项改写改善了哪种指标，以及它是否留下了漏洞。 |
| 2026 · TACL · 期刊 | [Psychometric Item Validation Using Virtual Respondents with Trait-Response Mediators](https://aclanthology.org/2026.tacl-1.63/)<br>[解读与来源](topics/construct-operationalization.md#lim-2026-trait-mediators) | 将题目措辞是否稳定地指向目标特质变成可以反复检验的问题，有助于筛查题项偏离构念的风险。 |
| 2025 · Journal of Marketing Research · 期刊 | [Accounting for Formative and Reflective Topics in Product Review Data for Better Consumer Insights](https://journals.sagepub.com/doi/10.1177/00222437251315745)<br>[解读与来源](topics/construct-operationalization.md#buschken-2025-formative-reflective-topics) | 直接讨论文本变量究竟测量评价的构成因素还是评价本身，提醒预测准确不能替代构念解释。 |
| 2025 · Management Science · 期刊 | [ChatGPT for Textual Analysis? How to Use Generative LLMs in Accounting Research](https://pubsonline.informs.org/doi/10.1287/mnsc.2023.03253)<br>[解读与来源](topics/construct-operationalization.md#de-kok-2025-chatgpt-textual-analysis) | 将 LLM 的操作选择与测量目标和验证责任连接，是从模型能力走向实证变量的实用方法文献。 |
| 2025 · The Quarterly Journal of Economics · 期刊 | [Enlightenment Ideals and Belief in Progress in the Run-up to the Industrial Revolution: A Textual Analysis](https://academic.oup.com/qje/article/141/1/263/8361686)<br>[解读与来源](topics/construct-operationalization.md#almelhem-2025-enlightenment) | 提供了测量历史观念的例子，研究者需要先划分领域语言，再判断同一观念在不同语境中的表达。 |
| 2025 · Management Science · 期刊 | [Measuring Misreporting Incentives and Severity](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.00160)<br>[解读与来源](topics/construct-operationalization.md#cao-2025-misreporting-severity) | 将定性原因编码为类别，再检验这些类别对下游评分的增量价值，适合研究多维构念的合成。 |
| 2025 · Journal of Financial Economics · 期刊 | [Measuring regulatory complexity](https://www.sciencedirect.com/science/article/pii/S0304405X25001941)<br>[解读与来源](topics/construct-operationalization.md#colliard-2025-regulatory-complexity) | 为法规编码提供具体思路。两份篇幅相近的文件可能分别由同一规则的反复使用和多套不同条件组成，使用字数会掩盖这种差别。 |
| 2025 · EMNLP · 主会 | [Measuring scalar constructs in social science with LLMs](https://aclanthology.org/2025.emnlp-main.1635/)<br>[解读与来源](topics/construct-operationalization.md#licht-2025-scalar-constructs) | 测量情绪强度等连续概念时，可以把排序是否合理与分数是否堆积拆开检查，重点复核评分方法分歧最大的文本对。 |
| 2025 · Journal of Political Economy · 期刊 | [More Laws, More Growth? Evidence from US States](https://www.journals.uchicago.edu/doi/10.1086/734874)<br>[解读与来源](topics/construct-operationalization.md#ash-2025-legislative-provisions) | 展示如何把抽象的立法产出落实到逐句可检查的编码规则，并用词数和页数作为替代口径。适用于需要区分文本长度与实质规定数量的研究。 |
| 2025 · Journal of Marketing · 期刊 | [Natural Affect DEtection (NADE): Using Emojis to Infer Emotions from Text](https://journals.sagepub.com/doi/10.1177/00222429251315088)<br>[解读与来源](topics/construct-operationalization.md#hotz-behofsits-2025-nade) | 把情绪强度与简单正负情感区分，连接操作化、弱标记及独立测量验证。 |
| 2025 · The Journal of Finance · 期刊 | [Regulatory Fragmentation](https://onlinelibrary.wiley.com/doi/10.1111/jofi.13423?af=R)<br>[解读与来源](topics/construct-operationalization.md#kalmenovitz-2025-regulatory-fragmentation) | 把监管文本先分主题，再识别每个主题涉及的机构，有助于区分同一问题的多头监管与企业涉及的议题多。 |
| 2025 · The Quarterly Journal of Economics · 期刊 | [The Diffusion of New Technologies](https://academic.oup.com/qje/article/140/2/1299/7959830)<br>[解读与来源](topics/construct-operationalization.md#kalyani-2025-technology-diffusion) | 展示如何在不同用途的语料中追踪同一个技术概念，并把短语出现与岗位和地理信息相连。 |
| 2025 · Information Systems Research · 期刊 | [The ITEM Ontology: A Tool to Elucidate the Anatomy of Psychometric Indicators](https://doi.org/10.1287/isre.2023.0257)<br>[解读与来源](topics/construct-operationalization.md#larsen-2025-item-ontology) | 为构念定义与编码指南的语义拆解提供基础：先说明文本要支持什么判断，再评价分类器能否保留这些条件。 |
| 2025 · The Journal of Finance · 期刊 | [War Discourse and the Cross Section of Expected Stock Returns](https://onlinelibrary.wiley.com/doi/10.1111/jofi.13482)<br>[解读与来源](topics/construct-operationalization.md#hirshleifer-2025-war-cross-section) | 与同组作者的市场总体时间序列研究配读，考察同一类文本信号转为资产暴露度以后，能否区分不同资产的平均收益。 |
| 2024 · Management Science · 期刊 | [A Structural Topic and Sentiment-Discourse Model for Text Analysis](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.00261)<br>[解读与来源](topics/construct-operationalization.md#chen-2024-structural-topic-sentiment-discourse) | 把主题出现程度和主题内部的情感、话语区分为可分析的文本变量，提供从文本表征到统计分析的方法基础。 |
| 2024 · The Journal of Finance · 期刊 | [Business News and Business Cycles](https://onlinelibrary.wiley.com/doi/abs/10.1111/jofi.13377)<br>[解读与来源](topics/construct-operationalization.md#bybee-2024-business-news) | 用报道份额度量媒体注意力，再以外部经济序列检验其信息含量，适合研究怎样从长时段语料构造可解释的指标。 |
| 2024 · Marketing Science · 期刊 | [Can AI and AI-Hybrids Detect Persuasion Skills? Salesforce Hiring with Conversational Video Interviews](https://pubsonline.informs.org/doi/10.1287/mksc.2023.0149)<br>[解读与来源](topics/construct-operationalization.md#chakraborty-2024-persuasion-skills) | 展示如何把理论中的互动、适应和说服能力操作化为可分析变量，适合比较文本特征与多模态测量。 |
| 2024 · The Review of Financial Studies · 期刊 | [War Discourse and Disaster Premium: 160 Years of Evidence from the Stock Market](https://academic.oup.com/rfs/article-abstract/38/2/457/7907594)<br>[解读与来源](topics/construct-operationalization.md#hirshleifer-2024-war-disaster-premium) | 展示如何把稀少的灾难事件转成持续可观测的媒体讨论序列。研究关注同一市场随时间变化的风险溢价。 |
| 2023 · Management Science · 期刊 | [Disclosure Similarity and Future Stock Return Comovement](https://pubsonline.informs.org/doi/10.1287/mnsc.2023.4915)<br>[解读与来源](topics/construct-operationalization.md#dyer-2023-disclosure-similarity) | 分析单位是一对公司。构造相似度时需要说明报告配对、文本清理与比较时点，这些决定会影响预测检验。 |
| 2023 · Journal of Consumer Research · 期刊 | [Epistemological Jangle and Jingle Fallacies in the Consumer–Brand Relationship Subfield: A Call to Action](https://academic.oup.com/jcr/article-abstract/51/2/383/7281359)<br>[解读与来源](topics/construct-operationalization.md#albert-2023-jangle-jingle) | 直接提供从题项文字检验构念重叠与含义分散的应用案例，帮助研究者在建文本变量前区分标签名称、操作定义与实际测量内容；并非只因其营销场景而收录。 |
| 2023 · MIS Quarterly · 期刊 | [Exploiting Expert Knowledge for Assigning Firms to Industries: A Novel Deep Learning Method](https://aisel.aisnet.org/misq/vol47/iss3/10/)<br>[解读与来源](topics/construct-operationalization.md#zhao-2023-expert-industry-assignment) | 示范如何把显式类别定义、分类体系和专家标签同时纳入文本变量构建。 |
| 2023 · The Journal of Finance · 期刊 | [Firm-Level Climate Change Exposure](https://onlinelibrary.wiley.com/doi/abs/10.1111/jofi.13219)<br>[解读与来源](topics/construct-operationalization.md#sautner-2023-climate-exposure) | 展示如何把宽泛的气候暴露拆成不同维度，再利用文本以外的结果检查指标是否有用。 |
| 2023 · The Review of Financial Studies · 期刊 | [Firm-Level Exposure to Epidemic Diseases: COVID-19, SARS, and H1N1](https://academic.oup.com/rfs/article-abstract/36/12/4919/7169147)<br>[解读与来源](topics/construct-operationalization.md#hassan-2023-epidemic-exposure) | 同一个事件可以对应方向不同、渠道不同的暴露指标。把这些维度拆开有助于解释单纯提及次数遗漏的信息。 |
| 2023 · Journal of Marketing Research · 期刊 | [Metaphor-Enabled Marketplace Sentiment Analysis](https://journals.sagepub.com/doi/10.1177/00222437231191526)<br>[解读与来源](topics/construct-operationalization.md#luri-2023-metaphor-enabled-sentiment) | 为文本情感指标补入语境与指向对象，展示定性解释如何参与规模化变量构建。 |
| 2023 · The Review of Financial Studies · 期刊 | [Narrative Asset Pricing: Interpretable Systematic Risk Factors from News Text](https://academic.oup.com/rfs/article-abstract/36/12/4759/7162712)<br>[解读与来源](topics/construct-operationalization.md#bybee-2023-narrative-factors) | 把文本主题和统计因子联系起来，再回到原始报道解释因子所代表的风险，展示了从词语分布到可解释变量的构建过程。 |
| 2023 · Management Science · 期刊 | [Position and Differentiation of Firms in Technology Space](https://pubsonline.informs.org/doi/10.1287/mnsc.2023.00282)<br>[解读与来源](topics/construct-operationalization.md#arts-2023-technology-space) | 直接提出由专利文本到企业层面构念的测量方法，补充从文本表示、样本间相对距离到聚合指标的操作化路径。 |
| 2023 · Journal of Consumer Psychology · 期刊 | [Style, content, and the success of ideas](https://myscp.onlinelibrary.wiley.com/doi/10.1002/jcpy.1346)<br>[解读与来源](topics/construct-operationalization.md#boghrati-2023-style-content) | 提供了把抽象的表达风格转为可观测词类特征的例子，适合讨论指标与内容之间的区分。 |
| 2023 · Management Science · 期刊 | [Text-Based Measure of Supply Chain Risk Exposure](https://pubsonline.informs.org/doi/10.1287/mnsc.2023.4927)<br>[解读与来源](topics/construct-operationalization.md#wu-2023-supply-chain-risk) | 提供从领域词表扩展到企业级变量的例子，尤其适合学习如何检查指标是否混入其他风险。 |
| 2023 · Journal of Financial Economics · 期刊 | [The colour of finance words](https://www.sciencedirect.com/science/article/abs/pii/S0304405X22002422)<br>[解读与来源](topics/construct-operationalization.md#garcia-2023-colour-finance-words) | 如果把市场反应作为训练标签，生成的文本分数更贴近价格相关信息。要把它解释为说话者情绪，还需用独立的人类判断或其他测量做验证。 |
| 2023 · The Journal of Finance · 期刊 | [The Global Impact of Brexit Uncertainty](https://onlinelibrary.wiley.com/doi/10.1111/jofi.13293)<br>[解读与来源](topics/construct-operationalization.md#hassan-2023-brexit-uncertainty) | 同一场冲击下，预期方向与风险大小可以分别编码。该设计便于考察文本变量究竟反映坏消息还是前景不确定。 |
| 2023 · Management Science · 期刊 | [The Number of Estimates in Footnotes and Accruals](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.4659)<br>[解读与来源](topics/construct-operationalization.md#chen-2023-footnote-estimates) | 展示了如何用限定文本位置和词义的简单计数构造代理变量，并用会计数据检验预期关系。 |
| 2022 · Journal of Marketing Research · 期刊 | [Beyond Sentiment: The Value and Measurement of Consumer Certainty in Language](https://journals.sagepub.com/doi/abs/10.1177/00222437221134802)<br>[解读与来源](topics/construct-operationalization.md#rocklage-2022-certainty-lexicon) | 展示同一文本中需要区分态度方向与态度确定性等不同构念，并将工具开发与多种验证情境相结合。 |
| 2022 · Management Science · 期刊 | [Climate Change Concerns and the Performance of Green vs. Brown Stocks](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.4636)<br>[解读与来源](topics/construct-operationalization.md#ardia-2022-media-climate-concerns) | 在多来源新闻测量中，先检查各媒体的主题与语气分布，有助于减少来源构成变化对聚合指标的影响。 |
| 2022 · Information Systems Research · 期刊 | [Getting Personal: A Deep Learning Artifact for Text-Based Measurement of Personality](https://pubsonline.informs.org/doi/10.1287/isre.2022.1111)<br>[解读与来源](topics/construct-operationalization.md#yang-2022-deepperson) | 直接连接心理构念、文本测量和下游应用，同时展示伪标签与领域适配在测量模型中的作用。 |
| 2022 · Management Science · 期刊 | [Measuring Founding Strategy](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.4369)<br>[解读与来源](topics/construct-operationalization.md#guzman-2022-measuring-founding-strategy) | 收录依据是构念到文本距离指标的明确映射及外部预测检验，不仅是创业应用场景。 |
| 2022 · Journal of Financial Economics · 期刊 | [Real-time price discovery via verbal communication: Method and application to Fedspeak](https://www.sciencedirect.com/science/article/pii/S0304405X21005109)<br>[解读与来源](topics/construct-operationalization.md#gomez-cram-2022-verbal-price-discovery) | 把语句指向的具体政策变化编码到时间窗口，可与词汇出现或语气指标比较，检验各指标捕捉的信息。 |
| 2022 · Information Systems Research · 期刊 | [sDTM: A Supervised Bayesian Deep Topic Model for Text Analytics](https://pubsonline.informs.org/doi/10.1287/isre.2022.1124)<br>[解读与来源](topics/construct-operationalization.md#yang-2022-sdtm) | 直接讨论文本主题变量的构造误差如何影响后续分析，可用于比较无监督与有监督的操作化方式。 |
| 2022 · Management Science · 期刊 | [The Opposing Effects of Complexity and Information Content on Uncertainty Dynamics: Evidence from 10-K Filings](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.4615)<br>[解读与来源](topics/construct-operationalization.md#bae-2022-complexity-information) | 说明单一篇幅指标可能混合多种构念，可以通过章节功能、主题和披露后的时间变化来检验区分度。 |
| 2022 · Management Science · 期刊 | [“Let Me Get Back to You”—A Machine Learning Approach to Measuring NonAnswers](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.4597)<br>[解读与来源](topics/construct-operationalization.md#barth-2022-nonanswers) | 把回答是否提供所问信息转化为可检查的短语词表，适合研究怎样从问答材料提取信息披露行为。 |
| 2020 · Marketing Science · 期刊 | [Improving Text Analysis Using Sentence Conjunctions and Punctuation](https://pubsonline.informs.org/doi/10.1287/mksc.2019.1214)<br>[解读与来源](topics/construct-operationalization.md#buschken-2020-sentence-conjunctions) | 说明文本表示和预处理会改变可得到的测量信息，并为消费者评价主题测量提供结构化方法。 |
| 2019 · MIS Quarterly · 期刊 | [Operationalizing Regulatory Focus in the Digital Age: Evidence from an E-Commerce Context](https://aisel.aisnet.org/misq/vol43/iss3/5/)<br>[解读与来源](topics/construct-operationalization.md#wu-2019-regulatory-focus) | 提供理论构念、文本指标、独立问卷验证与下游分析相衔接的实证案例。 |
| 2019 · Journal of Consumer Psychology · 期刊 | [The Importance of Construct Validity in Consumer Research](https://myscp.onlinelibrary.wiley.com/doi/10.1002/jcpy.1145)<br>[解读与来源](topics/construct-operationalization.md#mochon-2019-construct-validity) | 为文本变量命名和解释提供概念警示：标签与理论术语相同，不代表测量对象一致。 |
| 2019 · Journal of Marketing · 期刊 | [Uniting the Tribes: Using Text for Marketing Insight](https://journals.sagepub.com/doi/abs/10.1177/0022242919873106)<br>[解读与来源](topics/construct-operationalization.md#berger-2019-uniting-tribes) | 适合作为研究地图导读，把文本信号的来源、解释目标、测量方法和验证要求放在同一框架中。 |
| 2018 · MIS Quarterly · 期刊 | [Text Analytics to Support Sense-Making in Social Media: A Language-Action Perspective](https://aisel.aisnet.org/misq/vol42/iss2/6/)<br>[解读与来源](topics/construct-operationalization.md#abbasi-2018-language-action) | 说明应依据理论明确文本要表达的行动或意图维度，再设计特征及验证任务，超越单纯词义归类。 |
| 2018 · Journal of Consumer Research · 期刊 | [What Happens in Vegas Stays on TripAdvisor? A Theory and Technique to Understand Narrativity in Consumer Reviews](https://doi.org/10.1093/jcr/ucy067)<br>[解读与来源](topics/construct-operationalization.md#van-laer-2018-narrativity) | 展示理论概念、可编码特征、计算测量及外部验证之间的对应，适合作为构念操作化案例。 |
| 2017 · Journal of Consumer Research · 期刊 | [Automated Text Analysis for Consumer Research](https://academic.oup.com/jcr/article/44/6/1274/4283031)<br>[解读与来源](topics/construct-operationalization.md#humphreys-2017-automated-text-analysis) | 为由研究问题和构念定义出发选择文本方法提供导读，并提示自然文本的生态效度与适用边界。 |
| 2011 · MIS Quarterly · 期刊 | [Measurement and Meaning in Information Systems and Organizational Research: Methodological and Philosophical Foundations](https://aisel.aisnet.org/misq/vol35/iss2/4/)<br>[解读与来源](topics/construct-operationalization.md#bagozzi-2011-measurement-meaning) | 作为测量基础，帮助先界定构念及指标关系，再决定文本特征是否能支持所声称的变量含义。 |
| 2011 · The Journal of Finance · 期刊 | [When Is a Liability Not a Liability? Textual Analysis, Dictionaries, and 10-Ks](https://doi.org/10.1111/j.1540-6261.2010.01625.x)<br>[解读与来源](topics/construct-operationalization.md#loughran-2011-financial-dictionaries) | 以领域语义说明同一词语的含义不能直接跨情境迁移，是制定编码规则和检验文本测量边界的基础案例。 |


### 文本标注与人工判断

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · EMNLP · 主会 | [Annotators of a Feather FLOCKE Together: A Framework to Analyze Latent Group Patterns Based on Annotator Behavior](https://aclanthology.org/2026.emnlp-main.2665/)<br>[解读与来源](topics/annotation-and-judgment.md#valer-2026-flocke) | 可以找出多数票掩盖的稳定分歧，并回查是编码规则含糊还是不同群体对同一条目的判断不同。 |
| 2026 · EMNLP · 主会 | [Beyond Consensus: Perspectivist Modeling and Evaluation of Annotator Disagreement in NLP](https://aclanthology.org/2026.emnlp-main.2370/)<br>[解读与来源](topics/annotation-and-judgment.md#xu-2026-beyond-consensus) | 建变量前先决定目标是多数人的判断、各选项所占比例，还是特定人群的看法。这会直接改变验证指标。 |
| 2026 · EMNLP Findings · Findings | [Can LLM Annotators Match Human Consistency? Benchmarking Human Agreement and Optimizing Multi-Agent with Contrastive Knowledge](https://aclanthology.org/2026.findings-emnlp.1182/)<br>[解读与来源](topics/annotation-and-judgment.md#ke-2026-annotator-consistency) | 可把边界样本上的合理分歧与明确错标区分开，再检查增补规则带来的变化。 |
| 2026 · LREC · 主会 | [Counting on Consensus: Selecting the Right Inter-Annotator Agreement Metric for NLP Annotation and Evaluation](https://aclanthology.org/2026.lrec-1.347/)<br>[解读与来源](topics/annotation-and-judgment.md#james-2026-counting-consensus) | 设计编码手册时，先说明两名标注者可能在哪些地方产生分歧，再选能反映这种分歧的统计量，同时报告估计的不确定性。 |
| 2026 · IJCNLP-AACL · Findings | [Hidden Consensus: Preference-Validity Compression in Human Feedback](https://aclanthology.org/2026.findings-aacl.48/)<br>[解读与来源](topics/annotation-and-judgment.md#chua-2026-hidden-consensus) | 为文本标注中的分歧保留和聚合规则提供诊断案例，提醒单一共识标签未必对应想测量的概念。 |
| 2026 · EMNLP · 主会 | [Human Label Variation as Stable Signal: Learning Annotator-Specific Explanation Behavior via Cross-Annotator Preference Optimization](https://aclanthology.org/2026.emnlp-main.319/)<br>[解读与来源](topics/annotation-and-judgment.md#chen-2026-stable-label-variation) | 同一个标签可能基于不同理由。保留解释有助于检查标注者是否在使用同一判断标准。 |
| 2026 · ACL · 主会 | [Label and Explanation Variation in LLM-Based Annotation: a Case Study in Natural Language Inference](https://aclanthology.org/2026.acl-long.752/)<br>[解读与来源](topics/annotation-and-judgment.md#kulmizev-2026-label-variation) | 评估多次生成能否代表多个标注者时，还需逐题对照分歧位置和理由。 |
| 2026 · EMNLP · 主会 | [Systematic Failure Analysis of Open-Weight LLM Annotators for Classification Tasks: Taxonomy, Uncertainty Signals, and Deployment Boundaries](https://aclanthology.org/2026.emnlp-main.2037/)<br>[解读与来源](topics/annotation-and-judgment.md#hossain-2026-annotation-failures) | 把提示之间的一致程度和对照标签的正确率分开检查，有助于决定哪些样本应交给人工复核。 |
| 2026 · IJCNLP-AACL · 主会 | [Twenty-Five Years of Inter-Annotator Agreement in NLP: A Systematic Survey of Trends, Metrics, and Reporting Practices](https://aclanthology.org/2026.aacl-long.27/)<br>[解读与来源](topics/annotation-and-judgment.md#al-khalifa-2026-iaa-reporting) | 记录标签尺度、标注人数和系数假设，并提供区间估计，方便读者判断不同数据集的一致性能否比较。 |
| 2026 · ICLR · 主会 | [Verification and Co-Alignment via Heterogeneous Consistency for Preference-Aligned LLM Annotations](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f719b8ca81221f380836e573d479c223-Abstract-Conference.html)<br>[解读与来源](topics/annotation-and-judgment.md#chen-2026-hcc-annotation) | 给出主观编码任务的复核线索，可用来决定哪些文本需要优先检查。 |
| 2025 · MIS Quarterly · 期刊 | [Automating in High-Expertise, Low-Label Environments: Evidence-Based Medicine by Expert-Augmented Few-Shot Learning](https://aisel.aisnet.org/misq/vol49/iss3/12/)<br>[解读与来源](topics/annotation-and-judgment.md#liu-2025-fastsr) | 为高专业知识、少量标签场景的文本变量提取提供专家参与和多任务设计案例。 |
| 2025 · MIS Quarterly · 期刊 | [Mitigating Bias in Hate Speech Detection with a Small Number of Expert Annotations: A Prompt-Based Learning Approach](https://aisel.aisnet.org/misq/vol49/iss4/14/)<br>[解读与来源](topics/annotation-and-judgment.md#wei-2025-expert-hate-speech) | 说明标注者知识与群体语言背景会改变标签含义，适合讨论如何建立可靠测量参照。 |
| 2025 · Journal of Marketing · 期刊 | [New Tools, New Rules: A Practical Guide to Effective and Responsible Generative AI Use for Surveys and Experiments in Research](https://journals.sagepub.com/doi/10.1177/00222429251349882)<br>[解读与来源](topics/annotation-and-judgment.md#blanchard-2025-new-tools-new-rules) | 直接服务于非结构化回答编码与测量验证，按文本测量问题独立纳入；在LLM统计库仍作为实践指南补充，两个目录口径不同。 |
| 2024 · ACL · 主会 | [VariErr NLI: Separating Annotation Error from Human Label Variation](https://aclanthology.org/2024.acl-long.123/)<br>[解读与来源](topics/annotation-and-judgment.md#weber-genzel-2024-varierr) | 提供把低一致性拆成标注错误与有效观点差异的可操作程序，适用于构建更可靠的测量参照。 |
| 2022 · TACL · 期刊 | [Investigating Reasons for Disagreement in Natural Language Inference](https://aclanthology.org/2022.tacl-1.78/)<br>[解读与来源](topics/annotation-and-judgment.md#jiang-2022-nli-disagreement) | 提醒文本测量先诊断不一致来源，再决定修订规则、清洗错误或保留多种判断。 |
| 2022 · EMNLP · 主会 | [The “Problem” of Human Label Variation: On Ground Truth in Data, Modeling and Evaluation](https://aclanthology.org/2022.emnlp-main.731/)<br>[解读与来源](topics/annotation-and-judgment.md#plank-2022-human-label-variation) | 为主观文本测量为何保留分歧、如何选择标签聚合与评价目标提供概念框架。 |
| 1991 · Journal of Consumer Research · 期刊 | [Content-Analysis Research: An Examination of Applications with Directives for Improving Research Reliability and Objectivity](https://academic.oup.com/jcr/article/18/2/243/1786851)<br>[解读与来源](topics/annotation-and-judgment.md#kolbe-1991-content-analysis) | 为人工标注基准和编码流程的质量控制提供基础，提醒自动化测量也不能忽略参照标签的形成过程。 |


### 合成数据与小模型适配

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · EMNLP Findings · Findings | [A Framework for Generating Valid Context-Specific Benchmarks through Expert Guidance](https://aclanthology.org/2026.findings-emnlp.2292/)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#truong-2026-context-validity) | 将研究定义与生成文本要覆盖的情境联系起来，便于辨别合成测试集遗漏了哪些场景。 |
| 2026 · EACL Findings · Findings | [Better as Generators Than Classifiers: Leveraging LLMs and Synthetic Data for Low-Resource Multilingual Classification](https://aclanthology.org/2026.findings-eacl.148/)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#pecher-2026-generators-classifiers) | 连接低资源语言的文本变量构造与小模型部署，也为跨语言测量流程选择提供方法证据。 |
| 2026 · Information Systems Research · 期刊 | [Reference Aware Delexicalization (RAD) Framework: Theory Driven Artificial Intelligence Modeling for Domain Generalization](https://doi.org/10.1287/isre.2023.0457)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#suntwal-2026-rad) | 为理论知识如何进入训练数据设计提供直接方法近邻，可用于比较语义约束增强与单纯扩充数据的差别。 |
| 2024 · ACL Findings · Findings | [Better Synthetic Data by Retrieving and Transforming Existing Datasets](https://aclanthology.org/2024.findings-acl.385/)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#gandhi-2024-datatune) | 为避免从空白提示生成单调样本提供替代路径，也适合讨论既有语料如何转化为新编码任务的训练材料。 |
| 2024 · ACL Findings · Findings | [Don’t Augment, Rewrite? Assessing Abusive Language Detection with Synthetic Data](https://aclanthology.org/2024.findings-acl.669/)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#casula-2024-rewrite-abusive-language) | 展示保留任务含义同时改变文本表面的数据改造策略，可用于讨论共享困难下的分类器训练和外部验证。 |
| 2024 · NAACL Findings · Findings | [GOLD: Generalized Knowledge Distillation via Out-of-Distribution-Guided Language Data Generation](https://aclanthology.org/2024.findings-naacl.272/)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#gholami-2024-gold) | 为稀有或边界文本类别的合成采样提供机制，可用于检验生成数据是否只覆盖容易样本。 |
| 2024 · EACL · 主会 | [The Parrot Dilemma: Human-Labeled vs. LLM-augmented Data in Classification Tasks](https://aclanthology.org/2024.eacl-short.17/)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#moller-2024-parrot-dilemma) | 为研究者选择人工标注、合成补样或直接 LLM 编码提供任务层面的对照，而非仅看生成成本。 |
| 2023 · ACL Findings · Findings | [Distilling Step-by-Step! Outperforming Larger Language Models with Less Training Data and Smaller Model Sizes](https://aclanthology.org/2023.findings-acl.507/)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#hsieh-2023-distilling-step-by-step) | 为将研究者定义的判断任务压缩为可部署分类器提供训练方法，并提示保留判断理由可能有助于学习。 |
| 2023 · EMNLP System Demonstrations · System Demonstrations | [Prompt2Model: Generating Deployable Models from Natural Language Instructions](https://aclanthology.org/2023.emnlp-demo.38/)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#viswanathan-2023-prompt2model) | 可作为把编码规则实现为小模型的系统入口，也便于讨论生成训练集和验证集的职责。 |
| 2023 · EMNLP · 主会 | [Synthetic Data Generation with Large Language Models for Text Classification: Potential and Limitations](https://aclanthology.org/2023.emnlp-main.647/)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#li-2023-synthetic-data-limitations) | 帮助判断哪些文本变量适合用合成样本构建，以及哪些主观构念更需要独立人工参照。 |
| 2023 · EMNLP · 主会 | [TrueTeacher: Learning Factual Consistency Evaluation with Large Language Models](https://aclanthology.org/2023.emnlp-main.127/)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#gekhman-2023-trueteacher) | 提供将昂贵的语言判断蒸馏为专用测量模型的实例，强调训练错误类型应接近实际待测文本。 |
| 2022 · TACL · 期刊 | [Generate, Annotate, and Learn: NLP with Synthetic Text](https://aclanthology.org/2022.tacl-1.48/)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#he-2022-generate-annotate-learn) | 帮助区分生成分布与标注规则两个误差来源，并为自动标注训练流程提供清晰的模块划分。 |
| 2022 · EMNLP Findings · Findings | [ProGen: Progressive Zero-shot Dataset Generation via In-context Feedback](https://aclanthology.org/2022.findings-emnlp.269/)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#ye-2022-progen) | 直接提供按学生模型反馈改进合成分类语料的早期方法入口，适合与随机扩充和主动标注比较。 |
| 2022 · EMNLP · 主会 | [ZeroGen: Efficient Zero-shot Learning via Dataset Generation](https://aclanthology.org/2022.emnlp-main.801/)<br>[解读与来源](topics/synthetic-data-and-adaptation.md#ye-2022-zerogen) | 提供从零样本任务定义到小分类器的基本路径，是后续反馈式生成和数据改造研究的比较基线。 |


### 测量验证与可比性

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · AIME-Con · 主会 | [A Validity Argument Framework for Automated Item Generation Systems](https://aclanthology.org/2026.aimecon-main.57/)<br>[解读与来源](topics/validation-and-comparability.md#kim-2026-item-validity) | 为生成题目建立验证步骤，提醒研究者同时核对文本特征、构念定义和实际作答表现。 |
| 2026 · ICML · 主会 | [Beyond Benchmarks: Toward Causally Faithful Evaluation of Large Language Models](https://proceedings.mlr.press/v306/tian26d.html)<br>[解读与来源](topics/validation-and-comparability.md#tian-2026-evaluation-attribution) | 为把文本回答汇总成模型能力指标提供敏感性检查，帮助识别哪些评分差异来自题目与测评条件。 |
| 2026 · EMNLP Findings · Findings | [Can LLMs Reliably Identify Causal Conclusions in Scientific Literature? A Multidisciplinary Evaluation](https://aclanthology.org/2026.findings-emnlp.597/)<br>[解读与来源](topics/validation-and-comparability.md#ko-2026-causal-conclusions) | 若用这类标签比较各领域提出因果主张的比例，应先分领域检查误报能否解释观察到的差异。 |
| 2026 · EMNLP · 主会 | [Deriving Necessary Validity Requirements for Evaluating the Consistency of LLM Responses](https://aclanthology.org/2026.emnlp-main.2692/)<br>[解读与来源](topics/validation-and-comparability.md#ljapunov-2026-consistency-validity) | 研究者用回答文本构造一致性变量时，可以据此判断分数是否混入了答对题目或遵守格式的能力。 |
| 2026 · EMNLP · 主会 | [Is Peer Review Really in Decline? Analyzing Review Quality across Venues and Time](https://aclanthology.org/2026.emnlp-main.1273/)<br>[解读与来源](topics/validation-and-comparability.md#kuznetsov-2026-review-quality) | 跨年份比较前要说明哪些维度代表有用性，并检验不同评分方式与人工判断是否一致。 |
| 2026 · ICLR · 主会 | [Is Your Paper Being Reviewed by an LLM? Benchmarking AI Text Detection in Peer Review](https://proceedings.iclr.cc/paper_files/paper/2026/hash/64592277a1cbb02ed6e26b6e9e5f458c-Abstract-Conference.html)<br>[解读与来源](topics/validation-and-comparability.md#yu-2026-review-detection) | 说明把文本来源编码为二元变量时，需验证判定阈值并明确如何处理混合写作。 |
| 2026 · AACL-IJCNLP · 主会 | [LLM-Generated Social-Desirability Ratings for Forced-Choice Questionnaire Construction: A Preregistered Downstream Validation](https://aclanthology.org/2026.aacl-long.179/)<br>[解读与来源](topics/validation-and-comparability.md#furukawa-2026-downstream-rating-validation) | 将题项文字的模型评分、量表构建和下游测量分开检验，直接回应文本判断一致性是否足以支持变量替代。 |
| 2026 · EMNLP · 主会 | [Rating the Raters: Rasch Measurement Theory for LLM Evaluation](https://aclanthology.org/2026.emnlp-main.735/)<br>[解读与来源](topics/validation-and-comparability.md#sachdeva-2026-rating-raters) | 多面向 Rasch 模型可以分别检查评分者和题项的差异，帮助判断两个标注来源的分数能否共用一个尺度。 |
| 2026 · EMNLP · 主会 | [Who Annotates in NLP? A Large-scale Assessment of Human Annotation Reporting between 2018 and 2025](https://aclanthology.org/2026.emnlp-main.396/)<br>[解读与来源](topics/validation-and-comparability.md#kunilovskaya-2026-annotation-reporting) | 可按任务核对评判者的资格、培训与裁决程序，判断两批标签是否有足够依据合并。 |
| 2025 · The Review of Financial Studies · 期刊 | [Dissecting Corporate Culture Using Generative AI](https://academic.oup.com/rfs/article/39/1/253/8269787)<br>[解读与来源](topics/validation-and-comparability.md#li-2025-stakeholder-culture) | 展示如何保留评价者的身份以及评价理由，再比较同一企业在不同文本来源中的文化描述。读者可以据此判断合并多方评价会丢失哪些信息。 |
| 2025 · The Review of Financial Studies · 期刊 | [Does Finance Benefit Society? A Language Embedding Approach](https://academic.oup.com/rfs/article/39/5/1227/8045328)<br>[解读与来源](topics/validation-and-comparability.md#jha-2025-finance-sentiment) | 展示如何用语义表示构造跨语言、跨时期的态度指标，以及为什么需要从语料内外分别验证。 |
| 2025 · Management Science · 期刊 | [The News in Earnings Announcement Disclosures: Capturing Word Context Using LLM Methods](https://pubsonline.informs.org/doi/10.1287/mnsc.2024.05417)<br>[解读与来源](topics/validation-and-comparability.md#siano-2025-earnings-news) | 展示如何为新的文本变量设置词典、其他模型和结构化财务指标三类比较基准，检查它提供了多少额外信息。 |
| 2024 · Journal of Financial Economics · 期刊 | [Political polarization in financial news](https://www.sciencedirect.com/science/article/pii/S0304405X24000394)<br>[解读与来源](topics/validation-and-comparability.md#goldman-2024-financial-news-polarization) | 把选材和行文语气拆开，能看出只在已刊文章中统计正面词会遗漏哪些信息。 |
| 2024 · Management Science · 期刊 | [The Use and Usefulness of Big Data in Finance: Evidence from Financial Analysts](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.02659)<br>[解读与来源](topics/validation-and-comparability.md#chi-2024-alternative-data-analysts) | 把关键词命中与人工确认分成两步，可以查出仅仅提到供应商造成的误判。 |
| 2023 · MIS Quarterly · 期刊 | [Extracting Actionable Insights from Text Data: A Stable Topic Model Approach](https://aisel.aisnet.org/misq/vol47/iss3/3/)<br>[解读与来源](topics/validation-and-comparability.md#yang-2023-stable-lda) | 连接文本变量的重复性与后续实证结论，是评估主题测量稳定性的直接方法文献。 |
| 2023 · Journal of Consumer Psychology · 期刊 | [PassivePy: A tool to automatically identify passive voice in big text data](https://doi.org/10.1002/jcpy.1377)<br>[解读与来源](topics/validation-and-comparability.md#sepehri-2023-passivepy) | 提供从明确语言特征、可复用工具到独立人工验证的实例，帮助区分可观测语言现象与更抽象的研究构念。 |
| 2022 · The Review of Financial Studies · 期刊 | [Cybersecurity Risk](https://doi.org/10.1093/rfs/hhac024)<br>[解读与来源](topics/validation-and-comparability.md#florackis-2022-cybersecurity-risk) | 可用行业差异与后续事件分别检查文本分数是否符合预期，以及它能否预测研究关心的事件。 |
| 2022 · American Economic Review · 期刊 | [Measuring Geopolitical Risk](https://www.aeaweb.org/articles?id=10.1257/aer.20191823)<br>[解读与来源](topics/validation-and-comparability.md#caldara-2022-geopolitical-risk) | 提供定义、词汇规则、文本聚合和独立核查相衔接的可复用测量案例；纳入依据是指标构造与验证贡献。 |
| 2022 · NAACL · 主会 | [Time Waits for No One! Analysis and Challenges of Temporal Misalignment](https://aclanthology.org/2022.naacl-main.435/)<br>[解读与来源](topics/validation-and-comparability.md#luu-2022-temporal-misalignment) | 支持文本测量按时间外推单独验证，并把模型更新与跨期可比性问题纳入设计。 |
| 2021 · Management Science · 期刊 | [Disclosure Sentiment: Machine Learning vs. Dictionary Methods](https://pubsonline.informs.org/doi/10.1287/mnsc.2021.4156)<br>[解读与来源](topics/validation-and-comparability.md#frankel-2021-disclosure-sentiment) | 为金融词典法提供直接对照，帮助读者判断情绪指标换到另一类披露文本后能否保持效用。作为验证方法基础保留。 |
| 2021 · EMNLP Findings · Findings | [Temporal Adaptation of BERT and Performance on Downstream Document Classification: Insights from Social Media](https://aclanthology.org/2021.findings-emnlp.206/)<br>[解读与来源](topics/validation-and-comparability.md#rottger-2021-temporal-adaptation) | 为纵向文本测量提供直接提醒：识别语言变化与维持分类可比性不是同一问题，应使用时间划分的任务验证。 |
| 2021 · Management Science · 期刊 | [Tone at the Bottom: Measuring Corporate Misconduct Risk from the Text of Employee Reviews](https://pubsonline.informs.org/doi/10.1287/mnsc.2021.4211)<br>[解读与来源](topics/validation-and-comparability.md#campbell-2021-employee-reviews) | 把难以观察的组织风险与后续行为记录相对照，可用于区分文本指标的增量预测价值和构念解释。 |
| 2020 · ACL · 主会 | [Beyond Accuracy: Behavioral Testing of NLP Models with CheckList](https://aclanthology.org/2020.acl-main.442/)<br>[解读与来源](topics/validation-and-comparability.md#ribeiro-2020-checklist) | 把文本测量验证从单一准确率扩展到预先定义的能力、应保持不变的改写与应改变判断的情形。 |
| 2020 · EMNLP Findings · Findings | [Evaluating Models’ Local Decision Boundaries via Contrast Sets](https://aclanthology.org/2020.findings-emnlp.117/)<br>[解读与来源](topics/validation-and-comparability.md#gardner-2020-contrast-sets) | 适合把构念边界转为成对测试：只有目标含义变化时，测量结果是否按预期改变。 |
| 2013 · Political Analysis · 期刊 | [Text as Data: The Promise and Pitfalls of Automatic Content Analysis Methods for Political Texts](https://www.cambridge.org/core/journals/political-analysis/article/text-as-data-the-promise-and-pitfalls-of-automatic-content-analysis-methods-for-political-texts/F7AAC8B2909441603FEB25C156448F20)<br>[解读与来源](topics/validation-and-comparability.md#grimmer-2013-text-as-data) | 为整条文本测量链提供方法论起点：统计拟合良好不能单独确定变量的理论含义。 |
| 2001 · MIS Quarterly · 期刊 | [Validation in Information Systems Research: A State-of-the-Art Assessment](https://aisel.aisnet.org/misq/vol25/iss1/1/)<br>[解读与来源](topics/validation-and-comparability.md#boudreau-2001-validation-is) | 提供评估测量论证是否完整的基础框架，可用于审查文本变量是否只有预测成绩而缺乏构念证据。 |
| 2000 · Organizational Research Methods · 期刊 | [A Review and Synthesis of the Measurement Invariance Literature: Suggestions, Practices, and Recommendations for Organizational Research](https://journals.sagepub.com/doi/10.1177/109442810031002)<br>[解读与来源](topics/validation-and-comparability.md#vandenberg-2000-measurement-invariance) | 为比较不同群体、时期或语言中的文本分数提供测量可比性基础，避免把测量机制差异误解为构念差异。 |


### 测量误差与下游推断

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · ICML · 主会 | [Efficient Inference for Noisy LLM-as-a-Judge Evaluation](https://proceedings.mlr.press/v306/chen26cq.html)<br>[解读与来源](topics/measurement-error-and-inference.md#chen-2026-noisy-judge-inference) | 直接服务于把文本分类标签聚合为总体比例或均值时的误差校正；连接有限人工标注、代理标签与下游统计量，不是只比较分类榜单或因为其他库已有收录。 |
| 2026 · ICML · 主会 | [Generative Augmented Inference](https://proceedings.mlr.press/v306/lu26am.html)<br>[解读与来源](topics/measurement-error-and-inference.md#lu-2026-generative-augmented-inference) | 说明自动标注怎样进入后续推断，特别是如何保留人工判断作为目标并利用模型输出提高精度。 |
| 2026 · ICML · 主会 | [How to Correctly Report LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/lee26bl.html)<br>[解读与来源](topics/measurement-error-and-inference.md#lee-2026-judge-score-correction) | 用自动标签估算一类文本所占比例时，可以借此设计人工复核样本，并评估复核预算如何影响区间宽度。 |
| 2026 · ICLR · 主会 | [Noisy but Valid: Robust Statistical Evaluation of LLMs with Imperfect Judges](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08a67eb74bfb9ded9e949dd52973e997-Abstract-Conference.html)<br>[解读与来源](topics/measurement-error-and-inference.md#feng-2026-noisy-but-valid) | 显示如何把文本标签的测量误差和校准样本的不确定性一并带入总体判断。 |
| 2026 · ICML · 主会 | [Quantifying Biases in LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/dubois26a.html)<br>[解读与来源](topics/measurement-error-and-inference.md#dubois-2026-autograder-bias) | 把模型评分变成研究变量前，可以检验不同来源的文本是否仅因篇幅等特征获得不同分数。 |
| 2025 · MIS Quarterly · 期刊 | [Correcting Measurement Error in Regression Models with Variables Constructed from Aggregated Output of Data Mining Models](https://aisel.aisnet.org/misq/vol49/iss1/6/)<br>[解读与来源](topics/measurement-error-and-inference.md#qiao-2025-aggregated-measurement-error) | 覆盖评论情感等个体预测聚合为产品或组织变量后的测量误差，补充逐条标签校正。 |
| 2025 · Marketing Science · 期刊 | [Frontiers: How Much Influencer Marketing Is Undisclosed? Evidence from Twitter](https://pubsonline.informs.org/doi/abs/10.1287/mksc.2024.0838)<br>[解读与来源](topics/measurement-error-and-inference.md#ershov-2025-undisclosed-sponsorship) | 将代理标签、文本分类和总体占比估计连起来。借此可以检查正负样本怎样选取，以及错分如何传导到最终变量。 |
| 2024 · Management Science · 期刊 | [Measuring Investor Attention Using Google Search](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.02174)<br>[解读与来源](topics/measurement-error-and-inference.md#dehaan-2024-ticker-search) | 用查询后行为验证短文本的实际意图，并检验误分类是否与企业特征有关，可用于判断测量误差如何影响后续回归。 |
| 2024 · Marketing Science · 期刊 | [Using Text Analysis in Parallel Mediation Analysis](https://pubsonline.informs.org/doi/10.1287/mksc.2023.0045)<br>[解读与来源](topics/measurement-error-and-inference.md#zhang-2024-text-parallel-mediation) | 直接把开放式回答转为中介变量，并连接文本变量构建与下游统计分析。 |
| 2023 · Science · 期刊 | [Prediction-powered inference](https://doi.org/10.1126/science.adi6000)<br>[解读与来源](topics/measurement-error-and-inference.md#angelopoulos-2023-prediction-powered-inference) | 为文本变量的验证预算提供推断起点：独立标签既用于检查分类质量，也可用于校正估计。 |
| 2023 · NeurIPS · 主会 | [Using Imperfect Surrogates for Downstream Inference: Design-based Supervised Learning for Social Science Applications of Large Language Models](https://papers.neurips.cc/paper_files/paper/2023/hash/d862f7f5445255090de13b825b880d59-Abstract-Conference.html)<br>[解读与来源](topics/measurement-error-and-inference.md#egami-2023-imperfect-surrogates) | 直接回答如何把 LLM 或其他分类器的代理标签用于统计推断，而不只评价标签预测准确率。 |
| 2021 · Information Systems Research · 期刊 | [Correcting Misclassification Bias in Regression Models with Variables Generated via Data Mining](https://pubsonline.informs.org/doi/10.1287/isre.2020.0977)<br>[解读与来源](topics/measurement-error-and-inference.md#qiao-2021-misclassification-bias) | 直接处理从文本分类标签到回归推断的误差传播，区分预测指标与目标参数精度。 |
| 2018 · Information Systems Research · 期刊 | [Mind the Gap: Accounting for Measurement Error and Misclassification in Variables Generated via Data Mining](https://pubsonline.informs.org/doi/10.1287/isre.2017.0727)<br>[解读与来源](topics/measurement-error-and-inference.md#yang-2018-mind-the-gap) | 为把文本预测分数当作观测变量的实证研究提供误差诊断和校正入口。 |


### 人机协作与使用条件

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2025 · ACL Findings · Findings | [Just Put a Human in the Loop? Investigating LLM-Assisted Annotation for Subjective Tasks](https://aclanthology.org/2025.findings-acl.1323/)<br>[解读与来源](topics/human-ai-workflows.md#schroeder-2025-human-loop-annotation) | 直接说明人工复核未必形成独立的测量标准，适合设计盲审、独立金标准和避免评估循环的工作流。 |
| 2023 · Management Science · 期刊 | [Reciprocal Human-Machine Learning: A Theory and an Instantiation for the Case of Message Classification](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.03518)<br>[解读与来源](topics/human-ai-workflows.md#teeni-2023-reciprocal-learning) | 将专家概念化、模型分类与反馈修订置于同一流程，可用于理解人工判断如何参与测量工具开发。 |


## Sources and Known Gaps

本轮EDITH检索成功：74个查询，合计263次命中，返回180条唯一库记录；其中1个宽查询有返回上限。命中不自动证明发表或贡献，最终按官方来源与研究范围筛选。

种子引用已逐条筛选；部分出版页受访问限制时，通过作者原稿、机构存档及出版注册信息交叉核对并记录证据层次。宽查询之外未全量筛查、后续版本变化及语言／领域代表性仍是缺口。具体查询与未收录理由见[来源说明](docs/sources.md)。

## Contributing

编辑唯一主数据后生成并检查：

```sh
python3 scripts/catalog.py --write
python3 scripts/catalog.py --check
python3 -m unittest discover -s tests -v
git diff --check
```

使用Python 3.9或以上，无第三方运行依赖。详见[维护说明](CONTRIBUTING.md)。

## Acknowledgements and License

主要参考 [good_llm_stats_papers](https://github.com/sjsj0101/good_llm_stats_papers) 的章节、中文导读、主题导航和引用导出；采用单一JSON与标准库生成器，按本主题重新制定年份与track边界。原创目录说明适用[CC BY 4.0](LICENSE)；外链论文、代码和数据遵循各自许可。
