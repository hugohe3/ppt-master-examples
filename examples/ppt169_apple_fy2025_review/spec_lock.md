<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 苹果公司管理层、董事会与机构投资者
- objective: 结论先行呈现 FY2025 经营总评，逐层拆解增长来源、盈利质量、费用纪律与税项失真，暴露大中华区与可穿戴两处集中风险，使受众准确复述真实结构并明确下期复盘需补齐的三项交叉数据
- core_message: FY2025 总量健康（收入 $416,161M，+6.43%）、质量由服务抬升（毛利率 46.91%，可比净利 +7.72%），风险聚焦于大中华区（−3.85%）与可穿戴（−3.56%）两处可定位收缩序列
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: pyramid, briefing
- mode_behavior: 结论先行组织每页断言标题与结构证据，同时保持简报式完全覆核与中性口径边界，源表未覆盖的因果直述现有口径无法判定

## visual_style
- visual_style: custom
- visual_style_references: dark-tech, data-journalism
- visual_style_behavior: 深空钛黑锚点页（P01/P05/P08/P12）采用微网格、发光发丝线与高对比等宽数据碑，与库比蒂诺瓷白精算数据页交替推进；浅色页以纯白抬升发丝模块与原生图表/表格承载杂志级高密度财务分析，零冗余装饰

## colors
- background: #F5F5F7
- secondary_background: #FFFFFF
- primary: #1D1D1F
- accent: #0071E3
- secondary_accent: #16A34A
- body_text: #1D1D1F
- secondary_text: #6E6E73
- divider: #D2D2D7
- dark_canvas: #0E1015
- dark_surface: #171B24
- dark_divider: #2A3140
- dark_text: #F5F5F7
- dark_muted: #A1A1A6
- negative: #DC2626
- warning: #D97706
- grid: #E5E7EB

## typography
- font_family: Microsoft YaHei, Arial, sans-serif
- title_family: Microsoft YaHei, Arial, sans-serif
- body_family: Microsoft YaHei, Arial, sans-serif
- data_family: Consolas, monospace
- kpi_hero_family: Consolas, monospace
- body: 22
- title: 36
- subtitle: 28
- lead: 24
- data: 20
- annotation: 16
- footnote: 14
- kpi_hero: 56
- cover_title: 64

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/trending-up, tabler-outline/trending-down, tabler-outline/chart-bar, tabler-outline/world, tabler-outline/device-mobile, tabler-outline/cloud, tabler-outline/coin, tabler-outline/alert-triangle, tabler-outline/target, tabler-outline/file-text, tabler-outline/link, tabler-outline/calendar-stats, tabler-outline/scale, tabler-outline/help-circle, tabler-outline/shield-check, tabler-outline/arrow-right, simple-icons/apple

## page_rhythm
- P01: anchor
- P02: dense
- P03: breathing
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: breathing
- P11: dense
- P12: anchor

## page_visualizations
- P02: table/metric_table
- P03: chart/waterfall_chart
- P04: chart/grouped_bar_chart
- P05: chart/column_chart
- P06: chart/horizontal_bar_chart
- P07: chart/column_chart
- P08: chart/line_chart
- P09: chart/line_chart

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- NO Cambria (user)
- Zero AI image generation (user)
