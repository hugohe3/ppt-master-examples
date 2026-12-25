<!-- ppt-master-schema: design-spec/v1 -->
# 傅里叶变换：把信号拆成频率 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 16_rebuild_fourier_transform_43_20261225 |
| Canvas Format | PPT 4:3 (1024×768) |
| Outline Mode | planned |
| Page Count | 15 |
| Primary Language | zh-CN |
| Target Audience | 有高中数学基础的大学新生与工程技术人员 |
| Communication Intent | 公开课讲授傅里叶变换的直觉、数学推导、快速算法与工程应用，以 PowerPoint 原生可编辑公式为主角 |
| Desired Audience Outcome | 理解波形分解为频率分量的物理与几何直觉，掌握级数、连续变换、卷积定理、DFT 与 FFT 核心公式及四大工程映射 |
| Core Message / Ask / Action | 傅里叶变换用正交投影把信号拆成频率，借卷积定理化滑动积分为逐点相乘，并借 FFT 成为现代数字工程的底层引擎 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Required Coverage | 和弦叠加直觉与热传导历史起源（1807/1811/1822）；正交投影系数、方波吉布斯现象与 T→∞ 连续极限；连续变换对、五大经典变换对、三大运算性质与卷积定理；香农采样定理、DFT 与 Cooley-Tukey FFT 复杂度跃迁与蝶形分解；JPEG/MRI/Wi-Fi/音频均衡四大工程应用与权威公开文献 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 4:3 |
| viewBox | `0 0 1024 768` |

## III. Visual Theme

### Theme Style
- **Mode**: instructional
- **Visual style**: custom
- **Visual Style References**: editorial, swiss-minimal
- **Visual Style Behavior**: Scientific-journal and university lecture handout aesthetic on crisp projection white, structured by fine hairline dividers, pale ledger formula bands anchored by a 3px Prussian blue left accent bar, sharp rectangular geometry, serif display headings paired with crisp sans-serif annotations, and restrained semantic teal (time domain) vs brick-red (frequency domain) color coding.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FFFFFF | Crisp projection white canvas |
| Secondary background | #F2F4F7 | Pale ledger formula bands and structured data strips |
| Primary | #123B63 | Prussian blue primary structural color and 3px left formula accent bar |
| Accent | #C2452D | Brick-red frequency-domain highlight and spectral accent |
| Secondary accent | #2E7D7B | Teal time-domain waveform and signal highlight |
| Body text | #1B2027 | High-contrast ink body copy |
| Secondary text | #5A6472 | Muted slate annotations, labels, and source lines |
| Divider | #D6DBE1 | Fine hairline rules and academic table borders |

## IV. Typography System

- **Title stack**: SimSun, Cambria, serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 18 |
| Title | 30 |
| Subtitle | 20 |
| Annotation | 15 |
| Footnote | 13 |

## V. Layout Principles

- Maintain balanced 4:3 academic cadence across all 15 slides: section eyebrow + declarative sentence title, concise intuition/context, prominent native OMML formula ledger band (`#F2F4F7` with `3px` `#123B63` left bar), visual derivation/waveform/chart/table evidence, engineering reading, and clean bottom academic source line without floating sparse boxes or dead whitespace voids.
- Enforce sharp-cornered print discipline (`0px` corner radius) and flat elevation without drop shadows or glossy cards; encode time domain consistently in teal `#2E7D7B` and frequency domain in brick-red `#C2452D`.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/music | 和弦与声学直觉 |
| tabler-outline/wave-sine | 纯正弦波与连续时域信号 |
| tabler-outline/wave-square | 方波合成与奇次谐波 |
| tabler-outline/flame | 热传导物理起源 |
| tabler-outline/math-function | 函数变换与算子 |
| tabler-outline/math-pi | 周期、角频率与数学常数 |
| tabler-outline/chart-bar | 频谱柱图与复杂度数据对比 |
| tabler-outline/book | 权威教材与学术参考文献 |
| tabler-outline/cpu | 离散计算与数字信号处理器 |
| tabler-outline/bolt | FFT 快速分治加速 |
| tabler-outline/photo | JPEG 图像分块压缩 |
| tabler-outline/brain | MRI 医学成像与 k 空间 |
| tabler-outline/wifi | Wi-Fi OFDM 多载波通信 |
| tabler-outline/adjustments | 音频均衡器与频域滤波 |
| tabler-outline/click | 交互式点击推导提示 |
| tabler-outline/layers-linked | 卷积与时频域对偶映射 |
| tabler-outline/link | 外部学术文献可点击超链接 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P05 | chart | chart/column_chart | 方波前五阶奇次谐波幅度柱状图（k=1,3,5,7,9） |
| P08 | table | table/record_table | 五大经典连续傅里叶变换对三线学术表 |
| P12 | chart | chart/grouped_bar_chart | 直接 DFT 与 FFT 在 N=256/512/1024 下的复数乘加次数对比图 |
| P14 | table | table/comparison_matrix | JPEG/MRI/Wi-Fi/音频均衡四大工程应用参数与机理矩阵表 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_wave_band.jpg | 复杂时域波形经正弦分量拆解为离散频谱的三联科学横幅插画 | no-crop | user | Existing |

## IX. Content Outline

### Part 1: 直觉与历史起点

#### Slide 01 - 傅里叶变换：把信号拆成频率

- **Audience move**: 建立公开课的问题悬念与严谨学术基调，让听众一眼看懂“波形→正弦→频谱”的核心主题。
- **Relationships**: order: 复合时域波形 → 正弦分量拆解 → 频域幅值谱
- **Rhythm**: anchor
- **Title**: 傅里叶变换：把信号拆成频率
- **Core message**: 一段复杂信号背后的秘密，隐藏在它所包含的各个正弦频率分量之中。
- **Cover impact**: 顶部展示清晰三联科学波形-正弦-频谱横幅 `cover_wave_band.jpg`，下方以普鲁士蓝重线引出大字宋体主标题、副标题“一个和弦里有几个正弦波？”及原生可编辑公式/图表讲义标注。
- **Images (binding)**: cover_wave_band.jpg
- **Content**: 主标题“傅里叶变换：把信号拆成频率”；副标题“一个和弦里有几个正弦波？”；公开课标签“数学与信号处理公开课讲义 · 4:3 原生公式版”；导读条说明全卷采用 PowerPoint 原生可编辑公式、原生图表与三线学术表，贯穿直觉、推导、算法与工程应用四段主线。
- **Composition**: 上半区无裁切呈现 `cover_wave_band.jpg` 并配以极细学术上下框线；下半区非对称双栏：左侧大字主副标题与普鲁士蓝竖条，右侧四阶段课程路线索引（直觉起源 / 级数与变换 / 性质与卷积 / FFT 与工程）。

#### Slide 02 - 一个和弦里有几个正弦波？

- **Audience move**: 从日常听觉经验切入，把“听到的混合声波”直观翻译成“正弦线性叠加”与“离散频谱柱”。
- **Relationships**: membership: 混合和弦波形由三个不同频率的纯正弦分量组成，并一一对应右侧三条频谱线
- **Rhythm**: breathing
- **Title**: 复杂波形可分解为若干纯正弦波的线性叠加
- **Core message**: 时域看到的是上下起伏的合成波形，频域看到的则是每个纯音的频率位置与振幅高度。
- **Content**: 以三音和弦作直觉引入（公开课教学直觉模型，不作严格收敛定理陈述，Data class: scenario）：给定基频 f1、二次谐音 f2、三次谐音 f3 三个纯正弦波，叠加形成复杂合成波；右栏用三根砖红色频谱谱线标出各频率振幅，底部对比“时域视角（时间轴上的起伏）”与“频域视角（频率轴上的配方）”。
- **Mathematical content**: s(t) = A_1\sin(2\pi f_1 t + \varphi_1) + A_2\sin(2\pi f_2 t + \varphi_2) + A_3\sin(2\pi f_3 t + \varphi_3) ; s(t) = \sum_{k=1}^{3} A_k \sin(\omega_k t + \varphi_k) ; \omega_k = 2\pi f_k
- **Composition**: 顶部声明式标题 + 公式账本带；主体三段水平拆解流程（左：青绿色复合波形图；中：三层纵向堆叠纯正弦分量图并用花括号联结；右：砖红色三根离散频谱线）；底部两栏总结时域与频域的等价读法。

#### Slide 03 - 历史起源：1807→1811→1822 与热传导方程

- **Audience move**: 打破“傅里叶级数只是工程技巧”的误解，展示它从物理热传导偏微分方程中自然诞生的历史脉络。
- **Relationships**: order: 1807 手稿遇阻 → 1811 悬赏获奖 → 1822 出版《热的解析理论》；link: 热传导方程分离变量直接导出三角级数展开
- **Rhythm**: dense
- **Title**: 傅里叶级数不是工程技巧，而是解热传导方程解出来的
- **Core message**: 傅里叶为求解金属杆温度分布提出无穷三角级数，高频空间波动在热扩散中按指数率先衰减。
- **Content**: 傅里叶（Jean-Baptiste Joseph Fourier, 1768–1830）研究热传导时提出无穷三角级数展开函数：1807 年 12 月向法兰西研究院提交《Sur la propagation de la chaleur》手稿，因拉格朗日质疑三角级数处理方式未获发表；1811 年以修订稿赢得法国科学院热扩散悬赏；1822 年正式出版《Théorie analytique de la chaleur》（《热的解析理论》）。展示一维热传导方程与三角级数展开式，以及高频分量随时间加速抹平的温度演化图。Fact IDs: F001, F002
- **Mathematical content**: \frac{\partial u}{\partial t} = \alpha \frac{\partial^2 u}{\partial x^2} ; f(x) = \frac{a_0}{2} + \sum_{n=1}^{\infty}\left(a_n \cos\frac{n\pi x}{L} + b_n \sin\frac{n\pi x}{L}\right) ; u_n(x,t) \propto e^{-\alpha(n\pi/L)^2 t}\sin\frac{n\pi x}{L} ; \omega_n = \frac{n\pi}{L}
- **Composition**: 上部横向三节点历史时间轴（1807 / 1811 / 1822）配锐利箭头与史实摘要；中左双层原生公式账本（热方程 + 傅里叶三角级数）；中右展示 t=0 初始阶梯温度曲线向 t>0 平滑余弦衰减的物理示意图；底部学术出处行。
- **Motion suggestion**: Morph anchor connecting P02 sum structure to P03 infinite series ledger.

#### Slide 04 - 正交投影与积分系数

- **Audience move**: 回答“系数 a_n, b_n, c_n 怎么算出来”的核心疑问，把抽象积分公式转化为几何上的“正交筛选/向量投影”。
- **Relationships**: link: 不同频率三角基函数内积为零 → 积分相乘仅保留同频分量 → 导出实数系数与复指数系数
- **Rhythm**: dense
- **Title**: 正交性就像频率筛子，积分投影一次只留住一个谐波系数
- **Core message**: 利用不同频率正余弦函数在一周期内积为零的正交性，把信号与目标基函数相乘积分即可唯一求出对应系数。
- **Content**: 给出三角函数系在周期 [-T/2, T/2] 上的正交关系，说明 m≠n 时乘积正负面积完全抵消、仅 m=n 时贡献 T/2；由此写出直流项 a_0、余弦系数 a_n、正弦系数 b_n 以及借欧拉公式统一而成的复指数形式 c_n（ω_0 = 2π/T）。右侧绘制“同频相乘恒非负（面积累加）vs 异频相乘正负抵消（积分为零）”的对比波形示意图。
- **Mathematical content**: \int_{-T/2}^{T/2} \cos(m\omega_0 t)\cos(n\omega_0 t)\,dt = \frac{T}{2}\delta_{mn} ; a_0 = \frac{2}{T}\int_{-T/2}^{T/2} f(t)\,dt ; a_n = \frac{2}{T}\int_{-T/2}^{T/2} f(t)\cos(n\omega_0 t)\,dt ; b_n = \frac{2}{T}\int_{-T/2}^{T/2} f(t)\sin(n\omega_0 t)\,dt ; c_n = \frac{1}{T}\int_{-T/2}^{T/2} f(t)e^{-in\omega_0 t}\,dt
- **Composition**: 左侧 58% 纵向排布正交基恒等式与三组实系数 + 复指数系数账本块，用花括号将实数系数归并至复指数 c_n；右侧 38% 上下对照“同频共振积分 > 0”与“异频抵消积分 = 0”几何面积图，底部附欧拉公式统一说明。
- **Motion suggestion**: Morph partner to P05 periodic harmonic spectrum.

### Part 2: 从级数到连续变换

#### Slide 05 - 方波合成与吉布斯现象

- **Audience move**: 用最经典的方波算例验证傅里叶级数的重建能力，并揭示不连续跳变点处不可消除的吉布斯过冲现象。
- **Relationships**: link: 奇次谐波 1/k 幅度衰减（左原生柱图）→ 有限项叠加逐步逼近方波但在跳变沿保留 ~9% 过冲（右几何曲线）
- **Rhythm**: dense
- **Title**: 方波只需奇次谐波叠加，但在跳变沿必然留下约 9% 的吉布斯过冲
- **Core message**: 奇对称方波的偶次谐波全为零，奇次谐波振幅按 4/(kπ) 缓慢衰减，使截断叠加在间断点附近始终保留约 8.95% 过冲。
- **Native-ready**: harmonic-amplitudes=yes
- **Content**: 展示单位方波的奇次谐波傅里叶级数展开，前五阶奇次谐波幅度（k=1: 1.273, k=3: 0.424, k=5: 0.255, k=7: 0.182, k=9: 0.141，按 4/(kπ) 整理计算）以原生柱状图呈现；右侧叠加绘制 N=1、N=3、N=9 三条部分和逼近曲线对比理想方波，并标注跳变沿 ~9% 吉布斯过冲与“增加项数仅压缩过冲宽度、不消除峰值高度”的结论。
- **Mathematical content**: f_{\text{sq}}(t) = \frac{4}{\pi}\sum_{k=1,3,5,\dots}^{\infty}\frac{\sin(k\omega_0 t)}{k} ; A_k = \frac{4}{k\pi}\;(k=1,3,5,7,9) ; \Delta_{\text{Gibbs}} = \frac{1}{\pi}\int_{0}^{\pi}\frac{\sin x}{x}\,dx - \frac{1}{2} \approx 8.95\%
- **Composition**: 顶部原生公式账本带；主体左右双栏等高布局：左栏放置原生可编辑柱状图 `harmonic-amplitudes`（5 根奇次谐波柱）；右栏放置自定义精细矢量波形图（理想方波虚线 + N=1/3/9 实线叠加 + 过冲放大标注）；底部工程启示条（窗函数平滑与振铃效应）。
- **Motion suggestion**: Morph pair from P05 discrete odd-harmonic stems into P06 T→∞ continuous spectrum limit.

#### Slide 06 - 从级数到积分：当周期 T → ∞

- **Audience move**: 完成本课程最关键的一次概念跃迁：解释为什么非周期信号也能拥有频谱，以及求和号为何自然演变为积分号。
- **Relationships**: order: 周期 T=T_0（稀疏离散谱线）→ T=4T_0（加密谱线）→ T→∞（连续频谱密度包络）
- **Rhythm**: breathing
- **Title**: 当周期趋向无穷大，离散谱线无限加密并汇成连续频谱密度
- **Core message**: 非周期信号可视为周期 T→∞ 的极限；谱线间距 Δω=2π/T 趋近微分 dω，傅里叶级数求和自然化为傅里叶积分。
- **Content**: 用单脉冲信号周期延拓的三阶段演化图直观展示 T 增大如何把相邻频率间隔 Δω=2π/T 压密：从稀疏谱线到密集梳状谱，最终贴合为一条连续光滑的包络曲线 F(ω)。配三步代数过渡公式，展示 c_n·T 趋于 F(ω)、求和 ∑ 变为积分 ∫，并提前预告教材间的归一化常数约定差异。Fact ID: F011
- **Mathematical content**: \Delta\omega = \frac{2\pi}{T} \xrightarrow{T\to\infty} d\omega ; T c_n = \int_{-T/2}^{T/2} f(t)e^{-in\omega_0 t}\,dt \to F(\omega) ; f(t) = \sum_{n=-\infty}^{\infty} (T c_n) e^{in\omega_0 t}\frac{\Delta\omega}{2\pi} ; f(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty} F(\omega)e^{i\omega t}\,d\omega
- **Composition**: 上半区三联递进演化面板（左 T=T_0 / 中 T=4T_0 / 右 T→∞），每 panel 上方小图画时域脉冲序列（青绿），下方画对应频谱（砖红），以锐利水平箭头串联；下半区两栏：左为四步极限推导原生 OMML 账本，右为“级数 vs 变换”核心对照摘要。

#### Slide 07 - 连续傅里叶变换对与高斯自对偶

- **Audience move**: 正式定锚全卷采用的连续傅里叶变换约定，并用“高斯↔高斯”的完美对称直观建立时频不确定性直觉。
- **Relationships**: contrast: 正变换（时域→频域，e^{-iωt}）与逆变换（频域→时域，带 1/(2π) 与 e^{+iωt}）；contrast: 窄时域高斯 ↔ 宽频域高斯
- **Rhythm**: dense
- **Title**: 正变换拆出频谱、逆变换还原波形，高斯脉冲在两域中互为镜像
- **Core message**: 先明确角频率归一化约定，再掌握正逆变换的完全对称结构以及“时域越窄、频域越宽”的倒易规律。
- **Content**: 明确声明本讲义采用 NIST DLMF 与主流工程教材常用的角频率 ω 非对称约定（正变换无前置系数，逆变换带 1/(2π)，同时提示对称 1/√(2π) 与频率 f 写法仅差常数标度，不改变物理结论）。并列呈现正变换、逆变换与高斯函数自对偶公式，底部用双曲线对照展示窄高斯脉冲（大 a）对应宽平频谱、宽高斯脉冲（小 a）对应尖锐频谱，点出时频测不准下界。Fact IDs: F010, F011, F012
- **Mathematical content**: F(\omega) = \int_{-\infty}^{\infty} f(t)e^{-i\omega t}\,dt ; f(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty} F(\omega)e^{i\omega t}\,d\omega ; \mathcal{F}\left\{e^{-at^2}\right\} = \sqrt{\frac{\pi}{a}}\,e^{-\omega^2/(4a)}\;(a>0) ; \Delta t \cdot \Delta\omega \ge \frac{1}{2}
- **Composition**: 顶部细长深蓝左竖条约定声明带；中段左右双联大号原生 OMML 账本块（左青绿标签“正变换 · 分析” vs 右砖红标签“逆变换 · 综合”，中间以双向水平预设箭头联结）；下段左侧高斯自对偶公式与不确定性不等式，右侧双组宽/窄高斯曲线直观对照图。
- **Motion suggestion**: Morph anchor bridging P07 transform pair notation into P08 five-pair catalog table.

#### Slide 08 - 五大经典傅里叶变换对

- **Audience move**: 为听众提供一张可随手查阅的“频谱字典”，记住五组基元对即可心算绝大多数工程信号的频谱轮廓。
- **Relationships**: contrast: 五组时域原函数 f(t) 与其频域像函数 F(ω) 及核心直觉特性一一对照
- **Rhythm**: dense
- **Title**: 记住五组经典变换对，就能直觉预判绝大多数信号的频谱形态
- **Core message**: 冲激、常数、矩形脉冲、高斯与单边指数构成信号分析的“元素周期表”，集中体现时域局部化与频域展宽的倒易律。
- **Native-ready**: transform-pairs-table=yes
- **Content**: 以三线学术原生表格系统对照五组经典变换对：1. 单位冲激 δ(t) ↔ 1（瞬间冲击包含全频段等幅白谱）；2. 直流常数 1 ↔ 2πδ(ω)（永不变化的信号能量全聚在零频）；3. 矩形门脉冲 rect(t/τ) ↔ τ·sinc(ωτ/2)（陡峭截断产生无限延伸旁瓣）；4. 高斯脉冲 e^{-at²} ↔ √(π/a)·e^{-ω²/(4a)}（唯一形状自对偶、无旁瓣振铃）；5. 单边指数衰减 e^{-at}u(t) ↔ 1/(a+iω)（一阶 RC 低通系统冲激响应）。下方补充五组高排版精度原生 OMML 速查条。Fact IDs: F010, F012
- **Mathematical content**: \delta(t) \leftrightarrow 1 ; 1 \leftrightarrow 2\pi\delta(\omega) ; \operatorname{rect}\!\left(\frac{t}{\tau}\right) \leftrightarrow \tau\,\operatorname{sinc}\!\left(\frac{\omega\tau}{2}\right) ; e^{-at^2} \leftrightarrow \sqrt{\frac{\pi}{a}}\,e^{-\omega^2/(4a)} ; e^{-at}u(t) \leftrightarrow \frac{1}{a+i\omega}\;(a>0) ; f(t) \xleftrightarrow{\mathcal{F}} F(\omega)
- **Composition**: 上中区 62% 放置清晰宽松的三线原生学术表格 `transform-pairs-table`（4 列：信号名称 / 时域 f(t) / 频域 F(ω) / 物理与工程直觉）；下区 26% 以 5 格等宽精细 OMML 公式条与迷你波形缩略图标呼应表格，实现原生表格可编辑性与原生公式排版精度的双重满足。

### Part 3: 运算性质与卷积定理

#### Slide 09 - 三大核心运算性质：线性、时移与调制

- **Audience move**: 说明傅里叶变换为什么好用——时域里的加权叠加、延时与载波搬移在频域都变成极简代数运算。
- **Relationships**: contrast: 线性（叠加保真）、时移（只改相位不改幅值）、调制（频谱整体搬移）三条核心性质并列展开
- **Rhythm**: dense
- **Title**: 线性、时移与调制三条性质，搭起通信与滤波的频域代数骨架
- **Core message**: 线性允许拆解后分别计算，时移仅引入线性相位旋转，调制则把基带频谱精准搬运到指定载波频道。
- **Content**: 纵向三行结构化账本带分别呈现线性、时移、调制（频移）三条性质的原生 OMML 公式；右侧对应放置三个可点击交互的直觉揭秘按钮与解析卡片（演示时点击各性质标签按钮触发对应直觉与工程读法显现：线性→多路信号互不干扰；时移→延迟 t_0 不改变振幅谱 |e^{-iωt_0}|=1，仅按斜率 -t_0 线性旋转相位；调制→乘以载波把低频语音/数据搬到高频无线信道，避免频道撞车）。Fact ID: F012
- **Mathematical content**: \mathcal{F}\{af(t)+bg(t)\} = aF(\omega)+bG(\omega) ; \mathcal{F}\{f(t-t_0)\} = e^{-i\omega t_0}F(\omega) ; \left|e^{-i\omega t_0}\right| = 1 ; \mathcal{F}\{f(t)e^{i\omega_0 t}\} = F(\omega-\omega_0) ; \mathcal{F}\{f(t)\cos(\omega_0 t)\} = \frac{1}{2}\left[F(\omega-\omega_0)+F(\omega+\omega_0)\right]
- **Composition**: 左列 58% 排布三条带普鲁士蓝左竖条的原生 OMML 性质账本；右列 38% 对应三条可点击交互卡组（顶部学术索引点击按钮 + 对应几何小图与工程读法区，作为 `trigger_shape` 交互目标）。
- **Motion suggestion**: Interactive click triggers (`trigger_shape`) on the 3 property index buttons revealing each property's intuition & engineering card.

#### Slide 10 - 卷积定理：把滑动积分变成逐点相乘

- **Audience move**: 推向全卷理论高潮——揭示傅里叶变换之所以主宰信号与系统领域的核心定理：卷积定理。
- **Relationships**: link: 时域卷积 (f*g)(t) 经正向傅里叶变换等价于频域逐点相乘 F(ω)·G(ω)，再经逆变换返回时域输出
- **Rhythm**: breathing
- **Title**: 卷积定理把时域里繁琐的滑动积分，变成频域里的逐点相乘
- **Core message**: 任何线性时不变滤波或音频均衡过程，在频域只需把信号频谱与传递函数逐频点相乘即可完成。
- **Content**: 依据 NIST DLMF §1.14 给出卷积积分与卷积定理权威表述：若 f(t) 与 g(t) 在 (-∞, ∞) 上绝对可积，则 (f*g)(t) 亦绝对可积且其傅里叶变换等于 F(ω)·G(ω)。构建经典“时域↔频域”可交换矩形闭环图：直接走上路径需做复杂反转平移积分，绕行下路径只需“正变换 → 逐点相乘 → 逆变换”。补充对偶形式及音频均衡器/LTI 系统传递函数 Y(ω)=H(ω)X(ω) 的工程解释。Fact ID: F010
- **Mathematical content**: (f * g)(t) = \int_{-\infty}^{\infty} f(\tau)\,g(t-\tau)\,d\tau ; \mathcal{F}\{f * g\}(\omega) = F(\omega)\cdot G(\omega) ; Y(\omega) = H(\omega)\,X(\omega) ; \mathcal{F}\{f\cdot g\}(\omega) = \frac{1}{2\pi}(F * G)(\omega)
- **Composition**: 中央突出一个大幅“时域—频域交换图”（顶部青绿框为时域卷积，底部砖红框为频域乘法，左右用粗实原生箭头标出 F 与 F^{-1}）；图表正中嵌普鲁士蓝重边定理焦点公式块；底部双栏分别给出对偶性质公式与音频均衡工程读法。
- **Motion suggestion**: Focal emphasis pulse on central Convolution Theorem banner; Morph transition connecting frequency-domain multiplication to P11 discrete computation.

### Part 4: 离散化与快速算法

#### Slide 11 - 采样定理与离散傅里叶变换（DFT）

- **Audience move**: 把连续数学拉进数字计算机世界：先用香农采样定理证明离散采样不丢信息，再写出有限长序列的 DFT 公式。
- **Relationships**: order: 连续带限信号 f(t) → 满足 f_s ≥ 2W 均匀采样得 x[n] → 有限 N 点 DFT 得离散频谱 X[k]
- **Rhythm**: dense
- **Title**: 采样定理保证离散化不丢信息，DFT 让计算机能直接算频谱
- **Core message**: 只要采样率不低于信号最高带宽的两倍，连续波形就可无损化为 N 点序列，进而用有限求和 DFT 求出离散频谱。
- **Content**: 引述香农 1949 年《Communication in the Presence of Noise》采样定理：带宽限于 W 的信号可由每秒 2W 个采样完全确定，这是连续变换过渡到离散变换的合法性依据。展示连续曲线经采样脉冲梳变为离散点列 x[n]=f(nT_s) 的示意图；下方以双联账本给出 N 点正向 DFT 与逆向 IDFT 的原生 OMML 公式，并指出直接按定义对每个 k 求 N 项和需要 N² 次复数乘加，埋下 P12 算法瓶颈伏笔。Fact ID: F009
- **Mathematical content**: f_s \ge 2W \quad \left(T_s \le \frac{1}{2W}\right) ; x[n] = f(nT_s),\; n=0,1,\dots,N-1 ; X[k] = \sum_{n=0}^{N-1} x[n]\,e^{-i\frac{2\pi}{N}kn} ; x[n] = \frac{1}{N}\sum_{k=0}^{N-1} X[k]\,e^{i\frac{2\pi}{N}kn}
- **Composition**: 上半区左文右图阐述香农采样定理（左为定理要点与 f_s≥2W 公式，右为青绿连续波形+采样点列+频谱周期延拓不混叠示意图）；下半区并排双账本展示正/逆 DFT 原生公式，右侧配 O(N²) 运算量警示标签衔接下一页。
- **Motion suggestion**: Morph pair transitioning P11 O(N²) DFT cost badge into P12 complexity comparison.

#### Slide 12 - 复杂度跃迁：直接 DFT vs 快速 FFT

- **Audience move**: 用震撼的数量级对比证明 FFT 为何被誉为改变现代工程的伟大算法，并还原高斯 1805 至 Cooley–Tukey 1965 的学术史。
- **Relationships**: contrast: 直接 DFT O(N²) 与 FFT O(N log_2 N) 在 N=256/512/1024 下的复数乘加量级悬殊对比
- **Rhythm**: dense
- **Title**: 当 N=1024 时，FFT 把百万次乘加压缩至一万次，提速约 102 倍
- **Core message**: Cooley–Tukey 分治算法把 DFT 复杂度从 O(N²) 降至 O(N log₂N)，使实时频谱分析与高速通信成为现实。
- **Native-ready**: dft-fft-complexity=yes
- **Content**: 给出 Cooley & Tukey (1965) 经典论文出处与高斯约 1805 年手稿史前史（Heideman, Johnson, Burrus 1984 考证）。左栏以原生分组柱状图对比 N=256、512、1024 时的复数乘加次数（单位：千次，由复杂度公式整理计算）：N=256 为 65.5 对 2.0（约 32 倍）；N=512 为 262.1 对 4.6（约 57 倍）；N=1024 为 1048.6 对 10.2（约 102 倍）；并附 N=4096 时 1677.7 万对 4.9 万（约 341 倍）的延伸注释。右栏上下对比直接 DFT 的 O(N²) 瓶颈与 FFT 的 O(N log₂N) 跃迁公式。Fact IDs: F003, F004
- **Mathematical content**: C_{\text{DFT}}(N) = O(N^2) \;\; \text{vs} \;\; C_{\text{FFT}}(N) = O(N\log_2 N) ; \frac{N^2}{N\log_2 N} = \frac{N}{\log_2 N} ; N=1024:\; \frac{1{,}048{,}576}{10{,}240} \approx 102.4\times
- **Composition**: 左栏 58% 放置原生可编辑分组柱状图 `dft-fft-complexity`（标注整理计算口径与倍速标注）；右栏 38% 上段为直接 DFT O(N²) 瓶颈框（动画中配合 `after_effect: dim` 退暗），中段为 FFT O(N log₂N) 砖红高亮公式与倍速公式，下段为 1805 高斯→1965 Cooley–Tukey 史料条。
- **Motion suggestion**: `after_effect: dim` on the brute-force O(N²) block after FFT highlight enters; Morph pair leading into P13 butterfly decomposition.

#### Slide 13 - Cooley–Tukey 基-2 蝶形分解与旋转因子

- **Audience move**: 揭开 FFT 提速百倍的内部机械原理：把长度为 N 的序列按奇偶下标一分为二，借旋转因子的对称性让一对计算复用结果。
- **Relationships**: parent: N 点总变换 X[k] 拆分为偶下标子变换 E[k] 与奇下标子变换 O[k]，经蝶形交叉节点同步输出上半谱与下半谱
- **Rhythm**: dense
- **Title**: 按奇偶下标二分并复用旋转因子，是蝶形单元省掉一半算力的秘密
- **Core message**: 利用旋转因子 W_N^{k+N/2} = -W_N^k 的反对称性，一次复数乘法即可同时算出 X[k] 与 X[k+N/2] 两个频点。
- **Content**: 展示基-2 时间抽取（DIT）的核心推导：把 x[n] 分为偶数项 x[2m] 与奇数项 x[2m+1]，分别做 N/2 点子 DFT 得 E[k] 与 O[k]；借旋转因子 W_N^k = e^{-i2πk/N} 的周期性与对称性，得到 X[k] = E[k] + W_N^k O[k] 与 X[k+N/2] = E[k] - W_N^k O[k]，递归 log₂N 层完成全部分解。绘制清晰的基-2 蝶形信号流图，并在右侧提供两个可点击触发按钮，点击分别展开偶序列 E[k] 与奇序列 O[k] 的完整子变换推导公式。Fact ID: F003
- **Mathematical content**: X[k] = E[k] + W_N^k O[k] ; X[k + N/2] = E[k] - W_N^k O[k] ; W_N^k = e^{-i\frac{2\pi}{N}k},\;\; W_N^{k+N/2} = -W_N^k ; E[k] = \sum_{m=0}^{N/2-1} x[2m]\,W_{N/2}^{mk} ; O[k] = \sum_{m=0}^{N/2-1} x[2m+1]\,W_{N/2}^{mk}
- **Composition**: 左上半区放核心蝶形公式双联账本；左下半区绘制高精度几何蝶形信号流图（青绿偶通道 E[k]、砖红奇通道 O[k]、旋转因子乘法节点、交叉信号线与原生加减号预设）；右栏上下设置两个交互式点击展开区（按钮 1：查看偶序列 E[k] 子变换；按钮 2：查看奇序列 O[k] 子变换；底部补充递归树深度 log₂N 结论）。
- **Motion suggestion**: Interactive click triggers (`trigger_shape`) on the Even E[k] and Odd O[k] derivation tabs revealing their sub-transform OMML derivation panels.

### Part 5: 工程落地与延伸文献

#### Slide 14 - 四大工程应用矩阵：JPEG、MRI、Wi-Fi 与音频均衡

- **Audience move**: 将前面十三页的数学公式落地到听众每天接触的四类真实技术系统中，建立“同一个数学引擎驱动万千工程”的全局认知。
- **Relationships**: contrast: JPEG、MRI、Wi-Fi 与音频均衡四类工程场景在标准出处、数学核心、频域操作与关键参数上的横向对照
- **Rhythm**: dense
- **Title**: 从 JPEG 压缩到 Wi-Fi 通信，傅里叶思想已嵌入四类现代数字基建
- **Core message**: 无论是舍弃人眼不敏感的高频分量，还是直接在频域采集或调制子载波，四大工程应用本质上都是时频变换的变体。
- **Native-ready**: engineering-applications-table=yes
- **Content**: 以三线学术原生矩阵表横向对比四大工程应用：1. JPEG 图像压缩（ITU-T Rec. T.81, 1992 / ISO 10918-1）：8×8 不重叠分块做二维离散余弦变换（DCT），量化高频系数后之字形扫描与熵编码；2. MRI 磁共振成像（Twieg, Medical Physics, 1983）：在傅里叶空间（k 空间）沿梯度轨迹直接采样，再做二维逆傅里叶变换重建解剖图像；3. Wi-Fi 无线通信（IEEE Std 802.11a-1999）：non-HT 20 MHz OFDM 采用 64 点 FFT、20 MHz 采样率，含 48 数据子载波与 4 导频子载波（子载波间隔 312.5 kHz 为 20 MHz/64 整理结果）；4. 音频均衡与频谱分析（卷积定理 + FFT）：均衡器按频段增减增益等价于频域乘传递函数 H(ω) 再逆变换回时域。表下给出基线 JPEG 二维 8×8 DCT 原生 OMML 公式及 MRI/OFDM 核心表达式。Fact IDs: F003, F005, F006, F007, F008, F010
- **Mathematical content**: F(u,v) = \frac{1}{4}C(u)C(v)\sum_{x=0}^{7}\sum_{y=0}^{7} f(x,y)\cos\frac{(2x+1)u\pi}{16}\cos\frac{(2y+1)v\pi}{16} ; I(x,y) = \iint S(k_x,k_y)\,e^{i2\pi(k_x x+k_y y)}\,dk_x\,dk_y ; \Delta f = \frac{f_s}{N_{\text{FFT}}} = \frac{20\,\text{MHz}}{64} = 312.5\,\text{kHz}
- **Composition**: 上中区 58% 放置高可读性三线原生学术矩阵表 `engineering-applications-table`（5 列：工程场景 / 权威标准与出处 / 变换核 / 关键参数 / 频域核心操作），搭配四枚细线 `tabler-outline` 领域图标；下区 30% 双栏账本展示 JPEG 二维 8×8 DCT 核心公式与 MRI k 空间 / OFDM 子载波公式。
- **Motion suggestion**: Morph pair carrying the 4-domain synthesis cadence into P15 closing synthesis ribbon.

#### Slide 15 - 知识主线总览与权威延伸文献

- **Audience move**: 帮听众把 15 页内容压缩成一条可带走记忆的四步公式路线图，并提供三份可直接点击访问的权威学术开源入口。
- **Relationships**: order: 01 正弦叠加与级数 → 02 连续变换与对偶 → 03 卷积与采样桥梁 → 04 FFT 与数字工程
- **Rhythm**: anchor
- **Title**: 一条四步主线串起傅里叶全景，附三份权威公开延伸文献
- **Core message**: 从物理直觉到工程基建，傅里叶变换始终在做同一件事：换到频率坐标系，把复杂运算变简单。
- **Hyperlinks**: Stanford EE261 公开课 -> https://see.stanford.edu/Course/EE261 ; NIST DLMF §1.14 积分变换手册 -> https://dlmf.nist.gov/1.14 ; Cooley & Tukey (1965) FFT 原始论文 -> https://ui.adsabs.harvard.edu/abs/1965MaCom..19..297C
- **Content**: 上半区四步阶梯知识路线图，每步配一句核心口诀与一枚关键原生 OMML 里程碑公式（级数展开、连续变换积分、卷积定理、FFT 复杂度）；下半区三条精排学术文献索引卡，内嵌 PowerPoint 原生可点击外部超链接：Stanford EE261《The Fourier Transform and its Applications》（Brad Osgood）、NIST《Digital Library of Mathematical Functions》§1.14 Integral Transforms、Cooley & Tukey (1965)《An algorithm for the machine calculation of complex Fourier series》（Mathematics of Computation 19(90):297–301）。底部以一句结语收束全卷。Fact IDs: F003, F010, F012
- **Mathematical content**: f(t) = \sum_{n=-\infty}^{\infty} c_n e^{in\omega_0 t} ; F(\omega) = \int_{-\infty}^{\infty} f(t)e^{-i\omega t}\,dt ; \mathcal{F}\{f*g\} = F\cdot G ; O(N^2) \xrightarrow{\text{FFT}} O(N\log_2 N)
- **Composition**: 上半区 4 列等宽带顶线编号的递进路线带（以原生右箭头串联四枚核心公式）；下半区三条横向学术书目行（每行左标序号与图书图标、中放文献题名与导读说明、右置可点击普鲁士蓝超链接锚点与外链图标）；底部细线结语栏。

## Forbidden

- No internal fact IDs (F001-F099) or source filenames in slide SVGs or speaker notes (user)
- No rounded corners (rx="0" strictly) (user)
- No drop shadows or glossy SaaS cards (user)
- No AI-generated images (user)
