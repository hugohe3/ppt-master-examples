<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 对中国古代水利工程、地理构造与现代灌区运行感兴趣的科普与专业演讲受众
- objective: 以水工工程图纸（DWG-01 至 DWG-14）视角拆解都江堰的选址成因、三件套水力学机理、岁修维护制度与两千年延续至今的现代灌溉实绩 / 理解都江堰并非靠拦河高坝，而是顺应水势、三件协同并辅以年度岁修制度，才能持续运行两千余年至今
- core_message: 它给出的答案不是更高的坝，而是把顺应水势的做法，固定成每年都要做的事。
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 14

## mode
- mode: instructional

## visual_style
- visual_style: blueprint

## colors
- bg: #0E1B2B
- secondary_bg: #132438
- primary: #38BDF8
- accent: #F59E0B
- secondary_accent: #2DD4BF
- text: #F1F5F9
- secondary_text: #94A3B8
- divider: #263D57

## typography
- title_family: Arial, Microsoft YaHei
- body_family: Arial, Microsoft YaHei
- code_family: Consolas, Microsoft YaHei
- body: 20
- title: 38
- subtitle: 26
- annotation: 16
- font_family: Arial, Microsoft YaHei

## icons
- library: tabler-outline
- inventory: tabler-outline/arrow-right, tabler-outline/external-link, tabler-outline/hand-click, tabler-outline/droplet, tabler-outline/ripple, tabler-outline/mountain, tabler-outline/ruler-2, tabler-outline/calendar, tabler-outline/award, tabler-outline/world, tabler-outline/compass, tabler-outline/tools, tabler-outline/shield, tabler-outline/chart-line
- stroke_width: 1.5

## images
- image_01: images/dujiangyan_channel_scene.jpg | source=user | crop=adaptive
- image_02: images/dujiangyan_weir_aerial.jpg | source=user | crop=adaptive

## page_rhythm
- P01: anchor
- P02: anchor
- P03: breathing
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: breathing
- P09: dense
- P10: dense
- P11: dense
- P12: dense
- P13: dense
- P14: anchor

## page_visualizations
- P04: table/record_table
- P05: chart/stacked_bar_chart
- P11: chart/line_chart
- P12: table/record_table

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated or newly fetched external images — reuse only the two provided project photographs (user)
- Never use missing-glyph-risk arrow characters such as `↗`, `↘`, `▸`, or `➔` (user)
- No text_bounds_overflow or 1-character CJK orphan wraps in tables or labels (user)
