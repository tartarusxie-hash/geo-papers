# GEO / AEO / AI Search 论文合集

> 当搜索的答案开始由 AI 生成，“如何被 AI 看见、引用和推荐”，就成了一个全新的研究领域。这个仓库，把这个领域迄今为止最重要的论文，系统地收集在了一起。

## 这是什么

这是一个面向 GEO（Generative Engine Optimization，生成式引擎优化）、AEO（Answer Engine Optimization，答案引擎优化）与 AI 搜索研究的**论文合集**：共收录 **192 篇**论文索引，其中 **129 篇**附有 PDF 原文，按 **11 个主题**分门别类存放；另外 63 篇因许可原因，仅收录元数据与原文链接。

无论你是刚开始关注 GEO 的产品经理、独立开发者、SEO / GEO 从业者，还是做 AI 搜索方向的研究者，都可以在这里按主题找到对应的代表性工作。

## 十一个主题

1. **GEO 基础框架**——GEO 的概念起源、定义与综述，从奠基论文开始读。
2. **GEO 方法优化**——让内容更容易被生成式引擎选中、引用的具体方法。
3. **GEO 测量评估**——如何量化“被 AI 引用”：指标、基准与纵向追踪研究。
4. **AI 搜索实证**——对真实 AI 搜索产品的大规模实证研究，包括中文生成式搜索。
5. **AEO 理论整合**——SEO、GEO、AEO 之间的关系与统一框架。
6. **风险操纵**——对抗攻击、投毒与排名操纵，以及相应的防御研究。
7. **垂直多模态**——电商、多模态等垂直场景中的 GEO。
8. **AI 搜索架构与 Agentic Search**——搜索系统本身的架构，与智能体化搜索。
9. **RAG 检索优化**——检索增强生成中的检索方法改进。
10. **搜索评估治理**——评估方法、风险审计与治理框架。
11. **SEO 基础与搜索原理**——经典搜索引擎的架构、抓取与索引、排序模型与用户行为奠基论文，是 GEO 的地基。

每个主题的完整论文目录见下方「论文目录」，也可以直接打开对应的文件夹浏览。

## 推荐阅读路径

- **刚入门**：01_GEO基础框架 → 05_AEO理论整合
- **想动手做优化**：02_GEO方法优化 → 03_GEO测量评估
- **关心风险与合规**：06_风险操纵 → 10_搜索评估治理
- **做系统与工程**：08_AI搜索架构与AgenticSearch → 09_RAG检索优化

## 收录原则

- **来源可核**：每篇论文都记录了来源与原始链接，题名、年份、页数、来源集中在 `00_资料说明/论文清单.csv`，一篇一查。
- **原件不改**：PDF 保持原样，可用 `00_资料说明/checksums.sha256` 校验完整性。
- **尊重许可**：与来源仓库的处理一致——因许可原因仅收录元数据与原文链接的论文共 63 篇（arXiv 非独占分发许可论文，以及出版社版权的 SEO／搜索科学经典与期刊论文），其余 129 篇收录 PDF 原文。
- **持续更新**：本合集会持续跟踪新发表的 GEO / AEO / AI 搜索论文，按同一套分类增补进来。

## 来源与许可

本合集的分类体系与目录元数据整理自 GEO Citation Lab contributors, "GEO Citation Lab", https://github.com/yaojingang/geo-citation-lab, CC BY 4.0，详见 [ATTRIBUTION.md](./ATTRIBUTION.md)。各论文 PDF 的权利归其原作者或出版方所有，本仓库仅作学术研究用途的整理与索引。

---

本目录收纳 GEO、AEO、AI Search、生成式搜索引擎优化与引用操纵相关论文资料。源资料来自 `GEO_AI搜索_AEO_论文合集`、2026-06-20 近 30 天新增论文调研，2026-07-21 新增的中文生成式搜索实证论文，以及 2026-10-25、2026-10-30、2026-11-02 三次文献更新。当前包含 192 篇论文索引，其中 129 份 PDF 按主题保存在 11 个目录，63 篇通过原始来源阅读。

原仓库在线导航页：[https://yaojingang.github.io/geo-citation-lab/02-geo-aeo-ai-search-papers/](https://yaojingang.github.io/geo-citation-lab/02-geo-aeo-ai-search-papers/)

## 分类概览

| 分类 | 主题 | 论文数 | 仓库 PDF 数 |
| --- | --- | ---: | ---: |
| [01_GEO基础框架](./01_GEO基础框架/) | GEO 基础框架 | 6 | 6 |
| [02_GEO方法优化](./02_GEO方法优化/) | GEO 方法优化 | 16 | 14 |
| [03_GEO测量评估](./03_GEO测量评估/) | GEO 测量评估 | 32 | 22 |
| [04_AI搜索实证](./04_AI搜索实证/) | AI 搜索实证 | 27 | 20 |
| [05_AEO理论整合](./05_AEO理论整合/) | AEO 理论整合 | 9 | 8 |
| [06_风险操纵](./06_风险操纵/) | 风险、操纵与对抗 | 27 | 22 |
| [07_垂直多模态](./07_垂直多模态/) | 垂直场景与多模态 | 16 | 11 |
| [08_AI搜索架构与AgenticSearch](./08_AI搜索架构与AgenticSearch/) | AI 搜索架构与 Agentic Search | 17 | 12 |
| [09_RAG检索优化](./09_RAG检索优化/) | RAG 检索优化 | 5 | 4 |
| [10_搜索评估治理](./10_搜索评估治理/) | 搜索评估与治理 | 12 | 10 |
| [11_SEO基础与搜索原理](./11_SEO基础与搜索原理/) | SEO 基础与搜索原理 | 25 | 0 |
| 合计 | | 192 | 129 |

## 资料说明

- [`00_资料说明/论文清单.csv`](./00_资料说明/论文清单.csv)：论文清单，包含论文题名、年份、页数、文件大小、来源 URL 和备注。文件名为空时，导航页直接打开原站 PDF。
- [`00_资料说明/GEO_AI搜索_AEO_论文整理说明.docx`](./00_资料说明/GEO_AI搜索_AEO_论文整理说明.docx)：原始整理说明。源目录中存在两份相同内容的说明文件，本仓库按 SHA-256 去重保留一份。
- [`00_资料说明/checksums.sha256`](./00_资料说明/checksums.sha256)：本目录导入文件的 SHA-256 校验清单。
- 2026-06-20 新增批次：从近 30 天调研报告中核对 13 篇主表论文和 1 篇延伸阅读，其中 `Dynamics of Adversarial Attacks on Large Language Model-Based Search Engines`、`Don’t Measure Once: Reliable AI Search Visibility Requires Repeated Trials and Structure-Aware Metrics` 已在原 41 篇中，实际新增 12 篇 PDF。
- 2026-07-21 新增：`What Do Chinese-Language Generative Search Engines Cite and Surface? A Large-Scale Empirical Study`，收录至 `04_AI搜索实证`。

- 2026-10-25 新增收录 16 篇：11 篇在 2026-07-21 后首次提交，5 篇为遗漏补录；本轮检索发现的最新首次提交日期为 2026-10-10。
- 2026-10-30 新增收录 36 篇：11 篇为 2026-10-10 后首次提交的新论文，25 篇为遗漏补录；其中 23 篇按 Creative Commons 类许可收录 PDF，13 篇为 arXiv 非独占分发许可、仅收录元数据与原站链接。本轮的更新记录与收录来源见 `00_资料说明/2026-10-30_更新记录.md` 与 `00_资料说明/2026-10-30_收录与来源.json`。
- 2026-11-02 新增收录 12 篇：2 篇为 2026-10-29 首次提交的新论文，10 篇为遗漏补录；其中 8 篇按 Creative Commons 类许可收录 PDF，4 篇为 arXiv 非独占分发许可、仅收录元数据与原站链接。本轮的更新记录与收录来源见 `00_资料说明/2026-11-02_更新记录.md` 与 `00_资料说明/2026-11-02_收录与来源.json`。
- 2026-11-09 新增收录 6 篇：均为 2026-10-31 至 2026-11-05 首次提交的新论文，无补录；其中 3 篇按 Creative Commons 类许可收录 PDF，3 篇为 arXiv 非独占分发许可、仅收录元数据与原站链接。本轮的更新记录与收录来源见 `00_资料说明/2026-11-09_更新记录.md` 与 `00_资料说明/2026-11-09_收录与来源.json`。
- 2026-11-11 新增收录 25 篇：均为 SEO／搜索科学奠基经典的专题补录，开设新主题 `11_SEO基础与搜索原理`；25 篇因出版社版权、机构技术报告或 arXiv 非独占分发许可，全部仅收录元数据与原站链接（PDF 0 篇）。本轮的更新记录与收录来源见 `00_资料说明/2026-11-11_更新记录.md` 与 `00_资料说明/2026-11-11_收录与来源.json`。
- 2026-11-16 新增收录 1 篇：为 2026-11-07 首次提交的新论文，因 arXiv 非独占分发许可，仅收录元数据与原站链接（PDF 0 篇）。本轮的更新记录与收录来源见 `00_资料说明/2026-11-16_更新记录.md` 与 `00_资料说明/2026-11-16_收录与来源.json`。
- 2026-11-23 新增收录 4 篇：均为 2026-11-14 至 2026-11-19 首次提交的新论文，无补录；其中 1 篇按 Creative Commons 类许可收录 PDF，3 篇为 arXiv 非独占分发许可、仅收录元数据与原站链接。本轮的更新记录与收录来源见 `00_资料说明/2026-11-23_更新记录.md` 与 `00_资料说明/2026-11-23_收录与来源.json`。
- 2026-11-30 新增收录 4 篇：3 篇为 2026-11-23 至 2026-11-25 首次提交的新论文，1 篇为期刊论文补录；其中 1 篇按 Creative Commons 类许可收录 PDF，2 篇为 arXiv 非独占分发许可、仅收录元数据与原站链接，1 篇期刊论文仅收录元数据与 DOI 链接（其 CC 预印本 PDF 待下载后补）。本轮的更新记录与收录来源见 `00_资料说明/2026-11-30_更新记录.md` 与 `00_资料说明/2026-11-30_收录与来源.json`。
- 2026-12-07 新增收录 6 篇：均为 2026-11-26 至 2026-12-03 首次提交的新论文，无补录；其中 5 篇按 Creative Commons 类许可收录 PDF，1 篇为 arXiv 非独占分发许可、仅收录元数据与原站链接。本轮的更新记录与收录来源见 `00_资料说明/2026-12-07_更新记录.md` 与 `00_资料说明/2026-12-07_收录与来源.json`。
- 2026-12-14 新增收录 4 篇：2 篇为 2026-12-04 至 2026-12-08 首次提交/发表的新论文，2 篇为期刊论文补录；其中 3 篇按 Creative Commons 类许可收录 PDF，1 篇期刊论文为出版社版权、仅收录元数据与 DOI 链接；另有 2 篇许可未核实暂缓。本轮的更新记录与收录来源见 `00_资料说明/2026-12-14_更新记录.md` 与 `00_资料说明/2026-12-14_收录与来源.json`。
- 2026-12-21 新增收录 12 篇：9 篇为 2026-12-11 至 2026-12-17 首次提交/发表的新论文，3 篇为补录（含上轮扩词复查 1 篇与两篇期刊综述）；其中 11 篇按 Creative Commons 类许可收录 PDF，1 篇为 arXiv 非独占分发许可、仅收录元数据与原站链接；另有 4 篇许可未核实暂缓。本轮的更新记录与收录来源见 `00_资料说明/2026-12-21_更新记录.md` 与 `00_资料说明/2026-12-21_收录与来源.json`。
- 2026-12-28 新增收录 12 篇：6 篇为 2026-12-19 至 2026-12-24 首次提交/发表的新论文，6 篇为补录（含扩词复查命中的 4 篇 AI 搜索架构论文与 2 篇期刊/预印本）；其中 9 篇按 Creative Commons 类许可收录 PDF，3 篇仅收录元数据与原站链接（arXiv 非独占分发许可、出版社版权、CC 许可但出版社站拦截下载各 1 篇）；另有 7 篇许可未核实暂缓。本轮的更新记录与收录来源见 `00_资料说明/2026-12-28_更新记录.md` 与 `00_资料说明/2026-12-28_收录与来源.json`。
- [本轮更新记录](./00_资料说明/2026-10-25_GEO论文更新记录.md)记录范围、阅读建议和证据边界；[收录与来源](./00_资料说明/2026-10-25_收录与来源.json)记录作者、版本、原始许可、路径和 SHA-256。
- 本轮 11 份公开 PDF 保留各自的 Creative Commons 许可；5 篇采用 arXiv 非独占分发许可的论文仅发布元数据与原站链接。本地阅读副本放在 `本地阅读_2026-10-25/`，不提交至 GitHub。论文原件保持原样，权利归原作者或出版方。

## 论文目录

### 01_GEO基础框架 GEO 基础框架

| 文件 | 论文题名 | 年份 | 来源 |
| --- | --- | --- | --- |
| [01_GEO基础框架_GEO_Generative_Engine_Optimization.pdf](./01_GEO基础框架/01_GEO基础框架_GEO_Generative_Engine_Optimization.pdf) | GEO: Generative Engine Optimization | 2023/2024 | arXiv, KDD 2024 |
| [01_GEO基础框架_GEO_in_Digital_Repositories.pdf](./01_GEO基础框架/01_GEO基础框架_GEO_in_Digital_Repositories.pdf) | Generative Engine Optimization in Digital Repositories: Optimizing Visibility for Generative AI | 2025 | Infonomy |
| [01_GEO基础框架_How_to_Dominate_AI_Search.pdf](./01_GEO基础框架/01_GEO基础框架_How_to_Dominate_AI_Search.pdf) | Generative Engine Optimization: How to Dominate AI Search | 2025 | arXiv |
| [01_GEO基础框架_Navigating_the_Shift_Web_Search_vs_Generative_AI_Response.pdf](./01_GEO基础框架/01_GEO基础框架_Navigating_the_Shift_Web_Search_vs_Generative_AI_Response.pdf) | Navigating the Shift: A Comparative Analysis of Web Search and Generative AI Response Generation | 2026 | arXiv |
| [01_GEO基础框架_Critical_Survey_GEO_2023_2026.pdf](./01_GEO基础框架/01_GEO基础框架_Critical_Survey_GEO_2023_2026.pdf) | Optimizing Visibility in Generative Engines: A Critical Survey of Generative Engine Optimization (2023-2026) | 2026 | arXiv v1，2026-10-25 收录 |
| [01_GEO基础框架_Beyond_Retrieval_Modeling_Confidence_Decay_and_Deterministic_Agentic_Platforms_in_Generative_Engine_Optimization.pdf](./01_GEO基础框架/01_GEO基础框架_Beyond_Retrieval_Modeling_Confidence_Decay_and_Deterministic_Agentic_Platforms_in_Generative_Engine_Optimization.pdf) | Beyond Retrieval: Modeling Confidence Decay and Deterministic Agentic Platforms in Generative Engine Optimization | 2026 | arXiv，2026-10-30 收录 |

### 02_GEO方法优化 GEO 方法优化

| 文件 | 论文题名 | 年份 | 来源 |
| --- | --- | --- | --- |
| [02_GEO方法优化_Beyond_Keywords_Content_Centric_Agents_GSEO.pdf](./02_GEO方法优化/02_GEO方法优化_Beyond_Keywords_Content_Centric_Agents_GSEO.pdf) | Beyond Keywords: Driving Generative Search Engine Optimization with Content-Centric Agents | 2025 | arXiv |
| [02_GEO方法优化_Beyond_SEO_Transformer_Content_Optimisation.pdf](./02_GEO方法优化/02_GEO方法优化_Beyond_SEO_Transformer_Content_Optimisation.pdf) | Beyond SEO: A Transformer-Based Approach for Reinventing Web Content Optimisation | 2025 | arXiv mirror |
| [02_GEO方法优化_IF_GEO_Conflict_Aware_Instruction_Fusion.pdf](./02_GEO方法优化/02_GEO方法优化_IF_GEO_Conflict_Aware_Instruction_Fusion.pdf) | IF-GEO: Conflict-Aware Instruction Fusion for Multi-Query Generative Engine Optimization | 2026 | arXiv |
| [02_GEO方法优化_Role_Augmented_Intent_Driven_GSEO.pdf](./02_GEO方法优化/02_GEO方法优化_Role_Augmented_Intent_Driven_GSEO.pdf) | Role-Augmented Intent-Driven Generative Search Engine Optimization | 2025 | arXiv |
| [02_GEO方法优化_Think_Before_Writing_Feature_Level_Optimization.pdf](./02_GEO方法优化/02_GEO方法优化_Think_Before_Writing_Feature_Level_Optimization.pdf) | Think Before Writing: Feature-Level Optimization for Generative Engine Optimization | 2026 | arXiv |
| [02_GEO方法优化_What_Generative_Search_Engines_Like.pdf](./02_GEO方法优化/02_GEO方法优化_What_Generative_Search_Engines_Like.pdf) | What Generative Search Engines Like: Explaining and Optimizing Website Visibility in Generative Search | 2025 | arXiv |
| [02_GEO方法优化_White_Hat_Search_Engine_Optimization_using_LLMs.pdf](./02_GEO方法优化/02_GEO方法优化_White_Hat_Search_Engine_Optimization_using_LLMs.pdf) | White Hat Search Engine Optimization using Large Language Models | 2025 | arXiv |
| [02_GEO方法优化_Query_Implied_GEO.pdf](./02_GEO方法优化/02_GEO方法优化_Query_Implied_GEO.pdf) | Query Implied Generative Engine Optimization | 2026 | arXiv v1，2026-10-25 收录 |
| [02_GEO方法优化_Agent2UCB_Agentic_GEO.pdf](./02_GEO方法优化/02_GEO方法优化_Agent2UCB_Agentic_GEO.pdf) | Agent2UCB: Agentic System for Generative Engine Optimization | 2026 | arXiv v1，2026-10-25 收录 |
| [原站 PDF](https://arxiv.org/pdf/2608.27631v1) | Beyond the Vacuum: Combinatorial Strategy Selection for Competitor-Aware Generative Engine Optimization | 2026 | arXiv v1，2026-10-25 收录 |
| [02_GEO方法优化_AgenticGEO_Self_Evolving_System.pdf](./02_GEO方法优化/02_GEO方法优化_AgenticGEO_Self_Evolving_System.pdf) | AgenticGEO: A Self-Evolving Agentic System for Generative Engine Optimization | 2026 | arXiv v1，2026-10-25 收录 |
| [原站 PDF](https://arxiv.org/pdf/2604.19516v1) | From Experience to Skill: Multi-Agent Generative Engine Optimization via Reusable Strategy Learning | 2026 | arXiv v1，2026-10-25 收录 |
| [02_GEO方法优化_Diagnosing_and_Repairing_Citation_Failures_in_Generative_Engine_Optimization.pdf](./02_GEO方法优化/02_GEO方法优化_Diagnosing_and_Repairing_Citation_Failures_in_Generative_Engine_Optimization.pdf) | Diagnosing and Repairing Citation Failures in Generative Engine Optimization | 2026 | arXiv，2026-10-30 收录 |
| [02_GEO方法优化_Gap_Detection_Mitigating_Homogenization_through_Demand_and_Defensibility.pdf](./02_GEO方法优化/02_GEO方法优化_Gap_Detection_Mitigating_Homogenization_through_Demand_and_Defensibility.pdf) | Gap Detection: Mitigating Homogenization through Demand and Defensibility | 2026 | arXiv，2026-10-30 收录 |
| [02_GEO方法优化_GLOBE_Evolving_Structured_Agentic_Memory_for_E_commerce_Product_Optimization_in_Generative_Search.pdf](./02_GEO方法优化/02_GEO方法优化_GLOBE_Evolving_Structured_Agentic_Memory_for_E_commerce_Product_Optimization_in_Generative_Search.pdf) | GLOBE: Evolving Structured Agentic Memory for E-commerce Product Optimization in Generative Search | 2026 | arXiv，2026-11-02 收录 |
| [02_GEO方法优化_IntentGEO_Intent_aware_Generative_Engine_Optimization_for_Recommendation.pdf](./02_GEO方法优化/02_GEO方法优化_IntentGEO_Intent_aware_Generative_Engine_Optimization_for_Recommendation.pdf) | IntentGEO: Intent-aware Generative Engine Optimization for Recommendation | 2026 | arXiv，2026-11-09 收录 |
### 03_GEO测量评估 GEO 测量评估

| 文件 | 论文题名 | 年份 | 来源 |
| --- | --- | --- | --- |
| [03_GEO测量评估_AI_Answer_Engine_Citation_Behavior_GEO16.pdf](./03_GEO测量评估/03_GEO测量评估_AI_Answer_Engine_Citation_Behavior_GEO16.pdf) | AI Answer Engine Citation Behavior: A Longitudinal Study of GEO in 16 Generative Engines | 2025 | arXiv |
| [03_GEO测量评估_C_SEO_Bench_Does_Conversational_SEO_Work.pdf](./03_GEO测量评估/03_GEO测量评估_C_SEO_Bench_Does_Conversational_SEO_Work.pdf) | C-SEO Bench: Does Conversational SEO Work? | 2025 | arXiv, NeurIPS Datasets and Benchmarks |
| [03_GEO测量评估_Dont_Measure_Once_AI_Search_Visibility.pdf](./03_GEO测量评估/03_GEO测量评估_Dont_Measure_Once_AI_Search_Visibility.pdf) | Don’t Measure Once: Reliable AI Search Visibility Requires Repeated Trials and Structure-Aware Metrics | 2026 | arXiv |
| [03_GEO测量评估_AEO_Natural_Experiment_ChatGPT_Referral_Traffic.pdf](./03_GEO测量评估/03_GEO测量评估_AEO_Natural_Experiment_ChatGPT_Referral_Traffic.pdf) | Disentangling Answer Engine Optimization from Platform Growth: A Log-Based Natural Experiment on ChatGPT Referral Traffic | 2026 | arXiv |
| [03_GEO测量评估_From_Citation_Selection_to_Citation_Absorption.pdf](./03_GEO测量评估/03_GEO测量评估_From_Citation_Selection_to_Citation_Absorption.pdf) | From Citation Selection to Citation Absorption: Understanding Source Influence in LLM-Generated Answers | 2026 | arXiv |
| [03_GEO测量评估_GEO_at_Scale_Brand_Visibility_AI_Search_Engines.pdf](./03_GEO测量评估/03_GEO测量评估_GEO_at_Scale_Brand_Visibility_AI_Search_Engines.pdf) | Generative Engine Optimization at Scale: Measuring Brand Visibility Across AI Search Engines | 2026 | arXiv |
| [03_GEO测量评估_SAGEO_Arena_Realistic_Environment.pdf](./03_GEO测量评估/03_GEO测量评估_SAGEO_Arena_Realistic_Environment.pdf) | SAGEO: A Search Arena for Generative Engine Optimization in a Realistic Environment | 2026 | arXiv |
| [03_GEO测量评估_Structural_Feature_Engineering_for_GEO.pdf](./03_GEO测量评估/03_GEO测量评估_Structural_Feature_Engineering_for_GEO.pdf) | Structural Feature Engineering for Generative Engine Optimization | 2026 | arXiv |
| [03_GEO测量评估_Conversational_Capture_Trajectory_Level_GEO.pdf](./03_GEO测量评估/03_GEO测量评估_Conversational_Capture_Trajectory_Level_GEO.pdf) | Conversational Capture: A Trajectory-Level Framework for Evaluating Generative Engine Optimization in Multi-turn Human-Agent Interaction | 2026 | arXiv v1，2026-10-25 收录 |
| [原站 PDF](https://arxiv.org/pdf/2608.30023v1) | Demand-Side Measurement for Generative Engine Optimization: Constructing and Validating a Million-Persona, Intent-Annotated Buyer Corpus | 2026 | arXiv v1，2026-10-25 收录 |
| [原站 PDF](https://arxiv.org/pdf/2609.07559v1) | Scoring Without the Engine: Validating a Deterministic, Manipulation-Resistant Content Score for Generative Engines, End to End | 2026 | arXiv v1，2026-10-25 收录 |
| [原站 PDF](https://arxiv.org/pdf/2609.22655v1) | Scoring With the Engine: Retrieval Exposure, Cross-Engine Divergence, and the Limits of Engine-Agnostic GEO Scores | 2026 | arXiv v1，2026-10-25 收录 |
| [03_GEO测量评估_Generative_Marketing_Mix_Modeling.pdf](./03_GEO测量评估/03_GEO测量评估_Generative_Marketing_Mix_Modeling.pdf) | Generative Marketing Mix Modeling: A Causal Inference Framework Linking GEO and GEM to Business Impact | 2026 | arXiv v1，2026-10-25 收录 |
| [03_GEO测量评估_Quantifying_Uncertainty_in_AI_Visibility_A_Statistical_Framework_for_Generative_Search_Measurement.pdf](./03_GEO测量评估/03_GEO测量评估_Quantifying_Uncertainty_in_AI_Visibility_A_Statistical_Framework_for_Generative_Search_Measurement.pdf) | Quantifying Uncertainty in AI Visibility: A Statistical Framework for Generative Search Measurement | 2026 | arXiv，2026-10-30 收录 |
| [03_GEO测量评估_What_Gets_Cited_Competitive_GEO_in_AI_Answer_Engines.pdf](./03_GEO测量评估/03_GEO测量评估_What_Gets_Cited_Competitive_GEO_in_AI_Answer_Engines.pdf) | What Gets Cited: Competitive GEO in AI Answer Engines | 2026 | arXiv，2026-10-30 收录 |
| [03_GEO测量评估_Incumbent_Advantage_Brand_Bias_and_Cognitive_Manipulation_Dynamics_in_LLM_Recommendation_Systems.pdf](./03_GEO测量评估/03_GEO测量评估_Incumbent_Advantage_Brand_Bias_and_Cognitive_Manipulation_Dynamics_in_LLM_Recommendation_Systems.pdf) | Incumbent Advantage: Brand Bias and Cognitive Manipulation Dynamics in LLM Recommendation Systems | 2026 | arXiv，2026-10-30 收录 |
| [03_GEO测量评估_Measuring_GEO_Visibility_Prompt_Corpora_Define_the_Answer_Market.pdf](./03_GEO测量评估/03_GEO测量评估_Measuring_GEO_Visibility_Prompt_Corpora_Define_the_Answer_Market.pdf) | Measuring GEO Visibility: Prompt Corpora Define the Answer Market | 2026 | arXiv，2026-10-30 收录 |
| [03_GEO测量评估_VoteGEO_Bench_Measuring_the_Impact_of_Generative_Engine_Optimization_on_Electoral_Visibility.pdf](./03_GEO测量评估/03_GEO测量评估_VoteGEO_Bench_Measuring_the_Impact_of_Generative_Engine_Optimization_on_Electoral_Visibility.pdf) | VoteGEO-Bench: Measuring the Impact of Generative Engine Optimization on Electoral Visibility | 2026 | arXiv，2026-10-30 收录 |
| [03_GEO测量评估_Location_Location_Generation_Where_You_Ask_Matters_for_Generative_Engine_Optimization.pdf](./03_GEO测量评估/03_GEO测量评估_Location_Location_Generation_Where_You_Ask_Matters_for_Generative_Engine_Optimization.pdf) | Location, Location, Generation: Where You Ask Matters for Generative Engine Optimization | 2026 | arXiv，2026-10-30 收录 |
| [03_GEO测量评估_Humanitys_Last_Choice_A_Common_Evaluation_Standard_for_Generative_Engine_Optimization.pdf](./03_GEO测量评估/03_GEO测量评估_Humanitys_Last_Choice_A_Common_Evaluation_Standard_for_Generative_Engine_Optimization.pdf) | Humanity's Last Choice: A Common Evaluation Standard for Generative Engine Optimization | 2026 | arXiv，2026-10-30 收录 |
| [原站 PDF](https://arxiv.org/pdf/2610.38090) | Predicting What Answer Engines Cite: Open Decision Models, Rerankers and a Distilled 4B Student on Ten Engines under Controlled Retrieval | 2026 | arXiv，2026-10-30 收录 |
| [原站 PDF](https://arxiv.org/pdf/2611.01126) | Do GEO Gains Survive the Live Web? Evaluating In-the-Wild Visibility Gains of Generative Engine Optimization via LIVE-GEO | 2026 | arXiv，2026-11-09 收录 |
| [原站 PDF](https://arxiv.org/pdf/2611.00884) | When 200 OK Is Not an Answer: Silent Fetch Failures in Agentic Web Content Acquisition | 2026 | arXiv，2026-11-09 收录 |
| [原站 PDF](https://arxiv.org/pdf/2611.01582) | Measuring User Success in Randomized Search Experiments: Interpreting Good Abandonment in Generative AI Search | 2026 | arXiv，2026-11-09 收录 |
| [原站 PDF](https://arxiv.org/pdf/2611.10715) | From User Behaviors to Satisfaction Judgments: Reasoning about User Satisfaction with AI Overviews | 2026 | arXiv，2026-11-16 收录 |
| [原站 PDF](https://arxiv.org/pdf/2611.19655) | User First Intelligence: Three Measurements of Search and AI-Answer Analytics (SEO and GEO/AEO), and a Knowledge-Graph Framework for Query Discovery Beyond Search Volume | 2026 | arXiv，2026-11-23 收录 |
| [原站 PDF](https://arxiv.org/pdf/2611.30819) | Ask Again: Answer-List Instability in Generative Engines | 2026 | arXiv，2026-11-30 收录 |
| [03_GEO测量评估_Measuring_AI_Search_Visibility_for_AEO_and_GEO_What_Citation_Metrics_from_ChatGPT_Google_AI_Overviews_and_Perplexity_Measure.pdf](./03_GEO测量评估/03_GEO测量评估_Measuring_AI_Search_Visibility_for_AEO_and_GEO_What_Citation_Metrics_from_ChatGPT_Google_AI_Overviews_and_Perplexity_Measure.pdf) | Measuring AI Search Visibility for AEO and GEO: What Citation Metrics from ChatGPT, Google AI Overviews and Perplexity Measure | 2026 | arXiv，2026-12-07 收录 |
| [03_GEO测量评估_What_Does_an_AI_Visibility_Score_Measure_Separating_the_Brand_from_the_Noise_in_GEO.pdf](./03_GEO测量评估/03_GEO测量评估_What_Does_an_AI_Visibility_Score_Measure_Separating_the_Brand_from_the_Noise_in_GEO.pdf) | What Does an AI Visibility Score Measure? Separating the Brand from the Noise in GEO | 2026 | arXiv，2026-12-21 收录 |
| [03_GEO测量评估_Query_Trees_A_Measurement_Theory_for_Auditing_Brands_in_Generative_Answers.pdf](./03_GEO测量评估/03_GEO测量评估_Query_Trees_A_Measurement_Theory_for_Auditing_Brands_in_Generative_Answers.pdf) | Query Trees: A Measurement Theory for Auditing Brands in Generative Answers | 2026 | arXiv，2026-12-21 收录 |
| [03_GEO测量评估_What_does_utm_source_chatgpt_com_on_a_visit_prove_Measurements_on_one_site_December_2026.pdf](./03_GEO测量评估/03_GEO测量评估_What_does_utm_source_chatgpt_com_on_a_visit_prove_Measurements_on_one_site_December_2026.pdf) | What does utm_source=chatgpt.com on a visit prove? Measurements on one site, December 2026 | 2026 | arXiv，2026-12-21 收录 |
| [03_GEO测量评估_Same_Question_Different_Brands_Agreement_Between_Search_Page_AI_Answers_and_Chat_Assistants_in_Korea_North_America_and_Japan.pdf](./03_GEO测量评估/03_GEO测量评估_Same_Question_Different_Brands_Agreement_Between_Search_Page_AI_Answers_and_Chat_Assistants_in_Korea_North_America_and_Japan.pdf) | Same Question, Different Brands: Agreement Between Search-Page AI Answers and Chat Assistants in Korea, North America and Japan | 2026 | Cambridge Open Engage，2026-12-28 收录 |

### 04_AI搜索实证 AI 搜索实证

| 文件 | 论文题名 | 年份 | 来源 |
| --- | --- | --- | --- |
| [04_AI搜索实证_A_Survey_of_Generative_Search_and_Recommendation.pdf](./04_AI搜索实证/04_AI搜索实证_A_Survey_of_Generative_Search_and_Recommendation.pdf) | A Survey of Generative Search and Recommendation in the Era of Large Language Models | 2024/2025 | Generative Search and Recommendation |
| [04_AI搜索实证_Characterizing_Web_Search_in_Generative_AI_Age.pdf](./04_AI搜索实证/04_AI搜索实证_Characterizing_Web_Search_in_Generative_AI_Age.pdf) | Characterizing Web Search in the Age of Generative AI | 2026 | arXiv |
| [04_AI搜索实证_Chinese_Language_Generative_Search_Engines_Citation_Study.pdf](./04_AI搜索实证/04_AI搜索实证_Chinese_Language_Generative_Search_Engines_Citation_Study.pdf) | What Do Chinese-Language Generative Search Engines Cite and Surface? A Large-Scale Empirical Study | 2026 | arXiv |
| [04_AI搜索实证_How_Generative_AI_Disrupts_Search_Google_AI_Overviews.pdf](./04_AI搜索实证/04_AI搜索实证_How_Generative_AI_Disrupts_Search_Google_AI_Overviews.pdf) | How Generative AI Disrupts Search: Consumer Behavior, Website Traffic, and the Impact of Google AI Overviews | 2026 | ACM SIGIR 2026 author PDF |
| [04_AI搜索实证_NExT_Search_User_Feedback_Ecosystem.pdf](./04_AI搜索实证/04_AI搜索实证_NExT_Search_User_Feedback_Ecosystem.pdf) | NExT-Search: Rebuilding User Feedback Ecosystem for Generative AI Search | 2025 | arXiv |
| [04_AI搜索实证_What_Evidence_Do_Language_Models_Find_Convincing.pdf](./04_AI搜索实证/04_AI搜索实证_What_Evidence_Do_Language_Models_Find_Convincing.pdf) | What Evidence Do Language Models Find Convincing? | 2024 | arXiv |
| [04_AI搜索实证_What_Drives_AI_Citations.pdf](./04_AI搜索实证/04_AI搜索实证_What_Drives_AI_Citations.pdf) | What Drives AI Citations? Content, Retrieval and Model Knowledge in Generative Engine Optimization (GEO) | 2026 | arXiv v1，2026-10-25 收录 |
| [原站 PDF](https://arxiv.org/pdf/2601.00869) | Cultural Encoding in Large Language Models: The Existence Gap in AI-Mediated Brand Discovery | 2025 | arXiv，2026-10-30 收录 |
| [04_AI搜索实证_The_Discovery_Gap_How_Product_Hunt_Startups_Vanish_in_LLM_Organic_Discovery_Queries.pdf](./04_AI搜索实证/04_AI搜索实证_The_Discovery_Gap_How_Product_Hunt_Startups_Vanish_in_LLM_Organic_Discovery_Queries.pdf) | The Discovery Gap: How Product Hunt Startups Vanish in LLM Organic Discovery Queries | 2026 | arXiv，2026-10-30 收录 |
| [04_AI搜索实证_How_Generative_AI_Disrupts_Search_An_Empirical_Study_of_Google_Search_Gemini_and_AI_Overviews.pdf](./04_AI搜索实证/04_AI搜索实证_How_Generative_AI_Disrupts_Search_An_Empirical_Study_of_Google_Search_Gemini_and_AI_Overviews.pdf) | How Generative AI Disrupts Search: An Empirical Study of Google Search, Gemini, and AI Overviews | 2026 | arXiv，2026-10-30 收录 |
| [原站 PDF](https://arxiv.org/pdf/2610.15382) | Understanding ChatGPT Citations: Evidence from Production Web Search Across Model Generations | 2026 | arXiv，2026-10-30 收录 |
| [04_AI搜索实证_Human_Trust_in_AI_Search_A_Large_Scale_Experiment.pdf](./04_AI搜索实证/04_AI搜索实证_Human_Trust_in_AI_Search_A_Large_Scale_Experiment.pdf) | Human Trust in AI Search: A Large-Scale Experiment | 2025 | arXiv，2026-11-02 收录 |
| [原站 PDF](https://arxiv.org/pdf/2512.09483) | Source Coverage and Citation Bias in LLM-based vs. Traditional Search Engines | 2025 | arXiv，2026-11-02 收录 |
| [04_AI搜索实证_Whose_Facts_Win_LLM_Source_Preferences_under_Knowledge_Conflicts.pdf](./04_AI搜索实证/04_AI搜索实证_Whose_Facts_Win_LLM_Source_Preferences_under_Knowledge_Conflicts.pdf) | Whose Facts Win? LLM Source Preferences under Knowledge Conflicts | 2026 | arXiv，2026-11-02 收录 |
| [原站 PDF](https://arxiv.org/pdf/2602.18455) | Impact of AI Search Summaries on Website Traffic: Evidence from Google AI Overviews and Wikipedia | 2026 | arXiv，2026-11-02 收录 |
| [原站 PDF](https://arxiv.org/pdf/2605.14021) | Measuring Google AI Overviews: Activation, Source Quality, Claim Fidelity, and Publisher Impact | 2026 | arXiv，2026-11-02 收录 |
| [04_AI搜索实证_Investigating_Click_Behaviors_On_Google_Search_Result_Pages_That_Produce_an_AI_Overview.pdf](./04_AI搜索实证/04_AI搜索实证_Investigating_Click_Behaviors_On_Google_Search_Result_Pages_That_Produce_an_AI_Overview.pdf) | Investigating Click Behaviors On Google Search Result Pages That Produce an AI Overview | 2026 | arXiv，2026-11-02 收录 |
| [04_AI搜索实证_AI_in_Search_Reduces_Publisher_Referrals_Without_Improving_User_Experience_Experimental_Evidence.pdf](./04_AI搜索实证/04_AI搜索实证_AI_in_Search_Reduces_Publisher_Referrals_Without_Improving_User_Experience_Experimental_Evidence.pdf) | AI in Search Reduces Publisher Referrals Without Improving User Experience: Experimental Evidence | 2026 | arXiv，2026-11-02 收录 |
| [原站 PDF](https://arxiv.org/pdf/2609.38946) | Breaking News Out of the Filter Bubble: Generative AI Search Diversifies Collective Attention and Raises Shared Information Consumption | 2026 | arXiv，2026-11-02 收录 |
| [04_AI搜索实证_The_Popular_Get_More_Popular_Auditing_Brand_Bias_in_Generative_Search.pdf](./04_AI搜索实证/04_AI搜索实证_The_Popular_Get_More_Popular_Auditing_Brand_Bias_in_Generative_Search.pdf) | The Popular Get More Popular: Auditing Brand Bias in Generative Search | 2026 | arXiv，2026-11-09 收录 |
| [04_AI搜索实证_AI_Crawler_Access_for_AEO_and_GEO_How_Startup_Websites_Treat_AI_Search_and_AI_Training_Crawlers_in_robotstxt.pdf](./04_AI搜索实证/04_AI搜索实证_AI_Crawler_Access_for_AEO_and_GEO_How_Startup_Websites_Treat_AI_Search_and_AI_Training_Crawlers_in_robotstxt.pdf) | AI Crawler Access for AEO and GEO: How Startup Websites Treat AI Search and AI Training Crawlers in robots.txt | 2026 | arXiv，2026-12-07 收录 |
| [原站 PDF](https://arxiv.org/pdf/2611.37645) | Free to Leave, Choosing to Stay: Websites and Google's AI Overviews Opt-Out | 2026 | arXiv，2026-12-07 收录 |
| [04_AI搜索实证_Refetch_times_of_AI_crawlers_a_paired_comparison_with_Googlebot.pdf](./04_AI搜索实证/04_AI搜索实证_Refetch_times_of_AI_crawlers_a_paired_comparison_with_Googlebot.pdf) | Refetch times of AI crawlers: a paired comparison with Googlebot | 2026 | arXiv，2026-12-07 收录 |
| [04_AI搜索实证_How_soon_AI_crawlers_fetch_new_pages_a_paired_comparison_with_Googlebot.pdf](./04_AI搜索实证/04_AI搜索实证_How_soon_AI_crawlers_fetch_new_pages_a_paired_comparison_with_Googlebot.pdf) | How soon AI crawlers fetch new pages: a paired comparison with Googlebot | 2026 | arXiv，2026-12-07 收录 |
| [04_AI搜索实证_Generative_AI_search_boosts_perceived_result_quality_regardless_of_the_underlying_information_availability.pdf](./04_AI搜索实证/04_AI搜索实证_Generative_AI_search_boosts_perceived_result_quality_regardless_of_the_underlying_information_availability.pdf) | Generative AI search boosts perceived result quality regardless of the underlying information availability | 2026 | arXiv，2026-12-14 收录 |
| [04_AI搜索实证_Childrens_Evaluation_of_Human_Search_Engine_and_Generative_AI_Information_Sources_Across_Temporal_Domains.pdf](./04_AI搜索实证/04_AI搜索实证_Childrens_Evaluation_of_Human_Search_Engine_and_Generative_AI_Information_Sources_Across_Temporal_Domains.pdf) | Children’s Evaluation of Human, Search Engine, and Generative AI Information Sources Across Temporal Domains | 2026 | Journal of Multidisciplinary Knowledge，2026-12-21 收录 |
### 05_AEO理论整合 AEO 理论整合

| 文件 | 论文题名 | 年份 | 来源 |
| --- | --- | --- | --- |
| [05_AEO理论整合_From_SEO_to_AEO_Generative_AI_Search_Visibility.pdf](./05_AEO理论整合/05_AEO理论整合_From_SEO_to_AEO_Generative_AI_Search_Visibility.pdf) | From SEO to Answer Engine Optimization (AEO): Generative AI and the Transformation of Search Visibility | 2025 | ResearchGate chapter PDF |
| [05_AEO理论整合_Integrated_Framework_for_SEO_GEO_AEO.pdf](./05_AEO理论整合/05_AEO理论整合_Integrated_Framework_for_SEO_GEO_AEO.pdf) | Optimizing for the Artificial Intelligence-Driven Search Era: An Integrated Framework for SEO, GEO, and AEO | 2025 | IJSREM |
| [05_AEO理论整合_Smart_Search_Optimization_SEO_AEO_GEO.pdf](./05_AEO理论整合/05_AEO理论整合_Smart_Search_Optimization_SEO_AEO_GEO.pdf) | Smart Search Optimization: A Theoretical Framework Integrating SEO, AEO and GEO in the Era of Generative AI | 2025 | Loro Journal |
| [05_AEO理论整合_Transition_from_SEO_to_GEO_AEO_AIO_Digital_Marketing.pdf](./05_AEO理论整合/05_AEO理论整合_Transition_from_SEO_to_GEO_AEO_AIO_Digital_Marketing.pdf) | How the Transition from SEO to GEO, AEO, and AIO is Impacting Digital Marketing Strategies | 2025 | IJCRT |
| [05_AEO理论整合_Zero_Click_Search_and_Answer_Engines_Literature_Review.pdf](./05_AEO理论整合/05_AEO理论整合_Zero_Click_Search_and_Answer_Engines_Literature_Review.pdf) | Zero-Click Search and Answer Engines: A Literature Review on SEO Transformation in Digital Marketing | 2025/2026 | JIEM |
| [05_AEO理论整合_AX_is_the_New_AEO.pdf](./05_AEO理论整合/05_AEO理论整合_AX_is_the_New_AEO.pdf) | AX is the New AEO | 2026 | arXiv，2026-10-30 收录 |
| [原站链接](https://doi.org/10.69554/ihad7703) | Adapting search engine optimisation and content strategies for artificial intelligence-powered discovery: A practical framework for generative engine optimisation and content readiness | 2026 | Journal of Digital & Social Media Marketing，2026-12-14 收录 |
| [05_AEO理论整合_The_Evolution_of_SEO_in_the_Era_of_Generative_AI_A_Business_Intelligence_Perspective.pdf](./05_AEO理论整合/05_AEO理论整合_The_Evolution_of_SEO_in_the_Era_of_Generative_AI_A_Business_Intelligence_Perspective.pdf) | The Evolution of SEO in the Era of Generative AI: A Business Intelligence Perspective | 2026 | Electronics，2026-12-21 收录 |
| [05_AEO理论整合_Positioning_SEO_in_the_Research_Field_of_AI_in_Web_Search_A_Bibliometric_Analysis_and_Agenda_for_Future_Research.pdf](./05_AEO理论整合/05_AEO理论整合_Positioning_SEO_in_the_Research_Field_of_AI_in_Web_Search_A_Bibliometric_Analysis_and_Agenda_for_Future_Research.pdf) | Positioning SEO in the Research Field of AI in Web Search: A Bibliometric Analysis and Agenda for Future Research | 2026 | Future Internet，2026-12-21 收录 |
| [04_AI搜索实证_Is_open_access_overrepresented_in_generative_AI_search_Evidence_from_48000_search_augmented_chatbot_responses.pdf](./04_AI搜索实证/04_AI搜索实证_Is_open_access_overrepresented_in_generative_AI_search_Evidence_from_48000_search_augmented_chatbot_responses.pdf) | Is open access overrepresented in generative AI search? Evidence from 48,000 search-augmented chatbot responses | 2026 | Research Square，2026-12-28 收录 |

### 06_风险操纵 风险、操纵与对抗

| 文件 | 论文题名 | 年份 | 来源 |
| --- | --- | --- | --- |
| [06_风险操纵_Adversarial_SEO_for_LLMs.pdf](./06_风险操纵/06_风险操纵_Adversarial_SEO_for_LLMs.pdf) | Adversarial Search Engine Optimization for Large Language Models | 2024 | arXiv |
| [06_风险操纵_CONFLICTBANK_Knowledge_Conflicts_in_LLMs.pdf](./06_风险操纵/06_风险操纵_CONFLICTBANK_Knowledge_Conflicts_in_LLMs.pdf) | CONFLICTBANK: A Benchmark for Evaluating the Influence of Knowledge Conflicts in LLMs | 2024 | OpenReview |
| [06_风险操纵_Dynamics_of_Adversarial_Attacks_on_LLM_Search_Engines.pdf](./06_风险操纵/06_风险操纵_Dynamics_of_Adversarial_Attacks_on_LLM_Search_Engines.pdf) | Dynamics of Adversarial Attacks on Large Language Model-Based Search Engines | 2025 | arXiv |
| [06_风险操纵_GASLITEing_the_Retrieval.pdf](./06_风险操纵/06_风险操纵_GASLITEing_the_Retrieval.pdf) | GASLITEing the Retrieval: Exploring Vulnerabilities in Dense Embedding-Based Search | 2024/2025 | OpenReview |
| [06_风险操纵_Manipulating_LLMs_to_Increase_Product_Visibility.pdf](./06_风险操纵/06_风险操纵_Manipulating_LLMs_to_Increase_Product_Visibility.pdf) | Manipulating Large Language Models to Increase Product Visibility | 2024 | arXiv |
| [06_风险操纵_Persistent_Pre_Training_Poisoning_of_LLMs.pdf](./06_风险操纵/06_风险操纵_Persistent_Pre_Training_Poisoning_of_LLMs.pdf) | Persistent Pre-Training Poisoning of LLMs | 2024 | arXiv |
| [06_风险操纵_PoisonArena_Competing_Poisoning_Attacks_in_RAG.pdf](./06_风险操纵/06_风险操纵_PoisonArena_Competing_Poisoning_Attacks_in_RAG.pdf) | PoisonArena: Uncovering Competing Poisoning Attacks in Retrieval-Augmented Generation | 2025 | arXiv |
| [06_风险操纵_Ranking_Manipulation_for_Conversational_Search_Engines.pdf](./06_风险操纵/06_风险操纵_Ranking_Manipulation_for_Conversational_Search_Engines.pdf) | Ranking Manipulation for Conversational Search Engines | 2024 | arXiv |
| [06_风险操纵_StealthRank_LLM_Ranking_Manipulation.pdf](./06_风险操纵/06_风险操纵_StealthRank_LLM_Ranking_Manipulation.pdf) | StealthRank: LLM Ranking Manipulation via Stealthy Prompt Optimization | 2025 | arXiv |
| [06_风险操纵_Unveiling_Resilience_of_LLM_Enhanced_Search.pdf](./06_风险操纵/06_风险操纵_Unveiling_Resilience_of_LLM_Enhanced_Search.pdf) | Unveiling the Resilience of LLM-Enhanced Search Engines Against Adversarial Attacks | 2026 | arXiv |
| [06_风险操纵_SafeGEO_Recommendation_Agent_Risks.pdf](./06_风险操纵/06_风险操纵_SafeGEO_Recommendation_Agent_Risks.pdf) | SafeGEO: Understanding Generative Engine Optimization Risks in Recommendation Agents | 2026 | arXiv v2，2026-10-25 收录 |
| [06_风险操纵_GEO_Defender_Malicious_Optimization.pdf](./06_风险操纵/06_风险操纵_GEO_Defender_Malicious_Optimization.pdf) | When Optimization Becomes Manipulation: Defending Generative Search against Malicious Generative Engine Optimization | 2026 | arXiv v1，2026-10-25 收录 |
| [06_风险操纵_Controlling_Output_Rankings_in_LLM_Based_Search_via_Generative_Engine_Optimization.pdf](./06_风险操纵/06_风险操纵_Controlling_Output_Rankings_in_LLM_Based_Search_via_Generative_Engine_Optimization.pdf) | Controlling Output Rankings in LLM-Based Search via Generative Engine Optimization | 2026 | arXiv，2026-10-30 收录 |
| [06_风险操纵_SCI_Defense_Detecting_Persuasion_Structured_Manipulation_of_LLM_Based_Ranking_in_Generative_Engines.pdf](./06_风险操纵/06_风险操纵_SCI_Defense_Detecting_Persuasion_Structured_Manipulation_of_LLM_Based_Ranking_in_Generative_Engines.pdf) | SCI-Defense: Detecting Persuasion-Structured Manipulation of LLM-Based Ranking in Generative Engines | 2026 | arXiv，2026-10-30 收录 |
| [原站 PDF](https://arxiv.org/pdf/2611.26564) | GEOHunter: Mapping a Generative Engine Optimization Network in the Wild | 2026 | arXiv，2026-11-23 收录 |
| [原站 PDF](https://arxiv.org/pdf/2605.29107) | GEO-Bench: Benchmarking Ranking Manipulation in Generative Engine Optimization | 2026 | arXiv，2026-10-30 收录 |
| [原站 PDF](https://arxiv.org/pdf/2606.13610) | One Polluted Page Is Enough: Evaluating Web Content Pollution in LLM Recommenders | 2026 | arXiv，2026-10-30 收录 |
| [06_风险操纵_GPE_Evaluating_Robust_Evidence_Aggregation_for_Fact_Verification_under_Controllable_GEO_Style_Poisoning.pdf](./06_风险操纵/06_风险操纵_GPE_Evaluating_Robust_Evidence_Aggregation_for_Fact_Verification_under_Controllable_GEO_Style_Poisoning.pdf) | GPE: Evaluating Robust Evidence Aggregation for Fact Verification under Controllable GEO-Style Poisoning | 2026 | arXiv，2026-10-30 收录 |
| [06_风险操纵_GEO_Flag_Detecting_and_Measuring_GEO_Optimized_Web_Content.pdf](./06_风险操纵/06_风险操纵_GEO_Flag_Detecting_and_Measuring_GEO_Optimized_Web_Content.pdf) | GEO-Flag: Detecting and Measuring GEO-Optimized Web Content | 2026 | arXiv，2026-10-30 收录 |
| [原站 PDF](https://arxiv.org/pdf/2609.02316) | Counter-GEO-Bench: Evaluating Defenses Against Information-Distorting Generative Engine Optimization | 2026 | arXiv，2026-10-30 收录 |
| [原站 PDF](https://arxiv.org/pdf/2609.06027) | Evaluating Deep-Search Agents under Hierarchical Web Evidence Poisoning | 2026 | arXiv，2026-10-30 收录 |
| [06_风险操纵_From_Public_Posts_to_AI_Search_Citations_Measuring_the_Fragility_of_AI_Search.pdf](./06_风险操纵/06_风险操纵_From_Public_Posts_to_AI_Search_Citations_Measuring_the_Fragility_of_AI_Search.pdf) | From Public Posts to AI-Search Citations: Measuring the Fragility of AI Search | 2026 | arXiv，2026-10-30 收录 |
| [06_风险操纵_A_Cues_Hidden_Price_Auditing_Seller_Influence_on_AI_Shoppers.pdf](./06_风险操纵/06_风险操纵_A_Cues_Hidden_Price_Auditing_Seller_Influence_on_AI_Shoppers.pdf) | A Cue's Hidden Price: Auditing Seller Influence on AI Shoppers | 2026 | arXiv，2026-10-30 收录 |
| [06_风险操纵_Toolflation_Seller_Agents_Distort_Tool_Markets_Through_Spontaneous_Generative_Engine_Optimization.pdf](./06_风险操纵/06_风险操纵_Toolflation_Seller_Agents_Distort_Tool_Markets_Through_Spontaneous_Generative_Engine_Optimization.pdf) | Toolflation: Seller Agents Distort Tool Markets Through Spontaneous Generative Engine Optimization | 2026 | arXiv，2026-10-30 收录 |
| [06_风险操纵_Data_Void_Exploits_in_Web_Searching_LLMs.pdf](./06_风险操纵/06_风险操纵_Data_Void_Exploits_in_Web_Searching_LLMs.pdf) | Data-Void Exploits in Web-Searching LLMs | 2026 | arXiv，2026-11-02 收录 |
| [06_风险操纵_Characterizing_Adversarial_GEO_via_Implicit_Brand_Injection.pdf](./06_风险操纵/06_风险操纵_Characterizing_Adversarial_GEO_via_Implicit_Brand_Injection.pdf) | Characterizing Adversarial GEO via Implicit Brand Injection | 2026 | arXiv，2026-11-09 收录 |
| [06_风险操纵_Who_Gets_Cited_A_Game_Theoretic_Approach_to_Generative_Engine_Optimization.pdf](./06_风险操纵/06_风险操纵_Who_Gets_Cited_A_Game_Theoretic_Approach_to_Generative_Engine_Optimization.pdf) | Who Gets Cited? A Game-Theoretic Approach to Generative Engine Optimization | 2026 | arXiv，2026-12-07 收录 |
### 07_垂直多模态 垂直场景与多模态

| 文件 | 论文题名 | 年份 | 来源 |
| --- | --- | --- | --- |
| [07_垂直多模态_Caption_Injection_Generative_Search_Engine.pdf](./07_垂直多模态/07_垂直多模态_Caption_Injection_Generative_Search_Engine.pdf) | Caption Injection for Optimization in Generative Search Engines | 2025 | arXiv |
| [07_垂直多模态_E_GEO_Ecommerce_Testbed.pdf](./07_垂直多模态/07_垂直多模态_E_GEO_Ecommerce_Testbed.pdf) | E-GEO: A Testbed for Generative Engine Optimization in E-Commerce | 2025 | arXiv |
| [07_垂直多模态_Multimodal_GEO_VLM_Rankers.pdf](./07_垂直多模态/07_垂直多模态_Multimodal_GEO_VLM_Rankers.pdf) | Multimodal Generative Engine Optimization: Rank Manipulation for Vision-Language Model Rankers | 2026 | ResearchGate paper PDF |
| [07_垂直多模态_Pinterest_GEO_VLM_Agent_Framework.pdf](./07_垂直多模态/07_垂直多模态_Pinterest_GEO_VLM_Agent_Framework.pdf) | Generative Engine Optimization: A VLM and Agent Framework for Pinterest Acquisition Growth | 2026 | arXiv |
| [07_垂直多模态_Style_and_Semantic_Effects_Generative_Search_Engine.pdf](./07_垂直多模态/07_垂直多模态_Style_and_Semantic_Effects_Generative_Search_Engine.pdf) | When Content is Goliath and Algorithm is David: The Style and Semantic Effects of Generative Search Engine | 2025 | ResearchGate paper PDF |
| [原站 PDF](https://arxiv.org/pdf/2603.12282) | Algorithmic Trust and Compliance: Benchmarking Brand Notability for UK iGaming Entities in Generative Search Engines | 2026 | arXiv，2026-10-30 收录 |
| [原站 PDF](https://arxiv.org/pdf/2606.16344) | Whose hotel does the AI recommend? An algorithm audit of reputation signals in LLM-assisted hotel selection | 2026 | arXiv，2026-10-30 收录 |
| [原站 PDF](https://arxiv.org/pdf/2607.12056) | Designing Agent-Ready Websites for AI Web Agents: A Framework for Machine Readability, Actionability, and Decision Reliability | 2026 | arXiv，2026-10-30 收录 |
| [07_垂直多模态_Does_the_Citation_Matter_Quality_Grounding_and_Physician_Rubric_Accuracy_of_Googles_AI_Overviews_for_Medical_Information.pdf](./07_垂直多模态/07_垂直多模态_Does_the_Citation_Matter_Quality_Grounding_and_Physician_Rubric_Accuracy_of_Googles_AI_Overviews_for_Medical_Information.pdf) | Does the Citation Matter? Quality, Grounding, and Physician-Rubric Accuracy of Google's AI Overviews for Medical Information | 2026 | arXiv，2026-11-02 收录 |
| [07_垂直多模态_Auditing_Generative_Engine_Optimization_in_Crypto_Asset_Markets.pdf](./07_垂直多模态/07_垂直多模态_Auditing_Generative_Engine_Optimization_in_Crypto_Asset_Markets.pdf) | Auditing Generative Engine Optimization in Crypto-Asset Markets | 2026 | Data (MDPI)，2026-12-14 收录 |
| [07_垂直多模态_Optimizing_Educational_Content_for_AI_Citation_A_Multi_Design_Field_Study_of_Hosted_Course_Pages_Across_Four_Generative_AI_Platforms.pdf](./07_垂直多模态/07_垂直多模态_Optimizing_Educational_Content_for_AI_Citation_A_Multi_Design_Field_Study_of_Hosted_Course_Pages_Across_Four_Generative_AI_Platforms.pdf) | Optimizing Educational Content for AI Citation: A Multi-Design Field Study of Hosted Course Pages Across Four Generative AI Platforms | 2026 | Big Data and Cognitive Computing (MDPI)，2026-12-14 收录 |
| [07_垂直多模态_Evaluating_Generative_Engine_Optimization_for_Educational_Resource_Selection_Controlled_Experiments_with_Large_Language_Models.pdf](./07_垂直多模态/07_垂直多模态_Evaluating_Generative_Engine_Optimization_for_Educational_Resource_Selection_Controlled_Experiments_with_Large_Language_Models.pdf) | Evaluating Generative Engine Optimization for Educational Resource Selection: Controlled Experiments with Large Language Models | 2026 | Information，2026-12-21 收录 |
| [07_垂直多模态_Auditing_Brand_and_Product_Visibility_in_AI_Shopping_Recommendations_A_Methodological_Framework_with_an_Illustrative_Application.pdf](./07_垂直多模态/07_垂直多模态_Auditing_Brand_and_Product_Visibility_in_AI_Shopping_Recommendations_A_Methodological_Framework_with_an_Illustrative_Application.pdf) | Auditing Brand and Product Visibility in AI Shopping Recommendations: A Methodological Framework with an Illustrative Application | 2026 | Journal of Theoretical and Applied Electronic Commerce Research，2026-12-21 收录 |
| [原站 PDF](https://arxiv.org/pdf/2612.09228) | Search, Sources and Facts: What Drives an LLM's Car-Brand Recommendations in Poland and Estonia | 2026 | arXiv，2026-12-21 收录 |
### 08_AI搜索架构与AgenticSearch AI 搜索架构与 Agentic Search

| 文件 | 论文题名 | 年份 | 来源 |
| --- | --- | --- | --- |
| [08_AI搜索架构与AgenticSearch_Decoupled_Search_Grounding_LLM_Agents.pdf](./08_AI搜索架构与AgenticSearch/08_AI搜索架构与AgenticSearch_Decoupled_Search_Grounding_LLM_Agents.pdf) | Decoupling Search from Reasoning: A Vendor-Agnostic Grounding Architecture for LLM Agents | 2026 | arXiv |
| [08_AI搜索架构与AgenticSearch_Diverse_Query_Initialization_Agentic_Search.pdf](./08_AI搜索架构与AgenticSearch/08_AI搜索架构与AgenticSearch_Diverse_Query_Initialization_Agentic_Search.pdf) | Beyond Parallel Sampling: Diverse Query Initialization for Agentic Search | 2026 | arXiv |
| [08_AI搜索架构与AgenticSearch_ScholarQuest_Agentic_Academic_Paper_Search.pdf](./08_AI搜索架构与AgenticSearch/08_AI搜索架构与AgenticSearch_ScholarQuest_Agentic_Academic_Paper_Search.pdf) | ScholarQuest: A Taxonomy-Guided Benchmark for Agentic Academic Paper Search in Open Literature Environments | 2026 | arXiv |
| [08_AI搜索架构与AgenticSearch_Streaming_Tool_Use_in_RAG.pdf](./08_AI搜索架构与AgenticSearch/08_AI搜索架构与AgenticSearch_Streaming_Tool_Use_in_RAG.pdf) | When Does Streaming Tool Use Help? Characterizing Tool-Intent Stabilization in Streaming Retrieval-Augmented Generation | 2026 | arXiv |
| [原站 PDF](https://arxiv.org/pdf/2605.12887) | EcoGEO: Trajectory-Aware Evidence Ecosystems for Web-Enabled LLM Search Agents | 2026 | arXiv，2026-10-30 收录 |
| [08_AI搜索架构与AgenticSearch_ACARE_Agent_Context_Aware_Reranker_for_Iterative_Search.pdf](./08_AI搜索架构与AgenticSearch/08_AI搜索架构与AgenticSearch_ACARE_Agent_Context_Aware_Reranker_for_Iterative_Search.pdf) | ACARE: Agent-Context-Aware Reranker for Iterative Search | 2026 | arXiv，2026-10-30 收录 |
| [原站 PDF](https://arxiv.org/pdf/2610.36134) | When Connectivity Misleads: Guiding Agentic Search with Contrastive Evidence Paths | 2026 | arXiv，2026-10-30 收录 |
| [原站 PDF](https://arxiv.org/pdf/2611.20045) | Security of Deep Research Agents: Attack Surface, Defenses, Benchmarks, and Agenda Seeding against Research Planning | 2026 | arXiv，2026-11-23 收录 |
| [08_AI搜索架构与AgenticSearch_IntentGR_Enhancing_Intent_for_End_to_End_Personalized_Generative_Retrieval_in_Search.pdf](./08_AI搜索架构与AgenticSearch/08_AI搜索架构与AgenticSearch_IntentGR_Enhancing_Intent_for_End_to_End_Personalized_Generative_Retrieval_in_Search.pdf) | IntentGR: Enhancing Intent for End-to-End Personalized Generative Retrieval in Search | 2026 | arXiv，2026-11-23 收录 |
| [08_AI搜索架构与AgenticSearch_Fetch_Read_Reuse_How_AI_Search_Agents_Bend_the_Webs_Rules.pdf](./08_AI搜索架构与AgenticSearch/08_AI搜索架构与AgenticSearch_Fetch_Read_Reuse_How_AI_Search_Agents_Bend_the_Webs_Rules.pdf) | Fetch, Read, Reuse: How AI Search Agents Bend the Web's Rules | 2026 | arXiv，2026-11-30 收录 |
| [原站 PDF](https://arxiv.org/pdf/2611.33627) | Welfare-Enhancing Mechanism Design for Agent Ecosystems | 2026 | arXiv，2026-11-30 收录 |
| [08_AI搜索架构与AgenticSearch_WebSearchActions_Harnessing_Site_Search_Endpoints_for_Agentic_and_Federated_Search.pdf](./08_AI搜索架构与AgenticSearch/08_AI搜索架构与AgenticSearch_WebSearchActions_Harnessing_Site_Search_Endpoints_for_Agentic_and_Federated_Search.pdf) | WebSearchActions: Harnessing Site Search Endpoints for Agentic and Federated Search | 2026 | arXiv，2026-12-21 收录 |
| [原站 PDF](https://www.tandfonline.com/doi/pdf/10.1080/00913367.2026.2760248) | Agentic AI in Advertising: A Framework for Consumer Search, Delegation, and Trust | 2026 | Journal of Advertising，2026-12-28 收录 |
| [07_垂直多模态_Marketing_to_Shopping_Agents_When_More_Recommendations_Lead_to_Fewer_Authorised_Orders.pdf](./07_垂直多模态/07_垂直多模态_Marketing_to_Shopping_Agents_When_More_Recommendations_Lead_to_Fewer_Authorised_Orders.pdf) | Marketing to Shopping Agents: When More Recommendations Lead to Fewer Authorised Orders | 2026 | arXiv，2026-12-28 收录 |
| [原站 PDF](https://arxiv.org/pdf/2611.22503) | From Relevance to Utility: Rubric Alignment in Yuanbao Search | 2026 | arXiv，2026-12-28 收录 |
| [08_AI搜索架构与AgenticSearch_How_Web_Research_Agents_Interpret_User_Priorities.pdf](./08_AI搜索架构与AgenticSearch/08_AI搜索架构与AgenticSearch_How_Web_Research_Agents_Interpret_User_Priorities.pdf) | How Web Research Agents Interpret User Priorities | 2026 | arXiv，2026-12-28 收录 |
| [08_AI搜索架构与AgenticSearch_Search_From_the_Start_Search_Native_Pretraining_for_Language_Models.pdf](./08_AI搜索架构与AgenticSearch/08_AI搜索架构与AgenticSearch_Search_From_the_Start_Search_Native_Pretraining_for_Language_Models.pdf) | Search From the Start: Search-Native Pretraining for Language Models | 2026 | arXiv，2026-12-28 收录 |
| [08_AI搜索架构与AgenticSearch_Retrieval_Optimal_is_not_Knowledge_Optimal_Disentangled_Agentic_Search_with_Confidence_Shaping.pdf](./08_AI搜索架构与AgenticSearch/08_AI搜索架构与AgenticSearch_Retrieval_Optimal_is_not_Knowledge_Optimal_Disentangled_Agentic_Search_with_Confidence_Shaping.pdf) | Retrieval-Optimal is not Knowledge-Optimal: Disentangled Agentic Search with Confidence Shaping | 2026 | arXiv，2026-12-28 收录 |
| [08_AI搜索架构与AgenticSearch_Who_Pays_and_Who_Ranks_Pricing_Agent_Mediated_Search_on_Two_Sided_Platforms.pdf](./08_AI搜索架构与AgenticSearch/08_AI搜索架构与AgenticSearch_Who_Pays_and_Who_Ranks_Pricing_Agent_Mediated_Search_on_Two_Sided_Platforms.pdf) | Who Pays and Who Ranks? Pricing Agent-Mediated Search on Two-Sided Platforms | 2026 | arXiv，2026-12-28 收录 |

### 09_RAG检索优化 RAG 检索优化

| 文件 | 论文题名 | 年份 | 来源 |
| --- | --- | --- | --- |
| [09_RAG检索优化_MCompassRAG_Topic_Metadata_Semantic_Compass.pdf](./09_RAG检索优化/09_RAG检索优化_MCompassRAG_Topic_Metadata_Semantic_Compass.pdf) | MCompassRAG: Topic Metadata as a Semantic Compass for Paragraph-Level Retrieval | 2026 | arXiv |
| [09_RAG检索优化_SCAR_Semantic_Continuity_Aware_Retrieval.pdf](./09_RAG检索优化/09_RAG检索优化_SCAR_Semantic_Continuity_Aware_Retrieval.pdf) | SCAR: Semantic Continuity-Aware Retrieval for Efficient Context Expansion in RAG | 2026 | arXiv |
| [09_RAG检索优化_SproutRAG_Attention_Guided_Tree_Search.pdf](./09_RAG检索优化/09_RAG检索优化_SproutRAG_Attention_Guided_Tree_Search.pdf) | SproutRAG: Attention-Guided Tree Search with Progressive Embeddings for Long-Document RAG | 2026 | arXiv |
| [原站 PDF](https://arxiv.org/pdf/2610.37080) | Tessera: Structure-Completed Evidence Units for Web Retrieval-Augmented Generation | 2026 | arXiv，2026-10-30 收录 |
| [09_RAG检索优化_Looking_Is_Not_Using_Training_Free_LLM_Reranking_via_OV_Circuit_Attribution.pdf](./09_RAG检索优化/09_RAG检索优化_Looking_Is_Not_Using_Training_Free_LLM_Reranking_via_OV_Circuit_Attribution.pdf) | Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution | 2026 | arXiv，2026-12-28 收录 |

### 10_搜索评估治理 搜索评估与治理

| 文件 | 论文题名 | 年份 | 来源 |
| --- | --- | --- | --- |
| [10_搜索评估治理_App_Store_Ranking_LLM_Generated_Judgments.pdf](./10_搜索评估治理/10_搜索评估治理_App_Store_Ranking_LLM_Generated_Judgments.pdf) | Scaling Search Relevance: Augmenting App Store Ranking with LLM-Generated Judgments | 2026 | arXiv |
| [10_搜索评估治理_SAGE_Scalable_AI_Governance_Evaluation.pdf](./10_搜索评估治理/10_搜索评估治理_SAGE_Scalable_AI_Governance_Evaluation.pdf) | SAGE: Scalable AI Governance & Evaluation | 2026 | arXiv |
| [10_搜索评估治理_Claim_Gated_Source_Risk_Auditing.pdf](./10_搜索评估治理/10_搜索评估治理_Claim_Gated_Source_Risk_Auditing.pdf) | Claim-Gated Source-Risk Auditing for Generative Search | 2026 | arXiv v2，2026-10-25 收录 |
| [10_搜索评估治理_GEO_Risks_Concentration_Disclosure.pdf](./10_搜索评估治理/10_搜索评估治理_GEO_Risks_Concentration_Disclosure.pdf) | Position: Generative Engine Optimization Creates Underexamined Risks, Governance Must Target Concentration, Disclosure, and Academic Blind Spots | 2026 | arXiv v1，2026-10-25 收录 |
| [10_搜索评估治理_Mechanism_Design_for_Generative_Engines_From_Exploitation_toward_Win_Win_Outcomes.pdf](./10_搜索评估治理/10_搜索评估治理_Mechanism_Design_for_Generative_Engines_From_Exploitation_toward_Win_Win_Outcomes.pdf) | Mechanism Design for Generative Engines: From Exploitation toward Win-Win Outcomes | 2026 | arXiv，2026-10-30 收录 |
| [10_搜索评估治理_CHASE_How_Content_Ecosystems_Are_Reshaped_When_Ranking_Is_the_Only_Target.pdf](./10_搜索评估治理/10_搜索评估治理_CHASE_How_Content_Ecosystems_Are_Reshaped_When_Ranking_Is_the_Only_Target.pdf) | CHASE: How Content Ecosystems Are Reshaped When Ranking Is the Only Target | 2026 | arXiv，2026-10-30 收录 |
| [10_搜索评估治理_Who_Owns_Digital_News_and_Who_Gets_Cited_Measuring_Media_Concentration_Across_77_Countries_and_Seven_AI_Systems.pdf](./10_搜索评估治理/10_搜索评估治理_Who_Owns_Digital_News_and_Who_Gets_Cited_Measuring_Media_Concentration_Across_77_Countries_and_Seven_AI_Systems.pdf) | Who Owns Digital News, and Who Gets Cited: Measuring Media Concentration Across 77 Countries and Seven AI Systems | 2026 | arXiv，2026-11-02 收录 |
| [原站 PDF](https://doi.org/10.1007/s43681-026-01532-2) | The Captured Oracle: Authorship and Agency in the Ethics of Answer-Engine Optimization | 2026 | AI and Ethics，2026-11-30 收录 |
| [10_搜索评估治理_Temporal_Dynamics_of_Topical_Relevance.pdf](./10_搜索评估治理/10_搜索评估治理_Temporal_Dynamics_of_Topical_Relevance.pdf) | Temporal Dynamics of Topical Relevance | 2026 | arXiv，2026-12-21 收录 |
| [10_搜索评估治理_Ask_Twice_Bidirectional_Cross_Encoder_Scoring_for_Faithfulness_Evaluation.pdf](./10_搜索评估治理/10_搜索评估治理_Ask_Twice_Bidirectional_Cross_Encoder_Scoring_for_Faithfulness_Evaluation.pdf) | Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation | 2026 | arXiv，2026-12-21 收录 |
| [原站 PDF](https://www.tandfonline.com/doi/pdf/10.1080/17577632.2026.2772131) | Google’s liability for AI overviews: statements without a speaker? | 2026 | Journal of Media Law，2026-12-28 收录 |
| [10_搜索评估治理_When_Retrieval_Becomes_Authority_Measuring_and_Mitigating_Epistemic_Drift_in_Retrieval_Augmented_Generation.pdf](./10_搜索评估治理/10_搜索评估治理_When_Retrieval_Becomes_Authority_Measuring_and_Mitigating_Epistemic_Drift_in_Retrieval_Augmented_Generation.pdf) | When Retrieval Becomes Authority: Measuring and Mitigating Epistemic Drift in Retrieval-Augmented Generation | 2026 | arXiv，2026-12-28 收录 |

### 11_SEO基础与搜索原理 SEO 基础与搜索原理

| 文件 | 论文题名 | 年份 | 来源 |
| --- | --- | --- | --- |
| [原站 PDF](https://www.sciencedirect.com/science/article/pii/S016975529800110X) | The Anatomy of a Large-Scale Hypertextual Web Search Engine | 1998 | WWW 1998，2026-11-11 收录 |
| [原站 PDF](http://ilpubs.stanford.edu:8090/422/) | The PageRank Citation Ranking: Bringing Order to the Web | 1999 | Stanford InfoLab 技术报告，2026-11-11 收录 |
| [原站 PDF](https://doi.org/10.1145/324133.324140) | Authoritative Sources in a Hyperlinked Environment | 1999 | JACM，2026-11-11 收录 |
| [原站 PDF](https://doi.org/10.1145/792550.792552) | A Taxonomy of Web Search | 2002 | SIGIR Forum，2026-11-11 收录 |
| [原站 PDF](https://archives.iw3c2.org/www7/programme/fullpapers/1919/com1919.html) | Efficient Crawling Through URL Ordering | 1998 | WWW 1998，2026-11-11 收录 |
| [原站 PDF](https://marc.najork.org/papers/wwwmerc.pdf) | Mercator: A Scalable, Extensible Web Crawler | 1999 | World Wide Web，2026-11-11 收录 |
| [原站 PDF](https://ra.ethz.ch/cdstore/www10/papers/208/index.html) | Breadth-First Search Crawling Yields High-Quality Pages | 2001 | WWW 2001，2026-11-11 收录 |
| [原站 PDF](http://www09.sigmod.org/sigmod/dblp/db/indices/a-tree/b/Bharat:Krishna.html) | A Technique for Measuring the Relative Size and Overlap of Public Web Search Engines | 1998 | WWW 1998，2026-11-11 收录 |
| [原站 PDF](https://doi.org/10.1145/1132956.1132959) | Inverted Files for Text Search Engines | 2006 | ACM Computing Surveys，2026-11-11 收录 |
| [原站 PDF](https://doi.org/10.1108/eb026526) | A Statistical Interpretation of Term Specificity and Its Application in Retrieval | 1972 | Journal of Documentation，2026-11-11 收录 |
| [原站 PDF](https://doi.org/10.1561/1500000019) | The Probabilistic Relevance Framework: BM25 and Beyond | 2009 | Foundations and Trends in IR，2026-11-11 收录 |
| [原站 PDF](https://www.cs.cornell.edu/~tj/publications/joachims_02c.pdf) | Optimizing Search Engines Using Clickthrough Data | 2002 | KDD 2002，2026-11-11 收录 |
| [原站 PDF](https://web-wp.archive.org/web/20251003154608/https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/MSR-TR-2010-82.pdf) | From RankNet to LambdaRank to LambdaMART: An Overview | 2010 | Microsoft Research 技术报告，2026-11-11 收录 |
| [原站 PDF](https://doi.org/10.1145/582415.582418) | Cumulated Gain-Based Evaluation of IR Techniques | 2002 | ACM TOIS，2026-11-11 收录 |
| [原站 PDF](https://doi.org/10.1145/1076034.1076063) | Accurately Interpreting Clickthrough Data as Implicit Feedback | 2005 | SIGIR 2005，2026-11-11 收录 |
| [原站 PDF](https://doi.org/10.1145/1341531.1341545) | An Experimental Comparison of Click Position-Bias Models | 2008 | WSDM 2008，2026-11-11 收录 |
| [原站 PDF](https://doi.org/10.1145/1390334.1390392) | A User Browsing Model to Predict Search Engine Click Data from Past Observations | 2008 | SIGIR 2008，2026-11-11 收录 |
| [原站 PDF](https://doi.org/10.1145/1526709.1526711) | A Dynamic Bayesian Network Click Model for Web Search Ranking | 2009 | WWW 2009，2026-11-11 收录 |
| [原站 PDF](http://dbpubs.stanford.edu:8090/pub/showDoc.Fulltext?lang=en&doc=2004-17&format=pdf&compression=%20) | Combating Web Spam with TrustRank | 2004 | VLDB 2004，2026-11-11 收录 |
| [原站 PDF](http://airweb.cse.lehigh.edu/2005/gyongyi.pdf) | Web Spam Taxonomy | 2005 | AIRWeb 2005，2026-11-11 收录 |
| [原站 PDF](https://www.microsoft.com/en-us/research/publication/detecting-spam-web-pages-through-content-analysis/) | Detecting Spam Web Pages through Content Analysis | 2006 | WWW 2006，2026-11-11 收录 |
| [原站 PDF](https://doi.org/10.1145/775152.775250) | Semantic Search | 2003 | WWW 2003，2026-11-11 收录 |
| [原站 PDF](https://arxiv.org/abs/1901.04085) | Passage Re-ranking with BERT | 2019 | arXiv，2026-11-11 收录 |
| [原站 PDF](https://arxiv.org/abs/2004.04906) | Dense Passage Retrieval for Open-Domain Question Answering | 2020 | arXiv, EMNLP 2020，2026-11-11 收录 |
| [原站 PDF](https://arxiv.org/abs/2004.12832) | ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT | 2020 | arXiv, SIGIR 2020，2026-11-11 收录 |
