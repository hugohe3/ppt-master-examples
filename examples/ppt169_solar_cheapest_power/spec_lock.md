<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 能源、电力与产业投资决策者及其幕僚，熟悉 LCOE 但价格认知停留在 2018–2020 年旧价表
- objective: 用同一条权威成本曲线的先降后涨反转纠正过时价格认知，厘清制造学习率、亏损价、系统成本转移与电网消纳瓶颈，推动决策者在投资排序中将并网节点与可调度性置于组件单价之前
- core_message: 光伏已是多数市场最便宜的新增电源，但它不会自动更便宜；决定项目真实回报的不再是组件单价，而是并网位置与可调度性
- consumption_mode: balanced

## mode
- mode: pyramid

## visual_style
- visual_style: swiss-minimal

## colors
- background: #FFFFFF
- secondary_bg: #F4F5F6
- primary: #111111
- accent: #C8102E
- secondary_accent: #4B5966
- solar_ochre: #9A5D0A
- body_text: #1A1A1A
- secondary_text: #5E646B
- divider: #D2D6DC
- grid: #E8EBEE

## typography
- font_family: "Microsoft YaHei", Arial, sans-serif
- title_family: "Microsoft YaHei", Arial, sans-serif
- body_family: "Microsoft YaHei", Arial, sans-serif
- display_family: "Arial Black", "Microsoft YaHei", sans-serif
- kpi_family: "Arial Black", "Microsoft YaHei", sans-serif
- numeral_family: "Arial Black", "Microsoft YaHei", sans-serif
- data_family: Arial, "Microsoft YaHei", sans-serif
- body: 22
- title: 40
- subtitle: 30
- lead: 26
- data: 18
- annotation: 18
- footnote: 16
- display: 96
- kpi: 72
- numeral: 144

## icons
- library: tabler-outline
- stroke_width: 1.5
- inventory: tabler-outline/solar-panel, tabler-outline/building-factory-2, tabler-outline/battery-3, tabler-outline/plug-connected, tabler-outline/clock, tabler-outline/trending-down, tabler-outline/trending-up, tabler-outline/alert-triangle, tabler-outline/link, tabler-outline/arrow-narrow-right, tabler-outline/bolt, tabler-outline/scale, tabler-outline/chart-line, tabler-outline/world

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: anchor
- P05: breathing
- P06: dense
- P07: dense
- P08: breathing
- P09: dense
- P10: dense
- P11: dense
- P12: dense
- P13: dense
- P14: anchor

## page_visualizations
- P02: chart/line_chart
- P03: chart/horizontal_bar_chart
- P06: chart/area_chart
- P09: chart/stacked_bar_chart
- P10: chart/line_chart
- P11: chart/column_chart
- P12: chart/grouped_bar_chart
- P13: table/comparison_matrix

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- 严禁混用或平均 Lazard 与 IRENA 口径 (user)
- 零 AI 生图，全原生 DrawingML 数据与矢量图示 (user)
- 不套用暗黑微网格仪表盘，保留瑞士极简浅色能源经济简报风格 (user)
