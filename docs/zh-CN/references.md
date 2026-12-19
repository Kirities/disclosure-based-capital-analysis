# 参考资料与来源追踪

[English](../en/references.md)

## 经核实的一手资料

1. **AFFIN Hwang Investment Bank Berhad。**《截至 2025 年 12 月 31 日财年的第三支柱披露》。[官方 PDF](https://www.affingroup.com/storage/ahib/financial-information/2025/quarter04/PILLAR-3-DISCLOSURES-For-The-Financial-Year-Ended-31-December-2025.pdf)。主要定位：PDF 第 2—3 页为范围与资本管理，第 4—7 页为不同实体的 RWA，第 9 页（印刷第 8 页）表 2 为资本金额与比率。访问日期：2026 年 11 月 5 日。原报告第 25—30 页也嵌入了相应财务表格；本仓库提供链接，不重复发布完整资料。
2. **马来西亚国家银行（BNM）。**2024 年 5 月 6 日，关于因违反《2013 年金融服务法》和《2013 年伊斯兰金融服务法》而对 14 家金融机构处以行政罚款的[官方公告](https://www.bnm.gov.my/-/ea-strpt)。处罚作出日期为 2024 年 1 月 30 日；表 1 列示 Affin Bank Berhad 罚款 120,000 马币。该实体不同于 AHIBB。访问日期：2026 年 11 月 5 日。
3. **国际标准化组织。**2018 年，《ISO 31000:2018：风险管理——指南》。[官方概述](https://www.iso.org/standard/65694.html)。仅用于框架背景，未审阅付费标准全文，不据此推断具体评分阈值或认证结论。访问日期：2026 年 11 月 5 日。

4. Shapley, L. S. (1953). [A Value for n-Person Games](https://doi.org/10.1515/9781400881970-018). In H. W. Kuhn & A. W. Tucker (Eds.), *Contributions to the Theory of Games*, Vol. II, pp. 307–318. Princeton University Press. 已核对出版方题录。资本比率分解是本研究的应用。

## 原始材料记录

AHIBB 案例报告共 38 页，提供示例风险评分和信用情景假设。资本和风险加权资产数据取自上列第三支柱披露。

原文件 SHA-256：

```text
b2451640aa71dd164fac5551ea83b726b5da94b1103b3e723b4604ea80fb743f
```

完整原件、提取文本和检查图像保存在工作副本被忽略的 `local/source/` 中，不属于公开仓库。第 1—4 页为行政内容；第 5—16 页为主体分析；第 17—24 页为参考资料、分析表及建议；第 25—30 页为第三方披露截图；第 31—38 页为查重及考核材料。本项目仅发展与研究相关的内容。

原参考书目中的其他题名和机构资料，其准确出版身份或定量主张支持未在本项目中核实，因此不直接列为经验证文献。尤其是 AI 生产率提升比例、市场份额、所谓 2026 年执法细节和精确行业阈值，不作为已确立发现。一般预期损失计算在正文中明确推导，不宣称完整实现 MFRS 9。

## 研究状态

本项目属于描述性财务分析及条件情景扩展。现有证据不涵盖内部事件校准或实际运营实施。外部文档保留原使用条款，本仓库提供链接，不重复发布全文。

## 2026 年 12 月 18—19 日来源复核

下载的第三支柱披露文件 SHA-256 为 `b21e6c516bd8b8b762789a80ed92af080908aa7c1d8af9875375ddb925e4ea0d`。PDF 第 9 页表 2 与[四行实体年度数据](../../data/disclosed_capital.csv)的 32 个数值一致。逐列比对普通股一级资本、总资本、信用、市场、操作及合计风险加权资产（千林吉特），以及两项披露比率（百分比）。2025 年两列的比率在披露精度下相同，资本额与风险加权资产各不相同。国家银行公告确认表 1 第 7 项及两个日期。第 10 项另列 Affin Islamic Bank Berhad，金额相同。两项均不能证明 AHIBB 受罚。

非公开 PDF 指纹与上文一致。第 19 页信用表 20 个数值、第 22 页概率与影响评分 14 个数值、第 23—24 页拟议预算 6 个数值均与 CSV 一致。这 40 项核对只确认录入准确，未取得银行台账或内部校准依据。

### 原件第 17 页八条书目的处理

第三支柱披露及 ISO 分别对应上文第 1 项和第 3 项，其余六项逐条核查如下。

- [COSO](https://www.coso.org/guidance-erm) 确认 2017 年企业风险管理框架，概要未支持具体分档数值。
- [国家能源转型路线图](https://www.ekonomi.gov.my/sites/default/files/2023-08/National%20Energy%20Transition%20Roadmap.pdf)可确认 2023 年政策文件，不能据以确定具体项目资金流向。
- [KWAP](https://www.kwap.gov.my/media-centre/kwap-launches-dana-iklim-catalysing-malaysias-sustainable-investment-ecosystem-2) 记录 Dana Iklim+ 于 2025 年 10 月 16 日推出。原引 2024 年框架题名未确认。
- [2014 年财务报表附注](https://spsetia-cdn-f9hffqarazcwc5fj.a03.azurefd.net/wp-content/uploads/2025/04/annual-report-2014.pdf#page=118)可旁证 MFRS 9 于 2014 年 11 月发布。未取得 MASB 标准原文，不据此判定合规性。
- 可确认[马来西亚证券委员会 2025 年报](https://www.sc.com.my/api/documentms/download.ashx?id=3a909f9b-9a95-45ed-8d38-d182b3ccbb53#page=11)，未确认原引同年伊斯兰资本市场发展报告独立出版。
- 未找到与原引 2025 年 BCG 生成式人工智能及前台生产率报告题名完全相符的出版记录，不采用其量化主张。

第 18 页提及马来西亚交易所，未提供可将特定违约事件与 AHIBB 风险敞口关联的公告编号，无法确认交易对手层面的联系。其他未采用数值见[证据审查](evidence-audit.md)。
