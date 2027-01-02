<!-- Generated from data/papers.json by scripts/catalog.py. Do not edit directly. -->

# CS Related Work

[返回目录](../README.md) · [阅读路线](reading-routes.md)

按标注、适配、验证组织计算机科学方法，直接比较其在研究测量中的作用。正式会议、Findings、Industry、Demo、Workshop 和预印本逐条标注；本页不新增或重复计数。

## 构念定义与操作化

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · ACL · Industry | [Beyond Instruction Optimization: Multi-Agent Error-Driven Class Description Refinement for LLM-Based Classification](https://aclanthology.org/2026.acl-industry.137/)<br>[解读与来源](../topics/construct-operationalization.md#dev-2026-class-description-refinement) | 直接连接概念定义、标签规则和分类误差，适合讨论编码手册如何转为模型可执行的测量规则。 |
| 2026 · ICLR · 主会 | [Counterfactual LLM-based Framework for Measuring Rhetorical Style](https://proceedings.iclr.cc/paper_files/paper/2026/hash/085b4b5d1f81ad9e057ad2b3de922ad4-Abstract-Conference.html)<br>[解读与来源](../topics/construct-operationalization.md#qiu-2026-rhetorical-style) | 示范怎样为抽象的文风构念建立相对标尺，并检查量表在多大程度上受内容影响。 |
| 2026 · Behavior Research Methods · 期刊 | [Measuring complex constructs in large-scale text with computational social mixed methods](https://link.springer.com/article/10.3758/s13428-026-03046-5)<br>[解读与来源](../topics/construct-operationalization.md#herderich-2026-complex-constructs) | 直接回答如何从研究构念和编码规则构造文本变量，并让变量误差进入后续分析，而不只优化分类分数。 |
| 2026 · EMNLP · 主会 | [PReMISE: Policy Rubrics as Measurement Specifications for LLM Judges](https://aclanthology.org/2026.emnlp-main.2653/)<br>[解读与来源](../topics/construct-operationalization.md#roy-2026-premise) | 把评分细则当作测量定义的一部分，可追踪某项改写改善了哪种指标，以及它是否留下了漏洞。 |
| 2026 · TACL · 期刊 | [Psychometric Item Validation Using Virtual Respondents with Trait-Response Mediators](https://aclanthology.org/2026.tacl-1.63/)<br>[解读与来源](../topics/construct-operationalization.md#lim-2026-trait-mediators) | 将题目措辞是否稳定地指向目标特质变成可以反复检验的问题，有助于筛查题项偏离构念的风险。 |
| 2025 · EMNLP · 主会 | [Measuring scalar constructs in social science with LLMs](https://aclanthology.org/2025.emnlp-main.1635/)<br>[解读与来源](../topics/construct-operationalization.md#licht-2025-scalar-constructs) | 测量情绪强度等连续概念时，可以把排序是否合理与分数是否堆积拆开检查，重点复核评分方法分歧最大的文本对。 |
| 2026 · arXiv · 预印本 | [When F1 Is Not Enough: Auditing Codebooks for LLM-Assisted Annotation](https://arxiv.org/abs/2611.08846)<br>[解读与来源](../topics/construct-operationalization.md#tai-2026-codebook-audit) | 直接将研究定义、书面编码规则和标注验证连接起来，避免只凭整体F1决定更换模型或增加训练，而忽略测量工具本身的歧义。 |
| 2026 · arXiv · 预印本 | [Who Writes the Codebook? An Eight-Step Framework for Auditing LLM-Generated Category Systems](https://arxiv.org/abs/2611.19872)<br>[解读与来源](../topics/construct-operationalization.md#tamme-2026-who-writes-codebook) | 把类别系统本身也作为测量工具审计，而非只在固定标签下评分；与既有部署前规则修订审计互补，不是同一研究重复版本。 |


## 文本标注与人工判断

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · EMNLP · 主会 | [Annotators of a Feather FLOCKE Together: A Framework to Analyze Latent Group Patterns Based on Annotator Behavior](https://aclanthology.org/2026.emnlp-main.2665/)<br>[解读与来源](../topics/annotation-and-judgment.md#valer-2026-flocke) | 可以找出多数票掩盖的稳定分歧，并回查是编码规则含糊还是不同群体对同一条目的判断不同。 |
| 2026 · EMNLP · 主会 | [Beyond Consensus: Perspectivist Modeling and Evaluation of Annotator Disagreement in NLP](https://aclanthology.org/2026.emnlp-main.2370/)<br>[解读与来源](../topics/annotation-and-judgment.md#xu-2026-beyond-consensus) | 建变量前先决定目标是多数人的判断、各选项所占比例，还是特定人群的看法。这会直接改变验证指标。 |
| 2026 · EMNLP Findings · Findings | [Can LLM Annotators Match Human Consistency? Benchmarking Human Agreement and Optimizing Multi-Agent with Contrastive Knowledge](https://aclanthology.org/2026.findings-emnlp.1182/)<br>[解读与来源](../topics/annotation-and-judgment.md#ke-2026-annotator-consistency) | 可把边界样本上的合理分歧与明确错标区分开，再检查增补规则带来的变化。 |
| 2026 · LREC · 主会 | [Counting on Consensus: Selecting the Right Inter-Annotator Agreement Metric for NLP Annotation and Evaluation](https://aclanthology.org/2026.lrec-1.347/)<br>[解读与来源](../topics/annotation-and-judgment.md#james-2026-counting-consensus) | 设计编码手册时，先说明两名标注者可能在哪些地方产生分歧，再选能反映这种分歧的统计量，同时报告估计的不确定性。 |
| 2026 · IJCNLP-AACL · Findings | [Hidden Consensus: Preference-Validity Compression in Human Feedback](https://aclanthology.org/2026.findings-aacl.48/)<br>[解读与来源](../topics/annotation-and-judgment.md#chua-2026-hidden-consensus) | 为文本标注中的分歧保留和聚合规则提供诊断案例，提醒单一共识标签未必对应想测量的概念。 |
| 2026 · EMNLP · 主会 | [Human Label Variation as Stable Signal: Learning Annotator-Specific Explanation Behavior via Cross-Annotator Preference Optimization](https://aclanthology.org/2026.emnlp-main.319/)<br>[解读与来源](../topics/annotation-and-judgment.md#chen-2026-stable-label-variation) | 同一个标签可能基于不同理由。保留解释有助于检查标注者是否在使用同一判断标准。 |
| 2026 · ACL · 主会 | [Label and Explanation Variation in LLM-Based Annotation: a Case Study in Natural Language Inference](https://aclanthology.org/2026.acl-long.752/)<br>[解读与来源](../topics/annotation-and-judgment.md#kulmizev-2026-label-variation) | 评估多次生成能否代表多个标注者时，还需逐题对照分歧位置和理由。 |
| 2026 · EMNLP · 主会 | [Systematic Failure Analysis of Open-Weight LLM Annotators for Classification Tasks: Taxonomy, Uncertainty Signals, and Deployment Boundaries](https://aclanthology.org/2026.emnlp-main.2037/)<br>[解读与来源](../topics/annotation-and-judgment.md#hossain-2026-annotation-failures) | 把提示之间的一致程度和对照标签的正确率分开检查，有助于决定哪些样本应交给人工复核。 |
| 2026 · IJCNLP-AACL · 主会 | [Twenty-Five Years of Inter-Annotator Agreement in NLP: A Systematic Survey of Trends, Metrics, and Reporting Practices](https://aclanthology.org/2026.aacl-long.27/)<br>[解读与来源](../topics/annotation-and-judgment.md#al-khalifa-2026-iaa-reporting) | 记录标签尺度、标注人数和系数假设，并提供区间估计，方便读者判断不同数据集的一致性能否比较。 |
| 2026 · ICLR · 主会 | [Verification and Co-Alignment via Heterogeneous Consistency for Preference-Aligned LLM Annotations](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f719b8ca81221f380836e573d479c223-Abstract-Conference.html)<br>[解读与来源](../topics/annotation-and-judgment.md#chen-2026-hcc-annotation) | 给出主观编码任务的复核线索，可用来决定哪些文本需要优先检查。 |
| 2024 · ACL · 主会 | [VariErr NLI: Separating Annotation Error from Human Label Variation](https://aclanthology.org/2024.acl-long.123/)<br>[解读与来源](../topics/annotation-and-judgment.md#weber-genzel-2024-varierr) | 提供把低一致性拆成标注错误与有效观点差异的可操作程序，适用于构建更可靠的测量参照。 |
| 2022 · TACL · 期刊 | [Investigating Reasons for Disagreement in Natural Language Inference](https://aclanthology.org/2022.tacl-1.78/)<br>[解读与来源](../topics/annotation-and-judgment.md#jiang-2022-nli-disagreement) | 提醒文本测量先诊断不一致来源，再决定修订规则、清洗错误或保留多种判断。 |
| 2022 · EMNLP · 主会 | [The “Problem” of Human Label Variation: On Ground Truth in Data, Modeling and Evaluation](https://aclanthology.org/2022.emnlp-main.731/)<br>[解读与来源](../topics/annotation-and-judgment.md#plank-2022-human-label-variation) | 为主观文本测量为何保留分歧、如何选择标签聚合与评价目标提供概念框架。 |
| 2026 · GEM · Workshop | [Capturing Epistemic Uncertainty in LLM-Based Soft Labeling](https://aclanthology.org/2026.gem-main.21/)<br>[解读与来源](../topics/annotation-and-judgment.md#jiang-2026-soft-label-uncertainty) | 适合讨论有多个合理判断时如何保存标签不确定性，以及模型之间的差异能否近似人工标注分布。 |
| 2026 · arXiv · 预印本 | [Data Annotation as Measurement](https://arxiv.org/abs/2608.07297)<br>[解读与来源](../topics/annotation-and-judgment.md#harvey-2026-annotation-measurement) | 为研究者把构念和编码规则转成文本标签提供过程诊断框架，避免把一致率高直接当成测量正确。 |
| 2026 · arXiv · 预印本 | [Observational Equivalence of LLM and Human Annotation](https://arxiv.org/abs/2609.22133)<br>[解读与来源](../topics/annotation-and-judgment.md#nakamura-2026-observational-equivalence) | 把标注分歧与文本、规则本身的歧义联系起来，帮助区分标签一致性、人工参照的可靠性与下游推断，而不是默认人类标签永远正确。 |
| 2026 · NLPerspectives · Workshop | [Quantifying and Predicting Disagreement in Graded Human Ratings](https://aclanthology.org/2026.nlperspectives-1.4/)<br>[解读与来源](../topics/annotation-and-judgment.md#zhang-2026-graded-disagreement) | 相同的平均分可能来自集中在中间的判断，也可能来自两端相反的判断。该方法有助于区分两种情况，按研讨会规则收入补充。 |
| 2024 · NLP+CSS · Workshop | [Knowledge Distillation in Automated Annotation: Supervised Text Classification with LLM-Generated Training Labels](https://aclanthology.org/2024.nlpcss-1.9/)<br>[解读与来源](../topics/annotation-and-judgment.md#pangakis-2024-annotation-distillation) | 紧贴从自动标注到可规模化文本变量的流程，也能帮助区分教师标签质量和学生分类器表现。 |


## 合成数据与小模型适配

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · EMNLP Findings · Findings | [A Framework for Generating Valid Context-Specific Benchmarks through Expert Guidance](https://aclanthology.org/2026.findings-emnlp.2292/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#truong-2026-context-validity) | 将研究定义与生成文本要覆盖的情境联系起来，便于辨别合成测试集遗漏了哪些场景。 |
| 2026 · EACL Findings · Findings | [Better as Generators Than Classifiers: Leveraging LLMs and Synthetic Data for Low-Resource Multilingual Classification](https://aclanthology.org/2026.findings-eacl.148/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#pecher-2026-generators-classifiers) | 连接低资源语言的文本变量构造与小模型部署，也为跨语言测量流程选择提供方法证据。 |
| 2026 · Information Systems Research · 期刊 | [Reference Aware Delexicalization (RAD) Framework: Theory Driven Artificial Intelligence Modeling for Domain Generalization](https://doi.org/10.1287/isre.2023.0457)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#suntwal-2026-rad) | 为理论知识如何进入训练数据设计提供直接方法近邻，可用于比较语义约束增强与单纯扩充数据的差别。 |
| 2024 · ACL Findings · Findings | [Better Synthetic Data by Retrieving and Transforming Existing Datasets](https://aclanthology.org/2024.findings-acl.385/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#gandhi-2024-datatune) | 为避免从空白提示生成单调样本提供替代路径，也适合讨论既有语料如何转化为新编码任务的训练材料。 |
| 2024 · ACL Findings · Findings | [Don’t Augment, Rewrite? Assessing Abusive Language Detection with Synthetic Data](https://aclanthology.org/2024.findings-acl.669/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#casula-2024-rewrite-abusive-language) | 展示保留任务含义同时改变文本表面的数据改造策略，可用于讨论共享困难下的分类器训练和外部验证。 |
| 2024 · NAACL Findings · Findings | [GOLD: Generalized Knowledge Distillation via Out-of-Distribution-Guided Language Data Generation](https://aclanthology.org/2024.findings-naacl.272/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#gholami-2024-gold) | 为稀有或边界文本类别的合成采样提供机制，可用于检验生成数据是否只覆盖容易样本。 |
| 2024 · EACL · 主会 | [The Parrot Dilemma: Human-Labeled vs. LLM-augmented Data in Classification Tasks](https://aclanthology.org/2024.eacl-short.17/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#moller-2024-parrot-dilemma) | 为研究者选择人工标注、合成补样或直接 LLM 编码提供任务层面的对照，而非仅看生成成本。 |
| 2023 · ACL Findings · Findings | [Distilling Step-by-Step! Outperforming Larger Language Models with Less Training Data and Smaller Model Sizes](https://aclanthology.org/2023.findings-acl.507/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#hsieh-2023-distilling-step-by-step) | 为将研究者定义的判断任务压缩为可部署分类器提供训练方法，并提示保留判断理由可能有助于学习。 |
| 2023 · EMNLP System Demonstrations · System Demonstrations | [Prompt2Model: Generating Deployable Models from Natural Language Instructions](https://aclanthology.org/2023.emnlp-demo.38/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#viswanathan-2023-prompt2model) | 可作为把编码规则实现为小模型的系统入口，也便于讨论生成训练集和验证集的职责。 |
| 2023 · EMNLP · 主会 | [Synthetic Data Generation with Large Language Models for Text Classification: Potential and Limitations](https://aclanthology.org/2023.emnlp-main.647/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#li-2023-synthetic-data-limitations) | 帮助判断哪些文本变量适合用合成样本构建，以及哪些主观构念更需要独立人工参照。 |
| 2023 · EMNLP · 主会 | [TrueTeacher: Learning Factual Consistency Evaluation with Large Language Models](https://aclanthology.org/2023.emnlp-main.127/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#gekhman-2023-trueteacher) | 提供将昂贵的语言判断蒸馏为专用测量模型的实例，强调训练错误类型应接近实际待测文本。 |
| 2022 · TACL · 期刊 | [Generate, Annotate, and Learn: NLP with Synthetic Text](https://aclanthology.org/2022.tacl-1.48/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#he-2022-generate-annotate-learn) | 帮助区分生成分布与标注规则两个误差来源，并为自动标注训练流程提供清晰的模块划分。 |
| 2022 · EMNLP Findings · Findings | [ProGen: Progressive Zero-shot Dataset Generation via In-context Feedback](https://aclanthology.org/2022.findings-emnlp.269/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#ye-2022-progen) | 直接提供按学生模型反馈改进合成分类语料的早期方法入口，适合与随机扩充和主动标注比较。 |
| 2022 · EMNLP · 主会 | [ZeroGen: Efficient Zero-shot Learning via Dataset Generation](https://aclanthology.org/2022.emnlp-main.801/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#ye-2022-zerogen) | 提供从零样本任务定义到小分类器的基本路径，是后续反馈式生成和数据改造研究的比较基线。 |
| 2026 · COLM · 主会 · 官方已接收 | [Towards Active Synthetic Data Generation for Finetuning Language Models](https://colm.eventhosts.cc/Conferences/2026/AcceptedPapers)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#kessler-2025-active-synthetic-data) | 为按分类器薄弱点组织合成数据提供邻近方法背景；实验并非社会科学文本构念测量，因此列入补充。 |
| 2025 · arXiv · 预印本 | [GLiClass: Generalist Lightweight Model for Sequence Classification Tasks](https://arxiv.org/abs/2508.07662)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#stepanov-2025-gliclass) | 可作为动态标签和低成本批量文本编码的候选实现，连接轻量分类与反馈学习。 |
| 2024 · arXiv · 预印本 | [Data Generation Using Large Language Models for Text Classification: An Empirical Case Study](https://arxiv.org/abs/2407.12813)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#li-2024-data-generation-case-study) | 为合成文本变量训练样本时的生成设置与诊断提供经验参照，避免仅以生成量评价数据质量。 |
| 2022 · arXiv · 预印本 | [Efficient Few-Shot Learning Without Prompts](https://arxiv.org/abs/2209.11055)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#tunstall-2022-setfit) | 作为有少量人工标注时的轻量分类基线，可与直接调用 LLM 或使用合成数据的方案比较。 |


## 测量验证与可比性

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · AIME-Con · 主会 | [A Validity Argument Framework for Automated Item Generation Systems](https://aclanthology.org/2026.aimecon-main.57/)<br>[解读与来源](../topics/validation-and-comparability.md#kim-2026-item-validity) | 为生成题目建立验证步骤，提醒研究者同时核对文本特征、构念定义和实际作答表现。 |
| 2026 · ICML · 主会 | [Beyond Benchmarks: Toward Causally Faithful Evaluation of Large Language Models](https://proceedings.mlr.press/v306/tian26d.html)<br>[解读与来源](../topics/validation-and-comparability.md#tian-2026-evaluation-attribution) | 为把文本回答汇总成模型能力指标提供敏感性检查，帮助识别哪些评分差异来自题目与测评条件。 |
| 2026 · EMNLP Findings · Findings | [Can LLMs Reliably Identify Causal Conclusions in Scientific Literature? A Multidisciplinary Evaluation](https://aclanthology.org/2026.findings-emnlp.597/)<br>[解读与来源](../topics/validation-and-comparability.md#ko-2026-causal-conclusions) | 若用这类标签比较各领域提出因果主张的比例，应先分领域检查误报能否解释观察到的差异。 |
| 2026 · EMNLP · 主会 | [Deriving Necessary Validity Requirements for Evaluating the Consistency of LLM Responses](https://aclanthology.org/2026.emnlp-main.2692/)<br>[解读与来源](../topics/validation-and-comparability.md#ljapunov-2026-consistency-validity) | 研究者用回答文本构造一致性变量时，可以据此判断分数是否混入了答对题目或遵守格式的能力。 |
| 2026 · EMNLP · 主会 | [Is Peer Review Really in Decline? Analyzing Review Quality across Venues and Time](https://aclanthology.org/2026.emnlp-main.1273/)<br>[解读与来源](../topics/validation-and-comparability.md#kuznetsov-2026-review-quality) | 跨年份比较前要说明哪些维度代表有用性，并检验不同评分方式与人工判断是否一致。 |
| 2026 · ICLR · 主会 | [Is Your Paper Being Reviewed by an LLM? Benchmarking AI Text Detection in Peer Review](https://proceedings.iclr.cc/paper_files/paper/2026/hash/64592277a1cbb02ed6e26b6e9e5f458c-Abstract-Conference.html)<br>[解读与来源](../topics/validation-and-comparability.md#yu-2026-review-detection) | 说明把文本来源编码为二元变量时，需验证判定阈值并明确如何处理混合写作。 |
| 2026 · AACL-IJCNLP · 主会 | [LLM-Generated Social-Desirability Ratings for Forced-Choice Questionnaire Construction: A Preregistered Downstream Validation](https://aclanthology.org/2026.aacl-long.179/)<br>[解读与来源](../topics/validation-and-comparability.md#furukawa-2026-downstream-rating-validation) | 将题项文字的模型评分、量表构建和下游测量分开检验，直接回应文本判断一致性是否足以支持变量替代。 |
| 2026 · EMNLP · 主会 | [Rating the Raters: Rasch Measurement Theory for LLM Evaluation](https://aclanthology.org/2026.emnlp-main.735/)<br>[解读与来源](../topics/validation-and-comparability.md#sachdeva-2026-rating-raters) | 多面向 Rasch 模型可以分别检查评分者和题项的差异，帮助判断两个标注来源的分数能否共用一个尺度。 |
| 2026 · EMNLP · 主会 | [Who Annotates in NLP? A Large-scale Assessment of Human Annotation Reporting between 2018 and 2025](https://aclanthology.org/2026.emnlp-main.396/)<br>[解读与来源](../topics/validation-and-comparability.md#kunilovskaya-2026-annotation-reporting) | 可按任务核对评判者的资格、培训与裁决程序，判断两批标签是否有足够依据合并。 |
| 2022 · NAACL · 主会 | [Time Waits for No One! Analysis and Challenges of Temporal Misalignment](https://aclanthology.org/2022.naacl-main.435/)<br>[解读与来源](../topics/validation-and-comparability.md#luu-2022-temporal-misalignment) | 支持文本测量按时间外推单独验证，并把模型更新与跨期可比性问题纳入设计。 |
| 2021 · EMNLP Findings · Findings | [Temporal Adaptation of BERT and Performance on Downstream Document Classification: Insights from Social Media](https://aclanthology.org/2021.findings-emnlp.206/)<br>[解读与来源](../topics/validation-and-comparability.md#rottger-2021-temporal-adaptation) | 为纵向文本测量提供直接提醒：识别语言变化与维持分类可比性不是同一问题，应使用时间划分的任务验证。 |
| 2020 · ACL · 主会 | [Beyond Accuracy: Behavioral Testing of NLP Models with CheckList](https://aclanthology.org/2020.acl-main.442/)<br>[解读与来源](../topics/validation-and-comparability.md#ribeiro-2020-checklist) | 把文本测量验证从单一准确率扩展到预先定义的能力、应保持不变的改写与应改变判断的情形。 |
| 2020 · EMNLP Findings · Findings | [Evaluating Models’ Local Decision Boundaries via Contrast Sets](https://aclanthology.org/2020.findings-emnlp.117/)<br>[解读与来源](../topics/validation-and-comparability.md#gardner-2020-contrast-sets) | 适合把构念边界转为成对测试：只有目标含义变化时，测量结果是否按预期改变。 |
| 2026 · arXiv · 预印本 | [Auditing the Validity of LLM-Generated Survey Responses: An Exploratory Evaluation of Nonresponse, Respondent Linkage, and Calibration](https://arxiv.org/abs/2612.09959)<br>[解读与来源](../topics/validation-and-comparability.md#leger-2026-survey-response-audit) | 提供生成研究变量的效度审计参照；研究对象是模拟调查回答而非从既有文本提取构念，因此作为邻近测量方法列补充。 |
| 2026 · arXiv · 预印本 | [Automated Generation of Complexity-Validated Decision Scenarios Using Large Language Models](https://arxiv.org/abs/2608.08822v1)<br>[解读与来源](../topics/validation-and-comparability.md#doleh-2026-complexity-scenarios) | 关注如何把复杂度定义转成文本场景的可分析等级，以及怎样检查该变量；作为预印本方法案例列入补充。 |
| 2026 · arXiv · 预印本 | [Correct codes for the wrong reasons? validating LLMs as measurement instruments for theoretical constructs](https://arxiv.org/abs/2606.28574)<br>[解读与来源](../topics/validation-and-comparability.md#pita-2026-correct-codes) | 直接讨论编码一致性与构念效度的区别，为定义、证据提取及人工修订如何进入文本测量流程提供概念方法。 |
| 2026 · arXiv · 预印本 | [Reproducibility is not construct validity: LLM measurement of institutionally situated communication](https://arxiv.org/abs/2609.19866)<br>[解读与来源](../topics/validation-and-comparability.md#batzdorfer-2026-reproducibility-construct-validity) | 直接提醒文本变量研究：重复运行得到相同分数，不能替代对目标构念及跨来源对应关系的验证；需先明确要测量态度还是公开表达。 |
| 2026 · arXiv · 预印本 | [Same Sentence, Different Construct: Identity-Swapped Rationales Reveal Measurement Non-Invariance in LLM Hate Speech Classifiers](https://arxiv.org/abs/2611.02491)<br>[解读与来源](../topics/validation-and-comparability.md#wang-2026-same-sentence-different-construct) | 把整体标签一致性与跨群体测量不变性分开，提供针对文本分类变量的身份控制审计思路，而非只看平均分类分数。 |
| 2026 · arXiv · 预印本 | [Same Text, Different Numbers: The Divergence of LLM-Based Measures](https://arxiv.org/abs/2609.31013)<br>[解读与来源](../topics/validation-and-comparability.md#boustanifar-2026-same-text-different-numbers) | 直接检验模型选择是否改变同一构念的文本变量及下游推断，适合设计跨模型稳健性和测量可比性检查，而非仅把金融文本作为应用。 |
| 2026 · MultiPsyche · Workshop | [The Label-Translation Fallacy: A Four-Layer Validity Protocol for Multilingual Mental Health NLP](https://aclanthology.org/2026.multipsyche-1.5/)<br>[解读与来源](../topics/validation-and-comparability.md#zaghouani-2026-label-translation-fallacy) | 将跨语言文本分类的预测分数与构念等价、量表适配和标注证据分开，直接服务文本变量的跨情境验证。 |
| 2026 · arXiv · 预印本 | [The Measurement Revolution? Credible Measurement and Inference in the Age of AI](https://arxiv.org/abs/2608.23524)<br>[解读与来源](../topics/validation-and-comparability.md#dell-2026-measurement-revolution) | 直接连接文本等非结构化材料的变量构造、构念判断、验证设计与下游推断，可作为阅读具体标注和误差校正方法之前的研究地图。 |
| 2026 · arXiv · 预印本 | [When the Text Is Silent: Memory Shortcuts and the Validity of LLM Annotation under Evidence Insufficiency](https://arxiv.org/abs/2611.02273)<br>[解读与来源](../topics/validation-and-comparability.md#wang-2026-text-silent-memory-shortcuts) | 直接检验文本变量的证据来源，说明标签在现实中正确不等于对给定文本的有效测量；验证集应同时测试证据冲突和证据缺失，而非仅核对外部事实。 |


## 测量误差与下游推断

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · ICML · 主会 | [Efficient Inference for Noisy LLM-as-a-Judge Evaluation](https://proceedings.mlr.press/v306/chen26cq.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#chen-2026-noisy-judge-inference) | 直接服务于把文本分类标签聚合为总体比例或均值时的误差校正；连接有限人工标注、代理标签与下游统计量，不是只比较分类榜单或因为其他库已有收录。 |
| 2026 · ICML · 主会 | [Generative Augmented Inference](https://proceedings.mlr.press/v306/lu26am.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#lu-2026-generative-augmented-inference) | 说明自动标注怎样进入后续推断，特别是如何保留人工判断作为目标并利用模型输出提高精度。 |
| 2026 · ICML · 主会 | [How to Correctly Report LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/lee26bl.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#lee-2026-judge-score-correction) | 用自动标签估算一类文本所占比例时，可以借此设计人工复核样本，并评估复核预算如何影响区间宽度。 |
| 2026 · ICLR · 主会 | [Noisy but Valid: Robust Statistical Evaluation of LLMs with Imperfect Judges](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08a67eb74bfb9ded9e949dd52973e997-Abstract-Conference.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#feng-2026-noisy-but-valid) | 显示如何把文本标签的测量误差和校准样本的不确定性一并带入总体判断。 |
| 2026 · ICML · 主会 | [Quantifying Biases in LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/dubois26a.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#dubois-2026-autograder-bias) | 把模型评分变成研究变量前，可以检验不同来源的文本是否仅因篇幅等特征获得不同分数。 |
| 2023 · NeurIPS · 主会 | [Using Imperfect Surrogates for Downstream Inference: Design-based Supervised Learning for Social Science Applications of Large Language Models](https://papers.neurips.cc/paper_files/paper/2023/hash/d862f7f5445255090de13b825b880d59-Abstract-Conference.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#egami-2023-imperfect-surrogates) | 直接回答如何把 LLM 或其他分类器的代理标签用于统计推断，而不只评价标签预测准确率。 |
| 2026 · arXiv · 预印本 | [Counting Under Disagreement: Dollar-Weighted Measurement, Selective Machine Labelling and Budgeted Human Review from Disagreeing AI Readers of Administrative Text](https://arxiv.org/abs/2611.13215)<br>[解读与来源](../topics/measurement-error-and-inference.md#koomullil-2026-counting-disagreement) | 直接连接文本标签误差、总体加权估计和人工验证样本的选择，说明标注准确率、金额误差与区间有效性不是同一评价目标。 |


## 人机协作与使用条件

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2025 · ACL Findings · Findings | [Just Put a Human in the Loop? Investigating LLM-Assisted Annotation for Subjective Tasks](https://aclanthology.org/2025.findings-acl.1323/)<br>[解读与来源](../topics/human-ai-workflows.md#schroeder-2025-human-loop-annotation) | 直接说明人工复核未必形成独立的测量标准，适合设计盲审、独立金标准和避免评估循环的工作流。 |
