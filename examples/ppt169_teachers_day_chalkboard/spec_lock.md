<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 中小学与高校师生、家长及校园文化活动参与者，熟悉教师节日期但较少系统了解四次日期变迁、1985 年立法动议与全国教师队伍结构
- objective: 以教室黑板报的温情叙事，沿“节日是怎么来的 → 今天有多少老师 → 尊师传统与致敬”三条主线讲清第 42 个教师节的历史脉络、教育部 2025 统计事实与古籍原典 / 观众读完能准确说出 9 月 10 日设节缘由与四次日期演变，看清全国 1,870.10 万专任教师的规模与学历口径，并在不放假的教师节用真诚日常小事致敬老师
- core_message: 九月十日不是放假的日子，而是一代代师者与 1,870.10 万专任教师共同写下的校园节日；在日常课堂里用具体真诚的致谢守住尊师重教风尚
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 13

## mode
- mode: narrative

## visual_style
- visual_style: chalkboard

## colors
- bg: #1B3128
- secondary_bg: #233D32
- primary: #F2C96B
- accent: #E88D72
- secondary_accent: #89C4D8
- text: #F3F1E6
- secondary_text: #DDD9C8
- divider: #4C6B5E

## typography
- title_family: KaiTi, Georgia, serif
- body_family: Microsoft YaHei, Arial, sans-serif
- body: 20
- title: 38
- subtitle: 24
- annotation: 16
- font_family: Microsoft YaHei, Arial, sans-serif

## icons
- library: tabler-outline
- inventory: tabler-outline/calendar, tabler-outline/school, tabler-outline/book-2, tabler-outline/pencil, tabler-outline/bulb, tabler-outline/gavel, tabler-outline/award, tabler-outline/users, tabler-outline/chart-bar, tabler-outline/certificate, tabler-outline/world, tabler-outline/snowflake, tabler-outline/quote, tabler-outline/heart, tabler-outline/mail, tabler-outline/sparkles, tabler-outline/clock, tabler-outline/message-2
- stroke_width: 2

## images
- image_01: images/cover_chalkboard_bg.jpg | source=user | crop=adaptive
- image_02: images/art_podium.png | source=user | crop=no-crop
- image_03: images/art_eraser_chalk.png | source=user | crop=no-crop
- image_04: images/art_desk_lamp.png | source=user | crop=no-crop
- image_05: images/art_globe_books.png | source=user | crop=no-crop
- image_06: images/art_snow_gate.png | source=user | crop=no-crop
- image_07: images/art_carnation_card.png | source=user | crop=no-crop

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: dense
- P05: dense
- P06: dense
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
- P10: table/comparison_matrix

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Never print internal fact IDs (F001–F099) or source filenames in any slide SVG, table cell, or speaker note (user)
- Never generate or replace images with AI — reuse only the 7 existing chalkboard assets (user)
- Never alter "受业" to "授业" when quoting Han Yu's 《师说》 (user)
- Never merge preschool junior-college+ (96.05%) or secondary-vocational dual-qualified (57.49%) ratios into the 4-tier bachelor+ bar chart (user)
