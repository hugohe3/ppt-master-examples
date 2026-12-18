<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: ppt169

## communication
- primary_language: zh-CN
- audience: 城市交通与能源规划部门、城投平台与 ESG 基础设施投资机构
- objective: 以结论先行的编辑式白皮书叙事，用碳排路径、措施四象限、V2G 闭环、片区准备度、三阶段里程碑与 180 亿元投资账本支撑“把百万辆电动车变成城市移动储能”，并收束为三项制度保障、2026–2027 启动清单与 2035 终局。
- core_message: 电动化渗透率突破 55% 后，单纯加桩令晚高峰配电网过载风险上升 38%；以 V2G 与光储微电网协同把车变成移动储能，2026–2035 按“试点贯通 → 规模并网 → 零碳协同”三阶段推进，十年投入 180 亿元，2035 年实现晚高峰尖峰负荷削减 18%、交通年度减碳 1,450 万吨、全市总碳排压降 53.7%。
- consumption_mode: balanced

## mode
- mode: pyramid

## visual_style
- visual_style: editorial

## colors
- background: #F4F6F1
- secondary_bg: #E5ECE6
- primary: #12332F
- accent: #E5A13E
- accent_text: #7D4C08
- secondary_accent: #2F8C82
- secondary_accent_text: #1E615B
- body_text: #1E2E29
- secondary_text: #5D6F67
- divider: #CFD9D2
- dark_bg: #0B2421
- dark_panel: #143A35
- light_surface: #FBFCF8
- on_dark: #F4F6F1
- on_dark_muted: #A6BDB2
- lime_highlight: #D8E76B
- coral: #D46A4C
- coral_text: #A6452E
- sage: #9CC1B2
- slate_teal: #4E7D7A
- tint_teal: #DDEEEA
- tint_amber: #F7E8CB
- tint_lime: #EDF3CF
- tint_coral: #F6E1D9
- white: #FFFFFF

## typography
- font_family: Arial, Microsoft YaHei
- title_family: Georgia, SimSun
- body_family: Arial, Microsoft YaHei
- hero_stat_family: Georgia, SimSun
- section_num_family: Georgia, SimSun
- data_family: Arial, Microsoft YaHei
- cover_title: 64
- hero_stat: 80
- section_num: 72
- stat_display: 60
- stat_large: 54
- stat_num: 44
- stat_medium: 40
- title: 38
- subtitle: 24
- lead: 24
- card_title: 22
- body: 22
- body_compact: 19
- table_data: 16
- annotation: 16
- chart_label: 15
- label: 14
- footnote: 12
- page_number: 12

## icons
- library: tabler-outline
- stroke_width: 1.5
- inventory: tabler-outline/building-arch, tabler-outline/building-skyscraper, tabler-outline/building-factory, tabler-outline/building-community, tabler-outline/building-store, tabler-outline/charging-pile, tabler-outline/car, tabler-outline/bus, tabler-outline/truck, tabler-outline/bike, tabler-outline/walk, tabler-outline/bolt, tabler-outline/battery-charging, tabler-outline/solar-panel, tabler-outline/sun-electricity, tabler-outline/wind-electricity, tabler-outline/plug-connected, tabler-outline/power, tabler-outline/arrows-exchange, tabler-outline/exchange, tabler-outline/network, tabler-outline/route, tabler-outline/map-pin, tabler-outline/road, tabler-outline/chart-bar, tabler-outline/trending-up, tabler-outline/target-arrow, tabler-outline/flag, tabler-outline/calendar, tabler-outline/clock, tabler-outline/coins, tabler-outline/report-money, tabler-outline/leaf, tabler-outline/recycle, tabler-outline/shield-check, tabler-outline/scale, tabler-outline/gavel, tabler-outline/certificate, tabler-outline/file-text, tabler-outline/alert-triangle, tabler-outline/circle-check, tabler-outline/layout-grid, tabler-outline/world, tabler-outline/temperature, tabler-outline/parking

## page_rhythm
- P01: anchor
- P02: dense
- P03: breathing
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: anchor
- P09: dense
- P10: dense
- P11: breathing
- P12: anchor

## page_visualizations
- P04: chart/stacked_bar_chart
- P07: chart/horizontal_bar_chart
- P09: table/hierarchical_table

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- 禁止启动确认页面或在确认环节等待用户 (user)
- 禁止虚构第十二项措施或新增外部事实数据 (user)
