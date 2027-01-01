<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 三星堆博物馆展厅入口的现场观众，以散客、亲子家庭与初次到访者为主，站在触摸屏前自行点选，单次停留约 1–3 分钟
- objective: 让观众十秒内选定想看的展区或单件重点文物，带走至少一件文物的一个确切尺寸数字与一个考古看点，并明确当日开放信息须前往官网核实
- core_message: 三星堆是商代晚期一处古蜀都城的祭祀现场，每件重器都能落到确切的坑号、年代与尺寸上
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: instructional
- mode_behavior: 以 instructional 的拆解后排序为骨架改造成展厅触摸屏菜单式讲解：首页给出四大主入口与速查捷径并标明页数，每个展区先以章节页交代单元与直达卡，七件重点文物保持年代、坑号、尺寸、看点平行规格并支持点击展开深层解读，每页自足。

## visual_style
- visual_style: custom
- visual_style_references: dark-tech
- visual_style_behavior: 取 dark-tech 的暗场、发光与几何精准，转译为青铜夜展与博物馆铭牌语汇：近黑墨绿满铺作暗场，抬升面以 1px 细边、切角铭牌、括号标尺与菱形坐标组织层级；锻金仅用于可点触控元素与关键测量数字，青铜锈青标示展区与时间坐标，陶土朱标示坑号、整理与禁止出境级别；全卷零投影；文物实拍照片直接浮于暗场完整呈现不裁头足；等宽体用于尺寸、重量与坑号读数。

## colors
- background: #0E1512
- secondary_bg: #17211D
- primary: #C9A227
- accent: #4FB9A5
- secondary_accent: #C6704A
- body_text: #E9E5D9
- secondary_text: #A8A396
- divider: #2A3630
- surface: #1D2A24
- scrim: #0E1512
- grid: #212C27

## typography
- font_family: Source Serif 4, Noto Serif SC / Inter, Noto Sans SC
- title_family: SimHei, Arial, sans-serif
- body_family: Microsoft YaHei, Arial, sans-serif
- data_family: Consolas, Microsoft YaHei, monospace
- display_family: SimHei, Arial, sans-serif
- hero_metric_family: SimHei, Arial, sans-serif
- body: 24
- title: 42
- subtitle: 32
- annotation: 18
- display: 72
- hero_metric: 56
- lead: 28
- data: 26
- nav_label: 20
- footnote: 16

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/home, tabler-outline/arrow-left, tabler-outline/arrow-right, tabler-outline/list, tabler-outline/ruler, tabler-outline/calendar, tabler-outline/shovel, tabler-outline/certificate, tabler-outline/star, tabler-outline/crown, tabler-outline/tree, tabler-outline/eye, tabler-outline/mask, tabler-outline/coin, tabler-outline/box, tabler-outline/flame, tabler-outline/building-bank, tabler-outline/clock, tabler-outline/ticket, tabler-outline/world, tabler-outline/map-pin, tabler-outline/phone, tabler-outline/hand-click, tabler-outline/table, tabler-outline/chart-bar, tabler-outline/info-circle, tabler-outline/scale, tabler-outline/compass

## images
- p01: images/sanxingdui_museum_exterior.jpg | source=web | crop=adaptive
- p08: images/bronze_standing_figure.jpg | source=web | crop=no-crop
- p09: images/bronze_sacred_tree.jpg | source=web | crop=no-crop
- p10: images/bronze_mask_protruding_eyes.jpg | source=web | crop=no-crop
- p11: images/gold_scepter.jpg | source=web | crop=no-crop

## page_visualizations
- P04: table/comparison_matrix
- P12: chart/horizontal_bar_chart
- P15: table/record_table
- P16: table/record_table

## page_rhythm
- P01: anchor
- P02: anchor
- P03: dense
- P04: dense
- P05: anchor
- P06: dense
- P07: anchor
- P08: dense
- P09: dense
- P10: dense
- P11: dense
- P12: dense
- P13: breathing
- P14: dense
- P15: dense
- P16: anchor

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- zero drop shadows (user)
