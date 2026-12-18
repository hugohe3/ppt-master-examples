<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: ppt169

## communication
- primary_language: zh-CN
- audience: 对建筑美学感兴趣的普通听众、设计学习者及会后独立阅读者
- objective: 以实景和四组作品对读，让听众说出设计如何改变人的体验，能按项目复查作品和图源。
- core_message: 看一座建筑怎样引人行走、看景和停留，就能读懂它的形式如何回应场所。
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: instructional, showcase
- mode_behavior: 用四个观察问题串起四对案例。先让观众在照片中找到线索，再用一句空间判断解释它，细节页之后留出静观时刻。最后从阅读室中的人回到日常使用，另页供检索。

## visual_style
- visual_style: custom
- visual_style_references: photo-editorial, editorial
- visual_style_behavior: 让混凝土转角、金属檐线和门洞的开口感引导取景。整幅照片与不对称组图换气，标题用有笔锋的宋体，正文用疏朗黑体。小号图注、对齐的边栏和细线延续建筑读物的节奏。以材质本身构成肌理，墨绿衬托光线，陶红标出观察重点。

## colors
- background: #F7F4EC
- secondary_bg: #E7E8DE
- primary: #102F2C
- accent: #A33F25
- secondary_accent: #33655E
- body_text: #203632
- secondary_text: #52635B
- divider: #B9C1B6
- inverse: #FFFCF4
- inverse_muted: #DAE5DC
- highlight: #FFBA89

## typography
- font_family: Microsoft YaHei, Arial, sans-serif
- title_family: SimSun, Cambria, serif
- body_family: Microsoft YaHei, Arial, sans-serif
- display_family: SimSun, Cambria, serif
- body: 24
- title: 44
- subtitle: 30
- display: 84
- annotation: 18
- footnote: 15

## icons
- library: none
- inventory: none

## images
- suzhou: images/640.jpg | source=user | crop=adaptive
- passage: images/640_1.jpg | source=user | crop=adaptive
- water: images/640_2.jpg | source=user | crop=adaptive
- arena: images/640_3.jpg | source=user | crop=adaptive
- arena-view: images/640_4.jpg | source=user | crop=adaptive
- theatre: images/theatre.jpg | source=user | crop=adaptive
- bands: images/640_6.jpg | source=user | crop=adaptive
- profile: images/640_7.jpg | source=user | crop=adaptive
- wires: images/640_8.jpg | source=user | crop=adaptive
- sunset: images/640_9.jpg | source=user | crop=adaptive
- petals: images/640_10.jpg | source=user | crop=adaptive
- shanghai: images/640_11.jpg | source=user | crop=adaptive
- sanaa: images/640_12.jpg | source=user | crop=adaptive
- oma: images/640_13.jpg | source=user | crop=adaptive
- model: images/640_14.jpg | source=user | crop=adaptive
- stair: images/640_15.jpg | source=user | crop=adaptive
- aerial: images/640_16.jpg | source=user | crop=adaptive
- street: images/640_17.jpg | source=user | crop=adaptive
- gallery: images/640_18.jpg | source=user | crop=adaptive
- ink: images/gallery-ink.jpg | source=user | crop=adaptive
- coast: images/640_19.jpg | source=user | crop=adaptive
- facade: images/640_20.jpg | source=user | crop=adaptive
- metal: images/640_21.jpg | source=user | crop=adaptive
- court: images/640_22.jpg | source=user | crop=adaptive
- brick: images/640_23.jpg | source=user | crop=adaptive
- people: images/640_24.jpg | source=user | crop=adaptive

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: breathing
- P05: anchor
- P06: dense
- P07: dense
- P08: breathing
- P09: anchor
- P10: dense
- P11: dense
- P12: breathing
- P13: anchor
- P14: dense
- P15: breathing
- P16: dense

## page_visualizations
- P16: table/record_table

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- 不要启动确认页面也不要中途停下来等我确认 (user)
- 严禁修改 `ppt-master/projects/` 下任何其他已有项目目录 (user)
- 严禁修改 `ppt-master` 仓库内任何受版本跟踪的代码、提示词、文档或测试文件 (user)
- 严禁执行 git 写操作 (user)
