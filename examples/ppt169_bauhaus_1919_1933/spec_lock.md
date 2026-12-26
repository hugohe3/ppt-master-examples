<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 设计史研究者、建筑与工业设计从业者及现代主义文化读者
- objective: 以档案编年与作品证物系统阐释包豪斯 1919–1933 如何从一所德国学校演变为现代设计的通用方法论 / 理解包豪斯三城三校长的演进脉络、双导师工坊与预备课机制、代表作的几何与工业转向及其全球流散后的持久方法遗产
- core_message: 包豪斯留下的不是某种怀旧风格，而是“基础课 + 工坊 + 工业”的现代设计通用语法
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 13

## mode
- mode: narrative

## visual_style
- visual_style: custom
- visual_style_behavior: Authentic Bauhaus primary-color constructivist editorial monograph. Anchor every light slide on archival cream (`#F6F2E9`) and crisp white plates (`#FFFFFF`) structured by orthogonal modular grids, bold single-weight black rules (`#181818`), and restrained primary vermilion red (`#C8281D`), cobalt blue (`#1B4E9B`), and graphic cadmium yellow (`#D4960A`, paired with `#181818` ink) conceptual color zones; shift solely on Slide 11 (`1933：被迫落幕`) to a jet-black archival ground (`#151515`) for narrative gravity. Maintain strict typographic hierarchy, generous negative space, crisp 0 px geometric corners, flat 2D planes without decorative drop shadows, and >= 4.5:1 text contrast on every surface.
- visual_style_references: swiss-minimal, editorial

## colors
- bg: #F6F2E9
- secondary_bg: #FFFFFF
- primary: #181818
- accent: #C8281D
- secondary_accent: #1B4E9B
- text: #181818
- secondary_text: #4A463F
- divider: #CFC8B8

## typography
- title_family: Arial, Microsoft YaHei
- body_family: Arial, Microsoft YaHei
- body: 19
- title: 38
- subtitle: 24
- annotation: 16
- font_family: Arial, Microsoft YaHei

## icons
- library: tabler-outline
- inventory: tabler-outline/external-link, tabler-outline/hand-click, tabler-outline/building-arch, tabler-outline/compass, tabler-outline/book-2, tabler-outline/award, tabler-outline/arrow-right, tabler-outline/globe, tabler-outline/map-pin, tabler-outline/geometry
- stroke_width: 2

## images
- image_01: images/dessau_duotone.jpg | source=user | crop=adaptive
- image_02: images/feininger_cathedral.jpg | source=user | crop=no-crop
- image_03: images/workshop_scene.jpg | source=user | crop=adaptive
- image_04: images/dessau_building.jpg | source=user | crop=adaptive
- image_05: images/mt8_lamp.jpg | source=user | crop=no-crop
- image_06: images/wassily_chair.jpg | source=user | crop=no-crop
- image_07: images/tel_aviv_white_city.jpg | source=user | crop=adaptive

## page_rhythm
- P01: anchor
- P02: breathing
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: breathing
- P08: breathing
- P09: breathing
- P10: breathing
- P11: anchor
- P12: dense
- P13: anchor

## page_visualizations
- P03: chart/stacked_bar_chart
- P05: table/record_table
- P06: table/record_table
- P12: chart/horizontal_bar_chart

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images (user)
- No ↗ character anywhere on slides; use tabler-outline/external-link icon or → instead (user)
- Every text element must achieve >= 4.5:1 WCAG contrast against its background (user)
