<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 对中国传统艺术、宋画与博物馆文化有兴趣的普通文化受众与展陈观众，多数人见过《千里江山图》片段却未完整读过全卷
- objective: 以近十二米长卷尺幅与十八岁少年身世立境设悬，借故宫真迹分幕细读、五遍矿物设色与九百年递藏历程，让观众记住三大核心史实并生出下一次全卷重展时亲赴展厅细赏的心愿
- core_message: 一卷近十二米的青绿山河，是十八岁少年半年心血与矿物重彩的奇迹，也是九百年来历代守护者的接力；它因珍贵而极少展开，每一次相见都值得驻足细读
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: narrative
- mode_behavior: 以 narrative 的情境—张力—证据—转折—回望—邀请为唯一叙事骨架并贯彻 narrative-keynote 节奏：P01 暗室开幕立境，P02 十八岁无款少年悬念，P03 近十二米尺幅震撼，P04–P05 暗室展柜双幕真迹细读，P06 五遍矿物设色工艺，P07–P08 全卷节奏与画中人烟，P09 全册最克制的卷尾暗室转折，P10–P11 九百年递藏与 46 天珍稀公展，P12 当代《只此青绿》文化回响，P13 结语与赴展邀约，P14 卷后静默档案溯源；每页标题均推进叙事节拍且一页一焦点。

## visual_style
- visual_style: custom
- visual_style_references: editorial, ink-wash
- visual_style_behavior: 融合 editorial 的博物馆出版物栅格、细装裱线与衬线/无衬线层级，以及 ink-wash 的古绢留白、极克制装饰与单点朱砂印记纪律，以青绿重彩与暗室展柜重塑气质：浅底页采用温润古绢，真迹细读、封面、卷尾、舞台与结语页切换博物馆暗室墨底使石青石绿真迹如展柜灯下发光；以细装裱线、非对称栏宽、大尺度真迹视窗与克制原生几何组织版面，杜绝密集圆角卡片矩阵；压图文字必以暗色渐变 scrim 或画面安静区保障可读性。

## colors
- background: #F5EFE2
- secondary_bg: #161D22
- primary: #1B5E78
- accent: #B53B2B
- secondary_accent: #2F7A67
- body_text: #1E2422
- secondary_text: #5E5A50
- divider: #D6CBB4
- surface: #EAE1CE
- ochre: #9E6B3E
- scrim: #11171B
- image_rendering: custom
- image_rendering_references: watercolor
- image_rendering_behavior: 宋代工笔博物图谱与矿物标本水彩质感——精细墨线与细腻矿物颗粒肌理并存，保留蓝铜矿、孔雀石、赭石粉末、宋式竹笔与寿山石印的真实器物光泽与温润饱和度，边缘干脆利落、无背景投影、原生透明通道，服从本册石青、石绿、赭石、朱砂核心色锚，与故宫真迹扫描同框宛如博物馆实物标本。

## typography
- font_family: Microsoft YaHei, Arial, sans-serif
- title_family: SimSun, Cambria, serif
- body_family: Microsoft YaHei, Arial, sans-serif
- display_family: SimSun, Cambria, serif
- quote_family: SimSun, Cambria, serif
- data_family: Consolas, Microsoft YaHei, monospace
- body: 22
- title: 40
- subtitle: 28
- lead: 26
- quote: 28
- display: 72
- annotation: 16
- footnote: 14

## icons
- library: tabler-outline
- stroke_width: 1.5
- inventory: tabler-outline/ruler, tabler-outline/clock, tabler-outline/users, tabler-outline/building-arch, tabler-outline/book, tabler-outline/sparkles

## images
- scroll_start: images/scroll_start.jpg | source=user | crop=adaptive
- scroll_strip: images/scroll_strip.jpg | source=user | crop=no-crop
- scroll_section1: images/scroll_section1.jpg | source=user | crop=adaptive
- scroll_bridge: images/scroll_bridge.jpg | source=user | crop=adaptive
- scroll_end: images/scroll_end.jpg | source=user | crop=adaptive
- scroll_river1_faded: images/scroll_river1_faded.jpg | source=user | crop=adaptive
- mineral_azurite: images/mineral_azurite.png | source=slice | crop=no-crop
- mineral_malachite: images/mineral_malachite.png | source=slice | crop=no-crop
- pigment_ochre_dish: images/pigment_ochre_dish.png | source=slice | crop=no-crop
- song_brush: images/song_brush.png | source=slice | crop=no-crop
- cinnabar_seal: images/cinnabar_seal.png | source=slice | crop=no-crop
- silk_scroll_roll: images/silk_scroll_roll.png | source=slice | crop=no-crop

## page_visualizations
- P06: table/record_table
- P10: chart/horizontal_bar_chart
- P11: chart/donut_chart
- P14: table/record_table

## page_rhythm
- P01: anchor
- P02: dense
- P03: breathing
- P04: breathing
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: breathing
- P10: dense
- P11: dense
- P12: dense
- P13: anchor
- P14: dense

## pptx_structure
- mode: flat
- template_reuse_scope: style

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
