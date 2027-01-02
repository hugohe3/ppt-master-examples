<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 国家自然科学基金工学与信息科学部评审专家
- objective: 以 Qiu et al. (Science Advances, 2024) 公开实验建立双模柔性电子皮肤三维力解耦与鲜果采摘的实证基线，剖析温漂与指端曲率引起的精度衰减瓶颈，继而提出“温度-曲率在线联合标定 + 安全力窗闭环控制”拟研究方案、分层对照实验协议与量化考核指标，论证立项必要性与可行性。 / 评审专家认可温变与曲面安装耦合误差是制约易损鲜果无损采摘的核心科学瓶颈，确认拟开展多场联合标定、自适应力窗控制及三类鲜果对照实验逻辑严密、证据边界清晰、考核指标可核验。
- core_message: 在双模柔性电子皮肤基础上引入温度 T 与指端曲率 κ 在线联合标定矩阵，将鲜果抓取法向力稳定约束于安全力窗 [F_min(μ), F_max(E)] 内，显著压降误判与损伤风险。
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 10

## colors
- bg: #FFFFFF
- secondary_bg: #F7FBFF
- primary: #00578D
- accent: #B5121B
- secondary_accent: #88B6CF
- text: #152536
- secondary_text: #405F76
- divider: #A6BDCD

## typography
- title_family: Microsoft YaHei, Arial
- body_family: Microsoft YaHei, Arial
- title: 39
- subtitle: 24
- body: 20
- annotation: 16
- footnote: 15
- cover_title: 52
- cover_subtitle: 28
- chapter_num: 36
- display: 48
- font_family: Microsoft YaHei, Arial

## images
- image_01: images/Qiu_2024_bimodal_haptics_adp0348_p2_0.jpeg | source=user | crop=adaptive
- image_02: images/Qiu_2024_bimodal_haptics_adp0348_p4_1.jpeg | source=user | crop=adaptive
- image_03: images/Qiu_2024_bimodal_haptics_adp0348_p6_2.jpeg | source=user | crop=adaptive
- image_04: images/Qiu_2024_bimodal_haptics_adp0348_p7_3.jpeg | source=user | crop=adaptive
- image_05: images/Qiu_2024_bimodal_haptics_adp0348_p10_5.jpeg | source=user | crop=adaptive
- image_06: images/Qiu_2024_supplement_adp0348_p8_2.png | source=user | crop=adaptive
- image_07: images/Qiu_2024_supplement_adp0348_p11_5.png | source=user | crop=adaptive
- image_08: images/Qiu_2024_supplement_adp0348_p13_7.png | source=user | crop=adaptive
- image_09: images/Qiu_2024_supplement_adp0348_p15_9.png | source=user | crop=adaptive
- image_10: images/Qiu_2024_supplement_adp0348_p16_10.png | source=user | crop=adaptive
- image_11: images/Qiu_2024_supplement_adp0348_p17_11.png | source=user | crop=adaptive
- image_12: images/Qiu_2024_supplement_adp0348_p18_12.png | source=user | crop=adaptive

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
- P10: anchor

## page_visualizations
- P05: chart/horizontal_bar_chart
- P07: table/comparison_matrix
- P09: table/record_table
- P10: chart/grouped_bar_chart

## pptx_structure
- template_reuse_scope: layout
- template_adherence: strict
- mode: structured

## pptx_masters
- grant: 基金答辩

## pptx_layouts
- opening: grant | 申请封面 | template:01_cover
- evidence: grant | 自由正文 | template:02a_content_evidence
- closing: grant | 总结与展望 | template:03_ending

## page_pptx_layouts
- P01: opening
- P02: evidence
- P03: evidence
- P04: evidence
- P05: evidence
- P06: evidence
- P07: evidence
- P08: evidence
- P09: evidence
- P10: closing

## page_layouts
- P01: 01_cover
- P02: 02a_content_evidence
- P03: 02a_content_evidence
- P04: 02_content
- P05: 02_content
- P06: 02b_content_mechanism
- P07: 02_content
- P08: 02_content
- P09: 02_content
- P10: 03_ending

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images (user)
- No per-object custom animations; use slide transitions only (user)
- Do not claim Qiu et al. (2024) published results as the applicant team's prior work (user)
- Do not leak internal fact IDs such as F001-F039 onto visible slides (user)
- Avoid tinted box cards with top or left colored accent stripes outside template conventions (user)
