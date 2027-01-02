<!-- ppt-master-schema: design-spec/v1 -->
# 342_neon_swiss_grid_systems_20270102 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 342_neon_swiss_grid_systems_20270102 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | 设计专业师生、平面与数字产品设计师以及关注现代视觉方法论的公开课听众 |
| Communication Intent | 系统讲授瑞士国际主义网格系统的历史脉络、八项核心原则、八位先驱与穆勒-布罗克曼贡献、三大无衬线字体、四种基本网格与 16px 数学推导、留白结构哲学、1960s 全球输出及数字时代延续 |
| Desired Audience Outcome | 理解网格并非创意枷锁而是通用视觉语法，掌握以统一基本单位推导版面参数的理性方法，并能在印刷与屏幕设计中自觉运用 |
| Core Message / Ask / Action | 网格不是限制，而是自由的语法——先建立数学系统，再按系统落子 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user requirement |
| Custom Animations | disabled — transition-only |
| Narration Audio | disabled — default |
| Required Coverage | 1981 穆勒-布罗克曼开篇名言与 1896–1957 历史源流；八条瑞士原则、八位先驱 1957 同世共振与 JMB 七节点生平；Akzidenz-Grotesk / Helvetica / Univers 字体谱系、四种网格与 16px Base Unit 推导；留白即结构、1960s 四条全球输出路径及 2008–2020s 数字延续与六大品牌 DNA |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: instructional
- **Visual style**: swiss-minimal

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAFAFA | Crisp archival off-white Swiss paper ground matching provided grid photography |
| Secondary background | #F0EFEA | Quiet warm gallery stone tint for subtle structural bays and table headers |
| Primary | #111111 | Swiss printer's carbon black for monumental headlines, structural rules, and dark poster pivots |
| Accent | #D91E18 | Authentic Swiss vermilion focal punctuation for active 1957 baseline, key numerals, Zurich origin, and focal blocks |
| Secondary accent | #565B63 | Single restrained architectural slate neutral for secondary structural dimensions and non-focal geography |
| Body text | #1A1A1A | Deep carbon ink for primary Simplified Chinese and Latin copy |
| Secondary text | #555555 | Neutral architectural graphite for captions, coordinates, and metadata |
| Divider | #D4D3CE | Crisp hairline drafting grid rules and column boundaries |

## IV. Typography System (Reference)

- **Title stack**: 'Inter', 'Noto Sans SC'
- **Body stack**: 'Inter', 'Noto Sans SC'
- **Mono stack**: 'IBM Plex Mono', 'Noto Sans SC Medium'

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 72 |
| Title | 36 |
| Subtitle | 22 |
| Body | 18 |
| Annotation | 14 |

## V. Layout Principles

- **Layout (binding)**: Snap every typographic column, hairline drafting rule, diagram frame, and table column to an explicit 16px Base Unit Swiss grid (64px side margins, 1152px active width subdividing into 4×264px with 32px gutters, 3×368px with 24px gutters, or 2×560px with 32px gutter) with strict flush-left alignment and intentional negative space.

### Spatial Rhythm Notes (Reference)
- Preserve full-bleed orthogonal purity on the three provided Swiss grid photographs (`cover_bg.jpg`, `negative_space.jpg`, `closing_grid.jpg`) without decorative curved or slanted masks.
- Use carbon-black `#111111` structural surfaces purposefully on Slide 02 (1981 quote pivot) and Slide 06 left poster half (Musica Viva geometric homage adopting `B527` circular-medallion split geometry) to build exhibition-grade light/dark cadence.
- Avoid generic rounded boxes, drop shadows, or multi-hue color coding; let exposed hairlines, typographic scale contrast, and vermilion focal punctuation carry hierarchy.

## VI. Icon Usage Specification (Reference)

- **Primary bundled library**: none

| Icon Path | Meaning |
| --- | --- |
| simple-icons/ibm | IBM corporate identity & Josef Müller-Brockmann advisory legacy |
| simple-icons/lufthansa | Lufthansa Ulm-school visual identity by Otl Aicher |
| simple-icons/apple | Apple minimalist grid & Human Interface Guidelines |
| simple-icons/google | Google 8dp grid & Material Design system |
| simple-icons/spotify | Spotify typographic editorial grid system |
| simple-icons/airbnb | Airbnb Design Language System (DLS) |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 05 | chart | chart/gantt_chart | Lifespan bars (1890–2020) of 8 Swiss pioneers intersecting the 1957 golden convergence axis |
| Slide 09 | table | table/record_table | 16px Base Unit mathematical parameter derivation table (native PowerPoint table) |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_bg.jpg | Exposed 10x6 black orthogonal grid on white paper with single Swiss vermilion circle at upper-right | no-crop | user | Existing |
| negative_space.jpg | Pure off-white field with single upper-left vermilion circle and lower-right thin black horizontal rule | no-crop | user | Existing |
| closing_grid.jpg | Fine architectural coordinate graph paper with vermilion dot constellation across the right half | no-crop | user | Existing |

## IX. Content Outline

### Part 1: 序幕与思想原点

#### Slide 01 - 网格系统：The Grid as a Way of Seeing

- **Audience move**: 从日常对网格的刻板印象切入，建立对百年瑞士理性视觉方法论的敬畏与好奇
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: 全出血真实黑白数学网格底图与右上角唯一瑞士红圆，主标题精准贴合实拍网格纵线，开场即以画面证明“网格即观看方式”
- **Composition**: Headerless full-bleed Swiss poster using `cover_bg.jpg` uncropped; leave the upper-right vermilion circle completely clear inside its grid cell, anchor monumental flush-left Chinese display title and tracked English subtitle along the photograph's exposed vertical grid axis on the left, with quiet lecture metadata and a vermilion structural anchor bar at bottom-left.
- **Title**: 网格系统
- **Core message**: 将网格视为一种观看与组织世界的方式——从 1896 年商业无衬线起点到当代数字设计系统的百年理性脉络
- **Images (binding)**: `cover_bg.jpg`
- **Motion suggestion**: Morph seed for the vermilion structural anchor bar entering Slide 02
- **Content**:
  - 主标题：网格系统；副标题：THE GRID AS A WAY OF SEEING
  - 副说明：瑞士国际主义平面设计史公开讲座（约 25 分钟）· 1896—2020s
  - 致敬对象：Josef Müller-Brockmann（约瑟夫·穆勒-布罗克曼）

#### Slide 02 - 网格是工具，而非成功保证

- **Audience move**: 打破“瑞士风格=刻板僵化”的常见误解，确立网格作为表达自由支点的哲学基调
- **Relationships**: contrast(工具辅助 vs 成功保证; 理性骨架 vs 个人风格)
- **Rhythm**: breathing
- **Composition**: Dramatic carbon-black `#111111` Swiss poster pivot with faint drafting hairlines; place `1981` monograph metadata and a crisp vertical vermilion bar in Column 1, let Müller-Brockmann's full quote command Columns 2–4 in stark flush-left white typography, followed by a hairline rule and quiet editorial interpretation below.
- **Title**: 1981 · 开篇名言
- **Core message**: 理性骨架从不是为了扼杀个性，而是通过持续练习为清晰表达提供可靠支点
- **Motion suggestion**: Morph vermilion pillar from Slide 01 anchor bar; smooth editorial text reveal
- **Content**:
  - 原著引语：“网格系统是一种辅助工具，而非成功保证。它允许无数种可能的使用方式，每位设计师都能在其中寻找契合个人风格的解法——但前提是你必须学会驾驭它，这是一门需要持续练习的艺术。”
  - 出处：Josef Müller-Brockmann，《平面设计中的网格系统》（*Grid Systems in Graphic Design*），1981
  - 核心解读：理性秩序与个人风格并非对立，驾驭系统本身就是需要反复训练的设计技艺

### Part 2: 历史脉络、原则与先驱

#### Slide 03 - 61 年交织：瑞士风格的起源脉络（1896–1957）

- **Audience move**: 理解瑞士国际主义并非突发宣言，而是字体、教育与工作室实践跨越 61 年交织演化的结果
- **Relationships**: order(1896 Akzidenz-Grotesk -> 1908 巴塞尔课改 -> 1918 Ernst Keller 苏黎世教学 -> 1936 JMB 独立工作室 -> 1957 Helvetica & Univers); membership(三条线索: 字体工程 / 院校教学 / 独立实践)
- **Rhythm**: dense
- **Composition**: Exposed 5-node horizontal architectural timeline along a bold carbon-black datum line spanning 1152px, braiding three monochrome/vermilion-coded historical threads (typography, education, studio practice) across 61 years and culminating in a highlighted Swiss vermilion 1957 climax block on the right.
- **Title**: 跨越 61 年的历史源流：1896—1957
- **Core message**: 字体工业、苏黎世与巴塞尔学院教学、独立工作室实践三条线索历经 61 年交汇，于 1957 年凝结为全球字体工程标准
- **Content**:
  - 1896（字体线索）：柏林 Berthold 铸字行推出 Akzidenz-Grotesk，奠定现代商业无衬线起点
  - 1908（教育线索）：巴塞尔设计学院完成课程改革，建立系统化基础视觉训练
  - 1918（教育线索）：Ernst Keller 入职苏黎世应用艺术学院，确立“形式跟随内容”教学原则
  - 1936（实践线索）：22 岁的 Josef Müller-Brockmann 在苏黎世开设独立工作室，新生代实践者登场
  - 1957（标准成型）：Helvetica 与 Univers 同年问世，瑞士理性美学升格为全球可输出标准

#### Slide 04 - 瑞士国际主义的八项核心原则

- **Audience move**: 将抽象的“瑞士风格”拆解为可核查、可执行的八条视觉与排版纪律
- **Relationships**: membership(瑞士国际主义原则 -> 01 客观清晰, 02 数学网格, 03 非对称构图, 04 无衬线字体, 05 齐左不齐右, 06 客观纪实摄影, 07 留白即结构, 08 可教学复用)
- **Rhythm**: dense
- **Composition**: Razor-sharp 4-column × 2-row exposed hairline modular matrix (zero rounded boxes, zero drop shadows) where oversized `01`–`08` monospace indices anchor flush-left principle titles and one-line rationales; vermilion top bars highlight `02 数学网格` and `07 留白结构` as the deck's twin structural pillars.
- **Title**: 瑞士国际主义的八条核心原则
- **Core message**: 从宏观网格到微观字距、从纪实摄影到主动留白，八条原则构成可跨语言与跨媒介复用的理性方法论
- **Content**:
  - 01 客观清晰优先：信息准确传达高于个人情绪表达
  - 02 数学网格骨架：由统一基本单位严密派生全页秩序
  - 03 非对称构图：以动态比例张力取代古典中心对称
  - 04 无衬线排版支柱：Akzidenz-Grotesk、Helvetica、Univers 三大体系
  - 05 齐左不齐右：保持均匀字距与自然阅读节奏
  - 06 客观纪实摄影：以真实客观影像替代主观装饰插画
  - 07 留白即主动结构：空白承担层级、节奏与视觉张力
  - 08 可教学可复用：系统化方法支持跨语言、跨媒介规模传承

#### Slide 05 - 1957 历史交汇：八位跨代先驱的生命时间轴

- **Audience move**: 直观震撼于两代八位瑞士设计巨擘在 1957 年同时在世并集体发力的历史共振
- **Relationships**: overlap(1957 基准线与八位先驱活跃期的共同交汇); contrast(苏黎世学派 / 巴塞尔双璧 / 乌尔姆工业理性 / 字体工程巨擘)
- **Rhythm**: dense
- **Composition**: High-precision horizontal lifespan Gantt chart spanning 1890–2020 across the full 1152px Swiss grid, displaying monochrome carbon/slate lifespan bars for all eight pioneers (with Josef Müller-Brockmann highlighted in Swiss vermilion) pierced vertically by a bold dashed 1957 convergence datum proving simultaneous generational resonance.
- **Title**: 1957 黄金共振：八位先驱的跨代交汇
- **Core message**: 1957 年，从确立教学根基的先师到推出世纪字体的新一代，八位跨代大师同时在世发力，铸就瑞士设计黄金时代
- **Native-ready**: pioneers-lifespan=no
- **Content**:
  - Ernst Keller（1891–1968）：苏黎世应用艺术学院教学根基确立者
  - Théo Ballmer（1902–1965）：引入风格派几何构成秩序
  - Max Bill（1908–1994）：将理性主义延伸至乌尔姆工业设计
  - Max Miedinger（1910–1980）：Helvetica 联合创作者
  - Josef Müller-Brockmann（1914–1996）：苏黎世学派核心与网格理论奠基人
  - Emil Ruder（1914–1970）：巴塞尔双璧之一，著《排版》奠定字距留白哲学
  - Armin Hofmann（1920–2020）：巴塞尔平面教育巨擘
  - Adrian Frutiger（1928–2015）：Univers 字体家族数字坐标系统创始人

#### Slide 06 - 约瑟夫·穆勒-布罗克曼（1914–1996）

- **Audience move**: 通过代表人物的完整创作生涯与标志性音乐会海报几何构成，具象理解理论与实践的统一
- **Relationships**: order(1914 拉珀斯维尔 -> 1936 独立工作室 -> 1950 Musica Viva -> 1957 苏黎世任教 -> 1958 Neue Grafik -> 1967 IBM 顾问 -> 1981 权威著作)
- **Rhythm**: anchor
- **Composition**: Asymmetric dark/light split consciously adopting `B527` circular-medallion split geometry: left carbon-black `#111111` half-canvas houses a pure constructive *Musica Viva* concentric arc-and-circle poster composition in white, vermilion, and slate; right crisp `#FAFAFA` half presents seven flush-left chronological nodes along a precision hairline axis.
- **Title**: 约瑟夫·穆勒-布罗克曼（1914–1996）
- **Core message**: 横跨平面、展览、摄影、教学与出版，穆勒-布罗克曼将几何抽象转化为全人类可读的设计语法
- **Content**:
  - 1914：生于距苏黎世约 40 公里的拉珀斯维尔（Rapperswil）
  - 1936：年仅 22 岁创立独立工作室，横跨平面、展览与摄影
  - 1950：启动苏黎世音乐厅 *Musica Viva* 海报系列，用纯几何弧线与正圆抽象转译音乐节奏
  - 1957：执教苏黎世应用艺术学院，推进严格网格教学
  - 1958：联合创办三语设计期刊《Neue Grafik》，向全球系统传播瑞士理念
  - 1967：受聘担任 IBM 欧洲设计顾问，确立跨国企业理性识别标杆
  - 1981：出版经典教材《平面设计中的网格系统》（1996 年逝世，方法论沿用至今）

### Part 3: 字体、网格类型与数学推导

#### Slide 07 - 书写瑞士理性的三大无衬线字体

- **Audience move**: 分清 Akzidenz-Grotesk、Helvetica 与 Univers 三款传奇字体的诞生脉络与工程突破
- **Relationships**: contrast(1896 Akzidenz-Grotesk 先驱基石 vs 1957 Helvetica 全球中性标杆 vs 1957 Univers 21 字重二维数字系统)
- **Rhythm**: dense
- **Composition**: Classic Swiss Foundry Type Specimen Sheet dividing 1152px into three equal 368px columns separated by vertical hairline rules; each column opens with a monumental `Aa` specimen anchored by red cap-height, x-height, and baseline drafting guides, closing Column 3 with a crisp miniature Univers 39–83 two-dimensional coordinate grid highlighting `55`.
- **Title**: 瑞士学派三大无衬线字体谱系
- **Core message**: 从 1896 年商业起点到 1957 年中性普及与二维编号工程化，三款无衬线字体构成了瑞士排版的钢铁骨架
- **Content**:
  - Akzidenz-Grotesk（1896，柏林 Berthold 铸字行）：比 Helvetica 早 61 年，瑞士学派早期首选支柱，奠定冷峻克制基调
  - Helvetica（1957，Max Miedinger & Eduard Hoffmann）：原名 Neue Haas Grotesk，名出瑞士拉丁文 Helvetia，凭高度中性与易读性成为 20 世纪传播最广字体
  - Univers（1957，Adrian Frutiger）：首创 39 至 83 共 21 个字重的二维数字坐标编号体系（字重 × 字宽/斜体），开启现代字体家族系统工程先河

#### Slide 08 - 穆勒-布罗克曼的四种基本网格类型

- **Audience move**: 建立四种经典网格结构的视觉直觉，知道不同媒介和信息密度该选用哪一种网格
- **Relationships**: membership(四种基本网格 -> 01 手稿网格, 02 列状网格, 03 模数网格, 04 层级网格)
- **Rhythm**: dense
- **Composition**: 2×2 Swiss architectural blueprint quartet (four 560×216px ruled bays); each bay pairs a solid-massing miniature structural grid diagram on the left (using crisp filled tonal blocks and vermilion active modules rather than frail lines) with flush-left taxonomy, structural mechanics, and canonical media applications on the right.
- **Title**: 四种基本网格结构与适用媒介
- **Core message**: 手稿、列状、模数、层级四种网格对应不同信息复杂度，其中模数网格是瑞士国际主义最具辨识度的视觉符号
- **Content**:
  - 01 手稿网格（Manuscript Grid）：最古老的单栏满版结构，适合书籍正文与长篇散文阅读
  - 02 列状网格（Column Grid）：多栏并列配合精确列宽与行高，构成期刊、报纸与出版排版语法
  - 03 模数网格（Modular Grid）：横行与纵列严格交织成等比单元，海报与目录利器，瑞士学派核心标志
  - 04 层级网格（Hierarchical Grid）：按信息权重建立不规则但内在自洽的比例逻辑，广泛服务于当代杂志专题与复杂网页

#### Slide 09 - 数学推导：从 16px Base Unit 生成完整版面

- **Audience move**: 真正看懂“版面不是凭直觉画出来，而是算出来”的精确工程推导过程
- **Relationships**: parent(Base Unit 16px -> 安全边距 64px / 栏宽 264px / 栏距 32px / 行高模数 96px / 标题 32px / 正文行距 27px)
- **Rhythm**: dense
- **Composition**: Asymmetric two-zone Swiss engineering sheet: left half renders a true-to-scale 4-column × 6-row modular grid blueprint with dimensioned margins and active color-coded zones (`标题 4×1`, `主图 2×2`, `正文 1×2`, plus labeled active whitespace); right half anchors the `Base Unit = 16px` formula above a crisp native editable PowerPoint derivation table.
- **Title**: 数学推导：16px 基本单位的倍比体系
- **Core message**: 以 16px 为最小公因子，边距、栏宽、行高与字号全盘严丝合缝，先建立数学系统再按系统落子
- **Native-ready**: math-params=yes
- **Motion suggestion**: Preserve the bottom-right open whitespace zone visually as conceptual bridge into Slide 10
- **Content**:
  - 最小公因子：Base Unit = 16px（基于 1280×720 画布，活动区宽 1152px）
  - 6 项精确倍比参数：安全边距 64px（4×）、4 列栏宽 264px、栏间距 32px（2×）、行高模数 96px（6×）、标题字号 32px（2×）、正文 18px 配行距 27px（1.5×）
  - 4 列 6 行模数占位：标题 4×1、主图 2×2、正文 1×2，右下角刻意留作主动留白

#### Slide 10 - 留白即结构：元素之间的空隙本身就是信息

- **Audience move**: 在密集的数学推导之后放缓呼吸，切身体会极大留白赋予极少元素的视觉重量与张力
- **Relationships**: contrast(被动剩余空间 vs 主动结构媒介; 极少元素 vs 极强视觉张力)
- **Rhythm**: breathing
- **Composition**: Full-bleed uncropped presentation of `negative_space.jpg`, preserving absolute visual silence around the upper-left vermilion circle and lower-right black hairline; anchor a compact flush-left typographic manifesto in the lower-left quadrant with a quiet coordinate note at top-right.
- **Title**: 留白即结构
- **Core message**: 留白绝不是无处安放后的剩余空间，而是主动传递层级、节奏与视觉张力的结构媒介
- **Images (binding)**: `negative_space.jpg`
- **Content**:
  - 视觉见证：左上角一枚红圆与右下角一条黑线隔着广袤白纸遥相呼应，正是空白赋予二者不可替代的重量
  - 核心警句：“元素之间的空隙，本身就是信息。”
  - 方法论：持续删减多余装饰，留下的极少元素反而拥有最强说服力

### Part 4: 全球输出与数字时代的百年延续

#### Slide 11 - 1960s 全球输出：从苏黎世与巴塞尔走向世界

- **Audience move**: 在全球地理坐标系中看到瑞士理性美学如何经由四大渠道重塑现代商业、公共空间、出版与教育
- **Relationships**: link(苏黎世/巴塞尔原点 -> 纽约 / 巴黎 / 慕尼黑 / 伦敦 / 米兰 / 东京); membership(四大输出路径 -> 企业 VI / 公共导视 / 文化出版 / 设计教育)
- **Rhythm**: dense
- **Composition**: Upper wide monochrome Robinson world basemap generated offline via `geo_map.py` (neutral stone landmasses on `#FAFAFA`, zero RGB clutter) overlaid with native SVG Swiss vermilion export arcs radiating from Zurich/Basel to New York, Paris, Munich, London, Milan, and Tokyo; lower stage aligns four crisp 264px columns detailing the four global institutional channels.
- **Title**: 1960s 全球输出：四条理性传播路径
- **Core message**: 从苏黎世与巴塞尔出发，瑞士网格沿着企业识别、公共导视、文化出版与高等设计教育四条脉络成为全球通用语言
- **Content**:
  - 01 企业视觉识别：1967 JMB 任 IBM 顾问（与 Paul Rand 同期塑造品牌）；Knoll、Lufthansa、Olivetti、Braun 建立理性 VI
  - 02 公共空间导视：1966 纽约地铁（Unimark & Vignelli）、巴黎戴高乐机场（Frutiger 字体）、慕尼黑奥运（Otl Aicher）确立极端可读性标杆
  - 03 文化出版刊物：瑞士《Du》、英国《Eye》、意大利《Domus》与《Wallpaper*》沿用网格语法至今
  - 04 国际设计教育：Yale、RISD、Cooper Union 与东京平面设计学派延续巴塞尔与苏黎世火种逾半世纪

#### Slide 12 - 印刷向代码转译：数字时代的网格延续（2008–2020s）

- **Audience move**: 认识到今日前端工程师与 UI 设计师每天书写的响应式栅格与 CSS Grid，本质上仍是瑞士印刷网格的代码化身
- **Relationships**: order(2008 960 Grid -> 2011 Bootstrap -> 2017 CSS Grid -> 2020s 设计系统); link(印刷四要素: 模数/列/留白/比例 -> 屏幕代码规范)
- **Rhythm**: dense
- **Composition**: Top horizontal continuity header linking four solid-massing invariant blocks (Module, Column, Whitespace, Ratio) from Print to Code; below, four equal 264px architectural columns stepping across 2008, 2011, 2017 (vermilion climax for native CSS Grid), and 2020s, each crowned with a crisp schematic grid wire diagram illustrating its technical paradigm.
- **Title**: 数字时代延续：从印刷网格到代码规范
- **Core message**: 载体从纸面全面转向屏幕，但模数、分栏、留白与数学比例四要素完整延续并沉淀为 Web 底层基础设施
- **Content**:
  - 延续四要素：模数（Module）、分栏（Column）、留白（Whitespace）、数学比例（Mathematical Scale）
  - 2008 · 960 Grid System：Nathan Smith 发布 12 栏 960px 体系，首次将瑞士印刷网格系统引入 Web 前端
  - 2011 · Bootstrap：Twitter 开源响应式 12 栏模数网格，普及为全球 Web 开发标配
  - 2017 · CSS Grid：获全部主流浏览器原生支持，二维模数网格首次成为 Web 底层基础设施
  - 2020s · 现代设计系统：Material Design、Apple HIG、Adobe Spectrum、Microsoft Fluent 将 20 世纪企业 VI 手册转译为组件与代码规范

#### Slide 13 - 百年血脉：六大全球品牌的瑞士基因

- **Audience move**: 通过日常最熟悉的六大国际品牌实证瑞士网格跨越百年的鲜活生命力
- **Relationships**: membership(第一梯队 直系工业与航空 -> IBM 1911, Lufthansa 1955; 第二梯队 屏幕时代转译者 -> Apple 1976, Google 1998, Spotify 2006, Airbnb 2008)
- **Rhythm**: dense
- **Composition**: Two-tier chronological architectural grid showcasing real synced monochrome `simple-icons` vector brand marks: Tier 1 pairs IBM (1911) and Lufthansa (1955) in two commanding 560px warm-stone bays with heavy black/vermilion left bars; Tier 2 spans four equal 264px columns for Apple, Google, Spotify, and Airbnb with uniform mark baselines and concise Swiss-DNA annotations.
- **Title**: 百年瑞士血脉：六大全球品牌谱系
- **Core message**: 从直系工业与航空标杆到屏幕时代科技领军者，瑞士理性网格在六个跨世纪品牌中持续焕发生命力
- **Content**:
  - 第一梯队（直系工业与航空血统）：
    - IBM（1911）：1967 年延请穆勒-布罗克曼任顾问，与 Paul Rand 共筑经典企业识别
    - Lufthansa 汉莎航空（1955）：Otl Aicher 1962 年乌尔姆体系 VI 架构沿用逾 60 年
  - 第二梯队（屏幕时代杰出转译者）：
    - Apple（1976）：从早期 Keynote 到人机界面指南（HIG）一以贯之的极简理性
    - Google（1998）：以 8dp 基础网格构建 Material Design 跨端规范
    - Spotify（2006）：以大字号杂志感网格重塑现代音乐视觉叙事
    - Airbnb（2008）：DLS 设计语言系统融合模数网格、极简识别与客观纪实摄影

#### Slide 14 - 结语：网格不是限制，而是自由的语法

- **Audience move**: 首尾呼应封面的一颗红点与收官的红点星群，将历史讲授升华为设计师可带走的终生创作信念
- **Relationships**: contrast(封面一颗起点红点 vs 结语坐标星群; 表面机械限制 vs 深层自由语法)
- **Rhythm**: anchor
- **Composition**: Full-bleed uncropped presentation of `closing_grid.jpg`, leaving the right-half red coordinate constellation completely untouched while anchoring the monumental two-line closing manifesto ("网格不是限制，而是自由的语法。") and Müller-Brockmann tribute strictly along the left engineering grid columns.
- **Title**: 网格不是限制，而是自由的语法
- **Core message**: 掌握网格收获的从来不是机械束缚，而是一套能够从容承载任意内容、风格与媒介的通用视觉骨架
- **Images (binding)**: `closing_grid.jpg`
- **Motion suggestion**: Calm architectural final reveal echoing Slide 01's opening Swiss rhythm
- **Content**:
  - 核心宣言：网格不是限制，而是自由的语法（THE GRID IS NOT A LIMITATION — IT IS THE GRAMMAR OF FREEDOM）
  - 首尾回响：从封面网格里的一颗起点红点，到右侧沿精密坐标舒展的红点星群（1896—2020s）
  - 致敬与交流：谨以此讲致敬 Josef Müller-Brockmann（1914–1996）· 感谢聆听，欢迎提问交流

## X. Speaker Notes Plan (Reference)

- **Language & Register**: Simplified Chinese (`zh-CN`), scholarly yet warm 25-minute public design-history lecture register grounded faithfully in `sources/swiss_grid_lecture_notes.md`.
- **Slide-to-Slide Bridging**: Open with audience welcome, maintain chronological momentum across all 14 slides, verbally reference visual cues on canvas (e.g., 1957 convergence line on Slide 05, left Musica Viva geometry on Slide 06, bottom-right whitespace leading from Slide 09 into Slide 10, cover single dot echoing Slide 14 constellation), and close cleanly into Q&A.

## Forbidden

- No AI-generated images; reuse only the three provided photographs plus local deterministic vector maps and synced brand icons (user)
- No multi-hue RGB clutter; preserve strict monochrome ink/paper polarity with Swiss vermilion accent and at most one restrained slate neutral support (user)
- Do not copy old SVGs from /root/ppt-master-examples; author every slide freshly under current contracts (user)
