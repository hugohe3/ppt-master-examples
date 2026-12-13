<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 中小学师生、到校家长与关注教育的公众，以及校园教师节主题活动与黑板报策划组织者
- objective: 以教室黑板报体例讲清我国教师节四次改期至 1985 年定于 9 月 10 日的立法脉络、全国 1870.10 万专任教师的统计面貌、世界教师日与古籍尊师原典，使听众能准确复述由来与口径并向一位具体老师表达具体谢意
- core_message: 我国教师节历经四次改期，于 1985 年经第六届全国人民代表大会常务委员会第九次会议定于 9 月 10 日；2026 年迎来第 42 个教师节，全国 1870.10 万专任教师正托举 28040.43 万在校生
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: narrative, instructional
- mode_behavior: 全卷叙事主轴循 narrative 起承转合推进，从设节悬念与四次改期步入 44 天立法接力，借“擦净旧板书”幕间页转入 2025 年 1870.10 万专任教师数据实像，再拓展至世界图谱、古籍原典与寄语收束；各内容页内部循 instructional 原则进行有序分解、分栏对照与口径显性标示。

## visual_style
- visual_style: chalkboard

## colors
- background: #1B3127
- secondary_bg: #14251E
- primary: #F4F1E8
- accent: #F2C864
- secondary_accent: #8EC6D6
- body_text: #F4F1E8
- secondary_text: #C5D0C8
- divider: #466155
- chalk_coral: #E6867C
- chalk_mint: #9FD0C0
- surface: #233D31
- grid: #314D40
- block_shade: #172B22
- image_rendering: chalkboard

## typography
- font_family: "Microsoft YaHei", Arial, sans-serif
- title_family: KaiTi, Cambria, serif
- body_family: "Microsoft YaHei", Arial, sans-serif
- quote_family: KaiTi, "Times New Roman", serif
- data_family: "Trebuchet MS", "Microsoft YaHei", sans-serif
- annotation_family: "Microsoft YaHei", Arial, sans-serif
- display_family: KaiTi, Cambria, serif
- display: 68
- data: 54
- title: 40
- subtitle: 28
- quote: 28
- lead: 26
- body: 22
- annotation: 18
- footnote: 14

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/chalkboard-teacher, tabler-outline/school, tabler-outline/pencil, tabler-outline/book-2, tabler-outline/calendar-event, tabler-outline/quote, tabler-outline/award, tabler-outline/users-group, tabler-outline/star, tabler-outline/bulb, tabler-outline/world, tabler-outline/snowflake, tabler-outline/mail-heart, tabler-outline/scale, tabler-outline/certificate, tabler-outline/checklist

## images
- p01_bg: images/cover_chalkboard_bg.jpg | source=ai | crop=adaptive
- p01_podium: images/art_podium.png | source=slice | crop=no-crop
- p06_lamp: images/art_desk_lamp.png | source=slice | crop=no-crop
- p07_eraser: images/art_eraser_chalk.png | source=slice | crop=no-crop
- p10_globe: images/art_globe_books.png | source=slice | crop=no-crop
- p11_snow: images/art_snow_gate.png | source=slice | crop=no-crop
- p13_carnation: images/art_carnation_card.png | source=slice | crop=no-crop

## page_rhythm
- P01: anchor
- P02: breathing
- P03: dense
- P04: dense
- P05: dense
- P06: breathing
- P07: anchor
- P08: dense
- P09: dense
- P10: dense
- P11: breathing
- P12: dense
- P13: anchor

## page_visualizations
- P04: table/record_table
- P08: chart/column_chart
- P09: chart/horizontal_bar_chart
- P10: table/record_table

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Never invent figures or smooth over scope caveats (user)
- NEVER target `data-pptx-replace-with="chart/table"` containers (user)
