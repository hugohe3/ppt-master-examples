<!-- ppt-master-schema: design-spec/v1 -->
# Apple FY2025 经营复盘 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | apple_fy2025_review_v3_ppt169_20261210 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | 苹果公司经营管理层、董事会审计与战略复盘委员、机构投资分析团队（熟悉基础财务报表口径，聚焦增量结构、品类/区域风险、毛利杠杆与真实盈利质量） |
| Communication Intent | 先以九项年度核心指标与四季节奏核清 FY2025 经营全貌，再逐层拆解服务单引擎贡献、五大品类与五大地区分化及大中华区八季走势，进而剖析综合毛利率与费用纪律并还原欧盟一次性税项导致的净利润基数失真，最终沉淀三条须由管理层补充口径方能收口的待决战略问题并附四季度官方财报 PDF 溯源。 |
| Desired Audience Outcome | 听众形成四项共识：总量健康（$416,161M，+6.43%）、增长与毛利增量高度系于服务（51.7% 收入增量 / 77.6% 毛利增量）、风险聚焦大中华区（-3.85%）与可穿戴（-3.56%）、剔除欧盟 $10,246M 税项后可比净利润真实增速为 +7.72%（非报告口径 +19.50%）；并在下期复盘带回三项缺失交叉口径数据。 |
| Core Message / Ask / Action | FY2025 苹果净销售额创 $416,161M 新高（+6.43%），服务以 26.23% 收入权重扛起 51.7% 收入增量与 77.6% 毛利增量；可比净利润真实增长 +7.72%；风险高度集中于大中华区与可穿戴两处收缩序列，需补充三项细分口径收口。 |
| Delivery Context | 线下/混合高层经营复盘主讲汇报，兼作会后董事会及机构分析团队可精读审计与原件溯源的归档复盘报告（全原生可编辑图表/表格、讲稿与 PowerPoint 原生演示动效完备）。 |
| Artifact Afterlife | 董事会及管理层会后复核、财报口径审计、四季度 Apple Newsroom 官方 PDF 原件直达与下期复盘问题跟踪基准。 |
| Reading Mode | text |
| Content Strategy | 严格忠于导入财报原值与会计口径边界，零残差核平；绝不虚构内部预算、交叉归因、责任人或整改到期日；在结构上以「总账→增量→节奏→引擎→分化→质量→校准→待决→裁决」的财经长文逻辑呈现。 |
| Design Style | 纸白财务总账编辑风（Paper-White Financial Ledger Editorial）：融合数据新闻出版网格与瑞士极简秩序，纯白/浅灰纸面、深海岩灰主墨、精细横纵分隔线、克制的机构钴蓝/松绿/砖红语义数据编码，零 AI 生图，100% 原生矢量图表、语义表格与结构图解。 |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction (full-spectrum native page transitions, deterministic Morph pairs, reading-path entrances/emphasis, physically safe motion paths, tax-distortion exit reveal, interactive click-to-reveal board triggers) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-10 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | Left 60px, Right 60px, Top 44px, Bottom 38px |
| Content Area | `x: 60..1220` (1160px wide), `y: 44..682` (638px tall); footer line at `y=658` |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: pyramid
- **Mode Behavior**: Adopt conclusion-first pyramid argumentation across every slide: state the verified financial finding directly in each assertion headline, open with the consolidated annual ledger and zero-residual bridge, drill down through quarterly cadence, Services growth engine, category/region divergences, and margin/OpEx discipline, resolve the headline-vs-comparable net-income distortion with explicit mathematical evidence, and close with three open board questions and three-verdict provenance without fabricating missing disclosures.
- **Visual style**: custom
- **Visual Style References**: data-journalism, swiss-minimal
- **Visual Style Behavior**: Paper-White Financial Ledger Editorial — crisp archival white paper canvas paired with subtle cool-alabaster tonal washes, deep slate-navy display typography, razor-sharp single-weight horizontal and vertical hairline rules instead of heavy dark boxed cards, circular lettered/numbered editorial section indices (`A`/`B`/`C`, `01`/`02`/`03`), vertical left accent strips for primary callouts, rigorous Swiss modular column alignment with generous negative space, flat publication-grade elevation free of decorative shadows or sci-fi chrome, and meaning-coded institutional data colors where every hue encodes a specific financial comparison or polarity.
- **Theme**: Institutional Annual Financial Ledger — recurring top deep-slate ledger rule (`#14213D` 2px) bridging header and analytical field, circular index medallions, left accent takeaway bar, and uniform bottom hairline provenance footer with tabular slide number.
- **Tone**: Authoritative, forensic, restrained, calm institutional clarity — reads like an audited annual report and Financial Times / Economist data briefing.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FFFFFF | Pure archival paper-white primary canvas |
| Secondary background | #F7F9FC | Subtle cool-alabaster tonal wash for callout strips, alternating table rows, and editorial sidebars |
| Primary | #14213D | Deep institutional navy-slate for display headlines, primary ledger rule, table headers, and circular index badges |
| Accent | #1D569C | Refined institutional cobalt for FY25 active series, Services emphasis, and editorial accent bars |
| Secondary accent | #7AA3CF | Muted steel-blue for FY24 prior-year baseline series and secondary proportional segments |
| Body text | #1E293B | High-contrast charcoal-slate ink for body copy, assertions, and table labels |
| Secondary text | #5B6B7F | Restrained editorial slate for kickers, subtitles, chart axis ticks, and source footnotes |
| Divider | #D8DEE6 | Crisp hairline structural dividers, column hairlines, and footer rule |
| Positive | #1E7E53 | Pine emerald for positive YoY growth deltas and margin expansion indicators |
| Negative | #B4342C | Brick crimson for negative category/region contractions, tax distortion spike, and risk alerts |
| Warning | #9A6700 | Muted institutional amber for accounting-scope boundaries and open management questions |
| Surface | #F1F5F9 | Subtle paper-gray surface for compact provenance link chips and secondary structural tags |
| Grid | #E8EDF3 | Ultra-fine chart gridlines lighter than structural dividers |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Clean authoritative editorial sans (bold) | Microsoft YaHei | Segoe UI | sans-serif |
| Body | Crisp readable institutional sans | Microsoft YaHei | Segoe UI | sans-serif |
| Cover title | Architectural display sans (bold) | Microsoft YaHei | Segoe UI | sans-serif |
| Hero number | Monumental tabular lining monospace (pure ASCII digits/symbols only) | Consolas | Consolas | monospace |
| Data | Tabular lining monospace for pure ASCII figures, deltas, and quarter tags | Consolas | Consolas | monospace |

- **Title stack**: Microsoft YaHei, Segoe UI, sans-serif
- **Body stack**: Microsoft YaHei, Segoe UI, sans-serif
- **Cover title stack**: Microsoft YaHei, Segoe UI, sans-serif
- **Hero number stack**: Consolas, monospace
- **Data stack**: Consolas, monospace
- **Role rationale**: `Hero number` and `Data` (`Consolas, monospace`) provide exact tabular alignment across monumental KPI figures, financial tables, axis ticks, and percentage badges; both are restricted strictly to pure ASCII digits, symbols, and quarter codes — Chinese glyphs always remain on `Microsoft YaHei, Segoe UI, sans-serif`.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Cover title | 54 |
| Hero number | 48 |
| Title | 34 |
| KPI value | 28 |
| Subtitle | 22 |
| Body | 20 |
| Table cell | 17 |
| Annotation | 15 |
| Footnote | 13 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: Top-down editorial ledger scan — assertion headline + concise subtitle anchored above a 2px deep-slate ledger rule, flowing into a dominant data carrier (native chart, semantic ledger table, or custom structural diagram) paired with an asymmetric right/bottom analytical reading rail, closing on a uniform hairline source footer.
- **Composition tendency**: Open borderless paper-white modules separated by crisp horizontal and vertical hairlines rather than closed rounded card grids; reserve subtle tonal washes (`#F7F9FC`, `#FDF6F5`, `#FBF9F4`) and 3–4px left vertical accent bars exclusively for high-priority takeaways, risk alerts, and accounting boundaries.
- **Cross-page continuity**: Consistent `x=60..1220` editorial measure, top deep-slate ledger rule (`#14213D`), circular lettered/numbered section indices, uniform `y=658` hairline provenance footer with right-aligned two-digit tabular page numbers, and deliberate Morph continuity across adjacent narrative beats (P01→P02 hero revenue figure & ledger rule; P07→P08 Greater China risk alert).
- **Spacing posture**: Variable by page rhythm — open architectural breathing space on `anchor` (P01, P12) and `breathing` (P11) pages; rigorous publication-grade multi-column density on `dense` analytical pages (P02–P10) with strict right-margin clearance (`x <= 1220`).
- **Spacing anchors**: Page margin 60px, block gap 24px, column gutter 28px, corner radius 4px, body leading 28px.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2
- **Brand-logo library**: simple-icons

| Icon Path | Suitable Scenarios |
| --- | --- |
| simple-icons/apple | Official Apple Inc. corporate mark on Cover and Closing provenance header |
| tabler-outline/trending-up | Positive growth momentum, Services engine, margin expansion callouts |
| tabler-outline/trending-down | Negative contraction indicators (Greater China, Wearables) |
| tabler-outline/alert-triangle | Structural risk alert and tax distortion / scope boundary cues |
| tabler-outline/file-text | Quarterly financial statement PDF cards and ledger provenance markers |
| tabler-outline/external-link | Clickable external Apple Newsroom official PDF hyperlink cue |
| tabler-outline/scale | Tax reconciliation / gross margin fulcrum balance cue |
| tabler-outline/world | Global regional mix & Greater China strategic question |
| tabler-outline/device-watch | Wearables, Home & Accessories category question cue |
| tabler-outline/layers-subtract | Services revenue/margin concentration & mix decomposition cue |
| tabler-outline/search | Missing disclosure lens / board audit drill-down indicator |
| tabler-outline/shield-check | Audited reconciliation, accounting discipline, and verified verdict cue |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | table | metric_table | Nine-KPI FY2025 vs FY2024 annual financial ledger scorecard with absolute delta and YoY percentage |
| P03 | chart | waterfall_chart | Zero-baseline revenue bridge from FY2024 ($391,035M) via Products (+$12,137M) and Services (+$12,989M) to FY2025 ($416,161M) |
| P04 | chart | grouped_bar_chart | Four-quarter FY2024 vs FY2025 total net sales side-by-side comparison proving 4/4 positive YoY rhythm |
| P05 | chart | column_chart | Eight-quarter consecutive Services revenue ascent ($23,117M to $28,750M) without a single pullback |
| P06 | chart | horizontal_bar_chart | Zero-axis diverging horizontal bar comparison of FY2025 YoY growth rates across five product categories |
| P07 | chart | column_chart | Zero-axis diverging column comparison of FY2025 YoY growth rates across five geographic segments |
| P08 | chart | line_chart | Eight-quarter Greater China revenue trajectory exposing three consecutive FY2025 sequential drops to the $14,493M trough |
| P09 | chart | line_chart | Eight-quarter dual-series R&D vs SG&A expense ratio curves demonstrating active R&D investment alongside SG&A discipline |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## IX. Content Outline

### Part 1: 年度总账与增长结构

#### Slide 01 - Cover: FY2025 经营复盘总纲

- **Audience move**: 进入复盘语境 → 瞬间把握「收入创新高且增量过半由服务驱动，但盈利口径与两处局部风险须深拆」的总纲判断
- **Relationships**: Top identity header (`Apple Inc. / 财年截止 2025-09-27`) frames the assertion headline, which anchors three parallel headline KPIs (`净销售额 416,161` · `年度增量 +25,126` · `服务增量占比 51.7%`) and a three-part executive summary strip (`毛利率 / 可比净利 / 两大风险`).
- **Composition**: Paper-white architectural editorial cover — top kicker & Apple corporate mark, monumental two-line assertion title, full-measure 2.5px deep-slate ledger rule, borderless three-column KPI strip separated by vertical hairlines, calm alabaster bottom executive preview band with cobalt left bar, and clean provenance footer.
- **Cover impact**: Binding hook — `FY2025：收入创新高，增长的一半来自服务` paired with the monumental `416,161` / `+25,126` / `51.7%` ledger triad on pure white paper; composition is an adaptable editorial Reference.
- **Title**: FY2025：收入创新高，增长的一半来自服务
- **Core message**: 苹果 FY2025 净销售额达 416,161 百万美元（+6.43%，+$25,126M），服务单一业务贡献 51.7% 收入增量，超越全部硬件产品之和。
- **Content**:
  - 顶部标识：APPLE INC. · 财年 2025 经营复盘（左） / Apple 品牌标识 + 财年截止 2025-09-27（右）
  - 三栏核心总账：净销售额合计 416,161 百万美元（▲ 同比 +6.43%） · 年度收入增量 +25,126 百万美元（FY2024 为 391,035） · 服务占增量比重 51.7%（高于全部产品增量之和 48.3%）
  - 底部执行摘要带：综合毛利率 46.91%（+70 bps） · 可比净利润 +7.72%（剔除欧盟 $10,246M 税项） · 风险高度聚焦：大中华区 -3.85% / 可穿戴 -3.56%
  - 底部出处：数据来源：Apple Inc. 各季度 Condensed Consolidated Financial Statements (Unaudited)，Apple Newsroom 公开 PDF
- **Motion suggestion**: Calm institutional entrance of header, sweeping ledger rule, sequential KPI triad reveal; prepare the `416,161` hero KPI block and top ledger rule as deterministic Morph counterparts continuing onto Slide 02.

#### Slide 02 - 九项核心指标记分卡

- **Audience move**: 认同总量创新高 → 核验全表九项核心指标均改善，同时锁定后续十页要解开的三道结构路标
- **Relationships**: Top-right summary KPI (`416,161 / +6.43%`) anchors the left 9-row × 5-column annual financial ledger (`table/metric_table`), which links directly to three right-hand structural signposts (`01 服务增速超两倍`, `02 净利基数失真`, `03 研发加码 vs SG&A 纪律`).
- **Composition**: Editorial 2-zone split — header with right-aligned `416,161` KPI callout strictly inside `x=1220` margin; left 68% holds the razor-sharp 9-KPI native ledger table; right 28% separated by a vertical hairline holds three numbered structural reading signposts.
- **Title**: 九项核心指标全部改善，问题不在总量而在结构
- **Core message**: 较 FY2024 上年同期基准，全表九项核心损益指标悉数正增长，但服务增速、报告净利背离与研发投入节奏决定了本轮复盘的三条主线。
- **Content**:
  - 顶部右角总账延续：净销售额合计（百万美元）416,161，▲ 同比 +6.43%（严格右对齐留白，无裁切）
  - 九项指标记分卡（项目 / FY2025 / FY2024 / 变化 / 变化率）：净销售额合计 416,161 / 391,035 / +25,126 / +6.43%；产品净销售额 307,003 / 294,866 / +12,137 / +4.12%；服务净销售额 109,158 / 96,169 / +12,989 / +13.51%；毛利 195,201 / 180,683 / +14,518 / +8.04%；研发费用 34,550 / 31,370 / +3,180 / +10.14%；销售及管理费用 27,601 / 26,097 / +1,504 / +5.76%；营业利润 133,050 / 123,216 / +9,834 / +7.98%；净利润 112,010 / 93,736 / +18,274 / +19.50%；稀释每股收益(美元) 7.46 / 6.08 / +1.38 / +22.70%
  - 右侧三道结构路标：01 服务 +13.51% 为总增速两倍以上（见 P03/P05）；02 报告净利 +19.50% 远超营业利润 +7.98%，源自 FY24 Q4 欧盟税项（见 P10）；03 研发 +10.14% 主动加码，SG&A +5.76% 严守纪律（见 P09）
  - 底部出处：来源：「年度汇总」sheet；比较基准为上年同期，本项目无计划值
- **Visualization**: `scorecard-table` (`table/metric_table`) — 9 KPIs × 5 columns (`FY2025`, `FY2024`, `同比变化`, `变化率`).
- **Native-ready**: `scorecard-table=yes`
- **Motion suggestion**: Deterministic Morph transition from Slide 01 carrying the headline `416,161` hero KPI and ledger divider rule into Slide 02's header (never Morph-pair the native table); then reveal the ledger table and sequentially highlight the three right-rail signposts.

#### Slide 03 - 收入增量零残差拆解

- **Audience move**: 看到 25,126M 净增总额 → 看清服务以 26.23% 收入基盘贡献 51.7% 增量的结构反转，并埋下产品内部分化伏笔
- **Relationships**: Left sequential bridge (`FY24 391,035 → +12,137 产品 → +12,989 服务 → FY25 416,161`) links directly to right proportional decomposition (`服务 51.7% vs 产品 48.3%`) and a zero-residual reconciliation note foreshadowing P06.
- **Composition**: Dominant left zero-baseline waterfall chart (~62% width) paired with a crisp right analytical column separated by a hairline rule: section `A` proportional 100% increment split bar + section `B` zero-residual audit box and hardware divergence cue.
- **Title**: 全年净增 25,126 百万美元，服务单业务扛起过半增量
- **Core message**: 从 FY2024 的 391,035 百万美元增至 FY2025 的 416,161 百万美元，服务增量（+12,989M）首次压过全部硬件产品增量之和（+12,137M），零残差合拢。
- **Content**:
  - 左侧零基线收入桥（百万美元）：FY2024 净销售额 391,035 → 产品净增 +12,137（+4.12%，294,866→307,003）→ 服务净增 +12,989（+13.51%，96,169→109,158）→ FY2025 净销售额 416,161（零残差）
  - 右侧模块 A（增量 100% 构成条）：服务贡献 51.7%（12,989 ÷ 25,126）vs 全部产品 48.3%（12,137 ÷ 25,126）；服务仅占总收入 26.23%（FY24 为 24.59%），增长杠杆显著高于硬件
  - 右侧模块 B（核平校验与伏笔）：12,137 + 12,989 = 25,126 无凑平项；产品端 +12,137M 并非四品类普涨，可穿戴单品类逆势下滑 -3.56%（见 P06）
  - 底部出处：来源：「年度汇总」sheet；产品 + 服务增量精确等于净销售额净增 25,126 百万美元
- **Visualization**: `revenue-waterfall` (`chart/waterfall_chart`) — zero-baseline 4-bar waterfall bridge; plus right-side custom proportional increment strip (incidental microvisual).
- **Native-ready**: `revenue-waterfall=yes`
- **Motion suggestion**: Directional advance transition (`push` from right); reveal waterfall bridge, then sweep/emphasize the 51.7% Services proportional increment callout and zero-residual note.

#### Slide 04 - 季度增长节奏与季节性验证

- **Audience move**: 担心全年增长仅靠 Q1 假日季拉动 → 确认四季同比全正、下半财年提速贡献 62.9% 增量且 Q1 旺季结构稳定
- **Relationships**: Upper 4-quarter paired comparison (`FY24 vs FY25 Q1–Q4`) supports three bottom parallel takeaways (`下半财年提速 62.9%` · `Q1 占比稳定 29.87%` · `Q3 增速峰值 +9.63%`).
- **Composition**: Wide upper grouped column chart (~62% height) with floating YoY % & absolute delta annotations above each quarter pair, separated by a crisp hairline rule from a balanced 3-column bottom insight ledger.
- **Title**: 四个季度同比全部为正，下半财年贡献 62.9% 增量
- **Core message**: FY2025 每一季度均跑赢上年同期，其中 Q3（+9.63%）与 Q4（+7.94%）合计贡献 15,795 百万美元增量，占全年增量 62.9%，同时 Q1 旺季占比维持 29.87% 未现漂移。
- **Content**:
  - 上方四季同比分组柱图（百万美元）：Q1 119,575 vs 124,300（+4,725 / +3.95%）；Q2 90,753 vs 95,359（+4,606 / +5.08%）；Q3 85,777 vs 94,036（+8,259 / +9.63% 峰值）；Q4 94,930 vs 102,466（+7,536 / +7.94%）
  - 下方三栏节奏校验：01 下半财年显著提速：Q3+Q4 净增 15,795M，占全年 25,126M 增量的 62.9%（上半财年占 37.1%）；02 Q1 旺季节奏未漂移：FY25 Q1 占全年 29.87%（vs FY24 Q1 30.58%，仅差 -0.71 pct）；03 淡季弹性最强：Q3 录得全年最高同比增速 +9.63% 与最高单季增量 +8,259M
  - 底部出处：来源：「季度损益」sheet 净销售额合计行；同比口径为 FY25 各季对比 FY24 同季
- **Visualization**: `quarterly-grouped` (`chart/grouped_bar_chart`) — Q1–Q4 FY24 vs FY25 grouped vertical columns.
- **Native-ready**: `quarterly-grouped=yes`
- **Motion suggestion**: Smooth `reveal` transition; draw grouped chart first, then step through the Q1–Q4 YoY delta strip and three bottom insight columns with a spotlight emphasis on H2 `62.9%`.

### Part 2: 服务单引擎与品类/地区分化

#### Slide 05 - 服务业务增长与毛利引擎

- **Audience move**: 知道服务贡献过半收入增量 → 彻底看透服务连续八季无回落攀升与 75.41% 毛利率鸿沟，理解其为何独揽 77.6% 毛利增量
- **Relationships**: Left 8-quarter monotonic ascent (`A 服务净销售额`) pairs with upper-right structural margin chasm (`B 服务 75.41% vs 产品 36.77%`) and lower-right dual increment bars (`C 收入增量 51.7% / 毛利增量 77.6%`), converging into the full-width bottom verdict strip.
- **Composition**: Direct elevation of the classic editorial three-module ledger (`A` left 56% 8-quarter column chart + aligned YoY strip; `B` upper-right 40% dual-series 8-quarter margin line chart; `C` lower-right 40% twin 100% stacked increment bars; full-width bottom takeaway with cobalt vertical rule).
- **Title**: 服务是唯一八个季度连续增长的业务，独揽 77.6% 毛利增量
- **Core message**: 服务营收连续八季单边走高（23,117 → 28,750M），凭 75.41% 超高毛利率（产品 36.77% 的两倍以上），以 26.23% 收入份额拿下全年 77.6% 毛利增量与 42.17% 总毛利。
- **Content**:
  - 模块 A（服务八季营收柱图，百万美元）：FY24 Q1–Q4 为 23,117 / 23,867 / 24,213 / 24,972；FY25 Q1–Q4 为 26,340（+13.9%）/ 26,645（+11.6%）/ 27,423（+13.3%）/ 28,750（+15.1%），无一季回落，无一季同比低于 11%
  - 模块 B（八季毛利率双线对比，%）：服务毛利率 72.8%→75.3%（FY25 全年 75.41%，毛利 82,314M）；产品毛利率 39.4%→36.2%（FY25 全年 36.77%，毛利 112,887M），毛利率剪刀差达 38.64 个百分点
  - 模块 C（增量占比双条）：收入增量中服务占 51.7%（+12,989M）vs 产品 48.3%；毛利增量中服务占 77.6%（+11,264M / +14,518M）vs 产品 22.4%（+3,254M）
  - 底部总结带：服务占全年收入 26.23%（FY24 为 24.59%），却贡献了收入增量的 51.7% 与毛利增量的 77.6%，目前已占公司全部毛利的 42.17%
  - 底部出处：来源：「季度损益」sheet 产品/服务净销售额与销售成本四行，「年度汇总」sheet
- **Visualization**: `services-8q-column` (`chart/column_chart`) for 8-quarter Services revenue; `margin-gap-lines` (`chart/line_chart`) for 8-quarter Services vs Products gross margin; plus twin 100% stacked increment bars in Module C (incidental microvisual).
- **Native-ready**: `services-8q-column=yes; margin-gap-lines=yes`
- **Motion suggestion**: Crisp `uncover` transition; reveal Module A 8-quarter ascent + YoY strip, then Module B margin chasm, then Module C 77.6% dominance with emphasis pulse, closing on the bottom cobalt-barred takeaway.

#### Slide 06 - 五大产品品类分化与可穿戴追踪

- **Audience move**: 承接 P03 产品分化伏笔 → 看清 Mac 领涨硬件、iPhone 仍占半壁江山，而可穿戴是唯一负增长品类且呈「先深跌后急收窄」走势
- **Relationships**: Left zero-axis diverging YoY ranking (`服务 / Mac / iPad / iPhone vs 可穿戴 -3.56%`) pairs with upper-right scale & share ledger (`iPhone 50.36%`) and lower-right Wearables 4-quarter trajectory (`Q1 -1.72% → Q3 -8.56% → Q4 -0.32%`), planting Management Question #2.
- **Composition**: Left 56% zero-axis diverging horizontal bar chart sorted descending by FY25 YoY % (cobalt/steel positive bars right, crimson Wearables bar left); right 40% stacked editorial sidebar — top compact 5-category scale ledger, bottom rose-tinted Wearables 4-quarter YoY trajectory micro-diagram with crimson left accent bar.
- **Title**: iPhone 稳守半壁江山，可穿戴是唯一负增长品类
- **Core message**: 服务（+13.51%）与 Mac（+12.42%）领涨，iPhone 占总收入 50.36%（-1.09 pct）仍居压舱石地位；可穿戴、家居及配件同比收缩 3.56%（-1,319M）为唯一负轴品类，Q3 探底 -8.56% 后 Q4 收窄至 -0.32%。
- **Content**:
  - 左侧零轴分化横条（FY25 同比增速排序）：服务 +13.51%（+12,989M）；Mac +12.42%（+3,724M，硬件弹性第一）；iPad +4.98%（+1,329M）；iPhone +4.18%（+8,403M）；可穿戴、家居及配件 -3.56%（-1,319M，唯一负轴）
  - 右上品类规模与占比台账（FY25 百万美元 / 占比）：iPhone 209,586（50.36%，较 FY24 51.45% 微降 1.09 pct）；服务 109,158（26.23%）；可穿戴 35,686（8.58%）；Mac 33,708（8.10%）；iPad 28,023（6.73%）；合计 416,161
  - 右下可穿戴四季同比走势图解：FY25 Q1 -1.72% → Q2 -4.94% → Q3 -8.56%（年内探底）→ Q4 -0.32%（急剧收窄几乎持平）；属换代周期还是需求见顶，公开口径无单品拆解，留待 P11 追问
  - 底部出处：来源：apple_fy2025_product_categories.csv 与「年度汇总」sheet 逐季核平
- **Visualization**: `category-yoy-bar` (`chart/horizontal_bar_chart`) — zero-axis diverging 5-category YoY bars; plus right-lower custom Wearables 4Q YoY diverging trajectory micro-diagram.
- **Native-ready**: `category-yoy-bar=yes`
- **Motion suggestion**: Horizontal `pan` transition; reveal diverging category ranking, then scale ledger, then spotlight the crimson Wearables 4Q dip-and-rebound card.

#### Slide 07 - 全球五大地区增长分化

- **Audience move**: 完成品类解剖后切换地理维度 → 识别大中华区是全球五大分部中唯一收缩市场（-3.85%），且与日本/亚太其他地区的高增形成鲜明对照
- **Relationships**: Left zero-axis diverging regional YoY chart (`日本 +14.57%` / `亚太其他 +9.91%` / `欧洲 +9.58%` / `美洲 +6.77%` vs `大中华区 -3.85%`) contrasts directly with upper-right regional scale table and culminates in the lower-right Greater China risk alert card leading into Slide 08.
- **Composition**: Left 56% zero-axis diverging column chart across the 5 regions (cobalt positive columns rising above zero baseline, crimson Greater China column dropping below zero); right 40% editorial rail with upper 5-region revenue/share ledger and lower crimson-accented Greater China Alert card designed as the Morph bridge into Slide 08.
- **Title**: 全球四大区域稳健增长，大中华区是唯一收缩市场
- **Core message**: 日本（+14.57%）、亚太其他（+9.91%）、欧洲（+9.58%）与美洲（+6.77%）全面向上，唯独大中华区下滑 3.85%（-2,575M），份额缩水 1.65 个百分点至 15.47%，说明压力高度聚焦大中华而非全亚太。
- **Content**:
  - 左侧五大地区零轴分化柱图（FY25 同比增速）：日本 +14.57%（+3,651M，全球第一）；亚太其他地区 +9.91%（+3,038M）；欧洲 +9.58%（+9,704M）；美洲 +6.77%（+11,308M）；大中华区 -3.85%（-2,575M，唯一负增长）
  - 右上地区规模与占比明细（FY25 百万美元 / 占比 / 同比变化）：美洲 178,353（42.86%）；欧洲 111,032（26.68%）；大中华区 64,377（15.47%，较 FY24 17.12% 降 1.65 pct）；亚太其他 33,696（8.10%）；日本 28,703（6.90%）；合计 416,161
  - 右下大中华区警示卡（跨页 Morph 锚点）：非全亚太疲软——日本与亚太其他地区均逼近或突破两位数增长，增长压力高度聚焦大中华区（-2,575M），下页逐季检验其为噪声还是趋势
  - 底部出处：来源：「地区分部」与「年度汇总」sheet；五区逐季合计精确等于 416,161 百万美元
- **Visualization**: `region-yoy-column` (`chart/column_chart`) — zero-axis diverging 5-region YoY column chart.
- **Native-ready**: `region-yoy-column=yes`
- **Motion suggestion**: Crisp `push` transition; draw diverging regional columns, reveal regional scale ledger, and spotlight the crimson Greater China alert card — prepare the Greater China alert card as a deterministic Morph endpoint transitioning onto Slide 08.

#### Slide 08 - 大中华区八季深度诊断

- **Audience move**: 承接 P07 大中华区警示 → 用同比与环比双标尺确认承压为持续趋势（Q4 创八季新低），同时恪守公开报表无交叉口径的归因边界
- **Relationships**: Top-right Morph continuation alert (`-3.85% / Q4 $14,493M 八季谷底`) frames the left 8-quarter revenue curve (`20,819 → 14,493`), which is audited by two right-column lenses: dual-ruler YoY/QoQ evidence (`三季同比为负 + 三连环比下跌`) and the amber accounting-scope boundary callout.
- **Composition**: Header with top-right compact Greater China Morph alert badge; left 62% calibrated 8-quarter native line chart annotating the three consecutive FY25 sequential drops and the Q4 `$14,493M` trough; right 34% vertical reading rail with dual-ruler YoY/QoQ ledger above and amber-accented accounting-scope boundary box below.
- **Title**: 大中华区连跌三季至八季新低，承压已成趋势而非噪声
- **Core message**: FY25 四个季度中大中华区三季同比为负、且 Q1 旺季后连续三个季度环比走低至 Q4 的 14,493 百万美元八季谷底；但公开报表缺乏「地区 × 品类」交叉口径，归因严守边界绝不臆测。
- **Content**:
  - 顶部警示延展（Morph 承接）：大中华区全年 64,377M（-3.85% / -2,575M），Q4 14,493M 创八季最低谷
  - 左侧八季走势折线图（百万美元）：FY24 Q1–Q4 为 20,819 / 16,372 / 14,728 / 15,033；FY25 Q1–Q4 为 18,513 / 16,002 / 15,369 / 14,493；标注 FY25 Q1 后三连环比下跌（-13.6% → -4.0% → -5.7%）与 Q4 八季新低
  - 右上同比 vs 环比双标尺检验：同比四季为 Q1 -11.1%、Q2 -2.3%、Q3 +4.4%（仅因 FY24 Q3 基数 14,728 偏低短暂转正）、Q4 -3.6%；环比三连跌至 14,493M，同时低于上年同期与上一季度
  - 右下财报口径边界警示（琥珀竖线）：公开合并财务报表仅披露地区总计，未拆分「地区 × 品类」交叉营收；下滑究竟源自 iPhone、可穿戴抑或区域整体需求，现有口径无法判定，留待 P11 列为第一管理层问题
  - 底部出处：来源：「地区分部」sheet 大中华区八季原值；同比与环比均由原值直接计算
- **Visualization**: `china-8q-line` (`chart/line_chart`) — 8-quarter Greater China revenue line chart with FY25 sequential drop annotations.
- **Native-ready**: `china-8q-line=yes`
- **Motion suggestion**: Deterministic Morph transition from Slide 07 transforming the Greater China alert card into Slide 08's header alert badge (chart stays unpaired); then reveal the 8-quarter line chart, step through YoY/QoQ dual-ruler proof, and conclude on the amber scope-boundary callout.

### Part 3: 盈利质量、费用纪律与税项校准

#### Slide 09 - 毛利结构杠杆与费用纪律

- **Audience move**: 看到综合毛利率与营业利润率双双提升 → 看清毛利率扩张 100% 源自服务权重抬升（而非产品改善），同时分辨研发主动加码与 SG&A 纪律，并引出 P10 净利润悬念
- **Relationships**: Two balanced analytical columns (`A 毛利结构杠杆` contrast of Products `-41 bps` vs Services weight `+164 bps` lifting blended GM `+70 bps` → OPM `+46 bps`; `B 费用纪律八季双线` contrasting R&D `+28 bps` vs SG&A `-4 bps`), bridged at the bottom to Slide 10's net-income puzzle.
- **Composition**: Crisp two-column data-journalism split divided by a central vertical hairline — left `A` houses a custom publication-grade structural Margin-Lever fulcrum diagram (`产品 -41 bps` vs `服务 75.41% × 权重 +164 bps` → `综合 +70 bps` → `营业利润率 +46 bps`); right `B` houses the calibrated 8-quarter dual-series OpEx ratio native line chart with seasonal Q1 denominator note; slim bottom bridge cue pointing to P10.
- **Title**: 综合毛利率升 70 bps 全凭服务拉动，研发主动加码而 SG&A 严守纪律
- **Core message**: 产品毛利率实际回落 41 bps 至 36.77%，综合毛利率仍升至 46.91%（+70 bps）完全归功于服务占比升至 26.23%（贡献 77.6% 毛利增量）；总费用率仅升 23 bps，推动营业利润率扩张 46 bps 至 31.97%。
- **Content**:
  - 左栏模块 A（毛利结构杠杆图解）：产品毛利率 37.18% → 36.77%（-41 bps，产品毛利仅增 +3,254M，占增量 22.4%）；服务权重 24.59% → 26.23%（+164 bps）且毛利率升至 75.41%（+153 bps，服务毛利增 +11,264M，占增量 77.6%、总毛利 42.17%）；结构合力抬升综合毛利率 46.21% → 46.91%（+70 bps）及营业利润率 31.51% → 31.97%（+46 bps）
  - 右栏模块 B（八季营业费用率双线图，%）：研发费用率 FY24 Q1–FY25 Q4 为 6.44 / 8.71 / 9.33 / 8.18 / 6.65 / 8.97 / 9.43 / 8.65（全年 8.02% → 8.30%，+28 bps，研发额 +10.14% 至 34,550M，主动技术加码）；SG&A 费用率 5.68 / 7.13 / 7.37 / 6.87 / 5.77 / 7.06 / 7.07 / 6.88（全年 6.67% → 6.63%，-4 bps，额 +5.76% 至 27,601M，严守费用纪律）；注：Q1 费率下探源自旺季收入分母放大，应跨年同季比较
  - 底部悬念桥接：营业利润仅增 +7.98%（+9,834M），为何报告口径净利润暴涨 +19.50%？→ 见 P10 一次性税项还原
  - 底部出处：来源：「季度损益」与「年度汇总」sheet；产品/服务全年毛利率按四季合计口径计算
- **Visualization**: `opex-ratio-lines` (`chart/line_chart`) — 8-quarter R&D % vs SG&A % dual-series line chart in right column B; left column A uses a custom precision vector structural Margin-Lever diagram (non-chart qualitative/structural composition).
- **Native-ready**: `opex-ratio-lines=yes`
- **Motion suggestion**: Crisp `cover` transition; build left Margin-Lever structural fulcrum in causal sequence (Products slip → Services weight lift → +70 bps blended GM / +46 bps OPM), then reveal right 8-quarter OpEx lines and the bottom P10 curiosity bridge.

#### Slide 10 - 欧盟一次性税项还原与真实净利

- **Audience move**: 带着「营业利润 +7.98% vs 净利润 +19.50%」的悬念进入 → 彻底看清 FY24 Q4 欧盟 10,246M 一次性税项造成的 50.23% 有效税率尖峰，确认 +7.72% 才是唯一可比经营净利增速
- **Relationships**: Upper reconciliation contrasts the distorted headline (`+19.50%`, slated for exit/dim distortion reveal) against the add-back adjustment (`+10,246M → FY24 可比 103,982M`) and restored comparable reality (`+7.72%`, aligned with Operating Income `+7.98%`); lower 8-quarter ETR spike diagram proves the single-quarter `50.23%` outlier against the `14.69%–16.40%` normal tax corridor.
- **Composition**: Two-tier forensic ledger — upper tier stages the three-part reconciliation (`报告口径 +19.50%` distortion frame → central add-back mathematical bridge → `可比口径 +7.72%` verified emerald-cobalt frame with `+7.98%` operating-income closure badge); lower tier spans the full measure with a custom structural 8-quarter ETR bar-and-corridor decomposition diagram spotlighting the towering crimson `FY24 Q4 50.23%` spike split into normal `15.63%` ($4,628M) + EU one-off `34.60 pct` ($10,246M).
- **Title**: 剔除欧盟一次性税项后，真实可比净利润增速为 +7.72%
- **Core message**: FY24 Q4 所得税含 10,246 百万美元欧盟 State Aid 一次性税项，推高当季有效税率至 50.23% 并人为压低 FY24 净利基数；加回后可比净利增速为 +7.72%（+8,028M），与营业利润 +7.98% 严丝合缝闭环。
- **Content**:
  - 上区口径校正对比：报告口径（失真）FY24 93,736 → FY25 112,010（+18,274 / +19.50%）；校正调节：加回 FY24 Q4 欧盟 State Aid 一次性税项 +10,246M → FY24 可比净利润 103,982M；真实可比口径：103,982 → 112,010（+8,028 / +7.72%），与营业利润增速 +7.98% 高度吻合
  - 下区八季有效税率（ETR = 所得税 ÷ 税前利润）尖峰拆解图：其余七季稳定落于 14.69%–16.40% 正常走廊（FY24 Q1–Q3: 15.89% / 15.76% / 15.87%；FY25 Q1–Q4: 14.69% / 15.46% / 16.40% / 16.27%）；唯 FY24 Q4 飙升至 50.23%（14,874 ÷ 29,610），其中正常税项 4,628M（15.63%）+ 欧盟一次性税项 10,246M（+34.60 pct 尖峰）
  - 底部口径结论与出处：内外沟通应统一以 +7.72% 作为经营实绩可比增速；来源：「季度损益」与「来源与口径」sheet 特殊事项（Q4 非 GAAP 调节表）
- **Mathematical content**: \mathrm{NI}_{\text{adj,FY24}} = 93{,}736 + 10{,}246 = 103{,}982 \;\Rightarrow\; \Delta\%_{\text{LFL}} = \frac{112{,}010 - 103{,}982}{103{,}982} = +7.72\%
- **Motion suggestion**: Authoritative `reveal` transition; stage the headline `+19.50%` distortion badge first, then perform an authentic `exit_*` retirement/strike of the distortion overlay while sweeping in the `+$10,246M` bridge and revealing/emphasizing the `+7.72%` comparable truth alongside the 8-quarter ETR `50.23%` spike proof.

### Part 4: 管理层待决问题与三项裁决

#### Slide 11 - 三条管理层待决战略问题

- **Audience move**: 完成所有财报可证事实的核验 → 聚焦现有公开口径无法自行收口的三条战略追问，并明确下期需补充的三项交叉数据与严守不虚构责任人的纪律
- **Relationships**: Three parallel board-level open questions (`01 大中华区结构归因` · `02 可穿戴周期 vs 趋势` · `03 服务高集中度敞口`), each pairing an upper clickable question card with a lower non-overlapping missing-disclosure review lens drawer, grounded by a bottom governance discipline line.
- **Composition**: Calm breathing three-column editorial layout on pure white paper — three equal-width columns separated by generous gutters, each split vertically into a crisp hairline-ruled upper interactive question trigger card (`01` / `02` / `03`, free of hyperlinks) and a distinct non-overlapping lower tinted reveal drawer exposing the exact missing data disclosure and board review lens; bottom hairline governance boundary rule.
- **Title**: 三条须由管理层作答的战略问题（点击展开审视透镜）
- **Core message**: 现有公开财报已核清全部表内事实，但大中华区归因、可穿戴拐点性质与服务毛利高集中度敞口三大问题均受限于披露口径，须在董事会补充细分数据收口。
- **Content**:
  - 问题 01（大中华区 · 区域需求 vs 产品组合）：上卡——连续三季环比下滑且 Q4 14,493M 创八季新低，同期日本 +14.57%、亚太其他 +9.91%；下抽屉（点击揭示）——缺失口径：「地区 × 品类」交叉营收数据；审视透镜：区分区域宏观需求走弱与 iPhone/可穿戴单品竞争力变化
  - 问题 02（可穿戴 · 换代周期 vs 趋势见顶）：上卡——全年唯一收缩品类（-3.56% / -1,319M），Q3 探底 -8.56% 后 Q4 急收窄至 -0.32%；下抽屉（点击揭示）——缺失口径：品类内部单品销量与出货口径；审视透镜：判断 Q4 收窄源自新品换代拉动还是需求中枢下移
  - 问题 03（服务引擎 · 集中度与监管敞口）：上卡——服务以 26.23% 收入权重独揽 77.6% 毛利增量与 42.17% 总毛利，而产品毛利率下滑 41 bps；下抽屉（点击揭示）——缺失口径：服务收入细分构成拆分（订阅/授权/应用商店等）；审视透镜：评估高毛利盈利支柱面临的监管、续费与单一渠道集中风险
  - 底部治理边界：口径纪律——公开财报不包含内部责任人与整改到期日，本页严格不虚构，留待董事会现场指派
- **Motion suggestion**: Calm `fade` transition; enter the three upper clickable question control cards in reading order; bind each lower missing-disclosure drawer as a clean interactive `trigger_shape` click-to-reveal target triggered by its matching upper card (non-overlapping bounds, zero hyperlinks on trigger controls).

#### Slide 12 - 三项总裁决与官方财报溯源

- **Audience move**: 从待决追问收束全篇 → 带走「总量健康 / 结构校准 / 风险聚焦」三项可执行裁决、下期必带三项口径清单，以及直达四季度官方 PDF 原件的可点击溯源入口
- **Relationships**: Three equal verdict pillars (`01 总量健康` · `02 结构与口径校准` · `03 风险高度聚焦`) lead into a next-review data checklist strip and four parallel clickable official Apple Newsroom Q1–Q4 PDF provenance links.
- **Composition**: Architectural closing anchor — top editorial header with Apple corporate mark, three generous borderless verdict columns with crisp top color rules (emerald / cobalt / crimson) separated by vertical hairlines, a calm alabaster next-review data checklist strip, and a bottom row of four clickable hairline-framed official PDF link chips plus unit/audit sign-off footer.
- **Closing impact**: Binding takeaway — three concise audited verdicts (`总量健康 +6.43%` · `结构由服务驱动且可比净利 +7.72%` · `风险聚焦大中华与可穿戴`) + three exact data items required for next quarter's board review + four clickable official Apple Newsroom PDF hyperlinks; composition is an adaptable Reference.
- **Title**: 经营复盘三项裁决与官方财报原件溯源
- **Core message**: FY2025 苹果总量稳健、盈利改善高度依赖服务权重且真实净利增长 +7.72%，风险集中于大中华区与可穿戴两处；下期须携带三项交叉口径回到会议室，全部表内数字可一键直达官方 PDF 复核。
- **Content**:
  - 裁决 01（总量健康 · 松绿顶线）：净销售额 416,161M（+6.43%，+25,126M），四季同比全正，Q1 旺季占 29.87% 节奏稳健
  - 裁决 02（结构与口径校准 · 钴蓝顶线）：综合毛利率升至 46.91%（+70 bps）全凭服务驱动（77.6% 毛利增量）；内外口径锚定可比净利 +7.72%（剔除欧盟 $10,246M 税项）
  - 裁决 03（风险高度聚焦 · 砖红顶线）：全表仅大中华区（-3.85%）与可穿戴（-3.56%）两条收缩序列；非弥散失速，高度可定位
  - 下期复盘必带三项口径：1) 地区 × 品类交叉营收 · 2) 可穿戴单品出货口径 · 3) 服务收入细分构成拆分
  - 官方财报原件直达（4 枚原生可点击超链接）：FY25 Q1（2024-12-28）· FY25 Q2（2025-03-29）· FY25 Q3（2025-06-28）· FY25 Q4（2025-09-27，含十二个月年度合计）
  - 底部口径与校验声明：单位统一为百万美元（每股收益为美元）；FY24 各季取自对应 FY25 报表上年同期列；全部分部与品类逐季核平无残差
- **Hyperlinks**:
  - `FY25 Q1 官方 PDF` -> `https://www.apple.com/newsroom/pdfs/fy2025-q1/FY25_Q1_Consolidated_Financial_Statements.pdf`
  - `FY25 Q2 官方 PDF` -> `https://www.apple.com/newsroom/pdfs/fy2025-q2/FY25_Q2_Consolidated_Financial_Statements.pdf`
  - `FY25 Q3 官方 PDF` -> `https://www.apple.com/newsroom/pdfs/fy2025-q3/FY25_Q3_Consolidated_Financial_Statements.pdf`
  - `FY25 Q4 官方 PDF` -> `https://www.apple.com/newsroom/pdfs/fy2025-q4/FY25_Q4_Consolidated_Financial_Statements.pdf`
- **Motion suggestion**: Dignified `uncover` transition; sequentially present the three verdict columns, reveal the next-review checklist band with a clean subtle emphasis, and gently settle the four official PDF provenance links.

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/` (generated via `notes/total.md` and split by `total_md_split.py`)
- **Content**: Grounded strictly in each final slide's visible numbers, charts, tables, and diagrams; include explicit derivation expressions and sheet provenance for every headline ratio, preserving complete accounting-scope honesty (never fabricating internal targets, cross-segment causes, owners, or due dates).
- **Total duration**: 15–18 minutes (approx. 75–95 seconds per analytical slide, 50–60 seconds on cover/closing)
- **Notes style**: Authoritative, conclusion-first board-briefing prose — open each slide with its central verdict, unpack the verified arithmetic smoothly in spoken Chinese, and plant clear narrative transitions to the next slide.
- **Presentation purpose**: 先以九项年度核心指标与四季节奏核清 FY2025 经营全貌，再逐层拆解服务单引擎贡献、五大品类与五大地区分化及大中华区八季走势，进而剖析综合毛利率与费用纪律并还原欧盟一次性税项导致的净利润基数失真，最终沉淀三条须由管理层补充口径方能收口的待决战略问题并附四季度官方财报 PDF 溯源。
