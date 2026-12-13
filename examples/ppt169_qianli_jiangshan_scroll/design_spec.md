<!-- ppt-master-schema: design-spec/v1 -->
# 千里江山图——十八岁少年的青绿山河 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | qianli_jiangshan_scroll_2026 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | 对中国传统艺术、宋画与博物馆文化有兴趣的普通文化受众与展陈观众，多数人见过《千里江山图》片段却未完整读过全卷 |
| Communication Intent | 先以近十二米长卷的真实尺幅与十八岁少年背景建立震撼与悬念，再带领观众自右向左逐段细读故宫真迹扫描、五遍矿物设色工艺与九百年递藏历程，最后呈现当下极少公开展出的珍贵性与当代文化再生，激发观众在下次真迹亮相时赴馆细赏的愿望 |
| Desired Audience Outcome | 观众能清晰复述《千里江山图》的三组核心事实（18岁王希孟半年成画、11.9米青绿五层矿物叠色、2017年故宫首次全卷打开及46天后进入约三年休养期），并留下“下次全卷重展时走进展厅慢慢看”的心愿 |
| Core Message / Ask / Action | 一卷近十二米的青绿山河，是十八岁少年半年心血与矿物重彩的奇迹，也是九百年来历代守护者的接力；它因珍贵而极少展开，每一次相见都值得驻足细读 |
| Delivery Context | 主要为 15–20 分钟有主讲人导览的博物馆文化演讲 / 艺术分享会（现场大屏投影）；次要为会后可独立翻阅与留存的电子展陈画册 |
| Artifact Afterlife | 作为文化沙龙讲稿、博物馆艺术导赏课件及高品位公开示范作品留存复用 |
| Reading Mode | balanced |
| Content Strategy | 严格忠于 19 条已核实来源事实（`sources/qianli_jiangshan_research.facts.json`），零臆造数字或未证实参数；在严格忠实史料的基础上按长卷展陈叙事重组章节与视觉节奏 |
| Design Style | 青绿绢本·展厅长卷（已选方案 0，优于纯米纸素卷方案 1 与全暗室单色方案 2：以古绢浅底与博物馆暗室展柜交替，兼顾长文史料阅读舒适度与青绿真迹发光般的展陈沉浸感；已安装 `narrative-keynote` Style 方向） |
| AI Image Acquisition Path | api |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction (object + Morph transitions) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-13 |

- **Template Application**: 采用已安装的 `narrative-keynote` Style 方向——遵循“建立熟悉世界 → 尺幅张力 → 逐幕真迹证据 → 工艺与人间细节 → 克制卷尾转折 → 九百年回望与当代回响 → 结语召唤 → 卷后静默溯源”的叙事弧线，一页一个主导视觉焦点，克制装潢、拒绝重复卡片栅格，并将全部事实与影像溯源归置于结语之后的第 14 页；身份色彩、字族与页面版式自由设计，导出结构保持 `flat`。

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | Top/Bottom 44–52px, Left/Right 56–64px（暗室全幅画卷视窗可按需横向出血至画布边缘） |
| Content Area | `x=60..1220`（1160px 宽）, `y=48..672`（624px 高） |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: narrative
- **Mode Behavior**: 以 `narrative` 的“情境—张力—证据—转折—回望—邀请”为唯一叙事骨架，结合 `narrative-keynote` 风格规范：P01 暗室开幕立境，P02 抛出十八岁无款少年悬念，P03 以近十二米尺幅制造震撼，P04–P05 暗室展柜分幕细读真迹，P06 揭示五遍矿物设色机理，P07–P08 统览全卷节奏与画中人烟，P09 以最克制的卷尾长幅完成转折，P10–P11 回望九百年递藏与珍稀公开展出，P12 映照当代《只此青绿》文化再生，P13 留下一句结语与赴展邀约，P14 静默收束文献与公版影像溯源。每页标题均为推进叙事的判断句或诗意短句。
- **Visual style**: custom
- **Visual Style References**: editorial, ink-wash
- **Visual Style Behavior**: 融合 `editorial` 的博物馆出版物栅格、细装裱线与衬线/无衬线精微层级，以及 `ink-wash` 的古绢留白、极克制装饰与单点朱砂印记纪律，并以青绿重彩与暗室展柜重塑色彩气质：浅底页采用温润古绢（`#F5EFE2` / `#EAE1CE`），真迹细读、封面、卷尾与结语页切换为博物馆暗室展柜墨底（`#161D22`）令石青石绿真迹如展柜灯下发光；以细装裱线、非对称栏宽、大尺度真迹视窗与克制原生几何组织版面，杜绝密集圆角卡片矩阵与廉价装饰阴影；压图文字必用暗色渐变 scrim 或画面安静区保障高对比度。
- **Theme**: 青绿绢本·展厅长卷（跨页延续母题：古绢装裱细线框、卷轴横贯定位带与单枚朱砂印记，在暗室展柜与古绢展签两种语境间自如呼应）
- **Tone**: 温润厚重、典雅克制、兼具博物馆策展学术严谨与诗意叙事温度

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | `#F5EFE2` | 古绢浅底主画布，用于史料解读、工艺拆解、数据图表与档案溯源页 |
| Secondary background | `#161D22` | 博物馆暗室展柜墨底，用于封面、真迹分幕细读、卷尾转折、当代舞台与结语页 |
| Primary | `#1B5E78` | 石青（Azurite），主视觉强调色、浅底章节主色与核心图表主系列 |
| Accent | `#B53B2B` | 朱砂（Cinnabar），单点焦点印记、长卷定位框与关键转折高亮，严格克制使用 |
| Secondary accent | `#2F7A67` | 石绿（Malachite），第二矿物色、次级图表系列与层次呼应 |
| Body text | `#1E2422` | 徽墨深炭，浅底页正文与标题主色（暗底页反白使用浅绢白 `#F2ECE0` 与柔和暖灰 `#B7B0A2`） |
| Secondary text | `#5E5A50` | 温润烟灰，浅底页图注、文献来源、图表坐标轴与页眉档案标签 |
| Divider | `#D6CBB4` | 古绢装裱细线，浅底页分栏线、表框与尺幅标尺（暗底页用低透明暖线 `#344048`） |
| Surface | `#EAE1CE` | 浅绢展签衬底，用于表头、引言浅托底与次级对比区块 |
| Ochre | `#9E6B3E` | 天然赭石，远山暖韵、年份标尺、装饰金线与图表第三层次 |
| Scrim | `#11171B` | 暗室渐变遮罩基底，确保暗底压图文字对比度远高于 4.5:1 |

### AI Image Strategy

- **Image Rendering**: custom
- **Image Rendering References**: watercolor
- **Image Rendering Behavior**: 宋代工笔博物图谱与矿物标本水彩质感——精细墨线与细腻矿物颗粒肌理并存，保留蓝铜矿、孔雀石、赭石粉末、宋式竹笔与寿山石印的真实器物光泽与温润矿物饱和度，边缘干脆利落、无背景投影、原生透明通道，服从本册石青 `#1B5E78`、石绿 `#2F7A67`、赭石 `#9E6B3E`、朱砂 `#B53B2B` 核心色锚，与故宫真迹扫描同框时宛如博物馆实物标本陈列。
- **Visual**: 博物标本级透明底矿物与文房器物图谱，细腻矿石晶面、瓷碟颜料与温润古绢丝带质感
- **Mood**: 静谧、考究、带有故宫文物修复室与宋代画案的真实触感

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 典雅宋韵衬线 | SimSun | Cambria | serif |
| Body | 现代清晰无衬线 | Microsoft YaHei | Arial | sans-serif |
| Display | 展陈碑刻感大号衬线 | SimSun | Cambria | serif |
| Quote | 题跋诗词古籍衬线 | SimSun | Cambria | serif |
| Data | 博物馆文物编号与坐标等宽体 | Consolas | Microsoft YaHei | monospace |

- **Title stack**: SimSun, Cambria, serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif
- **Display stack**: SimSun, Cambria, serif
- **Quote stack**: SimSun, Cambria, serif
- **Data stack**: Consolas, Microsoft YaHei, monospace
- **Role rationale**: 新增 `Display` 承接封面主标与巨幅尺幅/展陈数字、`Quote` 区分蔡京/溥光/乾隆等原典题跋、`Data` 以等宽字形呈现文物号（`新00146004`）、尺幅坐标（`51.5 × 1191.5 cm`）与纪年区间，强化博物馆档案质感。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 22 |
| Title | 40 |
| Subtitle | 28 |
| Lead | 26 |
| Quote | 28 |
| Display | 72 |
| Annotation | 16 |
| Footnote | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 自上而下、自右向左呼应中国传统手卷观展秩序——先由大尺度真迹视窗、巨幅数字或题跋金句抓眼，再由精炼展签式文字与数据图表逐层展开，最后落于静默档案坐标。
- **Composition tendency**: 遵循 `narrative-keynote` 极简留白与一页一焦点原则：暗室真迹页以横向宽幅展柜视窗主导画面，浅底解读页以非对称双栏（62/38 或 58/42）、装裱细线与单点朱砂印记构成博物馆画册秩序，图表页与表格页留足呼吸边距，绝不堆砌均等卡片网格。
- **Cross-page continuity**: ① 底部/中部全卷缩略条（`scroll_strip.jpg`）与朱砂观察窗在 P03→P04→P05 连续左移，模拟展卷行走；② 细装裱边线与文物坐标眉标保持统一语汇；③ 古绢浅底（`#F5EFE2`）与暗室墨底（`#161D22`）按叙事张力有节奏交替。
- **Spacing posture**: 随 `page_rhythm` 弹性变化——`anchor` 与 `breathing` 页保持 45% 以上留白，`dense` 页严格守住 60px 外边距与清晰行距，杜绝文字拥挤与触边。
- **Spacing anchors**: `page_margin=60px, block_gap=24px, column_gutter=36px, corner_radius=4px, body_leading=1.5`

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Suitable Scenarios |
| --- | --- |
| `tabler-outline/ruler` | 尺幅比例、画面面积与全卷像素尺寸标注 |
| `tabler-outline/clock` | 创作半年工期、展出天数与约三年休养周期标注 |
| `tabler-outline/users` | 2017 年每日 2400 人限流接待与观众反响标注 |
| `tabler-outline/building-arch` | 故宫午门展厅、武英殿及国家大剧院等展演场馆标注 |
| `tabler-outline/book` | 蔡京/溥光题跋、文献录文与档案溯源标注 |
| `tabler-outline/sparkles` | 矿物宝石光泽与当代《只此青绿》舞台回响标注 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P06 | table | record_table | 呈现五遍设色由墨线勾勒至石青提神的层序、矿物来源与画面作用 |
| P10 | chart | horizontal_bar_chart | 对比 1113–2017 年六大递藏阶段的存续跨度（年），揭示百年静藏与动荡节点 |
| P11 | chart | donut_chart | 展示 2017 年故宫午门特展 91 天全期中真迹全卷展出 46 天与提前退场休养 45 天的占比 |
| P14 | table | record_table | 汇总全册 19 条核心史实与 6 幅维基公版影像的权威文献来源及版权声明 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| scroll_start.jpg | 1586×1080 | 1.47 | P01 封面暗室主画卷视窗、P04 展开第一幕卷首真迹细读 | Photo | 暗室展柜宽幅画卷视窗与左侧/下部渐变柔光融合 | adaptive | user | Existing | 故宫博物院藏北宋王希孟《千里江山图》卷首段 Wikimedia Commons 公有领域真迹扫描（无任何AI改绘） | none | hero_page |
| scroll_strip.jpg | 2080×83 | 25.06 | P03/P04/P05/P07/P09 全卷 11.9 米真实比例缩略长带与展卷定位导航条 | Photo | 横贯全幅的超宽长卷缩略坐标带，配合朱砂观察窗标示阅读位置 | no-crop | user | Existing | 源自 Wikimedia Commons 全卷 39974×1600 公有领域扫描等比缩放的 25:1 全卷长带 | none | local |
| scroll_section1.jpg | 3212×960 | 3.35 | P05 展开第二幕上联重峦叠翠真迹视窗、P08 画中人烟山林村舍细部参照 | Photo | 超宽展柜双联上卷横幅与细部局部视窗裁切 | adaptive | user | Existing | 故宫博物院藏《千里江山图》第一高潮段重峦叠翠 Wikimedia Commons CC0 公有领域真迹扫描 | none | hero_page |
| scroll_bridge.jpg | 4498×960 | 4.69 | P05 展开第二幕下联长桥飞架真迹视窗、P07 全卷行旅放大锚点、P08 画中人烟长桥舟楫细部 | Photo | 超宽展柜双联下卷横幅与跨页推进放大的细节焦窗 | adaptive | user | Existing | 故宫博物院藏《千里江山图》长桥跨江与水村舟楫段 Wikimedia Commons 公有领域真迹扫描 | none | hero_page |
| scroll_end.jpg | 4468×960 | 4.65 | P09 展开终幕卷尾全幅横扫真迹视窗 | Photo | 居中全幅出血横贯暗室画布的超宽长卷收势视窗 | adaptive | user | Existing | 故宫博物院藏《千里江山图》卷尾收势段 Wikimedia Commons 公有领域真迹扫描 | none | hero_page |
| scroll_river1_faded.jpg | 1920×407 | 4.72 | P10 递藏页底部烟波意象带、P12 当代舞台页与 P13 结语页跨页延续江山长带 | Photo | 低饱和柔和烟波底部横幅，以低对比铺陈历史余韵并承载跨页 Morph 延续 | adaptive | user | Existing | 源自 Wikimedia Commons《千里江山图》江河烟波段公有领域扫描的柔和淡化派生图 | none | local |
| mineral_azurite.png | 384×352 | 1.09 | P06 五遍设色石青蓝铜矿原矿标本切图 | Illustration | 透明悬浮博物标本配图，与五遍设色工艺表右侧并列 | no-crop | slice | Generated | Derived from mineral_tools_sheet.png; treatment=slice; 蓝铜矿石青原矿透明标本（母表提示词见 image_prompts.json） | none | local |
| mineral_malachite.png | 384×335 | 1.15 | P06 五遍设色石绿孔雀石原矿标本切图 | Illustration | 透明悬浮博物标本配图，与五遍设色工艺表右侧并列 | no-crop | slice | Generated | Derived from mineral_tools_sheet.png; treatment=slice; 孔雀石石绿原矿透明标本（母表提示词见 image_prompts.json） | none | local |
| pigment_ochre_dish.png | 384×277 | 1.39 | P06 五遍设色天然赭石瓷碟标本切图 | Illustration | 透明悬浮博物标本配图，与五遍设色工艺表右侧并列 | no-crop | slice | Generated | Derived from mineral_tools_sheet.png; treatment=slice; 天然赭石青瓷颜料碟透明标本（母表提示词见 image_prompts.json） | none | local |
| song_brush.png | 384×379 | 1.01 | P02 少年画学与文书库页宋式毛笔点缀、P06 墨线勾勒工序呼应 | Illustration | 轻盈透明器物切片，置入古绢留白区呼应笔墨叙事 | no-crop | slice | Generated | Derived from mineral_tools_sheet.png; treatment=slice; 宋式竹管狼毫毛笔透明切图（母表提示词见 image_prompts.json） | none | local |
| cinnabar_seal.png | 216×384 | 0.56 | P10 九百年递藏钤印意象、P12→P13 跨页延续印章焦点 | Illustration | 单枚透明印石焦点，呼应历代藏家钤印与结语落款 | no-crop | slice | Generated | Derived from mineral_tools_sheet.png; treatment=slice; 朱砂寿山石印章透明切图（母表提示词见 image_prompts.json） | none | local |
| silk_scroll_roll.png | 384×238 | 1.61 | P03 尺幅对照卷轴器物与 P11 休养收卷保护意象 | Illustration | 轻盈透明卷轴切片，与展卷长带形成“收卷与展开”视觉对仗 | no-crop | slice | Generated | Derived from mineral_tools_sheet.png; treatment=slice; 卷起的绢本手卷透明切图（母表提示词见 image_prompts.json） | none | local |

## IX. Content Outline

### Part 1: 入画 · 十八岁少年与十二米长卷

#### Slide 01 - 封面：十八岁少年的青绿山河

- **Audience move**: 观众对《千里江山图》仅有模糊名画印象 → 立刻被暗室展柜下发光的卷首真迹与“十八岁、半年、近十二米”的强烈反差吸引入场
- **Relationships**: 主标题（《千里江山图》）与核心副标（十八岁少年半年成画）构成主次引领；文物基础档案（1113 年、绢本设色、51.5×1191.5 cm、新00146004）作为底端落款支撑真实性
- **Cover impact**: 绑定钩子——“十八岁少年王希孟，用半年画完一卷近十二米的青绿山河”；推荐构图：深色博物馆暗室展柜画布，卷首真迹 `scroll_start.jpg` 占据画幅中下部宽幅展窗并配柔和墨色过渡，上方大号宋体主标配一枚克制朱砂印章徽标与精炼馆藏档案坐标行
- **Composition**: 暗室展柜开幕构图——顶部左侧极简馆藏眉标与大号宋体主标题，右侧单枚朱砂竖印平衡留白，中下部宽幅展示 `scroll_start.jpg` 真迹并由渐变暗幕托起底部文物号与尺寸信息
- **Title**: 《千里江山图》
- **Core message**: 一卷近十二米的北宋青绿长卷，出自十八岁少年王希孟半年心血
- **Content**:
  - 主标题：《千里江山图》
  - 副标题：十八岁少年王希孟，用半年画完一卷近十二米的青绿山河
  - 馆藏档案眉标：北宋政和三年（1113） · 绢本设色 · 纵 51.5 厘米 × 横 1191.5 厘米 · 故宫博物院藏 新00146004
- **Images**: `scroll_start.jpg`（暗室主画卷视窗）
- **Fact IDs**: F001, F002, F004, F013

#### Slide 02 - 少年希孟：画卷无款印，历史只留两百余字

- **Audience move**: 以为王希孟是青史留名的宫廷大画师 → 惊讶地发现画卷本身无作者款印，所有身世线索几乎全系于蔡京一段题跋与后世考证
- **Relationships**: 少年成长四阶段（翰林画学生徒 → 禁中文书库档案登记 → 徽宗亲授画法 → 不逾半岁进图）构成 `order` 时间递进；同时代实录（蔡京题跋仅写“希孟”）与后世定名/追记（梁清标外签确立“王希孟《千里江山图》”、清代宋荦绝句“早逝说”）构成 `contrast` 史料辨析
- **Composition**: 古绢浅底非对称双栏编辑构图——左栏（56%）以竖向朱砂细线引出蔡京政和三年题跋核心原句与“无款印/梁清标定名”考据；右栏（44%）纵向串联少年四步轨迹，下方点缀透明 `song_brush.png` 宋式毛笔与宋荦追记辨析注脚
- **Title**: 画卷不留名姓：十八岁“希孟”与唯一传世孤本
- **Core message**: 蔡京题跋记下少年半年得徽宗亲授的奇迹，而“王希孟”与画名直到清初梁清标重装外签才得以确立
- **Content**:
  - 蔡京题跋核心引文（政和三年 1113 年）：“希孟年十八岁，昔在画学为生徒，召入禁中文书库，数以画献，未甚工。上知其性可教，遂诲谕之，亲授其法，不逾半岁，乃以此图进。”
  - 四步创作轨迹：翰林画学三年未入画院 → 召入禁中文书库掌档案登记 → 数次献画得宋徽宗亲授笔法 → 仅用半年献上唯一传世孤本（生卒约 1096–1119）
  - 史料辨析：画卷无作者款印，蔡京只写“希孟”；“王希孟”之名与《千里江山图》题名由清初梁清标重装外签确立；清·宋荦《论画绝句》“进得一图身便死”属后世追记而非同时代记录
- **Images**: `song_brush.png`（宋式毛笔透明标本）
- **Fact IDs**: F004, F006, F007, F009, F011

#### Slide 03 - 尺幅震撼：横 1191.5 厘米，近十二米长卷全貌

- **Audience move**: 习惯在手机屏看局部截屏 → 直观建立“纵 51.5 厘米 × 横 1191.5 厘米（约 23.1:1）”的物理尺幅震撼，看懂全卷从右至左的展读全景
- **Relationships**: 三组核心物理指标（横 1191.5 cm / 纵 51.5 cm / 约 6.14 ㎡ 画面面积）与参照尺度（约为《清明上河图》面积两倍多、全卷公版高清扫描 39,974×1,600 px）构成 `membership` 尺幅证据群；中央全卷长带 `scroll_strip.jpg` 上标注从右至左四段观测窗口构成 `order` 展卷路线
- **Composition**: 古绢浅底透气大尺度构图——上部左右分置超大宋体数字 `1191.5 cm` 与三项精炼尺幅参照（含透明 `silk_scroll_roll.png` 卷轴意象）；中部横贯完整 `scroll_strip.jpg` 全卷真实比例长带，配自右向左方向箭标与朱砂全卷观测框；底部简明注记四幕导览坐标
- **Title**: 十一米九：展开面积超过《清明上河图》两倍的青绿长卷
- **Core message**: 23.1:1 的极端长宽比决定了《千里江山图》不是一眼看尽的画幅，而是一场需要移步穿行的空间行旅
- **Content**:
  - 巨幅主数据：横 `1191.5` 厘米（近 12 米） · 纵 `51.5` 厘米 · 宽纵比约 `23.1 : 1` · 画面总面积约 `6.14 ㎡`
  - 尺度参照：面积约为《清明上河图》的两倍多；维基共享资源公版全卷扫描高达 `39,974 × 1,600` 像素
  - 全卷自右向左四幕导览：`01 卷首初起` ← `02 重峦叠翠` ← `03 长桥烟波` ← `04 孤峰收势`
- **Images**: `scroll_strip.jpg`（25:1 全卷真实比例长带）, `silk_scroll_roll.png`（卷起手卷透明标本）
- **Motion suggestion**: 中央全卷长带（`scroll_strip.jpg`）与朱砂观察框作为跨页 Morph 起点，向 P04 底部展卷导航条平滑收缩并锁定至最右侧卷首段
- **Fact IDs**: F001, F016, F019

### Part 2: 游观 · 暗室展柜里的长卷细读与矿物密码

#### Slide 04 - 展开第一幕（卷首）：赭岸引路，青绿初起

- **Audience move**: 了解全卷尺寸后渴望贴近笔墨 → 在暗室展柜灯效中凝视故宫卷首真迹，读懂青绿山水如何以赭石铺陈起势、陡起山峰
- **Relationships**: 左侧大尺度卷首真迹 `scroll_start.jpg` 作为视觉主证据，右侧三层读画观察（赭石坡岸引入、石绿石青层叠起峰、远水烟波留白）与之构成 `link` 图文互证；底部全卷导航带标识当前处于最右端卷首区
- **Composition**: 暗室墨底画廊展柜构图——左侧至中右（62%）大尺度框定 `scroll_start.jpg` 保持 1.47 原生比例并配极细暖金装裱线；右侧（34%）静置博物馆墙签式说明；底部横贯缩小版 `scroll_strip.jpg` 导航带，朱砂框精准圈亮最右端卷首段
- **Title**: 第一幕 · 卷首：从赭石坡岸起步，群峰骤起青绿
- **Core message**: 王希孟以柔和赭石与淡墨水岸牵引目光入画，旋即抬起石绿石青主峰，奠定全卷峰峦起伏、烟波浩淼的宏大基调
- **Content**:
  - 卷首入画秩序：传统手卷自右向左展开，先以缓坡赭岸与低平水面稳住视线，再推起第一组苍翠青绿主峰
  - 笔墨与色彩关系：“山石墨勾，青绿施重彩”，远山与水天交界多以赭色渲染，使浓重矿彩浑厚而不呆板
  - 画面气象：一开卷便确立“峰峦起伏绵延，江河烟波浩淼”的整体气韵
- **Images**: `scroll_start.jpg`（卷首真迹大视窗）, `scroll_strip.jpg`（底部导航定位条）
- **Motion suggestion**: 承接 P03 全卷长带与朱砂观察框平滑 Morph 至本页底部展卷导航条并锁定最右卷首段，同时续传至 P05 向左平滑移动
- **Fact IDs**: F003, F013, F019

#### Slide 05 - 展开第二幕（中段高潮）：重峦叠翠与长桥飞架

- **Audience move**: 看过开卷起势 → 在上下双联超宽真迹中感受近十二米长卷“密不透风的雄峰”与“豁然开朗的跨江长桥”之间的节奏张力
- **Relationships**: 上联 `scroll_section1.jpg`（重峦叠翠、色彩浑厚）与下联 `scroll_bridge.jpg`（开阔烟波、长桥跨江、色彩轻盈）构成 `contrast` 疏密双联节奏对照；底部导航带同步左移至全卷中段
- **Composition**: 暗室墨底双联超宽横幅展陈构图——上下两道等宽超宽画卷视窗分别按原生超宽比例展示 `scroll_section1.jpg`（上）与 `scroll_bridge.jpg`（下），每联上方配极简一行策展眉签与右侧简短评注；底部 `scroll_strip.jpg` 导航条上的朱砂观察窗滑移至中段
- **Title**: 第二幕 · 中段：重峦叠翠的浑厚，与长桥跨江的轻盈
- **Core message**: 雄峰层叠与开阔长桥交替出现，令近十二米长卷在厚重重彩与浩渺烟波之间形成呼吸感
- **Content**:
  - 上卷真迹《重峦段》：连绵群峰叠嶂而起，大面积孔雀石绿与主峰石青层层加厚，呈现青绿重彩最浑厚饱满的视觉高潮
  - 下卷真迹《长桥段》：长桥飞架浩渺江面，连接两岸村落与洲渚，以开阔水面与淡赭远山拉开视觉留白
  - 色彩节律：印证故宫藏品定论——“色彩或浑厚，或轻盈，间以赭色为衬”
- **Images**: `scroll_section1.jpg`（上联重峦超宽真迹）, `scroll_bridge.jpg`（下联长桥超宽真迹）, `scroll_strip.jpg`（底部导航定位条）
- **Motion suggestion**: 承接 P04 底部全卷长带与朱砂观察窗，Morph 平滑向左滑移至全卷中段位置，展现自右向左的展卷行进感
- **Fact IDs**: F003, F012, F019

#### Slide 06 - 五遍设色：历经九百余年仍发宝石光芒的矿物密码

- **Audience move**: 惊叹九百年前画卷为何今天依然翠绿湛蓝如宝石 → 清晰理解“墨线→赭石→石绿两遍→石青”五层矿物叠色工艺
- **Relationships**: 五道设色工序（第一层墨线勾勒 → 第二层赭石铺底 → 第三层石绿初罩 → 第四层石绿二染 → 第五层石青提神）按严格工序形成 `order` 表格序列，右侧三枚矿物与瓷碟标本与对应行形成 `link` 实物对照
- **Composition**: 古绢浅底专业展陈图谱构图——左侧（68%）放置结构清朗的原生语义表格（五遍设色矿物颜料工艺表，含色标圆点），右侧（28%）纵向排布三枚透明矿物标本切图（`mineral_azurite.png`、`mineral_malachite.png`、`pigment_ochre_dish.png`）与底部 `song_brush.png` 精巧呼应
- **Title**: 五遍设色：蓝铜矿、孔雀石与赭石叠出九百年宝石光泽
- **Core message**: 历经九百余年青绿不褪，奥秘在于以墨勾骨、以赭打底、两遍石绿厚罩再以石青提神的整整五层矿物重彩
- **Content**:
  - 核心结论：整整五层矿物叠色，历经九百余年仍“散发出宝石般的光芒”，且全卷在半年内完成
  - 五遍设色矿物颜料工艺表（5 行 × 4 列）：
    - 第一层 | 墨线勾勒 | 徽墨（山石墨勾） | 线稿打底，定出山石、建筑、人物与舟楫轮廓
    - 第二层 | 赭石铺底 | 天然赭石矿物 | 渲染远山与水天交界，作青绿重彩的暖色衬底
    - 第三层 | 石绿初罩 | 孔雀石矿物颜料 | 大面积敷色，铺开连绵峰峦的葱郁主调
    - 第四层 | 石绿二染 | 孔雀石二次叠色 | 加厚色层与体积层次，增强山体饱满质感
    - 第五层 | 石青提神 | 蓝铜矿（唐后代青金石） | 重彩点染主峰高处，叠成深邃冷峻的宝石光彩
- **Visualization**: `pigment-layers-table`（`table/record_table` — 五遍设色矿物颜料工艺表，5 行 × 4 列）
- **Native-ready**: `pigment-layers-table=yes`
- **Images**: `mineral_azurite.png`（蓝铜矿石青标本）, `mineral_malachite.png`（孔雀石石绿标本）, `pigment_ochre_dish.png`（赭石颜料碟标本）, `song_brush.png`（宋式毛笔标本）
- **Fact IDs**: F003, F012, F013

#### Slide 07 - 全卷行旅：从右至左的移步观景与节奏全景

- **Audience move**: 读完局部与颜料机理后跳出细节 → 从全局把握近十二米长卷如何把四类风物与疏密节律编织成一气呵成的行旅
- **Relationships**: 全卷横向带 `scroll_strip.jpg` 与下方四段节奏评析（卷首起势 ← 重峦推高 ← 长桥展宽 ← 卷尾归寂）构成 `order` 与 `parent` 映射；同时以一张嵌在长桥段下方的细节锚窗 `scroll_bridge.jpg` 预告下一页的画中人烟近观
- **Composition**: 古绢浅底全景图谱构图——上半部横铺高清晰 `scroll_strip.jpg`（自右向左标注起承转合四区与细垂线坐标），下半部左侧为四段简洁无框纵栏注记（竖细线分隔，非卡片），右下角以带朱砂细框的 `scroll_bridge.jpg` 观察窗口作为推入下一幕的视觉引子
- **Title**: 从右至左展卷：近十二米画幅如何一气贯通
- **Core message**: 传统手卷以自右向左的渐进视窗展开，在浑厚山峰与轻盈江水之间交替推进，让十八岁少年仅用半年便驾驭整卷气韵
- **Content**:
  - 展卷方向提示：自右向左徐徐舒展（卷首 → 重峦 → 长桥 → 卷尾）
  - 四段视觉韵律：
    - ① 卷首起势：坡岸缓入、主峰骤起，快速确立青绿格局
    - ② 重峦叠翠：大面积孔雀石绿与石青堆叠，形成全卷最密集的视觉高潮
    - ③ 长桥烟波：阔水长桥拉开视距，远山以赭色轻染缓冲视觉重量
    - ④ 孤峰收势：山势渐平归于苍茫水天，余韵绵长
  - 细节推入引子：聚焦长桥与水岸地带——山河宏阔之外，更藏有北宋人间烟火
- **Images**: `scroll_strip.jpg`（全幅全景长带）, `scroll_bridge.jpg`（右下角朱砂观察窗，承接推入 P08）
- **Motion suggestion**: 右下角带朱砂细框的 `scroll_bridge.jpg` 观察窗口作为跨页 Morph 起点，向 P08 平滑放大推入成为主细读画幅
- **Fact IDs**: F001, F003, F006, F013, F019

#### Slide 08 - 画中人烟：山水、建筑、人物与植物的鲜活栖居

- **Audience move**: 以为青绿山水只是高冷仙境 → 贴近真迹放大视窗，看见山水间依坡而建的建筑、跨江木桥、行舟与林木，并借元代溥光题跋定格艺术高度
- **Relationships**: 主细部视窗（`scroll_bridge.jpg` 长桥水岸）与次细部视窗（`scroll_section1.jpg` 山坳林舍）并列呈现四大门类（山水、建筑、人物、植物）构成 `membership` 细节证据；底部元代溥光题跋评语（1303 年）作历史高度总结构成 `link`
- **Composition**: 古绢浅底博物图录细读构图——上半部左侧大视窗展示放大推入的 `scroll_bridge.jpg` 局部与右侧 `scroll_section1.jpg` 局部双细部对照，配简洁数字标引说明建筑、水岸行旅与草木林石；下半部以柔和浅绢衬带托起元代高僧溥光名评：“在古今丹青小景中，自可独步千载，殆众星之孤月耳。”
- **Title**: 画中人烟：青绿峰峦间安放着建筑、舟楫与草木生机
- **Core message**: 故宫藏品档案概括全卷兼融山水、建筑、人物、植物——宏大江山之中处处是可居可游的人间气象，赢得元代溥光“独步千载”之誉
- **Content**:
  - 主细部观察（长桥水岸段）：跨水长桥联通两岸，水岸亭舍错落，江波舟楫点缀出流动的人间行旅
  - 次细部观察（山坳林木段）：依山就势的屋宇村居嵌于青绿峰脚，松竹林木以石绿重彩与墨线精细点染
  - 元代高僧溥光题跋（1303 年收藏评语）：“在古今丹青小景中，自可独步千载，殆众星之孤月耳。”
- **Images**: `scroll_bridge.jpg`（承接 P07 放大推入的主细部视窗）, `scroll_section1.jpg`（右侧次细部视窗）
- **Motion suggestion**: 承接 P07 右下角朱砂观察窗，Morph 平滑放大展开为本页主细部视窗 `scroll_bridge.jpg`
- **Fact IDs**: F003, F005, F019

#### Slide 09 - 展开终幕（卷尾）：江山千里望无垠，少年此后无音讯

- **Audience move**: 沉浸在丰沛山水与人烟之中 → 在全册最克制的暗室留白页里突然放慢呼吸，随着卷尾真迹归于烟波，感到十八岁绝响的苍凉与珍重
- **Relationships**: 全幅横扫的卷尾真迹 `scroll_end.jpg` 为绝对视觉中心；上方乾隆题诗首句“江山千里望无垠”（1786 年）与下方少年“未留款印、唯一传世”的寂静史实构成 `contrast` 永恒画卷与短暂青春的对照
- **Composition**: 暗室墨底极简转折页（全册最克制留白）——上方居左静置宋体大字与乾隆题诗首句；画幅正中 100% 满宽铺开 `scroll_end.jpg`（严格贴合 4.65 超宽原生比例，零裁切失真）；下方仅留两行素净说明与最左端已抵达卷尾的 `scroll_strip.jpg` 缩略条印记
- **Title**: 终幕 · 卷尾：江山千里望无垠，而少年再无第二幅传世
- **Core message**: 画卷在苍茫余山与烟波中从容收势，乾隆叹为“江山千里望无垠”；画成于政和三年后，史册中再无王希孟的第二件真迹
- **Content**:
  - 乾隆题诗首句（1786 年）：“江山千里望无垠”
  - 卷尾余韵：全卷末段山势舒缓收束，远峰渐隐于赭色水天，留出漫长静默的画外空间
  - 历史留白：政和三年（1113）进呈此卷后，画上不着款印，此作遂成十八岁少年王希孟（约 1096–1119）唯一传世孤本
- **Images**: `scroll_end.jpg`（居中全幅横贯暗室真迹）, `scroll_strip.jpg`（底部已抵最左卷尾的静默定位条）
- **Fact IDs**: F004, F007, F009, F010, F019

### Part 3: 传世 · 九百年递藏、珍稀公展与当代回响

#### Slide 10 - 九百年递藏：从北宋宫廷到故宫博物院

- **Audience move**: 感慨少年绝响之后好奇画卷如何穿越九百年战火存世 → 通过精确年份跨度图表与九手递藏脉络，看见历代藏家与故宫的接力守护
- **Relationships**: 左侧原生横向条形图量化 1113–2017 年六大递藏阶段跨度（年），右侧九手递藏史实关键节点与之构成 `link` 数据与史实互证，底部淡化江水横幅 `scroll_river1_faded.jpg` 与 `cinnabar_seal.png` 托起历代钤印意象
- **Composition**: 古绢浅底左图右档构图——左侧（58%）放置原生横向条形图（`provenance-span-chart`，清晰标示 13 / 177 / 483 / 136 / 31 / 64 年，突出 483 年元明流转与 136 年清宫典藏）；右侧（38%）以纵细线串起九手确切递藏年表，右上方点缀透明 `cinnabar_seal.png`；底边极浅淡铺开 `scroll_river1_faded.jpg`
- **Title**: 九百零四年接力：九经易手，终归故宫博物院
- **Core message**: 从 1113 年宋徽宗赐蔡京到 2017 年故宫首次全卷打开，整整 904 年间历经查抄、兵燹、僧藏与清宫三朝钤印，才得以完整传至今日
- **Content**:
  - 原生横向条形图数据（1113–2017 六大阶段跨度，合计 904 年）：
    - 蔡京获赐至贬黜（1113–1126）：`13` 年
    - 战乱流散至溥光收藏（1126–1303）：`177` 年
    - 元明流转至乾隆题诗（1303–1786）：`483` 年
    - 清宫内府三朝典藏（1786–1922）：`136` 年
    - 宫外流转至入藏故宫（1922–1953）：`31` 年
    - 故宫入藏至全卷首展（1953–2017）：`64` 年
  - 九手关键递藏脉络：1113 徽宗赐蔡京 → 1126 贬黜查抄 → 1127 金兵掠走 → 复归南宋内府（宋理宗“缉熙殿宝”印）→ 1303 溥光收藏 → 清初梁清标定名外签 → 清宫内府（乾隆 1786 题诗、嘉庆/宣统钤印）→ 1922 溥仪带出宫 → 1953 拨交故宫博物院
- **Visualization**: `provenance-span-chart`（`chart/horizontal_bar_chart` — 1113–2017 六大递藏阶段跨度，单位：年）
- **Native-ready**: `provenance-span-chart=yes`
- **Images**: `cinnabar_seal.png`（印章透明标本）, `scroll_river1_faded.jpg`（底部淡雅烟波条）
- **Fact IDs**: F005, F008, F009, F010, F014

#### Slide 11 - 为什么极少打开？46 天全卷绽放与三年休养

- **Audience move**: 想知道现在能否随时去故宫看到真迹 → 从 2013 年仅展 1 天、2017 年首次全卷展 46 天即提前退场休养约三年的真实数字，体会真迹相见的极致珍贵
- **Relationships**: 左侧原生环形图呈现 2017 午门特展 91 天全展期内“真迹全卷展出 46 天（50.5%）”与“提前退场休养 45 天（49.5%）”的 `contrast` 比例；右侧四组硬核展陈数字与收卷标本 `silk_scroll_roll.png` 构成 `membership` 珍稀证据
- **Composition**: 古绢浅底左环右数构图——左侧（48%）放置原生环形图（`exhibition-2017-donut`，中央大数字 `46 天`）；右侧（48%）以细装裱横线分隔四条展陈硬数据（2013 仅展 1 天、2017 午门 2800 ㎡ / 86 件套首次全卷展开、每日限流 2400 人开门半小时票罄、10 月 30 日提前退场进入约三年休养期），右下角点缀透明 `silk_scroll_roll.png` 收卷意象
- **Title**: 为什么极少相见？展出 46 天，便需休养约三年
- **Core message**: 1949 年后至 2017 年前仅亮相两回；2017 年故宫首次全卷打开，日限 2400 人且半程提前退场进入约三年休养期，足见千年重彩绢卷之珍贵
- **Content**:
  - 原生环形图数据（2017 年 9 月 15 日—12 月 14 日故宫午门特展，全期 91 天）：
    - 真迹全卷展出（9 月 15 日—10 月 30 日）：`46` 天（`50.5%`）
    - 换展提前退场（10 月 31 日—12 月 14 日）：`45` 天（`49.5%`）
  - 珍稀公展实录四组数据：
    - **此前仅展两回**：1949 年后至 2017 年前仅公开展出两回；2013 年武英殿历代书画展第六期仅展出 `1` 天
    - **首次全卷打开**：2017 年午门及东西雁翅楼 `2800 ㎡` 展厅举办“千里江山”特展，共展文物 `86` 件套，此图首次全卷展开
    - **半小时全天票罄**：展期内每日仅接待 `2400` 名观众，开门半个多小时全天参观券即发完
    - **约三年休养期**：10 月 30 日换展提前退场，随后进入约 `3` 年休养期，守护历经九百余年的重彩绢本
- **Visualization**: `exhibition-2017-donut`（`chart/donut_chart` — 2017 故宫特展 91 天全期真迹在展与提前退场占比）
- **Native-ready**: `exhibition-2017-donut=yes`
- **Images**: `silk_scroll_roll.png`（收卷手卷透明标本）
- **Fact IDs**: F012, F014, F015, F018

#### Slide 12 - 当代回响：从午门展厅走上春晚舞台与全国五十城

- **Audience move**: 感受文物休养的静默之后 → 看见青绿美学并未沉睡在库房，而是在当代舞蹈诗剧与亿万观众眼中获得新的生命
- **Relationships**: 三项时间里程碑（2021 年 8 月国家大剧院首演 → 2022 年 1 月 31 日央视虎年春晚 → 截至 2024 年 1 月走过全国 50 城、演出近 400 场）构成 `order` 当代传播曲线；与 2017 年展厅限流形成 `contrast` 跨时空共振
- **Composition**: 暗室墨底舞台光韵构图——上方左侧石青/浅绢白大字主标与“总编导周莉亚、韩真”信息；中部以三组大号宋体里程碑数字（`2021.08` 首演、`50 座` 全国城市、`近 400 场` 演出）配合极细暖金时间轴横向铺陈；下部横铺淡化青绿江山长带 `scroll_river1_faded.jpg` 与右侧静立的透明 `cinnabar_seal.png`，为向 P13 结语平滑过渡埋下 Morph 锚点
- **Title**: 从展柜到舞台：《只此青绿》走过五十座城、演出近四百场
- **Core message**: 真迹虽在库房静养，舞蹈诗剧《只此青绿》却将青绿意象从国家大剧院带上央视春晚，走进全国五十座城市的当代公共记忆
- **Content**:
  - 作品全称与主创：舞蹈诗剧《只此青绿——舞绘〈千里江山图〉》（总编导：周莉亚、韩真）
  - 当代传播三座里程碑：
    - `2021 年 8 月`：于国家大剧院首演，以舞台语汇致敬宋代画卷与传世守护
    - `2022 年 1 月 31 日`：登上央视虎年春晚，将一抹宋代青绿推向亿万荧屏观众
    - `截至 2024 年 1 月`：巡演走过全国 `50` 座城市，累计演出近 `400` 场
  - 文化接力意义：让在故宫限流 46 天方得一见的国宝气韵，以鲜活的当代艺术形式持续回响
- **Images**: `scroll_river1_faded.jpg`（下部跨页延续江山长带）, `cinnabar_seal.png`（右侧跨页延续印章焦点）
- **Motion suggestion**: 下部 `scroll_river1_faded.jpg` 江山长带与右侧 `cinnabar_seal.png` 印章作为跨页 Morph 起点，向 P13 结语页平滑移位升华
- **Fact IDs**: F014, F015, F017

#### Slide 13 - 结语：少年把整座北宋山河留给了今天

- **Audience move**: 经历完整长卷旅程与九百年历史洗礼 → 带走一句刻在心底的感悟与“下一次全卷重展时亲赴故宫慢慢看”的清晰约定
- **Relationships**: 顶部核心主句与下方赴展邀请构成 `order` 情感收束，印章与卷轴江山长带作为静默落款承接全局
- **Closing impact**: 绑定结语与召唤——“一卷近十二米的青绿，是十八岁少年半年的倾注，也是九百年来无数双手的接力；若下一次它在故宫全卷重展，请留出一下午，从卷首走到卷尾，慢慢看完。”推荐构图：深色博物馆暗室画布，顶部留出宽阔静谧空间呈现大号宋体诗意结语，左侧/旁侧承接 `cinnabar_seal.png` 落印，底部柔光铺陈 `scroll_river1_faded.jpg` 烟波画卷与一行素净馆藏落款
- **Composition**: 暗室墨底纪念碑式收束构图——上部大面积静谧留白居中/偏左置放两段凝练宋体结语与邀请句，朱砂印石 `cinnabar_seal.png` 轻落右侧压阵，下部 `scroll_river1_faded.jpg` 横贯收束并叠印一行极轻文物号落款
- **Title**: 少年把整座北宋山河，留给了今天的我们
- **Core message**: 一卷近十二米的青绿，是十八岁少年半年的倾注，也是九百年来无数双手的接力；若下一次全卷重展，请亲自走进展厅慢慢看完
- **Content**:
  - 结语主句：一卷近十二米的青绿，是十八岁少年半年的倾注，也是九百年来无数双手的接力。
  - 赴展邀请：它极少打开——若下一次在故宫全卷重展，请留出一下午，从卷首走到卷尾，慢慢看完。
  - 馆藏落款：北宋 · 王希孟《千里江山图》卷 · 政和三年（1113） · 纵 51.5 厘米 × 横 1191.5 厘米 · 故宫博物院藏 新00146004
- **Images**: `scroll_river1_faded.jpg`（承接 P12 平滑 Morph 的江山长带）, `cinnabar_seal.png`（承接 P12 平滑 Morph 的朱砂落印）
- **Motion suggestion**: 承接 P12 下部江山长带与朱砂印章平滑 Morph 至本页纪念碑式终局落位
- **Fact IDs**: F001, F002, F004, F008, F013, F015

#### Slide 14 - 权威文献与公版影像档案溯源

- **Audience move**: 结束情感共鸣后的独立查阅阶段 → 一目了然核验全册 19 条史实出处与 6 幅公有领域真迹扫描版权，安心引用或留存
- **Relationships**: 六组归类史料与公版影像记录在原生语义档案表中按编号/类别形成 `membership` 结构化溯源清单；底栏补充说明公版真迹与辅助标本的边界
- **Composition**: 古绢浅底安静档案表构图（遵循 `narrative-keynote` 将参考文献置于结语之后）——主体铺开一张 6 行 × 3 列的原生语义表格（`provenance-sources-table`），清晰对照事实编号、权威来源机构与覆盖内容；底部一条极细装裱线下方静置公有领域扫描与透明标本使用说明
- **Title**: 权威文献与公版影像溯源
- **Core message**: 全册 19 条核心史实与 6 幅故宫真迹扫描均严格源自公开权威馆藏档案、主流媒体考据及 Wikimedia Commons 公有领域数字资源
- **Content**:
  - 权威文献与公版影像溯源表（6 行 × 3 列）：
    - `F001–F004` | 故宫博物院官网藏品档案（文物号 新00146004） | 作品尺寸（51.5×1191.5 cm）、绢本青绿法及蔡京政和三年题跋纪年
    - `F005, F008–F009, F012, F016, F018` | 《国家人文历史》专题考据文章 | 元代溥光评语、九百年递藏脉络、梁清标定名、五层设色及 2013 年武英殿展出
    - `F006, F011` | 《新京报》史料录文报道 | 蔡京题跋完整录文及清·宋荦《论画绝句》后世追记（已标明非同时代史料）
    - `F013` | 雅昌艺术网矿物颜料专题研究 | 蓝铜矿石青、孔雀石石绿、天然赭石铺底与半年成画技法解析
    - `F014–F015, F017` | 《光明日报》· 新浪收藏 · 新华网 | 2017 年午门特展实录（2800 ㎡/86 件套/46 天/日限 2400 人/休养约三年）与《只此青绿》50 城近 400 场巡演
    - `F007, F010, F019` | 维基百科 & Wikimedia Commons 公有领域 | 王希孟生卒、乾隆题诗首句与全卷（39974×1600 px）及分段公版高清扫描（Public Domain / CC0）
  - 影像版权与素材边界声明：全册 6 幅《千里江山图》画卷影像均为 Wikimedia Commons 公有领域真迹扫描（无 AI 伪造画作）；6 枚矿物与画具透明切图为辅助博物标本（详见 `images/image_prompts.json`）
- **Visualization**: `provenance-sources-table`（`table/record_table` — 权威文献与公版影像溯源总表，6 行 × 3 列）
- **Native-ready**: `provenance-sources-table=yes`
- **Fact IDs**: F001, F002, F003, F004, F005, F006, F007, F008, F009, F010, F011, F012, F013, F014, F015, F016, F017, F018, F019

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`（同时生成合并源稿 `notes/total.md` 并在 Step 7.1 拆分为 14 份逐页讲稿）
- **Content**: 严格立足最终 SVG 画面可见内容与 19 条已核实来源事实（F001–F019），不补充未核实参数；以博物馆金牌策展人现场导览口吻串联每一页的视觉焦点、长卷移动与情感转折，自然过渡至下一页
- **Total duration**: 15–18 分钟（每页约 60–80 秒，结语与溯源页适当收短）
- **Notes style**: 温润富有画面感的博物馆策展叙事口语（conversational museum-curator storytelling），兼顾现场演说停顿节奏与文化感染力
- **Presentation purpose**: 先以近十二米长卷的真实尺幅与十八岁少年背景建立震撼与悬念，再带领观众自右向左逐段细读故宫真迹扫描、五遍矿物设色工艺与九百年递藏历程，最后呈现当下极少公开展出的珍贵性与当代文化再生，激发观众在下次真迹亮相时赴馆细赏的愿望
