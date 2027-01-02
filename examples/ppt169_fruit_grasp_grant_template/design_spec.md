<!-- ppt-master-schema: design-spec/v1 -->
# 柔性电子皮肤与鲜果抓取基金答辩 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 柔性电子皮肤与鲜果抓取基金答辩 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 10 |
| Primary Language | zh-CN |
| Target Audience | 国家自然科学基金工学与信息科学部评审专家 |
| Communication Intent | 以 Qiu et al. (Science Advances, 2024) 公开实验建立双模柔性电子皮肤三维力解耦与鲜果采摘的实证基线，剖析温漂与指端曲率引起的精度衰减瓶颈，继而提出“温度-曲率在线联合标定 + 安全力窗闭环控制”拟研究方案、分层对照实验协议与量化考核指标，论证立项必要性与可行性。 |
| Desired Audience Outcome | 评审专家认可温变与曲面安装耦合误差是制约易损鲜果无损采摘的核心科学瓶颈，确认拟开展多场联合标定、自适应力窗控制及三类鲜果对照实验逻辑严密、证据边界清晰、考核指标可核验。 |
| Core Message / Ask / Action | 在双模柔性电子皮肤基础上引入温度 T 与指端曲率 κ 在线联合标定矩阵，将鲜果抓取法向力稳定约束于安全力窗 [F_min(μ), F_max(E)] 内，显著压降误判与损伤风险。 |
| Delivery Context | 基金答辩 8 分钟现场投影汇报，兼顾会后专家逐页翻阅核查实验参数、图源与验收指标；页面切换采用平滑淡入，不启用页内对象动画。 |
| Artifact Afterlife | 评审专家会后存档核查与项目立项执行基准材料。 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Template Application | 严格按结构化版式复用已安装的 `grant_defense` Deck 模板（单母版 `grant`“基金答辩”；`opening` 用于第 1 页，`evidence` 经 `02_content`/`02a_content_evidence`/`02b_content_mechanism` 用于第 2–9 页，`closing` 经 `03_ending` 用于第 10 页），逐字保留全部母版/版式外框原子与占位槽，并在中央开放区重建来自原论文的裁剪图件、原生图表、原生表格、可编辑公式与克制蓝红灰科学图示。 |
| Template Reuse Scope | layout |
| Template Adherence | strict |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user confirmed (8-minute grant defense script) |
| Custom Animations | disabled — user confirmed (transitions-only NSFC grant defense, -t fade -a none) |
| Narration Audio | disabled — default |
| Required Coverage | 严格区分 2024 年 Science Advances 公开基线（第 1–5 页）与本申请拟开展研究及拟设验收指标（第 6–10 页）并杜绝业绩混淆或内部编号泄漏；全套仅使用 12 张真实论文原图裁剪面板且零 AI 生图；系统给出温变-曲率联合标定矩阵、安全力窗控制闭环、三类鲜果分层实验协议及可核验量化指标 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style (Reference)
- **Mode**: pyramid
- **Visual style**: data-journalism

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FFFFFF | White academic paper ground (master `paper`) |
| Secondary background | #F7FBFF | Bordered claim field and quiet plot surface |
| Primary | #00578D | NSFC academic blue chapter flag, titles, primary data series, conclusion band |
| Accent | #B5121B | Surgical crimson emphasis strictly for focal failure conditions, bottleneck contrast, and core calibration hypothesis |
| Secondary accent | #88B6CF | Flag edge, secondary chevron, and published baseline comparison series |
| Body text | #152536 | High-contrast dark ink for claims, prose, and table body |
| Secondary text | #405F76 | Captions, axis titles, sources, and contact info |
| Divider | #A6BDCD | Hairline rules, figure dividers, and table gridlines |

### Supporting Palette (Reference)
- **Deep blue**: `#003C6C` — high-emphasis blue structural faces and active stage contrast
- **Mid slate blue**: `#4A80A8` — intermediate tonal step in multi-stage mechanisms and charts
- **Pale blue tint**: `#CDE5F4` — cross-section and safe-window band fill
- **Ice blue guide**: `#EAF4FC` — restrained annotation strips beside scientific figures

### AI Image Strategy (Reference)
- **Image Rendering**: none (AI image generation disabled; exclusively cropped panels from provided CC-BY-4.0 *Science Advances* figures).

## IV. Typography System

- **Title stack**: Microsoft YaHei, Arial
- **Body stack**: Microsoft YaHei, Arial

| Purpose | Anchor Size (px) |
| --- | ---: |
| Title | 39 |
| Subtitle | 24 |
| Body | 20 |
| Annotation | 16 |
| Footnote | 15 |
| Cover title | 52 |
| Cover subtitle | 28 |
| Chapter num | 36 |
| Display | 48 |

## V. Layout Principles

- **Layout (binding)**: Every slide strictly preserves the installed `grant_defense` Master (`grant` / `基金答辩`) and assigned Layout (`opening`, `evidence`, `closing`) perimeter atoms and placeholder slot bounds without altering slot IDs, types, indices, or coordinates.
- **Evidence clarity (binding)**: Keep cropped *Science Advances* scientific panels legible with original axes, legends, units, and scale bars intact, paired with concise Chinese callouts; avoid tinted rectangle cards with colored top/left accent stripes outside template conventions.

### Open-Field Spatial Guidance (Reference)
- Maintain clean white paper breathing room inside `(42, 163, 1196, 451)` using hairline dividers, baseline alignment, numbered `grant_defense` section pills (`#B5121B` focal / `#00578D` checks), native charts/tables, and solid-massing preset arrows for mechanisms.
- Keep palette restrained to the `#00578D` blue tonal family, neutral slate/gray, and surgical `#B5121B` crimson contrast (no multi-hue teal+amber clashes).

## VI. Icon Usage Specification (Reference)

- **Primary bundled library**: none

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P05 | chart | chart/horizontal_bar_chart | 101 颗白草莓采摘结果拆解与三维力解耦准确率工况衰减对照（两幅原生柱/条图） |
| P07 | table | table/comparison_matrix | 拟开展温度-曲率-倾角多场联合标定因子与对照基线矩阵 |
| P09 | table | table/record_table | 三类易损鲜果（白草莓/鲜葡萄/樱桃番茄）分层测试协议与真值判定表 |
| P10 | chart | chart/grouped_bar_chart | 原论文公开基线 vs 本申请拟设验收指标定量对比柱状图 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| Qiu_2024_bimodal_haptics_adp0348_p2_0.jpeg | Fig. 1A–B: Bionic bimodal electronic skin vs human skin and stable grasping vs harm/slippage comparison (CC BY 4.0) | adaptive | user | Existing |
| Qiu_2024_bimodal_haptics_adp0348_p4_1.jpeg | Fig. 2A–G: Dynamic/static 3D force sensing, exploded multilayer stack & fingertip photos with 1 cm scale bars, piecewise calibration curves C–F, frequency benchmark G (CC BY 4.0) | adaptive | user | Existing |
| Qiu_2024_bimodal_haptics_adp0348_p6_2.jpeg | Fig. 3A–F: Active vibrating softness classification A–D, elastic coefficient validation, and fresh/rotten grape 1D vs 3D 15-degree oblique grasping control (CC BY 4.0) | adaptive | user | Existing |
| Qiu_2024_bimodal_haptics_adp0348_p7_3.jpeg | Fig. 4A–G: Coarse texture FFT pitch analysis, 15-fabric CNN confusion matrix (92.17%), and 8-material friction coefficient validation (CC BY 4.0) | adaptive | user | Existing |
| Qiu_2024_bimodal_haptics_adp0348_p10_5.jpeg | Fig. 6A–D: White strawberry 3-stage picking pipeline, Brix-labeled experimental photos B(I–VI), 4-phase piezo/piezoresistive time-series C, and 16-group picking success rate D (CC BY 4.0) | adaptive | user | Existing |
| Qiu_2024_supplement_adp0348_p8_2.png | Fig. S3: FEM electric potential simulation under 2 N normal (~240 mV symmetric) and shear (−300 to 350 mV asymmetric) loading (CC BY 4.0) | adaptive | user | Existing |
| Qiu_2024_supplement_adp0348_p11_5.png | Fig. S6: Normal (92.8%) and shear (92.9%) force discrimination accuracy across 10–100 Hz (CC BY 4.0) | adaptive | user | Existing |
| Qiu_2024_supplement_adp0348_p13_7.png | Fig. S8: 1000-cycle loading/unloading fatigue stability for normal and shear piezo/piezoresistive channels (CC BY 4.0) | adaptive | user | Existing |
| Qiu_2024_supplement_adp0348_p15_9.png | Fig. S10: Oblique loading at 10/40/70 degrees on flat mount with 89.92% piezo and 91.11% piezoresistive discrimination accuracy (CC BY 4.0) | adaptive | user | Existing |
| Qiu_2024_supplement_adp0348_p16_10.png | Fig. S11: Temperature sensitivity curves at 25/35/45 °C showing pronounced normal and shear output surge (CC BY 4.0) | adaptive | user | Existing |
| Qiu_2024_supplement_adp0348_p17_11.png | Fig. S12: Mounting surface curvature comparison (flat, small curved, large curved) photos and normal/shear waveforms (CC BY 4.0) | adaptive | user | Existing |
| Qiu_2024_supplement_adp0348_p18_12.png | Fig. S13: Curved-surface oblique loading discrimination accuracy dropping to 85.51% piezo and 88.22% piezoresistive (86.9% avg) (CC BY 4.0) | adaptive | user | Existing |

## IX. Content Outline

### Part 1: 立项依据与已发表实证基线（Slides 01–05）

#### Slide 01 - 申请封面：柔性电子皮肤与鲜果无损抓取联合标定

- **Prototype**: 01_cover
- **Audience move**: 瞬间锚定基金答辩核心科学问题——双模柔性电子皮肤为何在真实鲜果采摘中仍需温变与曲率联合标定，并声明全部基线证据源自公开论文。
- **Relationships**: contrast（实验室双模感知能力 vs 真实鲜果安全力窗约束）与 link（仿生传感结构 → 安全力窗公式 → 鲜果采摘场景）
- **Rhythm**: anchor
- **Cover impact**: 中央开放区三联科学图谱：左侧原论文仿生双模叠层裁剪图（Fig. 1B），居中原生安全力窗模型与可编辑 OMML 公式 F_min(μ) ≤ F_n ≤ F_max(E)，右侧白草莓稳抓实拍图（Fig. 6B），底部学术蓝结论带直击温漂与曲率耦合科学问题。
- **Composition**: 遵循 `01_cover.svg` 基金答辩外框；中央 `(48, 248, 1184, 290)` 以三等分细线展板承接“器件—力学窗—鲜果场景”逻辑链，中央留白突出蓝色安全力窗与深红失效边界，避免装饰性卡片堆砌。
- **Title**: 柔性电子皮肤与鲜果无损抓取联合标定
- **Core message**: 核心科学问题：温漂与指端曲率耦合误差如何破坏易损鲜果抓取安全力窗？
- **Mathematical content**: F_{\min}(\mu) \le F_n \le F_{\max}(E)
- **Content**:
  - 副标题：基于 Qiu et al. (Science Advances, 2024) 证据链与温变-曲率在线补偿方案
  - 左侧图件（Fig. 1B 裁剪）：FA 压电 + SA 压阻双模传感结构与仿人皮肤分工
  - 中央图件（原生力学窗 + OMML 公式）：防滑下限 F_min(μ) 与防压伤上限 F_max(E) 界定无损抓取安全窗
  - 右侧图件（Fig. 6B 裁剪）：机械手白草莓无损采摘实景（101 颗样本基线，82.18% 综合成功率）
  - 归属声明：全部既有实验数据均引自 Qiu et al., Science Advances 10, eadp0348 (2024), CC BY 4.0，未列作申请团队前期业绩（Fact IDs: F001, F003, F006, F033）

#### Slide 02 - 01 立项依据：鲜果无损抓取的双边力学约束与单维局限

- **Prototype**: 02a_content_evidence
- **Audience move**: 建立易损鲜果抓取必须同步约束力上限与力下限的物理共识，说明固定载荷与单维法向传感为何必然失效。
- **Relationships**: contrast（缺失软硬度→压伤 vs 缺失纹理→滑脱 vs 双模反馈→稳抓）与 order（下限 F_min → 安全窗 → 上限 F_max）
- **Rhythm**: dense
- **Composition**: 遵循 `02a_content_evidence` 左高右叠双栏：左侧红色编号面板展呈 Fig. 1B(II) 完整抓取失效实证对照，右上蓝色面板以可编辑 OMML 不等式与块状力轴直观界定安全力窗，右下以无框发丝线三行对照单维/固定载荷物理盲区。
- **Title**: 鲜果无损抓取的双边力学约束与单维感知局限
- **Core message**: 易损鲜果抓取须同时满足防压伤上限与防滑脱下限，缺失软硬度或纹理任一模态均导致失效
- **Mathematical content**: F_{\min}(\mu) = \frac{m g}{\mu_{\text{eff}}} \le F_n \le F_{\max}(E, R)
- **Content**:
  - 面板 1（Fig. 1B(II) 裁剪）：无软硬度感知导致过载压伤（Harm）；无纹理感知导致切向滑脱（Slippage）；软硬度 + 纹理双模协同实现法向/剪切力反馈稳抓（Fact IDs: F003, F030）
  - 面板 2（安全力窗力学模型）：软硬度（弹性模量 E）决定防压伤上限 F_max，界面摩擦特性（μ）决定防滑脱下限 F_min（Fact IDs: F003）
  - 面板 3（三项物理盲区）：固定载荷压伤软果；斜向接触引入剪切分量导致仅法向软硬度误判；滑动忽略剪切力与滑移则无法由纹理估计摩擦系数（Fact IDs: F004, F005）

#### Slide 03 - 02 文献证据：仿生 FA+SA 双模叠层与三维力解耦机理

- **Prototype**: 02a_content_evidence
- **Audience move**: 用原论文器件结构、有限元电势分布和分段标定曲线，证明双模电子皮肤在常温平面下具备高精度三维力解耦基础。
- **Relationships**: parent（双模叠层组成）与 contrast（法向对称电势 vs 剪切非对称差分，FA 瞬态 vs SA 稳态）
- **Rhythm**: dense
- **Composition**: 遵循 `02a_content_evidence` 左高右叠：左侧红标面板放置 Fig. 2B 叠层分解与带 1 cm 比例尺指端实物图及精炼材料参数表；右上蓝标面板全幅展示 Fig. S3 有限元法向/剪切电势云图；右下蓝标面板并排呈现 Fig. 2C–D 标定曲线与整机带宽/分辨率/寿命摘要。
- **Title**: 双模仿生电子皮肤结构与四通道三维力解耦机理
- **Core message**: 压电（FA）捕瞬态振动、压阻（SA）测稳态载荷，经 2×2 阵列差分解耦法向与剪切三维力
- **Content**:
  - 面板 1（Fig. 2B 裁剪 + 参数）：压电层 28 μm P(VDF-TrFE)（3×3 mm，120 °C 退火 2 h、70 MV/m 极化 30 min，d_33=28 pC/N）；压阻层 102 μm CNT/硅橡胶（3×3 mm，偏置电流读压）；方台形 PDMS 凸台、100 μm PI 基底 150 nm Au 电极及两侧 50 μm PET 封装（保留原图 1 cm 比例尺；不引用正文/方法冲突的凸台具体毫米数值）（Fact IDs: F006, F007, F008, F009, F012, F035）
  - 面板 2（Fig. S3 完整裁剪）：2 N 载荷下有限元仿真显示法向加载四单元电势对称约 240 mV；x 向剪切下阵列电势 −300 至 350 mV，c1/c3 增强、c2/c4 变化极小，实现三维力解耦（Fact IDs: F010, F011, F039）
  - 面板 3（Fig. 2C–D 裁剪 + 整机指标）：0.1–7 N 标定（n=3），以 1 N 分段：压电法向 70.6 / 35.8 mV/N、剪切 179.1 / 261 mV/N；压阻法向 692 / 152 mV/N、剪切 839 / 85 mV/N；整机 0.01–35 N（分辨率 0.01 N）、0–300 Hz（5–300 Hz 动态 + 静态）、法向/剪切准确率 92.8% / 92.9%、>1000 次无漂移、60 天稳定（Fact IDs: F013, F014, F015, F016, F017, F018, F019）

#### Slide 04 - 03 文献证据：斜向接触软硬度校正与表面纹理摩擦反演

- **Prototype**: 02_content
- **Audience move**: 通过鲜葡萄 15° 斜触对照与 8 材料摩擦标定，证实“轻敲定上限 + 滑动定下限”在受控条件下的有效性。
- **Relationships**: contrast（一维 2 N 压破鲜葡萄 vs 三维识别 15° 角 0.5 N 稳抓）与 order（主动轻敲初分 A–D → 自适应施载求弹性系数；恒定法向滑动 → 剪切反演 μ）
- **Rhythm**: dense
- **Composition**: 遵循 `02_content` 开放画布，以中央发丝竖线分左右双证据栏：左栏上部以原生块状箭头串起两步软硬度测量流，下部完整呈现 Fig. 3F 鲜葡萄 1D/3D 抓取对照原图并叠以中文醒目标注；右栏上部嵌 Fig. 4G 8 材料摩擦系数对照原图，下部以对齐数据行总结 FFT 节距主频、15 织物 CNN 与食管离体边界。
- **Title**: 三维解耦实现斜向接触软硬度判别与摩擦估计
- **Core message**: 15° 斜向触碰下三维反馈避免葡萄压破（0.5 N 稳抓），滑动模态实现 <10% 摩擦系数误差
- **Content**:
  - 左栏软硬度与鲜葡萄对照（Fig. 3C–F 裁剪）：1 N / 10 Hz 轻敲 8 类材料按压电峰值初分 A–D 档，再按档施加 0.5 / 2 / 5 / 10 N 载荷由压阻估计弹性系数，平均相对误差 <10%（Table S2）；鲜葡萄个例对照中，一维反馈误判 B 档并以 2 N 压破，三维反馈识别 15° 接触角校正为 A 档以 0.5 N 稳定抓取（按正文描述引用 Fig. 3F 整图）（Fact IDs: F022, F023, F024, F036, F039）
  - 右栏纹理与摩擦估计（Fig. 4G 裁剪 + 关键验证指标）：滑动时压阻监测恒定法向力、压电测量动态剪切力，8 材料摩擦系数误差 <10%（Table S3）；0.5–3 mm 规则节距 FFT 主频随节距增大单调降低；15 类织物 4 通道三维 CNN 准确率 92.17%（一维对照 >54.55%）；离体猪食管 50 次滑动分类 98.44%（80/20 划分，未验证人体临床）（Fact IDs: F025, F026, F027, F028, F029）

#### Slide 05 - 04 核心瓶颈：白草莓采摘失效拆解与温变、曲率衰减证据

- **Prototype**: 02_content
- **Audience move**: 将叙事从“已发表成果”急转为“立项核心瓶颈”——用 101 颗白草莓失效结构、解耦准确率衰减原生双图以及 Fig. S11/S12 原始漂移波形，证明常温平面标定在真实采摘中存在刚性短板。
- **Relationships**: contrast（平面正压 92.8% → 斜向 90.5% → 弯曲安装 86.9% 的阶梯衰减；成功 83 vs 识别错 12 / 破裂 5 / 滑脱 1）与 link（温度与曲率物理漂移 → 力解耦劣化 → 真实采摘误判风险）
- **Rhythm**: dense
- **Native-ready**: p05-strawberry-breakdown=yes; p05-accuracy-drop=yes
- **Composition**: 遵循 `02_content` 开放画布构建三列实证墙：左列展呈 Fig. 6B 真实白草莓采摘对照与单果参数；中列上下排布两幅原生 Excel 柱/条图（表 S4 101 颗白草莓结果拆解 + 工况准确率阶梯衰减，红柱直指 12 次误判与 86.9% 弯曲跌落）；右列上下嵌 Fig. S11 C（25/35/45 °C 压阻输出暴增）与 Fig. S12 A（平面/小曲率/大曲率实拍波形）。
- **Title**: 白草莓采摘失效拆解与温变、曲率引发的精度衰减
- **Core message**: 101 颗白草莓综合成功率 82.18%（18 次失效中 12 次误判），温漂与弯曲安装显著劣化力解耦
- **Content**:
  - 左列（Fig. 6B 裁剪）：甜度计辅助判定熟度；无传感导致误采生果或压伤熟果，仅软硬度反馈仍有滑脱，加入纹理反馈实现稳抓；单果实测敲击峰值 147 mV（C 档上限 5 N），12.76 mm/s 滑动估 μ=0.72（初始 2.16 N → 稳态法向 2.37 N、剪切 1.66 N）（Fact IDs: F030, F031, F032）
  - 中列上图（原生条形图 `p05-strawberry-breakdown`）：按原论文表 S4 的 16 组逐项复算（共 101 颗，58 熟果 + 43 未熟果）：成功 83（82.18%）、识别错误 12（11.88%）、破裂 5（4.95%）、滑脱 1（0.99%）；注明按作者标签统计，不能直接断定单一误差来源（Fact IDs: F033, F037）
  - 中列下图（原生柱状图 `p05-accuracy-drop`）：三维力解耦准确率从平面法向 92.8% / 剪切 92.9%，降至平面 10°/40°/70° 斜向 90.5%，再跌至弯曲安装表面 86.9%（Fact IDs: F017, F020）
  - 右列（Fig. S11 C & Fig. S12 A 裁剪）：25/35/45 °C 升温显著放大压电与压阻输出，原文指出超出室温须重标定或温度补偿；平面与两种弯曲表面贴合改变响应形态（Fact IDs: F021, F038）

### Part 2: 拟开展研究方案、实验协议与验收指标（Slides 06–10）

#### Slide 06 - 05 拟开展研究：温变-曲率耦合漂移的联合标定核心假设

- **Prototype**: 02b_content_mechanism
- **Audience move**: 承接第 5 页瓶颈，提出本项目核心科学假设与数学映射模型，清晰划定“原论文证据”与“拟研究方案”的界线。
- **Relationships**: link（温变 T + 曲率 κ 扰动 → 灵敏度漂移 → 拟建联合标定逆矩阵 M(T,κ) → 安全力窗收敛）与 contrast（既有静态平面标定 vs 拟设变温曲面在线联合校正）
- **Rhythm**: dense
- **Composition**: 遵循 `02b_content_mechanism` 标志性中央闭环机理图：中央四段原生 `blockArc` 环绕核心科学问题“温变 T + 曲率 κ 如何保住安全力窗？”（蓝灰阶梯三段 + 深红高亮拟建联合补偿段），左侧两段附 Fig. S11/S12 缩略证据解释物理扰动源，右侧以可编辑 OMML 矩阵方程与 H1/H2 可检验假设明确本申请拟研究突破口。
- **Title**: 核心科学假设：温变-曲率耦合漂移的联合标定机制
- **Core message**: 拟验证核心假设：引入指端曲率 κ 与温度 T 联合标定矩阵，可抑制力估计漂移并压缩误判率
- **Mathematical content**: \hat{\mathbf{F}} = \mathbf{M}(T, \kappa)^{-1}(\mathbf{V} - \mathbf{b}(T, \kappa))
- **Content**:
  - 左侧扰动源（原论文证据）：温度灵敏度漂移（Fig. S11，25–45 °C 压阻输出显著抬升）与指端曲面预应变（Fig. S12–S13，曲面斜向解耦降至 86.9%）（Fact IDs: F020, F021, F038）
  - 中央四阶段耦合闭环：温变-曲率耦合输入 (T, κ, α) → 敏感层零点与增益非线性漂移 → 拟建联合标定逆解耦模型（深红核心） → 动态安全力窗 [F_min(μ̂), F_max(Ê)] 闭环稳定（Data class: scenario）
  - 右侧拟检验假设（拟研究）：可编辑 OMML 补偿方程；假设 H1（拟验证）：联合标定在 15–45 °C 与多曲率指面下显著收敛斜向力解耦误差；假设 H2（拟验证）：校正后的软硬度与摩擦估计可减少分档误判并将夹持力稳定保持在安全力窗内（Data class: scenario）

#### Slide 07 - 06 拟开展研究：研究内容一——多场耦合标定实验与解耦算法

- **Prototype**: 02_content
- **Audience move**: 将核心假设落地为具体可复现的多场标定实验矩阵与轻量化在线补偿算法架构，打消专家对“温-曲如何定量建模”的疑虑。
- **Relationships**: contrast（拟设多场联合标定工况 vs 常温平面单点对照基线）与 order（原始电压+温度+曲率 → 双参数校正 → 实时三维力输出）
- **Rhythm**: dense
- **Native-ready**: p07-calib-matrix=yes
- **Composition**: 遵循 `02_content` 开放画布，左窄右宽非对称布局：左栏放置 Fig. S13 B/D 弯曲斜向解耦精度原图（85.51% / 88.22%）作为既有基线视觉锚点；右栏上部部署原生对比矩阵表格（`p07-calib-matrix`）完整列明温度/曲率/倾角/补偿模型四维拟设因子，下部用三枚连贯原生 `homePlate` 块状箭头呈现轻量化在线推理链路。
- **Title**: 研究内容一：温度-曲率耦合标定实验与解耦算法
- **Core message**: 拟构建多场温度-曲率标定台架，对比未补偿基线与联合非线性解耦模型在斜向加载下的精度
- **Content**:
  - 左栏基线锚点（Fig. S13 B/D 裁剪）：原论文弯曲表面 10°/40°/70° 加载压电 85.51%、压阻 88.22%（均值 86.9%），缺乏跨温与曲率参数化补偿（Fact IDs: F020）
  - 右上原生对比表 `p07-calib-matrix`（拟研究方案，Data class: scenario）：
    - 环境温度 T：拟设 15 / 25 / 35 / 45 °C（覆盖冷链至温室），对照 25 °C 常温单点标定，观测零漂与分段灵敏度斜率
    - 指端曲率 κ：拟设平面 + R=25 / 15 / 10 mm 仿指曲面，对照平面刚性基座，观测 4 通道对称度与凸台预应变偏置
    - 接触倾角 α：拟设 0° / 15° / 40° / 70° 斜向加载（0.1–7 N），对照单维法向与无补偿三维，观测 Fx/Fz 均方根误差与准确率
    - 补偿模型：拟设分段多项式与轻量化残差 MLP 联合逆映射，对照线性静态矩阵，观测跨温跨曲率留一误差与推理延迟
  - 右下在线补偿链路（拟研究）：四路电压 V + 片上热敏温度 T + 指面曲率 κ → 零点/增益双参数校正 → 实时输出解耦三维力 (F̂_x, F̂_y, F̂_z)

#### Slide 08 - 07 拟开展研究：研究内容二——安全力窗在线估计与闭环抓取控制

- **Prototype**: 02_content
- **Audience move**: 展示标定后的三维力如何接入机械手控制闭环，并通过四组消融实验严谨剥离联合标定的独立增益。
- **Relationships**: order（联合标定 → 主动轻敲定上限 → 微滑移定下限 → 伺服稳抓 + 滑移反馈回环）与 contrast（G0/G1/G2/G3 四组递进消融对照）
- **Rhythm**: dense
- **Composition**: 遵循 `02_content` 开放画布，采用上闭环下双证结构：上部全宽以四级原生块状箭头（`homePlate`）+ 底部闭环反馈带清晰构建“标定—定上限—定下限—稳抓伺服”实体骨架（深红标记新增温-曲标定环节）；左下裁剪呈现 Fig. 6C 压电四阶段时序波形作单果参照，右下以无框发丝线四行精炼呈现 G0–G3 拟设消融对照。
- **Title**: 研究内容二：安全力窗在线估计与自适应抓取闭环
- **Core message**: 拟将联合标定三维力接入“轻敲定上限—微滑定下限—闭环稳抓”架构，把抓取力锁定在安全窗内
- **Content**:
  - 上部闭环控制框架（拟研究，Data class: scenario）：① 温-曲联合标定（新增，V, T, κ → F̂_x, F̂_z）→ ② 主动轻敲定上限（1 N / 10 Hz 估刚度 Ê → F_max）→ ③ 微滑移定下限（FA 频谱 + SA 法向估 μ̂ → F_min）→ ④ 安全力窗伺服（F_target = F_min + λ(F_max − F_min)）+ 滑移/剪切突变回环微调 λ
  - 左下原论文基准波形（Fig. 6C(I) 局部裁剪）：预压 → 振动轻敲（147 mV，C 档 5 N 上限）→ 压滑（12.76 mm/s，μ=0.72，初力 2.16 N）→ 稳抓（法向 2.37 N、剪切 1.66 N）（Fact IDs: F031, F032）
  - 右下四组消融设计（拟研究，Data class: scenario）：G0 无触觉固定力、G1 仅软硬度无摩擦校正、G2 复现常温平面双模未补偿基线、G3 启用温-曲联合标定与安全力窗闭环（拟验证组）

#### Slide 09 - 08 实验方案：多品种鲜果分层测试矩阵与误差归因协议

- **Prototype**: 02_content
- **Audience move**: 展示大样本多品种实验设计的严谨性与防混同归因方法，直接回应原论文表 S4 难以区分误差来源的局限，并给出三年进度安排。
- **Relationships**: membership（三类代表性易损鲜果测试样本集）与 order（传感层→识别层→控制层三层归因；第 1–3 年研究里程碑）
- **Rhythm**: dense
- **Native-ready**: p09-exp-protocol=yes
- **Composition**: 遵循 `02_content` 开放画布，上表下双栏结构：上部全宽原生记录表格（`p09-exp-protocol`）系统列出白草莓、鲜葡萄、樱桃番茄三类鲜果的拟设样本规模（合计 400 颗）、温-曲测试工况与真值损伤复检标准；左下以编号三步归因树隔离感知/识别/控制误差，右下以三枚原生块状阶段条清晰呈现三年里程碑。
- **Title**: 多品种鲜果实验协议、样本规模与失效归因方案
- **Core message**: 拟以白草莓、鲜葡萄、樱桃番茄三类易损果开展大样本分层对照，独立量化传感误判与控制失效
- **Content**:
  - 上部原生表格 `p09-exp-protocol`（全部为拟开展实验协议，Data class: scenario）：
    - 白草莓（主基准果）：极软果肉/籽粒纹理，拟 n=160 颗（熟/未熟各半），15/25/38 °C、R=15 mm 指面，糖度计 Brix + 24 h 褐变复检
    - 鲜葡萄（高滑移果）：光滑蜡质果皮/易斜触破裂，拟 n=120 颗（含 15°/30° 斜触），20/35 °C、R=15 mm 指面，高速相机记滑移与开裂
    - 樱桃番茄（薄皮张力果）：窄破裂力窗，拟 n=120 颗（多熟度分层），15/25/38 °C、R=10/25 mm 指面，质构仪标定离体压破阈值 F_max
  - 左下三层失效归因协议（拟设，规避原论文表 S4 仅按结果标签无法反推单因的局限，Fact IDs: F037；Data class: scenario）：① 传感解耦层（外置六维力真值比对 >10% 偏差）；② 模态识别层（对照 Brix/质构仪盲测标签统计分档错判）；③ 闭环控制层（核查力轨迹是否越出 [F_min, F_max]）
  - 右下三年里程碑（拟设，Data class: scenario）：第 1 年标定台架与离线模型；第 2 年嵌入式部署与 400 颗鲜果消融实验；第 3 年温室实采、小型化迭代（回应原论文小型化挑战，Fact IDs: F034）与开源标定集发布

#### Slide 10 - 09 考核指标：拟设量化验收目标、对照基线与预期成果

- **Prototype**: 03_ending
- **Audience move**: 用醒目、可核验的量化考核指标与原论文公开基线并排对比，同时提供极端温漂降级预案，给评审专家留下严谨、可落地、低风险的最终印象。
- **Relationships**: contrast（原论文公开基线 vs 本申请拟设验收指标）与 membership（四项量化验收指标 + 核心交付与风险降级路径）
- **Rhythm**: anchor
- **Native-ready**: p10-target-vs-baseline=yes
- **Composition**: 遵循 `03_ending.svg` 总结与展望外框及 `grant_defense` 量化目标展示规范：上部全宽四列共享基线的 48 px 学术蓝大号拟设指标（含对比符、单位、明确“拟设目标”标记、测试边界与原论文对照基线，无多余套框）；左下原生分组柱状图（`p10-target-vs-baseline`）可视化基线→目标跃升幅度；右下以发丝线精炼列出两项核心交付与极端高温降级预案。
- **Title**: 拟设量化考核指标、验收基线与预期成果
- **Core message**: 各项拟设指标均锚定原论文公开基线并明确测试边界与可核验验收条件
- **Content**:
  - 上部四项量化验收指标（均为拟设验收目标，非已实现业绩，Data class: scenario；基线引自 Fact IDs: F020, F033, F037）：
    - 变温曲面三维解耦准确率：拟设 ≥ 92%（15–45 °C、R=10–25 mm、10°–70°；对照原论文弯曲 86.9%）
    - 白草莓综合无损采摘成功率：拟设 ≥ 92%（n=160 颗分层盲测含生熟判别；对照原论文 101 颗 82.18%）
    - 熟果压伤与滑脱综合失效率：拟设 ≤ 3%（三类鲜果共 400 颗，24 h 褐变复检；对照原论文破裂+滑脱 5.94%，6/101）
    - 在线温-曲补偿推理延迟：拟设 ≤ 10 ms（嵌入式闭环采样 ≥100 Hz，示波器与日志实测验收）
  - 左下原生分组柱状图 `p10-target-vs-baseline`（%）：曲面斜向力解耦（86.9 → 92.0）、白草莓采摘成功率（82.2 → 92.0）、非误判识别率（88.1 → 95.0，基线按 89/101 复算）
  - 右下预期成果与风控预案（拟设，Data class: scenario）：核心交付（温-曲联合标定模型与多工况开源标定集；自适应无损抓取原型与 400 颗公开复现实验报告）；降级预案（若 >40 °C 压阻漂移超预期，切换压电瞬态判档 + 间隔归零偏置分段策略）

## X. Speaker Notes Plan (Reference)

- 总时长约 8 分钟（约 1500–1700 字），面向国家自然科学基金评审专家，语态客观克制、证据边界清晰：
  - P01（40 秒）：直陈科学问题与文献归属边界，引出“安全力窗”。
  - P02–P05（3 分 20 秒）：紧扣 Qiu et al. (2024) 证据链，按“双边力学约束 → 双模器件与解耦 → 斜触与摩擦验证 → 101 颗白草莓失效拆解与温/曲漂移短板”递进铺垫立项必要性。
  - P06–P09（3 分 10 秒）：重点阐述温-曲联合标定核心假设、2×3 多场标定台架、闭环控制与四组消融、三类鲜果 400 颗分层实验与三层归因协议，逐项强调“拟开展/拟设”。
  - P10（50 秒）：以四项锚定原论文基线的量化验收目标及极端温漂降级预案收尾，致谢请专家批评指正。

## Forbidden

- No AI-generated images (user)
- No per-object custom animations; use slide transitions only (user)
- Do not claim Qiu et al. (2024) published results as the applicant team's prior work (user)
- Do not leak internal fact IDs such as F001-F039 onto visible slides (user)
- Avoid tinted box cards with top or left colored accent stripes outside template conventions (user)
