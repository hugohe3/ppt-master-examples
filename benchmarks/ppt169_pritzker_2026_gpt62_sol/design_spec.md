<!-- ppt-master-schema: design-spec/v1 -->
# 建筑如何回应场所 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 建筑如何回应场所 |
| Canvas Format | ppt169 · 1280 × 720 |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | 建筑美学专题分享听众，具备日常空间体验，专业背景不限。 |
| Communication Intent | 先用原文图片建立建筑印象，再通过成对案例讲明可以亲眼验证的空间策略。 |
| Desired Audience Outcome | 听众能从一张建筑照片指认设计证据，并借动线、结构、城市界面、气候四条线索回查八个案例。 |
| Core Message / Ask / Action | 建筑的形式可以从它对场所的回应读起。 |
| Delivery Context | 约 15 分钟的有主讲专题分享，兼顾会后独立阅读。 |
| Artifact Afterlife | 可跳转的案例图册，保留主创、节点、图源和原文入口。 |
| Reading Mode | balanced |
| Content Strategy | balanced，依四条观察线索重组原文，保留事实、状态与图片类型。 |
| Design Style | 建筑图册 |
| Design Spec Depth | complete |
| Image Usage | provided |
| Image Notes | 原文案例图，封面用淡江大桥实景，结尾用 H+ 美术馆屋顶水面处理图。效果图、对照图与模型沿用原文身份。 |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user request |
| Custom Animations | enabled — explicit user request for restrained motion, delegated object and transition choices |
| Narration Audio | disabled — delegated Stage 2 |
| Created Date | 2026-12-18 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | ppt169 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 64 px editorial text margin, with deliberate full-bleed photography on selected pages |
| Content Area | 1152 × 608 editorial field |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: narrative
- **Mode Behavior**: 从形态如何产生这个问题入手。每组先呈现可观察的证据，再翻到另一案例看相同问题如何得到不同回答。纽约案例先看旧馆，再保留模型辨认新翼。结尾把四条观察线索交还给观众。
- **Visual style**: custom
- **Visual Style References**: editorial
- **Visual Style Behavior**: 纸面图册的页边、细规则与图注建立秩序。宋体大标题和干净的无衬线正文形成对比。图文密度交替，图版边缘从水线、结构斜线、金属环带与砖屏汲取特征。暖纸底与墨绿暗场承接冷暖照片，局部铜红指向图中证据。
- **Theme**: 从一张远景到一处细节，跨页用编号、图注和案例名称保持定位。
- **Tone**: 可观察、有节制的建筑评论。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F3F0E9 | Warm exhibition paper |
| Secondary background | #E6E2D7 | Reference field and tonal division |
| Primary | #24342E | Deep forest field on section beats |
| Accent | #9A412C | Copper annotation on paper |
| Secondary accent | #4A675C | Mineral green detail and diagrams |
| Body text | #232923 | Near-black text on paper |
| Secondary text | #515950 | Captions and explanatory notes on paper |
| Divider | #C9C6B8 | Light-page rules |
| Inverse body | #F9F5EA | Headlines and reading text on dark fields |
| Inverse secondary | #D0D7C9 | Dark-page metadata and captions |
| Inverse accent | #ECC092 | Warm annotation on dark fields |
| Dark divider | #54665D | Dark-page rules |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Editorial serif | SimSun | Cambria | serif |
| Body | Open reading sans | Microsoft YaHei | Arial | sans-serif |

- **Title stack**: SimSun, Cambria, serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif
- **Role rationale**: cover and display inherit title, while annotation, footer, lead, subheading and subtitle inherit body.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 24 |
| Title | 50 |
| Cover title | 80 |
| Display | 66 |
| Subtitle | 30 |
| Subheading | 26 |
| Lead | 28 |
| Annotation | 18 |
| Footer | 15 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 从标题或图像进入，经过可指认的细节，再读图注、事实与状态。
- **Composition tendency**: 跨页切换远景、剖视、比较和索引；每组展示最适合证据的视野。
- **Cross-page continuity**: 同组保留主题称呼，纽约两页保留同一模型图，画面重心随新翼显现而转移。
- **Spacing posture**: 小图组密，大图与封底疏，索引按行扫描。
- **Spacing anchors**: page margin 64 px, block gap 32 px, column gutter 24 px, corner radius 0 px, body leading 34 px.

## VI. Icon Usage Specification

- **Primary bundled library**: none

| Icon Path | Suitable Scenarios |
| --- | --- |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P13 | table | record_table | Native PowerPoint reference table for project, designer, source-reported milestone and page range. |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 640_9.jpg | 831 × 554 | 1.50 | P01 | Photo | #P1-01 | adaptive | user | Existing | 淡江大桥日落实景，保留主塔、斜缆和河面。 |  | hero_page |
| 640.jpg | 1080 × 810 | 1.33 | P03 | Photo | #P3-06 | adaptive | user | Existing | 苏州 H+ 美术馆沿河与街区。 |  |  |
| 640_1.jpg | 667 × 937 | 0.71 | P02, P03 | Photo | #P3-06 | adaptive | user | Existing | H+ 室内混凝土、通道与侧光。 |  |  |
| 640_2.jpg | 685 × 514 | 1.33 | P03 | Photo | #P3-06 | adaptive | user | Existing | H+ 屋顶水面和天空倒影。 |  |  |
| 640_10.jpg | 1080 × 652 | 1.66 | P04 | Photo | #P3-09 | adaptive | user | Existing | 嘉艺术外观仰视，有机结构从下向上展开。 |  |  |
| 640_11.jpg | 1080 × 1368 | 0.79 | P04 | Photo | #P1-03 | adaptive | user | Existing | 从河岸侧观看完整体量与花瓣外缘。 |  |  |
| 640_3.jpg | 1080 × 810 | 1.33 | P05 | Photo | #P3-11 | adaptive | user | Existing | 冰球馆街道前景和场馆外观。 |  |  |
| 640_4.jpg | 640 × 400 | 1.60 | P05 | Rendering | #P3-03 | no-crop | user | Existing | 场馆整体效果图，保留完整椭圆轮廓。 |  |  |
| 640_5.jpg | 800 × 533 | 1.50 | P05 | Photo | #P3-03 | adaptive | user | Existing | 古罗马剧场参照图，照片地点沿用原文未指明状态。 |  |  |
| 640_6.jpg | 1024 × 1365 | 0.75 | P05 | Photo | #P3-06 | adaptive | user | Existing | 近看金属环带与层间分缝。 |  |  |
| 640_7.jpg | 960 × 640 | 1.50 | P06 | Photo | #P2-01 | adaptive | user | Existing | 淡江大桥主塔、桥面及斜缆。 |  |  |
| 640_8.jpg | 960 × 640 | 1.50 | P02, P06 | Photo | #P3-09 | adaptive | user | Existing | 从桥面看斜缆向塔汇聚。 |  |  |
| 640_12.jpg | 1080 × 809 | 1.33 | P07 | Photo | #P1-12 | adaptive | user | Existing | SANAA 原馆街景，保留叠盒和两侧邻里。 |  |  |
| 640_13.jpg | 1080 × 921 | 1.17 | P08 | Photo | #P1-12 | adaptive | user | Existing | OMA 新翼与原馆并置的扩建后街景。 |  |  |
| 640_14.jpg | 1080 × 608 | 1.78 | P07, P08 | Model photo | #C1-01 | no-crop | user | Existing | OMA 体块模型，蓝色新翼为可追踪的连续线索。 |  |  |
| 640_15.jpg | 1080 × 896 | 1.21 | P08 | Photo | #P3-09 | adaptive | user | Existing | 扩建后馆内开放空间。 |  |  |
| 640_16.jpg | 1080 × 720 | 1.50 | P09 source | Source |  | adaptive | user | Existing | 鸟瞰画廊跨越威尔希尔大道。 |  |  |
| lacma-aerial-print.jpg | 468 × 312 | 1.50 | P09 | Photo derivative | #P3-06 | adaptive | user | Existing | Derived from 640_16.jpg; treatment=fit 468x312; preserve the complete aerial photograph for the small print. |  |  |
| 640_17.jpg | 1080 × 608 | 1.78 | P02, P09 | Photo | #P1-04 | adaptive | user | Existing | 低平混凝土展厅与下部开放地面。 |  |  |
| 640_18.jpg | 1080 × 720 | 1.50 | P09 | Photo | #P3-06 | adaptive | user | Existing | 玻璃边界和展厅内外视野。 |  |  |
| 640_19.jpg | 1080 × 608 | 1.78 | P10 | Rendering | #P1-04 | adaptive | user | Existing | 阿布扎比古根海姆效果图，城市与水岸关系。 |  |  |
| 640_20.jpg | 1080 × 607 | 1.78 | P10 | Rendering | #P3-06 | adaptive | user | Existing | 项目效果图，金属与折面的受光关系。 |  |  |
| 640_21.jpg | 1000 × 1000 | 1.00 | P10 | Rendering | #M1-02 | adaptive | user | Existing | 项目效果图局部，保留错落体块层次。 |  |  |
| 640_22.jpg | 818 × 546 | 1.50 | P11 | Photo | #P3-11 | adaptive | user | Existing | 院落、树、砖墙，保留树干和空间关系。 |  |  |
| 640_23.jpg | 630 × 944 | 0.67 | P02, P11 | Photo | #P3-06 | adaptive | user | Existing | 土砖屏风和构造缝隙。 |  |  |
| 640_24.jpg | 980 × 654 | 1.50 | P11 | Photo | #P3-09 | adaptive | user | Existing | 学院室内公共空间。 |  |  |
| h-plus-roof-tone.jpg | 685 × 514 | 1.33 | P14 | Photo derivative | #P1-09 | adaptive | user | Existing | Derived from 640_2.jpg; treatment=duotone, dark #23332E, light #DDD9C8; subdued closing field. |  |  |

## IX. Content Outline

### Part 1: 如何看建筑

#### Slide 01 - 建筑如何回应场所

- **Title**: 建筑如何回应场所
- **Core message**: 建筑的形式可以从它对场所的回应读起。
- **Audience move**: 从欣赏造型进入具体的空间观察。
- **Relationships**: none
- **Content**: 建筑如何回应场所。2026 普利兹克大师新作，八个案例，四条观察线索。封面为淡江大桥，图源 Zaha Hadid Architects，摄影 Paddy Chao。
- **Images**: 640_9.jpg
- **Cover impact**: 以斜拉桥的运动感和水面光线打开主题。
- **Composition**: 色调沉静的宽幅照片，让桥塔与主标题各占一个视觉重心。

#### Slide 02 - 四条线索，八个案例

- **Title**: 四条线索，八个案例
- **Core message**: 从人的移动、结构受力、城市界面与气候读八个项目。
- **Audience move**: 从一座桥进入全场导航，能够直接回查案例。
- **Relationships**: membership：动线包含苏州 H+ 与上海嘉艺术；结构包含米兰冰球馆与淡江大桥；城市界面包含纽约新美术馆与洛杉矶大卫·格芬画廊；气候包含阿布扎比古根海姆与塞内加尔歌德学院。分组为本分享的观察角度。
- **Content**: 动线，苏州 H+ 美术馆、上海嘉艺术；结构，米兰圣朱利亚冰球馆、淡江大桥；城市界面，纽约新美术馆、LACMA 大卫·格芬画廊；气候，阿布扎比古根海姆、塞内加尔歌德学院。另设案例与原文索引。
- **Hyperlinks**: 动线=#slide-3；结构=#slide-5；城市界面=#slide-7；气候=#slide-10；案例与原文索引=#slide-13
- **Images**: 640_1.jpg, 640_8.jpg, 640_17.jpg, 640_23.jpg
- **Composition**: 沿四枚建筑局部建立等权导航，保留便于独立阅读的案例名和页码。

### Part 2: 动线与结构

#### Slide 03 - 把园林变成一段路

- **Title**: 把园林变成一段路
- **Core message**: 安藤把江南园林的回游体验转译为从城市经室内到屋顶水面的空间路径。
- **Audience move**: 从辨认清水混凝土转向沿人的路径读建筑。
- **Relationships**: order：沿河进入 → 在建筑内部回游 → 抵达面向天空与水的屋顶。
- **Content**: 苏州 H+ 美术馆，安藤忠雄。原文记载 2026 年 1 月开馆。河岸入口、混凝土与侧光、屋顶水面。通过人在有限空间中的行走，水与光把时间带入建筑。图源 H+ 美术馆。
- **Images**: 640.jpg, 640_1.jpg, 640_2.jpg
- **Composition**: 三次换景读成一条路径，竖幅室内照带来压缩，末景显出水面和天空。

#### Slide 04 - 把视线还给苏州河

- **Title**: 把视线还给苏州河
- **Core message**: 嘉艺术让展厅向河岸、天光与城市打开。
- **Audience move**: 从仰看花瓣轮廓，移动到展厅内外的双向视线。
- **Relationships**: link：结构向上舒展、引入自然采光与河畔景致；观展、观景、观城共存。
- **Content**: 上海嘉艺术，诺曼·福斯特及团队。从下向上舒展的花瓣式结构引入自然光和苏州河景。观展、观景、观城在同一段体验中发生。图源 Foster + Partners。
- **Images**: 640_10.jpg, 640_11.jpg
- **Composition**: 立面全景与仰拍细部形成双视角，文字保持从容。

#### Slide 05 - 把古罗马看台带回米兰

- **Title**: 把古罗马看台带回米兰
- **Core message**: 椭圆原型和三道金属环带，把大容量场馆组织成读得懂的城市外缘。
- **Audience move**: 从远看竞技场，读到原型、围护和公共功能的对应。
- **Relationships**: contrast：古罗马剧场原型与当代冰球馆；link：三道金属环带与玻璃腰线塑造场馆外部层次。
- **Content**: 米兰圣朱利亚冰球馆，戴卫·奇普菲尔德。可容纳 16,000 名观众，服务 2026 冬奥。椭圆原型，三道金属环带，层间玻璃与 LED。场馆外部、立面与整体效果图来自 David Chipperfield Architects，古罗马剧场参照图来自 Unsplash。
- **Images**: 640_3.jpg, 640_4.jpg, 640_5.jpg, 640_6.jpg
- **Composition**: 外部实景与近景为主，单独标示两幅参照图的图像性质。

#### Slide 06 - 不对称把力量显出来

- **Title**: 不对称把力量显出来
- **Core message**: 单塔、非对称斜缆和桥面共同构成淡江大桥的结构表达。
- **Audience move**: 从辨认醒目造型，到能在照片中指出塔及斜缆的关系。
- **Relationships**: link：单塔、斜拉索与桥面形成可见的结构关系。
- **Content**: 淡江大桥，扎哈·哈迪德建筑事务所。桥全长 920 米，2026 年 5 月 12 日通车。单塔与斜拉索将受力系统显露在河口景观中。图源 Zaha Hadid Architects，摄影 Paddy Chao。
- **Images**: 640_7.jpg, 640_8.jpg
- **Composition**: 宽景读桥跨与主塔，低视点细节读斜拉索。

### Part 3: 城市界面

#### Slide 07 - 扩建之前，像一叠错开的盒子

- **Title**: 扩建之前，像一叠错开的盒子
- **Core message**: 先认清 SANAA 原馆的叠盒体量与街道的关系，才能看懂扩建的接口。
- **Audience move**: 在旧街景中认出稳定参照，再借模型预读下一页的新翼位置。
- **Relationships**: contrast：SANAA 原馆既有状态与 OMA 新翼规划；link：新翼与原馆相接。
- **Content**: 纽约新美术馆，扩建前。SANAA 的错叠体量是原馆的街道标识。体块模型中的蓝色部分指向 OMA 新翼。旧街景图源 OMA，摄影 Dean Kaufman；模型图源 OMA。
- **Images**: 640_12.jpg, 640_14.jpg
- **Motion suggestion**: 模型图及共同标题定位为 P08 的可识别前态。
- **Composition**: 保留原馆身旁的街面，模型作为观看下一页的索引。

#### Slide 08 - 扩建之后，让展厅面向街道

- **Title**: 扩建之后，让展厅面向街道
- **Core message**: OMA 新翼与 SANAA 原馆并置相接，新翼用通透立面和开放的内部布局扩大展览与城市相遇的界面。
- **Audience move**: 从模型中辨认新翼，并在街景与室内照上查证扩大后的建筑界面。
- **Relationships**: contrast：P07 扩建前 → P08 扩建后；link：OMA 新翼与 SANAA 原馆相接，展览经新翼与城市相望。
- **Content**: 纽约新美术馆，扩建后。OMA 新翼约 5,574 平方米，2026 年 3 月 21 日开放。图示新翼衔接原馆、内部空间更开放。街景及室内图源 OMA，摄影 Jason O'Rear；模型图源 OMA。
- **Images**: 640_13.jpg, 640_14.jpg, 640_15.jpg
- **Motion suggestion**: 延续 P07 的同一模型，图像稍移动放大，旧街景与扩建后照片按各自图源更替。
- **Composition**: 后态街景承担前后对照，模型保持可追踪，小幅室内图补充新界面的证据。

#### Slide 09 - 把展厅抬起，把地面留给城市

- **Title**: 把展厅抬起，把地面留给城市
- **Core message**: 水平展厅跨过威尔希尔大道，把地面公共空间还给城市。
- **Audience move**: 由整座画廊的外形转向阅读上部展厅与下部公共空间。
- **Relationships**: contrast：上部连续展厅与下部公共空间；link：展厅跨越大道，环绕玻璃维持内外视线。
- **Content**: 洛杉矶 LACMA 大卫·格芬画廊，彼得·卒姆托。横跨威尔希尔大道，七个混凝土亭构成建筑的地面层级，上部组织连续展厅，下部留出公共活动空间。原文记载 2026 年 5 月 4 日开放。图源 ArchDaily，摄影 Iwan Baan。
- **Images**: lacma-aerial-print.jpg, 640_17.jpg, 640_18.jpg
- **Composition**: 横向画廊影像带出建筑的水平尺度，鸟瞰和展厅玻璃窗给出两个视点。

### Part 4: 气候

#### Slide 10 - 折面如何接住强日照

- **Title**: 折面如何接住强日照
- **Core message**: 盖里的体块与金属折面研究光影，遮阳与隔热回应沙漠气候。
- **Audience move**: 能区分设计意图、效果图和原文预期时间。
- **Relationships**: link：金属折面随日照改变可见肌理；遮阳、隔热系统回应极端气候。
- **Content**: 阿布扎比古根海姆博物馆，弗兰克·盖里。强光下的体块碰撞、金属折面和遮阳隔热。原文为“预计 2026 年开幕”。三幅均为效果图，图源 Gehry Partners。
- **Images**: 640_19.jpg, 640_20.jpg, 640_21.jpg
- **Composition**: 强调受光几何，由整体环境走近体块切面，为效果图留固定标注。

#### Slide 11 - 让土砖和院落一起工作

- **Title**: 让土砖和院落一起工作
- **Core message**: 凯雷用本地土砖、树荫和自然通风织成日常可使用的文化空间。
- **Audience move**: 从辨认砖墙材料，进而辨认材质、阴影、空气与社区使用的关系。
- **Relationships**: membership：土砖屏风、自然通风与树荫共同回应气候；link：开放院落支撑社区文化交流。
- **Content**: 塞内加尔歌德学院，迪埃贝多·弗朗西斯·凯雷。达喀尔，2026 年 4 月开幕。以猴面包树为院落中心，使用本地压制土砖和自然通风。通风为概念示意。图源 ArchDaily，摄影 Iwan Baan。
- **Images**: 640_22.jpg, 640_23.jpg, 640_24.jpg
- **Composition**: 院落照片主导，砖屏和室内照片提供两个证据层级；通风关系作为低密度注解。

### Part 5: 回看与留存

#### Slide 12 - 同一个问题，两种做法

- **Title**: 同一个问题，两种做法
- **Core message**: 四组案例比较显示，形式来自具体的场所问题与不同的设计回答。
- **Audience move**: 从逐案记忆进入可独立迁移的观察框架。
- **Relationships**: contrast：苏州的回游与上海的借景；米兰的环形秩序与淡江的不对称索系；纽约的新旧衔接与洛杉矶让地面开放；阿布扎比的遮阳隔热与达喀尔的土砖、树荫、自然通风。
- **Content**: 人怎么走？苏州把水面放在路径终点，上海把河景引入展览。结构怎么显露？米兰用环带围合体量，淡江用单塔牵引桥面。城市怎样进入？纽约让新翼接续旧馆，洛杉矶让地面保持开放。气候如何参与？阿布扎比采用遮阳隔热，达喀尔让土砖、树荫与通风协作。
- **Composition**: 四组问题各据一个位置，两种回答分别靠近自身证据。

#### Slide 13 - 案例与原文索引

- **Title**: 案例与原文索引
- **Core message**: 用原文时间与状态、主创和页码支撑会后查阅。
- **Audience move**: 能复核案例说法并找回照片和原文。
- **Relationships**: membership：每行同一项目对应该行主创、原文节点和案例页。
- **Content**: 苏州 H+ 美术馆｜安藤忠雄｜2026.01 开馆｜03。上海嘉艺术｜诺曼·福斯特及团队｜2026.04 福斯特到访｜04。米兰圣朱利亚冰球馆｜戴卫·奇普菲尔德｜2026 冬奥会场馆｜05。淡江大桥｜扎哈·哈迪德建筑事务所｜2026.05.12 通车｜06。纽约新美术馆扩建｜OMA（原馆 SANAA）｜2026.03.21 新翼开放｜07–08。LACMA 大卫·格芬画廊｜彼得·卒姆托｜2026.05.04 开放｜09。阿布扎比古根海姆｜弗兰克·盖里｜原文预计 2026 开幕｜10。塞内加尔歌德学院｜迪埃贝多·弗朗西斯·凯雷｜2026.04 达喀尔开幕｜11。原文作者孙琬童，《2026“普利兹克奖大师季”：8座新作，8种深耕》。
- **Visualization**: case-register, table/record_table
- **Native-ready**: case-register=yes
- **Hyperlinks**: 阅读原文=https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw
- **Composition**: 行列索引，项目与状态优先，单独标出原文入口。

#### Slide 14 - 下次走进一座建筑

- **Title**: 下次走进一座建筑
- **Core message**: 建筑美学可以从身体的体验出发，回到建筑与场所的具体关系。
- **Audience move**: 带走能在下一次真实参观时回答的三个问题。
- **Relationships**: order：沿路进入 → 停下来观察 → 回望建筑为城市留下的空间。
- **Content**: 我是怎么被引进去的？哪里让我停下来？它给城市留下了什么？图片为苏州 H+ 美术馆屋顶水面，图源 H+ 美术馆。
- **Images**: h-plus-roof-tone.jpg
- **Closing impact**: 让观众用三个现场问题继续观察，把第一组案例中的水面留作结束。
- **Composition**: 让池面的倒影延长停留，留足空处让问题被读完。

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 用自然中文解释每页图上可以指认的细节、案例间的过渡和原文事实边界；索引页补足图源与原文日期口径。
- **Total duration**: about 15 minutes
- **Notes style**: conversational, evidence-led
- **Presentation purpose**: 先用原文图片建立建筑印象，再通过成对案例讲明可以亲眼验证的空间策略。
