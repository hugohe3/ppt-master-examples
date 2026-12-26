<!-- ppt-master-schema: design-spec/v1 -->
# 50_opt_apple_fy2025 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | Apple Inc. FY2025 经营复盘：增长的一半来自服务 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | 董事会成员、管理层与机构投资分析团队 |
| Communication Intent | 汇报并复盘 Apple Inc. FY2025 经营实绩，揭示服务引擎对营收增量与毛利扩张的主导贡献，还原欧盟一次性税项后的真实可比盈利增速，并聚焦管理层待收口的三大战略追问 |
| Desired Audience Outcome | 明确掌握全年九项指标改善、服务结构杠杆与可比净利口径，将治理注意力精准聚焦至大中华区、可穿戴与服务细分敞口三项待补充内部口径的战略议题 |
| Core Message / Ask / Action | FY2025 净销售额达 416,161 百万美元（+6.43%），服务扛起 51.7% 收入增量与 77.6% 毛利增量，剔税可比净利增速 +7.72%；两大收缩聚焦大中华区（−3.85%）与可穿戴（−3.56%），需补充三项内部口径完成董事会收口 |
| Delivery Context | 董事会与管理层现场汇报兼会后传阅审计复盘文档（双用） |
| Artifact Afterlife | 高管留存归档、董事会追问清单跟踪与官方财报原件核查 |
| Reading Mode | balanced |
| Image Usage | none |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user requirement |
| Custom Animations | enabled — explicit user requirement |
| Narration Audio | disabled — default |
| Required Coverage | 九项全年核心指标与四大头条洞察；零残差营收瀑布与四季度节奏；服务八季连增与 38.6 pct 毛利率剪刀差；五大品类与五大地区分部及大中华区八季走势；毛利杠杆与费用双轨及欧盟 10,246M 税项还原；三大未收口战略追问点击透镜与四份 Apple Newsroom 官方财报 PDF 实链 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: pyramid
- **Visual style**: custom
- **Visual Style References**: swiss-minimal, data-journalism
- **Visual Style Behavior**: Institutional financial ledger aesthetic combining Swiss modular grid restraint with data-journalism analytical authority. Deep-charcoal executive cover opening into crisp warm-white paper interior slides ruled by thin hairline dividers instead of heavy box stacks, tabular lining numerals, generous whitespace, and disciplined semantic color coding where emerald-teal highlights the Services engine and crimson-vermilion marks solely the two contractions and the EU tax spike.

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAFAF9 | Primary paper-white ledger canvas for content and closing slides (executive cover uses #111827) |
| Secondary background | #F1F5F9 | Subtle slate surface for alternating table rows, summary bands, and clean diagnostic panels |
| Primary | #1E3A5F | Restrained slate-navy structural anchor for main headings, primary chart series, and table headers |
| Accent | #0F766E | High-margin Services emerald-teal highlighting Services growth, positive margin leverage, and key strengths |
| Secondary accent | #B91C1C | Disciplined crimson-vermilion alert strictly reserved for Greater China (−3.85%), Wearables (−3.56%), and FY24 Q4 EU tax spike (50.23%) |
| Body text | #111827 | Deep charcoal ink for high-legibility headlines, copy, and tabular numerals |
| Secondary text | #475569 | Cool slate for subtitles, axis labels, and source attributions (#64748B used for neutral hardware series) |
| Divider | #CBD5E1 | Crisp 0.75–1 px financial hairline rules separating ledger rows and editorial columns |

## IV. Typography System

- **Title stack**: Arial, Microsoft YaHei
- **Body stack**: Arial, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 18 |
| Title | 36 |
| Subtitle | 24 |
| Annotation | 16 |

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/chart-bar | Financial scale and quarterly comparison |
| tabler-outline/trending-up | Growth momentum and margin expansion |
| tabler-outline/trending-down | Segment contraction warning |
| tabler-outline/alert-circle | Anomaly highlight and risk boundary |
| tabler-outline/scale | Profitability balance and tax normalization |
| tabler-outline/globe | Geographic segment and Greater China analysis |
| tabler-outline/device-watch | Wearables, Home and Accessories category |
| tabler-outline/layers-linked | Services ecosystem and structural leverage |
| tabler-outline/click | Interactive click-to-reveal lens affordance |
| tabler-outline/pdf | Official Apple Newsroom financial statement PDF |
| tabler-outline/external-link | External live hyperlink destination |
| tabler-outline/shield | Methodology boundary and audit governance |
| tabler-outline/check | Zero-residual reconciliation and executive verdict |
| tabler-outline/receipt-tax | EU State Aid one-time tax adjustment |
| tabler-outline/cpu | R&D proactive technology investment |
| simple-icons/apple | Apple Inc. brand emblem |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 02 | table | table/record_table | Full-year 9-metric executive scorecard comparing FY2025 vs FY2024 |
| Slide 03 | chart | chart/waterfall_chart | Zero-residual FY2024 to FY2025 net sales bridge via Products and Services |
| Slide 04 | chart | chart/grouped_bar_chart | Quarterly FY2024 vs FY2025 net sales comparison across Q1–Q4 |
| Slide 05 | chart | chart/line_chart | Services continuous 8-quarter revenue trajectory from 24Q1 to 25Q4 |
| Slide 06 | chart | chart/horizontal_bar_chart | Five product categories FY2025 YoY growth divergence |
| Slide 07 | chart | chart/horizontal_bar_chart | Five geographic segments FY2025 YoY growth divergence |
| Slide 08 | chart | chart/line_chart | Greater China 8-quarter revenue trend highlighting 25Q4 trough |
| Slide 09 | chart | chart/grouped_bar_chart | FY2024 vs FY2025 margin and operating expense ratios comparison |
| Slide 10 | chart | chart/column_chart | 8-quarter effective tax rate highlighting FY24 Q4 EU State Aid spike |

## IX. Content Outline

### Part 1: 全年总览与增长结构

#### Slide 01 - Apple Inc. FY2025 经营复盘：增长的一半来自服务

- **Audience move**: 立即建立全年 416,161 百万美元（+6.43%）稳健增长且服务贡献 51.7% 增量的核心认知，定调机构级审计复盘标准
- **Relationships**: contrast（总盘增长 vs 服务增量占比 vs 剔税可比净利）
- **Rhythm**: anchor
- **Cover impact**: 深炭黑机构账簿封面配合大尺度 FY25 建筑感标尺与底部极简三联核心数据条（$416,161M / 51.7% / +7.72%），克制权威且直击主论点
- **Title**: Apple Inc. FY2025 经营复盘：增长的一半来自服务
- **Core message**: Apple FY2025 全年实现 416,161 百万美元净销售额（+6.43%），服务扛起 51.7% 增量，剔除欧盟一次性税项后的真实可比净利润增速为 +7.72%
- **Content**: 财年截止 2025-09-27；数据源为 Apple Newsroom FY2025 Q1–Q4 四份公开未经审计合并财务报表；金额单位统一为百万美元（EPS 为美元）；比较基准为 FY2024 上年同期（无内部计划值）；所有分部与品类逐季核平、零残差

#### Slide 02 - 全年核心记分卡：九项财务指标全面改善

- **Audience move**: 从顶层主论点落入完整损益表记分卡，一目了然核实九项指标的绝对额、同比增量与四大头条洞察
- **Relationships**: membership（九项全年损益指标归属同一年度记分卡）+ contrast（报告净利 +19.50% vs 可比净利 +7.72%）
- **Rhythm**: dense
- **Title**: 全年九项核心财务指标全面改善，服务与盈利质量领跑营收
- **Core message**: 净销售额 416,161M（+6.43%）、营业利润 133,050M（+7.98%）、报告净利润 112,010M（+19.50%）、稀释 EPS 7.46 美元（+22.70%），但需以剔税可比口径 +7.72% 校准盈利解读
- **Content**: 九项指标完整对比表（净销售额 416,161 / 391,035 / +25,126 / +6.43%；产品 307,003 / 294,866 / +12,137 / +4.12%；服务 109,158 / 96,169 / +12,989 / +13.51%；毛利 195,201 / 180,683 / +14,518 / +8.04%；R&D 34,550 / 31,370 / +3,180 / +10.14%；SG&A 27,601 / 26,097 / +1,504 / +5.76%；营业利润 133,050 / 123,216 / +9,834 / +7.98%；净利润 112,010 / 93,736 / +18,274 / +19.50%；稀释 EPS 7.46 / 6.08 / +1.38 / +22.70%）+ 右侧四条极简头条洞察（服务占 51.7% 增量；毛利率 46.91% / +70 bps 而产品 −41 bps；剔税可比净利 +7.72% 对齐营业利润 +7.98%；两处收缩聚焦大中华区 −3.85% 与可穿戴 −3.56%）
- **Native-ready**: fy25-scorecard-table=yes

#### Slide 03 - 年度营收瀑布桥接：服务扛起过半增量

- **Audience move**: 通过零残差瀑布桥接直观验证「增长的一半来自服务」的结构事实
- **Relationships**: order（FY2024 基期 → 产品增量 → 服务增量 → FY2025 净销售额）+ contrast（服务 51.7% 增量占比 vs 产品 48.3%）
- **Rhythm**: breathing
- **Title**: 服务以 26.23% 收入基盘扛起 51.7% 全年净增量
- **Core message**: 全年 +25,126M 净增量中，服务净增 +12,989M（51.7%）压过全部硬件产品增量之和 +12,137M（48.3%），逐季加总零残差闭合
- **Content**: 零残差原生 ChartEx 瀑布图（391,035 → 产品 +12,137 → 服务 +12,989 → 416,161）；右侧双栏结构对照（服务占总收 26.23% / 同比 +13.51% / 增量占比 51.7%；产品占总收 73.77% / 同比 +4.12% / 增量占比 48.3%）；底部核平公式校验 12,137 + 12,989 = 25,126（零残差）
- **Native-ready**: revenue-bridge-waterfall=yes

#### Slide 04 - 季度增长节奏：下半财年提速，季节结构稳健

- **Audience move**: 拆解全年增长的时间分布，看清下半财年显著提速且并未加剧假日季依赖
- **Relationships**: order（Q1 → Q2 → Q3 → Q4 季度递进）+ contrast（FY2024 vs FY2025 同季对照；上半年 vs 下半财年增量占比）
- **Rhythm**: dense
- **Title**: 四季营收全面正增长，下半财年提速贡献 62.9% 全年增量
- **Core message**: Q3 同比 +9.63% 创全年增速峰值，Q3+Q4 合计净增 +15,795M 占全年增量 62.9%，Q1 假日季占比 29.87% 保持稳定
- **Content**: 左侧 FY24 vs FY25 四季净销售额分组柱图（Q1 119,575 vs 124,300 / +3.95%；Q2 90,753 vs 95,359 / +5.08%；Q3 85,777 vs 94,036 / +9.63%；Q4 94,930 vs 102,466 / +7.94%）；右侧季度同比增量与增速原生表 + 两项节奏判断（下半财年 Q3+Q4 净增 +15,795M 占 62.9%；Q1 假日季占全年 29.87%，对比 FY24 30.58% 仅差 −0.71 pct）
- **Native-ready**: quarterly-revenue-comparison=yes; quarterly-delta-table=yes

### Part 2: 引擎、品类与区域分化

#### Slide 05 - 服务引擎：唯一八季连增、独揽 77.6% 毛利增量

- **Audience move**: 理解服务不仅是最大营收增量来源，更是以 38.6 pct 毛利率剪刀差撬动全公司盈利质量的核心飞轮
- **Relationships**: order（24Q1–25Q4 连续八季单边攀升）+ contrast（服务毛利率 75.41% vs 产品毛利率 36.77%）
- **Rhythm**: dense
- **Title**: 服务实现唯一连续八季正增长，以 75.41% 毛利率拉出 38.6 pct 剪刀差
- **Core message**: 服务季度收入由 24Q1 的 23,117M 连续八季攀升至 25Q4 的 28,750M（+15.1%），以 26.23% 收入基盘独揽 77.6% 毛利增量与 42.17% 总毛利
- **Content**: 左侧连续八季服务净销售额折线图（24Q1 23,117 → 24Q2 23,867 → 24Q3 24,213 → 24Q4 24,972 → 25Q1 26,340 [+13.9%] → 25Q2 26,645 [+11.6%] → 25Q3 27,423 [+13.3%] → 25Q4 28,750 [+15.1%]）；右侧毛利率剪刀差可视化（服务全年毛利 82,314M / 75.41%，各季 ~75%，25Q4 为 75.3%；产品全年毛利 112,887M / 36.77%，各季 35%–39%，25Q4 为 36.2%；剪刀差 38.6 pct）及三层杠杆指标（26.23% 收入 / 上年 24.59% → 51.7% 收入增量 → 77.6% 毛利增量 [+11,264M / +14,518M] / 42.17% 总毛利）
- **Native-ready**: services-8q-trend=yes

#### Slide 06 - 五大产品品类：服务与 Mac 领跑，可穿戴成唯一收缩线

- **Audience move**: 识别产品矩阵内部的增速分层与可穿戴季末跌幅收窄信号，同时明确公开报表的单品拆解边界
- **Relationships**: contrast（四大正增品类 vs 唯一收缩品类可穿戴）+ order（可穿戴 Q1–Q4 同比跌幅先深后收窄）
- **Rhythm**: dense
- **Title**: 五大品类走势分化：服务与 Mac 双位数领跑，仅可穿戴小幅收缩
- **Core message**: 服务（+13.51%）与 Mac（+12.42%）领跑，iPhone 占总收温和降至 50.36%（−1.09 pct），可穿戴（−3.56%）在 Q3 探底 −8.56% 后 Q4 急收窄至 −0.32%
- **Content**: 左侧五大品类 FY2025 同比增速横向条形图（服务 +13.51%、Mac +12.42%、iPad +4.98%、iPhone +4.18%、可穿戴、家居及配件 −3.56% 绯红警示）；右侧五大品类规模占比原生表（服务 109,158 / 26.23% / +12,989；Mac 33,708 / 8.10% / +3,724；iPad 28,023 / 6.73% / +1,329；iPhone 209,586 / 50.36% [上年 51.45%] / +8,403；可穿戴 35,686 / 8.58% / −1,319）+ 可穿戴四季同比走势条（Q1 −1.72% → Q2 −4.94% → Q3 −8.56% → Q4 −0.32%）及公开报表无单品拆解说明
- **Native-ready**: product-yoy-bar=yes; product-category-table=yes

#### Slide 07 - 全球五大地区分部：四大区域全面扩张，压力收敛于大中华区

- **Audience move**: 通过全球横向对比确认区域增长韧性，隔离出大中华区作为唯一收缩区域的定位
- **Relationships**: contrast（欧美日亚太四大区域高增 vs 大中华区 −3.85% 收缩）
- **Rhythm**: dense
- **Title**: 四大区域全面高增，增长压力高度收敛于大中华区单一市场
- **Core message**: 日本（+14.57%）、亚太其他（+9.91%）、欧洲（+9.58%）与美洲（+6.77%）同步扩张，大中华区收入占总收比由 17.12% 回落 1.65 pct 至 15.47%
- **Content**: 左侧五大地区分部规模与同比增减原生表（美洲 178,353 / 42.86% / +11,308；欧洲 111,032 / 26.68% / +9,704；大中华区 64,377 / 15.47% [上年 17.12%，−1.65 pct] / −2,575；亚太其他地区 33,696 / 8.10% / +3,038；日本 28,703 / 6.90% / +3,651）；右侧五大地区 FY2025 同比增速横向条形图（日本 +14.57%、亚太其他 +9.91%、欧洲 +9.58%、美洲 +6.77%、大中华区 −3.85% 绯红警示）；底部跨区对照注记
- **Native-ready**: region-yoy-bar=yes; region-revenue-table=yes

#### Slide 08 - 大中华区八季走势：25Q4 刷新低谷，严守口径边界

- **Audience move**: 聚焦审视大中华区连续八季下行轨迹，建立克制、严谨的财报边界纪律，杜绝无数据支撑的主观归因
- **Relationships**: order（24Q1–25Q4 八季营收曲线下行并创新低）+ contrast（大中华区 −3.85% vs 同处亚太的日本 +14.57% 与亚太其他 +9.91%）
- **Rhythm**: breathing
- **Title**: 大中华区 25Q4 跌至 14,493M 刷新八季最低谷，严守财报口径边界
- **Core message**: 25Q3 仅靠低基数录得同比 +4.4%，其余三季同比均为负且连续三季环比下行；因公开报表无「地区 × 品类」交叉营收，严禁主观归因
- **Content**: 上部通栏全景八季折线图（24Q1 20,819 → 24Q2 16,372 → 24Q3 14,728 → 24Q4 15,033 → 25Q1 18,513 [同比 −11.1%] → 25Q2 16,002 [同比 −2.3% / 环比 −13.6%] → 25Q3 15,369 [低基数同比 +4.4% / 环比 −4.0%] → 25Q4 14,493 [同比 −3.6% / 环比 −5.7%，刷新八季低谷]）；下部三栏极简细线解构（FY25 逐季同比/环比轨迹；同亚太区日本与亚太其他高增对照；严格口径边界与待追问移交）
- **Native-ready**: greater-china-8q-line=yes

### Part 3: 盈利质量、税项还原与战略收口

#### Slide 09 - 毛利结构杠杆与费用双轨纪律

- **Audience move**: 穿透损益表中段机制，看清毛利率 +70 bps 完全源自服务权重变化，以及 R&D 加码与 SG&A 节制并行的经营纪律
- **Relationships**: contrast（服务毛利增量 77.6% vs 产品 22.4%；R&D 费率 +28 bps 主动加码 vs SG&A −4 bps 纪律严控）+ link（毛利率 +70 bps 与营业费用率 +23 bps 传导至营业利润率 +46 bps）
- **Rhythm**: dense
- **Title**: 服务权重拉动综合毛利率升至 46.91%，研发加码与 SG&A 纪律并行
- **Core message**: 产品毛利率回落 −41 bps（37.18% → 36.77%），但服务权重 +164 bps 推动综合毛利率净扩 +70 bps，抵消总费率 +23 bps 后推动营业利润率升至 31.97%（+46 bps）
- **Content**: 左侧 FY2024 vs FY2025 五项核心利润率与费用率分组柱图（综合毛利率 46.21% → 46.91%；产品毛利率 37.18% → 36.77%；营业利润率 31.51% → 31.97%；研发费率 8.02% → 8.30%；SG&A 费率 6.67% → 6.63%）；右侧上下两段式细线解构（上段毛利增量归因：服务 +11,264M / 77.6% vs 产品 +3,254M / 22.4%，服务权重 24.59% → 26.23% [+164 bps]；下段费用率双轨：R&D 34,550M / +10.14% / 25Q4 达 8.65%；SG&A 27,601M / +5.76% / 25Q4 为 6.88%；总营业费用率 14.70% → 14.93% [+23 bps]）
- **Native-ready**: margin-opex-ratios-chart=yes

#### Slide 10 - 欧盟一次性税项校正与可比净利润还原

- **Audience move**: 纠正报告净利润 +19.50% 的基数错觉，建立内外部一致的 +7.72% 可比盈利增速锚点
- **Relationships**: contrast（24Q4 有效税率 50.23% 尖峰 vs 其余七季 14.69%–16.40% 窄带；报告净利 +19.50% vs 可比净利 +7.72%）+ order（报告净利 → 加回欧盟税项 → 可比基数 → 可比增速）
- **Rhythm**: dense
- **Title**: 剔除 FY24 Q4 欧盟 10,246M 一次性税项，可比净利润真实增速为 +7.72%
- **Core message**: FY24 Q4 所得税 14,874M（税前利润 29,610M，有效税率 50.23%）含欧盟 State Aid 10,246M（+34.60 pct），还原后可比净利增速 +7.72% 与营业利润 +7.98% 高度一致
- **Content**: 左侧八季有效税率柱状图（24Q1 15.89%、24Q2 15.76%、24Q3 15.87%、24Q4 50.23% 绯红尖峰标注常规税项 4,628M/15.63% + 欧盟税项 10,246M/+34.60 pct、25Q1 14.69%、25Q2 15.46%、25Q3 16.40%、25Q4 16.27%）；右侧四步还原账簿（FY24 报告 93,736M + 欧盟税项 10,246M = 可比基数 103,982M；对比 FY25 112,010M，真实净增 +8,028M）+ 原生公式校验与营业利润 +7.98% 对齐结论
- **Native-ready**: etr-8q-spike-chart=yes
- **Mathematical content**: \frac{112,010 - 103,982}{103,982} = +7.72\%

#### Slide 11 - 管理层三大未收口战略追问（点击透镜审视）

- **Audience move**: 将公开财报的事实边界转化为董事会现场可逐项点击展开的三大内部追问议题，避免越界归因
- **Relationships**: membership（三条并列战略追问共属董事会待补充口径清单）+ link（每条追问的触发控制表头点击展开对应缺失口径与指派面板）
- **Rhythm**: breathing
- **Title**: 管理层三大未收口战略追问：需补充内部口径方能定性收口
- **Core message**: 大中华区「地区 × 品类」、可穿戴内部单品出货、服务细分收入构成三项内部口径为收口前提，责任人与到期日按治理纪律留白待现场指派
- **Content**: 三列交互式点击展开审视透镜（控制表头与展开面板纵向间距 >= 16px，分别绑定 trigger_shape 点击触发）：01 大中华区·区域 vs 产品（连跌三季且 25Q4 14,493M 创八季新低，对比日本 +14.57% / 亚太其他 +9.91% → 缺失「地区 × 品类」交叉营收）；02 可穿戴·周期 vs 见顶（唯一负增长 −3.56%，Q3 −8.56% 后 Q4 急收窄至 −0.32% → 缺失内部单品销量与出货口径）；03 服务引擎·高集中度敞口（26.23% 收入扛起 77.6% 毛利增量与 42.17% 总毛利，产品毛利率 −41 bps → 缺失订阅/授权/应用商店等细分构成）；底部注明公开财报不含内部责任人与到期日、留白待董事会现场指派
- **Motion suggestion**: 三组控制表头（lens-trigger-china / lens-trigger-wearables / lens-trigger-services）通过 trigger_shape 绑定点击展开三组诊断面板（lens-panel-china / lens-panel-wearables / lens-panel-services）

#### Slide 12 - 经营复盘三项裁决与官方财报原件索引

- **Audience move**: 收束全篇三项管理裁决，并提供四份 Apple Newsroom 官方财报 PDF 原件一键核查入口，完成审计闭环
- **Relationships**: membership（三项核心裁决 + 四份官方季报 PDF 索引并列收口）
- **Rhythm**: anchor
- **Title**: FY2025 经营复盘三项核心裁决与官方财报审计原件
- **Core message**: 总量稳健（+6.43% / $416,161M）、口径校准（毛利靠服务权重、可比净利 +7.72%）、风险高度聚焦两处；四份官方 PDF 原件随时可点击查验
- **Content**: 左侧三项经营复盘核心裁决（① 总量健康稳健：+6.43% / $416,161M，下半财年占 62.9%；② 结构与口径校准：毛利 46.91% 靠服务权重，内外统一锚定剔税可比净利 +7.72%；③ 风险高度聚焦：仅大中华区 −3.85% 与可穿戴 −3.56%）；右侧四份 Apple Newsroom 官方未经审计合并财报 PDF 原件可点击实链（FY25 Q1 截止 2024-12-28、Q2 截止 2025-03-29、Q3 截止 2025-06-28、Q4 截止 2025-09-27）
- **Hyperlinks**: FY25 Q1 官方财报 PDF -> https://www.apple.com/newsroom/pdfs/fy2025-q1/FY25_Q1_Consolidated_Financial_Statements.pdf ; FY25 Q2 官方财报 PDF -> https://www.apple.com/newsroom/pdfs/fy2025-q2/FY25_Q2_Consolidated_Financial_Statements.pdf ; FY25 Q3 官方财报 PDF -> https://www.apple.com/newsroom/pdfs/fy2025-q3/FY25_Q3_Consolidated_Financial_Statements.pdf ; FY25 Q4 官方财报 PDF -> https://www.apple.com/newsroom/pdfs/fy2025-q4/FY25_Q4_Consolidated_Financial_Statements.pdf

## Forbidden

- Zero bitmap or AI-generated images on any slide; pure vector, native charts, and native tables only (user)
- Never print internal workbook sheet names or .xlsx filenames on any slide; cite official Apple Newsroom FY2025 Q1–Q4 Unaudited Condensed Consolidated Financial Statements cleanly (user)
- Avoid high-risk missing-glyph Unicode symbols such as ↗ ↘ ▸ ➔; use standard arrows or bundled vector icons only (user)
- Reserve crimson-vermilion alert accent (#B91C1C) strictly for the two contractions (Greater China −3.85%, Wearables −3.56%) and the FY24 Q4 EU State Aid tax spike (50.23%) (user)
