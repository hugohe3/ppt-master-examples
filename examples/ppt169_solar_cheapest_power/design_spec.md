<!-- ppt-master-schema: design-spec/v1 -->
# 光伏为什么成了最便宜的电（能源经济深度简报 v2） - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 光伏为什么成了最便宜的电 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | 能源、电力与产业投资决策者及其幕僚：熟悉 LCOE 概念，但价格认知停留在 2018–2020 年旧价表，需要在项目立项、采购谈判与并网排序上重新校准判断 |
| Communication Intent | 先用同一条成本曲线上的反转事实（−81% 后再 +85%）纠正过时认知；再以严格分口径的实证解释便宜的底层因果（Swanson 学习率与产能过剩）；随后揭示成本中心从组件转向 BOS 与储能、并网排队与午间负电价/鸭子曲线正在重塑真实价值；最终推动决策者将资本与注意力从“买最便宜组件”转向“买最好并网位置与可调度性” |
| Desired Audience Outcome | 决策者能清晰区分 Lazard / IRENA / NREL / BNEF 口径边界，复述学习率机制与 2021 年 LCOE 触底回升的原因，理解并网排队与午间价格自噬如何成为新瓶颈，并在后续投资排序中把并网节点与 firm LCOE 排在组件单价之前 |
| Core Message / Ask / Action | 光伏已是多数市场最便宜的新增电源，但它不会自动更便宜；决定项目真实回报的不再是组件单价，而是并网位置与可调度性 |
| Delivery Context | 主场景为 25 分钟高管决策会主讲人现场演示；次场景为会后可供独立查阅、逐项核验来源口径的能源经济判断备忘 |
| Artifact Afterlife | 作为电力投资立项与采购排序评审会的留存依据，所有图表、表格与外部来源均可原生编辑与回溯复核 |
| Reading Mode | balanced |
| Content Strategy | 严格基于导入的权威研究对（F001–F090），零编造、零跨机构平均、零插值补断（保留 Lazard 2022 缺口）；所有指标明确标注机构、地域、补贴口径与美元基年 |
| Design Style | pyramid × swiss-minimal：结论先行的顾问式论证，配严格 12 列瑞士模数网格、纯白画面场、漆黑主体与信号红反转标点，辅以克制的页岩灰与深日赭语义层级 |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — 任务书显式要求完整中文演讲备注且为工作流默认 |
| Custom Animations | enabled — 任务书显式要求全谱系物理安全原生 PowerPoint 动画，戏剧化呈现 −81% 降本到 +85% 电网瓶颈反转 |
| Narration Audio | disabled — 工作流默认（未要求配音） |
| Created Date | 2026-12-10 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 左右 64px，上下 56px |
| Content Area | x 64–1216，y 56–664（1152 × 608；12 列 × 74px 列宽 + 11 × 24px 沟槽） |

## III. Visual Theme

### Theme Style

- **Mode**: pyramid
- **Visual style**: swiss-minimal
- **Theme**: 瑞士极简能源经济简报——建立在 12 列精确模数栅格（12×74 + 11×24 = 1152px）上的实证反转论证。纯白 `#FFFFFF` 作为主画面场，漆黑 `#111111` 承担标题、几何锚面与历史降本主线，信号红 `#C8102E` 严格限定为反转标点（+85% 回升、2021 拐点、61 个月排队、负电价暴涨与方法论红线），页岩灰 `#4B5966` 与克制的深日赭 `#9A5D0A` 仅在多系列对照与光伏物理流/曲线中提供第二语义维度。一条 4px 信号红顶标轴线与建筑尺度大数字作为跨页视觉母题贯穿全卷。
- **Tone**: 冷静、犀利、高密度而不拥挤；董事会能源经济学家的判断口径，零装饰废笔。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FFFFFF | 纯白主画面场，负空间与精密网格共同建立瑞士编辑秩序 |
| Secondary background | #F4F5F6 | 克制冷灰面板底色，用于注释块、表头带与数据对照区 |
| Primary | #111111 | 漆黑：断言标题、大尺度基准几何面、主要历史数据系列 |
| Accent | #C8102E | 信号红：+85% 反转、拐点、排队瓶颈与唯一高优先级标点 |
| Secondary accent | #4B5966 | 页岩灰：对照电源、储能/电网技术辅线、次级数据系列 |
| Solar ochre | #9A5D0A | 深日赭：光伏物理出力/鸭子曲线与学习率语义点缀（AA 高对比） |
| Body text | #1A1A1A | 正文、图表标签与核心论述 |
| Secondary text | #5E646B | 注释、来源行、页脚与口径说明 |
| Divider | #D2D6DC | 瑞士细规则线与表格分隔线 |
| Grid | #E8EBEE | 图表背景网格与可见模数辅助线 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 新怪诞体无衬线，粗重干脆，左齐断言 | Microsoft YaHei | Arial | sans-serif |
| Body | 同族常规字重，清晰紧凑 | Microsoft YaHei | Arial | sans-serif |
| Display | 建筑尺度超粗怪诞体，专司封面反转数字 | Arial Black | Arial Black | sans-serif |
| Kpi | 中大尺度超粗怪诞体，专司章节卡片序号与多列反差 KPI | Arial Black | Arial Black | sans-serif |
| Numeral | 超粗巨型章节索引号（01 / 02 / 03） | Arial Black | Arial Black | sans-serif |
| Data | 等高线性无衬线数字，专司原生图表刻度与表格数值 | Arial | Arial | sans-serif |

- **Title stack**: `"Microsoft YaHei", Arial, sans-serif`
- **Body stack**: `"Microsoft YaHei", Arial, sans-serif`
- **Display stack**: `"Arial Black", "Microsoft YaHei", sans-serif`
- **Kpi stack**: `"Arial Black", "Microsoft YaHei", sans-serif`
- **Numeral stack**: `"Arial Black", "Microsoft YaHei", sans-serif`
- **Data stack**: `Arial, "Microsoft YaHei", sans-serif`
- **Role rationale**: Display 与 Numeral 使用 Arial Black 支撑瑞士极简风格的建筑尺度巨型数字（封面 −81%/+85%、章节序号 01/02/03、核心反差 KPI）；Data 使用 Arial 领先以保证 7 张原生图表和 1 张原生表格的美元、百分比与年份呈现整齐的等高线性数字。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 22 |
| Title | 40 |
| Subtitle | 30 |
| Lead | 26 |
| Data | 18 |
| Annotation | 18 |
| Footnote | 16 |
| Display | 96 |
| Kpi | 72 |
| Numeral | 144 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 从左上角断言标题与信号红定位标尺切入，视线沿非对称瑞士网格落入单页主导视觉载体（校准原生图表、矢量机制图、原生对照表或建筑尺度 KPI），右侧或底部以精确口径注释收口。
- **Composition tendency**: 拒绝千篇一律的等宽圆角卡片；在 12 列网格上灵活切换 7:5、8:4、6:6、顶底通栏与呼吸章节海报，每页只留一个占主导重量的几何焦点。
- **Cross-page continuity**: 顶部信号红基准尺按页面语义长度变化并承接相邻页 Morph；页码与来源口径严格锁定底线（y≈688）；章节序号 `01 / 02 / 03` 延续同一 Numeral 体系。
- **Spacing posture**: 随 `page_rhythm` 变化：`anchor` 与 `breathing` 页保留大块瑞士负空间，`dense` 页在严格列沟内高密度排布，绝不越界拥挤。
- **Spacing anchors**: page margin 64px; block gap 28px; column gutter 24px; corner radius 0px; body leading 32px

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Suitable Scenarios |
| --- | --- |
| icons/tabler-outline/solar-panel.svg | 光伏发电、组件本体与光伏出力示意 |
| icons/tabler-outline/building-factory-2.svg | 制造规模、产能扩张与供应链集中度 |
| icons/tabler-outline/battery-3.svg | 电芯成本、独立储能与可调度性 |
| icons/tabler-outline/plug-connected.svg | 电网并网、互联容量与消纳节点 |
| icons/tabler-outline/clock.svg | 并网排队等待月数与时间成本 |
| icons/tabler-outline/trending-down.svg | 长期成本塌缩与学习率下行 |
| icons/tabler-outline/trending-up.svg | 2021 后成本回升、LCOS 与负电价飙升 |
| icons/tabler-outline/alert-triangle.svg | 口径边界、免责声明与系统风险提示 |
| icons/tabler-outline/link.svg | 权威文献与原始报告超链接标识 |
| icons/tabler-outline/arrow-narrow-right.svg | 因果推演与决策排序转移指向 |
| icons/tabler-outline/bolt.svg | 全球电力需求增量与发电结构转折 |
| icons/tabler-outline/scale.svg | 多机构 LCOE 口径边界对齐与不可混算 |
| icons/tabler-outline/chart-line.svg | 鸭子曲线、捕获系数与市场电价机制 |
| icons/tabler-outline/world.svg | 全球装机格局与国别辐照/成本极差 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | chart | line_chart | 呈现 Lazard 2009–2026 光伏无补贴 LCOE 均值轨迹与 2021 年拐点反转（保留 2022 缺口） |
| P03 | chart | horizontal_bar_chart | 在 Lazard v19.0 同一无补贴口径下比较十种新增电源的 LCOE 区间 |
| P06 | chart | area_chart | 呈现 2010–2024 全球光伏组件价格随累计规模塌缩的量级 |
| P09 | chart | stacked_bar_chart | 对比 NREL 2010 与 2024 年美国公用事业级光伏系统五项成本构成 |
| P10 | chart | line_chart | 呈现 Lazard 100 MW/4h 独立储能 LCOS 下限与上限的 2020–2026 走向 |
| P11 | chart | column_chart | 对比美国投运项目 2008 / 2015 / 2025 年并网中位等待月数 |
| P12 | chart | grouped_bar_chart | 对比欧洲四个关键市场 2025 与 2026 同月负电价小时数同比激增 |
| P13 | table | comparison_matrix | 对照 Lazard / IRENA / NREL / BloombergNEF 四家机构的地域、补贴、单位与最新值 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## IX. Content Outline

### Part 1: 结论与反转情境

#### Slide 01 - 封面：同一条曲线上的反转

- **Audience move**: 从“光伏降价是个老生常谈的好消息” → 瞬间警觉同一条权威序列里藏着“先降 81%、再涨 85%”的尖锐反转。
- **Relationships**: contrast — 同一 Lazard 序列中的两个相反方向变化率（2009–2026 累计 −81% 与 2021–2026 回升 +85%）直接对立。
- **Composition**: 瑞士非对称编辑几何封面：顶部贯通模数标尺与报告编号；左侧 7 列承接断言主标题、副标题与底部口径红线；右侧 5 列构筑漆黑与浅灰对比的瑞士坐标矩阵面板，内嵌由黑转红的反转折线矢量徽记与建筑尺度的 `−81%` vs `+85%` 双巨型数字。
- **Cover impact**: 钩子（binding）——同一条成本曲线，先降 81%，又从 2021 低点回升 85%。构图为 Reference。
- **Title**: 光伏已是最便宜的新增电源，但它不会自动更便宜
- **Core message**: 同一条 Lazard 曲线上的两个相反数字，界定了 2026 年电力投资必须重估的全部前提。
- **Content**:
  · 报告定位：能源经济与电力投资简报 · 2026 口径核验版
  · 巨型对照锚 1：−81%（2009→2026 公用事业级光伏 LCOE 累计降幅，Lazard 美国无补贴均值，CAGR −10%）
  · 巨型对照锚 2：+85%（同一序列自 2021 低点 $36 升至 2026 $69/MWh，CAGR +12%）
  · 核心发问：为什么会降、为什么又涨、以及现在真正卡住它的是什么
  · 口径红线：全卷均标注机构、年份与基年；Lazard 与 IRENA 口径不同，严禁平均或跨口径换算
- **Fact IDs**: F002, F003, F004
- **Motion suggestion**: 左侧标题与反转基准线先立定，−81% 与反转曲线下探段先出现，随后 +85% 与红色上冲段触发反差强调；信号红定位条与反转轴线作为 Morph 承接物无缝过渡到 P02。

#### Slide 02 - 成本曲线与 2021 年拐点

- **Audience move**: 从“光伏会一直线性变便宜” → 看见十七年曲线在 2021 年触底反转，且明白反转驱动力是资本成本而非技术退步。
- **Relationships**: order — 2009–2026 逐年均值构成时间序列（2022 缺口保留）；contrast — 2009–2021 降本段与 2021–2026 回升段方向相反，同时与资本成本敏感性三档对照。
- **Composition**: 8:4 非对称分析页：左侧 8 列放置高精度 0.0 px 校准折线图（显式保留 2022 断口，红色标注 2021 $36 历史低点与 2026 $69 拐点），右侧 4 列垂直排布 WACC 资本成本敏感性阶梯、陆上风电同期对照以及 IRENA 独立全球口径注释框。
- **Title**: 十七年降 81% 之后，光伏 LCOE 在 2021 年触底并回升 85%
- **Core message**: 成本曲线已经转向，利率与融资成本本身就能让光伏贵出近六成，与技术进步无关。
- **Content**:
  · Lazard 美国无补贴公用事业级光伏 LCOE 均值（USD/MWh）：2009 $359 · 2010 $248 · 2011 $157 · 2012 $125 · 2013 $98 · 2014 $79 · 2015 $64 · 2016 $55 · 2017 $50 · 2018 $43 · 2019 $40 · 2020 $37 · 2021 $36（历史最低）· 2022 无版本（图上保留断口，零插值）· 2023 $60 · 2024 $61 · 2025 $58 · 2026 $69
  · 资本成本敏感性（Lazard v19.0 均值，USD/MWh）：税后 IRR/WACC 4.2% 时 $53 → 基准 7.7% 时 $69 → 10.0% 时 $83（利率抬升即贵约 57%）
  · 速度对照锚：同期 Lazard 陆上风电仅降 52%（CAGR −4%，2021–2026 回升 70%），光伏降幅仍居全部电源之首
  · 独立全球口径（IRENA，绝不与 Lazard 混算）：2010–2024 全球加权平均降 90%（0.408 → 0.043 USD/kWh，2024 同比已微升 +0.6%），2025 年维持 USD 44/MWh
  · 来源：Lazard LCOE+ 2026（v19.0，美国无补贴）；IRENA / OWID（全球加权，独立对照）
- **Visualization**: `lcoe-trend` — 值驱动折线图，横轴 2009–2026（2022 为 null 断口），纵轴 USD/MWh，标出 2009 $359、2021 $36 与 2026 $69。
- **Native-ready**: lcoe-trend=yes
- **Fact IDs**: F001, F002, F003, F004, F005, F006, F007, F008, F009, F081
- **Motion suggestion**: 顶标红线自 P01 Morph 承接；折线图进入后，2021 反转节点标记沿路径定位并触发强调，右侧 WACC 敏感性卡片与 IRENA 独立注记随后依次展开。

#### Slide 03 - 同一口径下的十种新增电源

- **Audience move**: 从“光伏大概比较便宜” → 能在同一张标尺上定位十种电源的精确成本区间，并牢记这张标尺刻意排除了哪些电网成本。
- **Relationships**: order — 十种电源按 LCOE 下限升序排列；overlap — 陆上风电、公用事业级光伏与天然气联合循环区间重叠；contrast — 同一指标下美式无补贴区间与 IRENA 全球加权/国别差异对照。
- **Composition**: 左侧 7.5 列承载十种新增电源水平区间条形图（光伏行以信号红锁定焦点，区间深浅双色编码下限与展幅）；右侧 4.5 列按“Lazard 原文边界红框 → IRENA 全球胜率 → 五国辐照/成本极差条带”三层瑞士结构叠排。
- **Title**: 在同一无补贴口径下，光伏与陆上风电是最便宜的新增电源
- **Core message**: 光伏的度电成本优势真实存在，但它成立在一张明确扣除了间歇性与电网影响的标尺上。
- **Content**:
  · Lazard LCOE v19.0（2026，美国无补贴，USD/MWh）：陆上风电 $37–$99 · 公用事业级光伏 $40–$98 · 陆上风电+储能 $49–$140 · 天然气联合循环 $51–$129 · 光伏+储能 $61–$156 · 燃煤 $72–$177 · 社区/工商业光伏 $88–$197 · 海上风电 $105–$167 · 天然气调峰 $144–$276 · 美国核电 $175–$255
  · 必备模型假设：天然气 $3.45、燃煤 $1.47、核燃料 $0.85/MMBTU；资本结构 60% 债务（8%）+ 40% 权益（12%）；燃煤按 v14.0 通胀调整，核电基于 Vogtle 3/4 造价
  · Lazard 自述边界（必随图出现）：分析不考虑可再生能源的间歇性特征，也不考虑新增部署带来的电网影响
  · IRENA 全球口径对照（不与左图混画）：2024 年新建光伏比最低成本化石方案低 41%（陆风低 53%），当年 91% 新建可再生项目低于新建化石机组
  · 国别极差（IRENA，constant 2025 USD/kWh）：印度 0.035 · 中国 0.036 · 美国 0.062 · 德国 0.065 · 日本 0.123（2024，约中国 3.7 倍）
- **Visualization**: `source-cost-range` — 值驱动水平堆叠区间条形图，下限与区间宽度两段合计上限，光伏以信号红强调，右端直标 `$低–$高`。
- **Native-ready**: source-cost-range=yes
- **Fact IDs**: F011, F012, F013, F014, F015, F016, F017, F018, F019, F020, F024, F025, F026, F083, F084
- **Motion suggestion**: 区间图与光伏红色基准行先建立标尺，随后右侧 Lazard 原文免责红框、IRENA 全球胜率、五国极差逐级进入；免责红框提供点击揭示补充假设或直接分步强调。

#### Slide 04 - 论证总纲：三条判断与电力格局拐点

- **Audience move**: 从零散价格印象 → 掌握贯穿全卷的三段式因果框架（制造端 → 系统端 → 电网端），并认知光伏规模已历史性改写全球发电结构。
- **Relationships**: parent — 一条漆黑总判断分解为互不重叠的三段产业链判断；order — 按“便宜从哪来 → 钱挪去哪 → 真正卡在哪”递进。
- **Composition**: 上部全宽漆黑总判断通栏；中部三等宽瑞士栅格列承载 `01 / 02 / 03` 巨型序号、图标、判断句与硬锚数据；底部一条精炼的 Ember 2025 全球发电历史转折数据带（光伏 2,778 TWh 首超风电、满足 75% 增量、可再生 33.8% 百年首超煤电 33.0%）。
- **Title**: 三条判断：成本从哪来、钱挪去哪、真正卡在哪
- **Core message**: 光伏便宜由学习率产生，已挪至系统侧，并正在被电网与消纳稀缺重新定价。
- **Content**:
  · 总判断：光伏成本优势由制造规模学习率驱动，已从组件转移至 BOS 与储能，如今正被并网与消纳稀缺重新定价
  · 01 制造端（便宜从哪来）：学习率 20%——累计装机每翻番，组件价降 20%，但当前 $0.09/W 含卖方亏损
  · 02 系统端（还会更便宜吗）：组件已退居系统成本 30%，BOS+人工达 $0.57/Wdc，储能电芯跌而 LCOS 反涨 39%
  · 03 电网端（真正卡在哪）：美国并网中位等 61 个月、2,061 GW 排队，欧洲午间负电价激增致捕获系数塌方
  · 规模背景锚（Ember 2025）：全球光伏发电 2,778 TWh 首超风电（占比 8.75%，+636 TWh 创单一电源年增纪录，满足 75% 电力需求增量）；可再生 33.8% 自 1919 年来首超煤电 33.0%
- **Fact IDs**: F027, F040, F045, F054, F060, F071, F072, F073, F074, F075, F076
- **Motion suggestion**: 漆黑总判断通栏率先进入，01→02→03 三列沿阅读顺序依次呈现，底部 2025 历史里程碑带收尾；`01` 序号模块作为 Morph 起点无缝放大承接至 P05。

### Part 2: 判断一 · 便宜来自学习率，但低价含亏损

#### Slide 05 - 判断一导言：学习率，而非补贴或运气

- **Audience move**: 从总体地图进入第一板块 → 理解光伏与煤电在成本演化上属于完全不同的物理/制造规律（Wright's Law）。
- **Relationships**: contrast — 遵循 Wright's Law 呈指数下降的模块化技术（光伏、电池、计算机）vs 不遵循该规律的传统品（燃煤电厂、冰箱、自行车）。
- **Composition**: 瑞士极简呼吸海报页：左侧 4 列放置巨型建筑尺度 `01` 与信号红短标轴；右侧 8 列上方为大幅断言标题与核心追问，下方以极简双栏对照结构呈现“遵循 Wright's Law vs 不遵循 Wright's Law”的因果分界，保留 45% 以上纯白负空间。
- **Title**: 便宜来自学习率，不是补贴，也不是运气
- **Core message**: 补贴只能解释短期波动，持续四十年的 −20% 学习率才是光伏与煤电的因果分水岭。
- **Content**:
  · 章节号 01 · 判断一：生产端因果机制
  · 核心发问：如果 −81% 不是补贴堆出来的，它从何而来？
  · 遵循 Wright's Law（价格随累计产量翻番恒定下降）：光伏组件 · 锂离子电池 · 计算机芯片
  · 不遵循 Wright's Law（价格长期平台化或通胀驱动）：燃煤电厂 · 冰箱 · 自行车（Our World in Data）
- **Fact IDs**: F027, F032
- **Motion suggestion**: `01` 序号块自 P04 经 Morph 平滑放大就位，断言标题淡入，右侧 Wright's Law 对比块先后揭示并轻度强调核心结论。

#### Slide 06 - Swanson 定律与四十年组件价格塌缩

- **Audience move**: 从定性概念 → 掌握可外推的定量规律（累计装机翻番 → 价格 −20%）与半个世纪的量级跃迁。
- **Relationships**: link — 全球累计装机从 0.54 MW 跃升至 2,378 GW 与组件价从 $132.38 跌至 $0.265/W 存在学习曲线因果关联；order — 2010–2024 年组件均价构成时间序列。
- **Composition**: 左侧 4.5 列以瑞士建筑尺度上下对置“1975 $132.38/W → 2024 $0.265/W”起止锚点与“−20% 每翻一番”机制卡，并列出累计装机四级跃迁标尺；右侧 7.5 列放置 2010–2024 组件价格塌缩面积图（0.0 px 校准原生图表）。
- **Title**: 累计装机每翻一番，组件价格降 20%——四十年未变
- **Core message**: 半个世纪累计装机放大逾四百万倍，驱动组件实际价格从 $132.38/W 塌缩至 $0.265/W。
- **Content**:
  · 定律：全球累计光伏装机每翻一番，组件价格下降 20%，即 Swanson's law（以 SunPower 创始人 Richard Swanson 命名，OWID）
  · 半世纪量级（constant 2025 USD/W）：1975 年 $132.38 → 1985 $17.22 → 2000 $6.50 → 2024 $0.265（累计降幅 99.8%）
  · 近段可画序列（constant 2025 USD/W）：2010 $2.51 · 2015 $0.736 · 2020 $0.370 · 2021 $0.332 · 2022 $0.366 · 2023 $0.322 · 2024 $0.265
  · 累计装机分母（MW）：1975 年 0.54 → 2010 年 39,849 → 2020 年 710,726 → 2025 年 2,378,042 MW（约 2.38 TW）
  · 图表说明：1975–2005 早期价格在线性纵轴下量级悬殊，右图聚焦 2010–2024 近段走势，早期锚点左列明示
- **Visualization**: `module-price-decline` — 值驱动面积图，横轴 2010–2024（按源数据年份节点），纵轴 constant 2025 USD/W，深日赭/漆黑风格呈现塌缩量级。
- **Native-ready**: module-price-decline=yes
- **Fact IDs**: F027, F028, F029, F030, F031
- **Motion suggestion**: 左侧 −20% 定律与 1975→2024 悬殊跨度先立锚，随后右侧面积图从左向右擦除揭示，末尾标出 2024 $0.265/W 终点。

#### Slide 07 - 产能过剩、亏损价与全球三倍价差

- **Audience move**: 从“学习率会继续送来更低价” → 看清今天的 $0.09/W 现货价包含制造商 −10% 亏损与两倍产能过剩，且美国/印度根本买不到这个价。
- **Relationships**: link — 1,100–1,350 GW 过剩产能 → 跌破成本的 $0.09/W 现货价 → −10% 利润率与近 $50 亿累计亏损；contrast — 全球均价 $0.09/W 与印度 $0.15/W、美国 $0.27/W 存在三倍到岸价差。
- **Composition**: 顶部三列建筑尺度反差 KPI（信号红 `$0.09/W` · 漆黑 `−10%` · 页岩灰 `55–65%`）；中部通栏产能 vs 装机过剩对比矢量条（1,100–1,350 GW 产能 vs 2025 年 647 GW 新增装机，中国占 58%）；下部左右双栏——左栏剖析“卖方亏损补贴”因果，右栏用精准水平倍差矢量条直观呈现全球 1× / 印度 1.7× / 美国 3.0× 现货价差与 75–95% 供应链集中度。
- **Title**: 今天的组件价格里含着制造商的亏损，它不是可持续均衡价
- **Core message**: 学习率解释四十年趋势，但 $0.09/W 是产能两倍于需求的价格战产物，且全球市场高度割裂。
- **Content**:
  · 现货均价：$0.09/W（2024 全球批发现货同比 −45%，2025H1 持平，低于含中国头部在内的多数企业成本，IEA）
  · 行业亏损：中国光伏价自 2023 跌超 60%，头部制造商利润率 −10%，2024 年初以来累计亏损近 USD 50 亿（IEA）
  · 产能过剩：2024 全球组件产能 1,100–1,350 GW（超当年装机两倍），利用率由 60–80% 降至 55–65%，短期或破 50%
  · 装机规模：2025 全球新增 647 GW（同比 +11%，Ember；IEA 口径破 600 GW，2030 达 700 GW/年），占可再生新增近 80%；中国 370 GW（IEA）/ 378 GWdc（Ember，占 58%）
  · 区域割裂（2025H1 现货）：全球均价 $0.09/W · 印度本土 $0.15/W（+70%）· 运往美国 $0.27/W（3 倍）；2030 年中国仍占供应链产能 75–95%（关键环节 >90%）
- **Fact IDs**: F033, F034, F035, F036, F037, F039, F040, F041, F042, F043
- **Motion suggestion**: 三个核心亏损/过剩 KPI 依次重击出现（$0.09/W 触发脉冲强调），中部产能过剩横条展开，下方左栏亏损逻辑与右栏 3× 区域价差条带对照入场。

### Part 3: 判断二 · 成本中心已从组件挪走

#### Slide 08 - 判断二导言：组件退场后的新成本中心

- **Audience move**: 从制造端转向电站项目账本 → 明白把谈判火力全放在组件砍价上已错配目标。
- **Relationships**: contrast — 2010 年组件占 44% 主导 vs 2024 年组件仅占 30%、BOS+人工与储能成为真正主战场。
- **Composition**: 与 P05 呼应又具新变化的瑞士呼吸海报页：左侧巨型建筑尺度 `02` 与深日赭/信号红双色比例转移矢量示意带（44%→30% 权重右移至非组件与储能）；右侧断言标题、核心发问与一条精炼的项目采购警示。
- **Title**: 成本中心已经从组件挪到了 BOS 与储能
- **Core message**: 组件绝对成本跌去近九成后，决定项目资本开支的已是非组件工程与配套储能。
- **Content**:
  · 章节号 02 · 判断二：系统端成本结构重构
  · 核心发问：组件降了九成之后，剩下的每一美元究竟花在哪里？
  · 权重易位预告：2010 年组件是最大单项（44%）；2024 年 BOS + 人工（$0.57/Wdc）已大幅反超组件（$0.35/Wdc）
- **Fact IDs**: F044, F045
- **Motion suggestion**: 建筑尺度 `02` 与权重转移示意带进入，红黑权重条由组件侧右移示意，为 P09 的堆叠柱状实证蓄力。

#### Slide 09 - 系统成本结构：2010 vs 2024 易位与 2021 见底

- **Audience move**: 从“组件决定电站造价” → 亲眼看见五项拆解中组件退居 30%，且系统总成本本身与 LCOE 同步在 2021 年见底。
- **Relationships**: parent — 美国公用事业级电站总造价拆解为组件、逆变器、BOS、人工、软成本五项；contrast — 2010 年 $6.94/Wdc 与 2024 年 $1.15/Wdc 同标尺对比。
- **Composition**: 左侧 5 列呈现五项结构易位解读、2010–2024 总成本序列（红色高亮 2021 $1.08/Wdc 历史最低点与 2022–2024 震荡）及 IRENA 全球独立口径两份报告并列注释；右侧 7 列放置 NREL 2010 vs 2024 五分项堆叠柱状图（0.0 px 校准原生图表）。
- **Title**: 组件从系统成本的 44% 降到 30%，总造价却在 2021 年见底
- **Core message**: 2024 年 BOS 与人工合计 $0.57/Wdc 已远超组件 $0.35/Wdc，系统造价自 2021 年 $1.08/Wdc 触底后持续高位震荡。
- **Content**:
  · NREL 美国 100 MWdc 单轴跟踪基准（2024 USD，$/Wdc）：
    2010 年合计 $6.94：组件 $3.08（44%）· 逆变器 $0.35 · BOS $0.96 · 人工 $0.79 · 软成本 $1.77
    2024 年合计 $1.15：组件 $0.35（30%）· 逆变器 $0.03 · BOS $0.33 · 人工 $0.24 · 软成本 $0.20
  · 结构易位：组件绝对值降 89%，但 BOS + 人工（$0.57，占 50%）已取代组件成为最大成本块
  · 历史低点（2024 USD，$/Wdc）：2010 $6.94 → 2016 $1.99 → 2020 $1.23 → 2021 $1.08（历史最低）→ 2022 $1.14 → 2023 $1.24 → 2024 $1.15
  · IRENA 全球口径（独立报告，不做平均）：IRENA 2026《24/7 renewables》援引 2010–2024 降 87% 至 USD 708/kW；IRENA《Costs in 2024》报告为 USD 691/kW
- **Visualization**: `system-cost-split` — 值驱动堆叠柱状图，2010 与 2024 两柱、五项成本分项，单位 $/Wdc（2024 USD）。
- **Native-ready**: system-cost-split=yes
- **Fact IDs**: F044, F045, F046, F047, F048
- **Motion suggestion**: 右侧堆叠柱状图自下而上建立 2010 vs 2024 量级对比，随后左侧“44%→30% 易位”与“2021 $1.08 触底”红色标注带先后突出。

#### Slide 10 - 储能背离：电芯创新低 vs 项目 LCOS 涨 39%

- **Audience move**: 从“电池降价所以配储一定便宜” → 精准拆解电芯商品价与项目级度电成本的剪刀差，并带走 `firm LCOE` 这一可调度性决策指标。
- **Relationships**: contrast — BNEF 全球电池组价格创新低（$108 / 储能专用 $70/kWh）与 Lazard 美国独立储能 LCOS 2020–2026 上涨 39% 形成直接剪刀差；order — 2020–2026 LCOS 区间演变（保留 2022 断口）。
- **Composition**: 严格中轴二分瑞士版面：左侧 4.5 列以冷灰与日赭色展示“在降：电芯与全生命周期 firm LCOE”三大硬数字；中轴细垂直线切开反转；右侧 7.5 列放置 Lazard 100 MW/4h 独立储能 LCOS 上下限双折线图（0.0 px 校准，保留 2022 断口，红色高亮 2026 关税驱动反弹至 $210–$292/MWh）。
- **Title**: 电芯价格在创新低，项目级储能 LCOS 却涨了 39%
- **Core message**: 电芯报价不等于项目度电成本；关税与系统集成拉升了美国独立储能 LCOS，而 IRENA firm LCOE 提供了可调度供电的新标尺。
- **Content**:
  · 在降 · 电芯价格（BNEF 2025，real 2025 USD）：全球电池组均价 $108/kWh（同比 −8%，较 2010 约 $1,474 降 93%）；储能专用电芯骤降 45% 至 $70/kWh（最低细分市场）；IRENA 口径 2010–2024 降 93% 至 $197/kWh，2025 再降约 30%
  · 在涨 · 独立储能 LCOS（Lazard 100 MW/4h，美国无补贴，$/MWh）：2020 $132–$245 · 2021 $131–$232 · 2022 无版本 · 2023 $200–$257 · 2024 $170–$296 · 2025 $115–$254 · 2026 $210–$292（累计 +39%，CAGR +6%）
  · 反转主因：2026 年逆转前一年降势，主因锂电池进口关税落地，切断低价中国电芯供应
  · 决策合成指标（IRENA 2026.05《24/7 renewables》firm LCOE）：高资源区 2025 年 USD 54–82/MWh，2030 预计再降 30%、2035 降 40%（最优站点 <$50/MWh）；中国 90% 可靠性低至 $30/MWh、99% 约 $46/MWh（Lazard 同口径光伏+储能为 $61–$156/MWh）
- **Visualization**: `storage-lcos-range` — 值驱动双折线图（LCOS 下限与上限），横轴 2020–2026（2022 为 null 断口），纵轴 USD/MWh。
- **Native-ready**: storage-lcos-range=yes
- **Fact IDs**: F012, F049, F050, F051, F052, F053, F054, F055, F056, F057
- **Motion suggestion**: 左侧“电芯创新低”指标块先出现并随后轻度变暗（after_effect dim）让位给右侧红色上扬的 LCOS 折线与关税反转标注，最后底部 firm LCOE 决策框弹出收束。

### Part 4: 判断三 · 真正的瓶颈在电网与消纳

#### Slide 11 - 判断三 · 并网排队：61 个月等待与 2,061 GW 拥堵

- **Audience move**: 从“电网只是背景约束” → 记牢并网时间翻三倍（22→61 个月）、2,061 GW 在途排队与全球每年 3,000 亿美元电网投资缺口。
- **Relationships**: order — 2008 / 2015 / 2025 并网中位等待月数呈陡峭上升；membership — 美国队列 2,061 GW 按光伏、储能、天然气、风电构成，同时映射全球 3,000 GW 排队与 8,000 万公里线路需求。
- **Composition**: 顶部嵌入精炼 `03` 章节角标与断言标题；左侧 5.5 列放置 2008/2015/2025 并网等待月数柱状图（0.0 px 校准，2025 年 61 个月以信号红突出）；右侧 6.5 列上下两区——上区用瑞士水平比例条展示 2,061 GW 队列构成（点出天然气同比 +86% 激增），下区以三联精密指标卡片呈现全球 3,000 GW 排队、8,000 万公里电网再造、投资停滞 $300B 需翻倍至 $600B+。
- **Title**: 并网中位等待从 22 个月拉长到 61 个月，美国排队压着 2,061 GW
- **Core message**: 排在并网队列里的便宜电不产生任何度电价值；五年等待的时间成本已吞噬组件降价红利。
- **Content**:
  · 章节标记 03 · 电网接入与输电瓶颈
  · 中位等待时长（Berkeley Lab《Queued Up: 2026》）：2008 年 22 个月 → 2015 年 36 个月 → 2025 年 61 个月（十七年翻近三倍）
  · 美国输电排队（截至 2025 底）：8,244 个项目、合计 2,061 GW（发电 1,312 + 储能 749 GW）；构成：光伏 773 GW（同比 −19%）、储能 749 GW（−16%）、风电 220 GW（−19%）、天然气激增 +86% 至 253 GW；另有 549 GW 已签/草签协议仍未投运
  · 全球电网缺口（IEA）：至少 3,000 GW 可再生项目排队（1,500 GW 后期，为 2022 全球风光新增 5 倍）；2040 前需新增或更换 8,000 万公里线路（相当于再造一个现有全球电网）；年投资自 2015 停滞在约 $3,000 亿，2030 前需翻倍至 $6,000 亿以上
- **Visualization**: `queue-wait-months` — 值驱动柱状图，三个年份类别（2008、2015、2025），纵轴为并网申请至商运中位月数，2025 柱以信号红强调。
- **Native-ready**: queue-wait-months=yes
- **Fact IDs**: F058, F059, F060, F061, F062, F063, F064
- **Motion suggestion**: 左侧柱状图随等待时间拉长呈现，61 个月红柱脉冲强调；右侧队列结构比例带与全球三大电网投资硬缺口依次展开。

#### Slide 12 - 鸭子曲线、午间负电价与捕获价值贬损

- **Audience move**: 从“度电成本低就赚钱” → 看穿高渗透率下“午间鸭子曲线净负荷塌陷 → 负电价暴增 → 捕获系数腰斩”的价值自噬机制，同时分清“瓶颈在电网”与“电网成本是否抵消优势”的边界。
- **Relationships**: link — 午间光伏集中出力 → 净负荷深谷与负电价窗口 → 捕获电价与捕获系数崩塌；contrast — 欧洲四国 2025 与 2026 同月负电价小时数同比翻升，并对照中国治理代价与加州春季弃光。
- **Composition**: 上下与左右兼顾的瑞士双视窗分析页：左侧 5.5 列上方为精绘 **瑞士矢量鸭子曲线与午间负电价/灵活性机制图**（清晰标示总负荷、午间光伏过剩导致净负荷深凹/负电价窗、傍晚陡坡爬坡与储能/需求响应削峰填谷路径），下方紧凑并排加州 CAISO（340 万 MWh、93% 光伏）与中国弃光治理（15%→<3%→2024 放宽上限后 3.2%）两条实证；右侧 6.5 列上方放置欧洲四国 2025 vs 2026 同月负电价小时分组柱/条图（0.0 px 校准原生图表），下方嵌捕获系数塌方红带（法 0.42→0.10 −75%、西 0.71→0.18、德捕获率 98%→54%）及拥堵成本克制声明。
- **Title**: 午间负电价激增、捕获系数崩塌，光伏卖出的每度电正在贬值
- **Core message**: LCOE 在跌，但午间集中出力让每度电能卖出的电价跌得更快——这是“最便宜的电”最锋利的现实反例。
- **Content**:
  · 机制图（鸭子曲线与价格自噬）：日间光伏出力集中压低午间净负荷至负电价区，傍晚出力骤降拉出陡峭爬坡，系统缺乏储能、互联与需求响应时直接表现为弃光与价格自噬（IEA）
  · 欧洲月度负电价激增（Pexapark，2025→2026 同月）：法国 4 月 90→139 小时 · 德国 75→123 · 波兰 75→87 · 西班牙 2 月 0→148（IEA 2023→2024 全年：法 12× 至 ~350h、德翻倍至 ~460h、英 9× 至 ~230h）
  · 捕获系数同步塌方（Pexapark）：法国 4 月 0.42→0.10（−75%）· 西班牙 2 月 0.71→0.18 · 德国 0.40→0.26（德国全年捕获率 2022 年 98% → 2024 年 59%/EUR 47 → 2025 年 ~54%）
  · 弃光实证：加州 CAISO 2024 弃风光 340 万 MWh（+29%，光伏占 93%，WEIM 避弃 27.4 万 MWh）；中国经年均 $880 亿电网投资将弃电由 15% 压至 <3%，2024 放宽上限至 10% 后弃光回升至 3.2%
  · 克制边界（IEA）：德国补救成本 >EUR 5/MWh、西班牙 ~EUR 4/MWh（占居民电费 0.5–1.5%），美国 <$1 至 MISO $12/MWh——证明瓶颈在电网，但不代表电网成本已抵消光伏优势
- **Visualization**: `negative-price-hours` — 值驱动分组水平条形图，法国 4 月、德国 4 月、波兰 4 月、西班牙 2 月四类，2025 与 2026 两系列，单位小时。
- **Native-ready**: negative-price-hours=yes
- **Fact IDs**: F065, F066, F067, F068, F069, F070, F086, F087, F088, F089
- **Motion suggestion**: 左侧鸭子曲线矢量图与午间负电价窗口先呈现并做动态路径高亮，右侧欧洲负电价分组图与捕获率红带随之对照入场，最后揭示底部“成本尚小但信号明确”的边界提示。

### Part 5: 方法论红线与投资决策重构

#### Slide 13 - 口径对齐与 LCOE 指标的真实边界

- **Audience move**: 从“拿着几个 LCOE 均值到处比” → 掌握四家核心机构的严格口径差异表，学会在引用任何 LCOE 数字时附带排除项与限定条件。
- **Relationships**: contrast — Lazard / IRENA / NREL / BloombergNEF 四家机构在地域、补贴、单位基年与最新值上完全不同，不可平均或互换；contrast — Lazard LCOE 明确排除的三项电网成本 vs Lazard 调峰分析的正面回应。
- **Composition**: 上部全宽承载 4×4 原生语义对照表（漆黑瑞士表头，信号红点出“不可平均”核心警示）；下部左右双栏——左栏列 Lazard LCOE 三项明确未纳入成本，右栏并置 Lazard Cost of Firming 正面结论与 IEA WEO 2020 完整限定原话引文框。
- **Title**: “最便宜”有四种口径，它们不可平均、也不可互换
- **Core message**: 2024 年 Lazard 均值 $61/MWh 与 IRENA $43/MWh 相差逾四成——这是口径差异而非矛盾，引用前必须先对齐边界。
- **Content**:
  · 四机构对照表（机构 / 地域与补贴口径 / 单位与基年 / 最新核验值）：
    Lazard LCOE v19.0 | 美国、无补贴、新建项目区间 | USD/MWh（当年） | 2026 公用事业光伏 $40–$98（均值 $69）
    IRENA | 全球加权平均、实际投产项目 | USD/kWh（报告当年美元） | 2024 $0.043/kWh；2025 USD 44/MWh
    NREL | 美国基准电站（100 MWdc 单轴跟踪） | ¢/kWh（2024 USD） | 2024 4.8¢/kWh（总造价 $1.15/Wdc）
    BloombergNEF | 全球锂电池组价格调查 | USD/kWh（real 2025 USD） | 2025 均价 $108（储能专用 $70）
  · Lazard 明确未纳入三项：输电队列改革与网络升级等输电事项 · 拥堵、弃电与其他并网整合成本 · 许可与其他开发成本
  · 正面回应（Lazard 2026）：即便计入间歇性调峰成本（Cost of Firming Intermittency），可再生能源与新建燃气联合循环相比总体仍具竞争力
  · 权威原话（须保留两项限定条件，不得删节）：“For projects with low-cost financing that tap high-quality resources, solar PV is now the cheapest source of electricity in history.”——IEA《World Energy Outlook 2020》（2020.10）
- **Visualization**: `lcoe-methodology-table` — 4 列 5 行纯文字语义对照表（含表头），精确区分机构、口径、单位与最新值。
- **Native-ready**: lcoe-methodology-table=yes
- **Fact IDs**: F002, F007, F008, F010, F011, F045, F049, F051, F079, F084, F085, F090
- **Motion suggestion**: 顶部原生对照表稳定呈现，随后下方“未纳入三项红框”与“Firming 回应 + IEA 完整限定原话”通过清晰的阅读顺序或点击交互对照展开。

#### Slide 14 - 决策建议与可复核来源索引

- **Audience move**: 从理解全部证据 → 获得四条可立即用于投资评审会的资本排序动作，并拥有一键核验八大权威报告原文的原生超链接索引。
- **Relationships**: order — 四条决策动作按“纠偏旧价表 → 弃用线性降本假设 → 转向可调度指标 → 抢占并网与消纳节点”递进；link — 每条建议直接回扣前文核心证据。
- **Composition**: 顶部断言收束标题与左侧漆黑行动摘要竖轴；主体 4 条瑞士编号横向决策带自上而下排开（01–03 漆黑标号、04 信号红核心落点）；底部在细规则线下排布 8 个原生可点击权威来源超链接及全卷取数纪律声明。
- **Closing impact**: 收束（binding）——把资本与注意力从“买最便宜组件”，移到“买最好的并网位置与可调度性”。构图为 Reference。
- **Title**: 把预算从最便宜的组件，移到最好的并网位置与可调度性
- **Core message**: 2026 年电力投资的胜负手已从组件采购价差转移至并网节点排位、融资成本控制与 firm LCOE 能力。
- **Content**:
  · 01 废弃 2020 年前的旧价格表：同一口径下光伏 LCOE 已降 81–90%，91% 新建可再生项目已低于新建化石机组
  · 02 停止假设成本会继续单调下降：Lazard 与 NREL 两条独立序列均在 2021 见底回升，当前 $0.09/W 含卖方亏损且 WACC 对成本影响高达六成
  · 03 用 firm LCOE 替代裸组件单价做项目评估：组件已退至总成本 30%，储能电芯跌而 LCOS 涨 39%，应直接评估可调度组合（高资源区 $54–82/MWh）
  · 04 将并网节点与消纳弹性排在投资排序第一位：美国排队等 61 个月、全球 3,000 GW 在途、欧洲午间捕获系数腰斩——排在队列里或卖在负电价窗口的便宜电毫无价值
  · 取数纪律：全卷 90 条外部事实均标注来源与年份；不同机构口径并列写出，不做平均、不做跨口径换算
- **Hyperlinks**:
  · Lazard LCOE+ 2026 -> https://www.lazard.com/media/kcfconhf/lazards-lcoeplus_vf.pdf
  · IRENA Costs 2024 -> https://www.irena.org/Publications/2025/Jun/Renewable-Power-Generation-Costs-in-2024
  · IEA Renewables 2025 -> https://iea.blob.core.windows.net/assets/76ad6eac-2aa6-4c55-9a55-b8dc0dba9f9e/Renewables2025.pdf
  · NREL TP-7A40-92536 -> https://docs.nrel.gov/docs/fy25osti/92536.pdf
  · Berkeley Lab Queued Up 2026 -> https://emp.lbl.gov/publications/queued-2026-edition-characteristics
  · BNEF 2025 电池价格调查 -> https://about.bnef.com/insights/clean-transport/lithium-ion-battery-pack-prices-fall-to-108-per-kilowatt-hour-despite-rising-metal-prices-bloombergnef/
  · OWID 光伏学习曲线 -> https://ourworldindata.org/learning-curve
  · IEA Grids & Energy Transitions -> https://www.iea.org/reports/electricity-grids-and-secure-energy-transitions/executive-summary
- **Fact IDs**: F003, F004, F009, F025, F040, F042, F045, F054, F056, F060, F062, F063, F081, F086
- **Motion suggestion**: 01→02→03 三条行动带顺序展开，04 信号红核心行动带作为终局落点并施加强调，底部可核验来源超链接栏整体收尾。

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 每页以该页断言结论开场，随后以流畅自然的中文口语散文展开实证逻辑；所有核心数值必须口头交待机构、地域、补贴与年份口径（如将百分数与美元按中文讲述习惯自然读出），补齐页面上因版面克制而压缩的限定条件（如 Lazard 2022 缺口、IRENA 与 Lazard 差异来源、IEA 原话的两项前提）；严禁引入研究文件之外的任何未核验事实
- **Total duration**: 约 25 分钟，14 页平均每页 95–115 秒（封面、章节呼吸页约 50–70 秒，数据密集页与机制页约 110–130 秒）
- **Notes style**: 结论先行、克制、有权威感——能源经济首席顾问在投资委员会上的实证判断口吻
- **Presentation purpose**: 先用同一条曲线的反转事实纠正过时价格认知，再用严谨分口径数据解释学习率、制造亏损、系统成本迁移与电网消纳瓶颈，最终推动决策者将资本与注意力从组件单价转向并网节点与可调度性
