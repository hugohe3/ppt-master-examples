<!-- ppt-master-schema: design-spec/v1 -->
# 中国铁路 2024：数据与现场 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 中国铁路 2024：数据与现场 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | 省交通运输部门代表团（轨道交通与综合运输业务骨干及决策层） |
| Communication Intent | 依据国家铁路局《2024年铁道统计公报》与 World Bank IS.RRS.TOTL.KM 口径数据，全面解读2024年中国铁路客运、货运、装备、路网建设、国际对照、节能减排与安全监管表现。 |
| Desired Audience Outcome | 清晰掌握2024年中国铁路关键运行指标、结构分化特征、国际路网增速位次与统计口径边界，便于现场研讨与会后归档核查。 |
| Core Message / Ask / Action | 2024年中国铁路客运创43.12亿人次新高、货运连涨六年达51.75亿吨、路网达16.2万公里且二氧化硫排放六年压降91.4%，呈现规模攀升、结构向高铁集装箱集中与治理绿色韧性并进的立体图景。 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit |
| Custom Animations | enabled — explicit |
| Narration Audio | disabled — default |
| Required Coverage | 完整覆盖《2024年铁道统计公报》客运、货运、六大重点品类、总换算周转与国际班列、运输装备、建设与路网、节能减排、科创安全监管核心统计数据；精确对照 World Bank IS.RRS.TOTL.KM 2000–2021 七国铁路路线公里及口径边界；完整交付6张原生可编辑图表、2张原生可编辑表格及2页独立onClick交互口径注记。 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: pyramid
- **Visual style**: data-journalism

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F7F8FA | Primary crisp engineering paper canvas |
| Secondary background | #ECEFF4 | Structured gazette bands, table tint, and callout strips |
| Primary | #173B66 | Railway deep navy for headers, primary series, and structural anchors |
| Accent | #C62828 | Fuxing vermilion red for key highlights, China series, and hero metrics |
| Secondary accent | #2863A0 | High-speed steel blue for secondary series, structural cues, and triggers |
| Body text | #1A2433 | Primary copy and data values (high contrast >= 14:1 on light ground) |
| Secondary text | #4B586B | Captions, axis labels, and source lines (contrast >= 6.8:1 on light ground) |
| Divider | #CBD5E1 | Gazette hairlines, gridlines, and structural separators |

## IV. Typography System

- **Title stack**: Arial, Microsoft YaHei
- **Body stack**: Arial, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 36 |
| Subtitle | 24 |
| Annotation | 15 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P03 | chart | chart/column_chart | 2019–2024 全国铁路旅客发送量年度趋势（万人） |
| P04 | table | table/hierarchical_table | 2024 全国铁路旅客运输量公报原表（7×4） |
| P06 | chart | chart/column_chart | 2019–2024 全国铁路货运总发送量六连涨趋势（万吨） |
| P07 | chart | chart/horizontal_bar_chart | 2024 全国铁路六大重点品类货运量及同比增速（万吨） |
| P08 | chart | chart/line_chart | 2019–2024 全国铁路总换算周转量走势（亿吨公里） |
| P09 | table | table/record_table | 2024 年末全国铁路运输装备拥有量表（4×3） |
| P11 | chart | chart/line_chart | World Bank IS.RRS.TOTL.KM 2000–2021 七国铁路路线公里对照 |
| P12 | chart | chart/line_chart | 2019–2024 国家铁路二氧化硫（SO2）与化学需氧量（COD）减排双折线 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| fuxing_train.jpg | 复兴号 CR400AF 高速动车组行驶现场实景 | adaptive | user | Existing |
| beijing_south_station.jpg | 北京南站拱形钢构站棚与站台动车组实景 | adaptive | user | Existing |
| shanghai_hongqiao_plate.jpg | 上海虹桥站大型候车大厅全景暗调摄影 | adaptive | user | Existing |
| fuxing_interior.jpg | 复兴号高速动车组现代客室内部实景 | adaptive | user | Existing |
| danyang_kunshan_bridge_plate.jpg | 丹昆特大桥高铁高架桥梁远景实拍 | adaptive | user | Existing |
| qinghai_tibet_railway.jpg | 青藏铁路列车卧铺车厢内部实景 | adaptive | user | Existing |
| fuxing_train_closing.jpg | 复兴号动车组暗调收束摄影母版 | adaptive | user | Existing |

## IX. Content Outline

### Part 1: 总体运行与客运格局

#### Slide 01 - 中国铁路 2024：数据与现场

- **Audience move**: 从权威公报视角切入，以 43.12 亿人次客运新高与复兴号现场视觉迅速锚定年度基调。
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: 复兴号实景大图与 43.12 亿人次（+11.9%、较上年增 4.58 亿人）公报头条数据同屏定调。
- **Title**: 中国铁路 2024：数据与现场
- **Core message**: 2024 年全国铁路客运量达 43.12 亿人次，同比增长 11.9%，全面迈入高强度运行新台阶。
- **Content**: 副标题《2024年铁道统计公报》数据解读与国际对照；汇报对象：省交通运输部门代表团；核心引爆数据：旅客发送量 43.12 亿人（+11.9%，比上年净增 4.58 亿人）；配图 `fuxing_train.jpg`；数据来源标注国家铁路局与 World Bank WDI。
- **Images (binding)**: fuxing_train.jpg
- **Composition**: 左文右图公报封面，左侧深海蓝与复兴号朱红细线结构排版，右侧复兴号实景裁剪与底部数据标牌呼应。

#### Slide 02 - 全年总览：四个数字看懂 2024 基本面

- **Audience move**: 用四项年度核心指标与路网基座一览表建立全局量化坐标。
- **Relationships**: membership(四项年度运行核心指标: 旅客发送量, 货运总发送量, 固定资产投资, 投产新线) + link(年度运行产出 -> 路网设施基座)
- **Rhythm**: dense
- **Title**: 四个数字看懂 2024 年中国铁路基本面
- **Core message**: 客运、货运、投资与新线四线并进，16.2 万公里高电化路网为高强度运输提供坚实底座。
- **Content**: 四大核心指标：旅客发送量 43.12 亿人（+11.9%）；货运总发送量 51.75 亿吨（+2.8%）；全国铁路固定资产投资 8,506 亿元；投产新线 3,113 公里（其中高铁 2,457 公里，占比 78.9%）。底部路网基座横带：营业里程 16.2 万公里、高铁 4.8 万公里、复线率 60.8%、电化率 76.2%。局部配图 `fuxing_train.jpg` 呼应封面延续。
- **Images (binding)**: fuxing_train.jpg
- **Composition**: 上层四栏公报数据主位与复兴号窄幅现场条，下层通栏深海蓝路网基座条带。

#### Slide 03 - 客运趋势：走出 2022 谷底，再创历史新高

- **Audience move**: 通过六年连续柱状趋势看到客运 V 型深蹲后的强势超越，理解疫前基线之上再增 17.8% 的量级。
- **Relationships**: order(2019 -> 2020 -> 2021 -> 2022谷底 -> 2023反弹 -> 2024新高)
- **Rhythm**: dense
- **Title**: 客运量较疫情前增 17.8%，周转量同步刷新高点
- **Core message**: 2024 年全国铁路旅客发送量 431,240 万人，较 2019 年净增 65,238 万人（+17.8%），旅客周转量达 15,799.10 亿人公里（+7.3%）。
- **Content**: 2019–2024 全国铁路旅客发送量（万人）：366,002、220,350、261,171、167,296、385,450、431,240。关键读数：2022 年谷底 167,296 万人；2024 年较 2019 年增 65,238 万人（+17.8%）；旅客周转量 15,799.10 亿人公里（+7.3%）；发送量增速（+11.9%）快于周转量增速（+7.3%），反映中短途城际高频出行占比提升。
- **Native-ready**: p03-passenger-trend=yes
- **Composition**: 左侧占 64% 宽幅原生年度柱状图（2024 朱红高亮、2022 谷底钢蓝区分），右侧纵列三个关键研判指标卡。

#### Slide 04 - 客运结构：国家铁路扛起 94.7% 发送与 99.86% 周转

- **Audience move**: 从公报原表核对国家铁路与其他铁路的真实体量对比，并通过点击口径注记厘清高增速背后的低基数效应。
- **Relationships**: parent(全国铁路旅客运输量 -> 国家铁路, 其他铁路) + contrast(发送量份额 94.7% vs 周转量份额 99.86%)
- **Rhythm**: dense
- **Title**: 公报原表：国家铁路占发送量 94.7%、周转量 99.86%
- **Core message**: 国家铁路承担全国几乎全部跨区干线客运周转，其他铁路 85.9% 的周转量增速源于 22.74 亿人公里的极小基数。
- **Content**: 7×4 客运原表：全国铁路旅客发送量 431,240 万人（+11.9%），其中国家铁路 408,516 万人（+10.9%，占 94.7%）、其他铁路 22,724 万人（+34.0%）；全国铁路旅客周转量 15,799.10 亿人公里（+7.3%），其中国家铁路 15,776.35 亿人公里（+7.2%，占 99.86%）、其他铁路 22.74 亿人公里（+85.9%，占 0.14%）。配图 `beijing_south_station.jpg`；右侧独立交互按钮 `点击展开：低基数口径注记` 与独立揭示面板（间距 >= 18 px）。
- **Images (binding)**: beijing_south_station.jpg
- **Native-ready**: p04-passenger-table=yes
- **Motion suggestion**: 独立 `onClick` 触发按钮控制 `低基数口径注记` 面板显示（`trigger_shape` 指向独立按钮，揭示面板保持清晰间距）。
- **Composition**: 左侧上方原生 7×4 公报原表配下方份额对比条，右侧上方北京南站实景图配下方独立交互按钮与口径揭示卡。

#### Slide 05 - 客运现场：43.12 亿人次，落在每一座候车大厅

- **Audience move**: 在连续密集图表后切入全出血实景呼吸页，将抽象的 43.12 亿人次转译为日均 1,180 万人的真实客流尺度。
- **Relationships**: none
- **Rhythm**: breathing
- **Title**: 43.12 亿人次，落在每一座候车大厅
- **Core message**: 按 2024 闰年 366 天折算，全国铁路日均发送旅客约 1,180 万人次，等效于每日移动一座特大城市人口。
- **Content**: 全幅实景摄影 `shanghai_hongqiao_plate.jpg` 配宽幅柔和深色渐变遮罩；核心数字：43.12 亿人次（+11.9%）与日均约 1,180 万人次（按 2024 年 366 天计）；简短现场注记：上海虹桥站等全国枢纽高峰日昼夜不停，把统计公报上的年度总量折算进每一趟准点发车。
- **Images (binding)**: shanghai_hongqiao_plate.jpg
- **Composition**: 全出血暗调实景摄影 + 左侧宽幅渐变遮罩（max opacity <= 0.80），左上至左下形成克制清晰的杂志级排印层次。

### Part 2: 货运韧性、综合周转与装备路网

#### Slide 06 - 货运趋势：发送量连涨六年，但平均运距边际缩短

- **Audience move**: 识别货运发送量连续六年正增长的韧性，同时抓住“量增 +2.8% 而周转量 -1.6%”的结构剪刀差。
- **Relationships**: order(2019 -> 2024 货运发送量六连涨) + contrast(发送量 +2.8% vs 周转量 -1.6%)
- **Rhythm**: dense
- **Title**: 货运连涨六年达 51.75 亿吨，周转量微降折射运距缩短
- **Core message**: 全国铁路货运总发送量从 2019 年 44.12 亿吨六连涨至 2024 年 51.75 亿吨，但货运周转量同比回落 1.6%，平均运距边际收缩。
- **Content**: 2019–2024 货运总发送量（万吨）：441,213、455,236、477,372、498,424、503,535、517,477（六年累计增长 17.3%）。关键对照：2024 年货运总发送量 51.75 亿吨（+2.8%）；货运总周转量 35,861.90 亿吨公里（-1.6%）；剪刀差解读：大宗能源就近保供与短途公转铁增量抬升发送吨位，拉低平均运输距离。
- **Native-ready**: p06-freight-trend=yes
- **Composition**: 左侧 62% 原生年度柱状图（深海蓝递增序列，2024 朱红高亮），右侧“量升周转落”双指标剪刀差对照板。

#### Slide 07 - 货运重点品类：煤炭稳压舱，集装箱领跑增速

- **Audience move**: 从六大重点品类体量与同比增速的分化中，识别传统黑货压舱与白货多式联运提速的双轨结构。
- **Relationships**: membership(六大重点品类占总货运 93.8% = 48.52 亿吨) + contrast(集装箱 +15.5% 领涨 vs 粮食 -17.6% 领跌)
- **Rhythm**: dense
- **Title**: 六大品类占货运 93.8%：煤炭压舱，集装箱大增 15.5%
- **Core message**: 六大重点品类合计 48.52 亿吨，煤炭以 28.24 亿吨稳居过半份额，集装箱以 +15.5% 成为最大增量引擎。
- **Content**: 2024 年六大重点品类货运量（万吨）与洁净同比标注：`煤 (+1.5%)` 282,365、`集装箱 (+15.5%)` 91,371、`冶炼物资 (-3.6%)` 87,726、`石油 (+2.1%)` 13,322、`粮食 (-17.6%)` 5,640、`化肥及农药 (-5.2%)` 4,765。六类合计 485,189 万吨（48.52 亿吨），占全国货运总发送量 93.8%。结构解读：煤炭占重点品类 58.2% 稳底盘，集装箱逼近冶炼物资跃居第二，体现“公转铁”与现代物流加速。
- **Native-ready**: p07-freight-categories=yes
- **Composition**: 上下不对称双区或左图右拆解：左侧宽幅原生水平条形图（洁净标签，零注释碎片），右侧三组结构洞察卡片。

#### Slide 08 - 综合周转与国际班列：换算周转站稳 5.17 万亿，双通道提速

- **Audience move**: 整合客货换算总周转走势与两大跨国物流通道数据，把握铁路在内外双循环中的干线枢纽地位。
- **Relationships**: order(2019–2024 总换算周转量走势) + membership(国际联运双通道: 中欧班列, 西部陆海新通道)
- **Rhythm**: dense
- **Title**: 总换算周转量站稳 5.17 万亿，中欧与陆海新通道双增
- **Core message**: 2024 年总换算周转量达 51,661.00 亿吨公里（+0.9%），中欧班列与西部陆海新通道均保持约一成稳健扩张。
- **Content**: 2019–2024 总换算周转量（亿吨公里）：44,924.00、38,780.65、42,805.81、42,523.22、51,189.74、51,661.00。国际联运通道：中欧班列全年开行 1.9 万列（+10%）、发送 207 万标箱（+9%）；西部陆海新通道铁海联运发送 96 万标箱（+11%）。两者共同夯实跨境供应链韧性。
- **Native-ready**: p08-turnover-trend=yes
- **Composition**: 左侧 60% 原生折线图呈现六年综合换算周转趋势，右侧双层对比面板分别突出中欧班列与西部陆海新通道标箱增量。

#### Slide 09 - 运输装备：电力机车超六成，动车组近半壁客车

- **Audience move**: 通过官方装备拥有量表格、电气化/动车化占比可视化与车厢实景，具象化运力现代化水平。
- **Relationships**: membership(运输装备三类: 机车, 客车, 货车) + contrast(电力机车 65.3% / 动车组 47.5% 结构升级)
- **Rhythm**: dense
- **Title**: 电力机车占比 65.3%，动车组占客车总辆数 47.5%
- **Core message**: 截至 2024 年末，机车 2.25 万台、客车 8.1 万辆、货车 101.9 万辆，牵引动力与客运编组均呈现高度现代化。
- **Content**: 4×3 原生装备拥有量表：机车 2.25 万台（电力机车 1.47 万台占 65.3%、内燃机车 0.78 万台占 34.7%）；客车 8.1 万辆（动车组 4,806 标准组、38,448 辆，占客车总辆数 47.5%）；货车 101.9 万辆（突破百万辆大关）。配套两条结构进度条可视化（65.3% 电力牵引占比、47.5% 动车组辆数占比）与 `fuxing_interior.jpg` 实景图。
- **Images (binding)**: fuxing_interior.jpg
- **Native-ready**: p09-rolling-stock-table=yes
- **Composition**: 左上原生 4×3 装备表格 + 左下双结构占比进度条，右侧纵向满高裁切展示复兴号现代客室实景与车厢注记。

#### Slide 10 - 铁路建设与路网：16.2 万公里成网，新线近八成是高铁

- **Audience move**: 依托丹昆特大桥工程全景与路网关键比率，看清中国铁路从规模扩张走向高标准成网的空间格局。
- **Relationships**: membership(路网规模与结构指标: 总营业里程, 高铁, 西部路网, 复线率, 电化率, 路网密度, 新线高铁占比)
- **Rhythm**: dense
- **Title**: 路网达 16.2 万公里，2024 年投产新线高铁占 78.9%
- **Core message**: 全国铁路营业里程 16.2 万公里（高铁 4.8 万公里占 29.6%），西部占四成以上，复线率与电化率稳居高位。
- **Content**: 核心路网指标：营业里程 16.2 万公里；高铁营业里程 4.8 万公里（占 29.6%）；西部地区营业里程 6.6 万公里（占 40.7%）；全国铁路复线率 60.8%、电化率 76.2%；路网密度 168.5 公里/万平方公里；2024 年固定资产投资 8,506 亿元，投产新线 3,113 公里中高铁 2,457 公里（占 78.9%）。配图 `danyang_kunshan_bridge_plate.jpg`。
- **Images (binding)**: danyang_kunshan_bridge_plate.jpg
- **Composition**: 顶部宽幅丹昆特大桥工程景观带（配精准比例裁切与顶部透明标尺标注），下半区双排结构化公报路网指标矩阵与占比微条。

### Part 3: 国际对照、绿色韧性与年度收束

#### Slide 11 - 国际对照：21 年间中国路线里程净增 87.1%

- **Audience move**: 将中国铁路放回 World Bank 2000–2021 全球主要国家长周期坐标系，直观辨识唯一大幅净扩张曲线并严格守住口径边界。
- **Relationships**: order(2000–2021 时间序列) + contrast(中国 +87.1% 高速扩张 vs 美俄印德法西稳态或缓降)
- **Rhythm**: dense
- **Title**: World Bank 21 年对照：中国路线里程净增 87.1% 领跑全球
- **Core message**: 2000 至 2021 年，中国铁路路线里程由 58,656 公里增至 109,767 公里（+87.1%），同期欧美俄基本持平或缓降。
- **Content**: World Bank `IS.RRS.TOTL.KM`（2000–2021 年 7 国 route-km）：美国（194,077→148,553.3 km，含 2012 年统计口径断档）、中国（58,656→109,767 km，+87.1%，朱红高亮）、俄罗斯（86,075→85,544 km）、印度（62,759→68,102.7 km）、德国（36,642→33,401 km）、法国（29,330→27,716 km，2015 年缺失）、西班牙（13,868→15,963 km）。独立交互按钮 `点击展开：统计口径边界说明` 与独立揭示面板（间距 >= 18 px）：route-km 与国内营业里程统计口径不可直接相减；日本在 WDI 该序列中仅 2010/2011 年有值故不入折线。
- **Native-ready**: p11-wb-rail-comparison=yes
- **Motion suggestion**: 独立 `onClick` 触发按钮控制 `统计口径边界说明` 面板显示（`trigger_shape` 指向独立按钮，揭示面板保持清晰间距）。
- **Composition**: 左侧 68% 原生七国 22 年多系列折线图（中国朱红加粗高亮，其余六国克制分级灰蓝），右侧纵列中国增速主卡 + 独立交互按钮与口径边界揭示面板。

#### Slide 12 - 节能减排：二氧化硫六年降 91.4%，单位能耗微升需关注

- **Audience move**: 同时看见污染物深度脱硫减排的决定性成效与综合能耗随运量扩张微升的客观现实，形成平衡严谨的绿色判断。
- **Relationships**: order(2019–2024 SO2 与 COD 减排曲线) + contrast(排放大幅压降 vs 综合能耗 +2.8% / 单位能耗 +1.3%)
- **Rhythm**: dense
- **Title**: SO2 六年压降 91.4%，但单位综合能耗微升 1.3%
- **Core message**: 国家铁路二氧化硫排放由 5,286 吨降至 456 吨（降幅 91.4%）、COD 降至 1,337 吨；同期综合能耗 1,801.2 万吨标煤（+2.8%），单位综合能耗 3.86（+1.3%）。
- **Content**: 2019–2024 双系列排放数据（吨）：SO2 为 5,286、3,418、2,340、1,315、652、456（六年降 91.4%）；COD 为 1,732、1,623、1,606、1,427、1,466、1,337（六年降 22.8%）。能耗指标：国家铁路综合能耗 1,801.2 万吨标准煤（+2.8%）；单位运输工作量综合能耗 3.86 吨标准煤/百万换算吨公里（+1.3%）。配图 `qinghai_tibet_railway.jpg`（高原列车车厢现场）。
- **Images (binding)**: qinghai_tibet_railway.jpg
- **Native-ready**: p12-emissions-trend=yes
- **Composition**: 左侧 60% 原生双折线图（青绿 `#1B7A5A` 绘 SO2 断崖下降、钢蓝 `#2863A0` 绘 COD 缓降），右侧上方综合能耗与单位能耗对比卡 + 下方高原列车实景卡片。

#### Slide 13 - 科技创新、安全态势与行业监管

- **Audience move**: 将技术标准、零特重大事故防线与依法行政许可监管并置审视，呈现铁路高质量发展的制度底座。
- **Relationships**: membership(三大治理支撑板块: 科技创新与标准, 铁路安全态势, 法治与行业监管)
- **Rhythm**: dense
- **Title**: 科创标准、安全底线与法治监管三柱并行
- **Core message**: 2024 年铁路实现“零特重大事故”、死亡人数同比降 18.0%，并同步推进标准国际化与全链条依法监管。
- **Content**: 三栏并列公报档案结构：第一栏「科技创新与标准」——发布国家标准 20 项、行业标准 95 项、主导制定国际标准 7 项；复兴号高速列车荣获国家科技进步奖特等奖；335 项成果纳入铁路重大科技创新成果库。第二栏「铁路安全态势」——铁路交通事故 0 起特别重大/重大事故；较大事故 2 件；事故死亡人数同比下降 18.0%，安全底线持续夯实。第三栏「法治与行业监管」——出台规章 1 件、规范性文件 7 件；办理行政许可 622 件；实施行政处罚 198 起，监管执纪精准有力。
- **Composition**: 三栏等宽公报纵栏（深海蓝 / 生态青绿 / 复兴红顶线区分），每栏内含主指标大字、细分条目清单与图标语义锚。

#### Slide 14 - 年度结论：三条可核对判断

- **Audience move**: 在深邃沉稳的暗调复兴号实景上收束全篇，用三条可回溯公报核对的结论完成政策级交付。
- **Relationships**: membership(三条年度可核对判断: 01 客运创新高, 02 货运稳增长与结构升级, 03 路网成网与绿色分化)
- **Rhythm**: anchor
- **Title**: 2024 中国铁路年度结论：三条可核对判断
- **Core message**: 规模再创新高、货类加速向集装箱演进、路网与深度脱硫并行而能耗强度仍须持续压降。
- **Content**: 三条可核对年度判断：01 客运站上历史新高——全年发送 43.12 亿人次（+11.9%），较 2019 年增 17.8%，国家铁路承担 99.86% 周转量；02 货运韧性与结构分化并行——发送量六连涨至 51.75 亿吨（+2.8%），煤炭稳压舱、集装箱 +15.5% 领跑，中欧与陆海新通道齐增；03 路网与绿色治理纵深推进——营业里程达 16.2 万公里（高铁 4.8 万公里、新线占 78.9%），SO2 六年降 91.4% 至 456 吨，同时单位综合能耗 +1.3% 提示下一阶段能效攻坚重点。配图 `fuxing_train_closing.jpg` 全出血暗调收束。
- **Images (binding)**: fuxing_train_closing.jpg
- **Composition**: 全出血深调复兴号母版 + 宽幅深海蓝渐变遮罩，左侧主标与出处落款，右侧三条带朱红/钢蓝/青绿序号竖线的结构化结论栏。

## Forbidden

- No AI-generated images (user)
- No SVG or XML comment fragments inside visible labels or text elements (user)
