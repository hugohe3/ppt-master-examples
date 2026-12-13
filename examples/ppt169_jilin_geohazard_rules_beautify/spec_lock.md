<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 全省市、县级自然资源主管部门负责人及勘查、设计、施工、监理、管护等参建单位项目管理人员
- objective: 1:1 逐页权威解读《吉林省地质灾害治理工程项目管理办法》的出台背景、政策依据、主体框架、规范内容与主要特点，帮助市县自然资源部门及参建单位准确掌握全周期流程、职责、时限与红线
- core_message: 《办法》共七章28条，将省级以上地质灾害治理工程项目管理规范为入库精准、职责清晰、验收规范、管护到位、监督常态的全周期制度规程
- consumption_mode: text

## mode
- mode: custom
- mode_references: briefing
- mode_behavior: 以 briefing 为唯一叙述基底，严格执行 Beautify 1:1 逐字保真约束：源稿20页顺序、章节归属与每一字句逐字不变，不新增页码、页脚或源外正文字句；同级条款等权排布，沿用原文红蓝绿金语义强调层级。

## visual_style
- visual_style: custom
- visual_style_references: swiss-minimal, editorial
- visual_style_behavior: 政务蓝权威政策解读手册：冷白档案纸面与纯白卡片配合1px细灰蓝描边分层，深海蓝锚定页眉与章节胶囊，政务蓝承担结构与重点词强调，朱红专标法定红线与关键约束；页眉下以极简山形折线分割线作为自然资源跨页母题；流程页用原生 Office 箭形序列，P16 升级为原生语义表格，全部8张官方图件以无裁切白框原貌呈现。

## colors
- background: #F6F8FB
- secondary_bg: #FFFFFF
- primary: #0B5CAD
- accent: #C42B23
- secondary_accent: #083B73
- body_text: #1E293B
- secondary_text: #4E5D6C
- divider: #D6DFEA
- positive: #1B7A43
- highlight: #B45309
- surface_tint: #EDF3FA

## typography
- font_family: "Microsoft YaHei", Arial, sans-serif
- title_family: "Microsoft YaHei", Arial, sans-serif
- body_family: "Microsoft YaHei", Arial, sans-serif
- numeral_family: Arial, "Microsoft YaHei", sans-serif
- body: 20
- title: 34
- subtitle: 24
- annotation: 16
- cover_title: 48
- lead: 22
- clause: 16
- numeral: 28
- footnote: 14

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/book, tabler-outline/scale, tabler-outline/database, tabler-outline/building-bridge-2, tabler-outline/clipboard-check, tabler-outline/shield-check, tabler-outline/eye, tabler-outline/file-text, tabler-outline/map-pin, tabler-outline/clock, tabler-outline/archive, tabler-outline/list-check, tabler-outline/alert-triangle, tabler-outline/compass, tabler-outline/ruler-2, tabler-outline/helmet, tabler-outline/search, tabler-outline/circle-check, tabler-outline/mountain

## images
- emblem: images/1.jpeg | source=user | crop=no-crop
- p03_notice: images/2.png | source=user | crop=no-crop
- p04_gov: images/3.png | source=user | crop=no-crop
- p04_mnr: images/4.png | source=user | crop=no-crop
- p04_flk: images/5.png | source=user | crop=no-crop
- p07_procure: images/6.jpeg | source=user | crop=no-crop
- p07_lifelong: images/7.jpeg | source=user | crop=no-crop
- p12_subcontract: images/8.jpeg | source=user | crop=no-crop

## page_visualizations
- P16: table/record_table

## page_rhythm
- P01: anchor
- P02: anchor
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: dense
- P11: dense
- P12: breathing
- P13: dense
- P14: dense
- P15: dense
- P16: dense
- P17: dense
- P18: breathing
- P19: dense
- P20: anchor

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- preserve EVERY character/clause from all 20 slides — zero missing words, zero invented extra body copy, never split, merge, drop, or reorder any slide (user)
