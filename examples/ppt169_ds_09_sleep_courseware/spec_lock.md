<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: ppt169

## communication
- primary_language: zh-CN
- audience: 本科生与研究生通识选修课学生
- objective: 以温柔夜航的互动课堂叙事，先纠正“睡眠=待机”的误解，再用睡眠周期、双进程节律、48 小时记忆实验、睡前五步闭环、六大误区对照与学习四象限建立可迁移的睡眠学习框架，最终收束为三句可执行的睡眠处方。
- core_message: 睡眠不是大脑关机，而是记忆写入、代谢清除与创意情绪重组的主动过程；守住完整夜间睡眠与固定起床锚点，远比熬夜刷题或次日补觉更能保住学习成果。
- consumption_mode: balanced

## mode
- mode: instructional

## visual_style
- visual_style: soft-rounded

## colors
- background: #FBF7F0
- secondary_bg: #F1ECF8
- primary: #4F6F8F
- accent: #8B79C2
- accent_text: #5E4B98
- secondary_accent: #EEB07E
- secondary_accent_text: #9A5A22
- body_text: #27364A
- secondary_text: #667085
- divider: #E7DED1
- primary_deep: #3E5873
- primary_tint: #E4EEF5
- lavender_tint: #EBE5F7
- peach_tint: #FBEBDD
- sage: #79A58F
- sage_text: #3E6B58
- sage_tint: #E5F0EA
- rose: #D98073
- rose_text: #A84F45
- rose_tint: #F8E3DF
- sun: #F2C56B
- stage_n1: #477C92
- stage_n2: #3F6488
- stage_n3: #35466E
- stage_rem: #7C67B5
- on_primary: #FFFFFF
- white: #FFFFFF
- image_rendering: flat

## typography
- font_family: Calibri, Microsoft YaHei
- title_family: Trebuchet MS, Microsoft YaHei
- body_family: Calibri, Microsoft YaHei
- hero_stat_family: Trebuchet MS, Microsoft YaHei
- section_num_family: Trebuchet MS, Microsoft YaHei
- stat_display_family: Trebuchet MS, Microsoft YaHei
- stat_num_family: Trebuchet MS, Microsoft YaHei
- data_family: Calibri, Microsoft YaHei
- cover_title: 64
- hero_stat: 96
- section_num: 48
- stat_display: 64
- stat_num: 48
- stat_medium: 36
- title: 40
- subtitle: 26
- lead: 24
- card_title: 24
- body: 22
- body_compact: 19
- table_data: 18
- annotation: 16
- chart_label: 15
- label: 14
- footnote: 12
- page_number: 12

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/moon-stars, tabler-outline/moon, tabler-outline/brain, tabler-outline/zzz, tabler-outline/bed, tabler-outline/wave-sine, tabler-outline/droplet, tabler-outline/sun, tabler-outline/sun-low, tabler-outline/alarm, tabler-outline/coffee, tabler-outline/coffee-off, tabler-outline/cup, tabler-outline/bath, tabler-outline/notebook, tabler-outline/lamp, tabler-outline/device-mobile, tabler-outline/clock, tabler-outline/temperature, tabler-outline/salad, tabler-outline/music, tabler-outline/ball-football, tabler-outline/book-2, tabler-outline/pencil, tabler-outline/heart, tabler-outline/sparkles, tabler-outline/target-arrow, tabler-outline/target, tabler-outline/help-circle, tabler-outline/confetti, tabler-outline/rotate, tabler-outline/list-check, tabler-outline/bulb

## images
- cover_sleep_brain.png: images/cover_sleep_brain.png | source=ai | crop=no-crop
- closing_sleep_ritual.png: images/closing_sleep_ritual.png | source=ai | crop=no-crop

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: breathing
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: breathing
- P11: anchor

## page_visualizations
- P03: chart/donut_chart
- P05: chart/dual_axis_line_chart
- P06: chart/grouped_bar_chart
- P08: table/comparison_matrix

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- 禁止启动确认页面或中途停下来等待用户确认 (user)
- 禁止用静态图片或普通 SVG 形状替代真实原生可编辑 Excel 图表与 PowerPoint 原生表格 (user)
