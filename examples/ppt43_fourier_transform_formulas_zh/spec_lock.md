<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1024 768
- format: PPT 4:3

## communication
- primary_language: zh-CN
- audience: 有高中数学基础的大学新生与做信号/图像/通信工程的开发者
- objective: 用一节 45 分钟公开课把时域到频域讲通，使听众能读懂并复述经典变换对与卷积定理、解释 FFT 为何更快、指认四类工程应用，并带走原生可编辑公式、图表与表格
- core_message: 傅里叶变换是一本可逆的字典，把「随时间怎么变」翻译成「由哪些频率组成」
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: instructional, briefing
- mode_behavior: 以教学阶梯为主干，每页一个可验证的理解台阶，页标题写成陈述句，上一页结论是下一页前提；instructional 负责概念分解、推导顺序与点击展开互动，briefing 负责变换对参考表与应用矩阵的中性均权陈列。

## visual_style
- visual_style: custom
- visual_style_references: swiss-minimal, editorial, data-journalism
- visual_style_behavior: 科学期刊与大学讲义跨页语言——swiss-minimal 定 12 栅格、0 px 硬边直角与大留白，editorial 提供细规则线、边注栏、括号注记、小节序号与衬线/黑体互文层级，data-journalism 负责原生图表、语义表格与来源刻度注记；公式独占浅灰带状区并配左侧 3 px 普鲁士蓝竖条；零阴影、零圆角卡片。

## colors
- background: #FFFFFF
- secondary_bg: #F2F4F7
- primary: #123B63
- accent: #C2452D
- secondary_accent: #2E7D7B
- body_text: #1B2027
- secondary_text: #5A6472
- divider: #D6DBE1

## typography
- font_family: Microsoft YaHei, Cambria, sans-serif
- title_family: SimSun, Cambria, serif
- body_family: Microsoft YaHei, Cambria, sans-serif
- formula_family: Cambria Math, serif
- annotation_family: Microsoft YaHei, Cambria, sans-serif
- footnote_family: Microsoft YaHei, Cambria, sans-serif
- display_family: SimSun, Cambria, serif
- body: 24
- title: 42
- subtitle: 32
- formula: 28
- annotation: 18
- footnote: 16
- display: 60

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/wave-sine, tabler-outline/math-function, tabler-outline/chart-histogram, tabler-outline/photo, tabler-outline/wifi, tabler-outline/activity-heartbeat, tabler-outline/music, tabler-outline/clock, tabler-outline/repeat, tabler-outline/book, tabler-outline/bulb, tabler-outline/arrows-right-left, tabler-outline/external-link, tabler-outline/click

## images
- p01: images/cover_wave_band.jpg | source=user | crop=adaptive

## page_visualizations
- P05: chart/column_chart
- P08: table/record_table
- P12: chart/grouped_bar_chart
- P14: table/record_table

## page_rhythm
- P01: anchor
- P02: breathing
- P03: dense
- P04: dense
- P05: dense
- P06: breathing
- P07: dense
- P08: dense
- P09: dense
- P10: dense
- P11: dense
- P12: dense
- P13: dense
- P14: dense
- P15: anchor

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Every single formula on the slides must be a genuine PowerPoint native editable OMML equation (user)
- NEVER use "position": "best_fit" on any line chart (user)
- zero shadows, zero rounded SaaS cards, 0 px sharp textbook corners (user)
