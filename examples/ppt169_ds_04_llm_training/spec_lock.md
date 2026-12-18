<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: ppt169

## communication
- primary_language: zh-CN
- audience: 大模型算法工程师、AI Infra 架构师与研发技术负责人
- objective: 讲清训练期与推理期双轮驱动的范式转移，拆解五阶段流水线、四层基础设施、三条对齐路线、测试时扩展曲线、推理成本与部署分层，并以 RLVR 三方协同闭环与四条工程忠告把分享转化为团队行动。
- core_message: 2025–2026 年大模型能力跃升由 RLVR 与测试时推理扩展双轮驱动；用高覆盖验证器与解耦的采样—训练—沙箱闭环，把更多可验证的思考 Token 高效转化为可用推理能力。
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: instructional, pyramid
- mode_behavior: 每页以 pyramid 结论式标题先给判断，用证据、结构图与数据展开；整体以 instructional 递进拆解为“范式 → 五阶段流水线 → 四层架构 → 路线对比 → 推理扩展 → 预算分层 → 成本结构 → 部署分层 → RLVR 闭环 → 工程忠告 → 行动”，讲稿先结论、再解释、再过渡。

## visual_style
- visual_style: custom
- visual_style_references: blueprint, swiss-minimal, data-journalism
- visual_style_behavior: Engineering field-manual aesthetic on warm technical paper and ink-black full-bleed pages: blueprint schematic line work, component codes, dimension brackets, leader annotations and faint dot/coordinate grids; sharp Swiss rectangular grids, asymmetric layouts, oversized whitespace and architectural numeral planes; data-journalism chart spines, sidebars, figure numbers, captions and source lines. Flat surfaces only, no shadows or glass; signal orange marks RLVR, key readings and actions, oscilloscope teal marks verification and secondary data, steel blue and sand support chart series; Consolas labels and giant numerals pair with Microsoft YaHei Chinese type.

## colors
- background: #F2F1EB
- secondary_bg: #E6E4DB
- primary: #111A1F
- accent: #E4572E
- secondary_accent: #0F766E
- body_text: #1D2A2F
- secondary_text: #5C696C
- divider: #C9C6BA
- dark_bg: #0A1216
- dark_panel: #122028
- on_dark: #F4F1E8
- on_dark_secondary: #95A6AA
- on_dark_hairline: #24343B
- amber_highlight: #FFB454
- orange_tint: #F7D8CD
- teal_tint: #D5E5E0
- steel_blue: #4C7C99
- sand: #C9A25E
- grid_line: #D8D5CA

## typography
- font_family: Microsoft YaHei
- title_family: Microsoft YaHei
- body_family: Microsoft YaHei
- display_family: Arial, Microsoft YaHei
- data_family: Consolas, Microsoft YaHei
- body: 22
- title: 40
- subtitle: 28
- lead: 24
- annotation: 16
- data: 16
- chart_label: 14
- diagram_title: 20
- diagram_body: 15
- eyebrow: 13
- footnote: 12
- cover_title: 76
- statement: 56
- stat_figure: 88
- cover_stat: 44
- callout: 36
- section_code: 30
- metric_mid: 28
- table_cell: 15
- table_header: 15

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/stack-2, tabler-outline/stack-3, tabler-outline/brain, tabler-outline/route, tabler-outline/route-2, tabler-outline/arrows-exchange, tabler-outline/refresh, tabler-outline/shield-check, tabler-outline/test-pipe, tabler-outline/code, tabler-outline/math, tabler-outline/terminal-2, tabler-outline/bolt, tabler-outline/gauge, tabler-outline/chart-line, tabler-outline/chart-bar, tabler-outline/clock, tabler-outline/currency-yen, tabler-outline/server-2, tabler-outline/server-cog, tabler-outline/cpu, tabler-outline/cpu-2, tabler-outline/network, tabler-outline/topology-star-3, tabler-outline/database, tabler-outline/cloud, tabler-outline/target-arrow, tabler-outline/adjustments, tabler-outline/scale, tabler-outline/flask, tabler-outline/activity, tabler-outline/progress-check, tabler-outline/thinking-high, tabler-outline/thinking-low, tabler-outline/git-branch, tabler-outline/bug, tabler-outline/puzzle, tabler-outline/robot, tabler-outline/checklist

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
- P12: anchor

## page_visualizations
- P05: table/comparison_matrix
- P06: chart/line_chart
- P08: chart/horizontal_bar_chart
- P09: table/record_table

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
