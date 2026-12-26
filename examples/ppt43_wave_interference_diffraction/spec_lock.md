<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- format: PPT 4:3
- viewBox: 0 0 1024 768

## communication
- primary_language: zh-CN
- audience: 高中物理选修课学生，已掌握机械波基础概念，正学习波的干涉、衍射与光的波动性
- objective: 从水波到光波分步讲授波的叠加、干涉、衍射与三大光学实证，使学生能用路程差和波长关系解题并完成课堂互动练习
- core_message: 干涉与衍射是波独有的标志，光能发生干涉与衍射证明光具有波动性
- consumption_mode: balanced

## mode
- mode: instructional

## visual_style
- visual_style: chalkboard

## colors
- background: #1F3D33
- secondary_bg: #173028
- primary: #F3EFE4
- accent: #F6D77A
- secondary_accent: #9DDCE6
- body_text: #F3EFE4
- secondary_text: #B9C2B4
- divider: #3B5E50
- negative: #F4A9A3
- block_shade: #26493D

## typography
- font_family: Microsoft YaHei, Segoe UI, sans-serif
- title_family: KaiTi, Cambria, serif
- body_family: Microsoft YaHei, Segoe UI, sans-serif
- display_family: KaiTi, Cambria, serif
- data_family: Segoe UI, Microsoft YaHei, sans-serif
- cover_title: 72
- chapter_title: 48
- display: 96
- title: 40
- subtitle: 26
- lead: 24
- body: 20
- annotation: 16
- footnote: 14

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/school, tabler-outline/chalkboard, tabler-outline/wave-sine, tabler-outline/bulb, tabler-outline/history, tabler-outline/eye, tabler-outline/aperture, tabler-outline/sparkles, tabler-outline/pencil, tabler-outline/hand-click, tabler-outline/circle-check, tabler-outline/help

## images
- p06: images/ripple_interference.jpg | source=web | crop=no-crop
- p14a: images/young_sketch.jpg | source=web | crop=no-crop
- p14b: images/double_slit_fringes.jpg | source=web | crop=adaptive
- p15: images/single_slit_diffraction.jpg | source=web | crop=no-crop
- p16: images/arago_spot.jpg | source=web | crop=no-crop
- p17: images/soap_bubble_film.jpg | source=web | crop=adaptive

## page_visualizations
- P15: chart/line_chart
- P18: table/comparison_matrix

## page_rhythm
- P01: anchor
- P02: anchor
- P03: anchor
- P04: dense
- P05: anchor
- P06: breathing
- P07: dense
- P08: dense
- P09: dense
- P10: anchor
- P11: dense
- P12: dense
- P13: anchor
- P14: dense
- P15: dense
- P16: breathing
- P17: dense
- P18: dense
- P19: dense
- P20: anchor

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
