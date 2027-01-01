<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 对中国传统岁时文化、物候观察、节气饮食与生活手账感兴趣的读者与演示观众
- objective: 按「立春起、大寒收」的传统节气年顺序，完整呈现 2026 年全年 24 节气精确交节时刻、黄经度数、太阳上中天仰角脉络、《月令七十二候集解》三候物候、南北传统食俗与手账小事，打造兼具观赏性与速查价值的岁时水彩图鉴 / 读懂一年四时黄道循环与太阳仰角节律，能按节气查阅 2026 精确交节时刻、辨识七十二候自然信号，并在生活中落地一件应季食俗或手账小事
- core_message: 一年是一个循黄道而行的环——2026 年从立春至大寒，以二十四节气七十二候为刻度，观察草木虫鱼变化，过有节律的四季生活
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 31

## mode
- mode: briefing

## visual_style
- visual_style: custom
- visual_style_behavior: Seasonal Botanical Rice-Paper Almanac synthesizing `ink-wash` literati rice-paper calmness, delicate seal accents, and organic botanical breathing room with `editorial` magazine typographic hierarchy, crisp hairline column dividers, and scannable metadata bars. Warm rice-paper ivory ground (`#FAF6EE` / `#FCF9F2`) evolves smoothly across four high-contrast East Asian seasonal accent pairs (`Spring` celadon `#2D6A4F` + apricot vermilion `#B85038`; `Summer` lotus teal `#1F6E6C` + pomegranate `#B83B28`; `Autumn` persimmon `#A64B24` + ginkgo `#9A6B1E`; `Winter` pine-soot blue `#2C4968` + wintersweet crimson `#A83228`), with open editorial zones and tight content-fitted frames rather than tall empty boxes.
- visual_style_references: ink-wash, editorial

## colors
- bg: #FAF6EE
- secondary_bg: #F2EBDD
- primary: #2D6A4F
- accent: #B85038
- secondary_accent: #1F6E6C
- text: #23211E
- secondary_text: #5A5349
- divider: #DDD3C2
- card_surface: #FCF9F2
- summer_accent: #B83B28
- autumn_primary: #A64B24
- autumn_accent: #9A6B1E
- winter_primary: #2C4968
- winter_accent: #A83228

## typography
- title_family: Cambria, KaiTi
- body_family: Calibri, Microsoft YaHei
- display: 64
- title: 38
- quote: 30
- subtitle: 24
- body: 20
- annotation: 17
- font_family: Source Serif 4, Noto Serif SC / Inter, Noto Sans SC

## images
- image_01: images/orn_ring.png | source=user | crop=no-crop
- image_02: images/elem_lichun.png | source=user | crop=no-crop
- image_03: images/elem_yushui.png | source=user | crop=no-crop
- image_04: images/elem_jingzhe.png | source=user | crop=no-crop
- image_05: images/elem_chunfen.png | source=user | crop=no-crop
- image_06: images/elem_qingming.png | source=user | crop=no-crop
- image_07: images/elem_guyu.png | source=user | crop=no-crop
- image_08: images/elem_lixia.png | source=user | crop=no-crop
- image_09: images/elem_xiaoman.png | source=user | crop=no-crop
- image_10: images/elem_mangzhong.png | source=user | crop=no-crop
- image_11: images/elem_xiazhi.png | source=user | crop=no-crop
- image_12: images/elem_xiaoshu.png | source=user | crop=no-crop
- image_13: images/elem_dashu.png | source=user | crop=no-crop
- image_14: images/elem_liqiu.png | source=user | crop=no-crop
- image_15: images/elem_chushu.png | source=user | crop=no-crop
- image_16: images/elem_bailu.png | source=user | crop=no-crop
- image_17: images/elem_qiufen.png | source=user | crop=no-crop
- image_18: images/elem_hanlu.png | source=user | crop=no-crop
- image_19: images/elem_shuangjiang.png | source=user | crop=no-crop
- image_20: images/elem_lidong.png | source=user | crop=no-crop
- image_21: images/elem_xiaoxue.png | source=user | crop=no-crop
- image_22: images/elem_daxue.png | source=user | crop=no-crop
- image_23: images/elem_dongzhi.png | source=user | crop=no-crop
- image_24: images/elem_xiaohan.png | source=user | crop=no-crop
- image_25: images/elem_dahan.png | source=user | crop=no-crop

## page_rhythm
- P01: anchor
- P02: dense
- P03: anchor
- P04: breathing
- P05: breathing
- P06: breathing
- P07: dense
- P08: breathing
- P09: breathing
- P10: anchor
- P11: breathing
- P12: breathing
- P13: breathing
- P14: dense
- P15: breathing
- P16: breathing
- P17: anchor
- P18: breathing
- P19: breathing
- P20: breathing
- P21: dense
- P22: breathing
- P23: breathing
- P24: anchor
- P25: breathing
- P26: breathing
- P27: breathing
- P28: dense
- P29: dense
- P30: breathing
- P31: dense

## page_visualizations
- P02: chart/line_chart
- P31: table/comparison_matrix

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images — reuse only the 25 pre-staged botanical watercolor PNGs in images/ (user)
- No internal fact IDs such as F075 or any F0xx code anywhere on visible slides (user)
- No awkward cropping of botanical watercolor PNGs — preserve natural proportions with fit=contain (user)
- No stretched empty bordered boxes or top-heavy dead-void cards (user)
