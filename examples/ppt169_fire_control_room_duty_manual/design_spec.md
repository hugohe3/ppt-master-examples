<!-- ppt-master-schema: design-spec/v1 -->
# 消防控制室值班手册 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 消防控制室值班手册 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 16 |
| Primary Language | zh-CN |
| Target Audience | 新上岗消防控制室值班员（持证监控操作员） |
| Communication Intent | 内部岗前与在岗实操培训手册，用一条可推导的四级判断轴统合分散的消防国家标准与法律规范 |
| Desired Audience Outcome | 值班员能够依据四级判断轴按序处置火警信号、严守自动控制状态、完成交接班核查与台账归档 |
| Core Message / Ask / Action | 机制先于条文——守住自动状态、按四级判断轴快速核实与联动、落实现场与记录双闭环 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit request |
| Custom Animations | enabled — explicit request |
| Narration Audio | disabled — default |
| Template Application | Adopt built-in `duty-manual` style workspace (`templates/design_spec.style.duty-manual.md`) on flat Slide-local authoring: judgeable-sentence titles, mechanism-before-rule argument trace, left-edge four-section indicator bar (turning wholly warning color on off-axis counterexample), hairline dark-console blueprint grid, and explicit dark-ground native chart/table fills. |
| Template Reuse Scope | style |
| PPTX Structure Mode | flat |
| Required Coverage | 2024年全国与夜间火灾风险对比（国家消防救援局2025年发布）；GB 25506-2010值班编制、七类设备、10s/100s显传时限、水源阀门配电自动态、应急三步程序、万条记录及八类档案；整理所得四级判断轴（标明整理）；《消防法》第16/17/60条；《消防设施操作员》国家职业标准（2026年版）五级与带星核心技能 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: custom
- **Mode References**: instructional, pyramid
- **Mode Behavior**: Open every section with a judgeable-sentence conclusion, then explain the mechanism before stating rules — break down, expand, apply. Keep one vertical four-section judgment axis through the whole deck so every page shows where on the axis the operator stands and links rules back to mechanism pages.
- **Visual style**: custom
- **Visual Style References**: swiss-minimal, blueprint, dark-tech
- **Visual Style Behavior**: Strict-grid dark-field technical manual. Square hairline-stroked boxes (`rx=0`, no drop shadow or glow), subtle blueprint grid lines, leader-line callouts, and a fixed left-edge four-section progress indicator bar lit in fluorescent yellow-green on the active section and wholly amber-red on the off-axis counterexample page. Accents carry strict semantic division and never swap.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #0E1B2E | Deep navy console primary canvas |
| Secondary background | #1A2C46 | Panels, table headers, diagram backing |
| Primary | #4A9FD8 | Structure lines, secondary headings, main chart series |
| Accent | #D8F04A | Key quantities, active axis position, correct practice |
| Secondary accent | #E85D2B | Danger, prohibition, L3 fire alert, off-axis warning bar |
| Body text | #DCE6F0 | Primary copy and main labels |
| Secondary text | #8FA3BC | Captions, footnotes, source lines |
| Divider | #2A3F5C | Hairline rules and container strokes |

## IV. Typography System

- **Title stack**: Arial, Microsoft YaHei
- **Body stack**: Arial, Microsoft YaHei
- **Data stack**: Arial, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 34 |
| Subtitle | 22 |
| Annotation | 15 |

## V. Layout Principles

- Fixed left-edge 4-section vertical indicator axis on content pages (x=24..32) showing active section (`#D8F04A`) or full warning state (`#E85D2B` on P11 counterexample).
- Content unfolds top-left to bottom-right: judgeable-sentence title across the top, one-sentence subtitle reason beneath it, evidence/diagrams/tables in the central grid, and actionable conclusion plus bidirectional mechanism/rule trace footer at the bottom.
- Swap diagram/image and copy sides across adjacent pages; pair dense mechanism/table spreads with breathing single-focus pages.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/flame | 火灾风险、火警确认与现场险情 |
| tabler-outline/bell | 火灾报警信号与警报触发 |
| tabler-outline/phone | 119火警拨打与消防专用电话核实 |
| tabler-outline/shield | 法规底线、合规防护与系统完整 |
| tabler-outline/checklist | 交接班逐项核查清单 |
| tabler-outline/clock | 24小时值班与10s/100s硬时限 |
| tabler-outline/users | 双人值班编制与人员配置 |
| tabler-outline/droplet | 高位水箱、消防水池与管网阀门 |
| tabler-outline/bolt | 消防配电柜自动通电与主备电源 |
| tabler-outline/file | 八类电子与纸质档案资料 |
| tabler-outline/alert-circle | 异常故障提示与关键警示 |
| tabler-outline/ban | 严禁擅自切手动与红线禁令 |
| tabler-outline/radio | 应急广播与对讲现场核实 |
| tabler-outline/server | 消防控制室七类主机与图形显示装置 |
| tabler-outline/certificate | 消防设施操作员职业资格证书与等级 |
| tabler-outline/scale | 《消防法》法定责任与行政处罚 |
| tabler-outline/link | 外部官方规范与统计发布来源链接 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | chart | chart/grouped_bar_chart | 2024年日间高发期(10–20时)与深夜值守期(0–6时)火灾起数占比及亡人占比对比 |
| P13 | table | table/record_table | 消防控制室交接班六类设备与状态核查表 |
| P14 | table | table/metric_table | 消防设施操作员五级职业资格与双人值班配置矩阵 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_control_room_night_fit.jpg | 夜间消防控制室主机与值班台暗调实景 | adaptive | user | Existing |
| diagram_signal_chain_fit.png | 探测器—报警控制器—联动控制器—末端设备与远程监控中心蓝图信号链路图 | no-crop | user | Existing |
| divider_alarm_panel_fit.jpg | 消防报警联动控制面板黄绿与琥珀红指示灯特写 | adaptive | user | Existing |
| counter_auto_manual_switch_fit.jpg | 消防控制柜手动/自动旋钮停在手动红灯位置特写 | no-crop | user | Existing |
| divider_duty_log_fit.jpg | 值班记录本、对讲机与强光手电俯拍暗调场景 | adaptive | user | Existing |

## IX. Content Outline

### Part 1: 封面与系统运行机制（第 01–05 页）

#### Slide 01 - 消防控制室值班手册
- **Audience move**: 建立岗位权威感与学习抓手：不必死背零散条款，从一条四级判断轴切入值班核心任务。
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: 夜间消防控制室全景配合「守住自动状态，用一条四级判断轴替代死记条文」的核心定位及三项量化锚点（24h×≥2人、10s 显传、四级判断轴·整理）。
- **Title**: 消防控制室值班手册
- **Core message**: 守住自动状态，用一条四级判断轴替代死记条文。
- **Content**: 面向新上岗消防设施操作员（职业编码 4-07-05-03）的岗位实操培训手册；概括三大核心锚点：每日 24h 双人持证值班（Fact IDs: F001, F016）、火警 10s 显传硬门槛（Fact IDs: F008, F012）、四级报警处置判断轴（依据 GB 25506-2010 第4.2.2条整理，Fact IDs: F003, F004, F005）。
- **Composition**: Full-bleed dark control room scene (`cover_control_room_night_fit.jpg`) with left-to-right directional scrim; left-aligned manual badge, crisp title/subtitle, and three hairline-bordered telemetry spec boxes along lower left.

#### Slide 02 - 深夜只占一成火情，却夺走近三分之一生命
- **Audience move**: 用权威全国统计打破「夜班没事可松懈」的惯性认知，建立值班紧迫感。
- **Relationships**: contrast（日间高发期 10–20 时 vs 深夜值守期 0–6 时的起数占比与亡人占比）
- **Rhythm**: dense
- **Title**: 深夜只占一成火情，却夺走近三分之一生命
- **Core message**: 0–6 时起数仅占 10.3%，却造成 31.3% 的亡人；电气故障与居住场所是最高发场景，夜班控制室是守住响应窗口的第一道关口。
- **Content**:
  - 2024 年全国接报火灾 90.8 万起、亡 2001 人、伤 2665 人、直接财产损失 77.4 亿元；其中较大火灾 70 起亡 249 人、重大火灾 3 起亡 44 人、特别重大火灾 1 起（Fact IDs: F022, F023）。
  - 时段对比（原生分组柱状图）：10–20 时起数占 61.4%、亡人占 37.4%；0–6 时起数仅占 10.3%、亡人占比高达 31.3%（Fact IDs: F024）。
  - 诱因与场所结构：电气故障 29.3 万起（32.3%）、生活用火不慎 19.8 万起（21.8%）；居住场所 30.9 万起占建筑火灾 79%，人员密集场所 3.6 万起占 9.2%（Fact IDs: F025, F026）。
  - 页脚双向追溯：该夜间致死率落差直接支撑 P04 十秒链路、P07 四级判断轴与 P11 禁止切手动红线。
- **Native-ready**: night-fire-risk=yes
- **Hyperlinks**: 国家消防救援局2024年全国火灾特点发布（央视网，2025） -> https://news.cctv.com/2025/01/24/ARTIzxLWxFYy5ewOGCrrZPKV250124.shtml
- **Composition**: Top-left judgeable title; left-side KPI telemetry rail separating macro national totals (`90.8万起`, `2001人`, `77.4亿元`) from percentage comparison; right-side native grouped bar chart (`10–20时` vs `0–6时`), bottom cause/venue fact bar and source link.

#### Slide 03 - 七类主机构成闭环神经，单点失效将切断全楼处置
- **Audience move**: 在读任何操作条款之前，先看清消防控制室内七类法定设备如何各司其职、形成闭环。
- **Relationships**: membership + link（感知报警 → 逻辑联动/图形显示 → 通信广播/应急照明/电源监控三大层级七类设备协同）
- **Rhythm**: dense
- **Title**: 七类主机构成闭环神经，单点失效将切断全楼处置
- **Core message**: GB 25506-2010 第 3.1 条规定的七类设备分别承担感知、决策联动、可视定位、现场通信、疏散引导与电源护航六大职责。
- **Content**:
  - GB 25506-2010 第 3.1 条法定七类设置设备（或具相应功能的组合设备）：① 火灾报警控制器、② 消防联动控制器、③ 消防控制室图形显示装置、④ 消防电话总机、⑤ 消防应急广播控制装置、⑥ 消防应急照明和疏散指示系统控制装置、⑦ 消防电源监控器（Fact IDs: F015）。
  - 结合《消防设施操作员》五级技能 1.1.1/1.1.2★：值班员上岗首务是区分核心设备并准确判读火警、监管、故障、启动、反馈、屏蔽及手/自动七类状态（Fact IDs: F017）。
  - 双向追溯：本页设备架构支撑 P08 核实定位、P09 广播联动、P13 交接班核查与 P15 设备档案管理。
- **Composition**: Structured 3-tier dark-blueprint system architecture matrix (Layer 1 信号接收与可视、Layer 2 联动控制与通信、Layer 3 疏散引导与电源监控) with square hairline frames, `tabler-outline` icons, and directional signal flow arrows.

#### Slide 04 - 火警信号必须在十秒内同时落地本室显示与远程监控
- **Audience move**: 理解报警从探测器到主机、末端执行器与远程监控中心的物理链路与 10s/100s 双档硬时限。
- **Relationships**: order + link（末端触发 → 火灾报警控制器 → 消防联动控制器 → 末端联动设备 + 同步 10s 传监控中心）
- **Rhythm**: dense
- **Title**: 火警信号必须在十秒内同时落地本室显示与远程监控
- **Core message**: 图形显示装置须在 10 秒内显示并上传火警/反馈/联动信号，且火警信息绝对优先传输；GB 50116-2013 为配套系统设计引用标准。
- **Content**:
  - 复用蓝图信号链路图（`diagram_signal_chain_fit.png`），叠加 SVG 引导线标注：前端感烟/手报/消火栓按钮 → 火灾报警控制器 → 消防联动控制器 → 消防水泵/排烟风机/防火卷帘/应急广播及城市远程监控中心（Fact IDs: F008, F012, F015）。
  - 显示时限与界面规范（GB 25506-2010 第 5.1 条 e/f）：10 s 内显示火警与反馈状态，100 s 内显示其他输入信号；中文标注与中文界面，对角线长度不小于 430 mm（Fact IDs: F008, F009）。
  - 远程传输规范（第 7.1/7.2/7.6 条）：接火警或联动信号 10 s 内、运行状态信息 100 s 内按协议上传监控中心；火灾报警信息优先于其他信息传输（Fact IDs: F012, F013）。
  - 说明 GB 50116-2013 在 GB 25506-2010 规范性引用文件中的配套定位，不杜撰其具体条号。
  - 双向追溯：支撑 P08 10s 内定位核实、P11 切手动阻断链路剖析与 P13 图形屏核查。
- **Hyperlinks**: GB 25506-2010《消防控制室通用技术要求》公开PDF -> https://js.119.gov.cn/group1/M00/00/86/rBPe7WOQFC-ADUCxACEPrA_OX9w654.pdf
- **Composition**: Left inset square-cornered blueprint diagram (`diagram_signal_chain_fit.png`) with crisp SVG node annotations; right column featuring two giant timing callouts (`≤10 s` in `#D8F04A`, `≤100 s` in `#4A9FD8`), `≥430 mm` display spec, and priority-transmission rule.

#### Slide 05 - 水压、常开阀门与配电自动态，决定联动指令能否兑现
- **Audience move**: 把视角从值班室主机延伸到水箱、管网阀门与现场配电柜，明白「主机正常但末端无水无电」同样等于失效。
- **Relationships**: order（储水充足 → 阀门常开 → 配电柜自动通电的三级物理保障链）
- **Rhythm**: breathing
- **Title**: 水压、常开阀门与配电自动态，决定联动指令能否兑现
- **Core message**: 任何自动联动指令都依赖三道末端物理前提：储水满量、管阀常开、用电设备配电柜处于自动通电位置。
- **Content**:
  - 储水充足：确保高位消防水箱、消防水池、气压水罐等消防储水设施水量充足（GB 25506-2010 第 4.2.1 条 d，Fact IDs: F007）。
  - 管阀常开：确保消防泵出水管阀门、自动喷水灭火系统管道上的阀门处于常开状态（Fact IDs: F007）。
  - 配电自动：确保消防水泵、防排烟风机、防火卷帘等消防用电设备的配电柜启动开关处于自动位置（通电状态），日常维护管理符合 GB 25201（Fact IDs: F002, F007）。
  - 双向追溯：本页物理保障机制直接支撑 P11 反例剖析与 P13 交接班必查项。
- **Composition**: Breathing 3-column architectural schematic layout (Water / Valve / Power) with generous dark negative space, large geometric status bars, `tabler-outline` icons (`droplet`, `shield`, `bolt`), and single bottom takeaway bar.

### Part 2: 四级报警处置判断轴与反例红线（第 06–11 页）

#### Slide 06 - 02 报警响起后，用一条四级判断轴锁死动作顺序
- **Audience move**: 章节切换：将前半段的系统机制因果衔接为后半段的报警处置判断顺序。
- **Relationships**: none
- **Rhythm**: anchor
- **Title**: 报警响起后，用一条四级判断轴锁死动作顺序
- **Core message**: 前三页的设备闭环、十秒显传与末端保障机制，共同决定了警报触发后不可逆的判断顺序。
- **Content**: 第二章章节页：明确机制到程序的因果过渡；列出本章四个核心维度——四级判断轴总览（整理）、L1/L2 核实分流、L3 确认火警法定三步与 L4 移交归档、擅自切手动反例剖析（不承诺页数与顺序清单）。
- **Composition**: Full-bleed `divider_alarm_panel_fit.jpg` with left-to-right directional dark scrim; oversized `02` numeral in `#D8F04A`, judgeable section title, causal bridge line, and four compact square section tags.

#### Slide 07 - 所有报警处置，都在四级判断轴上按序推进（整理）
- **Audience move**: 在一页内看清贯穿全手册的四级判断轴及其升格触发条件与成本递增规律。
- **Relationships**: order + contrast（L1 待确认 → 核实判定 → 分支 L2 非火警 或 升格 L3 确认火警 → L4 已移交；随层级上升的时间成本与联动不可逆度对比）
- **Rhythm**: dense
- **Title**: 所有报警处置，都在四级判断轴上按序推进（整理）
- **Core message**: 将 GB 25506-2010 第 4.2.2 条三款整理为「待确认 → 非火警 / 确认火警 → 已移交」四级轴，每升一级都以明确事实触发且不可越级跳步。
- **Content**:
  - 权威边界声明：GB 25506-2010 第 4.2.2 条原文本区分「接到警报—确认—确认为火灾后」三个状态，未为误报单列条款；本四级判断轴系实操培训整理（Fact IDs: F003, F004, F005）。
  - 原生预设形状与绑定连接器绘制判断流程：L1 待确认（接警即核实）→ 菱形判定节点「现场/通话是否确认火情？」→ 否：L2 非火警（记录原因、恢复常态）；是：L3 确认火警（联动自动+119+启动预案）→ L4 已移交（消防队接管、记录归档）。
  - 右侧对照随层级上升的两项代价：延迟响应的时间代价（回溯 P02 夜间高致死率）与联动切电/广播/疏散的操作不可逆度。
- **Motion suggestion**: Morph chain start (Slide 07 → 08 → 09 → 10 → 11): persistent top axis rail (`axis-rail`), moving active highlight cursor (`axis-marker`), and live telemetry badge (`axis-badge`).
- **Composition**: Top persistent 4-segment Morph axis rail; main left-center native Office preset flowchart (`flowChartProcess` / `flowChartDecision` / `chevron` + bound `connector` arrows); right sidebar showing escalating time-cost and irreversibility bars.

#### Slide 08 - 首接警报先以最快方式核实，判定非火警才可复位留痕
- **Audience move**: 掌握 L1 待确认到 L2 非火警的操作规范与红线：先查后判、绝不盲目消音复位。
- **Relationships**: contrast（L1 待确认最快核实动作 vs L2 非火警留痕边界与升格 L3 触发线）
- **Rhythm**: dense
- **Title**: 首接警报先以最快方式核实，判定非火警才可复位留痕
- **Core message**: 接到火灾警报后的第一法定动作是「立即以最快方式确认」，只有核实确属误报才可进入非火警留痕，任何疑点必须立升 L3。
- **Content**:
  - L1 待确认动作（GB 25506-2010 第 4.2.2 条 a）：10 秒内通过图形显示装置定位部位（回溯 P04，Fact IDs: F008），立即利用消防专用电话、对讲呼叫巡查员或视频/现场以最快方式核实（Fact IDs: F003）；对应五级核心技能 1.1.7★（查部位）与 1.1.12★（应急程序，Fact IDs: F017）。
  - L2 非火警（整理）处置边界：经现场确认为粉尘、水汽等误报或设备故障后，方可按规消音、复位并如实记录时间、点位与原因，同时通知维保排查，全程严禁将控制器切至手动。
  - 升格触发条件：现场反馈见明火、浓烟、焦糊味、多点连续报警或 1 分钟内无法排除真实火情时，立即升格至 L3 确认火警。
- **Motion suggestion**: Morph from Slide 07 (`axis-marker` slides onto L1/L2 zone, `axis-badge` transitions to `L1→L2 核实分流`).
- **Composition**: Top Morph axis strip with L1/L2 lit in `#D8F04A`; asymmetric two-column operational split (Left: L1 确认三步指令卡; Right: L2 判定禁忌与 L3 红色升格触发闸门).

#### Slide 09 - 确认火警后，自动联动、报 119 与启动预案必须同步展开
- **Audience move**: 牢记 L3 确认火警后的法定三步不可逆序列及 119 报警六要素，做到临危不乱、零漏项。
- **Relationships**: order（法定三步不可重排序列：确认自动联动 → 同步拨打 119 报六要素 → 启动预案并报告负责人）
- **Rhythm**: dense
- **Title**: 确认火警后，自动联动、报 119 与启动预案必须同步展开
- **Core message**: 火灾一旦确认，GB 25506-2010 第 4.2.2 条 b/c 强制规定三项并行动作，顺序与要素均不可删减。
- **Content**:
  - 步骤 01 确认自动联动（第 4.2.2 条 b）：立即确认火灾报警联动控制开关处于自动状态（回溯 P04/P05 联动链路），必要时配合总线/直启盘执行广播 1.3.2★、排烟、防火卷帘及电梯迫降（Fact IDs: F004, F017）。
  - 步骤 02 同步拨打「119」报警（第 4.2.2 条 b）：必须清晰报告六大法定要素——① 着火单位地址、② 起火部位、③ 着火物种类、④ 火势大小、⑤ 报警人姓名、⑥ 联系电话（Fact IDs: F004）。
  - 步骤 03 启动内部预案并报告（第 4.2.2 条 c）：立即启动单位内部应急疏散和灭火预案，通过应急广播引导疏散，并同时报告单位负责人（Fact IDs: F005）。
- **Motion suggestion**: Morph from Slide 08 (`axis-marker` slides onto L3 and shifts to `#E85D2B`, `axis-badge` transitions to `L3 确认火警 · 三步并行`).
- **Composition**: Top Morph axis strip with L3 lit in `#E85D2B`; left vertical 3-step stacked statutory sequence with irreversible step connectors; right 2×3 dark blueprint checklist box highlighting the six mandatory 119 call elements.

#### Slide 10 - 处置闭环止于移交复盘，三类记录必须满万条先备后覆
- **Audience move**: 认识到火警处置并不在火灭时结束，规范记录与万条容量归档是法定追责与复盘凭据。
- **Relationships**: membership（三类必须保存不少于 10,000 条的法定记录类别及归档方式）
- **Rhythm**: breathing
- **Title**: 处置闭环止于移交复盘，三类记录必须满万条先备后覆
- **Core message**: 进入 L4 已移交后须完整交接现场信息并据实填写值班记录；系统三类历史记录容量均不少于 10,000 条，备份后方可覆盖。
- **Content**:
  - L4 已移交动作（整理）：向到场消防救援力量移交起火点位、联动启动与水源状态，并按五级技能 1.1.14 规范填写《消防控制室值班记录表》（Fact IDs: F017）。
  - 三类万条硬指标（GB 25506-2010 第 6.1/6.2/6.3 条）：① 建筑消防设施运行状态信息、② 产品维护保养与系统进出记录、③ 消防安全管理信息——三类记录容量均不应少于 10,000 条，且必须备份后方可被覆盖（Fact IDs: F010）。
  - 归档介质要求（第 6.4 条）：应能对历史记录打印归档或刻录存盘归档（Fact IDs: F011）。
- **Motion suggestion**: Morph from Slide 09 (`axis-marker` glides to L4 in `#D8F04A`, `axis-badge` transitions to `L4 已移交 · 留痕归档`).
- **Composition**: Breathing telemetry showcase: top Morph axis strip at L4; hero `≥10,000 条` display numeral paired with 3 crisp square category cards and a horizontal `备份 → 覆盖 / 打印或刻录归档` bottom rule strip.

#### Slide 11 - 为图省事把联动切至手动，等于亲手切断夜间响应链路
- **Audience move**: 针对行业最高发违章（「嫌误报烦把主机切手动」），以机制拆解与法律后果击碎侥幸心理。
- **Relationships**: contrast（违章切手动的双重机制失效 vs 合规替代做法与法律红线）
- **Rhythm**: breathing
- **Title**: 为图省事把联动切至手动，等于亲手切断夜间响应链路
- **Core message**: GB 25506-2010 第 4.2.1 条 c 严禁将应处于自动状态的设备设在手动状态；擅自切手动既摧毁十秒联动链，又触发《消防法》高额罚则。
- **Content**:
  - 左侧强警示主视觉：方角实景图 `counter_auto_manual_switch_fit.jpg` 叠加 `#E85D2B` 禁止标识与红线边框；全页左缘四级指示轴整体转为警戒红 `#E85D2B`（脱轴警示）。
  - 双重机制剖析：① 切断 P04 十秒自动联动链——火警确认后联动设备无法自动启动，延误初起灭火黄金窗口；② 架空 P05 末端保障——高位水箱、泵阀常开与配电自动待命全部沦为空转。
  - 数据回溯与替代做法：回溯 P02（0–6 时亡人占 31.3%），深夜少人值守更依赖自动联动兜底；遇频繁误报应核实并由专业维保排查检修，绝不以切手动替代处置（GB 25506-2010 第 4.2.1 条 c，消防法第 60 条处 5,000–50,000 元罚款，Fact IDs: F006, F021, F024）。
- **Motion suggestion**: Morph from Slide 10 (`axis-marker` & `axis-rail` & left-edge progress bar shift wholly into warning red `#E85D2B`, `axis-badge` shifts to `脱轴红线 · 严禁切手动`).
- **Composition**: Left square hard-edged photograph (`counter_auto_manual_switch_fit.jpg`) with crisp red corner brackets and prohibition mark; right side two stacked mechanism-failure dissections + P02 night-fatality callback + green-accent compliant replacement strip.

### Part 3: 交接班核查与双人持证编制（第 12–14 页）

#### Slide 12 - 03 交接班守住三条硬底线：状态、编制与完整台账
- **Audience move**: 章节切换：将单次报警处置延伸至每日 24 小时交接班常态保障。
- **Relationships**: none
- **Rhythm**: anchor
- **Title**: 交接班守住三条硬底线：状态、编制与完整台账
- **Core message**: 应急程序只有在每一班接班前都确认设备状态、双人持证与记录完整时，才具备落地条件。
- **Content**: 第三章章节页：说明日常交接班如何为四级判断轴兜底；点明本章三个常态支点——六项状态核查、24h 双人持证编制、八类档案与法律底线（不承诺页数）。
- **Composition**: Full-bleed `divider_duty_log_fit.jpg` framed cleanly with right-to-left directional dark scrim so logbook/radio/flashlight remain vivid on the left while oversized `03` (`#D8F04A`) and judgeable title anchor the right half.

#### Slide 13 - 每班交接须逐项核验六类状态，未达标不得签字接班
- **Audience move**: 获得一张可直接对照控制台逐项打钩的交接班核查表，且清楚每一项阻断的风险与对应机制页。
- **Relationships**: membership（六类必查状态 × 正常标准 × 阻断风险 × 对应机制页的结构化对照表）
- **Rhythm**: dense
- **Title**: 每班交接须逐项核验六类状态，未达标不得签字接班
- **Core message**: 交接班不是形式签字，必须逐项核验控制器自动态、图形屏 10s 传输、储水阀门、配电柜自动态、万条记录及主备电源六类状态。
- **Content**:
  - 原生深底高对比表格（`table/record_table`，显式声明深色单元格填充）：列为「核查项目 | 正常状态标准与动作 | 阻断的失效风险 | 对应机制页」。
  - 6 行核查项：① 报警与联动控制状态（自动状态，不得设手动，GB 25506 4.2.1 c → P04/P11）；② 图形显示与远程传输（中文界面≥430mm，火警10s/其他100s显传，5.1/7.1–7.6 → P04）；③ 消防储水与管网阀门（高位水箱/水池满量，泵出水管与喷淋管阀常开，4.2.1 d → P05）；④ 消防用电配电柜（水泵/风机/卷帘配电柜处于自动通电位置，4.2.1 d → P05）；⑤ 值班记录与历史容量（三类记录≥10,000条先备后覆，打印纸完备，6.1–6.4 / 1.1.11 / 1.1.14 → P10）；⑥ 七类主机与主备电源（无未处置故障屏蔽、主备电源正常，3.1 / 1.1.3 → P03）（Fact IDs: F006, F007, F008, F009, F010, F011, F012, F015, F017）。
- **Native-ready**: shift-handover-checklist=yes
- **Composition**: Full-width crisp dark-ground native table (`s.table()`) with `#1A2C46` header, alternating `#0E1B2E`/`#14243B` rows, horizontal `#2A3F5C` rules, prerequisite rows emphasized via `#D8F04A` / `#E85D2B` text color (never filled), and compact signing rule footer.

#### Slide 14 - 每日二十四小时双人持证值班，是操作有效的法定前提
- **Audience move**: 明确法定值班编制红线与消防设施操作员五级职业阶梯，知道初级上岗必须过关的带星核心技能。
- **Relationships**: order + membership（法定值班编制门槛 + 职业编码 4-07-05-03 五级进阶与监控操作权重对照）
- **Rhythm**: dense
- **Title**: 每日二十四小时双人持证值班，是操作有效的法定前提
- **Core message**: GB 25506-2010 第 4.2.1 条 a 强制每日 24h 每班不少于 2 人持证值班；《消防设施操作员》（2026年版）明确五级进阶与初级带星核心技能。
- **Content**:
  - 顶部三枚编制硬指标徽章：`24 h` 每日专人值班 · `≥2 人/班` 双人互核防漏判 · `4-07-05-03` 持证上岗（高中及以上同等学力，Fact IDs: F001, F016, F018）。
  - 原生深底高对比表格（`table/metric_table`）：展示五级/初级工、四级/中级工、三级/高级工、二级/技师、一级/高级技师的培训参考学时（120 / 100 / 80 / 60 / 60 标准学时）、设施监控操作技能权重（50% / 45% / 30% / 15% / —）、核心职责与值班关键带星技能（如五级 1.1.2★判状态、1.1.4★切手自动、1.1.7★查部位、1.1.12★应急程序、1.3.2★应急广播、1.1.13/1.1.14填记录表；四级 1.2.8★气体/1.3.13★防排烟；三级 1.1.4★密码/4.1.1台账管理，Fact IDs: F016, F017 + 1778399688277005154.md）。
- **Native-ready**: duty-staffing-matrix=yes
- **Hyperlinks**: 国家职业标准《消防设施操作员》（2026年版）政府信息公开PDF -> https://www.119.gov.cn/images/zfxxgk/fdzdgknr/zcfg/2026/05/10/1778399688277005154.pdf
- **Composition**: Top 3-badge staffing threshold bar (24h / ≥2人 / 持证); main dark-ground native metric table (`s.table()`) with right-aligned numeric columns (`120 h`, `50%`) and `#D8F04A` text emphasis on Five-level/Four-level duty tiers; bottom official standard hyperlink.

### Part 4: 法定档案、处罚底线与全册机制回溯（第 15–16 页）

#### Slide 15 - 八类电子纸质档案备查，设施失效将面临五千至五万元处罚
- **Audience move**: 落实控制室内必须齐备的八类档案清单，并以《消防法》条文明确失职停用设施的直接法律后果。
- **Relationships**: membership + contrast（GB 25506 第 4.1 条八类应存档案清单 + 《消防法》第 16/17/60 条法定义务与处罚标准）
- **Rhythm**: dense
- **Title**: 八类电子纸质档案备查，设施失效将面临五千至五万元处罚
- **Core message**: 消防控制室须同步留存八类纸质和电子档案并定期归档；单位未保持设施完好有效或擅自停用的，责令改正并处五千元以上五万元以下罚款。
- **Content**:
  - 左侧 2×4 八类法定档案网格（GB 25506-2010 第 4.1 条 a–h，Fact IDs: F014）：a) 总平面与设施平面图/系统图/安全出口与重点部位图；b) 消防管理制度、灭火与疏散预案；c) 消防安全组织结构图；d) 培训与演练记录；e) 值班、检查与巡查记录；f) 消防设施一览表（类型/数量/状态）；g) 控制逻辑说明、说明书、操作规程与维保制度；h) 设备运行、接报警、火灾处理与检修检测报告。
  - 右侧《中华人民共和国消防法》三条底线（Fact IDs: F019, F020, F021）：第十六条（按标配置、定期维保，每年至少 1 次全面检测并存档备查）；第十七条（消防安全重点单位每日防火巡查并建记录）；第六十条（设施未保持完好有效或损坏、挪用、擅自拆除、停用，责令改正，处 5,000–50,000 元罚款）。
- **Hyperlinks**: 《中华人民共和国消防法》（中国人大网） -> http://www.npc.gov.cn/npc/c2/c183/c198/201905/t20190522_73607.html
- **Composition**: Left 62% structured 2×4 blueprint grid of 8 archive folders (`a`–`h`) with `tabler-outline/file` cues; right 34% vertical legal escalation panel culminating in a `#E85D2B`-bordered `5,000–50,000 元` penalty block and official link.

#### Slide 16 - 把十二条强制规范折回四页机制，值班判断不再靠死背
- **Audience move**: 终章收束：把全册分散的国家标准与法律条文全部折叠回四页核心机制，形成随手可检的岗位闭环口诀。
- **Relationships**: link（四页核心机制 P02/P03/P04/P05 → 十二条值班规范的双向溯源映射）
- **Rhythm**: anchor
- **Title**: 把十二条强制规范折回四页机制，值班判断不再靠死背
- **Core message**: 所有法定值班动作都源于四条物理与风险机制；记住「接班核六项、警响走四级、自动永不关、留痕满万条」，现场判断便有据可依。
- **Content**:
  - 四列机制→规范折叠矩阵（将反复回溯的高频机制以 `#D8F04A` 高亮标出）：
    - 列 1【回溯 P02 夜间高致死率】→ 24h×≥2人持证（P14）、严禁夜班切手动（P11）、10s 抢占黄金窗口（P04）；
    - 列 2【回溯 P03 七类闭环主机】→ 区分主机判七态（P03）、每班核主备电源与屏蔽（P13）、建全八类档案（P15）；
    - 列 3【回溯 P04 十秒显传链路】→ L1 最快核实定位（P08）、L3 确认自动联动+119六要素+预案（P09）、中文屏≥430mm 与优先上传（P04/P13）；
    - 列 4【回溯 P05 水阀配电保障】→ 储水满量/管阀常开/配电柜自动（P05/P13）、L4 移交与万条先备后覆（P10）、年检与日巡防5千–5万罚则（P15）。
  - 底部四段岗位执行口诀横幅：「接班核六项 · 警响走四级 · 自动永不关 · 留痕满万条」（标明依据：GB 25506-2010、GB 50116-2013、《中华人民共和国消防法》、国家职业标准《消防设施操作员》2026年版、国家消防救援局2024年火灾统计）。
- **Composition**: Dense 4-column mechanism-to-rule traceability closing map with `#D8F04A` highlighted recurrent anchors (`P04 十秒链路`, `P05 末端保障`), linking directly to a full-width dark-console operational motto strip along the bottom.

## Forbidden

- No AI-generated or newly generated images; reuse the 5 supplied images only (user)
- Never display internal .facts.json IDs (such as F001) or workspace source filenames (.md/.json) in visible slide text (user)
- Never cite specific clause numbers of GB 50116-2013; reference it only as GB 25506-2010 normative reference (user)
- Keep structural containers square-cornered (`rx=0`) with no drop shadows or decorative glow per `duty-manual` style (user)
