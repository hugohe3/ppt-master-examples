<!-- ppt-master-schema: design-spec/v1 -->
# 中国铁路 2024：数据与现场 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 中国铁路 2024：数据与现场 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | 来访的省交通运输部门代表团（处级与业务骨干），熟悉交通运输统计口径，关心全国铁路总量、结构分化、路网建设与本省可对标指标，但尚未系统通读《2024年铁道统计公报》 |
| Communication Intent | 先完整、准确地汇报 2024 年全国铁路的运输生产、固定资产投资、装备家底、路网结构、科技安全、节能减排与行业监管核心数据，再结合世界银行八国长期路网对照与纪实铁路现场摄影建立直观判断，最后以三条可核对的年度结论收束 |
| Desired Audience Outcome | 来访方能够准确复述 2024 年客运、货运、投资、路网与排放的核心数值及同比方向，清楚每一组数字出自公报哪一章节或世界银行口径，并能将全国铁路结构变化用于本省交通对标 |
| Core Message / Ask / Action | 2024 年全国铁路客运量跃升至 43.12 亿人（+11.9%）创历史新高，货运总量连涨六年（51.75 亿吨，+2.8%）而周转量小幅回落（-1.6%）且集装箱领涨，8,506 亿元投资托举营业里程扩至 16.2 万公里（高铁 4.8 万公里、电化率 76.2%），主要污染物六年大幅下降而单位能耗微升 1.3% |
| Delivery Context | 主要为有主讲人的会议室现场投影汇报（约 22 分钟）；次要为会后留档传阅、按页核对公报与世界银行出处的统计底稿 |
| Artifact Afterlife | 作为接待汇报留档与数据引用基准文件，供来访代表回本省后按页核对口径并引用 |
| Reading Mode | balanced |
| Content Strategy | 全部统计数值、同比幅度与统计口径严格忠实于所附《2024年铁道统计公报》与 World Bank IS.RRS.TOTL.KM 原始数据，零改动、零编造；按汇报逻辑重组为 14 页节奏，凡属编者汇总或推算项均在页面明示“整理”并在备注交代算式 |
| Design Style | 纪实摄影 × 国家铁路数据新闻（data-journalism × swiss-minimal × photo-editorial）：明亮纯白底高密度证据版面与电影级出血纪实铁路摄影页交替推进，直角建筑栅格与发丝规则线贯穿全卷，拒绝圆角卡片堆叠 |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — 工作流默认 true，且任务要求完整中文主讲人备注 |
| Custom Animations | enabled — 任务明确要求全谱系、物理安全的原生 PowerPoint 动画与 Morph 衔接 |
| Narration Audio | disabled — 未要求语音旁白，工作流默认 false |
| Created Date | 2026-12-10 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 左右 72px，上 56px，下 56px |
| Content Area | x 72–1208，y 56–664（页底来源与署名条占 y 664–704） |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: pyramid, briefing
- **Mode Behavior**: 开篇采用 pyramid 将全年核心结论前置至封面与第 2 页总览，主体按 briefing 等权推进客运、货运、周转与班列、装备、路网、国际对照、绿色减排与科技安全监管各板块，每页标题写成可复述的判断句，板块内先总量后结构，末页回到三条可核对判断收束。
- **Visual style**: custom
- **Visual Style References**: data-journalism, swiss-minimal, photo-editorial
- **Visual Style Behavior**: 由 data-journalism 统领白底数据页的多栏证据密度、精准图表、边注与页底来源条；由 swiss-minimal 确立严谨左对齐建筑栅格、0px 直角边界、2px 铁轨基准线与 1px 发丝分隔线，全程禁用圆角卡片堆叠与装饰性投影；由 photo-editorial 统领纪实摄影页，采用干净锋利的画幅切分或整幅出血影调底板（杜绝生硬白边羽化），文字落于压暗安静区，并严格保留 CC 摄影师与协议署名。白底高密度数据版面与深色纪实影像版面交替形成清晰呼吸节奏。
- **Theme**: 铁轨水平基准线与站牌刻度——每页顶部由一条 2px 铁道深蓝（#0B3A6F）水平基准线配复兴红（#C8102E）区段刻度贯穿版心，页码与章节标坐于基准线下方；数据页在基准线下展开瑞士统计栅格，纪实现场页以锋利构图或整幅压暗影调呼应这条铁轨秩序。
- **Tone**: 权威、克制、可核对、兼具铁路工程与旅途现场温度

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FFFFFF | 数据页纯白底面 |
| Secondary background | #F2F5F9 | 表格斑马行、统计汇总底带、边注底面 |
| Primary | #0B3A6F | 铁道深蓝：顶基准线、主标题、核心系列与表格表头 |
| Accent | #C8102E | 复兴红：2024 当年值、核心增量、领涨品类与高亮刻度 |
| Secondary accent | #1E6FB8 | 钢轨蓝：历史对照系列、次级指标与对照标注 |
| Body text | #1E2733 | 正文、表格正文与数据标签 |
| Secondary text | #5A6775 | 副标题说明、坐标轴刻度、注记、来源条与摄影署名 |
| Divider | #D8DEE6 | 表格横线、栏间发丝分隔线、页底来源分隔线 |
| Surface | #F8FAFC | 图表绘图区轻底与方法论弹窗底面 |
| Grid | #E6EBF1 | 图表横向/纵向辅助网格线 |
| Scrim | #0A1B2E | 纪实摄影页深海蓝压暗遮罩与底部署名条底色 |
| Positive | #2E7D32 | 同比上升与正向安全改善标注 |
| Negative | #C62828 | 同比下降与反向收缩标注 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 黑体公文与交通导视分量，笔画平直有力 | SimHei | Arial | sans-serif |
| Body | 屏幕高清晰度中性无衬线 | Microsoft YaHei | Arial | sans-serif |
| Display | 与标题同族厚重黑体，承担 44px 以上大字与数字锚点 | SimHei | Arial | sans-serif |
| KPI | 与标题同族厚重黑体，承担 44px 次级大数与指标卡锚点 | SimHei | Arial | sans-serif |
| Annotation | 与正文同族小号无衬线，承担图表刻度、边注与表格单元 | Microsoft YaHei | Arial | sans-serif |
| Footnote | 与正文同族精小字号，承担全卷来源条与 CC 摄影署名 | Microsoft YaHei | Arial | sans-serif |

- **Title stack**: SimHei, Arial, sans-serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif
- **Display stack**: SimHei, Arial, sans-serif
- **KPI stack**: SimHei, Arial, sans-serif
- **Annotation stack**: Microsoft YaHei, Arial, sans-serif
- **Footnote stack**: Microsoft YaHei, Arial, sans-serif
- **Role rationale**: Display 与 Title 共享 SimHei 铁道标识分量，用于封面主标题与全卷 44–56px 核心大数字；Body、Annotation 与 Footnote 采用 Microsoft YaHei 保障中文正文、统计表格与 14px 出处条的屏幕清晰度，避免中文落入等宽字体。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 22 |
| Title | 38 |
| Subtitle | 28 |
| Lead | 24 |
| Cover title | 68 |
| Display | 56 |
| KPI | 44 |
| Annotation | 18 |
| Footnote | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 自顶部 2px 铁道基准线与章节标开始，先读判断句主标题与副标题，再落到主证据（大数、校准原生图表或原生公报原表），右侧或下方接结构拆分与方法注记，最终归于页底来源条与摄影署名
- **Composition tendency**: 白底数据页按内容信息量采用非对称双栏（主图表+右侧读法栏）、上下全景工程带+结构指标条、三栏瑞士统计账本等不同构图，全程直角边界配发丝分隔；纪实摄影页以锋利建筑切分或整幅出血影调底板主导画幅
- **Cross-page continuity**: 顶部 2px 铁道深蓝基准线与复兴红区段刻度、章节标、页码与页底来源条全卷复现；封面复兴号摄影与 43.12 亿人指标在 P01→P02 之间以 Morph 推移衔接；51.75 亿吨货运总量在 P06→P07 之间以 Morph 衔接；末页压暗复兴号影调与封面首尾呼应
- **Spacing posture**: 随 page_rhythm 明显拉开张弛——anchor 页大字留白聚焦，dense 页贴近栅格展现高密度统计证据，breathing 现场页仅留一句核心判断与整幅影像
- **Spacing anchors**: 页边距 72px；块间距 28px；栏间距 40px；圆角半径 0px；正文行高 1.65em（≈36px）

## VI. Icon Usage Specification

- **Primary bundled library**: chunk-filled

| Icon Path | Suitable Scenarios |
| --- | --- |
| icons/chunk-filled/train.svg | 客运总量、复兴号动车组、列车装备 |
| icons/chunk-filled/users.svg | 旅客发送量、日均人次 |
| icons/chunk-filled/truck.svg | 货运总发送量、货运周转量 |
| icons/chunk-filled/box.svg | 集装箱运量、国际班列标箱 |
| icons/chunk-filled/fire.svg | 煤炭燃料品类 |
| icons/chunk-filled/factory.svg | 冶炼物资等工业品类 |
| icons/chunk-filled/droplet.svg | 石油品类 |
| icons/chunk-filled/seedling.svg | 粮食与化肥农药品类 |
| icons/chunk-filled/leaf.svg | 绿色低碳、能耗指标 |
| icons/chunk-filled/recycle.svg | 主要污染物持续减排 |
| icons/chunk-filled/bridge.svg | 桥梁与新线工程建设 |
| icons/chunk-filled/route.svg | 路网营业里程、高铁与复线电化 |
| icons/chunk-filled/coin.svg | 固定资产投资 |
| icons/chunk-filled/shield-check.svg | 运输安全底线 |
| icons/chunk-filled/badge-check.svg | 国家/行业技术标准 |
| icons/chunk-filled/trophy.svg | 国家科学技术奖与重大成果 |
| icons/chunk-filled/lightbulb.svg | 科技创新与新研发装备 |
| icons/chunk-filled/globe.svg | 世界银行国际对照与国际标准 |
| icons/chunk-filled/gauge-high.svg | 综合能耗强度与运输效率 |
| icons/chunk-filled/file.svg | 法规规章、行政许可与执法文书 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P03 | chart | column_chart | 2019–2024 全国铁路旅客发送量六年走势与疫情前高点对比 |
| P04 | table | hierarchical_table | 公报原表：2024 年全国铁路旅客发送量与旅客周转量分项及同比 |
| P06 | chart | column_chart | 2019–2024 全国铁路货运总发送量连续六年上行轨迹 |
| P07 | chart | horizontal_bar_chart | 2024 年六大重点货运品类运量量级排序与同比涨跌 |
| P08 | chart | area_chart | 2019–2024 全国铁路总换算周转量六年总量变化 |
| P09 | table | record_table | 2024 年全国铁路机车、客车、货车三大装备拥有量与内部构成 |
| P11 | chart | line_chart | 2000–2021 八国铁路营业里程长期演进（World Bank route-km 口径） |
| P12 | chart | line_chart | 2019–2024 国家铁路化学需氧量（COD）与二氧化硫（SO₂）排放六年下降轨迹 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| fuxing_train.jpg | 1920x1280 | 1.50 | 封面右侧建筑切分主视觉与总览页左侧续接立幅 | Photography | 封面右侧整高锋利直角建筑切分展示复兴号车头与钢轨（零白边羽化），总览页向左收为窄立幅构成跨页 Morph 推移 | adaptive | user | Existing | CR400AF-2007 复兴号动车组（N509FZ，CC BY-SA 4.0，Wikimedia Commons）；右侧偏焦车头，左侧留干净排版区 | — | — |
| beijing_south_station.jpg | 1920x1200 | 1.60 | 客运结构页顶部站台建筑横条实景 | Photography | 沿站台透视线横切为宽幅建筑条带置于公报原表上方，将统计表与真实发车现场建立空间呼应 | adaptive | user | Existing | 北京南站站台（颐园新居，CC BY-SA 4.0，Wikimedia Commons） | — | — |
| shanghai_hongqiao.jpg | 1920x1279 | 1.50 | 上海虹桥站候车大厅原片（仅作衍生源） | Source | 仅用于衍生影调底板 shanghai_hongqiao_plate.jpg，不直接上页 | adaptive | user | Existing | 上海虹桥站候车大厅（Patrick Nagel，CC BY-SA 3.0，Wikimedia Commons） | — | — |
| shanghai_hongqiao_plate.jpg | 1280x853 | 1.50 | 现场呼吸页整幅出血纪实底图 | Derived photography | 整幅出血铺满画布，保留上方高耸拱顶透视，底部压暗深蓝渐层承接日均 1,180 万人次一句核心陈述与边缘署名 | adaptive | user | Existing | Derived from shanghai_hongqiao.jpg; treatment=brightness 0.72 + contrast 1.10 + desaturate 0.22 + fit 1280x900; 上海虹桥站候车大厅（Patrick Nagel，CC BY-SA 3.0，Wikimedia Commons） | — | — |
| fuxing_interior.jpg | 1920x1280 | 1.50 | 运输装备页右侧车厢内景建筑立幅 | Photography | 右侧整高锋利直角竖切，与左侧装备记录表齐顶平齐，左侧呈现家底数字、右侧呈现动车组服务空间 | adaptive | user | Existing | CR400AF-AE-2399 商务座车厢内景（N509FZ，CC BY-SA 4.0，Wikimedia Commons） | — | — |
| danyang_kunshan_bridge.jpg | 1920x1079 | 1.78 | 丹昆特大桥工程原片（仅作衍生源） | Source | 仅用于衍生全景工程横带 danyang_kunshan_bridge_plate.jpg，不直接上页 | adaptive | user | Existing | 丹昆特大桥无锡段（MNXANL，CC BY-SA 4.0，Wikimedia Commons） | — | — |
| danyang_kunshan_bridge_plate.jpg | 1280x719 | 1.78 | 路网与建设页上半幅工程全景横带 | Derived photography | 桥体水平线贯通页面上半宽幅带，以工程实景托住下方 16.2 万公里营业里程与 8,506 亿元固定资产投资结构条 | adaptive | user | Existing | Derived from danyang_kunshan_bridge.jpg; treatment=contrast 1.08 + desaturate 0.14 + fit 1280x720; 丹昆特大桥无锡段（MNXANL，CC BY-SA 4.0，Wikimedia Commons） | — | — |
| qinghai_tibet_railway.jpg | 1920x1440 | 1.33 | 绿色低碳页右下角铁路线路实景框 | Photography | 直角纪实框嵌于右栏下方，与左侧污染物六年下降折线末端形成空间落点与情绪缓冲 | adaptive | user | Existing | 青藏铁路车厢（Hiroki Ogawa，CC BY 3.0，Wikimedia Commons） | — | — |
| fuxing_train_closing.jpg | 1280x853 | 1.50 | 结论页深海蓝影调收束底图 | Derived photography | 整幅压暗低饱和铺底，保留右侧复兴号剪影呼应封面，左侧与中部以纯净白字与复兴红数字呈现三条年度判断 | adaptive | user | Existing | Derived from fuxing_train.jpg; treatment=brightness 0.46 + contrast 1.12 + desaturate 0.72 + fit 1280x900; 衍生自 CR400AF-2007 复兴号动车组（N509FZ，CC BY-SA 4.0，Wikimedia Commons） | — | — |

## IX. Content Outline

### Part 1: 开场与全年总览

#### Slide 01 - 封面：中国铁路 2024 · 数据与现场

- **Audience move**: 从“待听一份常规年度统计通报”转向“先记住 43.12 亿人这一创历史新高的客运里程碑，并在复兴号现场感中进入汇报”
- **Relationships**: 汇报主标题、2024 年客运创纪录数值（43.12 亿人，+11.9%）与右侧复兴号 CR400AF-2007 纪实摄影之间是 link（实景承载统计规模）
- **Composition**: 博物馆级瑞士出版分栏——左 43% 纯白编辑列承载铁轨基准线、主标题、汇报对象与 43.12 亿人核心大数；右 57% 锋利直角全高出血展示复兴号车头与钢轨（零白边羽化），右下深色细条贴 CC 摄影署名
- **Cover impact**: binding hook —— 以“43.12 亿人（+11.9%）创历史新高”这一最强年度实绩与锋利构图的复兴号真车实景并置开篇；composition 为 Reference
- **Title**: 中国铁路 2024：数据与现场
- **Core message**: 2024 年全国铁路旅客发送量完成 43.12 亿人，比上年增长 11.9%，创历史新高
- **Content**: 主标题《中国铁路 2024：数据与现场》· 副标题《2024年铁道统计公报》数据解读 · 汇报对象：省交通运输部门 · 核心钩子 43.12 亿人（比上年增长 11.9%，增加 4.58 亿人）· 数据来源：国家铁路局《2024年铁道统计公报》· 摄影署名：复兴号动车组 CR400AF-2007 · 摄影：N509FZ · CC BY-SA 4.0 · Wikimedia Commons
- **Images**: fuxing_train.jpg 右侧锋利直角全高构图
- **Motion suggestion**: 顶铁道基准线、复兴号照片与 43.12 亿人大数均为下一页 Morph 延续对象；主副标题与核心钩子按序稳步入场
- **Fact IDs**: B1

#### Slide 02 - 全年总览：四个数字锚定 2024 年基本面（整理）

- **Audience move**: 从记住单一客运高点，拓展到同时建立客运、货运、投资与新线四个全国铁路年度总量坐标
- **Relationships**: 旅客发送量、货运总发送量、固定资产投资、投产新线之间是 membership（同属 2024 年全国铁路四大年度总量）；投产新线 3,113 公里与其中高速铁路 2,457 公里之间是 parent
- **Composition**: 左侧 22% 承接封面复兴号照片收窄为竖直纪实边栏，右侧 78% 以无圆角 2×2 瑞士细线账本并列四项核心总量，底部单行路网总基座提示（16.2 万公里 / 高铁 4.8 万公里）与“整理”口径注记
- **Title**: 四个数字看懂 2024 年全国铁路基本面
- **Core message**: 客运跃升创高、货运稳中有升、8,506 亿元投资与 3,113 公里新线保持高位，构成 2024 年四大基本面
- **Content**: 旅客发送量 43.12 亿人（+11.9%，比上年增加 4.58 亿人）· 货运总发送量 51.75 亿吨（+2.8%，比上年增加 1.39 亿吨）· 固定资产投资 8,506 亿元（公报未列同比口径）· 投产新线 3,113 公里（其中高速铁路 2,457 公里）· 路网基座：营业里程 16.2 万公里、高铁 4.8 万公里 · 口径注记（整理）：四项核心总量由编者摘自公报一、二部分正文，原值零改动
- **Images**: fuxing_train.jpg 左侧建筑竖幅（与 P01 同一文件不同裁切）
- **Motion suggestion**: 承接 P01 通过 Morph 将顶部基准线、复兴号照片与 43.12 亿人推移至本页位点；其余三项总量指标按客运→货运→投资→新线顺序展开
- **Fact IDs**: B1, B4, B10, B11

### Part 2: 客运与现场

#### Slide 03 - 客运趋势：43.12 亿人越过 2019 年高点

- **Audience move**: 从单年 +11.9% 增速，看清 2024 年客运量在 2019–2024 六年周期曲线中所处的历史新高坐标
- **Relationships**: 2019–2024 六个年度旅客发送量之间是 order（时间序列）；2024 年（431,240 万人）与 2019 年（366,002 万人）及 2022 年谷底（167,296 万人）之间是 contrast
- **Composition**: 左侧 68% 展开六年校准柱形图（2024 复兴红凸显，附 2019 基准虚线），右侧 28% 细线边注栏呈现三项核心读法（谷底、较疫情前增量、旅客周转量同步新高），标题下方设干净高铁行进进度指示轨道
- **Title**: 43.12 亿人：客运量已明显越过 2019 年高点
- **Core message**: 2024 年旅客发送量 431,240 万人，较 2019 年高出 65,238 万人，旅客周转量同步达 15,799.10 亿人公里六年峰值
- **Content**: 柱形图（万人，公报第 2 页图）：2019 年 366,002 / 2020 年 220,350 / 2021 年 261,171 / 2022 年 167,296 / 2023 年 385,450 / 2024 年 431,240 · 读法一：2022 年 167,296 万人为六年谷底 · 读法二（整理）：2024 年比 2019 年多出 65,238 万人（两项公报原值相减）· 读法三：旅客周转量同步升至 15,799.10 亿人公里（+7.3%，2019 年为 14,706.64 亿人公里，公报第 2 页图）
- **Visualization**: pax-sent-6y（柱形图，2019–2024 全国铁路旅客发送量）；Native-ready: pax-sent-6y=yes
- **Motion suggestion**: 柱形图先整体呈现，高铁行进指示标沿上方空白轨道向右滑行到位，右侧三条读法按时间对照顺序逐条揭示
- **Fact IDs**: C1, C2, B1

#### Slide 04 - 客运结构：国家铁路承担 40.85 亿人与 99.86% 周转量

- **Audience move**: 从全国总量深入到运营主体结构，识别国家铁路的主体担当与其他铁路低基数高增长的统计含义
- **Relationships**: 旅客发送量与旅客周转量之间是 membership（公报同表两组指标）；各组内合计、国家铁路、其他铁路之间是 parent；其他铁路 85.9% 增速与其 0.14% 周转量占比之间是 contrast
- **Composition**: 上部全宽北京南站站台纪实横条，下部左侧 68% 还原公报第 2 页层次原表，右侧 28% 为结构比重读法与可点击展开的“基数口径注记”交互面板
- **Title**: 国家铁路承担 40.85 亿人与 99.86% 旅客周转量
- **Core message**: 国家铁路是全国客运与中长途周转的绝对主力，其他铁路增速亮眼但周转量占比仅 0.14%
- **Content**: 原表（公报第 2 页《全国铁路旅客运输量》，指标 / 单位 / 2024年 / 比上年±%）：旅客发送量 万人 431,240 +11.9%；国家铁路 万人 408,516 +10.9%；其他铁路 万人 22,724 +34.0%；旅客周转量 亿人公里 15,799.10 +7.3%；国家铁路 亿人公里 15,776.35 +7.2%；其他铁路 亿人公里 22.74 +85.9% · 右侧读法（整理）：国家铁路占发送量 94.7%、占周转量 99.86% · 交互注记（整理）：其他铁路周转量仅 22.74 亿人公里（占比 0.14%），85.9% 增速源于极小基数，对标省域口径时不宜直接横向拉齐 · 摄影署名：北京南站站台 · 摄影：颐园新居 · CC BY-SA 4.0 · Wikimedia Commons
- **Visualization**: pax-volume-table（公报层次原表，发送量与周转量分组）；Native-ready: pax-volume-table=yes
- **Images**: beijing_south_station.jpg 顶部宽幅站台横条
- **Motion suggestion**: 顶部站台横条与公报原表先行呈现，结构比例摘要随后进场；点击右侧“查看基数口径注记”控件时触发展开低基数解释面板
- **Fact IDs**: B1, B2, B3

#### Slide 05 - 现场：43.12 亿人次落进每一座候车大厅

- **Audience move**: 暂离高密度数据栅格，通过上海虹桥站候车大厅实景与日均 1,180 万人次尺度，建立对庞大客运量的物理实感
- **Relationships**: 候车大厅整幅纪实影像与前两页客运总量之间是 link（现场承载宏观数字）
- **Composition**: 整幅出血影调底板铺满 1280×720 画布，保留高耸通透的穹顶与候车人流结构，底部深海蓝压暗安静区只置大号日均测算数字、一句判断与规范 CC 摄影署名
- **Title**: 43.12 亿人次，落在每一座候车大厅
- **Core message**: 按 2024 年 366 天折算，平均每天约 1,180 万人次通过全国铁路出发与抵达
- **Content**: 视觉主角：上海虹桥站候车大厅整幅出血纪实影像 · 核心尺度：日均约 1,180 万人次（整理：431,240 万人 ÷ 2024 闰年 366 天测算，公报未直接单列）· 摄影署名：上海虹桥站候车大厅 · 摄影：Patrick Nagel · CC BY-SA 3.0 · Wikimedia Commons
- **Images**: shanghai_hongqiao_plate.jpg 整幅出血
- **Motion suggestion**: 承接上一页以向左推移转场切入现场大厅；影像底板静止，压暗带与日均 1,180 万人次一句判断轻柔显现
- **Fact IDs**: B1

### Part 3: 货运、品类与国际通道

#### Slide 06 - 货运走势：51.75 亿吨连涨六年，周转量小幅回落

- **Audience move**: 从客运切入货运，一眼看清“总发送量连续六年上行，而总周转量小幅下降”的核心剪刀差
- **Relationships**: 2019–2024 六年货运总发送量之间是 order；总发送量（+2.8%）与总周转量（-1.6%）之间是 contrast（量升周转落，隐含平均运距缩短）
- **Composition**: 左侧 64% 展开六年货运总发送量校准柱形图，右侧 32% 以水平细线上下分区：上方呈现 51.75 亿吨大数及国铁/其他铁路拆解（下页 Morph 起点），下方呈现 35,861.90 亿吨公里周转量回落对照
- **Title**: 51.75 亿吨连涨六年，货运周转量回落 1.6%
- **Core message**: 2024 年货运总发送量达 517,477 万吨（+2.8%）连续六年走高，而货运总周转量降至 35,861.90 亿吨公里（-1.6%）
- **Content**: 柱形图（万吨，公报第 3 页图）：2019 年 441,213 / 2020 年 455,236 / 2021 年 477,372 / 2022 年 498,424 / 2023 年 503,535 / 2024 年 517,477 · 总发送量：51.75 亿吨（+2.8%，+1.39 亿吨；国家铁路 39.85 亿吨 +1.9% / 其他铁路 11.89 亿吨 +5.8%）· 货运总周转量：35,861.90 亿吨公里（-1.6%，比 2023 年 36,460.39 减少 598.49 亿吨公里；国家铁路 32,580.63 -0.2% / 其他铁路 3,281.26 -14.1%）
- **Visualization**: freight-sent-6y（柱形图，2019–2024 货运总发送量）；Native-ready: freight-sent-6y=yes
- **Motion suggestion**: 51.75 亿吨总量锚点将在下一页推移至页首作为品类拆解引子（Morph 候选）；本页先出六年柱图，再先后呈现发送量分项与周转量反向对照
- **Fact IDs**: C3, C4, B4, B5

#### Slide 07 - 货运品类：煤炭仍是压舱石，集装箱 +15.5% 领涨

- **Audience move**: 将 51.75 亿吨总量拆解为六大重点品类，看清谁托底、谁领涨、谁收缩
- **Relationships**: 六大重点品类之间是 membership（同属公报第 4 页主要品类运量）；每品类运量与其同比之间是 link；集装箱（+15.5%）与粮食（-17.6%）之间是 contrast
- **Composition**: 页首左侧保留上页 Morph 推移而来的 51.75 亿吨总量引子，右侧接六大品类合计 48.52 亿吨整理注记；主体为全宽校准水平条形图（按运量降序，煤炭铁道深蓝、集装箱复兴红凸显），左侧对齐块状实心品类图标，右端直标运量与同比
- **Title**: 煤炭仍占半壁以上，集装箱 +15.5% 增速领跑
- **Core message**: 煤炭 28.24 亿吨稳居压舱石，集装箱 9.14 亿吨以 +15.5% 领涨，粮食 0.56 亿吨以 -17.6% 领跌
- **Content**: 总量引子：51.75 亿吨（六大品类合计 48.52 亿吨，占比 93.8%，整理）· 水平条形图（万吨，2024 年 / 比上年，公报第 4 页表）：煤 282,365（+1.5%）· 集装箱 91,371（+15.5%）· 冶炼物资 87,726（-3.6%）· 石油 13,322（+2.1%）· 粮食 5,640（-17.6%）· 化肥及农药 4,765（-5.2%）· 结构分化亮点：集装箱净拉动高附加值多式联运，大宗粮食与化肥运量承压回落
- **Visualization**: freight-category-2024（水平条形图，六大重点品类运量与同比）；Native-ready: freight-category-2024=yes
- **Motion suggestion**: 承接 P06 通过 Morph 将顶基准线与 51.75 亿吨锚点平移至页首；水平条形图与领涨/领跌结构结论随后分步显现，并对集装箱 +15.5% 亮点做强调
- **Fact IDs**: B4, B6

#### Slide 08 - 综合周转与国际通道：51,661 亿吨公里与双班列扩张

- **Audience move**: 将客货折算为统一的总换算周转量，并同步掌握中欧班列与西部陆海新通道两条跨境/跨区域动脉的年度增量
- **Relationships**: 2019–2024 六年总换算周转量之间是 order；全国合计与国家铁路/其他铁路之间是 parent；中欧班列与西部陆海新通道班列之间是 membership（同属重点国际/陆海通道）
- **Composition**: 上半幅 56% 展开六年总换算周转量校准面积图并附国铁/其他铁路分化注记；下半幅由一条水平细线与中轴竖线划分为双通道数字账本（左中欧班列、右西部陆海新通道），右侧留干净通道行进进度标
- **Title**: 总换算周转量升至 51,661 亿吨公里，国际班列双线提速
- **Core message**: 2024 年总换算周转量增长 0.9%，中欧班列开行 1.9 万列（+10%）、西部陆海新通道发送 96 万标箱（+11%）保持两位数增长
- **Content**: 面积图（亿吨公里，公报第 5 页图）：2019 年 44,924.00 / 2020 年 38,780.65 / 2021 年 42,805.81 / 2022 年 42,523.22 / 2023 年 51,189.74 / 2024 年 51,661.00（+0.9%，增加 471.25 亿吨公里；国家铁路 48,356.99 +2.1% / 其他铁路 3,304.01 -13.8%）· 中欧班列：开行 1.9 万列（+10%），发送货物 207 万标箱（+9%）· 西部陆海新通道班列：发送货物 96 万标箱（+11%）
- **Visualization**: converted-turnover-6y（面积图，2019–2024 总换算周转量）；Native-ready: converted-turnover-6y=yes
- **Motion suggestion**: 面积图先展开，底部中欧班列与西部陆海新通道两个双通道数字单元依次入场，班列进度标沿轨道水平推进到位
- **Fact IDs**: C5, B7, B8

### Part 4: 装备、路网与国际对照

#### Slide 09 - 运输装备：101.9 万辆货车与 4,806 标准组动车组

- **Audience move**: 从运输产出切换到背后的车辆家底，把握机车电气化占比与动车组规模
- **Relationships**: 机车、客车、货车之间是 membership；内燃/电力机车与机车总量之间、动车组与客车总量之间是 parent；左侧装备统计表与右侧复兴号车厢内景之间是 link
- **Composition**: 非对称出版对开——左 62% 上置原生装备记录表，下置机车电力化（65.3% 整理）与动车组占客车比重（47.5% 整理）细线比例条；右 34% 整高锋利直角竖幅嵌复兴号商务座内景与底部 CC 署名
- **Title**: 电力机车占机车 65%，动车组达 4,806 标准组
- **Core message**: 全国铁路拥有货车 101.9 万辆、客车 8.1 万辆与机车 2.25 万台，其中电力机车占约 65%、动车组达 38,448 辆
- **Content**: 装备表（公报三、运输装备，类别 / 2024年拥有量 / 内部构成）：机车 2.25 万台（内燃机车 0.78 万台、电力机车 1.47 万台）；客车 8.1 万辆（其中动车组 4,806 标准组、38,448 辆）；货车 101.9 万辆（公报未列分项）· 结构计算（整理）：电力机车 1.47÷2.25 ≈ 65.3%，动车组辆数占客车 38,448÷81,000 ≈ 47.5% · 摄影署名：CR400AF-AE-2399 商务座车厢内景 · 摄影：N509FZ · CC BY-SA 4.0 · Wikimedia Commons
- **Visualization**: equipment-table（记录表，三类运输装备拥有量与构成）；Native-ready: equipment-table=yes
- **Images**: fuxing_interior.jpg 右侧整高直角竖幅
- **Motion suggestion**: 装备记录表与右侧复兴号车厢实景协同登场，下方电力机车与动车组结构比例条随后展开并强调
- **Fact IDs**: B12

#### Slide 10 - 路网与建设：8,506 亿元投资托举 16.2 万公里版图

- **Audience move**: 将年度投资、投产新线与全国路网存量结构合并审视，直观理解我国高铁比重、复线电化质量与西部布局
- **Relationships**: 高速铁路（4.8 万公里）及西部地区里程（6.6 万公里）与全国营业里程（16.2 万公里）之间是 parent；复线率（60.8%）、电化率（76.2%）与路网密度之间是 membership；固定资产投资与投产新线之间是 link
- **Composition**: 上半幅跨通栏呈现丹昆特大桥工程全景横带（锋利水平裁切），下半幅左栏大数锚定 16.2 万公里与 8,506 亿元年度建设投入，右栏四项路网质量与区域指标以极简细线进度刻度整齐排布
- **Title**: 16.2 万公里营业里程，高铁占 4.8 万公里、电化率 76.2%
- **Core message**: 2024 年 8,506 亿元投资支撑投产新线 3,113 公里（高铁 2,457 公里），推动营业里程扩至 16.2 万公里、西部达 6.6 万公里
- **Content**: 年度建设：固定资产投资 8,506 亿元 · 投产新线 3,113 公里（其中高速铁路 2,457 公里）· 路网总量：全国铁路营业里程 16.2 万公里 · 高速铁路营业里程 4.8 万公里（占比 29.6%，整理）· 路网质量与区域：电化率 76.2% · 复线率 60.8% · 西部地区营业里程 6.6 万公里（占比 40.7%，整理）· 全国路网密度 168.5 公里/万平方公里 · 摄影署名：丹昆特大桥（无锡段）· 摄影：MNXANL · CC BY-SA 4.0 · Wikimedia Commons
- **Images**: danyang_kunshan_bridge_plate.jpg 上半幅工程全景横带
- **Motion suggestion**: 承接 P09 以向左推入转场拉开跨海/跨陆工程全景；下方营业里程大数先出，右侧四项质量与区域刻度依次展开
- **Fact IDs**: B10, B11

#### Slide 11 - 国际对照：2000–2021 八国路网演进（世界银行口径·整理）

- **Audience move**: 把中国铁路放到二十余年国际坐标系中审视，同时严格掌握世界银行 route-km 口径与国家铁路局公报口径的统计边界
- **Relationships**: 中国与美、俄、印、德、法、西、日七国长期轨迹之间是 contrast；世界银行 route-km 口径（109,767 公里）与公报营业里程口径（16.2 万公里）之间是 contrast（不可直接相减）
- **Composition**: 主体 74% 展开 2000–2021 多国校准折线图（中国以复兴红 3.5px 粗线凸显，末端直标国名与 2021 终值），右侧 22% 留白区承载关键增长读法与可点击展开的“口径差异对照说明”交互控件
- **Title**: 2000 年以来，主要大国中唯独中国路网持续显著抬升
- **Core message**: 按世界银行 IS.RRS.TOTL.KM 口径，2000–2021 年中国铁路从 58,656 公里增至 109,767 公里（+87.1%），同期美国回落、欧俄基本走平
- **Content**: 折线图（公里，2000–2021，World Bank IS.RRS.TOTL.KM）：中国 58,656→109,767（+87.1%，整理）· 美国 194,077→148,553 · 俄罗斯 86,075→85,544 · 印度 62,759→68,103 · 德国 36,642→33,401 · 法国 29,330→27,716 · 西班牙 13,868→15,963 · 日本仅 2010（20,140.3）、2011（20,087.4）两年有值，其余年份缺测 · 交互口径说明（整理）：① 2022–2024 年八国均无取值；② route-km 统计范围不同于公报“营业里程”，109,767 公里与 16.2 万公里不可直接相减
- **Visualization**: intl-route-km（多系列折线图，2000–2021 八国铁路 route-km 演进）；Native-ready: intl-route-km=yes
- **Motion suggestion**: 多国对比折线图先出，中国持续抬升的增长标注随后强调；点击右侧“查看口径差异说明”控件时展开世界银行与公报统计边界卡片
- **Fact IDs**: W1, B11

### Part 5: 绿色低碳、治理与结论

#### Slide 12 - 绿色低碳：二氧化硫六年降幅超九成，单位能耗微升 1.3%

- **Audience move**: 用两组方向相反的可核对曲线与数字，客观把握铁路绿色转型的显著减排成效与单位能耗边际变化
- **Relationships**: 化学需氧量（COD）与二氧化硫（SO₂）两条排放曲线之间是 membership；污染物持续大幅下降与单位能耗微升（+1.3%）之间是 contrast；国家铁路能源消耗总量与单位能耗之间是 parent
- **Composition**: 左侧 62% 展开 2019–2024 COD 与 SO₂ 双系列校准折线图；右侧 34% 上部以细线分区列出能耗总量与单位能耗强度两组逆向对照数字，下部嵌入青藏铁路纪实框与 CC 署名
- **Title**: 二氧化硫六年降至 456 吨，单位综合能耗微升 1.3%
- **Core message**: 国家铁路二氧化硫排放较 2019 年骤降 91.4% 至 456 吨，化学需氧量降至 1,337 吨；综合能耗 1,801.2 万吨标准煤（+2.8%），单位能耗 3.86（+1.3%）
- **Content**: 双系列折线图（吨，公报第 8 页图）：化学需氧量 COD 2019–2024 为 1,732 / 1,623 / 1,606 / 1,427 / 1,466 / 1,337（2024 同比减少 130 吨）；二氧化硫 SO₂ 2019–2024 为 5,286 / 3,418 / 2,340 / 1,315 / 652 / 456（2024 同比减少 196 吨，较 2019 年下降 91.4% 整理）· 综合能耗：国家铁路能源消耗折算标准煤 1,801.2 万吨（+2.8%，+48.5 万吨）· 单位运输工作量综合能耗：3.86 吨标准煤/百万换算吨公里（+1.3%，+0.05；主营综合能耗 3.85，+1.6%，公报第 7–8 页）· 摄影署名：青藏铁路车厢 · 摄影：Hiroki Ogawa · CC BY 3.0 · Wikimedia Commons
- **Visualization**: emission-6y（双系列折线图，2019–2024 COD 与 SO₂ 排放量）；Native-ready: emission-6y=yes
- **Images**: qinghai_tibet_railway.jpg 右下直角实景框
- **Motion suggestion**: 左侧六年双排放折线图先出，右侧逆向能耗强度对照指标随后强调，右下青藏铁路实景框最后稳步落位
- **Fact IDs**: C6, C7, B15, B16

#### Slide 13 - 科技、安全与行业治理：硬实力与监管底线并行

- **Audience move**: 完整收拢公报的科技标准、运输安全与法规监管三板块，看清“技术领先、安全守底、准入与执法并行”的年度治理全貌
- **Relationships**: 科技创新、运输安全、行业监管三大板块之间是 membership（同属铁路高质量发展的制度与能力底座）；行政许可准入与行政处罚/督办之间是 contrast
- **Composition**: 严谨的三栏瑞士统计账本，由两条全高 1px 竖直发丝线分割（无圆角框）：左栏标准与科创（20 国标 / 95 行标 / 7 国际标 / 复兴号特等奖 / 335 成果库），中栏运输安全底线（0 特重大 / 2 较大 / 死亡率 -18.0% 大数锚定），右栏法规准入与执法处罚（622 许可 / 198 处罚 / 预警通报约谈督办）
- **Title**: 20 项国标与复兴号特等奖，0 特重大事故、622 件许可
- **Core message**: 铁路标准与科创高产、全年杜绝特重大事故且事故死亡人数下降 18.0%，监管侧同步保持 622 件准入许可与 198 起行政处罚力度
- **Content**: 科技创新与标准：国家标准 20 项、行业标准 95 项、主持制定国际标准 7 项（ISO/UIC/IEEE）、国家与行业计量规程各 4 项、外文译本 26 项（21+5）· 6 项获 2023 年度国家科技奖（“复兴号高速列车”获特等奖）· 重大科创成果库入库 335 项 · 新研发 BH10 冷藏车、FXD2BA / FXD1BA 电力机车 3 型装备并建中国标准新能源机车平台 · 运输安全：未发生特别重大、重大事故；较大事故 2 件（同比持平）；交通事故死亡人数比上年下降 18.0% · 行业监管（整理按制度/准入/惩戒三分）：1 部规章与 7 件规范性文件 · 行政许可 622 件（运输企业 81 家+4、基础设备 116 家+2、机车车辆 124 家+1、无线电 336 家+80、驾驶人员 220,308 人+10,933）· 行政处罚 198 起（决定 383 个）、预警 262 次、通报 333 次、约谈 68 次、挂牌督办 24 次
- **Motion suggestion**: 科技与标准左栏先出，安全底线中栏次之并对“-18.0%”做正向稳健强调，法规准入与处罚右栏最后展开
- **Fact IDs**: B9, B13, B14, B17

#### Slide 14 - 结论：带走三条可核对的年度判断（整理）

- **Audience move**: 将 13 页密集数据与现场实景压缩为三条清晰、可复述、回省即可直接引用的年度核心结论
- **Relationships**: 三条结论之间是 order（沿客运→货运→路网与绿色的汇报主轴）；每条结论与其右侧支撑数据群之间是 link
- **Composition**: 整幅深海蓝影调压暗的复兴号收束底图（呼应 P01 封面），上方纯白标题配复兴红刻度线，主体以 3 行水平细线通栏展开“01 / 02 / 03”三条判断及右侧对齐的核心数据锚点，底部保留完整双源出处与衍生底图署名
- **Closing impact**: binding takeaway —— 明确落脚于客运创高、货运结构分化、路网扩张与减排并行三条可核对判断，无空泛致谢页；composition 为 Reference
- **Title**: 2024 中国铁路：带走三条可核对判断
- **Core message**: 客运跃上 43.12 亿人新高，货运量升周转落且集装箱领涨，16.2 万公里路网持续扩张并与污染物深度减排并行
- **Content**: 01 客运创历史新高 —— 43.12 亿人（+11.9%）较 2019 年高出 6.52 亿人；国家铁路承担 94.7% 发送量与 99.86% 周转量 · 02 货运总量连涨与结构分化 —— 51.75 亿吨（+2.8%）连涨六年但周转量回落 1.6%；煤炭 28.24 亿吨压舱，集装箱 +15.5% 领涨、粮食 -17.6% 领跌 · 03 路网扩张与减排并行 —— 8,506 亿元投资、新线 3,113 公里推升营业里程至 16.2 万公里（高铁 4.8 万公里、电化率 76.2%）；SO₂ 降至 456 吨，但单位能耗 +1.3% 值得持续跟踪 · 口径注记（整理）：三条判断由编者据全卷公报原值归纳 · 数据来源：国家铁路局《2024年铁道统计公报》；国际对照：World Bank IS.RRS.TOTL.KM · 底图署名：衍生自 CR400AF-2007 复兴号动车组 · 摄影：N509FZ · CC BY-SA 4.0 · Wikimedia Commons
- **Images**: fuxing_train_closing.jpg 整幅深海蓝压暗收束底图
- **Motion suggestion**: 三条年度判断按 01→02→03 依次稳步入场，每条判断定格后前一条轻微降暗聚焦当前条目，末条落定后以克制高亮收尾
- **Fact IDs**: B1, C1, B4, B5, B6, B10, B11, B15, B16

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 每页撰写面向省交通运输部门来访代表的正式可照读中文讲稿：先点明本页要带走的核心判断，再准确口播关键数据并交代公报对应章节页码或世界银行表口径，凡页面标示“整理”的汇总或差值必须口头复述算式与依据，最后自然过渡到下一页；严禁引入附件以外的任何外部事实，严禁将 CC 摄影署名写入演讲备注。
- **Total duration**: 约 22 分钟（14 页，平均每页 90–100 秒）
- **Notes style**: 正式、沉稳、可照读，面向政府交通主管部门接待与数据对标汇报
- **Presentation purpose**: 先完整、准确地汇报 2024 年全国铁路的运输生产、固定资产投资、装备家底、路网结构、科技安全、节能减排与行业监管核心数据，再结合世界银行八国长期路网对照与纪实铁路现场摄影建立直观判断，最后以三条可核对的年度结论收束
