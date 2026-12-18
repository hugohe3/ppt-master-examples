<!-- ppt-master-schema: design-spec/v1 -->
# 2026 普利兹克奖大师季：8座新作，8种深耕 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ppt169_pritzker_2026_claude_sonnet55 |
| Canvas Format | PPT 16:9 (1280x720) |
| Page Count | 21 |
| Primary Language | zh-CN |
| Target Audience | 建筑、设计与美学爱好者及从业者，参加专题分享的现场听众，会后还会回头查阅；熟悉“普利兹克奖”这个名字，但未必了解各位得主2026年的新作 |
| Communication Intent | 先 inform：完整盘点8座2026年启用/落成的普利兹克得主新作，讲清每座建筑的设计思考；再 explain：归纳“深耕”的三种姿态（耐心、本土、突破）；最后留下可会后查阅的索引与关键词 |
| Desired Audience Outcome | 听完能说出8位建筑师与各自新作的核心设计思路，并理解“网红建筑转瞬即逝、大师新作是岁月沉淀的深耕”这一判断；会后能凭索引表与关键词页快速回查任一案例 |
| Core Message / Ask / Action | 2026年的8座普利兹克大师新作不是转瞬即逝的网红建筑，而是建筑、自然、人文与时代深度结合的“深耕”；所有传世的经典，皆源于日复一日的坚守，以及对空间、自然、人文的极致敬畏 |
| Delivery Context | 建筑美学专题分享：现场演讲者主导（约28分钟，大屏投影），同一份文件会后留存查阅，因此图文兼顾、页面自成完整表达 |
| Artifact Afterlife | 会后留存与自助查阅（review / reference）；案例页自带关键事实与图源，索引页可跳转 |
| Reading Mode | balanced |
| Content Strategy | balanced（原文8案例顺序保持01–08，重组为“案例页+对比/时间线/总览页”；事实全部出自原文，不引入外部数据） |
| Design Style | 摄影主导的“混凝土纸×杂志编辑”风：暖灰清水混凝土底色、整幅实景图与异形裁切、细线与编号索引、赤陶铜色单一强调 |
| AI Image Acquisition Path | not applicable（全部使用原文实景图，无AI生图） |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — 用户明确要求配齐演讲稿 |
| Custom Animations | enabled — 用户要求克制的动画过渡；对象动画取克制自动入场 |
| Narration Audio | disabled — 用户未要求配音；演讲稿仅作演讲者备注 |
| Created Date | 2026-12-18 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 左右64 / 上48 / 下44 |
| Content Area | x 64–1216，y 48–676 |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: briefing, showcase
- **Mode Behavior**: 以 briefing 的完整、并列、可回查结构承载8座案例（每个案例同样的信息骨架：建筑师与获奖年、项目与地点、2026节点、核心设计语汇、图源），标题用主题标签式短语而非论断；再借 showcase 的节奏，让每个案例由整幅实景图或大数字领起，一组大图页之后落一页较安静的证据页。开篇给总览与时间线，案例按原文01–08推进，中段用数据对比页换气，结尾回收为“关键词总览—三种深耕—结语”。
- **Visual style**: custom
- **Visual Style References**: photo-editorial, editorial
- **Visual Style Behavior**: 摄影是页面的骨架：整幅出血图、与画布边缘咬合的异形裁切（斜切、窗口、圆形节点）和同源多窗口承载建筑的体量与光影；文字退到克制的栏位、编号、小标题与图注里，用细线、大号衬线数字、页边编号索引建立杂志式层级。底色为暖灰混凝土纸与深石墨两种场景交替，图像上方只用方向性渐变压暗保证可读；不做装饰性阴影，版面靠留白、细线与图片本身分层。每个案例页顶部有“编号—建筑师”索引签，页脚是8格进度刻度，用以保持会后查阅时的方位感。

- **Theme**: 清水混凝土纸张（#EFECE6）与石墨深色展厅（#1D2124）交替，赤陶铜（#A94A26）作唯一强调，水蓝青（#2F6F83）仅用于水、天空与桥梁类图注；母题为“编号索引 01–08 + 8格进度刻度”，在案例页重复出现，提供回查方位。
- **Tone**: 克制、精确、有厚度；像建筑专题杂志的摄影长文，而不是营销页。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #EFECE6 | 浅色页底，暖灰混凝土纸 |
| Secondary background | #DDD8CE | 浅色页分区块、表格行带、图片占位底 |
| Primary | #1D2124 | 深色展厅页底色、浅色页标题、粗线 |
| Accent | #A94A26 | 赤陶铜：编号、关键数字、强调线、关键词 |
| Secondary accent | #2F6F83 | 水蓝青：水/天空/桥梁相关图注与第二类标记 |
| Body text | #2A2E31 | 浅色页正文 |
| Secondary text | #5F6466 | 图注、脚注、说明（浅色页） |
| Divider | #BDB7AB | 细线、边框、刻度 |
| On-dark text | #F1EEE8 | 深色页正文与标题 |
| On-dark secondary text | #AEB2B1 | 深色页图注、脚注 |
| On-dark accent | #E08A5E | 深色页上的铜色强调 |
| On-dark secondary accent | #6FB3C6 | 深色页上的水蓝青强调 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 杂志衬线标题，建筑专刊质感 | SimSun | Cambria | serif |
| Body | 清晰无衬线正文 | Microsoft YaHei | Calibri | sans-serif |
| Data | 衬线大数字，避免老式数字 | Cambria | Cambria | serif |
| Hero | 超大数字与编号 | Cambria | Cambria | serif |
| Index | 案例编号 01–08 | Cambria | Cambria | serif |

- **Typography upgrade (Reference)**: 标题可升级为思源宋体/方正书宋等；PPT-safe 默认保持 SimSun。
- **Title stack**: SimSun, Cambria, serif
- **Body stack**: Microsoft YaHei, Calibri, sans-serif
- **Data stack**: Cambria, SimSun, serif
- **Hero stack**: Cambria, SimSun, serif
- **Index stack**: Cambria, SimSun, serif
- **Data rationale**: 年份、造价、面积、920、20、01–08编号等数字用 Cambria（非老式数字，避免 Georgia 的高低不齐），中文单位回落 SimSun；标题的拉丁/数字同样用 Cambria。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| ---: | ---: |
| Body | 22 |
| Title | 40 |
| Subtitle | 28 |
| Lead | 26 |
| Annotation | 16 |
| Caption | 14 |
| Cover title | 72 |
| Hero numeral | 96 |
| Index numeral | 64 |
| Eyebrow | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 视线先落在整幅图或大数字，再到衬线标题，最后到正文与图注；案例页自上而下为“编号—建筑师签 → 标题 → 要点 → 图注”。
- **Composition tendency**: 非对称杂志构图；图片出血、斜切或窗口式裁切；文字栏位靠边，不做均分卡片网格；偶尔让标题跨越图片边缘。
- **Cross-page continuity**: 案例页共用“编号索引签 + 8格进度刻度 + 图源注”三件套；Zaha、Zumthor 的前后页共用同一张图并改变取景（推近/拉远）；深浅两种底色交替形成节奏。
- **Spacing posture**: variable by page rhythm（总览/表格/对比页紧凑，大图页开阔）。
- **Spacing anchors**: page margin 64px；block gap 24px；column gutter 32px；corner radius 0（不用圆角卡片，圆形仅用于时间线节点缩略图）；body leading 1.55。

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/eye | 观展/观看体验 |
| tabler-outline/mountain | 观景/自然景观 |
| tabler-outline/building-skyscraper | 观城/城市尺度 |
| tabler-outline/calendar | 开幕日期、时间节点 |
| tabler-outline/map-pin | 地点 |
| tabler-outline/clock | 时长、年限 |
| tabler-outline/hourglass | 耐心、岁月 |
| tabler-outline/leaf | 自然、可持续 |
| tabler-outline/wind | 自然通风 |
| tabler-outline/users | 社区、公共生活 |
| tabler-outline/award | 普利兹克奖 |
| tabler-outline/building-bridge | 桥梁/基础设施 |
| tabler-outline/building-arch | 古典/拱券/历史原型 |
| tabler-outline/ruler-measure | 尺度、面积 |
| tabler-outline/quote | 引语 |
| tabler-outline/sun | 光线、日照 |
| tabler-outline/droplet | 水 |
| tabler-outline/compass | 突破边界、方向 |
| tabler-outline/trees | 本土、树木 |
| tabler-outline/layers-intersect | 新旧共生、叠合 |
| tabler-outline/route | 回游性、路径 |
| tabler-outline/wall | 墙体/夯土砖 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | table | table/record_table | 8座新作一览：每行一条平铺记录（建筑师、项目、地点、2026节点） |
| P15 | chart | chart/column_chart | 两座美术馆新翼的造价与建筑面积对比，两个单指标柱状图 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 640.jpg | 1080x810 | 1.33 | 安藤忠雄H+美术馆航拍；P01封面窗条、P04主图、P02/P03/P19/P20缩略 | Photo | #P1-03 edge-bleed | adaptive | user | Existing | 苏州H+美术馆临河航拍，灰白体量与园林、河道相接；图源H+美术馆 | | local |
| 640_1.jpg | 667x937 | 0.71 | P04安藤美术馆内部插入图 | Photo | #P3-09 inset | adaptive | user | Existing | 清水混凝土墙与深色洞口，形成光影留白；原文图注“美术馆内部”，图源H+美术馆 | | local |
| 640_2.jpg | 685x514 | 1.33 | P05屋顶水面主图 | Photo | #P1-12 framed figure | no-crop | user | Existing | 屋顶水面、苹果雕塑倒影与蓝天，水天一色；分辨率较低，不宜放大超过约640px宽；图源H+美术馆 | | local |
| 640_3.jpg | 1080x810 | 1.33 | 奇普菲尔德冰球馆外景；P01窗条、P07主图、缩略 | Photo | #P3-11 collage | adaptive | user | Existing | 三道金属环带外立面与广场人群；图源David Chipperfield Architects | | local |
| 640_4.jpg | 640x400 | 1.60 | P06冰球馆整体效果图 | Photo | #P3-01 diptych | adaptive | user | Existing | 椭圆形场馆全景效果图；图源David Chipperfield Architects；分辨率较低，不放大 | | local |
| 640_5.jpg | 800x533 | 1.50 | P06古罗马剧场原型 | Photo | #P3-01 diptych | adaptive | user | Existing | 古罗马剧场环形观众席；图源unsplash | | local |
| 640_6.jpg | 1024x1365 | 0.75 | P07立面近景 | Photo | #P1-03 edge-bleed | adaptive | user | Existing | 金属环带弧形立面近景；图源David Chipperfield Architects | | local |
| 640_7.jpg | 960x640 | 1.50 | 淡江大桥全景；P02、P19缩略图 | Photo | #P3-11 collage | adaptive | user | Existing | 单塔斜拉桥与桥墩；图源Zaha Hadid Architects，摄影Paddy Chao | | local |
| 640_8.jpg | 960x640 | 1.50 | P09主塔仰视斜拉索；P01窗条、P20缩略 | Photo | #P1-08 diagonal split | adaptive | user | Existing | 仰视主塔，放射状斜拉索与山影；图源Zaha Hadid Architects，摄影Paddy Chao | | local |
| 640_9.jpg | 831x554 | 1.50 | P08整幅出血主图；P09同图缩小延续（推近/拉远） | Photo | #P1-01 full-bleed + #C2-02 | adaptive | user | Existing | 日落时分的淡江大桥，桥塔与金色水面倒影；图源Zaha Hadid Architects，摄影Paddy Chao；分辨率较低，整幅放大时用方向性渐变遮罩弱化 | | hero_page |
| 640_10.jpg | 1080x652 | 1.66 | P10嘉艺术横幅 | Photo | #P3-16 dual-image banner | adaptive | user | Existing | 弧形铜色“花瓣”立面仰视；图源Foster + Partners | | local |
| 640_11.jpg | 1080x1368 | 0.79 | P10竖幅；P01窗条、P20缩略 | Photo | #P3-16 dual-image banner | adaptive | user | Existing | 嘉艺术暮色外观，有机曲线立面；图源Foster + Partners | | local |
| 640_12.jpg | 1080x809 | 1.33 | P11扩建前街景 | Photo | #P3-03 before/after | adaptive | user | Existing | 新美术馆原主楼（SANAA）堆叠白色体块街景；图源OMA，摄影Dean Kaufman | | local |
| 640_13.jpg | 1080x921 | 1.17 | P11扩建后街景；P01窗条 | Photo | #P3-03 before/after | adaptive | user | Existing | 扩建后新翼与主楼并置；图源OMA，摄影Jason O'Rear | | local |
| 640_14.jpg | 1080x608 | 1.78 | P12体块模型 | Photo | #P3-17 ambient+evidence | adaptive | user | Existing | 手持体块调整的城市模型；图源OMA | | local |
| 640_15.jpg | 1080x896 | 1.21 | P12美术馆内部 | Photo | #P3-17 ambient+evidence | adaptive | user | Existing | 内部楼层与玻璃、绿色立面；图源OMA，摄影Jason O'Rear | | local |
| 640_16.jpg | 1080x720 | 1.50 | P13洛杉矶航拍整幅主图 | Photo | #P1-01 full-bleed | adaptive | user | Existing | LACMA大卫·格芬画廊低平体量横跨街区；图源Archdaily，摄影Iwan Baan | | hero_page |
| 640_17.jpg | 1080x608 | 1.78 | P14外景（含雕塑）；P01窗条 | Photo | #P3-01 diptych | adaptive | user | Existing | 混凝土曲线屋面、通透玻璃与黑色雕塑；图源Archdaily，摄影Iwan Baan | | local |
| 640_18.jpg | 1080x720 | 1.50 | P14内部 | Photo | #P3-01 diptych | adaptive | user | Existing | 混凝土内部弧形落地窗；图源Archdaily，摄影Iwan Baan | | local |
| 640_19.jpg | 1080x608 | 1.78 | P16古根海姆效果图主图 | Photo | #P3-11 collage | adaptive | user | Existing | 阿布扎比滨水效果图，银色褶皱体块；图源Gehry Partners | | local |
| 640_20.jpg | 1080x607 | 1.78 | P16效果图副图 | Photo | #P3-11 collage | adaptive | user | Existing | 暖色天光下的金属体块；图源Gehry Partners | | local |
| 640_21.jpg | 1000x1000 | 1.00 | P16效果图近景；P01窗条 | Photo | #P3-11 collage | adaptive | user | Existing | 近景金属褶皱曲面与金色点缀；图源Gehry Partners | | local |
| 640_22.jpg | 818x546 | 1.50 | P17猴面包树庭院主图；P02、P19缩略 | Photo | #P1-02 side image | adaptive | user | Existing | 猴面包树与红色夯土砖镂空墙；图源Archdaily，摄影Iwan Baan | | local |
| 640_23.jpg | 630x944 | 0.67 | P17夯土砖立面细部；P01窗条、P03缩略 | Photo | #P1-02 side image | adaptive | user | Existing | 镂空土砖屏风近景与屋檐；图源Archdaily，摄影Iwan Baan | | local |
| 640_24.jpg | 980x654 | 1.50 | P18内部阅读空间整幅主图 | Photo | #P1-01 full-bleed | adaptive | user | Existing | 圆形天窗与书架环绕的社区阅读空间；图源Archdaily，摄影Iwan Baan | | hero_page |

## IX. Content Outline

### Part 1: 开篇：总览与节奏

#### Slide 01 - 封面

- **Audience move**: 好奇但不熟悉 → 对“8座新作、8种深耕”产生期待
- **Relationships**: 8座作品=8个并列窗口（membership），按01–08顺序排列
- **Composition**: 左侧深色标题场，右侧8个竖向窗口各装一座作品照片，窗口底部标01–08，像一扇由8座建筑组成的门
- **Title**: 2026“普利兹克奖大师季”：8座新作，8种深耕
- **Core message**: 这一年的大师新作不是网红，而是岁月沉淀的深耕
- **Content**:
  - eyebrow：建筑美学专题分享 · 2026
  - 副标题：从苏州河畔到沙漠腹地，读懂顶级建筑师的思考与坚守
  - 钩子：不同于网红建筑的转瞬即逝，它们是岁月沉淀的匠心深耕
  - 窗口图注：01 H+美术馆 / 02 圣朱利亚冰球馆 / 03 淡江大桥 / 04 嘉艺术 / 05 新美术馆 / 06 LACMA / 07 阿布扎比古根海姆 / 08 歌德学院
- **Cover impact**: 钩子“不是转瞬即逝的网红建筑，而是岁月沉淀的深耕”+8个窗口拼出的一扇门；Reference：深色标题场配竖向多窗口
- **Images**: 640.jpg / 640_3.jpg / 640_8.jpg / 640_11.jpg / 640_13.jpg / 640_17.jpg / 640_21.jpg / 640_23.jpg 各占一个窗口，须各取焦点安全的竖向取景
- **Motion suggestion**: 8个窗口依次轻入场

#### Slide 02 - 八座新作一览

- **Audience move**: 想知道全貌 → 拿到一张可回查的索引
- **Relationships**: 8条并列记录（membership），字段：编号→建筑师（获奖年）→项目→地点→2026节点；每行链接到对应案例页（link）
- **Composition**: 满页记录表，每行左侧带一张缩略图，表头用细线
- **Title**: 八座新作一览
- **Core message**: 本页罗列8座作品的建筑师、获奖年份、地点与2026年节点
- **Content**:
  - 01 安藤忠雄（1995）｜苏州H+美术馆｜苏州姑苏区·上塘河畔｜2026年1月开馆
  - 02 戴卫·奇普菲尔德（2023）｜米兰圣朱利亚冰球馆｜米兰｜为2026年米兰-科尔蒂纳冬奥会新建
  - 03 扎哈·哈迪德事务所（2004）｜淡江大桥｜淡水河口｜2026年5月12日通车
  - 04 诺曼·福斯特（1999）｜上海嘉艺术｜上海普陀区苏州河畔｜2026年4月
  - 05 OMA（雷姆·库哈斯，2000）× SANAA（妹岛和世、西泽立卫，2010）｜纽约新美术馆扩建｜纽约｜2026年3月21日开放
  - 06 彼得·卒姆托（2009）｜LACMA大卫·格芬画廊｜洛杉矶威尔希尔大道｜2026年5月4日开放
  - 07 弗兰克·盖里（1989）｜阿布扎比古根海姆博物馆｜阿布扎比｜预计2026年开幕
  - 08 迪埃贝多·弗朗西斯·凯雷（2022）｜塞内加尔歌德学院｜达喀尔｜2026年4月开幕
- **Visualization**: record_table 8行×5列，每行带缩略图
- **Native-ready**: overview-table=no
- **Hyperlinks**: 每行项目名链接 #slide-4 / #slide-6 / #slide-8 / #slide-10 / #slide-11 / #slide-13 / #slide-16 / #slide-17

#### Slide 03 - 2026年的开幕节奏

- **Audience move**: 8座作品散落各地 → 看清它们在2026年内如何依次亮相
- **Relationships**: 以时间为序（order）：1月 H+ → 3月21日 新美术馆 → 4月 嘉艺术 / 歌德学院 → 5月4日 LACMA → 5月12日 淡江大桥；冰球馆（冬奥会）与阿布扎比古根海姆（预计2026）只有年度节点，置于轴外
- **Composition**: 一条横向月份轴，节点是圆形裁切的作品缩略图；轴外下方安置两个“年内待定”节点
- **Title**: 2026年的开幕节奏
- **Core message**: 本页按时间顺序标出6个确定日期/月份的节点与2个仅有年度节点的作品
- **Content**:
  - 轴上节点：1月 苏州H+美术馆开馆；3月21日 纽约新美术馆扩建开放；4月 上海嘉艺术（福斯特亲临）、塞内加尔歌德学院开幕；5月4日 LACMA大卫·格芬画廊开放；5月12日 淡江大桥通车
  - 轴外：米兰圣朱利亚冰球馆——为2026冬奥会迎接而建，本届冬奥会唯一一座新建永久场馆；阿布扎比古根海姆博物馆——预计2026年正式开幕（盖里已于2025年12月逝世）
  - 引导语：不同于网红建筑的转瞬即逝，这些大师新作是岁月沉淀的匠心深耕
- **Motion suggestion**: 节点沿时间轴依次出现

### Part 2: 案例 01–04：场所、原型与流动

#### Slide 04 - 01 安藤忠雄｜苏州H+美术馆

- **Audience move**: 看到建筑 → 知道它为何是“混凝土里的江南园林”
- **Relationships**: 建筑师→项目→三个设计手法（parent）；清水混凝土×园林意境（contrast）
- **Composition**: 满高大图占右侧并出血，左侧深色栏放标题与三条事实；混凝土墙面小图叠在大图边缘，像一张插入的细节照
- **Title**: 01 安藤忠雄｜苏州H+美术馆
- **Core message**: 在江南园林里写一首混凝土诗
- **Content**:
  - 索引签：01 · 1995年普利兹克奖得主
  - 副标题：在江南园林里写一首混凝土诗
  - 2026年1月，H+美术馆在苏州姑苏区正式开馆
  - 延续标志性的清水混凝土肌理，摒弃繁复装饰，以纯粹的几何线条和光影留白，打造静谧空灵的艺术空间
  - 位置：苏州古城上塘河畔，临河而立
  - 图注：临河而立的美术馆（图源：H+美术馆）；混凝土墙面近景（图源：H+美术馆）
- **Images**: 640.jpg 主图（右侧出血）；640_1.jpg 插入图
- **Motion suggestion**: 与P05为同一案例，P05不接Morph

#### Slide 05 - 把园林的方法写进混凝土

- **Audience move**: 知道“是什么” → 理解“为什么像园林”
- **Relationships**: 三条园林理念并列（membership）；三条理念共同服务“立体园林—回游性”核心理念（parent）；屋顶水面为终点场所（order：城市→回游→抵达水与天空）
- **Composition**: 左侧三条理念竖向并列，大号编号；右侧水面屋顶照片带细框，下方一句引语
- **Title**: 把园林的方法写进混凝土
- **Core message**: 安藤从苏州的记忆里汲取的是园林的构建方式，而不是形式
- **Content**:
  - 作为外来建筑师，他关注如何从苏州这片土地的记忆中汲取精髓，不流于形式，而是作为设计的构建方式
  - ① 在有限空间创造深度 ② 设计视线和步行体验 ③ 通过水和光传递时间
  - 核心设计理念：立体园林—回游性，深度探索自然与建筑的关系
  - 屋顶被设定为以水为主题的空间：人们穿行于城市之中，进入并回游于建筑内部，最终抵达一个面向天空与水的场所，构成完整的空间叙事
  - 引语：让建筑归于自然，让艺术治愈人心
  - 图注：美术馆屋顶的水面（图源：H+美术馆）
- **Images**: 640_2.jpg（低分辨率，保持约640px宽）
- **Motion suggestion**: 三条理念依次入场

#### Slide 06 - 02 戴卫·奇普菲尔德｜米兰圣朱利亚冰球馆

- **Audience move**: 看到场馆 → 看见它与古罗马圆形剧场的血缘
- **Relationships**: 历史原型→当代场馆（order / link：古罗马剧场呼应）；三个数字事实并列（membership）
- **Composition**: 左右并置两张等大图（古罗马剧场 / 效果图）中间以箭头相连，下方三组大数字
- **Title**: 02 奇普菲尔德｜米兰圣朱利亚冰球馆
- **Core message**: 千年罗马竞技场的现代回响
- **Content**:
  - 索引签：02 · 2023年普利兹克奖得主
  - 为迎接2026年米兰-科尔蒂纳丹佩佐冬奥会而建，是本届冬奥会唯一一座新建的永久性场馆
  - 呼应米兰古罗马圆形剧场的经典形态，以当代建筑语汇重新诠释历史原型
  - 大数字：16,000 座席（椭圆形场馆）；3 道金属环带；1 座本届冬奥会唯一新建永久场馆
  - 图注：古罗马剧场（图源：unsplash）；场馆整体效果图（图源：David Chipperfield Architects）
- **Images**: 640_5.jpg 与 640_4.jpg 并置（640_4 分辨率低，不放大）
- **Motion suggestion**: 原型先入，场馆随后入

#### Slide 07 - 极致的克制与精确

- **Audience move**: 知道形态来源 → 看懂克制的立面语言
- **Relationships**: 三道金属环带→层间玻璃腰线→LED灯带（order：由实到虚）；公共建筑消解厚重感（link）
- **Composition**: 深色页，左侧竖幅立面近景整幅出血，右上放主张，右下放广场外景小图与三个立面要点
- **Title**: 极致的克制与精确
- **Core message**: 顶级建筑是在功能与美学之间找到最优平衡
- **Content**:
  - 立面：环绕三道金属环带，层间嵌入玻璃腰线；LED灯带把立面变成城市尺度的动态屏幕
  - 以规整结构、温润材质、均衡比例重塑公共体育建筑内核；通透布局与柔和光影消解厚重感
  - 满足大型赛事、公众运动、文化展演的多元需求
  - 引语：以极致的克制与精确，讲述建筑与历史、与城市公共生活的关系
  - 图注：场馆立面、场馆外部（图源：David Chipperfield Architects）
- **Images**: 640_6.jpg 出血主图；640_3.jpg 小图
- **Motion suggestion**: 要点依次淡入

#### Slide 08 - 03 扎哈·哈迪德遗作｜淡江大桥

- **Audience move**: 看到大桥 → 被“920米”的尺度打动
- **Relationships**: 一座桥→三条属性（单塔 / 不对称 / 斜拉）并列；同类型全球最长（contrast）
- **Composition**: 整幅出血日落桥景，左下角叠加超大数字“920 m”和三条事实；画面右侧留给水面与桥塔
- **Title**: 03 扎哈·哈迪德遗作｜淡江大桥
- **Core message**: 跨越江河的流动态势
- **Content**:
  - 索引签：03 · 2004年普利兹克奖得主 · 由其生前所属事务所设计
  - 大数字：920 米
  - 单塔不对称斜拉桥，是全球同类型桥梁中跨度最长的一座
  - 2026年5月12日正式通车
  - 流畅动感的曲线与极具张力的解构造型，颠覆传统桥梁的刻板形态
  - 图注：淡江大桥（图源：Zaha Hadid Architects，摄影：Paddy Chao）
- **Images**: 640_9.jpg 整幅
- **Motion suggestion**: 与P09共用 640_9.jpg，P08整幅 → P09缩为右侧画面，作Morph推近/拉远端点

#### Slide 09 - 近乎100%的还原

- **Audience move**: 被尺度打动 → 理解“理想设计如何落地”
- **Relationships**: 理想方案→多次调整与技术攻坚→近乎100%还原（order）；硬朗结构×柔和线条（contrast）
- **Composition**: 左半文字，右侧斜切窗口装仰视斜拉索图，前页日落图缩小后作为角落小窗；另一张全景图作并列证据
- **Title**: 近乎100%的还原
- **Core message**: 即便大师已逝，永不设限、突破边界的思想仍在这座桥里延续
- **Content**:
  - 淡江大桥宛若翩翩舞者横跨淡水河口，以优雅的不对称姿态完成一次大胆的结构实验
  - 项目历经多次方案调整与技术攻坚，最终将近乎理想化的设计以近乎100%的还原度呈现
  - 工程力学与先锋美学完美融合：硬朗结构与柔和线条相互碰撞，既有大型基建的恢弘气场，又有现代建筑的艺术张力
  - 图注：淡江大桥结构概览、淡江大桥（图源：Zaha Hadid Architects，摄影：Paddy Chao）
- **Images**: 640_8.jpg 主图（斜切窗口）；640_9.jpg 缩小延续
- **Motion suggestion**: Morph partner：P08的 640_9.jpg

#### Slide 10 - 04 诺曼·福斯特｜上海嘉艺术

- **Audience move**: 看到花瓣立面 → 记住“观展、观景、观城”的三重体验
- **Relationships**: 生长隐喻：扎根地面→向天空延展→花瓣立面（order）；观展→观景→观城（order）
- **Composition**: 深色页，竖幅暮色图出血在右侧，宽幅仰视图作顶部横幅；下方左侧三步体验标记
- **Title**: 04 诺曼·福斯特｜上海嘉艺术
- **Core message**: 苏州河畔绽放的钢铁花瓣
- **Content**:
  - 索引签：04 · 1999年普利兹克奖得主
  - 2026年4月，福斯特亲临上海普陀区苏州河畔的嘉艺术空间，新展馆被誉为“普陀新地标”
  - 不是传统白盒子，更像在城市中缓慢生长的生命体：外立面和内部结构有鲜明的有机感，模拟花朵扎根地面、向天空延展的生长轨迹
  - 最大限度引入自然采光与河畔景致：观展、观景、观城三重体验
  - 高技派的外壳之下，福斯特真正思考的是古典人文精神如何通过现代材料重获新生
  - 图注：上海嘉艺术外观（图源：Foster + Partners）
- **Images**: 640_10.jpg 顶部横幅；640_11.jpg 竖幅
- **Motion suggestion**: 三重体验依次入场

### Part 3: 案例 05–08：共生、方舟、绝唱与乡土

#### Slide 11 - 05 OMA × SANAA｜纽约新美术馆扩建

- **Audience move**: 看到新旧并置 → 看清谁设计了哪一部分
- **Relationships**: 扩建前→扩建后（contrast，等大对照）；原主楼=SANAA，新翼=OMA（parent / membership）
- **Composition**: 浅色页，扩建前后两张等大图并排，标注“扩建前 / 扩建后”，下方两列署名与数据
- **Title**: 05 OMA × SANAA｜纽约新美术馆扩建
- **Core message**: 双强联动，新旧艺术共生
- **Content**:
  - 索引签：05 · 2000年与2010年普利兹克奖得主
  - 2026年3月21日向公众开放；耗资8200万美元，总面积60,000平方英尺（约5574平方米）
  - 新翼：雷姆·库哈斯领衔的OMA（2000年得主）；原主楼：妹岛和世、西泽立卫的SANAA（2010年得主）
  - OMA的先锋解构思维与SANAA的轻盈通透美学碰撞交融，为百年美术馆注入全新活力
  - 图注：扩建前街景（图源：OMA，摄影：Dean Kaufman）；扩建后街景（图源：OMA，摄影：Jason O'Rear）
- **Images**: 640_12.jpg 与 640_13.jpg 等大并置

#### Slide 12 - 通透、错落、开放

- **Audience move**: 看到并置 → 理解“迭代更新、兼容并蓄”
- **Relationships**: 三种设计手段并列（通透立面 / 错落空间 / 开放布局）共同打破内外壁垒（parent）
- **Composition**: 深色页，体块模型图作氛围，大幅内部图作证据，文字压在安静区域
- **Title**: 通透、错落、开放
- **Core message**: 新旧建筑共生，传统与先锋碰撞，诠释当代建筑“迭代更新、兼容并蓄”的发展逻辑
- **Content**:
  - 扩建部分摒弃传统美术馆的封闭格局：通透立面、错落空间、开放布局打破内外壁垒，让城市街景与艺术空间相互渗透
  - 延续新美术馆的艺术内核，以年轻化、国际化的设计语言适配当代艺术的多元表达
  - 新翼与标志性主楼无缝衔接，极大拓展展示空间
  - 图注：体块模型（图源：OMA）；美术馆内部（图源：OMA，摄影：Jason O'Rear）
- **Images**: 640_14.jpg；640_15.jpg

#### Slide 13 - 06 彼得·卒姆托｜洛杉矶LACMA大卫·格芬画廊

- **Audience move**: 看到体量 → 感到“20年”的分量
- **Relationships**: 取代4座分散建筑→一座横跨威尔希尔大道的新馆（order：由散到合）；7个混凝土亭子（membership）
- **Composition**: 整幅出血航拍，左下叠加一列大数字，右侧留给城市街区
- **Title**: 06 卒姆托｜LACMA大卫·格芬画廊
- **Core message**: 20年打磨的诗意艺术方舟
- **Content**:
  - 索引签：06 · 2009年普利兹克奖得主
  - 2026年5月4日对公众开放；LACMA的核心展馆
  - 大数字：7.24亿美元 造价；347,600平方英尺（约32293平方米）；20年 反复打磨
  - 低平舒展的水平线条横跨洛杉矶繁忙的威尔希尔大道，取代原有四座分散建筑，化作悬浮于城市之上的“艺术方舟”
  - 图注：洛杉矶郡立艺术博物馆（LACMA）大卫·格芬画廊（图源：Archdaily，摄影：Iwan Baan）
- **Images**: 640_16.jpg 整幅
- **Motion suggestion**: 数字列依次入场；P14为证据页，不接Morph

#### Slide 14 - 场所的诗意容器

- **Audience move**: 知道体量 → 看懂材料与平等对话的空间
- **Relationships**: 清水混凝土核心材质；7个极简亭子错落排布→下方留出公共空间（parent）；古典与当代艺术平等共生（membership）
- **Composition**: 两张大图左右错位并置，中间叠一条引语，文字块靠边
- **Title**: 场所的诗意容器
- **Core message**: 它不是炫耀自我的地标，而是让艺术品与洛杉矶天空对话的纯净居所
- **Content**:
  - 清水混凝土为核心材质，七个极简混凝土亭子错落排布，下方留出开阔公共空间，容纳餐饮、展厅与公共活动
  - 彻底打破传统美术馆的层级化格局，摒弃艺术品等级划分，让古典艺术与当代艺术平等共生、自由对话
  - 通透的环绕玻璃窗消解城市与展馆的边界，令光影、建筑、艺术与城市融为一体
  - 引语：建筑是场所的诗意容器
  - 图注：LACMA大卫·格芬画廊 / 内部（图源：Archdaily，摄影：Iwan Baan）
- **Images**: 640_17.jpg；640_18.jpg

#### Slide 15 - 同为美术馆：两座新作的体量

- **Audience move**: 听过两座美术馆 → 用两组数字比较体量
- **Relationships**: 两个对象（OMA新翼 vs LACMA）在两个指标（造价、建筑面积）上的对比（contrast）
- **Composition**: 页面中部两张并列柱图，左右各配一张案例缩略图；底部一句比较结论
- **Title**: 同为美术馆：两座新作的体量
- **Core message**: LACMA 的造价约为 OMA 新翼的 8.8 倍，建筑面积约为 5.8 倍
- **Content**:
  - 造价（百万美元）：OMA新美术馆新翼 82；LACMA大卫·格芬画廊 724
  - 建筑面积（平方米）：OMA新美术馆新翼 5,574（60,000平方英尺）；LACMA大卫·格芬画廊 32,293（347,600平方英尺）
  - 倍数为本页由原文数字推算：724÷82≈8.8；32,293÷5,574≈5.8
  - 数据来源：原文05、06两节
- **Visualization**: column_chart ×2（造价、面积）
- **Native-ready**: cost-bars=yes; area-bars=yes

#### Slide 16 - 07 弗兰克·盖里｜阿布扎比古根海姆博物馆

- **Audience move**: 看到解构造型 → 知道这是盖里的“收官之作”
- **Relationships**: 盖里生平→作品时间：1989年普利兹克奖 → 近20年心血 → 2025年12月逝世 → 预计2026年开幕（order）；形态手法三条并列（membership）
- **Composition**: 深色页，一张宽幅主图加两张小图构成不对称拼贴，底部一条四节点时间线
- **Title**: 07 弗兰克·盖里｜阿布扎比古根海姆博物馆
- **Core message**: 沙漠中的“解构主义绝唱”
- **Content**:
  - 索引签：07 · 1989年普利兹克奖得主
  - 2025年12月，盖里逝世；这座最后的巨型遗作预计2026年正式开幕
  - 大体块碰撞与解构语言：不规则曲面、灵动褶皱和极具冲击力的几何形态，打破传统博物馆的规整肃穆
  - 针对沙漠极端气候量身打造先进的遮阳与隔热系统；金属外立面随日光流转而变换肌理，形态随视角改变而不断变化
  - 盖里倾注近20年心血，对“建筑无边界、创意无极限”的终极诠释
  - 图注：阿布扎比古根海姆博物馆效果图（图源：Gehry Partners）
- **Images**: 640_19.jpg 主图；640_20.jpg、640_21.jpg 副图
- **Motion suggestion**: 时间线节点依次入场

#### Slide 17 - 08 迪埃贝多·弗朗西斯·凯雷｜塞内加尔歌德学院

- **Audience move**: 看到红色砖墙 → 理解“顺应自然，而非与之对抗”
- **Relationships**: 三条做法并列：本土压制土砖 / 自然通风替代空调 / 猴面包树居核心院落；服务社区（parent）
- **Composition**: 浅色页，猴面包树大图在左，竖幅土砖屏风细部在右，下方三条做法并列，赤陶色作强调
- **Title**: 08 凯雷｜塞内加尔歌德学院
- **Core message**: 夯土砖“屏风”，扎根乡土的温暖建筑
- **Content**:
  - 索引签：08 · 2022年普利兹克奖得主
  - 2026年4月在达喀尔开幕；一棵象征生命的猴面包树置于核心院落
  - 本土压制土砖构筑主体结构，搭配自然通风系统，摆脱对传统空调的依赖，践行“顺应自然，而非与之对抗”
  - 出生在非洲的凯雷始终坚持以本土材料与可持续建造服务社区；空间开放包容，承担文化交流、教育传播与艺术展演，连接社区、服务民众
  - 图注：塞内加尔歌德学院（图源：Archdaily，摄影：Iwan Baan）
- **Images**: 640_22.jpg；640_23.jpg

#### Slide 18 - 扎根土地，温暖人心

- **Audience move**: 看过外观 → 感受空间中人的温度
- **Relationships**: 全球建筑同质化 vs 扎根土地的人文坚守（contrast）
- **Composition**: 整幅出血内部图，上方到左侧叠方向性暗渐变放引语
- **Title**: 扎根土地，温暖人心
- **Core message**: 顶级建筑从不是千篇一律的奢华，而是扎根土地、温暖人心的人文坚守
- **Content**:
  - 在全球建筑日趋同质化的当下，凯雷再次证明：顶级建筑从不是千篇一律的奢华，而是扎根土地、温暖人心的人文坚守
  - 图注：塞内加尔歌德学院内部（图源：Archdaily，摄影：Iwan Baan）
- **Images**: 640_24.jpg 整幅

### Part 4: 回收：关键词、得主与结语

#### Slide 19 - 十位得主，跨越三十四年

- **Audience move**: 想起一个个名字 → 看到他们的获奖年份跨度
- **Relationships**: 按获奖年份排序（order）：1989盖里、1995安藤、1999福斯特、2000库哈斯、2004扎哈、2009卒姆托、2010妹岛和世与西泽立卫、2022凯雷、2023奇普菲尔德；每位得主挂其2026新作
- **Composition**: 一条贯穿页面的年份轴，节点以圆形作品缩略图上下交错，成簇的年份在轴上下错开避免相撞
- **Title**: 十位得主，跨越三十四年
- **Core message**: 8座新作出自9个获奖年份的10位得主，从1989年盖里到2023年奇普菲尔德
- **Content**:
  - 1989 盖里｜阿布扎比古根海姆；1995 安藤忠雄｜H+美术馆；1999 福斯特｜嘉艺术；2000 库哈斯（OMA）｜新美术馆新翼；2004 扎哈·哈迪德｜淡江大桥；2009 卒姆托｜LACMA；2010 妹岛和世、西泽立卫（SANAA）｜新美术馆主楼；2022 凯雷｜歌德学院；2023 奇普菲尔德｜冰球馆
  - 人数与年份为原文各节所列奖项年份的归纳：10位得主、9个获奖年份、1989–2023共34年
- **Images**: 缩略图复用 640_21 / 640 / 640_10 / 640_13 / 640_7 / 640_17 / 640_12 / 640_22 / 640_3（各取焦点安全的圆形裁切）

#### Slide 20 - 八种深耕，八个关键词

- **Audience move**: 回顾全部案例 → 带走每个案例一句话
- **Relationships**: 8个并列单元（membership），每个单元=建筑师→项目→关键词
- **Composition**: 2×4的关键词墙，每格一张圆形缩略图与一句关键词，编号沿用01–08
- **Title**: 八种深耕，八个关键词
- **Core message**: 每位建筑师用各自的方式回答同一个问题：什么值得深耕
- **Content**:
  - 01 安藤忠雄｜让建筑归于自然，让艺术治愈人心
  - 02 奇普菲尔德｜极致的克制与精确
  - 03 扎哈·哈迪德｜永不设限，突破边界
  - 04 福斯特｜古典人文精神，借现代材料重获新生
  - 05 OMA × SANAA｜迭代更新，兼容并蓄
  - 06 卒姆托｜建筑是场所的诗意容器
  - 07 盖里｜建筑无边界，创意无极限
  - 08 凯雷｜顺应自然，而非与之对抗
- **Motion suggestion**: 8格依次轻入场

#### Slide 21 - 结语：日复一日的坚守

- **Audience move**: 看完8座建筑 → 记住一句判断并知道去哪里读原文
- **Relationships**: 三种姿态并列（耐心 / 本土 / 突破），各挂具体建筑师（membership）；三者共同通向一句结论（parent）
- **Composition**: 深色页，大号结语居左，右侧三条姿态竖排；底部小字参考资料与原文链接
- **Title**: 日复一日的坚守
- **Core message**: 所有传世的经典，皆源于日复一日的坚守，源于对空间、自然、人文的极致敬畏与深度思考
- **Content**:
  - 有人耗时二十年打磨一座场馆，用极致耐心对抗时代浮躁（卒姆托、盖里）
  - 有人坚守本土人文，让建筑扎根土地、温暖人心（凯雷、安藤）
  - 有人突破边界、颠覆常规，用创意拓展建筑的无限可能（扎哈、盖里、OMA）
  - 结语：2026这场普利兹克大师新作季，不仅是一场全球美学盛宴，更让我们明白：所有传世的经典，皆源于日复一日的坚守
  - 参考资料：《12座艺术新地标，刷新你对世界的想象 | 2026 全球文化爆点》（公众号“丹尼尔先生”）；《上海新开一座绝美艺术馆，建筑大师率团队亲设：首展就超重磅！》（公众号“一条艺术”）
  - 原文：2026“普利兹克奖大师季”：8座新作，8种深耕（作者：孙琬童）
- **Hyperlinks**: “打开原文链接”链接 https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw ；“返回八座新作索引（第2页）”链接 #slide-2
- **Closing impact**: 把20年的耐心、本土的温度与突破的勇气收成一句“日复一日的坚守”；Reference：深色大号结语 + 三条竖排姿态

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 每页一段口语化演讲稿，按页面实际内容写出开场、要点、过渡；事实全部出自原文，不添加外部数据；对图源与推算数字（如8.8倍、5.8倍）在稿中说明
- **Total duration**: 约28分钟（封面与总览3分钟，案例每个2–3分钟，收束4分钟）
- **Notes style**: conversational（会前备稿、会后可读），briefing 式平实与 showcase 式意象并用
- **Presentation purpose**: 让现场听众理解8座大师新作各自的“深耕”，并留下可会后查阅的索引与关键词
