<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: ppt169

## communication
- primary_language: zh-CN
- audience: 建筑与设计专业学生及从业者、文化艺术爱好者、企业美学分享会听众
- objective: 以 18 页图片主导的作品深读，讲清 2026 年 8 座普利兹克奖得主新作各自的设计命题与关键事实，并收束为四种深耕姿态，兼供 30–40 分钟现场分享与会后留存查阅。
- core_message: 顶级建筑不是刻意的标新立异，而是在土地、材料、功能与时间中持续深耕的结果。
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: instructional, showcase
- mode_behavior: 以 instructional 的并列分解为骨架——每座建筑独占一页，页面标题就是这一页要教会听众的判断，同层级案例保持同一骨架以便横向比较；以 showcase 的图像主导为节奏——每页由一张实景主图确立焦点，文字只做指向与注释。开场用一次命题闸门交代全貌，章节页用大号章节编号切换节奏，收束用一次跨案例综合把 8 个案例收成四种深耕姿态。

## visual_style
- visual_style: custom
- visual_style_references: photo-editorial, editorial
- visual_style_behavior: 由 photo-editorial 负责图像主导——实景照片以满版、边出血或大比例块面承担页面脊梁，文字退到克制的栏与图注里，不与照片争焦点；由 editorial 负责文字侧的层级——细规则线、眉题、衬线标题与无衬线正文的对比、栏宽与基线节奏。装饰只用细线、编号与图注，页面保持平面，不使用装饰性阴影；图像上叠字时用定向渐变遮罩保护文字一侧。

## colors
- background: #F5F3EF
- secondary_bg: #E9E5DD
- primary: #1B2733
- accent: #B0552B
- secondary_accent: #3E5A72
- body_text: #23272E
- secondary_text: #6B7078
- divider: #D2CCC1
- inverse_text: #F5F3EF
- inverse_secondary_text: #A8A39A
- inverse_divider: #3B4754
- inverse_accent: #D97A4E

## typography
- font_family: Arial, Microsoft YaHei
- title_family: Cambria, SimSun
- body_family: Arial, Microsoft YaHei
- display_family: Cambria, SimSun
- body: 24
- title: 40
- subtitle: 30
- display: 88
- display_title: 56
- annotation: 18
- footnote: 14

## icons
- library: tabler-outline
- inventory: tabler-outline/map-pin, tabler-outline/droplet, tabler-outline/sun, tabler-outline/clock, tabler-outline/users, tabler-outline/building, tabler-outline/building-bridge, tabler-outline/building-arch, tabler-outline/wind, tabler-outline/ruler-measure, tabler-outline/tree, tabler-outline/wall, tabler-outline/grid-3x3, tabler-outline/palette, tabler-outline/calendar, tabler-outline/quote, tabler-outline/layers-union, tabler-outline/arrow-right
- stroke_width: 2

## images
- 640.jpg: images/640.jpg | source=user | crop=adaptive
- 640_1.jpg: images/640_1.jpg | source=user | crop=adaptive
- 640_2.jpg: images/640_2.jpg | source=user | crop=adaptive
- 640_3.jpg: images/640_3.jpg | source=user | crop=adaptive
- 640_4.jpg: images/640_4.jpg | source=user | crop=adaptive
- 640_5.jpg: images/640_5.jpg | source=user | crop=adaptive
- 640_6.jpg: images/640_6.jpg | source=user | crop=adaptive
- 640_7.jpg: images/640_7.jpg | source=user | crop=adaptive
- 640_8.jpg: images/640_8.jpg | source=user | crop=adaptive
- 640_9.jpg: images/640_9.jpg | source=user | crop=adaptive
- 640_10.jpg: images/640_10.jpg | source=user | crop=adaptive
- 640_11.jpg: images/640_11.jpg | source=user | crop=adaptive
- 640_12.jpg: images/640_12.jpg | source=user | crop=adaptive
- 640_13.jpg: images/640_13.jpg | source=user | crop=adaptive
- 640_14.jpg: images/640_14.jpg | source=user | crop=adaptive
- 640_15.jpg: images/640_15.jpg | source=user | crop=adaptive
- 640_16.jpg: images/640_16.jpg | source=user | crop=adaptive
- 640_17.jpg: images/640_17.jpg | source=user | crop=adaptive
- 640_18.jpg: images/640_18.jpg | source=user | crop=adaptive
- 640_19.jpg: images/640_19.jpg | source=user | crop=adaptive
- 640_20.jpg: images/640_20.jpg | source=user | crop=adaptive
- 640_21.jpg: images/640_21.jpg | source=user | crop=adaptive
- 640_22.jpg: images/640_22.jpg | source=user | crop=adaptive
- 640_23.jpg: images/640_23.jpg | source=user | crop=adaptive
- 640_24.jpg: images/640_24.jpg | source=user | crop=adaptive

## page_rhythm
- P01: anchor
- P02: anchor
- P03: dense
- P04: anchor
- P05: dense
- P06: dense
- P07: anchor
- P08: dense
- P09: dense
- P10: dense
- P11: anchor
- P12: dense
- P13: dense
- P14: dense
- P15: dense
- P16: dense
- P17: anchor
- P18: dense

## page_visualizations
- P15: table/record_table

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- 不要启动确认页面，也不要中途停下来等我确认 (user)
- 严禁修改其他已有项目目录与仓库内任何受版本跟踪的文件，严禁执行 git 写操作 (user)
