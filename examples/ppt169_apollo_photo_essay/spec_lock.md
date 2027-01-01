<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 对太空史有兴趣但非专业航空航天背景的中文观众，知道“阿波罗登月”与一两张名照，但不清楚 1968–1972 四年里的关键转折、拍摄者与时间线
- objective: 用真实 NASA 公有领域照片与精确的档案数字串起 1968–1972 四年时间线，使观众能复述绕月、登月、遇险返航与地质收官四个关键节点、说出名照的拍摄者与时刻，并感受人类离开月面已逾半个世纪的分量
- core_message: 从 1968 年 12 月 21 日到 1972 年 12 月 19 日，1,459 天，人类九次飞抵月球、六次成功落月、十二人走过月面，带回 382 公斤月岩，随后再未重返
- consumption_mode: presentation

## mode
- mode: custom
- mode_references: narrative
- mode_behavior: 以 situation → tension → resolution 贯通四年——1968 设下赌注、1969 兑现承诺、1970 危机与奇迹返航、1971–1972 从插旗迈向野外地质考察并沉静收束；每一页标题都是推动故事前进的完整句子而非静态标签；以具体人物、UTC 时刻、镜头与月岩重量为叙事抓手，拒绝空泛口号。

## visual_style
- visual_style: custom
- visual_style_references: photo-editorial
- visual_style_behavior: 档案暗房画册美学——10 幅真实 NASA 照片构成全册视觉脊椎，文字只做指认、计数、引言与精确图注；摒弃一切 SaaS 卡片、装饰图标与浮夸投影，只保留发丝细线、锈橙章节编号、等宽胶片档案编号与必要的方向性暗房渐变 scrim。构图在满版 L 形暗空文字区、跨明暗交界大标题、右侧竖向 70mm 胶片视窗、带聚焦放大镜的月壤特写、高反差单色暗房印样、无照片时的精准暗房出版排印/轨道制图/原生数据账本之间有节奏轮换，相邻两页绝不重复同一构图。

## colors
- background: #0B0E11
- secondary_bg: #161A20
- primary: #E9E4D9
- accent: #D2622B
- secondary_accent: #6E7B8A
- body_text: #DAD5CA
- secondary_text: #98A0A9
- divider: #39414A
- scrim: #06080B
- surface: #1E242B

## typography
- font_family: Source Serif 4, Noto Serif SC / Inter, Noto Sans SC
- title_family: Times New Roman, SimSun
- body_family: Arial, Microsoft YaHei
- display_family: Times New Roman, SimSun
- code_family: Consolas, Microsoft YaHei
- display: 76
- title: 50
- subtitle: 34
- body: 28
- annotation: 22
- footnote: 18
- code: 18

## icons
- library: none
- inventory: none

## page_rhythm
- P01: anchor
- P02: breathing
- P03: dense
- P04: breathing
- P05: breathing
- P06: dense
- P07: breathing
- P08: dense
- P09: breathing
- P10: breathing
- P11: dense
- P12: anchor
- P13: anchor

## pptx_structure
- mode: flat

## page_visualizations
- P11: table/record_table

## images
- p01: images/01_launch.jpg | source=web | crop=adaptive
- p02: images/02_earthrise.jpg | source=web | crop=adaptive
- p04: images/03_ladder.jpg | source=web | crop=adaptive
- p05: images/04_visor.jpg | source=web | crop=adaptive
- p06: images/05_bootprint.jpg | source=web | crop=adaptive
- p07: images/06_apollo13_sm_mono.jpg | source=web | crop=adaptive
- p09: images/07_irwin_rover.jpg | source=web | crop=adaptive
- p10: images/08_schmitt_boulder.jpg | source=web | crop=adaptive
- p12: images/09_blue_marble.jpg | source=web | crop=adaptive
- p13: images/10_apollo11_liftoff.jpg | source=web | crop=adaptive

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- 不生成 AI 图冒充照片 (user)
- 不要把多种处理叠在同一张上 (user)
- 不为原生降级 (user)
