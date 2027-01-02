<!-- ppt-master-schema: design-spec/v1 -->
# 高中数学公开课《5.1.2 导数的概念及其几何意义》 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 高中数学公开课《5.1.2 导数的概念及其几何意义》 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 13 |
| Primary Language | zh-CN |
| Target Audience | 高二年级学生（16–17岁，已初步了解瞬时速度与抛物线切线斜率，但尚未建立严谨极限符号表达，易混淆“在点处”与“过点”的切线）及市级公开课听课教研员 |
| Communication Intent | 按45分钟探究式示范课五环节完成概念建构、几何直观建构、高频易错辨析与课堂达标检测，使教室大屏直接可用 |
| Desired Audience Outcome | 学生理解导数的极限本质与几何意义（切线斜率、“以直代曲”），掌握三步求导法并能准确区分“在点处的切线”与“过点的切线” |
| Core Message / Ask / Action | 导数既是瞬时变化率的统一极限定义，也是曲线在切点处切线的斜率；求切线先辨“在点”还是“过点”，过点必先设切点 |
| Delivery Context | 45分钟市级高中数学公开示范课教室大屏现场投影（主讲驱动 + 课后板书与作业留存） |
| Artifact Afterlife | 公开课教研归档、学生课后复习与同类课型复用 |
| Reading Mode | presentation |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user request |
| Custom Animations | enabled — user request |
| Narration Audio | disabled — default |
| Required Coverage | 完整覆盖人教A版45分钟五环节：10米跳水瞬时速度情境、双侧数值逼近表与原生折线图、导数极限定义与三步求导法、割线旋转逼近切线Morph动态过程与以直代曲、在点与过点原生对照表及例1/例2、点击揭晓随堂快测、三区黑板板书全景与分层作业 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style (Reference)
- **Mode**: instructional
- **Visual style**: custom
- **Visual Style References**: chalkboard, editorial, ink-notes, swiss-minimal
- **Visual Style Behavior**: Classroom chalkboard bookends (P01 cover and P12 three-zone blackboard panorama) framing warm archival graph-paper editorial interior spreads (P02–P11, P13). Structure comes from generous classroom projection whitespace, open hairline dividers, large serif numerals, solid directional geometry for multi-step methods, and unboxed pedagogical alignment rather than repeated bordered cards.

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF7F0 | Quiet warm archival notebook paper ground for interior slides (P02–P11, P13) |
| Secondary background | #F2ECE1 | Subtle warm parchment tonal plane for the formal definition theorem plate and subtle table banding |
| Primary | #1D4E89 | Lead Academic Cobalt Blue for primary curves, right-side limits (Δx>0), secant lines, headers, and step numerals |
| Accent | #B83227 | Surgical complementary Warm Chalk Vermilion for left-side limits (Δx<0), tangent line PT, “过点” misconception warnings, and decisive thresholds |
| Secondary accent | #2B6CB0 | Mid Cobalt Blue (same hue family as Primary) for right-side chart markers and secondary structural emphasis |
| Body text | #162230 | Deep Classroom Ink (15:1 contrast) for body copy, primary math equations, and converged limit asymptote k=2 |
| Secondary text | #4B5968 | Neutral Slate Ink for captions, coordinate axes, stage timers, and secondary labels |
| Divider | #CBD5E1 | Hairline rules and subtle coordinate grid lines |

### Supporting Palette (Reference)
| Role | HEX | Purpose |
| --- | --- | --- |
| Chalkboard ground | #15202B | Deep Slate Chalkboard ground for P01 cover and P12 three-zone blackboard panorama |
| Chalk primary ink | #F7F9FB | Crisp Chalk White for titles, formulas, and blackboard writing on #15202B |
| Chalk gold accent | #F2B84B | Warm Chalk Gold matching bg_cover_chalk.jpg tangent line for dark-board highlights |
| Chalk sky blue | #60A5FA | Soft Sky Chalk Blue matching bg_cover_chalk.jpg secant line for dark-board structure |
| Chalk muted ink | #B8C7D6 | Chalk dust secondary annotations on #15202B |

### AI Image Strategy (Reference)
- **Image Rendering**: ink-notes

## IV. Typography System (Reference)

- **Title stack**: 'Source Serif 4', 'Noto Serif SC'
- **Body stack**: 'Inter', 'Noto Sans SC'
- **Data stack**: 'IBM Plex Mono', 'Noto Sans SC'
- **Chalkboard note stack**: 'LXGW WenKai', 'Noto Serif SC'

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 56 |
| Title | 38 |
| Subtitle | 26 |
| Body | 22 |
| Data | 20 |
| Annotation | 17 |

## V. Layout Principles

- **Layout (binding)**: Group teaching steps, worked solutions, and parallel comparisons using classroom whitespace, shared baselines, hairline dividers, large serif numerals, and solid directional presets rather than repetitive tinted-box cards with top or left accent stripes.
- **Layout (binding)**: Reserve a distinct tinted highlight zone strictly for the formal derivative definition theorem (Slide 03) or the click-to-reveal quiz answers (Slide 11).
- **Layout (binding)**: Use dark slate chalkboard grounds (#15202B with bg_cover_chalk.jpg) exclusively for the bookend Cover (Slide 01) and the Three-Zone Classroom Blackboard Panorama (Slide 12), keeping Slides 02–11 and 13 on quiet warm archival paper (#FAF7F0).

### Open Layout Guidance (Reference)
- Maintain generous classroom projection margins (64–72 px left/right, 44–56 px top/bottom) so back-row students read every formula and coordinate point effortlessly.
- Vary page composition by pedagogical task: asymmetric full-bleed chalkboard cover, watercolor scene split, centerpiece theorem + chevron method flow, table + chart split, three-step fixed-axis Morph geometric progression, editorial hairline split for conceptual contrast, unequal worked-example split, full-width native matrix, interactive quiz with distinct click targets, three-zone blackboard panorama, and structured tiered homework close.

## VI. Icon Usage Specification (Reference)

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/compass | 几何直观与作图分析 |
| tabler-outline/bulb | 核心思想与解题提示 |
| tabler-outline/alert-circle | 高考高频易错警示 |
| tabler-outline/check | 达标验证与正确结论 |
| tabler-outline/pencil | 例题示范与课堂演练 |
| tabler-outline/book-2 | 教材基础作业与必做内容 |
| tabler-outline/math-xy | 函数与导数运算 |
| tabler-outline/target-arrow | 极限收敛与教学目标 |
| tabler-outline/clock | 45分钟五环节时间分配 |
| tabler-outline/zoom-in | 局部放大与以直代曲 |
| tabler-outline/ruler-2 | 割线与切线斜率度量 |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 04 | table | record_table | 双侧数值逼近记录表（|Δx| 步长对应右侧与左侧割线斜率） |
| Slide 04 | chart | line_chart | 双侧割线斜率向极限 k = 2.000 收敛的双线折线图 |
| Slide 10 | table | comparison_matrix | “在点处的切线”与“过点的切线”五维度核心题型对比矩阵 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| bg_cover_chalk.jpg | 深板岩色课堂黑板背景，右侧带粉笔绘制的曲线、蓝色割线与金色切线 | adaptive | user | Existing |
| bg_content_paper.jpg | 柔和暖米白数学方格笔记本背景纸纹理 | adaptive | user | Existing |
| scene_platform_diving.jpg | 10米高台跳水与红色虚线抛物线运动轨迹水彩墨线教学插画 | no-crop | user | Existing |
| sticker_magnifying_curve.png | 放大镜局部放大蓝色曲线与红色切线贴近过程的透明插画 | no-crop | user | Existing |
| sticker_compass.png | 圆规与三角板几何作图透明插画 | no-crop | user | Existing |
| sticker_graphing_tablet.png | 绘图平板展示三次曲线与切线交点的透明插画 | no-crop | user | Existing |
| sticker_chalk_badge.png | 蓝金粉笔徽章装饰透明插画 | no-crop | user | Existing |

## IX. Content Outline

### Part 1: 课堂开篇与情境驱动（0–5分钟）

#### Slide 01 - 导数的概念及其几何意义

- **Audience move**: 瞬间进入高中数学公开示范课的学术氛围，一眼识别课题、教材位置与本节核心公式符号。
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: 全出血深板岩黑板视觉，右侧保留原图粉笔曲线、蓝色割线与金色切线的完整张力，左侧留出开阔安静排版区放置大号衬线主标题与原生 OMML 核心极限公式。
- **Composition**: 全出血黑板背景（bg_cover_chalk.jpg）右侧承载图形焦点，左侧（x=76..760）以垂直编辑层级呈现教材眉标、双行主标题、金色细分隔线、副标题与原生可编辑导数定义式，底部以静默一行标注授课对象与五环节主线。
- **Title**: 5.1.2 导数的概念及其几何意义
- **Core message**: 衔接平均变化率与瞬时变化率，用严格极限与切线直观开启一元函数微积分大门。
- **Content**: 普通高中教科书·数学（人教 A 版·选择性必修第二册 第五章）；45分钟市级公开示范课；高二年级；核心极限定义式预览；五环节主线：情境回顾 → 概念建构 → 几何直观 → 例题辨析 → 检测板书。
- **Mathematical content**: f'(x_0) = \lim_{\Delta x \to 0}\frac{f(x_0+\Delta x)-f(x_0)}{\Delta x}

#### Slide 02 - 情境回顾与双线驱动

- **Audience move**: 从已知的高台跳水瞬时速度与抛物线割线斜率出发，产生“背后是否藏着同一数学概念”的探究动机，并清晰掌握45分钟课堂节奏。
- **Relationships**: 物理线（高台跳水平均速度→瞬时速度）与几何线（抛物线割线斜率→极限）构成 contrast/parallel 双线汇聚，共同指向统一概念驱动问题；底部五环节为时间 order 序列。
- **Rhythm**: breathing
- **Composition**: 非对称图文并置（#P1-02）：左侧以无裁切完整画幅展示10米高台跳水插画（scene_platform_diving.jpg）与高度函数标注；右侧以无框水平细线上下分陈物理线与几何线两条原生公式推导，下方用单行靛蓝竖线引出核心驱动问题；页底贯穿一条紧凑的五环节时间进度带。
- **Title**: 环节一：双线回顾——从高台跳水到抛物线割线
- **Core message**: 物理瞬时速度与几何割线极限形式完全同构，呼唤统一的“导数”定义。
- **Content**: 物理线：高台跳水高度函数 h(t) = -4.9t² + 4.8t + 11，平均速度随 Δt 趋近于 0 过渡到 t0 时刻瞬时速度；几何线：抛物线 y = x² 上定点 P(1,1) 与动点 Pn(1+Δx, (1+Δx)²)，割线斜率 k = 2 + Δx，Δx 无限趋近于 0；驱动问题：速度、膨胀率与斜率背后是否藏着同一个统一的数学概念？五环节时间线：0–5′情境回顾 → 5–15′概念建构 → 15–25′几何直观 → 25–37′例题辨析 → 37–45′检测板书。
- **Images (binding)**: scene_platform_diving.jpg
- **Mathematical content**: h(t) = -4.9t^2 + 4.8t + 11; \bar{v} = \frac{h(t_0+\Delta t)-h(t_0)}{\Delta t}; v(t_0) = \lim_{\Delta t \to 0}\frac{h(t_0+\Delta t)-h(t_0)}{\Delta t}; k_{PP_n} = \frac{(1+\Delta x)^2 - 1}{\Delta x} = 2 + \Delta x

### Part 2: 概念建构与数值逼近（5–15分钟）

#### Slide 03 - 导数的极限定义与三步求导法

- **Audience move**: 将直觉抽象为严谨的数学极限定义，破除“直接令 Δx=0”的误解，并掌握可落地的三步求导程序。
- **Relationships**: 导数严格定义是上位概念，三步求导法（求增量 → 算比值 → 取极限）构成严格 order 操作流程。
- **Rhythm**: dense
- **Composition**: 上半区以全套课件唯一保留的暖羊皮纸定理高亮区承载严谨文字定义与居中大号原生 OMML 极限式，侧旁注明“无限逼近而非令 Δx=0”；下半区用三个有面感的实心原生 V 形箭头块（homePlate/chevron，由靛蓝渐进至朱砂红）横贯展开三步求导法，并在基线下方给出 f(x)=x² 在 x0=1 处的即时三步演算。
- **Title**: 环节二：导数的极限定义与“三步求导法”
- **Core message**: 导数是平均变化率在 Δx 无限趋近于 0 时的确定极限值，可用“求增量—算比值—取极限”三步求得。
- **Content**: 平均变化率 Δy/Δx = [f(x0+Δx)-f(x0)]/Δx；可导与导数定义：记作 f'(x0) 或 y'|_{x=x0}；辨析要点：Δx→0 表示无限逼近而非简单代入 Δx=0；三步求导法：①求增量 Δy = f(x0+Δx)-f(x0) → ②算比值 Δy/Δx → ③取极限 f'(x0) = lim Δy/Δx；示范算例：f(x)=x² 在 x0=1 处，Δy = 2Δx+(Δx)²，比值 = 2+Δx，取极限得 f'(1)=2。
- **Mathematical content**: \frac{\Delta y}{\Delta x} = \frac{f(x_0+\Delta x)-f(x_0)}{\Delta x}; f'(x_0) = y'\big|_{x=x_0} = \lim_{\Delta x \to 0}\frac{f(x_0+\Delta x)-f(x_0)}{\Delta x}; \Delta y = (1+\Delta x)^2 - 1 = 2\Delta x + (\Delta x)^2

#### Slide 04 - 双侧数值逼近与斜率收敛实证

- **Audience move**: 通过精确的左右双侧数值表与可视化双线收敛图，眼见为实确认 Δx>0 与 Δx<0 两端同时稳定锁向定值 k=2。
- **Relationships**: 左侧记录表与右侧收敛折线图为同一组实证数据的双表征对照（table + chart）；右侧逼近（靛蓝）与左侧逼近（朱砂红）上下夹逼至深墨虚线极限 k=2。
- **Rhythm**: dense
- **Composition**: 左表右图双证据展陈：左栏（x=64..540）放置无竖框线的学术原生数值记录表，精确右对齐5级步长与双侧斜率；右栏（x=576..1216）放置校准后的原生 Excel 双线折线图，靛蓝线从 3.000 向下收敛、朱砂红线从 1.000 向上收敛，在深墨色水平虚线 y=2.000 处汇合；底部以一行清爽总结结论收束。
- **Title**: 环节二：数值逼近实证——双侧斜率稳定收敛于 2
- **Core message**: 无论从右侧（Δx>0）还是左侧（Δx<0）趋近于 0，抛物线 y=x² 在 x0=1 处的割线斜率均收敛于唯一极限值 f'(1)=2。
- **Content**: f(x)=x² 在 x0=1 处割线斜率 k(Δx)=2+Δx；步长 |Δx| = 1.0, 0.5, 0.1, 0.01, 0.001；右侧逼近（Δx>0）：3.000, 2.500, 2.100, 2.010, 2.001；左侧逼近（Δx<0）：1.000, 1.500, 1.900, 1.990, 1.999；稳定收敛极限 k = f'(1) = 2.000。
- **Native-ready**: convergence-ledger=yes; slope-convergence=yes
- **Mathematical content**: k(\Delta x) = 2 + \Delta x; \lim_{\Delta x \to 0^+} (2+\Delta x) = \lim_{\Delta x \to 0^-} (2+\Delta x) = 2

### Part 3: 几何直观、Morph 动态演示与思想升华（15–25分钟）

#### Slide 05 - 几何直观（状态 1/3）：大跨度割线 Δx = 1.5

- **Audience move**: 建立固定坐标系视觉锚点，直观观察较大步长 Δx=1.5 时割线 PP1 明显穿过抛物线 y=x² 的几何形态。
- **Relationships**: 本页与第06、07页组成连续三态 order 动态极限序列（共享固定坐标系与抛物线，动点 Pn 与割线连续演化）。
- **Rhythm**: breathing
- **Composition**: 左侧 620px 精确坐标舞台固定呈现 y=x² 抛物线、定点 P(1,1)、动点 P1(2.5, 6.25)、靛蓝割线 PP1 与直角增量三角形（Δx=1.5, Δy=5.25）；右侧开放编辑区展示超大号斜率读数 k=3.50、原生 OMML 斜率计算与观察要点；底右端配置三态进度标尺（1.5 → 0.5 → 0），为后续 Morph 旋转奠定精确几何端点。
- **Title**: 环节三：割线逼近切线（1/3）——初始割线状态
- **Core message**: 当 Δx=1.5 时，动点 P1(2.5, 6.25) 远离定点 P(1,1)，割线 PP1 明显穿过抛物线，斜率 k=3.50。
- **Content**: 曲线 y=x²；定点 P(1,1)；动点 P1(2.5, 6.25)；横向增量 Δx=1.5，纵向增量 Δy=5.25；割线斜率 k_{PP1} = 3.50；观察提示：割线与曲线相交于两个明显分离的点，直线斜率远高于曲线在 P 点附近的陡峭度。
- **Mathematical content**: k_{PP_1} = \frac{6.25 - 1}{2.5 - 1} = 3.50
- **Motion suggestion**: 本页作为 Morph 三连态起点：保持坐标系与抛物线静止，将割线组、动点组、增量三角形组与状态进度指针设为独立顶级组，供第06页 Morph 平滑旋转过渡。

#### Slide 06 - 几何直观（状态 2/3）：动点滑近与割线旋转 Δx = 0.5

- **Audience move**: 亲眼见证动点沿曲线滑向定点、割线绕 P(1,1) 顺时针旋转贴近曲线的动态过程，强化“无限逼近”的直观想象。
- **Relationships**: 承接第05页（Morph 续态），指向第07页极限位置。
- **Rhythm**: breathing
- **Composition**: 与第05页完全同轴同尺度的坐标舞台：动点 P2(1.5, 2.25) 沿抛物线大幅滑近 P(1,1)，靛蓝割线绕定点 P 旋转压低（保留淡淡的原割线虚影显示转角），增量直角三角形显著缩小；右侧同步更新超大斜率读数 k=2.50、原生公式与引导追问“继续缩小 Δx，割线将停在何处？”。
- **Title**: 环节三：割线逼近切线（2/3）——动点滑近与旋转
- **Core message**: 随着 Δx 缩至 0.5，动点 P2 沿曲线滑向 P(1,1)，割线绕定点 P 明显旋转并贴近曲线，斜率降至 2.50。
- **Content**: 动点滑移至 P2(1.5, 2.25)；增量缩减至 Δx=0.5，Δy=1.25；割线斜率由 3.50 降至 k_{PP2}=2.50；虚线残留上一割线 PP1 位置以标示旋转方向；课堂追问：当 Δx 继续缩小趋近于 0，旋转中的割线是否存在确定的极限位置？
- **Mathematical content**: k_{PP_2} = \frac{2.25 - 1}{1.5 - 1} = 2.50
- **Motion suggestion**: 从第05页使用确定性对象 Morph 过渡（pairing 割线、动点、增量标记与进度指示器），使学生直观看到割线绕 P(1,1) 连续旋转。

#### Slide 07 - 几何直观（状态 3/3）：极限位置即切线 Δx → 0

- **Audience move**: 在割线最终落定为朱砂红切线 PT 的瞬间，彻底贯通“导数 f'(x0) = 切线斜率”的几何意义并掌握切线点斜式方程。
- **Relationships**: 完成第05→06→07页三态 Morph 终点收束，并建立导数、切线斜率与点斜式方程的等价 link。
- **Rhythm**: anchor
- **Composition**: 与前两页同轴的坐标舞台完成 Morph 终态：动点与 P(1,1) 重合发光，割线最终化为醒目的朱砂红切线 PT（y=2x-1）；右侧开放编辑区以深靛蓝与朱砂红排版确立导数几何意义核心结论、通用切线方程原生 OMML 及本例最终方程 y=2x-1。
- **Title**: 环节三：割线逼近切线（3/3）——极限位置即切线
- **Core message**: 当 Δx→0 时割线的极限位置就是曲线在点 P 处的切线 PT，其斜率恰等于该点导数 f'(x0)。
- **Content**: 动点 Pn 无限趋近并归于切点 P(1,1)；切线斜率 k = f'(1) = 2；导数的几何意义：f'(x0) 是曲线 y=f(x) 在点 P(x0, f(x0)) 处切线的斜率；切线点斜式方程：y - f(x0) = f'(x0)(x - x0)；本例切线方程：y - 1 = 2(x - 1)，即 y = 2x - 1。
- **Mathematical content**: k = f'(x_0); y - f(x_0) = f'(x_0)(x - x_0); y - 1 = 2(x - 1) \implies y = 2x - 1
- **Motion suggestion**: 从第06页继续使用确定性对象 Morph 过渡至朱砂红切线 PT，令割线旋转定格在切线位置，随后静默呈现几何意义结论。

#### Slide 08 - 思想升华与认知破局：“以直代曲”与切线交点数

- **Audience move**: 从微积分思想高度领会局部“以直代曲”，同时用三次函数反例彻底打破初中“切线必只有一个公共点”的思维定势。
- **Relationships**: 左翼思想升华（局部放大线性近似）与右翼认知冲突破局（三次函数切线双交点反例）构成互补 contrast 双翼。
- **Rhythm**: dense
- **Composition**: 开放编辑式全高垂直细线两栏（x=640 分界，零方框卡片）：左栏以透明放大镜曲线插画（sticker_magnifying_curve.png）为视觉主锚，配合原生线性近似公式阐述“局部以直代曲”的工程与微积分意义；右栏精确绘制三次曲线 y=x³-3x 及其在 (1,-2) 处的水平切线 y=-2，用朱砂红标出切点 (1,-2) 与另一交点 (-2,-2)，直观击破初中圆切线定势。
- **Title**: 环节三：以直代曲思想升华与切线认知破局
- **Core message**: 切线由局部无限逼近定义，它在切点邻域内以直代曲，并不要求与整条曲线只有一个公共点。
- **Content**: 思想升华·以直代曲：在点 P(x0, f(x0)) 附近不断局部放大，曲线越来越贴近切线 y ≈ f(x0)+f'(x0)(x-x0)，这是牛顿、莱布尼茨微积分与现代工程线性近似的基石；认知冲突辨析：考察三次函数 y = x³ - 3x 在切点 (1, -2) 处的切线 y = -2，联立解得切线还与曲线相交于 (-2, -2)；核心修正：切线是局部逼近概念，而非“只能有一个交点”。
- **Images (binding)**: sticker_magnifying_curve.png
- **Mathematical content**: f(x) \approx f(x_0) + f'(x_0)(x - x_0); y = x^3 - 3x

### Part 4: 例题精讲与核心易错题型对照（25–37分钟）

#### Slide 09 - 例题精讲：“在点处”与“过点”规范解题示范

- **Audience move**: 通过例1基础热身与例2高考高频变式对比演练，切实掌握“过点求切线先设切点”的完整通法。
- **Relationships**: 例1（基础·在点处）与例2（变式·过点）按难度递进且形成解法 contrast；例2内含三步规范解题 order。
- **Rhythm**: dense
- **Composition**: 非对称 38% : 62% 垂直细线分栏（绝不用双卡片盒子）：左栏以大号靛蓝序数 01 呈现例1（在点 P(1,1) 处直接点斜式求解）；右栏以大号朱砂红序数 02 与“高考高频易错”微标展开例2（过点 Q(2,3) 验点 → 设切点 M(t,t²) → 代入解二次方程得双解），右下角嵌入紧凑精确的抛物线双切线示意图直观印证“两条切线”，页隅轻置圆规插画（sticker_compass.png）点题。
- **Title**: 环节四：例题精讲——“在点处”与“过点”规范示范
- **Core message**: 在点处直接以该点求导定斜率；过点求切线无论该点是否在曲线上，规范通法必先设未知切点 M(t, f(t))。
- **Content**: 例1（基础巩固）：已知 f(x)=x²，求在点 P(1,1) 处的切线方程。由 f'(1)=2 且 P 即切点，得 y-1=2(x-1)，即 2x-y-1=0。例2（变式提升·高考易错）：求过点 Q(2,3) 与 y=x² 相切的直线方程。①验点：2²=4≠3，Q 不在曲线上；②设切点 M(t, t²)，斜率 k=f'(t)=2t，切线方程 y-t²=2t(x-t)；③代入 Q(2,3) 得 3-t²=2t(2-t)，即 t²-4t+3=0，解得 t1=1 或 t2=3；结果：两条切线 2x-y-1=0（切点(1,1)）与 6x-y-9=0（切点(3,9)）。
- **Images (binding)**: sticker_compass.png
- **Mathematical content**: y - 1 = 2(x - 1) \implies 2x - y - 1 = 0; y - t^2 = 2t(x - t); 3 - t^2 = 2t(2 - t) \implies t^2 - 4t + 3 = 0 \implies t_1 = 1,\; t_2 = 3

#### Slide 10 - 核心易错对照：“在点处的切线” vs “过点的切线”

- **Audience move**: 将两类核心题型的本质差异浓缩为五维度清晰对照框架，彻底封堵高考中“误把 f'(x1) 直接当斜率”的失分黑洞。
- **Relationships**: 5个对比维度 × 2类题型的原生二维 comparison_matrix 交叉网格。
- **Rhythm**: dense
- **Composition**: 通栏学术原生对比表格主舞台（x=64..1216），深靛蓝表头搭配清爽水平细线与柔和行带，第5行“高考高频失分点”以淡朱砂底纹突出警示；表格下方不套框，仅以朱砂红警示图标与大号衬线口诀收束全局。
- **Title**: 环节四：核心易错对照——“在点处” vs “过点”
- **Core message**: 区分“在点处”与“过点”的核心在于给定点是否必为切点——遇“过点”切忌直接把 f'(x1) 当斜率。
- **Content**: 对比维度（点的角色 / 核心第一步 / 方程建立 / 切线条数 / 高考高频失分点）：类型一（在点 P(x0,y0) 处的切线）：P必在曲线上且就是切点；直接求斜率 k=f'(x0)；直接点斜式 y-y0=f'(x0)(x-x0)；唯一确定（1条）；导数定义极限化简时漏约分 Δx。类型二（过点 Q(x1,y1) 的切线）：Q不一定是切点（甚至可不在曲线上）；先设未知切点 M(t,f(t))，斜率 k=f'(t)；写出过M的切线方程再代入Q(x1,y1)解方程求t；取决于关于t的方程实根个数（可能1、2或3条）；直接把 f'(x1) 当斜率，漏设切点导致错解或漏解。
- **Native-ready**: tangent-comparison-matrix=yes

### Part 5: 随堂快测、教室板书与分层作业（37–45分钟）

#### Slide 11 - 随堂达标检测（课堂点击分步揭晓）

- **Audience move**: 通过两道高针对性随堂快测即时检验“导数定义系数凑配”与“切线方程几何信息提取”掌握度，配合课堂停顿点击揭晓答案增强互动。
- **Relationships**: 题1与题2为并列检测任务，各由“题目与点击按钮 → 隐藏解析揭晓区”形成条件 trigger 交互对。
- **Rhythm**: breathing
- **Composition**: 双栏对称开放考题台（以细竖线分隔），上半区呈现清晰大字题目与原生 OMML 公式及显眼独立的靛蓝触发按钮（“点击揭晓题 1 解析” / “点击揭晓题 2 解析”），下半区保留干净的答案揭晓面板（特许保留为互动揭晓区），初始隐藏、课堂点击对应按钮即刻显现完整步骤与结论；右上轻缀徽章插画（sticker_chalk_badge.png）。
- **Title**: 环节五：随堂达标检测（点击分步揭晓答案）
- **Core message**: 即时落实导数定义变形凑配与切线斜率、切点坐标双条件联立，当堂清零理解盲区。
- **Content**: 检测题 1：已知函数 f(x) 在 x0 处可导，且 lim_{Δx→0} [f(x0+2Δx)-f(x0)]/Δx = 6，则 f'(x0) = ? 解析：原式 = 2·lim_{Δx→0} [f(x0+2Δx)-f(x0)]/(2Δx) = 2f'(x0) = 6，故 f'(x0) = 3。检测题 2：曲线 y=f(x) 在 x=2 处的切线方程为 3x-y-4=0，则 f(2)+f'(2) = ? 解析：切线化为 y=3x-4，斜率即导数 f'(2)=3；切点在切线上，故 f(2)=3×2-4=2；因此 f(2)+f'(2)=2+3=5。
- **Images (binding)**: sticker_chalk_badge.png
- **Mathematical content**: \lim_{\Delta x \to 0}\frac{f(x_0+2\Delta x)-f(x_0)}{\Delta x} = 6; 2f'(x_0) = 6 \implies f'(x_0) = 3; 3x - y - 4 = 0 \implies y = 3x - 4; f(2) + f'(2) = 2 + 3 = 5
- **Motion suggestion**: 严控课堂交互：两题题干与触发按钮常驻可见；解析区 1 绑定 trigger_shape=quiz1-trigger 点击渐显，解析区 2 绑定 trigger_shape=quiz2-trigger 点击渐显，满足授课节奏自由掌控。

#### Slide 12 - 教室黑板结构化板书全景

- **Audience move**: 像走上讲台俯瞰一整块写满精华的真实黑板，在两分钟内将45分钟知识脉络完整沉淀为可抄录、可记忆的视觉地图。
- **Relationships**: 主板书（左·定义与三步法）| 推演区（中·割线逼近切线图解与以直代曲）| 副板书（右·例1/例2通法与对照口诀）形成经典教室黑板三区空间 membership 结构。
- **Rhythm**: anchor
- **Composition**: 回归深板岩黑板视觉首尾呼应（bg_cover_chalk.jpg 加渐变深板岩遮罩消除右侧原线条干扰），以两条细淡粉笔虚线划出真实黑板左/中/右三区，全页用粉笔白、天蓝与暖金粉笔色呈现主板书公式（原生 OMML）、中区精简粉笔几何示意图与右区规范板演要点，页底附细窄木质粉笔槽装饰线收口。
- **Title**: 5.1.2 导数的概念及其几何意义 · 课堂板书全景
- **Core message**: 一屏整合定义、几何图解与解题通法三区板书，实现整节公开课知识体系的结构化闭环。
- **Content**: 左区·主板书：平均变化率 Δy/Δx → 导数定义 f'(x0) = lim [f(x0+Δx)-f(x0)]/Δx（无限逼近，Δx≠0）→ 三步求导法（求增量·算比值·取极限）。中区·推演区：抛物线 y=x² 与定点 P(1,1) 割线旋转逼近切线 PT 粉笔示意图；几何意义 k=f'(x0)；局部“以直代曲”与切线交点不唯一警示。右区·副板书：切线方程 y-f(x0)=f'(x0)(x-x0)；例1在点(1,1)：2x-y-1=0；例2过点(2,3)设切点 M(t,t²)：双切线 2x-y-1=0 与 6x-y-9=0；辨析口诀。
- **Mathematical content**: f'(x_0) = \lim_{\Delta x \to 0}\frac{f(x_0+\Delta x)-f(x_0)}{\Delta x}; y - f(x_0) = f'(x_0)(x - x_0)

#### Slide 13 - 分层课后作业与核心素养回扣

- **Audience move**: 根据自身掌握程度明确课后必做、选做与数字化探究任务，同时将本节学习回扣至四大数学学科核心素养，带着好奇走出课堂。
- **Relationships**: 必做基础 → 选做提升 → GeoGebra 拓展探究呈阶梯式分层 order 递进；页底四项核心素养与全课内容形成闭环。
- **Rhythm**: breathing
- **Composition**: 回归暖白笔记本讲义纸面，左侧 720px 以大号阶梯序数（A 必做 / B 选做 / C 拓展）与清爽水平细线纵向排布三层课后作业，零堆叠卡片；右侧 420px 开放留白区展示绘图平板插画（sticker_graphing_tablet.png）直连 GeoGebra 实践任务；页底以单条无框细线四栏简明回扣四大核心素养（数学抽象·直观想象·数学运算·逻辑推理）。
- **Title**: 课后分层作业与素养延伸
- **Core message**: 从基础演算到“点在曲线上但过点仍有双切线”的深度辨析，再用 GeoGebra 亲手验证局部以直代曲的误差边界。
- **Content**: A 基础巩固（必做）：教材 P70 练习第 1–3 题（用定义求导与基础切线方程）；B 能力提升（选做）：求过点 (1, 1) 与曲线 y = x³ 相切的所有直线方程（体会“点在曲线上但过点仍有两条切线”）；C 拓展探究（GeoGebra 实践）：绘制 y = sin x 在 x = 0 处的局部放大图，观察何时 |sin x - x| < 0.001；核心素养回扣：数学抽象（极限定义）、直观想象（割线→切线）、数学运算（三步法与切线方程）、逻辑推理（在点 vs 过点）。
- **Images (binding)**: sticker_graphing_tablet.png
- **Mathematical content**: y = x^3; |\sin x - x| < 0.001

## X. Speaker Notes Plan (Reference)

- 为全部 13 页撰写连贯、自然口语化的 45 分钟高中数学市级公开示范课教师逐字授课稿（简体中文），写入 `notes/total.md`。
- 严格遵循 `instructional` 教学节奏：每页先承上启下自然过渡，紧扣对应页面的公式、图表、Morph 旋转演示、表格对照或随堂停顿提问（如例2故意停顿追问“能不能直接把 x=2 代入 f'(x)？”，第11页留出学生演算时间再点击揭晓答案），用课堂语言讲透数学思想而非照念页面文字。

## Forbidden

- No AI-generated new images; reuse only the provided classroom assets (user)
- No bright green competing simultaneously alongside blue and red in interior slides (user)
- No repetitive tinted-box with top or left accent-stripe card layouts (user)
