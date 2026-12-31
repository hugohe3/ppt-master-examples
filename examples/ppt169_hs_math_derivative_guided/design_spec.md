<!-- ppt-master-schema: design-spec/v1 -->
# 高中数学公开课《5.1.2 导数的概念及其几何意义》 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | teacher_openclass_hs_math_derivative_ppt169_20261231 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | unrestricted |
| Page Count | unrestricted |
| Primary Language | zh-CN |
| Target Audience | 高中二年级学生（16–17 岁，易混淆“在点处切线”与“过点切线”及切线交点个数）与市级教研听课教师 |
| Communication Intent | 45 分钟市级公开课探究教学：从高台跳水瞬时速度与抛物线割线双线抽象出导数极限定义，直观呈现割线逼近切线与“以直代曲”，突破“在点”vs“过点”高考高频易错题型 |
| Desired Audience Outcome | 学生能准确写出导数极限定义并用三步法求导、理解切线斜率几何意义与局部以直代曲、严格区分并求解“在点处”与“过点”两类切线方程，完成随堂快测与分层作业 |
| Core Message / Ask / Action | 导数本质是平均变化率当 Δx→0 时的极限，几何上即曲线切线斜率与局部“以直代曲”的线性近似；求切线必须先明辨已知点是否为切点 |
| Reading Mode | unrestricted |
| Image Usage | unrestricted |
| AI Image Acquisition Path | auto |
| Spec Refinement | disabled |
| Speaker Notes | enabled — default |
| Custom Animations | enabled — default |
| Narration Audio | disabled — default |
| Required Coverage | 完整覆盖 45 分钟五环节（情境回顾、导数极限定义与三步法及双侧数值逼近、割线逼近切线与以直代曲及三次函数多交点辨析、例1/例2在点vs过点对比与通法矩阵、随堂快测与三区板书及分层作业）；全部关键数学公式使用原生可编辑 OMML，数值逼近采用原生图表，易错对照采用原生表格 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme (Reference)

### Theme Style (Reference)
- **Mode**: instructional
- **Visual style**: custom
- **Visual Style References**: editorial, chalkboard, blueprint
- **Visual Style Behavior**: High-school mathematics classroom atelier combining deep dark slate blackboard anchor spreads (cover, chapter pivot, full three-zone blackboard summary) with crisp warm ivory graph-paper content pages for maximum projector legibility; precision Cartesian coordinate geometry, thin ruled hierarchies, subtle geometric accents, zero decorative clutter.

### Color Scheme (Reference)
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF8F3 | Warm archival math-paper content canvas (glare-free for classroom projection) |
| Secondary background | #F0ECE2 | Subtle panel tint for proof boxes and worked-example frames |
| Dark canvas | #122638 | Deep classroom slate blackboard for cover, chapter divider, and blackboard summary |
| Primary | #14283D | Deep academic navy for headings, axes, and primary structural rules |
| Accent | #1B66A8 | Calculus cobalt blue for curves, secant lines, and definition anchors |
| Secondary accent | #C84B31 | Tangent vermilion for tangent lines, limit points, and exam redline warnings |
| Tertiary accent | #1A7F64 | Geometric emerald for verified answers, convergence targets, and key conclusions |
| Highlight | #C7821D | Warm amber for increment markers and classroom hint badges |
| Body text | #1B2735 | High-contrast ink for primary mathematical prose |
| Secondary text | #526375 | Annotations, source lines, and step hints |
| Divider | #D6D0C4 | Crisp hairline rules and coordinate gridlines |

### AI Image Strategy (Reference)
- **Image Rendering**: custom
- **Image Rendering References**: chalkboard, editorial
- **Image Rendering Behavior**: Refined academic chalkboard textures and warm archival graph-paper grounds paired with clean editorial ink-and-gouache educational illustrations using the deck's deep slate, cobalt blue, vermilion, and emerald palette; zero embedded text inside generated illustrations.

## IV. Typography System (Reference)

- **Title stack**: Cambria, Microsoft YaHei
- **Body stack**: Arial, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 36 |
| Subtitle | 24 |
| Display | 50 |
| Annotation | 15 |

## V. Layout Principles (Reference)

- Classroom projection first: comfortable 56 px side margins, crisp top stage indicator showing the 45-minute lesson timing (`环节一 · 0–5 min`), generous whitespace around native OMML math formulas and Cartesian plots so students in the back row read effortlessly.
- Alternate dark slate classroom anchor spreads (P01, P08, P12) with bright ivory graph-paper derivation spreads; reserve card backgrounds only for genuine proof steps or highlighted takeaways rather than boxing every bullet.

## VI. Icon Usage Specification (Reference)

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/math-function.svg | Function and calculus concept anchor |
| tabler-outline/compass.svg | Geometric intuition and tangent construction |
| tabler-outline/alert-triangle.svg | Exam pitfall and misconception warning |
| tabler-outline/check.svg | Verified solution step or correct conclusion |
| tabler-outline/clock.svg | 45-minute classroom pacing cue |
| tabler-outline/bulb.svg | Classroom inquiry question and hint |
| tabler-outline/chalkboard.svg | Blackboard summary and structured notes |
| tabler-outline/book.svg | Tiered homework and textbook reference |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 04 | line_chart | dual-convergence | Dual-sided secant slope convergence of f(x)=x^2 at x0=1 toward limit k=2 |
| Slide 10 | comparison_table | side-by-side | Five-dimension exam comparison of tangent AT point P vs THROUGH point Q |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status | Type | Reference |
| --- | --- | --- | --- | --- | --- | --- |
| bg_cover_chalk.jpg | Deep classroom slate blackboard texture with subtle chalk grid and luminous parabolic tangent arc along right margin, clean dark left copy zone | adaptive | ai | Generated | Image | Full-bleed 16:9 dark slate anchor ground (`page_role: hero_page`, `text_policy: none`), deep `#122638` blackboard surface with faint cobalt/amber geometric tangent curve accent on right third, open clean left/center space for title and formula |
| bg_content_paper.jpg | Ultra-subtle warm ivory archival graph-paper ground with very light pale grid texture for glare-free classroom projection | adaptive | ai | Generated | Image | Full-bleed 16:9 quiet content ground (`page_role: local`, `text_policy: none`), `#FAF8F3` warm matte paper with extremely faint architectural coordinate texture, low contrast so dark ink equations stay sharp |
| scene_platform_diving.jpg | Editorial ink-and-gouache illustration of a 10m platform diver frozen mid-parabolic arc above deep blue pool water | adaptive | ai | Generated | Image | Local 4:3 editorial physics hook (`page_role: local`, `text_policy: none`), clean warm archival ivory surround, cobalt blue water and subtle vermilion parabolic motion arc, zero text or numbers |
| math_stickers_sheet.png | 2x2 transparent editorial spot-illustration sheet on chroma green/transparent ground: magnifying glass revealing straight line inside curve, brass geometry compass, glowing digital graphing tablet, chalkboard laurel badge | no-crop | ai | Generated | Illustration Sheet | 2x2 grid of 4 isolated academic ink-gouache spot illustrations (`page_role: local`, `text_policy: none`), generous margins between cells, zero text |
| sticker_magnifying_curve.png | Magnifying glass zooming into a curve to show local linearity ("以直代曲") | no-crop | slice | Generated | Illustrated icon | Derived from math_stickers_sheet.png; grid=2x2; cell=1,1 |
| sticker_compass.png | Classic brass drafting compass and set square | no-crop | slice | Generated | Illustrated icon | Derived from math_stickers_sheet.png; grid=2x2; cell=1,2 |
| sticker_graphing_tablet.png | Minimal tablet displaying a sine wave linear approximation | no-crop | slice | Generated | Illustrated icon | Derived from math_stickers_sheet.png; grid=2x2; cell=2,1 |
| sticker_chalk_badge.png | Chalkboard academic achievement emblem | no-crop | slice | Generated | Illustrated icon | Derived from math_stickers_sheet.png; grid=2x2; cell=2,2 |

## IX. Content Outline (Reference)

### Part 1: 情境引入与概念建构（0–15 分钟）

#### Slide 01 - 导数的概念及其几何意义（公开课封面）

- **Audience move**: 瞬间进入高二数学微积分探索情境，明确本节 45 分钟公开课的教材定位与核心悬念。
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: 深石板黑板底图配右侧微光抛物线与切线弧光，左侧大字标题 + 原生 OMML 导数定义式，建立学术课堂气场。
- **Composition**: 全出血深石板黑板底图（`bg_cover_chalk.jpg`），左 62% 留出稳重标题、副标题、人教 A 版教材标签与醒目原生 OMML 核心公式，右 38% 呈现抛物线与切线微光意象。
- **Title**: 5.1.2 导数的概念及其几何意义
- **Core message**: 从变化率极限到局部“以直代曲”——走进微积分的第一扇门。
- **Content**: 普通高中教科书·数学（人教 A 版·选择性必修第二册 第五章）；45 分钟市级公开课示范教学；核心公式预告 $f'(x_0) = \lim_{\Delta x \to 0}\frac{f(x_0+\Delta x)-f(x_0)}{\Delta x}$。
- **Mathematical content**: f'(x_0) = \lim_{\Delta x \to 0}\frac{f(x_0+\Delta x)-f(x_0)}{\Delta x}

#### Slide 02 - 环节一：双线情境回顾与核心驱动问题（0–5 分钟）

- **Audience move**: 从已学过的物理高台跳水与几何抛物线割线出发，发现两类不同问题背后惊人一致的数学结构。
- **Relationships**: contrast（物理平均速度 vs 几何割线斜率 → 共同指向同一极限结构）
- **Rhythm**: dense
- **Composition**: 左上物理跳水配图（`scene_platform_diving.jpg`）与速度公式、右侧抛物线割线几何示意与斜率公式并置，底部通栏深蓝驱动问句收束两线。
- **Title**: 从跳水瞬时速度到抛物线割线：藏着同一个数学秘密？
- **Core message**: 物理瞬时速度与几何切线斜率形式高度一致，本质都是平均变化率在增量趋近 0 时的极限。
- **Content**: 高台跳水高度 $h(t) = -4.9t^2 + 4.8t + 11$，平均速度 $\bar{v} = \frac{h(t_0+\Delta t)-h(t_0)}{\Delta t}$；抛物线 $y=x^2$ 定点 $P(1,1)$ 与动点 $P_n(1+\Delta x,(1+\Delta x)^2)$ 的割线斜率 $k_{PP_n}=2+\Delta x$；驱动问题：如何用统一数学概念刻画瞬时变化？
- **Mathematical content**: h(t) = -4.9t^2 + 4.8t + 11 ; \bar{v} = \frac{h(t_0+\Delta t)-h(t_0)}{\Delta t} ; k_{PP_n} = \frac{(1+\Delta x)^2 - 1}{\Delta x} = 2 + \Delta x

#### Slide 03 - 环节二：导数的严格定义与“三步求导法”（5–11 分钟）

- **Audience move**: 完成从具体背景到符号化数学抽象的跃迁，掌握定义求导的规范三步操作流程。
- **Relationships**: order（平均变化率 → 取极限得导数定义 → 三步求导法：①求增量 → ②算比值 → ③取极限）
- **Rhythm**: dense
- **Composition**: 顶部深海蓝核心定义展台居中突出原生 OMML 导数定义式，下方横向三枚实色互锁 `chevron` 箭头呈现“三步求导法”，底部左侧点明 $\Delta x \to 0$ 是无限逼近而非令 $\Delta x = 0$。
- **Title**: 抽象建构：函数在 $x=x_0$ 处的导数定义与三步求导法
- **Core message**: 导数是平均变化率当 $\Delta x \to 0$ 时的极限值，遵循“求增量—算比值—取极限”三步规范。
- **Content**: 平均变化率 $\frac{\Delta y}{\Delta x} = \frac{f(x_0+\Delta x)-f(x_0)}{\Delta x}$；导数定义 $f'(x_0) = \lim_{\Delta x \to 0}\frac{f(x_0+\Delta x)-f(x_0)}{\Delta x}$；三步法（① 求 $\Delta y$；② 算 $\frac{\Delta y}{\Delta x}$；③ 取极限）；本质提醒：$\Delta x$ 无限趋近 0 但不等于 0。
- **Mathematical content**: \frac{\Delta y}{\Delta x} = \frac{f(x_0+\Delta x)-f(x_0)}{\Delta x} ; f'(x_0) = \lim_{\Delta x \to 0}\frac{f(x_0+\Delta x)-f(x_0)}{\Delta x}

#### Slide 04 - 环节二：双侧数值逼近实证（11–15 分钟）

- **Audience move**: 通过从左右两侧同步缩小 $|\Delta x|$ 的实测计算数据，直观感受“极限存在且唯一确定”的严谨性。
- **Relationships**: contrast（左侧逼近 $\Delta x<0$ 与右侧逼近 $\Delta x>0$ 双轨收敛至同一极限 $k=2$）
- **Rhythm**: dense
- **Composition**: 左侧精炼双侧数值逼近清单与三步代数求导验证，右侧 60% 宽幅原生 Excel 双折线收敛图表，虚线水平标注极限值 $f'(1)=2.000$。
- **Title**: 数值实证：$f(x)=x^2$ 在 $x_0=1$ 处左右双侧收敛于 $k=2$
- **Core message**: 无论 $\Delta x$ 从正侧还是负侧趋近于 0，割线斜率均稳定逼近唯一极限 $f'(1)=2$。
- **Content**: 右侧逼近（$\Delta x = 1.0, 0.5, 0.1, 0.01, 0.001 \to k = 3.000, 2.500, 2.100, 2.010, 2.001$）；左侧逼近（$\Delta x = -1.0, -0.5, -0.1, -0.01, -0.001 \to k = 1.000, 1.500, 1.900, 1.990, 1.999$）；代数验证 $\lim_{\Delta x \to 0}(2+\Delta x)=2$。
- **Native-ready**: slope-convergence=yes
- **Mathematical content**: f'(1) = \lim_{\Delta x \to 0}\frac{(1+\Delta x)^2 - 1^2}{\Delta x} = \lim_{\Delta x \to 0}(2+\Delta x) = 2

### Part 2: 几何直观、Morph 动态逼近与思想升华（15–25 分钟）

#### Slide 05 - 环节三（状态一）：当 Δx = 1.5 时的抛物线割线（15–19 分钟）

- **Audience move**: 锁定坐标系、抛物线 $y=x^2$ 与定点 $P(1,1)$，看清大增量 $\Delta x = 1.5$ 时割线 $PP_1$ 的几何位置。
- **Relationships**: link（定点 $P(1,1)$ 与动点 $P_1(2.5, 6.25)$ 连成割线 $PP_1$，斜率 $k=3.5$）
- **Rhythm**: breathing
- **Composition**: 左侧 62% 高精度原生 SVG 笛卡尔坐标系（抛物线 $y=x^2$、定点 $P(1,1)$、动点 $P_1$ 与蓝色割线 $PP_1$，设稳定直根 `<g id>` 作为 Morph 起点），右侧 34% 简洁展示当前 $\Delta x=1.5$ 状态读数与引导提问。
- **Title**: 几何直观（一）：当 $\Delta x = 1.5$ 时，割线 $PP_1$ 穿过曲线
- **Core message**: 动点 $P_1$ 离定点 $P$ 较远时，割线斜率 $k=3.5$ 只能反映区间平均倾斜程度。
- **Content**: 曲线 $y=x^2$，定点 $P(1,1)$，动点 $P_1(2.5, 6.25)$；水平增量 $\Delta x=1.5$，纵坐标增量 $\Delta y=5.25$；割线斜率 $k_{PP_1}=3.5$；思考：若让 $P_1$ 沿着曲线不断滑向 $P$，割线如何旋转？
- **Motion suggestion**: Morph source state for Slide 06 (shared axes, curve, point P; moving point P_n and secant line rotate into tangent).

#### Slide 06 - 环节三（状态二 · Morph）：Δx → 0 割线旋转收敛为切线（19–22 分钟）

- **Audience move**: 通过 Morph 连续旋转视觉见证割线收敛到极限位置成为切线 $PT$，彻底内化导数的几何意义。
- **Relationships**: order（$\Delta x: 1.5 \to 0.5 \to 0$，割线 $PP_n$ 连续逼近并定格为切线 $PT$）
- **Rhythm**: breathing
- **Composition**: 与 P05 完全同坐标系的左侧 62% 画布中，动点沿曲线贴合至 $P(1,1)$，蓝色割线通过 Morph 旋转落定为朱红色切线 $y=2x-1$（保留淡灰残影标示过渡轨迹），右侧揭示导数几何意义与原生 OMML 切线方程。
- **Title**: 几何直观（二）：$\Delta x \to 0$，割线极限位置即切线 $PT$
- **Core message**: 函数在 $x_0$ 处的导数 $f'(x_0)$ 就是曲线在点 $P(x_0, f(x_0))$ 处切线的斜率。
- **Content**: 极限切线斜率 $k = f'(1) = 2$；点斜式切线方程 $y - f(x_0) = f'(x_0)(x - x_0)$；代入得 $y - 1 = 2(x - 1)$，即 $y = 2x - 1$。
- **Motion suggestion**: Deterministic Morph destination from Slide 05 pairing curve, point P, moving point, and rotating secant-to-tangent line.
- **Mathematical content**: y - f(x_0) = f'(x_0)(x - x_0)

#### Slide 07 - 环节三：思想升华“以直代曲”与打破初中圆切线定势（22–25 分钟）

- **Audience move**: 从微积分哲学高度理解“局部以直代曲”，并用三次函数反例打破“切线与曲线必只有一个交点”的顽固误区。
- **Relationships**: contrast（左侧局部放大“以直代曲”的线性近似 vs 右侧整体视角下三次函数切线的多交点反例）
- **Rhythm**: dense
- **Composition**: 非对称双栏：左栏配透明放大镜插画（`sticker_magnifying_curve.png`）与线性近似原生 OMML 公式阐释以直代曲；右栏以原生 SVG 精准绘制三次函数 $y=x^3-3x$ 及其在 $(1,-2)$ 处的切线 $y=-2$，朱红高亮第二个交点 $(-2,-2)$。
- **Title**: 思想升华：局部“以直代曲”与打破切线“唯一交点”误区
- **Core message**: 切线由局部极限定义，局部越放大越像直线，但整体上切线可以与曲线有多个交点。
- **Content**: 局部线性近似 $f(x) \approx f(x_0) + f'(x_0)(x - x_0)$；反例：曲线 $y = x^3 - 3x$ 在点 $(1,-2)$ 处导数为 0，切线 $y=-2$ 与曲线还交于 $(-2,-2)$ —— 切线不是按“交点个数”定义的！
- **Mathematical content**: f(x) \approx f(x_0) + f'(x_0)(x - x_0) ; y = x^3 - 3x

### Part 3: 例题精讲、高考易错辨析与课堂闭环（25–45 分钟）

#### Slide 08 - 第四环节过渡：例题精讲与高考高频易错辨析

- **Audience move**: 切换节奏进入实战演练，聚焦高中切线问题中最容易丢分的一字之差——“在点”还是“过点”。
- **Relationships**: contrast（“在点 $P(1,1)$ 处” vs “过点 $Q(2,3)$”）
- **Rhythm**: anchor
- **Composition**: 深石板黑板呼吸转场页（`bg_cover_chalk.jpg`），左栏大号章节序数 `04` 与环节时长 `25–37 min`，右侧两枚高对比对比标签并列突出“在点”与“过点”一字之差。
- **Title**: 例题精讲：一字之差，“在点”与“过点”天壤之别
- **Core message**: 求切线方程前，必须先判断已知点是否为切点。
- **Content**: 第四环节（25–37 分钟）；母题对比：例 1 在点 $P(1,1)$ 处的切线（唯一 1 条） vs 例 2 过点 $Q(2,3)$ 的切线（须先设切点，可能多条）。

#### Slide 09 - 环节四：例 1 与例 2 同曲线规范板演（25–33 分钟）

- **Audience move**: 在同一条抛物线 $y=x^2$ 上完整走通两道母题的规范代数求解与几何验算，亲眼看到过点 $Q(2,3)$ 为什么有两条切线。
- **Relationships**: contrast（例 1 直接求斜率得 1 条切线 vs 例 2 设切点 $(t,t^2)$ 代入解二次方程得 2 条切线）
- **Rhythm**: dense
- **Composition**: 左中两栏规范板演例 1（浅蓝绿锚线）与例 2（朱红易错警示锚线，原生 OMML 呈现解 $t^2-4t+3=0$ 全过程），右侧精绘抛物线 $y=x^2$ 与过 $Q(2,3)$ 的两条切线（切于 $(1,1)$ 和 $(3,9)$）几何验图。
- **Title**: 同题双解：在点 $P(1,1)$ 处 vs 过点 $Q(2,3)$ 求切线
- **Core message**: “过点”求切线切忌直接把 $f'(x_1)$ 当斜率，规范通法永远是先设切点 $M(t,f(t))$。
- **Content**: 例 1：$f'(1)=2$，直接点斜式得 $2x-y-1=0$。例 2：验算 $Q(2,3)$ 不在曲线上；设切点 $M(t,t^2)$，切线 $y-t^2=2t(x-t)$，代入 $Q(2,3)$ 得 $t^2-4t+3=0 \implies t_1=1, t_2=3$，得两条切线 $2x-y-1=0$ 与 $6x-y-9=0$。
- **Mathematical content**: y - t^2 = 2t(x - t) ; t^2 - 4t + 3 = 0 \implies t_1 = 1,\; t_2 = 3

#### Slide 10 - 环节四：“在点”与“过点”切线问题五维通法对照表（33–37 分钟）

- **Audience move**: 将两道例题的经验提炼为可直接背诵套用的五维结构化对照矩阵，彻底堵住高考失分漏洞。
- **Relationships**: contrast（五维度逐行对照类型一“在点处”与类型二“过点”）
- **Rhythm**: dense
- **Composition**: 主视觉居中偏上铺开 5×3 原生 PowerPoint `<a:tbl>` 对比表格（深海蓝表头，朱红轻高亮易错失分行），底部通栏总结“一判二设三代四解”四步口诀条。
- **Title**: 高考避坑指南：“在点处切线”与“过点切线”五维对照
- **Core message**: 一判（是否在曲线且为切点）→ 二设（设切点 $(t,f(t))$）→ 三代（代已知点）→ 四解（求实根定条数）。
- **Content**: 完整五维对照表（点的角色、核心第一步、方程建立、切线条数、高考高频失分点）；底部避坑口诀条。
- **Native-ready**: tangent-type-matrix=yes

#### Slide 11 - 环节五：随堂达标快测与即时讲评（37–40 分钟）

- **Audience move**: 用两道紧扣定义的精短真题当堂检验学习成效，并分步揭晓解题思路。
- **Relationships**: membership（两道并列快测题，分别检测导数定义凑配与切线方程双条件）
- **Rhythm**: dense
- **Composition**: 左右双列大字题卡（左题检测 $\Delta x$ 系数凑配，右题检测切点与斜率双重信息），每张题卡下方设独立答案揭晓区（配置分步入场动画便于教师点击或按节奏核对）。
- **Title**: 随堂达标快测：3 分钟检验本节两大核心素养
- **Core message**: 牢记导数定义中增量系数一致，以及切点既在曲线上又在切线上的双重关系。
- **Content**: 第 1 题：$\lim_{\Delta x \to 0}\frac{f(x_0+2\Delta x)-f(x_0)}{\Delta x} = 6$，求 $f'(x_0)$（解析：原式 $= 2f'(x_0)=6 \implies f'(x_0)=3$）；第 2 题：曲线在 $x=2$ 处切线为 $3x-y-4=0$，求 $f(2)+f'(2)$（解析：$f(2)=2, f'(2)=3$，故和为 $5$）。
- **Mathematical content**: \lim_{\Delta x \to 0}\frac{f(x_0+2\Delta x)-f(x_0)}{\Delta x} = 6 ; f(2) + f'(2) = 2 + 3 = 5

#### Slide 12 - 环节五：45 分钟黑板三区结构化板书总览（40–43 分钟）

- **Audience move**: 以真实教室黑板全景视角回望整节课知识网络，建立清晰的宏观结构记忆。
- **Relationships**: membership（左区概念与三步法 | 中区几何直观与以直代曲 | 右区例题通法与避坑对照）
- **Rhythm**: anchor
- **Composition**: 深石板真实教室黑板视觉（`bg_cover_chalk.jpg` + 木质粉笔槽装饰底边），竖向粉笔虚线划出标准公开课左/中/右三区板书，配 `sticker_compass.png` 与精炼手账式公式要点。
- **Title**: 课堂小结：本节三区结构化板书全景
- **Core message**: 一条主线（极限思想）、两种视角（代数变化率与几何切线斜率）、三步求导、四字通法（一判二设三代四解）。
- **Content**: 左区（平均变化率 → 导数定义 $f'(x_0)$ → 三步求导法）；中区（割线 $PP_n \to$ 切线 $PT$，局部“以直代曲”，切线可有多交点）；右区（例 1 在点唯一 vs 例 2 过点设切点 $M(t,f(t))$）。

#### Slide 13 - 环节五：分层课后作业与拓展探究（43–45 分钟）

- **Audience move**: 按基础、提升、探究三层承接课堂热度，把“以直代曲”的数学视野延伸到 GeoGebra 动态实验与后续导数计算。
- **Relationships**: order（基础巩固必做 → 能力提升选做 → GeoGebra 拓展探究）
- **Rhythm**: breathing
- **Composition**: 顶部简洁课堂结语标语，主体三阶阶梯式分层任务卡（生态绿基础卡 + 钴蓝提升卡 + 琥珀拓展卡配 `sticker_graphing_tablet.png` 与 `sticker_chalk_badge.png`），干净留白收束全课。
- **Title**: 分层实践作业：把“以直代曲”带出教室
- **Core message**: 从基本求导到过点双切线辨析，再用 GeoGebra 亲眼验证 $\sin x \approx x$ 的局部线性之美。
- **Content**: 基础巩固（必做）：教材 P70 练习第 1–3 题；能力提升（选做）：求过点 $(1,1)$ 与曲线 $y=x^3$ 相切的所有直线方程（点在曲线上但仍有 2 条切线）；拓展探究（GeoGebra）：局部放大 $y=\sin x$ 在 $x=0$ 处图像，寻找 $|\sin x - x| < 0.001$ 的区间范围。
- **Mathematical content**: y = x^3 ; |\sin x - x| < 0.001

## X. Speaker Notes Plan (Reference)

- 为 13 页课件编写完整的 45 分钟市级公开课教师授课逐字稿与教学设计意图（每页标注对应时间节点、师生互动追问话术、板书落笔时机与易错点提醒，方便教师直接拿去试讲、说课与教研评课）。

## Forbidden

- No hand-drawn bitmap screenshots replacing editable math formulas or tables (user)
