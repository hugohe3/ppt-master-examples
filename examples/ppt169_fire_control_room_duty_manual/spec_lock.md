<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 新上岗消防控制室值班员（持证监控操作员）
- objective: 内部岗前与在岗实操培训手册，用一条可推导的四级判断轴统合分散的消防国家标准与法律规范 / 值班员能够依据四级判断轴按序处置火警信号、严守自动控制状态、完成交接班核查与台账归档
- core_message: 机制先于条文——守住自动状态、按四级判断轴快速核实与联动、落实现场与记录双闭环
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 16

## mode
- mode: custom
- mode_behavior: Open every section with a judgeable-sentence conclusion, then explain the mechanism before stating rules — break down, expand, apply. Keep one vertical four-section judgment axis through the whole deck so every page shows where on the axis the operator stands and links rules back to mechanism pages.
- mode_references: instructional, pyramid

## visual_style
- visual_style: custom
- visual_style_behavior: Strict-grid dark-field technical manual. Square hairline-stroked boxes (`rx=0`, no drop shadow or glow), subtle blueprint grid lines, leader-line callouts, and a fixed left-edge four-section progress indicator bar lit in fluorescent yellow-green on the active section and wholly amber-red on the off-axis counterexample page. Accents carry strict semantic division and never swap.
- visual_style_references: swiss-minimal, blueprint, dark-tech

## colors
- bg: #0E1B2E
- secondary_bg: #1A2C46
- primary: #4A9FD8
- accent: #D8F04A
- secondary_accent: #E85D2B
- text: #DCE6F0
- secondary_text: #8FA3BC
- divider: #2A3F5C

## typography
- title_family: Arial, Microsoft YaHei
- body_family: Arial, Microsoft YaHei
- data_family: Arial, Microsoft YaHei
- body: 20
- title: 34
- subtitle: 22
- annotation: 15
- font_family: Arial, Microsoft YaHei

## icons
- library: tabler-outline
- inventory: tabler-outline/flame, tabler-outline/bell, tabler-outline/phone, tabler-outline/shield, tabler-outline/checklist, tabler-outline/clock, tabler-outline/users, tabler-outline/droplet, tabler-outline/bolt, tabler-outline/file, tabler-outline/alert-circle, tabler-outline/ban, tabler-outline/radio, tabler-outline/server, tabler-outline/certificate, tabler-outline/scale, tabler-outline/link
- stroke_width: 2

## images
- image_01: images/cover_control_room_night_fit.jpg | source=user | crop=adaptive
- image_02: images/diagram_signal_chain_fit.png | source=user | crop=no-crop
- image_03: images/divider_alarm_panel_fit.jpg | source=user | crop=adaptive
- image_04: images/counter_auto_manual_switch_fit.jpg | source=user | crop=no-crop
- image_05: images/divider_duty_log_fit.jpg | source=user | crop=adaptive

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: dense
- P05: breathing
- P06: anchor
- P07: dense
- P08: dense
- P09: dense
- P10: breathing
- P11: breathing
- P12: anchor
- P13: dense
- P14: dense
- P15: dense
- P16: anchor

## page_visualizations
- P02: chart/grouped_bar_chart
- P13: table/record_table
- P14: table/metric_table

## pptx_structure
- mode: flat
- template_reuse_scope: style

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated or newly generated images; reuse the 5 supplied images only (user)
- Never display internal .facts.json IDs (such as F001) or workspace source filenames (.md/.json) in visible slide text (user)
- Never cite specific clause numbers of GB 50116-2013; reference it only as GB 25506-2010 normative reference (user)
- Keep structural containers square-cornered (`rx=0`) with no drop shadows or decorative glow per `duty-manual` style (user)
