<!-- ppt-master-schema: design-spec/v1 -->
# ds5_03_coffee_brand - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ds5_03_coffee_brand |
| Canvas Format | PPT 16:9 (1280×720) — `ppt169` |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | 「山谷烘焙」品牌创始人、市场增长与电商运营团队；熟悉咖啡产品、平台投放与私域运营，正在为 2026 新品发布与全渠道执行建立统一口径 |
| Communication Intent | 先以“避开 9.9 元泥潭、卡位 18–26 元轻量精品带”建立战略共识，再用客群象限、产品财务、转化漏斗、渠道协作网络、预算 ROI、口碑热词与四季节奏逐层举证，最终收束为三条品牌坚持与可执行的全渠道打法 |
| Desired Audience Outcome | 认同「山谷烘焙」的高端日常定位与 2.4 亿元 GMV 目标；在客群优先级、四条产品线分工、试饮—复购—订阅链路、六大渠道预算与 Q1–Q4 战役上形成一致口径，并可直接据此拆解执行 |
| Core Message / Ask / Action | 不卷 9.9 元价格战，以云南保山与埃塞俄比亚微批次直采豆为基底，用“鲜萃冻干 + 门店手冲体验 + 订阅制挂耳”把精品风味拉进日常；通过试饮装做钩子、订阅制赚复利，在 2026 年实现总 GMV 2.4 亿元（同比 +58%） |
| Delivery Context | 2026 年度新品发布策略会（创始人、市场增长与电商团队，主讲人引导约 16–18 分钟）；会后作为全渠道执行手册被反复查阅，属主讲与阅读并重的混合场景 |
| Artifact Afterlife | 年度策略会留档、产品与渠道目标拆解基线、季度战役执行手册、预算与订阅运营追踪底稿 |
| Reading Mode | balanced |
| Content Strategy | balanced — 完整保留简报九节全部事实、数值、口径与关系；仅补充由简报直接计算且注明口径的占比、转化率与加权指标，不引入外部事实或未给出处的主张 |
| Design Style | 「山野编辑部 / FIELD NOTES」：mode `custom`（`pyramid` + `showcase`）+ visual style `custom`（`editorial` + `photo-editorial`）+ image rendering `corporate-photo`；暖纸底、深谷绿、烘焙陶土、陈年金与宋体大标题、细线分栏、真实静物摄影 |
| AI Image Acquisition Path | auto — 规划使用 4 张 AI 静物/场景摄影（封面、产区特写、三形态体验、收官手冲），通过宿主图像工具生成并校验 |
| Generation Mode | continuous |
| Spec Refinement | disabled — 确认环节全权委托，不开放额外审阅停顿 |
| Speaker Notes | enabled — 用户明确要求配齐完整演讲稿；确认环节全权委托 |
| Custom Animations | enabled — 用户明确要求克制的页面过渡与原生元素动画；确认环节全权委托 |
| Narration Audio | disabled — 用户未要求旁白音频，默认关闭 |
| Created Date | 2026-12-17 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 左右 64；上 44；下 36 |
| Content Area | x 64–1216，y 44–684；页脚基线 y≈702 |

## III. Visual Theme

### Theme Style

- **Mode**: `custom`
- **Mode References**: `pyramid, showcase`
- **Mode Behavior**: 采用结论先行的编辑式论证：封面以品牌主张与 2.4 亿元目标制造记忆点，内页标题直接写结论，随后用象限、产品财务、漏斗、协作网络、预算 ROI、热词与四季节奏逐层举证；封面、网络页与收官页以大幅摄影或深色整版形成发布会的情绪起伏，数据页保持杂志专栏般的秩序，使策略会与执行手册两种用途共用一套叙事。
- **Visual style**: `custom`
- **Visual Style References**: `editorial, photo-editorial`
- **Visual Style Behavior**: 以杂志编辑系统为骨架：不对称 12 栏网格、发丝线、杂志页眉页脚与边栏注记，宋体大标题配无衬线正文；封面、P04 与 P12 转为 photo-editorial 的满幅或半幅摄影版式，让静物与手冲画面承担情绪，文字只在安静区以标题、图注与短栏出现。形状语言以纸面分区、细规则线、无圆角的矩形色块、裁切标记和巨大字号为主，不使用重复圆角卡片与投影；所有装饰保持低视觉权重，靠留白、比例与字体建立高级感。
- **Theme**: FIELD NOTES 山野风味志 —— 暖燕麦纸底上的精品咖啡编辑部；深谷绿负责品牌权威与私域中枢，烘焙陶土标记关键数字与行动，陈年金与鼠尾草绿辅助品类和图表序列；封面与 P07 用深林绿形成章节重置
- **Tone**: 克制、温暖、有产地呼吸感的精品生活方式；像一本值得收藏的风味杂志，而不是促销海报
- **Delegated direction comparison (decided internally)**: Direction A「山野编辑部」（`pyramid + showcase` × `editorial + photo-editorial`，selected）在策略说服与品牌高级感之间最均衡，也能容纳表格、图表与五种信息图；Direction B「数据年鉴」（`pyramid` × `data-journalism`）证据密度更高但生活方式情绪不足；Direction C「暗夜风味实验室」（`showcase` × `dark-tech`）发布张力强但长文执行手册与打印留档可读性较弱。选定 Direction A，不套用任何模板。
- **Delegated confirmation record**: 用户全权委托确认；Stage-1 与 Stage-2 均视为已确认，不创建确认页面与 UI 文件。

### AI Image Strategy

- **Image Rendering**: `corporate-photo`
- **Visual**: 真实材质的杂志静物与生活方式摄影：自然窗光、浅景深、温暖胶片颗粒与克制调色；画面以暖燕麦纸色、深谷绿、烘焙陶土与咖啡油脂棕为色彩线索，产品与器具真实可感，构图留出稳定安静区，不生成可读文字或品牌标志
- **Mood**: 清晨山谷烘焙工坊里的安静仪式感——Kinfolk / Cereal 式的生活方式编辑大片，与精品咖啡产地的自然质感相遇

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F5F0E6 | 内页暖燕麦纸底色 |
| Secondary background | #E8E0D0 | 次级分区、图表底、表格交替行 |
| Primary | #243B2F | 深谷绿：标题、主数据系列、深色整版底 |
| Accent | #C96B3C | 烘焙陶土：关键数字、行动标记、强调线 |
| Secondary accent | #8E9B6C | 鼠尾草绿：辅助数据系列、正向状态、次级强调 |
| Body text | #26231F | 深烘咖啡黑：正文与核心说明 |
| Secondary text | #6D655B | 暖灰褐：副文、图注、轴标签 |
| Divider | #D4CAB9 | 发丝线、表格边界、分隔 |
| Dark background | #1C2B23 | 深林绿：封面遮罩、P07 与 P12 深色底 |
| Dark panel | #2A4033 | 深色页上的次级面板、网络节点 |
| Light surface | #FBF8F1 | 纸面浅色面板与表格表头底 |
| On dark | #F5F0E6 | 深底上的主文字与线条 |
| On dark muted | #B9BDA8 | 深底上的次级文字 |
| Gold | #C59A5B | 年份、编号、高级质感点缀与图表第三序列 |
| Coffee | #6B4634 | 咖啡棕：图表第四序列、产地/烘焙语义 |
| Sage tint | #DDE2D0 | 鼠尾草浅底：象限与图表高亮区 |
| Clay tint | #F0D9CC | 陶土浅底：强调区、表头或注释底 |
| Sand tint | #EDE5D6 | 浅砂底：次级注释带 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 社论式宋体大标题，文化感、收藏感与强对比 | SimSun | Garamond | serif |
| Body | 干净中性无衬线，适合长文、表格与图表标签 | Microsoft YaHei | Arial | sans-serif |
| Display / Data numeral | 编辑式旧体衬线数字与超大编号，承担 KPI 与年份锚点 | SimSun | Garamond | serif |
| Caption / Label | 小号无衬线，承担 kicker、图注、表头与页脚 | Microsoft YaHei | Arial | sans-serif |

- **Typography upgrade (Reference)**: 若目标设备统一安装思源宋体 / 思源黑体，可将标题升级为 Noto Serif CJK SC、正文升级为 Noto Sans CJK SC；本稿坚持 PPT 安全字体以保证跨端一致
- **Title stack**: `Garamond, SimSun, serif`
- **Body stack**: `Arial, Microsoft YaHei, sans-serif`
- **Display stack**: `Garamond, SimSun, serif`
- **Hero numeral stack**: `Garamond, SimSun, serif`
- **Section numeral stack**: `Garamond, SimSun, serif`
- **Caption stack**: `Arial, Microsoft YaHei, sans-serif`
- **Role rationale**: `hero_stat`（72px）与 `section_num`（64px）为跨页反复出现的 KPI 大数字与章节编号，统一采用展示衬线栈以强化杂志编辑感

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| cover_title | 88 |
| hero_stat | 72 |
| section_num | 64 |
| title | 44 |
| subtitle | 28 |
| lead | 24 |
| body | 22 |
| annotation | 16 |
| label | 14 |
| footnote | 12 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 每页以左上栏目 kicker + 右侧期号/章节小标建立杂志页眉，随后进入 44px 宋体结论式标题；主体由一处主视觉或主证据（大幅摄影、超大数字、象限、漏斗、网络、图表）抓住视线，再用短栏、图注与数据补充，页底以细线、来源口径与页码收束
- **Composition tendency**: 12 栏不对称编辑网格；大图与大数字跨栏，辅助证据落在窄栏；同页最多一个深色或陶土强调焦点；拒绝连续同构卡片盒，P03 象限、P04 摄影三联叙事、P05 图表+原生表格、P06 深色漏斗、P07 径向协作网络、P08 ROI 条形图、P09 原生编辑表格、P10 热词云、P11 四季路线各自使用不同信息结构
- **Cross-page continuity**: 统一品牌山脊线标记、左上 `VALLEY ROASTERS / FIELD NOTES` kicker、右上章节号、底部发丝线 + “山谷烘焙 · 2026 新品上市与全渠道策略” + 页码；宋体大标题、陶土强调色、纸面底色与细线贯穿；P01/P04/P12 的摄影共享暖调与深谷绿阴影
- **Spacing posture**: 数据与表格页紧凑但保留栏间呼吸；封面、P02、P04、P10、P12 留白更大；段落行距 1.5–1.6，标题 1.12–1.2
- **Spacing anchors**: 页边距 64 px；上 44 px；下 36 px；块间距 24 px；栏间距 24 px；圆角 0 px；正文行距 34–36 px（22 × 1.55）
- **Cross-page motif**: 极简双峰山脊线（参照云南山谷轮廓，抽象为两段折线）用于页眉/页脚与深色页的淡线纹理；超大号 01–04 或 Q1–Q4 作为编辑编号系统

## VI. Icon Usage Specification

- **Primary bundled library**: `tabler-outline`
- **Stroke Width**: `1.5`
- **Brand-logo library**: none

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/mountain | 产区、山谷品牌母题、Q3 产区季 |
| tabler-outline/coffee | 咖啡品类、手冲体验、日常一杯 |
| tabler-outline/cup | 门店特调、品鉴场景 |
| tabler-outline/bolt | 3 秒即溶、30 秒还原、即时体验 |
| tabler-outline/snowflake | 冷萃原液、冰萃季、冻干工艺的清凉感 |
| tabler-outline/package | 冻干产品、电商包裹、礼盒 |
| tabler-outline/book-2 | 小红书内容种草、风味图鉴 |
| tabler-outline/video | 抖音短视频与自播间 |
| tabler-outline/shopping-cart | 天猫旗舰店、成交承接 |
| tabler-outline/building-store | 城市快闪、线下体验 |
| tabler-outline/books | 精品书店与买手店联名 |
| tabler-outline/users-group | 企微私域会员中心、会员运营 |
| tabler-outline/notebook | 内容矩阵、风味档案 |
| tabler-outline/refresh | 订阅复购、留存循环 |
| tabler-outline/calendar | 月度订阅、四季节奏 |
| tabler-outline/target | 目标、定位、季度里程碑 |
| tabler-outline/gift | 礼盒、节庆送礼、联名 |
| tabler-outline/camera | 快闪打卡、出片场景 |
| tabler-outline/briefcase | 职场白领、办公场景 |
| tabler-outline/currency-yuan | 价格带、预算与 GMV |
| tabler-outline/seedling | Q1 唤醒季、产地新生 |
| tabler-outline/flame | 暖烘季、深烘系列 |
| tabler-outline/message-circle | 口碑评论、热词洞察 |
| tabler-outline/star | 高价值客群、口碑资产 |
| tabler-outline/chart-bar | 财务表现、图表页 |
| tabler-outline/wallet | 预算配置、渠道投放 |
| tabler-outline/check | 坚持、行动清单、结论 |
| tabler-outline/trending-up | 增长目标、复购提升 |
| tabler-outline/heart | 客群偏好、品牌喜爱 |
| tabler-outline/mail | 私域触达、订阅通信 |
| tabler-outline/quote | 品牌主张、收官宣言 |
| tabler-outline/arrow-up-right | 增长指向、跳转强调 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P05 | chart | chart/dual_axis_line_chart | 四条产品线 2026 目标 GMV（万元，柱）与毛利率（%，次轴折线）组合呈现 |
| P08 | chart | chart/horizontal_bar_chart | 六大渠道综合 ROI 排序条形图，突出企微私域 18.0× |
| P09 | table | table/record_table | 六大营销渠道预算、预计 GMV、综合 ROI、新客占比与核心任务记录表 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cover_valley_ritual.jpg | 2720×1530 | 16:9 | P01 封面全幅主视觉 | Photo | #P1-01 full-bleed title field + #M2-01 left directional scrim | adaptive | ai | Generated | 精品咖啡编辑静物大片：手冲滤杯与陶瓷杯、深色咖啡豆、克制无字包装盒；暖燕麦亚麻桌布、深谷绿与烘焙陶土点缀；左侧 40% 保留安静暗部用于叠加大标题，晨间自然侧光、浅景深、细腻胶片颗粒；画面无任何可读文字或标志 | none | hero_page |
| p02_beans_macro.jpg | 1817×2272 | 4:5 | P02 产区与烘焙特写 | Photo | #P1-02 side image + #M3-01 restrained frame | adaptive | ai | Generated | 微距摄影：双手捧起新鲜烘焙咖啡豆与少量咖啡樱桃，背景为深谷绿亚麻与虚化山谷光线；暖侧光突出豆表油脂与纹理，摄影真实、克制、高级；不含文字与标志 | none | local |
| p04_formats_stilllife.jpg | 1817×2272 | 4:5 | P04 三种日常形态摄影主视觉 | Photo | #P1-02 half-bleed field | adaptive | ai | Generated | 俯拍编辑静物：一只无字磨砂玻璃冻干咖啡罐（可见咖啡颗粒）、两只空白挂耳滤袋与无字深绿月订纸盒（仅压印山脊线）、一杯带冰块冷萃与手冲壶；暖燕麦色亚麻布、深谷绿叶片、陶土色陶杯点缀；4:5 竖构图，三种形态沿对角线错落排布，主体完整、边缘留出裁切余量，自然窗光、柔和长影、杂志大片质感；无任何可读文字或标志 | none | hero_page |
| p12_pour_closing.jpg | 1817×2272 | 4:5 | P12 收官页手冲摄影 | Photo | #P1-02 side image field | adaptive | ai | Generated | 安静的电影感竖构图手冲场景：细水流从鹅颈壶注入滤杯，陶瓷分享壶承接琥珀色咖啡液，背景窗外是晨雾中的绿色山谷虚影；主体居中偏右、四周留出裁切余量，深林绿与暖棕调、侧逆光、浅景深、胶片颗粒；不含文字与标志 | none | local |

## IX. Content Outline

### Part 1: 定调 · 破局

#### Slide 01 - 封面：从山谷到日常
- **Audience move**: 从“又一份年度计划” → 记住「山谷烘焙」是谁、2026 要在哪个价格带赢得日常
- **Relationships**: 品牌「山谷烘焙」与 2026 上市/全渠道策略作为主题锚点；18–26 元轻量精品带与 2.4 亿元目标构成封面双数字记忆点
- **Composition**: photo-editorial 满幅静物作全页场域；左侧以深林绿方向性渐变承载巨型宋体标题，右侧留出图像主体与竖排期号，页底压一条极细元信息带
- **Title**: 山谷烘焙
- **Core message**: 2026 新品上市与全渠道品牌策略——把产区风味带进日常，以 18–26 元轻量精品带冲击 2.4 亿元 GMV
- **Content**: kicker `VALLEY ROASTERS · FIELD NOTES 2026`；主标题「山谷烘焙」；副标题「把山谷风味，带进每一天」；说明「2026 新品上市与全渠道品牌策略 / 面向品牌创始人、市场增长与电商运营团队」；双锚点「18–26 元 轻量精品带」「¥2.4 亿 2026 目标 GMV（+58%）」；页脚「2026.01—12 · 内部策略稿」
- **Cover impact**: 以“18–26 元轻量精品带 × 2.4 亿元目标”对抗 9.9 元内卷的封面主张，叠加满幅暖调静物与深谷绿渐变形成发布会级第一印象
- **Images**: cover_valley_ritual.jpg 全幅；方向性深林绿 scrim 保护左侧标题
- **Data class**: source facts（简报一）
- **Motion suggestion**: 封面标题与双锚点分两拍入场；全幅图像轻微推近（1.00→1.04）

#### Slide 02 - 破局点：不卷 9.9 元，卡位 18–26 元
- **Audience move**: 从“价格战无可奈何” → 看清 18–26 元“日常可负担的产区风味”是可持续空位
- **Relationships**: contrast：9.9 元价格泥潭 ↔ 18–26 元轻量精品带；link：云南保山 × 埃塞俄比亚微批次 → 鲜萃冻干 / 门店手冲体验 / 订阅制挂耳 → 通勤与居家日常；target：2.4 亿元、同比 +58%
- **Composition**: 左侧 58% 为巨型主张 + 价格带标尺（9.9 沉在低位，18–26 以陶土括弧抬起）；右侧 32% 竖幅产区特写，下方压 2.4 亿目标数字；底部三行“产地—形态—场景”论证带横跨版心
- **Title**: 不卷 9.9 元，卡住 18–26 元的日常精品
- **Core message**: 2026 年现磨咖啡进入极致低价内卷，但一二线核心重度用户已厌倦“焦苦糖水”；「山谷烘焙」用双产区微批次与三种日常形态，占据“日常可负担的产区风味”
- **Content**: 引语「避开 9.9 元价格泥潭，卡位“日常可负担的产区风味”」；事实：2026 年中国现磨咖啡进入极致低价内卷期，一二线核心咖啡重度用户日均 1.5 杯+，对“焦苦糖水”产生审美疲劳；定位：18–26 元轻量精品带，以云南保山与埃塞俄比亚微批次直采豆为基底；三形态：鲜萃冻干 + 门店手冲体验 + 订阅制挂耳，进入每日通勤与居家场景；目标：2026 总 GMV 突破 2.4 亿元（同比 +58%）
- **Images**: p02_beans_macro.jpg 竖幅特写（右侧 4:5 裁切）
- **Data class**: source facts（简报一）；派生：无
- **Motion suggestion**: 价格标尺从左向右展开，18–26 括弧落定后 2.4 亿数字强调出现

#### Slide 03 - 客群四象限：四群人，四种增长任务
- **Audience move**: 从“泛泛说目标客群” → 能按消费频次与风味敏感度区分四类人及其战略任务
- **Relationships**: membership：横轴消费频次（中低频→高频）× 纵轴风味敏感度（中低→高）划分四个互斥客群，占比合计 100%；emphasis：Q1 高频风味行家以 22% 占比贡献 46% 复购毛利
- **Composition**: 左侧 300px 为标题、双轴说明与“22% → 46%”核心注记；右侧 860px 为 2×2 编辑式象限场，Q1（高频×高敏感）以深谷绿底与陶土编号强调，其余三格用纸色/浅砂/浅鼠尾草区分，不留卡片阴影
- **Title**: 四类客群，四种增长任务
- **Core message**: 以消费频次 × 风味敏感度切分四象限：Q1 是复购毛利引擎，Q2 是主力规模盘，Q3 是小红书口碑引擎，Q4 是大促冲量补充
- **Content**: 坐标轴：横轴「消费频次 中低频 → 高频」；纵轴「风味敏感度 中低 → 高」。Q1 高频风味行家（高频 × 高敏感，22%，贡献 46% 复购毛利）：28–38 岁设计师/互联网/创意人，钟爱浅中烘单品手冲与每周订阅新鲜烘焙豆；Q2 高频通勤续命族（高频 × 中低敏感，38%，主力规模盘）：职场白领，追求 30 秒还原现磨香气，首选冰美式浓缩液与超即溶冻干；Q3 周末社交尝鲜客（中低频 × 高敏感，25%，小红书口碑引擎）：年轻女性与美学爱好者，热衷城市限定特调、季节联名礼盒与门店出片打卡；Q4 办公囤货礼赠客（低频 × 低敏感，15%，大促冲量补充）：企业采购与节日伴手礼，关注礼盒颜值与单杯性价比。注：客群占比合计 100%
- **Data class**: source facts（简报二）；派生：占比合计 100%
- **Motion suggestion**: 两轴先出现，四象限按 Q1→Q2→Q3→Q4 依次淡入，Q1 的“46% 复购毛利”最后强调

#### Slide 04 - 产品体验：三种日常，一种产地风味
- **Audience move**: 从“产品只是 SKU” → 感受到品牌把精品风味编织进通勤、到店、居家三种生活场景的高级审美
- **Relationships**: membership：三种产品形态同属「产地风味日常化」；contrast：30 秒通勤桌边 / 到店手冲体验 / 月度居家订阅三类节奏
- **Composition**: photo-editorial 半幅摄影铺满左侧约 45% 画面并出血；右侧暖纸面为三段编号叙事，纵向节奏 01/02/03，底部一条细线放品牌宣言与图注
- **Title**: 把产区风味，装进三种日常
- **Core message**: 鲜萃冻干、门店手冲体验与订阅制挂耳并非三条孤立产品线，而是把同一产地风味带入通勤、到店与居家三种生活节奏的体验系统
- **Content**: 01 通勤桌边 · 30 秒还原现磨香气（鲜萃冻干，随时冲出一杯）；02 到店片刻 · 手冲体验（云南保山与埃塞俄比亚微批次直采豆，浅中烘单品手冲）；03 居家与办公 · 月度鲜烘订阅（挂耳与整豆按月抵达，新鲜烘焙成为固定期待）。编辑注记「风味卡片 / 产区溯源 / 克制的包装语言，让每一盒咖啡都像一期可收藏的风味杂志」；图片图注「鲜萃冻干、挂耳订阅与冷萃原液的日常静物」
- **Images**: p04_formats_stilllife.jpg 半幅满高摄影
- **Data class**: source facts（简报一、二、三、八）
- **Motion suggestion**: 图像先稳稳入画，三段场景依次淡入；编号 01/02/03 做轻微上浮

### Part 2: 算账 · 转化

#### Slide 05 - 产品财务：65% 的 GMV 来自冻干与订阅
- **Audience move**: 从“四条产品线各卖各的” → 看懂各自在拉新、复购、破圈、溢价中的财务角色与 65.6% 综合毛利率
- **Relationships**: part-to-whole：四条产品线合计 GMV 24,000 万元（2.4 亿元）；contrast：营收占比（40/25/20/15%）与毛利率（64/68/61/72%）形成分工对照；hierarchy：冻干拉新第一、订阅高毛利复购引擎、冷萃夏季破圈、门店特调体验窗口
- **Composition**: 上方为标题与一句结论；中部左侧 58% 放原生可编辑 Excel 组合图（GMV 柱 + 毛利率次轴折线），右侧 38% 放三条编辑式财务判读；底部通栏放原生 PowerPoint 产品线表格，6 列 5 行，像杂志数据跨页
- **Title**: 四盘货分工明确：65% 的 GMV 来自冻干与订阅
- **Core message**: 四条产品线合计贡献 2.4 亿元目标 GMV（冻干 40% + 订阅 25% = 65%），综合毛利率 65.6%；冻干与订阅承担规模与复利，冷萃与门店特调贡献季节破圈与品牌溢价
- **Content**: 产品线明细——产区超即溶冻干咖啡：¥89 / 18 颗，目标 GMV 9,600 万元，营收占比 40%，毛利率 64%，电商拉新第一大单品；鲜烘挂耳与整豆订阅：¥128 / 月包，6,000 万元，25%，68%，高毛利高粘性复购引擎；冷萃原液与风味浓缩：¥79 / 12 条，4,800 万元，20%，61%，夏季冰饮破圈爆款；城市快闪与门店特调：¥24 / 杯，3,600 万元，15%，72%，品牌溢价与体验窗口。编辑判读：① 冻干 + 订阅合计 15,600 万元，占 GMV 65%；② 门店特调毛利率最高 72%，但只占 15%，角色是体验与溢价窗口；③ 按营收占比重算综合毛利率 65.6%
- **Visualization**: chart/dual_axis_line_chart · `product-gmv-margin`；原生表格 `product-financial-table`
- **Native-ready**: product-gmv-margin=yes; product-financial-table=yes
- **Data class**: source facts（简报三）；派生：65%、65.6% 为按表内数据计算
- **Motion suggestion**: GMV 柱逐项生长、毛利率折线随后绘入；底部表格不拆行动画，整块轻淡入

#### Slide 06 - 转化漏斗：100 万曝光，0.22% 走到订阅
- **Audience move**: 从“曝光大就有增长” → 看清从曝光到订阅的五级漏损与后三跳的真正经营价值
- **Relationships**: order：曝光 → 进店/详情 → 9.9 元试饮首单 → 30 日正装复购 → 月度鲜烘订阅五级漏斗；link：相邻阶段转化率 8.5% / 24.7% / 35.0% / 29.9%；emphasis：最终 2,200 位订阅会员与 66% 年留存
- **Composition**: 深林绿满版数据跨页；左侧 62% 为五级水平收束漏斗条，序号、阶段名、规模数字与转化率清晰对齐；右侧 34% 为“最宽漏点 / 复利拐点 / 年留存 66%”三条编辑旁注与口径说明；条形宽度仅作层级示意，真实数值全部醒目标注
- **Title**: 100 万曝光，0.22% 走到订阅
- **Core message**: 以 100 万月度曝光为基准，最终沉淀 2,200 位月度鲜烘订阅会员（0.22%）；首跳曝光→进店仅 8.5% 是最大漏点，而试饮→复购 35.0%、复购→订阅 29.9% 是利润复利所在
- **Content**: ① 小红书/抖音内容曝光：1,000,000（100%）——产区溯源短片 + 办公桌冲煮美学种草；② 进店/详情页深度浏览：85,000（8.5%，首跳）——痛点对标“拒绝焦苦、3 秒还原手冲”；③ 9.9 元试饮体验装首单：21,000（2.1%，较上阶 24.7%）——6 种产区风味盲盒降低尝鲜门槛；④ 30 日内正装复购转化：7,350（0.74%，较上阶 35.0%）——随箱附带风味卡与企业微信专属首购券；⑤ 升级月度鲜烘订阅会员：2,200（0.22%，较上阶 29.9%）——绑定固定周期发货，年留存率达 66%。旁注：首跳 8.5% 决定漏斗开口，试饮→复购→订阅两跳合计 10.5% 的乘数决定复利
- **Data class**: source facts（简报四）；派生：较上阶转化率 24.7%、35.0%、29.9% 为按原文人数计算，两跳乘数 35.0% × 29.9% ≈ 10.5%
- **Motion suggestion**: 五级漏斗自上而下依次收束淡入；最后一步“年留存 66%”印章式强调

#### Slide 07 - 协作网络：一个私域中枢，联动五大触点
- **Audience move**: 从“六个渠道各自为战” → 看见以品牌企微私域会员中心为枢纽的全渠道增长网络
- **Relationships**: hub-and-spoke link：品牌企微私域会员中心为核心枢纽，连接小红书内容矩阵、抖音短视频与自播间、天猫旗舰店、城市周末快闪店、精品书店与买手店联名五个节点；membership：五节点分属内容种草、成交承接与线下体验三类角色
- **Composition**: 深林绿整版；左侧 38% 放标题、导语与“公域种草 → 私域沉淀 → 复购裂变”阅读路径；右侧 58% 为不对称径向网络：核心枢纽以陶土圆盘置于视觉中心，五节点沿两条椭圆轨道错落分布，细线连接枢纽，节点仅用编号、线性图标、名称、职责与关键数字，不加卡片底
- **Title**: 一个私域中枢，联动五大触点
- **Core message**: 以品牌企微私域会员中心为核心枢纽，串联小红书、抖音、天猫、城市快闪与精品书店/买手店五个流量与体验节点，把公域心智与线下好感持续沉淀为会员关系
- **Content**: 核心枢纽：品牌企微私域会员中心。五节点：① 小红书内容矩阵——KOC 测评与风味图鉴种草，承担 65% 精准心智教育；② 抖音短视频与自播间——产区原产地溯源直播，主打试饮装爆量拉新；③ 天猫旗舰店——承接搜索溢出与大促礼盒囤货，沉淀高客单人群；④ 城市周末快闪店——上海/杭州/成都 6 场限时体验，打造线下品鉴口碑；⑤ 精品书店与买手店联名——跨界高审美场景植入，自然吸引同类高净值用户。路径：公域种草 / 内容拉新 → 企微沉淀 / 订阅锁客 → 复购与裂变
- **Data class**: source facts（简报五）
- **Motion suggestion**: 核心枢纽先亮起，五条连接线依次描绘，五个节点随后按编号入场

#### Slide 08 - 预算效率：企微 7.6% 预算，撬动 30.0% GMV
- **Audience move**: 从“预算向大流量倾斜” → 重新审视私域复利的预算效率，并理解各渠道 ROI 梯度
- **Relationships**: rank/contrast：六渠道综合 ROI 从高到低排序（18.0 → 4.8 → 3.5 → 3.2 → 2.5 → 2.0）；part-to-whole：六渠道预算合计 2,900 万元，预计 GMV 合计 13,208 万元；link：企微私域用 7.6% 预算贡献 30.0% 预计 GMV
- **Composition**: 左侧 58% 放原生可编辑 Excel 水平条形图（按 ROI 排序，企微 18.0× 以陶土高亮，其余深谷绿/鼠尾草绿）；右侧 34% 为四格编辑式数字柱（2,900 万 / 1.32 亿 / 4.6× / 7.6%→30.0%）；底部一行口径注记
- **Title**: 企微只拿 7.6% 预算，贡献 30.0% 预计 GMV
- **Core message**: 六大渠道年度预算合计 2,900 万元，预计带来 GMV 13,208 万元、综合 ROI 4.6；企微私域以 18.0× ROI 与 220 万元预算（7.6%）贡献 3,960 万元（30.0%）预计 GMV，是最被低估的复利渠道
- **Content**: 图表序列（渠道｜预算｜预计 GMV｜ROI）：企微私域与订阅复购 220｜3,960｜18.0；天猫搜索与会员日 540｜2,592｜4.8；抖音品牌自播与达人 920｜3,220｜3.5；小红书 KOC + 信息流 680｜2,176｜3.2；线下快闪与跨界联名 360｜900｜2.5；云南产区溯源纪录片 180｜360｜2.0。汇总：年度预算 2,900 万元；预计带来 GMV 13,208 万元（1.32 亿元）；综合 ROI 4.6；企微预算占比 7.6%、GMV 占比 30.0%；私域新客占比仅 12%，印证其“订阅锁客与老客裂变”任务
- **Visualization**: chart/horizontal_bar_chart · `channel-roi-rank`
- **Native-ready**: channel-roi-rank=yes
- **Data class**: source facts（简报六）；派生：合计、占比与综合 ROI 为按表内数据计算；综合 ROI=预计 GMV ÷ 年度预算，结果四舍五入
- **Motion suggestion**: 条形按 ROI 由高到低逐条伸展，18.0× 最短却最重磅的高亮条最后定焦

#### Slide 09 - 渠道全景表：六条渠道，六种任务
- **Audience move**: 从“知道预算数字” → 掌握每条渠道的预算、GMV、ROI、新客占比与核心任务的完整执行口径
- **Relationships**: record grid：6 条渠道 × 6 个字段（投放渠道、年度预算、预计 GMV、综合 ROI、新客占比、核心任务）；contrast：公域拉新、搜索收口、私域锁客、线下造势与纪录片背书分工；total：合计/加权行
- **Composition**: 顶部结论标题与一句编辑导语；主体为通栏原生 PowerPoint 表格（7 列含序号、8 行含表头与合计），像年报财务跨页，表头深谷绿、合计行陶土浅底；底部三枚并列编辑注记解释“拉新—收口—复利”分工
- **Title**: 六条渠道，各有明确任务
- **Core message**: 六大渠道合计年度预算 2,900 万元、预计带来 GMV 13,208 万元；小红书与抖音负责规模化种草拉新，天猫承接搜索与大促，企微私域负责订阅锁客与老客裂变，线下快闪与纪录片负责品牌造势与信任背书
- **Content**: 表头：序号｜投放渠道｜年度预算（万元）｜预计带来 GMV（万元）｜综合 ROI｜新客占比｜渠道核心任务。行：01 小红书 KOC + 信息流｜680｜2,176｜3.2｜78%｜心智种草与风味破圈；02 抖音品牌自播与达人｜920｜3,220｜3.5｜72%｜试饮装放量与夏季爆品；03 天猫搜索与会员日｜540｜2,592｜4.8｜45%｜搜索收口与大促礼盒；04 企微私域与订阅复购｜220｜3,960｜18.0｜12%｜订阅锁客与老客裂变；05 线下快闪与跨界联名｜360｜900｜2.5｜85%｜品牌调性与媒体声量；06 云南产区溯源纪录片｜180｜360｜2.0｜60%｜信任背书与内容资产；合计/加权｜2,900｜13,208｜4.6｜—｜公域拉新 × 私域复利。底部注记：① 小红书 + 抖音预算 1,600 万元（占 55.2%），是拉新双引擎；② 线下快闪新客占比 85% 最高，纪录片 60%，负责破圈与背书；③ 企微新客占比 12%，核心是把既有流量转为订阅与复购
- **Visualization**: table/record_table · `channel-matrix`
- **Native-ready**: channel-matrix=yes
- **Data class**: source facts（简报六）；派生：合计、加权 ROI 4.6、预算占比 55.2% 为按表内数据计算；合计行新客占比不可由表内数据加权，以“—”表示
- **Motion suggestion**: 表格整块淡入；表头与三枚注记依次显现，不做逐行动画

### Part 3: 口碑 · 节奏 · 坚持

#### Slide 10 - 口碑热词：消费者先记住风味，不是低价
- **Audience move**: 从“以为消费者只在意性价比” → 看到 42,000 条评论中高权重词首先指向花果香、不焦苦、微批次与即溶体验
- **Relationships**: weight：18 个热词按评论权重决定字号（100→35）；contrast：Top 8 热词均指向风味、口感与产品体验，而“性价比高”仅列第 14 位（权重 48）；membership：热词可归为风味与工艺、日常体验、包装与关系三组色彩语义
- **Composition**: 暖纸底；左侧 62% 为无边框“风味词场”——巨大宋体「花果香」领衔，其余词按权重错落排布，深谷绿/陶土/咖啡棕/鼠尾草绿区分语义，底部衬一抹极淡山脊线；右侧 30% 为纵向编辑解读栏与来源说明
- **Title**: 42,000 条评论里，风味排在低价前面
- **Core message**: 42,000 条真实评论的高权重热词集中在花果香（100）、不焦苦（96）、云南微批次（90）、3 秒即溶（86）与高颜值包装（82）；前 8 位全部与风味、口感或产品体验有关，“性价比高”仅列第 14 位，验证“高级日常”而非“廉价平替”的心智
- **Content**: 全部热词与权重——花果香 100、不焦苦 96、云南微批次 90、3 秒即溶 86、高颜值包装 82、冷萃顺滑 78、手冲口感 75、低酸友好 70、通勤必备 66、风味卡片 62、新鲜烘焙 60、订阅省心 56、桂花乌龙特调 52、性价比高 48、办公室分享 44、回购多次 42、挂耳滤纸稳 38、礼盒体面 35。解读：① 前 8 位全部指向风味、口感与产品体验，价格词“性价比高”仅列第 14 位；② “风味卡片 / 订阅省心 / 回购多次”说明仪式感与省心订阅正在成为记忆点；③ 数据口径：基于 42,000 条真实评论提取权重
- **Data class**: source facts（简报八）；派生：Top 8 与第 14 位排序为按原权重排列
- **Motion suggestion**: 「花果香」先落位，其余热词按权重分两批淡入；右侧结论最后出现

#### Slide 11 - 四季节奏：从唤醒通勤到锁定 8 万订户
- **Audience move**: 从“全年计划笼统” → 能按季度对齐上新、战役、渠道与目标节奏
- **Relationships**: order：Q1 唤醒季 → Q2 冰萃季 → Q3 产区季 → Q4 暖烘季的时间序列；link：每季“上新 / 战役 / 目标”与渠道网络对应；milestone：Q4 双十一会员订阅突破 8 万活跃订户
- **Composition**: 四条纵向季节栏由细发丝线分隔，顶部一条横贯版心的细线串起 Q1–Q4 大号宋体编号与季度名；每栏内部按“月份 / 上新 / 战役 / 目标”纵向节奏；Q2 的 300 位博主与 Q4 的 8 万订户用陶土数字强调，背景留极淡季度水印
- **Title**: 四季四场战役：从唤醒通勤，到锁定 8 万活跃订户
- **Core message**: 2026 以四季度战役逐季推进：Q1 用保山花魁挂耳唤醒通勤场景，Q2 用 3 款冷萃原液与 300 位生活方式博主攻占夏日办公桌，Q3 用产区纪录片、双城快闪与中秋礼盒建立产区心智，Q4 以深烘坚果可可系列冲刺双十一 8 万活跃订户
- **Content**: Q1 唤醒季（1–3 月）· 上线云南保山花魁微批次挂耳；启动“告别焦苦”通勤试饮计划。Q2 冰萃季（4–6 月）· 发布 3 款冷萃风味原液；联动 300 位生活方式博主攻占夏日办公桌。Q3 产区季（7–9 月）· 发布产区纪录片 + 上海/杭州双城限时快闪；推中秋联名咖啡月饼礼盒。Q4 暖烘季（10–12 月）· 深烘坚果可可系列上市；冲刺双十一会员订阅突破 8 万活跃订户
- **Data class**: source facts（简报七）
- **Motion suggestion**: 季节横线先延伸，Q1→Q4 依次上浮入场；Q4 的“8 万活跃订户”最后强调

#### Slide 12 - 收官：三条坚持，把风味做成可收藏的日常
- **Audience move**: 从“记住策略要点” → 把三条品牌坚持内化为 2026 的判断准则与审美承诺
- **Relationships**: parallel order：三条坚持并列构成收官行动准则；link：产品力（复购率 <25% 淘汰）→ 试饮钩子 + 订阅复利 → 克制高级的视觉表达；closing takeaway：把一次性流量沉淀为可预测的年度订阅收入，让每一盒咖啡都像一本可收藏的风味杂志
- **Composition**: 左侧 55% 深林绿整版承载大号宋体点题与 01/02/03 三条坚持，右侧 45% 为满高定格手冲摄影；左下压一行品牌落款与 2026 年份，右上角放淡色山脊线；不使用“Thank you”
- **Title**: 三条坚持，决定 2026 能走多远
- **Core message**: 产品力永远排在流量前面；用试饮装做钩子、用订阅制赚复利；坚持克制的高级视觉表达——三条坚持让「山谷烘焙」在 2026 把产区风味变成可收藏的日常
- **Content**: 01 产品力永远排在流量前面——坚持每季度淘汰复购率低于 25% 的长尾风味；02 用试饮装做钩子、用订阅制赚复利——把一次性流量沉淀为可预测的年度订阅收入；03 坚持克制的高级视觉表达——让每一盒咖啡都像一本可收藏的风味杂志。点题句「把山谷风味，做成值得收藏的日常。」落款「山谷烘焙 · VALLEY ROASTERS · 2026」
- **Closing impact**: 以“三条坚持 + 风味杂志级收官画面”回扣封面的 18–26 元精品带与 2.4 亿元目标，留下可被团队复述的行动准则与审美标准
- **Images**: p12_pour_closing.jpg 右侧满高摄影
- **Data class**: source facts（简报九）
- **Motion suggestion**: 三条坚持依次淡入；最后点题句落定，摄影保持稳定

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: 与 `svg_output/` 每页 SVG 同名，如 `P01_cover.svg` 对应 `notes/P01_cover.md`
- **Content**: 完整逐页演讲稿，由主 agent 基于简报与最终页面撰写；每页含开场钩子、核心信息、数据解释、过渡句；口播时长约 16–18 分钟（平均 75–100 秒/页），不虚构外部事实，派生数据注明计算口径
- **Total duration**: 约 17 分钟
- **Notes style**: 专业、温暖、有现场感的主讲人口吻；结论先行，数据之后给出行动含义
- **Presentation purpose**: 2026 年度新品发布策略会与全渠道执行手册，统一品牌定位、客群、产品、转化、渠道、口碑与节奏口径
