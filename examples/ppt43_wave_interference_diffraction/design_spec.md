<!-- ppt-master-schema: design-spec/v1 -->
# wave_interference_diffraction_v2 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | wave_interference_diffraction_v2 |
| Canvas Format | PPT 4:3 (1024×768) |
| Page Count | 20 |
| Primary Language | zh-CN |
| Target Audience | 高中物理选修课学生，已掌握机械波的基本概念（波峰、波谷、波长、频率、波速），正从机械波过渡到光的波动性学习。 |
| Communication Intent | 面向高中课堂分步讲授“波的干涉与衍射”：先建立波的叠加原理，再通过水波实拍与几何解码推导出干涉条件与相干条件，接着阐明明显衍射条件与惠更斯原理，最后以杨氏双缝实验、单缝衍射光强对比、泊松亮斑与肥皂泡薄膜干涉证明光也是波，并以对比小结与互动随堂练习检验掌握度。 |
| Desired Audience Outcome | 学生能用矢量叠加解释波的相遇与独立传播，会用路程差公式判断某点是振动加强还是减弱，能说出相干三条件与明显衍射条件，能解释杨氏双缝、泊松亮斑与肥皂泡彩色的物理本质，并独立完成课堂练习题。 |
| Core Message / Ask / Action | 干涉与衍射是波独有的标志——从水波到光波，满足相同物理规律，光能发生干涉与衍射正是光具有波动性的铁证。 |
| Delivery Context | 线下高中教室 4:3 投影仪随堂授课（主讲引导、分步揭示板书与公式、点击按钮揭示课堂练习解析），课后可供学生复习笔记。 |
| Artifact Afterlife | 供教师课后复用编辑（原生 PowerPoint 公式、原生图表与对比表、可点击触发解析动画）及学生温习回顾。 |
| Reading Mode | balanced |
| Content Strategy | 严格忠实于调研事实与高中物理人教版教学主线“从水波讲到光波”，并遵守杨氏实验年代冲突裁决（1801 年提出理论、1803 年描述实验）。 |
| Design Style | 经典高中教室墨绿黑板手写板书风格（instructional × chalkboard）：低饱和墨绿板面配暖白、粉笔黄、粉笔青、粉笔珊瑚粉四色粉笔图示、真实实验照片贴板与手绘粉笔下划线。 |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction (object-level classroom interactive animations and Morph transitions) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-11 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 4:3 |
| Dimensions | 1024 × 768 |
| viewBox | `0 0 1024 768` |
| Margins | 56px left/right, 44px top/bottom |
| Content Area | 912 × 680 (`x: 56..968, y: 44..724`) |

## III. Visual Theme

### Theme Style

- **Mode**: instructional
- **Visual style**: chalkboard
- **Theme**: 高中物理墨绿黑板课堂板书——用双源同心水波圆弧作为跨页视觉母题（封面引出、章页演化、水波与光波呼应、尾页收束），将真实物理实验照片用粉笔图钉固定在黑板上，搭配清晰粉笔手绘物理示意图、原生公式与对比图表。
- **Tone**: 温润、严谨、启发性强，兼具课堂黑板的亲切手写感与高中物理的清晰推理层次。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #1F3D33 | 主黑板墨绿底面 |
| Secondary background | #173028 | 深墨绿板槽、照片托框与重点定理底区 |
| Primary | #F3EFE4 | 暖白粉笔主标题、正文板书、主线条 |
| Accent | #F6D77A | 粉笔黄：物理规律、加强区/亮纹、核心公式与课堂练习解析 |
| Secondary accent | #9DDCE6 | 粉笔天青：波前弧线、光路箭头、狭缝装置、衍射光强曲线与振源 S₁ |
| Body text | #F3EFE4 | 主正文高对比度暖白粉笔字 |
| Secondary text | #B9C2B4 | 柔灰绿粉笔：实验图注、署名版权行、公式变量注释、页码 |
| Divider | #3B5E50 | 黑板细边框、板书分区线、辅助虚线与表格内框 |
| Negative | #F4A9A3 | 粉笔珊瑚粉：减弱区/波谷虚弧、反例警示、泊松质疑与振源 S₂ |
| Block shade | #26493D | 浅一层粉笔灰黑板区块，用于低饱和分组底面与互动按钮底板 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 楷书黑板手写感标题 | KaiTi | Cambria | serif |
| Body | 清晰无衬线课堂板书正文 | Microsoft YaHei | Segoe UI | sans-serif |
| Display | 大号楷书章节罗马数字与封面主标 | KaiTi | Cambria | serif |
| Data | 等高对齐数字用于波长读数与图表坐标 | Segoe UI | Microsoft YaHei | sans-serif |

- **Role rationale**: `Display` 承接封面主标题与四页章节罗马数字 `Ⅰ–Ⅳ` 的手写板书气场；`Data` 承接光强分布图表坐标轴、波长数值与公式变量表中的对齐数字。
- **Title stack**: KaiTi, Cambria, serif
- **Body stack**: Microsoft YaHei, Segoe UI, sans-serif
- **Display stack**: KaiTi, Cambria, serif
- **Data stack**: Segoe UI, Microsoft YaHei, sans-serif

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Cover title | 72 |
| Chapter title | 48 |
| Display | 96 |
| Title | 40 |
| Subtitle | 26 |
| Lead | 24 |
| Body | 20 |
| Annotation | 16 |
| Footnote | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 遵循黑板自左向右、自上而下的板书推导顺序——左上角章标与楷书大标题带粉笔下划线锚定主题，主视觉（实验实拍或物理示意图）居中或居左建立直观现象，右侧或下方递进呈现规律推导、原生公式与课堂结论。
- **Composition tendency**: 非均匀黑板分栏，避免机械卡片网格：封面全开放板面+双源波纹，实拍页大图主导+粉笔箭头标注，推导页左图右式，对照页三联横排或上照下图，练习页三题错落配独立粉笔按钮，相邻页面宏构图持续变换。
- **Cross-page continuity**: 双源同心波纹与粉笔轨迹作为贯穿母题；章节页均保持同一黑板粉笔框气场，相邻概念页（如 P02→P03、P06→P07、P11→P12、P14→P15、P18→P19）保留可识别锚点用于平滑 Morph 过渡。
- **Spacing posture**: variable by page rhythm — 锚定页与呼吸页留白舒朗，推导与练习页紧凑清晰且保持教室后排可读。
- **Spacing anchors**: page margin `56px`, block gap `20px`, column gutter `36px`, corner radius `0px` (手绘粉笔折线/直角黑板画幅), body leading `30px` (1.5× body)。

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| `tabler-outline/school` | 封面课堂标签、教学情景标识 |
| `tabler-outline/chalkboard` | 目录与板书路线图、小结提示 |
| `tabler-outline/wave-sine` | 波动概念、叠加与干涉章节提示 |
| `tabler-outline/bulb` | 光源类比（两盏台灯）、思考启发 |
| `tabler-outline/history` | 杨氏实验与泊松亮斑历史年代节点 |
| `tabler-outline/eye` | 实验观察要点、现象聚焦 |
| `tabler-outline/aperture` | 狭缝与圆孔衍射、光学镜头应用 |
| `tabler-outline/sparkles` | 肥皂泡彩色条纹、亮斑现象 |
| `tabler-outline/pencil` | 课堂练习、动手演算提示 |
| `tabler-outline/hand-click` | 课堂练习点击揭示解析按钮标识 |
| `tabler-outline/circle-check` | 核心结论与正确推导收束 |
| `tabler-outline/help` | 课后思考题与探究发问 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P15 | chart | line_chart | 定量对比双缝干涉等宽等高光强与单缝衍射中央主极大光强的相对分布曲线 $I/I_0$ |
| P18 | table | comparison_matrix | 按现象、产生条件、条纹图样、物理本质四个维度系统对比波的干涉与衍射 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ripple_interference.jpg | 1878×1200 | 1.56 | 水波槽双振源真实干涉实拍（亮带与灰暗节线清晰可见） | Experiment photo | P06 主导实拍贴板画框（右侧留出粉笔现象解码区，全图无裁切呈现两振源与辐射节线） | no-crop | web | Sourced | Real ripple tank photograph showing two-source circular water wave interference pattern with clear bright antinodal bands and dark nodal lines (CC0, Psgs123xyz via Openverse) | none | local |
| young_sketch.jpg | 1920×852 | 2.25 | 托马斯·杨 1807 年手绘双源波面干涉历史原图 | Historical figure | P14 左上窄幅横图贴板展示历史原稿（保留完整边缘字母标注不裁切） | no-crop | web | Sourced | Thomas Young's historical 1807 drawing of two-source wave interference showing intersecting circular wavefronts and dark nodal directions (Public Domain via Wikimedia Commons) | none | local |
| double_slit_fringes.jpg | 1440×991 | 1.45 | 红光激光双缝干涉等间距亮暗条纹实拍 | Experiment photo | P14 右下窄幅横向实验视窗（聚焦清晰等距干涉亮暗条纹并附 CC BY 4.0 署名） | adaptive | web | Sourced | Real red laser double-slit interference fringes on a screen showing evenly spaced bright and dark bands (CC BY 4.0, Yuri Filippov via Wikimedia Commons) | none | local |
| single_slit_diffraction.jpg | 1557×705 | 2.21 | 激光单缝衍射实拍图样（中央主极大最宽最亮，两侧迅速变暗） | Experiment photo | P15 上半区宽幅实拍横窗（完整保留中央亮纹及对称次级条纹并附 CC BY-SA 4.0 署名） | no-crop | web | Sourced | Real laser single-slit diffraction pattern showing wide bright central maximum and narrower dimmer side fringes (CC BY-SA 4.0, MikeRun via Wikimedia Commons) | none | local |
| arago_spot.jpg | 1600×1600 | 1.00 | 不透明圆盘影子中心出现亮斑（泊松亮斑/阿拉果斑）真实拍摄 | Experiment photo | P16 右侧正方形大画幅焦点图（配粉笔指引圈直指影心亮点并附 CC BY-SA 4.0 署名） | no-crop | web | Sourced | Real photograph of the Arago / Poisson bright spot at the exact center of a circular opaque disk's shadow (CC BY-SA 4.0, Aleksandr Berdnikov via Wikimedia Commons) | none | local |
| soap_bubble_film.jpg | 1920×1280 | 1.50 | 肥皂膜微距彩色干涉条纹实拍 | Experiment photo | P17 右上自然比例贴板实拍（呈现流动彩虹干涉色带，下方承接机理与应用） | adaptive | web | Sourced | Macro photograph of iridescent color bands across a thin soap bubble film demonstrating thin-film interference (Pexels License, Arash Kh via Pexels) | none | local |

## IX. Content Outline

### Cover & Roadmap

#### Slide 01 - 封面：波的干涉与衍射

- **Audience move**: 课前分散注意力 → 对“两列波相遇与绕过障碍物”产生好奇并进入物理课堂情境
- **Relationships**: 双振源波纹意象（背景视觉钩子）link 课堂两大悬念问题，共同指向主标题主题
- **Cover impact**: 钩子问题“两列波相遇时会发生什么？波为什么能绕过障碍物？”配黑板右下角手绘双源同心水波交叠纹样（Reference 构图：左排楷书主标+双线黄粉笔波浪下划线，右下半开放双源同心波纹，左下课堂标识框）
- **Composition**: 左上至左下层次化黑板开篇排版，右下大面积手绘 S₁/S₂ 双源同心粉笔水波交叠，顶部留眉标“高中物理 · 机械波与光的波动性”
- **Title**: 波的干涉与衍射
- **Core message**: 从日常可见的水波出发，揭示机械波与光波共同遵循的干涉与衍射规律
- **Content**:
  - 眉标：高中物理 · 机械波与光的波动性
  - 主标题：波的干涉与衍射
  - 两个导入悬念问题：两列波相遇时会发生什么？波为什么能绕过障碍物？
  - 课堂标签：课堂讲解课件 · 从水波讲到光波（配 `school` 图标）
  - 手绘板书装饰：S₁（天青）与 S₂（珊瑚粉）双源同心波面交叠与粉笔黄加强亮星点

#### Slide 02 - 课堂路线图：从水波讲到光波

- **Audience move**: 仅有零散疑问 → 掌握整堂课四幕递进学习路径与终极目标
- **Relationships**: 四大知识模块呈严格递进 order（Ⅰ 波的叠加 → Ⅱ 波的干涉 → Ⅲ 波的衍射 → Ⅳ 光也是波），末端 link 对比小结与课堂练习
- **Composition**: 黑板横向四阶递进路线图：粉笔弧线串联 Ⅰ–Ⅳ 四个知识站点，标注水波阶段（Ⅰ–Ⅲ）向光波阶段（Ⅳ）的跨越，底部带课堂目标与右下导览粉笔标记
- **Title**: 这节课的路线：从水波讲到光波
- **Core message**: 先从看得见的水波建立叠加、干涉、衍射模型，再用三大实验把结论推向光波
- **Content**:
  - Ⅰ 波的叠加原理：两列波相遇后各自独立，相遇区位移矢量相加
  - Ⅱ 波的干涉：水波实拍、几何图样解码、路程差公式、相干三条件
  - Ⅲ 波的衍射：缝宽与波长的较量、惠更斯原理与绕射机制
  - Ⅳ 光也是波：杨氏双缝、单缝衍射光强曲线、泊松亮斑、薄膜干涉
  - 底部收束条：对比小结 + 3 道课堂互动练习
- **Motion suggestion**: 路线弧线与四站点顺次按教学顺序呈现；第一站“Ⅰ 波的叠加”粉笔标识作为 Morph 锚点过渡到 Slide 03

---

### Part 1: 波的叠加原理

#### Slide 03 - 章节页 Ⅰ：波的叠加原理

- **Audience move**: 概览路线 → 聚焦第一幕核心问题“两列波相遇后会不会互相撞坏”
- **Relationships**: 大号罗马章标 `Ⅰ` parent 本章主题与引导发问
- **Composition**: 呼吸感黑板章节重置页：左侧大号楷书罗马数字 `Ⅰ` 配章节标题与引导问题，右侧大幅手绘两列反向行进波脉冲即将相遇的粉笔示意弧线
- **Title**: 波的叠加原理
- **Core message**: 波相遇不是刚体碰撞，而是互不干扰的独立传播与瞬时叠加
- **Content**:
  - 章节序号：Ⅰ（第一部分 · 机械波基础）
  - 引导问题：两列波迎面相遇之后，各自还会改变原来的形状和速度吗？
  - 右侧粉笔预演：两列相向波包（青色向右、珊瑚粉向左）
- **Motion suggestion**: 承接 Slide 02 第一站标识平滑 Morph 为本页 `Ⅰ` 章节标徽；两列相向粉笔波包从左右擦入

#### Slide 04 - 独立传播与矢量叠加

- **Audience move**: 凭直觉以为两波会碰撞反弹 → 准确建立“独立传播”与“位移矢量叠加”两大物理图景
- **Relationships**: 上下三帧形成相遇前 → 相遇时 → 相遇后时序 order；右下对比“同向峰+峰增强”与“反向峰+谷相消”的 contrast
- **Composition**: 左宽右窄非对称黑板板书：左侧三步竖排手绘波包演化图（相遇前 / 相遇叠加 / 相遇后恢复原样）；右侧顶部原生 OMML 公式块突出叠加定律，下方左右并列峰+峰增强与峰+谷相消波形合成小图
- **Title**: 独立传播与矢量叠加
- **Core message**: 两列波相遇时质点总位移等于各自引起位移的矢量和，分离后互不干扰地按原状继续传播
- **Content**:
  - 原理一 · 独立传播：几列波相遇后，保持各自波长、频率、振幅与传播方向不变
  - 原理二 · 叠加原理：在重叠区域内，任一质点的合位移等于每列波单独引起的位移的矢量和
  - 三步图示：相遇前（青波向右、粉波向左）→ 相遇瞬间（黄波叠加增高）→ 相遇后（各自穿过恢复原形）
  - 特例对比：波峰 + 波峰 → 振幅增大（加强）；波峰 + 波谷 → 振幅减小甚至抵消（减弱）
- **Mathematical content**: y = y_1 + y_2
- **Motion suggestion**: 先按相遇前→相遇→相遇后三步渐次揭示，再擦入核心叠加公式并轻强调，最后浮现峰峰/峰谷对比图

---

### Part 2: 波的干涉

#### Slide 05 - 章节页 Ⅱ：波的干涉

- **Audience move**: 理解瞬时叠加 → 过渡到“持续相干波源相遇形成稳定空间图样”的新现象
- **Relationships**: 章标 `Ⅱ` parent 干涉定义预告与水波槽引子
- **Composition**: 墨绿黑板章节页，左侧双源同心波纹小图过渡到右侧大号 `Ⅱ` 章节标题与核心设问
- **Title**: 波的干涉
- **Core message**: 当两列步调一致的波持续相遇，空间中会出现永不挪位的加强带与减弱带
- **Content**:
  - 章节序号：Ⅱ（第二部分 · 稳定叠加图样）
  - 引导设问：如果两个振源在水槽里以相同节奏持续振动，水面会乱成一团，还是出现稳定花纹？
- **Fact IDs**: F001, F003

#### Slide 06 - 水波槽实拍：看得见的稳定图样

- **Audience move**: 抽象想象水面波纹 → 亲眼看到真实水波槽中辐射状的亮带与灰暗节线
- **Relationships**: 真实水波实拍图（左主证据）link 右侧三条物理观察解读（振源、加强区、减弱区）
- **Composition**: 呼吸感实验观察页：左侧大画幅无裁切贴板展示 `ripple_interference.jpg`（配粉笔图钉与标注箭头指向两振源 S₁/S₂、亮斑加强带、灰暗节线），右侧精炼三点观察记录与“稳定分布”核心定义
- **Title**: 水波槽实拍：看得见的稳定图样
- **Core message**: 振动器驱动两振源在水槽中激起相干水波，形成空间位置固定不变的加强区与减弱区
- **Content**:
  - 观察 1 · 两个振源（S₁、S₂）：由同一振动器同步驱动，发出同频率环形水波
  - 观察 2 · 明亮起伏带（加强区）：振动始终最剧烈，形成向外辐射的条纹
  - 观察 3 · 灰暗平静线（减弱区/节线）：水面几乎不起伏，位置长期稳定不动
  - 干涉定义：两列波叠加后，某些区域振动总是加强、某些区域振动总是减弱的稳定空间分布
- **Images**: `ripple_interference.jpg`（左侧主导实拍，`no-crop`，宽画幅贴板，S₁/S₂ 振源标记保留于板上准备向 P07 过渡）
- **Fact IDs**: F001, F003
- **Motion suggestion**: 先呈现真实水波照片，再逐条揭示粉笔箭头标注与观察结论；S₁、S₂ 振源标记作为 Morph 起点过渡到 Slide 07 的几何波源点

#### Slide 07 - 干涉图样的几何解码

- **Audience move**: 看到真实水面条纹 → 能在几何波面图上亲手找出加强点、减弱点并破除“加强点永远在最高点”的误区
- **Relationships**: 左侧双源波面图（实线波峰 / 虚线波谷）link 右侧图例判据与易错辨析（contrast 加强点振动 vs 静止高点）
- **Composition**: 左图右析黑板推导页：左侧大幅手绘双源 S₁/S₂ 同心波面图（天青/珊瑚粉实线=波峰、虚线=波谷，粉笔黄实心圆标注峰+峰/谷+谷加强点并连成双曲线，珊瑚粉×标注峰+谷减弱点）；右侧上方图例解码，下方手绘粉笔警示框辨析“加强点仍在上下振动”
- **Title**: 干涉图样的几何解码
- **Core message**: 峰遇峰或谷遇谷处振动加强，峰遇谷处振动减弱；加强点振幅最大但仍在做简谐振动
- **Content**:
  - 波面约定：实线表示波峰，虚线表示波谷，相邻实线间距为 1 个波长 λ
  - 加强点（黄点连线）：波峰与波峰相遇，或波谷与波谷相遇 → 振幅为 A₁ + A₂
  - 减弱点（粉叉连线）：波峰与波谷相遇 → 振幅为 |A₁ − A₂|（等幅时完全静止）
  - 课堂易错辨析：加强点不是停在波峰不动，而是在最高点与最低点之间剧烈振动；减弱点才是振幅最小
- **Fact IDs**: F003
- **Motion suggestion**: S₁/S₂ 振源从 Slide 06 平滑 Morph 到左侧几何图圆心；随后先画同心波面，再点亮加强点连线，最后弹出易错辨析框

#### Slide 08 - 加强与减弱的路程差条件

- **Audience move**: 只能靠画圈数交点判断 → 掌握用定量公式 Δr = |r₁ − r₂| 一步判定空间任意点加强或减弱的方法
- **Relationships**: 左侧任意点 P 到 S₁/S₂ 的路径差几何图 link 右侧加强条件与减弱条件的并列 contrast 公式块
- **Composition**: 左几何模型、右双层定量公式页：左侧绘制同相振源 S₁、S₂ 到任意点 P 的路径 r₁、r₂ 几何三角并标出路程差 Δr；右侧顶部为路程差定义公式，中下分为粉笔黄“振动加强”与粉笔珊瑚粉“振动减弱”两个原生 OMML 公式推导区，底部补充同相前提注释
- **Title**: 路程差：如何定量判定加强与减弱？
- **Core message**: 对两个同相相干波源，空间任一点振动加强还是减弱完全取决于路程差 Δr 是波长的整数倍还是半波长的奇数倍
- **Content**:
  - 路程差定义：空间某点 P 到两波源 S₁、S₂ 的距离之差 Δr = |r₁ − r₂|
  - 振动加强条件（波峰遇波峰 / 波谷遇波谷）：路程差为波长的整数倍（含 k = 0 的中垂线）
  - 振动减弱条件（波峰遇波谷）：路程差为半波长的奇数倍
  - 关键前提：上述结论要求两波源步调完全一致（同相）；若两波源反相，加强与减弱条件恰好互换
- **Mathematical content**:
  - \Delta r = |r_1 - r_2|
  - \Delta r = k\lambda \ (k = 0, 1, 2, \dots)
  - \Delta r = (2k+1)\frac{\lambda}{2} \ (k = 0, 1, 2, \dots)
- **Fact IDs**: F002
- **Motion suggestion**: 先展示几何路径图与 Δr 定义式，再分步擦入加强公式与减弱公式并脉冲强调核心条件

#### Slide 09 - 相干条件：为什么两盏台灯照不出干涉？

- **Audience move**: 知道干涉公式 → 理解为什么日常生活中两盏普通灯无法干涉，以及实验中如何获得相干光
- **Relationships**: 左侧相干三条件（membership 并列三要素）contrast 右侧“两盏普通灯不相干”与“分波前法获相干波”的实验方案
- **Composition**: 左右二分对照板书：左侧用粉笔编号圆圈清晰罗列相干三条件（频率相同 / 相位差恒定 / 振动方向相同）；右侧上下对照手绘示意图——上框“两盏独立台灯：相位随时随机跳变 → 条纹来不及看清就模糊”，下框“破局之法·分波前法：同一波源经单缝/小孔复制为两列相干波”，自然埋下杨氏双缝伏笔
- **Title**: 为什么两盏台灯照不出干涉？
- **Core message**: 产生稳定干涉必须同时满足频率相同、相位差恒定、振动方向相同三个相干条件；普通光源需借“分波前”拆分出相干波
- **Content**:
  - 相干三条件：① 频率相同 ② 相位差恒定 ③ 振动方向相同
  - 生活反例：两盏普通台灯各自独立发光，原子发光相位极短时间内随机突变，相位差不恒定，因此只能均匀照亮墙面
  - 实验破局 · 分波前法：让同一光源发出的波通过单缝或小孔，根据惠更斯原理把同一列波分成两列步调完全同步的相干波
- **Fact IDs**: F001, F004
- **Motion suggestion**: 逐条揭示相干三条件，再呈现两盏台灯反例，最后擦入下方“分波前法”光路示意

---

### Part 3: 波的衍射

#### Slide 10 - 章节页 Ⅲ：波的衍射

- **Audience move**: 完成干涉知识块 → 转向波的另一独特本领：遇到障碍物或小孔时绕道继续传播
- **Relationships**: 章标 `Ⅲ` parent 衍射现象定义与引导设问
- **Composition**: 呼吸感黑板章页：左侧手绘平面波穿过小孔呈半圆形散开的粉笔波前图，右侧大号楷书 `Ⅲ`、标题与日常体验提问“隔墙有耳”
- **Title**: 波的衍射
- **Core message**: 波遇到障碍物或孔隙后偏离直线传播、绕过它继续传播的现象叫做波的衍射
- **Content**:
  - 章节序号：Ⅲ（第三部分 · 绕过障碍物）
  - 引导设问：为什么隔着院墙能听见别人说话，却看不见墙后面的人？
  - 现象界定：波偏离直线传播，绕过障碍物或孔隙继续传播
- **Fact IDs**: F005

#### Slide 11 - 明显衍射的条件：缝宽 a 与波长 λ

- **Audience move**: 误以为只有“非常小的孔”才能衍射 → 准确建立“衍射无处不在，但只有障碍物/缝宽与波长相当或更小时才明显”的判据
- **Relationships**: 三组狭缝宽度（a ≫ λ / a ≈ λ / a < λ）构成递增明显的 contrast 对比组，共同支撑底部统一定律
- **Composition**: 上三联、下结论黑板版式：上半部并排三组同比例黑板水波槽狭缝示意（宽缝 a ≫ λ 几乎直进、中缝 a ≈ λ 明显向两侧弯曲、窄缝 a < λ 近乎半圆向四周散开），底部通栏粉笔黄边框板书明显衍射核心结论
- **Title**: 什么情况下衍射才明显？
- **Core message**: 衍射是波的固有本领，但只有当障碍物或孔隙的尺寸与波长相差不大（或比波长更小）时，才能观察到明显衍射
- **Content**:
  - 情形 ① a ≫ λ（缝远宽于波长）：波穿过缝后几乎沿直线前进，仅边缘轻微弯曲
  - 情形 ② a ≈ λ（缝宽与波长相当）：波前明显向障碍物后方拐弯，阴影区显著缩小
  - 情形 ③ a < λ（缝比波长更窄）：狭缝近似成为点波源，波呈同心半圆向整个空间散开
  - 核心规律：尺寸与波长相当或更小 → 明显衍射；缝越窄，衍射越明显（但透过的能量也越少）
- **Fact IDs**: F006, F007
- **Motion suggestion**: 宽缝 → 中缝 → 窄缝三组波前自左向右依次擦入对比，再揭示底部规律框；窄缝波前图作为 Morph 起点连向 Slide 12

#### Slide 12 - 惠更斯原理：波为什么会“拐弯”？

- **Audience move**: 记住明显衍射结论 → 从“波前每点都是子波源”的物理机制上真正想通波为何会绕过障碍物
- **Relationships**: 左侧狭缝波前子波包络示意（原因）link 右侧物理步骤解释与圆孔衍射拓展（结果）
- **Composition**: 左主图、右释义页：左侧放大展示狭缝处波前上的 5 个黄色子波源点，分别发出半圆形天青次级子波，外侧粉笔黄粗弧包络线自然弯曲进入障碍物阴影区；右侧三步讲清惠更斯原理，下方嵌入圆孔衍射同心圆环预览示意
- **Title**: 惠更斯原理：波为什么会“拐弯”？
- **Core message**: 波前上每一点都可以看作新的次级点波源，各子波面的包络面构成新的波前，因此在狭缝边缘自然向阴影区弯曲
- **Content**:
  - 核心思想：波传到的波面上每一点，都是发射球面（或圆形）次级子波的新波源
  - 形成新波前：经过短暂时间，所有次级子波的共同包络面就是推进后的新波前
  - 拐弯原因：狭缝边缘的子波向四周均匀扩散，没有外侧子波抵消其侧向传播，于是波前顺理成章绕入阴影区
  - 延伸预告：当波穿过小圆孔时，子波在屏上叠加形成明暗相间的同心圆环图样
- **Fact IDs**: F004, F008
- **Motion suggestion**: 承接 Slide 11 窄缝图形平滑 Morph 放大至本页左侧狭缝；随后依次点亮子波源点、擦出半圆子波弧、最后勾出弯曲的新波前包络线

---

### Part 4: 光也是波

#### Slide 13 - 章节页 Ⅳ：光也是波

- **Audience move**: 掌握机械波干涉与衍射 → 带着检验标准步入光学史转折点：光能否通过干涉与衍射大考？
- **Relationships**: 1801/1803 杨氏双缝 → 1818 泊松亮斑 → 薄膜干涉三场实验呈时间与证据递进 order
- **Composition**: 墨绿黑板历史时间轴章节页：顶部大号 `Ⅳ` 与标题“光也是波”，中央手绘粉笔横向时间轴串起 1801/1803（托马斯·杨双缝）、1818（菲涅尔与泊松亮斑）、日常光学（肥皂泡薄膜干涉）三大决定性证据
- **Title**: 光也是波
- **Core message**: 十九世纪初一系列决定性实验证明光同样发生干涉与衍射，从而为光的波动说奠定坚实基础
- **Content**:
  - 章节序号：Ⅳ（第四部分 · 从水波到光波）
  - 1801 / 1803 · 托马斯·杨双缝实验：首次测出光的波长，直接看见光的干涉条纹
  - 1818 · 菲涅尔与泊松亮斑：圆盘影心惊现亮斑，波动说逆转胜出
  - 日常实证 · 单缝衍射与薄膜干涉：激光衍射条纹与肥皂泡彩色世界
- **Fact IDs**: F009, F013, F016

#### Slide 14 - 杨氏双缝干涉：首次测出光的波长

- **Audience move**: 听说过双缝实验名字 → 完整看懂单缝分波前装置、历史手稿、实拍条纹与条纹间距公式 Δx = Lλ/d
- **Relationships**: 左上历史手稿 + 左下光路装置 link 右上原生公式与历史测值 + 右下激光实拍图样（四象限有机联动）
- **Composition**: 左右双栏精密板书：左上无裁切贴板展示托马斯·杨历史手稿 `young_sketch.jpg`，左下完整手绘“单色光 → 单缝(分波前) → 双缝 S₁/S₂ → 屏”光路与等距亮纹；右上突出原生 OMML 公式 Δx = Lλ/d 及变量释义 + 1801 理论/1803 实验红光 700 nm、紫光 400 nm 测值，右下嵌入激光双缝实拍 `double_slit_fringes.jpg` 及清晰 CC BY 4.0 署名
- **Title**: 杨氏双缝干涉
- **Core message**: 托马斯·杨 1801 年提出理论、1803 年描述实验，利用分波前法得到等间距亮暗条纹，并借助 Δx = Lλ/d 首次测出光波波长
- **Content**:
  - 副标题：1801 年提出理论，1803 年描述实验，人类首次测出光的波长
  - 装置关键：先过单缝实现“分波前”，再过双缝 S₁、S₂ 变成两列相干光，在屏上形成等宽等间距明暗条纹（路程差 kλ 亮、(2k+1)λ/2 暗）
  - 公式与变量：Δx 为相邻亮纹（或暗纹）间距，L 为双缝到屏距离，d 为双缝间距，λ 为光的波长
  - 历史实测：红光约 700 nm（1/36000 英寸），紫光约 400 nm（1/60000 英寸）——比头发丝细上百倍
  - 实拍署名（可见于图下）：图：Yuri Filippov / Wikimedia Commons / CC BY 4.0
- **Mathematical content**: \Delta x = \frac{L\lambda}{d}
- **Images**: `young_sketch.jpg`（左上无裁切历史原图 `no-crop`）；`double_slit_fringes.jpg`（右下激光双缝实拍横窗 `adaptive`，图下标注 CC BY 4.0 署名）
- **Fact IDs**: F004, F009, F010, F011, F012
- **Motion suggestion**: 先亮出历史手稿与光路装置擦入，再呈现原生公式并强调核心关系，随后展示激光实拍；右下条纹概念标尺作为 Morph 起点连向 Slide 15

#### Slide 15 - 光的单缝衍射与光强分布对比

- **Audience move**: 容易把双缝干涉条纹和单缝衍射条纹混为一谈 → 通过真实照片与定量相对光强曲线一眼分清“等宽等高”与“中央独大、两侧速降”
- **Relationships**: 上半部激光单缝衍射实拍及特征总结 contrast 下半部原生 DrawingML 双系列光强曲线图（双缝干涉 vs 单缝衍射）
- **Composition**: 上实拍特征、下定量图表的上下两段黑板架构：左上宽幅无裁切贴板展示 `single_slit_diffraction.jpg`（配清晰 CC BY-SA 4.0 署名），右上紧凑三点提炼单缝衍射与圆孔衍射特征；下半部通栏排布原生 DrawingML 折线图 `chart/line_chart`（横轴屏幕位置 x / 级次，纵轴相对光强 I/I₀），粉笔黄曲线示双缝理想等高条纹、粉笔天青曲线示单缝中央最宽最亮且次级极大骤降至 4.7% 的包络分布
- **Title**: 光的单缝衍射与光强分布
- **Core message**: 单缝衍射中央条纹最宽最亮、两侧迅速变窄变暗；与双缝干涉的等间距分布形成鲜明定量反差
- **Content**:
  - 实拍特征：激光通过极窄单缝后，屏上照亮范围远大于缝宽；中央亮纹宽度约为两侧暗纹间距的 2 倍，亮度远超次级亮纹；缝越窄，衍射条纹展得越宽
  - 圆孔衍射：光通过小圆孔后，在屏上形成明暗相间的同心圆环图样
  - 实拍署名（可见于图下）：图：MikeRun / Wikimedia Commons / CC BY-SA 4.0
  - 定量光强曲线（理论相对光强模型 I/I₀，按屏幕位置级次 -2.5 至 +2.5 取样）：
    - 双缝干涉相对光强（理想等宽峰值）：在 0、±1、±2 级次均达 1.00，在 ±0.5、±1.5、±2.5 处降为 0.00
    - 单缝衍射相对光强（sinc² 分布）：0 级中央主极大 1.00（宽跨 -1 到 +1），±1 级暗纹 0.00，±1.5 级第一侧峰仅 0.047，±2 级暗纹 0.00，±2.5 级第二侧峰仅 0.017
- **Visualization**: `intensity-profile` — `chart/line_chart` 双系列折线图对比双缝干涉（粉笔黄）与单缝衍射（粉笔天青）相对光强分布 $I/I_0$
- **Native-ready**: `intensity-profile=yes`
- **Images**: `single_slit_diffraction.jpg`（左上无裁切实拍 `no-crop`，图下标注 CC BY-SA 4.0 署名）
- **Fact IDs**: F007, F008, F010
- **Data class**: scenario（注：相对光强折线数值取自经典光学归一化理论函数 $\cos^2(\pi u)$ 与 $\mathrm{sinc}^2(\pi u)$ 采样点，用于教学定量图示对比）
- **Motion suggestion**: 承接 Slide 14 条纹对比标尺 Morph 引入本页；先展实拍图与三点特征，再自左向右擦入定量光强分布图

#### Slide 16 - 泊松亮斑：最戏剧性的逆转证明

- **Audience move**: 觉得波动理论只是枯燥数学推导 → 震撼于科学史上“反对者亲手算出的荒谬推论竟被实验当场证实”的戏剧瞬间
- **Relationships**: 左侧四幕科学史转折（竞赛 → 菲涅尔论文 → 泊松质疑 → 阿拉果证实）呈因果 order，泊松质疑与右侧 `arago_spot.jpg` 实拍构成强烈 contrast
- **Composition**: 呼吸感故事焦点页：左侧三步叙事板书——顶部背景（1817 竞赛、1818 菲涅尔提交衍射论文），中部珊瑚粉手绘质疑框（泊松断言圆盘影心有亮点“荒谬”），底部粉笔黄逆转结论框（阿拉果实测证实，获优胜奖，又称阿拉果斑）；右侧大号正方形实拍 `arago_spot.jpg` 配手绘粉笔指示圆圈直指正中亮斑与清晰 CC BY-SA 4.0 署名
- **Title**: 泊松亮斑：试图证伪，反而封神
- **Core message**: 泊松试图用“不透明圆盘影子中心会出现亮点”的荒谬推论驳倒菲涅尔，却被阿拉果的实验当场证实，成为光衍射的铁证
- **Content**:
  - 1817–1818 背景：法兰西学术院举办光的本性论文竞赛，年轻工程师菲涅尔提交光的衍射理论论文
  - 泊松的质疑（反方）：微粒说拥护者泊松根据菲涅尔方程算出——不透明小圆盘影子正中心竟会出现一个亮点！他认为这违背常识、极其荒谬
  - 阿拉果的实验（逆转）：评委会主席阿拉果随即动手实验，圆盘阴影中心真的亮起了一颗清晰光点！评委会授予菲涅尔优胜奖，这颗亮点被铭记为“泊松亮斑”（又称阿拉果斑）
  - 实拍署名（可见于图下）：图：Aleksandr Berdnikov / Wikimedia Commons / CC BY-SA 4.0
- **Images**: `arago_spot.jpg`（右侧正方形无裁切大画幅实拍 `no-crop`，图下标注 CC BY-SA 4.0 署名）
- **Fact IDs**: F013, F014, F015
- **Motion suggestion**: 先出现背景与泊松质疑框；当阿拉果实验证实与右侧圆盘亮斑实拍浮现并重点脉冲标注中心亮点时，泊松的质疑框淡化退隐（dim），突出实验推翻成见的科学张力

#### Slide 17 - 生活中的波动：薄膜干涉与肥皂泡

- **Audience move**: 认为干涉只发生在黑暗实验室激光里 → 能用上下表面反射光干涉原理解释阳光下的肥皂泡彩色与镜头镀膜
- **Relationships**: 左侧薄膜双面反射光路示意（机理）link 右上肥皂泡彩色实拍（日常现象）与右下工程应用（延伸）
- **Composition**: 左光路机理、右现象+应用的均衡黑板页：左侧清晰绘制斜入射光在薄膜上表面反射光 ① 与进入膜内经下表面反射穿出的反射光 ②，标出膜厚 d 与光程差相干叠加；右上贴板展示 `soap_bubble_film.jpg` 彩色肥皂膜实拍；右下简明列出彩色成因与增透膜、滤光器、测膜厚与折射率三大应用
- **Title**: 生活中的波动：薄膜干涉
- **Core message**: 光在薄膜上、下两表面分别反射形成两束相干光；肥皂泡因膜厚不均，对不同色光的加强位置各异而呈现流动彩色
- **Content**:
  - 形成机理：一束光射到透明薄膜上，在上表面反射形成光束 ①，进入膜内再由下表面反射穿出形成光束 ②，两束反射光同源相干并发生干涉
  - 肥皂泡为何五彩斑斓：受重力与流动影响，肥皂膜厚度处处不均，不同波长的色光在各处干涉加强/减弱情况不同，因而反射出斑斓彩带
  - 科技与工程应用：精确测定薄膜厚度与折射率；光学相机/眼镜增透膜（令反射光相消，提高透光率）；高精密滤光器
- **Images**: `soap_bubble_film.jpg`（右上自然比例贴板实拍 `adaptive`）
- **Fact IDs**: F016, F017, F018
- **Motion suggestion**: 左侧光路按入射光 → 上表面反射 ① → 下表面反射 ② 依次擦入，再展现右侧肥皂泡实拍与应用清单

---

### Part 5: 归纳与互动演练

#### Slide 18 - 小结：波的干涉与衍射核心对比

- **Audience move**: 零散记住了多个实验 → 在一张结构清晰的黑板对比表中彻底理清干涉与衍射的异同及共同本质
- **Relationships**: 干涉与衍射在现象、产生条件、条纹图样、物理本质四个维度形成严格行列 contrast 矩阵，共同汇聚到底部总括金句
- **Composition**: 中央通栏原生语义对比表格 `table/comparison_matrix` 主导板面（4 行数据 + 1 行表头，粉笔细线格、黄青双色列标），底部通栏粉笔黄手绘横框承托整节课核心金句，并作为 Morph 锚点衔接下一页课堂演练
- **Title**: 小结：波的干涉与衍射
- **Core message**: 干涉看两列相干波稳定叠加，衍射看波绕过相当尺度的障碍物；二者本质都是波的叠加，共同证明光具有波动性
- **Content**:
  - 对比表（表头：比较维度 | 波的干涉 | 波的衍射）：
    - 现象：两列相干波相遇，形成稳定的加强区与减弱区 | 波遇到障碍物或孔隙，偏离直线绕过继续传播
    - 产生条件：频率相同、相位差恒定、振动方向相同 | 障碍物或孔隙尺寸与波长相差不大（或更小）
    - 条纹图样：双缝干涉条纹等宽、等间距 | 单缝衍射中央条纹最宽最亮，两侧变窄变暗；圆孔呈同心环
    - 物理本质：都是波的叠加，是波所特有的物理现象（机械波与光波均遵循）
  - 底部金句：干涉与衍射是波独有的标志——光能发生干涉与衍射，证明光具有波动性。
- **Visualization**: `interference-diffraction-table` — `table/comparison_matrix` 原生语义对比表格
- **Native-ready**: `interference-diffraction-table=yes`
- **Fact IDs**: F001, F005, F006, F007, F008, F010
- **Motion suggestion**: 先展示对比表头与逐行结构，再点亮底部总括金句；底部金句栏标识作为 Morph 起点过渡到 Slide 19 练习提示条

#### Slide 19 - 课堂练习：动手算一算（点击显示解析）

- **Audience move**: 听懂概念 → 亲自代入路程差与波长公式独立判断，并随老师现场点击核对解题步骤
- **Relationships**: 题 1（减弱判定）与题 2（加强判定）并列形成同源 contrast 练习，题 3（声波 vs 光波过门）将衍射条件升华回真实生活；每题的粉笔按钮 link 对应隐藏解析区
- **Composition**: 上二下一经典黑板习题分区：左上题 1（天青粉笔框）、右上题 2（珊瑚粉粉笔框）、下方通栏题 3·想一想（粉笔黄框）。每道题干右下角配备醒目的粉笔互动触发按钮（`点击显示解析`，配 `hand-click` 图标），下方预留清晰解析区，包含原生 OMML 演算公式
- **Title**: 课堂练习
- **Core message**: 用路程差与半波长关系判定干涉强弱，用波长与门宽的数量级对比解释“闻其声而不见其人”
- **Content**:
  - 副标题：先独立思考演算，点击每题按钮在黑板上揭示解析
  - 题 1（路程差判减弱）：S₁、S₂ 为同相相干波源，λ = 2 m。P 到 S₁ 为 7 m、到 S₂ 为 4 m，P 点加强还是减弱？
    - 解析（由 `q1-trigger` 点击触发）：Δr = 7 m − 4 m = 3 m = (3/2)λ，是半波长的奇数倍 → 振动减弱
  - 题 2（路程差判加强）：条件同题 1。Q 到 S₁ 为 10 m、到 S₂ 为 6 m，Q 点加强还是减弱？
    - 解析（由 `q2-trigger` 点击触发）：Δr = 10 m − 6 m = 4 m = 2λ，是波长的整数倍 → 振动加强
  - 题 3 · 想一想（声与光的门宽衍射）：同样一扇 1 m 宽的门，为什么隔着门能听见屋里人说话，却看不见屋里的人？（声速 v = 340 m/s，人声频率 f ≈ 1000 Hz；可见光波长 λ ≈ 5×10⁻⁷ m）
    - 解析（由 `q3-trigger` 点击触发）：声波 λ = v/f = 340/1000 = 0.34 m，与 1 m 门宽同数量级 → 发生明显衍射；可见光 λ ≈ 5×10⁻⁷ m，比门窄百万倍 → 几乎沿直线传播。结论：是否明显衍射只看障碍物尺寸与波长之比！
- **Mathematical content**:
  - \Delta r = 7 - 4 = 3 = \frac{3}{2}\lambda
  - \Delta r = 10 - 6 = 4 = 2\lambda
  - \lambda = \frac{v}{f} = \frac{340}{1000} = 0.34\ \mathrm{m}
  - \lambda \approx 5 \times 10^{-7}\ \mathrm{m}
- **Fact IDs**: F002, F006, F011
- **Motion suggestion**: 承接 Slide 18 提示标识 Morph 进入本页；初始仅显示三道题干与三个“点击显示解析”按钮，每题解析严格绑定对应 `trigger_shape` 按钮，供老师授课时按需点开

#### Slide 20 - 课后思考与下课

- **Audience move**: 完成本节验收 → 带着三个贴近生活与下一章前沿的延伸问题走出教室，建立持续探究兴趣
- **Relationships**: 三道课后思考题形成由本课公式延伸至工程应用与下节前沿的递进 order，右下呼应封面双源水波纹样收束全课
- **Closing impact**: 带着“换紫光条纹怎样变、镜头增透膜为何发紫、光为何还有粒子性”三个真问题衔接下节课《光的偏振与波粒二象性》（Reference 构图：左侧三道有序思考题板书，右侧手绘粉笔收尾双源水波弧与楷书“下课！”黑板落款）
- **Composition**: 呼应封面气质的呼吸感黑板收束页：左侧三道带编号粉笔思考题与下节预告，右侧大幅简约双源波纹回响与楷书“下课！”落款
- **Title**: 课后思考 · 带着问题离开教室
- **Core message**: 从水波规律出发，已经叩开光学波动之门；带着三个延伸问题迎接下节课《光的偏振与波粒二象性》
- **Content**:
  - 思考 1（公式迁移）：如果把杨氏双缝实验中的红光（≈ 700 nm）换成紫光（≈ 400 nm），屏上条纹间距 Δx 会变宽还是变窄？
  - 思考 2（薄膜应用）：为什么高档相机镜头表面在灯光下常泛着淡淡的蓝紫色或淡绿色？（提示：增透膜与绿光反射相消）
  - 思考 3（下节悬念）：干涉与衍射证明光具有波动性，但既然光是波，又怎么解释后面将学到的“光电效应”？
  - 下节预告：光的偏振 · 光的电磁说与波粒二象性
  - 黑板落款：下课！
- **Fact IDs**: F010, F011, F018
- **Motion suggestion**: 三道课后思考题依次浮现，最后淡入右下楷书“下课！”与粉笔水波收束

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 面向高中物理一线课堂的简体中文口语化教师讲稿，严守调研事实基线与杨氏实验年代（1801 理论 / 1803 实验），涵盖概念引入、黑板演示节奏、易错点追问、泊松亮斑课堂故事渲染、以及练习页点击揭示解析的互动提示；不在讲稿中念出图片版权署名文字。
- **Total duration**: 约 35–40 分钟（标准一节高中物理课，每页约 1.5–2 分钟讲授与互动）
- **Notes style**: 亲切自然、启发式课堂讲授与师生问答节奏
- **Presentation purpose**: 面向高中课堂分步讲授“波的干涉与衍射”，从机械水波平滑过渡到光的波动性，并完成当堂概念归纳与互动演练。
