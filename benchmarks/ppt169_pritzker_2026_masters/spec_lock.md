<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 建筑与艺术设计爱好者、文化策划人、设计机构团队及关注全球当代建筑地标的读者
- objective: 以“水岸文脉—结构共生—时间土地”三重策展脉络系统赏析2026年8座普利兹克奖大师新作，让观众清晰记忆8座地标与对应大师的长期深耕方法，并获得可留存查阅的画册级专题档案
- core_message: 2026年亮相的8座普利兹克大师新作证明，所有传世建筑经典皆源于对空间、自然、人文与时间长达数十年的坚守，而非转瞬即逝的网红奇观
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: showcase, narrative
- mode_behavior: Combine showcase's visual-led architectural presence and rhythmic build-and-release pacing with narrative's three-act curatorial arc (regional water & historical memory → structural boundary-breaking & urban coexistence → twenty-year devotion & earth-rooted climate wisdom), framed by a quantitative generational overview and a reference dossier.

## visual_style
- visual_style: custom
- visual_style_references: photo-editorial, editorial
- visual_style_behavior: Museum-monograph architectural editorial pairing photo-editorial full-bleed and shaped architectural photo apertures (stepped concrete, elliptical amphitheatre, diagonal tension-blade, arched steel-petal, faceted deconstructivist polygon) and tonal derivatives with editorial magazine columns, hairline architectural rules, oversized serif exhibition numerals, flat-to-scrim elevation, and crisp alabaster-to-obsidian gallery transitions.

## colors
- background: #F6F3EE
- secondary_bg: #EAE4DA
- primary: #1C1B19
- accent: #B55436
- secondary_accent: #4A6173
- body_text: #2B2926
- secondary_text: #666058
- divider: #D6CEC2
- surface: #FFFFFF
- scrim: #141311
- grid: #E2DBD0

## typography
- font_family: Microsoft YaHei, Segoe UI, sans-serif
- title_family: SimSun, Cambria, serif
- body_family: Microsoft YaHei, Segoe UI, sans-serif
- display_family: SimSun, Cambria, serif
- annotation_family: Microsoft YaHei, Consolas, monospace
- hero_numeral: 64
- cover_title: 54
- chapter_title: 46
- title: 36
- subtitle: 26
- lead: 24
- body: 22
- annotation: 16
- footnote: 14

## icons
- library: tabler-outline
- stroke_width: 1.5
- inventory: tabler-outline/building-arch, tabler-outline/building-bridge, tabler-outline/map-pin, tabler-outline/calendar, tabler-outline/award, tabler-outline/compass, tabler-outline/ruler-2, tabler-outline/wind, tabler-outline/sun, tabler-outline/clock, tabler-outline/layers-intersect, tabler-outline/eye

## images
- p01_darkplate: images/640_19_darkplate.jpg | source=user | crop=adaptive
- p03_mist: images/640_2_mist.jpg | source=user | crop=adaptive
- p04_exterior: images/640.jpg | source=user | crop=adaptive
- p04_interior: images/640_1.jpg | source=user | crop=adaptive
- p04_rooftop: images/640_2.jpg | source=user | crop=adaptive
- p05_panoramic: images/640_10.jpg | source=user | crop=adaptive
- p05_petals: images/640_11.jpg | source=user | crop=adaptive
- p06_arena_ext: images/640_3.jpg | source=user | crop=adaptive
- p06_arena_aerial: images/640_4.jpg | source=user | crop=adaptive
- p06_roman_mono: images/640_5_mono.jpg | source=user | crop=adaptive
- p06_arena_facade: images/640_6.jpg | source=user | crop=adaptive
- p07_slate: images/640_8_slate.jpg | source=user | crop=adaptive
- p08_bridge_hero: images/640_7.jpg | source=user | crop=adaptive
- p08_bridge_struct: images/640_8.jpg | source=user | crop=adaptive
- p08_bridge_profile: images/640_9.jpg | source=user | crop=adaptive
- p09_newmuseum_before: images/640_12_before.jpg | source=user | crop=adaptive
- p09_newmuseum_after: images/640_13.jpg | source=user | crop=adaptive
- p09_newmuseum_model: images/640_14.jpg | source=user | crop=no-crop
- p09_newmuseum_int: images/640_15.jpg | source=user | crop=adaptive
- p11_lacma_ext: images/640_16.jpg | source=user | crop=adaptive
- p11_lacma_pano: images/640_17.jpg | source=user | crop=adaptive
- p11_lacma_int: images/640_18.jpg | source=user | crop=adaptive
- p12_gehry_hero: images/640_19.jpg | source=user | crop=adaptive
- p12_gehry_facets: images/640_20.jpg | source=user | crop=adaptive
- p12_gehry_detail: images/640_21.jpg | source=user | crop=adaptive
- p13_kere_ext: images/640_22.jpg | source=user | crop=adaptive
- p13_kere_courtyard: images/640_23.jpg | source=user | crop=adaptive
- p13_kere_int: images/640_24.jpg | source=user | crop=adaptive

## page_visualizations
- P02: chart/horizontal_bar_chart
- P14: table/record_table

## page_rhythm
- P01: anchor
- P02: dense
- P03: anchor
- P04: dense
- P05: dense
- P06: dense
- P07: anchor
- P08: breathing
- P09: dense
- P10: anchor
- P11: dense
- P12: breathing
- P13: dense
- P14: dense
- P15: anchor

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
