<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 建筑设计研究者、文化专刊读者与高迪百年专题观众
- objective: 以巴塞罗那建筑专刊质感完整呈现圣家堂 144 年五代接力、自然几何力学、仿生空间光影、三立面神学对话、18 座尖塔高程与 2026 百年封顶工程飞跃 / 理解高迪以重力与自然几何摆脱飞扶壁的石构算法，清晰把握 172.5 米主塔封顶里程碑、百年庆典与当代城市共生张力
- core_message: 高迪以自然几何写下跨越世纪的开放算法：2026 年 172.5 米主塔加冕世界最高教堂，让「独创性，就是回归本源」化为活态圣殿
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 10

## mode
- mode: narrative

## visual_style
- visual_style: photo-editorial

## colors
- bg: #F7F3EC
- secondary_bg: #EDE6DA
- primary: #14191F
- accent: #9E3F1E
- secondary_accent: #1D4E89
- text: #1C2229
- secondary_text: #4F565E
- divider: #CFC6B8

## typography
- title_family: Cambria, Microsoft YaHei
- body_family: Arial, Microsoft YaHei
- body: 20
- title: 38
- subtitle: 24
- annotation: 16
- font_family: Arial, Microsoft YaHei

## icons
- library: tabler-outline
- inventory: tabler-outline/building-church, tabler-outline/building-arch, tabler-outline/compass, tabler-outline/geometry, tabler-outline/ruler-2, tabler-outline/sun-high, tabler-outline/sun-low, tabler-outline/music, tabler-outline/star, tabler-outline/mountain, tabler-outline/crane, tabler-outline/cpu, tabler-outline/coin-euro, tabler-outline/calendar, tabler-outline/train, tabler-outline/users, tabler-outline/award, tabler-outline/quote
- stroke_width: 1.5

## images
- image_01: images/exterior_basilica.jpg | source=user | crop=adaptive
- image_02: images/hanging_chain_model.jpg | source=user | crop=adaptive
- image_03: images/interior_forest_vaults.jpg | source=user | crop=adaptive
- image_04: images/stained_glass_light.jpg | source=user | crop=adaptive
- image_05: images/nativity_facade.jpg | source=user | crop=adaptive
- image_06: images/passion_facade.jpg | source=user | crop=adaptive
- image_07: images/tower_spires_detail.jpg | source=user | crop=adaptive

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: dense
- P05: breathing
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: anchor

## page_visualizations
- P06: table/comparison_matrix
- P07: chart/column_chart

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated or newly fetched images (user)
- No high-risk missing-glyph symbols such as ↗ ↙ ▸ ➔ (user)
