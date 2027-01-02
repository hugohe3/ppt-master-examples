<!-- ppt-master-schema: design-spec/v1 -->
# 柔性电子皮肤与鲜果抓取基金答辩 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 柔性电子皮肤与鲜果抓取基金答辩 |
| Canvas Format | ppt169 1280 × 720 |
| Page Count | 10 |
| Primary Language | zh-CN |
| Target Audience | 传感器、机器人和农业工程领域的基金评审专家 |
| Communication Intent | 从已发表的抓取实验找出测力误差可能影响的环节，论证联合标定和力控实验的必要性。 |
| Desired Audience Outcome | 评审能解释假设、分辨已有证据与拟研究内容，并判断实验能否证伪假设。 |
| Core Message / Ask / Action | 拟检验温度与指尖曲率联合标定能否减少误判，并使抓取力保持在防滑下限和损伤上限之间。 |
| Delivery Context | 约八分钟基金申请现场答辩示例 |
| Artifact Afterlife | 复核原图与实验设计，替换为真实申请材料 |
| Reading Mode | balanced |
| Content Strategy | balanced。原文数据署名，拟设变量和样本量单独标注。 |
| Design Style | 实验对照式答辩，自由设计，参考用户两张样图 |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — delegated recommendation |
| Custom Animations | enabled — delegated recommendation |
| Narration Audio | disabled — delegated recommendation |
| Created Date | 2026-12-23 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | ppt169 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 42 px each side, chapter tab and background may bleed |
| Content Area | 1196 × 630 plus title and attribution hierarchy |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode Behavior**: 用真实的失败个例和逐果统计定位疑问。前三组论文证据分别解释力、软硬和摩擦。提出尚待检验的假设，再以校准、控制和独立验证三项研究回应。
- **Visual style**: custom
- **Visual Style Behavior**: 延用样图的浓蓝章号、粗黑体标题、短引导句与醒目的红色关键信息。论文子图和结论紧邻。实测曲线页按实验对照并置，假设页绕指尖主图组织两类扰动，收束页回到一颗果实。白底、窄缝、浅蓝细线与深蓝结论横带贯穿。
- **Theme**: 以触觉传感器两层结构及机械指的弧形接触面为形态线索。
- **Tone**: 具体、克制，能追溯图号及试验条件。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FFFFFF | 论文底色 |
| Secondary background | #EAF4FC | 关联条件 |
| Primary | #00578D | 标题和论断 |
| Accent | #B5121B | 风险、关键数值与问题 |
| Secondary accent | #007A92 | 测量与控制 |
| Body text | #152536 | 正文 |
| Secondary text | #405F76 | 注解 |
| Divider | #A6BDCD | 分隔线 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 粗黑 | Microsoft YaHei | Arial | sans-serif |
| Body | 现代黑体 | Microsoft YaHei | Arial | sans-serif |

- **Title stack**: Microsoft YaHei, Arial, sans-serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 22 |
| Title | 40 |
| Subtitle | 28 |
| Lead | 24 |
| Annotation | 18 |
| Footnote | 14 |
| Display | 56 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 章号与议题、关键判断、实证子图、结论及可核查的图号来源。
- **Composition tendency**: 以论文实验原图作为视觉锚点，穿插对照、中心辐射和时序。
- **Cross-page continuity**: 正文统一标题和来源位置，问题页转向假设，图注区分文献与拟议方案。
- **Spacing posture**: 紧凑、分组清晰，给坐标轴留足边界。
- **Spacing anchors**: page margin 42 px, block gap 14 px, column gutter 20 px, corner radius 4 px, body leading 32 px.

## VI. Icon Usage Specification

- **Primary bundled library**: none
- **Icon identity**: none

| Icon Path | Suitable Scenarios |
| --- | --- |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | chart | horizontal_bar_chart | 补充表 S4 中各类失败次数 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qiu_2024_bimodal_haptics_adp0348_p2_0.jpeg | 1402×1920 | 0.73 | P06 仿生触觉 | Paper figure | | adaptive | user | Existing | 图1B，手指与电子皮肤 | | local |
| Qiu_2024_bimodal_haptics_adp0348_p4_1.jpeg | 1283×1920 | 0.67 | P03、P10 双层单元 | Paper figure | | adaptive | user | Existing | 图2的分层结构和响应 | | local |
| Qiu_2024_bimodal_haptics_adp0348_p6_2.jpeg | 1348×1920 | 0.70 | P04、P09 轻敲和角度对照 | Paper figure | | adaptive | user | Existing | 图3，鲜葡萄和八种材料 | | local |
| Qiu_2024_bimodal_haptics_adp0348_p7_3.jpeg | 1188×1920 | 0.62 | P05 纹理与摩擦 | Paper figure | | adaptive | user | Existing | 图4的织物与摩擦系数 | | local |
| Qiu_2024_bimodal_haptics_adp0348_p10_5.jpeg | 1525×1920 | 0.79 | P01、P02、P05、P08、P09、P10 采摘 | Paper figure | | adaptive | user | Existing | 图6A–D，采摘现场与信号 | | local |
| Qiu_2024_supplement_adp0348_p8_2.png | 1299×326 | 3.98 | P03、P07 模拟 | Paper figure | | no-crop | user | Existing | 图S3，2 N电势分布 | | local |
| Qiu_2024_supplement_adp0348_p11_5.png | 1387×579 | 2.40 | P03 力分辨 | Paper figure | | no-crop | user | Existing | 图S6 标准值对照 | | local |
| Qiu_2024_supplement_adp0348_p13_7.png | 1269×696 | 1.82 | P07 重复性 | Paper figure | | no-crop | user | Existing | 图S8 循环 | | local |
| Qiu_2024_supplement_adp0348_p15_9.png | 1429×1031 | 1.39 | P07 角度标定 | Paper figure | | adaptive | user | Existing | 图S10 三角度测量 | | local |
| Qiu_2024_supplement_adp0348_p16_10.png | 1429×1010 | 1.41 | P06 温度 | Paper figure | | adaptive | user | Existing | 图S11 变温实验 | | local |
| Qiu_2024_supplement_adp0348_p17_11.png | 1430×999 | 1.43 | P06 曲面 | Paper figure | | adaptive | user | Existing | 图S12 曲面实验 | | local |
| Qiu_2024_supplement_adp0348_p18_12.png | 1430×1047 | 1.37 | P07 弯曲解耦 | Paper figure | | adaptive | user | Existing | 图S13 标准值与估计 | | local |

## IX. Content Outline

### Part 1: 抓取难题与文献证据

#### Slide 01 - 申请题目

- **Audience move**: 从采摘场景联想到两种受力约束。
- **Relationships**: link 电子皮肤与机械手采摘，contrast 压伤与滑脱。
- **Title**: 面向鲜果无损采摘的柔性电子皮肤
- **Core message**: 研究变温和弯曲安装下的三维测力与自适应抓取。
- **Content**: 基金申请答辩示例。论文为研究依据，后续研究为拟议方案。展示白草莓采摘步骤。
- **Cover impact**: 夹持力如何兼顾防滑与防压伤，机械手照片和动作图引题。
- **Images**: 图6A、B，Qiu_2024_bimodal_haptics_adp0348_p10_5.jpeg
- **Hyperlinks**: 论文 https://doi.org/10.1126/sciadv.adp0348
- **Fact IDs**: F001, F003, F030

#### Slide 02 - 立项依据

- **Audience move**: 从笼统成功率转向分类检验。
- **Relationships**: membership 18次失败中识别、破裂和滑脱三类，contrast 反馈条件。
- **Title**: 白草莓采摘中的三类失败
- **Core message**: 识别失败占三分之二，识别和抓取必须分开评价。
- **Content**: 表S4有16组101颗，其中58熟43未熟。83次判断及采摘任务成功，82.18%并非无损率。12次识别错误，5次破裂，1次滑脱，不能推断原因。
- **Visualization**: chart/horizontal_bar_chart
- **Native-ready**: failure-counts=yes
- **Images**: 图6B，Qiu_2024_bimodal_haptics_adp0348_p10_5.jpeg
- **Motion suggestion**: 从上页的采摘动作转到失败计数。
- **Fact IDs**: F030, F033, F037

#### Slide 03 - 感知原理

- **Audience move**: 分辨两种敏感层各自的测量任务。
- **Relationships**: contrast 动态与静态通道，link 四路响应至三维力。
- **Title**: 压电与压阻双层如何分辨三维力
- **Core message**: 法向和剪切载荷有不同的四通道响应。
- **Content**: 28 μm压电层捕捉碰触，102 μm压阻层记录持续受力。2 N电势模拟。对标准力法向与剪切辨别准确率分别92.8%、92.9%。
- **Images**: Qiu_2024_bimodal_haptics_adp0348_p4_1.jpeg, Qiu_2024_supplement_adp0348_p8_2.png, Qiu_2024_supplement_adp0348_p11_5.png
- **Fact IDs**: F006, F007, F010, F012, F017, F039

#### Slide 04 - 防压伤上限

- **Audience move**: 了解载荷如何随软硬度而变。
- **Relationships**: order 轻敲、初分、加载、校正，contrast 葡萄夹破与夹稳。
- **Title**: 从轻敲分档到斜向接触校正
- **Core message**: 接触角会影响软硬判断。
- **Content**: 八种材料，1 N和10 Hz轻敲，A至D档分配0.5、2、5、10 N。鲜葡萄单例中一维2 N夹破，三维校正15°后0.5 N夹稳。
- **Images**: 图3，Qiu_2024_bimodal_haptics_adp0348_p6_2.jpeg
- **Fact IDs**: F022, F023, F024, F036, F039

#### Slide 05 - 防滑下限

- **Audience move**: 能把纹理分类和摩擦估计分开。
- **Relationships**: contrast 分类与定量，order 预压、敲击、滑动与抓持。
- **Title**: 从滑动信号估计防滑所需的夹持力
- **Core message**: 同一颗果实需要独立估计软硬和摩擦。
- **Content**: 15类织物识别92.17%，8种材料摩擦误差在10%内。一次白草莓抓取中敲击147 mV对应C档上限5 N，滑速12.76 mm/s，摩擦系数0.72，初始2.16 N，稳定时法向2.37 N、剪切1.66 N。
- **Images**: Qiu_2024_bimodal_haptics_adp0348_p7_3.jpeg, Qiu_2024_bimodal_haptics_adp0348_p10_5.jpeg
- **Fact IDs**: F026, F027, F031, F032

### Part 2: 科学问题与研究方案

#### Slide 06 - 科学问题

- **Audience move**: 意识到受力与传感输出之间的对应关系会变。
- **Relationships**: link 温度和曲率共同影响标定，contrast 分项表征和联合假设。
- **Title**: 温度和指尖曲率会怎样改变测力结果
- **Core message**: 待检验的假设是温度与弯曲安装的共同影响会改变力估计。
- **Content**: 文献在25、35、45 °C和三种安装状态分别测量输出，比较斜向和曲面实验的90.5%、86.9%，不作因果差值。拟研究交互项。
- **Images**: Qiu_2024_bimodal_haptics_adp0348_p2_0.jpeg, Qiu_2024_supplement_adp0348_p16_10.png, Qiu_2024_supplement_adp0348_p17_11.png
- **Fact IDs**: F006, F020, F021, F038

#### Slide 07 - 研究内容一

- **Audience move**: 了解联合补偿的检验方法。
- **Relationships**: order 加载、建模、独立留出测试，contrast 固定、分项、联合模型。
- **Title**: 温度与曲率联合标定
- **Core message**: 用未参与拟合的器件检验联合模型是否降低误差。
- **Content**: 拟正交交叉三温度、三曲面、三角度，2 N标准加载。整件留出，对比三种模型的法向与剪切误差，结合1 N循环条件检验漂移。
- **Images**: Qiu_2024_supplement_adp0348_p15_9.png, Qiu_2024_supplement_adp0348_p18_12.png, Qiu_2024_supplement_adp0348_p13_7.png, Qiu_2024_supplement_adp0348_p8_2.png
- **Fact IDs**: F019, F020, F038, F039
- **Data class**: scenario

#### Slide 08 - 研究内容二

- **Audience move**: 能复述稳定、加力、退出三种动作。
- **Relationships**: link 损伤和滑移阈值共同确定动作，order 轻敲、微滑、调节。
- **Title**: 按损伤和滑移阈值调节夹持力
- **Core message**: 拟通过独立压缩和滑移实验决定力的可用区间，失去余量时退出重抓。
- **Content**: 由轻敲与压缩试验估计损伤上限，由微滑估计防滑下限，裕量不足时重抓，单果文献记录只作示例。
- **Images**: Qiu_2024_bimodal_haptics_adp0348_p10_5.jpeg
- **Fact IDs**: F003, F031, F032
- **Data class**: scenario

#### Slide 09 - 研究内容三

- **Audience move**: 看到分组与盲评如何隔离控制增益。
- **Relationships**: contrast 三个实验组，order 成熟判别、采摘、延迟验伤。
- **Title**: 分开检验成熟度识别与抓取损伤
- **Core message**: 拟将识别结果、压伤和滑脱按独立分母报告。
- **Content**: 拟按批次、成熟度分层随机，三组各120颗作为先导规模，独立果实、固定算法。识别按所有果实，损伤按实际夹持且24小时观察的果实；滑脱和拒抓单列。用盲评及区间说明不确定性。
- **Images**: Qiu_2024_bimodal_haptics_adp0348_p6_2.jpeg, Qiu_2024_bimodal_haptics_adp0348_p10_5.jpeg
- **Fact IDs**: F030, F037
- **Data class**: scenario

#### Slide 10 - 预期成果

- **Audience move**: 可按假设和产物评价项目价值。
- **Relationships**: order 三年任务，link 每个阶段和停止条件。
- **Title**: 三年研究计划与验收依据
- **Core message**: 先验证测力改善，再验证其能否减少误判与损伤。
- **Content**: 依次形成标定数据、控制程序与独立盲评数据，若交互项无增益保留分项补偿，若损伤改善伴随滑脱增加则拒绝宣称有效。注明原始论文。
- **Closing impact**: 可复核的条件和判断标准。
- **Images**: Qiu_2024_bimodal_haptics_adp0348_p4_1.jpeg, Qiu_2024_bimodal_haptics_adp0348_p10_5.jpeg
- **Hyperlinks**: 论文 https://doi.org/10.1126/sciadv.adp0348
- **Fact IDs**: F001, F006, F030
- **Data class**: scenario

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 讲明因果边界和条件，用论文事实引出可检验的项目假设，说明建议试验参数的依据与局限。
- **Total duration**: 约八分钟
- **Notes style**: 面向跨专业评审的口语化学术答辩
- **Presentation purpose**: 论证变温曲面测力和鲜果自适应抓取值得研究的理由。
