<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- format: PPT 16:9
- viewBox: 0 0 1280 720

## communication
- primary_language: zh-CN
- audience: 苹果公司经营管理层、董事会审计与战略复盘委员、机构投资分析团队
- objective: 以零残差财报事实核清 FY2025 总量、服务增长引擎、品类/地区分化、毛利杠杆与欧盟一次性税项校正，促使管理层形成四项共识并在下期带回三项缺失交叉口径数据。
- core_message: FY2025 苹果净销售额创 416,161M 新高（+6.43%），服务单业务扛起 51.7% 收入增量与 77.6% 毛利增量；剔除欧盟 10,246M 税项后可比净利润增长 +7.72%；风险高度聚焦大中华区（-3.85%）与可穿戴（-3.56%）。
- consumption_mode: text

## mode
- mode: custom
- mode_references: pyramid
- mode_behavior: State every verified financial conclusion directly in the assertion headline, open with the consolidated annual ledger and zero-residual bridge, drill down through quarterly cadence, Services growth engine, category/region divergence, and margin/OpEx discipline, reconcile the headline-vs-comparable net-income distortion with explicit mathematical evidence, and close with three open management questions and audited official PDF provenance.

## visual_style
- visual_style: custom
- visual_style_references: data-journalism, swiss-minimal
- visual_style_behavior: Paper-White Financial Ledger Editorial — archival white paper field with subtle cool-alabaster tonal washes, deep slate-navy display typography, crisp single-weight horizontal and vertical hairline rules instead of heavy dark boxed cards, circular lettered/numbered section indices, vertical left accent bars for primary callouts, rigorous Swiss modular column alignment with generous negative space, flat publication-grade elevation without decorative shadows or sci-fi chrome, and meaning-coded institutional data colors.

## colors
- background: #FFFFFF
- secondary_bg: #F7F9FC
- primary: #14213D
- accent: #1D569C
- secondary_accent: #7AA3CF
- body_text: #1E293B
- secondary_text: #5B6B7F
- divider: #D8DEE6
- positive: #1E7E53
- negative: #B4342C
- warning: #9A6700
- surface: #F1F5F9
- grid: #E8EDF3

## typography
- font_family: Microsoft YaHei, Segoe UI, sans-serif
- title_family: Microsoft YaHei, Segoe UI, sans-serif
- body_family: Microsoft YaHei, Segoe UI, sans-serif
- cover_title_family: Microsoft YaHei, Segoe UI, sans-serif
- hero_number_family: Consolas, monospace
- data_family: Consolas, monospace
- cover_title: 54
- hero_number: 48
- title: 34
- kpi_value: 28
- subtitle: 22
- body: 20
- table_cell: 17
- annotation: 15
- footnote: 13

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: simple-icons/apple, tabler-outline/trending-up, tabler-outline/trending-down, tabler-outline/alert-triangle, tabler-outline/file-text, tabler-outline/external-link, tabler-outline/scale, tabler-outline/world, tabler-outline/device-watch, tabler-outline/layers-subtract, tabler-outline/search, tabler-outline/shield-check

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: dense
- P11: breathing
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
- Zero AI image generation (user)
- never put Chinese characters inside Consolas! (user)
- NO dark obsidian/titanium micro-grid cover, NO sci-fi snip1Rect bevelled cards, NO neon dark boxes! (user)
