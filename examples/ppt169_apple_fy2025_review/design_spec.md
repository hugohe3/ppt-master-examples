<!-- ppt-master-schema: design-spec/v1 -->
# Apple Inc. FY2025 经营复盘 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 338_neon_apple_fy2025_colorv2_20270102 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | Apple 董事、高管团队与机构级财务分析师 |
| Communication Intent | 全面复盘 Apple Inc. FY2025 全年及 Q1–Q4 经营与财务表现，揭示“增长的一半来自服务”的结构转向、还原欧盟一次性税项后的可比盈利增速、锁定两处聚焦收缩风险并提出三项待内部口径收口的管理层战略追问 |
| Desired Audience Outcome | 达成对 FY2025 经营质量（+6.43% 收入、46.91% 综合毛利率、+7.72% 可比净利）的统一数据共识，并针对大中华区、可穿戴与服务集中度三项未收口议题启动内部口径补充与决策跟进 |
| Core Message / Ask / Action | 增长的一半来自服务（51.7% 收入增量、77.6% 毛利增量）；内外口径统一锚定剔除欧盟一次性税项后的可比净利 +7.72%；收缩风险高度聚焦大中华区（−3.85%）与可穿戴（−3.56%），须补充三项内部口径方能收口管理决策 |
| Delivery Context | 高管经营复盘会现场演示并兼顾会后机构级审阅留档（混合阅读场景） |
| Artifact Afterlife | 董事会审阅留档与管理层战略追问跟踪材料 |
| Reading Mode | balanced |
| Image Usage | none |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | disabled — transition-only |
| Narration Audio | disabled — default |
| Required Coverage | Apple FY2025 Q1–Q4 公开财报九项指标与零残差核平；服务引擎（51.7% 收入增量/77.6% 毛利增量/八季连增）与品类/地区分化（大中华区 −3.85%、可穿戴 −3.56%）；FY24 Q4 欧盟 $10,246M 税项还原可比净利 +7.72% 原生 OMML 公式、三组 onClick 战略追问透镜、四份 Apple Newsroom 官方 PDF 实链与严谨口径边界 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme (Reference)

### Theme Style (Reference)
- **Mode**: pyramid
- **Visual style**: custom
- **Visual Style References**: swiss-minimal, data-journalism, editorial, dark-tech
- **Visual Style Behavior**: Architectural Swiss-grid institutional financial report rooted in Apple precision industrial design — cool anodized aluminum and ceramic white light grounds (`#F7F8FA`) paired with three Space Black Titanium dark anchor pivots (P01 cover, P05 Services engine spotlight, P12 closing verdict) plus a dark calculation chamber on P10. Hairline horizontal rules, generous typographic breathing room, and direct data labeling replace heavy card borders; grayscale value hierarchy separates baseline/historical marks from primary focal series before hue enters.

### Color Scheme (Reference)
- **Color Relationship**: Single cool chromatic lead (Precision Cobalt, ~226°) over an achromatic titanium/ceramic neutral value ladder, accented sparingly by one exact RYB-complementary warm anodized copper (`#D9531E`, ~17°) reserved exclusively for the two genuine contraction risks (Greater China −3.85%, Wearables −3.56%) and the FY24 Q4 EU State Aid 50.23% tax anomaly. Zero green anywhere — completely eliminating RGB traffic-light soup and warm parchment drift. Vivid accents stay on graphics, fills, badges, and dark grounds; light-ground copy and small labels always use deep graphite ink (`#14181F`) or high-contrast deep cobalt (`#1E40AF`).

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F7F8FA | Primary cool ceramic-white canvas (dark pivots use `#111317`) |
| Secondary background | #ECEFF4 | Anodized light silver surface / subtle table header & zone tint (dark pivots use `#1B1F26`) |
| Primary | #1E40AF | Deep precision cobalt — dominant structural lead, Services engine & FY25 focal series (8.9:1 on light ground) |
| Accent | #2563EB | Vivid precision cobalt — shared-hue bright emphasis for focal bars, pills, rules, and dark-ground highlights (`#60A5FA` for dark-ground hero numerals) |
| Secondary accent | #D9531E | Anodized warm copper — sparse complementary alert reserved solely for genuine contractions & the 24Q4 tax spike (`#F97316` on dark ground) |
| Body text | #14181F | Deep graphite ink for primary light-ground typography (16.8:1 contrast; dark pivots use `#F3F5F8`) |
| Secondary text | #4B5565 | Cool slate gray for subtitles, axis ticks, qualifiers & source footers (7.2:1 contrast; dark pivots use `#9AA4B2`) |
| Divider | #D1D8E3 | Hairline aluminum rules and chart gridlines (dark pivots use `#2C323D`) |

### AI Image Strategy (Reference)
- **Image Rendering**: none (100% pure native DrawingML vector geometry, native Excel charts, semantic tables, OMML formula, and crisp monochrome icons)

## IV. Typography System (Reference)

- **Title stack**: 'Inter', 'Noto Sans SC'
- **Body stack**: 'Inter', 'Noto Sans SC'
- **Subtitle / Label stack**: 'Inter', 'Noto Sans SC Medium'
- **Data / Mono stack**: 'IBM Plex Mono', 'Noto Sans SC'

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 48 |
| Title | 30 |
| Subtitle | 16 |
| Body | 18 |
| Data | 28 |
| Annotation | 14 |
| Footer | 12 |

## V. Layout Principles (Reference)

- 12-column Swiss architectural grid (`margin = 56px` left/right, `top header band = 40–108px`, `bottom source footer = 684–704px`, primary evidence canvas `y = 128–664px`).
- Avoid repetitive boxed-card stacking: rely on alignment, hairline horizontal rules, subtle surface planes (`#ECEFF4`), and clear grayscale value contrast between historical/neutral baselines (`#B8C4D4` / `#64748B`) and focal cobalt (`#1E40AF` / `#2563EB`).
- Alternate visual rhythm deliberately: dark titanium anchor cover (P01) → crisp white financial evidence & breakdowns (P02–P04) → dark titanium strategic engine pivot (P05) → crisp white product/geography/margin/tax analysis (P06–P10, with a dark formula chamber on P10) → interactive light-ground strategic inquiry lenses (P11) → dark titanium closing verdict & PDF vault (P12).

## VI. Icon Usage Specification (Reference)

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/chart-bar | Financial performance / revenue metrics |
| tabler-outline/trending-up | Growth momentum / services acceleration |
| tabler-outline/world | Global geographic segment comparison |
| tabler-outline/alert-triangle | Focused contraction risk / tax anomaly callout |
| tabler-outline/scale | Margin leverage / OpEx discipline balance |
| tabler-outline/calculator | Comparable net income normalization formula |
| tabler-outline/search | Management inquiry / missing internal lens |
| tabler-outline/file-type-pdf | Official Apple Newsroom consolidated PDF link |
| tabler-outline/external-link | Clickable external official source jump |
| tabler-outline/shield-check | Audit reconciliation / zero-residual governance |
| tabler-outline/layers-subtract | Mix shift / structural composition |
| tabler-outline/devices | Hardware categories / wearables segment |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | table | table/metric_table | FY2025 vs FY2024 nine-metric executive financial scorecard |
| P03 | chart | chart/waterfall_chart | Zero-residual annual net sales bridge from FY24 ($391,035M) to FY25 ($416,161M) |
| P04 | chart | chart/grouped_bar_chart | Quarterly net sales comparison FY24 vs FY25 across Q1–Q4 |
| P05 | chart | chart/column_chart | Services eight-quarter consecutive net sales trajectory (24Q1–25Q4) |
| P06 | chart | chart/horizontal_bar_chart | Five product categories FY25 YoY growth ranking highlighting Services lead and Wearables contraction |
| P07 | chart | chart/horizontal_bar_chart | Five global geographic segments FY25 YoY growth ranking isolating Greater China contraction |
| P08 | chart | chart/column_chart | Greater China eight-quarter net sales trajectory highlighting the 25Q4 trough ($14,493M) |
| P09 | chart | chart/grouped_bar_chart | FY24 vs FY25 R&D, SG&A, total OpEx, and operating margin rate comparison |
| P10 | chart | chart/column_chart | Eight-quarter effective tax rate series isolating the 24Q4 50.23% EU State Aid spike |

## VIII. Image Resource List

None planned.

## IX. Content Outline

### Part 1: Executive Overview & Growth Structure

#### Slide 01 - Apple Inc. FY2025 经营复盘：增长的一半来自服务

- **Audience move**: Establish immediate institutional authority and anchor the core thesis that Services alone delivered over half of FY2025 net sales growth.
- **Relationships**: contrast (Services 51.7% vs Products 48.3% share of +$25,126M annual net sales increment)
- **Rhythm**: anchor
- **Cover impact**: Dark Space Black Titanium architectural canvas featuring a monumental proportional split sculpture contrasting Services (+$12,989M / 51.7% in vivid cobalt) against Products (+$12,137M / 48.3% in cool titanium gray) beside razor-sharp headline typography and three precision KPI plates.
- **Composition**: Headerless asymmetric architectural spread on `#111317`: left zone carries the precision cobalt vertical spine, oversized title stack, fiscal year metadata (FY2025 · 截止 2025-09-27), and three compact horizontal KPI strips (`$416,161M / +6.43%`, `77.6% 毛利增量`, `+7.72% 可比净利`); right zone presents a sculptural solid-mass proportional split monument of the `+$25,126M` increment (`51.7%` Services vs `48.3%` Products) anchored by fine engineering ticks and generous dark negative space.
- **Title**: Apple Inc. FY2025 经营复盘：增长的一半来自服务
- **Core message**: FY2025 净销售额达 $416,161M（+6.43%），服务业务以 26.23% 收入基盘贡献过半收入增量（51.7%）与近八成毛利增量（77.6%）。
- **Content**: 财年截止 2025-09-27；数据严格取材自 Apple Inc. FY2025 Q1–Q4 四份公开未经审计合并财务报表（Apple Newsroom 官方 PDF，单位：百万美元 USD Millions，EPS 为美元，零残差核平）；三大核心标杆：全年净销售额 $416,161M（+6.43%）、服务占毛利增量 77.6%、剔税可比净利增速 +7.72%。
- **Motion suggestion**: Morph Pair 1 source (`morph-hero-spine` cobalt vertical rule and proportional accent anchor morph seamlessly into P02's top scorecard structural bar).

#### Slide 02 - 全年核心记分卡：九项财务指标全面改善

- **Audience move**: Equip executives with the complete, zero-residual full-year scorecard alongside the four decisive executive takeaways in one glance.
- **Relationships**: membership (nine full-year P&L metrics) + contrast (reported +19.50% vs comparable +7.72% net income; growth engines vs two localized contractions)
- **Rhythm**: dense
- **Composition**: Clean 62/38 split on ceramic white `#F7F8FA`: left carries the full 9-row native semantic financial table (`p02-scorecard-table`) with crisp graphite header, light silver zebra banding, and subtle cobalt tint strictly on Total Net Sales and Services; right organizes four numbered executive insight ledgers separated by hairline aluminum dividers, with only the contraction risk marker carrying a tiny anodized copper pip (`#D9531E`) while all body text stays deep graphite.
- **Title**: 全年核心记分卡：九项财务指标全面改善
- **Core message**: 全年营收、毛利、营业利润与每股收益全线改善，增长结构与盈利质量均向高毛利服务收敛。
- **Content**: 九项指标（百万美元，EPS 为美元）：净销售额合计 416,161 vs 391,035（+25,126 / +6.43%）；产品净销售额 307,003 vs 294,866（+12,137 / +4.12%）；服务净销售额 109,158 vs 96,169（+12,989 / +13.51%）；毛利 195,201 vs 180,683（+14,518 / +8.04%）；研发费用 R&D 34,550 vs 31,370（+3,180 / +10.14%）；销售及管理费用 SG&A 27,601 vs 26,097（+1,504 / +5.76%）；营业利润 133,050 vs 123,216（+9,834 / +7.98%）；报告净利润 112,010 vs 93,736（+18,274 / +19.50%）；稀释每股收益 $7.46 vs $6.08（+$1.38 / +22.70%）。四大头条洞察：① 服务净增 +12,989M（51.7%）压过全部硬件增量（+12,137M / 48.3%）；② 综合毛利率升至 46.91%（+70 bps），产品毛利率回落 −41 bps；③ 剔除 FY24 Q4 欧盟 State Aid $10,246M 税项后可比净利 +7.72%（与营业利润 +7.98% 吻合）；④ 收缩高度聚焦大中华区（−3.85%）与可穿戴（−3.56%）。
- **Native-ready**: p02-scorecard-table=yes
- **Motion suggestion**: Morph Pair 1 target (`morph-hero-spine` settles as the top structural header bar); staggered reveal of scorecard table then four insights.

#### Slide 03 - 年度收入桥接：服务单引擎扛起 51.7% 过半增量

- **Audience move**: Prove mathematically with zero residual how FY2024 revenue bridged to FY2025 and expose the 1.97× growth leverage of Services over Products.
- **Relationships**: order (FY2024 → +Products → +Services → FY2025 bridge) + contrast (Products 73.77% base / 48.3% increment vs Services 26.23% base / 51.7% increment)
- **Rhythm**: breathing
- **Composition**: Left 60% showcases the native Excel waterfall chart (`p03-revenue-bridge`) spanning FY24 ($391,035M) to FY25 ($416,161M) in disciplined graphite totals and cobalt increments; right 38% pairs two crisp architectural comparison ledgers — Products vs Services base-to-increment leverage — above a clean zero-residual reconciliation formula strip (`12,137 + 12,989 = 25,126M`).
- **Title**: 年度收入桥接：服务单引擎扛起 51.7% 过半增量
- **Core message**: 在 $25,126M 的零残差年度净增量中，体量仅占 26.23% 的服务业务贡献了 51.7%，增量杠杆接近硬件产品的三倍。
- **Content**: FY2024 净销售额 391,035M → 产品增量 +12,137M（占全年增量 48.3%，占总收入 73.77%，同比 +4.12%）→ 服务增量 +12,989M（占全年增量 51.7%，占总收入 26.23%，同比 +13.51%）→ FY2025 净销售额 416,161M；核平校验：`12,137 + 12,989 = 25,126M`（零残差）。服务增量贡献率 / 收入权重 = 1.97×，显著高于产品 0.65×。
- **Native-ready**: p03-revenue-bridge=yes

#### Slide 04 - 季度增长节奏：四季全正且下半财年贡献 62.9% 增量

- **Audience move**: Demonstrate that FY2025 growth accelerated through the second half while maintaining a stable holiday seasonal shape.
- **Relationships**: order (Q1 → Q2 → Q3 → Q4 cadence) + contrast (FY24 vs FY25 per quarter; H1 vs H2 increment share)
- **Rhythm**: dense
- **Composition**: Left 58% anchors the native grouped column chart (`p04-quarterly-revenue`, `thousands: true`) comparing FY24 in light aluminum gray (`#B8C4D4`) against FY25 in deep precision cobalt (`#1E40AF`) with a subtle highlight band over H2 (Q3–Q4); right 40% stacks the compact native quarterly delta table (`p04-quarterly-table`) above two horizontal structural callouts (H2 `+$15,795M / 62.9%` increment share; Q1 holiday weight `29.87%` vs FY24 `30.58%`) and a cobalt transition badge launching into P05.
- **Title**: 季度增长节奏：四季全正且下半财年贡献 62.9% 增量
- **Core message**: 四个季度同比全部录得正增长，Q3 增速达 +9.63% 全年峰值，下半财年（Q3+Q4）贡献 62.9% 净增量且季节结构稳健。
- **Content**: 四季度对比（百万美元）：Q1（假日季）119,575 → 124,300（+4,725 / +3.95%）；Q2 90,753 → 95,359（+4,606 / +5.08%）；Q3 85,777 → 94,036（+8,259 / +9.63% 全年峰值）；Q4 94,930 → 102,466（+7,536 / +7.94%）。下半财年（Q3+Q4）净增 +15,795M，占全年 25,126M 增量的 62.9%；FY25 Q1 假日季占全年 29.87%（FY24 为 30.58%，仅差 −0.71 pct）。
- **Native-ready**: p04-quarterly-revenue=yes; p04-quarterly-table=yes
- **Motion suggestion**: Morph Pair 2 source (`morph-services-focus` cobalt bridge anchor in lower-right expands onto P05 dark canvas).

### Part 2: Engine Deep-Dive & Structural Divergence

#### Slide 05 - 服务引擎：唯一八季连增、独揽 77.6% 毛利增量

- **Audience move**: Elevate Services from a line item to the structural core of Apple's profit engine via a high-contrast visual pivot.
- **Relationships**: order (eight consecutive quarters 24Q1–25Q4) + contrast (Services 75.41% vs Products 36.77% gross margin — 38.6 pct spread)
- **Rhythm**: anchor
- **Composition**: Dramatic dark titanium canvas (`#111317`): Morph anchor settles on the left header rail; left 60% renders the 8-quarter native Services column chart (`p05-services-8q-trend`, `thousands: true`, `point_colors` grading FY24 in cool slate `#475569`, FY25 Q1–Q3 in vivid cobalt `#3B82F6`, and 25Q4 peak `$28,750M` in luminous sky cobalt `#60A5FA`); right 38% constructs a solid-mass three-tier structural leverage stack (`26.23%` Revenue → `42.17%` Total GP → `77.6%` GP Increment) plus a crisp 38.6 pct gross margin scissor visual (`75.41%` vs `36.77%`).
- **Title**: 服务引擎：唯一八季连增、独揽 77.6% 毛利增量
- **Core message**: 服务是全公司唯一连续八季稳健爬坡的增长引擎，凭借 75.41% 高毛利率独揽 77.6% 毛利增量并贡献 42.17% 总毛利。
- **Content**: 连续八季净销售额（百万美元）：24Q1 23,117 → 24Q2 23,867 → 24Q3 24,213 → 24Q4 24,972 → 25Q1 26,340（+13.9%）→ 25Q2 26,645（+11.6%）→ 25Q3 27,423（+13.3%）→ 25Q4 28,750（+15.1%）。毛利率鸿沟（38.6 pct）：全年服务毛利 82,314M、毛利率 75.41%（25Q4 为 75.3%）；产品毛利 112,887M、毛利率 36.77%（各季 35%–39%，25Q4 为 36.2%）。结构杠杆：26.23% 收入基盘（上年 24.59%）撬动 51.7% 收入增量、77.6% 毛利增量（+11,264M / +14,518M），占全公司总毛利 42.17%。
- **Native-ready**: p05-services-8q-trend=yes
- **Motion suggestion**: Morph Pair 2 target (`morph-services-focus` expands into the dark-canvas left vertical cobalt beacon).

#### Slide 06 - 五大产品品类分化：服务与 Mac 领跑，唯可穿戴承压 −3.56%

- **Audience move**: Separate broad portfolio resilience (four growing categories led by Services & Mac) from the single hardware weak spot (Wearables).
- **Relationships**: contrast (five ranked product categories; negative-axis Wearables exception) + order (Wearables Q1–Q4 trajectory)
- **Rhythm**: dense
- **Composition**: Ceramic white `#F7F8FA`: left 52% features the native ranked horizontal bar chart (`p06-category-growth`) using `point_colors` — Services in deep cobalt (`#1E40AF`), Mac/iPad/iPhone in disciplined slate grays (`#64748B` / `#94A3B8`), and Wearables crossing the zero axis in sole warm copper (`#D9531E`); right 46% stacks the compact native five-category scale table (`p06-category-table`) above a dedicated native quarterly line chart (`p06-wearables-4q`) tracking Wearables' Q1–Q4 trajectory (`−1.72% → −4.94% → −8.56% → −0.32%`) and its disclosure caveat.
- **Title**: 五大产品品类分化：服务与 Mac 领跑，唯可穿戴承压 −3.56%
- **Core message**: 服务（+13.51%）与 Mac（+12.42%）领跑双位数增长，iPhone 守住 50.36% 基本盘，可穿戴为唯一负增长品类但 Q4 跌幅急收窄至 −0.32%。
- **Content**: 五大品类 FY2025（百万美元）：服务 109,158（26.23% / +12,989 / +13.51%）；Mac 33,708（8.10% / +3,724 / +12.42%）；iPad 28,023（6.73% / +1,329 / +4.98%）；iPhone 209,586（50.36%，上年 51.45% 降 1.09 pct / +8,403 / +4.18%）；可穿戴、家居及配件 35,686（8.58% / −1,319 / −3.56%）。可穿戴四季同比：Q1 −1.72% → Q2 −4.94% → Q3 −8.56%（探底）→ Q4 −0.32%（急收窄）；公开合并报表无单品拆解，列为战略追问。
- **Native-ready**: p06-category-growth=yes; p06-category-table=yes; p06-wearables-4q=yes

#### Slide 07 - 全球五大地区分部：欧美日及亚太其他全面稳增，承压聚焦大中华区

- **Audience move**: Prove geographically that contraction is strictly localized to Greater China rather than a pan-Asia-Pacific slowdown.
- **Relationships**: contrast (four expanding regions vs sole contracting Greater China; Japan +14.57% & Rest of APAC +9.91% vs Greater China −3.85%)
- **Rhythm**: dense
- **Composition**: Ceramic white `#F7F8FA`: left 52% presents the native horizontal YoY growth bar chart (`p07-region-growth`) with `point_colors` spotlighting Japan (`#1E40AF`) at the top, Rest of APAC/Europe/Americas in slate grays (`#64748B`/`#94A3B8`), and Greater China (`−3.85%`) on the negative side in sole warm copper (`#D9531E`); right 46% places the native five-region revenue & mix table (`p07-region-table`) above a sharp APAC internal contrast band and the warm-copper Morph anchor (`morph-china-alert`) leading into P08.
- **Title**: 全球五大地区分部：欧美日及亚太其他全面稳增，承压聚焦大中华区
- **Core message**: 全球五大地区中有四大区域稳健扩张，同属亚太的日本（+14.57%）与亚太其他（+9.91%）均高增，证实承压高度聚焦大中华区（−3.85%）。
- **Content**: 五大地区 FY2025（百万美元）：日本 28,703（6.90% / +3,651 / +14.57%）；亚太其他地区 33,696（8.10% / +3,038 / +9.91%）；欧洲 111,032（26.68% / +9,704 / +9.58%）；美洲 178,353（42.86% / +11,308 / +6.77%）；大中华区 64,377（15.47%，上年 17.12% 降 1.65 pct / −2,575 / −3.85%）。
- **Native-ready**: p07-region-growth=yes; p07-region-table=yes
- **Motion suggestion**: Morph Pair 3 source (`morph-china-alert` warm-copper drilldown banner in lower-right morphs into P08's top diagnostic axis).

#### Slide 08 - 大中华区八季走势：25Q4 跌至 $14,493M 刷新八季最低谷

- **Audience move**: Unpack the eight-quarter sequential erosion in Greater China while enforcing strict analytical discipline against speculative attribution.
- **Relationships**: order (eight-quarter sequence 24Q1–25Q4) + contrast (25Q3 low-base YoY rebound +4.4% vs continuous QoQ decline −13.6% / −4.0% / −5.7%)
- **Rhythm**: breathing
- **Composition**: Ceramic white `#F7F8FA`: Morph anchor settles cleanly beneath the title as the diagnostic focus strip; left 62% houses the native 8-quarter Greater China column chart (`p08-china-8q-trend`, `thousands: true`, `point_colors` keeping FY24 in pale silver `#B8C4D4`, FY25 Q1–Q3 in slate `#64748B`, and isolating the 25Q4 trough `$14,493M` in warm copper `#D9531E` with a quiet trough reference line); right 36% separates sequential-vs-YoY diagnosis (top) from an austere dark-accented Disclosure Boundary Ledger (bottom) forbidding unverified causal guesses.
- **Title**: 大中华区八季走势：25Q4 跌至 $14,493M 刷新八季最低谷
- **Core message**: 25Q3 虽借低基数录得同比 +4.4%，但自 25Q2 起已连续三季环比走低，25Q4 跌至 $14,493M 创八季新低；因缺乏「地区 × 品类」交叉口径，严格不做主观归因。
- **Content**: 连续八季净销售额（百万美元）：FY24 为 24Q1 20,819 → 24Q2 16,372 → 24Q3 14,728 → 24Q4 15,033；FY25 为 25Q1 18,513（同比 −11.1%）→ 25Q2 16,002（同比 −2.3%，环比 −13.6%）→ 25Q3 15,369（低基数同比 +4.4%，环比 −4.0%）→ 25Q4 14,493（同比 −3.6%，环比 −5.7%，刷新八季最低谷）。严格口径边界：同处亚太的日本（+14.57%）与亚太其他（+9.91%）均高增，但公开合并报表缺乏「地区 × 品类」交叉营收，绝不主观归因。
- **Native-ready**: p08-china-8q-trend=yes
- **Motion suggestion**: Morph Pair 3 target (`morph-china-alert` expands to crown the Greater China diagnostic section).

### Part 3: Profitability, Tax Calibration & Management Governance

#### Slide 09 - 毛利杠杆与费用双轨：服务拉升毛利率 +70 bps，R&D 加码而 SG&A 控费

- **Audience move**: Show how profitability expanded despite hardware margin dip through Services mix shift and disciplined SG&A leverage while investing proactively in R&D.
- **Relationships**: contrast (Services +11,264M / 77.6% vs Products +3,254M / 22.4% gross profit delta; R&D +28 bps investment vs SG&A −4 bps discipline)
- **Rhythm**: dense
- **Composition**: Balanced two-wing analytical studio on `#F7F8FA` divided by a crisp vertical hairline: left wing pairs a focused native gross-profit increment column chart (`p09-gross-profit-delta`, `thousands: true`, `point_colors` contrasting Products `#94A3B8` vs Services `#1E40AF`) with a compact margin-bridge strip (`产品 37.18%→36.77% [−41 bps]` vs `综合 46.21%→46.91% [+70 bps]`); right wing presents a native FY24 vs FY25 grouped column chart (`p09-opex-margin-rates`) across R&D (`8.02%→8.30%`), SG&A (`6.67%→6.63%`), Total OpEx (`14.70%→14.93%`), and Operating Margin (`31.51%→31.97%`) with Q4 run-rate annotations (`R&D 8.65%`, `SG&A 6.88%`).
- **Title**: 毛利杠杆与费用双轨：服务拉升毛利率 +70 bps，R&D 加码而 SG&A 控费
- **Core message**: 综合毛利率扩张 +70 bps 全部归功于服务权重提升（+164 bps），叠加 SG&A 费率下行 −4 bps，消化 R&D 主动加码后营业利润率仍提升 +46 bps 至 31.97%。
- **Content**: 毛利杠杆：产品毛利率 37.18% → 36.77%（−41 bps，毛利仅增 +3,254M / 占 22.4%）；服务权重 24.59% → 26.23%（+164 bps）叠加 75.41% 毛利率（毛利大增 +11,264M / 占 77.6%），推动综合毛利率 46.21% → 46.91%（+70 bps）。费用率双轨：R&D 34,550M（+10.14%），费率 8.02% → 8.30%（+28 bps，25Q4 达 8.65%）属主动技术加码；SG&A 27,601M（+5.76%），费率 6.67% → 6.63%（−4 bps，25Q4 6.88%）体现费用纪律；总营业费用率 14.70% → 14.93%（+23 bps），营业利润率 31.51% → 31.97%（+46 bps）。
- **Native-ready**: p09-gross-profit-delta=yes; p09-opex-margin-rates=yes

#### Slide 10 - 欧盟一次性税项校正：剔除 $10,246M 尖峰后可比净利增速 +7.72%

- **Audience move**: Prevent executive misreading of the headline +19.50% net income jump by isolating the FY24 Q4 EU State Aid spike and proving the +7.72% comparable rate mathematically.
- **Relationships**: contrast (7 normal quarters in 14.69%–16.40% band vs 24Q4 50.23% EU anomaly; reported +19.50% vs comparable +7.72% vs operating income +7.98%)
- **Rhythm**: dense
- **Composition**: Split light-and-dark precision layout: left 56% on `#F7F8FA` renders the native 8-quarter effective tax rate column chart (`p10-effective-tax-rate`) with a quiet highlight band over the 14.69%–16.40% normal corridor and `point_colors` keeping seven quarters in cool silver `#94A3B8` while firing sole warm copper `#D9531E` exclusively on `24Q4 50.23%` (annotated: 常规 4,628M / 15.63% + 欧盟 State Aid 10,246M / +34.60 pct); right 42% embeds an architectural dark titanium calculation chamber (`#111317`) housing the native stacked OMML formula block (`p10-comparable-ni-formula`) and three aligned verification counters (`报告 +19.50%` → `可比 +7.72%` ≈ `营业利润 +7.98%`).
- **Title**: 欧盟一次性税项校正：剔除 $10,246M 尖峰后可比净利增速 +7.72%
- **Core message**: 报告净利润 +19.50% 源于 FY24 Q4 欧盟 State Aid $10,246M 一次性税项压低上年基数，加回还原后真实可比净利增速 +7.72%，与营业利润 +7.98% 严密吻合。
- **Content**: 连续八季有效税率：24Q1 15.89%、24Q2 15.76%、24Q3 15.87%、24Q4 50.23%（所得税 14,874M / 税前利润 29,610M，含欧盟 State Aid 一次性税项 $10,246M 占 +34.60 pct，常规税项 4,628M 占 15.63%）、25Q1 14.69%、25Q2 15.46%、25Q3 16.40%、25Q4 16.27%（其余七季稳定在 14.69%–16.40% 窄带）。可比还原：FY24 报告净利 93,736M + 10,246M = FY24 可比基数 103,982M；FY25 净利润 112,010M 较可比基数净增 +8,028M，可比增速 +7.72%，与营业利润 +7.98% 高度一致。
- **Mathematical content**: g_{\text{Comparable NI}} = \frac{112{,}010 - (93{,}736 + 10{,}246)}{93{,}736 + 10{,}246} = \frac{8{,}028}{103{,}982} = +7.72\%
- **Native-ready**: p10-effective-tax-rate=yes

#### Slide 11 - 管理层三大战略追问：须补充内部口径方能收口的核心议题

- **Audience move**: Turn disclosure boundaries into three concrete, interactive boardroom diagnostic questions without fabricating internal owners or deadlines.
- **Relationships**: membership (three parallel unresolved management inquiries linked to disclosed financial anomalies)
- **Rhythm**: breathing
- **Composition**: Three equal architectural inquiry columns on `#F7F8FA` above a full-width governance discipline footer strip: each column pairs an upper interactive trigger header card (`p11-lens-trigger-1/2/3`, displaying the disclosed fact summary, color-coded thin top bar — copper `#D9531E` for China & Wearables risks, cobalt `#1E40AF` for Services concentration — and an explicit click cue) with a lower reveal lens panel (`p11-lens-detail-1/2/3`) triggered natively on click to expose the exact missing internal metric and boardroom question; bottom bar explicitly preserves owner & due-date blanks for live board assignment.
- **Title**: 管理层三大战略追问：须补充内部口径方能收口的核心议题
- **Core message**: 公开合并报表已精准圈定三大战略焦点，须补充三项内部细分口径方能完成归因收口与资源决策。
- **Content**: ① 大中华区 · 区域 vs 产品：连跌三季且 25Q4 创八季新低（14,493M），而日本 +14.57%、亚太其他 +9.91% → 缺失口径：「地区 × 品类」交叉营收；② 可穿戴 · 周期 vs 见顶：唯一负增长品类（−3.56%），Q3 探底 −8.56% 后 Q4 急收窄至 −0.32% → 缺失口径：可穿戴内部单品销量与出货口径；③ 服务引擎 · 高集中度敞口：以 26.23% 收入扛起 77.6% 毛利增量与 42.17% 总毛利，产品毛利率同步 −41 bps → 缺失口径：服务收入细分构成拆分（订阅 / 授权 / 应用商店等监管与续费敞口）。治理纪律：公开财报不含内部责任人与到期日，严格留白待董事会现场指派。
- **Motion suggestion**: Three native `onClick` interactive trigger lenses (`p11-lens-trigger-1 -> p11-lens-detail-1`, `p11-lens-trigger-2 -> p11-lens-detail-2`, `p11-lens-trigger-3 -> p11-lens-detail-3`) allowing presenters to unfold each missing internal metric live in PowerPoint.

#### Slide 12 - FY2025 经营复盘三项裁决与 Apple Newsroom 官方财报原件

- **Audience move**: Close the loop with three binding executive verdicts and immediate one-click audit access to all four official Apple Newsroom PDF filings.
- **Relationships**: membership (three executive verdicts + four official quarterly filing documents)
- **Rhythm**: anchor
- **Composition**: Bookend Space Black Titanium dark canvas (`#111317`) mirroring P01's architectural precision: left 56% stacks three crisp numbered verdict tiers (`01` / `02` / `03`) with oversized muted-cobalt/copper numerals and high-contrast white/silver typography; right 40% forms a precision Official Filing Vault containing four full-card clickable `<a href>` graphite metal tiles (`#1B1F26`, subtle cobalt hover-cue border) linking directly to Apple Newsroom's FY25 Q1–Q4 PDF statements, anchored by a strict audit-provenance footer.
- **Title**: FY2025 经营复盘三项裁决与官方财报原件
- **Core message**: 总量健康稳健、盈利口径须锚定 +7.72% 可比净利、风险高度聚焦两处；全部数据零残差可溯源至四份 Apple Newsroom 官方 PDF。
- **Content**: 三项裁决：① 总量健康稳健（+$25,126M / +6.43%，总额 $416,161M，四季全正且下半财年占 62.9% 增量）；② 结构与口径校准（综合毛利率 46.91% 靠服务权重拉动 77.6% 毛利增量，内外统一锚定剔税可比净利 +7.72%）；③ 风险高度聚焦（仅大中华区 −3.85% 与可穿戴 −3.56% 两处收缩，待内部口径定点突破）。四份 Apple Newsroom 官方未经审计合并财务报表 PDF 原件（FY25 Q1 截止 2024-12-28、Q2 截止 2025-03-29、Q3 截止 2025-06-28、Q4 截止 2025-09-27）。
- **Hyperlinks**:
  - `FY25 Q1 官方财报 PDF` -> `https://www.apple.com/newsroom/pdfs/fy2025-q1/FY25_Q1_Consolidated_Financial_Statements.pdf`
  - `FY25 Q2 官方财报 PDF` -> `https://www.apple.com/newsroom/pdfs/fy2025-q2/FY25_Q2_Consolidated_Financial_Statements.pdf`
  - `FY25 Q3 官方财报 PDF` -> `https://www.apple.com/newsroom/pdfs/fy2025-q3/FY25_Q3_Consolidated_Financial_Statements.pdf`
  - `FY25 Q4 官方财报 PDF` -> `https://www.apple.com/newsroom/pdfs/fy2025-q4/FY25_Q4_Consolidated_Financial_Statements.pdf`

## X. Speaker Notes Plan (Reference)

- Write 12 concise, executive-register Simplified Chinese speaker scripts in `notes/total.md` (`# Slide 1` .. `# Slide 12`, separated by `---`).
- Lead every slide's script with the core business verdict, weave exact figures naturally without mechanically reading every table cell aloud, explain the structural "why" behind each chart, and close each page with a smooth spoken transition into the next slide (including interactive click prompts on P11).

## Forbidden

- No images or photographic assets (user)
- No unmotivated green-yellow-red traffic-light palette soup or warm parchment backgrounds (user)
- No internal worksheet filenames leaked in slide footers or body copy (user)
- No speculative root-cause attribution beyond disclosed consolidated financial statements, and no fabricated internal owners or due dates on management questions (user)
