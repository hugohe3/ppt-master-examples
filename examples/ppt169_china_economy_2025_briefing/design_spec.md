<!-- ppt-master-schema: design-spec/v1 -->
# ppt169_china_economy_2025_briefing - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ppt169_china_economy_2025_briefing |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 13 |
| Primary Language | zh-CN |
| Target Audience | Institutional macro-economy researchers, policy analysts, financial executives, and briefed decision-makers reading official annual statistics |
| Communication Intent | Inform and provide a complete, neutral, authoritative statistical reference digest of China's 2025 national economic and social development communique |
| Desired Audience Outcome | Quickly locate, verify, and compare headline 2025 macroeconomic aggregates, structural shifts, contractions, and statutory scope caveats without distortion |
| Core Message / Ask / Action | 2025 China GDP reached 1,401,879 billion yuan (+5.0%), anchored by services (57.7%), trade surplus expansion (+20.4%), high-tech manufacturing, and clean energy (+14.4%), alongside explicit price, fixed-asset investment, and demographic pressures |
| Delivery Context | Reader-led institutional macro briefing and leave-behind reference deck, optionally walked through in executive sessions; calm slide-transition pacing only |
| Artifact Afterlife | Reference archive, internal data verification, and post-session hand-off |
| Reading Mode | text |
| Image Usage | none |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | disabled — explicit user instruction |
| Narration Audio | disabled — default |
| Required Coverage | All 2025 NBS statistical communique aggregates and sub-indicators across GDP, quarterly growth, three industries, prices, consumption vs FAI, foreign trade and 9 partners, R&D and new quality productive forces, population table, employment/income/social security, energy/carbon transition, statutory caveats, honest `NO DATA` boundaries, and clickable official NBS URL |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style (Reference)

- **Mode**: briefing
- **Visual style**: custom
- **Visual Style References**: data-journalism, editorial, swiss-minimal, brutalist
- **Visual Style Behavior**: Publication-grade institutional macro-economics editorial system synthesized from `data-journalism` (calibrated charts, borderless tables, tabular precision, source lines), `editorial` (serif headline authority paired with crisp sans body, hairline column dividers, typographic pull-figures), `swiss-minimal` (strict grid baselines, open negative space, monumental planar tonal anchors), and `brutalist` (select inverted solid-ink dark architectural zones on cover, mid-deck pivot, and closing colophon for structural rhythm). Zero bitmaps; charts, typography, open hairlines, and clean planar surfaces carry the entire visual weight.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF8F4 | Primary warm alabaster editorial paper canvas |
| Secondary background | #F1EFEA | Soft stone-parchment tonal bands and subtle table zebra rows |
| Primary | #162C46 | Dominant sovereign indigo-navy lead hue for titles, primary chart series, hero KPI numerals, and dark structural monoliths |
| Accent | #B83B28 | Restrained cinnabar vermilion complementary accent reserved exclusively for negative contractions, downward inflections, and key threshold lines |
| Secondary accent | #475569 | Deep cool-stone slate for secondary comparison series and neutral hierarchy (shares the neutral-cool axis with Primary; zero green/teal) |
| Body text | #1E293B | Primary charcoal-slate ink for body copy and data table values |
| Secondary text | #526071 | High-contrast cool-stone ink for captions, axis labels, source lines, and scope caveats |
| Divider | #CBD2D9 | Crisp architectural hairline rules and subtle chart gridlines |

### Supporting Palette (Reference)

- **Monochromatic Indigo-Navy & Cool-Stone Ramp**: `#162C46` (lead dark) → `#2F4F72` (secondary lead) → `#475569` (dark neutral) → `#64748B` (mid neutral) → `#94A3B8` (light neutral) → `#CBD5E1` (pale neutral track) — ensures unmistakable grayscale value separation with 0% green, teal, or amber-orange rainbow soup.
- **Dark-Ground Inks (on `#162C46`)**: `#FAF8F4` primary ivory text, `#C7D2DE` secondary silver-slate text, `#334E6E` hairline divider, `#E06C58` large graphic/numeral highlight only.

### AI Image Strategy (Reference)

- **Image Rendering**: none (explicit zero-image briefing).

## IV. Typography System (Reference)

- **Title stack**: `'Source Serif 4', 'Noto Serif SC'`
- **Body stack**: `'Inter', 'Noto Sans SC'`
- **Data / Mono stack**: `'IBM Plex Mono', 'Noto Sans SC'`

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 56 |
| Title | 30 |
| Subtitle | 18 |
| Body | 18 |
| Data | 16 |
| Annotation | 14 |
| Footer | 12 |

## V. Layout Principles

- **Layout (binding)**: Use unboxed editorial data-journalism grouping throughout (whitespace, shared baselines, open hairline `<line>` rules, oversized KPI numerals, borderless editorial tables, and occasional full-bleed tonal/dark zones); never rely on repetitive tinted rectangular cards with thin top or left colored accent stripes.

### Spatial Rhythm and Grid (Reference)

- Standard outer margins `56 px` left/right, `40 px` top eyebrow/masthead zone, `32 px` bottom source/page-number footer zone (`y=678..704`).
- Maintain strict column-baseline alignment across sibling metrics and separate parallel zones with `1 px` `#CBD2D9` hairlines or `2 px` `#162C46` structural spanner rules.
- Reserve full-bleed dark `#162C46` architectural splits for Slide 01 (left cover monolith), Slide 09 (left R&D tonal pivot), and Slide 13 (right official colophon) to pace the 13-slide arc.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/chart-line | Macroeconomic growth and quarterly trajectory |
| tabler-outline/building | Industrial output, construction, and real estate |
| tabler-outline/world | Global trade and international partners |
| tabler-outline/users | Population structure and labor force |
| tabler-outline/bolt | Power generation and electricity mix |
| tabler-outline/bulb | Innovation, R&D intensity, and technology |
| tabler-outline/file-text | Official statistical communique and statutory methodology |
| tabler-outline/external-link | Clickable external NBS source URL |
| tabler-outline/coin | Household income, fiscal revenue, and monetary base |
| tabler-outline/scale | Consumer and producer price indices |
| tabler-outline/shield | Social insurance, healthcare, and public services |
| tabler-outline/leaf | Green transition, carbon intensity, and ecology |
| tabler-outline/cpu | High-tech manufacturing, semiconductors, and robotics |
| tabler-outline/ship | Merchandise exports, imports, and trade surplus |
| tabler-outline/shopping-bag | Retail sales and consumer demand |
| tabler-outline/home | Residential property and urbanization |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 03 | chart | chart/line_chart | Quarterly GDP YoY growth rate (Q1–Q4) with full-year 5.0% reference line |
| Slide 04 | chart | chart/donut_chart | Three-industry GDP composition share (57.7% / 35.6% / 6.7%) |
| Slide 05 | chart | chart/column_chart | Signed CPI 8-category YoY change (+9.3% to −2.6%) |
| Slide 06 | chart | chart/horizontal_bar_chart | Signed FAI YoY growth across 10 industries (+9.1% to −22.2%) |
| Slide 07 | chart | chart/grouped_bar_chart | Export vs Import volume across 4 trade categories (billion yuan) |
| Slide 08 | table | table/record_table | Nine major trading partners ranked by export value (6 columns) |
| Slide 09 | chart | chart/column_chart | New quality productive forces: 8 key product/sector growth rates |
| Slide 10 | table | table/hierarchical_table | 2025 year-end population structure with indented hierarchy |
| Slide 11 | chart | chart/horizontal_bar_chart | Five household income quintiles per-capita disposable income |
| Slide 12 | chart | chart/horizontal_bar_chart | Total power generation breakdown across 5 energy sources |

## VIII. Image Resource List

None planned.

## IX. Content Outline

### Part 1: 一 · 宏观坐标

#### Slide 01 - 2025 年中国经济数据简报

- **Audience move**: Orient the reader immediately to the official NBS 2025 communique authority, headline GDP scale (+5.0%), four structural coordinates, quarterly growth trajectory, and five-part navigation index.
- **Relationships**: Hierarchy from headline GDP aggregate (`1,401,879` 亿元) to four structural pillars and five thematic parts.
- **Rhythm**: anchor
- **Cover impact**: Asymmetric architectural split — a full-bleed deep sovereign indigo-navy left monolith carrying monumental serif display typography, oversized `1,401,879` 亿元 (+5.0%) anchor, and an open quarterly GDP sparkline trajectory, paired against a crisp warm-alabaster right ledger displaying four hairline-ruled structural coordinates and a five-part index bar along the bottom edge.
- **Composition**: Left dark field (`x=0..740`) anchors institutional authority, masthead eyebrow, headline, subtitle, giant GDP figure, and quarterly trajectory (`Q1 5.4% → Q2 5.2% → Q3 4.8% → Q4 4.5%`); right alabaster field (`x=740..1280`) presents four open hairline-ruled structural metrics (服务业 `57.7%`, 贸易顺差 `85,094` 亿, 城镇化率 `67.89%`, 清洁能源发电 `42,481` 亿 kWh); bottom strip displays five-part roadmap. Quiet space stays open above and between horizontal rules with zero enclosed boxes.
- **Title**: 2025 年中国经济数据简报
- **Core message**: 2025 年中国经济数据简报总览：依据国家统计局 2026 年 2 月 28 日发布初步统计公报，呈现全年总量、结构坐标与五篇数据框架。
- **Content**:
  - 眉标：`国家统计局 · 年度统计公报数据简报` · `初步统计数 · 2026 年 2 月 28 日发布`
  - 主标：`2025 年中国经济数据简报`；副标：`读《中华人民共和国 2025 年国民经济和社会发展统计公报》`
  - 核心大数：全年国内生产总值（GDP）`1,401,879` 亿元，比上年增长 `+5.0%`（按不变价格计算）
  - 分季度 GDP 增速轨迹：`Q1 5.4%` → `Q2 5.2%` → `Q3 4.8%` → `Q4 4.5%`（全年 `5.0%`）
  - 四大核心结构坐标：第三产业占 GDP 比重 `57.7%`（`+5.4%`，增加值 `808,879` 亿元）；货物进出口顺差 `85,094` 亿元（`+20.4%`，总额 `454,685` 亿元）；常住人口城镇化率 `67.89%`（`+0.89 pp`，总人口 `140,489` 万、`−339` 万）；清洁能源发电量 `42,481` 亿千瓦时（`+14.4%`，太阳能发电 `+39.8%`）
  - 五篇导览：`一 宏观坐标 · 二 产业与物价 · 三 内需与外贸 · 四 创新民生绿能 · 五 脉络口径`

#### Slide 02 - 六维坐标：2025 全景刻度

- **Audience move**: Equip the reader with a scannable six-dimension annual reference sheet paired with four macroeconomic stability anchors.
- **Relationships**: Parallel comparison across 6 core macro indicators + 4 macro base indicators.
- **Rhythm**: dense
- **Composition**: Open 3×2 editorial ledger separated purely by thin horizontal hairlines and shared vertical gridlines (zero enclosed card frames or colored accent stripes); each cell leads with a restrained monochrome icon, uppercase index, monumental tabular numeral, YoY delta (cinnabar vermilion strictly on contractions), and concise sub-metrics. A full-bleed warm parchment bottom band carries the four macro foundation anchors across four open columns.
- **Title**: 六维坐标：2025 全景刻度
- **Core message**: 2025 年经济、人口、城镇化、收入、外贸与消费六大年度核心指标及外汇、财政、货币、粮食四项宏观底座全景。
- **Content**:
  - 01 国内生产总值：`1,401,879` 亿元（`+5.0%`；人均 GDP `99,665` 元、`+5.1%`）
  - 02 年末全国人口：`140,489` 万人（`−339` 万人；自然增长率 `−2.41‰`；60 岁以上占 `23.0%`）
  - 03 常住人口城镇化率：`67.89%`（`+0.89` 个百分点；城镇常住人口 `95,380` 万人）
  - 04 居民人均可支配收入：`43,377` 元（实际增长 `+5.0%`；中位数 `36,231` 元；城乡收入比 `2.31`）
  - 05 货物进出口总额：`454,685` 亿元（`+3.8%`；出口 `+6.1%`；顺差 `85,094` 亿元）
  - 06 社会消费品零售总额：`501,202` 亿元（`+3.7%`；实物网零 `130,923` 亿元，占 `26.1%`）
  - 四项宏观底座：年末国家外汇储备 `33,579` 亿美元（`+1,555` 亿）；一般公共预算收入 `216,045` 亿元（`−1.7%`）；年末广义货币 M2 余额 `340.3` 万亿元（`+8.5%`）；全年粮食总产量 `71,488` 万吨（`+1.2%`）

#### Slide 03 - 总量与动能：逐季走势与需求拉动

- **Audience move**: Connect full-year GDP and productivity efficiency on the left to the three-demand contribution breakdown and the moderating quarterly pace on the right.
- **Relationships**: Cause/composition (three demand drivers summing to 5.0 pp) paired with temporal order (Q1–Q4 GDP trajectory).
- **Rhythm**: breathing
- **Composition**: Clean asymmetric two-column spread split by one full-height vertical hairline rule: left column stacks four hairline-ruled efficiency metrics above a solid proportional three-segment contribution bar (consumption `2.6` + net exports `1.6` + capital formation `0.8` = `5.0 pp`) and its honest `NO DATA` caveat; right column gives commanding whitespace to the native quarterly GDP line chart with a dashed `5.0%` full-year baseline in cinnabar vermilion.
- **Title**: 总量与动能：逐季走势与需求拉动
- **Core message**: 2025 年宏观效率指标、三大需求对 5.0% 增速的拉动贡献及分季度 GDP 同比增速轨迹。
- **Native-ready**: `gdp-quarterly-trend=yes`
- **Content**:
  - 左侧效率指标：全年 GDP `1,401,879` 亿元（`+5.0%`）；人均 GDP `99,665` 元（`+5.1%`）；国民总收入（GNI）`1,393,700` 亿元（`+5.1%`）；全员劳动生产率 `184,413` 元/人（`+6.1%`）
  - 三大需求对 5.0% 增速拉动分解（百分点）：最终消费 `2.6` + 净出口 `1.6` + 资本形成 `0.8` = `5.0`；口径注：`NO DATA`（公报未公布三项绝对规模，不作推算）
  - 原生折线图 `gdp-quarterly-trend`：分季度 GDP 同比增速（%）：一季度 `5.4%`、二季度 `5.2%`、三季度 `4.8%`、四季度 `4.5%`（全年 `5.0%` 基准参考线）

### Part 2: 二 · 产业与物价

#### Slide 04 - 三次产业：农工服结构与内部亮点

- **Audience move**: Present the three-industry GDP structure alongside internal growth drivers across services, manufacturing, construction, agriculture, and the four macro regions.
- **Relationships**: Part-to-whole composition (three industries = 100%) linked to sub-sector明细 and four-region parallel totals.
- **Rhythm**: dense
- **Composition**: Left stage (`x=56..496`) centers a clean monochromatic native donut chart (`57.7% / 35.6% / 6.7%`) with total GDP centered inside the ring; right editorial ledger (`x=536..1224`) stacks three open hairline-separated strata led by oversized percentage numerals and sub-sector growth highlights; bottom spanner rule hosts the four regional GDP totals in four flush-left columns.
- **Title**: 三次产业：农工服结构与内部亮点
- **Core message**: 2025 年三次产业占 GDP 比重、各产业内部重点行业增速及东中西部与东北四大区域经济总量。
- **Native-ready**: `gdp-three-industries=yes`
- **Content**:
  - 原生环形图 `gdp-three-industries`：2025 年三次产业占 GDP 比重（总额 `1,401,879` 亿元）：第三产业 `57.7%`、第二产业 `35.6%`、第一产业 `6.7%`
  - 第三产业（服务业）：`808,879` 亿元（`+5.4%`）— 信息传输与软件 `+11.1%`、租赁和商务服务 `+10.3%`、批发零售 `+5.0%`、金融业 `+4.5%`、房地产业 `+0.2%`
  - 第二产业（工业与建筑业）：`499,653` 亿元（`+4.5%`）— 全部工业 `416,826` 亿（`+5.8%`）、规上制造业 `+6.4%`、规上工业利润 `73,982` 亿（`+0.6%`）、建筑业 `86,425` 亿（`−1.1%`）
  - 第一产业（农林牧渔业）：`93,347` 亿元（`+3.9%`）— 粮食 `71,488` 万吨（`+1.2%`，增产 `838` 万吨）、猪牛羊禽肉 `10,072` 万吨（`+4.2%`）、水产品 `7,657` 万吨（`+4.1%`）
  - 底栏四大区域 GDP（绝对数按现价、增速按不变价）：东部 `730,876` 亿（`+5.0%`）· 中部 `299,108` 亿（`+5.2%`）· 西部 `298,750` 亿（`+5.1%`）· 东北 `65,035` 亿（`+4.1%`）

#### Slide 05 - 物价运行：CPI 持平与生产/资产价格压力

- **Audience move**: Contrast flat headline CPI (`0.0%`) and its eight-category dispersion against persistent upstream producer price deflation and 70-city housing price contraction.
- **Relationships**: Contrast across positive vs negative CPI categories, paired with parallel upstream PPI and 70-city housing indicators.
- **Rhythm**: breathing
- **Composition**: Left dominant field (`x=56..776`) displays the native signed vertical column chart for the 8 CPI categories (indigo/stone above zero, cinnabar vermilion below zero); right editorial sidebar (`x=812..1224`) opens with a monumental `0.0%` CPI numeral, descends through a hairline-ruled upstream PPI/purchase/farm-price ledger in vermilion, and closes with compact proportional native breadth bars for 70-city new and secondhand home prices.
- **Title**: 物价运行：CPI 持平与生产/资产价格压力
- **Core message**: 2025 年居民消费价格八大类涨跌分化、工业与农产品上游价格同比下行及 12 月 70 城住宅价格运行态势。
- **Native-ready**: `cpi-eight-categories=yes`
- **Content**:
  - 原生柱状图 `cpi-eight-categories`：CPI 八大类同比涨跌幅（%）：其他用品 `+9.3`、衣着 `+1.5`、生活用品 `+0.9`、教育文娱 `+0.8`、医疗保健 `+0.8`、居住 `+0.1`、食品烟酒 `−0.7`、交通通信 `−2.6`
  - 全年 CPI 总水平：`0.0%`（与上年持平；城市 `+0.1%`、农村 `−0.2%`）
  - 生产与上游价格指数（同比）：工业生产者出厂价格（PPI）`−2.6%`、工业生产者购进价格 `−3.0%`、农产品生产者价格 `−3.7%`
  - 2025 年 12 月 70 个大中城市住宅价格：新建商品住宅环比 `6 涨 · 6 平 · 58 降`、同比 `5 涨 · 65 降`；二手住宅环比 `70 城全降`、同比 `70 城全降`

### Part 3: 三 · 内需与外贸

#### Slide 06 - 内需双面：消费托底与投资结构分化

- **Audience move**: Juxtapose steady retail consumption growth (`+3.7%`) against overall fixed-asset investment contraction (`−3.8%`) and stark cross-industry dispersion from power/IT/equipment growth to property/construction decline.
- **Relationships**: Contrast between consumption resilience and investment contraction; rank order of 10 FAI sectors across positive and negative regimes.
- **Rhythm**: dense
- **Composition**: Left column (`x=56..556`) sets up a clean horizontal division with one bold mid-height rule separating Consumption (`501,202` 亿 `+3.7%`) above and Fixed-Asset Investment (`485,186` 亿 `−3.8%`) below — pure hairline typographic ledgers with zero box borders; right column (`x=586..1224`) gives wide horizontal breathing room to the native signed diverging bar chart across 10 industries (`+9.1%` to `−22.2%`), contrasting deep indigo/slate positives against cinnabar vermilion contractions.
- **Title**: 内需双面：消费托底与投资结构分化
- **Core message**: 2025 年社会消费品零售总额稳步增长与固定资产投资总量回调、行业显著分化的内需运行格局。
- **Native-ready**: `fai-sector-growth=yes`
- **Content**:
  - 社会消费品零售总额：`501,202` 亿元（`+3.7%`）— 商品 `443,220` 亿（`+3.8%`）、餐饮 `57,982` 亿（`+3.2%`）；城镇 `432,972` 亿（`+3.6%`）、乡村 `68,230` 亿（`+4.1%`）；实物网零 `130,923` 亿（`+5.2%`，占社零 `26.1%`）、服务零售 `+5.5%`；人均消费 `29,476` 元
  - 固定资产投资（不含农户）：`485,186` 亿元（`−3.8%`）— 全社会固投 `491,109` 亿（`−3.9%`）、民间投资 `−6.4%`；一产 `+2.3%`、二产 `+2.5%`、三产 `−7.4%`；设备工器具购置逆势 `+11.8%`、基础设施 `−2.2%`、房地产开发 `82,788` 亿（`−17.2%`，销售面积 `−8.7%`）
  - 原生正负横向条形图 `fai-sector-growth`：分行业固定资产投资（不含农户）增速（%）：电力热力水生产 `+9.1`、信息传输与软件 `+8.8`、金融业 `+7.2`、批发和零售业 `+5.6`、制造业 `+0.6`、全国总计 `−3.8`、水利环保设施 `−8.4`、卫生和社会工作 `−12.3`、房地产业 `−17.5`、建筑业 `−22.2`

#### Slide 07 - 对外贸易：顺差扩张与高技术出口动能

- **Audience move**: Lay out aggregate trade expansion (`+20.4%` surplus), export-vs-import composition across four regimes, high-tech product leaders, enterprise channels, and FDI trends.
- **Relationships**: Parallel comparison of export vs import across 4 trade categories; grouped breakdown of export drivers, trade channels, and foreign investment.
- **Rhythm**: dense
- **Composition**: Top spanner band (`y=114..206`) presents four open hairline-ruled trade headline figures across the full canvas width (with `85,094` 亿 `+20.4%` surplus visually weighted in sovereign indigo); lower-left (`x=56..776`) carries the native grouped column chart comparing Export (`#162C46`) vs Import (`#94A3B8`) across 4 trade categories; lower-right (`x=808..1224`) stacks three hairline-divided editorial briefs for High-Tech Products, Trade Entities/BRI, and Foreign Direct Investment.
- **Title**: 对外贸易：顺差扩张与高技术出口动能
- **Core message**: 2025 年货物贸易顺差扩大 20.4%，机电、集成电路与汽车拉动出口增长，民营企业与“一带一路”占比过半。
- **Native-ready**: `trade-category-comparison=yes`
- **Content**:
  - 顶部四核心刻度：进出口总额 `454,685` 亿元（`+3.8%`）、出口额 `269,890` 亿元（`+6.1%`）、进口额 `184,795` 亿元（`+0.5%`）、贸易顺差 `85,094` 亿元（`+20.4%`）
  - 原生分组柱状图 `trade-category-comparison`：货物进出口分口径对比（亿元）：一般贸易（出口 `176,411` / 进口 `110,650`）、机电产品（出口 `164,683` `+8.9%` / 进口 `74,069`）、高新技术（出口 `67,806` `+8.0%` / 进口 `58,844` `+9.9%`）、加工贸易（出口 `52,633` / 进口 `32,527`）
  - 右侧亮点与外资：集成电路出口 `14,442` 亿（`+27.4%`）、汽车（含底盘）出口 `832` 万辆（`+30.0%`，金额 `10,183` 亿元、`+22.0%`）；民营企业进出口 `260,403` 亿（`+7.1%`，占 `57.3%`）、共建“一带一路” `236,018` 亿（`+6.3%`，占 `51.9%`）；实际使用外资 `7,477` 亿（`−9.5%`）、新设外企 `70,392` 家（`+19.1%`）

#### Slide 08 - 主要贸易伙伴：区域流向深度重构

- **Audience move**: Enable exact tabular lookup across China's nine largest trading partners ranked by export value, highlighting the ASEAN/EU expansion offsetting the US contraction, plus service trade context.
- **Relationships**: Ordered record matrix (9 partners × 6 fields) linked to bottom structural trade observations.
- **Rhythm**: dense
- **Composition**: Single commanding full-width borderless native record table (`x=56..1224, y=132..556`) with crisp sovereign-indigo header bar, whisper-subtle zebra banding, right-aligned tabular figures, generous column widths eliminating single-character wraps, and a subtle vermilion row tint marking the US contraction (`−19.5%`); below a thin horizontal rule (`y=580..662`), three open equal columns deliver regional offset, service trade, and scope caveats.
- **Title**: 主要贸易伙伴：区域流向深度重构
- **Core message**: 2025 年中国对九大主要贸易伙伴进出口规模、增速及占比完整对照，以及服务贸易收支概况。
- **Native-ready**: `trade-partners-table=yes`
- **Content**:
  - 原生表格 `trade-partners-table`（九大贸易伙伴按出口额排序，右对齐等宽数字，零孤字折行）：
    - 东盟：出口 `47,596` 亿（`+14.0%`，占 `17.6%`）| 进口 `27,861` 亿（`−1.0%`）
    - 欧盟：出口 `40,071` 亿（`+9.0%`，占 `14.8%`）| 进口 `19,182` 亿（`+0.1%`）
    - 美国：出口 `30,067` 亿（`−19.5%`，占 `11.1%`）| 进口 `10,000` 亿（`−14.1%`）
    - 中国香港：出口 `24,001` 亿（`+16.1%`，占 `8.9%`）| 进口 `2,266` 亿（`+73.4%`）
    - 日本：出口 `11,261` 亿（`+4.1%`，占 `4.2%`）| 进口 `11,792` 亿（`+6.1%`）
    - 韩国：出口 `10,319` 亿（`−0.6%`，占 `3.8%`）| 进口 `13,379` 亿（`+3.6%`）
    - 印度：出口 `9,723` 亿（`+13.4%`，占 `3.6%`）| 进口 `1,412` 亿（`+10.3%`）
    - 俄罗斯：出口 `7,384` 亿（`−9.9%`，占 `2.7%`）| 进口 `8,924` 亿（`−3.4%`）
    - 中国台湾：出口 `5,982` 亿（`+11.8%`，占 `2.2%`）| 进口 `16,509` 亿（`+6.5%`）
  - 底部观察：东盟（`17.6%`）与欧盟（`14.8%`）合占近三成出口，有效对冲对美 `−19.5%`；全年服务进出口 `80,823` 亿（`+7.4%`，逆差 `8,287` 亿）；口径不含港澳台内部数据

### Part 4: 四 · 创新民生绿能

#### Slide 09 - 创新驱动与新质生产力

- **Audience move**: Pivot visually into the structural growth chapter by pairing R&D input intensity (`2.80%`) with rapid high-tech output expansion and digital infrastructure scale.
- **Relationships**: Input-to-output pairing (R&D ledger on left dark zone → ranked product/sector growth chart on right light zone) plus digital foundation metrics.
- **Rhythm**: dense
- **Composition**: Mid-deck narrative tonal pivot — left full-height solid sovereign indigo-navy architectural monolith (`x=0..456`) displays monumental ivory `2.80%` R&D intensity and four hairline-divided innovation metrics; right warm alabaster field (`x=456..1280`) presents the page title, a crisp native vertical column chart (`new-quality-growth`) using monochromatic sovereign-indigo to cool-stone luminance steps across 8 ranked growth sectors (`+52.5%` to `+9.2%`), and an open bottom hairline strip carrying digital foundation stats plus the `NO DATA` caveat for digital-economy total scale.
- **Title**: 创新驱动与新质生产力
- **Core message**: 2025 年全社会研发投入强度达 2.80%，3D 打印、工业机器人与新能源汽车领跑新质生产力制造增长。
- **Native-ready**: `new-quality-growth=yes`
- **Content**:
  - 左侧研发账本：全社会 R&D 投入强度 `2.80%`（占 GDP；宇航发射 `92` 次，其中商业 `50` 次）；R&D 经费支出 `39,262` 亿（`+8.1%`）；基础研究经费 `2,778` 亿（`+11.1%`，占 R&D `7.08%`）；有效发明专利 `631.8` 万件（`+11.1%`，每万人口高价值发明专利 `16` 件）；技术合同成交额 `75,734` 亿（`+10.8%`）
  - 原生柱状图 `new-quality-growth`：新质生产力重点产品与制造行业增速（%）：3D 打印设备 `52.5`、发电机组 `37.6`、工业机器人 `28.0`、新能源汽车 `25.1`（产量 `1,652.4` 万辆）、服务机器人 `16.1`、集成电路 `10.9`、高技术制造 `9.4`、装备制造业 `9.2`
  - 底栏数字底座：软件业务收入 `154,831` 亿（`+13.2%`）、5G 基站 `484` 万个 · 互联网普及率 `80.1%`；口径说明：`NO DATA`（公报未公布数字经济总规模）

#### Slide 10 - 人口全景：总量收缩、老龄化与城镇化

- **Audience move**: Deliver the complete NBS Table 1 demographic hierarchy on the left while visually spotlighting natural population contraction (`−2.41‰`) and urbanization (`67.89%`) on the right.
- **Relationships**: Parent-child hierarchical breakdown (national total → urban/rural, sex, age cohorts, 65+ nested under 60+) paired with natural change contrast (births vs deaths).
- **Rhythm**: dense
- **Composition**: Left dominant ledger (`x=56..776`) holds the borderless native `hierarchical_table` (`population-structure-table`) with genuine three-level row indentation and right-aligned tabular figures; right editorial column (`x=812..1224`) separated by a single vertical hairline stacks two monumental typographic callouts — cinnabar vermilion `−2.41‰` paired with a solid proportional birth (`792` 万) vs death (`1,131` 万) visual bar pair, followed below a crisp rule by sovereign indigo `67.89%` (`+0.89 pp`) and the explicit `67.89%` vs `67.9%` rounding provenance note.
- **Title**: 人口全景：总量收缩、老龄化与城镇化
- **Core message**: 2025 年末全国人口结构分层表、自然增长率 −2.41‰ 的出生与死亡对照，以及 67.89% 常住人口城镇化率。
- **Native-ready**: `population-structure-table=yes`
- **Content**:
  - 原生层级表格 `population-structure-table`（2025 年末全国人口结构表，零孤字折行）：
    - 全国人口（大陆 31 省区市及军人）：`140,489` 万人 | `100.0%`
    - 其中：城镇常住人口：`95,380` 万人 | `67.9%`
    - 乡村常住人口：`45,109` 万人 | `32.1%`
    - 其中：男性：`71,685` 万人 | `51.0%`
    - 女性：`68,804` 万人 | `49.0%`
    - 其中：0–15 岁（含不满 16 周岁）：`23,015` 万人 | `16.4%`
    - 16–59 岁（劳动年龄人口）：`85,136` 万人 | `60.6%`
    - 60 周岁及以上：`32,338` 万人 | `23.0%`
    - 其中：65 周岁及以上：`22,365` 万人 | `15.9%`
  - 右侧自然变动与城镇化：全年自然增长率 `−2.41‰`（总人口净减 `339` 万人）；全年出生 `792` 万人（出生率 `5.63‰`）vs 死亡 `1,131` 万人（死亡率 `8.04‰`）；常住人口城镇化率 `67.89%`（`+0.89` 个百分点，公报“一、综合”口径；表 1 取整 `67.9%`）

#### Slide 11 - 就业、居民收入与社会保障

- **Audience move**: Connect labor-market stability and urban-rural income convergence to the five-quintile distribution span and nationwide social-safety-net coverage.
- **Relationships**: Parallel employment/income ledger paired with ordered 5-quintile rank comparison and 4-column social security foundation.
- **Rhythm**: dense
- **Composition**: Upper-left (`x=56..576`) arranges Employment and Household Income across two open hairline-divided editorial sections (zero gray card frames); upper-right (`x=612..1224`) displays the native horizontal bar chart (`income-quintiles`) for the five income quintiles in stepped sovereign-indigo to cool-stone tones (`103,778` down to `10,150` 元); bottom full-bleed warm parchment band (`y=556..666`) anchors the four social security and public service pillars cleanly across four open columns.
- **Title**: 就业、居民收入与社会保障
- **Core message**: 2025 年城镇就业与农民工规模、居民可支配收入五等份分布、城乡收入比收敛及基本医保养老公共服务覆盖。
- **Native-ready**: `income-quintiles=yes`
- **Content**:
  - 左侧就业与收入：全国就业 `72,504` 万人（城镇 `47,535` 万，占 `65.6%`）、城镇新增就业 `1,267` 万（多增 `11` 万）、调查失业率年均 `5.2%` / 年末 `5.1%`、农民工 `30,115` 万（`+0.5%`，月均 `5,075` 元、`+2.3%`）；居民人均可支配收入 `43,377` 元（实际 `+5.0%`，中位数 `36,231` 元、`+4.4%`；城镇 `56,502` 实际 `+4.2%`、农村 `24,456` 实际 `+6.0%`，城乡比 `2.31` 缩小 `0.03`）；人均消费 `29,476` 元（`+4.4%`），恩格尔系数 `29.3%`
  - 原生横向条形图 `income-quintiles`：全国居民五等份人均可支配收入（元）：高收入组 `103,778`、中间偏上 `55,586`、中间组 `35,536`、中间偏下 `22,702`、低收入组 `10,150`
  - 底部社保与公共服务：基本医保参保 `133,068` 万人（`+406` 万）、基本养老参保 `107,599` 万人（`+316` 万）、医疗床位 `1,009` 万张 · 总诊疗 `105.8` 亿人次、16–59 岁平均受教育年限 `11.3` 年（义务教育巩固率 `96.1%`）

#### Slide 12 - 能源转型与绿色低碳发展

- **Audience move**: Show electricity generation mix (still thermal-anchored yet surging in solar/wind), clean-energy capacity expansion, the exact ±1.8 pp coal-vs-clean consumption mirror shift, and carbon/ecology progress with honest `NO DATA` boundaries.
- **Relationships**: Composition/rank of 5 power generation sources paired with mirrored energy-consumption shift (`−1.8 pp` coal vs `+1.8 pp` clean) and parallel environmental outcomes.
- **Rhythm**: dense
- **Composition**: Left stage (`x=56..668`) features the native horizontal bar chart (`power-generation-mix`) comparing 5 generation sources (`105,752.5` 亿 kWh total), styling receding thermal power (`−0.7%`) in cool stone `#94A3B8` while lifting solar (`+39.8%`) and clean sources in sovereign indigo tones (`#162C46` / `#2F4F72` / `#475569` / `#64748B`), with clean YoY growth rate annotations; right editorial column (`x=704..1224`) pairs the monumental `42,481` 亿 kWh (`+14.4%`) clean-energy headline, a solid proportional twin-bar visualization of the `±1.8 pp` coal-vs-clean energy consumption shift, and hairline-ruled carbon/PM2.5/water metrics; bottom note visibly marks the `NO DATA` boundary.
- **Title**: 能源转型与绿色低碳发展
- **Core message**: 2025 年总发电量电源结构、清洁能源发电与装机高增、能源消费煤降洁升镜像变动及降碳生态指标。
- **Native-ready**: `power-generation-mix=yes`
- **Content**:
  - 原生横向条形图 `power-generation-mix`：全年总发电量 `105,752.5` 亿千瓦时（`+4.8%`）电源构成（亿千瓦时）：火电 `63,271.5`（`−0.7%`）、水电 `14,616.7`（`+2.5%`）、太阳能发电 `11,732.4`（`+39.8%`）、风电 `11,279.2`（`+13.1%`）、核电 `4,852.3`（`+7.6%`）
  - 右侧转型指标：清洁能源发电量合计 `42,481` 亿千瓦时（`+14.4%`）；总装机 `389,134` 万千瓦（`+16.1%`），其中太阳能 `120,173` 万千瓦（`+35.4%`）、风电 `64,001` 万千瓦（`+22.9%`）
  - 能源消费结构镜像变动（总消费 `61.7` 亿吨标煤，`+3.5%`）：煤炭消费占比 `51.4%`（`−1.8 pp`）vs 清洁能源占比 `30.4%`（`+1.8 pp`）
  - 降碳与生态：万元 GDP 二氧化碳排放 `−5.0%`、万元 GDP 能耗 `−5.1%`；339 城 PM2.5 `28.0 μg/m³`（`−4.4%`）、达标率 `72.6%`、地表水优良断面 `91.4%`；注：`NO DATA`（公报未公布清洁能源占总发电量比重，不作推算）

### Part 5: 五 · 脉络口径

#### Slide 13 - 核心脉络与官方统计口径说明

- **Audience move**: Close the briefing with five objective, number-backed structural threads on the left and verifiable statutory provenance, clickable official NBS URL, and explicit `NO DATA` audit principles on the right.
- **Relationships**: Ordered 5-point synthesis (01–05) paired with authoritative source verification and three statutory caveats.
- **Rhythm**: anchor
- **Composition**: Architectural closing bookend echoing Slide 01 in reverse — left warm alabaster editorial field (`x=56..748`) presents five hairline-separated numbered threads (`01`–`05`) led by oversized tabular serif indices (zero boxed cards); right full-bleed sovereign indigo-navy monolith (`x=786..1280`) anchors the clickable official NBS link button, three numbered statutory caveats, and a clean static editorial verification block stating the raw-value & `NO DATA` zero-extrapolation principle (all permanently visible with zero per-object click animations).
- **Title**: 核心脉络与官方统计口径说明
- **Core message**: 2025 年中国经济五大客观数据脉络总汇、国家统计局官方公报原文实链及三条法定统计与 NO DATA 核验口径。
- **Hyperlinks**: `国家统计局 2026-02-28 官方公报原文` → `https://www.stats.gov.cn/sj/zxfbhjd/202602/t20260228_1962662.html`
- **Content**:
  - 左侧五条带数字客观脉络：
    - 01 总量与节奏：GDP `1,401,879` 亿（`+5.0%`），消费拉动 `2.6 pp` + 净出口 `1.6 pp` + 资本形成 `0.8 pp`；逐季 `5.4% → 5.2% → 4.8% → 4.5%`
    - 02 物价与内需：CPI `0.0%` / PPI `−2.6%`；社零 `501,202` 亿（`+3.7%`）vs 固投 `485,186` 亿（`−3.8%`），设备购置逆势 `+11.8%`
    - 03 外贸重构：货物顺差 `85,094` 亿（`+20.4%`）；东盟（`17.6%`）与欧盟（`14.8%`）扩张有效对冲对美 `−19.5%`
    - 04 人口与民生：年末人口 `140,489` 万（`−339` 万），60+ 占 `23.0%`；城镇化 `67.89%`；医保参保 `133,068` 万、人均可支配收入实际 `+5.0%`
    - 05 创新与降碳：R&D 投入强度 `2.80%`；太阳能发电 `+39.8%`、清洁能源发电 `42,481` 亿千瓦时（`+14.4%`）；万元 GDP 碳排 `−5.0%`
  - 右侧官方出处、法定口径与核验原则：
    - 官方原文可点击实链：`https://www.stats.gov.cn/sj/zxfbhjd/202602/t20260228_1962662.html`（国家统计局 2026 年 2 月 28 日发布）
    - 法定口径一：全部数据均为初步统计数
    - 法定口径二：各项统计均未包括港澳台地区
    - 法定口径三：部分分项因四舍五入与总计存在微小差异，一律以公报原值为准
    - 数据原值与 NO DATA 核验原则：全部数值与增速严格对齐国家统计局公报原文，统一千分位呈现不作换算，未发布派生指标一律标注 `NO DATA`，绝不推算

## X. Speaker Notes Plan (Reference)

- Plain, factual, briefing-register Simplified Chinese speaker notes (`notes/total.md` split to 13 per-slide `.md` files).
- Each slide's notes follow natural spoken prose (3–5 concise sentences, zero bullets/stage tags): highlight the core structural takeaway, call out decisive positive/negative contrasts and statutory scope caveats, and bridge smoothly to the next slide without reading every table cell verbatim.

## Forbidden

- Do not mix green, teal, or amber-orange alongside indigo-navy and cinnabar vermilion; keep a strict RYB 2-hue sovereign indigo-navy + neutral grayscale + restrained cinnabar vermilion palette (user)
- Do not rely on repetitive tinted rectangular cards with thin top or left colored accent stripes (user)
- No AI-generated images and no web images (user)
- Do not fabricate any macroeconomic figures or extrapolate unpublished derived indicators; preserve honest `NO DATA` scope caveats (user)
- Do not author `animations.json` or per-object entrance/emphasis/path/click animations; keep transitions-only (`-t fade -a none`) (user)
