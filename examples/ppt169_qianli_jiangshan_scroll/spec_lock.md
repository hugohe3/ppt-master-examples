<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 对中国古典绘画、文物史料、传统矿彩工艺与当代文化转译有兴趣的普通文化受众与展览观众
- objective: 以叙事导览方式呈现北宋《千里江山图》的画卷尺度、十八岁创作考据、五层青绿矿彩工艺、九百年流传与当代回响，让观众真正“看见”这卷近十二米的青绿长卷 / 理解并记住《千里江山图》的历史脉络（清晰区分1113年蔡京题跋与清初梁清标定名）、五层矿物叠彩工艺、自右向左展卷节奏，并在演后愿意细赏长卷细节
- core_message: 十八岁的希孟以半年心血与五层矿彩在近十二米绢帛上织出“众星之孤月”；留出一下午，慢慢把十二米青绿江山看完。
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 14

## mode
- mode: narrative

## visual_style
- visual_style: editorial

## colors
- bg: #F4EFE4
- secondary_bg: #EAE2D0
- primary: #1C5D7A
- accent: #B83B2A
- secondary_accent: #2B7A62
- text: #1D222B
- secondary_text: #525B66
- divider: #D5CBB8
- dark_background: #12161D
- dark_surface: #1A202B
- dark_text: #F2EDE2
- dark_secondary_text: #B8B2A6
- azurite_light: #3A8CAE
- malachite_light: #4BA384
- silk_gold: #C9A45C

## typography
- title_family: Georgia, SimSun, serif
- body_family: Arial, Microsoft YaHei, sans-serif
- display: 44
- title: 38
- subtitle: 26
- body: 20
- annotation: 16
- footnote: 13
- font_family: Source Serif 4, Noto Serif SC / Inter, Noto Sans SC

## icons
- library: tabler-outline
- inventory: tabler-outline/brush, tabler-outline/mountain, tabler-outline/compass, tabler-outline/clock, tabler-outline/history, tabler-outline/calendar, tabler-outline/eye, tabler-outline/book, tabler-outline/archive, tabler-outline/award, tabler-outline/feather, tabler-outline/sparkles, tabler-outline/layers-union, tabler-outline/palette, tabler-outline/ruler, tabler-outline/map-pin, tabler-outline/ticket, tabler-outline/theater, tabler-outline/building-bank
- stroke_width: 1.5

## images
- image_01: images/scroll_start.jpg | source=user | crop=adaptive
- image_02: images/scroll_section1.jpg | source=user | crop=adaptive
- image_03: images/scroll_bridge.jpg | source=user | crop=adaptive
- image_04: images/scroll_river1_faded.jpg | source=user | crop=adaptive
- image_05: images/scroll_end.jpg | source=user | crop=adaptive
- image_06: images/scroll_strip.jpg | source=user | crop=no-crop
- image_07: images/mineral_azurite.png | source=user | crop=no-crop
- image_08: images/mineral_malachite.png | source=user | crop=no-crop
- image_09: images/pigment_ochre_dish.png | source=user | crop=no-crop
- image_10: images/song_brush.png | source=user | crop=no-crop
- image_11: images/cinnabar_seal.png | source=user | crop=no-crop
- image_12: images/silk_scroll_roll.png | source=user | crop=no-crop

## page_rhythm
- P01: anchor
- P02: dense
- P03: breathing
- P04: breathing
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: breathing
- P10: dense
- P11: dense
- P12: dense
- P13: anchor
- P14: dense

## page_visualizations
- P06: table/record_table
- P10: chart/horizontal_bar_chart
- P11: chart/donut_chart
- P14: table/record_table

## pptx_structure
- template_reuse_scope: style
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images (user)
- Never print internal F001-F099 fact IDs or source filenames in any slide SVG, table cell, title, or speaker note (user)
