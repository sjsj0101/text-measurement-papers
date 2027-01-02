<!-- Generated from data/papers.json by scripts/catalog.py. Do not edit directly. -->

# 文本标注与人工判断

[返回目录](../README.md) · [阅读路线](../docs/reading-routes.md)

比较教师标签、独立人工判断及分歧来源，区分复制教师和测量目标构念。

## 主目录（17 篇）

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
| 2025 · MIS Quarterly · 期刊 | [Automating in High-Expertise, Low-Label Environments: Evidence-Based Medicine by Expert-Augmented Few-Shot Learning](https://aisel.aisnet.org/misq/vol49/iss3/12/)<br>[解读与来源](../topics/annotation-and-judgment.md#liu-2025-fastsr) | 为高专业知识、少量标签场景的文本变量提取提供专家参与和多任务设计案例。 |
| 2025 · MIS Quarterly · 期刊 | [Mitigating Bias in Hate Speech Detection with a Small Number of Expert Annotations: A Prompt-Based Learning Approach](https://aisel.aisnet.org/misq/vol49/iss4/14/)<br>[解读与来源](../topics/annotation-and-judgment.md#wei-2025-expert-hate-speech) | 说明标注者知识与群体语言背景会改变标签含义，适合讨论如何建立可靠测量参照。 |
| 2025 · Journal of Marketing · 期刊 | [New Tools, New Rules: A Practical Guide to Effective and Responsible Generative AI Use for Surveys and Experiments in Research](https://journals.sagepub.com/doi/10.1177/00222429251349882)<br>[解读与来源](../topics/annotation-and-judgment.md#blanchard-2025-new-tools-new-rules) | 直接服务于非结构化回答编码与测量验证，按文本测量问题独立纳入；在LLM统计库仍作为实践指南补充，两个目录口径不同。 |
| 2024 · ACL · 主会 | [VariErr NLI: Separating Annotation Error from Human Label Variation](https://aclanthology.org/2024.acl-long.123/)<br>[解读与来源](../topics/annotation-and-judgment.md#weber-genzel-2024-varierr) | 提供把低一致性拆成标注错误与有效观点差异的可操作程序，适用于构建更可靠的测量参照。 |
| 2022 · TACL · 期刊 | [Investigating Reasons for Disagreement in Natural Language Inference](https://aclanthology.org/2022.tacl-1.78/)<br>[解读与来源](../topics/annotation-and-judgment.md#jiang-2022-nli-disagreement) | 提醒文本测量先诊断不一致来源，再决定修订规则、清洗错误或保留多种判断。 |
| 2022 · EMNLP · 主会 | [The “Problem” of Human Label Variation: On Ground Truth in Data, Modeling and Evaluation](https://aclanthology.org/2022.emnlp-main.731/)<br>[解读与来源](../topics/annotation-and-judgment.md#plank-2022-human-label-variation) | 为主观文本测量为何保留分歧、如何选择标签聚合与评价目标提供概念框架。 |
| 1991 · Journal of Consumer Research · 期刊 | [Content-Analysis Research: An Examination of Applications with Directives for Improving Research Reliability and Objectivity](https://academic.oup.com/jcr/article/18/2/243/1786851)<br>[解读与来源](../topics/annotation-and-judgment.md#kolbe-1991-content-analysis) | 为人工标注基准和编码流程的质量控制提供基础，提醒自动化测量也不能忽略参照标签的形成过程。 |


<a id="valer-2026-flocke"></a>
### Annotators of a Feather FLOCKE Together: A Framework to Analyze Latent Group Patterns Based on Annotator Behavior

**2026 · EMNLP · 主会** · 会议论文 · 主目录

**作者：** Giovanni Valer; Elisa Leonardelli; Camilla Casula; Sara Tonelli; Michele Lombardi

**研究内容：** FLOCKE 同时学习任务标签和标注行为相似的潜在群体。作者先用已知群体结构的合成数据检验方法，再在实际数据中考察个人判断和容易引起分歧的条目。

**为什么读：** 可以找出多数票掩盖的稳定分歧，并回查是编码规则含糊还是不同群体对同一条目的判断不同。

**适用条件与限制：** 潜在群体取决于样本与模型设定，不能直接把它解释成某个人口群体。未复现。

**本轮证据：** 部分正文；核验日期 2026-12-29。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2026.emnlp-main.2665/)：ACL Anthology 中的 EMNLP 主会论文集，核对作者与页码 60662–60676。（2026-12-29）
- [content](https://aclanthology.org/2026.emnlp-main.2665.pdf)：核读正式摘要及论文首页的问题与方法说明。（2026-12-29）

**年份与版本说明：** 会议年：2026

**主题：** 文本标注与人工判断 · 测量验证与可比性

<a id="xu-2026-beyond-consensus"></a>
### Beyond Consensus: Perspectivist Modeling and Evaluation of Annotator Disagreement in NLP

**2026 · EMNLP · 主会** · 综述 · 主目录

**作者：** Yinuo Xu; David Jurgens

**研究内容：** 综述将标注分歧的来源拆成文本、任务设计和标注者三个层面，再按模型要预测的对象以及如何合并判断梳理方法。

**为什么读：** 建变量前先决定目标是多数人的判断、各选项所占比例，还是特定人群的看法。这会直接改变验证指标。

**适用条件与限制：** 综述归纳了多种评估方式，不能仅凭分歧的大小决定哪个群体的判断更合适。未复现。

**本轮证据：** 部分正文；核验日期 2026-12-29。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2026.emnlp-main.2370/)：ACL Anthology 中的 EMNLP 主会论文集，核对作者与页码 53785–53805。（2026-12-29）
- [content](https://aclanthology.org/2026.emnlp-main.2370.pdf)：核读正式摘要及论文首页的问题与方法说明。（2026-12-29）

**年份与版本说明：** 会议年：2026

**主题：** 文本标注与人工判断 · 测量验证与可比性

<a id="ke-2026-annotator-consistency"></a>
### Can LLM Annotators Match Human Consistency? Benchmarking Human Agreement and Optimizing Multi-Agent with Contrastive Knowledge

**2026 · EMNLP Findings · Findings** · 会议论文 · 主目录

**作者：** Xiaopeng Ke; Zhixin Wang; Xuebo Liu; Xinyu Ma; Xing Zheng; Bowen Song; Weiqiang Wang; Min Zhang

**研究内容：** 研究保留同一条样本的多份人工标签，比较模型与人类判断分布的一致程度。作者报告，从正反反馈提炼判别规则的多智能体流程，在所测任务中更贴近人工标注。

**为什么读：** 可把边界样本上的合理分歧与明确错标区分开，再检查增补规则带来的变化。

**适用条件与限制：** 现有基准只覆盖部分任务，长文本和开放式专家判断的表现有待验证。核读摘要与部分正文，未复现。

**本轮证据：** 部分正文；核验日期 2026-12-27。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2026.findings-emnlp.1182.bib)：单篇网页未能直读。核对 EMNLP Findings 正式 BibTeX 记录和论文 PDF 首页，24970–25003 页。（2026-12-27）
- [content](https://aclanthology.org/2026.findings-emnlp.1182.pdf)：核读正式摘要和 PDF 首页和第 9 页的基准覆盖限制。（2026-12-27）
- [publication](https://aclanthology.org/volumes/2026.findings-emnlp/)：官方分卷目录核对题名、署名和摘要。（2026-12-27）

**年份与版本说明：** 会议年：2026

**主题：** 文本标注与人工判断 · 测量验证与可比性

<a id="james-2026-counting-consensus"></a>
### Counting on Consensus: Selecting the Right Inter-Annotator Agreement Metric for NLP Annotation and Evaluation

**2026 · LREC · 主会** · 综述 · 主目录

**作者：** Joseph H. F. James

**研究内容：** 这篇方法指南按分类、边界划分和连续评分等任务梳理标注者一致性指标。作者说明标签比例偏斜、评分缺失和分歧类型怎样影响对一致性的解释。

**为什么读：** 设计编码手册时，先说明两名标注者可能在哪些地方产生分歧，再选能反映这种分歧的统计量，同时报告估计的不确定性。

**适用条件与限制：** 高一致性也可能来自共同误解。指标选取建议仍需结合构念定义和外部验证。未复现。

**本轮证据：** 部分正文；核验日期 2026-12-28。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2026.lrec-1.347/)：ACL Anthology 核实 LREC 主会论文集、作者、DOI 和页码 4434–4446。（2026-12-28）
- [content](https://aclanthology.org/2026.lrec-1.347.pdf)：核读摘要和正文关于一致性概念、Cohen 与 Fleiss 系数的段落。（2026-12-28）

**年份与版本说明：** 会议年：2026

**主题：** 文本标注与人工判断 · 测量验证与可比性

<a id="chua-2026-hidden-consensus"></a>
### Hidden Consensus: Preference-Validity Compression in Human Feedback

**2026 · IJCNLP-AACL · Findings** · 会议论文 · 主目录

**作者：** Dorcas Chua; Karen Lee; Jiayue Tan; Zhen Xue Gue; Norzalena Binti Abdul Hamid; Azima Binti Azmi; Keat-Mei Yeong; Aizat Izyani; Hafsah Noor Azam; Chee Guo Khoo; Han Ying Lim; Chee Seng Chan

**研究内容：** 以马来西亚多元情境中的回复可接受性标注为例，诊断把多种可接受解释压缩为单一赢家时丢失的判断信息。论文将这一聚合问题视为测量效度问题，主张评价信号应保留不同解释框架下的有效响应。

**为什么读：** 为文本标注中的分歧保留和聚合规则提供诊断案例，提醒单一共识标签未必对应想测量的概念。

**适用条件与限制：** 小规模诊断样本，不代表马来西亚人口偏好；每题仅三人评价，题目分配与模型生成候选均有限制。立场编码不是无争议真值；未测试新的端到端对齐算法，也未证明下游模型改善。仅读正文选段，未复现。

**本轮证据：** 部分正文；核验日期 2026-12-13。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2026.findings-aacl.48/)：ACL Anthology确认Findings、2026年、DOI及937–968页；网页作者名和顺序与PDF存在差异，作者字段按官方论文PDF首页署名记录。（2026-12-13）
- [content](https://aclanthology.org/2026.findings-aacl.48.pdf)：核对PDF首页作者顺序，读取摘要、讨论、结论和Limitations选段；遵循Anthology以PDF为权威的元数据说明。（2026-12-13）

**年份与版本说明：** 会议年：2026；日期说明：正式论文集标注2026年11月，未猜填精确在线发表日。

**主题：** 文本标注与人工判断 · 测量验证与可比性 · 构念定义与操作化

<a id="chen-2026-stable-label-variation"></a>
### Human Label Variation as Stable Signal: Learning Annotator-Specific Explanation Behavior via Cross-Annotator Preference Optimization

**2026 · EMNLP · 主会** · 会议论文 · 主目录

**作者：** Beiduo Chen; Pingjun Hong; Ziyun Zhang; Benjamin Roth; Anna Korhonen; Barbara Plank

**研究内容：** 作者把自由文本解释与标签一起分析。研究发现，单次解释受输入内容影响较大，在降低内容差异并按标注者汇总后，个人的解释模式更容易辨认。

**为什么读：** 同一个标签可能基于不同理由。保留解释有助于检查标注者是否在使用同一判断标准。

**适用条件与限制：** 能模仿某人的解释风格，并不足以证明模型采用了相同的推理依据。未复现。

**本轮证据：** 部分正文；核验日期 2026-12-29。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2026.emnlp-main.319/)：ACL Anthology 中的 EMNLP 主会论文集，核对作者与页码 7373–7418。（2026-12-29）
- [content](https://aclanthology.org/2026.emnlp-main.319.pdf)：核读正式摘要及论文首页的问题与方法说明。（2026-12-29）

**年份与版本说明：** 会议年：2026

**主题：** 文本标注与人工判断 · 测量验证与可比性

<a id="kulmizev-2026-label-variation"></a>
### Label and Explanation Variation in LLM-Based Annotation: a Case Study in Natural Language Inference

**2026 · ACL · 主会** · 会议论文 · 主目录

**作者：** Artur Kulmizev; Erika Lombart; Patrick Watrin; Marie-Catherine de Marneffe

**研究内容：** 作者让模型按人类标注指引判断文本蕴含关系，比较调整采样参数、改变同系列模型规模和混合不同模型。模型集成有时能接近人类标签分布，但具体分歧和解释风格仍有差别。

**为什么读：** 评估多次生成能否代表多个标注者时，还需逐题对照分歧位置和理由。

**适用条件与限制：** 证据来自自然语言推断任务。模型输出变化未必能代表人群的真实意见差异。仅核读摘要，未复现。

**本轮证据：** 摘要；核验日期 2026-12-27。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2026.acl-long.752/)：ACL Anthology 核对 ACL 主会、作者、DOI 及页码 16526–16543。（2026-12-27）
- [content](https://aclanthology.org/2026.acl-long.752/)：核读出版摘要中的采样方式与判断差异。（2026-12-27）

**年份与版本说明：** 会议年：2026

**主题：** 文本标注与人工判断 · 测量验证与可比性

<a id="hossain-2026-annotation-failures"></a>
### Systematic Failure Analysis of Open-Weight LLM Annotators for Classification Tasks: Taxonomy, Uncertainty Signals, and Deployment Boundaries

**2026 · EMNLP · 主会** · 会议论文 · 主目录

**作者：** Nahid Hossain; Siam Rahman Karip; Md Faisal Kabir; Swakkhar Shatabda; Salekul Islam

**研究内容：** 研究比较开放权重模型的文本分类错误，梳理把无害文本误报为有害、压缩强度差异和偏向蕴含判断等模式。作者发现，在多种提示共享同一偏差的任务上，筛选一致回答仍会留下系统性错误。

**为什么读：** 把提示之间的一致程度和对照标签的正确率分开检查，有助于决定哪些样本应交给人工复核。

**适用条件与限制：** 诊断依赖输出概率与运行精度，量化部署或更换标签体系后需要重新校验。核读摘要和部分正文，未复现。

**本轮证据：** 部分正文；核验日期 2026-12-26。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2026.emnlp-main.2037/)：ACL Anthology 核实 EMNLP 2026 主会、作者、DOI 与页码 46409–46466。（2026-12-26）
- [content](https://aclanthology.org/2026.emnlp-main.2037.pdf)：出版摘要和正式 PDF 第 9 页关于数值精度和诊断指标的局限。（2026-12-26）

**年份与版本说明：** 会议年：2026

**主题：** 文本标注与人工判断 · 测量验证与可比性

<a id="al-khalifa-2026-iaa-reporting"></a>
### Twenty-Five Years of Inter-Annotator Agreement in NLP: A Systematic Survey of Trends, Metrics, and Reporting Practices

**2026 · IJCNLP-AACL · 主会** · 综述 · 主目录

**作者：** Hend Al-Khalifa

**研究内容：** 作者梳理 ACL Anthology 中标注一致性指标的使用与报告。Cohen 的 κ 在多类任务中都很常见，但连续评分有不同的误差结构，沿用类别一致性系数可能损失分歧的大小信息。

**为什么读：** 记录标签尺度、标注人数和系数假设，并提供区间估计，方便读者判断不同数据集的一致性能否比较。

**适用条件与限制：** 检索语料与可获全文的子样本不同。某项指标常被使用，仍需逐项检查它与任务的匹配程度。未复现。

**本轮证据：** 部分正文；核验日期 2026-12-28。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2026.aacl-long.27/)：ACL Anthology 核实 IJCNLP-AACL 主会论文集、作者、DOI 和页码 579–602。（2026-12-28）
- [content](https://aclanthology.org/2026.aacl-long.27.pdf)：核读摘要及正文开篇对名义、有序、连续评分和报告方式的区分。（2026-12-28）

**年份与版本说明：** 会议年：2026

**其他目录：** [science-of-science-papers](https://github.com/sjsj0101/science-of-science-papers/blob/main/data/papers.json)

**主题：** 文本标注与人工判断 · 测量验证与可比性

<a id="chen-2026-hcc-annotation"></a>
### Verification and Co-Alignment via Heterogeneous Consistency for Preference-Aligned LLM Annotations

**2026 · ICLR · 主会** · 会议论文 · 主目录

**作者：** Cheng Chen; Haiyan Yin; Ivor Tsang

**研究内容：** 作者比较通用语言模型与参考少量偏好样本的小模型，利用两者的分歧定位需要修订的标签，再按偏好样本调整。作者在所测语言理解任务上观察到标注与目标偏好更一致。

**为什么读：** 给出主观编码任务的复核线索，可用来决定哪些文本需要优先检查。

**适用条件与限制：** 不同模型可能共享偏差。与给定偏好一致无法单独证明构念效度，跨群体使用前需检验偏好样本的适用性。未复现。

**本轮证据：** 摘要；核验日期 2027-01-02。未独立复现实验。

**来源：**

- [publication](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f719b8ca81221f380836e573d479c223-Abstract-Conference.html)：已核对 ICLR 2026 主会论文集和会议海报。（2027-01-02）
- [publication](https://iclr.cc/virtual/2026/poster/10007842)：核对海报题名、作者顺序与 OpenReview 编号。（2027-01-02）
- [content](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f719b8ca81221f380836e573d479c223-Abstract-Conference.html)：本轮仅核读正式摘要。（2027-01-02）

**年份与版本说明：** 会议年：2026

**主题：** 文本标注与人工判断 · 人机协作与使用条件 · 测量验证与可比性

<a id="liu-2025-fastsr"></a>
### Automating in High-Expertise, Low-Label Environments: Evidence-Based Medicine by Expert-Augmented Few-Shot Learning

**2025 · MIS Quarterly · 期刊** · 期刊研究 · 主目录

**作者：** Rong Liu; Jingjing Li; Marko Zivkovic; Ahmed Abbasi

**研究内容：** FastSR 将医学系统综述专家的标注逻辑融入少样本框架，联合句子分类和序列标注，并在医学文章及临床试验摘要上评估。

**为什么读：** 为高专业知识、少量标签场景的文本变量提取提供专家参与和多任务设计案例。

**适用条件与限制：** 评估集中于医学系统综述任务，不能将自动提取表现视为医学结论有效或其他学科构念测量已验证。

**本轮证据：** 摘要；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://aisel.aisnet.org/misq/vol49/iss3/12/)：已打开官方期刊存档/出版页面，核读题名、作者、期刊记录与摘要。（2026-11-09）
- [metadata](https://api.crossref.org/works/10.25300/MISQ/2024/18573)：实际读取 Crossref 官方注册记录，用于核对 DOI、题名、作者及发表日期；未作为全文阅读证据。（2026-11-09）

**主题：** 文本标注与人工判断 · 合成数据与小模型适配 · 人机协作与使用条件

<a id="wei-2025-expert-hate-speech"></a>
### Mitigating Bias in Hate Speech Detection with a Small Number of Expert Annotations: A Prompt-Based Learning Approach

**2025 · MIS Quarterly · 期刊** · 期刊研究 · 主目录

**作者：** Dongjun Wei; Michael Chau; Zhepeng (Lionel) Li

**研究内容：** 针对通用标注者忽略语言群体差异造成的仇恨言论标签偏差，结合少量专家标注、对比学习与提示学习，在特定社群文本上评估偏差缓解。

**为什么读：** 说明标注者知识与群体语言背景会改变标签含义，适合讨论如何建立可靠测量参照。

**适用条件与限制：** 专家标签仍需说明其规范与适用社群；所考察英语变体及 LGBTQ+ 数据不能直接代表其他语言和群体。

**本轮证据：** 摘要；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://aisel.aisnet.org/misq/vol49/iss4/14/)：已打开官方期刊存档/出版页面，核读题名、作者、期刊记录与摘要。（2026-11-09）
- [metadata](https://api.crossref.org/works/10.25300/MISQ/2025/18416)：实际读取 Crossref 官方注册记录，用于核对 DOI、题名、作者及发表日期；未作为全文阅读证据。（2026-11-09）

**主题：** 文本标注与人工判断 · 合成数据与小模型适配 · 测量验证与可比性

<a id="blanchard-2025-new-tools-new-rules"></a>
### New Tools, New Rules: A Practical Guide to Effective and Responsible Generative AI Use for Surveys and Experiments in Research

**2025 · Journal of Marketing · 期刊** · 期刊研究 · 主目录

**作者：** Simon J. Blanchard; Nofar Duani; Aaron M. Garvey; Oded Netzer; Travis Tae Oh

**研究内容：** 梳理生成式AI参与研究流程的用途与风险，重点讨论如何验证开放式回答的自动编码。为研究者连接编码规则、有效性检查与透明报告提供实践指导。

**为什么读：** 直接服务于非结构化回答编码与测量验证，按文本测量问题独立纳入；在LLM统计库仍作为实践指南补充，两个目录口径不同。

**适用条件与限制：** 官方标Research article，但内容为实践指南和综述性讨论，不是新的通用性能保证。仅读摘要、版本及更正记录，付费正文和配套模板未审计、未运行。2026年5月更正涉及参考文献作者名字，不据此推断研究结论改变。

**本轮证据：** 摘要；核验日期 2026-12-05。未独立复现实验。

**来源：**

- [publication](https://journals.sagepub.com/doi/10.1177/00222429251349882)：Sage原始页面确认五位作者、Research article、89(6):119–139。版本表区分6月2日接收稿、9月15日OnlineFirst与10月6日正式版；正文页总标签的6月2日与接收稿对应。更正记录为2026年5月参考文献姓名修正。（2026-12-05）
- [content](https://journals.sagepub.com/doi/10.1177/00222429251349882)：摘要明确讨论开放式回答的GenAI编码有效性与实践规范；未把摘要阅读当作全文检查。（2026-12-05）

**年份与版本说明：** first_accepted_manuscript：2025-06-02；online_first：2025-09-15；version_of_record：2025-10-06；卷期年：2025

**其他目录：** [good_llm_stats_papers](https://github.com/sjsj0101/good_llm_stats_papers/blob/main/data/supplementary.yaml)

**主题：** 文本标注与人工判断 · 测量验证与可比性 · 人机协作与使用条件

<a id="weber-genzel-2024-varierr"></a>
### VariErr NLI: Separating Annotation Error from Human Label Variation

**2024 · ACL · 主会** · 会议论文 · 主目录

**作者：** Leon Weber-Genzel; Siyao Peng; Marie-Catherine de Marneffe; Barbara Plank

**研究内容：** 提出先为标签写解释、再判断标签与解释是否有效的两轮标注程序，构造区分错误和合理分歧的数据。作者在英文 NLI 上比较自动错误检测、GPT 和人工判断，展示自动检测仍有不足。

**为什么读：** 提供把低一致性拆成标注错误与有效观点差异的可操作程序，适用于构建更可靠的测量参照。

**适用条件与限制：** 核心验证对象是有限的英文 NLI 样本；解释有效性本身也需判断，不能把二轮裁决当作不受语境影响的绝对真值。

**本轮证据：** 摘要；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2024.acl-long.123/)：已读正式摘要；网页显示 De Marneffe，PDF 署名 de Marneffe，按 PDF。（2026-11-09）
- [metadata](https://aclanthology.org/2024.acl-long.123.pdf)：已对照 PDF 首页实际署名，优先于网页作者目录显示名。（2026-11-09）

**主题：** 文本标注与人工判断 · 测量验证与可比性

<a id="jiang-2022-nli-disagreement"></a>
### Investigating Reasons for Disagreement in Natural Language Inference

**2022 · TACL · 期刊** · 期刊研究 · 主目录

**作者：** Nan-Jiang Jiang; Marie-Catherine de Marneffe

**研究内容：** 建立自然语言推断标注分歧的来源分类，区分句意不确定、标注者偏差及任务设计因素，并比较增加复杂类别和允许多标签两种建模方式。作者发现标签分布可能对应不同类型的解释分歧。

**为什么读：** 提醒文本测量先诊断不一致来源，再决定修订规则、清洗错误或保留多种判断。

**适用条件与限制：** 框架基于自然语言推断，迁移到组织或消费者构念需要重新定义分歧类别；多标签覆盖更多解释也不直接解决下游统计推断。

**本轮证据：** 摘要；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2022.tacl-1.78/)：已访问官方页面，核对题名、作者、年份、发表身份与摘要。（2026-11-09）

**主题：** 文本标注与人工判断 · 构念定义与操作化

<a id="plank-2022-human-label-variation"></a>
### The “Problem” of Human Label Variation: On Ground Truth in Data, Modeling and Evaluation

**2022 · EMNLP · 主会** · 观点／方法评论 · 主目录

**作者：** Barbara Plank

**研究内容：** 观点文章梳理人工标签差异在数据、建模和评价中的位置，主张区分噪声与多个合理答案。文章汇合保留未聚合标签的数据及相关方法，指出单一金标准假设可能遮蔽真实判断差异。

**为什么读：** 为主观文本测量为何保留分歧、如何选择标签聚合与评价目标提供概念框架。

**适用条件与限制：** 这是立场与研究综述式论证，并非所有差异都应保留的经验保证；实际项目仍要识别粗心标注、规则误解与合理差异。

**本轮证据：** 摘要；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2022.emnlp-main.731/)：已访问官方页面，核对题名、作者、年份、发表身份与摘要。（2026-11-09）

**主题：** 文本标注与人工判断 · 测量验证与可比性

<a id="kolbe-1991-content-analysis"></a>
### Content-Analysis Research: An Examination of Applications with Directives for Improving Research Reliability and Objectivity

**1991 · Journal of Consumer Research · 期刊** · 综述 · 主目录

**作者：** Richard H. Kolbe; Melissa S. Burnett

**研究内容：** 回顾内容分析研究的实施方法，评估客观性、可复现性与评判者间信度的报告，并讨论如何改进编码及信度计算。

**为什么读：** 为人工标注基准和编码流程的质量控制提供基础，提醒自动化测量也不能忽略参照标签的形成过程。

**适用条件与限制：** 面向人工内容分析的历史样本；信度并不等于构念效度，现代主观标签或多样化解释任务还需额外处理分歧。

**本轮证据：** 摘要；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://academic.oup.com/jcr/article/18/2/243/1786851)：已访问官方出版记录并核读摘要；未声称复现实验。（2026-11-09）
- [metadata](https://api.crossref.org/works/10.1086/209256)：实际读取 Crossref 官方注册记录，用于核对 DOI、题名、作者及发表日期；未作为全文阅读证据。（2026-11-09）

**主题：** 文本标注与人工判断 · 测量验证与可比性

## 补充（5 篇）

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · GEM · Workshop | [Capturing Epistemic Uncertainty in LLM-Based Soft Labeling](https://aclanthology.org/2026.gem-main.21/)<br>[解读与来源](../topics/annotation-and-judgment.md#jiang-2026-soft-label-uncertainty) | 适合讨论有多个合理判断时如何保存标签不确定性，以及模型之间的差异能否近似人工标注分布。 |
| 2026 · arXiv · 预印本 | [Data Annotation as Measurement](https://arxiv.org/abs/2608.07297)<br>[解读与来源](../topics/annotation-and-judgment.md#harvey-2026-annotation-measurement) | 为研究者把构念和编码规则转成文本标签提供过程诊断框架，避免把一致率高直接当成测量正确。 |
| 2026 · arXiv · 预印本 | [Observational Equivalence of LLM and Human Annotation](https://arxiv.org/abs/2609.22133)<br>[解读与来源](../topics/annotation-and-judgment.md#nakamura-2026-observational-equivalence) | 把标注分歧与文本、规则本身的歧义联系起来，帮助区分标签一致性、人工参照的可靠性与下游推断，而不是默认人类标签永远正确。 |
| 2026 · NLPerspectives · Workshop | [Quantifying and Predicting Disagreement in Graded Human Ratings](https://aclanthology.org/2026.nlperspectives-1.4/)<br>[解读与来源](../topics/annotation-and-judgment.md#zhang-2026-graded-disagreement) | 相同的平均分可能来自集中在中间的判断，也可能来自两端相反的判断。该方法有助于区分两种情况，按研讨会规则收入补充。 |
| 2024 · NLP+CSS · Workshop | [Knowledge Distillation in Automated Annotation: Supervised Text Classification with LLM-Generated Training Labels](https://aclanthology.org/2024.nlpcss-1.9/)<br>[解读与来源](../topics/annotation-and-judgment.md#pangakis-2024-annotation-distillation) | 紧贴从自动标注到可规模化文本变量的流程，也能帮助区分教师标签质量和学生分类器表现。 |


<a id="jiang-2026-soft-label-uncertainty"></a>
### Capturing Epistemic Uncertainty in LLM-Based Soft Labeling

**2026 · GEM · Workshop** · 会议论文 · 补充

**作者：** Yanru Jiang; Siyu Liang

**研究内容：** 将 LLM 标注表示为分布而非多数标签，并比较随机解码、模型集合、角色提示和经人类示例校准等变异来源。作者在仇恨与情绪数据上考察对人类分歧的近似及其分类用途。

**为什么读：** 适合讨论有多个合理判断时如何保存标签不确定性，以及模型之间的差异能否近似人工标注分布。

**适用条件与限制：** 研究在特定仇恨与情绪数据上验证；模型变异不自动等于人群真实分歧，软标签训练效果也不能证明跨群体测量一致。

**本轮证据：** 摘要；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2026.gem-main.21/)：已核验 Proceedings of the Fifth Workshop on Generation, Evaluation and Metrics；标识中的 gem-main 不表示 ACL 主会。（2026-11-09）

**主题：** 文本标注与人工判断 · 测量验证与可比性

<a id="harvey-2026-annotation-measurement"></a>
### Data Annotation as Measurement

**2026 · arXiv · 预印本** · 预印本／工作论文 · 补充

**作者：** Emma Harvey; Allison Koenecke; René F. Kizilcec

**研究内容：** 把标注视为测量过程，区分标注者一致性与构念效度，并从任务设计、人员与规则、质量评价及裁决等环节分析标签问题的来源。

**为什么读：** 为研究者把构念和编码规则转成文本标签提供过程诊断框架，避免把一致率高直接当成测量正确。

**适用条件与限制：** 基于文献梳理与小规模、非代表性访谈；其框架覆盖多模态标注，不是专为文本建立的通用统计保证。仅核验预印本，不声称正式录用；未阅读全文或复现实证分析。

**本轮证据：** 部分正文；核验日期 2026-11-12。未独立复现实验。

**来源：**

- [metadata](https://arxiv.org/abs/2608.07297)：arXiv核验三位作者、题名及2026-08-07首发；未取得正式会议或期刊录用证明，按预印本补充。（2026-11-12）
- [content](https://arxiv.org/html/2608.07297v1)：读取标题作者、摘要、引言及访谈方法限制；作者姓名重音依正文署名，非全文审阅。（2026-11-12）

**年份与版本说明：** arxiv_original_date：2026-08-07

**主题：** 文本标注与人工判断 · 构念定义与操作化 · 测量验证与可比性

<a id="nakamura-2026-observational-equivalence"></a>
### Observational Equivalence of LLM and Human Annotation

**2026 · arXiv · 预印本** · 预印本／工作论文 · 补充

**作者：** Kentaro Nakamura; Jing Ling Tan; George Yean

**研究内容：** 在既有政治学文本分类任务中让人类和LLM独立使用相同编码规则，比较一致性与争议文本，并考察澄清规则后的变化。作者提出利用跨模型分歧辅助复核与编码表修订，并构建考虑歧义的下游推断界限。

**为什么读：** 把标注分歧与文本、规则本身的歧义联系起来，帮助区分标签一致性、人工参照的可靠性与下游推断，而不是默认人类标签永远正确。

**适用条件与限制：** 本轮仅读官方摘要，未审计任务选择、编码者、界限推导或识别假设；作者的观测等价性结论限于受测任务与协议，不等于所有构念测量等价或LLM可无条件替代人类。未核验正式录用与代码，作为预印本补充。

**本轮证据：** 摘要；核验日期 2026-11-22。未独立复现实验。

**来源：**

- [publication](https://arxiv.org/abs/2609.22133)：官方arXiv核验题名、三位作者、v1于2026-08-24提交及v2于2026-10-28修订；按实际历史日期记录，不用ID前缀推断日期或录用。（2026-11-22）
- [content](https://arxiv.org/abs/2609.22133)：仅摘要，未阅读界限推导或复现实验；人机一致性不能直接当作普遍测量效度。（2026-11-22）

**年份与版本说明：** first_preprint：2026-08-24；last_revision：2026-10-28

**主题：** 文本标注与人工判断 · 测量验证与可比性 · 测量误差与下游推断 · 构念定义与操作化

<a id="zhang-2026-graded-disagreement"></a>
### Quantifying and Predicting Disagreement in Graded Human Ratings

**2026 · NLPerspectives · Workshop** · 会议论文 · 补充

**作者：** Leixin Zhang; Çağrı Çöltekin

**研究内容：** 作者考察文本特征能否预测等级评分的分歧程度，并提出对立指数，描述标注者在量表上给出相反判断的程度。

**为什么读：** 相同的平均分可能来自集中在中间的判断，也可能来自两端相反的判断。该方法有助于区分两种情况，按研讨会规则收入补充。

**适用条件与限制：** 对立的含义取决于量表锚点与任务，分歧本身不能直接认定为标注错误。未复现。

**本轮证据：** 部分正文；核验日期 2026-12-29。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2026.nlperspectives-1.4/)：ACL Anthology 和 LREC 会议记录确认 NLPerspectives 研讨会，核对作者与页码 33–43。（2026-12-29）
- [content](https://aclanthology.org/2026.nlperspectives-1.4.pdf)：核读正式摘要及论文首页的问题与方法说明。（2026-12-29）
- [publication](https://lrec.elra.info/lrec2026-ws-nlperspectives-04)：LREC 2026 的 NLPerspectives 场次。（2026-12-29）

**年份与版本说明：** 会议年：2026

**主题：** 文本标注与人工判断 · 测量验证与可比性

<a id="pangakis-2024-annotation-distillation"></a>
### Knowledge Distillation in Automated Annotation: Supervised Text Classification with LLM-Generated Training Labels

**2024 · NLP+CSS · Workshop** · 会议论文 · 补充

**作者：** Nicholas Pangakis; Samuel Wolken

**研究内容：** 将 LLM 产生的训练标签用于微调监督式分类器，并与人工标签训练及直接提示 LLM 比较。作者以计算社会科学的英文分类任务复核这种工作流，报告其在所研究任务上的可用性。

**为什么读：** 紧贴从自动标注到可规模化文本变量的流程，也能帮助区分教师标签质量和学生分类器表现。

**适用条件与限制：** 英文任务与特定模型的结果不保证迁移到其他语言或主观构念；受保护语料降低污染风险但不等于完全排除。模型与人工标签相近不代表没有共同测量偏误。

**本轮证据：** 摘要；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://aclanthology.org/2024.nlpcss-1.9/)：已核验正式 NLP+CSS workshop，网页显示 Sam Wolken，PDF 实际署名 Samuel Wolken；依 PDF 保留完整名。（2026-11-09）
- [metadata](https://aclanthology.org/2024.nlpcss-1.9.pdf)：已对照 PDF 首页实际署名，优先于网页作者目录显示名。（2026-11-09）

**主题：** 文本标注与人工判断 · 合成数据与小模型适配

## 跨主题阅读

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · ACL · Industry | [Beyond Instruction Optimization: Multi-Agent Error-Driven Class Description Refinement for LLM-Based Classification](https://aclanthology.org/2026.acl-industry.137/)<br>[解读与来源](../topics/construct-operationalization.md#dev-2026-class-description-refinement) | 直接连接概念定义、标签规则和分类误差，适合讨论编码手册如何转为模型可执行的测量规则。 |
| 2026 · EMNLP Findings · Findings | [Can LLMs Reliably Identify Causal Conclusions in Scientific Literature? A Multidisciplinary Evaluation](https://aclanthology.org/2026.findings-emnlp.597/)<br>[解读与来源](../topics/validation-and-comparability.md#ko-2026-causal-conclusions) | 若用这类标签比较各领域提出因果主张的比例，应先分领域检查误报能否解释观察到的差异。 |
| 2026 · ICLR · 主会 | [Counterfactual LLM-based Framework for Measuring Rhetorical Style](https://proceedings.iclr.cc/paper_files/paper/2026/hash/085b4b5d1f81ad9e057ad2b3de922ad4-Abstract-Conference.html)<br>[解读与来源](../topics/construct-operationalization.md#qiu-2026-rhetorical-style) | 示范怎样为抽象的文风构念建立相对标尺，并检查量表在多大程度上受内容影响。 |
| 2026 · ICML · 主会 | [Generative Augmented Inference](https://proceedings.mlr.press/v306/lu26am.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#lu-2026-generative-augmented-inference) | 说明自动标注怎样进入后续推断，特别是如何保留人工判断作为目标并利用模型输出提高精度。 |
| 2026 · ICLR · 主会 | [Is Your Paper Being Reviewed by an LLM? Benchmarking AI Text Detection in Peer Review](https://proceedings.iclr.cc/paper_files/paper/2026/hash/64592277a1cbb02ed6e26b6e9e5f458c-Abstract-Conference.html)<br>[解读与来源](../topics/validation-and-comparability.md#yu-2026-review-detection) | 说明把文本来源编码为二元变量时，需验证判定阈值并明确如何处理混合写作。 |
| 2026 · AACL-IJCNLP · 主会 | [LLM-Generated Social-Desirability Ratings for Forced-Choice Questionnaire Construction: A Preregistered Downstream Validation](https://aclanthology.org/2026.aacl-long.179/)<br>[解读与来源](../topics/validation-and-comparability.md#furukawa-2026-downstream-rating-validation) | 将题项文字的模型评分、量表构建和下游测量分开检验，直接回应文本判断一致性是否足以支持变量替代。 |
| 2026 · Behavior Research Methods · 期刊 | [Measuring complex constructs in large-scale text with computational social mixed methods](https://link.springer.com/article/10.3758/s13428-026-03046-5)<br>[解读与来源](../topics/construct-operationalization.md#herderich-2026-complex-constructs) | 直接回答如何从研究构念和编码规则构造文本变量，并让变量误差进入后续分析，而不只优化分类分数。 |
| 2026 · ICLR · 主会 | [Noisy but Valid: Robust Statistical Evaluation of LLMs with Imperfect Judges](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08a67eb74bfb9ded9e949dd52973e997-Abstract-Conference.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#feng-2026-noisy-but-valid) | 显示如何把文本标签的测量误差和校准样本的不确定性一并带入总体判断。 |
| 2026 · EMNLP · 主会 | [PReMISE: Policy Rubrics as Measurement Specifications for LLM Judges](https://aclanthology.org/2026.emnlp-main.2653/)<br>[解读与来源](../topics/construct-operationalization.md#roy-2026-premise) | 把评分细则当作测量定义的一部分，可追踪某项改写改善了哪种指标，以及它是否留下了漏洞。 |
| 2026 · EMNLP · 主会 | [Rating the Raters: Rasch Measurement Theory for LLM Evaluation](https://aclanthology.org/2026.emnlp-main.735/)<br>[解读与来源](../topics/validation-and-comparability.md#sachdeva-2026-rating-raters) | 多面向 Rasch 模型可以分别检查评分者和题项的差异，帮助判断两个标注来源的分数能否共用一个尺度。 |
| 2026 · EMNLP · 主会 | [Who Annotates in NLP? A Large-scale Assessment of Human Annotation Reporting between 2018 and 2025](https://aclanthology.org/2026.emnlp-main.396/)<br>[解读与来源](../topics/validation-and-comparability.md#kunilovskaya-2026-annotation-reporting) | 可按任务核对评判者的资格、培训与裁决程序，判断两批标签是否有足够依据合并。 |
| 2025 · Management Science · 期刊 | [ChatGPT for Textual Analysis? How to Use Generative LLMs in Accounting Research](https://pubsonline.informs.org/doi/10.1287/mnsc.2023.03253)<br>[解读与来源](../topics/construct-operationalization.md#de-kok-2025-chatgpt-textual-analysis) | 将 LLM 的操作选择与测量目标和验证责任连接，是从模型能力走向实证变量的实用方法文献。 |
| 2025 · Marketing Science · 期刊 | [Frontiers: How Much Influencer Marketing Is Undisclosed? Evidence from Twitter](https://pubsonline.informs.org/doi/abs/10.1287/mksc.2024.0838)<br>[解读与来源](../topics/measurement-error-and-inference.md#ershov-2025-undisclosed-sponsorship) | 将代理标签、文本分类和总体占比估计连起来。借此可以检查正负样本怎样选取，以及错分如何传导到最终变量。 |
| 2025 · ACL Findings · Findings | [Just Put a Human in the Loop? Investigating LLM-Assisted Annotation for Subjective Tasks](https://aclanthology.org/2025.findings-acl.1323/)<br>[解读与来源](../topics/human-ai-workflows.md#schroeder-2025-human-loop-annotation) | 直接说明人工复核未必形成独立的测量标准，适合设计盲审、独立金标准和避免评估循环的工作流。 |
| 2024 · EACL · 主会 | [The Parrot Dilemma: Human-Labeled vs. LLM-augmented Data in Classification Tasks](https://aclanthology.org/2024.eacl-short.17/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#moller-2024-parrot-dilemma) | 为研究者选择人工标注、合成补样或直接 LLM 编码提供任务层面的对照，而非仅看生成成本。 |
| 2023 · ACL Findings · Findings | [Distilling Step-by-Step! Outperforming Larger Language Models with Less Training Data and Smaller Model Sizes](https://aclanthology.org/2023.findings-acl.507/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#hsieh-2023-distilling-step-by-step) | 为将研究者定义的判断任务压缩为可部署分类器提供训练方法，并提示保留判断理由可能有助于学习。 |
| 2023 · MIS Quarterly · 期刊 | [Exploiting Expert Knowledge for Assigning Firms to Industries: A Novel Deep Learning Method](https://aisel.aisnet.org/misq/vol47/iss3/10/)<br>[解读与来源](../topics/construct-operationalization.md#zhao-2023-expert-industry-assignment) | 示范如何把显式类别定义、分类体系和专家标签同时纳入文本变量构建。 |
| 2023 · Management Science · 期刊 | [Reciprocal Human-Machine Learning: A Theory and an Instantiation for the Case of Message Classification](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.03518)<br>[解读与来源](../topics/human-ai-workflows.md#teeni-2023-reciprocal-learning) | 将专家概念化、模型分类与反馈修订置于同一流程，可用于理解人工判断如何参与测量工具开发。 |
| 2023 · EMNLP · 主会 | [Synthetic Data Generation with Large Language Models for Text Classification: Potential and Limitations](https://aclanthology.org/2023.emnlp-main.647/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#li-2023-synthetic-data-limitations) | 帮助判断哪些文本变量适合用合成样本构建，以及哪些主观构念更需要独立人工参照。 |
| 2023 · NeurIPS · 主会 | [Using Imperfect Surrogates for Downstream Inference: Design-based Supervised Learning for Social Science Applications of Large Language Models](https://papers.neurips.cc/paper_files/paper/2023/hash/d862f7f5445255090de13b825b880d59-Abstract-Conference.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#egami-2023-imperfect-surrogates) | 直接回答如何把 LLM 或其他分类器的代理标签用于统计推断，而不只评价标签预测准确率。 |
| 2022 · TACL · 期刊 | [Generate, Annotate, and Learn: NLP with Synthetic Text](https://aclanthology.org/2022.tacl-1.48/)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#he-2022-generate-annotate-learn) | 帮助区分生成分布与标注规则两个误差来源，并为自动标注训练流程提供清晰的模块划分。 |
| 2022 · Management Science · 期刊 | [“Let Me Get Back to You”—A Machine Learning Approach to Measuring NonAnswers](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.4597)<br>[解读与来源](../topics/construct-operationalization.md#barth-2022-nonanswers) | 把回答是否提供所问信息转化为可检查的短语词表，适合研究怎样从问答材料提取信息披露行为。 |
| 2020 · ACL · 主会 | [Beyond Accuracy: Behavioral Testing of NLP Models with CheckList](https://aclanthology.org/2020.acl-main.442/)<br>[解读与来源](../topics/validation-and-comparability.md#ribeiro-2020-checklist) | 把文本测量验证从单一准确率扩展到预先定义的能力、应保持不变的改写与应改变判断的情形。 |
| 2013 · Political Analysis · 期刊 | [Text as Data: The Promise and Pitfalls of Automatic Content Analysis Methods for Political Texts](https://www.cambridge.org/core/journals/political-analysis/article/text-as-data-the-promise-and-pitfalls-of-automatic-content-analysis-methods-for-political-texts/F7AAC8B2909441603FEB25C156448F20)<br>[解读与来源](../topics/validation-and-comparability.md#grimmer-2013-text-as-data) | 为整条文本测量链提供方法论起点：统计拟合良好不能单独确定变量的理论含义。 |
| 2026 · arXiv · 预印本 | [Counting Under Disagreement: Dollar-Weighted Measurement, Selective Machine Labelling and Budgeted Human Review from Disagreeing AI Readers of Administrative Text](https://arxiv.org/abs/2611.13215)<br>[解读与来源](../topics/measurement-error-and-inference.md#koomullil-2026-counting-disagreement) | 直接连接文本标签误差、总体加权估计和人工验证样本的选择，说明标注准确率、金额误差与区间有效性不是同一评价目标。 |
| 2026 · arXiv · 预印本 | [Mining Meaning: Measurement Error in AI-Assisted Literature Reviews](https://arxiv.org/abs/2609.27686)<br>[解读与来源](../topics/measurement-error-and-inference.md#michler-2026-mining-meaning) | 直接检验文本抽取误差是否改变研究结论，说明测量验证需要对应最终变量与推断的粒度。 |
| 2026 · arXiv · 预印本 | [Reproducibility is not construct validity: LLM measurement of institutionally situated communication](https://arxiv.org/abs/2609.19866)<br>[解读与来源](../topics/validation-and-comparability.md#batzdorfer-2026-reproducibility-construct-validity) | 直接提醒文本变量研究：重复运行得到相同分数，不能替代对目标构念及跨来源对应关系的验证；需先明确要测量态度还是公开表达。 |
| 2026 · arXiv · 预印本 | [Same Sentence, Different Construct: Identity-Swapped Rationales Reveal Measurement Non-Invariance in LLM Hate Speech Classifiers](https://arxiv.org/abs/2611.02491)<br>[解读与来源](../topics/validation-and-comparability.md#wang-2026-same-sentence-different-construct) | 把整体标签一致性与跨群体测量不变性分开，提供针对文本分类变量的身份控制审计思路，而非只看平均分类分数。 |
| 2026 · MultiPsyche · Workshop | [The Label-Translation Fallacy: A Four-Layer Validity Protocol for Multilingual Mental Health NLP](https://aclanthology.org/2026.multipsyche-1.5/)<br>[解读与来源](../topics/validation-and-comparability.md#zaghouani-2026-label-translation-fallacy) | 将跨语言文本分类的预测分数与构念等价、量表适配和标注证据分开，直接服务文本变量的跨情境验证。 |
| 2026 · Finance and Economics Discussion Series · 预印本 | [Validating Large Language Model Annotations](https://www.federalreserve.gov/econres/feds/files/2026020pap.pdf)<br>[解读与来源](../topics/validation-and-comparability.md#hansen-2026-validating-llm-annotations) | 提供一种探索性的无外部基准验证思路，可与独立人工基准及测量误差校正方法对照阅读。 |
| 2026 · arXiv · 预印本 | [When F1 Is Not Enough: Auditing Codebooks for LLM-Assisted Annotation](https://arxiv.org/abs/2611.08846)<br>[解读与来源](../topics/construct-operationalization.md#tai-2026-codebook-audit) | 直接将研究定义、书面编码规则和标注验证连接起来，避免只凭整体F1决定更换模型或增加训练，而忽略测量工具本身的歧义。 |
| 2026 · arXiv · 预印本 | [When the Text Is Silent: Memory Shortcuts and the Validity of LLM Annotation under Evidence Insufficiency](https://arxiv.org/abs/2611.02273)<br>[解读与来源](../topics/validation-and-comparability.md#wang-2026-text-silent-memory-shortcuts) | 直接检验文本变量的证据来源，说明标签在现实中正确不等于对给定文本的有效测量；验证集应同时测试证据冲突和证据缺失，而非仅核对外部事实。 |
| 2026 · arXiv · 预印本 | [Who Writes the Codebook? An Eight-Step Framework for Auditing LLM-Generated Category Systems](https://arxiv.org/abs/2611.19872)<br>[解读与来源](../topics/construct-operationalization.md#tamme-2026-who-writes-codebook) | 把类别系统本身也作为测量工具审计，而非只在固定标签下评分；与既有部署前规则修订审计互补，不是同一研究重复版本。 |
| 2025 · arXiv · 预印本 | [GLiClass: Generalist Lightweight Model for Sequence Classification Tasks](https://arxiv.org/abs/2508.07662)<br>[解读与来源](../topics/synthetic-data-and-adaptation.md#stepanov-2025-gliclass) | 可作为动态标签和低成本批量文本编码的候选实现，连接轻量分类与反馈学习。 |
| 2007 · Information Systems Research · 期刊 | [Decision-Centric Active Learning of Binary-Outcome Models](https://pubsonline.informs.org/doi/10.1287/isre.1070.0111)<br>[解读与来源](../topics/human-ai-workflows.md#saar-tsechansky-2007-decision-centric) | 作为补充方法背景，提醒有限标注预算的分配应围绕实际研究或决策目标，而非只追求统一准确率。 |
