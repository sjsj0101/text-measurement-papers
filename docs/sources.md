# 来源与检索边界

[返回目录](../README.md) · [可复查的查询与筛选摘要](../data/search-log.json)

基础快照截至 **2026-11-09**，当时收录51篇主目录和12篇补充；后续定向更新见[检索摘要](../data/search-log.json)和下方记录，当前计数以[目录首页](../README.md)为准。目录以研究问题组织材料，不声称系统综述、全部相关文献或任何venue-year单元的完整覆盖。

## 种子与新增

初始60条引用全部完成本轮筛选：59篇进入目录，1篇一般信息系统实施中的用户抵抗研究因缺少直接文本测量关联而排除。预印本、正式发表版和改题版本合并为同一研究；旧引用中的标题、年份、作者与track由本轮来源核对修正。

另从EDITH命中中新增4篇：ITEM Ontology、RAD、PassivePy及叙事性文本测量研究。每篇的原始来源、中文说明、相关性和证据限制见主题详情。初始种子仅用于发现，不能作为发表身份证据。

## 基础快照的EDITH检索

2026-11-09使用当前原生FTS5入口，查询当时包含41,873条记录的本机文献库；数据库以只读方式打开，执行前后内容校验和一致。

| 口径 | 结果 |
| --- | ---: |
| 查询数 | 74（60个种子题名、14个主题短语） |
| 各查询命中数之和，含跨查询重复 | 263 |
| 返回的唯一库记录 | 180 |
| 零命中查询 | 40 |
| 达到返回上限的查询 | 1 |
| 映射到最终收录研究的库记录 | 33 |
| 去重后收录的EDITH命中研究 | 27 |
| 其中超出初始种子的新收录 | 4 |

种子题名检索不限年份，每个查询最多返回20条；主题短语检索限定1990–2026年、不限定期刊，每个查询最多返回60条。`measurement error`命中128条，仅返回60条；未将其未返回部分视为已筛查。具体查询、条件、命中及返回数保存在[检索摘要](../data/search-log.json)。

180条返回记录的处置为：33条映射到27篇已收录研究，1条范围外，136条在题名和返回元数据初筛后未选入首版，10条保留为后续深查线索。后者含一个重复题名，共9个不同题名，尚未完成出版与内容核验。它们保留在检索摘要中，不计入63篇已收录论文，也不等于已经建立正式待核验条目。未选入不代表论文质量低或已逐篇读完。

## 网络核验与证据层次

网络核验围绕种子及EDITH候选的准确身份、正式版本、文章类型和内容展开。优先读取官方期刊、ACL Anthology、会议proceedings、官方接收名单及OpenReview记录；预印本用arXiv等原始入口。出版商限制访问时，逐条记录实际读取的是官方页索引内容、作者机构保存的正式排印稿、接受稿还是注册元数据。

每条论文保留`publication/content/metadata`用途的来源与真正核验日期。多数条目依据摘要，少量读取部分正文；没有把摘要核验写成阅读全文或实验复现。存在访问限制的条目保留限制说明，而不是声称所有外部链接已直接打开成功。

特别处理了以下容易混淆的情况：

- Prompt2Model标为System Demonstrations；Findings、Industry、Workshop各自标注。Workshop放在补充阅读。
- Active Synthetic Data Generation的官方COLM接收状态与arXiv版本关联，明确标为已接收；因任务与社会科学文本测量的距离列入补充。
- SetFit、GLiClass及缺乏官方会议证据的工作保留为预印本／工作论文，不依据作者自述升级发表身份。
- TrueTeacher使用正式发表题名，关联旧题名；首次在线年与卷期年不同的期刊论文在详情中说明。后续网站迁移日期不当作首次发表年。

## 跨仓库核对与已知缺口

本轮对四个已有仓库的372条记录进行了身份比对，包括主数据、LLM统计补充／待核验及量化金融期刊watchlist。识别到1篇相同研究：Prediction-powered inference；保留双向阅读所需的对方稳定ID与公开入口，详见[跨仓库关系](related-repositories.md)。未直接匹配不表示主题没有重叠。

后续优先事项是核验上述9个题名、扩展未返回的测量误差候选，以及根据实际选定的研究问题补足非英语文本、跨领域等值和独立真实标签评价。20个候选方向只是阅读与设计入口，其新颖性尚未做逐项充分检索论证。

私有库记录、完整摘要、全文、原始响应与本机路径不进入公开目录。本机维护日志由排除提交的HANDOFF记录位置。

## 2026-11-28：生成预期的测量与推断

定向交叉收录[Completions, Not Convictions](../topics/measurement-error-and-inference.md#nagel-2026-completions-not-convictions)，新增1篇补充，目录现为54篇主目录、24篇补充、0篇待核验。它检验LLM生成预期能否代理人类测量，为测量误差与下游推断提供邻近方法案例；与从既有文本提取研究构念的任务仍有区别，故列为补充。关联`good_llm_stats_papers`中的稳定ID `w-80fc1332fb32`，本库内只计一次。

本轮重新查询当前EDITH文献库的全部配置期刊与年份：四项FTS元数据查询分别为`"Completions" AND "Convictions"`、`"LLM Outputs" AND "Human Expectations"`、`"LLM Probabilities" AND "Human Beliefs"`及`"Nagel" AND "Tseng" AND "Xiu"`，另按题名片段和DOI核对。查询全部成功、零命中、无截断，EDITH最终纳入0篇；经网络来源核验的跨库候选纳入1篇。此次定向身份查询不改变基础快照、累计EDITH收录数或历史覆盖缺口；公开记录见[增量检索摘要](../data/search-log.json)。

[SSRN原始记录](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7265538)的可读检索内容支持当前题名、三位作者、DOI、2026-08-13首发及2026-11-09修订；直接访问返回403。[Chicago Booth官方页](https://www.chicagobooth.edu/research/fama-miller/finance-research/working-papers/2026/completions-not-convictions)交叉确认当前摘要与工作论文身份。本轮证据限于摘要与书目，未取得最新修订版全文或确认正式录用，未复现实验；继承的旧题名仅用于版本去重，不把旧稿局部阅读当作新版全文证据。

## 2026-12-28 多项文本评分的共同误差

将 [Generative Measurement Systems](../topics/measurement-error-and-inference.md#li-2026-generative-measurement-systems) 收入补充文献，放在“测量误差与下游推断”主题。几套评分流程使用同一份文本时，误差可能相关。该研究用受控案例考察评分如何随目标特征变化，再将校准信息用于真实样本的回归分析。

[SSRN 索引记录](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7441858)列出 2026 年 9 月 11 日首发。[Crossref 注册信息与摘要](https://api.crossref.org/works/10.2139/ssrn.7441858)确认预印本类型与署名顺序。[WISE 2026 议程](https://wiseconf2026.github.io/WISE-2026-Program.pdf?v=20261214)列出同题报告，三位作者的排列顺序有别。按 SSRN 版本计为一项研究。全文未取得，短评依据摘要，未复现实验。

本轮在 EDITH 全部期刊与年份中执行五项元数据查询，另核对题名和 DOI，均成功且无命中。EDITH 纳入 0 篇，网络核验后新增 1 篇补充。[检索摘要](../data/search-log.json)记录了查询条件和结果。
