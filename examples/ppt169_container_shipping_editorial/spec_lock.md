<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 公司读书会成员，来自不同部门、非物流专业，对“一个铁盒子怎么会那么重要”普遍存疑
- objective: 用 1956 年那一船切入，以实证图表与体系对照讲清标准化与多式联运两个机制，交代代价与今天的量级，使听众能复述三个成立条件与两组带年份的量化对照，并愿意就“下一个集装箱是什么”现场发言
- core_message: 改变世界的不是那个铁盒子，而是所有人同意用同一个盒子
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: narrative, showcase
- mode_behavior: 以 1956 年 4 月 26 日那一船的三个具体数字开场，按“旧世界的代价 → 那一船与 97% 成本断崖 → 无法量化的悬念 → 体系对照与标准三件事 → 战争推向亚洲 → 量化验证与代价量级 → 读书会现场讨论”推进张力弧，每章以可争论判断收束；页面保持 showcase 节奏，关键量化对照用原生横向条形图与暗底细线表直接呈现，解释留给讲者与备注。

## visual_style
- visual_style: custom
- visual_style_references: photo-editorial, editorial, data-journalism
- visual_style_behavior: 满幅照片承担论证，每页图片至少触及一条画布边，文字反白压在黑色渐变 scrim 上；无照片深底与分栏暗面承托原生横向条形图与细横线对照表，绝不使用圆角 SaaS 卡片或投影；层级靠 6 px/8 px 集装箱橙短棒、固定 24 px 块间距与克制 Office 预设编辑几何建立，正文左上起排；每页外部事实附 16 px 来源行写明出处与年份，自建归类框架标「整理」；唯一热点色集装箱橙只给核心数字、关键条柱与一个关键词。

## colors
- background: #0B1220
- secondary_bg: #16212F
- primary: #4A86B4
- accent: #E2761C
- secondary_accent: #BCD4E8
- body_text: #E8EFF6
- secondary_text: #C7D3DE
- divider: #2B3A4C
- scrim: #000000
- surface: #16212F
- image_rendering: custom
- image_rendering_references: corporate-photo, editorial
- image_rendering_behavior: 沿用 15 张纪实摄影素材，真实焦段与自然/工业光影，保留金属、混凝土与海面质感，画面无文字商标；构图与色彩收敛于深海蓝黑、港口钢蓝与集装箱橙暖点，历史段落降饱和偏暖灰，当代段落冷色夜景。

## typography
- font_family: Microsoft YaHei, Cambria, sans-serif
- title_family: SimHei, Cambria, sans-serif
- body_family: Microsoft YaHei, Cambria, sans-serif
- display_family: SimHei, Cambria, sans-serif
- chapter_title_family: SimHei, Cambria, sans-serif
- chapter_number_family: Cambria, SimHei, serif
- quote_family: SimHei, Cambria, sans-serif
- hero_number_family: Cambria, SimHei, serif
- body: 24
- title: 40
- subtitle: 30
- annotation: 20
- footnote: 16
- display: 64
- chapter_title: 52
- chapter_number: 56
- quote: 44
- hero_number: 150

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: icons/tabler-outline/ruler.svg, icons/tabler-outline/lock.svg, icons/tabler-outline/stack-2.svg, icons/tabler-outline/ship.svg, icons/tabler-outline/clock.svg, icons/tabler-outline/world.svg, icons/tabler-outline/message-circle.svg, icons/tabler-outline/anchor.svg

## images
- p01: images/cover_night_gantry.jpg | source=ai | crop=adaptive
- p02: images/chapter1_duotone.jpg | source=ai | crop=adaptive
- p03: images/breakbulk_1950s.jpg | source=ai | crop=adaptive
- p04: images/idealx_deck.jpg | source=ai | crop=adaptive
- p05: images/quote_blur.jpg | source=ai | crop=adaptive
- p07: images/iso_container_doors.jpg | source=ai | crop=adaptive
- p08a: images/std_band_size.jpg | source=slice | crop=adaptive
- p08b: images/std_band_lock.jpg | source=slice | crop=adaptive
- p08c: images/std_band_count.jpg | source=slice | crop=adaptive
- p09: images/vietnam_supply_port.jpg | source=ai | crop=adaptive
- p11a: images/scale_cell_piers.jpg | source=slice | crop=adaptive
- p11b: images/scale_cell_elizabeth.jpg | source=slice | crop=adaptive
- p11c: images/scale_cell_yard.jpg | source=slice | crop=adaptive
- p11d: images/scale_cell_megaship.jpg | source=slice | crop=adaptive
- p12: images/closing_shanghai_dawn.jpg | source=ai | crop=adaptive

## page_rhythm
- P01: anchor
- P02: anchor
- P03: dense
- P04: dense
- P05: breathing
- P06: anchor
- P07: anchor
- P08: dense
- P09: dense
- P10: breathing
- P11: dense
- P12: anchor

## page_visualizations
- P04: chart/horizontal_bar_chart
- P06: table/comparison_matrix
- P10: chart/horizontal_bar_chart

## pptx_structure
- mode: structured
- template_reuse_scope: layout
- template_adherence: strict

## pptx_masters
- editorial_bleed_master: Editorial Bleed

## pptx_layouts
- hero_full: editorial_bleed_master | Hero Full | template:01_hero_full
- hero_side_scrim: editorial_bleed_master | Hero with Side Scrim | template:02_hero_side_scrim
- split_bleed: editorial_bleed_master | Split Bleed | template:03_split_bleed
- split_bleed_reverse: editorial_bleed_master | Split Bleed Reverse | template:04_split_bleed_reverse
- chapter_full: editorial_bleed_master | Chapter Full | template:05_chapter_full
- quote_over_image: editorial_bleed_master | Quote over Image | template:06_quote_over_image
- triptych: editorial_bleed_master | Triptych | template:07_triptych
- image_grid_four: editorial_bleed_master | Four-Image Grid | template:08_image_grid_four
- full_statement: editorial_bleed_master | Full Statement | template:09_full_statement
- closing_full: editorial_bleed_master | Closing Full | template:10_closing_full

## page_pptx_layouts
- P01: hero_full
- P02: chapter_full
- P03: split_bleed
- P04: split_bleed_reverse
- P05: quote_over_image
- P06: full_statement
- P07: chapter_full
- P08: triptych
- P09: hero_side_scrim
- P10: full_statement
- P11: image_grid_four
- P12: closing_full

## page_layouts
- P01: 01_hero_full
- P02: 05_chapter_full
- P03: 03_split_bleed
- P04: 04_split_bleed_reverse
- P05: 06_quote_over_image
- P06: 09_full_statement
- P07: 05_chapter_full
- P08: 07_triptych
- P09: 02_hero_side_scrim
- P10: 09_full_statement
- P11: 08_image_grid_four
- P12: 10_closing_full

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- zero rounded SaaS cards or drop shadows (user)
- NEVER use "position": "best_fit" on any line chart (user)
