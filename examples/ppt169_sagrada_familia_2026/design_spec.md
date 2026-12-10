<!-- ppt-master-schema: design-spec/v1 -->
# sagrada_familia_2026 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | sagrada_familia_2026 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 10 |
| Primary Language | zh-CN |
| Target Audience | 建筑、艺术设计与文化出版领域的专业读者、策展人及高品位大众观众，期待在 2026 年高迪逝世百年节点系统理解圣家族大教堂的百年建造史、反重力几何原理、立面雕塑语言与当代工程突破 |
| Communication Intent | 以博物馆建筑专著的叙事深度与视觉张力，完整呈现圣家族大教堂自 1882 年奠基至 2026 年耶稣基督主塔 172.5 米封顶的 144 年演进历程；剖析高迪悬链线仿生结构与光影美学，并通过权威数据图表与对比矩阵建立对三座立面、18 座尖塔及百年庆典的清晰认知 |
| Desired Audience Outcome | 读者能准确记住 2026 高迪百年与 172.5 米世界最高教堂的里程碑意义，理解倒置悬链线与双曲树柱如何取代哥特式飞扶壁，区分诞辰、受难、荣耀三大立面的神学与雕塑分野，并领会“独创性即回归本源”的建筑遗产 |
| Core Message / Ask / Action | 历经 144 年五代接力，圣家族大教堂于 2026 年高迪逝世百年以 172.5 米主塔登顶世界最高教堂——它不仅是一座以自然几何取代传统扶壁的石构奇迹，更是跨世纪工艺与数字建造共同完成的活态城市纪念碑 |
| Delivery Context | 混合阅读与演讲场景（既适合建筑文化讲座、策展导览现场投影，也作为可独立传阅、可编辑的中文建筑专著数字展册） |
| Artifact Afterlife | 作为长期留存的建筑设计研究案例、PPT Master 默认三阶段流程与原生图表/表格/动效示范专著，支持直接二次编辑与课堂/展馆导览 |
| Reading Mode | balanced |
| Content Strategy | 严格忠实于维基百科《Sagrada Família》词条与圣家堂 2026 百年官方站（sagradafamilia2026.org）一手公开事实与精确数据；以博物馆建筑专著的叙事弧线重组信息，不杜撰任何高度、日期、引语或技术细节 |
| Design Style | 博物馆建筑专著编辑风格（温暖加泰罗尼亚石灰岩羊皮纸底色、深炭墨主色、彩窗琥珀金与地中海钴蓝点缀、精选暗底摄影跨页，融合杂志网格排版与大尺幅实拍建筑摄影） |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction (per-slide semantic choreography + deterministic cross-slide Morph pairs) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-10 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 px |
| viewBox | `0 0 1280 720` |
| Margins | 48 px left/right, 44 px top/bottom |
| Content Area | 1184 × 632 px (x: 48–1232, y: 44–676) |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: narrative, showcase
- **Mode Behavior**: 以博物馆建筑专著的叙事弧线推进全篇（奠基与接力 → 反重力几何破题 → 石构森林与光影剧场 → 三立面神学矩阵与 18 座尖塔数据登峰 → 2026 工程加冕与城市博弈 → 百年本源回响），在关键视觉节点切换为高冲击力摄影展示节奏，以大尺幅实拍影像与核心数字主导情绪张力，辅以克制精炼的编辑性阐述。
- **Visual style**: custom
- **Visual Style References**: editorial, photo-editorial
- **Visual Style Behavior**: 以加泰罗尼亚石灰岩羊皮纸（#F6F2EA）为主画布，在封面、彩窗光影与终章采用深炭墨（#1A1816）暗底画廊跨页令建筑摄影充分发亮；版式以建筑图纸级细线（1 px 分割线）、非对称杂志分栏、衬线大标题配无衬线正文的清晰层级，以及克制的细框/底色区分信息权重，避免重复网页卡片网格与装饰性阴影；彩窗琥珀金、地中海钴蓝与受难陶土红仅用于结构索引、关键数字与立面/光影语义区分。
- **Theme**: 石构几何与自然光影的跨世纪博物馆建筑专著；跨页母题为「建筑高程标尺线（Architectural Datum Hairline）」——一条带细微刻度与年代/高程标注的琥珀金细轴线，在封面为垂直脊线、在编年史页转为水平时间基准、在几何与尖塔页化为空间标高线，承担视觉锚点与跨页连续性职责。
- **Tone**: 庄重、克制、富有雕塑质感与学术公信力，兼具巴塞罗那地中海阳光的温暖人文气息。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F6F2EA | 主画布底色：温暖加泰罗尼亚石灰岩羊皮纸，提供博物馆画册呼吸感 |
| Secondary background | #EDE6D8 | 浅洞石辅助底色：表格表头/交替行、图解底托、数据边栏面板 |
| Primary | #1A1816 | 深炭墨主色：主标题、关键线条，以及 P01/P05/P10 暗底摄影跨页画布 |
| Accent | #C87D28 | 彩窗琥珀金：核心数据高亮、2026 主塔强调、建筑基准标尺线与引文竖线 |
| Secondary accent | #28598A | 地中海钴蓝：诞辰东立面/晨光冷色系语义、悬链线张力/受压对比标识、图表对照色 |
| Tertiary accent | #B84A39 | 陶土玫瑰红：受难西立面/暮光暖色系语义、哥特飞扶壁外推力警示、百年庆典重点标记 |
| Body text | #1A1816 | 正文墨色（与 #F6F2EA 对比度 > 14:1，暗底上使用 #F6F2EA / #E5DDD0） |
| Secondary text | #5A534A | 石灰岩暖灰：副说明、图注、表格辅助列、坐标轴标签（与 #F6F2EA 对比度 > 6.5:1） |
| Divider | #D2C7B7 | 建筑制图细线：栏间分割线、页眉页脚基线、表格水平线 |
| Surface | #FAF7F2 | 亮羊皮纸浮面：图表绘图底托、重点注释框、摄影图版留白边 |
| Scrim | #141210 | 暗部摄影渐变遮罩：保障暗底实拍全幅摄影上的浅色文字高对比可读性 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 建筑专著衬线标题（高对比雕塑感） | SimSun | Cambria | serif |
| Body | 清晰现代无衬线正文（高屏显可读性） | Microsoft YaHei | Arial | sans-serif |
| Display | 封面主标题与纪念碑级数字（等高数字） | SimSun | Cambria | serif |
| KPI | 关键高程与年代大号数据（等高衬线数字） | SimSun | Cambria | serif |
| Subtitle | 编辑副标题与引文导语 | SimSun | Cambria | serif |

- **Role rationale**: `Display`、`KPI` 与 `Subtitle` 复用标题衬线栈 `SimSun, Cambria, serif`，确保封面标题、建筑标高数字（如 `172.5 m`、`144 年`）与导语在全套专著中呈现一致的博物馆刊物衬线气质，而 `Lead`、`Body`、`Annotation`、`Footnote` 继承无衬线体以保持小字号清晰度。
- **Title stack**: SimSun, Cambria, serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif
- **Display stack**: SimSun, Cambria, serif
- **KPI stack**: SimSun, Cambria, serif
- **Subtitle stack**: SimSun, Cambria, serif

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 64 |
| KPI | 50 |
| Title | 40 |
| Subtitle | 28 |
| Lead | 26 |
| Body | 22 |
| Annotation | 16 |
| Footnote | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 自上而下、由宏观摄影/数据主视觉引向左侧或右侧精炼编辑阐释，每页聚焦唯一核心视觉焦点（大尺幅实拍照片、矢量力学图解、原生对比表格或原生尖塔高度柱状图），避免多焦点竞争。
- **Composition tendency**: 交替运用全幅暗底摄影跨页（P01/P05/P10）、非对称 60:40 图文编辑分栏（P03/P04/P08/P09）、顶部视觉图版+底部原生矩阵（P06）及左主图表+右建筑批注（P07），以 1 px 建筑制图细线和慷慨留白组织版面。
- **Cross-page continuity**: 贯穿全篇的琥珀金建筑高程标尺线、左上角双语章节眉标（`01 / CHRONOLOGY` 等）、统一页码与图版编号（`FIG. 01`–`FIG. 07`），以及 5 组跨页平滑 Morph 连续对象。
- **Spacing posture**: variable by page rhythm（`anchor` 与 `breathing` 页保留 35%–50% 视觉静区，`dense` 页通过清晰栏沟与细线维持高信息密度而不拥挤）。
- **Spacing anchors**: page margin 48 px, block gap 24 px, column gutter 32 px, corner radius 4 px, body leading 34 px

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/building-church | 建筑本体、宗座圣殿祝圣、教堂高度对比标示 |
| tabler-outline/compass | 朝向定位（东/西/南立面）、建筑测绘与空间轴线 |
| tabler-outline/ruler-measure | 尺度标高、172.5 m 主塔与拱顶高度测度 |
| tabler-outline/columns | 分叉树柱、螺旋柱几何与结构承重系统 |
| tabler-outline/geometry | 双曲面、抛物面与悬链线数学原理 |
| tabler-outline/trees | 仿生石构森林、自然法则与生命之树意象 |
| tabler-outline/sun | 东西立面昼夜采光与太阳方位叙事 |
| tabler-outline/palette | 彩绘玻璃色谱与冷暖光影系统 |
| tabler-outline/star | 圣母玛利亚塔 7 m 十二角星与尖塔加冕 |
| tabler-outline/mountain | 蒙特惠奇山 177.7 m 自然高度对照 |
| tabler-outline/cpu | CAD/CNC 数控铣石、参数化设计与现代预应力工程 |
| tabler-outline/calendar | 1882–2026 百年编年史与四幕庆典时间节点 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P06 | table | comparison_matrix | 对比诞辰、受难、荣耀三大立面的方位光影、建造年代、雕塑风格、建筑符号与当前进展 |
| P07 | chart | column_chart | 对比圣家堂 18 座象征尖塔分级高度与乌尔姆大教堂（161.5 m）及蒙特惠奇山（177.7 m）标高 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| exterior_basilica.jpg | 1920x1280 | 3:2 | 封面与终章全貌：展现圣家族大教堂标志性外部轮廓与高耸尖塔群，奠定博物馆建筑专著的宏大尺度感 | Photo | 全幅暗部渐变遮罩承载左侧衬线主标题，右侧完整保留尖塔天际线（P2-01 + M2-01） | adaptive | web | Sourced | Exterior panoramic architectural photograph of Sagrada Familia basilica in Barcelona showing multiple towering spires against clear sky, crisp architectural detail, quiet sky space on left for editorial title overlay | none | hero_page |
| hanging_chain_model.jpg | 1920x1278 | 3:2 | 悬链线力学实证：展示高迪工作室著名的倒置悬链线绳索负重物理模型，印证从重力模型到建筑拱形的转化 | Photo | 右侧博物馆图版裁切配细线编号与简注，与左侧矢量力学图解形成实证对照（P1-02） | adaptive | web | Sourced | Antoni Gaudi hanging chain funicular structural model of Sagrada Familia or Colonia Guell made of strings and weights in museum display, clear geometric curves, clean background | none | local |
| interior_forest_vaults.jpg | 1555x889 | 16:9 | 石构森林核心意象：呈现中殿高耸分叉石柱、双曲面拱顶与天窗花饰，展现 45–75 m 仿生室内空间 | Photo | 左侧大尺幅出血图版占据视觉重心，右侧留白排布三段拱顶标高与柱面演化解析（P1-01） | adaptive | web | Sourced | Interior architectural photograph of Sagrada Familia Barcelona looking up at branching tree-like stone columns and hyperboloid vaulted ceiling with natural daylight, dramatic vertical symmetry, sharp architectural detail | none | hero_page |
| stained_glass_light.jpg | 1920x1281 | 3:2 | 彩窗光影剧场：展示阳光穿过彩绘玻璃洒落在石柱上的蓝绿与红橙渐变光斑，诠释“以光为材”的空间情绪 | Photo | 深炭底全幅光影跨页，左下微弱暗渐变托举标题与色谱图例，保留彩光绚丽主体（P2-01 + M2-01） | adaptive | web | Sourced | Interior photograph of Sagrada Familia stained glass windows casting vivid rainbow blue green orange red light across stone columns, high contrast luminous atmosphere, crisp focus | none | hero_page |
| nativity_facade.jpg | 1920x1280 | 3:2 | 诞辰立面实证：呈现东侧诞辰立面繁复丰饶的自然主义石雕与生命气息，与受难立面形成直觉视觉反差 | Photo | 顶部并置图版左翼，配细线图注，下方衔接三立面原生对比矩阵（P3-02） | adaptive | web | Sourced | Sagrada Familia Nativity Facade Barcelona intricate ornate naturalistic stone carvings and portals in daylight, detailed architectural photography | none | local |
| passion_facade.jpg | 1920x1280 | 3:2 | 受难立面实证：呈现西侧受难立面裸露冷峻的骨架状斜柱与苏比拉克斯棱角雕塑，突出强烈明暗对比 | Photo | 顶部并置图版右翼，与诞辰立面形成东西日出/日落对照（P3-02） | adaptive | web | Sourced | Sagrada Familia Passion Facade Barcelona stark angular stone columns and Josep Maria Subirachs geometric sculptures in strong sunlight and shadow, architectural detail | none | local |
| tower_spires_detail.jpg | 1505x1920 | 3:4 | 2026 中央塔群与顶冠细部：呈现圣母玛利亚星辰塔 7 m 十二角星与蓝白碎瓷双曲顶冠工程实貌 | Photo | 左侧精装竖向图版展示现代石塔纹理与高空尖顶，右侧配三项现代工程突破解析（P1-01） | adaptive | web | Sourced | Sagrada Familia Barcelona central towers spire top close-up showing Tower of Jesus Christ cross or Virgin Mary illuminated twelve-pointed star and stone masonry, clear blue sky, sharp architectural detail | none | hero_page |

## IX. Content Outline

### Part 1: 百年序曲与重力算法

#### Slide 01 - 封面：圣家族大教堂 1882–2026

- **Audience move**: 读者从“巴塞罗那著名未完工景点”的日常印象 → 进入“2026 高迪百年与 172.5 米世界最高教堂”的建筑专著视野
- **Relationships**: 主视觉尖塔群与百年坐标构成总领框架，核心标题与时间刻度标示 144 年历史跨度（membership: 封面主标题 + 副标题 + 1882–2026 基准标尺 + 建筑摄影主体）
- **Composition**: 深炭墨暗底全幅出血摄影跨页；右侧完整呈现圣家堂尖塔天际线，左侧覆盖柔和深炭渐变遮罩，承载琥珀金垂直标尺线、双语眉标、大号衬线主标题、副标题及巴塞罗那地理坐标与来源题记
- **Cover impact**: 绑定钩子——「1882–2026：历经 144 年，172.5 米耶稣基督主塔在高迪逝世百年登顶世界最高教堂」；建议构图——左文右景暗底画册封面
- **Title**: 圣家族大教堂 1882–2026
- **Core message**: 历经 144 年建造，圣家族大教堂在 2026 年高迪逝世百年迎来 172.5 米主塔封顶，成为世界最高教堂
- **Content**:
  - 眉标：`ARCHITECTURAL MONOGRAPH · BARCELONA, 41°24′13″N 2°10′28″E`
  - 主标题：`圣家族大教堂 1882–2026`
  - 副标题：`高迪百年与 172.5 米主塔的石构奇迹`
  - 建筑基准标尺信息：`1882 奠基 · 1926 高迪逝世 · 2026.02.20 主塔 172.5 m 封顶 · 2026.06.10 百年祝圣`
  - 底部编目注：`依据 Wikipedia《Sagrada Família》与圣家堂 2026 百年官方档案编撰`
- **Images**: `exterior_basilica.jpg`（全幅出血背景，左暗渐变确保浅色文字高对比）
- **Motion suggestion**: 垂直琥珀金基准标尺组（`datum-rail`）作为跨页 Morph 源头延续至 P02；主标题与副标题依次庄重淡入

#### Slide 02 - 144 年接力：五代建筑师的世纪工程

- **Audience move**: 读者建立清晰的时间坐标，理解为何一座教堂会跨越 144 年、经历战火焚毁与技术革新而始终忠于高迪蓝图
- **Relationships**: 6 个历史里程碑按严格时间顺序演进（order: 1882 奠基 → 1883 高迪接任 → 1925–1926 首塔竣工与高迪逝世 → 1936–1940 内战损毁与重建 → 2010 中殿封顶与祝圣 → 2025–2026 登顶世界最高与百年祝圣），底部 3 项核心量化尺度与时间轴构成总分映照（membership）
- **Composition**: 羊皮纸浅底编辑跨页；上方为醒目标题与导语，中段展开横贯全页的琥珀金建筑基准时间轴（6 枚错落上下排布的历史刻度与精炼事实，配 Office 方向箭头强化时间推进），底部以细线隔出三列核心体量指标（90×60 m 平面 / 9,000 人容量 / 500 万年访客）
- **Title**: 144 年接力：从 1882 年奠基到 2026 年百年封顶
- **Core message**: 靠民间捐款与门票自筹，五代建筑师跨越 1936 年战火焚毁，终在高迪逝世百年令主塔落成
- **Content**:
  - `1882.03.19` 奠基：书商博卡贝拉发起，建筑师维拉尔动工修建传统新哥特式地下圣坛
  - `1883–1884` 改弦：维拉尔辞任，31 岁的高迪接任总建筑师并彻底重构自然几何蓝图
  - `1925–1926` 遗愿：1925.11.30 圣巴拿巴塔竣工（高迪生前唯一见证完工之塔）；1926 年逝世时全工程完成不足四分之一
  - `1936–1940` 浴火：西班牙内战期间工作室遭焚毁；1940 年起金塔纳等后继建筑师凭残片与照片复原接力
  - `2010.11.07` 祝圣：中殿拱顶合龙并安装管风琴，教宗本笃十六世主持祝圣大典，正式获封宗座圣殿
  - `2025–2026` 登顶：2025.10.30 以 162.91 m 超越乌尔姆大教堂；2026.02.20 耶稣塔 172.5 m 封顶；2026.06.10 教宗良十四世主持百年祝圣
  - 建筑体量底栏：平面 `90 m × 60 m`（中殿宽 45 m）· 容纳 `9,000` 人 · 2025 年访客 `500 万`（门票与私募自筹，无政府拨款）
- **Motion suggestion**: 顶部水平基准标尺承接 P01 `datum-rail` 完成跨页 Morph；六个历史里程碑按年代由左至右依次显现，底部体量栏最后落位

#### Slide 03 - 反重力悬链线：摆脱飞扶壁的重力算法

- **Audience move**: 读者看懂圣家堂并非“奇形怪状的装饰”，而是以倒置悬链线和直纹曲面实现的纯粹结构力学革命
- **Relationships**: 传统哥特拱券与高迪倒置悬链线形成核心机制对照（contrast: 传统哥特半圆/尖拱产生水平外推力需外部飞扶壁支撑 vs. 倒置悬链线沿斜柱纯受压自稳），绳链模型实拍图与三大直纹几何法则构成实证映射（link）
- **Composition**: 左右 58:42 非对称建筑力学分析页；左侧以精细矢量工程图解对比「传统哥特式（外推力 + 飞扶壁）」与「高迪重力算法（悬链线纯受拉 → 倒置纯受压斜柱）」，辅以 Office 箭头标示力流转化；右侧上方嵌入博物馆悬链线物理模型实拍图 `hanging_chain_model.jpg`，下方浓缩三大核心几何要素卡片（悬链线 / 双曲面 / 螺旋柱）
- **Title**: 反重力悬链线：让石头摆脱飞扶壁的重力算法
- **Core message**: 高迪用倒置绳链与铅袋做“模拟参数化计算”，将拱券荷载化为纯压力导入倾斜石柱，彻底抛弃哥特式飞扶壁
- **Content**:
  - 力学对照（左侧矢量图解）：
    - 传统哥特体系：尖拱产生侧向水平推力 → 必须依靠沉重的外置飞扶壁与扶壁墩抵消
    - 高迪悬链体系：在科洛尼亚·古埃尔 1:10 悬链模型中悬挂铅丸沙袋，绳索在重力下呈「纯受拉」自然曲线 → 镜像倒置 180° 即得「纯受压」石构拱形，荷载顺斜柱直抵地基，建筑内外几无直角与直线
  - 三大直纹曲面（Ruled Surfaces，可由直线扫掠生成，极大简化石材放样与声学采光）：
    - 双曲面（Hyperboloids）：用于拱顶采光口、窗洞与圣巴拿巴等尖塔顶冠，兼具采光与结构刚度
    - 双曲抛物面（Paraboloids）：衔接相邻拱顶与立面过渡曲面，分散荷载
    - 螺旋面（Helicoids）：赋予倾斜石柱旋转过渡截面与窄螺梯结构
  - 几何锚点徽章：`悬链纯压 · 直纹曲面 · 零飞扶壁`
- **Images**: `hanging_chain_model.jpg`（右侧图版，配细线图注 FIG. 02）
- **Motion suggestion**: 力学对照图解先显传统哥特、再以转化箭头揭示倒置悬链线；右侧实拍模型与几何徽章（`geometry-anchor-card`）相继浮现，且徽章作为 Morph 源头延续至 P04

#### Slide 04 - 石构森林：7.5 米柱网与递增穹顶

- **Audience move**: 读者直观感受到结构力学如何化为令人屏息的室内仿生森林，记住 30 m → 45 m → 60 m → 75 m 的空间递升规律
- **Relationships**: 室内实景视觉锚点与右侧四级拱顶递升序列（order: 侧廊 30 m → 中殿 45 m → 交叉口 60 m → 后殿 75 m）及石柱截面自下而上倍增演化（order: 4 边 → 8 边 → 16 边 → 圆形）构成空间解剖关系（parent/order）
- **Composition**: 照片主导的呼吸感跨页（Photo-Editorial）；左侧 54% 垂直大尺幅出血图版呈现 `interior_forest_vaults.jpg` 仰拍石柱树冠与双曲拱顶；右侧 42% 以极简杂志边栏呈现四级渐高拱顶标高剖面条、螺旋石柱正反双旋截面演化图示及 7.5 m 柱网/1,492 管风琴注释
- **Title**: 石构森林：从方形基座旋转生长为 75 米穹顶
- **Core message**: 仿生分叉斜柱在 7.5 米柱网上向上分枝承托递增拱顶，令访客自正门一眼望尽 45 至 75 米的层叠天幕
- **Content**:
  - 空间递增秩序（拉丁十字五廊平面，7.5 m 模数柱网）：
    - 侧廊拱顶：`30 m`（98 ft）
    - 中殿主拱：`45 m`（148 ft，2000 年完工）
    - 交叉口穹顶：`60 m`（200 ft，四根斑岩巨柱承托巨型双曲面）
    - 后殿穹顶：`75 m`（246 ft，地面留空可俯瞰地下圣坛）
  - 螺旋柱演化法则：顺时针与逆时针两根螺旋柱三维相交——基座由 `4 边形` 向上渐变为 `8 边形`、`16 边形`，最终汇为 `圆形` 树干并分杈托顶
  - 声学与管风琴：2010 年后殿安装 1,492 根音管管风琴，全殿完工后多组联动将达约 8,000 根音管
  - 空间方位徽章：`东 ↗ 诞辰晨光 · 西 ↙ 受难暮光`
- **Images**: `interior_forest_vaults.jpg`（左侧主图版 FIG. 03）
- **Motion suggestion**: 承接 P03 `geometry-anchor-card` 完成 Morph；实景摄影率先显现，随后右侧四级标高阶梯与柱面演化依次展开；方位徽章（`interior-axis-pill`）作为 Morph 源头衔接 P05

### Part 2: 光影色谱与立面神学

#### Slide 05 - 以光为材：从晨蓝到暮红的昼夜色彩剧场

- **Audience move**: 读者理解圣家堂彩窗并非随机炫彩，而是严格跟随巴塞罗那日照轨迹设计的昼夜神学光影剧场
- **Relationships**: 东侧晨光冷色调、顶部透明采光带、西侧暮光暖色调按太阳自东向西运行顺序形成三段色谱对照（order + contrast）
- **Composition**: 深炭墨暗底画廊呼吸跨页；`stained_glass_light.jpg` 全幅铺展展现石柱上流动的彩光，左下及底部覆柔和暗渐变遮罩，左侧排列简练衬线大标题与高迪光影阐释，右侧/底部以三组实体色谱色块（蓝绿晨光 / 透明天光 / 红橙暮光）锚定胡安·维拉-格劳（Joan Vila-Grau）自 1999 年主持的彩窗逻辑
- **Title**: 以光为材：从晨蓝到暮红的昼夜色彩剧场
- **Core message**: 胡安·维拉-格劳依高迪光照构想，以东冷西暖、下浓上透的彩窗谱系，让太阳成为每日改写室内氛围的建筑师
- **Content**:
  - 方位徽章（承接 P04 Morph）：`东 ↗ 诞辰晨光 · 西 ↙ 受难暮光`
  - 东侧·诞辰立面（晨光）：以`钴蓝与翠绿`为主调，承接巴塞罗那清晨朝阳，象征基督诞生与万物复苏的静谧生机
  - 顶部·高窗与拱顶眼（天光）：保留`无色透明玻璃`，使最大照度直射 45–75 m 高空双曲拱顶，凸显石雕肌理
  - 西侧·受难立面（暮光）：以`炽红、琥珀与暖橙`为主调，映照地中海落日余晖，烘托牺牲、受难与重生的戏剧张力
  - 创作注记：加泰罗尼亚玻璃艺术大师胡安·维拉-格劳（Joan Vila-Grau）自 1999 年起主持抽象铅条彩窗制作
- **Images**: `stained_glass_light.jpg`（全幅暗底主视觉 FIG. 04）
- **Motion suggestion**: 方位徽章承接 P04 `interior-axis-pill` 实现跨页 Morph；三段色谱条带按日照由东向西顺序点亮

#### Slide 06 - 三座立面的神学对话：诞辰、受难与荣耀

- **Audience move**: 读者通过实拍对照与结构化矩阵，一眼分辨圣家堂三大立面的方位、年代、雕塑语言与神学叙事
- **Relationships**: 诞辰、受难、荣耀三座立面在 5 项建筑与神学维度上构成严格行列交叉比较（contrast + membership，细胞网格表格模型）
- **Composition**: 上图下表编辑专著格局；顶部左侧与中部并置 `nativity_facade.jpg`（东·繁复有机）与 `passion_facade.jpg`（西·冷峻骨感）双联图版，右侧以建筑细线示意图卡交代建造中的荣耀南立面（及 2008 年苏比拉克斯青铜主祷文大门“A…G”铭文）；下方完整呈现原生 PowerPoint 语义对比表格
- **Title**: 三座立面的神学对话：诞辰、受难与荣耀
- **Core message**: 三座立面分别面向日出、日落与正午烈阳，以截然不同的雕塑语汇共同构成基督生平的立体石雕圣经
- **Content**:
  - 顶部双联摄影对照：诞辰立面（1893–1936，世界遗产）vs. 受难立面（1954–1976 塔楼，1987 起苏比拉克斯雕塑）+ 荣耀立面（2002 动工，2008 青铜门）
  - 原生对比矩阵（表头：维度 | 诞辰立面 Nativity | 受难立面 Passion | 荣耀立面 Glory）：
    - 朝向与日照：东北向·迎晨光（象征诞生）| 西向·迎落日（象征牺牲）| 南向·承正午烈阳（主入口）
    - 建造年代：1893–1936（高迪亲自主持）| 1954 动工，1976 塔成，1987 起雕塑 | 2002 动工，尚在建造（预计 2030s）
    - 雕塑家与风格：高迪自然主义；外尾悦郎复原塑像，繁复有机 | 约瑟夫·玛丽亚·苏比拉克斯；极简冷峻、强烈明暗 | 依 1936 毁损残模重构；苏比拉克斯 50 语种青铜门
    - 标志建筑符号：信望爱三门、生命之树柏树、海陆龟与变色龙 | 6 根斜柱如紧绷筋骨、18 根骨柱山花、和为 33 的 4×4 幻方 | 7 根圣灵恩赐柱、七宗罪与七美德、主祷文门把「A·G」
    - 遗产与现况：2005 列入 UNESCO 世界遗产（含地下圣坛）| 4 座使徒塔全数开放登临，S 形三层苦路叙事 | 建筑最大立面，57 m 大台阶规划仍处城市协商中
- **Visualization**: `p06-facades-table`（`table/comparison_matrix`）
- **Native-ready**: `p06-facades-table=yes`
- **Images**: `nativity_facade.jpg`（FIG. 05）, `passion_facade.jpg`（FIG. 06）
- **Motion suggestion**: 顶部双联实拍图版先确立强烈风格反差，随后下方原生对比矩阵整体稳重浮现

### Part 3: 18 座尖塔与 2026 百年加冕

#### Slide 07 - 18 座尖塔的礼赞：172.5 米与蒙特惠奇山的约定

- **Audience move**: 读者通过精确高度柱状图建立空间尺度感，震撼于 172.5 m 超越乌尔姆大教堂的历史瞬间，并记住高迪“人造不越自然”的谦卑哲学
- **Relationships**: 圣家堂五级尖塔群与乌尔姆大教堂、蒙特惠奇山在单一高程纵轴上形成定量排序与标杆对照（order + contrast，数值驱动柱状图）
- **Composition**: 左图右注 64:36 建筑数据专页；左侧放置原生 PowerPoint 柱状图（含高程网格、177.7 m 自然山峰参照基准与 172.5 m 琥珀金焦点柱），右侧以三层编辑批注与醒目 `172.5 m` 英雄指标徽章拆解 18 座尖塔的礼仪等级（12 使徒 + 4 福音书作者 + 1 圣母 + 1 耶稣）及 14/18 竣工现状
- **Title**: 18 座尖塔的礼赞：172.5 米与自然山峰的谦卑约定
- **Core message**: 2026 年耶稣基督主塔达 172.5 米，领先原纪录乌尔姆大教堂 11 米，却刻意低于巴塞罗那蒙特惠奇山（177.7 米）
- **Content**:
  - 柱状图精确高程（单位：m，严格依据官方与维基档案）：
    - 诞辰使徒塔（4 座，约 107 m）
    - 受难使徒塔（4 座，约 112 m）
    - 荣耀使徒塔（4 座，规划约 120 m）
    - 四福音书作者塔（4 座，135 m，2023 完工）
    - 圣母玛利亚塔（1 座，138 m，2021.12 完工，顶冠 7 m 十二角星）
    - 乌尔姆大教堂（161.5 m，原世界最高教堂纪录）
    - 耶稣基督主塔（1 座，172.5 m，2026.02.20 封顶，现世界最高）
    - 蒙特惠奇山（177.7 m，巴塞罗那自然山峰高度基准）
  - 右侧英雄批注：
    - 英雄指标徽章（`jesus-tower-callout`）：`172.5 m` · 世界最高教堂（领先乌尔姆 `+11.0 m`）
    - 完工进度：截至 2026 年 `14 / 18` 座尖塔已建成（仅余荣耀立面 4 座使徒塔）
    - 谦卑哲学：高迪坚信「人之造物不应超越上帝之造物」，故主塔顶冠刻意止步于蒙特惠奇山海拔之下
- **Visualization**: `p07-towers-chart`（`chart/column_chart`）
- **Native-ready**: `p07-towers-chart=yes`
- **Motion suggestion**: 原生柱状图先展现高度秩序，右侧批注与 `jesus-tower-callout` 徽章随后跟进；`jesus-tower-callout`（非原生图表）作为 Morph 源头延续至 P08

#### Slide 08 - 2026 百年加冕：耶稣主塔的现代工程飞跃

- **Audience move**: 读者看到 19 世纪手绘构想如何借助 21 世纪数字参数化、CNC 铣削与后张拉预应力石材真正落地
- **Relationships**: 三项现代建造技术突破围绕 2026 主塔封顶目标并列协同（membership + link: 参数化复原 + CNC 预制 + 后张拉预应力石材板 + 跨国石源与自筹机制）
- **Composition**: 呼吸感非对称图文专页；左侧 46% 精装竖向图版展示 `tower_spires_detail.jpg` 现代石构尖塔与玻璃十字/星冠细部，左上叠放自 P07 Morph 而来的 `172.5 m` 标高徽章；右侧 50% 以三条建筑制图细线划分三大工程支柱，辅以 `tabler-outline` 线性图标与 Office 流程箭头标示「工厂预制 → 现场吊装」的效率跃升
- **Title**: 2026 百年加冕：让高迪蓝图落地的现代石构工程
- **Core message**: 后张拉预应力石材、CAD/CNC 数控加工与跨国石材供应，使百年石构施工步入现代工业精度时代
- **Content**:
  - 承接 P07 徽章（`jesus-tower-callout`）：`172.5 m` · `2026.02.20` 玻璃陶瓷巨型十字架加冕，`2028` 年完成塔内空间
  - 工程支柱 01 · 后张拉预应力石材（Post-tensioned Stone）：先在工场预组装石材板块并施加预应力钢索，再整体高空吊装拼合，大幅提升中央塔群抗风抗震性能与施工速度
  - 工程支柱 02 · 参数化复原与 CNC 数控铣石：1980 年代起引入计算机，首席建筑师乔迪·法乌利（Jordi Faulí）与新西兰研究者马克·伯里（Mark Burry）以参数化模型复原残片，以金刚石 CNC 机床取代纯手工凿石
  - 工程支柱 03 · 跨海石源与财务自律：因蒙特惠奇原采石场深层石质趋脆，2018 年起自英国兰开夏 Withnell 采石场引进优质砂岩；年度约 €2,500 万施工预算全靠访客门票与私人捐赠支撑
- **Images**: `tower_spires_detail.jpg`（左侧主图版 FIG. 07）
- **Motion suggestion**: `jesus-tower-callout` 承接 P07 实现跨页 Morph；左侧石塔摄影稳定铺开，右侧三项工程支柱由上至下依次显现

### Part 4: 百年庆典与永恒回响

#### Slide 09 - 百年庆典与城市博弈：神圣几何融入活态巴塞罗那

- **Audience move**: 读者跳出纯建筑美学视角，全面了解 2025–2026 官方四幕百年庆典与圣家堂和当代巴塞罗那市民之间的真实城市协商
- **Relationships**: 左侧四幕百年庆典（order: Momentum 1 → 2 → 3 → 4）与右侧三项城市治理议题（membership: 建筑许可 / 高铁隧道 / 荣耀台阶搬迁争议）构成「庆典礼赞 vs. 城市现实」的双重视角对照（contrast）
- **Composition**: 60:40 双栏博物馆年鉴版式；左栏以四个精细编号时间卡片完整呈现圣家堂官方 2026 四幕庆典（sagradafamilia2026.org）；右栏以浅洞石 `#EDE6D8` 专栏剖析三大城市公共议题（136 年后补办许可、AVE 高铁减震隧道、荣耀立面 57 m 台阶与 3,000 户住宅争议），右下置放 `1926–2026 高迪百年` 印章徽记
- **Title**: 百年庆典与城市博弈：圣殿如何融入当代巴塞罗那
- **Core message**: 2026 既是全民共享的高迪百年礼赞，也是百年遗产在地铁高铁、市政许可与居民权益间寻求平衡的现代考题
- **Content**:
  - 左栏 · 2025–2026 高迪百年四幕庆典（官方总览）：
    - `Momentum 1 · 2025.10–12`｜圣巴拿巴塔竣工百年：纪念高迪生前唯一见证完工的尖塔（1925.11.30）与特展
    - `Momentum 2 · 2026.01–04`｜集体劳作之礼赞：纪念 1882.03.19 奠基 144 周年，圣若瑟弥撒与奥尔费奥合唱团音乐会
    - `Momentum 3 · 2026.05–07`｜耶稣主塔加冕高潮：2026.06.10 高迪逝世百年当天，教宗良十四世主持大弥撒并祝圣 172.5 m 主塔
    - `Momentum 4 · 2026.09–12`｜回归本源闭幕季：「共享之梦的力量」展览与 12.23 蒙特塞拉特童声合唱团收官音乐会
  - 右栏 · 百年遗产的现代城市治理：
    - `€3,600 万` 历史补证：历经 136 年无证施工后，2018 年达成协议并于 2019.06.07 获颁市政许可，资金反哺地铁交通改善
    - `4 米` 高铁减震工程：2013 年通车的 AVE 高铁隧道紧邻地下穿过，采用双层弹性减振道床护航圣殿稳定
    - `57 m` 荣耀台阶争议：依 1976 年城市总规，荣耀立面跨街台阶或涉马略卡街两个街区约 3,000 户搬迁，目前基金会、市政府与居民协会仍在持续协商
  - 百年印章徽记（`centenary-seal`）：`1926 — 2026 · ANY GAUDÍ`
- **Motion suggestion**: 四幕庆典按时间序轻快展开，右侧城市治理专栏作为冷静对照跟进；`centenary-seal` 印章作为 Morph 源头延续至 P10

#### Slide 10 - 终章：独创性，就是回归本源

- **Audience move**: 读者在庄重安静的暗底收束中沉淀全篇，带走高迪留给现代建筑与创造者的三条永恒启示
- **Relationships**: 两条历史原声引语与三条跨世纪建筑遗产原则形成由感悟到方法论的收束（parent + membership）
- **Composition**: 深炭墨 `#1A1816` 暗底博物馆终章跨页；左侧 56% 为克制留白的编辑宣言区，顶部承接 P09 Morph 而来的 `1926 — 2026` 百年印章，中段呈现高迪与路易斯·沙利文原声引语及三条浓缩建筑启示，底部列出权威文献出处；右侧 40% 呼应封面以竖向建筑裁切呈现 `exterior_basilica.jpg` 晚霞轮廓，完成首尾闭环
- **Closing impact**: 绑定结语——「“独创性，就是回归本源。”——圣家堂用 144 年证明：向自然求取算法、以跨代接力超越个体生命、让纪念碑与城市共生长，才是建筑穿越时间的真正秘密」；建议构图——左文右景暗底专著封底
- **Title**: 独创性，就是回归本源
- **Core message**: 从 1882 年第一块奠基石到 2026 年 172.5 米主塔封顶，圣家族大教堂以自然为师、以时间作凿，写就人类建筑史最漫长的集体交响
- **Content**:
  - 百年印章（承接 P09 Morph）：`1926 — 2026 · ANY GAUDÍ · CENTENARY`
  - 经典原声引语：
    - `「我的委托人并不着急。」` — 安东尼·高迪（回应漫长工期）
    - `「它是凝固在石头中的精神！」` — 路易斯·沙利文（美国现代建筑先驱）
  - 三条永恒启示：
    - `01 向自然求取结构` — 不以装饰摹仿自然，而以悬链线、双曲面与分叉树柱将重力法则直接写成空间
    - `02 以开放蓝图跨越世纪` — 留存几何逻辑而非僵硬图纸，使五代工匠与当代 CNC 参数化得以接力续写
    - `03 在永恒与当下间共生` — 172.5 米主塔虽已加冕，荣耀立面与城市对话仍将继续，成就一座永不止步的活态圣殿
  - 专著文献注记：`主要资料来源：Wikipedia — Sagrada Família (en.wikipedia.org/wiki/Sagrada_Família) · 官方百年纪念站 (sagradafamilia2026.org)`
- **Images**: `exterior_basilica.jpg`（右侧呼应封面的竖向建筑裁切图版，首尾闭环）
- **Motion suggestion**: `centenary-seal` 承接 P09 完成跨页 Morph；主标题与经典引语缓速浮现，三条启示依次落位，右侧建筑光影静静托底

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 严格依据每页最终定稿 SVG 中的事实、数据、立面特征、图解与图表撰写自然流畅的中文演讲词；以博物馆策展导览兼建筑评论家口吻衔接全篇 10 页，不朗读视觉排版说明或图片来源许可信息
- **Total duration**: 8–10 minutes
- **Notes style**: editorial-narrative（兼具建筑学术厚度与现场导览画面感，节奏舒展，每页约 160–220 字）
- **Presentation purpose**: 以博物馆建筑专著的叙事深度与视觉张力，完整呈现圣家族大教堂自 1882 年奠基至 2026 年耶稣基督主塔 172.5 米封顶的 144 年演进历程，剖析其反重力几何原理、立面神学对话、18 座尖塔尺度与当代城市遗产
