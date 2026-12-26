<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 900 383
- format: WeChat Article Header

## communication
- primary_language: zh-CN
- audience: 关注现代文档排版与技术写作的微信公众号读者（零 Typst 前置基础，移动端信息流缩略图浏览）
- objective: 制作《Typst 入门》四篇连载文章及封面/完结关注引导的 6 帧公众号横幅系列，清晰传达 Typst 极速编译、语义标记、数学直写与中文排版最小配置 / 在手机信息流缩略图尺寸下迅速识别连载期号与核心亮点，点击阅读并关注公众号完整跟读四篇教程
- core_message: 少配置样式，也能排出精良文档；关注本号，跟完四篇《Typst 入门》
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 6

## mode
- mode: instructional

## visual_style
- visual_style: swiss-minimal

## colors
- bg: #FAF8F5
- secondary_bg: #FFFFFF
- primary: #141619
- accent: #D92D20
- secondary_accent: #C82820
- text: #1C1F24
- secondary_text: #575B63
- divider: #D8D5CE

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: breathing
- P05: dense
- P06: anchor

## page_visualizations
- P06: table/record_table

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No bitmap, photo, or AI-generated images (user)
- No technical meta-text such as "PowerPoint 原生可编辑 OMML 公式" or "PPT Master" on visible banners (user)
- Do not bind Morph anchors to the OMML equation or the native table container (user)
- Do not use high-risk missing-glyph Unicode symbols such as ↗, ↘, ▸, or ➔ (user)
