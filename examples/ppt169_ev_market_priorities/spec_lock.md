<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 整车企业高管团队与海外业务/战略负责人
- objective: 让管理层接受“美国停滞、欧洲分化、新兴市场加速”三项判断，并批准 2026–2028 三级市场优先级、PHEV 先行产品节奏与 90 天行动事项
- core_message: 增量重心已从欧美转向新兴市场，2026–2028 应分级投入并以 PHEV 先行打开低渗透市场
- consumption_mode: text

## mode
- mode: pyramid

## visual_style
- visual_style: custom
- visual_style_references: swiss-minimal
- visual_style_behavior: 纯白底（#FFFFFF）MBB 战略咨询决策文档（仅 P01 封面为深藏青 #051C2C 满版锚点页），采用案头阅读文档密度（正文 14px）。每页内容页具备统一页眉页脚骨架：顶部 1–2 行行动标题（#051C2C 粗体）、灰色单位与展板索引副题及 1px 深藏青横线、右上角章节追踪器与平直角「讨论稿」标贴、左下角编号脚注与 IEA 来源行、右下角 Arial 页码。分析页左 2/3 为宽幅单主原生图表（Exhibit A）配下方精炼佐证条（Exhibit B），右 1/3 为「关键信息」编号要点栏配图上编号圆点 callout，栏底以浅灰底（#F7F7F7）加 3px 电蓝（#2251FF）左竖条呈现「对决策的含义」框。绝对纯平面，仅用 1px 发丝线与留白分隔，无卡片圆角、投影、渐变、图片与图标；藏青为主系列与标题，电蓝仅标当页唯一焦点，浅蓝承担次要系列，警示红仅标美国下滑与风险红线；表格全为 MBB 细横线表且数值右对齐用 Arial。

## colors
- background: #FFFFFF
- secondary_bg: #F2F2F2
- primary: #051C2C
- accent: #2251FF
- secondary_accent: #8FB8FF
- body_text: #333333
- secondary_text: #7F7F7F
- divider: #B7B7B7
- grid: #E3E3E3
- surface: #F7F7F7
- negative: #B3261E

## typography
- font_family: Microsoft YaHei
- title_family: Microsoft YaHei
- body_family: Microsoft YaHei
- data_family: Arial
- display_family: Arial
- kpi_family: Arial
- body: 14
- title: 24
- subtitle: 14
- lead: 16
- kpi: 28
- annotation: 12
- data: 12
- footnote: 10
- display: 40

## icons
- library: none
- inventory: none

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
- P11: breathing
- P12: dense
- P13: breathing
- P14: anchor

## page_visualizations
- P03: chart/dual_axis_line_chart
- P04: chart/stacked_bar_chart
- P05: chart/line_chart
- P06: chart/horizontal_bar_chart
- P07: chart/grouped_bar_chart
- P08: chart/stacked_area_chart
- P09: chart/waterfall_chart
- P10: table/comparison_matrix
- P12: table/record_table
- P14: table/metric_table

## pptx_structure
- mode: flat
- template_reuse_scope: style

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- NO rounded SaaS cards, NO drop shadows, NO gradients, NO dark-grid gimmicks (user)
- ZERO AI image generation, ZERO web images, ZERO icons (user)
