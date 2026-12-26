<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 省交通运输部门代表团（轨道交通与综合运输业务骨干及决策层）
- objective: 依据国家铁路局《2024年铁道统计公报》与 World Bank IS.RRS.TOTL.KM 口径数据，全面解读2024年中国铁路客运、货运、装备、路网建设、国际对照、节能减排与安全监管表现。 / 清晰掌握2024年中国铁路关键运行指标、结构分化特征、国际路网增速位次与统计口径边界，便于现场研讨与会后归档核查。
- core_message: 2024年中国铁路客运创43.12亿人次新高、货运连涨六年达51.75亿吨、路网达16.2万公里且二氧化硫排放六年压降91.4%，呈现规模攀升、结构向高铁集装箱集中与治理绿色韧性并进的立体图景。
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 14

## mode
- mode: pyramid

## visual_style
- visual_style: data-journalism

## colors
- bg: #F7F8FA
- secondary_bg: #ECEFF4
- primary: #173B66
- accent: #C62828
- secondary_accent: #2863A0
- text: #1A2433
- secondary_text: #4B586B
- divider: #CBD5E1

## typography
- title_family: Arial, Microsoft YaHei
- body_family: Arial, Microsoft YaHei
- body: 20
- title: 36
- subtitle: 24
- annotation: 15
- font_family: Arial, Microsoft YaHei

## images
- image_01: images/fuxing_train.jpg | source=user | crop=adaptive
- image_02: images/beijing_south_station.jpg | source=user | crop=adaptive
- image_03: images/shanghai_hongqiao_plate.jpg | source=user | crop=adaptive
- image_04: images/fuxing_interior.jpg | source=user | crop=adaptive
- image_05: images/danyang_kunshan_bridge_plate.jpg | source=user | crop=adaptive
- image_06: images/qinghai_tibet_railway.jpg | source=user | crop=adaptive
- image_07: images/fuxing_train_closing.jpg | source=user | crop=adaptive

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

## page_visualizations
- P03: chart/column_chart
- P04: table/hierarchical_table
- P06: chart/column_chart
- P07: chart/horizontal_bar_chart
- P08: chart/line_chart
- P09: table/record_table
- P11: chart/line_chart
- P12: chart/line_chart

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images (user)
- No SVG or XML comment fragments inside visible labels or text elements (user)
