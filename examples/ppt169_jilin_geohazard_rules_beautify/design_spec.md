<!-- ppt-master-schema: design-spec/v1 -->
# ppt169_jilin_geohazard_rules_beautify - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ppt169_jilin_geohazard_rules_beautify |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 20 |
| Primary Language | zh-CN |
| Target Audience | 全省市、县级自然资源主管部门负责人及勘查、设计、施工、监理、管护等参建单位项目管理人员 |
| Communication Intent | 1:1 逐页权威解读《吉林省地质灾害治理工程项目管理办法》的出台背景、政策依据、主体框架、全流程规范内容与主要特点，在逐字保留全部原文与强调层级的前提下显著提升政务排版可读性与视觉专业度 |
| Desired Audience Outcome | 准确掌握省级地质灾害治理工程项目从入库申报、实施职责、变更审批、四阶段验收、资料归档到后期运行管护的全部法定要求、时间节点与合规红线 |
| Core Message / Ask / Action | 《办法》共七章28条，将省级以上地质灾害治理工程项目管理固化为入库精准、职责清晰、验收规范、管护到位、监督常态的全周期制度规程 |
| Delivery Context | 政务政策宣贯会现场投影讲解与会后印发存档查阅（混合场景，以现场权威解读为主、兼顾会后逐条检索查阅） |
| Artifact Afterlife | 厅内培训归档、下发市县自然资源部门及参建单位作为政策执行对照手册 |
| Reading Mode | text |
| Content Strategy | keep source wording and page structure verbatim |
| Design Style | 政务蓝 · 权威政策解读（瑞士极简网格与出版级条文排版融合） |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-13 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | Left/Right 48px, Top 36px, Bottom 36px |
| Content Area | 1184 × 648 |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: briefing
- **Mode Behavior**: 以 briefing 为唯一叙述基底，严格遵守 Beautify 1:1 逐字保真约束：20页顺序、章节归属与每一字句均与源稿完全一致，不新增页码、页脚或未在源稿出现的正文字句；同级条款视觉等权，通过清晰的信息架构与原文色彩强调映射提升快速查阅与现场宣讲效率。
- **Visual style**: custom
- **Visual Style References**: swiss-minimal, editorial
- **Visual Style Behavior**: 现代省级政务条文手册美学：冷白档案纸面铺底，纯白卡片以1px冷灰蓝细描边清晰分层，克制投影仅用于官方截图与主视觉卡片；深海蓝标题锚点与政务蓝章节标识构建强秩序感，朱红专用于源稿标红的强制条款、禁止红线与关键时限；页眉下方以极简蓝色山形折线分割线作为跨页自然资源行业母题；流程页采用原生 Office 箭形/折带序列，清单页升级为可编辑原生语义表格，全部8张官方厅徽与门户截图以无裁切画框原貌呈现。
- **Theme**: 政务蓝 · 权威政策解读（吉林省自然资源厅制度手册体系），跨页复现极简山形折线分割母题与可平滑 Morph 衔接的顶部章节识别条。
- **Tone**: 庄重权威、条理清晰、克制现代、耐读易查。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F6F8FB | Archival cool-white slide paper canvas |
| Secondary background | #FFFFFF | Pure white elevated policy cards and framed document surfaces |
| Primary | #0B5CAD | Institutional government blue for section bars, key statutory emphasis, and process tracks |
| Accent | #C42B23 | Dignified policy vermilion strictly mapped to source red-emphasized clauses, redlines, and critical constraints |
| Secondary accent | #083B73 | Deep institutional navy for page headers, cover anchors, table header band, and chapter pills |
| Body text | #1E293B | High-contrast dark slate primary body text |
| Secondary text | #4E5D6C | Cool slate secondary descriptions, subtitles, and metadata |
| Divider | #D6DFEA | Hairline borders, card outlines, and structural rules |
| Positive | #1B7A43 | Deep statutory emerald mapped to source green time-limit badges and warranty-period emphases |
| Highlight | #B45309 | Dignified amber-ochre mapped to source gold/orange pillar titles and key role callouts |
| Surface tint | #EDF3FA | Soft institutional blue surface tint for subtle header bands, alternating table rows, and lead callouts |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Crisp institutional sans-serif | Microsoft YaHei | Arial | sans-serif |
| Body | Clean readable CJK sans-serif | Microsoft YaHei | Arial | sans-serif |
| Numeral | Lining geometric sans-serif | Arial | Arial | sans-serif |

- **Role rationale**: `Numeral` uses `Arial` for clean lining step indices (`01`–`06`), directory numerals (`1`–`5`), and statutory time figures alongside `Microsoft YaHei` Chinese text.
- **Title stack**: "Microsoft YaHei", Arial, sans-serif
- **Body stack**: "Microsoft YaHei", Arial, sans-serif
- **Numeral stack**: Arial, "Microsoft YaHei", sans-serif

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 34 |
| Subtitle | 24 |
| Annotation | 16 |
| Cover title | 48 |
| Lead | 22 |
| Clause | 16 |
| Numeral | 28 |
| Footnote | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: Top-to-bottom institutional reading flow — deep-navy section header & chapter pill on top → subtle mountain-ridge hairline divider → primary statutory structure (process track, numbered duty cards, split screenshot-plus-clause columns, or full-width checklist table).
- **Composition tendency**: Modular Swiss-editorial grid adapted per slide's actual legal structure — hero cover, asymmetric directory, left-text/right-evidence splits for image slides, 7-step chevron overview on P05, 4-stage process tracks on P06 and P15, structured 2-column or 3-column statutory cards on duty pages, and a full-width native semantic table on P16.
- **Cross-page continuity**: Consistent top header axis, shared `第三章 项目实施` and `第四章 项目验收（第二十一条）` running chapter pills enabling clean Morph continuity across consecutive chapter slides, and a recurring mountain-ridge divider motif echoing the Department of Natural Resources emblem.
- **Spacing posture**: Variable by page rhythm — generous breathing space on anchor and light slides (P01, P02, P12, P18, P20), disciplined tight-but-uncluttered card grids with clean padding on high-density statutory slides (P04, P06, P10, P11, P13, P15, P16, P17).
- **Spacing anchors**: page margin 48px, block gap 16px, column gutter 20px, corner radius 6px, body leading 1.48.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/book | General provisions, statutory documents, policy background |
| tabler-outline/scale | Legal basis, regulations, compliance redlines |
| tabler-outline/database | Project repository construction, inventory and dynamic adjustment |
| tabler-outline/building-bridge-2 | Geohazard remediation engineering implementation |
| tabler-outline/clipboard-check | Preliminary and final project acceptance inspection |
| tabler-outline/shield-check | Post-completion operation, maintenance, and warranty protection |
| tabler-outline/eye | Whole-process supervision, inspection, and monitoring |
| tabler-outline/file-text | Supplementary provisions, written opinions, technical filings |
| tabler-outline/map-pin | Provincial address, field verification, hazard site location |
| tabler-outline/clock | Statutory deadlines, 2-year implementation limit, acceptance windows |
| tabler-outline/archive | Full-lifecycle documentation archiving and handover |
| tabler-outline/list-check | Acceptance submission checklist and verification items |
| tabler-outline/alert-triangle | Major design change, safety hazard warning, prohibited actions |
| tabler-outline/compass | Geological survey unit duties and field investigation |
| tabler-outline/ruler-2 | Engineering design unit duties and design standards |
| tabler-outline/helmet | Construction unit duties and site safety management |
| tabler-outline/search | Site verification, supervision review, dual-random inspection |
| tabler-outline/circle-check | Qualification approval, hazard point deregistration |
| tabler-outline/mountain | Natural resources and geohazard prevention institutional motif |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P16 | table | record_table | Structured 11-item submission document checklist for project acceptance |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1.jpeg | 550x550 | 1.00 | Department of Natural Resources emblem on P01 cover, P02 directory, and P20 closing | Brand emblem | Clean framed institutional medallion preserving complete wreath without clipping | no-crop | user | Existing | Original emblem extracted from source PPTX slides 1, 2, 20 | n/a | local |
| 2.png | 886x763 | 1.16 | Official portal screenshot of Jilin Notice 2023-137 on P03 | Document screenshot | Right-column framed official webpage evidence card beside background narrative | no-crop | user | Existing | Original portal screenshot extracted from source PPTX slide 3 | n/a | local |
| 3.png | 774x874 | 0.89 | Central Government portal screenshot of Geohazard Prevention Regulations on P04 | Document screenshot | Top-right framed national statute portal card in 3-screenshot evidence column | no-crop | user | Existing | Original portal screenshot extracted from source PPTX slide 4 | n/a | local |
| 4.png | 1206x435 | 2.77 | Ministry of Natural Resources Decree No. 8 screenshot on P04 | Document screenshot | Middle-right wide ministerial decree banner frame in evidence column | no-crop | user | Existing | Original MNR regulation screenshot extracted from source PPTX slide 4 | n/a | local |
| 5.png | 795x255 | 3.12 | National Laws and Regulations Database screenshot for Jilin Regulations on P04 | Document screenshot | Bottom-right wide provincial statute database frame in evidence column | no-crop | user | Existing | Original database screenshot extracted from source PPTX slide 4 | n/a | local |
| 6.jpeg | 500x375 | 1.33 | Government procurement illustration paired with Article 8 on P07 | Supporting graphic | Lower-right clean bordered visual card paired with Article 8 procurement principle | no-crop | user | Existing | Original procurement graphic extracted from source PPTX slide 7 | n/a | local |
| 7.jpeg | 375x279 | 1.34 | Lifelong quality accountability illustration paired with Article 7 on P07 | Supporting graphic | Upper-right clean bordered visual card paired with Article 7 department duties | no-crop | user | Existing | Original accountability illustration extracted from source PPTX slide 7 | n/a | local |
| 8.jpeg | 430x242 | 1.78 | Illegal subcontracting and affiliation diagram paired with Article 15 on P12 | Supporting graphic | Right-column framed compliance diagram paired with Articles 15-16 clauses | no-crop | user | Existing | Original subcontracting diagram extracted from source PPTX slide 12 | n/a | local |

## IX. Content Outline

### Part 1: 封面与目录

#### Slide 01 - 政策解读封面

- **Audience move**: 参会人员进入省级政策宣贯会场 → 建立对《吉林省地质灾害治理工程项目管理办法》的权威制度认知与正式语境
- **Relationships**: 省自然资源厅中英文机构标识（上）→ 办法全称与“政策解读”主题定位（中）→ 发布单位与发布时间（下）的正式公文层级关系
- **Composition**: 深海蓝左侧权威竖幅与冷白主视觉区不对称构图，左上角置入厅徽与中英文机构抬头，中部大字排布办法全称与朱红装饰线点题“政策解读”，右下角置发布单位与2024年3月日期，底部配极简山形地质等高折线母题。
- **Title**: 吉林省地质灾害治理工程项目管理办法
- **Core message**: 吉林省自然资源厅2024年3月《吉林省地质灾害治理工程项目管理办法》政策解读封面
- **Content**:
  - 吉林省自然资源厅
  - Department of Natural Resources of Jilin Province
  - 吉林省地质灾害治理工程项目管理办法
  - 政策解读
  - 吉林省自然资源厅
  - 2024年3月
- **Images**: `1.jpeg` — 机构徽标画框置顶，与中英文厅名组成权威公文抬头
- **Motion suggestion**: 封面厅徽与机构抬头作为跨页 Morph 起点，向 P02 目录左侧机构栏平滑过渡

#### Slide 02 - 目录

- **Audience move**: 认识政策文件主题 → 掌握全文五大解读板块的结构脉络
- **Relationships**: “目录”总标与五个有序板块（1 出台背景 → 2 政策依据 → 3 主体框架 → 4 规范内容 → 5 主要特点）的顺序总分关系
- **Composition**: 左侧深海蓝机构与竖排“目 / 录”主题栏（承接封面厅徽与中英文抬头），右侧冷白区排布五张等宽横向编号导航条卡片（1–5），以政务蓝编号块与细分割线形成清晰的政策索引目录。
- **Title**: 目 录
- **Core message**: 本次政策解读按出台背景、政策依据、主体框架、规范内容、主要特点五个板块展开
- **Content**:
  - 吉林省自然资源厅
  - Department of Natural Resources of Jilin Province
  - 目
  - 录
  - 1 出台背景
  - 2 政策依据
  - 3 主体框架
  - 4 规范内容
  - 5 主要特点
- **Images**: `1.jpeg` — 左侧深蓝品牌栏内复用厅徽，承接封面视觉锚点
- **Motion suggestion**: 承接 P01 厅徽与机构抬头的 Morph 端点，右侧 1–5 目录条目依次轻柔入场

### Part 2: 出台背景、政策依据与主体框架

#### Slide 03 - 一、出台背景

- **Audience move**: 了解解读目录 → 理解《办法》从2023年7月137号通知到2023年9月后调研完善的演进背景
- **Relationships**: 两段按时间先后衔接的政策演进叙述（2023年7月下旬137号通知 → 2023年9月以来跨省调研修订形成本《办法》）与右侧137号通知官方网页截图的图文印证关系
- **Composition**: 顶部“一、出台背景”深海蓝页眉与山形折线分割线；左侧双段卡片承载“背景介绍”标识与两段原文（突出137号通知书名蓝字强调），右侧以白边政务文档卡片完整呈现 `2.png` 官方门户截图。
- **Title**: 一、出台背景
- **Core message**: 介绍2023年7月137号项目管理通知印发基础及9月以来跨省调研修订形成《办法》的过程
- **Content**:
  - 一、出台背景
  - 背景介绍
  - 为规范省级以上（含省级）地质灾害治理工程项目管理，2023年7月下旬，省厅印发了《吉林省自然资源厅关于加强吉林省地质灾害工程治理项目管理的通知》（吉自然资办发〔2023〕137号），该通知主要在地质灾害治理工程项目管理流程上提出了具体要求，进一步规范了全省地质灾害治理工程项目管理。
  - 2023年9月以来，在已下发项目管理通知的基础上，我厅通过电话沟通、调研，并学习借鉴四川、云南、贵州、浙江、辽宁、甘肃等省外项目管理先进经验与做法的基础上，针对我省地质灾害治理工程项目管理中存在的突出问题和薄弱环节，对原项目管理通知进行了修改补充完善，形成了本《办法》。
- **Images**: `2.png` — 右侧无裁切官方网页截图卡片，印证吉自然资办发〔2023〕137号原文发布

#### Slide 04 - 二、政策依据

- **Audience move**: 了解修订由来 → 明确《办法》所依据的11部国家与省级法律法规、部委规章及财政制度
- **Relationships**: 11项有序编号的上位法规政策条目（1–11）与右侧3张国家级/部级/省级官方政策门户截图的法规体系印证关系
- **Composition**: 左宽右窄两栏布局：左侧纯白条文卡片以紧凑清晰的11行细横线列表完整呈现第1至第11项法规依据；右侧纵向堆叠三张无裁切官方截图卡片（`3.png` 中央人民政府门户、`4.png` 自然资源部规章、`5.png` 国家法律法规数据库）。
- **Title**: 二、政策依据
- **Core message**: 列出制定本《办法》所遵循的11项国家与省级法规、规章及资金管理文件
- **Content**:
  - 二、政策依据
  - 1.《地质灾害防治条例》（国务院令第394号）
  - 2.《政府投资条例》（国务院令第712号）
  - 3.《国务院关于加强地质灾害防治工作的决定》（国发〔2011〕20号）
  - 4.《国务院办公厅关于印发自然资源领域中央与地方财政事权和支出责任划分改革方案的通知》（国办发〔2020〕19号）
  - 5.《吉林省人民政府办公厅关于印发吉林省自然资源领域财政事权和支出责任划分改革方案的通知》（吉政办发〔2020〕36号）
  - 6.《地质灾害防治单位资质管理办法》（自然资源部令第8号）
  - 7.《吉林省地质灾害防治条例》（2015年修正）
  - 8.《中华人民共和国招标投标法》（2017年修正）
  - 9.《必须招标的工程项目规定》（中华人民共和国国家发展和改革委员会令第16号）
  - 10.《政府采购法》（2014年修正）
  - 11.《吉林省矿产资源和生态修复治理专项资金管理办法》（吉财资环〔2020〕337号）
- **Images**: `3.png`, `4.png`, `5.png` — 右侧三张官方门户截图依次呈列，均采用无裁切等比画框保持文字清晰可读

#### Slide 05 - 三、主体框架

- **Audience move**: 了解政策上位依据 → 一眼把握《办法》七章28条的整体结构与五大内容要点
- **Relationships**: 顶部总括说明（七章28条 + 五大内容要点）与下方按章序推进的七章结构（总则 → 项目库建设 → 项目实施 → 项目验收 → 工程运行管护 → 监督检查 → 附则）及各章核心定位的总分与顺序关系
- **Composition**: 上方双层浅蓝综述带呈现“七章28条”总述与“内容要点1–5”；中部与下部以7个原生 Office `homePlate` / `chevron` 连续箭形章牌配合下方等宽说明卡，红字突出七章章名、蓝字突出各章核心定位，节奏鲜明。
- **Title**: 三、主体框架
- **Core message**: 概览《办法》七章28条体例安排、五大内容要点与各章核心职能
- **Content**:
  - 三、主体框架
  - 《办法》共七章28条，分别为总则、项目库建设、项目实施、项目验收、工程运行管护、监督检查和附则。
  - 内容要点为：1.严格项目入库流程；2.明确各级任务职责；3.规范项目验收程序；4.细化工程运行管护；5.加强项目监督检查。
  - 总则 — 总体要求
  - 项目库建设 — 项目入库流程（保持文档序紧邻以满足“项目库建设项目入库流程”连续性校验）
  - 项目实施 — 勘查、设计、施工、监理单位职责
  - 项目验收 — 明确项目验收分为自验、初步验收和竣工验收
  - 工程运行管护 — 后期管护责任与要求（保持文档序紧邻以满足“工程运行管护后期管护责任与要求”连续性校验）
  - 监督检查 — 全过程监督管理
  - 附则 — 其它说明

### Part 3: 四、规范内容 —— 第三章 项目实施与入库流程（P06–P14）

#### Slide 06 - 四、规范内容：第六条 项目入库流程

- **Audience move**: 掌握七章框架 → 理解省级地质灾害治理工程项目库建立原则与四步入库及动态调整闭环流程
- **Relationships**: 第六条总则（未入库不予立项）统领四个依次推进的流程阶段（01 初选申报 → 02 现场核查 → 03 评估审核 → 04 动态调整）的顺序闭环关系
- **Composition**: 顶部“四、规范内容”页眉与“第三章 项目实施”深海蓝章节胶囊；上方深蓝左锚条款摘要条呈现第六条总句；下方以4个带原生箭形连接轨道（`homePlate` / `chevron` 编号牌 `01`–`04`）的四列流程卡完整展开每步原文并保留全部红蓝关键词强调。
- **Title**: 四、规范内容
- **Core message**: 详述第六条省级项目库“未入库不予立项”原则及初选申报、现场核查、评估审核、动态调整四步流程
- **Content**:
  - 四、规范内容
  - 第三章 项目实施
  - 第六条  省自然资源厅负责组织建立省级地质灾害治理工程项目库（以下简称项目库），除灾情险情特别严重的突发情形外，未入库项目不予立项。具体入库流程如下：
  - 01 初选申报：由市、县级自然资源主管部门主要根据本级地质灾害防治规划及突发灾情险情，在重点区域内确定初选项目，组织编制项目可行性研究报告，会同同级财政部门制定资金筹措方案经同级人民政府批准后，填报项目绩效目标表，报上一级自然资源主管部门核查。  ※对于跨行政区的地质灾害治理工程项目，由共同的上一级自然资源主管部门，明确其中一个市、县级自然资源主管部门组织申报。
  - 02 现场核查。对市、县级自然资源主管部门确定的初选项目，上一级自然资源主管部门要组织专家现场核查，形成核查意见后，由市（州）级自然资源主管部门向省自然资源厅和省财政厅统一申报。对拟申请中央财政资金支持的，按照《中央财政自然资源领域转移支付资金项目储备库入库指南》相关要求申报。
  - 03 评估审核。市（州）级自然资源主管部门申报的治理工程项目，省自然资源厅会同省财政厅每年至少组织专家评审一次，通过评审，具备入库条件的，经排序入项目库。
  - 04 动态调整。项目库实行动态调整机制，对已纳入项目库的项目，根据年度资金预算情况择优安排。因治理责任主体发生改变、属地政府已利用自筹资金治理完成以及其他原因不能立项的，市（州）级自然资源主管部门应将调整理由以正式文件报省自然资源厅和省财政厅备案，项目调整出库。
- **Motion suggestion**: 顶部“第三章 项目实施”章节胶囊与进度横条作为 Morph 起点延续至 P07；01–04 四阶段流程卡依次浮现

#### Slide 07 - 四、规范内容：第七至八条 主管部门职责与项目管理原则

- **Audience move**: 熟悉入库流程 → 明确各级自然资源主管部门核心职责及市县建设单位与政府采购原则
- **Relationships**: 第七条（各级自然资源主管部门主要职责 + 质量终身责任配图）与第八条（项目管理原则 + 政府采购配图）的并列图文双行对应关系
- **Composition**: 上下两张高质感纯白双栏卡片：上行左文右图承载“各级自然资源主管部门主要职责”与第七条原文 + `7.jpeg`；下行左文右图承载“项目管理原则”与第八条原文（红字加粗突出“政府采购”）+ `6.jpeg`。
- **Title**: 四、规范内容
- **Core message**: 明确第七条各级自然资源主管部门组织监管职责与第八条项目建设单位确定及政府采购管理原则
- **Content**:
  - 四、规范内容
  - 第三章 项目实施
  - 各级自然资源主管部门主要职责
  - 第七条  各级自然资源主管部门应在当地政府的领导下，切实加强本行政区域内项目的组织、协调、指导和监督工作，组织开展项目勘查、设计的评审和工程验收，监督后期管护工作。
  - 项目管理原则
  - 第八条  原则上市、县级自然资源主管部门应为项目建设单位，项目涉及的勘查、设计、施工、监理等单位，应依法依规通过政府采购方式确定并签订相应合同。由市级自然资源主管部门作为建设单位的项目，参照中央财政出资的项目进行管理。
- **Images**: `7.jpeg` 对应上行第七条职责卡片，`6.jpeg` 对应下行第八条项目管理原则卡片，均以白底细框无裁切嵌入
- **Motion suggestion**: 承接 P06 顶部“第三章 项目实施”章节胶囊与进度横条的 Morph 过渡

#### Slide 08 - 四、规范内容：第九条 勘查单位职责

- **Audience move**: 明确建设单位职责 → 掌握勘查单位在项目实施全过程中的四项法定职责
- **Relationships**: 第九条主题统领的4项并列有序职责（1 方案编制 → 2 规范履约与野外验收 → 3 参会与过程配合 → 4 补充勘查）
- **Composition**: 深蓝左锚条款抬头条呈现“第九条：勘查单位在项目实施过程中职责”（琥珀金突出“勘查”），下方2×2宽松四象限白卡阵列，每卡配政务蓝圆形编号牌（`1`–`4`）与对应图标，完整保留蓝字与红字（“野外验收”“补充勘查”）强调。
- **Title**: 四、规范内容
- **Core message**: 列出第九条勘查单位从方案编制、野外验收、过程配合到补充勘查的四项核心职责
- **Content**:
  - 四、规范内容
  - 第三章 项目实施
  - 第九条：勘查单位在项目实施过程中职责
  - 1 针对地质环境条件、致灾地质体特征和危害程度，制定相应的工程勘查设计书或者勘查方案。
  - 2 勘查工作应当满足国家规定的规范规程、委托书、勘查合同以及相应勘查阶段要求，工作成果应当进行野外验收。
  - 3 参加设计交底、现场验槽、设计变更、单元工程阶段性验收、质量事故分析以及工程初步验收与竣工验收等工作。
  - 4 施工期间发现实际与勘查成果出入较大时，应进行补充勘查。
- **Motion suggestion**: 顶部“第三章 项目实施”章节胶囊与进度指示条作为 Morph 起点延续至 P09 设计单位职责页

#### Slide 09 - 四、规范内容：第十条 设计单位职责

- **Audience move**: 掌握勘查职责 → 掌握设计单位的五项法定职责（设计使用年限、安全风险防控、设计变更、全程服务、四新技术保障）
- **Relationships**: 第十条统领的5项平行编号职责（01 设计与使用年限、02 安全风险防控、03 设计变更报告、04 实施期设计服务、05 四新技术说明与保障）
- **Composition**: 顶部延续深海蓝章节胶囊与第十条抬头条（突出“设计”），主体采用上二下三平衡卡片矩阵（顶部 `01` 宽卡承载最长条款 + `02` 卡，底部 `03`/`04`/`05` 三等分卡），数字标牌 `01`–`05` 清晰对齐，保留全部红蓝强调。
- **Title**: 四、规范内容
- **Core message**: 阐明第十条设计单位在设计使用年限、风险防控、设计变更、全过程服务及新技术应用方面的五项职责
- **Content**:
  - 四、规范内容
  - 第三章 项目实施
  - 第十条：设计单位在项目实施过程中职责
  - 01 按照勘查成果和有关规范规程开展设计工作，明确工程的设计使用年限。建设单位对建设工程的设计使用年限有特殊要求的，须由建设单位与设计单位签订合同时予以明确，并由设计单位在设计文件中注明。
  - 02 对工程施工可能存在的安全风险进行分析，并提出相应风险防控措施。
  - 03 施工期间进行设计变更时，按有关要求编制设计变更报告
  - 04 负责项目实施期间设计服务，参加技术交底、现场验槽、单元工程阶段性验收，质量事故分析以及工程初步验收与竣工验收等工作
  - 05 在设计中采用新技术、新工艺、新材料、新设备的，应当说明其技术性能和使用注意事项，并提出质量保障措施。
- **Motion suggestion**: 承接 P08 顶部“第三章 项目实施”章节胶囊的 Morph 过渡

#### Slide 10 - 四、规范内容：第11–13条 对项目设计的其它要求

- **Audience move**: 明确设计单位自身职责 → 掌握项目设计分级审核权限、一般与重大设计变更审批程序及重大变更界定标准
- **Relationships**: 三条递进关联规定：第十一条（分级提交与实地核查审核）→ 第十二条（设计变更与重大变更双轨审批）→ 第十三条（重大设计变更的法定界定标准）
- **Composition**: 顶部“第11-13条 对项目设计的其它要求”条文导引栏；主体三列/左中右或上一下二结构化法条板：左侧强主卡展示第十一条（含3条 `☆` 分级审核要点），右侧上下两张卡片分别展示第十二条（浅红高亮重大设计变更审批线）与第十三条（红字标注重大设计变更认定标准）。
- **Title**: 四、规范内容
- **Core message**: 规范第十一至十三条关于设计方案分级审核、现场实地核查以及一般与重大设计变更审批界定的要求
- **Content**:
  - 四、规范内容
  - 第三章 项目实施
  - 第11-13条  对项目设计的其它要求
  - 第十一条  由市、县级自然资源主管部门负责提交项目设计方案。
  - ☆ 中央财政出资的项目设计，由省自然资源厅审核；
  - ☆ 省级财政出资的项目设计，由市（州）级自然资源主管部门审核。
  - ☆ 审核部门应组织专家到项目现场进行实地核查，由专家组出具书面审核意见并对审核结果负责。
  - 第十二条  市、县级自然资源主管部门应监管施工单位严格按审定的设计方案施工，因客观原因需变更设计方案，由原设计单位编制设计变更方案，报经原审批单位组织评审并经批准后实施；
  - 重大设计变更方案需经市（州）级自然资源主管部门审核后，报省自然资源厅和省财政厅审批。
  - 第十三条  施工中发现地质环境等客观条件变化或实际与勘查成果出入较大，原设计的地质灾害治理主体工程类型、结构、数量以及位置和范围需要调整，对工程的安全性需要重新进行复核论证的，属于重大设计变更。

#### Slide 11 - 四、规范内容：第十四条 施工单位职责

- **Audience move**: 明确设计审核与变更要求 → 掌握施工单位在人员配置、施工组织、质量排查、勘查差异报告、危大工程专项方案与营地安全六项职责
- **Relationships**: 第十四条统领的6项并列编号职责（01–06）
- **Composition**: 顶部第十四条抬头条（突出“施工”），下方2列×3行清晰六宫格编号卡片，左列 `01`–`03`、右列 `04`–`06`，每张卡片配左侧深蓝细色条与清晰编号牌，重点红蓝标亮“出入较大”“专项施工方案”等硬性要求。
- **Title**: 四、规范内容
- **Core message**: 全面梳理第十四条施工单位从人员配备、施工组织、隐患排查到危大工程专项方案和生活区选址的六项职责
- **Content**:
  - 四、规范内容
  - 第三章 项目实施
  - 第十四条：施工单位在项目实施过程中职责
  - 01 配备项目负责人和相关专业技术人员，调整主要管理人员时，应书面征得建设单位同意。
  - 02 编制施工组织方案，明确安全生产的具体措施，保障工程施工安全生产条件。
  - 03 质量和安全生产隐患排查治理、风险管控、质量检验制度，及时处置工程质量问题和安全生产隐患，负责对存在质量问题的工程进行整改维护。
  - 04 施工中发现实际与勘查成果出入较大时，应及时通知建设单位和监理单位。
  - 05 开展施工安全专项风险评估，对危险性较大的土方开挖、模板及支撑体系、人工挖孔桩等分部分项工程，应当编制安全专项施工方案。
  - 06 采取必要的安全措施防范安全生产事故，施工现场的办公、生活区不得设置在地质灾害危险区内。
- **Motion suggestion**: 顶部“第三章 项目实施”章节胶囊与进度条作为 Morph 起点延续至 P12 施工单位其它要求页

#### Slide 12 - 四、规范内容：第十五至十六条 对项目施工单位的其它要求

- **Audience move**: 明确施工基本职责 → 牢记施工总承包制（严禁转包、违法分包）及不少于一个水文年的工程监测红线
- **Relationships**: 第十五条（施工总承包禁止转包/违法分包，配转包分包挂靠示意图）与第十十六条（施工期及验收后不少于一个水文年监测与第三方委托）的并列规范关系
- **Composition**: 左文右图疏朗版式（`breathing` 节奏）：左侧上下两张厚重法条卡片分别凸显第十五条（红线警示框标识“转包”“违法分包”）与第十六条（凸显“不少于一个水文年”与第三方监测独立提示条）；右侧纯白画框无裁切嵌入 `8.jpeg` 示意图。
- **Title**: 四、规范内容
- **Core message**: 明确第十五条施工总承包禁止转包分包红线与第十六条跨水文年监测及第三方监测委托要求
- **Content**:
  - 四、规范内容
  - 第三章 项目实施
  - 对项目施工单位的其它要求
  - 第十五条  地质灾害治理工程实行施工总承包制，施工单位不得将其承接的工程进行转包或者违法分包。
  - 第十六条　施工单位应当根据设计要求，做好地质灾害治理工程监测工作并形成监测记录，监测周期包含施工期间以及竣工验收后不少于一个水文年。
  - 设计文件要求委托第三方进行监测的，由建设单位另行委托。
- **Images**: `8.jpeg` — 右侧无裁切白底细框插图，直观呈现转包、分包、挂靠合规边界
- **Motion suggestion**: 承接 P11 顶部“第三章 项目实施”章节胶囊的 Morph 过渡

#### Slide 13 - 四、规范内容：第十七条 监理单位职责

- **Audience move**: 明确施工红线 → 理解监理单位围绕“全过程监理”展开的四项核心履职要求
- **Relationships**: 中心枢纽概念“全过程监理”辐射/统领四项平行监理职责（机构规划与人员稳定、质量安全与资质核查、旁站巡视平行检验与监理记录、组织参与全流程审查验收）的中心辐射总分关系
- **Composition**: 顶部第十七条抬头条（突出“监理”）；主体采用“中心深蓝徽章枢纽 + 四周2×2对称职责卡片”结构，正中置“全过程监理”深海蓝核心胶囊与四向细连接线，四张白卡围绕展开并保留全部蓝字与红字（“监理记录”）强调。
- **Title**: 四、规范内容
- **Core message**: 围绕“全过程监理”核心阐释第十七条监理单位在机构组建、质量安全核查、现场监理与全阶段验收中的职责
- **Content**:
  - 四、规范内容
  - 第三章 项目实施
  - 第十七条：监理单位在项目实施过程中职责
  - 全过程监理
  - 编制监理规划和监理实施细则，建立与项目规模、专业相适应的监理机构，确定总监理工程师和监理人员。监理工程师不得擅自调整，确需调整的应符合监理合同约定要求并征得建设单位同意。
  - 检查施工单位的质量和安全生产制度及措施落实情况；核查主要管理人员和关键设备到位情况、相关从业人员依法应当取得的执业资格证书或者考核合格证书情况、设备合格证书和施工技术档案情况；督促施工单位及时整改工程质量问题，消除安全生产隐患。
  - 监理工程师应当按照工程监理规范的要求，采取旁站、巡视和平行检验等形式对工程实施监理，并及时、真实、完整地做好监理记录。
  - 按建设单位要求，组织或参加设计交底、施工组织方案审查、开工报告审查、存在较大危险性隐患的分部分项工程专项施工方案审查、现场验槽、单元工程阶段性验收、质量事故分析以及工程初步验收与竣工验收等工作。
- **Motion suggestion**: 顶部“第三章 项目实施”章节胶囊作为 Morph 起点延续至 P14（第三章收尾条款）

#### Slide 14 - 四、规范内容：第十八至二十条 实施标准、档案与工期限制

- **Audience move**: 明确四方参建职责 → 牢记第三章收尾的三条共性底线（技术标准与“三不得”、档案移交、2年工期与1年延期上限）
- **Relationships**: 三条并列法条（第十八条 技术标准与三项禁止规定、第十九条 工程项目档案建立与移交、第二十条 2年实施期限与经批准延期1年上限）
- **Composition**: 三等分纵向政务法条立柱卡片，每柱顶部配有深蓝条款编号栏（第十八条 / 第十九条 / 第二十条）与对应 `tabler-outline` 图标；第十八条卡内以醒目浅红提醒盒突出三个“不得”，第二十条卡内以红字大号突出“2年内”和“延期1年”。
- **Title**: 四、规范内容
- **Core message**: 明确第十八至二十条关于技术合规与“三不得”禁令、工程档案建立移交及2年实施期限的刚性约束
- **Content**:
  - 四、规范内容
  - 第三章 项目实施
  - 第十八条
  - 项目的勘查、设计成果以及施工组织方案、监理规划等技术文件，应当符合相关法律、法规、规章规定，工程建设强制性标准、规范规程以及合同约定。
  - 任何单位和个人不得擅自压缩工程勘查、设计周期和施工工期；不得提供虚假的工程资料；不得代签有关工程资料。
  - 第十九条
  - 项目相关单位应当按照档案管理有关法律、法规、规章规定，及时、真实、完整记录工程建设过程中的信息资料，建立工程项目档案，并及时向建设单位移交。
  - 第二十条
  - 项目实施期限原则上应自预算下达之日起2年内完成竣工验收及财务决算；
  - 因施工条件等不可抗力客观因素确需延期的，市、县级自然资源主管部门须向省自然资源厅和省财政厅书面说明情况，经同意后可延期1年。
- **Motion suggestion**: 承接 P13 顶部“第三章 项目实施”章节胶囊的 Morph 过渡

### Part 4: 四、规范内容 —— 第四、五、七章与主要特点（P15–P20）

#### Slide 15 - 四、规范内容：第四章 项目验收四阶段（第二十一条）

- **Audience move**: 完成第三章实施学习 → 精准掌握第四章项目验收的四个递进阶段、组织主体、专家配置与三个刚性时限
- **Relationships**: 四个严格按时间顺序递进的验收阶段：01 自行检验（项目完工之日起1个月内）→ 02 初步验收（项目完工之日起3个月内）→ 03 竣工验收（初步验收通过后3个月内）→ 04 资料归档
- **Composition**: 顶部切换为“第四章 项目验收（第二十一条）”深海蓝章节胶囊；上方设置贯穿全宽的4步原生箭形进度轨道（`homePlate`/`chevron` 编号 `01`–`04` + 阶段名 + 绿色法定时间胶囊），下方四张错落有序的高密度白卡（给03竣工验收留出稍宽栏宽以容纳长条款）完整排布四阶段正文并保留全部红/蓝/绿强调。
- **Title**: 四、规范内容
- **Core message**: 全面拆解第二十一条自验、初验、竣工验收与资料归档四阶段流程、分级组织权限与刚性时限
- **Content**:
  - 四、规范内容
  - 第四章 项目验收（第二十一条）
  - 01 自行检验 — 项目完工之日起1个月内：工程竣工后，市、县级自然资源主管部门应组织勘查、设计、施工、监理等参建单位自验，主要核对施工设计和合同约定的各项工程内容是否已完成、监理单位对工程质量的评定是否合格、施工及监理单位工作总结等竣工资料准备是否齐全等，为初步验收做好准备。
  - 02 初步验收 — 项目完工之日起3个月内：中央财政出资的项目，由市（州）级自然资源主管部门会同同级财政部门组织专家进行审查验收；省级财政出资的项目，由县级自然资源主管部门会同同级财政部门组织专家进行审查验收，专家组（不少于5人，含1名财审专家）提出初步验收结论。对于质量评定为不合格的，经整改后，重新组织初验。
  - 03 竣工验收 — 初步验收通过后3个月内：项目通过初步验收后，中央财政出资的项目，市（州）级自然资源主管部门应向省自然资源厅提出申请，由省自然资源厅会同省财政厅组织专家进行验收。省级财政出资的项目，县级自然资源主管部门应向市（州）级自然资源主管部门提出申请，由市（州）级自然资源主管部门会同同级财政部门组织专家进行验收。专家组（不少于5人，含1名财审专家）对项目工程质量、建设情况及预算执行情况进行全面检查，对项目工程质量进行综合评分、评定等级，形成验收意见，并提出该处地质灾害隐患点的核销或降级意见。验收结果为不合格的，经整改后重新组织竣工验收。
  - 04 资料归档：市、县级自然资源主管部门应做好项目全周期资料的整理归档工作，备查备检；项目完成财务结算后，将项目全过程资料按要求报送省自然资源厅。
- **Motion suggestion**: 顶部“第四章 项目验收（第二十一条）”章节胶囊作为 Morph 起点延续至 P16（仅针对页眉章节元素，绝不触碰 P16 原生表格容器）

#### Slide 16 - 四、规范内容：项目验收参建单位提交资料清单

- **Audience move**: 了解验收四阶段 → 获得可直接对照执行的11项验收提交资料完整清单
- **Relationships**: 11项有序编号的验收必交资料记录（1–11），归属于“项目验收参建单位提交资料清单”总表头
- **Composition**: 顶部延续“四、规范内容”与“第四章 项目验收（第二十一条）”章节胶囊；主体满宽置入1张高可读性原生语义表格（表头跨两列承载“项目验收参建单位提交资料清单”，正文11行×2列呈现编号 `1.`–`11.` 与完整资料条目，浅蓝白斑马纹与细灰蓝线分隔，零新增字符、100%逐字保真）。
- **Title**: 四、规范内容
- **Core message**: 以清晰表格完整列明第二十一条规定的项目验收参建单位需提交的11项资料清单
- **Content**:
  - 四、规范内容
  - 第四章 项目验收（第二十一条）
  - 项目验收参建单位提交资料清单
  - 1.项目立项批准文件及任务书；
  - 2.经审查批准的项目设计书；
  - 3.确定项目参建单位的文件、中标通知书及合同；
  - 4.参建单位相应资质复印件；
  - 5.开工报告、施工日志、监理日志、实验检测报告、关键工序检查记录、重点工程的原始施工记录、工程竣工图；
  - 6.工程施工质量评定报告及验收评定表；
  - 7.重点质量事故处理资料；
  - 8.工程进度款支付和费用调整依据，工程结算总结材料；
  - 9.竣工报告、施工总结报告、监理总结报告、第三方工程复核报告；
  - 10.与工程有关的影像、图片等多媒体资料；
  - 11.其他必要的有关材料。
- **Visualization**: `p16-acceptance-checklist` — 12行×2列官方验收资料核对表（首行合并表头承载“项目验收参建单位提交资料清单”，第1至11行逐行对应编号与资料原文）
- **Native-ready**: p16-acceptance-checklist=yes
- **Motion suggestion**: 承接 P15 顶部“第四章 项目验收（第二十一条）”章节胶囊的 Morph 过渡（严格排除原生表格组 `p16-acceptance-checklist` 不参与 Morph）

#### Slide 17 - 四、规范内容：第五章 工程运行管护（第二十二条）

- **Audience move**: 完成验收与归档环节 → 掌握项目交付后的质量保修、15个工作日移交接管、标识牌与费用划分及隐患点核销降级四项闭环制度
- **Relationships**: 顶部工程质量保修书前置条款与下方三项递进的后期运行管护举措（明确管护责任 → 加强后续管护 → 履行认定核销程序）的上下统领与并行结构
- **Composition**: 上半区全宽政务卡片承载质量保修书条款（琥珀金标亮“工程质量保修书”，红字突出“保修范围”“保修期限”“保修责任”）；下半区三张等宽卡片分别承载“明确管护责任”（绿标头，红字“15个工作日内”）、“加强后续管护”（蓝标头，区分保修期内施工单位与超期管护单位费用承担）与“履行认定核销程序”（红标头，红字“核销或降级”）。
- **Title**: 四、规范内容
- **Core message**: 明确第二十二条工程质量保修书义务、15个工作日移交管护、标牌监督与费用划分及隐患点核销降级机制
- **Content**:
  - 四、规范内容
  - 第五章 工程运行管护（第二十二条）
  - 施工单位在向建设单位提交工程竣工验收报告时，应当出具工程质量保修书。质量保修书中应当明确地质灾害治理工程的保修范围、保修期限和保修责任等，保修期限以施工合同约定为准，自竣工验收通过之日起计算。国家对保修期限有明确规定的，施工合同约定的保修期限不得低于国家规定。
  - 明确管护责任：市、县级自然资源主管部门应在项目竣工验收合格并投入运行的15个工作日内，与指定的管护单位进行交接，签订《工程移交接管协议书》，明确管护单位管理维护制度，做好项目后续管理和维护。
  - 加强后续管护：市、县级自然资源主管部门应在项目治理区内设置标牌，载明项目勘查、设计、施工、监理、管护等单位相关信息，加强项目运行管护监督，督促管护单位履行好工程运行管护责任。在保修期限内发生质量问题的项目，由项目施工单位进行维修，所需维修费用由相关责任方按照国家和省有关规定承担；超出保修期限后，项目管护费用由管护单位承担。
  - 履行认定核销程序：经工程治理后的隐患点，由市、县级自然资源主管部门根据专家组竣工验收意见，向省自然资源厅申请地质灾害隐患点核销或降级。

#### Slide 18 - 四、规范内容：第七章 附则（第二十七至二十八条）

- **Audience move**: 掌握运行管护闭环 → 明确《办法》的解释权限、市县参照备案机制及5年施行有效期
- **Relationships**: 两条并列附则条款（第二十七条 解释权与市县参照备案、第二十八条 施行日期与5年有效期）
- **Composition**: 疏朗双卡对称构图（`breathing` 节奏）：左右两张大气纯白法条卡片，配深蓝顶部条带与大号条款抬头（“第二十七条”“第二十八条”）及对应图标，右侧卡醒目蓝字突出“有效期5年”，底部留白从容。
- **Title**: 四、规范内容
- **Core message**: 说明第二十七条省厅解释权与市县参照制定制度的备案要求及第二十八条5年有效期规定
- **Content**:
  - 四、规范内容
  - 第七章 附则
  - 第二十七条 本办法由省自然资源厅负责解释。市、县级自然资源主管部门可以参照本办法，结合当地实际，制定本地区地质灾害防治项目管理制度，报上一级自然资源主管部门备案。
  - 第二十八条 本办法自印发之日起施行,有效期5年。

#### Slide 19 - 五、主要特点

- **Audience move**: 完成逐章法条解读 → 提炼记住《办法》的三大核心制度特点（精准化、规范化、常态化）
- **Relationships**: 三个等权并列的政策特点支柱（项目选择精准化 / 项目运行规范化 / 监督检查常态化）及其各自制度成效阐述
- **Composition**: 三等分高质感纵向支柱卡片：分别以琥珀橙、政务蓝、琥珀橙顶部色带呼应源稿配色层级，配对应 `tabler-outline` 图标（database / clipboard-check / eye），三柱底端齐平、留白匀称，收束全文核心亮点。
- **Title**: 五、主要特点
- **Core message**: 总结《办法》项目选择精准化、项目运行规范化、监督检查常态化三大制度优势
- **Content**:
  - 五、主要特点
  - 项目选择精准化：《办法》明确了项目支持的范围、入库流程、专家评审论证和动态调整等内容。将有利于夯实项目实施基础，加快资金分配，避免“资金等项目”的情况，提升资金使用效益。
  - 项目运行规范化：建立完善了项目入库流程、项目实施单位职责、项目验收阶段划分、工程后期运维管护和全过程监督检查的整套运行规程。规范化的运行有助于各级主管部门和参建单位明确项目步骤、自身职责、时间期限和质量标准，有效提高工作效率和项目质量。
  - 监督检查常态化：按照“双随机、一公开”规定了监督检查要求，建立了报告、通报、激励、惩戒、责任追究等制度，加强了项目事前、事中、事后全过程监督管理，有利于及时发现项目问题，及时整改，确保项目顺利完成。

#### Slide 20 - 封底

- **Audience move**: 形成政策整体把握 → 礼貌收尾并留存吉林省自然资源厅官方机构及办公地址信息
- **Relationships**: 厅徽标识 → 省厅中英文全称 → 办公地址的居中官方落款层级
- **Composition**: 与封面呼应的庄重深海蓝底边与冷白留白居中构图：上方极简山形地质折线母题收尾，中央白框置入 `1.jpeg` 厅徽，下方居中排布“吉林省自然资源厅”、英文全称与“地址：吉林省长春市长春大街518号”，庄重大方。
- **Title**: 吉林省自然资源厅
- **Core message**: 展示吉林省自然资源厅官方中英文落款与办公地址，呼应封面完成政策宣贯收尾
- **Content**:
  - 吉林省自然资源厅
  - Department of Natural Resources of Jilin Province
  - 地址：吉林省长春市长春大街518号
- **Images**: `1.jpeg` — 居中官方徽标画框，与封面和目录形成首尾呼应

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: Source PPTX contains only bare slide numbers (1–20) in speaker notes; author concise, accurate, official-register Chinese presenter scripts in `notes/total.md` (then split to 20 `notes/*.md` files) summarizing the statutory focus, key deadlines, and compliance redlines of each slide without adding unverified external facts.
- **Total duration**: 约 18–20 分钟（省级政策专题宣贯标准节奏）
- **Notes style**: 庄重平实、条理清晰的政务政策解读口播风格
- **Presentation purpose**: 1:1 逐页权威解读《吉林省地质灾害治理工程项目管理办法》的出台背景、政策依据、主体框架、全流程规范内容与主要特点，帮助市县自然资源部门及参建单位准确执行制度规定
