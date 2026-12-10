<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 关注中国宏观经济、希望在 12–15 分钟内建立 2025 年官方数据坐标系的专业与公众读者
- objective: 将国家统计局 2025 年统计公报核心指标按宏观坐标、产业与价格、内外需求、创新人口与绿色转型、综合口径五段清晰铺开，使读者能准确复述关键量级与结构张力并独立判断
- core_message: 2025 年中国国内生产总值 1,401,879 亿元、增长 5.0%；在人口减少 339 万人、物价低位、固投下降 3.8% 的背景下，最终消费、高技术外贸、新质生产力与绿色能源转型共同支撑全年运行
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: briefing
- mode_behavior: 中性完整高密度可扫读；标题直述主题与观察维度不作煽动，每页 core_message 概括覆盖范围；同级官方事实等权排布，仅在公报单列的总量或转折点处放大，全篇按五段展开并以客观事实与法定口径收束。

## visual_style
- visual_style: custom
- visual_style_references: data-journalism
- visual_style_behavior: 暖白出版纸底的中国统计公报与数据新闻栅格；图表与语义数据表作为页面脊椎，采用发丝分隔线、双色强调规则线与浅纸面抬起区，数字按涨跌语义着色，多位数统一千分位分隔符，整体平面克制无发光无装饰阴影。

## colors
- background: #F4F1EA
- secondary_bg: #FFFFFF
- primary: #123B57
- accent: #C0392B
- secondary_accent: #2E6F4E
- body_text: #1F2A30
- secondary_text: #5F6B72
- divider: #CFC7B8
- surface: #FFFFFF
- grid: #E4DED0
- positive: #2E6F4E
- warning: #C98B2E
- negative: #C0392B

## typography
- font_family: Microsoft YaHei
- title_family: SimSun
- body_family: Microsoft YaHei
- display_family: Times New Roman
- data_family: Arial
- annotation_family: Microsoft YaHei
- footnote_family: Microsoft YaHei
- body: 22
- title: 40
- subtitle: 28
- cover_title: 76
- display: 64
- lead: 26
- data: 18
- annotation: 18
- footnote: 16

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/chart-line, tabler-outline/chart-pie, tabler-outline/chart-bar, tabler-outline/building-factory-2, tabler-outline/plant-2, tabler-outline/building-store, tabler-outline/receipt, tabler-outline/shopping-cart, tabler-outline/building-bridge-2, tabler-outline/ship, tabler-outline/world, tabler-outline/cpu, tabler-outline/bulb, tabler-outline/users, tabler-outline/home, tabler-outline/briefcase, tabler-outline/coin, tabler-outline/shield-check, tabler-outline/bolt, tabler-outline/leaf, tabler-outline/file-text, tabler-outline/link, tabler-outline/trending-up, tabler-outline/trending-down, tabler-outline/info-circle

## page_rhythm
- P01: anchor
- P02: breathing
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: dense
- P11: dense
- P12: dense
- P13: anchor

## page_visualizations
- P03: chart/line_chart
- P04: chart/donut_chart
- P05: chart/column_chart
- P06: chart/horizontal_bar_chart
- P07: chart/grouped_bar_chart
- P08: table/metric_table
- P09: chart/column_chart
- P10: table/hierarchical_table
- P11: chart/horizontal_bar_chart
- P12: chart/pie_chart

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Zero AI image generation — 100% pure native DrawingML data journalism (user)
- NEVER nest <tspan> inside a <text> that has (or inherits) text-anchor="end" or text-anchor="middle" (user)
- NEVER put Chinese/full-width characters inside Consolas, monospace (user)
- NEVER use tofu-prone Unicode symbols (user)
