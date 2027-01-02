<!-- ppt-master-schema: design-spec/v1 -->
# 2025 年中国经济数据简报 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 2025 年中国经济数据简报 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 13 |
| Primary Language | zh-CN |
| Target Audience | 宏观经济研究人员、机构投资者、企业决策者与财经媒体读者 |
| Communication Intent | 全面、客观、可核验地呈现国家统计局 2025 年统计公报核心经济与社会发展数据，兼顾现场简报扫读与会后深度查阅 |
| Desired Audience Outcome | 准确把握 2025 年中国经济“总量稳进、结构分化、外贸重构、绿能提速、人口深度老龄化”五维图景，并可直接溯源官方公报与核验 NO DATA 边界 |
| Core Message / Ask / Action | 2025 年中国全年 GDP 达 1,401,879 亿元（+5.0%），服务业与外贸顺差构成增长支柱，新质生产力与光伏发电领跑转型，同时物价承压、房地产投资回调与人口净减 339 万凸显结构挑战；全册忠于公报原值、零推算 |
| Delivery Context | 高密度财经数据新闻简报（现场汇报与会后留存查阅并重，支持封面分篇跳转及末页官方实链与口径核验交互） |
| Artifact Afterlife | 年度宏观经济数据基准参考、研究团队留存文档与原生 DrawingML 数据简报标杆 |
| Reading Mode | text |
| Image Usage | none |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user requirement |
| Custom Animations | enabled — explicit user requirement |
| Narration Audio | disabled — default |
| Required Coverage | 完整覆盖国家统计局 2025 年统计公报 13 页全部原值（GDP 与逐季动能、三次产业、CPI/PPI 与 70 城房价、社零与固投行业分化、对外贸易与九大伙伴、R&D 与新质生产力、人口全景、就业收入五等份与社保、能源转型与降碳），严格保持千分位格式与三处 NO DATA 零推算边界，保留第 13 页官方原文可点击超链接与原生 onClick 口径核验展开面板 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style (Reference)

- **Mode**: briefing
- **Visual style**: custom
- **Visual Style References**: data-journalism, editorial, swiss-minimal
- **Visual Style Behavior**: Authoritative warm-paper financial data-journalism publication combining Financial Times / Economist editorial typography with Swiss-grid rule precision. Fine horizontal and vertical hairlines organize dense multi-column ledgers, charts, and tables directly on warm archival paper with generous breathing margins and zero boxed-card clutter. Serif display titles and lining hero figures pair with crisp neo-grotesque body copy and tabular metrics; semantic color encodes strict data polarity (deep navy authority, pine green expansion, vermilion red contraction, warm amber highlight/boundary) rather than ornament.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF8F4 | Warm archival statistical-communique paper canvas |
| Secondary background | #F1EDE4 | Restrained warm tonal wash for table stripes, ledger headers, and subtle strips |
| Primary | #16324F | Deep navy authority for cover spine, headlines, hero numerals, and primary chart series |
| Accent | #1E6F5C | Pine green semantic marker for positive growth, expansion, and clean-energy momentum |
| Secondary accent | #B83B28 | Vermilion red semantic marker for contraction, price pressure, and demographic decline |
| Body text | #1F2937 | High-contrast charcoal ink for body copy, bullets, and primary table cells |
| Secondary text | #526071 | Muted editorial slate for eyebrows, subtitles, axis labels, and source footers |
| Divider | #D6CFC2 | Warm hairline rules separating editorial columns, ledger rows, and footers |

### Supporting Palette (Reference)

| Role | HEX | Purpose |
| --- | --- | --- |
| Warm amber | #B76E22 | Semantic accent for NO DATA boundary cues, third chart series, and cover spine trim |
| Slate blue | #2E5A84 | Secondary chart series and muted structural emphasis |
| Amber tint | #FBF4E8 | Soft warm-amber wash for NO DATA boundary callouts and verification drawer |
| Vermilion tint | #F9ECE9 | Subtle rose wash highlighting contraction rows or residential price pressure |
| Pine tint | #EBF4F1 | Subtle sage wash highlighting positive structural milestones |
| Surface light | #FFFFFF | Pure paper contrast for high-legibility hero inset panels only when structurally needed |

## IV. Typography System

- **Title stack**: Source Serif 4, Noto Serif SC
- **Body stack**: Inter, Noto Sans SC

### Font Size Hierarchy (Reference)

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 56 |
| Title | 34 |
| Subtitle | 22 |
| Body | 18 |
| Data | 16 |
| Annotation | 14 |
| Footer | 12 |

> SVG authoring rule: always single-quote named families containing spaces or numerals in CSS `font-family` attributes (e.g. `font-family="'Source Serif 4', 'Noto Serif SC'"`, `font-family="'Inter', 'Noto Sans SC'"`, and `'IBM Plex Mono', 'Noto Sans SC'` for URLs/codes). Split hero numeral figures and Chinese units via `<tspan>` for optical balance.

## V. Layout Principles

- **Layout (binding)**: Maintain zero boxed-card clutter across all 13 slides; structure inner data spreads with crisp hairline rules, clean grid alignment, generous paper whitespace, and unboxed native charts and tables resting directly on the warm paper canvas.
- **Layout (binding)**: On Slide 01, render an authoritative statistical-communique front-page masthead featuring the left publication spine, monumental headline, GDP `1,401,879 亿元` / `+5.0%` hero ledger with quarterly trajectory (`Q1 5.4%`–`Q4 4.5%`), four-column core structural indicator strip, and a five-section dark-navy navigation band at the bottom.
- **Layout (binding)**: On Slide 13, include a clickable hyperlink to the official NBS 2025 statistical communique (`https://www.stats.gov.cn/sj/zxfbhjd/202602/t20260228_1962662.html`) and a native PowerPoint `onClick` interactive trigger bar that expands the data verification and `NO DATA` boundary panel.

### Spatial Rhythm & Composition (Reference)

- Consistent editorial safe frame: `x=56..1224` (`width=1168`), inner header band `y=30..108` (part eyebrow, serif headline, right-aligned metadata tags, full-width navy rule at `y=112`), content field `y=128..664`, bottom attribution hairline at `y=674` with source citation left and page index `02 / 13`..`13 / 13` right.
- Visual composition recall (`composition_recall.py` for `cover` and `ending`, `--tone restrained`) surfaced photo-led studies (`B450`, `B527`, `studio:414`, `studio:205`, `C014`, `B485`, `C063`, all requiring `photo_inputs >= 1`), which were intentionally declined due to locked `Image Usage: none` and the statistical-communique masthead mandate.
- Maintain cross-slide Morph continuity via shared top-level structural markers (`morph-spine-rule`, `morph-chapter-accent`) across key thematic transitions without adding decorative clutter.

## VI. Icon Usage Specification (Reference)

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/external-link | Official NBS communique external hyperlink cue on Slide 13 |
| tabler-outline/chevron-down | Expandable onClick trigger indicator on Slide 13 verification bar |
| tabler-outline/shield-check | Data verification and NO DATA boundary badge on Slide 13 |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 03 | chart | `line_chart` | Quarterly GDP YoY trajectory (`Q1 5.4%`–`Q4 4.5%`) with `5.0%` annual reference line and inflection callouts; paired with secondary native `horizontal_bar_chart` for 3-demand growth contribution decomposition |
| Slide 04 | chart | `donut_chart` | Three-industry GDP share (`57.7% / 35.6% / 6.7%`) with centered `1,401,879` total and `show_legend: false` |
| Slide 05 | chart | `column_chart` | CPI 8-category YoY percentage changes (`+9.3%` to `−2.6%`) with `0.0%` baseline reference and extreme callouts |
| Slide 06 | chart | `horizontal_bar_chart` | Sectoral fixed-asset investment YoY divergence (`+9.1%` to `−22.2%`) with `−3.8%` national total reference line |
| Slide 07 | chart | `grouped_bar_chart` | Export vs. import comparison across four key trade categories (`亿元`) |
| Slide 08 | table | `record_table` | Top nine trading partners ranked by export volume (6 columns, right-aligned tabular numerals) |
| Slide 09 | chart | `column_chart` | New-quality productive forces & advanced manufacturing growth rates (`+52.5%` to `+9.2%`) with flagship output callout |
| Slide 10 | table | `hierarchical_table` | Year-end 2025 national population structure (urban/rural, sex, age bands with indented sub-rows) |
| Slide 11 | chart | `horizontal_bar_chart` | Five-quintile per-capita disposable income (`元`) with national mean (`43,377`) and median (`36,231`) reference lines |
| Slide 12 | chart | `column_chart` | Total power generation mix by energy source (`亿千瓦时`) preserving `NO DATA` on clean-energy generation share, paired with aligned YoY growth annotations |

## VIII. Image Resource List

None planned.

## IX. Content Outline

### Part 0: Cover

#### Slide 01 - 2025 年中国经济数据简报

- **Audience move**: Immediately establish official authority, anchor the 2025 headline scale (`1,401,879 亿元 / +5.0%`), and orient readers across the five briefing chapters.
- **Relationships**: membership (four structural coordinates and five briefing chapters under one national annual communique); order (Q1→Q4 quarterly GDP progression).
- **Rhythm**: anchor
- **Cover impact**: Statistical-communique front-page masthead anchored by a full-height deep-navy publication spine with warm-amber hairline trim, monumental serif headline paired with a prominent GDP `1,401,879 亿元` / `+5.0%` hero ledger and quarterly trajectory bar, a four-column core indicator band, and a clickable five-part dark-navy bottom navigation strip.
- **Composition**: Asymmetric editorial front page — full-height left publication spine (`#16324F` + `#B76E22` hairline) frames a top masthead rule; upper-left holds monumental serif title and communique subtitle over quiet archival paper while upper-right elevates the `1,401,879 亿元` GDP hero ledger and Q1–Q4 trajectory track; a full-width hairline separates four evenly spaced structural KPIs below, grounded by a deep-navy five-chapter navigation footer with `#slide-N` jump links.
- **Title**: 2025 年中国经济数据简报
- **Core message**: 2025 年中国全年 GDP 达 1,401,879 亿元（+5.0%），全册严格依据国家统计局 2026 年 2 月 28 日统计公报原值呈现宏观、产业、内外需、创新民生绿能与口径核验五维刻度。
- **Content**:
  - 眉标：国家统计局 · 年度统计公报数据简报；右侧标注：初步统计数 · 2026 年 2 月 28 日发布
  - 主标：2025 年中国经济数据简报；副标：读《中华人民共和国 2025 年国民经济和社会发展统计公报》
  - 导语：严格依据统计公报原值与千分位格式，全景呈现总量坐标、产业物价、内外需分化、新质生产力、人口民生与绿色转型；未发布派生指标一律标注 NO DATA。
  - 核心大数：全年国内生产总值（GDP）`1,401,879` 亿元，比上年增长 `+5.0%`（按不变价格计算）
  - 分季度 GDP 同比增速轨迹：`Q1 5.4%` → `Q2 5.2%` → `Q3 4.8%` → `Q4 4.5%`（全年 `5.0%`）
  - 四大核心结构坐标：第三产业占 GDP 比重 `57.7%`（`+5.4%`，增加值 `808,879` 亿元）；货物进出口顺差 `85,094` 亿元（`+20.4%`，总额 `454,685` 亿元）；常住人口城镇化率 `67.89%`（`+0.89 pp`，总人口 `140,489` 万、`−339` 万）；清洁能源发电量 `42,481` 亿千瓦时（`+14.4%`，太阳能发电 `+39.8%`）
  - 五篇导览（可点击跳转）：一 宏观坐标（`#slide-2`） · 二 产业与物价（`#slide-4`） · 三 内需与外贸（`#slide-6`） · 四 创新民生绿能（`#slide-9`） · 五 脉络口径（`#slide-13`）
- **Hyperlinks**:
  - `一 宏观坐标` → `#slide-2`
  - `二 产业与物价` → `#slide-4`
  - `三 内需与外贸` → `#slide-6`
  - `四 创新民生绿能` → `#slide-9`
  - `五 脉络口径` → `#slide-13`
- **Motion suggestion**: Subtle opening sequence; shared `morph-top-rule` anchors transition into Slide 02.

### Part 1: 一 · 宏观坐标

#### Slide 02 - 六维坐标：2025 全景刻度

- **Audience move**: Equip the reader with the complete six-dimensional macroeconomic dashboard plus four stability anchors on one scannable reference page.
- **Relationships**: membership (six headline macro coordinates plus four macro base anchors defining the 2025 national panorama).
- **Rhythm**: dense
- **Composition**: Hairline-ruled 2×3 Swiss-editorial typographic ledger directly on warm paper (zero boxes): each coordinate is headed by a short colored top accent rule, numbered kicker (`01`–`06`), oversized serif figure with `<tspan>` unit, semantic growth figure, and two-line exact detail; beneath a thin horizontal rule, a four-column macro base strip rests against a left navy bar for instant bottom-line lookup.
- **Title**: 六维坐标：2025 全景刻度
- **Core message**: 2025 年宏观全景由 GDP、人口、城镇化、居民收入、货物外贸与社零消费六维坐标，以及外储、财政、M2 与粮食四项底座共同锚定。
- **Content**:
  - 01 国内生产总值：`1,401,879` 亿元（`+5.0%`；人均 GDP `99,665` 元、`+5.1%`；按不变价格计算）
  - 02 年末全国人口：`140,489` 万人（`−339` 万人；自然增长率 `−2.41‰`；60 岁以上人口占 `23.0%`）
  - 03 常住人口城镇化率：`67.89%`（`+0.89` 个百分点；城镇常住人口 `95,380` 万人）
  - 04 居民人均可支配收入：`43,377` 元（实际增长 `+5.0%`；中位数 `36,231` 元；城乡收入比 `2.31`）
  - 05 货物进出口总额：`454,685` 亿元（`+3.8%`；全年出口 `+6.1%`；贸易顺差 `85,094` 亿元）
  - 06 社会消费品零售总额：`501,202` 亿元（`+3.7%`；实物商品网上零售 `130,923` 亿元，占社零 `26.1%`）
  - 宏观底座四项关键刻度：年末国家外汇储备 `33,579` 亿美元（`+1,555` 亿）；一般公共预算收入 `216,045` 亿元（`−1.7%`）；年末广义货币 M2 余额 `340.3` 万亿元（`+8.5%`）；全年粮食总产量 `71,488` 万吨（`+1.2%`）
- **Motion suggestion**: Morph arrival from Slide 01 via `morph-top-rule`, followed by crisp top-to-bottom ledger reveal.

#### Slide 03 - 总量与动能：逐季走势与需求拉动

- **Audience move**: Trace how the full-year `+5.0%` growth rate unfolded across the four quarters and decomposed across consumption, net exports, and capital formation.
- **Relationships**: order (Q1→Q4 quarterly trajectory); membership (three demand pulls summing to `5.0` percentage points).
- **Rhythm**: dense
- **Composition**: Asymmetric two-column analytical spread — the left column pairs a tight four-row hairline ledger of output and productivity metrics above a native waterfall decomposition of the three demand pulls (`2.6 + 1.6 + 0.8 = 5.0 pp`) and an amber-trimmed `NO DATA` scope note; the wider right canvas gives full visual breathing room to the native quarterly GDP line chart pierced by a horizontal `5.0%` annual reference line and data-coordinate callouts.
- **Title**: 总量与动能：逐季走势与需求拉动
- **Core message**: 2025 年 GDP 逐季呈现“前高后稳”（`5.4%→5.2%→4.8%→4.5%`），最终消费（`2.6 pp`）与净出口（`1.6 pp`）合计拉动 `4.2` 个百分点。
- **Content**:
  - 左侧产出与效率指标：全年国内生产总值（GDP）`1,401,879` 亿元（`+5.0%`）；人均 GDP `99,665` 元（`+5.1%`）；国民总收入（GNI）`1,393,700` 亿元（`+5.1%`）；全员劳动生产率 `184,413` 元/人（`+6.1%`）
  - 三大需求对 `5.0%` 增速拉动分解（百分点）：最终消费 `2.6` + 净出口 `1.6` + 资本形成 `0.8` = `5.0`
  - `NO DATA` 口径边界：公报仅公布三大需求拉动百分点，未公布三项绝对规模，不作推算
  - 分季度 GDP 同比增速（%）：一季度 `5.4%`、二季度 `5.2%`、三季度 `4.8%`、四季度 `4.5%`（全年 `5.0%` 基准参考线）
- **Native-ready**: `gdp-quarterly-trend=yes; demand-pull-bars=yes`
- **Motion suggestion**: Morph continuity from Slide 02 via `morph-chapter-accent`; reveal efficiency ledger, demand waterfall, and quarterly line chart sequentially.

### Part 2: 二 · 产业与物价

#### Slide 04 - 三次产业：农工服结构与内部亮点

- **Audience move**: Understand how services (`57.7%`), industry (`35.6%`), and agriculture (`6.7%`) jointly compose the `1,401,879` 亿元 economy alongside regional distribution.
- **Relationships**: membership (three industries composing national GDP, plus four regional GDPs).
- **Rhythm**: dense
- **Composition**: Editorial chart-plus-dossier spread — left field floats a crisp native donut chart (`show_legend: false`, centered `1,401,879` 亿元 without wrapping) directly on paper; right field stacks three color-indexed industry dossiers separated by hairlines (matching donut slice colors to act as an integrated visual key); bottom hairline band presents the four regional GDPs cleanly across four equal columns.
- **Title**: 三次产业：农工服结构与内部亮点
- **Core message**: 第三产业占 GDP 比重达 `57.7%` 且领增 `+5.4%`，信息软件与规上制造业构成核心内部亮点，四大区域稳健协同。
- **Content**:
  - 三次产业占 GDP 比重（总额 `1,401,879` 亿元）：第三产业 `57.7%`、第二产业 `35.6%`、第一产业 `6.7%`（绝对数按现价、增速按不变价）
  - 第三产业（服务业）：`808,879` 亿元（`+5.4%`）— 信息传输与软件 `+11.1%`、租赁和商务服务 `+10.3%`、批发零售 `+5.0%`、金融业 `+4.5%`、房地产业 `+0.2%`
  - 第二产业（工业与建筑业）：`499,653` 亿元（`+4.5%`）— 全部工业 `416,826` 亿元（`+5.8%`）、规上制造业 `+6.4%`、规上工业利润 `73,982` 亿元（`+0.6%`）、建筑业 `86,425` 亿元（`−1.1%`）
  - 第一产业（农林牧渔业）：`93,347` 亿元（`+3.9%`）— 粮食 `71,488` 万吨（`+1.2%`，增产 `838` 万吨）、猪牛羊禽肉 `10,072` 万吨（`+4.2%`）、水产品 `7,657` 万吨（`+4.1%`）
  - 底栏四大区域 GDP：东部 `730,876` 亿元（`+5.0%`） · 中部 `299,108` 亿元（`+5.2%`） · 西部 `298,750` 亿元（`+5.1%`） · 东北 `65,035` 亿元（`+4.1%`）
- **Native-ready**: `three-industries-share=yes`
- **Motion suggestion**: Chapter transition fade into Part 2; reveal donut chart, three industry dossiers, and regional bottom band.

#### Slide 05 - 物价运行：CPI 持平与生产/资产价格压力

- **Audience move**: Grasp the stark divergence beneath the flat `0.0%` headline CPI alongside upstream PPI contraction and 70-city residential price declines.
- **Relationships**: contrast (positive vs. negative CPI sub-categories; flat consumer prices vs. contracting producer and housing prices).
- **Rhythm**: dense
- **Composition**: Left dominant signed column chart (`cpi-categories-yoy`) plotting all eight CPI categories across a crisp `0.0%` reference baseline with peak (`+9.3%`) and trough (`−2.6%`) callouts; right column stacks the monumental `0.0%` CPI headline metric, a hairline three-row upstream producer-price ledger (`PPI −2.6%`, 购进 `−3.0%`, 农产品 `−3.7%`), and a vermilion-tinted 70-city residential price pressure strip with a proportional `6/6/58` hairline bar.
- **Title**: 物价运行：CPI 持平与生产/资产价格压力
- **Core message**: 全年 CPI 总体持平（`0.0%`）但内部分化显著，PPI（`−2.6%`）及 70 城住宅价格普遍下行反映有效需求与资产端压力。
- **Content**:
  - CPI 八大类同比涨跌幅（%）：其他用品 `+9.3`、衣着 `+1.5`、生活用品 `+0.9`、教育文娱 `+0.8`、医疗保健 `+0.8`、居住 `+0.1`、食品烟酒 `−0.7`、交通通信 `−2.6`
  - 全年 CPI 总水平：`0.0%`（与上年持平；城市 `+0.1%`、农村 `−0.2%`）
  - 生产与上游价格指数（同比）：工业生产者出厂价格（PPI）`−2.6%`、工业生产者购进价格 `−3.0%`、农产品生产者价格 `−3.7%`
  - 2025 年 12 月 70 个大中城市住宅价格：新建商品住宅环比 `6 涨 · 6 平 · 58 降`、同比 `5 涨 · 65 降`；二手住宅环比 `70 城全降`、同比 `70 城全降`
- **Native-ready**: `cpi-categories-yoy=yes`
- **Motion suggestion**: Morph continuity from Slide 04 via `morph-chapter-accent`; reveal signed CPI chart first, then headline CPI, upstream ledger, and housing pressure panel.

### Part 3: 三 · 内需与外贸

#### Slide 06 - 内需双面：消费托底与投资结构分化

- **Audience move**: Contrast resilient consumption growth (`+3.7%`) against contracting fixed-asset investment (`−3.8%`), while seeing the sharp sectoral split from power/software (`+9.1% / +8.8%`) to real estate/construction (`−17.5% / −22.2%`).
- **Relationships**: contrast (resilient retail consumption vs. contracting fixed-asset investment; expanding utility/tech/equipment investment vs. contracting property/construction investment).
- **Rhythm**: dense
- **Composition**: Left column divides vertically with a single warm hairline between the pine-accented Retail Consumption ledger (`501,202 亿元 / +3.7%`) and vermilion-accented Fixed-Asset Investment ledger (`485,186 亿元 / −3.8%`, highlighting equipment purchase `+11.8%` vs. property `−17.2%`); right wide canvas hosts the native signed horizontal diverging bar chart (`fai-sector-growth`) across all 10 sectors with a vertical `−3.8%` national reference line and edge callouts.
- **Title**: 内需双面：消费托底与投资结构分化
- **Core message**: 社会消费品零售总额稳增 `+3.7%` 托底内需，固定资产投资收缩 `−3.8%`，但设备购置（`+11.8%`）与电力/信息投资逆势高增，与地产（`−17.5%`）形成剧烈分化。
- **Content**:
  - 社会消费品零售总额：`501,202` 亿元（`+3.7%`）— 商品 `443,220` 亿元（`+3.8%`）、餐饮 `57,982` 亿元（`+3.2%`）；城镇 `432,972` 亿元（`+3.6%`）、乡村 `68,230` 亿元（`+4.1%`）；实物网零 `130,923` 亿元（`+5.2%`，占社零 `26.1%`）、服务零售 `+5.5%`；居民人均消费 `29,476` 元
  - 固定资产投资（不含农户）：`485,186` 亿元（`−3.8%`）— 全社会固投 `491,109` 亿元（`−3.9%`）、民间投资 `−6.4%`；一产 `+2.3%`、二产 `+2.5%`、三产 `−7.4%`；设备工器具购置逆势 `+11.8%`、基础设施 `−2.2%`、房地产开发 `82,788` 亿元（`−17.2%`，销售面积 `−8.7%`）
  - 分行业固定资产投资（不含农户）增速（%）：电力热力水生产 `+9.1`、信息传输与软件 `+8.8`、金融业 `+7.2`、批发和零售业 `+5.6`、制造业 `+0.6`、全国总计 `−3.8`、水利环保设施 `−8.4`、卫生和社会工作 `−12.3`、房地产业 `−17.5`、建筑业 `−22.2`
- **Native-ready**: `fai-sector-growth=yes`
- **Motion suggestion**: Chapter transition fade into Part 3; reveal consumption block, investment block, then the diverging sectoral bar chart.

#### Slide 07 - 对外贸易：顺差扩张与高技术出口动能

- **Audience move**: Connect the `+20.4%` surge in trade surplus (`85,094` 亿元) to export strength in mechanical/electrical goods, integrated circuits, automobiles, and private enterprises.
- **Relationships**: contrast (exports vs. imports across four trade categories); membership (four headline trade metrics and three export/FDI highlight dossiers).
- **Rhythm**: dense
- **Composition**: Top four-column hairline KPI ribbon anchors total trade, exports, imports, and the `85,094 亿元 (+20.4%)` surplus; below a hairline rule, the left 60% field renders the native grouped column chart (`trade-structure-compare`) comparing export vs. import scale across four categories with callouts on electromechanical (`+8.9%`) and hi-tech (`+8.0%`) export momentum, balanced by three concise hairline-separated highlight blocks on the right (export champions, trade entities/BRI, FDI).
- **Title**: 对外贸易：顺差扩张与高技术出口动能
- **Core message**: 2025 年货物贸易顺差扩大 `+20.4%` 至 `85,094` 亿元，机电与高技术产品出口领跑，民营企业占比达 `57.3%`。
- **Content**:
  - 顶部四核心刻度：进出口总额 `454,685` 亿元（`+3.8%`）、出口额 `269,890` 亿元（`+6.1%`）、进口额 `184,795` 亿元（`+0.5%`）、贸易顺差 `85,094` 亿元（`+20.4%`）
  - 货物进出口分口径对比（单位：亿元）：一般贸易 出口 `176,411` / 进口 `110,650`；机电产品 出口 `164,683`（`+8.9%`） / 进口 `74,069`；高新技术 出口 `67,806`（`+8.0%`） / 进口 `58,844`（`+9.9%`）；加工贸易 出口 `52,633` / 进口 `32,527`
  - 高技术与制造出口亮点：集成电路出口 `14,442` 亿元（`+27.4%`）；汽车（含底盘）出口 `832` 万辆（`+30.0%`，金额 `10,183` 亿元、`+22.0%`）
  - 经营主体与重点通道：民营企业进出口 `260,403` 亿元（`+7.1%`，占 `57.3%`）；共建“一带一路” `236,018` 亿元（`+6.3%`，占 `51.9%`）
  - 利用外资与新设外企：实际使用外资 `7,477` 亿元（`−9.5%`）；新设外商投资企业 `70,392` 家（`+19.1%`）
- **Native-ready**: `trade-structure-compare=yes`
- **Motion suggestion**: Morph continuity from Slide 06 via `morph-chapter-accent`; top KPI ribbon carries forward into Slide 08 regional lookup.

#### Slide 08 - 主要贸易伙伴：区域流向深度重构

- **Audience move**: Inspect exact bilateral export/import volumes and growth rates across China's nine largest trading partners and see ASEAN/EU growth offsetting the US decline.
- **Relationships**: contrast (expanding ASEAN/EU/HK/India trade vs. contracting US/Russia trade); order (ranked descending by export volume).
- **Rhythm**: dense
- **Composition**: Full-width flagship native editorial table (`trade-partners-table`) dominating the upper two-thirds of the canvas with crisp navy header bar, generous row breathing room, right-aligned tabular figures, and subtle semantic tinting highlighting ASEAN/EU expansion and the US `−19.5%` contraction row; a clean three-column hairline editorial synthesis strip sits below covering hedging dynamics, services trade, and statistical scope.
- **Title**: 主要贸易伙伴：区域流向深度重构
- **Core message**: 东盟（`17.6%`）与欧盟（`14.8%`）合计贡献近三成出口并分别增长 `+14.0%` 与 `+9.0%`，有效对冲对美出口 `−19.5%` 下滑。
- **Content**:
  - 原生九大贸易伙伴表（按出口额排序，单位：亿元）：
    - 东盟：出口 `47,596` | `+14.0%` | 占比 `17.6%` | 进口 `27,861` | `−1.0%`
    - 欧盟：出口 `40,071` | `+9.0%` | 占比 `14.8%` | 进口 `19,182` | `+0.1%`
    - 美国：出口 `30,067` | `−19.5%` | 占比 `11.1%` | 进口 `10,000` | `−14.1%`
    - 中国香港：出口 `24,001` | `+16.1%` | 占比 `8.9%` | 进口 `2,266` | `+73.4%`
    - 日本：出口 `11,261` | `+4.1%` | 占比 `4.2%` | 进口 `11,792` | `+6.1%`
    - 韩国：出口 `10,319` | `−0.6%` | 占比 `3.8%` | 进口 `13,379` | `+3.6%`
    - 印度：出口 `9,723` | `+13.4%` | 占比 `3.6%` | 进口 `1,412` | `+10.3%`
    - 俄罗斯：出口 `7,384` | `−9.9%` | 占比 `2.7%` | 进口 `8,924` | `−3.4%`
    - 中国台湾：出口 `5,982` | `+11.8%` | 占比 `2.2%` | 进口 `16,509` | `+6.5%`
  - 底部三栏观察：区域对冲（东盟 `17.6%` + 欧盟 `14.8%` 合占近三成出口，有效对冲对美 `−19.5%`）；服务贸易（全年服务进出口 `80,823` 亿元、`+7.4%`，逆差 `8,287` 亿元）；口径说明（表中港澳台为大陆对其进出口额，口径不含港澳台内部数据）
- **Native-ready**: `trade-partners-table=yes`
- **Motion suggestion**: Morph continuity from Slide 07 via `morph-chapter-accent`; reveal native trade table first, then the three-column bottom observation strip.

### Part 4: 四 · 创新民生绿能

#### Slide 09 - 创新驱动与新质生产力

- **Audience move**: Connect rising R&D intensity (`2.80%`) and patent/contract activity directly to surging output in 3D printing, industrial robots, and new-energy vehicles.
- **Relationships**: link (R&D input & intellectual property base supporting high-growth new-quality manufacturing outputs); order (products/sectors ranked descending by growth rate).
- **Rhythm**: dense
- **Composition**: Left R&D ledger opens with the monumental `2.80%` R&D intensity hero stat paired with space-launch facts (`92 次 / 商业 50 次`), followed by four hairline-separated input/output rows (`R&D 经费`、`基础研究`、`有效发明专利`、`技术合同成交额`); right wide field displays the native column chart (`new-quality-growth`) ranked from `3D 打印设备 +52.5%` down to `装备制造业 +9.2%` with callout highlighting `新能源汽车 1,652.4 万辆`; full-width bottom strip combines digital infrastructure metrics (`软件收入`、`5G 基站与普及率`) alongside an amber-tinted `NO DATA` scope note.
- **Title**: 创新驱动与新质生产力
- **Core message**: 全社会 R&D 强度达 `2.80%`，基础研究增速 `+11.1%`，3D 打印设备（`+52.5%`）、工业机器人（`+28.0%`）与新能源汽车（`+25.1%`）引领制造升级。
- **Content**:
  - 左侧研发账本：全社会 R&D 投入强度 `2.80%`（占 GDP；宇航发射 `92` 次，其中商业发射 `50` 次）；R&D 经费支出 `39,262` 亿元（`+8.1%`）；基础研究经费 `2,778` 亿元（`+11.1%`，占 R&D `7.08%`）；有效发明专利 `631.8` 万件（`+11.1%`，每万人口高价值发明专利 `16` 件）；技术合同成交额 `75,734` 亿元（`+10.8%`）
  - 新质生产力重点产品与制造行业增速（%）：3D 打印设备 `52.5`、发电机组 `37.6`、工业机器人 `28.0`、新能源汽车 `25.1`（产量 `1,652.4` 万辆）、服务机器人 `16.1`、集成电路 `10.9`、高技术制造 `9.4`、装备制造业 `9.2`
  - 底栏数字底座与口径边界：软件业务收入 `154,831` 亿元（`+13.2%`）；5G 基站 `484` 万个 · 互联网普及率 `80.1%`；`NO DATA` 口径说明：公报未公布数字经济总规模，不作推算
- **Native-ready**: `new-quality-growth=yes`
- **Motion suggestion**: Chapter transition fade into Part 4; reveal R&D ledger, growth column chart, then bottom digital-base strip.

#### Slide 10 - 人口全景：总量收缩、老龄化与城镇化

- **Audience move**: Examine the authoritative year-end 2025 demographic hierarchy alongside natural population decline (`−2.41‰`) and urbanization reaching `67.89%`.
- **Relationships**: parent (national total decomposing by urban/rural, sex, and age cohorts); contrast (births `792 万` vs. deaths `1,131 万`).
- **Rhythm**: dense
- **Composition**: Left 62% field presents the clean native hierarchical table (`population-structure-table`) with crisp indentation for sub-classifications and subtle emphasis on the `60 周岁及以上 23.0%` aging threshold; right 35% column stacks three hairline-ruled demographic panels without outer boxes — monumental `−2.41‰` natural growth rate (`净减 339 万人`), a proportional horizontal bar contrasting `792 万` births vs. `1,131 万` deaths, and the pine-accented `67.89%` (`+0.89 pp`) urbanization note clarifying the rounding reconciliation with Table 1 (`67.9%`).
- **Title**: 人口全景：总量收缩、老龄化与城镇化
- **Core message**: 2025 年末全国人口 `140,489` 万人（净减 `339` 万，自然增长率 `−2.41‰`），60 岁以上占比升至 `23.0%`，城镇化率稳步提高至 `67.89%`。
- **Content**:
  - 2025 年末全国人口结构原生分层表（万人 / %）：
    - 全国人口（大陆 31 省区市及军人）：`140,489` | `100.0%`
    - 其中：城镇常住人口：`95,380` | `67.9%`
    - 乡村常住人口：`45,109` | `32.1%`
    - 其中：男性：`71,685` | `51.0%`
    - 女性：`68,804` | `49.0%`
    - 其中：0–15 岁（含不满 16 周岁）：`23,015` | `16.4%`
    - 16–59 岁（劳动年龄人口）：`85,136` | `60.6%`
    - 60 周岁及以上：`32,338` | `23.0%`
    - 其中：65 周岁及以上：`22,365` | `15.9%`
  - 自然变动：全年自然增长率 `−2.41‰`（总人口比上年末净减 `339` 万人）；全年出生人口 `792` 万人（出生率 `5.63‰`） vs 死亡人口 `1,131` 万人（死亡率 `8.04‰`）
  - 城镇化率口径说明：常住人口城镇化率 `67.89%`（比上年末提高 `0.89` 个百分点，公报“一、综合”精确口径；表 1 比重取整列示为 `67.9%`）
- **Native-ready**: `population-structure-table=yes`
- **Motion suggestion**: Morph continuity from Slide 09 via `morph-chapter-accent`; reveal population table, then natural-change metrics and urbanization strip.

#### Slide 11 - 就业、居民收入与社会保障

- **Audience move**: Evaluate employment stability, urban-rural income convergence (`2.31`), five-quintile income dispersion relative to mean/median benchmarks, and universal social-security coverage.
- **Relationships**: contrast (five income quintiles against national mean `43,377 元` and median `36,231 元`; urban vs. rural income growth); membership (four public-service & social-security pillars).
- **Rhythm**: dense
- **Composition**: Left column stacks a hairline-separated Employment ledger (`72,504 万` employed, `1,267 万` urban new jobs, `5.2% / 5.1%` unemployment, `30,115 万` migrant workers) above the Disposable Income summary (`43,377 元 / 实际 +5.0%`, urban/rural split, Engel `29.3%`); right wide canvas presents the native horizontal bar chart (`income-quintiles`) for all five income quintiles (`103,778` to `10,150 元`) sliced by two vertical data-coordinate `reference_lines` marking National Mean (`43,377`) and Median (`36,231`); bottom four-column hairline strip summarizes medical insurance, pension, hospital beds/visits, and education years.
- **Title**: 就业、居民收入与社会保障
- **Core message**: 城镇新增就业 `1,267` 万人、居民人均可支配收入实际增长 `+5.0%` 与 GDP 同步，农村增速（`+6.0%`）快于城镇，五等份收入梯度清晰可察。
- **Content**:
  - 就业与农民工：全国就业人员 `72,504` 万人（城镇 `47,535` 万人，占 `65.6%`）；城镇新增就业 `1,267` 万人（比上年多增 `11` 万人）；城镇调查失业率年均 `5.2%` / 年末 `5.1%`；农民工总量 `30,115` 万人（`+0.5%`，月均收入 `5,075` 元、`+2.3%`）
  - 居民收入与消费：全国居民人均可支配收入 `43,377` 元（实际增长 `+5.0%`，中位数 `36,231` 元、`+4.4%`）；城镇 `56,502` 元（实际 `+4.2%`）、农村 `24,456` 元（实际 `+6.0%`），城乡收入比 `2.31`（缩小 `0.03`）；居民人均消费支出 `29,476` 元（`+4.4%`），恩格尔系数 `29.3%`
  - 全国居民五等份人均可支配收入（元）：高收入组 `103,778`、中间偏上 `55,586`、中间组 `35,536`、中间偏下 `22,702`、低收入组 `10,150`（参照线：全国均值 `43,377` 元、中位数 `36,231` 元）
  - 底部社保与公共服务：基本医疗保险参保 `133,068` 万人（`+406` 万）；基本养老保险参保 `107,599` 万人（`+316` 万）；医疗卫生机构床位 `1,009` 万张 · 总诊疗 `105.8` 亿人次；16–59 岁平均受教育年限 `11.3` 年（义务教育巩固率 `96.1%`）
- **Native-ready**: `income-quintiles=yes`
- **Motion suggestion**: Morph continuity from Slide 10 via `morph-chapter-accent`; reveal left employment/income summary, right five-quintile chart with mean/median guides, then bottom social-security strip.

#### Slide 12 - 能源转型与绿色低碳发展

- **Audience move**: See how clean-energy generation (`42,481` 亿千瓦时, `+14.4%`) and solar surge (`+39.8%`) drove a mirrored `1.8 pp` coal-to-clean shift and `−5.0%` carbon-intensity drop while honoring `NO DATA` on clean-energy generation share.
- **Relationships**: contrast (coal share `−1.8 pp` vs. clean-energy share `+1.8 pp`; thermal `−0.7%` vs. solar `+39.8%`); membership (five power sources composing `105,752.5` 亿千瓦时 total generation).
- **Rhythm**: dense
- **Composition**: Left 54% canvas features the native column chart (`power-generation-mix`) plotting exact absolute generation in `亿千瓦时` (avoiding any unverified percentage derivation) with a callout on Solar (`+39.8%`) and an aligned horizontal YoY growth strip underneath each bar; right 43% column stacks the pine-green Clean Energy Generation hero (`42,481 亿千瓦时 / +14.4%` + capacity stats), a mirrored horizontal proportion pair contrasting Coal (`51.4%, −1.8 pp`) vs. Clean Energy (`30.4%, +1.8 pp`) in total energy consumption (`61.7` 亿吨标煤), carbon/ecology metrics, and the amber-trimmed `NO DATA` boundary note.
- **Title**: 能源转型与绿色低碳发展
- **Core message**: 清洁能源发电量劲增 `+14.4%`（太阳能 `+39.8%`），能源消费呈现煤炭降 `1.8 pp`、清洁能源升 `1.8 pp` 的镜像切换，万元 GDP 碳排下降 `5.0%`。
- **Content**:
  - 全年总发电量 `105,752.5` 亿千瓦时（`+4.8%`）电源构成（单位：亿千瓦时，附同比增速）：火电 `63,271.5`（`−0.7%`）、水电 `14,616.7`（`+2.5%`）、太阳能发电 `11,732.4`（`+39.8%`）、风电 `11,279.2`（`+13.1%`）、核电 `4,852.3`（`+7.6%`）
  - 清洁能源发电与装机：清洁能源发电量合计 `42,481` 亿千瓦时（`+14.4%`）；总发电装机 `389,134` 万千瓦（`+16.1%`），其中太阳能 `120,173` 万千瓦（`+35.4%`）、风电 `64,001` 万千瓦（`+22.9%`）
  - 能源消费结构镜像变动（能源消费总量 `61.7` 亿吨标准煤，`+3.5%`）：煤炭消费占总量比重 `51.4%`（`−1.8 pp`） vs 清洁能源消费占比 `30.4%`（`+1.8 pp`）
  - 降碳与生态环境：万元 GDP 二氧化碳排放 `−5.0%`、万元 GDP 能耗 `−5.1%`；339 个地级及以上城市 PM2.5 平均浓度 `28.0 μg/m³`（`−4.4%`）、空气质量达标率 `72.6%`、地表水优良断面比例 `91.4%`
  - `NO DATA` 口径边界：公报未公布清洁能源占总发电量比重，不作推算
- **Native-ready**: `power-generation-mix=yes`
- **Motion suggestion**: Morph continuity from Slide 11 via `morph-chapter-accent`; reveal generation mix chart first, then clean-energy metrics, consumption mirror bars, and ecology/NO DATA strip.

### Part 5: 五 · 脉络口径

#### Slide 13 - 核心脉络与官方统计口径说明

- **Audience move**: Synthesize all five structural threads of China's 2025 economy and give readers immediate one-click access to the official NBS communique plus an interactive verification drawer confirming data fidelity and `NO DATA` rules.
- **Relationships**: membership (five numbered thematic takeaways summarizing Slides 02–12; three statutory statistical definitions alongside official source link and interactive verification panel).
- **Rhythm**: anchor
- **Composition**: Calm, authoritative closing spread — left 54% lists five numbered (`01`–`05`) hairline-separated editorial takeaways with serif numerals and balanced leading; right 42% anchors three functional verification modules: a clickable navy-bordered Official NBS Source link bar (with `tabler-outline/external-link` icon and direct URL), the three statutory statistical definitions set cleanly on paper, and at bottom-right the interactive deep-navy `onClick` trigger bar (`点击展开：数据原值与 NO DATA 核验原则`) paired with the amber-tinted verification panel (`p13-verify-panel`) that reveals on click in PowerPoint.
- **Title**: 核心脉络与官方统计口径说明
- **Core message**: 2025 年中国经济五条核心脉络清晰交汇，全部数据严格溯源国家统计局官方公报，并附可点击原文实链与原生交互式核验说明。
- **Content**:
  - 左侧五条带数字客观脉络：
    - `01 总量与节奏`：GDP `1,401,879` 亿元（`+5.0%`），最终消费拉动 `2.6 pp`、净出口拉动 `1.6 pp`，逐季前高后稳。
    - `02 物价与内需`：CPI `0.0%` / PPI `−2.6%`，社零 `+3.7%` 托底，固投 `−3.8%` 而设备工器具购置逆势 `+11.8%`。
    - `03 外贸重构`：贸易顺差 `85,094` 亿元（`+20.4%`），东盟（`17.6%`）与欧盟（`14.8%`）有效对冲对美 `−19.5%`。
    - `04 人口与民生`：总人口净减 `339` 万、60 岁以上占 `23.0%`、城镇化率 `67.89%`，基本医保参保 `133,068` 万人。
    - `05 创新与降碳`：R&D 强度达 `2.80%`、太阳能发电大增 `+39.8%`、万元 GDP 二氧化碳排放下降 `5.0%`。
  - 右侧官方出处与可点击超链接：国家统计局官方公报原文（点击直达）— `https://www.stats.gov.cn/sj/zxfbhjd/202602/t20260228_1962662.html`（2026 年 2 月 28 日发布 · 完整统计公报网页版）
  - 三条法定统计口径：口径一：全部数据均为初步统计数；口径二：各项统计均未包括港澳台地区；口径三：部分分项因四舍五入与总计存在微小差异，一律以公报原值为准。
  - 原生 `onClick` 点击展开面板：触发栏「点击展开：数据原值与 NO DATA 核验原则」→ 展开面板「数据核验与零推算边界：全部数值与增速严格对齐国家统计局公报原文，统一千分位呈现不作换算，未发布派生指标一律标注 NO DATA。」
- **Hyperlinks**:
  - `国家统计局官方公报原文（点击直达）` → `https://www.stats.gov.cn/sj/zxfbhjd/202602/t20260228_1962662.html`
- **Motion suggestion**: Fade into closing synthesis; reveal left five takeaways and right official link + definitions automatically, while `p13-verify-panel` binds to `trigger_shape: "p13-verify-trigger"` for native PowerPoint `onClick` reveal.

## X. Speaker Notes Plan (Reference)

- Register: Authoritative, neutral, data-journalism briefing voice (`modes/briefing.md` §3) in Simplified Chinese.
- Structure: 13 concise `# Slide <N>` sections in `notes/total.md` separated by `---`; each slide note opens with the headline metric/scope, highlights key structural contrasts or exact caveats (including all three `NO DATA` boundaries on Slides 03, 09, 12 and the P13 verification interaction), and bridges cleanly to the next page without inventing outside forecasts or policy recommendations.

## Forbidden

- No raster images, web photos, or AI-generated images (user)
- No fabricated, interpolated, or extrapolated figures for NO DATA indicators (user)
- No boxed card clutter or heavy decorative card borders wrapping data sections (user)
