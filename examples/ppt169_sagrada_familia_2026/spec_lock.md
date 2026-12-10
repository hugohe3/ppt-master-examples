<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 建筑、艺术设计与文化出版领域的专业读者、策展人及高品位大众观众
- objective: 以博物馆建筑专著的叙事深度与实拍视觉呈现圣家族大教堂 1882–2026 百年演进、反重力几何原理、三大立面神学矩阵与 172.5 米世界最高主塔封顶里程碑，使读者透彻理解其结构革新与当代遗产
- core_message: 历经 144 年五代接力，圣家族大教堂于 2026 年高迪逝世百年以 172.5 米主塔登顶世界最高教堂，以自然几何与跨代工艺成就活态城市石构奇迹
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: narrative, showcase
- mode_behavior: 以博物馆建筑专著的叙事弧线串联百年历史、力学破题、空间与光影剧场、立面矩阵与尖塔登顶，并在封面、彩窗与终章以大尺幅实拍摄影与核心标高数字营造高张力展示节奏

## visual_style
- visual_style: custom
- visual_style_references: editorial, photo-editorial
- visual_style_behavior: 以加泰罗尼亚石灰岩羊皮纸浅底与深炭墨暗底画廊跨页交替定调，采用建筑制图 1 px 细线、非对称杂志分栏、衬线大标题配无衬线正文以及大尺幅实拍建筑摄影主导版面，克制运用彩窗琥珀金、地中海钴蓝与陶土红标记结构层级与语义对比

## colors
- background: #F6F2EA
- secondary_bg: #EDE6D8
- primary: #1A1816
- accent: #C87D28
- secondary_accent: #28598A
- tertiary_accent: #B84A39
- body_text: #1A1816
- secondary_text: #5A534A
- divider: #D2C7B7
- surface: #FAF7F2
- scrim: #141210

## typography
- font_family: Microsoft YaHei, Arial, sans-serif
- title_family: SimSun, Cambria, serif
- body_family: Microsoft YaHei, Arial, sans-serif
- display_family: SimSun, Cambria, serif
- kpi_family: SimSun, Cambria, serif
- subtitle_family: SimSun, Cambria, serif
- display: 64
- kpi: 50
- title: 40
- subtitle: 28
- lead: 26
- body: 22
- annotation: 16
- footnote: 14

## icons
- library: tabler-outline
- stroke_width: 1.5
- inventory: tabler-outline/building-church, tabler-outline/compass, tabler-outline/ruler-measure, tabler-outline/columns, tabler-outline/geometry, tabler-outline/trees, tabler-outline/sun, tabler-outline/palette, tabler-outline/star, tabler-outline/mountain, tabler-outline/cpu, tabler-outline/calendar

## images
- img_exterior: images/exterior_basilica.jpg | source=web | crop=adaptive
- img_catenary: images/hanging_chain_model.jpg | source=web | crop=adaptive
- img_interior: images/interior_forest_vaults.jpg | source=web | crop=adaptive
- img_stained_glass: images/stained_glass_light.jpg | source=web | crop=adaptive
- img_nativity: images/nativity_facade.jpg | source=web | crop=adaptive
- img_passion: images/passion_facade.jpg | source=web | crop=adaptive
- img_tower_spires: images/tower_spires_detail.jpg | source=web | crop=adaptive

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: breathing
- P05: anchor
- P06: dense
- P07: dense
- P08: breathing
- P09: dense
- P10: anchor

## pptx_structure
- mode: flat

## page_visualizations
- P06: table/comparison_matrix
- P07: chart/column_chart

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- ZERO AI-generated images — all photography must be genuine open-license Wikimedia Commons architectural photographs (user)
