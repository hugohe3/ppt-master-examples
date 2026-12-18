<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: ppt169

## communication
- primary_language: zh-CN
- audience: 建筑/设计从业者、建筑院校师生与建筑文化爱好者，具备基本建筑审美素养
- objective: 以8座2026普利兹克大师新作逐一呈现各家美学语言，再提炼共通"深耕"精神并落地"传世经典源于日复一日的坚守"的核心判断，兼顾现场分享感染力与会后独立查阅
- core_message: 顶级建筑不是转瞬即逝的网红造型，而是建筑、自然、人文与时代深度结合的匠心深耕——所有传世的经典，皆源于日复一日的坚守
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: showcase, narrative
- mode_behavior: showcase负责每页一个美学命题+主视觉的展示节奏（大图/大数字主导、文字点到即止、bold与quiet交替）；narrative负责贯穿框架——封面立"网红转瞬即逝vs大师匠心深耕"张力，8座案例逐一举证，结语resolve为"所有传世经典皆源于日复一日的坚守"。标题用短语/命题。

## visual_style
- visual_style: custom
- visual_style_references: photo-editorial, editorial
- visual_style_behavior: photo-editorial主导——大幅全幅/出血实景是页面脊柱，文字退为克制标题栏、图注、kicker与证据标注，杂志摄影散文节奏；editorial补充图录级层级——发丝线、章节编号01–08、衬线标题×无衬线正文role对比、档案表与综合页多栏结构。装饰极少，照片承载色彩与肌理，文字侧安静中性，单一赭红accent标记编号/规则/关键词；无装饰性阴影，叠加可读性用方向性scrim。

## colors
- background: #F7F4ED
- secondary_bg: #ECE7DB
- primary: #23282E
- accent: #AD4E28
- secondary_accent: #5B6B73
- body_text: #2A2A26
- secondary_text: #66625A
- divider: #D8D2C2
- text_on_image: #F7F4ED

## typography
- font_family: Microsoft YaHei, Arial, sans-serif
- title_family: SimSun, Georgia, serif
- body_family: Microsoft YaHei, Arial, sans-serif
- data_family: Arial, Microsoft YaHei, sans-serif
- body: 24
- title: 40
- cover_title: 64
- subtitle: 30
- lead: 28
- data: 48
- annotation: 18
- footnote: 14

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/map-pin, tabler-outline/calendar, tabler-outline/ruler, tabler-outline/coin, tabler-outline/users, tabler-outline/award, tabler-outline/tree, tabler-outline/wind, tabler-outline/hourglass, tabler-outline/building-bridge, tabler-outline/sun, tabler-outline/building, tabler-outline/droplet, tabler-outline/quote

## page_rhythm
- P01: anchor
- P02: anchor
- P03: dense
- P04: dense
- P05: breathing
- P06: breathing
- P07: dense
- P08: dense
- P09: breathing
- P10: dense
- P11: dense
- P12: dense
- P13: anchor

## images
- ando-aerial: images/640.jpg | source=user | crop=adaptive
- ando-interior: images/640_1.jpg | source=user | crop=adaptive
- ando-roof-water: images/640_2.jpg | source=user | crop=adaptive
- chip-exterior: images/640_3.jpg | source=user | crop=adaptive
- chip-render: images/640_4.jpg | source=user | crop=adaptive
- roman-theater: images/640_5.jpg | source=user | crop=adaptive
- chip-facade: images/640_6.jpg | source=user | crop=adaptive
- danjiang-day: images/640_7.jpg | source=user | crop=adaptive
- danjiang-cables: images/640_8.jpg | source=user | crop=adaptive
- danjiang-sunset: images/640_9.jpg | source=user | crop=adaptive
- foster-petals: images/640_10.jpg | source=user | crop=adaptive
- foster-dusk: images/640_11.jpg | source=user | crop=adaptive
- newmuseum-before: images/640_12.jpg | source=user | crop=adaptive
- newmuseum-after: images/640_13.jpg | source=user | crop=adaptive
- newmuseum-model: images/640_14.jpg | source=user | crop=adaptive
- newmuseum-interior: images/640_15.jpg | source=user | crop=adaptive
- lacma-aerial: images/640_16.jpg | source=user | crop=adaptive
- lacma-exterior: images/640_17.jpg | source=user | crop=adaptive
- lacma-interior: images/640_18.jpg | source=user | crop=adaptive
- guggenheim-aerial: images/640_19.jpg | source=user | crop=adaptive
- guggenheim-dusk: images/640_20.jpg | source=user | crop=adaptive
- guggenheim-detail: images/640_21.jpg | source=user | crop=adaptive
- goethe-courtyard: images/640_22.jpg | source=user | crop=adaptive
- goethe-screen: images/640_23.jpg | source=user | crop=adaptive
- goethe-interior: images/640_24.jpg | source=user | crop=adaptive

## page_visualizations
- P12: table/record_table

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters