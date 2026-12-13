<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 900 383
- format: wechat

## communication
- primary_language: zh-CN
- audience: 微信公众号“Typst 入门”四篇技术连载的中文读者（高校学生、科研写作者与技术文档作者，尚未系统学过 Typst）
- objective: 建立高辨识度的四篇连载公众号头图系列，让读者在缩略图下瞬间认出同一系列与当前主题、读懂逐字取自 typst-doc-cn 的真实语法对照，并在文末明确路线促成关注
- core_message: Typst 让你少配置样式也能排出精良文档——四篇上手导引、标记语法、数学公式与中文排版
- consumption_mode: presentation

## mode
- mode: custom
- mode_references: instructional
- mode_behavior: 系列识别横幅教学组：头图确立系列主标、核心主张与四篇标尺；四张章节横幅遵循“章节序号 + 核心主题 + 逐字源码与排版结果直接对照”的阶梯式入门结构；文末收束为四篇索引与关注动作，标题采用凝练名词短语或短主张。

## visual_style
- visual_style: custom
- visual_style_references: swiss-minimal
- visual_style_behavior: 校样台（Proof Table）瑞士网格排版美学：暖档案校样纸底、四角裁切线与极细基线网格、印墨黑宋体大字、校对红插入光标与章轨游标、墨黑等宽排字条配克制语法色；严格左对齐与模块网格，纯平面、无投影、无渐变、零位图。

## colors
- background: #FAF7F2
- secondary_bg: #F1ECE3
- primary: #17191C
- accent: #CF3B2A
- secondary_accent: #7EC8A7
- body_text: #17191C
- secondary_text: #595E66
- divider: #D8D2C8
- code_bg: #1A1D22
- code_text: #F4F1EA
- code_keyword: #E8715D

## typography
- font_family: Microsoft YaHei, Arial, sans-serif
- title_family: SimSun, Georgia, serif
- body_family: Microsoft YaHei, Arial, sans-serif
- display_family: SimSun, Georgia, serif
- code_family: Consolas, Microsoft YaHei, monospace
- display: 78
- title: 38
- subtitle: 24
- lead: 22
- body: 20
- code: 18
- annotation: 16
- footnote: 14

## icons
- library: none
- inventory: none

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: dense
- P05: dense
- P06: anchor

## page_visualizations
- P06: table/record_table

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Pure high-craft editorial typography with NO raster AI images (user)
- Morph NEVER targets any data-pptx-replace-with="table" or formula container (user)
