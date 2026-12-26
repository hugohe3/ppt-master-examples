<!-- ppt-master-schema: design-spec/v1 -->
# 波的干涉与衍射 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 波的干涉与衍射（高中物理 4:3 黑板课堂课件） |
| Canvas Format | PPT 4:3 (1024×768) |
| Outline Mode | planned |
| Page Count | 20 |
| Primary Language | zh-CN |
| Target Audience | 高中物理选修（机械波与光学）课堂学生与任课教师 |
| Communication Intent | 按从可见机械波（水波槽）推向光的波动本性（双缝、单缝、泊松亮斑、薄膜干涉）的课堂推理主线，循序渐进建立叠加、干涉与衍射的物理图景与定量判据，并以对比小结与互动演算完成当堂巩固。 |
| Desired Audience Outcome | 学生能够运用叠加原理与路程差公式判别干涉强弱、用波长与孔隙/障碍物尺寸比解释明显衍射、理解四大经典光学实验如何证实光的波动性，并独立求解随堂练习。 |
| Core Message / Ask / Action | 干涉与衍射是波独有的标志——从水波槽到光的双缝、单缝、泊松亮斑与薄膜干涉，皆由波的叠加与路程差统一支配，是光具有波动性的铁证。 |
| Delivery Context | 高中物理 4:3 教室投影教师随堂授课，兼作学生课后黑板笔记复习讲义 |
| Artifact Afterlife | 供教师日常重复授课编辑公式/图表/表格，及学生课后复习自查 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user explicit |
| Custom Animations | enabled — user explicit |
| Narration Audio | disabled — default |
| Required Coverage | 完整覆盖 20 页 4:3 高中物理黑板课堂教学内容（叠加→水波与路程差干涉→衍射与惠更斯原理→杨氏双缝/单缝光强/泊松亮斑/薄膜干涉→对比小结与 3 题随堂互动演算）；完整落地 4 项原生能力（P04/P08/P14 原生 OMML 公式、P15 原生双缝 vs 单缝相对光强折线图、P18 原生 4×3 黑板对比表、P19 三组 onClick 点击显示解析）；仅复用 6 幅预置物理实拍/史料图且保持原始宽高比不裁切失真。 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 4:3 |
| viewBox | `0 0 1024 768` |

## III. Visual Theme

### Theme Style
- **Mode**: instructional
- **Visual style**: chalkboard

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #1B3127 | Deep slate-green classroom chalkboard canvas |
| Secondary background | #213B2F | Secondary chalk panel and framed board surface |
| Primary | #F4F3EB | Crisp chalk-white titles, board frames, and primary structural marks |
| Accent | #F2D06B | Chalk-yellow highlights, constructive antinodes, and key formulas |
| Secondary accent | #7CCCE5 | Chalk-cyan wave crests, optical rays, and primary series |
| Tertiary accent | #F08A7E | Chalk-coral troughs, nodal lines, warnings, and contrast emphasis |
| Body text | #F4F3EB | High-contrast chalk-white primary copy |
| Secondary text | #C5D6CC | Powdery chalk-sage captions, annotations, and metadata |
| Divider | #4C6B5B | Subtle chalk-dust hairlines, grid rules, and panel borders |

## IV. Typography System

- **Title stack**: Arial, Microsoft YaHei
- **Body stack**: Arial, Microsoft YaHei
- **Quote stack**: Cambria, KaiTi
- **Data stack**: Consolas, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 92 |
| Cover title | 54 |
| Chapter title | 44 |
| Title | 34 |
| Quote | 26 |
| Subtitle | 22 |
| Body | 20 |
| Annotation | 16 |
| Footnote | 14 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| 15 | chart | line_chart | 对比双缝干涉 cos²(πu) 与单缝衍射 sinc²(πu) 在 u ∈ [-2.5, 2.5] 区间的相对光强分布 |
| 18 | table | comparison_matrix | 四维度（现象/产生条件/条纹图样/物理本质）并排对比波的干涉与波的衍射 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| ripple_interference.jpg | 水波槽双振源实拍干涉照片（亮斑加强区与灰暗平静节线） | no-crop | user | Existing |
| young_sketch.jpg | 托马斯·杨手绘双源波面干涉原稿（标注 A/B 与 C/D/E/F） | no-crop | user | Existing |
| double_slit_fringes.jpg | 红光激光双缝干涉实拍图（图：Yuri Filippov / Wikimedia / CC BY 4.0） | no-crop | user | Existing |
| single_slit_diffraction.jpg | 激光单缝衍射随缝宽变化实拍图（b/λ=1000 至 1；图：MikeRun / Wikimedia / CC BY-SA 4.0） | no-crop | user | Existing |
| arago_spot.jpg | 泊松亮斑/阿拉果斑实拍照片（圆盘影心亮斑；图：Aleksandr Berdnikov / Wikimedia / CC BY-SA 4.0） | no-crop | user | Existing |
| soap_bubble_film.jpg | 肥皂膜薄膜干涉彩色条纹微距实拍照片 | no-crop | user | Existing |

## IX. Content Outline

### Part 0: 课程导入

#### Slide 01 - 封面：波的干涉与衍射
- **Audience move**: 用课堂黑板直觉发问激发好奇心，明确本课从可见水波推演到光的波动性的主线。
- **Relationships**: order(水波槽直觉 → 光的波动本性)
- **Rhythm**: anchor
- **Title**: 波的干涉与衍射
- **Cover impact**: 黑板粉笔双源波面干涉手绘图与两个直指核心的物理发问并置，瞬间建立真实物理课堂沉浸感。
- **Core message**: 从肉眼可见的水波出发，揭示两列波相遇与绕过障碍物的普适规律，进而证实光的波动本性。
- **Content**: 副标题「高中物理 · 机械波与光的波动性」；两个核心发问：「两列波相遇时会发生什么？」「波为什么能绕过障碍物？」；课程跨越主线：从看得见的水波槽推向光的波动本性；右侧黑板粉笔画呈现双振源实线波峰、虚线波谷与亮黄色加强点阵。

#### Slide 02 - 课程路线图
- **Audience move**: 让学生一览全课 20 页的知识推进脉络，先建立机械波基础，再跃迁至光学实证与当堂练习。
- **Relationships**: order(机械波阶段 [Ⅰ叠加, Ⅱ干涉, Ⅲ衍射] → 光学验证阶段 [Ⅳ光也是波] → 对比小结与互动练习)
- **Rhythm**: anchor
- **Title**: 本课学习路线图
- **Hyperlinks**: Ⅰ 波的叠加 (#slide-3); Ⅱ 波的干涉 (#slide-5); Ⅲ 波的衍射 (#slide-10); Ⅳ 光也是波 (#slide-13); 黑板对比小结 (#slide-18); 随堂互动练习 (#slide-19); 课后思考延伸 (#slide-20)
- **Core message**: 先看机械波建规律，再看光学实验验本质，最后通过对比总结与演算内化判据。
- **Content**: 机械波阶段（Ⅰ 波的叠加 P03–04；Ⅱ 波的干涉 P05–09；Ⅲ 波的衍射 P10–12）→ 光学验证阶段（Ⅳ 光也是波 P13–17：杨氏双缝、单缝光强、泊松亮斑、薄膜干涉）→ 综合收束阶段（P18–20：黑板对比小结表 + 3 道互动随堂练习 + 3 道课后思考题）。

### Part 1: Ⅰ 波的叠加原理

#### Slide 03 - 章节页 Ⅰ：波的叠加原理
- **Audience move**: 用台球碰撞的日常直觉制造认知冲突，引入波与粒子相遇行为的根本差异。
- **Relationships**: contrast(机械波迎面相遇 vs 台球弹性碰撞)
- **Rhythm**: anchor
- **Title**: Ⅰ 波的叠加原理
- **Core message**: 两列波迎面相遇不会像台球那样撞飞，而是彼此穿过并叠加。
- **Content**: 章节序号 Ⅰ；核心课堂发问：「两列波迎面相遇之后，各自还会改变原来的形状和速度吗？会像两颗台球那样撞飞吗？」；配粉笔手绘两列波脉冲沿弹性绳相向传播示意图。

#### Slide 04 - 独立传播与矢量叠加
- **Audience move**: 通过三阶段直观图示与定量矢量公式，掌握叠加原理与峰谷叠加规律。
- **Relationships**: order(相遇前 → 相遇瞬间合位移 → 相遇后保持原状); contrast(峰+峰增强 vs 峰+谷抵消)
- **Rhythm**: dense
- **Title**: 独立传播与矢量叠加
- **Core message**: 两列波相遇后各自保持原状独立传播，重叠区域内质点总位移等于各列波单独引起位移的矢量和。
- **Mathematical content**: y = y_1 + y_2
- **Content**: 左侧三阶段动态过程示意（① 相遇前各自匀速相向传播 → ② 相遇瞬间波峰叠加合位移增大 → ③ 相遇后互不干扰、波形与速度不变）；右侧两条基本规律（独立传播原理、波的叠加原理）+ 原生 OMML 公式 y = y_1 + y_2 + 两种典型情形（同向波峰+波峰→振幅增强；反向波峰+波谷→振幅抵消）。

### Part 2: Ⅱ 波的干涉

#### Slide 05 - 章节页 Ⅱ：波的干涉
- **Audience move**: 从单次脉冲过渡到持续周期双振源，引出稳定干涉花纹的课堂悬念。
- **Relationships**: none
- **Rhythm**: anchor
- **Title**: Ⅱ 波的干涉
- **Core message**: 两个同频持续振动的波源在水面相遇，不会乱成一团，而是形成稳定的加强与减弱分布。
- **Content**: 章节序号 Ⅱ；核心发问：「同一振动器驱动双针头同频持续发波，水面会乱成一团还是出现稳定花纹？」；配双针头同步振源发波粉笔示意草图。

#### Slide 06 - 水波槽实拍观察
- **Audience move**: 用真实水波槽干涉照片将抽象波面具象化，明确加强区与平静节线的视觉特征。
- **Relationships**: membership(水波干涉实拍: 亮斑带=加强区, 灰暗节线=减弱区)
- **Rhythm**: breathing
- **Title**: 水波槽里的稳定花纹
- **Images (binding)**: ripple_interference.jpg
- **Core message**: 频率相同的两列波叠加，使某些区域振动始终加强、另一些区域始终减弱，形成稳定干涉图样。
- **Content**: 左侧高清展示水波槽双振源实拍图 ripple_interference.jpg（完整原比例不裁切），标注亮斑带（振动加强区）与灰暗节线（振动减弱区）；右侧给出波的干涉定义及课堂观察三要点：1. 同步双源持续发波；2. 亮斑带水面剧烈起伏；3. 灰暗平静节线空间位置固定不动。

#### Slide 07 - 干涉图样的几何解码
- **Audience move**: 将实拍图景转化为同心波峰/波谷圆的几何模型，纠正“加强点永远停在波峰”的典型误区。
- **Relationships**: contrast(加强连线 Δr=0/λ, A=A₁+A₂ vs 减弱节线 Δr=λ/2, A=|A₁-A₂|)
- **Rhythm**: dense
- **Title**: 干涉图样的几何解码
- **Core message**: 峰峰或谷谷相遇构成加强连线（振幅 A₁+A₂），峰谷相遇构成减弱节线（振幅 |A₁−A₂|），加强点仍在大幅简谐振动。
- **Content**: 左侧黑板几何波面图：双振源 S₁、S₂ 发出同心实线圆（波峰，间距 λ）与虚线圆（波谷，与邻峰间距 λ/2），高亮标出中央加强线 Δr=0、次级加强连线 Δr=λ 与减弱节线 Δr=λ/2；右侧呈现振幅判据 A=A₁+A₂ 与 A=|A₁−A₂|，并重点突出易错辨析：加强点不是静止在波峰不动，而是仍在峰谷间做最大振幅的简谐振动。

#### Slide 08 - 路程差定量判据
- **Audience move**: 建立以波程差 Δr 为核心的高中物理定量判据，掌握同相与反相波源的判定法则。
- **Relationships**: contrast(同相振动加强 Δr=kλ vs 同相振动减弱 Δr=(2k+1)λ/2)
- **Rhythm**: dense
- **Title**: 路程差定量判据
- **Core message**: 对同相相干波源，空间任意点到两波源的路程差是波长的整数倍时加强，半波长的奇数倍时减弱。
- **Mathematical content**: \Delta r = |r_1 - r_2|; \Delta r = k\lambda\ (k=0,1,2,\dots); \Delta r = (2k+1)\frac{\lambda}{2}\ (k=0,1,2,\dots)
- **Content**: 上部几何模型从 S₁、S₂ 到 P 点截出路程差 Δr = |r₁ − r₂| 并以原生 OMML 呈现；下部并列给出同相波源振动加强公式 \Delta r = k\lambda (k=0,1,2,\dots) 与振动减弱公式 \Delta r = (2k+1)\frac{\lambda}{2} (k=0,1,2,\dots)（均为原生 OMML 公式），底部特别注明：若两波源起振方向完全相反（反相），加强与减弱条件互换。

#### Slide 09 - 相干三条件与分波前法
- **Audience move**: 解释为何日常两盏台灯无法干涉，引出“单源分光”这一实验破局巧思。
- **Relationships**: membership(相干三条件: 频率相同, 相位差恒定, 振动方向相同); contrast(两盏普通台灯反例 vs 单缝+双缝分波前破局)
- **Rhythm**: dense
- **Title**: 相干三条件与分波前法
- **Core message**: 产生稳定干涉必须满足相干三条件；普通独立光源相位随机跳变，需用“单光源→单缝→双缝”复制同一列波。
- **Content**: 上半部列出相干波三条件（频率相同、相位差恒定、振动方向相同）；左下反例解析：两盏普通台灯各原子发光相位随机跳变，干涉花纹瞬息万变无法观察；右下分波前法光路示意：单光源经单缝 S 形成线光源，再照亮双缝 S₁、S₂，将同一列波一分为二获得严格相干光。

### Part 3: Ⅲ 波的衍射

#### Slide 10 - 章节页 Ⅲ：波的衍射
- **Audience move**: 借“闻其声而不见其人”的生活谜题切换篇章，引出波绕过障碍物传播的现象。
- **Relationships**: contrast(声波绕过院墙传播 vs 光波被院墙阻挡)
- **Rhythm**: anchor
- **Title**: Ⅲ 波的衍射
- **Core message**: 波能绕过障碍物或通过狭缝继续传播，这种现象称为波的衍射。
- **Content**: 章节序号 Ⅲ；核心发问：「为什么隔着院墙能听见别人说话，却看不见墙后面的人？」；配粉笔手绘院墙两侧声波绕射与光直线受阻对比示意图。

#### Slide 11 - 明显衍射条件
- **Audience move**: 通过宽、中、窄三组狭缝波面对比，建立“尺寸与波长比值决定衍射明显程度”的核心判断。
- **Relationships**: order(宽缝 a≫λ → 中缝 a≈λ → 窄缝 a<λ)
- **Rhythm**: dense
- **Title**: 发生明显衍射的条件
- **Core message**: 只有障碍物或孔隙尺寸与波长相差不大或更小时，才会出现明显衍射；缝越窄衍射越明显但透过能量减少。
- **Content**: 三组狭缝波面对比图解：① 宽缝 a ≫ λ，波近似直线传播，后方阴影边界清晰；② 中缝 a ≈ λ，波前明显向两侧弯曲；③ 窄缝 a < λ，波面近似以半圆形向各方向散开；底部总结明显衍射规律及能量权衡（缝越窄衍射越显著，但透过狭缝的波能量相应减少）。

#### Slide 12 - 惠更斯原理与圆孔衍射
- **Audience move**: 从子波包络的微观几何机制理解衍射成因，并自然延伸至圆孔爱里斑。
- **Relationships**: order(波前皆子波源 → 共同包络定新波前 → 边缘子波向阴影区扩散绕射)
- **Rhythm**: dense
- **Title**: 惠更斯原理：波为什么会拐弯？
- **Core message**: 波前上每一点都是新的球面子波源，边缘子波向几何阴影区传播并共同包络成弯曲的新波前。
- **Content**: 左侧放大粉笔图解：平面波抵达狭缝，缝内多个子波源发出重叠半圆子波，外切黄色包络线自然弯曲进入阴影区；右侧三步逻辑解释（1. 波前上每一点都是次级子波源；2. 各子波的共同包络面决定下一时刻的新波前；3. 狭缝边缘子波没有外侧波抵消，直接向阴影区扩散绕射）；右下附圆孔衍射同心圆环（爱里斑）小示意。

### Part 4: Ⅳ 光也是波

#### Slide 13 - 章节页 Ⅳ：光也是波
- **Audience move**: 将前面建立的机械波判据全面迁移到光学历史，预告 19 世纪初确立光波动说的三大铁证。
- **Relationships**: order(1801/1803 杨氏双缝 → 1817–1818 单缝衍射与泊松亮斑 → 薄膜干涉与增透膜)
- **Rhythm**: anchor
- **Title**: Ⅳ 光也是波
- **Hyperlinks**: 1801/1803 杨氏双缝干涉 (#slide-14); 1817–1818 单缝衍射与泊松亮斑 (#slide-15); 薄膜干涉与增透膜 (#slide-17)
- **Core message**: 19 世纪初三场决定性实验让光展现出与水波完全相同的干涉与衍射特征，奠定了光的波动说。
- **Content**: 章节序号 Ⅳ；三条关键里程碑时间线：1801/1803 托马斯·杨双缝实验首次测出可见光波长（红光 ≈700 nm、紫光 ≈400 nm）；1817–1818 法兰西学术院竞赛中的单缝衍射与泊松亮斑；日常生活与精密光学中的薄膜干涉与镜头增透膜。

#### Slide 14 - 杨氏双缝干涉
- **Audience move**: 结合杨氏原始手稿、激光实拍与条纹间距公式，定量领会光波波长之微小与波动说之伟大胜利。
- **Relationships**: link(双缝光路几何 [d, L, λ] → 条纹间距 Δx = Lλ/d); link(杨氏原稿 + 红光激光实拍 → 测定可见光波长)
- **Rhythm**: dense
- **Title**: 杨氏双缝干涉与光波长的测定
- **Images (binding)**: young_sketch.jpg; double_slit_fringes.jpg
- **Mathematical content**: \Delta x = \frac{L\lambda}{d}
- **Core message**: 杨氏双缝实验首次展示等间距明暗光干涉条纹，并由 Δx = Lλ/d 测得可见光波长在 400–700 nm 量级。
- **Content**: 展示托马斯·杨双源波面手稿原图 young_sketch.jpg 与红光激光双缝干涉实拍 double_slit_fringes.jpg（图：Yuri Filippov / Wikimedia / CC BY 4.0，均保持原比例不裁切）；配双缝光路图（缝距 d、缝屏距 L、条纹间距 Δx）与原生 OMML 公式 \Delta x = \frac{L\lambda}{d}；核心史实：首次测得红光 ≈ 700 nm（约 1/36000 英寸）、紫光 ≈ 400 nm，比一根头发丝细上百倍。

#### Slide 15 - 光的单缝衍射与光强分布
- **Audience move**: 借助单缝衍射实拍与精确数学光强曲线，直观区分单缝衍射与双缝干涉条纹宽度和亮度的本质差异。
- **Relationships**: contrast(双缝干涉等宽等亮 cos²(πu) vs 单缝衍射中央宽亮、侧峰骤降 sinc²(πu))
- **Rhythm**: dense
- **Title**: 光的单缝衍射与相对光强分布
- **Images (binding)**: single_slit_diffraction.jpg
- **Native-ready**: p15-intensity-chart=yes
- **Core message**: 单缝衍射中央亮纹宽约为两侧亮纹的 2 倍，且第一侧峰光强骤降至 4.6%，与双缝等宽等亮截然不同。
- **Content**: 上部展示激光单缝衍射随 b/λ 变化实拍图 single_slit_diffraction.jpg（图：MikeRun / Wikimedia / CC BY-SA 4.0，原比例不裁切）及三大单缝特征（中央亮纹宽 ≈ 两侧 2 倍；第一侧峰光强仅 4.6%；圆孔衍射呈同心圆环）；下部为原生可编辑折线图，在 u ∈ [-2.5, 2.5] 区间按精确采样点对比双缝干涉相对光强 cos²(πu) 与单缝衍射相对光强 sinc²(πu)。

#### Slide 16 - 泊松亮斑：试图证伪反成铁证
- **Audience move**: 用法兰西学术院三幕科学史戏剧与震撼实拍，展示波动理论惊人的定量预言力。
- **Relationships**: order(第一幕 菲涅尔提交论文 → 第二幕 泊松推导影心亮斑试图证伪 → 第三幕 阿拉果实拍证实)
- **Rhythm**: dense
- **Title**: 泊松亮斑：物理学史上最精彩的反转
- **Images (binding)**: arago_spot.jpg
- **Core message**: 绕过不透明圆盘边缘各点的衍射光到达几何影心路程完全相等（Δr=0），干涉加强形成清晰的泊松亮斑。
- **Content**: 左侧三幕科学戏剧：1817–1818 法兰西学术院光学竞赛中，菲涅尔提交光的波动理论论文 → 评委泊松根据其方程推导出“圆盘几何影心应出现亮斑”，以此作为荒谬推论试图证伪 → 评委会主席阿拉果立即开展实验，在圆盘影子正中心拍到清晰亮斑；物理解释：圆盘边缘各点到影心等距 Δr=0 干涉加强；右侧完整展示 1:1 实拍图 arago_spot.jpg（图：Aleksandr Berdnikov / Wikimedia / CC BY-SA 4.0）并精准指向中心亮斑。

#### Slide 17 - 薄膜干涉与生活应用
- **Audience move**: 将波动光学带回日常视野，讲明肥皂泡五彩斑斓的物理成因及镜头增透膜等现代光学应用。
- **Relationships**: link(上下表面双反射光 ①② 相干叠加 → 随膜厚 d 变化的彩色条纹与光学应用)
- **Rhythm**: dense
- **Title**: 薄膜干涉：肥皂泡为何五彩斑斓？
- **Images (binding)**: soap_bubble_film.jpg
- **Core message**: 薄膜上下表面反射的两束同源光相干叠加，膜厚随位置变化使不同色光分别加强，呈现绚丽彩色条纹。
- **Content**: 左侧绘制黑板薄膜双反射光路图（膜厚 d，入射光在上下表面分别反射形成同源相干光 ① 与 ② 叠加）；右侧高清展示肥皂膜微距实拍图 soap_bubble_film.jpg（原比例不裁切），阐释肥皂泡因重力厚度不均呈五彩条纹，并列出三大应用：精密测厚与测折射率、相机镜头增透膜、光学窄带滤光器。

### Part 5: 总结巩固与随堂互动

#### Slide 18 - 干涉与衍射对比小结
- **Audience move**: 通过四维度原生对比表格收束整课知识体系，沉淀“干涉与衍射是波独有标志”的核心金句。
- **Relationships**: contrast(波的干涉 vs 波的衍射: 现象, 产生条件, 条纹图样, 物理本质)
- **Rhythm**: dense
- **Title**: 黑板小结：波的干涉 vs 波的衍射
- **Native-ready**: p18-comparison-table=yes
- **Core message**: 干涉与衍射形式有别但本质同源（皆为波的叠加），二者共同构成光具有波动性的铁证。
- **Content**: 主体为原生可编辑 4×3 黑板对比表格，沿「现象 / 产生条件 / 条纹图样 / 物理本质」四个维度清晰对照「波的干涉」与「波的衍射」；底部粉笔黄边框醒目呈现整课金句：「干涉与衍射是波独有的标志——光能发生干涉与衍射，正是光具有波动性的铁证。」

#### Slide 19 - 互动随堂练习（点击显示解析）
- **Audience move**: 让学生先独立思考演算，再由教师课堂点击逐题揭示解析，即时检验路程差判据与衍射尺度比。
- **Relationships**: membership(随堂练习三题: 题1 路程差减弱, 题2 举一反三加强, 题3 闻其声不见其人)
- **Rhythm**: dense
- **Title**: 随堂互动练习：算一算、辨一辨
- **Core message**: 牢记“路程差与波长比判干涉强弱，尺寸与波长比判衍射是否明显”两把金钥匙。
- **Motion suggestion**: 3 组独立原生 onClick 交互触发：分别点击题 1、题 2、题 3 的「点击显示解析」触发条，逐个淡入显示下方分离的解析面板。
- **Content**: 三道并列演算题，每题下方配独立可点击触发条「点击显示解析」及纵向间距 >= 18px 的分离解析框：题 1（λ=2 m，r₁=7 m，r₂=4 m → Δr=3 m=3λ/2，半波长奇数倍，振动减弱）；题 2（λ=2 m，r₁=10 m，r₂=6 m → Δr=4 m=2λ，波长整数倍，振动加强）；题 3（门宽 1 m，声速 v=340 m/s、f≈1000 Hz，可见光 λ≈5×10⁻⁷ m → 声波 λ=0.34 m 与门宽同量级明显衍射，光波窄百万倍直线传播；是否明显衍射只看尺寸与波长比值）。

#### Slide 20 - 课后思考与下课预告
- **Audience move**: 留下三道启发式探究问题延伸课后思考，平滑衔接下节课光的偏振与波粒二象性。
- **Relationships**: order(思考1 波长与条纹间距 → 思考2 增透膜色泽 → 思考3 波动性与粒子性统一 → 下节课预告)
- **Rhythm**: breathing
- **Title**: 课后思考与延伸预告
- **Core message**: 带着波长影响、增透膜色泽与波粒之谜离开课堂，迎接下一节对光本性的更深探索。
- **Content**: 三道分层课后思考题：① 若把杨氏双缝中的红光（700 nm）换成紫光（400 nm），屏上条纹间距 Δx 会变宽还是变窄？② 高档相机镜头表面为何常常泛出淡淡的紫色或绿色光泽？③ 本课证实了光的波动性，它与后续「光电效应」揭示的光的粒子性该如何统一？底部黑板槽预告：下节课——光的偏振 · 光的电磁说与波粒二象性。

## Forbidden

- No AI-generated images (user)
- No image cropping or aspect-ratio distortion on the 6 supplied physics photographs and sketches (user)
- No corporate chrome or commercial decorative cards (user)
