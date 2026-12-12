<!-- ppt-master-schema: design-spec/v1 -->
# dujiangyan_zh_sparse_v2 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | dujiangyan_zh_sparse_v2 |
| Canvas Format | ppt169 (1280×720) |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | 对都江堰只有"课本印象"的一般成年读者与高中/大学通识听众：知道它古老、知道它在四川，但说不清三大工程各自做什么、也不知道它今天还在运行 |
| Communication Intent | 先解释机制（三大主体工程如何分水、排沙、引水），再说明它为何能运行两千余年（治水口诀与岁修制度），最后用今天的灌区数据回收"它还在上班"这个判断；解释优先于赞叹 |
| Desired Audience Outcome | 听众能用自己的话说出鱼嘴、飞沙堰、宝瓶口各自做什么、三者如何配合，并能举出一个今天仍在运行的具体数字 |
| Core Message / Ask / Action | 都江堰不是一处古迹，而是一套仍在运行的系统：它靠"顺着水势布置"的三级分工和写进制度的岁修，把公元前 256 年的方案一直用到今天 |
| Delivery Context | 主要为有主讲人的现场科普讲解，约 15–18 分钟；次要为讲后自行翻阅与课堂交互演示的电子稿 |
| Artifact Afterlife | 作为科普/通识讲解材料留存与重复使用，支持主讲人在 PowerPoint 放映时通过交互按钮展开原理细节并跳转溯源链接 |
| Reading Mode | balanced |
| Content Strategy | 沿用经过核验的专题事实库 `sources/dujiangyan_research.facts.json` 与同目录官方转译资料，不引入未核验数据；按 balanced 默认组织叙述结构，自建归纳框架页在页内标明「整理」 |
| Design Style | 方向 B「工程图纸 · 活体水工蓝图」— free_design（Stage 1 沟通契约/自由设计选择与 Stage 2 整套方案确认均由本次任务显式委托，未启动 Confirm UI） |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — 显式任务要求（14 页完整简体中文工程讲解备注） |
| Custom Animations | enabled — 显式任务要求（含 5 组确定性 Morph 衔接、水流方向擦除、焦点强调、dim 渐暗与 4 处点击触发交互） |
| Narration Audio | disabled — 流程默认（无配音要求） |
| Created Date | 2026-12-12 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | ppt169 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 上下 56 px，左右 72 px |
| Content Area | x: 72–1208，y: 56–664 |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional, narrative
- **Mode Behavior**: 以"问题 → 机制拆解 → 机制合拢 → 制度 → 今天"的教学序列推进：先立成都平原涝旱并存的地形矛盾（narrative 张力开场），再用三页并列拆解鱼嘴／飞沙堰／宝瓶口（instructional 概念分解），随即把三件放回同一张总图讲一次洪水中的三步工序（合拢），最后由治水口诀与岁修制度过渡到今天的灌区数据与世界遗产收束开篇矛盾。每页标题写成一句可复述的机制判断，不写空泛名词标签。
- **Visual style**: custom
- **Visual Style References**: blueprint, data-journalism
- **Visual Style Behavior**: 版面即施工图纸——深色水工蓝图纸底叠加极淡正交底纹网格，全部结构以单一蓝图青线色的细线框、尺寸括号、切角图签板、工程箭头与引线构成，零投影、2 px 利落倒角；原理页让示意图本身充当骨架，文字沿引线与切角面板组织，右下角保留图纸标题栏信息（页码／图号／来源）。数据页采用 data-journalism 多栏栅格：发丝分隔线、等宽数字、超大英雄数字、语义原生表与原生图表构成版面脊柱。全卷仅用单一暖琥珀色标注当前聚焦的子系统或关键数字，洪水/外江对照项用淡青绿色区分，其余保持克制线条。
- **Theme**: 工程图纸上的活体水工系统——把两千两百余年的无坝引水工程当成一份今天仍在运转的施工总图来读；岷江分流河道轮廓作为跨页母题，贯穿封面、总图、三张原理拆解页与洪水合拢页
- **Tone**: 克制、精确、可复述；用地形、尺寸、流量比例与运行数据说话，不抒情、不用空洞赞叹句

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #0B1B2E | 深色水工蓝图纸底色，全卷画布基底 |
| Secondary background | #11263D | 次级区块、切角面板底、表格表头及带状底 |
| Primary | #4A90C2 | 蓝图青结构线：示意图河道、细线框、箭头、括号与主数据系列（内江） |
| Accent | #E8A33D | 单一暖琥珀焦点：当前讲解子系统、关键尺寸、英雄数字与交互高亮 |
| Secondary accent | #7FD1C3 | 洪水/外江对照色：外江数据系列、导语强调与验证标注 |
| Body text | #D6E4F0 | 冰白正文与主要说明标签 |
| Heading text | #EAF3FB | 高亮冰白主标题、英雄数字与表头文字 |
| Secondary text | #93AEC8 | 次级灰蓝注记、坐标刻度、来源行与引线说明 |
| Divider | #1E3A57 | 发丝分隔线、表格横线与栅格边界 |
| Surface | #16314C | 轻抬升表面：按钮面板、工程图块与侧栏底板 |
| Grid | #17304A | 蓝图底纹正交网格线（弱于 Divider） |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 刚直黑体：工程图纸标题栏字面性格，端正等粗、无多余装饰 | SimHei | Consolas | sans-serif |
| Body | 人文无衬线，深蓝底上笔画清晰稳定不糊 | Microsoft YaHei | Consolas | sans-serif |
| Display | 与标题同族的超大英雄数字与章节序号，数字走等宽对齐 | SimHei | Consolas | sans-serif |
| Annotation | 小号制图注记，用于图例、引线标签、坐标轴刻度与紧凑表项 | Microsoft YaHei | Consolas | sans-serif |
| Footnote | 最小号底栏注记，用于数据来源行、图号与页码 | Microsoft YaHei | Consolas | sans-serif |
| Lead | 页面首行判断导语，承接标题与画面主体 | Microsoft YaHei | Consolas | sans-serif |

- **Title stack**: SimHei, Consolas, sans-serif
- **Body stack**: Microsoft YaHei, Consolas, sans-serif
- **Display stack**: SimHei, Consolas, sans-serif
- **Annotation stack**: Microsoft YaHei, Consolas, sans-serif
- **Footnote stack**: Microsoft YaHei, Consolas, sans-serif
- **Lead stack**: Microsoft YaHei, Consolas, sans-serif
- **Role rationale**: Display、Annotation、Footnote、Lead 四个角色在全卷高频复现（英雄数字 6 页、引线/表项注记 12 页、来源底栏 14 页、导语句 11 页），各自固定字号与栈，避免依赖单页显示例外。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 24 |
| Title | 42 |
| Subtitle | 32 |
| Annotation | 18 |
| Cover title | 88 |
| Chapter title | 56 |
| Lead | 30 |
| Display | 72 |
| Footnote | 16 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 先读左上角机制判断标题与单行导语，再进入主视区水工图纸或数据脊柱，随后沿尺寸标注、引线面板或表格逐项展开，最后落到页脚图纸标题栏（来源与页码）
- **Composition tendency**: 原理页以水工示意图为骨架，配合切角工程铭牌、尺寸括号与水流箭头标注；数据页以多栏栅格承托原生图表、原生语义表与超大英雄数字；封面、口诀与结语页通过大留白与贯通水平基线建立呼吸感
- **Cross-page continuity**: 岷江分水河道轮廓贯穿 P01、P04–P08（并在 P04→P05→P06→P07→P08 之间形成连续五页的相机推进与回拉 Morph 链）；P11→P12 通过「1164.7 万亩」英雄数字锚点跨页衔接；全卷保留一致的底栏图纸标题块
- **Spacing posture**: variable by page rhythm — 原理拆解与数据页紧凑克制，封面、总图、口诀、遗产与结语页留足蓝图网格呼吸空间
- **Spacing anchors**: page margin 72 px；block gap 32 px；column gutter 40 px；corner radius 2 px；body leading 38 px

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| icons/tabler-outline/droplet.svg | 水量、供水、输水口径 |
| icons/tabler-outline/mountain.svg | 玉垒山、出山口、地形落差 |
| icons/tabler-outline/arrows-split.svg | 分水、内外江分流 |
| icons/tabler-outline/ripple.svg | 弯道环流、水面水流 |
| icons/tabler-outline/ruler-measure.svg | 工程尺寸、水则刻度、堰高口宽 |
| icons/tabler-outline/calendar-repeat.svg | 岁修、年度维护制度 |
| icons/tabler-outline/award.svg | 世界文化遗产与世界灌溉工程遗产 |
| icons/tabler-outline/wheat.svg | 灌溉农田、水稻保栽、粮食产能 |
| icons/tabler-outline/alert-triangle.svg | 洪灾、旱情、地震验证点 |
| icons/tabler-outline/chart-line.svg | 历史增长趋势、灌面演进 |
| icons/tabler-outline/map-pin.svg | 地理位置、供水覆盖市县 |
| icons/tabler-outline/topology-star.svg | 智慧水网、灌区渠系结构 |
| icons/tabler-outline/wave-sine.svg | 水流流量变化、闸门调度 |
| icons/tabler-outline/history.svg | 建造年代、历史演进节点 |
| icons/tabler-outline/external-link.svg | 官方资料与世界遗产档案可点击外链 |
| icons/tabler-outline/hand-click.svg | 课堂放映时可点击展开的交互检视控制 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P04 | table | record_table | 汇总鱼嘴、飞沙堰、宝瓶口三大主体工程在枯水期与洪水期的分工及核心原理 |
| P05 | chart | stacked_bar_chart | 对比鱼嘴在枯水期与洪水期的内江／外江自动分水比例（四六分水） |
| P11 | chart | line_chart | 展示都江堰灌溉面积在 7 个核验里程碑年份上的连续上升曲线 |
| P12 | table | record_table | 列出灌区三级渠系及大中型水库的条数/座数与长度/库容规模（2018 年口径） |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| dujiangyan_weir_aerial.jpg | 1280×941 | 1.36 | 封面的实地锚点：先让读者确认这是一处真实存在、今天仍在分水的在役工程 | Photo | 满幅铺底并加左侧渐变深蓝压暗遮罩，主标题与年份带压在左暗区，右侧透出真实分水河道 | adaptive | web | Sourced | 都江堰渠首俯瞰实景（复用已核验 Pixabay 实拍图，见 images/image_sources.json） | none | hero_page |
| dujiangyan_channel_scene.jpg | 1920×1440 | 1.33 | 口诀页的实景呼吸面：把两句千年治水格言放回真实的卵石河床与堰体现场 | Photo | 满幅铺底并加非对称深蓝压暗遮罩，左区悬浮大号口诀，右区留出交互检视面板 | adaptive | web | Sourced | 都江堰鱼嘴实景照（复用已核验 Openverse / Wikimedia Commons CC BY-SA 4.0 实拍图，页内标注署名与协议） | none | local |

## IX. Content Outline

### Part 1: 问题

#### Slide 01 - 封面：一座还在上班的两千岁工程

- **Audience move**: 从"都江堰是个古代旅游景点"→"它是从公元前 256 年运转至今的在役配水基础设施"
- **Relationships**: 建成年份（公元前 256 年）与今日规模（2025 年 1164.7 万亩）构成 contrast（时间跨度对比）；两者共同 link 到标题判断
- **Composition**: 满幅实拍俯瞰图加左侧深蓝渐变遮罩，左上放置蓝图图签编号铭牌，主副标题与钩子压在左暗区，下方贯通年份带与方向箭头连接古今
- **Cover impact**: 钩子（binding）——"公元前 256 年动工的工程，2025 年仍在为 1164.7 万亩农田配水"
- **Title**: 都江堰：一座还在上班的两千岁工程
- **Core message**: 都江堰不是遗址，它今天仍在运行
- **Content**: 图纸编号铭牌（DWG-01 · 公元前 256 — 2025） · 主标题：都江堰 · 副标题：一座还在上班的两千岁工程 · 钩子句：公元前 256 年动工的工程，2025 年仍在为 1164.7 万亩农田配水 · 年份带：公元前 256 年李冰主持兴建 → 2025 年仍在供水 · 页脚图纸栏与来源
- **Images**: 使用 dujiangyan_weir_aerial.jpg 作满幅底图
- **Motion suggestion**: 图签与标题依次渐显，钩子句随后，年份带自左向右擦除推进
- **Fact IDs**: F001, F022

#### Slide 02 - 本讲的四段路（整理）

- **Audience move**: 从"不知道这 14 页如何展开"→"明确接下来按问题—机制—制度—今天四段推进，并可按页跳转"
- **Relationships**: 四个段落构成 order（讲解推进顺序），每段与其对应页码区间 link
- **Composition**: 左侧竖向蓝图索引导轨配四个路标形序号章，右侧四行段名与一句话核心问题，最右列放置可点击页内跳转标签
- **Title**: 本讲的四段路
- **Core message**: 先看它要解决什么问题，再看它怎么工作，然后看它为什么没坏，最后看它今天在做什么
- **Content**: 页面标注「整理」 · 导语：先看它要解决什么问题，再看它怎么工作，然后看它为什么没坏，最后看它今天在做什么 · 01 为什么要修：成都平原同时闹涝又闹旱，根子在地形（第 3 页） · 02 它怎么工作：分水、排沙、引水——三件工程各管一段（第 4–8 页） · 03 它为什么能活两千年：六个字写成口诀，维护写成制度（第 9–10 页） · 04 它今天在做什么：全国第一大灌区，2025 年计划灌面 1164.7 万亩（第 11–13 页） · 页脚声明四段分法为整理顺序
- **Hyperlinks**: 第 3 页 → #slide-3；第 4–8 页 → #slide-4；第 9–10 页 → #slide-9；第 11–13 页 → #slide-11
- **Motion suggestion**: 四段目录按 order 依次擦除进入
- **Fact IDs**: F022

#### Slide 03 - 问题：一条出山就发脾气的江

- **Audience move**: 从"不知道为何非修都江堰不可"→"看懂 50 公里 273 米落差与玉垒山阻隔如何同时制造洪涝与干旱"
- **Relationships**: 地形陡降与山体阻隔（parent）导致汛期急流成灾与东旱西涝两个后果（membership）；两后果之间构成 contrast，共同 link 到治水命题
- **Composition**: 中上部整幅纵剖面地形图（左高右低，标出玉垒山、出山口、成都平原与 273 米落差括号及 50 公里水平标尺），下部并列两块切角工程注记板对比汛期与旱涝之困，底部一行收束命题
- **Title**: 一条出山就发脾气的江
- **Core message**: 都江堰要同时解决两件相反的事——汛期太多水，枯期太少水
- **Content**: 导语：问题不是水少，是水来得不是时候——涝和旱在同一片平原上轮流出现 · 纵剖面注记：玉垒山、出山口、成都平原；都江堰市距成都市区直线约 50 公里，海拔落差 273 米 · 左板（汛期）：江水顺势而下、水流湍急，历史上逢涝一片汪洋 · 右板（另一面）：玉垒山阻隔江水东流，造成东旱西涝、逢旱赤地千里 · 底行命题：治水目标不是堵死大江，而是按季节重分水量
- **Visualization**: 纵剖面为定性地形结构示意，非数据图表，不设 Native-ready 键
- **Motion suggestion**: 地形纵剖面自左向右擦除显现，随后尺寸标尺进入；汛期与东旱西涝两块矛盾板依次出现并在下一节拍渐暗（dim），最后点亮底部治水命题
- **Fact IDs**: F019, F002

### Part 2: 机制

#### Slide 04 - 分水—排沙—引水：三件一套（整理）

- **Audience move**: 从"三个名字记不住、分不清位置"→"一眼看懂鱼嘴、飞沙堰、宝瓶口在岷江上的空间顺序与分工总账"
- **Relationships**: 鱼嘴、飞沙堰、宝瓶口沿水流构成 order（上游到下游），同属渠首枢纽（membership）；各子系统在枯水与洪水两季的职责构成对照表格
- **Composition**: 左侧为俯视水工总图（岷江上游来水、鱼嘴分水、外江/内江、飞沙堰、宝瓶口及海拔 726 米标高铭牌），右侧放置 3 行 × 4 列原生蓝图子系统总账表
- **Title**: 分水—排沙—引水：三件一套
- **Core message**: 三件工程按水流顺序排在同一条河道上，无坝引水、各管一件事
- **Content**: 页面标注「整理」 · 导语：三件工程按水流顺序排在同一条河道上，无坝引水、各管一件事 · 左侧总图：岷江上游来水、① 鱼嘴、② 飞沙堰、③ 宝瓶口、外江、内江→成都平原；标高铭牌：渠首海拔 726 米、距都江堰市 1 公里，为成都平原最高点 · 右侧总账表（subsystem-ledger）：鱼嘴（枯水内江约六成 / 洪水外江约六成 / 分流分沙）；飞沙堰（拦引春水入宝瓶口 / 堰顶溢洪排砂石 / 弯道凸岸排沙）；宝瓶口（稳定引入内江水 / 20 米窄口限洪 / 天然节制闸）
- **Visualization**: 左侧俯视总图为定性结构示意；右侧为三大主体工程分工总账表（key：`subsystem-ledger`），3 行记录、4 列（工程／枯水期／洪水期／核心原理）；Native-ready `subsystem-ledger=yes`
- **Motion suggestion**: 左侧河道总图（weir-overview）先出，随后标高铭牌与右侧总账表依次进入；左侧河道总图是 P05 鱼嘴局部放大图（yuzui-closeup）的延续单元，作为 Morph 候选（weir-river-motif）
- **Fact IDs**: F003, F004, F005, F006, F007, F011
- **Native-ready**: subsystem-ledger=yes

#### Slide 05 - 鱼嘴：把一条江分成会看季节的两条

- **Audience move**: 从"知道鱼嘴分水"→"理解它不靠闸门、单靠地形与堤形实现枯水/洪水四六自动翻转"
- **Relationships**: 枯水期与洪水期两种工况构成 contrast；每种工况下内江与外江流量占比构成 membership（合计 100%）
- **Composition**: 左侧为放大的鱼嘴分水局部蓝图（承接 P04 总图 Morph 放大），右上为原生堆叠水平条形图对比枯/洪四六分水，右下为两枚交互点击检视按钮与对应的工况拆解条（放映时点击切换检视冬春/夏秋水文机理）
- **Title**: 鱼嘴：把一条江分成会看季节的两条
- **Core message**: 鱼嘴的作用是"平旱潦，分四六"——枯水期把约六成水留给内江灌区，洪水期把约六成水推入外江泄洪
- **Content**: 导语：它的作用是"平旱潦，分四六"——不靠闸门，靠河床与堤形自动翻转 · 左侧鱼嘴局部蓝图：岷江来水、鱼嘴分水堤（琥珀高亮）、外江（泄洪）、内江（灌溉）、"平旱潦，分四六"铭牌 · 右上图表：枯水期内江 60% / 外江 40%；洪水期内江 40% / 外江 60% · 右下交互检视区：按钮一「枯水期（冬春）」展开"内江河床深窄，水位较低时约六成江水自动入内江保障灌溉"；按钮二「洪水期（夏秋）」展开"水位上涨漫过江心浅滩，约六成洪水顺势归入外江正流泄洪"
- **Visualization**: 分水比例堆叠水平条形图（key：`flow-split-ratio`），两根条分别为枯水期与洪水期，每根按内江／外江两段构成；Native-ready `flow-split-ratio=yes`
- **Motion suggestion**: 左侧鱼嘴局部图承接 P04 总图 Morph 到位（weir-river-motif），随后分水比例图自左向右擦除并轻度强调核心法则，右下两枚工况按钮支持点击独立展开对应水文机理；鱼嘴局部图继续作为 P06 飞沙堰弯道图（bend-section）的 Morph 候选（weir-river-motif）
- **Fact IDs**: F004, F003, F005
- **Native-ready**: flow-split-ratio=yes

#### Slide 06 - 飞沙堰：让弯道替人排沙

- **Audience move**: 从"以为排沙靠人工清挖"→"理解凹岸取水、凸岸排沙的弯道环流与 2 米低堰如何自动溢洪排沙"
- **Relationships**: 内江弯道（parent）产生弯道环流，环流与堰顶溢流共同 link 到飞沙堰；泄洪与排沙构成 overlap（同一道 2 米低堰同时完成三项任务）
- **Composition**: 左侧为内江弯道平面与环流局部图纸（承接 P05 沿内江下行 Morph），用弧形与转折箭头标出弯道环流及多余水沙溢回外江路径；右侧以尺寸括号突出 240 米堰口宽与 2 米堰高，下方切角铭牌列三项职能，底部给出一句读图判断
- **Title**: 飞沙堰：让弯道替人排沙
- **Core message**: 水一转弯就会自己把沙甩向凸岸堰口，超过宝瓶口上限的水与沙从 2 米低堰溢回外江
- **Content**: 导语：这道堰的本事在"低"——水一转弯就自己把沙甩出去 · 左侧弯道蓝图：内江上游来水、凹岸水深取水、弯道环流、飞沙堰（琥珀高亮）、凸岸淤沙排沙、多余水沙溢回外江 · 右上尺寸区（括号标尺）：240 米堰口宽度 · 2 米堰坝高出河床 · 右下切角铭牌「同一道堰，三件事」：拦引春水 · 排泄洪水 · 排砂石 · 底行读图注记：内江水量超过宝瓶口能吃下的量时，多余水沙从这道低堰堰顶自行溢回外江
- **Visualization**: 弯道环流与低堰溢流为定性水工结构示意，不设 Native-ready 键
- **Motion suggestion**: 弯道蓝图承接 P05 Morph 到位（weir-river-motif），随后尺寸括号块与三项职能板依次进入，底行读图注记收尾；弯道蓝图继续作为 P07 宝瓶口剖面图（baopingkou-closeup）的 Morph 候选（weir-river-motif）
- **Fact IDs**: F006, F005

#### Slide 07 - 宝瓶口：一道不会关上的闸门

- **Audience move**: 从"以为宝瓶口只是入水渠道"→"理解 20 米岩石窄断面本身就是永不失灵的天然节制闸，并认出左岸二十四划水则"
- **Relationships**: 20 米窄断面宽度（parent）决定进入成都平原的流量上限；左岸二十四划水则与水位观测 link
- **Composition**: 左侧为离堆与玉垒山夹持的宝瓶口正面剖口图纸（承接 P06 下游咽喉 Morph），上方双向尺寸箭头标注平均口宽 20 米与山体剖切参数（长 80 米、高 40 米注记）；右侧竖向排列二十四划水则标尺，以大括号连接说明文字与天然节制闸铭牌
- **Title**: 宝瓶口：一道不会关上的闸门
- **Core message**: 它靠 20 米狭窄岩石断面天然限流——进得来多少水，是形状决定的，不是人决定的
- **Content**: 导语：没有闸门，所以永远不会忘记开关——限流靠的是恒定岩石断面 · 左侧剖口蓝图：离堆、玉垒山、平均口宽 20 米双向标尺、过水断面与向下入水箭头「内江水由此进入成都平原」 · 右侧水则区：水则二十四划竖向标尺 + 括号说明「左岸石壁刻有水则共二十四划，每划一市尺（1/3 米），用以观测水位涨落」 + 切角铭牌「断面狭窄 = 天然节制闸（长 80 米 · 宽 20 米 · 高 40 米）」 · 底行读图注记：进得来多少水由断面形状决定，超出的洪水已由上游飞沙堰溢回外江
- **Visualization**: 剖口断面与二十四划水则标尺为定性工程示意，不设 Native-ready 键
- **Motion suggestion**: 宝瓶口剖口图承接 P06 Morph 到位（weir-river-motif），水则标尺自上而下擦除显现，随后说明与读图注记进入；宝瓶口剖口图作为 P08 渠首合拢总图（weir-assembly）的 Morph 候选（weir-river-motif）
- **Fact IDs**: F007, F008

#### Slide 08 - 一次洪水里，三件工程的动作顺序（整理）

- **Audience move**: 从"分别记住三件工程"→"能按顺序复述一次洪水经过鱼嘴—飞沙堰—宝瓶口的完整三步流水线"
- **Relationships**: 三个动作构成 order（洪水脉冲经过渠首的时间先后），三者共同 link 到同一次洪水消峰过程
- **Composition**: 左侧回到 P04 的同一张渠首俯视总图（三处工程全部以琥珀色点亮，承接 P07 Morph 回拉全景），右侧以三枚箭头形工序标签依次呈现第一步鱼嘴、第二步飞沙堰、第三步宝瓶口，底部以双斜切铭牌收束三者联动
- **Title**: 一次洪水里，三件工程的动作顺序
- **Core message**: 三件工程不是三个景点，是一条防洪流水线上的三道连续工序
- **Content**: 页面标注「整理」 · 导语：三件工程不是三个景点，是一条流水线上的三道工序 · 左侧合拢总图：岷江洪水来流，① 鱼嘴、② 飞沙堰、③ 宝瓶口同步高亮 · 右侧三步工序：第一步 鱼嘴 — 洪水期把约六成水推入外江；第二步 飞沙堰 — 内江多余的水与泥沙从 2 米堰顶溢回外江；第三步 宝瓶口 — 20 米狭窄断面把进入成都平原的水量压在上限之内 · 底板收束：分流分沙、泄洪排沙、限洪引水，三件相辅相成
- **Visualization**: 与 P04 同源的俯视合拢总图，定性结构示意，不设 Native-ready 键
- **Motion suggestion**: 左侧合拢总图承接 P07 Morph 回拉到位（weir-river-motif）；右侧三道工序按洪水脉冲顺序依次擦除进入，前一步随下一步出现自动渐暗（dim），最后双切角总括板点亮收束
- **Fact IDs**: F005, F004, F006, F007

### Part 3: 制度

#### Slide 09 - 六个字，管了两千年

- **Audience move**: 从"以为长寿全靠石头坚固"→"意识到古人把最关键的维护标准压缩成了人人能背诵的六字诀，并可点击细看物理机理"
- **Relationships**: 六字诀（深淘滩，低作堰）与八字真言（逢正抽心，遇弯截角）构成 membership（同属传世治水规则）；"深淘滩"与"低作堰"各自 link 到对应的清淤与限高水工机理
- **Composition**: 满幅堰体河道实景压暗铺底，左半画幅大字悬浮两句传世口诀与凝练读法；右半画幅上下排布两枚交互检视按钮（「深淘滩」与「低作堰」），放映时点击分别展开其背后的水工机理注释；右下角规范标注图片 CC BY-SA 4.0 署名
- **Title**: 六个字，管了两千年
- **Core message**: 都江堰把"怎么维护"写成了能背下来的六个字，而不是锁在图纸柜里
- **Content**: 左侧大字口诀：「深淘滩，低作堰」 · 「逢正抽心，遇弯截角」 · 读法一句：滩要淘到规定深度，堰不能筑高——高了就挡住洪水与泥沙的出路 · 右侧交互检视区：点击「深淘滩」展开"岁修清淤掏深内江河床，保住枯水期凹岸深槽的六成引水能力"；点击「低作堰」展开"飞沙堰顶严守高出河床 2 米红线，确保洪水与泥沙能翻堰排回外江" · 实景图片署名：《都江堰鱼嘴》星星 / Openverse / CC BY-SA 4.0 · 页脚注记：两句口诀作为遗迹保存至今，"深淘滩，低作堰"镶嵌于二王庙石壁
- **Images**: 使用 dujiangyan_channel_scene.jpg 作满幅底图
- **Motion suggestion**: 左区六字诀与八字真言依次渐显，读法随后；右区两枚检视按钮支持放映时点击独立揭示对应水工原理解读
- **Fact IDs**: F009, F006, F004

#### Slide 10 - 岁修：把维护变成每年都要做的事

- **Audience move**: 从"以为都江堰两千年原封未动"→"理解它靠写进制度的年度岁修与历代加固才活到今天，并经受住了 2008 年大地震检验"
- **Relationships**: 宋代岁修定制与现鱼嘴历次加固构成 order（时间演进序），同属"持续维护史"（membership）；2008 年四川地震结果 link 到全序列作为制度有效性的硬验证
- **Composition**: 中部贯通一条带箭头虚实结合的水平时间基线，以四个菱形工程节点挂出宋代、1936、1974、2002 四个里程碑（附十八大以来维护投入简注）；下方放置一块双切角青绿验证铭牌突出 2008 年地震考验结果
- **Title**: 岁修：把维护变成每年都要做的事
- **Core message**: 工程能活两千年，不是因为它没坏，而是因为修它这件事被写进了制度
- **Content**: 页面标注「整理」 · 导语：它能活两千年，不是因为没坏，而是因为修它这件事被写进了制度 · 时间轴四个节点：宋代 — 岁修成为定制；1936 年 — 现鱼嘴始建；1974 年 — 修建外江闸时以混凝土和浆砌卵石覆盖加固；2002 年 — 冬修以钢筋混凝土加固基础 · 现代延续：至今持续岁修（党的十八大以来累计投入 38.83 亿元用于续建配套与岁修维护） · 验证铭牌（2008 年 5 月 12 日四川地震）：都江堰水利工程基本未受损坏
- **Visualization**: 时间轴为定性历史结构示意，不设 Native-ready 键
- **Motion suggestion**: 水平时间基线与四个菱形节点自左向右擦除推进，随后底部 2008 年地震验证铭牌渐显强调
- **Fact IDs**: F010, F014, F029

### Part 4: 今天

#### Slide 11 - 灌溉面积：一条走了两千年的上升线（整理）

- **Audience move**: 从"知道它今天还在用"→"直观看到灌溉面积从约 100 万亩一路升至 2025 年计划 1164.7 万亩，且近年仍在扩容"
- **Relationships**: 七个核验里程碑年份的灌溉面积构成 order（历史序列）并共同 link 为同一指标的持续扩张轨迹
- **Composition**: 右侧大跨度原生折线图充当版面脊柱（标注起终点数据标签，严格使用 above 定位），左侧上段为切角口径说明框，左下为带括号标尺与上升箭头的「1164.7 万亩」超大英雄数字区
- **Title**: 灌溉面积：一条走了两千年的上升线
- **Core message**: 从建成之初约 100 万亩到 2025 年计划 1164.7 万亩，这条增长线到今天还在往上走
- **Content**: 页面标注「整理」 · 导语：从建成之初约 100 万亩到 2025 年计划 1164.7 万亩，这条线还在往上走 · 左侧口径说明：横轴为选取的里程碑年份，非等距时间轴；2025 年为计划用水面积，其余为当年灌溉面积；单位：万亩 · 左下英雄数字：1164.7 万亩（2025 年计划用水面积；2021 年改革前 1090.6 万亩 → 2024 年 1154.8 万亩） · 右侧原生折线图：建成之初 100 · 1949 年前 280 · 2018 年 1076 · 2021 年 1090.6 · 2023 年 1133.2 · 2024 年 1154.8 · 2025 计划 1164.7
- **Visualization**: 里程碑折线图（key：`irrigated-area-growth`），单系列，横轴 7 个里程碑标签，数据标签位于点上方（above）；Native-ready `irrigated-area-growth=yes`
- **Motion suggestion**: 折线图自左向右擦除生长，随后左侧 1164.7 万亩英雄数字渐显并做一次克制的缩放强调；英雄数字块（area-hero）作为 P12 顶部运行规模数字带（today-hero）的 Morph 候选（area-hero-anchor）
- **Fact IDs**: F017, F018, F020, F022
- **Native-ready**: irrigated-area-growth=yes

#### Slide 12 - 今天的都江堰灌区：全国第一大

- **Audience move**: 从"一个抽象的 1164.7 万亩"→"具体掌握覆盖 8 市 41 县、3142 万人口、超 4 万公里渠系与智慧水网的现代运行全貌"
- **Relationships**: 覆盖规模、供水人口、水稻保栽与渠系台账同属"今日运行实况"（membership）；干渠—支渠—末级渠道构成 parent 层级网络
- **Composition**: 顶部四联英雄数字带（承接 P11 的 1164.7 万亩 Morph，并列 8 市 41 县、3142 万人、605 万亩水稻保栽）；左下横跨 4 行 × 3 列原生语义渠系与水库台账表，右下以切角蓝图侧栏呈献 2025 首入川南与智慧水网硬件规模，底角附粮食产能比
- **Title**: 今天的都江堰灌区：全国第一大
- **Core message**: 它今天供的是 8 市 41 县、3142 万常住人口的生产生活用水，已演进为全国第一大现代化灌区
- **Content**: 导语：它今天供的是 8 市 41 县、3142 万常住人口的生产生活用水，不只是农田 · 顶部英雄数字带：1164.7 万亩（2025 计划用水） · 8 市 41 县（市、区） · 3142 万常住人口 · 605 万亩水稻保栽面积 · 左下原生语义表（canal-network，2018 年口径）：干渠及分干渠 111 条 / 3567 公里；万亩以上支渠 268 条 / 3354 公里；支渠以下各级末级渠道 — / 3.5 万余公里；大中型水库 18 座（大型 3 / 中型 15）/ 蓄水 18.54 亿立方米 · 右下侧栏「还在长大 · 智慧水网」：2025 年首次向川南经济区供水，计划全年向资中县供水 1044 万立方米；关键控制断面 1264 处计量设施、293 处闸门自动化改造 · 产能注记：以占全省约二十分之一的土地，提供全省四分之一的粮食产能
- **Visualization**: 灌区渠系与蓄水台账表（key：`canal-network`），4 行记录、3 列（渠系与蓄水层级／规模／长度或库容）；Native-ready `canal-network=yes`
- **Motion suggestion**: 顶部英雄数字带承接 P11 Morph 到位（area-hero-anchor），随后左下台账表自上而下擦除显现，右下智慧水网侧栏与粮食产能注记依次渐显
- **Fact IDs**: F022, F023, F024, F026, F027
- **Native-ready**: canal-network=yes

#### Slide 13 - 两块牌子：2000 与 2018

- **Audience move**: 从"笼统听说它是世界遗产"→"清楚区分 2000 年世界文化遗产与 2018 年世界灌溉工程遗产的授予机构、评语依据，并可点击打开官方档案"
- **Relationships**: 两项国际认定构成 order（2000 → 2018 时间先后）与 contrast（历史技术里程碑 vs. 在役灌溉工程遗产），并同 2006 年世界自然遗产 link 构成"三遗之城"
- **Composition**: 左右两块对称的凹角匾额形（plaque）蓝图铭牌，左蓝右琥珀，各自底部嵌一枚可点击官方档案外链切角标签；下方通栏一行并列说明 2006 年大熊猫栖息地与"三遗之城"
- **Title**: 两块牌子：2000 与 2018
- **Core message**: 一块认的是它两千年的历史技术价值，另一块认的是它今天仍在完美履行灌溉功能
- **Content**: 导语：一块认的是它的历史价值，另一块认的是它今天仍在灌溉 · 左牌 2000 年 世界文化遗产：青城山—都江堰列入联合国教科文组织《世界遗产名录》（编号 1001），依据标准 (ii)(iv)(vi)；标准 (ii) 评语称其为水管理与技术发展史上的重大里程碑，至今仍在完美履行其功能；可点击档案链「UNESCO 世界遗产名录 #1001 ↗」 · 右牌 2018 年 世界灌溉工程遗产：加拿大时间 2018 年 8 月 13 日晚，在加拿大萨斯卡通国际灌溉排水委员会第 69 届国际执行理事会上正式列入名录；可点击报道链「中国新闻网：世界灌溉工程遗产报道 ↗」 · 底行：连同 2006 年入选世界自然遗产"四川大熊猫栖息地"重要组成部分，都江堰成为全球为数不多同时拥有 3 个世界遗产的城市
- **Hyperlinks**: UNESCO 世界遗产名录 #1001 (`https://whc.unesco.org/en/list/1001/`) ; 中国新闻网：世界灌溉工程遗产报道 (`https://www.chinanews.com.cn/sh/2018/08-14/8599224.shtml`)
- **Motion suggestion**: 左牌 2000 与右牌 2018 按年份 order 依次渐显，底行"三遗之城"收束句最后进入
- **Fact IDs**: F012, F013, F015, F016

#### Slide 14 - 它给出的答案不是更高的坝

- **Audience move**: 从"记住一批数据和名字"→"带走一句可复述的核心洞察，并可一键查阅核心官方出处"
- **Relationships**: 顺势布置（工程侧）与岁修定制（管理侧）两条因果支柱并列 link 到同一个结果——2280 余年后仍在为 1164.7 万亩土地配水
- **Composition**: 大留白收束页，中部一条青至琥珀渐变水平基线将画幅分为上下两区：上区为大号核心收束判断句，下区左右并列两块切角因果铭牌（工程侧／管理侧），下方一行以路标铭牌带出 2025 实时结果与三个可点击官方溯源外链
- **Closing impact**: 收束判断（binding）——都江堰给出的答案不是更高的坝，而是把顺应水势的做法固定成每年都要做的事
- **Title**: 它给出的答案不是更高的坝
- **Core message**: 无坝引水加上写进制度的岁修，才是这套系统活到今天的原因
- **Content**: 收束判断大字：它给出的答案不是更高的坝，而是把顺应水势的做法，固定成每年都要做的事 · 原因一（工程侧）：利用地形与河湾水流，凹岸取水、凸岸排沙，不靠拦河坝 · 原因二（管理侧）：岁修自宋代成为定制，维护动作被写成可背诵的规则 · 结果条：2025 年计划用水面积 1164.7 万亩，覆盖 8 市 41 县（市、区） · 可点击溯源链：UNESCO 世界遗产中心 (#1001) · 四川在线（2025 春灌报道） · 水利文明网（以水为师都江堰） · 页脚完整来源清单与检索日期
- **Hyperlinks**: UNESCO 世界遗产中心 (#1001) (`https://whc.unesco.org/en/list/1001/`) ; 四川在线（2025 春灌报道） (`https://sichuan.scol.com.cn/ggxw/202504/82940229.html`) ; 水利文明网（以水为师都江堰） (`http://slwm.mwr.gov.cn/wllm/rhal/n01/202209/t20220903_1337304.html`)
- **Motion suggestion**: 收束判断大字先渐显停留，工程侧与管理侧双支柱同步或依次进入，底部 2025 实绩结果与官方溯源链最后稳落
- **Fact IDs**: F011, F005, F010, F022, F023

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 每页备注严格锚定该页最终 SVG 上的真实可见元素展开：先给主讲人一句自然承上启下的过渡，再解释画面中的图纸、图表、表格与交互按钮如何操作，最后补充页面未展开的核验背景（如无坝引水与拦河坝的差异、四六分水随水位自动翻转的物理原理、岁修与 2008 地震检验）。所有外部数字与引文严格来自 `sources/dujiangyan_research.facts.json` 与 `sources/` 官方文本，不引入未核验数据；标注「整理」的页面在备注中明确说明属于本讲整理的框架顺序。
- **Total duration**: 15–18 分钟（14 页，平均每页约 70 秒）
- **Notes style**: 工程科普讲解式口语，短句清晰、节奏明快，主讲人可直接照读并配合放映点击交互
- **Presentation purpose**: 先解释三大主体工程如何分水、排沙、引水，再说明它为何能运行两千余年，最后用今天的灌区数据与世界遗产收束"它还在上班"这一判断
