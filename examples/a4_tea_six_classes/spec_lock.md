<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1240 1754
- format: A4 Print

## communication
- primary_language: zh-CN
- audience: 茶饮爱好者、新茶友、茶席讲者及需单页打印/近距速查的读者
- objective: 依据国家标准与博物馆科普框架，系统梳理中国六大茶类的加工工艺分野、汤色外观、冲泡参数与选购避坑，形成可打印速查的新中式东方茶谱手账 / 能按发酵光谱准确识别六大茶类，借助图表与速查表科学控温控时冲泡，避开常见选购误区，并清晰辨识公开资料中的两说冲突与未载明边界
- core_message: 决定一杯茶归属的不是茶树品种，而是加工工艺与发酵路径；依原料老嫩与器具差异控温出汤，坚守事实边界不臆测

## project
- outline_mode: unrestricted
- page_count: 10

## images
- image_01: images/cover_tea_ink_bg.jpg | source=user | crop=adaptive
- image_02: images/slice_01_green_tea.png | source=user | crop=no-crop
- image_03: images/slice_02_white_tea.png | source=user | crop=no-crop
- image_04: images/slice_03_yellow_tea.png | source=user | crop=no-crop
- image_05: images/slice_04_oolong_tea.png | source=user | crop=no-crop
- image_06: images/slice_05_black_tea.png | source=user | crop=no-crop
- image_07: images/slice_06_dark_tea.png | source=user | crop=no-crop

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images; use only the 7 pre-supplied images (user)
- Never display internal fact IDs (F001-F036) or internal filenames (*.facts.json) anywhere on slides, captions, tables, or closing credits (user)
- Never fabricate unrecorded oxidation percentages or unrecorded liquor color terms (e.g., white/oolong general liquor color or dark tea "红浓"); keep all NO DATA boundaries explicit (user)
- Avoid cluttered small boxes on the cover and prohibit low-contrast light text on light paper backgrounds (user)
