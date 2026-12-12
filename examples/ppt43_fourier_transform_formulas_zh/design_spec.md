<!-- ppt-master-schema: design-spec/v1 -->
# fourier_transform_formulas_zh_v2 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | fourier_transform_formulas_zh_v2 |
| Canvas Format | PPT 4:3 (1024×768) |
| Page Count | 15 |
| Primary Language | zh-CN |
| Target Audience | 有高中数学基础的大学新生，以及做信号/图像/通信工程的开发者；会用正弦、积分与复数记号，需要系统打通傅里叶变换的直觉、推导与工程落地 |
| Communication Intent | 先教会：用一节 45 分钟公开课沿「直觉→级数→连续变换→变换对与性质→卷积→DFT/FFT→应用→总结」把时域与频域讲通；其次让所有公式、图表与表格成为 PowerPoint 原生可编辑对象，课后可直接复制编辑与复用 |
| Desired Audience Outcome | 听众能说清傅里叶变换在做什么、读懂并复述常见变换对与卷积定理、解释 Cooley–Tukey FFT 为何把复杂度从 O(N²) 降到 O(N log N)，并在自己领域指认一个傅里叶工程应用 |
| Core Message / Ask / Action | 傅里叶变换是一本可逆的字典：把「随时间怎么变」翻译成「由哪些频率组成」，难的部分是记号，不是思想 |
| Delivery Context | 有主讲人的 45 分钟高校与技术公开课现场投影（传统 4:3 投影仪；free_design 自由设计，Default 三阶段流程，Stage 1 与 Stage 2 确认由任务委派方显式授权代理完成）；次要用于课后自学、公式复用与课堂交互点击展开 |
| Artifact Afterlife | 课后自学讲义、PowerPoint 原生可编辑公式/图表/表格素材来源、带可点击学术参考链接的延伸阅读索引 |
| Reading Mode | balanced |
| Content Strategy | 平衡默认：所有历史日期、公式定义、复杂度量级与标准参数均严格来源于 `sources/fourier_transform_research.md` 与 `.facts.json` 并标出处，教学推导、整理算例与视觉编排由本卷整理 |
| Design Style | 科学期刊 / 大学讲义 4:3（free_design）— 纸白底面、浅灰公式带状区配 3 px 普鲁士蓝左竖条、细规则线、衬线标题配黑体正文与 Cambria Math 公式、0 px 硬边直角、零阴影零圆角卡片 |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction（要求完整 15 页简体中文公开课讲稿，含 total.md 与 15 份拆分讲稿） |
| Custom Animations | enabled — explicit user instruction（要求全谱教学原生动效：≥4 组确定性跨页 Morph、方向擦除、重点强调、dim 淡化与 ≥4 处交互点击触发） |
| Narration Audio | disabled — workflow default（未要求音频旁白） |
| Created Date | 2026-12-12 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 4:3 |
| Dimensions | 1024 × 768 |
| viewBox | `0 0 1024 768` |
| Margins | 上下 56 px，左右 64 px |
| Content Area | x 64–960（896 px 版面宽），y 56–712 |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional, briefing
- **Mode Behavior**: 以教学阶梯为主干：每页一个可验证的理解台阶，页标题写成陈述句（「求和变成积分」），上一页的结论是下一页的前提；`instructional` 负责概念分解、推导顺序与点击展开互动，`briefing` 负责变换对参考表与四领域工程应用矩阵的中性、可扫读均权陈列。每个小节先给直觉，再给公式，再给工程读法。
- **Visual style**: custom
- **Visual Style References**: swiss-minimal, editorial, data-journalism
- **Visual Style Behavior**: 科学期刊与大学讲义跨页语言：`swiss-minimal` 定 12 栅格、0 px 硬边直角与克制留白；`editorial` 提供细规则线、边注栏、括号/大括号注记、小节序号与衬线/黑体互文层级；`data-journalism` 负责原生图表、原生语义表格与底部来源行、刻度注记。公式独占浅灰底带状区（secondary_bg）并以左侧 3 px 主色竖条起头；全卷零阴影、零圆角 SaaS 卡片，用细线、带状区、边注括号与锐利原生几何承载全部结构。
- **Theme**: 一本摊开的科学讲义：公式带状区为全卷识别母题，普鲁士蓝为结构骨架，青碧标时域，朱红标频域
- **Tone**: 克制、精确、学术透明、可被复制编辑；像排得极好的大学讲义而不是发布会

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FFFFFF | 页面底色，4:3 投影下最大对比度 |
| Secondary background | #F2F4F7 | 公式带状区、表头、边注栏与浅底面板 |
| Primary | #123B63 | 标题、3 px 公式左竖条、坐标轴与结构主线 |
| Accent | #C2452D | 频域侧强调：谐波峰、结论标记、复杂度警示与重点项 |
| Secondary accent | #2E7D7B | 时域侧第二色：原始波形、对照序列与高效 FFT 标识 |
| Body text | #1B2027 | 正文与公式文字 |
| Secondary text | #5A6472 | 边注、刻度、小节索引与来源脚注 |
| Divider | #D6DBE1 | 细规则线、表格水平分隔线与栅格辅助线 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 衬线/教科书体，笔画有起收，承担讲义性格 | SimSun | Cambria | serif |
| Body | 无衬线/黑体，投影清晰，长句不糊 | Microsoft YaHei | Cambria | sans-serif |
| Formula | 数学排版体，与导出的原生 OMML 公式同族 | Cambria Math | Cambria Math | serif |
| Annotation | 黑体小字，边注、表内文字与坐标刻度 | Microsoft YaHei | Cambria | sans-serif |
| Footnote | 黑体极小字，底部来源行与页码 | Microsoft YaHei | Cambria | sans-serif |
| Display | 衬线大字，封面主标题、年代数字与量级英雄数字 | SimSun | Cambria | serif |

- **Title stack**: SimSun, Cambria, serif
- **Body stack**: Microsoft YaHei, Cambria, sans-serif
- **Formula stack**: Cambria Math, serif
- **Annotation stack**: Microsoft YaHei, Cambria, sans-serif
- **Footnote stack**: Microsoft YaHei, Cambria, sans-serif
- **Display stack**: SimSun, Cambria, serif
- **Role rationale**: `formula` 角色使 SVG 预览回退与导出后的原生 Office Math 共用 Cambria Math；`display` 角色用于封面标题、历史年份与 N² / N log₂N 量级数字，与标题同属衬线族。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 24 |
| Title | 42 |
| Subtitle | 32 |
| Formula | 28 |
| Annotation | 18 |
| Footnote | 16 |
| Display | 60 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 自上而下——小节眉标 → 陈述句页标题 → 核心视觉/公式带状区/图表表格 → 边注读法与结论 → 底部来源行
- **Composition tendency**: 讲义主栏 + 边注栏 / 上图下式 / 交互式左键右注的多样化 4:3 学术版式；不重复单调的均分卡片墙
- **Cross-page continuity**: 每页左上角有 28×3 px 朱红眉标线 + 小节名；浅灰底配 3 px 竖条的公式带状区全卷统一；时域始终青碧（#2E7D7B）、频域始终朱红（#C2452D）；相邻推导页通过独立推导锚牌承接 Morph 连续性
- **Spacing posture**: variable by page rhythm——推导与数据页 dense，引入与极限过渡页 breathing，封面与收束页 anchor
- **Spacing anchors**: 页边距 64 px，块间距 28 px，栏间距 24 px，圆角 0 px，正文行距 1.5

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| icons/tabler-outline/wave-sine.svg | 时域波形、单频正弦分量 |
| icons/tabler-outline/math-function.svg | 公式推导、函数与数学映射 |
| icons/tabler-outline/chart-histogram.svg | 频谱柱列、幅度分布 |
| icons/tabler-outline/photo.svg | JPEG 图像压缩应用 |
| icons/tabler-outline/wifi.svg | Wi-Fi OFDM 无线通信应用 |
| icons/tabler-outline/activity-heartbeat.svg | MRI 医学成像应用 |
| icons/tabler-outline/music.svg | 音频频谱与均衡器应用 |
| icons/tabler-outline/clock.svg | 时间轴、采样与时移 |
| icons/tabler-outline/repeat.svg | 周期、递归拆分与可逆往返 |
| icons/tabler-outline/book.svg | 历史文献与课程延伸阅读 |
| icons/tabler-outline/bulb.svg | 直觉提示、核心小结与动手实践 |
| icons/tabler-outline/arrows-right-left.svg | 时域与频域互逆成对关系 |
| icons/tabler-outline/external-link.svg | 可点击外部学术与开源文献链接 |
| icons/tabler-outline/click.svg | 课堂交互点击展开提示标识 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P05 | chart | column_chart | 展示方波前五个奇次谐波的相对幅度按 1/k 递减 |
| P08 | table | record_table | 五对经典连续傅里叶变换对的时域式、频域式与工程读法 |
| P12 | chart | grouped_bar_chart | 对比直接 DFT N² 与 FFT N·log₂N 随 N 增长的复数乘加次数 |
| P14 | table | record_table | 图像 JPEG、医学 MRI、无线 OFDM、音频均衡四领域工程应用矩阵 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cover_wave_band.jpg | 1024x434 | 2.36:1 | 封面主视觉：一条复合波向右分解为单频正弦并收成频率竖线 | Illustration | 横贯封面下半的通栏带状插图，标题压在上方纸白留白处，波形不穿过标题 | adaptive | user | Existing | 沿用既有封面分解插图（按 1024×434 适配 4:3 封面通栏） | none | local |

## IX. Content Outline

### Part 1: 从耳朵开始

#### Slide 01 - 封面：把信号拆成频率

- **Audience move**: 以为「傅里叶变换」只是考试里的抽象积分公式 → 愿意把它当成一次直觉清晰的语言翻译练习
- **Relationships**: 标题、钩子提问、主视觉插图与公开课信息之间无源给定关系（none）
- **Cover impact**: 钩子（binding）——「一个和弦里有几个正弦波？把它数出来的那套数学，就是这节课」
- **Composition**: 上半留白排布眉标、衬线主标题与钩子提问，下半通栏铺设分解波带插图并用顶部渐隐白罩承载副标题与原生公式说明
- **Title**: 傅里叶变换：把信号拆成频率
- **Core message**: 时域与频域是同一份信息的两种写法
- **Content**: 眉标「公开课 · 45 分钟 · 面向大一新生与工程师」 · 主标题「傅里叶变换 / 把信号拆成频率」 · 钩子「一个和弦里有几个正弦波？」 · 副标题「一节课读懂级数、变换、FFT 与它们的公式」 · 说明「页面上的每一条公式、图表与表格均可在 PowerPoint 中原生编辑」
- **Images**: 使用 §VIII 的 `cover_wave_band.jpg` 作为下半通栏主视觉
- **Motion suggestion**: 主标题、钩子提问与下半分解插图按阅读顺序依次出现，插图自左向右擦除展开以呼应「波形→频率」方向
- **page_rhythm**: anchor

#### Slide 02 - 一个和弦，拆成三条正弦

- **Audience move**: 觉得「波形」只是屏幕上抖动的一条线 → 接受它是若干单频正弦波的线性叠加
- **Relationships**: 复合波形与三条单频分量之间是 parent（整体）与 membership（成分）关系；三条分量之间是 order（频率由低到高）
- **Composition**: 左侧上方一条青碧复合波形，经向下箭头展开为下方三条逐级加密的单频正弦，右侧用大括号汇总到边注说明，底部横贯公式带状区
- **Title**: 听到的是一条波，里面是好几条
- **Core message**: 叠加是听觉的常识，傅里叶只是把「有哪些分量」反算出来
- **Content**: 合成波（空气中传到耳朵的一条波）与拆开后的三条单频分量（频率由低到高，彼此以加号叠合） · 右侧边注「三条加起来，就是上面那条波」 · 正文解读：同时按下三个琴键，耳朵听到一个和弦；每条分量只需交代幅度 A_n、频率 f_n 与初相 φ_n · 底部公式带展示有限项正弦叠加式
- **Mathematical content**: x(t) = \sum_{n=1}^{N} A_n \sin(2\pi f_n t + \varphi_n)
- **Motion suggestion**: 先呈合成波，再自左向右擦出三条单频分量与大括号注记，最后浮现叠加公式带
- **page_rhythm**: breathing

### Part 2: 傅里叶级数

#### Slide 03 - 这套级数是从热方程里逼出来的

- **Audience move**: 以为傅里叶级数是信号处理发明的工程技巧 → 知道它源自 1807–1822 年的热传导物理研究
- **Relationships**: 1807 提交手稿、1811 赢得悬赏、1822 出版专著构成 order（时间演进）；热传导物理动机与三角级数展开之间是 link（因果）
- **Composition**: 上方三段箭头化历史年表（1807 → 1811 → 1822），中段推导锚牌衔接全宽级数公式带，下方左正文右括号边注交代物理动机
- **Title**: 级数不是技巧，是热方程解出来的
- **Core message**: 傅里叶的动机是解固体热扩散方程，三角级数是随之而来的数学语言
- **Content**: 1807 年 12 月向法兰西研究院提交热传导手稿，因拉格朗日反对未获发表 · 1811 年修订稿赢得科学院悬赏，评审仍批评不够严格 · 1822 年《Théorie analytique de la chaleur》（热的解析理论）出版，级数正式进入数学 · 级数展开式与读法：任何周期为 T 的函数都可用基频 2π/T 整数倍的正余弦叠加 · 边注：他要解的是「热怎么在固体里扩散」，比现代信号处理早了一百多年
- **Mathematical content**: f(x) = \frac{a_0}{2} + \sum_{n=1}^{\infty} \left( a_n \cos \frac{2\pi n x}{T} + b_n \sin \frac{2\pi n x}{T} \right)
- **Motion suggestion**: 历史时间线自左向右展开；中段「级数展开」推导锚牌作为 Morph 起点，下一页平滑过渡到系数积分推导
- **Fact IDs**: F001, F002
- **page_rhythm**: dense

#### Slide 04 - 系数怎么算出来：用积分把一条分量挑出来

- **Audience move**: 看到 a_n、b_n 积分公式不知从何而来 → 明白它是一次利用正交性的「内积筛选」
- **Relationships**: a_n 与 b_n 两条系数公式之间是 contrast（余弦与正弦镜像成对）；系数公式与正交筛选读法之间是 link（含义解释）
- **Composition**: 顶部承接上一页的推导锚牌，中上两行公式带分别放 a_n 与 b_n 并以左右大括号归组为镜像对，下方左列逐符号解读、右列尖角标注强调周期 T 的离散约束
- **Title**: 想知道某个频率有多少，就与它做积分
- **Core message**: 三角函数的正交性让每个频率的分量都可以被单独称重
- **Content**: 两条镜像系数公式：余弦系数 a_n（普鲁士蓝）与正弦系数 b_n（青碧色） · 逐符号读法：∫₀ᵀ 是在一个周期上求平均，cos(2πnx/T) 是第 n 条已知频率的「尺子」；信号贴着尺子乘积积分后，其余频率相互抵消，只剩目标分量 · 一句话总结：先固定频率，再做一次积分 · 标注提醒：周期 T 决定了可用频率只能是基频整数倍，中间取不到
- **Mathematical content**: a_n = \frac{2}{T} \int_{0}^{T} f(x) \cos \frac{2\pi n x}{T}\, dx \quad,\quad b_n = \frac{2}{T} \int_{0}^{T} f(x) \sin \frac{2\pi n x}{T}\, dx
- **Motion suggestion**: 从 Slide 03 经确定性 Morph 承接推导锚牌进入本页，再依次呈现 a_n、b_n 公式带与正交性解读
- **page_rhythm**: dense

#### Slide 05 - 方波：只剩奇次谐波，幅度按 1/k 衰减

- **Audience move**: 觉得级数只是抽象符号 → 看到一条具体方波被拆成可逐项检查的频率清单
- **Relationships**: 方波展开式各项与柱状图各柱之间是 link（同一组系数的代数与图形对照）；k=1,3,5,7,9 五柱之间是 order（谐波次数递增）
- **Composition**: 左上原生柱状图绘制前五个奇次谐波幅度，右上左右中括号框出读法要点，中下横贯方波展开式公式带，底行给出总结与整理注记
- **Title**: 一条方波的频率清单
- **Core message**: 级数把「形状」换成了一串可以逐项核对、按 1/k 衰减的数
- **Content**: 前五个奇次谐波（k=1, 3, 5, 7, 9）的相对幅度依次为 1.00、0.33、0.20、0.14、0.11 · 读法要点：偶次项系数全为零，只剩奇次谐波；第 k 项幅度正比于 1/k 迅速衰减；项数越多拐角越方，但跳变处永远留有一点过冲 · 方波展开式与总括句
- **Mathematical content**: f(t) = \frac{4}{\pi} \sum_{k=1,3,5,\dots} \frac{1}{k} \sin(k\omega t)
- **Visualization**: 幅度谱柱状图 `square-harmonics`（k=1,3,5,7,9 相对幅度 1, 0.33, 0.2, 0.14, 0.11，由本页展开式直接算出整理）；`Native-ready` square-harmonics=yes
- **Motion suggestion**: 柱状图自下而上擦除出现，随后切入右侧读法与下方展开公式带
- **page_rhythm**: dense

### Part 3: 从级数到变换

#### Slide 06 - 让周期变长到无穷：求和即将变成积分

- **Audience move**: 以为傅里叶级数只能处理周期信号 → 预期到「周期 T → ∞」如何把离散谱线压成连续频谱
- **Relationships**: 周期 T、2T、4T 递增与频率间隔 Δf=1/T 缩密之间是 link（因果）与 order（极限步进）；离散求和与连续积分之间是 contrast
- **Composition**: 上半三行等距频率梳状示意图辅以向下演进箭头（T → 2T → 4T），中段全宽复指数系数公式带，下方推理文字与朱红右向过渡桥牌指向下一页
- **Title**: 周期越长，频率排得越密
- **Core message**: 周期趋于无穷时，间隔 1/T 缩向零，离散频率清单变成连续频谱
- **Content**: 可用频率间隔为 Δf = 1/T：依次对比周期 T、2T、4T 的谱线密度 · 复指数级数系数式 c_n · 推演读法：积分区间扩向全实轴，相邻谱线紧挨成连续曲线 · 底部朱红极限桥牌「T → ∞ · 离散求和变成连续积分」衔接下一页
- **Mathematical content**: c_n = \frac{1}{T} \int_{-T/2}^{T/2} f(t)\, e^{-i 2\pi n t / T}\, dt
- **Motion suggestion**: 三层频率梳逐步呈现，底部「T → ∞」桥牌作为 Morph 起点，在下一页变形为正逆变换中间的双向字典桥
- **page_rhythm**: breathing

#### Slide 07 - 求和变积分：连续傅里叶变换对

- **Audience move**: 把傅里叶变换当成全新陌生公式 → 认出它正是上一页系数公式在 T → ∞ 时的极限形态
- **Relationships**: 正变换 F(ω) 与逆变换 f(t) 之间是 link（可逆互译）；与上一页系数式之间是 order（极限推导下一步）
- **Composition**: 顶部正变换公式带（普鲁士蓝），居中双向变换桥牌承接上一页 Morph，下方逆变换公式带（青碧色），底部左栏可逆字典解读、右栏括号标注 NIST DLMF 约定提醒
- **Title**: 同一条式子，换成积分
- **Core message**: 正变换与逆变换是一本可逆字典的两个方向，来回都不丢信息
- **Content**: 正变换把时域 f(t) 读成频率分布 F(ω)；逆变换把 F(ω) 读回 f(t) · 同一份信息两种写法，通过 e^{-iωt} 同时记录幅度与相位 · 约定声明（NIST DLMF §1.14）：1/(2π) 放哪一侧、指数写 e^{-iωt} 还是 e^{-2πift} 各教材不同，换书先核对约定
- **Mathematical content**: F(\omega) = \int_{-\infty}^{\infty} f(t)\, e^{-i\omega t}\, dt \quad,\quad f(t) = \frac{1}{2\pi} \int_{-\infty}^{\infty} F(\omega)\, e^{i\omega t}\, d\omega
- **Motion suggestion**: 经确定性 Morph 将 Slide 06 底部极限桥牌平滑升入两行公式带之间成为双向字典桥，随后依次呈现逆变换公式与约定说明
- **Fact IDs**: F010, F011
- **page_rhythm**: dense

#### Slide 08 - 五对要记住的经典变换对

- **Audience move**: 面对每个新信号都从头算积分 → 掌握五对可直接查表套用的高频样板
- **Relationships**: 五行变换对之间是 membership（同属经典样板表）；每行时域与频域之间是 link（互逆一对）；矩形↔sinc 与高斯↔高斯、δ(t)↔1 与 1↔2πδ(ω) 之间是 contrast（对偶与不变性）
- **Composition**: 主栏上方一张 5 行 3 列原生学术细线语义表（时域 f(t) | 频域 F(ω) | 直觉读法），下方配高斯自对偶原生公式带与双向对偶规律总结
- **Title**: 五对变换，记住就能用
- **Core message**: 常见信号的频域长相可以查表套用，核心直觉是「时域越窄，频域越宽」
- **Content**: 五对经典变换对（按本课 NIST ω 约定）：rect(t) ↔ sinc(ω/2π)（窗越窄频谱越宽）；e^(-t²/2) ↔ √(2π) e^(-ω²/2)（变过去仍是高斯）；δ(t) ↔ 1（一瞬间含所有频率）；1 ↔ 2πδ(ω)（常量能量全聚零频）；cos(ω₀t) ↔ π[δ(ω−ω₀)+δ(ω+ω₀)]（单频只在两处有值） · 底部原生公式带突出高斯不变性与对偶规律 · 来源：Stanford EE261
- **Mathematical content**: e^{-t^2/2} \longleftrightarrow \sqrt{2\pi}\, e^{-\omega^2/2}
- **Visualization**: 经典变换对参考表 `transform-pairs`（5 行 3 列：时域 f(t)、频域 F(ω)、直觉读法，纯文本学术细线原生语义表）；`Native-ready` transform-pairs=yes
- **Motion suggestion**: 原生语义表自上而下擦除展开，随后呈现下方高斯自对偶公式带与对偶洞察
- **Fact IDs**: F012
- **page_rhythm**: dense

### Part 4: 三条性质与卷积

#### Slide 09 - 线性、时移、调制：三条最常用的性质

- **Audience move**: 信号稍一变化就重算积分 → 学会用三条基本性质把新信号化归到已知变换对
- **Relationships**: 线性、时移、调制三条性质是 membership（同属化归工具）；时移与调制之间是 contrast（时域平移改相位 vs 时域乘载波搬频谱）
- **Composition**: 左列三枚锐角标签牌作为课堂交互点击按钮，中列三条等高公式带放原生 OMML 表达式，右列三块工程直觉注释区支持点击各自标签触发展开，底部锚牌衔接卷积定理
- **Title**: 会用性质，就不用重算积分
- **Core message**: 性质负责把新信号拆解、平移或搬移，化归成上一页表里已有的样板
- **Content**: 线性：a f(t)+b g(t) ↔ a F(ω)+b G(ω)，分开算再相加 · 时移：f(t−t₀) ↔ e^{-iωt₀} F(ω)，延迟不改变幅度谱，只引入相位因子 · 调制：f(t) e^{iω₀t} ↔ F(ω−ω₀)，乘载波把整段频谱整体搬到 ω₀（调幅广播与上变频） · 底部引导：点击左侧三个性质标签可分别展开对应工程直觉；性质之后，最核心的一条是下一页的卷积定理
- **Mathematical content**: a f(t) + b g(t) \leftrightarrow a F(\omega) + b G(\omega), \quad f(t-t_0) \leftrightarrow e^{-i\omega t_0} F(\omega), \quad f(t)\, e^{i\omega_0 t} \leftrightarrow F(\omega - \omega_0)
- **Motion suggestion**: 三条公式带顺次入场；点击左侧「线性」「时移」「调制」标签分别触发对应右侧工程直觉卡展开（3 处 trigger_shape）；底部「性质→卷积」桥牌作为 Morph 起点连向 Slide 10
- **page_rhythm**: dense

#### Slide 10 - 卷积定理：滤波在频域只是一次乘法

- **Audience move**: 把滤波与卷积当成难算的积分 → 理解滤波、均衡与模糊在频域都是逐点乘法
- **Relationships**: 时域卷积积分与频域乘积之间是 link（定理等价）；变到频域 → 乘传递函数 → 变回时域构成 order（工程三步流程）
- **Composition**: 顶部承接上一页性质桥牌，主区居中高亮卷积定理公式带，中段三枚密接 V 形箭头（chevron）配乘号标记构成三步滤波流程，下方定理前提与均衡器日常读法
- **Title**: 时域卷积，频域相乘
- **Core message**: 一切「滤波」「均衡」「模糊」在频域里都简化为乘上一条传递函数
- **Content**: 卷积定理（NIST DLMF §1.14）：若 f、g 绝对可积，则 (f*g)(t) 的变换等于 F(ω)·G(ω) · 三步工程管线：① 变到频域 → ② 乘传递函数 G(ω) → ③ 变回时域 · 均衡器直觉：推子高低就是 G(ω) 的形状，调音色与频域相乘是同一件事
- **Mathematical content**: (f * g)(t) = \int_{-\infty}^{\infty} f(t-s)\, g(s)\, ds \;\longleftrightarrow\; F(\omega)\, G(\omega)
- **Motion suggestion**: 经 Morph 承接 Slide 09 桥牌进入；卷积定理公式带入场后施加焦点强调（emphasis_grow_shrink），再自左向右擦出三步流程箭头与均衡器读法
- **Fact IDs**: F010
- **page_rhythm**: dense

### Part 5: 离散与快速

#### Slide 11 - 计算机只有采样点：积分变回有限求和

- **Audience move**: 怀疑连续积分无法在计算机上运行 → 知道香农采样定理给出离散化的数学合法性
- **Relationships**: 采样定理与 DFT 定义之间是 link（前提与导出）；连续积分与 N 项有限求和之间是 contrast
- **Composition**: 上左香农采样定理框配向下推导箭头，上右「DFT 离散化」锚牌作为三页 Morph 链起点，中段全宽 DFT 公式带，下方左列对比解读、右列括号框标出 N 输入 ↔ N 输出守恒
- **Title**: 采样让积分变成有限求和
- **Core message**: 离散傅里叶变换（DFT）是连续变换在离散采样点上的可计算版本
- **Content**: 采样定理（Shannon, 1949）：带宽限于 W 的信号可由每秒 2W 个采样完全确定，不丢信息 · N 点 DFT 定义式：积分变 N 项求和，连续频率 ωt 变离散频点 2πkn/N · 守恒观：N 个复数进去、N 个复数出来，信息不增不减，只是换了频率坐标 · 追问：这条公式在机器上算起来贵不贵？
- **Mathematical content**: X_k = \sum_{n=0}^{N-1} x_n\, e^{-i 2\pi k n / N}, \quad k = 0, 1, \dots, N-1
- **Motion suggestion**: 采样定理与向下箭头先现，随后展开 DFT 公式带；右上 DFT 锚牌作为三页 Morph 链首节点连向 Slide 12
- **Fact IDs**: F009
- **page_rhythm**: dense

#### Slide 12 - 直接算要 N² 次：为何朴素 DFT 算不动

- **Audience move**: 认为写出 DFT 就能直接上实时系统 → 看清 O(N²) 增长断崖与 FFT O(N log₂N) 的数量级鸿沟
- **Relationships**: 直接 DFT N² 与 FFT N·log₂N 之间是 contrast（计算量悬殊对比）；N=256、512、1024 三组样本规模之间是 order（递增）
- **Composition**: 顶部承接三页 Morph 链中的复杂度锚牌并配精简 DFT 求和代价公式带；下方左半放原生分组柱状图对比 N² 与 N·log₂N，右半上下两块切角对比卡分别呈现「朴素硬算 O(N²)」与「FFT 分治 O(N log₂N)」及按 N² 与 N log₂N 计算的约 102 倍 / 341 倍理论运算量差
- **Title**: 每个频点都要遍历所有样本
- **Core message**: 慢的不是数学定义，而是照定义硬算的 O(N²) 路径；FFT 把同一结果降到 O(N log₂N)
- **Content**: DFT 求和代价：每个 k 遍历 N 个样本，N 个 k 共需 O(N²) 次复数乘加 · 对比数据（由量级公式整理）：N=256 时 65,536 对 2,048（32 倍）；N=512 时 262,144 对 4,608（57 倍）；N=1024 时 1,048,576 对 10,240（约 102 倍）；N=4096 时 16,777,216 对 49,152（约 341 倍） · 结论：1965 年 Cooley–Tukey 没改公式，只消除了重复计算的旋转因子
- **Mathematical content**: \mathrm{cost}_{\mathrm{DFT}} = \mathcal{O}(N^2) \;\longrightarrow\; \mathrm{cost}_{\mathrm{FFT}} = \mathcal{O}(N \log_2 N)
- **Visualization**: 复杂度对比分组柱状图 `dft-vs-fft-cost`（N=256、512、1024 下直接算 N² 与 FFT N·log₂N 的复数乘加千次数，由量级公式整理）；`Native-ready` dft-vs-fft-cost=yes
- **Motion suggestion**: 经 Morph 承接 Slide 11 锚牌并继续传向 Slide 13；柱状图入场后，右上「朴素 O(N²)」块在展示后通过 after_effect dim 淡化退后，右下「FFT O(N log₂N) · 102×/341×」块施加焦点强调突出胜出
- **Fact IDs**: F003
- **page_rhythm**: dense

#### Slide 13 - Cooley–Tukey：奇偶拆分与蝶形递归

- **Audience move**: 把 FFT 当作神秘黑箱库函数 → 看懂按奇偶下标拆半、旋转因子合并并递归 log₂N 层的核心机制
- **Relationships**: N 点输入分解为偶数项 E_k 与奇数项 O_k 构成 parent（拆分）与 link（经旋转因子 W_N^k 合并为 X_k）；逐层减半构成 order（log₂N 层递归）
- **Composition**: 顶部承接三页 Morph 链终点并呈现合并公式带；中段绘制由原生几何（homePlate、chevron、diamond、leftBrace）组成的基-2 奇偶蝶形分治图，其中「偶数项 E[k]」与「奇数项 O[k]」为交互点击触发器；下方左右两栏为点击后分别展开的 E_k 与 O_k 详细公式与机制卡
- **Title**: 拆成奇偶两半，再递归下去
- **Core message**: 把一个长度为 N 的变换拆成两个 N/2 的子变换，每层 N 次、共 log₂N 层，总代价落到 O(N log₂N)
- **Content**: 奇偶合并主公式：X_k = E_k + e^{-i2πk/N} O_k · 蝶形分治图：N 点序列 x[n] 按下标奇偶分流至偶数半程 E_k 与奇数半程 O_k，经旋转因子菱形节点 W_N^k 合回 X_k，对 N/2 递归 log₂N 层 · 交互展开（点击「偶数项 E[k]」与「奇数项 O[k]」）：分别揭示偶数子变换 E_k 与奇数子变换 O_k 的完整求和式及周期减半逻辑 · 史实出处：Cooley & Tukey (1965)；高斯约 1805 年手稿已有等价做法（Heideman 等, 1984）
- **Mathematical content**: X_k = E_k + e^{-i 2\pi k / N} O_k, \quad E_k = \sum_{m=0}^{N/2-1} x_{2m}\, e^{-i 2\pi k m / (N/2)}, \quad O_k = \sum_{m=0}^{N/2-1} x_{2m+1}\, e^{-i 2\pi k m / (N/2)}
- **Motion suggestion**: 经 Morph 完成 P11→P12→P13 三页连续链；蝶形主图先现，点击「偶数项 E[k]」与「奇数项 O[k]」分别触发下方对应详细推导卡展开（2 处 trigger_shape）
- **Fact IDs**: F003, F004
- **page_rhythm**: dense

### Part 6: 用在哪里，以及下一步

#### Slide 14 - 你每天都在用的四个傅里叶

- **Audience move**: 把变换当成黑板上的考题 → 认出照片压缩、医院核磁、路由器 Wi-Fi 与耳机均衡器都在跑它
- **Relationships**: 图像 JPEG、医学 MRI、无线 Wi-Fi、音频均衡四领域构成 membership（同属已落地的工业标准）；每个领域与其物理信号、频域操作和标准出处构成 link
- **Composition**: 左侧窄图标栏对齐右侧四行四列原生学术语义表格（应用领域 | 物理信号 | 频域操作与参数 | 标准与出处），下方横贯 JPEG 8×8 二维 DCT 原生公式带与括号读法
- **Title**: 图像、医学、无线、声音
- **Core message**: 频域思想早已写进国际标准，支撑着每天接触的影像、医疗与通信设备
- **Content**: 四领域应用矩阵：JPEG 图像压缩（8×8 块做 DCT，量化与熵编码，ITU-T T.81, 1992）；MRI 医学成像（沿 k 空间轨迹采样后逆变换重建，Twieg, 1983）；Wi-Fi 无线通信（20 MHz OFDM 用 64 点 FFT、48 数据+4 导频子载波、间隔 312.5 kHz 整理，IEEE 802.11a-1999）；音频均衡（频域乘传递函数 G(ω) 再逆变换，卷积定理 NIST §1.14） · 下方展示基线 JPEG 的二维 8×8 DCT 原生公式
- **Mathematical content**: S_{vu} = \frac{1}{4} C_u C_v \sum_{x=0}^{7} \sum_{y=0}^{7} s_{yx} \cos\frac{(2x+1)u\pi}{16} \cos\frac{(2y+1)v\pi}{16}
- **Visualization**: 四领域工程应用矩阵 `applications-matrix`（4 行 4 列纯文本学术细线原生语义表）；`Native-ready` applications-matrix=yes
- **Motion suggestion**: 图标轨与原生语义表协同自上而下展开，随后呈现下方二维 DCT 公式带与总结注记
- **Fact IDs**: F005, F006, F007, F008, F010
- **page_rhythm**: dense

#### Slide 15 - 带走三句话，和三条延伸路径

- **Audience move**: 听完一节 45 分钟公开课 → 带走三条可复述的核心心法与三处权威可点击的原始文献/课程入口
- **Relationships**: 三条核心结论与全卷各节构成 parent-membership；三条可点击参考入口与动手实践构成并列延伸路径（membership / contrast）
- **Closing impact**: 收束（binding）——「记号是门槛，思想不是：傅里叶变换只是把『怎么变』翻译成『由哪些频率组成』」，配全卷最后一条朱红左竖条公式带
- **Composition**: 上方三条浅灰细条带归纳全课三句核心结论，中段左右两张锐角切角面板分别提供「权威文献与公开课（含 3 处可点击原链）」与「课后动手检验」，底部以可逆变换公式带与收束句落幕
- **Title**: 三句话，和继续走下去的路
- **Core message**: 会读变换对、会用卷积定理、讲清 FFT 为何变快，这节课就真正到位了
- **Content**: 三句带走结论：一、时域与频域是同一份信息的两种写法，靠一对积分互译；二、滤波、均衡与模糊在频域都是一次乘法（卷积定理）；三、FFT 没换数学，只换了算路（O(N²) → O(N log N)） · 权威延伸阅读（可点击超链接）：Stanford EE261 公开课、NIST DLMF §1.14 积分变换手册、Cooley & Tukey 1965 原始论文 · 动手检验：自己手写一个 8 点 DFT，并与标准库逐项核对 · 收束公式与结语
- **Mathematical content**: f(t) \xrightarrow{\;\mathcal{F}\;} F(\omega) \xrightarrow{\;\mathcal{F}^{-1}\;} f(t)
- **Hyperlinks**: Stanford EE261 课程 → https://see.stanford.edu/Course/EE261 ; NIST DLMF §1.14 → https://dlmf.nist.gov/1.14 ; Cooley & Tukey (1965) 论文 → https://ui.adsabs.harvard.edu/abs/1965MaCom..19..297C
- **Motion suggestion**: 三条核心结论依次亮出，随后呈现延伸文献与动手建议面板，最后落脚在可逆变换公式带与收束语
- **Fact IDs**: F003, F010, F012
- **page_rhythm**: anchor

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 每页一段连贯流畅的公开课口语讲稿：开篇一句自然承接上一页，中段逐符号把页面上的公式、图表与表格读成直觉人话（点出交互页如何点击展开与对比页的重点停顿），结尾一句点明本页带走结论或引出下一页问题；历史年份、论文出处与标准参数在讲稿中自然口述核对，不杜撰页面外的新数字，不写入任何 Markdown 列表标记或舞台提示标签
- **Total duration**: 约 45 分钟（15 页，平均每页 2.5–3.5 分钟，核心推导与交互页略长）
- **Notes style**: 讲授式口语，面向大一新生与工程师的清晰解释度，自然融入课堂提问互动
- **Presentation purpose**: 先教会时域→频域这条路径，再让公式、图表与表格成为可带走复用的原生素材
