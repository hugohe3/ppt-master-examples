<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1242 1660
- format: Xiaohongshu (RED)

## communication
- primary_language: zh-CN
- audience: 中国大陆普通家庭的小红书读者（非医护），多为家里有孩子或老人、希望一次性把家用急救包配对配齐并可长按保存备用的人
- objective: 让读者按四类骨架配齐家用急救包、清退红药水/紫药水与过期药并合规破坏包装丢弃、定好阴凉避童存放位与每 3 个月自查节奏，并掌握割伤与烫伤的正确现场处置流程
- core_message: 急救包不是囤药，而是「止血包扎 + 清洗消毒 + 常用药 + 工具防护」四类齐全、避开禁用旧物、固定阴凉存放、每 3 个月自查一次，并掌握割伤与烫伤正确流程
- consumption_mode: text

## mode
- mode: custom
- mode_references: instructional
- mode_behavior: 按「先建四类心智骨架 → 两页展开采购明细 → 纠偏清退旧物 → 存放与复检落地 → 物资保质期数据对比 → 割伤与烫伤两条实操流程图 → 一张总表收尾」的教学顺序推进；页标题直指本页教什么；四个同级大类平行展开；现场急救按「先动作、再参数、旁挂禁忌注记」排布。

## visual_style
- visual_style: custom
- visual_style_references: sketch-notes, editorial
- visual_style_behavior: 以 sketch-notes 提供暖米纸底、柔和低饱和手绘色块、轻盈手账墨线与纯平面无厚重投影的亲和质地；以 editorial 建立清晰眉题、发丝分隔线、等宽卡片序号、大号数字锚点、非机械均分的功能区块与充裕留白的杂志级竖版秩序。

## colors
- background: #FBF6EC
- secondary_bg: #F2E8D5
- primary: #1F6F5C
- accent: #D94F3D
- secondary_accent: #E8A33D
- body_text: #2B2A26
- secondary_text: #6B6558
- divider: #D9CDB8
- surface: #FFFDF7
- block_shade: #EFE3CC
- positive: #2E7D5B
- warning: #D9822B
- negative: #C0392B
- image_rendering: custom
- image_rendering_references: sketch-notes
- image_rendering_behavior: 暖米纸编辑手绘插画风——中等均匀粗细的炭黑手绘墨线（#2B2A26）带轻微自然抖动；色彩从草本墨绿（#1F6F5C）、暖朱红（#D94F3D）、暖赭黄（#E8A33D）派生为低饱和柔和水彩平涂并轻微溢出轮廓；全平面 2D 无投影无 3D；纯净透明背景独立呈现物件或温和动作示意，无任何文字、数字或标签，九幅插画共用同一线宽与手绘笔触。

## typography
- font_family: Microsoft YaHei, Arial, sans-serif
- title_family: SimHei, Arial, sans-serif
- body_family: Microsoft YaHei, Arial, sans-serif
- display_family: SimHei, Consolas, sans-serif
- hero_number_family: SimHei, Consolas, sans-serif
- step_number_family: Consolas, Microsoft YaHei, monospace
- data_family: Consolas, Microsoft YaHei, monospace
- body: 38
- title: 76
- subtitle: 46
- lead: 44
- kicker: 30
- annotation: 30
- table_cell: 32
- display: 124
- hero_number: 88
- step_number: 48
- footnote: 24

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/first-aid-kit, tabler-outline/bandage, tabler-outline/vaccine-bottle, tabler-outline/pills, tabler-outline/thermometer, tabler-outline/scissors, tabler-outline/droplet, tabler-outline/flame, tabler-outline/alert-triangle, tabler-outline/trash, tabler-outline/calendar-repeat, tabler-outline/clock-hour-3, tabler-outline/phone-call, tabler-outline/ban, tabler-outline/hand-stop, tabler-outline/mask, tabler-outline/shield-check, tabler-outline/cut, tabler-outline/tools, tabler-outline/bottle, tabler-outline/stethoscope, tabler-outline/medical-cross, tabler-outline/snowflake, tabler-outline/bath, tabler-outline/clipboard-list, tabler-outline/home, tabler-outline/bulb, tabler-outline/emergency-bed, tabler-outline/circle-number-1, tabler-outline/circle-number-2, tabler-outline/circle-number-3, tabler-outline/circle-number-4, tabler-outline/circle-number-5, tabler-outline/arrow-narrow-right, tabler-outline/car, tabler-outline/lock, tabler-outline/sun-off, tabler-outline/heart-rate-monitor, tabler-outline/check, tabler-outline/x

## images
- p01_cover: images/cover_kit.png | source=ai | crop=no-crop
- p02_bandage: images/kit_bandage.png | source=ai | crop=no-crop
- p02_antiseptic: images/kit_antiseptic.png | source=ai | crop=no-crop
- p02_medicine: images/kit_medicine.png | source=ai | crop=no-crop
- p02_tools: images/kit_tools.png | source=ai | crop=no-crop
- p05_clear_out: images/clear_out_drugs.png | source=ai | crop=no-crop
- p06_storage: images/kit_storage.png | source=ai | crop=no-crop
- p08_cut_press: images/cut_press.png | source=ai | crop=no-crop
- p09_burn_water: images/burn_water.png | source=ai | crop=no-crop

## page_rhythm
- P01: anchor
- P02: anchor
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: breathing
- P08: dense
- P09: dense
- P10: anchor

## page_visualizations
- P07: chart/horizontal_bar_chart
- P10: table/record_table

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
