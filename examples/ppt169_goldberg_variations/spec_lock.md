<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 对巴赫与古典音乐有好奇心、但无专业乐理训练的普通听众与导赏参与者
- objective: 以建筑图录的直观视角拆解巴赫《哥德堡变奏曲》（BWV 988）的整体对称骨架、十组三联结构、九首递增卡农、共享低音线地基、三首 g 小调阴影与古尔德双版录音对照，让零乐理听众获得一张可带走聆听的结构地图 / 听众能用肉眼看懂 1+30+1 对称拱弧与 10×3 变奏格局，听辨卡农追逐、第 16 首法国序曲分界与第 25 首“黑珍珠”等关键坐标，并能按导赏速查表自主展开初听与双版对比聆听
- core_message: 32 段音乐由同一条 32 小节低音线撑起；结构是地图，耳朵才是终点
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 12

## mode
- mode: instructional

## visual_style
- visual_style: editorial

## colors
- bg: #FAF6EE
- secondary_bg: #FFFFFF
- primary: #1E1C1A
- accent: #A63429
- secondary_accent: #23476A
- tertiary_accent: #8C6218
- text: #1E1C1A
- secondary_text: #524B42
- divider: #D8CEBC

## typography
- title_family: Times New Roman, Microsoft YaHei
- body_family: Arial, Microsoft YaHei
- quote_family: Times New Roman, SimSun
- body: 20
- title: 36
- subtitle: 22
- annotation: 16
- font_family: Arial, Microsoft YaHei

## icons
- library: tabler-outline
- inventory: tabler-outline/external-link, tabler-outline/arrow-up-right, tabler-outline/music, tabler-outline/file-music, tabler-outline/book-2, tabler-outline/library, tabler-outline/building-arch, tabler-outline/headphones, tabler-outline/vinyl, tabler-outline/compass, tabler-outline/repeat, tabler-outline/click, tabler-outline/ear, tabler-outline/columns-3, tabler-outline/clock
- stroke_width: 1.5

## images
- image_01: images/cover_arch.jpg | source=user | crop=no-crop
- image_02: images/bach_portrait.jpg | source=user | crop=no-crop
- image_03: images/title_page_1741.jpg | source=user | crop=no-crop
- image_04: images/studio_chair.jpg | source=user | crop=no-crop

## page_rhythm
- P01: anchor
- P02: dense
- P03: anchor
- P04: dense
- P05: dense
- P06: breathing
- P07: dense
- P08: dense
- P09: breathing
- P10: dense
- P11: dense
- P12: anchor

## page_visualizations
- P05: chart/column_chart
- P07: chart/line_chart
- P10: table/comparison_matrix
- P11: table/record_table

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images (user)
- Never use the Unicode ↗ glyph on P12 or elsewhere; use clean tabler-outline icons instead (user)
- Never fabricate unverified recording total durations on P10 (user)
