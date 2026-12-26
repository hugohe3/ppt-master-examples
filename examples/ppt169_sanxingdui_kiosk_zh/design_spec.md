<!-- ppt-master-schema: design-spec/v1 -->
# 三星堆博物馆自助导览 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 75_opt_sanxingdui_kiosk |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 16 |
| Primary Language | zh-CN |
| Target Audience | 三星堆博物馆新馆展厅观众（自助导览终端交互浏览者） |
| Communication Intent | 构建权威、清晰、可自由跳转的博物馆展厅交互自助导览，呈现三星堆新馆三大展区、百年考古历程、八座祭祀坑碳十四测年与双口径辨析、七件镇馆重器考证与量化对比及参观实务指引 |
| Desired Audience Outcome | 观众可按需一键跳转至展区概览、七件国宝专题、尺度速查表与参观指南，点击展开深度考古看点，准确识别官方双口径数据并直达权威网站与禁止出境目录 |
| Core Message / Ask / Action | 沉睡数千年、一醒惊天下——通过三大基本陈列脉络与七件重点文物权威实证，一站式读懂三星堆古蜀文明与新馆参观要点 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Required Coverage | 新馆三大展区（世纪逐梦/巍然王都/天地人神）1500余件套陈列；1929–2022百年发现与八座祭祀坑碳十四测年（公元前1131—前1012年）及双口径提示；七件重点文物权威考证、金器克重与五件重器尺度原生图表、五处交互式考古看点、四处权威官方直链与2023-07试运行参观信息 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style

- **Mode**: briefing
- **Visual style**: custom
- **Visual Style References**: editorial, dark-tech
- **Visual Style Behavior**: Sanxingdui Bronze & Gold night-gallery interactive museum kiosk — deep bronze-obsidian grounds with disciplined editorial column hierarchy, crisp hairline vitrine framing, ancient Shu gold and oxidized jade-bronze luminous accents, high-contrast ivory-jade typography (>= 4.5:1 across all buttons, captions, and tables), generous >= 18 px separation between independent kiosk panels and touch controls, and faithful museum specimen presentation.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #0E1514 | Primary deep bronze-obsidian night-gallery canvas |
| Secondary background | #15201E | Kiosk panels, artifact dossiers, vitrines, and navigation dock |
| Primary | #D9A84E | Ancient Shu gold — structural accents, active kiosk entry borders, primary KPI figures |
| Accent | #4AA391 | Oxidized jade-bronze teal — archaeological insight triggers, section tags, secondary chart series |
| Secondary accent | #E6C275 | Pale Shu gold — high-contrast clickable external URLs, sub-highlights, hairline trims |
| Body text | #F4EFE4 | Warm ivory-jade primary copy |
| Secondary text | #C4CECA | High-contrast jade-slate subtitles, captions, footnotes, and table notes (>= 4.5:1) |
| Divider | #2D423E | Crisp oxidized-bronze hairlines and table borders |

## IV. Typography System

- **Title stack**: Cambria, Microsoft YaHei
- **Body stack**: Arial, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 19 |
| Title | 36 |
| Subtitle | 24 |
| Annotation | 16 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| sanxingdui_museum_exterior.jpg | 三星堆博物馆新馆外景与入口广场实拍 | no-crop | user | Existing |
| bronze_standing_figure.jpg | 青铜大立人像通身展柜实拍（冠至方座） | no-crop | user | Existing |
| bronze_sacred_tree.jpg | 一号青铜神树通体展柜实拍 | no-crop | user | Existing |
| bronze_mask_protruding_eyes.jpg | 青铜纵目面具正面高清标本摄影 | no-crop | user | Existing |
| gold_scepter.jpg | 三星堆金杖横陈展柜与纹饰展板实拍 | no-crop | user | Existing |

## IX. Content Outline

### Part 1: 导览主菜单与第一展区 · 世纪逐梦

#### Slide 01 - 三星堆博物馆 · 自助导览（主菜单）

- **Audience move**: 建立新馆基本陈列总览认知并直接选择感兴趣展区或速查入口开始自助浏览
- **Relationships**: 主展馆概览与五大功能入口（三大展区 + 速查表 + 参观信息）并列索引关系
- **Rhythm**: anchor
- **Title**: 三星堆博物馆 · 自助导览
- **Core message**: 四川广汉三星堆博物馆新馆基本陈列「沉睡数千年 一醒惊天下」五大直达入口总览
- **Cover impact**: 新馆建筑实景与鎏金交互主菜单并置，一屏直达三大展区、七件国宝速查表与参观指南
- **Images (binding)**: `sanxingdui_museum_exterior.jpg`
- **Hyperlinks**: 主菜单入口「01 世纪逐梦」→ `#slide-2`；「02 巍然王都」→ `#slide-5`；「03 天地人神」→ `#slide-7`；「七件重点文物速查表」→ `#slide-15`；「参观信息」→ `#slide-16`；底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-16`、「下一页」→ `#slide-2`
- **Content**: 新馆基本陈列主题「沉睡数千年 一醒惊天下」，三大展区共展出珍贵文物 1500 余件（套）；右侧展示新馆建筑外景实拍，左侧提供 5 枚金边交互主菜单入口，底部设统一导览条

#### Slide 02 - 第一展区 · 世纪逐梦

- **Audience move**: 了解第一展区三阶段考古叙事脉络，并按需钻取百年时间线或八座祭祀坑详表
- **Relationships**: 三递进展陈单元（01→02→03）的时序演进与两大专题入口（P03/P04）的向下钻取链接
- **Rhythm**: anchor
- **Title**: 第一展区 · 世纪逐梦
- **Core message**: 三星堆近百年考古历程在第一展区浓缩为三大递进单元与裸眼立体方舱考古体验
- **Hyperlinks**: 专题跳转卡「百年发现时间线」→ `#slide-3`；「八座祭祀坑与年代」→ `#slide-4`；底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-1`、「下一页」→ `#slide-3`
- **Content**: 单元 01「初识三星堆」（1929–1934 早期发现与首次科学试掘）；单元 02「一醒惊天下」（1986 一、二号祭祀坑发掘震惊世界）；单元 03「盛世续华章」（2019–2022 K3–K8 新六坑多学科联合发掘）；展区亮点「裸眼立体方舱考古」沉浸还原发掘现场；底部两枚交互跳转卡直达 P03 与 P04

#### Slide 03 - 百年发现时间线（1929—2022）

- **Audience move**: 掌握从燕道诚偶得玉器到现代考古方舱的四个里程碑节点与关键出土数字
- **Relationships**: 1929 → 1934 → 1986 → 2019–2022 四阶段历史时序递进关系
- **Rhythm**: dense
- **Title**: 百年发现时间线（1929—2022）
- **Core message**: 四次关键考古发现跨越近百年，逐步揭开古蜀三星堆祭祀区与重器宝库的面貌
- **Hyperlinks**: 专题跳转按钮「查看八座祭祀坑与年代详表」→ `#slide-4`；底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-2`、「下一页」→ `#slide-4`
- **Content**: 1929 年广汉南兴镇燕道诚父子挖沟发现 300 余件玉石器；1934 年葛维汉率华西协合大学团队发掘 10 天出土 600 余件器物；1986 年 7–8 月抢救性发掘一、二号坑（K1 出土 420 件器物与 13 根象牙，K2 出土大立人像与青铜神树）；2019–2022 年新发现并联合发掘 K3–K8 六座祭祀坑，首次采用恒温恒湿考古方舱协同作业

#### Slide 04 - 八座祭祀坑与碳十四年代

- **Audience move**: 准确获知祭祀坑碳十四绝对年代，并通过结构化对照表分辨新老两批坑的发掘口径差异
- **Relationships**: 1986 首批 K1–K2 与 2019–2022 新六坑 K3–K8 的五维平行对比关系
- **Rhythm**: dense
- **Title**: 八座祭祀坑与碳十四年代
- **Core message**: 近 200 份碳十四样品将祭祀坑年代锁定于商代晚期，新老两批坑在发掘体量与统计口径上各有侧重
- **Native-ready**: p04-pits-comparison-table=yes
- **Hyperlinks**: 中新网碳十四测年报道 → `https://www.chinanews.com.cn/cul/2022/07-02/9793927.shtml`；跳转「进入第二展区 · 巍然王都」→ `#slide-5`；底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-3`、「下一页」→ `#slide-5`
- **Content**: 碳十四测年近 200 个样品锁定公元前 1131—前 1012 年（距今约 3200—3000 年），祭祀区总面积约 13000 平方米；原生 6×3 对照表比较发现时间、坑位编号、发掘模式、代表器物、阶段性统计口径；显式口径辨析提示「编号近 13000 件（2022-06 公布）与清理出土 17000 余件（2023 口径）不可混用」；附中新网官方报道直链

### Part 2: 第二展区 · 巍然王都

#### Slide 05 - 第二展区 · 巍然王都

- **Audience move**: 纵览古蜀都城营建、手工业与社会结构的七大陈列单元，感知 12 平方公里王都格局
- **Relationships**: 「巍然王都」主题统领下的七大基本陈列单元并列归属关系与沙盘折幕展项导览
- **Rhythm**: anchor
- **Title**: 第二展区 · 巍然王都
- **Core message**: 七大基本陈列单元全景还原古蜀自然生态、城郭营建、金玉青铜手工业与多元共生格局
- **Hyperlinks**: 跳转「探索 12 平方公里古蜀都城与三门手艺」→ `#slide-6`；底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-4`、「下一页」→ `#slide-6`
- **Content**: 七大单元依次为「蜀土丰饶」「都城营建」「黄金加工」「玉器制作」「青铜冶铸」「王者至尊」「多元共生」；核心互动展项「遗址沙盘折幕」立体演示城墙、水系与祭祀区空间布局；引导跳转至 P06 深入查看都城尺度与三门手工业重器

#### Slide 06 - 一座 12 平方公里的都城与三门手艺

- **Audience move**: 记住三星堆古城空间尺度与延续跨度，并按黄金、玉器、青铜三门工艺直达对应国宝专题
- **Relationships**: 三项都城核心指标汇总与黄金/玉器/青铜三门手艺向对应镇馆重器（P11/P14/P09）的定向映射关系
- **Rhythm**: breathing
- **Title**: 一座 12 平方公里的都城
- **Core message**: 延续近两千年的 12 平方公里古蜀王都，以黄金、玉器与青铜三门绝技铸就三星堆文明高度
- **Hyperlinks**: 「黄金加工 → 金杖」→ `#slide-11`；「玉器制作 → 龟背形网格状器」→ `#slide-14`；「青铜冶铸 → 一号神树」→ `#slide-9`；底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-5`、「下一页」→ `#slide-7`
- **Content**: 核心指标：遗址分布面积约 12 平方公里、距今约 3000—5000 年（延续近 2000 年）、1988 年 1 月国务院公布为全国重点文物保护单位；下方三枚工艺专题卡分别解析锤揲平雕（跳转 P11 金杖）、礼玉琢治（跳转 P14 龟背形网格状器）与范铸套铆（跳转 P09 一号神树）

### Part 3: 第三展区 · 天地人神与七件重点文物专题

#### Slide 07 - 第三展区 · 天地人神（七件重点文物索引）

- **Audience move**: 一目了然浏览七件镇馆重器并按需点选任意文物进入深度图文导览或总表对比
- **Relationships**: 第三展区七单元背景注记与 2×4 八枚交互索引卡（7 件国宝 + 1 速查总表）的网格索引关系
- **Rhythm**: anchor
- **Title**: 第三展区 · 天地人神 — 重点文物索引
- **Core message**: 点选任意国宝卡片直达文物考证专页，或进入七件重器速查与尺度对比总表
- **Hyperlinks**: 「01 青铜大立人像」→ `#slide-8`；「02 一号青铜神树」→ `#slide-9`；「03 青铜纵目面具」→ `#slide-10`；「04 金杖」→ `#slide-11`；「05 黄金面具」→ `#slide-12`；「06 青铜大面具」→ `#slide-13`；「07 龟背形网格状器」→ `#slide-14`；「七件重器速查表」→ `#slide-15`；底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-6`、「下一页」→ `#slide-8`
- **Content**: 2×4 八枚高对比交互索引卡列出每件国宝编号、名称、出土地点与核心尺度特征，直达 P08–P15；页眉/注记说明第三展区涵盖神巫世界、祭祀仪典等七大展陈单元，聚焦古蜀天地人神沟通信仰

#### Slide 08 - 01/07 青铜大立人像

- **Audience move**: 细察大立人像通身造型，掌握 2022 与 2024 两组权威尺度口径并点击展开虚握之谜看点
- **Relationships**: 通身实景摄影与档案数据、官方目录直链、交互触发考古看点之间的主从阐释关系
- **Rhythm**: dense
- **Title**: 01/07 青铜大立人像
- **Core message**: 1986 年二号坑出土的商代青铜立像巨制，列入第三批禁止出境展览文物目录
- **Images (binding)**: `bronze_standing_figure.jpg`
- **Hyperlinks**: 北京市文物局第三批禁止出境展览文物目录 → `https://wwj.beijing.gov.cn/bjww/362760/362767/556574/556644/bwgjcjzl/557087/index.html`；底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-7`、「文物目录」→ `#slide-7`、「速查表」→ `#slide-15`、「下一页」→ `#slide-9`
- **Motion suggestion**: 独立触发条 `p08_insight_trigger` 点击（onClick）展开考古看点揭示面板 `p08_insight_panel`
- **Content**: 左侧原比例展示通身展柜实拍；右侧呈现 1986 年 K2 出土信息与双口径尺度（馆长 2022 介绍：通高 2.61 米、人像高 1.8 米；2024 修复档案：通高 260.8 厘米、人像 172 厘米、冠高 10 厘米），标注第三批禁止出境展览文物并提供北京市文物局目录直链；下方设独立可点击「考古看点」触发条与揭示面板，解析双手虚握环状空心所执何物（象牙/琮/权杖之争）及大巫师兼蜀王身份探讨

#### Slide 09 - 02/07 一号青铜神树

- **Audience move**: 领略 396 厘米通天巨树的八年修复传奇，并点击展开铸造工艺与《山海经》文化关联
- **Relationships**: 通体实景摄影与复原档案、交互触发工艺/神话看点之间的阐释关系
- **Rhythm**: dense
- **Title**: 02/07 一号青铜神树
- **Core message**: 由 2479 块残片历时 8 年复原的 396 厘米古蜀通天神树，列入 2002 年首批禁止出境展览文物
- **Images (binding)**: `bronze_sacred_tree.jpg`
- **Hyperlinks**: 底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-8`、「文物目录」→ `#slide-7`、「速查表」→ `#slide-15`、「下一页」→ `#slide-10`
- **Motion suggestion**: 独立触发条 `p09_insight_trigger` 点击（onClick）展开考古看点揭示面板 `p09_insight_panel`
- **Content**: 左侧原比例展示神树展柜实拍；右侧呈现 1986 年 K2 出土、2002 首批禁止出境、通高 396 厘米（宽 1.4 米）、修复大师杨晓邬与郭汉中历时 8 年由 2479 块碎片拼接复原，以及三层九枝、枝头九只神鸟与树干盘绕游龙的结构特征；下方设独立触发条与揭示面板，解析分段套铆嵌铸接复合工艺与《山海经》扶桑、建木、若木意象渊源

#### Slide 10 - 03/07 青铜纵目面具

- **Audience move**: 辨清“两耳间距 138 厘米”的准确测度口径，谨慎识别目录核查结论并展开神格造型解析
- **Relationships**: 高清标本影像与精准测度辨析、审慎口径声明、交互触发看点之间的证据关联
- **Rhythm**: dense
- **Title**: 03/07 青铜纵目面具
- **Core message**: 柱状眼球与夔龙双耳塑造超常感官神像，权威测度两耳间距 138 厘米、通高 66 厘米
- **Images (binding)**: `bronze_mask_protruding_eyes.jpg`
- **Hyperlinks**: 底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-9`、「文物目录」→ `#slide-7`、「速查表」→ `#slide-15`、「下一页」→ `#slide-11`
- **Motion suggestion**: 独立触发条 `p10_insight_trigger` 点击（onClick）展开考古看点揭示面板 `p10_insight_panel`
- **Content**: 左侧以博物馆标本展框原比例呈现纵目面具正面摄影；右侧强调权威测度口径——两耳间距 138 厘米、通高 66 厘米（明确辨析并非“面宽”），年代为商代距今约 3200 年，并写明经核实未列入第三批禁止出境展览文物目录、故不做越界断言；下方设独立触发条与揭示面板，阐释纵目突眼与大耳所象征的“千里眼、顺风耳”神格化超常感知

#### Slide 11 - 04/07 金杖

- **Audience move**: 识读金杖杖端平雕纹饰与双克重口径，直达官方目录并点击比较学界两种释读观点
- **Relationships**: 展柜实景摄影与克重/纹饰档案、官方目录链接、两派学界观点交互对比关系
- **Rhythm**: dense
- **Title**: 04/07 金杖
- **Core message**: 1986 年一号坑出土的 1.42 米古蜀王权仪仗重器，列入第三批禁止出境展览文物目录
- **Images (binding)**: `gold_scepter.jpg`
- **Hyperlinks**: 北京市文物局第三批禁止出境展览文物目录 → `https://wwj.beijing.gov.cn/bjww/362760/362767/556574/556644/bwgjcjzl/557087/index.html`；底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-10`、「文物目录」→ `#slide-7`、「速查表」→ `#slide-15`、「下一页」→ `#slide-12`
- **Motion suggestion**: 独立触发条 `p11_insight_trigger` 点击（onClick）展开考古看点揭示面板 `p11_insight_panel`
- **Content**: 左侧原比例展示金杖展柜与纹饰展板实拍；右侧呈现 1986 年 7 月 30 日 K1 由陈显丹清理、全长 1.42 米、双口径克重（馆长 2022 口径约 500 克 / 中新网 2022 科技检测口径 463 克）、杖端 46 厘米三组平雕纹饰（五齿高冠人头、鸟、鱼、箭翎）及第三批禁止出境目录直链；下方独立触发条与揭示面板对比雷雨“禅让说”与陈显丹“鱼凫王”说

#### Slide 12 - 05/07 黄金面具（五号坑残件）

- **Audience move**: 通过原生水平条形图直观理解五号坑半张金面具的惊人体量与含金纯度，并知晓无实拍不虚构原则
- **Relationships**: 五号坑残件档案实证与三项金器克重数据（280/463/500 克）的定量水平对比关系
- **Rhythm**: dense
- **Title**: 05/07 黄金面具（五号坑残件）
- **Core message**: 仅存半张即重约 280 克、含金量约 85%，推测完整克重超 500 克，刷新同期金器体量认知
- **Native-ready**: p12-gold-weight-bar=yes
- **Hyperlinks**: 底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-11`、「文物目录」→ `#slide-7`、「速查表」→ `#slide-15`、「下一页」→ `#slide-13`
- **Content**: 左侧呈现 2021 年 1 月 5 日五号坑四川大学团队发现档案：半张残重约 280 克、含金量约 85%、含银约 13—14%、残宽约 23 厘米、残高约 28 厘米、推测完整超过 500 克，并显式说明“本页暂无实拍原图，严守考古严谨原则不绘制虚构轮廓”；右侧以原生水平条形图横向对比五号坑半张残件（280 克）、金杖科技检测（463 克）与五号坑推测完整（500 克）

#### Slide 13 - 06/07 青铜大面具

- **Audience move**: 通过大尺度数字碑刻式编排记住目前已知体量最大、保存最完好的青铜大面具四维参数
- **Relationships**: 2021 三号坑出土背景与宽/高/深/重四维体量指标、2022 春晚亮相事件并列呈现关系
- **Rhythm**: breathing
- **Title**: 06/07 青铜大面具
- **Core message**: 2021 年三号坑出土的迄今体量最大、保存完好青铜面具，曾于 2022 年除夕首登央视春晚
- **Hyperlinks**: 底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-12`、「文物目录」→ `#slide-7`、「速查表」→ `#slide-15`、「下一页」→ `#slide-14`
- **Content**: 聚焦四维实测参数：通宽 131 厘米、通高 71 厘米、纵深 66 厘米、重 131 斤；简明交代 2021 年 6 月三号坑出土、目前三星堆体量最大且保存完好、2022 年除夕夜首次亮相中央广播电视总台春节联欢晚会的文化里程碑，以克制留白形成七件国宝间的呼吸节奏

#### Slide 14 - 07/07 龟背形网格状器

- **Audience move**: 借助非实拍标注的矢量结构示意图读懂器物精巧构造，并点击展开“前所未见”考古评述
- **Relationships**: 双层网格+内置玉器+四角龙头+合页插销的部件组成结构关系与交互看点说明
- **Rhythm**: dense
- **Title**: 07/07 龟背形网格状器
- **Core message**: 2022 年七号坑公布的一次性浑铸双层青铜网格玉盒，因严重锈蚀暂未开启，堪称古蜀奇构
- **Hyperlinks**: 底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-13`、「文物目录」→ `#slide-7`、「速查表」→ `#slide-15`、「下一页」→ `#slide-15`
- **Motion suggestion**: 独立触发条 `p14_insight_trigger` 点击（onClick）展开考古看点揭示面板 `p14_insight_panel`
- **Content**: 左侧绘制精细青铜结构示意图（显式标注“结构示意图 · 非实拍照片”），清晰标注一次性浑铸双层青铜网格、内置椭圆形玉器、四角龙头饰、合页与插销装置、器表双道铜带；右侧交代 2022 年 6 月 13 日 K7 公布、因严重锈蚀暂未开启且官方尺寸未见公布；下方独立触发条与揭示面板呈现考古领队黎海超“中国青铜时代前所未见”的学术评价与礼器意义探讨

### Part 4: 跨文物速查对比与参观指南

#### Slide 15 - 七件重点文物速查与尺度对比

- **Audience move**: 在单页内完成七件重点文物跨坑位、跨口径信息检索，并直观感知五件重器厘米尺度梯度
- **Relationships**: 左侧七件国宝原口径速查台账表与右侧五件重器主尺度厘米排行条形图的表图互补关系
- **Rhythm**: dense
- **Title**: 七件重点文物速查与尺度对比
- **Core message**: 一屏汇总七件镇馆重器坑位、年代、核心尺寸/重量原口径与五件重器主尺度梯度
- **Native-ready**: p15-seven-artifacts-table=yes; p15-artifact-scale-bar=yes
- **Hyperlinks**: 底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-14`、「文物目录」→ `#slide-7`、「参观信息」→ `#slide-16`、「下一页」→ `#slide-16`
- **Content**: 左侧为原生 8×4 台账速查表，逐行保留七件文物原口径（含大立人 2.61 米/260.8 厘米双口径、金杖 500 克/463 克双口径、网格状器尺寸未公布）；右侧为原生水平条形图对比五件重器主尺度（单位厘米）：一号神树 396、青铜大立人 260.8、金杖 142、纵目面具 138、青铜大面具 131

#### Slide 16 - 参观信息与官方服务指引

- **Audience move**: 获取新馆开放时间、票价、预约方式与咨询电话，并一键直达官网及广汉市政府公告核实最新动态
- **Relationships**: 六项参观实务对照表与两大官方权威直链、时效提示的配套行动导引关系
- **Rhythm**: anchor
- **Title**: 参观信息与官方服务指引
- **Core message**: 2023 年 7 月新馆试运行公告口径参观实务一表查清，行前请以官网及官方公众号最新公告为准
- **Native-ready**: p16-visitor-info-table=yes
- **Hyperlinks**: 三星堆博物馆官网 → `https://www.sxd.cn/`；广汉市人民政府试运行公告 → `https://www.guanghan.gov.cn/gk/zjah/ahll/1647848.htm`；底栏「回首页」→ `#slide-1`、「上一页」→ `#slide-15`、「返回主菜单」→ `#slide-1`
- **Content**: 原生 6×3 参观实务表完整列出新馆开放时间（08:30–18:00，17:00 停止入馆）、文物保护与修复馆时间（09:00–17:00）、门票价格（普通票 72 元、学生票 36 元）、预约通道（微信公众号及官网实名预约）、咨询服务电话（0838-5533333）与新馆建筑面积（约 5.44 万平方米）；右侧配置官网与广汉市政府试运行公告两枚高对比可点击直链卡，并附清晰时效提醒

## Forbidden

- No AI-generated images or external unapproved image downloads (user)
- No fictional artifact photographs or invented outlines where real photographs are unavailable (user)
- No conflating the 2022-06 numbered artifact count (~13,000) with the 2023 cleared count (17,000+) (user)
- No asserting that the Bronze Protruding-Eye Mask is included in the 3rd overseas-exhibition prohibition catalog (user)
