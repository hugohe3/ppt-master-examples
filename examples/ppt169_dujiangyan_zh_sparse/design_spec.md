<!-- ppt-master-schema: design-spec/v1 -->
# 都江堰：一座还在上班的两千岁工程 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 60_opt_dujiangyan |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | 对中国古代水利工程、地理构造与现代灌区运行感兴趣的科普与专业演讲受众 |
| Communication Intent | 以水工工程图纸（DWG-01 至 DWG-14）视角拆解都江堰的选址成因、三件套水力学机理、岁修维护制度与两千年延续至今的现代灌溉实绩 |
| Desired Audience Outcome | 理解都江堰并非靠拦河高坝，而是顺应水势、三件协同并辅以年度岁修制度，才能持续运行两千余年至今 |
| Core Message / Ask / Action | 它给出的答案不是更高的坝，而是把顺应水势的做法，固定成每年都要做的事。 |
| Delivery Context | 现场演讲配合工程图纸精讲，兼顾会后图纸复盘与交互演示 |
| Artifact Afterlife | 科普演讲课件与可交互工程图纸参考档 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit |
| Custom Animations | enabled — explicit |
| Narration Audio | disabled — default |
| Required Coverage | 完整呈现 DWG-01 至 DWG-14 全部水工图纸事实；落地 P02 四段页内跳转、P04 与 P12 原生可编辑表格、P05 与 P11 原生可编辑图表、P05 与 P09 原生 onClick 交互检视、P13 与 P14 全部 4 条官方实链 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: instructional
- **Visual style**: blueprint

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #0E1B2B | Deep river-blueprint navy canvas |
| Secondary background | #132438 | Blueprint sub-sheet and elevated technical panel |
| Primary | #38BDF8 | Luminous Minjiang River cyan-aqua structural linework and intake flow |
| Accent | #F59E0B | Warm flood-stage, amber callout, and critical warning highlight |
| Secondary accent | #2DD4BF | Clean inner-river teal flow and modern automation accent |
| Body text | #F1F5F9 | Crisp snow-white primary typography |
| Secondary text | #94A3B8 | Blueprint coordinate tags, captions, and dimension labels |
| Divider | #263D57 | Restrained engineering gridlines and hairline borders |

## IV. Typography System

- **Title stack**: Arial, Microsoft YaHei
- **Body stack**: Arial, Microsoft YaHei
- **Code stack**: Consolas, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 38 |
| Subtitle | 26 |
| Annotation | 16 |

## V. Layout Principles

- Hydrological Drawing Sheet (`DWG-01`–`DWG-14`) sparse architectural layout with restrained blueprint grid ticks, generous open canvas, crisp vector engineering cross-sections/plans, and zero redundant marketing card clutter.
- Maintain clear photo-text separation on content slides and wide translucent scrims (`max_opacity <= 0.82`) on photographic hero spreads; keep interactive `trigger_shape` controls vertically separated from reveal panels by at least 18 px.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/arrow-right | 目录页内跳转与水流/工序推进指引 |
| tabler-outline/external-link | 官方核验外链档案标识 |
| tabler-outline/hand-click | 放映期点击检视交互提示 |
| tabler-outline/droplet | 灌溉引水与枯水期保灌 |
| tabler-outline/ripple | 岷江洪水、弯道环流与泄洪排沙 |
| tabler-outline/mountain | 岷山出山口与玉垒山地形地貌 |
| tabler-outline/ruler-2 | 水工尺度、高程落差与水则刻度 |
| tabler-outline/calendar | 历代岁修制度与时间轴里程碑 |
| tabler-outline/award | 世界文化遗产与世界灌溉工程遗产认证 |
| tabler-outline/world | 国际遗产评估与跨流域覆盖 |
| tabler-outline/compass | 水工图纸方位与工程测绘标尺 |
| tabler-outline/tools | 岁修淘滩、低堰维护与加固工艺 |
| tabler-outline/shield | 防洪消峰与强震韧性检验 |
| tabler-outline/chart-line | 两千年灌溉面积演进与智慧水网监测 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| 04 | table | table/record_table | 三件一套水工分工总账（鱼嘴 / 飞沙堰 / 宝瓶口） |
| 05 | chart | chart/stacked_bar_chart | 鱼嘴枯水期与洪水期四六分水堆叠比例图 |
| 11 | chart | chart/line_chart | 两千年灌溉面积演进折线图（万亩） |
| 12 | table | table/record_table | 渠系与蓄水层级台账表（2018 口径） |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| dujiangyan_channel_scene.jpg | 都江堰渠首鱼嘴江水实景 | adaptive | user | Existing |
| dujiangyan_weir_aerial.jpg | 都江堰渠首与鱼嘴航拍全景（《都江堰鱼嘴》星星 / Openverse / CC BY-SA 4.0） | adaptive | user | Existing |

## IX. Content Outline

### Part 1: 封面与全讲导览

#### Slide 01 - 封面：都江堰——一座还在上班的两千岁工程

- **Audience move**: 瞬间建立时间跨度反差——将两千多年前的秦代水利视为今天仍在运转的活体工程图纸。
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: 公元前 256 年动工、2025 年仍在为 1164.7 万亩农田配水的反差钩子，叠加鱼嘴石堤劈开岷江江面的实景视角与水工图纸 `DWG-01` 标尺。
- **Title**: 都江堰：一座还在上班的两千岁工程
- **Core message**: 公元前 256 年动工的工程，2025 年仍在为 1164.7 万亩农田配水。
- **Content**: 主标「都江堰」、副标「一座还在上班的两千岁工程」；导语「公元前 256 年动工的工程，2025 年仍在为 1164.7 万亩农田配水。」；关键刻度「公元前 256 年 · 李冰主持兴建」「2025 年 · 仍在供水」；来源：联合国教科文组织世界遗产中心（whc.unesco.org）；四川在线（2025-04）。
- **Composition**: 全出血 `dujiangyan_channel_scene.jpg` 保留右侧鱼嘴石鼻与江面，左侧施加柔和宽幅深江蓝渐变遮罩（`max_opacity=0.82`），以工程图签 `DWG-01` 与细线标尺锚定主副标题与双时代刻度。

#### Slide 02 - 本讲的四段路

- **Audience move**: 帮助听众建立四阶段认知地图，并支持讲者按需点击跳转至对应章节。
- **Relationships**: order: 01 为什么要修 → 02 它怎么工作 → 03 它为什么能活两千年 → 04 它今天在做什么
- **Rhythm**: anchor
- **Title**: 本讲的四段路
- **Core message**: 先看它要解决什么问题，再看它怎么工作，然后看它为什么没坏，最后看它今天在做什么。
- **Content**: 导语（含说明：四段分法为本讲整理的讲解顺序，支持点击跳转）；01 为什么要修（成都平原同时闹涝又闹旱，根子在地形，第 3 页）；02 它怎么工作（分水、排沙、引水——三件工程各管一段，第 4–8 页）；03 它为什么能活两千年（六个字写成口诀，维护写成制度，第 9–10 页）；04 它今天在做什么（全国第一大灌区，2025 年计划灌面 1164.7 万亩，第 11–13 页）。
- **Hyperlinks**: 01 为什么要修 -> `#slide-3`; 02 它怎么工作 -> `#slide-4`; 03 它为什么能活两千年 -> `#slide-9`; 04 它今天在做什么 -> `#slide-11`
- **Composition**: 左窄右宽工程图纸目录布局：左侧放本讲主线说明与蓝图图签 `DWG-02`，右侧以 4 条独立可点击水平图纸条带串联四段路与页码跳转标识。

### Part 2: 为什么要修

#### Slide 03 - 一条出山就发脾气的江

- **Audience move**: 通过 273 米高程落差与玉垒山阻隔的剖面图，直观看见成都平原「西涝东旱」的地形根因。
- **Relationships**: contrast: 汛期西涝（陡降倾泻） vs 玉垒山阻隔东旱；link: 地形落差 → 顺势分水命题
- **Rhythm**: breathing
- **Title**: 一条出山就发脾气的江
- **Core message**: 成都平原同时闹涝又闹旱，根子在陡降地形与玉垒山阻隔——治水命题不是堵死大江，而是顺着地形按季节重分水量。
- **Content**: 地形剖面：岷江出山口 → 陡降急流（都江堰市到成都市区直线约 50 公里，海拔落差高达 273 米）→ 玉垒山横亘东侧 → 成都平原；双重困境：汛期江水顺陡坡倾泻而下，逢涝一片汪洋；玉垒山阻隔江水东流，东旱西涝，逢旱赤地千里；治水命题：不是堵死大江，而是顺着地形按季节重分水量。
- **Composition**: 上部通栏高程纵剖面蓝图（清晰标注 50 公里水平距离、273 米落差尺寸线与玉垒山剖面斜线），下部三列无重框建筑细线拆解逢涝、逢旱与治水命题。

### Part 3: 它怎么工作

#### Slide 04 - 分水—排沙—引水：三件一套

- **Audience move**: 建立渠首三大主体工程的空间拓扑与枯/洪双期分工总账。
- **Relationships**: order: 岷江上游来水 → ① 鱼嘴（分外江/内江） → ② 飞沙堰 → ③ 宝瓶口 → 成都平原
- **Rhythm**: dense
- **Title**: 分水—排沙—引水：三件一套
- **Core message**: 立足海拔 726 米成都平原制高点，鱼嘴、飞沙堰、宝瓶口各管一段，形成无坝引水三件套。
- **Content**: 渠首水工总平面图（岷江上游来水 → ① 鱼嘴 分外江/内江 → ② 飞沙堰 → ③ 宝瓶口 → 成都平原；渠首海拔 726 米、距都江堰市 1 公里，为成都平原制高点）；三件工程分工表：① 鱼嘴（枯水期内江约六成保灌 / 洪水期外江约六成泄洪 / 平旱潦、分四六）；② 飞沙堰（枯水期拦引春水入内江 / 洪水期堰顶溢洪排砂石 / 弯道凸岸排沙）；③ 宝瓶口（枯水期稳定引水入平原 / 洪水期 20 米窄口限洪 / 天然岩石节制闸）。
- **Native-ready**: p04-three-part-table=yes
- **Composition**: 左图右表对称水工蓝图：左侧绘制精密渠首总平面图与高程标尺（作为后续 P08 连续性基准），右侧排布原生可编辑分工表 `p04-three-part-table`。

#### Slide 05 - 鱼嘴：把一条江分成会看季节的两条

- **Audience move**: 通过平面分水示意、原生比例图与枯/洪点击交互检视，掌握鱼嘴「四六分水」随水位自动翻转的原理。
- **Relationships**: contrast: 枯水期（内江 60% / 外江 40%） vs 洪水期（内江 40% / 外江 60%）
- **Rhythm**: dense
- **Title**: 鱼嘴：把一条江分成会看季节的两条
- **Core message**: 无需人工闸门，鱼嘴借河道深窄与宽浅地形差，在枯水期和洪水期自动翻转四六分水比例。
- **Content**: 鱼嘴分水放大平面示意（岷江上游 → 鱼嘴分水堤 → 外江泄洪 / 内江灌溉）；四六分水堆叠比例图（枯水期 内江 60% / 外江 40%；洪水期 内江 40% / 外江 60%）；交互检视项 1「枯水期（冬春）」：水位偏低时约 60% 流量顺深窄内江河槽入灌区，优先保障成都平原农田灌溉；交互检视项 2「洪水期（夏秋）」：水位暴涨漫过浅滩后约 60% 洪水归宽阔外江正流，无人工调节即自动分洪减灾。
- **Native-ready**: p05-yuzui-split-chart=yes
- **Composition**: 左图右复合区：左侧鱼嘴分水局部放大蓝图，右上原生堆叠柱状图 `p05-yuzui-split-chart`，右下设置两个带 `hand-click` 图标的独立触发栏与间距 >= 20 px 的独立揭示面板。

#### Slide 06 - 飞沙堰：让弯道替人排沙

- **Audience move**: 理解弯道环流「凹岸取水、凸岸排沙」的水力学巧思以及 240 米宽、2 米高矮堰的三重职责。
- **Relationships**: link: 内江弯道环流（凹岸深水取水 / 凸岸淤沙排沙） → 飞沙堰三项职责
- **Rhythm**: dense
- **Title**: 飞沙堰：让弯道替人排沙
- **Core message**: 宽 240 米、仅高出河床 2 米的飞沙堰借内江弯道环流，同时完成引春水、泄余洪与排砂石三项任务。
- **Content**: 内江弯道环流图纸（内江来水转弯形成弯道环流，凹岸水深取水、凸岸淤沙排沙，多余水沙越过飞沙堰溢回外江）；关键工程尺度：堰口宽度 240 米、堰坝高出河床仅 2 米；三项职责：① 拦引春水入宝瓶口、② 排泄内江超额洪水、③ 借弯道环流排砂石。
- **Composition**: 左侧绘制内江弯道平面流线与横向环流断面剖图（清水青蓝与泥沙琥珀双色流迹），右侧以超大工程标注「240 米 / 2 米」统领三项职责编号条。

#### Slide 07 - 宝瓶口：一道不会关上的闸门

- **Audience move**: 理解人工劈山造就的恒定岩石节制口，以及刻于左岸石壁的二十四划「水则」古代水文标尺。
- **Relationships**: link: 玉垒山劈凿离堆形成恒定岩石窄口（80×20×40 米） + 左岸水则 24 划水位观测体系
- **Rhythm**: dense
- **Title**: 宝瓶口：一道不会关上的闸门
- **Core message**: 人工劈开玉垒山形成的 20 米岩石咽喉永不失灵，配以左岸 24 划「水则」实现精准水位观测。
- **Content**: 宝瓶口平面/断面图纸：人工劈凿玉垒山岩壁切开「离堆」，形成长 80 米、宽 20 米、高 40 米恒定狭窄岩石咽喉，无需开关永不失灵，超额洪水已由上游飞沙堰溢回外江；右侧「水则 · 二十四划」标尺图解：左岸石壁刻有「水则」24 划，每划一市尺（1/3 米），用以观测岷江水位涨落、指导历代水量调度。
- **Composition**: 左 60% 绘制玉垒山与离堆岩石咽喉平面与横断面尺度图（80 m × 20 m × 40 m），右 40% 绘制竖向精密石壁 24 划水则水尺示意图与水位读数注释。

#### Slide 08 - 一次洪水里，三件工程的动作顺序

- **Audience move**: 将前四页拆开的单个工程重新串成一场真实洪水里的三级联动消峰流水线。
- **Relationships**: order: 第一步 鱼嘴分走约六成入外江 → 第二步 飞沙堰 2 米堰顶溢排余洪与砂石 → 第三步 宝瓶口 20 米窄口锁死进水上限
- **Rhythm**: breathing
- **Title**: 一次洪水里，三件工程的动作顺序
- **Core message**: 三件工程相辅相成，在一次洪水中串联成三级自动消峰系统。
- **Content**: 延续第 4 页渠首水工总图串联防洪三工序：第一步 · 鱼嘴（洪水期把约六成水推入外江，分流分沙）；第二步 · 飞沙堰（多余水沙从 2 米堰顶溢回外江，泄洪排沙）；第三步 · 宝瓶口（20 米窄口把进水压在上限内，限洪引水）；结论：三件工程相辅相成，构成自动消峰系统。
- **Motion suggestion**: 延续 P04 渠首平面拓扑视觉语言，以三级高亮工序推进展示消峰链路。
- **Composition**: 上部横向大跨度洪水三级消峰水工流程总图，下部三段编号工序卡片与绑定箭头连接，底部细线通栏给出核心结论。

### Part 4: 它为什么能活两千年

#### Slide 09 - 六个字，管了两千年

- **Audience move**: 通过二王庙六字治水口诀、实景航拍与点击机理检视，揭示工程长寿靠的是可执行的水工操作法则。
- **Relationships**: contrast: 深淘滩（保枯期六成深槽引水） vs 低作堰（守 2 米红线泄洪排沙）
- **Rhythm**: dense
- **Title**: 六个字，管了两千年
- **Core message**: 「深淘滩，低作堰」与「逢正抽心，遇弯截角」把复杂水力学压成历代岁修都能照做的红线规则。
- **Content**: 核心口诀「深淘滩，低作堰」·「逢正抽心，遇弯截角」（镶嵌于二王庙石壁）；左侧配实景航拍 `dujiangyan_weir_aerial.jpg`（署名：《都江堰鱼嘴》星星 / Openverse / CC BY-SA 4.0）；右侧交互检视项 1「深淘滩 · 检视水工机理」：岁修必将内江河床淘至规定深度，保住枯水期凹岸深槽约六成引水，防止卵石淤高削弱灌溉能力；交互检视项 2「低作堰 · 检视水工机理」：飞沙堰严守高出河床 2 米红线，确保超额洪水与泥沙翻堰排回外江，宁可岁修补堰，绝不筑高堵死出路。
- **Composition**: 顶部铭文口诀标尺带，左下精密蓝图视窗承载 `dujiangyan_weir_aerial.jpg`（含规范署名注记），右侧放置两个独立 `onClick` 触发栏与下方 >= 20 px 间距的机理揭示区。

#### Slide 10 - 岁修：把维护变成每年都要做的事

- **Audience move**: 破除「古工程原封未动」的迷思——用历代岁修接力时间轴与 2008 强震验证说明制度才是韧性来源。
- **Relationships**: order: 宋代（岁修定制） → 1936（现鱼嘴始建） → 1974（混凝土加固） → 2002（钢筋混凝土固基） → 至今（38.83 亿元 / 1,338 公里）
- **Rhythm**: dense
- **Title**: 岁修：把维护变成每年都要做的事
- **Core message**: 都江堰能扛住两千年与 2008 年强震，靠的不是原封未动，而是自宋代成定制、延续至今的历代岁修接力。
- **Content**: 历代岁修时间轴：宋代（岁修成为定制）→ 1936（现鱼嘴始建）→ 1974（修外江闸时混凝土加固）→ 2002（冬修钢筋混凝土固基）→ 至今（十八大以来累计投入 38.83 亿元用于续建配套与岁修维护，新改扩建渠道 1,338 公里）；强震验证点：2008 年 5 月 12 日四川地震中，都江堰水利工程主体基本未受损坏——靠的是历代接力加固，而非两千年原封未动。
- **Composition**: 中部宽幅水平工程时间轴串联 5 个时代刻度节点，下部左区突出「38.83 亿元 / 1,338 公里」当代投入双指标，右区以琥珀金警示左杠框呈现 2008 强震检验结论。

### Part 5: 它今天在做什么

#### Slide 11 - 灌溉面积：一条走了两千年的上升线

- **Audience move**: 用横跨两千年的原生折线图直观感受这座古代工程不仅没退休，反而在当代创出历史新高。
- **Relationships**: order: 建成之初（100） → 1949 年前（280） → 2018（1,076） → 2021（1,090.6） → 2024（1,154.8） → 2025 计划（1,164.7 万亩）
- **Rhythm**: dense
- **Title**: 灌溉面积：一条走了两千年的上升线
- **Core message**: 从建成之初的 100 万亩一路攀升至 2025 年计划用水 1,164.7 万亩，两千岁工程仍在持续扩容。
- **Content**: 原生折线图（单位：万亩；横轴为非等距里程碑年份，2025 为计划用水，其余为当年灌溉面积）：建成之初 100、1949 年前 280、2018 年 1,076、2021 年 1,090.6、2024 年 1,154.8、2025 计划 1,164.7；右侧醒目大数 1,164.7 万亩（2025 年计划用水面积）与近年跃升（2021 年 1,090.6 → 2024 年 1,154.8 万亩）及统计口径说明。
- **Native-ready**: p11-irrigation-growth-chart=yes
- **Composition**: 左 66% 布局原生可编辑折线图 `p11-irrigation-growth-chart`（蓝图深色坐标网格与高亮数据点），右 34% 展示超大 KPI 数值 `1,164.7 万亩`、近三年增长刻度与严谨口径注释。

#### Slide 12 - 今天的都江堰灌区：全国第一大

- **Audience move**: 呈现当代都江堰庞大的渠系水库底盘与自动化、跨区域供水升级实景。
- **Relationships**: parent: 都江堰全国第一大灌区 → 干渠/支渠/末级渠道/水库四层级 + 智慧水网新进展
- **Rhythm**: dense
- **Title**: 今天的都江堰灌区：全国第一大
- **Core message**: 横跨 8 市 41 县、服务 3,142 万人，今天的都江堰正以万公里渠网与自动化闸控迈向现代智慧灌区。
- **Content**: 顶部四核心刻度：1,164.7 万亩（2025 计划用水面积）、8 市 41 县（成都、德阳等）、3,142 万人（灌区常住人口）、605 万亩（2025 计划水稻保栽）；左下渠系与蓄水层级表（2018 口径）：干渠及分干渠（111 条 / 3,567 公里）、万亩以上支渠（268 条 / 3,354 公里）、支渠以下末级渠道（— / 3.5 万余公里）、大中型水库（大 3 / 中 15）（18 座 / 18.54 亿立方米）；右侧智慧水网新进展：2025 年首次向川南经济区供水（计划全年向资中县供水 1,044 万立方米）；关键控制断面 1,264 处计量设施、293 处闸门完成自动化改造；以占全省约 1/20 的土地提供全省 1/4 的粮食产能。
- **Native-ready**: p12-canal-hierarchy-table=yes
- **Composition**: 顶部四列无框高程刻度条，下部左 58% 放置原生可编辑台账表 `p12-canal-hierarchy-table`，右 42% 排布三段带青绿左杠的智慧水网与产能进展。

#### Slide 13 - 两块牌子：2000 与 2018

- **Audience move**: 用两项权威国际遗产认证与可点击官方原始档案，确立都江堰在世界水管理史上的活态标杆地位。
- **Relationships**: contrast: 2000 UNESCO 世界文化遗产（#1001） vs 2018 ICID 世界灌溉工程遗产
- **Rhythm**: dense
- **Title**: 两块牌子：2000 与 2018
- **Core message**: 2000 年世界文化遗产与 2018 年世界灌溉工程遗产双重认证，加上大熊猫栖息地，成就全球少有的「三遗之城」。
- **Content**: 2000 · 世界文化遗产：青城山—都江堰列入 UNESCO《世界遗产名录》（编号 1001），标准 (ii) 认定其为水管理与技术发展史重大里程碑、至今完美履行功能（实链：`https://whc.unesco.org/en/list/1001/`）；2018 · 世界灌溉工程遗产：2018 年 8 月 13 日国际灌溉排水委员会第 69 届理事会（加拿大萨斯卡通）通过列入名录（实链：`https://www.chinanews.com.cn/sh/2018/08-14/8599224.shtml`）；底部说明：连同 2006 年入选世界自然遗产「四川大熊猫栖息地」重要组成部分，都江堰成为全球少有的「三遗之城」。
- **Hyperlinks**: UNESCO 世界遗产名录 #1001 -> `https://whc.unesco.org/en/list/1001/`; 中新网 2018 世界灌溉工程遗产报道 -> `https://www.chinanews.com.cn/sh/2018/08-14/8599224.shtml`
- **Composition**: 双联建筑档案铭牌对称展开（左右分置 2000 与 2018，各带超大年份字标、认证原文摘要与底部独立可点击官方链接区），底栏通长收束「三遗之城」说明。

#### Slide 14 - 收束：它给出的答案不是更高的坝

- **Audience move**: 将工程原理、岁修制度与当代实绩收束为一句话洞察，并留下三条可溯源官方档案实链供会后查验。
- **Relationships**: membership: 工程侧 + 管理侧 + 2025 实绩 → 顺应水势并制度化维护的核心答案
- **Rhythm**: anchor
- **Title**: 它给出的答案不是更高的坝
- **Core message**: 它给出的答案不是更高的坝，而是把顺应水势的做法，固定成每年都要做的事。
- **Content**: 主收束句「它给出的答案不是更高的坝，而是把顺应水势的做法，固定成每年都要做的事。」；三维总结：工程侧（利用地形与河湾水流，凹岸取水、凸岸排沙，不靠拦河坝）、管理侧（岁修自宋代成定制，维护动作写成可背诵规则）、2025 实绩（计划用水面积 1,164.7 万亩，覆盖 8 市 41 县）；三条官方可点击档案链接：UNESCO 世界遗产中心 (#1001) `https://whc.unesco.org/en/list/1001/`、四川在线（2025 春灌报道）`https://sichuan.scol.com.cn/ggxw/202504/82940229.html`、水利文明网（以水为师都江堰）`http://slwm.mwr.gov.cn/wllm/rhal/n01/202209/t20220903_1337304.html`。
- **Hyperlinks**: UNESCO 世界遗产中心 (#1001) -> `https://whc.unesco.org/en/list/1001/`; 四川在线（2025 春灌报道） -> `https://sichuan.scol.com.cn/ggxw/202504/82940229.html`; 水利文明网（以水为师都江堰） -> `http://slwm.mwr.gov.cn/wllm/rhal/n01/202209/t20220903_1337304.html`
- **Composition**: 宽幅工程图纸尾页收束：上半部超大留白突出主收束金句，中段三列无框细线提炼工程/管理/2025 三维结论，底部并排三条可点击官方档案链接条与 `DWG-14` 完结图签。

## Forbidden

- No AI-generated or newly fetched external images — reuse only the two provided project photographs (user)
- Never use missing-glyph-risk arrow characters such as `↗`, `↘`, `▸`, or `➔` (user)
- No text_bounds_overflow or 1-character CJK orphan wraps in tables or labels (user)
