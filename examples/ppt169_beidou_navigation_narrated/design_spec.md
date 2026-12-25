<!-- ppt-master-schema: design-spec/v1 -->
# 北斗：从一颗星到全球组网 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 12_rebuild_beidou_navigation_20261225 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | 面向公众与科普展厅的观众，期望直观理解北斗为何自主建设、如何实现全球组网及其对国家与生活的意义 |
| Communication Intent | 以自运行配音科普讲解片形式，讲清北斗自主建设动因、三步走战略、有源到无源技术跃迁、三轨混合星座、四星伪距原理、性能与短报文、产业规模与2035愿景 |
| Desired Audience Outcome | 能复述北斗三步走节点、理解混合星座与导通一体短报文优势、记住权威性能与产业刻度并认同自主时空体系价值 |
| Core Message / Ask / Action | 三十年三步走，北斗从1颗试验星跃升至30颗三轨混合星座全球组网，以自主可控的定位授时与独创短报文服务全球，迈向2035国家综合时空体系 |
| Delivery Context | 录屏/自运行配音科普讲解片（无讲解员在场，内嵌自动播放旁白语音与字幕锚定动效；兼顾常规静默版与原生可编辑图表表格版） |
| Artifact Afterlife | 科普展厅自动播放、公众线上传播与二次编辑复用的原生 PPTX 档案 |
| Content Divergence | stay close |
| Reading Mode | presentation |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user request & Narration Audio dependency |
| Custom Animations | enabled — user request |
| Narration Audio | enabled — user request |
| Required Coverage | 自主建设官方动因与八字原则；三步走精确节点与有源到无源跃迁；三轨混合星座参数与四星伪距通用原理；公开性能、短报文、七大服务、2024产业5758亿元及2035愿景 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: narrative
- **Visual style**: dark-tech

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #0B1730 | Primary deep-space navy canvas |
| Secondary background | #122344 | Elevated orbital telemetry surface |
| Primary | #38BDF8 | Orbital sky blue structural accent |
| Accent | #F5B041 | BeiDou gold focal highlight and active milestones |
| Secondary accent | #34D399 | Telemetry emerald secondary highlight and data series |
| Body text | #EAF2FF | High-contrast starlight primary copy |
| Secondary text | #94A3B8 | Cool silver-slate annotations and source metadata |
| Divider | #1E3A5F | Subtle deep-space grid hairlines and rules |

## IV. Typography System

- **Title stack**: Arial, Microsoft YaHei
- **Body stack**: Arial, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 24 |
| Title | 40 |
| Subtitle | 28 |
| Annotation | 18 |

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/satellite | 导航卫星与空间段载荷 |
| tabler-outline/rocket | 运载火箭发射与组网速度 |
| tabler-outline/globe | 全球覆盖与混合星座空间视图 |
| tabler-outline/world | 开放共享与国际合作服务 |
| tabler-outline/compass | 自主导航与方向基准 |
| tabler-outline/clock | 纳秒级高精度授时与原子钟 |
| tabler-outline/message-circle | 双向短报文通信 |
| tabler-outline/lifebuoy | 国际搜救与救灾减灾 |
| tabler-outline/ship | 远洋渔业与海上航行 |
| tabler-outline/truck | 交通运输与物流调度 |
| tabler-outline/tractor | 农林渔业与精准农业 |
| tabler-outline/bolt | 电力调度与电网同步 |
| tabler-outline/shield | 国家安全、自主可控与公共安全 |
| tabler-outline/device-mobile | 智能手机北斗定位终端 |
| tabler-outline/broadcast | 通信基站授时与信号播发 |
| tabler-outline/radar | 空间信号监测与星基增强 |
| tabler-outline/target | 精密定位与坐标锁定 |
| tabler-outline/link | 星间链路与兼容互操作 |
| tabler-outline/droplet | 水文监测与水域管理 |
| tabler-outline/cloud-storm | 气象测报与灾害预警 |
| tabler-outline/gauge | 测速精度与动态性能 |
| tabler-outline/sos | 紧急报警与遇险求救 |
| tabler-outline/stars | 星空背景与北斗七星意象 |
| tabler-outline/universe | 2035 国家综合时空体系 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 04 | table | table/comparison_matrix | 北斗一号、二号、三号三步走关键维度全景对比表 |
| Slide 05 | chart | chart/stacked_bar_chart | 北斗三代空间星座轨道构成堆叠柱状图（GEO/IGSO/MEO，3→14→30颗） |
| Slide 09 | chart | chart/grouped_bar_chart | 北斗三号公开服务定位精度上限对比（全球平均 vs 最差位置，水平与垂直） |
| Slide 13 | chart | chart/donut_chart | 2024年中国卫星导航与位置服务产业核心产值与关联产值占比环图 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_orbit_earth_fit.jpg | Deep-space Earth orbital horizon with cyan atmospheric limb and distant golden city glow | adaptive | user | Existing |
| scene_night_sea_fit.jpg | Midnight ocean with a solitary illuminated fishing vessel reflecting warm light on dark water | adaptive | user | Existing |
| app_scene_muted.jpg | Dusk muted landscape combining precision farmland furrows and distant port gantry cranes | adaptive | user | Existing |

## IX. Content Outline

### Part 1: 自主起步与三步走蓝图

#### Slide 01 - 北斗：从一颗星到全球组网

- **Audience move**: 从浩瀚地球轨道视角切入，建立对北斗三十年跨越的庄重好奇与情感共鸣
- **Relationships**: none
- **Rhythm**: anchor
- **Title**: 北斗：从一颗星到全球组网
- **Core message**: 三十年“三步走”，中国自主建成了服务全球的 30 颗混合星座卫星导航系统
- **Cover impact**: 全出血深空地球光弧背景叠加矢量北斗七星轨迹，以极简时空尺度拉开科普大幕
- **Content**: 主标题“北斗：从一颗星到全球组网”；副标题“三十年‘三步走’，从 1 颗试验星到 30 颗混合星座的时空跃迁”；时间轴标尺“1994 启动 · 2000 首星 · 2012 亚太 · 2020 全球开通 · 面向 2035”；不使用页码与报告页眉（Fact IDs: F001, F002, F007, F031）
- **Composition**: 全出血 `cover_orbit_earth_fit.jpg` 配左侧柔和深空渐变遮罩（保留右下地球蓝光弧线），左上至中左排版大标题与北斗七星矢量星轨
- **Motion suggestion**: 标题与副标题依次从容淡入，北斗七星矢量连线与轨道弧随后浮现

#### Slide 02 - 为什么中国要自主建设卫星导航？

- **Audience move**: 理解卫星导航作为国家基础设施的战略价值，澄清官方定性与建设原则
- **Relationships**: 自主建设使命（目标） → 自主、开放、兼容、渐进四原则（支柱，membership）
- **Rhythm**: breathing
- **Title**: 为什么中国要自主建设卫星导航？
- **Core message**: 着眼于国家安全和经济社会发展需要，独立具备面向全球的全天候时空服务能力
- **Content**: 官方定性“中国着眼于国家安全和经济社会发展需要，自主建设运行的全球卫星导航系统，为全球用户提供全天候、全天时、高精度的定位、导航和授时服务”（Fact IDs: F001）；建设八字原则：自主（独立建设、发展和运行，具备独立向全球提供服务的能力）、开放、兼容、渐进（Fact IDs: F026）
- **Hyperlinks**: 北斗卫星导航系统官网 — 系统介绍 (`http://www.beidou.gov.cn/xt/xtjs/`)
- **Composition**: 左侧深空子午线矢量徽标承托官方定性引语，右侧四条高精度遥测条带呈现八字原则与图标
- **Motion suggestion**: 左侧官方使命定性先行出现，右侧四原则条带按字幕节拍逐条推入

#### Slide 03 - 2000 年深秋：第一颗试验星划破西昌夜空

- **Audience move**: 回到起步原点，感受从零到一发射首星并跻身世界第三的历史瞬间
- **Relationships**: 1994 立项启动 → 2000-10-31 首星发射 → 2003-05-25 第3星建成北斗一号（order）
- **Rhythm**: breathing
- **Title**: 2000 年深秋，第一颗试验星划破夜空
- **Core message**: 2000 年首星升空、2003 年三星建成，中国成为美俄之后第三个拥有卫星导航系统的国家
- **Content**: 1994 年北斗一号建设正式启动（Fact IDs: F031）；2000 年 10 月 31 日西昌卫星发射中心成功发射第一颗北斗导航试验卫星，年底发射 2 颗 GEO 建成投入使用（Fact IDs: F003, F031）；2003 年 5 月 25 日发射第 3 颗试验卫星增强性能，北斗一号全面建成，中国成为继美、俄之后第三个建立卫星导航系统的国家（Fact IDs: F004, F031）；同步独创双向短报文通信基因（Fact IDs: F033）
- **Composition**: 深空经纬坐标系上斜向升空的金色轨道弧线，大号焦点日期 `2000.10.31` 与三个发光节点沿弧线递进
- **Motion suggestion**: 轨道轨迹先绘出，随后三个年份节点与里程碑标签按旁白顺序依次点亮

#### Slide 04 - 三步走战略：从中国、亚太到全球的三级跳

- **Audience move**: 建立全片最核心的历史坐标系，一眼看透三代北斗在覆盖、规模与体制上的演进
- **Relationships**: 北斗一号 vs 北斗二号 vs 北斗三号在时间、覆盖、星座、体制与突破维度的跨代对比（contrast, order）
- **Rhythm**: dense
- **Title**: 三步走战略：中国、亚太到全球三级跳
- **Core message**: 从 3 颗试验星到 14 颗区域网，再到 30 颗全球网，每一步都完成体制与覆盖的双重跃迁
- **Native-ready**: p04-three-steps-table=yes
- **Content**: 顶部三阶段航标（中国 → 亚太 → 全球）；核心对比矩阵覆盖 5 维度：启动与建成节点（1994启动/2000建成·2003增强｜2004启动/2012-12-27区域开通｜2009启动/2020-06-23收官·07-31全球开通）、服务范围（中国及周边｜亚太大部分地区｜全球范围）、空间星座（3颗GEO｜14颗：5 GEO+5 IGSO+4 MEO及32个地面站｜30颗：3 GEO+3 IGSO+24 MEO）、定位体制（有源定位｜兼容有源+连续无源｜双体制继承+星间链路）、标志性突破（独创双向短报文｜突破容量与高动态瓶颈｜提前半年收官·提供全球与区域七大服务）（Fact IDs: F002, F005, F006, F007, F008, F019, F027, F031, F034, F035, F036）
- **Hyperlinks**: 北斗官网《“数”说北斗：三步走》(`http://www.beidou.gov.cn/yw/xwzx/202006/t20200615_20649.html`)
- **Composition**: 顶部三段航标条衔接下方全宽深空遥测风格原生对比表，底部精炼出处与官方链接
- **Motion suggestion**: 三阶段顶部标尺与原生对比矩阵同步登场，突出三代跨越感

#### Slide 05 - 两年半 18 箭 30 星：空间星座跨越式扩张

- **Audience move**: 通过精确数据直观感知星座规模跃迁与北斗三号密集组网的中国速度
- **Relationships**: 三代北斗轨道数量构成随时间跨越增长（order, membership）
- **Rhythm**: dense
- **Title**: 两年半 18 箭 30 星：星座的跨越式扩张
- **Core message**: 北斗三号以两年半 18 箭 30 星刷新世界导航组网纪录，比原计划提前半年收官
- **Native-ready**: p05-constellation-growth=yes
- **Content**: 左侧堆叠柱状图展示三代标称卫星构成：北斗一号（3 GEO，共 3 颗）、北斗二号（5 GEO + 5 IGSO + 4 MEO，共 14 颗）、北斗三号（3 GEO + 3 IGSO + 24 MEO，共 30 颗）（Fact IDs: F008, F027, F031, F034, F035）；右侧重点数据碑“18 箭 30 星”（两年半完成全球星座部署，创造世界导航卫星组网新纪录，2020 年 6 月 23 日 9 时 43 分第 55 颗导航卫星升空，提前半年全面完成）（Fact IDs: F006, F019）
- **Composition**: 左 62% 原生堆叠柱状图，右 33% 组网纪录大字碑与底部迷你地球轨道徽标（作为衔接下页的 Morph 锚点 `morph-earth-core` / `morph-sat-geo`）
- **Motion suggestion**: 柱状图与组网纪录碑按旁白分节揭示；右下角地球与 GEO 卫星为 P05→P06 Morph 起点

### Part 2: 核心技术跃迁与太空骨架

#### Slide 06 - 关键一跃：从“有源问答”走向“无源静听”

- **Audience move**: 破解大众最容易混淆的技术概念，明白为何无源定位彻底打开了全民应用天花板
- **Relationships**: 有源定位（双向问答，有时延/容量受限，但孕育短报文） vs 无源定位（单向静听，容量无限/高动态）+ 星间链路化解全球布站难题（contrast, link）
- **Rhythm**: dense
- **Title**: 关键一跃：从“有源问答”到“无源静听”
- **Core message**: 从发射信号“问答”转为只收不发“静听”，一举化解容量与高动态瓶颈，并保留短报文基因
- **Content**: 有源定位（北斗一号）：用户主动发射信号经卫星转发，存在时延、容量有限、难满足高动态，但由此独创导通一体双向短报文（Fact IDs: F032, F033）；无源定位（北斗二号新增、三号继承）：用户仅接收卫星播发信号即可自行解算，彻底解除用户容量限制并满足高动态需求（Fact IDs: F034）；星间链路（北斗三号）：卫星之间直接通信测距，解决“全球组网需要全球布站”的难题（Fact IDs: F035）
- **Composition**: 左侧由 P05 Morph 延续而来的地球核心与 GEO 卫星居中锚定上下/左右双对比链路图，上方金色虚线示“有源双向往返”，下方星蓝实线示“无源单向广播+星间链路”
- **Motion suggestion**: P05→P06 Morph 过渡使地球核与 GEO 卫星滑入舞台；随后有源回路、无源播发、星间链路三段分节显现

#### Slide 07 - 三轨混合星座：为什么北斗的高轨卫星更多？

- **Audience move**: 看懂北斗区别于其他全球系统的标志性太空构型，理解三类轨道的精密分工
- **Relationships**: 地球中心与 GEO、IGSO、MEO 三层轨道的同心/倾斜空间构成及服务分工（parent, membership）
- **Rhythm**: dense
- **Title**: 三轨混合星座：高轨抗遮挡的中国方案
- **Core message**: 3 颗 GEO + 3 颗 IGSO + 24 颗 MEO 协同运行，高轨占比更高、低纬度与城市抗遮挡优势显著
- **Content**: 标称空间星座 30 颗（Fact IDs: F008）：3 颗 GEO（高 35,786 km，定点东经 80°、110.5°、140°，提供 PPP-B2b 与星基增强）、3 颗 IGSO（高 35,786 km，倾角 55°，重点强化亚太高仰角覆盖）、24 颗 MEO（高 21,528 km，倾角 55°，Walker 24/3/1 星座覆盖全球，其中 6 颗搭载国际搜救载荷）（Fact IDs: F009, F016, F018）；混合星座高轨卫星更多，抗遮挡能力强，尤其低纬度地区优势更明显（Fact IDs: F020）
- **Hyperlinks**: 《北斗卫星导航系统公开服务性能规范（3.0版）》(`http://www.beidou.gov.cn/xt/gfxz/202105/P020210526215541444683.pdf`)
- **Composition**: 左 60% 大尺幅矢量三轨混合星座全景图（`morph-earth-core` 居中放大，金/蓝/绿三色精密绘出 GEO、IGSO 倾角轨与 MEO 轨道面），右 36% 三轨参数与抗遮挡优势卡片
- **Motion suggestion**: P06→P07 Morph 过渡将地球核推至轨道图圆心、GEO 卫星落位静止轨道；随后 IGSO/MEO 轨圈与右侧参数分层浮现

#### Slide 08 - 四星交会：如何从微弱电波算出三维坐标？

- **Audience move**: 用最直白的几何直觉与核心方程，看懂卫星导航为何至少需要同时锁定 4 颗卫星
- **Relationships**: 4 颗卫星已知坐标与测量伪距 → 联立求解三维位置 (x, y, z) 与接收机钟差 Δt（link）
- **Rhythm**: dense
- **Title**: 四星交会：微弱电波如何锁定三维坐标？
- **Core message**: 确定空间位置不仅要解出经纬高三个坐标，还必须引入第 4 颗卫星消除接收机时钟偏差
- **Mathematical content**: \rho_i = \sqrt{(x_i - x)^2 + (y_i - y)^2 + (z_i - z)^2} + c \cdot \Delta t
- **Content**: 通用卫星导航原理（本页不放外部引用数字，不标来源角标）：每颗卫星播发精确位置与发播时刻，接收机通过信号传播时间乘光速得到“伪距”；空间定位含 3 个坐标未知数 (x, y, z) 加上 1 个接收机时钟偏差 Δt，共 4 个未知数，因此至少需要同时观测 4 颗卫星建立方程组联立求解
- **Composition**: 左 52% 四星几何交会矢量图（由 P07 `morph-earth-core` 与 `morph-sat-meo-1` Morph 聚焦至地表接收点与四道交会弧线），右 44% 原生 OMML 伪距方程高亮展示区 + 下方两段变量图解（三维坐标 vs 钟差消除）
- **Motion suggestion**: P07→P08 Morph 过渡聚焦地球曲面与 MEO 卫星，随后四道伪距弧、OMML 公式与未知数拆解逐拍揭示

### Part 3: 公开性能、导通一体与七大服务

#### Slide 09 - 公开服务硬核指标：精度、速度与纳秒级时间

- **Audience move**: 用权威 3.0 性能规范实锤北斗的全球硬实力，建立从米级到分米级的精度刻度
- **Relationships**: 公开服务定位精度上限对比（全球平均 vs 最差位置）与测速/授时/可用性/精密单点定位并列（contrast, membership）
- **Rhythm**: dense
- **Title**: 公开服务硬核指标：米级定位与纳秒授时
- **Core message**: 全球平均水平定位优于 9 米、授时优于 20 纳秒、可用性超 99%，中国及周边 PPP 可达分米级
- **Native-ready**: p09-accuracy-benchmark=yes
- **Content**: 顶部三项全球平均 95% 指标：测速 ≤0.2 米/秒（Fact IDs: F011）、授时 ≤20 纳秒（Fact IDs: F012）、定位可用性 ≥99%（最差 ≥90%）（Fact IDs: F013），无源定位导航授时免费通过 B1C/B2a/B2b/B1I/B3I 播发（Fact IDs: F028, F029）；左下分组条形图对比 95% 定位精度上限：全球平均水平 ≤9m / 垂直 ≤10m，最差位置水平 ≤15m / 垂直 ≤22m，空间信号 SISRE ≤2m（Fact IDs: F010, F025）；右下 PPP-B2b 精密单点定位专卡：BDS 水平 ≤0.3m / 垂直 ≤0.6m，BDS+GPS 水平 ≤0.2m / 垂直 ≤0.4m，收敛 ≤30 分钟（Fact IDs: F016）
- **Composition**: 顶部三联大号遥测 KPI 栏 + 下左 58% 原生分组水平条形图 + 下右 38% PPP 分米级高亮面板
- **Motion suggestion**: 顶部三大核心数字先行落地，随后分组精度图与右下 PPP 增强卡按讲解节拍登场

#### Slide 10 - 独创短报文：没有地面信号时，天上能传话

- **Audience move**: 通过深夜远海渔船的真实意象，切身感受“既知道你在哪，也能告诉别人你在哪”的生命价值
- **Relationships**: 区域短报文（高容量高频） vs 全球短报文（全球可达）能力对比（contrast）
- **Rhythm**: breathing
- **Title**: 独创短报文：无信号海域的太空传话筒
- **Core message**: 导通一体是北斗独创基因，没有手机基站的深海荒漠也能靠卫星发回多达 1000 个汉字
- **Content**: 通信与导航一体化设计始于北斗一号（Fact IDs: F033）；区域短报文（中国及周边东经 75°–135°、北纬 10°–55°）：单次最大 ≤14,000 比特（约 1,000 个汉字，同一指标两种口径），成功率 ≥95%，平均时延优于 2 秒，频度平均 1 次/30 秒（Fact IDs: F014, F015, F017）；全球短报文：单次最大 560 比特（约 40 个汉字）（Fact IDs: F015）；无源定位免费，短报文需经北斗运营商注册申请（Fact IDs: F029）
- **Composition**: 全出血 `scene_night_sea_fit.jpg` 配左侧柔和半透明深海藏青渐变遮罩（保留右侧暗夜孤舟与暖灯倒影），矢量金色双向弧线从渔船连向右上角 GEO 卫星（`morph-geo-relay`），左侧呈现区域/全球双层指标卡片
- **Motion suggestion**: 左侧主标题与船-星通信光弧逐拍浮现，随后区域与全球短报文规格卡依次亮起；右上 `morph-geo-relay` 衔接 P11

#### Slide 11 - 两层服务版图：全球三大基础 + 亚太四大增强

- **Audience move**: 厘清北斗服务不是单一功能，而是“全球基础 + 区域增强”的七大立体服务体系
- **Relationships**: 全球服务（3 项）与 中国及周边增强服务（4 项）的层级包含与覆盖差异（membership, contrast）
- **Rhythm**: dense
- **Title**: 两层服务版图：全球三项 + 区域四项增强
- **Core message**: 面向全球提供定位授时、全球短报文与国际搜救，在中国及周边叠加四大高精度与高容量增强服务
- **Content**: 全球服务（3 项）：定位导航授时（RNSS）、全球短报文通信、国际搜救（6 颗 MEO 接收报警 + 24 颗 MEO 与 3 颗 IGSO 经星间链路提供返向链路，搜救定位精度 ≤5 千米）（Fact IDs: F018, F036）；中国及周边增强服务（东经 75°–135°、北纬 10°–55°，4 项）：区域短报文通信、精密单点定位（PPP-B2b）、星基增强（3 颗 GEO）、地基增强（Fact IDs: F015, F016, F017, F036）
- **Hyperlinks**: 国务院新闻办白皮书《新时代的中国北斗》(`https://www.gov.cn/zhengce/2022-11/04/content_5724523.htm`)
- **Composition**: 左右双舱深空架构面板（左星蓝全球舱 3 项，右北斗金区域增强舱 4 项，顶部由 P10 Morph 延续的 `morph-geo-relay` 卫星锚点连接两层服务范围标尺）
- **Motion suggestion**: P10→P11 Morph 使 GEO 卫星落位区域增强舱顶部；全球三项与区域四项按旁白左右依次展开

### Part 4: 千行百业、产业刻度与 2035 愿景

#### Slide 12 - 看不见的时空底座：融入八大关键领域

- **Audience move**: 将视线从太空拉回地面，看见北斗如何在农业、港口、电网、气象与救援中静默运转
- **Relationships**: 北斗时空基准 → 支撑 8 大国计民生重点领域（membership）
- **Rhythm**: breathing
- **Title**: 看不见的时空底座：融入八大关键领域
- **Core message**: 北斗早已超越地图指路，成为交通、农林、电力、通信与救灾不可或缺的底层时间与空间基准
- **Content**: 官方列举八大广泛应用领域：交通运输、农林渔业、水文监测、气象测报、通信授时、电力调度、救灾减灾、公共安全（Fact IDs: F021）；强调高精度定位与纳秒级授时共同服务国计民生（Fact IDs: F012, F021）
- **Composition**: 全出血 `app_scene_muted.jpg`（暮色农田与港口吊机）配上方及左侧柔和深空渐变遮罩（保留下方农田垄线与右侧港机剪影），画面上中区以 2×4 通透细边遥测条格展示八大领域及 `tabler-outline` 图标
- **Motion suggestion**: 顶部主标题先行，2×4 八大领域分两组平滑渐现，底部时空底座金句收束

#### Slide 13 - 2024 产业刻度：5758 亿元生态与 98% 手机渗透

- **Audience move**: 用最新可核验产业白皮书数据证明北斗已形成庞大民生产业生态，就在每个人掌中
- **Relationships**: 2024 年产业总体产值 5758 亿元拆分为核心产值与关联产值（membership），并列智能手机与终端普及规模
- **Rhythm**: dense
- **Title**: 2024 产业刻度：5758 亿元生态与全民普及
- **Core message**: 2024 年我国卫星导航与位置服务产值达 5758 亿元，国内 98% 智能手机已内置北斗定位
- **Native-ready**: p13-industry-output=yes
- **Content**: 2024 年度产业总体产值 5,758 亿元，同比增长 7.39%；其中核心产值 1,699 亿元（占比 29.51%），关联产值 4,059 亿元（占比 70.49%）（Fact IDs: F022）；国内约 2.88 亿部智能手机支持北斗定位（占具有卫星导航定位功能手机出货量 2.94 亿部的 98%）；国内卫星导航定位终端产品总销量超过 4.1 亿台/套（Fact IDs: F023）
- **Hyperlinks**: 新华网 2024 产业总产值报道 (`http://www.news.cn/politics/20250518/c81eaecabddd4ca79ffcfb1cb1ade4a7/c.html`)；中国卫星导航定位协会《2025中国卫星导航与位置服务产业发展白皮书》(`https://www.csgpc.org/detail/25204.html`)
- **Composition**: 左 52% 原生圆环图突出核心/关联产值构成与环心 5,758 亿元总值，右 44% 上下两块高对比终端普及率数据面板（98% / 2.88 亿部智能手机；>4.1 亿台/套终端总销量）
- **Motion suggestion**: 左侧产业圆环图与总产值先浮现，右侧 98% 手机渗透与 4.1 亿终端销量随后依次点亮

#### Slide 14 - 面向 2035：更加泛在、更加融合、更加智能

- **Audience move**: 回到最初的地球轨道视野，以 2035 国家综合时空体系的宏阔远景收束全片并留白回味
- **Relationships**: 2000 首星 → 2012 区域 → 2020 全球 → 2035 国家综合时空体系（order）
- **Rhythm**: anchor
- **Title**: 面向 2035：国家综合时空体系
- **Core message**: 以下一代北斗为核心，2035 年前建成更加泛在、更加融合、更加智能的国家综合时空体系
- **Content**: 官方远景目标：2035 年前，以下一代北斗系统为核心，建设完善更加泛在、更加融合、更加智能的国家综合时空体系（Fact IDs: F024, F030, F037）；全片历程回望条带：2000 首星（1→3 颗）→ 2012 亚太（14 颗）→ 2020 全球（30 颗）→ 2035 综合时空体系（Fact IDs: F002, F007, F024）；结语页省略常规页码
- **Hyperlinks**: 中国政府网 — 北斗三号全球卫星导航系统正式开通 (`https://www.gov.cn/xinwen/2020-07/31/content_5531676.htm`)
- **Composition**: 呼应封面的全出血 `cover_orbit_earth_fit.jpg` 配柔和深空遮罩，地球蓝光弧线之上以三道同心矢量星环托出“更加泛在 · 更加融合 · 更加智能”三大远景支点与底部历程收束条
- **Motion suggestion**: 2035 远景主命题先行升起，三道同心愿景节点依次亮起，底部三十年跨度收束条平稳落幕

## X. Speaker Notes

- **Narration mode**: Self-authored recorded/self-running Chinese science explainer (`video-design.md` §3). Write complete natural spoken narration to `notes/total.md` after `compile-lock` and before Step 6 SVG authoring, targeting ~5–7 minutes total spoken duration (~1,100–1,450 Chinese characters across 14 slides) with conversational narrative cadence, smooth slide-to-slide bridges, zero internal fact-ID citations, and exact factual consistency with every visible slide.

## Forbidden

- No AI image regeneration; strictly reuse the 3 provided images (user)
- Never display internal .facts.json IDs (e.g. F001) or workspace source filenames (e.g. .md) in any visible SVG text (user)
- Never cite external source footnotes or unverified numbers on Slide 08 positioning principle (user)
