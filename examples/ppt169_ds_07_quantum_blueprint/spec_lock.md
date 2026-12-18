<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: ppt169

## communication
- primary_language: zh-CN
- audience: 量子计算硬件工程师、前沿科技投资人、高校物理与电子研究团队
- objective: 讲清超导量子计算从 NISQ 门操控演示迈向千比特容错（FTQC）的工程卡点，依次拆解五级温区、四层全栈、三条物理路线、2019–2028 双轴演进、表面码纠错五步闭环、微秒时序预算与 BOM 成本，并以四大攻关方向和五条验收红线收束为可执行的工程判断。
- core_message: 解锁千比特容错的关键不是继续堆物理比特，而是把双比特门错误率压到 0.1% 以下，并用五级温区、四层全栈、微秒级实时解码闭环与可扩展的低温—微波—光互联体系把物理比特可靠地组织成逻辑比特。
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: pyramid, instructional
- mode_behavior: 全篇以 pyramid 立论——每页标题直接给出工程判断，用结构图、对比矩阵与数据展开；机制页以 instructional 拆解——按温区垂直链、四层全栈、五步闭环、时序预算、成本、攻关与验收递进建立理解；讲稿先结论、再解释结构与数字、最后过渡。

## visual_style
- visual_style: blueprint

## colors
- background: #071C2F
- secondary_bg: #0C2A42
- primary: #EAF5FC
- accent: #55E6EC
- secondary_accent: #FFB454
- body_text: #D3E3EF
- secondary_text: #8EB0C8
- divider: #2A5875
- grid_line: #16415E
- panel_raised: #103451
- panel_highlight: #123E59
- cyan_dim: #2C9AB0
- amber_dim: #D9862E
- steel_blue: #4E7E9E
- on_accent: #04202F
- white_dim: #A9C4D8

## typography
- font_family: Microsoft YaHei
- title_family: Microsoft YaHei
- body_family: Microsoft YaHei
- display_family: Arial, Microsoft YaHei
- data_family: Consolas, Microsoft YaHei
- body: 22
- title: 38
- subtitle: 26
- lead: 24
- annotation: 15
- data: 15
- chart_label: 14
- diagram_title: 19
- diagram_body: 15
- eyebrow: 13
- footnote: 12
- micro: 10
- cover_title: 66
- statement: 50
- stat_figure: 84
- cover_stat: 42
- callout: 32
- section_code: 28
- metric_mid: 26
- table_cell: 15
- table_header: 15

## icons
- library: tabler-outline
- stroke_width: 1.5
- inventory: tabler-outline/thermometer, tabler-outline/snowflake, tabler-outline/cpu, tabler-outline/cpu-2, tabler-outline/circuit-resistor, tabler-outline/wave-sine, tabler-outline/topology-star-3, tabler-outline/topology-ring-3, tabler-outline/atom, tabler-outline/stack-3, tabler-outline/server-2, tabler-outline/route, tabler-outline/route-2, tabler-outline/refresh, tabler-outline/clock, tabler-outline/clock-bolt, tabler-outline/gauge, tabler-outline/ruler, tabler-outline/shield-check, tabler-outline/checklist, tabler-outline/target-arrow, tabler-outline/currency-dollar, tabler-outline/chart-donut, tabler-outline/chart-line, tabler-outline/coins, tabler-outline/bolt, tabler-outline/arrows-exchange, tabler-outline/network

## page_rhythm
- P01: anchor
- P02: breathing
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: breathing
- P09: dense
- P10: dense
- P11: dense
- P12: anchor

## page_visualizations
- P05: table/comparison_matrix
- P06: chart/dual_axis_line_chart
- P09: chart/donut_chart

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
