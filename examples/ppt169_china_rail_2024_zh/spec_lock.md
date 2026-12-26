<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 来访的省交通运输部门代表团（处级与业务骨干），熟悉交通运输统计口径，尚未系统通读《2024年铁道统计公报》
- objective: 完整准确汇报 2024 年全国铁路运输生产、投资建设、装备、路网、国际对照、绿色减排与科技安全监管数据，使来访方能复述核心数值及同比方向并清晰核对公报与世界银行口径出处
- core_message: 2024 年全国铁路客运量跃升至 43.12 亿人（+11.9%）创历史新高，货运总量连涨六年（51.75 亿吨，+2.8%）而周转量小幅回落（-1.6%）且集装箱领涨，8,506 亿元投资托举营业里程扩至 16.2 万公里（高铁 4.8 万公里、电化率 76.2%），主要污染物六年大幅下降而单位能耗微升 1.3%
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: pyramid, briefing
- mode_behavior: 开篇采用 pyramid 将全年核心结论前置至封面与第 2 页总览，主体按 briefing 等权推进客运、货运、周转与班列、装备、路网、国际对照、绿色减排与科技安全监管各板块，每页标题写成可复述的判断句，板块内先总量后结构，末页回到三条可核对判断收束。

## visual_style
- visual_style: custom
- visual_style_references: data-journalism, swiss-minimal, photo-editorial
- visual_style_behavior: 由 data-journalism 统领白底数据页的多栏证据密度、精准图表、边注与页底来源条；由 swiss-minimal 确立严谨左对齐建筑栅格、0px 直角边界、2px 铁轨基准线与 1px 发丝分隔线，全程禁用圆角卡片堆叠与装饰性投影；由 photo-editorial 统领纪实摄影页，采用干净锋利的画幅切分或整幅出血影调底板（杜绝生硬白边羽化），文字落于压暗安静区，并严格保留 CC 摄影师与协议署名。白底高密度数据版面与深色纪实影像版面交替形成清晰呼吸节奏。

## colors
- background: #FFFFFF
- secondary_bg: #F2F5F9
- primary: #0B3A6F
- accent: #C8102E
- secondary_accent: #1E6FB8
- body_text: #1E2733
- secondary_text: #5A6775
- divider: #D8DEE6
- surface: #F8FAFC
- grid: #E6EBF1
- scrim: #0A1B2E
- positive: #2E7D32
- negative: #C62828

## typography
- font_family: Microsoft YaHei, Arial, sans-serif
- title_family: SimHei, Arial, sans-serif
- body_family: Microsoft YaHei, Arial, sans-serif
- display_family: SimHei, Arial, sans-serif
- kpi_family: SimHei, Arial, sans-serif
- annotation_family: Microsoft YaHei, Arial, sans-serif
- footnote_family: Microsoft YaHei, Arial, sans-serif
- body: 22
- title: 38
- subtitle: 28
- lead: 24
- cover_title: 68
- display: 56
- kpi: 44
- annotation: 18
- footnote: 14

## icons
- library: chunk-filled
- inventory: icons/chunk-filled/train.svg, icons/chunk-filled/users.svg, icons/chunk-filled/truck.svg, icons/chunk-filled/box.svg, icons/chunk-filled/fire.svg, icons/chunk-filled/factory.svg, icons/chunk-filled/droplet.svg, icons/chunk-filled/seedling.svg, icons/chunk-filled/leaf.svg, icons/chunk-filled/recycle.svg, icons/chunk-filled/bridge.svg, icons/chunk-filled/route.svg, icons/chunk-filled/coin.svg, icons/chunk-filled/shield-check.svg, icons/chunk-filled/badge-check.svg, icons/chunk-filled/trophy.svg, icons/chunk-filled/lightbulb.svg, icons/chunk-filled/globe.svg, icons/chunk-filled/gauge-high.svg, icons/chunk-filled/file.svg

## images
- p01: images/fuxing_train.jpg | source=user | crop=adaptive
- p04: images/beijing_south_station.jpg | source=user | crop=adaptive
- p05: images/shanghai_hongqiao_plate.jpg | source=user | crop=adaptive
- p09: images/fuxing_interior.jpg | source=user | crop=adaptive
- p10: images/danyang_kunshan_bridge_plate.jpg | source=user | crop=adaptive
- p12: images/qinghai_tibet_railway.jpg | source=user | crop=adaptive
- p14: images/fuxing_train_closing.jpg | source=user | crop=adaptive

## page_visualizations
- P03: chart/column_chart
- P04: table/hierarchical_table
- P06: chart/column_chart
- P07: chart/horizontal_bar_chart
- P08: chart/area_chart
- P09: table/record_table
- P11: chart/line_chart
- P12: chart/line_chart

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: dense
- P05: breathing
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: dense
- P11: dense
- P12: dense
- P13: dense
- P14: anchor

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Zero AI image generation — use these authentic CC documentary photographs + image_treat.py semantic plates (user)
- zero rounded SaaS card clutter (user)
