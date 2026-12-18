<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: ppt169

## communication
- primary_language: zh-CN
- audience: 工业设计师、UI/UX 设计团队与设计学院师生
- objective: 以瑞士极简 × 包豪斯构成主义网格的 12 页专题分享，讲清包豪斯十四年三城迁徙、同心课程、四大原型、数据证据、就业去向与三代谱系，并收束为四条可执行法则、七项发布前自检与一页速查，兼供现场分享与会后查阅。
- core_message: 包豪斯把“艺术与技术的新统一”压缩成可复制的网格、几何、三原色与无衬线秩序；百年后仍可用四条法则做同一件事——网格先于装饰、三原色克制点睛、字号级差驱动层级、删掉一切不服务信息的装饰。
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: narrative, instructional
- mode_behavior: 前半段以叙事弧线推进（14 年悬念 → 三城迁徙 → 四大原型），中段以教学式拆解建立理解（同心课程、双轴数据、环形去向、三代谱系），后半段转为行动工具（四条法则、七项自检、一页速查与宣言收束）。

## visual_style
- visual_style: custom
- visual_style_references: swiss-minimal, brutalist
- visual_style_behavior: 严格 12 栏数学网格、尖锐直角、大面积纯白留白与单一无衬线层级为骨；以红黄蓝三原色作极克制焦点与分类锚点、粗细墨线分栏、超大数字与黑白历史实景照片；全平面 2D、零圆角、零阴影、零渐变、零装饰图标，颜色总占比 ≤10%。

## colors
- background: #FFFFFF
- secondary_bg: #F4F2EC
- primary: #111111
- accent: #E1251B
- secondary_accent: #0057B8
- tertiary_accent: #F5C400
- body_text: #1A1A1A
- secondary_text: #5A5A5A
- divider: #D9D7D2
- grid_line: #E9E6E0
- light_surface: #FAF9F6
- dark_bg: #111111
- dark_panel: #1B1B1B
- on_dark: #FFFFFF
- on_dark_muted: #B8B8B8
- accent_on_dark: #FF6A5C
- blue_on_dark: #6FA8FF
- yellow_on_dark: #F5C400
- red_text: #C91F16
- gold_text: #8C6D00
- tint_red: #F8E6E3
- tint_blue: #E6EEF8
- tint_yellow: #FCF3D2
- muted: #8C8C8C
- white: #FFFFFF

## typography
- font_family: Arial, Microsoft YaHei
- display_family: Arial Black, Microsoft YaHei
- cover_display_family: Arial Black, Microsoft YaHei
- hero_stat_family: Arial Black, Microsoft YaHei
- section_num_family: Arial Black, Microsoft YaHei
- title_family: Arial, Microsoft YaHei
- body_family: Arial, Microsoft YaHei
- data_family: Consolas, Microsoft YaHei
- cover_display: 126
- hero_stat: 210
- cover_title: 56
- city_title: 54
- section_num: 64
- path_stat: 46
- stat_num: 34
- title: 38
- subtitle: 26
- lead: 24
- card_title: 28
- subhead: 22
- body: 22
- body_compact: 18
- card_body: 17
- table_data: 16
- annotation: 15
- chart_label: 14
- label: 13
- footnote: 12
- page_number: 12

## icons
- library: none
- inventory: none

## images
- bauhaus_dessau_bw.jpg: images/bauhaus_dessau_bw.jpg | source=web | crop=adaptive
- breuer_portrait.jpg: images/breuer_portrait.jpg | source=web | crop=adaptive
- wagenfeld_lamp.jpg: images/wagenfeld_lamp.jpg | source=web | crop=adaptive

## page_rhythm
- P01: anchor
- P02: anchor
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: breathing
- P08: dense
- P09: dense
- P10: dense
- P11: anchor
- P12: anchor

## page_visualizations
- P06: chart/dual_axis_line_chart
- P07: chart/donut_chart
- P08: table/comparison_matrix

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- 不启动确认页面，也不中途停下来等待用户确认 (user)
