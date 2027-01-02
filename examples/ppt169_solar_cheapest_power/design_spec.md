<!-- ppt-master-schema: design-spec/v1 -->
# 光伏为什么成了最便宜的电 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 光伏为什么成了最便宜的电 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | 仍按 2020 年前旧价格表评估能源成本的企业决策者、能源投资人及政策与产业分析师 |
| Communication Intent | 以结论先行的金字塔论证回答“光伏为何成为最便宜的新增电源、是否还会继续便宜、何时并不便宜”，并落地 2026 年能源资本配置的四条决策原则 |
| Desired Audience Outcome | 摒弃过时的光伏高价认知，建立“学习率与制造规模—成本迁向储能与并网—电网与消纳真约束”三层分析框架，在决策中纳入 firm LCOE、并网排队、WACC 敏感性与捕获率 |
| Core Message / Ask / Action | 光伏已成为多数市场最便宜的新增电源，但 2021 年后成本曲线已触底回升；2026 年的胜负不再是买便宜组件，而是锁定可调度性、并网位置与消纳空间 |
| Delivery Context | 高管决策汇报与会后深度留存并重的混合场景；纯数据新闻风格，零 AI 生图、零网络图片，全原生可编辑图表与表格 |
| Artifact Afterlife | 会后复核、跨团队传阅与权威来源核查（含可点击外部一手出处链接与原生嵌入 Excel 数据图表） |
| Reading Mode | balanced |
| Image Usage | none |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user explicit |
| Custom Animations | disabled — transition-only |
| Narration Audio | disabled — default |
| Required Coverage | 完整覆盖 G1–G8 证据链与 F001–F090 权威数据；严守 Lazard 与 IRENA 口径分列及 Lazard 2022 缺失断点留白；落脚 2026 年四条决策原则与全量可点击一手来源索引 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme (Reference)

### Theme Style (Reference)

- **Mode**: pyramid
- **Visual style**: custom
- **Visual Style References**: data-journalism, editorial, swiss-minimal, blueprint
- **Visual Style Behavior**: Swiss-clean editorial data-journalism system on crisp cool-alabaster paper (#F7F8FA) punctuated by obsidian-indigo anchor pivots (#0F1C2E), strict modular grid with hairline structural rules instead of card-box grids, authoritative serif-sans-mono typographic contrast, and surgical warm solar-amber accents reserved strictly for focal data marks, geometric solar blades, and high-contrast dark-ground callouts.

### Color Scheme (Reference)

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F7F8FA | Primary crisp cool-alabaster paper canvas |
| Secondary background | #ECEFF4 | Subtle architectural mist surface for sidebars, table headers, and tonal bands |
| Primary | #1B365D | Deep photovoltaic cobalt-indigo lead hue for primary titles, structural bands, and primary data anchors |
| Accent | #E88D14 | Surgical vivid solar amber (RYB complementary warm accent) strictly for solar focal series, graphic bars, icons, and geometric highlights |
| Secondary accent | #2E548A | Mid photovoltaic indigo tonal companion for paired data series and supporting structure |
| Body text | #141923 | Deep carbon editorial ink for light-ground body copy and high-value contrast |
| Secondary text | #4B5565 | Cool architectural slate gray for captions, axis labels, and source citations |
| Divider | #CBD3DF | Fine hairline rules and quiet chart gridlines |

### Supporting Palette (Reference)

- **Dark anchor ground**: `#0F1C2E` (obsidian photovoltaic slate-indigo for Cover P01, Split Pivot P05, and Strategic Decision Climax P13)
- **Dark-ground luminous accent**: `#F5B73B` (high-contrast solar gold strictly on `#0F1C2E` dark grounds, >9.8:1 contrast)
- **Dark-ground secondary ink**: `#B9C7DC` (cool ice-slate body/annotation text on `#0F1C2E`)
- **Neutral chart comparison peers**: `#6E7B8F` (primary neutral comparison series) and `#A8B3C4` (muted peer series) so non-solar technologies stay quiet in value hierarchy without RGB green/red traffic-light soup.

## IV. Typography System (Reference)

- **Title stack**: 'Source Serif 4', 'Noto Serif SC'
- **Body stack**: 'Inter', 'Noto Sans SC'
- **Data stack**: 'IBM Plex Mono', 'Noto Sans SC'

| Purpose | Anchor Size (px) |
| --- | ---: |
| Hero | 56 |
| Title | 30 |
| Subtitle | 18 |
| Body | 16 |
| Data | 14 |
| Annotation | 12 |

## V. Layout Principles (Reference)

- **Grid & Margins**: 12-column Swiss editorial grid (`x=56..1224`, left/right margin 56 px, top header `y=36..118`, main canvas `y=132..656`, quiet footer/source band `y=672..704`).
- **Box Restraint**: Replace boxed card grids with top accent rules, hairline vertical column dividers (`#CBD3DF`), generous whitespace, and clear typographic scale contrast; reserve subtle tonal surfaces (`#ECEFF4`) for distinct editorial sidebars or summary strips.
- **Scale Honesty**: Separate incompatible benchmarks (Lazard vs IRENA, unsubsidized vs ITC/PTC, battery cell price vs standalone LCOS) into clearly bounded visual zones with explicit currency base year and unit headers.
- **Per-Role Geometric Silhouettes**: Adapt restrained recall studies `C003` (quarter-circle solar horizon on Cover P01) and `studio:145` (2×3 aligned slanted photovoltaic panel planes on Decision Climax P13) natively in DrawingML geometry without photography.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| `tabler-outline/sun` | Solar resource / irradiance |
| `tabler-outline/solar-panel-2` | Utility-scale PV / module manufacturing |
| `tabler-outline/battery-3` | Battery storage / LCOS / firming |
| `tabler-outline/bolt` | Power generation / grid dispatch |
| `tabler-outline/building-factory-2` | Industrial manufacturing scale / overcapacity |
| `tabler-outline/trending-down` | Cost reduction / Swanson learning curve |
| `tabler-outline/trending-up` | Cost rebound / WACC sensitivity / surge |
| `tabler-outline/clock` | Interconnection queue wait duration |
| `tabler-outline/world` | Global power share / regional spread |
| `tabler-outline/alert-circle` | Methodology warning / boundary condition |
| `tabler-outline/scale` | Benchmark comparison / capital allocation decision |
| `tabler-outline/link` | Clickable primary-source reference link |
| `tabler-outline/grid-dots` | Transmission network / curtailment / integration |
| `tabler-outline/chart-bar` | Quantitative evidence / LCOE benchmark |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P03 | chart | `chart/line_chart` | Lazard 2009–2026 unsubsidized utility PV LCOE mean trajectory with explicit 2022 null gap and 2021–2026 rebound highlight |
| P04 | chart | `chart/grouped_bar_chart` | Lazard v19.0 horizontal low/high LCOE comparison across 9 power sources with solar focal highlight |
| P05 | chart | `chart/area_chart` | Ember 2015–2025 global solar electricity generation share climb from 1.07% to 8.75% |
| P06 | chart | `chart/area_chart` | OWID 2000–2024 solar PV module price trajectory ($6.50 to $0.265/W) anchored at $0 baseline paired with 1975–2025 doubling ladder |
| P07 | chart | `chart/column_chart` | IEA 2025H1 regional module spot price arbitrage ($0.09 Global vs $0.15 India vs $0.27 US) |
| P08 | chart | `chart/stacked_bar_chart` | NREL US utility-scale PV system cost decomposition 2010 ($6.94/Wdc) vs 2024 ($1.15/Wdc) |
| P09 | chart | `chart/line_chart` | Lazard 2020–2026 standalone 100 MW/4h storage LCOS low/high series with explicit 2022 null gap |
| P10 | chart | `chart/column_chart` | Berkeley Lab 2025 US transmission interconnection queue composition (2,061 GW total) |
| P11 | chart | `chart/grouped_bar_chart` | Pexapark European solar capture factor collapse 2025 vs 2026 across 5 markets |
| P12 | table | `table/comparison_matrix` | Four-condition boundary matrix explaining when solar is not cheap with hard quantitative metrics |

## VIII. Image Resource List

None planned.

## IX. Content Outline

### Part 1: 结论先行与价格表反转（SCQA 开篇）

#### Slide 01 - 光伏为什么成了最便宜的电

- **Audience move**: 瞬间打破“光伏依赖补贴且昂贵”的旧印象，建立权威数据新闻调性并预告三层逻辑。
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: 深蓝硅片底色与右下角四分之一日轮几何切面（`C003`）托起核心标题与三大实证硬指标（-81%、-90%、2,778 TWh），一眼锚定“二十年成本逆转”的叙事张力。
- **Composition**: 遵循 `C003` 构图骨架（`data-pptx-study="C003"`），右下角由多层深钴蓝同心四分之一圆弧与一道锋利亮金地平线构成抽象“日出硅片”几何场；左上至左中留出宽阔静谧区承载衬线主标题、副标题与底部三栏无框硬数据条，无任何卡片框线。
- **Title**: 光伏为什么成了最便宜的电
- **Core message**: 二十年间光伏从最昂贵电源逆转为全球多数市场最便宜的新增电源，但决定 2026 年投资回报的变量已经切换。
- **Content**: 主标题与副标题（从最贵能源到全球成本洼地：制造学习率、系统成本迁移与电网消纳的真相）；三大开篇硬数据：Lazard 美国无补贴 LCOE 2009–2026 累计降 81%（F003）、IRENA 全球加权平均 2010–2024 降 90%（F009）、2025 年全球光伏发电量达 2,778 TWh 首次超过风电（F071）。来源背书：IRENA、IEA、Lazard v19.0、Ember、NREL、Berkeley Lab 2025–2026 一手权威数据。
- **Motion suggestion**: 顶部亮金细线与主标题定格作为 Morph 起点，三大指标按序轻微浮现。

#### Slide 02 - 执行摘要：认知已滞后价格表，三条判断重塑能源决策

- **Audience move**: 一页掌握整套金字塔论证骨架（SCQA + A1/A2/A3 三大支柱），并可点击直达各专题章节。
- **Relationships**: SCQA 递进（Situation → Complication → Question）导出三条并列判断（A1 制造学习率 / A2 成本结构迁移 / A3 电网与消纳约束）
- **Rhythm**: dense
- **Composition**: 浅灰白纸面顶栏以实体定向块状箭头（非细线）排布 S→C→Q 叙事带，下半画布以发丝纵线等分为三栏执行结论（A1/A2/A3），每栏顶部配亮金编号与 `tabler-outline` 单色图标、大字核心锚点及可点击章节跳转标签；底部设一条简洁决策直达条。
- **Title**: 认知已滞后价格表：光伏已是最便宜新增电源，但胜负变量已转向系统与电网
- **Core message**: 先给结论：光伏便宜源于可复制的制造学习率，但成本重心已离开组件，真正的稀缺资源是电网与消纳空间。
- **Content**: SCQA 导引：S 二十年前最贵（Lazard 2009 均值 $359/MWh，F002）→ C 如今多数市场最便宜（91% 新建可再生低于化石，F025）但决策仍沿用旧价格表 → Q 便宜从哪来、还会更便宜吗、何时不便宜？三大判断：A1 制造规模与 20% 学习率驱动价格降 500 倍，但现价含卖方亏损（F027/F029/F040）；A2 组件占比跌至三成，成本中心迁向 BOS 与储能，firm LCOE 成形（F044/F045/F056）；A3 美国并网排队 61 个月、欧洲捕获率骤降，消纳与电网成真约束（F060/F086）。
- **Hyperlinks**: A1 支柱跳转 `#slide-6`；A2 支柱跳转 `#slide-8`；A3 支柱跳转 `#slide-10`；决策框架跳转 `#slide-13`；数据来源跳转 `#slide-14`。
- **Motion suggestion**: 承接 P01 顶栏细线 Morph 过渡；S→C→Q 块状带依次推入，随后 A1/A2/A3 三柱交错显现。

#### Slide 03 - 二十年成本轨迹：暴降八至九成后，两条权威曲线已在 2021 年触底回升

- **Audience move**: 打破“光伏永远单向降价”的线性错觉，同时建立严格的统计口径纪律（绝不混用 Lazard 与 IRENA、绝不补画 2022 断点）。
- **Relationships**: 时间序列主图（Lazard 2009–2026 含 2022 断档）与右栏独立口径对照（IRENA 全球加权 + NREL 基准）构成口径分离对照
- **Rhythm**: dense
- **Composition**: 左 66% 为原生折线主图，展示 Lazard 17 个年份点并在 2022 年留出真实空白断点、在 2021–2026 区间叠加淡琥珀回升高亮带与标注；右 30% 为浅雾灰编辑侧栏，以独立纵轴体系分列 IRENA 全球加权、NREL 基准与陆风降幅对照，杜绝跨口径混画。
- **Title**: 十六年暴降八至九成，但两条权威曲线已在 2021 年双双触底回升
- **Core message**: 光伏是降速最快的电源（Lazard -81%，IRENA -90%），但 2021 年触底后已因资本成本、关税与供应链重定价反弹 +85%。
- **Content**: 主图序列（Lazard 美国无补贴均值 USD/MWh，F002）：2009 $359 → 2010 $248 → 2011 $157 → 2012 $125 → 2013 $98 → 2014 $79 → 2015 $64 → 2016 $55 → 2017 $50 → 2018 $43 → 2019 $40 → 2020 $37 → 2021 $36（历史最低）→ 2022 未发布（断点留白，F001）→ 2023 $60 → 2024 $61 → 2025 $58 → 2026 $69；2009–2026 累计 -81%（CAGR -10%，F003），2021–2026 回升 +85%（CAGR +12%，F004）。右栏独立口径对照：IRENA 全球加权平均（constant 2025 USD，F006/F007/F008/F009）2010 $408/MWh 降至 2024 $43/MWh（-90%，当年同比 +0.6%）、2025 $44/MWh；NREL 美国基准（2024 USD，F010）2010 34.9¢ 降至 2024 4.8¢/kWh；陆上风电同期（Lazard）仅降 52%（F005）。口径提醒：Lazard 与 IRENA 不可混用或平均。
- **Native-ready**: `lcoe-trajectory=yes`
- **Motion suggestion**: 主图整体淡入后，2021–2026 回升洞察与右栏独立口径侧栏顺序浮现。

#### Slide 04 - 跨电源同口径对比：光伏与陆风稳居成本底部，但必须同步披露 LCOE 边界

- **Audience move**: 用同一张无补贴基准表确认光伏对气电、煤电、核电的相对优势，同时用可交互按钮按需展开补贴敏感性与方法边界。
- **Relationships**: 九类电源在 Lazard v19.0 同口径下的区间排序对比 + 右栏 IRENA 独立全球佐证与边界免责声明 + 可点击触发的补贴口径展开区
- **Rhythm**: dense
- **Composition**: 左 62% 为原生水平分组条形图，对比九类电源的 Lazard v19.0 无补贴下限与上限成本，公用事业级光伏及光储条以亮金单点高亮、其余电源归于深靛蓝与冷灰阶；右 34% 分上中下三段：上段为 IRENA 全球 41%/91% 独立背书，中段为 Lazard 必载燃料/资本假设与 LCOE 免责边界，下段设独立可交互 `trigger_shape` 按钮与专属无遮挡展开区。
- **Title**: 同口径无补贴对比下，公用事业级光伏稳居成本底部，但 LCOE 不含电网整合成本
- **Core message**: Lazard 无补贴口径下公用事业级光伏（$40–$98/MWh）与陆风并列最低；IRENA 全球口径下 91% 新建可再生低于化石，但引用 LCOE 必须保留边界声明。
- **Content**: Lazard v19.0（2026.07，美国无补贴 USD/MWh，F011–F019）：陆上风电 $37–$99、公用事业级光伏 $40–$98、天然气联合循环 $51–$129、陆上风电+储能 $49–$140、公用事业级光伏+储能 $61–$156、燃煤 $72–$177（v14.0 通胀调整，弱论据）、海上风电 $105–$167、天然气调峰 $144–$276、美国核电 $175–$255（Vogtle 3/4 实际造价）；社区/工商业光伏 $88–$197。必载假设（F020）：气 $3.45、煤 $1.47、核 $0.85/MMBTU，60% 债（8%）+ 40% 股（12%）。边界声明（F084/F085）：不含间歇性调峰、并网排队、拥堵与弃电成本。IRENA 全球独立口径（F023/F024/F025）：2024 年新建光伏比最低成本化石便宜 41%、91% 新建可再生低于化石；2025 全球均值陆风 $33、光伏 $44/MWh。交互展开区（F021/F090）：美国联邦补贴下光伏降至 ITC $27–$83 / PTC $16–$81/MWh（不与主图混排）；计入间歇性调峰成本后，可再生与新建气电总体仍具竞争力。
- **Native-ready**: `lcoe-power-comparison=yes`
- **Motion suggestion**: 水平条形图与右栏背书先入场；设置 `trigger_shape` 交互按钮，点击后显现 ITC/PTC 补贴敏感性与调峰结论面板（静态视图位于专属无重叠区域）。

#### Slide 05 - 全球系统拐点：2025 年光伏独揽 75% 新增需求，可再生能源百年首超煤电

- **Audience move**: 从单位成本转向宏观系统冲击，通过明暗对比呼吸页感受电力结构已经发生的不可逆转折。
- **Relationships**: 左侧权威原话与 2025 年四大系统里程碑，右侧 2015–2025 光伏发电占比十年跃升曲线
- **Rhythm**: breathing
- **Composition**: 全页采用 45% 深靛蓝（`#0F1C2E`）与 55% 浅纸白（`#F7F8FA`）的建筑式双极分屏呼吸构图：左暗栏以超大引号与亮金细杠承载 IEA WEO 2020 原话（完整保留双限定条件）及 2025 年可再生首超煤电的世纪对比；右白栏上部为 Ember 十年份额爬升原生面积图，下部为 2025 年新增发电量增量结构条。
- **Title**: 低价已改写全球电力版图：2025 年光伏满足 75% 需求增量，可再生首超煤电
- **Core message**: 2025 年光伏发电量达 2,778 TWh 首次超过风电，单年新增 636 TWh 创单一电源历史纪录，推动可再生能源自 1919 年以来首次超过煤电。
- **Content**: IEA WEO 2020 权威背书原话（F079，必须保留两项限定条件）："For projects with low-cost financing that tap high-quality resources, solar PV is now the cheapest source of electricity in history."（最优项目 ≤$20/MWh，中印 $20–40，欧美 $30–60，F080）。2025 系统里程碑（Ember，F071–F078）：光伏发电 2,778 TWh 首次超风电（2015 仅 256 TWh，十年增逾 10 倍，约每三年翻一番）；单年增量 +636 TWh（单一电源历史纪录，不引 30%/33% 冲突增速），满足 75% 全球需求增量（+849 TWh），风光合计满足 99%（风电 +205 TWh）；化石发电 -38 TWh（-0.2%，2020 后首次零增长）；可再生占比 33.8%（10,730 TWh）自 1919 年以来首次超过煤电 33.0%（10,476 TWh）。面积图序列（F072）：2015 1.07%、2018 2.17%、2020 3.19%、2022 4.61%、2023 5.61%、2024 6.93%、2025 8.75%。
- **Native-ready**: `solar-share-growth=yes`
- **Motion suggestion**: 暗栏原话定格入场，右侧份额面积图柔和显现，2025 里程碑逐条强调。

### Part 2: 判断 A1 — 便宜从何而来：学习率、制造规模与亏损底价

#### Slide 06 - 机制 A1：Swanson 定律——累计装机每翻一番，组件价格下降 20%

- **Audience move**: 理解光伏之所以“越用越便宜”的底层技术因果，而非把它误当成短期周期降价。
- **Relationships**: 因果机制（累计装机指数扩张驱动组件价格按固定学习率下降）与技术类别对比（遵循 vs 不遵循 Wright's Law）
- **Rhythm**: dense
- **Composition**: 左 38% 纵列以实体阶梯块呈现 1975→2025 跨越 50 年、价格暴降 500 倍与装机扩张 440 万倍的四级翻倍台阶，底部设一行双栏对照辨析“模块化制造品 vs 传统燃料电厂”；右 58% 为 2000–2024 组件真实价格（constant 2025 USD/W）原生折线图，完整展现从 $6.50 到 $0.265/W 的陡峭肘形曲线，并标出 2022 供应链小幅反弹与再下探。
- **Title**: 便宜的根源是 Swanson 定律：累计装机每翻一番，组件价格下降 20%
- **Core message**: 与煤电、家电不同，光伏遵循持续四十余年的 Wright's Law 制造学习曲线，组件单瓦价格自 1975 年以来下降约 500 倍。
- **Content**: 核心规律（F027/F028）：全球累计光伏装机每翻一番，组件价格下降约 20%（Swanson's law / learning rate），持续四十余年。五十年极值（F029/F031）：价格由 1975 年 $132.38/W 降至 2024 年 $0.265/W（constant 2025 USD）；累计装机由 1975 年 0.54 MW 飙升至 2025 年 2,378,042 MW（2.38 TW）。右图 2000–2024 精确序列（F030）：2000 $6.50、2005 $4.75、2010 $2.51、2015 $0.736、2020 $0.370、2021 $0.332、2022 $0.366、2023 $0.322、2024 $0.265（另在左侧阶梯完整列明 1975 $132.38 / 1980 $36.60 / 1985 $17.22 / 1990 $12.09 / 1995 $8.54 历史起点）。因果分水岭（F032）：大多数技术（自行车、冰箱、燃煤电厂）不呈指数降价，唯有光伏、电池与计算机这类高度模块化批量制造技术保持恒定学习率。
- **Native-ready**: `module-price-learning=yes`
- **Motion suggestion**: 左侧 50 年翻倍台阶逐级向上构建，右侧价格折线平滑显现并聚焦 2024 终值 $0.265/W。

#### Slide 07 - 制造与规模的另一面：产能过剩与亏损补贴造就“非均衡低价”

- **Audience move**: 消除“$0.09/W 是常态均衡价且全球同价”的误判，理解为什么学习率无法单独推出“未来继续暴跌”。
- **Relationships**: 全球供需失衡（产能两倍于需求）→ 卖方亏损底价 + 区域关税撕裂（全球 $0.09 vs 印度 $0.15 vs 美国 $0.27/W）
- **Rhythm**: dense
- **Composition**: 上半左 52% 为区域组件批发现货价原生柱状图（全球 $0.09 / 印度本土 $0.15 / 运美 $0.27/W），以亮金标出全球底价与深靛蓝标出三倍溢价；上半右 44% 为全球装机与过剩产能体量对比条（647 GW 新增 vs 1,100–1,350 GW 制造产能，利用率跌向 <50%）；下半通栏为三段结构化警示带：2025–2030 扩产骤降（多晶硅净减 60 GW）、中国供应链 75–95% 集中度延续至 2030、以及头部厂商 -10% 利润率与近 $50 亿累计亏损。
- **Title**: 产能过剩把组件压进亏损区，但 $0.09/W 既不可持续也非全球同价
- **Core message**: 2024–2025 历史低价叠加了卖方亏损补贴（累计亏损近 50 亿美元），而贸易壁垒已让美国组件价格达到全球均价的三倍。
- **Content**: 装机规模（F033–F036）：2025 全球新增光伏 647 GW（Ember，较 2024 年 582 GW +11%，IEA 首次破 600 GW 并预计 2030 达 700 GW/年），占可再生新增近 80%；中国 2025 投运 378 GWdc（Ember 占全球 58%，IEA 口径近 370 GW，+13%）。产能过剩与价格（F037/F040/F042/F043）：2024 全球组件产能达 1,100–1,350 GW（装机量两倍以上），利用率由 60–80% 降至 55–65%（短期或跌破 50%）；全球现货均价暴跌近 45% 至 $0.09/W 并低于多数头部厂商成本；中国价格自 2023 跌超 60%，头部利润率降至 -10%，2024 初以来累计亏损近 $50 亿。扩产刹车与集中度（F038/F039）：2021–2024 潜在产出增超三倍（2024 扩多晶硅 460 GW），但 2025–2030 预计仅增组件 230 / 电池 190 / 硅片 80 GW 且多晶硅净减 60 GW；2030 中国仍占 75–95%（关键环节 >90%）。区域价差（F041）：2025H1 全球 $0.09/W、印度本土 $0.15/W（+70%）、运美 $0.27/W（3×）。
- **Native-ready**: `regional-module-prices=yes`
- **Motion suggestion**: 区域价差柱状图先显现，随后过剩产能计量条与底部盈利/集中度张力栏依次出现。

### Part 3: 判断 A2 — 成本中心迁移：从组件转向 BOS、储能与稳定供电

#### Slide 08 - 成本结构易位：组件从最大单项跌至三成，BOS 与人工成为新主角

- **Audience move**: 看见“哪怕组件免费，电站成本也降不了多少”的数学现实，把采购与降本视角从组件转向非组件系统项。
- **Relationships**: 2010 与 2024 美国公用事业级光伏系统五项成本（组件/逆变器/BOS/人工/软成本）的堆叠结构对比 + 2010–2024 总造价触底回升脉络
- **Rhythm**: dense
- **Composition**: 左 56% 为 NREL 2010 vs 2024 原生堆叠柱状图（显示总额 $6.94 与 $1.15/Wdc 及各分项绝对值与占比变化，组件以亮金突出，BOS/人工/软成本采用深浅靛蓝与冷灰阶）；右 40% 上半以精确数字条呈现组件与“BOS+人工”的易位（$0.35 vs $0.57），下半勾勒 NREL 总造价 2021 年 $1.08 见底后在 $1.14–$1.24 震荡的拐点（与 P03 LCOE 拐点同源）及 IRENA 2024 全球造价 $691/kW 独立参考。
- **Title**: 钱已经从组件挪走了：2024 年 BOS 与人工合计达 $0.57/Wdc，远超组件的 $0.35
- **Core message**: 十四年间美国公用事业级光伏总造价降 83%（$6.94 → $1.15/Wdc），组件占比由 44% 退至 30%，非组件系统项与 2021 年后的造价底部主导了新成本曲线。
- **Content**: NREL 美国公用事业级基准（100 MWdc 单轴跟踪，2024 USD $/Wdc，F044/F045）：2010 合计 $6.94（组件 $3.08、逆变器 $0.35、BOS $0.96、人工 $0.79、软成本 $1.77）→ 2024 合计 $1.15（组件 $0.35、逆变器 $0.03、BOS $0.33、人工 $0.24、软成本 $0.20）。易位事实：2010 组件占 44.4% 居首，2024 组件仅占 30.4%，而 BOS+人工合计 $0.57（49.6%）居主导。总成本拐点（F046）：2010 $6.94 → 2016 $1.99 → 2020 $1.23 → 2021 $1.08（历史最低）→ 2022 $1.14 → 2023 $1.24 → 2024 $1.15。全球独立参考（择一使用并注明报告名，F048）：IRENA《Renewable Power Generation Costs in 2024》报告 2024 年全球光伏总安装成本 $691/kW（对比陆风 $1,041/kW、海风 $2,852/kW）。
- **Native-ready**: `nrel-cost-stack=yes`
- **Motion suggestion**: 2010 与 2024 堆叠柱状图入场，右栏“易位结论”与 2021 拐点卡片同步强调。

#### Slide 09 - 储能悖论与 firm LCOE：电芯暴跌不等于项目便宜，但 24/7 稳定供电已进入可比区间

- **Audience move**: 破解“电池包便宜 = 储能电站便宜”的直线思维，并掌握回应“光伏不可调度”质疑的最强单一指标——firm LCOE。
- **Relationships**: 双重背离对照（全球电池包 -93% / 储能专用 $70/kWh 向下 vs 美国独立储能 LCOS 因关税 +39% 向上）→ 汇总落脚到 IRENA firm LCOE 稳定供电经济性
- **Rhythm**: dense
- **Composition**: 左 54% 为 Lazard 2020–2026 独立储能（100 MW/4h）LCOS 上下限原生双折线图（同样严守 2022 缺失断点留白），标注 2026 反弹至 $210–$292/MWh（累计 +39%）及关税主因；右 42% 上半对比 BNEF 2025 电池组暴跌事实（$1,474→$108/kWh，储能专用 $70/kWh 同比 -45%，中国 $84 vs 北美 +44%/欧洲 +56%），下半以深靛蓝横带突出 IRENA 2026 年 5 月发布的 firm LCOE（高资源区 $54–82/MWh，中国 90% $30 / 99% $46/MWh，2035 最优 <$50/MWh）。
- **Title**: 电芯跌到 $70/kWh，美国储能 LCOS 却涨了 39%——firm LCOE 成真正决策标尺
- **Core message**: 电池组价格暴跌 93%，但关税与工程项让美国独立储能 LCOS 逆势上涨；把风光与储能打包衡量的 firm LCOE 正在把 24/7 稳定绿电压入 $50/MWh 区间。
- **Content**: 电池组降价（BNEF 2025，real 2025 USD，F049–F051）：2010 约 $1,474/kWh 降至 2025 $108/kWh（-93%，同比 -8%）；储能专用电池组降至 $70/kWh（同比 -45%，最便宜细分市场）；中国 $84/kWh，北美高 44%，欧洲高 56%。IRENA 电池系统成本（F052）：2010 $2,634 → 2024 $197/kWh（-93%），2025 再降约 30%。美国独立储能 LCOS 反弹（Lazard LCOS v11.0，100 MW/4h，F053–F055）：2020 $132–$245、2021 $131–$232、2022 未发布（断点留白）、2023 $200–$257、2024 $170–$296、2025 $115–$254、2026 $210–$292/MWh（累计 +39%，CAGR +6%；100 MW/2h 为 $215–$414），2026 逆转降势主因是锂电池进口关税切断低价中国电芯。Firm LCOE 突破（IRENA 2026.05《24/7 renewables》，F056/F057）：2025 高资源区光伏+风电+电池 firm LCOE $54–82/MWh（中国 90% 可靠性低至 $30、99% 约 $46/MWh；巴西/印度/澳洲/海湾 $65–82），预计 2030 再降约 30%、2035 降约 40% 且最优站点 <$50/MWh。
- **Native-ready**: `storage-lcos-rebound=yes`
- **Motion suggestion**: 右上电芯降价与左图 LCOS 反弹形成方向对比依次显现，最后底部 firm LCOE 深蓝决断条推进。

### Part 4: 判断 A3 — 真正约束在消纳与电网，以及何时光伏不便宜

#### Slide 10 - 约束 A3（并网）：稀缺资源是并网排队，不是组件价格

- **Audience move**: 认识到“项目拿不到并网许可，发电成本再低也无法变现”的现实瓶颈，并量化美国与全球电网缺口。
- **Relationships**: 美国并网队列电源构成（光伏与储能占主体、天然气异军突起）+ 17 年排队耗时翻近三倍 + 全球电网基建缺口
- **Rhythm**: dense
- **Composition**: 左 54% 为 Berkeley Lab 2025 年底美国并网队列（总计 2,061 GW，8,244 个项目）原生柱状图，亮金突出光伏（773 GW），深靛蓝与冷灰示储能（749 GW）、天然气（253 GW，标注同比 +86%）与风电（220 GW）；右 42% 上半以实体阶梯块呈现并网投运中位等待时间暴涨（2008 22 个月 → 2015 36 个月 → 2025 61 个月），下半为 IEA 全球尺度三联硬数（3,000 GW 排队 / 2040 前需 8,000 万公里线路 / 年电网投资需从 $3,000 亿翻倍至 $6,000 亿+）。
- **Title**: 真正卡住光伏的不是价格，而是并网排队：美国投运中位等待已飙至 61 个月
- **Core message**: 美国 2,061 GW 排队容量中光储占七成以上，中位等待耗时 17 年翻近三倍；全球 3,000 GW 在途与再造一个全球电网的投资缺口构成硬瓶颈。
- **Content**: Berkeley Lab《Queued Up: 2026 Edition》（截至 2025 年底，F058–F061）：美国输电并网队列共 8,244 个项目、约 2,061 GW（发电 1,312 + 储能 749 GW）；分电源：光伏 773 GW（同比 -19%）、储能 749 GW（-16%）、天然气 253 GW（同比激增 +86%）、风电 220 GW（-19%）；另 549 GW 已签或出草签协议尚未投运（光伏 256 / 储能 161 / 风电 76 / 气电 45 GW）。等待时间（F060）：2008 年 22 个月 → 2015 年 36 个月 → 2025 年 61 个月（翻近三倍）。IEA 全球电网尺度（F062–F064）：全球至少 3,000 GW 可再生项目排队（1,500 GW 后期阶段，为 2022 全球新增风光 5 倍）；2040 前需新增或更换 8,000 万公里输配电线路（相当于现有全球电网总长）；全球电网年投资自 2015 停滞在约 $3,000 亿，2030 前须翻倍至 $6,000 亿+/年。
- **Native-ready**: `us-queue-composition=yes`
- **Motion suggestion**: 队列柱状图入场并重点突出气电 +86% 信号，右栏 22→36→61 个月三阶等待块递增推高，底部全球电网三指标收束。

#### Slide 11 - 约束 A3（消纳与价值贬损）：高渗透市场的弃光、负电价与捕获率崩塌

- **Audience move**: 区分“度电成本低（LCOE）”与“每度电能卖到的钱（Capture Price）”，同时保持克制——明白电网补救成本本身尚不足以抵消光伏优势，关键在于系统灵活性。
- **Relationships**: 欧洲五国光伏捕获系数同比塌陷（2025 vs 2026）与负电价爆发、中美弃光现实对照、以及克制的电网补救成本边界
- **Rhythm**: dense
- **Composition**: 左 56% 为 Pexapark 欧洲五国光伏捕获系数（2025 vs 2026）原生分组柱状图（法国 4 月 0.42→0.10、德国 4 月 0.40→0.26、波兰 4 月 0.54→0.40、意大利 4 月 0.75→0.71、西班牙 2 月 0.71→0.18），冷灰 2025 对比亮金/深靛蓝 2026，直击“度电成本在跌、卖价跌得更快”；右 40% 分三层简报：欧洲负电价爆发（法 12× 至 350h / 德翻倍至 460h / 英 9× 至 230h / 西 2025.1–7 已 460h）、中美弃光对照（CAISO 340 万 MWh +29% 其中光伏 93%；中国将上限从 5% 调至 10% 后弃光升至 3.2%）、以及客观边界（德 >EUR 5/MWh、西 ~EUR 4/MWh、仅占居民账单 0.5–1.5%；IEA 指出解药是需求响应与互联）。
- **Title**: 度电成本在跌，但卖价跌得更快：高渗透电网的负电价与捕获率正在吞噬收益
- **Core message**: 法国 4 月光伏捕获系数一年暴跌 75% 至 0.10，负电价成欧洲与加州常态；但电网补救成本仍小，真正的解法是提升系统灵活性而非否定光伏成本优势。
- **Content**: 欧洲捕获系数塌陷（Pexapark，F086/F087）：2025→2026 同月对比，法国 4 月 0.42→0.10（-75%，负电价 90→139h）、德国 4 月 0.40→0.26（75→123h）、波兰 4 月 0.54→0.40（75→87h）、意大利 4 月 0.75→0.71、西班牙 2 月 0.71→0.18（0→148h）。负电价年度爆发（IEA，F069）：2023→2024 法国 12× 至约 350h、德国翻倍至约 460h、英国 9× 至约 230h；西班牙 2025 年 1–7 月已 460h。弃光实证（F065–F068）：加州 CAISO 2024 弃电 340 万 MWh（+29%，光伏占 93%，春季最集中；WEIM 避免逾 27.4 万 MWh 约 8%）；中国经年均 $880 亿电网投资与 <5% 红线将早期 15% 弃电压至 <3%，但 2024 为缓解拥堵把高渗透省上限提至 10% 后弃光回升至 3.2%、弃风 4.1%。克制边界与解药（F070/F089）：德国补救成本 >EUR 5/MWh、西班牙约 EUR 4/MWh（占居民电费 0.5–1.5%），美国 ISO 从 <$1 到 MISO $12/MWh——电网成本尚未抵消光伏优势；IEA 明确弃电与负电价是灵活性不足信号，需求响应与加强互联可抑制价格自噬。
- **Native-ready**: `europe-capture-factor=yes`
- **Motion suggestion**: 捕获系数分组柱状图先行揭示 2025→2026 落差，右栏负电价与中美弃光案例分层浮现，底部克制边界条压轴。

#### Slide 12 - 边界条件总览：什么时候光伏并不便宜？四项反例与敏感性矩阵

- **Audience move**: 用一张可查可核对的原生结构化矩阵，把“全球最便宜”的四个失效边界一次性钉牢在项目评审清单上。
- **Relationships**: 四个独立边界条件（资本成本 / 地理与贸易 / LCOE 口径边界 / 高渗透价值贬损）在触发机制、权威量化证据与决策校对动作上的横向对照
- **Rhythm**: dense
- **Composition**: 上中 68% 为全宽无框编辑式原生语义表格（`data-pptx-replace-with="table"`，4 行边界条件 × 4 列：边界维度 / 核心机制 / 权威量化证据 / 决策校准动作），深靛蓝表头配极轻雾灰隔行底纹与发丝横线；底部 24% 设 Lazard 资本成本敏感性横向比对带（WACC 4.2% $53 → 7.7% $69 → 10.0% $83/MWh，对比陆风与核电），直观兑现“利率就能让光伏贵六成”。
- **Title**: 光伏并非无条件最便宜：利率、辐照、口径边界与捕获率构成四大失效条件
- **Core message**: 任何跳过 WACC、地区辐照/关税、并网整合成本与捕获率的光伏经济性测算，都会在真实项目中系统性低估成本或高估收益。
- **Content**: 原生语义矩阵四行（F026/F041/F081–F088/F090）：1) 资本成本上升：光伏高度资本密集，Lazard v19.0 税后 WACC 由 4.2% 升至 10.0% 时光伏均值从 $53 涨至 $83/MWh（+57%，与技术无关；同期陆风 $53→$81、核电 $160→$291、气电调峰 $130→$252）；2) 高纬度、低辐照与贸易壁垒：IRENA 2024–2025（constant 2025 USD/kWh）中国 $0.036 / 印度 $0.035 vs 美国 $0.062 / 德国 $0.065 vs 日本 $0.123（中国的 3.7 倍），叠加运美组件 $0.27/W 为全球 3 倍；3) LCOE 指标边界：Lazard 声明不含间歇性、并网排队、拥堵、弃电与许可开发成本，必须与 firm LCOE 及调峰竞争力结论成对使用；4) 高渗透率价值贬损：德国捕获率由 2022 年 98% 跌至 2024 年 59%（EUR 47/MWh）、2025 年约 54%，法国 4 月捕获系数跌至 0.10，收入端衰减快于成本端。
- **Native-ready**: `boundary-conditions-table=yes`
- **Motion suggestion**: 原生边界矩阵清晰入场后，底部 WACC 敏感性三档跃升条依次点亮强调利率杠杆。

### Part 5: 决策原则与权威溯源

#### Slide 13 - 2026 决策框架：给能源资本与电力采购的四条操作原则

- **Audience move**: 将前十二页全部证据收敛为四条可直接写入投资委员会纪要的行动准则，以强烈收束感锚定核心警句。
- **Relationships**: 四条决策原则对应前文四组实证证据（旧表更新 / 拐点警惕 / 重心迁移 / 稀缺转向）形成闭环行动清单
- **Rhythm**: anchor
- **Composition**: 深靛蓝（`#0F1C2E`）战略收官呼吸页，采用 `studio:145` 对齐斜切面板几何骨架（`data-pptx-study="studio:145"`）：左侧 60% 纵向排布四条无框编号原则（01–04，亮金大号序号 + 粗体原则命题 + 精炼数据支撑），右侧 34% 以 2×3 建筑级倾斜光伏板几何阵列（深钴蓝面与亮金光伏缘线，纯原生几何无配图）托起全篇终极警句“排在队列里的便宜电，不产生任何度电价值”。
- **Title**: 给 2026 年决策者的四条原则：把钱从“便宜组件”转向可调度性与并网位置
- **Core message**: 放弃 2020 年前的旧价格表，但绝不赌单边降价；用 firm LCOE 替代裸 LCOE，把并网容量与消纳空间当作第一稀缺资源。
- **Content**: 四条原则直接源自研究简报核心结论：01 停用 2020 年前旧价格表——同口径 LCOE 已降 81–90%，91% 新建可再生低于化石（F003/F009/F024/F025）；02 放弃“永远更便宜”的线性假设——两条序列均于 2021 见底回升，当前 $0.09/W 含卖方亏损，WACC 变动可令成本涨近六成（F002/F004/F040/F042/F081）；03 投资重心转向可调度性与并网位置——成本中心已迁至 BOS 与储能，独立储能 LCOS 反弹，改用 firm LCOE 评估 24/7 供电（F044/F045/F054–F057）；04 锁定并网容量与消纳空间——美国排队 61 个月、全球 3,000 GW 在途、需再造 8,000 万公里电网，叠加捕获率下行（F060/F062/F063/F086/F087）。核心收束警句：排在队列里的便宜电，不产生任何度电价值。
- **Motion suggestion**: 左侧四条决策原则按 01→04 从容依次显现，右侧倾斜光伏几何阵列与终极警句柔和定格收尾。

#### Slide 14 - 权威数据源与统计口径校准说明

- **Audience move**: 赋予整份演示完全可审计、可点击溯源的研究公信力，并保留六条防误读口径护栏与返回目录入口。
- **Relationships**: 左侧九大一手权威数据源可点击索引 + 右侧六条全局口径校准规则 + 顶部返回执行摘要跳转
- **Rhythm**: anchor
- **Composition**: 浅纸白（`#F7F8FA`）瑞士出版级参考书目双栏布局：左 58% 按机构精排 9 条权威一手文献列表（每条附 `tabler-outline/link` 图标与真实可点击外部超链接 `<a href="...">` 及涵盖事实范围）；右 38% 为浅雾灰口径校准面板，清晰归纳 6 条全局防混用警示；右上角设简洁返回 `#slide-2` 导航按钮。
- **Title**: 权威数据源与统计口径校准说明
- **Core message**: 本报告全部数值均源自 9 家权威机构 2025–2026 年一手公开报告，引用前须严守六项跨口径隔离原则。
- **Content**: 九大可点击一手来源（全部使用 `.facts.json` 验证 URL）：1) Lazard LCOE+ 2026 (v19.0 / LCOS v11.0)；2) IRENA Renewable Power Generation Costs in 2024；3) IRENA 24/7 Renewables & Firm LCOE (PV Tech 2026.05)；4) Our World in Data (IRENA LCOE / Solar PV Prices / Learning Curves / Ember Share)；5) IEA Renewables 2025 & Electricity Grids & WEO 2020；6) Ember Global Electricity Review 2026 (Carbon Brief & PV Tech)；7) NREL 15 Years U.S. Solar PV System Costs (TP-7A40-92536)；8) BloombergNEF 2025 Lithium-Ion Battery Price Survey；9) Berkeley Lab Queued Up 2026 & US EIA CAISO Curtailment & Pexapark / pv magazine 2026。六条口径警示：Lazard 与 IRENA 不混用平均；区分当年美元 / constant 2025 USD / 2024 USD 基年；区分 DC 与 AC 装机口径；区分“582 GW”光伏 vs 全部可再生；Ember 2025 采用绝对增量 636 TWh 而非冲突增速；Lazard 2022 缺失版本留白不插值。
- **Hyperlinks**: 返回执行摘要 `#slide-2`；Lazard LCOE+ 2026 `https://www.lazard.com/media/kcfconhf/lazards-lcoeplus_vf.pdf`；IRENA Costs 2024 `https://www.irena.org/Publications/2025/Jun/Renewable-Power-Generation-Costs-in-2024`；IRENA 24/7 Firm LCOE `https://www.pv-tech.org/solar-pv-and-storage-cost-declines-drive-rapid-fall-in-firm-lcoe-says-irena/`；OWID LCOE `https://ourworldindata.org/grapher/levelized-cost-of-energy`；OWID Learning Curves `https://ourworldindata.org/learning-curve`；IEA Renewables 2025 `https://iea.blob.core.windows.net/assets/76ad6eac-2aa6-4c55-9a55-b8dc0dba9f9e/Renewables2025.pdf`；IEA Grids `https://www.iea.org/reports/electricity-grids-and-secure-energy-transitions/executive-summary`；Ember 2026 `https://www.carbonbrief.org/clean-energy-pushes-fossil-fuel-power-into-reverse-for-first-time-ever`；NREL PV Costs `https://docs.nrel.gov/docs/fy25osti/92536.pdf`；BNEF Battery 2025 `https://about.bnef.com/insights/clean-transport/lithium-ion-battery-pack-prices-fall-to-108-per-kilowatt-hour-despite-rising-metal-prices-bloombergnef/`；Berkeley Lab Queued Up 2026 `https://emp.lbl.gov/publications/queued-2026-edition-characteristics`；Pexapark Europe Capture Factors `https://www.pv-magazine.com/2026/05/13/solar-capture-factors-fall-across-europe-as-negative-price-hours-surge-in-key-markets/`。
- **Motion suggestion**: 来源目录与口径校准栏同步平稳呈现，作为静态可检索收官页。

## X. Speaker Notes Plan (Reference)

- **Register**: 结论先行、克制干练的咨询合伙人 / 财经专栏口吻；每页以核心判断开篇，再用自然口语串联关键数字与口径提示，不机械念屏。
- **Coverage**: 14 页简体中文完整讲稿写入 `notes/total.md`（`# Slide 1` 至 `# Slide 14`），补充屏幕上刻意克制的背景细节（如 Lazard 2022 未发布原因、F079 双限定条件深意、以及 P04 交互展开页的演说切换提示）。

## Forbidden

- No AI-generated images (user)
- No web or stock images (user)
- No RGB green+blue+red traffic-light color soup (user)
- Never average or mix Lazard and IRENA LCOE series on the same scale, and never interpolate across the missing 2022 Lazard edition (user)
