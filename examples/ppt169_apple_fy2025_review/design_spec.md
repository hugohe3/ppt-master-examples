<!-- ppt-master-schema: design-spec/v1 -->
# 335_neon_apple_fy2025_review_20270102 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 335_neon_apple_fy2025_review_20270102 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | Board of directors, executive leadership, institutional investors, and financial analysts reviewing Apple Inc. FY2025 performance |
| Communication Intent | Report & account with executive clarity: audit full-year zero-residual performance, expose Services as the structural growth and gross-margin engine, normalize the FY24 Q4 EU State Aid tax distortion, and isolate the three unresolved internal governance questions |
| Desired Audience Outcome | Align around verified FY2025 totals ($416,161M, +6.43%), adopt comparable net income growth (+7.72%) as the internal/external communication anchor, recognize Services' 51.7% revenue-increment and 77.6% gross-profit-increment leverage, and assign owners to the three missing internal-metric inquiries |
| Core Message / Ask / Action | Apple FY2025 net sales rose +6.43% to $416,161M with Services driving over half (51.7%) of revenue growth and 77.6% of gross profit growth; comparable net income rose +7.72% after normalizing the $10,246M EU tax charge, while risk concentrates strictly in Greater China (−3.85%) and Wearables (−3.56%). |
| Delivery Context | Presenter-led executive board briefing paired with an archival audit leave-behind pack containing clickable official Apple Newsroom PDF source links |
| Artifact Afterlife | Board review, institutional audit reference, and executive follow-up assignment |
| Content Divergence | stay close |
| Reading Mode | balanced |
| Image Usage | none |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user requirement |
| Custom Animations | enabled — explicit user requirement |
| Narration Audio | disabled — default |
| Required Coverage | Zero-residual FY2025 Q1–Q4 financial reconciliation strictly from Apple Newsroom unaudited statements; Services 51.7% revenue increment & 77.6% gross-profit increment leverage; FY24 Q4 $10,246M EU State Aid tax normalization (+7.72% comparable net income growth via native OMML formula); strict reporting boundaries on Greater China (−3.85%) and Wearables (−3.56%); P11 three native onClick strategic lenses; P12 four clickable official Apple Newsroom PDF links |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style (Reference)
- **Mode**: pyramid
- **Visual style**: custom
- **Visual Style References**: swiss-minimal, data-journalism, editorial
- **Visual Style Behavior**: Executive Swiss financial ledger fused with institutional data journalism. Opens on a deep charcoal-navy cover (`#0F1722`) and transitions to warm alabaster paper (`#FAF9F6`) across body pages before closing with a charcoal-and-paper editorial bookend. Rely on ultra-crisp 1 px hairlines, mathematical grid alignment, generous whitespace, and clear typographic hierarchy (editorial serif headlines + neo-grotesque prose + tabular monospace figures) instead of stacked bordered or rounded card containers. Reserve Emerald-Teal strictly for the Services engine and positive growth signals, and Crimson-Vermilion strictly for the two contractions (Greater China −3.85%, Wearables −3.56%) and the 24Q4 EU one-time tax spike (50.23%).

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF9F6 | Primary warm paper canvas for analytical ledger slides |
| Secondary background | #F1EFE9 | Subtle ledger stone tint for quiet summary strips and total rows |
| Primary | #16263A | Executive slate-navy for table headers, primary series bars, and structural rules |
| Accent | #0A7A68 | Emerald-Teal strictly for Services engine and positive structural highlights |
| Secondary accent | #BF2A2E | Crimson-Vermilion strictly for Greater China, Wearables contractions, and 24Q4 EU tax spike |
| Body text | #1A222E | High-contrast ink charcoal for primary text and tabular numerals |
| Secondary text | #5A6577 | Muted slate graphite for captions, axis labels, and official audit footers |
| Divider | #D8D4CA | Precision warm hairline rules separating ledger zones |

### Supporting Palette (Reference)
| Role | HEX | Purpose |
| --- | --- | --- |
| Cover dark ground | #0F1722 | Deep charcoal-navy ground for P01 executive cover and P12 verdict bookend |
| Cover elevated surface | #162232 | Secondary charcoal ledger panel on dark surfaces |
| Dark-surface emerald | #16C2A3 | Luminous emerald-teal accent on `#0F1722` dark surfaces |
| Dark-surface muted text | #9AA8BC | Secondary metadata and footers on dark surfaces |
| Dark-surface hairline | #263549 | Precision structural dividers on dark surfaces |
| Prior-year comparison gray | #94A3B8 | Receding cool slate for FY2024 baseline chart series |
| Soft emerald wash | #EAF5F2 | Restraint highlight wash for Services table rows and positive normal-range bands |
| Soft crimson wash | #FBEFEF | Restraint alert wash for Greater China / Wearables table rows and anomaly notes |

### AI Image Strategy (Reference)
- **Image Rendering**: none (pure native vector, charts, tables, and math; zero raster or AI imagery)

## IV. Typography System

- **Title stack**: 'Source Serif 4', 'Noto Serif SC'
- **Body stack**: 'Inter', 'Noto Sans SC'
- **Data stack**: 'IBM Plex Mono', 'Noto Sans SC'

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 18 |
| Title | 34 |
| Subtitle | 18 |
| Annotation | 13 |
| Data | 28 |
| Display | 42 |

## V. Layout Principles

- **Layout (binding)**: Maintain Swiss financial ledger clarity with hairline horizontal/vertical rules, generous negative space, and crisp grid alignment; avoid heavy full-bordered rounded card stacks.
- **Layout (binding)**: Every body slide footer cites official Apple Newsroom unaudited financial statements (`来源：Apple Newsroom FY2025 Q1–Q4 未经审计合并财务报表（截止 2025-09-27）`) without leaking any internal workbook filenames.
- **Layout (binding)**: Slide 11 uses three distinct clickable header trigger groups controlling three corresponding detail lens panels via native PowerPoint `onClick` (`trigger_shape`) animations.

### Spatial Architecture (Reference)
- Outer margins `60 px` left/right, top running header band `y=36..126` with monospace section tag, editorial serif takeaway headline, concise quantitative subtitle, and a single crisp `1.5 px` slate rule at `y=134`; bottom audit footer baseline at `y=684` with subtle hairline at `y=660`.
- Vary macro compositions across consecutive slides: asymmetric split ledgers (`B401`), reversed chart/table polarity between P06 and P07, full-width panoramic chart (`B050`) on P08, three-column equal strategic lenses (`B051`) on P11, and dark-paper executive bookends on P01 and P12.

## VI. Icon Usage Specification (Reference)

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5
- **Brand marks**: `simple-icons` (`apple`) used strictly on P01 cover and P12 closing audit anchor.

| Icon Path | Meaning |
| --- | --- |
| icons/apple.svg | Official Apple brand mark for cover and closing anchor |
| icons/shield-check.svg | Audit reconciliation and governance boundary cue |
| icons/external-link.svg | Clickable external Apple Newsroom PDF link indicator |
| icons/trending-up.svg | Services and positive expansion signal |
| icons/trending-down.svg | Contraction risk and downward trajectory signal |
| icons/file-text.svg | Official unaudited financial statement PDF badge |
| icons/flask.svg | R&D active investment indicator |
| icons/scale.svg | SG&A expense discipline and balance indicator |
| icons/alert-triangle.svg | EU State Aid one-time tax distortion and risk callout |
| icons/click.svg | Interactive click-to-reveal diagnostic lens affordance |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 02 | table | table/metric_table | Full-year nine-metric financial scorecard (FY2025 vs FY2024) |
| Slide 03 | chart | chart/waterfall_chart | Zero-residual annual net sales bridge (391,035 → +12,137 → +12,989 → 416,161) |
| Slide 04 | chart | chart/grouped_bar_chart | Four-quarter FY2024 vs FY2025 net sales comparison with H2 highlight band |
| Slide 05 | chart | chart/line_chart | Services eight-quarter net sales trajectory (24Q1–25Q4) with FY25 band and 25Q4 callout |
| Slide 06 | chart | chart/horizontal_bar_chart | Five product categories FY2025 YoY growth ranking (+13.51% to −3.56%) |
| Slide 07 | chart | chart/horizontal_bar_chart | Five geographic segments FY2025 YoY growth ranking (+14.57% to −3.85%) |
| Slide 08 | chart | chart/line_chart | Greater China eight-quarter net sales trajectory (24Q1–25Q4) with trough callout |
| Slide 09 | chart | chart/grouped_bar_chart | Five core margin & OpEx ratio comparisons (FY2024 vs FY2025) |
| Slide 10 | chart | chart/column_chart | Eight-quarter effective tax rate with 14.69%–16.40% normal corridor and 24Q4 50.23% spike callout |

## VIII. Image Resource List

None planned.

## IX. Content Outline

### Part 1: Executive Framing & Full-Year Synthesis

#### Slide 01 - Cover: Apple Inc. FY2025 经营复盘：增长的一半来自服务

- **Audience move**: Establish institutional authority and immediately anchor the three defining numbers ($416,161M total sales, 51.7% Services increment share, +7.72% comparable net income growth).
- **Relationships**: contrast (Services +12,989M surpassing all Hardware +12,137M) and membership (3 headline executive KPIs anchoring the fiscal year).
- **Rhythm**: anchor
- **Composition**: Deep charcoal-navy (`#0F1722`) asymmetric Swiss editorial cover (photo-window silhouettes `C063`/`B527`/`B506`/`studio:414` declined due to `Image Usage: none`). Left 66% holds the Apple brand mark, luminous emerald vertical datum bar, monumental serif title, emerald thesis subtitle, and concise audit scope lead; right 34% elevated ledger panel (`#162232`) displays monumental `FY25` display typography over a clean audit reconciliation metadata table; bottom full-width 3-column hairline KPI strip anchors `$416,161M`, `51.7%`, and `+7.72%`.
- **Cover impact**: Lead with the thesis "增长的一半来自服务" backed by zero-residual Q1–Q4 audit metrics right on the cover.
- **Title**: Apple Inc. FY2025 经营复盘
- **Core message**: 增长的一半来自服务 — 全年净销售额 $416,161M（+6.43%），服务独揽 51.7% 净增量，剔税可比净利 +7.72%。
- **Content**:
  - 副标题：增长的一半来自服务
  - 导语：基于 Apple Newsroom 公开 Q1–Q4 未经审计合并财务报表的零残差复盘：透视服务结构杠杆、欧盟一次性税项还原与管理层三大未收口战略追问
  - 右侧审计核平基准：财年截止 2025-09-27；比较基准 FY2024 上年同期（无内部计划值）；单位 百万美元（EPS 为美元）；核平状态 逐季加总零残差
  - 底部三核心 KPI：全年净销售额 `$416,161M`（同比 +6.43%，净增 +25,126M）；服务增量占比 `51.7%`（服务 +12,989M 压过全部硬件之和 +12,137M）；剔税可比净利增速 `+7.72%`（还原 FY24 Q4 欧盟 $10,246M 税项）
- **Motion suggestion**: Subtle entrance of left title bar, right audit dossier, and bottom KPI strip; persistent emerald datum line anchors visual continuity into Slide 02.

#### Slide 02 - 全年核心记分卡：九项核心财务指标全面改善

- **Audience move**: Deliver complete audited P&L truth upfront while focusing executive attention on four decisive conclusions.
- **Relationships**: membership (9 P&L line items across FY25/FY24/YoY/YoY%) paired with contrast (Services +13.51% vs Products +4.12%; reported net income +19.50% vs comparable +7.72%).
- **Rhythm**: dense
- **Composition**: Left 63% native borderless Swiss accounting table (`table/metric_table`) with deep slate header, subtle emerald wash highlighting the Services line, bold total and operating-income anchors, and right-aligned tabular numerals; right 37% vertical hairline-ruled thesis column presenting the four numbered executive insights (`01`–`04`) with crisp 3 px left color ticks (Emerald for `01`–`02`, Slate for `03`, Crimson for `04`).
- **Title**: 全年九项核心财务指标全面改善，服务与盈利质量领跑营收
- **Core message**: 净销售额突破 4,161.61 亿美元（+6.43%）；报告净利受上年税项基数放大，剔税可比增速对齐营业利润。
- **Native-ready**: p02-scorecard-table=yes
- **Content**:
  - 原生九项财务指标表（百万美元，EPS 美元）：净销售额合计 416,161 / 391,035 / +25,126 / +6.43%；产品净销售额 307,003 / 294,866 / +12,137 / +4.12%；服务净销售额 109,158 / 96,169 / +12,989 / +13.51%；毛利 195,201 / 180,683 / +14,518 / +8.04%；研发费用（R&D）34,550 / 31,370 / +3,180 / +10.14%；销售及管理费用（SG&A）27,601 / 26,097 / +1,504 / +5.76%；营业利润 133,050 / 123,216 / +9,834 / +7.98%；净利润（报告口径）112,010 / 93,736 / +18,274 / +19.50%；稀释每股收益（美元）7.46 / 6.08 / +1.38 / +22.70%。
  - 四大头条洞察：01 服务扛起过半增量（+12,989M / 51.7%，压过全部硬件 +12,137M / 48.3%）；02 毛利率扩张全凭服务权重（综合 46.91% / +70 bps，产品回落 −41 bps）；03 可比净利润增速 +7.72%（还原 FY24 Q4 欧盟 $10,246M 税项，对齐营业利润 +7.98%）；04 两处高度聚焦的收缩风险（大中华区 −3.85%、可穿戴 −3.56%）。

### Part 2: Growth Decomposition & Services Engine

#### Slide 03 - 年度收入桥接：服务以 26.23% 基盘扛起 51.7% 增量

- **Audience move**: Prove mathematically with zero residual that Services (+12,989M) single-handedly outpaced all hardware combined (+12,137M).
- **Relationships**: order (FY24 baseline 391,035 → Products +12,137 → Services +12,989 → FY25 total 416,161) and contrast (Services 51.7% vs Hardware 48.3% share of growth).
- **Rhythm**: breathing
- **Composition**: Adapted from study `B401` (`chart-reading`): left 60% native waterfall bridge chart (`chart/waterfall_chart`) tracing the exact 4-step zero-residual bridge from `391,035` to `416,161` with generous quiet margins; right 40% hairline-separated growth-split ledger featuring a crisp horizontal proportional split bar (`51.7% 服务` Emerald vs `48.3% 产品` Slate), two oversized tabular increment figures (`+12,989M` and `+12,137M`), and a bottom zero-residual reconciliation stamp (`12,137 + 12,989 = 25,126 · 残差 = 0`).
- **Title**: 服务以 26.23% 收入基盘扛起 51.7% 全年净增量
- **Core message**: FY2024 至 FY2025 净销售额零残差瀑布桥接：产品与服务逐季加总完全闭合，服务增量首次反超全部硬件之和。
- **Native-ready**: p03-revenue-bridge-chart=yes
- **Content**:
  - 原生瀑布桥接（百万美元）：FY24 净销售额 391,035 → 产品净增量 +12,137（48.3% 增量占比，占总收 73.77%，全年 307,003M，同比 +4.12%）→ 服务净增量 +12,989（51.7% 增量占比，占总收 26.23%，全年 109,158M，同比 +13.51%）→ FY25 净销售额 416,161。
  - 零残差核平校验：`12,137 + 12,989 = 25,126` 百万美元，`391,035 + 25,126 = 416,161`（残差 = 0）。

#### Slide 04 - 季度增长节奏：下半财年提速贡献 62.9% 增量

- **Audience move**: Show that FY2025 expansion accelerated through the second half while maintaining textbook holiday-quarter seasonality.
- **Relationships**: order (Q1→Q2→Q3→Q4 sequential progression) and contrast (FY24 vs FY25 per quarter; H2 Q3+Q4 62.9% vs H1 37.1%).
- **Rhythm**: dense
- **Composition**: Left 58% native grouped column chart (`chart/grouped_bar_chart`, FY24 receding slate vs FY25 deep navy) enhanced with a subtle data-coordinate `highlight_band` spanning Q3–Q4 (`下半财年提速区间`) and a data-coordinate `callout` pointing to Q3 (`+9.63% 全年增速峰值`); right 42% native quarterly YoY delta table (`table/record_table`, Q3 row accented in soft emerald wash) stacked cleanly above two hairline-separated KPI metrics (`62.9%` 下半财年增量占比, `29.87%` Q1 假日季营收占比).
- **Title**: 四季营收全面正增长，下半财年提速贡献 62.9% 全年增量
- **Core message**: Q3 同比 +9.63% 创全年增速峰值；Q1 假日季占全年 29.87%，季节结构与上年 30.58% 高度一致。
- **Native-ready**: p04-quarterly-sales-chart=yes; p04-quarterly-delta-table=yes
- **Content**:
  - 四季度净销售额（百万美元）：Q1（假日季）FY24 119,575 / FY25 124,300 / +4,725 / +3.95%；Q2 90,753 / 95,359 / +4,606 / +5.08%；Q3 85,777 / 94,036 / +8,259 / +9.63%（全年峰值）；Q4 94,930 / 102,466 / +7,536 / +7.94%。
  - 关键洞察：四季同比全部为正；下半财年（Q3+Q4）合计净增 +15,795M，占全年增量 62.9%；FY25 Q1 假日季占全年 29.87%（对比 FY24 30.58%，仅差 −0.71 pct，季节结构稳定）。

#### Slide 05 - 服务引擎：唯一八季连增、独揽 77.6% 毛利增量

- **Audience move**: Demonstrate why Services is Apple's decisive economic flywheel — uninterrupted eight-quarter acceleration coupled with a 38.6 pct gross margin chasm.
- **Relationships**: order (24Q1→25Q4 eight-quarter monotonic rise), contrast (Services 75.41% vs Products 36.77% gross margin), and link (26.23% revenue base → 51.7% revenue increment → 77.6% gross-profit increment).
- **Rhythm**: dense
- **Composition**: Adapted from study `B401` (`chart-reading`): left 56% native 8-quarter Services revenue line chart (`chart/line_chart`) in Emerald-Teal with a subtle data-coordinate `highlight_band` spanning `25Q1–25Q4` (`FY25 连续四季双位数扩张`), a dashed `reference_line` at `25,000M` quarterly milestone, and a data-coordinate `callout` on `25Q4 28,750M (+15.1%)`, plus a quiet bottom FY25 YoY pace ticker; right 44% two-zone analytical column: top = visual 38.6 pct Margin Chasm horizontal comparison bars (`75.41%` vs `36.77%` with crisp bracket callout `+38.6 pct 剪刀差`); bottom = 3-row hairline Structural Leverage Ladder (`26.23%` → `51.7%` → `77.6%`).
- **Title**: 服务连续八季正增长，75.41% 毛利率拉出 38.6 pct 剪刀差
- **Core message**: 单季收入由 24Q1 的 23,117M 攀升至 25Q4 的 28,750M（+15.1%），独揽全公司 77.6% 毛利增量与 42.17% 总毛利。
- **Native-ready**: p05-services-8q-chart=yes
- **Content**:
  - 服务连续八季净销售额（百万美元）：24Q1 23,117 → 24Q2 23,867 → 24Q3 24,213 → 24Q4 24,972 → 25Q1 26,340（+13.9%）→ 25Q2 26,645（+11.6%）→ 25Q3 27,423（+13.3%）→ 25Q4 28,750（+15.1%）。
  - 毛利率鸿沟（38.6 pct 剪刀差）：服务全年毛利 82,314M，毛利率 75.41%（各季稳居 ~75% 附近，25Q4 为 75.3%）；产品全年毛利 112,887M，毛利率 36.77%（各季 35%–39%，25Q4 为 36.2%）。
  - 结构杠杆传导：26.23% 总营收基盘（上年 24.59%，+164 bps）→ 51.7% 净营收增量占比（+12,989M / +25,126M）→ 77.6% 毛利增量占比（+11,264M / +14,518M，占全公司总毛利 42.17%）。
- **Motion suggestion**: Shared emerald indicator bar and right-axis structure establish continuity with Slide 09's gross-margin decomposition.

### Part 3: Category & Geographic Structural Divergence

#### Slide 06 - 五大产品品类分化：服务与 Mac 领跑，仅可穿戴收缩

- **Audience move**: Expose category-level divergence and spotlight Wearables as the sole contracting hardware line whose Q4 decline sharply narrowed.
- **Relationships**: contrast (4 expanding categories led by Services +13.51% and Mac +12.42% vs Wearables −3.56%) and order (Wearables Q1→Q4 trajectory).
- **Rhythm**: dense
- **Composition**: Left 46% native horizontal diverging YoY growth chart (`chart/horizontal_bar_chart`, sorted descending `+13.51%` down to `−3.56%`, Emerald for Services, Deep Slate for Mac/iPad/iPhone, Crimson strictly for Wearables) over a quiet hairline note on iPhone's gentle weight moderation (`51.45% → 50.36%`); right 54% native category scale table (`table/metric_table`) stacked above a hairline-ruled 4-quarter Wearables trajectory strip (`Q1 −1.72% → Q2 −4.94% → Q3 −8.56% 探底 → Q4 −0.32% 急收窄`) with explicit reporting-boundary footnote.
- **Title**: 五大品类分化：服务与 Mac 双位数领跑，仅可穿戴收缩
- **Core message**: iPhone 占总营收温和降至 50.36%（−1.09 pct）；可穿戴 Q3 探底 −8.56% 后 Q4 急收窄至 −0.32%。
- **Native-ready**: p06-category-growth-chart=yes; p06-category-scale-table=yes
- **Content**:
  - 五大品类 FY2025 表现（百万美元）：服务 109,158（26.23%，+12,989，+13.51%）；Mac 33,708（8.10%，+3,724，+12.42%）；iPad 28,023（6.73%，+1,329，+4.98%）；iPhone 209,586（50.36%，上年 51.45%，−1.09 pct，+8,403，+4.18%）；可穿戴、家居及配件 35,686（8.58%，−1,319，−3.56%）。
  - 可穿戴四季同比走势：Q1 −1.72% → Q2 −4.94% → Q3 −8.56%（探底）→ Q4 −0.32%（急收窄）。口径边界：公开合并报表无单品拆解，列为管理层第二顺位战略追问。

#### Slide 07 - 全球五大地区分部：四大区域高增，压力高度收敛于大中华区

- **Audience move**: Prove that regional softness is strictly isolated to Greater China (−3.85%) while Japan (+14.57%) and Rest of Asia Pacific (+9.91%) lead global expansion.
- **Relationships**: contrast (Japan +14.57% / RoAPAC +9.91% / Europe +9.58% / Americas +6.77% vs Greater China −3.85%).
- **Rhythm**: dense
- **Composition**: Horizontally flipped polarity from Slide 06 to refresh reading rhythm: top-left 49% native regional scale table (`table/metric_table`, Americas through Japan, Greater China tinted soft crimson, Japan accented emerald), top-right 51% native horizontal diverging YoY growth chart (`chart/horizontal_bar_chart`, sorted descending `+14.57%` to `−3.85%`); bottom full-width 3-column hairline-ruled commentary strip synthesizing Americas+Europe scale (69.54%), APAC divergence proof, and Greater China's −1.65 pct share shift.
- **Title**: 四大区域全面高增，增长压力高度收敛于大中华区
- **Core message**: 日本（+14.57%）领跑全球，亚太其他（+9.91%）与欧洲（+9.58%）近双位数增长，唯大中华区同比 −3.85%。
- **Native-ready**: p07-region-scale-table=yes; p07-region-growth-chart=yes
- **Content**:
  - 全球五大地区分部 FY2025（百万美元）：美洲 178,353（42.86%，+11,308，+6.77%）；欧洲 111,032（26.68%，+9,704，+9.58%）；大中华区 64,377（15.47%，上年 17.12%，−1.65 pct，−2,575，−3.85%）；亚太其他地区 33,696（8.10%，+3,038，+9.91%）；日本 28,703（6.90%，+3,651，+14.57%）。
  - 三栏洞察：美洲与欧洲合计占总营收 69.54% 贡献主力增量（+21,012M）；同处亚太的日本（+14.57%）与亚太其他（+9.91%）高增证明承压非亚太共性；大中华区权重由 17.12% 回落至 15.47%（−1.65 pct）。
- **Motion suggestion**: Crimson Greater China highlight anchor bridges smoothly into Slide 08's Greater China 8-quarter deep dive via Morph.

#### Slide 08 - 大中华区八季深潜：25Q4 跌至 14,493M 刷新八季低谷

- **Audience move**: Examine the sequential erosion in Greater China across eight quarters while enforcing strict analytical discipline against unverified product attribution.
- **Relationships**: order (24Q1→25Q4 eight-quarter sequential trajectory) and contrast (Greater China decline vs Japan/RoAPAC expansion).
- **Rhythm**: breathing
- **Composition**: Adapted from study `B050` (`chart-detail`), breaking the two-column cadence completely with a panoramic full-width (`1160 px`) native 8-quarter line chart (`chart/line_chart`) across the upper stage, featuring a soft crimson data-coordinate `highlight_band` spanning `25Q1–25Q4` (`FY25 承压周期`), a subtle dashed `reference_line` at `16,738M` (`FY24 季均水平`), and a crisp crimson `callout` anchored to `25Q4 14,493M（刷新八季最低谷）`; lower band organizes three hairline-separated analytical columns (FY25 YoY/QoQ ledger | APAC contrast evidence | Strict disclosure boundary).
- **Title**: 大中华区 25Q4 跌至 14,493M 刷新八季低谷，严守口径边界
- **Core message**: FY25 仅 Q3 借上年低基数录得同比 +4.4%，其余三季同比为负且连续三季环比下行；公开财报无「地区 × 品类」交叉口径，绝不主观归因。
- **Native-ready**: p08-china-8q-chart=yes
- **Content**:
  - 大中华区连续八季净销售额（百万美元）：24Q1 20,819 → 24Q2 16,372 → 24Q3 14,728 → 24Q4 15,033 → 25Q1 18,513（同比 −11.1%）→ 25Q2 16,002（同比 −2.3%，环比 −13.6%）→ 25Q3 15,369（低基数同比 +4.4%，环比 −4.0%）→ 25Q4 14,493（同比 −3.6%，环比 −5.7%，刷新八季最低谷）。
  - 三栏剖析：FY25 逐季同比与环比轨迹；亚太对照证实压力高度聚焦大中华区（日本 +14.57%、亚太其他 +9.91%）；严格口径边界（公开财报缺乏「地区 × 品类」交叉营收，绝不主观归因，留作管理层第一顺位追问）。

### Part 4: Profitability Mechanics & Tax Normalization

#### Slide 09 - 毛利杠杆与费用纪律：服务权重推升综合毛利率至 46.91%

- **Audience move**: Clarify the mechanics of margin expansion (+70 bps gross, +46 bps operating) despite hardware margin softness (−41 bps) and intentional R&D acceleration (+28 bps).
- **Relationships**: contrast (FY24 vs FY25 across 5 margin/OpEx ratios; R&D +28 bps investment vs SG&A −4 bps discipline) and link (Services weight +164 bps → gross margin +70 bps → operating margin +46 bps).
- **Rhythm**: dense
- **Composition**: Adapted from study `B401` (`chart-reading`): left 53% native grouped column chart (`chart/grouped_bar_chart`, 5 core ratios FY24 vs FY25 with crisp spacing and zero label collision, plus a clean `callout` on `综合毛利率 +70 bps`); right 47% two hairline-separated architectural blocks: top = Proportional Gross Profit Increment Bar (`+11,264M / 77.6% 服务` Emerald vs `+3,254M / 22.4% 产品` Slate) with 2 concise mechanism notes; bottom = OpEx Dual-Track breakdown (`R&D 8.30% / +28 bps` vs `SG&A 6.63% / −4 bps`) closing on a subtle emerald summary strip (`营业利润率 31.97%，+46 bps`).
- **Title**: 服务权重拉动综合毛利率升至 46.91%，研发加码与 SG&A 节制并行
- **Core message**: 毛利率扩张 +70 bps 抵消总营业费用率 +23 bps，推动全年营业利润率升至 31.97%（+46 bps）。
- **Native-ready**: p09-margins-opex-chart=yes
- **Content**:
  - 五项核心比率（FY24 vs FY25）：综合毛利率 46.21% → 46.91%（+70 bps）；产品毛利率 37.18% → 36.77%（−41 bps）；营业利润率 31.51% → 31.97%（+46 bps）；研发费率 8.02% → 8.30%（+28 bps，25Q4 达 8.65%）；SG&A 费率 6.67% → 6.63%（−4 bps，25Q4 为 6.88%）。
  - 毛利增量拆解：全年毛利增量 +14,518M，其中服务贡献 +11,264M（77.6%），产品仅增 +3,254M（22.4%）；服务权重由 24.59% 升至 26.23%（+164 bps）。
  - 费用率双轨：研发费用 34,550M（+10.14%）属主动技术加码；SG&A 27,601M（+5.76%）严守费用纪律；总营业费用率 14.70% → 14.93%（+23 bps）。

#### Slide 10 - 欧盟一次性税项还原：剔税可比净利增速 +7.72%

- **Audience move**: Prevent executive misinterpretation of reported +19.50% net income growth by visually isolating the 24Q4 50.23% EU tax anomaly and proving the +7.72% comparable rate via exact accounting reconciliation and native math.
- **Relationships**: contrast (24Q4 50.23% spike vs 7 normal quarters 14.69%–16.40%) and link (add-back of $10,246M → FY24 comparable base 103,982M → +7.72% aligned with +7.98% operating income).
- **Rhythm**: dense
- **Composition**: Adapted from study `B401` (`chart-reading`): left 53% native 8-quarter Effective Tax Rate column chart (`chart/column_chart`) with Crimson strictly on `24Q4* 50.23%`, a subtle data-coordinate `highlight_band` spanning `14.69%–16.40%` (`其余七季常态税率带`), a dashed `reference_line` at `15.63%` (`24Q4 常规税率基准`), and a sharp crimson `callout` pointing to `24Q4*` (`欧盟 State Aid +$10,246M / +34.60 pct`), plus a concise bottom decomposition strip; right 47% 4-step Swiss accounting reconciliation ledger stacked above a prominent native Office Math (OMML) fraction equation box and alignment verdict (`+7.72% ≈ 营业利润 +7.98%`).
- **Title**: 剔除 FY24 Q4 欧盟 10,246M 税项，可比净利增速为 +7.72%
- **Core message**: 报告净利 +19.50% 受 24Q4 有效税率 50.23% 尖峰基数失真影响；还原后真实可比增速 +7.72%，与营业利润 +7.98% 严密吻合。
- **Native-ready**: p10-tax-rate-8q-chart=yes
- **Mathematical content**: \frac{112{,}010 - 103{,}982}{103{,}982} = +7.72\%
- **Content**:
  - 连续八季有效税率：24Q1 15.89%、24Q2 15.76%、24Q3 15.87%、24Q4* 50.23%、25Q1 14.69%、25Q2 15.46%、25Q3 16.40%、25Q4 16.27%（七季常态带 14.69%–16.40%）。
  - 24Q4* 尖峰拆解：所得税 14,874M / 税前利润 29,610M = 50.23%；常规税项 4,628M（15.63%）+ 欧盟 State Aid 一次性税项 $10,246M（+34.60 pct）。
  - 可比净利润四步核平账簿（百万美元）：FY2024 报告净利润 93,736 → 加回欧盟 State Aid 一次性税项 +10,246 → FY2024 可比基数净利润 103,982 → FY2025 报告净利润 112,010 → 可比口径真实净增 +8,028；原生公式 `(112,010 − 103,982) / 103,982 = +7.72%`，与营业利润增速 +7.98% 高度一致。

### Part 5: Executive Governance & Audit Closure

#### Slide 11 - 管理层三大未收口战略追问（原生点击交互审视透镜）

- **Audience move**: Turn audited public-filing gaps into three crisp, interactive boardroom inquiries ready for live owner assignment without fabricating internal accountability.
- **Relationships**: membership (3 parallel unresolved strategic inquiries: Greater China, Wearables, Services concentration).
- **Rhythm**: breathing
- **Composition**: Adapted from study `B051` (`shared-scale`): three equal architectural columns separated by subtle vertical hairlines and clean top color bars (Crimson for `01 大中华区`, Crimson for `02 可穿戴、家居及配件`, Emerald for `03 服务增长引擎`). Each column splits into a crisp clickable header trigger (`p11-trigger-china`, `p11-trigger-wearables`, `p11-trigger-services` with click cue) and an independently revealed diagnostic detail lens below (`p11-panel-china`, `p11-panel-wearables`, `p11-panel-services` containing Verified Facts, Highlighted Missing Internal Metric, and blank Owner/Due Date line); bottom full-width quiet governance strip records the public-filing discipline.
- **Title**: 三大未收口战略追问：需补充内部口径方能定性收口
- **Core message**: 点击下方三组审视透镜表头展开对应缺失口径与决策锚点（公开财报不含责任人与到期日，严格留白待董事会指派）。
- **Content**:
  - 01 大中华区 · 区域承压 vs 产品结构？已证实事实：全年 −3.85%（−2,575M），连跌三季且 25Q4 跌至 14,493M 创八季新低；同期日本 +14.57%、亚太其他 +9.91%。缺失内部口径：「地区 × 品类」交叉营收。责任人 / 到期日：待现场指派。
  - 02 可穿戴、家居及配件 · 周期低谷 vs 品类见顶？已证实事实：唯一负增长品类（−3.56% / −1,319M）；Q3 探底 −8.56% 后 Q4 急收窄至 −0.32%。缺失内部口径：可穿戴内部单品销量与出货口径。责任人 / 到期日：待现场指派。
  - 03 服务增长引擎 · 高集中度结构敞口？已证实事实：以 26.23% 收入扛起 77.6% 毛利增量与 42.17% 总毛利；产品毛利率同步 −41 bps。缺失内部口径：服务收入细分构成拆分（订阅 / 授权 / 应用商店等监管与续费敞口）。责任人 / 到期日：待现场指派。
  - 治理边界纪律：公开未经审计财报不含内部责任人与到期日，指派栏严格留白待董事会现场确认。
- **Motion suggestion**: Native PowerPoint `onClick` (`trigger_shape`) interactive reveal — clicking `p11-trigger-china` reveals `p11-panel-china`, clicking `p11-trigger-wearables` reveals `p11-panel-wearables`, clicking `p11-trigger-services` reveals `p11-panel-services`.

#### Slide 12 - 经营裁决与官方财报审计原件索引

- **Audience move**: Close the board review with three binding executive verdicts and immediate one-click verification links to all four official Apple Newsroom unaudited financial statement PDFs.
- **Relationships**: membership (3 executive verdicts paired with 4 chronological FY25 Q1–Q4 official PDF source links).
- **Rhythm**: anchor
- **Composition**: Split editorial bookend echoing Slide 01's identity (photo-window ending silhouettes `C014`/`studio:265`/`C030` declined due to `Image Usage: none`): left 46% deep charcoal-navy (`#0F1722`) verdict panel holding the Apple mark, serif closing title, and three numbered executive verdicts with luminous emerald/crimson vertical ticks; right 54% warm paper (`#FAF9F6`) archival audit ledger listing the four clickable official Apple Newsroom FY25 Q1–Q4 PDF rows separated by clean hairlines, capped by a bottom zero-residual audit attestation footer.
- **Title**: FY2025 经营复盘三项核心裁决与官方财报审计原件
- **Core message**: 总量稳健、结构向服务深度迁移、风险收敛两处；右侧直达 Apple Newsroom 四份官方财报 PDF 原件核验。
- **Hyperlinks**:
  - FY25 Q1 合并财务报表（截止 2024-12-28） -> `https://www.apple.com/newsroom/pdfs/fy2025-q1/FY25_Q1_Consolidated_Financial_Statements.pdf`
  - FY25 Q2 合并财务报表（截止 2025-03-29） -> `https://www.apple.com/newsroom/pdfs/fy2025-q2/FY25_Q2_Consolidated_Financial_Statements.pdf`
  - FY25 Q3 合并财务报表（截止 2025-06-28） -> `https://www.apple.com/newsroom/pdfs/fy2025-q3/FY25_Q3_Consolidated_Financial_Statements.pdf`
  - FY25 Q4 合并财务报表（截止 2025-09-27） -> `https://www.apple.com/newsroom/pdfs/fy2025-q4/FY25_Q4_Consolidated_Financial_Statements.pdf`
- **Content**:
  - 经营复盘三项裁决：01 总量健康稳健（+6.43% / $416,161M，九项指标全面改善，下半财年 Q3+Q4 贡献 62.9% 全年净增量）；02 结构与口径双校准（综合毛利率 46.91% 靠服务权重拉动，内外统一锚定剔税可比净利 +7.72%）；03 风险高度聚焦（仅大中华区 −3.85% 与可穿戴 −3.56% 两处收缩，治理精力精准聚焦三大内部追问）。
  - 四份 Apple Newsroom 官方未经审计合并财务报表 PDF 实链（Q1 2024-12-28、Q2 2025-03-29、Q3 2025-06-28、Q4 2025-09-27）。
  - 审计核平声明：全部数据严格对照 FY2024 上年同期（无内部计划值），分部与品类逐季核平、零残差。
- **Motion suggestion**: Subtle Morph/fade bookend arrival echoing Slide 01's dark charcoal authority and sequential reveal of the four official audit PDF links.

## X. Speaker Notes Plan (Reference)

Author concise, authoritative executive Chinese speaker notes for all 12 slides in `notes/total.md` (`# Slide 1` through `# Slide 12`, separated by `---`). Follow pyramid reporting cadence: deliver the board-level conclusion in the first sentence, narrate the chart/table evidence and key ratios without reading raw tables verbatim, highlight the EU tax normalization discipline on Slide 10, prompt the presenter to click each diagnostic trigger header during live discussion on Slide 11, and close on Slide 12 by inviting directors to open the linked official Apple Newsroom PDFs for direct audit verification.

## Forbidden

- No raster or AI-generated images; 100% pure native vector, charts, tables, and Office Math (user)
- No internal workbook filenames or unverified attribution outside Apple Newsroom unaudited financial statements (user)
- No stacked heavy full-bordered rounded card grids; preserve Swiss financial ledger hairlines and whitespace (user)
