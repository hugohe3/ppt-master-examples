<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 面向公众与科普展厅的观众，期望直观理解北斗为何自主建设、如何实现全球组网及其对国家与生活的意义
- objective: 以自运行配音科普讲解片形式，讲清北斗自主建设动因、三步走战略、有源到无源技术跃迁、三轨混合星座、四星伪距原理、性能与短报文、产业规模与2035愿景 / 能复述北斗三步走节点、理解混合星座与导通一体短报文优势、记住权威性能与产业刻度并认同自主时空体系价值
- core_message: 三十年三步走，北斗从1颗试验星跃升至30颗三轨混合星座全球组网，以自主可控的定位授时与独创短报文服务全球，迈向2035国家综合时空体系
- consumption_mode: presentation

## project
- outline_mode: planned
- page_count: 14

## mode
- mode: narrative

## visual_style
- visual_style: dark-tech

## colors
- bg: #0B1730
- secondary_bg: #122344
- primary: #38BDF8
- accent: #F5B041
- secondary_accent: #34D399
- text: #EAF2FF
- secondary_text: #94A3B8
- divider: #1E3A5F

## typography
- title_family: Arial, Microsoft YaHei
- body_family: Arial, Microsoft YaHei
- body: 24
- title: 40
- subtitle: 28
- annotation: 18
- font_family: Arial, Microsoft YaHei

## icons
- library: tabler-outline
- inventory: tabler-outline/satellite, tabler-outline/rocket, tabler-outline/globe, tabler-outline/world, tabler-outline/compass, tabler-outline/clock, tabler-outline/message-circle, tabler-outline/lifebuoy, tabler-outline/ship, tabler-outline/truck, tabler-outline/tractor, tabler-outline/bolt, tabler-outline/shield, tabler-outline/device-mobile, tabler-outline/broadcast, tabler-outline/radar, tabler-outline/target, tabler-outline/link, tabler-outline/droplet, tabler-outline/cloud-storm, tabler-outline/gauge, tabler-outline/sos, tabler-outline/stars, tabler-outline/universe
- stroke_width: 2

## images
- image_01: images/cover_orbit_earth_fit.jpg | source=user | crop=adaptive
- image_02: images/scene_night_sea_fit.jpg | source=user | crop=adaptive
- image_03: images/app_scene_muted.jpg | source=user | crop=adaptive

## page_rhythm
- P01: anchor
- P02: breathing
- P03: breathing
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: breathing
- P11: dense
- P12: breathing
- P13: dense
- P14: anchor

## page_visualizations
- P04: table/comparison_matrix
- P05: chart/stacked_bar_chart
- P09: chart/grouped_bar_chart
- P13: chart/donut_chart

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI image regeneration; strictly reuse the 3 provided images (user)
- Never display internal .facts.json IDs (e.g. F001) or workspace source filenames (e.g. .md) in any visible SVG text (user)
- Never cite external source footnotes or unverified numbers on Slide 08 positioning principle (user)
