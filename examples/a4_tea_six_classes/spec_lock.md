<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1240 1754
- format: A4 Print

## communication
- primary_language: zh-CN
- audience: 喜爱喝茶、希望系统建立六大茶类认知的普通饮茶者与入门茶友，关注实际买茶辨识与日常冲泡参数
- objective: 以单页速查手册形式建立中国茶六大类的工艺与发酵光谱坐标，使读者能准确辨识六类核心工序、汤色名茶及冲泡水温与出汤边界并长期打印速查
- core_message: 中国茶六大类由制作工艺与发酵路径决定而非茶树品种划分；读懂关键工序与发酵坐标，就能同时掌握辨茶、选茶与冲泡
- consumption_mode: text

## mode
- mode: custom
- mode_references: instructional, briefing
- mode_behavior: 以 instructional 搭建总览光谱→六类逐页拆解→全景矩阵与冲泡来源收束的递进教学骨架，辅以 briefing 的客观事实标引、单页独立速查结构与平行参数区块，忠实标注两说冲突与 NO DATA 边界。

## visual_style
- visual_style: custom
- visual_style_references: ink-notes, editorial
- visual_style_behavior: 以 ink-notes 的暖宣纸底色、松烟墨细线与留白呼吸感为底色，结合 editorial 的印刷栏线、宋体/黑体对比层级与边注秩序；六类单页各启用专属茶汤语意色作为主强调，搭配透明水墨淡彩茶枝茶器插画与简洁原生工艺几何流。

## colors
- background: #FAF8F3
- secondary_bg: #F2EEE5
- primary: #1F2421
- accent: #3D6B4F
- secondary_accent: #A8442C
- body_text: #2C322E
- secondary_text: #5A625D
- divider: #D6CEC0
- tea_green: #3D6B4F
- tea_white: #8A7956
- tea_yellow: #B28218
- tea_oolong: #B85D1F
- tea_black: #A8442C
- tea_dark: #5C3828
- image_rendering: custom
- image_rendering_references: ink-notes, watercolor
- image_rendering_behavior: 由 ink-notes 主导精细松烟墨线稿与清雅留白构图，由 watercolor 负责茶芽、茶器与茶汤的湿润淡彩晕染与通透层次；严格顺应暖宣纸底色与六类真实茶汤色相，无厚重投影、无杂乱背景、无多余文字。

## typography
- font_family: Microsoft YaHei, Calibri, sans-serif
- title_family: SimSun, Cambria, serif
- body_family: Microsoft YaHei, Calibri, sans-serif
- display_family: SimSun, Cambria, serif
- data_family: Microsoft YaHei, Consolas, sans-serif
- cover_title: 72
- hero_numeral: 56
- title: 44
- subtitle: 30
- lead: 28
- body: 24
- annotation: 20
- footnote: 16

## icons
- library: tabler-outline
- stroke_width: 1.5
- inventory: tabler-outline/leaf, tabler-outline/temperature, tabler-outline/clock, tabler-outline/hourglass, tabler-outline/flame, tabler-outline/sun, tabler-outline/wind, tabler-outline/droplet, tabler-outline/mug, tabler-outline/cup, tabler-outline/award, tabler-outline/eye, tabler-outline/alert-triangle, tabler-outline/book, tabler-outline/compass, tabler-outline/scale

## images
- p01: images/cover_tea_ink_bg.jpg | source=ai | crop=adaptive
- p03: images/slice_01_green_tea.png | source=slice | crop=no-crop
- p04: images/slice_02_white_tea.png | source=slice | crop=no-crop
- p05: images/slice_03_yellow_tea.png | source=slice | crop=no-crop
- p06: images/slice_04_oolong_tea.png | source=slice | crop=no-crop
- p07: images/slice_05_black_tea.png | source=slice | crop=no-crop
- p08: images/slice_06_dark_tea.png | source=slice | crop=no-crop

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: breathing
- P05: dense
- P06: dense
- P07: breathing
- P08: dense
- P09: dense
- P10: anchor

## page_visualizations
- P02: chart/grouped_bar_chart
- P09: table/comparison_matrix
- P10: chart/line_chart

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
