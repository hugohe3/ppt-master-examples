<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 董事会成员、管理层与机构投资分析团队
- objective: 汇报并复盘 Apple Inc. FY2025 经营实绩，揭示服务引擎对营收增量与毛利扩张的主导贡献，还原欧盟一次性税项后的真实可比盈利增速，并聚焦管理层待收口的三大战略追问 / 明确掌握全年九项指标改善、服务结构杠杆与可比净利口径，将治理注意力精准聚焦至大中华区、可穿戴与服务细分敞口三项待补充内部口径的战略议题
- core_message: FY2025 净销售额达 416,161 百万美元（+6.43%），服务扛起 51.7% 收入增量与 77.6% 毛利增量，剔税可比净利增速 +7.72%；两大收缩聚焦大中华区（−3.85%）与可穿戴（−3.56%），需补充三项内部口径完成董事会收口
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 12

## mode
- mode: pyramid

## visual_style
- visual_style: custom
- visual_style_behavior: Institutional financial ledger aesthetic combining Swiss modular grid restraint with data-journalism analytical authority. Deep-charcoal executive cover opening into crisp warm-white paper interior slides ruled by thin hairline dividers instead of heavy box stacks, tabular lining numerals, generous whitespace, and disciplined semantic color coding where emerald-teal highlights the Services engine and crimson-vermilion marks solely the two contractions and the EU tax spike.
- visual_style_references: swiss-minimal, data-journalism

## colors
- bg: #FAFAF9
- secondary_bg: #F1F5F9
- primary: #1E3A5F
- accent: #0F766E
- secondary_accent: #B91C1C
- text: #111827
- secondary_text: #475569
- divider: #CBD5E1

## typography
- title_family: Arial, Microsoft YaHei
- body_family: Arial, Microsoft YaHei
- body: 18
- title: 36
- subtitle: 24
- annotation: 16
- font_family: Space Grotesk, Noto Sans SC / Inter, Noto Sans SC

## icons
- library: tabler-outline
- inventory: tabler-outline/chart-bar, tabler-outline/trending-up, tabler-outline/trending-down, tabler-outline/alert-circle, tabler-outline/scale, tabler-outline/globe, tabler-outline/device-watch, tabler-outline/layers-linked, tabler-outline/click, tabler-outline/pdf, tabler-outline/external-link, tabler-outline/shield, tabler-outline/check, tabler-outline/receipt-tax, tabler-outline/cpu, simple-icons/apple
- stroke_width: 1.5

## page_rhythm
- P01: anchor
- P02: dense
- P03: breathing
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: breathing
- P09: dense
- P10: dense
- P11: breathing
- P12: anchor

## page_visualizations
- P02: table/record_table
- P03: chart/waterfall_chart
- P04: chart/grouped_bar_chart
- P05: chart/line_chart
- P06: chart/horizontal_bar_chart
- P07: chart/horizontal_bar_chart
- P08: chart/line_chart
- P09: chart/grouped_bar_chart
- P10: chart/column_chart

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Zero bitmap or AI-generated images on any slide; pure vector, native charts, and native tables only (user)
- Never print internal workbook sheet names or .xlsx filenames on any slide; cite official Apple Newsroom FY2025 Q1–Q4 Unaudited Condensed Consolidated Financial Statements cleanly (user)
- Avoid high-risk missing-glyph Unicode symbols such as ↗ ↘ ▸ ➔; use standard arrows or bundled vector icons only (user)
- Reserve crimson-vermilion alert accent (#B91C1C) strictly for the two contractions (Greater China −3.85%, Wearables −3.56%) and the FY24 Q4 EU State Aid tax spike (50.23%) (user)
