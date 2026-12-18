<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: ppt169

## communication
- primary_language: zh-CN
- audience: 博物馆策展人、艺术设计从业者与文化美学爱好者；关注视觉语言、保护科学与可迁移的东方设计方法
- objective: 以“审美势能→机制解释→修复与数据解法→设计转译”的完整叙事，讲清敦煌的色彩、构图与千年修复密码，并形成可会后查阅的文化美学手册
- core_message: 敦煌莫高窟的千年之美，是矿物色谱、流动构图与克制修复共同守住的秩序；理解它的色彩与时间，才能让文明继续呼吸
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: narrative, instructional
- mode_behavior: 以叙事弧线牵引——先建立“千年画廊”的审美势能，再以“变色谜案”制造认知转折，随后用病害、修复、双轨保护与十年数据给出解释和出路；中后段切换为教学式拆解（五步闭环、三条启示、三组转译规则），每页收束为一个可带走的知识单元。

## visual_style
- visual_style: custom
- visual_style_references: editorial, ink-wash
- visual_style_behavior: 以杂志编辑设计为骨——十二栏网格、发丝线、题眉、超大衬线标题、拉引句与非对称分栏；以新中式水墨的物质克制为气——暖纸底、墨青重色、大留白、细笔触弧线与单点朱砂印章；真实壁画照片作为“墨与色”的视觉证据嵌入版式，不重复卡片网格，不用投影堆叠；数据与图表保持现代编辑精度。

## colors
- background: #F3EDE2
- secondary_bg: #E7DDCB
- primary: #1C3035
- accent: #A8432B
- secondary_accent: #2F6078
- body_text: #25302F
- secondary_text: #60625B
- divider: #CFC2AE
- dark_bg: #132327
- dark_panel: #1D3338
- light_surface: #F9F5EC
- on_dark: #F3EDE2
- on_dark_muted: #A9B4AE
- accent_soft: #D68B6F
- gold: #B98E4A
- gold_ink: #7E5C24
- malachite: #447A67
- red_ochre: #A8432B
- lead_black: #2B2522
- tint_red: #EAD8CF
- tint_blue: #DCE5E6
- tint_green: #DEE6DD
- tint_gold: #EFE3CC
- status_high: #B45F37
- status_mid: #B98E4A
- status_low: #6D7B73
- muted: #8A8C82

## typography
- font_family: Arial, Microsoft YaHei
- title_family: Georgia, SimSun
- body_family: Arial, Microsoft YaHei
- hero_stat_family: Georgia, SimSun
- section_num_family: Georgia, SimSun
- pull_quote_family: Georgia, SimSun
- cover_title: 92
- hero_stat: 88
- section_num: 64
- pull_quote: 30
- title: 40
- subtitle: 24
- body: 22
- body_compact: 19
- annotation: 16
- label: 14
- footnote: 11
- page_number: 12

## icons
- library: tabler-outline
- stroke_width: 1.5
- inventory: tabler-outline/building-monument, tabler-outline/mountain, tabler-outline/palette, tabler-outline/droplet, tabler-outline/flask-2, tabler-outline/microscope, tabler-outline/scan-eye, tabler-outline/temperature, tabler-outline/sun, tabler-outline/wind, tabler-outline/vaccine, tabler-outline/bandage, tabler-outline/brush, tabler-outline/database, tabler-outline/clock, tabler-outline/cloud, tabler-outline/camera, tabler-outline/users, tabler-outline/chart-line, tabler-outline/trending-up, tabler-outline/alert-triangle, tabler-outline/shield-check, tabler-outline/route, tabler-outline/feather, tabler-outline/leaf, tabler-outline/layers-subtract, tabler-outline/compass, tabler-outline/checklist, tabler-outline/book-2, tabler-outline/refresh

## images
- cave428_apsaras.jpg: images/cave428_apsaras.jpg | source=web | crop=adaptive
- cave217_lotus.jpg: images/cave217_lotus.jpg | source=web | crop=adaptive
- cave257_deer.jpg: images/cave257_deer.jpg | source=web | crop=adaptive
- cave220_officials.jpg: images/cave220_officials.jpg | source=web | crop=adaptive
- cave156_battle.jpg: images/cave156_battle.jpg | source=web | crop=adaptive
- cave220_ceiling.jpg: images/cave220_ceiling.jpg | source=web | crop=adaptive
- cave96_exterior.jpg: images/cave96_exterior.jpg | source=web | crop=adaptive

## page_visualizations
- P04: chart/donut_chart
- P06: table/record_table
- P09: chart/dual_axis_line_chart

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: dense
- P05: breathing
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: anchor
- P11: dense
- P12: anchor

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
