<!-- Generated from data/papers.json by scripts/catalog.py. Do not edit directly. -->

# 测量误差与下游推断

[返回目录](../README.md) · [阅读路线](../docs/reading-routes.md)

研究生成变量的误分类、聚合误差及其对估计和不确定性的影响。

## 主目录（13 篇）

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · ICML · 主会 | [Efficient Inference for Noisy LLM-as-a-Judge Evaluation](https://proceedings.mlr.press/v306/chen26cq.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#chen-2026-noisy-judge-inference) | 直接服务于把文本分类标签聚合为总体比例或均值时的误差校正；连接有限人工标注、代理标签与下游统计量，不是只比较分类榜单或因为其他库已有收录。 |
| 2026 · ICML · 主会 | [Generative Augmented Inference](https://proceedings.mlr.press/v306/lu26am.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#lu-2026-generative-augmented-inference) | 说明自动标注怎样进入后续推断，特别是如何保留人工判断作为目标并利用模型输出提高精度。 |
| 2026 · ICML · 主会 | [How to Correctly Report LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/lee26bl.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#lee-2026-judge-score-correction) | 用自动标签估算一类文本所占比例时，可以借此设计人工复核样本，并评估复核预算如何影响区间宽度。 |
| 2026 · ICLR · 主会 | [Noisy but Valid: Robust Statistical Evaluation of LLMs with Imperfect Judges](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08a67eb74bfb9ded9e949dd52973e997-Abstract-Conference.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#feng-2026-noisy-but-valid) | 显示如何把文本标签的测量误差和校准样本的不确定性一并带入总体判断。 |
| 2026 · ICML · 主会 | [Quantifying Biases in LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/dubois26a.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#dubois-2026-autograder-bias) | 把模型评分变成研究变量前，可以检验不同来源的文本是否仅因篇幅等特征获得不同分数。 |
| 2025 · MIS Quarterly · 期刊 | [Correcting Measurement Error in Regression Models with Variables Constructed from Aggregated Output of Data Mining Models](https://aisel.aisnet.org/misq/vol49/iss1/6/)<br>[解读与来源](../topics/measurement-error-and-inference.md#qiao-2025-aggregated-measurement-error) | 覆盖评论情感等个体预测聚合为产品或组织变量后的测量误差，补充逐条标签校正。 |
| 2025 · Marketing Science · 期刊 | [Frontiers: How Much Influencer Marketing Is Undisclosed? Evidence from Twitter](https://pubsonline.informs.org/doi/abs/10.1287/mksc.2024.0838)<br>[解读与来源](../topics/measurement-error-and-inference.md#ershov-2025-undisclosed-sponsorship) | 将代理标签、文本分类和总体占比估计连起来。借此可以检查正负样本怎样选取，以及错分如何传导到最终变量。 |
| 2024 · Management Science · 期刊 | [Measuring Investor Attention Using Google Search](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.02174)<br>[解读与来源](../topics/measurement-error-and-inference.md#dehaan-2024-ticker-search) | 用查询后行为验证短文本的实际意图，并检验误分类是否与企业特征有关，可用于判断测量误差如何影响后续回归。 |
| 2024 · Marketing Science · 期刊 | [Using Text Analysis in Parallel Mediation Analysis](https://pubsonline.informs.org/doi/10.1287/mksc.2023.0045)<br>[解读与来源](../topics/measurement-error-and-inference.md#zhang-2024-text-parallel-mediation) | 直接把开放式回答转为中介变量，并连接文本变量构建与下游统计分析。 |
| 2023 · Science · 期刊 | [Prediction-powered inference](https://doi.org/10.1126/science.adi6000)<br>[解读与来源](../topics/measurement-error-and-inference.md#angelopoulos-2023-prediction-powered-inference) | 为文本变量的验证预算提供推断起点：独立标签既用于检查分类质量，也可用于校正估计。 |
| 2023 · NeurIPS · 主会 | [Using Imperfect Surrogates for Downstream Inference: Design-based Supervised Learning for Social Science Applications of Large Language Models](https://papers.neurips.cc/paper_files/paper/2023/hash/d862f7f5445255090de13b825b880d59-Abstract-Conference.html)<br>[解读与来源](../topics/measurement-error-and-inference.md#egami-2023-imperfect-surrogates) | 直接回答如何把 LLM 或其他分类器的代理标签用于统计推断，而不只评价标签预测准确率。 |
| 2021 · Information Systems Research · 期刊 | [Correcting Misclassification Bias in Regression Models with Variables Generated via Data Mining](https://pubsonline.informs.org/doi/10.1287/isre.2020.0977)<br>[解读与来源](../topics/measurement-error-and-inference.md#qiao-2021-misclassification-bias) | 直接处理从文本分类标签到回归推断的误差传播，区分预测指标与目标参数精度。 |
| 2018 · Information Systems Research · 期刊 | [Mind the Gap: Accounting for Measurement Error and Misclassification in Variables Generated via Data Mining](https://pubsonline.informs.org/doi/10.1287/isre.2017.0727)<br>[解读与来源](../topics/measurement-error-and-inference.md#yang-2018-mind-the-gap) | 为把文本预测分数当作观测变量的实证研究提供误差诊断和校正入口。 |


<a id="chen-2026-noisy-judge-inference"></a>
### Efficient Inference for Noisy LLM-as-a-Judge Evaluation

**2026 · ICML · 主会** · 会议论文 · 主目录

**作者：** Yiqun T. Chen; Sizhu Lu; Sijia Li; Moran Guo; Shengyi Li

**研究内容：** 将LLM分类或评审标签看作带误差的测量代理，比较误分类校正与人工校准的预测辅助估计，并用有效影响函数分析总体均值估计的效率。作者代码将总体比例作为明确使用场景。

**为什么读：** 直接服务于把文本分类标签聚合为总体比例或均值时的误差校正；连接有限人工标注、代理标签与下游统计量，不是只比较分类榜单或因为其他库已有收录。

**适用条件与限制：** 原论文侧重LLM评测均值和胜率，代码另支持一般分类比例；这些统计校正不验证构念定义，也不消除人工标签本身的系统性偏差。仅读官方摘要及代码README，未审计证明、校准设计或有限样本覆盖率；理论方差优势依条件而定，代码确认未运行。

**本轮证据：** 摘要；核验日期 2026-11-25。未独立复现实验。

**来源：**

- [publication](https://proceedings.mlr.press/v306/chen26cq.html)：官方PMLR306:15836–15860核验ICML2026主会、题名与五位作者；OpenReviewID来自PMLR，不以受限forum页面替代发表证明。（2026-11-25）
- [content](https://proceedings.mlr.press/v306/chen26cq.html)：摘要支持均值/胜率、测量误差与预测辅助推断比较；仅读摘要，不补写未审计的假设和数值保证。（2026-11-25）
- [content](https://github.com/yiqunchen/debias-llm-as-a-judge)：PMLR链接的作者代码README明确一般分类器总体比例校正；本轮打开核验、未安装或运行。（2026-11-25）

**其他目录：** [good_llm_stats_papers](https://github.com/sjsj0101/good_llm_stats_papers/blob/main/data/papers.yaml)

**主题：** 测量误差与下游推断 · 测量验证与可比性

<a id="lu-2026-generative-augmented-inference"></a>
### Generative Augmented Inference

**2026 · ICML · 主会** · 会议论文 · 主目录

**作者：** Cheng Lu; Mengxin Wang; Dennis Zhang; Heng Zhang

**研究内容：** 当只有部分文本有人工作答或标签时，作者把模型输出作为特征，学习它与人工判断的对应关系。作者报告在所测数据中，结合两种信息有助于减少估计误差。

**为什么读：** 说明自动标注怎样进入后续推断，特别是如何保留人工判断作为目标并利用模型输出提高精度。

**适用条件与限制：** 依赖人工样本的抽取方式和模型信息量。人工标签本身的构念效度仍需检验。未复现。

**本轮证据：** 部分正文；核验日期 2026-12-31。未独立复现实验。

**来源：**

- [publication](https://proceedings.mlr.press/v306/lu26am.html)：核对 ICML 2026 主会论文集 PMLR 306，第 81730–81751 页。（2026-12-31）
- [content](https://proceedings.mlr.press/v306/lu26am.html)：核读正式摘要和论文首页的研究问题与方法说明。（2026-12-31）

**年份与版本说明：** 会议年：2026

**其他目录：** [good_llm_stats_papers](https://github.com/sjsj0101/good_llm_stats_papers/blob/main/data/papers.yaml)

**主题：** 测量误差与下游推断 · 文本标注与人工判断

<a id="lee-2026-judge-score-correction"></a>
### How to Correctly Report LLM-as-a-Judge Evaluations

**2026 · ICML · 主会** · 会议论文 · 主目录

**作者：** Chungpa Lee; Thomas Zeng; Jongwon Jeong; Jy-Yong Sohn; Kangwook Lee

**研究内容：** 作者用少量人工评分估计自动评审漏判与误判的概率，校正整体评分，同时把人工校准样本与测试集的不确定性计入区间。

**为什么读：** 用自动标签估算一类文本所占比例时，可以借此设计人工复核样本，并评估复核预算如何影响区间宽度。

**适用条件与限制：** 需要清楚定义人工参照、评分阈值和抽样方式。新语料中的误判结构可能变化。未复现。

**本轮证据：** 部分正文；核验日期 2026-12-29。未独立复现实验。

**来源：**

- [publication](https://proceedings.mlr.press/v306/lee26bl.html)：PMLR 第 306 卷，核对作者与页码 65231–65252。（2026-12-29）
- [content](https://proceedings.mlr.press/v306/lee26bl.html)：核读正式摘要及论文首页的问题与方法说明。（2026-12-29）

**年份与版本说明：** 会议年：2026

**其他目录：** [good_llm_stats_papers](https://github.com/sjsj0101/good_llm_stats_papers/blob/main/data/papers.yaml)

**主题：** 测量误差与下游推断 · 测量验证与可比性

<a id="feng-2026-noisy-but-valid"></a>
### Noisy but Valid: Robust Statistical Evaluation of LLMs with Imperfect Judges

**2026 · ICLR · 主会** · 会议论文 · 主目录

**作者：** Chen Feng; Minghe Shen; Ananth Balashankar; Carsten Gerner-Beuerle; Miguel Rodrigues

**研究内容：** 研究从人工复核样本估计自动评委的真阳性率和假阳性率，再调整判断模型失败率是否低于门槛的检验。作者指出，误判率的估计精度会影响检验效力。

**为什么读：** 显示如何把文本标签的测量误差和校准样本的不确定性一并带入总体判断。

**适用条件与限制：** 校准样本对目标文本的代表性很关键。二元结果的检验不能直接移用于连续量表，未独立核验证明。未复现。

**本轮证据：** 摘要；核验日期 2027-01-02。未独立复现实验。

**来源：**

- [publication](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08a67eb74bfb9ded9e949dd52973e997-Abstract-Conference.html)：已核对 ICLR 2026 主会论文集和会议海报。（2027-01-02）
- [publication](https://iclr.cc/virtual/2026/poster/10008079)：核对海报题名、作者顺序与 OpenReview 编号。（2027-01-02）
- [content](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08a67eb74bfb9ded9e949dd52973e997-Abstract-Conference.html)：本轮仅核读正式摘要。（2027-01-02）

**年份与版本说明：** 会议年：2026

**其他目录：** [good_llm_stats_papers](https://github.com/sjsj0101/good_llm_stats_papers/blob/main/data/papers.yaml)

**主题：** 测量误差与下游推断 · 文本标注与人工判断 · 测量验证与可比性

<a id="dubois-2026-autograder-bias"></a>
### Quantifying Biases in LLM-as-a-Judge Evaluations

**2026 · ICML · 主会** · 会议论文 · 主目录

**作者：** Magda Dubois; Harry Coppock; Mario Giulianelli; Ole Kristian Jorgensen; Timo Flesch; Lennart Luettgau; Cozmin Ududec

**研究内容：** 作者用贝叶斯广义线性模型分析自动评分，将被评价对象的表现与评审器对长度、来源等特征的偏好分开估计。

**为什么读：** 把模型评分变成研究变量前，可以检验不同来源的文本是否仅因篇幅等特征获得不同分数。

**适用条件与限制：** 需要先判断篇幅等特征是否属于目标构念。直接移除与评分有关的特征也可能删去有效信号。未复现。

**本轮证据：** 部分正文；核验日期 2026-12-29。未独立复现实验。

**来源：**

- [publication](https://proceedings.mlr.press/v306/dubois26a.html)：PMLR 第 306 卷，核对作者与页码 27120–27135。（2026-12-29）
- [content](https://proceedings.mlr.press/v306/dubois26a.html)：核读正式摘要及论文首页的问题与方法说明。（2026-12-29）

**年份与版本说明：** 会议年：2026

**其他目录：** [good_llm_stats_papers](https://github.com/sjsj0101/good_llm_stats_papers/blob/main/data/papers.yaml)

**主题：** 测量误差与下游推断 · 测量验证与可比性

<a id="qiao-2025-aggregated-measurement-error"></a>
### Correcting Measurement Error in Regression Models with Variables Constructed from Aggregated Output of Data Mining Models

**2025 · MIS Quarterly · 期刊** · 期刊研究 · 主目录

**作者：** Mengke Qiao; Ke-Wei Huang

**研究内容：** 研究先分类个体文本、再聚合为群体变量进入回归的两阶段设计，提出精确校正及基于中心极限定理和大数定律的近似校正。

**为什么读：** 覆盖评论情感等个体预测聚合为产品或组织变量后的测量误差，补充逐条标签校正。

**适用条件与限制：** 近似方法的适用性与计算优势取决于聚合规模和相应渐近条件；摘要报告的结论只限论文检验情形。

**本轮证据：** 摘要；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://aisel.aisnet.org/misq/vol49/iss1/6/)：已打开官方期刊存档/出版页面，核读题名、作者、期刊记录与摘要。（2026-11-09）
- [metadata](https://api.crossref.org/works/10.25300/MISQ/2024/18026)：实际读取 Crossref 官方注册记录，用于核对 DOI、题名、作者及发表日期；未作为全文阅读证据。（2026-11-09）

**主题：** 测量误差与下游推断 · 测量验证与可比性

<a id="ershov-2025-undisclosed-sponsorship"></a>
### Frontiers: How Much Influencer Marketing Is Undisclosed? Evidence from Twitter

**2025 · Marketing Science · 期刊** · 期刊研究 · 主目录

**作者：** Daniel Ershov; Yanting He; Stephan Seiler

**研究内容：** 推文没有披露赞助时，研究者看不到真实的商业关系。作者用已披露赞助的帖子和筛选出的普通帖子构造训练样本，用文字特征识别潜在赞助，并考察误分类会怎样改变未披露比例的估计。

**为什么读：** 将代理标签、文本分类和总体占比估计连起来。借此可以检查正负样本怎样选取，以及错分如何传导到最终变量。

**适用条件与限制：** 已披露与隐性赞助的语言可能不同，筛出的普通帖子也可能缺乏代表性。预测标签无法证明具体交易，换平台后需重新验证。方法依据作者稿选段，未逐项比对正式版或复现。

**本轮证据：** 部分正文；核验日期 2026-12-18。未独立复现实验。

**来源：**

- [publication](https://pubsonline.informs.org/doi/abs/10.1287/mksc.2024.0838)：出版商摘要页索引确认 2025 年 3 月 24 日在线发表，44 卷 3 期，505–515 页。直连受限。（2026-12-18）
- [publication](https://api.crossref.org/works/10.1287/mksc.2024.0838)：Crossref 核对出版社登记的 DOI、作者顺序和卷期页码。（2026-12-18）
- [content](https://discovery.ucl.ac.uk/id/eprint/10207237/1/Ershov%2C_influencers_final.pdf)：核读 UCL 存档的 2025 年 2 月 20 日作者稿第 6–10 页选段，含训练样本构造和误分类调整。发表身份据期刊页和登记信息。（2026-12-18）

**年份与版本说明：** published_online：2025-03-24；卷期年：2025

**主题：** 测量误差与下游推断 · 文本标注与人工判断 · 测量验证与可比性

<a id="dehaan-2024-ticker-search"></a>
### Measuring Investor Attention Using Google Search

**2024 · Management Science · 期刊** · 期刊研究 · 主目录

**作者：** Ed deHaan; Alastair Lawrence; Robin Litjens

**研究内容：** 作者追踪搜索股票代码之后访问的网站，检查这些查询是否与投资相关。作者发现，单用股票代码容易混入同名词的其他含义，在查询中加上 stock 能减轻这类误差。

**为什么读：** 用查询后行为验证短文本的实际意图，并检验误分类是否与企业特征有关，可用于判断测量误差如何影响后续回归。

**适用条件与限制：** 搜索后的访问行为只是意图的间接证据，改写查询也可能漏掉未使用限定词的投资者。仅核读摘要和出版记录，未复现。

**本轮证据：** 摘要；核验日期 2026-12-24。未独立复现实验。

**来源：**

- [publication](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.02174)：INFORMS 原站直连受限。按 Tilburg University 保存的正式排印稿确认 2024 年 10 月 29 日在线，出版登记为 2025 年 71 卷 7 期，6275–6297 页。（2026-12-24）
- [content](https://research.tilburguniversity.edu/files/116296636/dehaan-et-al-2024-measuring-investor-attention-using-google-search.pdf)：机构保存的正式排印稿首页和摘要，结合出版登记核对作者、在线日期和测量误差的验证方法。（2026-12-24）
- [publication](https://research.tilburguniversity.edu/en/publications/measuring-investor-attention-using-google-search/)：Tilburg University 的出版记录和正式版本入口。（2026-12-24）

**年份与版本说明：** published_online：2024-10-29；卷期年：2025

**主题：** 测量误差与下游推断 · 测量验证与可比性 · 构念定义与操作化

<a id="zhang-2024-text-parallel-mediation"></a>
### Using Text Analysis in Parallel Mediation Analysis

**2024 · Marketing Science · 期刊** · 期刊研究 · 主目录

**作者：** Judy (Zijing) Zhang; H. Alice Li; Greg M. Allenby

**研究内容：** 在主题模型中联合纳入处理变量与结果，以主题概率表示多个潜在中介，并用词汇先验纳入研究者关心的路径。未设种子的主题允许发现其他解释线索。

**为什么读：** 直接把开放式回答转为中介变量，并连接文本变量构建与下游统计分析。

**适用条件与限制：** 仅读官方摘要，未审计模型识别、测量误差处理或因果中介假设。把文本主题称为中介或拟合处理—结果关系不自动证明因果机制；未确认或运行代码、未复现。

**本轮证据：** 摘要；核验日期 2026-12-07。未独立复现实验。

**来源：**

- [publication](https://pubsonline.informs.org/doi/10.1287/mksc.2023.0045)：INFORMS确认三位作者、2024-04-02在线及43(5):953–970。原始出版记录可读索引与出版社Crossref登记交叉核验；直接HTTP请求403。（2026-12-07）
- [content](https://pubsonline.informs.org/doi/10.1287/mksc.2023.0045)：读取摘要。（2026-12-07）
- [metadata](https://api.crossref.org/works/10.1287/mksc.2023.0045)：出版社登记核对题名、作者、DOI及卷期。（2026-12-07）

**年份与版本说明：** online_first：2024-04-02；卷期年：2024

**主题：** 测量误差与下游推断 · 构念定义与操作化

<a id="angelopoulos-2023-prediction-powered-inference"></a>
### Prediction-powered inference

**2023 · Science · 期刊** · 期刊研究 · 主目录

**作者：** Anastasios N. Angelopoulos; Stephen Bates; Clara Fannjiang; Michael I. Jordan; Tijana Zrnic

**研究内容：** 将少量带真实标签的观测与大量模型预测结合，用标签样本校正预测误差并构造目标总体参数的置信区间。

**为什么读：** 为文本变量的验证预算提供推断起点：独立标签既用于检查分类质量，也可用于校正估计。

**适用条件与限制：** 有效性依赖具体抽样和推断条件；不能把方便取得的标签当作代表性验证样本。校正统计估计不自动证明构念的内容效度。

**本轮证据：** 摘要；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://www.stat.ubc.ca/~john/papers/AngelopoulosScience2023.pdf)：机构保存的Science正式排印稿首页与刊期支持发表身份；出版社入口返回403。（2026-11-09）
- [content](https://arxiv.org/abs/2301.09633)：读取作者预印本摘要；与正式题名及作者对应，不以arXiv单独证明发表。（2026-11-09）

**其他目录：** [good_llm_stats_papers](https://github.com/sjsj0101/good_llm_stats_papers/blob/main/data/supplementary.yaml)

**主题：** 测量误差与下游推断

<a id="egami-2023-imperfect-surrogates"></a>
### Using Imperfect Surrogates for Downstream Inference: Design-based Supervised Learning for Social Science Applications of Large Language Models

**2023 · NeurIPS · 主会** · 会议论文 · 主目录

**作者：** Naoki Egami; Musashi Hinck; Brandon M. Stewart; Hanying Wei

**研究内容：** 将有偏的自动标签与较小的高质量人工标签样本结合，提出设计型监督学习估计量，以控制金标准抽样概率来支持下游回归推断。

**为什么读：** 直接回答如何把 LLM 或其他分类器的代理标签用于统计推断，而不只评价标签预测准确率。

**适用条件与限制：** 推断保证依赖金标准标签及其抽样设计，并有相应渐近条件；它校正代理误差，不替代目标构念和金标准本身的有效性论证。

**本轮证据：** 摘要；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://papers.neurips.cc/paper_files/paper/2023/hash/d862f7f5445255090de13b825b880d59-Abstract-Conference.html)：检索工具返回该官方出版记录的完整题名、作者、发表身份及摘要缓存；页面直连失败（超时/403/重定向受限），没有获取出版全文。（2026-11-09）
- [content](https://arxiv.org/abs/2306.04746)：已打开 arXiv 记录并核读摘要，与官方 NeurIPS 2023 main-track 索引同题同作者；保留预印本版本关联。（2026-11-09）

**主题：** 测量误差与下游推断 · 文本标注与人工判断 · 测量验证与可比性

<a id="qiao-2021-misclassification-bias"></a>
### Correcting Misclassification Bias in Regression Models with Variables Generated via Data Mining

**2021 · Information Systems Research · 期刊** · 期刊研究 · 主目录

**作者：** Mengke Qiao; Ke-Wei Huang

**研究内容：** 分析数据挖掘生成的分类变量进入线性与非线性回归时的误分类偏差，推导所研究模型的校正式，并据校正后目标系数的精度选择分类模型。

**为什么读：** 直接处理从文本分类标签到回归推断的误差传播，区分预测指标与目标参数精度。

**适用条件与限制：** 一致性与精度结论依赖论文模型、误分类机制和可估计的校正量，不能从低分类准确率推得任意应用仍可可靠推断。

**本轮证据：** 摘要；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://pubsonline.informs.org/doi/10.1287/isre.2020.0977)：已打开官方期刊存档/出版页面，核读题名、作者、期刊记录与摘要。（2026-11-09）
- [metadata](https://api.crossref.org/works/10.1287/isre.2020.0977)：实际读取 Crossref 官方注册记录，用于核对 DOI、题名、作者及发表日期；未作为全文阅读证据。（2026-11-09）

**主题：** 测量误差与下游推断 · 测量验证与可比性

<a id="yang-2018-mind-the-gap"></a>
### Mind the Gap: Accounting for Measurement Error and Misclassification in Variables Generated via Data Mining

**2018 · Information Systems Research · 期刊** · 观点／方法评论 · 主目录

**作者：** Mochen Yang; Gediminas Adomavicius; Gordon Burtch; Yuqing Ren

**研究内容：** 展示数据挖掘产生的回归变量即使预测表现较好，也可能引入系统估计偏差；讨论并通过模拟及案例演示 SIMEX 与 MC-SIMEX 的误差校正。

**为什么读：** 为把文本预测分数当作观测变量的实证研究提供误差诊断和校正入口。

**适用条件与限制：** 校正依赖误差方差或混淆矩阵等信息及其与分析样本的相容性；复杂误差与模型设定下不能将示例效果视为普遍保证。

**本轮证据：** 摘要；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://pubsonline.informs.org/doi/10.1287/isre.2017.0727)：已打开官方期刊存档/出版页面，核读题名、作者、期刊记录与摘要。（2026-11-09）
- [metadata](https://api.crossref.org/works/10.1287/isre.2017.0727)：实际读取 Crossref 官方注册记录，用于核对 DOI、题名、作者及发表日期；未作为全文阅读证据。（2026-11-09）

**主题：** 测量误差与下游推断 · 测量验证与可比性

## 补充（5 篇）

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · SSRN · 预印本 | [Completions, Not Convictions: Can LLM Outputs Proxy for Human Expectations?](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7265538)<br>[解读与来源](../topics/measurement-error-and-inference.md#nagel-2026-completions-not-convictions) | 为生成变量的测量有效性与下游推断提供边界案例：回答看似合理，不等于保留目标群体的分布或变量关系。研究重点是生成预期的代理有效性，距从既有文本提取研究构念仍有一步，因此作为邻近测量方法列入补充，并与测量验证主题交叉阅读。 |
| 2026 · arXiv · 预印本 | [Counting Under Disagreement: Dollar-Weighted Measurement, Selective Machine Labelling and Budgeted Human Review from Disagreeing AI Readers of Administrative Text](https://arxiv.org/abs/2611.13215)<br>[解读与来源](../topics/measurement-error-and-inference.md#koomullil-2026-counting-disagreement) | 直接连接文本标签误差、总体加权估计和人工验证样本的选择，说明标注准确率、金额误差与区间有效性不是同一评价目标。 |
| 2026 · SSRN · 预印本 | [Generative Measurement Systems](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7441858)<br>[解读与来源](../topics/measurement-error-and-inference.md#li-2026-generative-measurement-systems) | 以众筹项目披露的执行与履约风险为例，几套评分即使彼此一致，也可能共享同一种误差。本文展示了如何用受控案例检查这些评分反映目标特征的程度，以及共享误差怎样影响风险与融资成功之间的估计关系。 |
| 2026 · arXiv · 预印本 | [Mining Meaning: Measurement Error in AI-Assisted Literature Reviews](https://arxiv.org/abs/2609.27686)<br>[解读与来源](../topics/measurement-error-and-inference.md#michler-2026-mining-meaning) | 直接检验文本抽取误差是否改变研究结论，说明测量验证需要对应最终变量与推断的粒度。 |
| 2018 · The Annals of Applied Statistics · 期刊 | [Statistical paradises and paradoxes in big data (I): Law of large populations, big data paradox, and the 2016 US presidential election](https://doi.org/10.1214/18-AOAS1161SF)<br>[解读与来源](../topics/measurement-error-and-inference.md#meng-2018-big-data-paradox) | 作为辅助统计背景，帮助区分增加可编码文本数量与改善目标总体覆盖；低标注成本本身不是代表性证据。 |


<a id="nagel-2026-completions-not-convictions"></a>
### Completions, Not Convictions: Can LLM Outputs Proxy for Human Expectations?

**2026 · SSRN · 预印本** · 预印本／工作论文 · 补充

**作者：** Stefan Nagel; Claire Tseng; Dacheng Xiu

**研究内容：** 以预测市场、分析师预测和家庭调查中的人类预期为参照，检验LLM生成预期能否充当测量代理。作者报告，替换为生成数据会扭曲部分群体差异和回归结论；利用真人验证数据的predict-then-debias校正可缩小所考察的回归系数差距。

**为什么读：** 为生成变量的测量有效性与下游推断提供边界案例：回答看似合理，不等于保留目标群体的分布或变量关系。研究重点是生成预期的代理有效性，距从既有文本提取研究构念仍有一步，因此作为邻近测量方法列入补充，并与测量验证主题交叉阅读。

**适用条件与限制：** 本轮仅核验当前官方摘要和书目记录，未取得2026-11-09修订版全文、未确认正式发表或录用，未复现实验。SSRN直接访问受限，作者和版本信息来自其可读检索记录，摘要与工作论文身份由Chicago Booth页面交叉核对。不把旧版局部阅读当作新版证据，也不将特定模型与场景的结果推广为所有LLM均无法代理人类预期。

**本轮证据：** 摘要；核验日期 2026-11-28。未独立复现实验。

**来源：**

- [publication](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7265538)：SSRN原始页面的可读检索记录确认当前题名、三位作者、DOI、2026-08-13首发及2026-11-09最近修订；直接打开返回403。仅证明工作论文记录，不证明正式录用。（2026-11-28）
- [content](https://www.chicagobooth.edu/research/fama-miller/finance-research/working-papers/2026/completions-not-convictions)：Fama-Miller官方页可读当前题名、摘要和Working Paper标识；支持三类人类预期参照、替代后的群体差异与回归偏差，以及真人验证数据的校正作用。页面仅链接两位本校教师，完整作者顺序以SSRN为准。（2026-11-28）

**年份与版本说明：** 预印本首发：2026-08-13；latest_revision_date：2026-11-09

**版本说明：** 按SSRN当前Human Expectations题名收录；最近修订记录标记80页，本轮未读该版全文。两个Human Beliefs旧题名沿用既有LLM统计目录的版本关联，不另计论文，也不将旧稿的数值结果移植到当前版本。

**其他目录：** [good_llm_stats_papers](https://github.com/sjsj0101/good_llm_stats_papers/blob/main/data/supplementary.yaml)

**主题：** 测量误差与下游推断 · 测量验证与可比性

<a id="koomullil-2026-counting-disagreement"></a>
### Counting Under Disagreement: Dollar-Weighted Measurement, Selective Machine Labelling and Budgeted Human Review from Disagreeing AI Readers of Administrative Text

**2026 · arXiv · 预印本** · 预印本／工作论文 · 补充

**作者：** George Koomullil

**研究内容：** 研究同一文本标签复用于多条行政记录、目标为金额总量且读者有分歧时的测量问题，将设计加权校正、选择性机器标注与有限预算人工复核放在同一流程中，并区分理论条件、近似程序与经验评估。

**为什么读：** 直接连接文本标签误差、总体加权估计和人工验证样本的选择，说明标注准确率、金额误差与区间有效性不是同一评价目标。

**适用条件与限制：** 仅核验预印本；短评只据摘要及引言，未通读证明、表格或复现。选择性标注的部署误差控制尚未建立，读者分歧会改变估计，机构级区间存在覆盖不足，不能把实验校正效果写成普适有效性保证。

**本轮证据：** 部分正文；核验日期 2026-11-15。未独立复现实验。

**来源：**

- [publication](https://arxiv.org/abs/2611.13215)：官方arXiv元数据确认2026-11-09首发及v1；HTML签名交叉确认单作者，不采用自动生成描述中不一致的人数。未确认正式录用。（2026-11-15）
- [content](https://arxiv.org/html/2611.13215v1)：阅读摘要与引言，明确部署误差控制未建立；未通读全文。作者关联Zenodo复现记录10.5281/zenodo.23285230，但本轮该跳转不可读，未验证内容或运行代码。（2026-11-15）

**年份与版本说明：** first_preprint：2026-11-09

**主题：** 测量误差与下游推断 · 文本标注与人工判断 · 人机协作与使用条件

<a id="li-2026-generative-measurement-systems"></a>
### Generative Measurement Systems

**2026 · SSRN · 预印本** · 预印本／工作论文 · 补充

**作者：** Kun Li; Lin Hu; Bin Gu

**研究内容：** 多种大语言模型评分流程读取同一份文本时，可能一起高估或低估某个难以直接观察的特征。作者让各流程同时评估真实文本和研究者预先设定特征水平的校准案例，估计各项评分的响应方向和误差相关性，再校正后续回归系数。作者报告，在已知真实系数的模拟和受控测试中，校正后的估计接近真值。

**为什么读：** 以众筹项目披露的执行与履约风险为例，几套评分即使彼此一致，也可能共享同一种误差。本文展示了如何用受控案例检查这些评分反映目标特征的程度，以及共享误差怎样影响风险与融资成功之间的估计关系。

**适用条件与限制：** 校准案例中的误差关系能否用于真实文本，需要结合应用场景检验。Kickstarter 项目披露的风险程度缺少可直接核对的真值。作者用留出的评分数据检查模型预测的相关性，这一步无法直接验证回归系数或确立因果关系。本轮仅核读摘要和书目。

**本轮证据：** 摘要；核验日期 2026-12-28。未独立复现实验。

**来源：**

- [publication](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7441858)：SSRN 索引记录列出题名、三位作者和首次发布日。原始页面与全文未能直接打开。（2026-12-28）
- [content](https://api.crossref.org/works/10.2139/ssrn.7441858)：读取出版方提交的摘要与注册信息，核对作者顺序、DOI、预印本类型、校准方法、受控测试及众筹应用。（2026-12-28）
- [metadata](https://wiseconf2026.github.io/WISE-2026-Program.pdf?v=20261214)：WISE 2026 官方议程在 12 月 17 日第 2 场第 3 分会列出同题报告。议程中的作者顺序与 SSRN 有别，书目按 SSRN 和 Crossref 登记顺序排列。（2026-12-28）

**年份与版本说明：** 预印本首发：2026-09-11

**其他目录：** [good_llm_stats_papers](https://github.com/sjsj0101/good_llm_stats_papers/blob/main/data/supplementary.yaml)

**主题：** 测量误差与下游推断 · 测量验证与可比性

<a id="michler-2026-mining-meaning"></a>
### Mining Meaning: Measurement Error in AI-Assisted Literature Reviews

**2026 · arXiv · 预印本** · 预印本／工作论文 · 补充

**作者：** Jeffrey D. Michler; Kieran Douglas; Anna Josephson

**研究内容：** 把LLM辅助文献综述视为测量过程，在降雨工具变量文献中比较零样本、检索增强与监督微调生成的分类和关系抽取数据。作者发现粗粒度概括较稳定，但更细的变量与关系判断依赖测量系统，常用分类分数不足以支持下游推断。

**为什么读：** 直接检验文本抽取误差是否改变研究结论，说明测量验证需要对应最终变量与推断的粒度。

**适用条件与限制：** 本轮核验arXiv v2并读取语料构建、模型实现、讨论和结论选段，未核验正式录用。结果来自特定经济学文献与标注设计；多个系统相互一致仍可能共同出错，不能据此认定测量有效或证明所有LLM任务均如此。未复现。

**本轮证据：** 部分正文；核验日期 2026-12-13。未独立复现实验。

**来源：**

- [publication](https://arxiv.org/abs/2609.27686)：arXiv确认首发日期、三位作者及2026-12-02的v2；仅证明预印本身份。（2026-12-13）
- [content](https://arxiv.org/html/2609.27686v2)：读取第3、4、7、8节选段；区分任务指标、系统间一致与下游有效性。（2026-12-13）

**年份与版本说明：** arxiv_original：2026-09-23；arxiv_updated：2026-12-02

**其他目录：** [good_llm_stats_papers](https://github.com/sjsj0101/good_llm_stats_papers)

**主题：** 测量误差与下游推断 · 测量验证与可比性 · 文本标注与人工判断

<a id="meng-2018-big-data-paradox"></a>
### Statistical paradises and paradoxes in big data (I): Law of large populations, big data paradox, and the 2016 US presidential election

**2018 · The Annals of Applied Statistics · 期刊** · 期刊研究 · 补充

**作者：** Xiao-Li Meng

**研究内容：** 将总体均值误差分解为数据质量、数据量和问题难度，解释带选择偏差的大样本为何仍可能产生很有把握的错误结论。

**为什么读：** 作为辅助统计背景，帮助区分增加可编码文本数量与改善目标总体覆盖；低标注成本本身不是代表性证据。

**适用条件与限制：** 主要讨论选择与记录机制引起的总体推断问题，不是LLM标注误差修正或构念效度方法。

**本轮证据：** 部分正文；核验日期 2026-11-09。未独立复现实验。

**来源：**

- [publication](https://statistics.fas.harvard.edu/sites/g/files/omnuum10116/files/statistics-2/files/statistical_paradises_and_paradoxes.pdf)：作者机构保存的正式排印稿首页列出刊名、2018卷期与DOI；读取摘要和误差分解引言。Project Euclid直接页面未返回正文。（2026-11-09）

**主题：** 测量误差与下游推断

## 跨主题阅读

| 年份 / 来源 | 论文 | 阅读价值 |
| --- | --- | --- |
| 2026 · ICML · 主会 | [Beyond Benchmarks: Toward Causally Faithful Evaluation of Large Language Models](https://proceedings.mlr.press/v306/tian26d.html)<br>[解读与来源](../topics/validation-and-comparability.md#tian-2026-evaluation-attribution) | 为把文本回答汇总成模型能力指标提供敏感性检查，帮助识别哪些评分差异来自题目与测评条件。 |
| 2026 · ICLR · 主会 | [Is Your Paper Being Reviewed by an LLM? Benchmarking AI Text Detection in Peer Review](https://proceedings.iclr.cc/paper_files/paper/2026/hash/64592277a1cbb02ed6e26b6e9e5f458c-Abstract-Conference.html)<br>[解读与来源](../topics/validation-and-comparability.md#yu-2026-review-detection) | 说明把文本来源编码为二元变量时，需验证判定阈值并明确如何处理混合写作。 |
| 2026 · Behavior Research Methods · 期刊 | [Measuring complex constructs in large-scale text with computational social mixed methods](https://link.springer.com/article/10.3758/s13428-026-03046-5)<br>[解读与来源](../topics/construct-operationalization.md#herderich-2026-complex-constructs) | 直接回答如何从研究构念和编码规则构造文本变量，并让变量误差进入后续分析，而不只优化分类分数。 |
| 2025 · Management Science · 期刊 | [The News in Earnings Announcement Disclosures: Capturing Word Context Using LLM Methods](https://pubsonline.informs.org/doi/10.1287/mnsc.2024.05417)<br>[解读与来源](../topics/validation-and-comparability.md#siano-2025-earnings-news) | 展示如何为新的文本变量设置词典、其他模型和结构化财务指标三类比较基准，检查它提供了多少额外信息。 |
| 2024 · Management Science · 期刊 | [A Structural Topic and Sentiment-Discourse Model for Text Analysis](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.00261)<br>[解读与来源](../topics/construct-operationalization.md#chen-2024-structural-topic-sentiment-discourse) | 把主题出现程度和主题内部的情感、话语区分为可分析的文本变量，提供从文本表征到统计分析的方法基础。 |
| 2023 · MIS Quarterly · 期刊 | [Extracting Actionable Insights from Text Data: A Stable Topic Model Approach](https://aisel.aisnet.org/misq/vol47/iss3/3/)<br>[解读与来源](../topics/validation-and-comparability.md#yang-2023-stable-lda) | 连接文本变量的重复性与后续实证结论，是评估主题测量稳定性的直接方法文献。 |
| 2022 · Information Systems Research · 期刊 | [sDTM: A Supervised Bayesian Deep Topic Model for Text Analytics](https://pubsonline.informs.org/doi/10.1287/isre.2022.1124)<br>[解读与来源](../topics/construct-operationalization.md#yang-2022-sdtm) | 直接讨论文本主题变量的构造误差如何影响后续分析，可用于比较无监督与有监督的操作化方式。 |
| 2026 · arXiv · 预印本 | [Auditing the Validity of LLM-Generated Survey Responses: An Exploratory Evaluation of Nonresponse, Respondent Linkage, and Calibration](https://arxiv.org/abs/2612.09959)<br>[解读与来源](../topics/validation-and-comparability.md#leger-2026-survey-response-audit) | 提供生成研究变量的效度审计参照；研究对象是模拟调查回答而非从既有文本提取构念，因此作为邻近测量方法列补充。 |
| 2026 · arXiv · 预印本 | [Observational Equivalence of LLM and Human Annotation](https://arxiv.org/abs/2609.22133)<br>[解读与来源](../topics/annotation-and-judgment.md#nakamura-2026-observational-equivalence) | 把标注分歧与文本、规则本身的歧义联系起来，帮助区分标签一致性、人工参照的可靠性与下游推断，而不是默认人类标签永远正确。 |
| 2026 · arXiv · 预印本 | [Same Text, Different Numbers: The Divergence of LLM-Based Measures](https://arxiv.org/abs/2609.31013)<br>[解读与来源](../topics/validation-and-comparability.md#boustanifar-2026-same-text-different-numbers) | 直接检验模型选择是否改变同一构念的文本变量及下游推断，适合设计跨模型稳健性和测量可比性检查，而非仅把金融文本作为应用。 |
| 2026 · arXiv · 预印本 | [The Measurement Revolution? Credible Measurement and Inference in the Age of AI](https://arxiv.org/abs/2608.23524)<br>[解读与来源](../topics/validation-and-comparability.md#dell-2026-measurement-revolution) | 直接连接文本等非结构化材料的变量构造、构念判断、验证设计与下游推断，可作为阅读具体标注和误差校正方法之前的研究地图。 |
