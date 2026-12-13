<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- format: PPT 16:9
- viewBox: 0 0 1280 720

## communication
- primary_language: zh-CN
- audience: 关注中国传统岁时文化、自然物候与时令生活美学的普通读者与文化分享听众
- objective: 以 2026 权威交节时刻、三候物候与四季习俗系统拆解全年二十四节气，让读者掌握天文年轮规律并获得可查可收藏的四季手账参考。
- core_message: 二十四节气是随太阳高度角起伏运转的完整自然年轮——顺应四时物候与饮食风俗，把一年过成一本有节律的手账。
- consumption_mode: balanced

## mode
- mode: instructional

## visual_style
- visual_style: custom
- visual_style_references: soft-rounded
- visual_style_behavior: 柔和圆角四季水彩植物手账美学——未漂白棉纸底色搭配圆角卡片（rx 16/20）、药丸时间徽章与轻盈暖灰细线；每季 6 页按 6 种互补构图交替变化节奏，全部 24 个节气大题坚持原生楷体矢量文字。

## colors
- background: #FAF7F0
- secondary_bg: #F2ECE0
- surface: #FFFFFF
- primary: #2F6B5E
- accent: #A85527
- secondary_accent: #344E6B
- body_text: #222624
- secondary_text: #5C645E
- divider: #DDD5C7
- spring_primary: #2F6B5E
- spring_wash: #E6F2EE
- spring_accent: #D98245
- summer_primary: #1D6A6E
- summer_wash: #E4F1F2
- summer_accent: #C95B48
- autumn_primary: #A85527
- autumn_wash: #F6ECE4
- autumn_accent: #C68B2C
- winter_primary: #344E6B
- winter_wash: #E8EEF5
- winter_accent: #B8423A
- image_rendering: watercolor

## typography
- font_family: Microsoft YaHei, Segoe UI
- title_family: KaiTi, Cambria
- display_family: KaiTi, Cambria
- body_family: Microsoft YaHei, Segoe UI
- cover_title: 68
- term_title: 56
- chapter_title: 54
- title: 42
- subtitle: 28
- lead: 24
- body: 20
- annotation: 16
- footnote: 14

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/calendar-event, tabler-outline/clock, tabler-outline/compass, tabler-outline/sun-high, tabler-outline/leaf, tabler-outline/flower, tabler-outline/seedling, tabler-outline/droplet, tabler-outline/wind, tabler-outline/flame, tabler-outline/snowflake, tabler-outline/tools-kitchen-2, tabler-outline/cup, tabler-outline/sparkles, tabler-outline/book-2, tabler-outline/external-link, tabler-outline/chart-line, tabler-outline/table, tabler-outline/award

## images
- orn_ring: images/orn_ring.png | source=ai | crop=no-crop
- elem_lichun: images/elem_lichun.png | source=slice | crop=no-crop
- elem_yushui: images/elem_yushui.png | source=slice | crop=no-crop
- elem_jingzhe: images/elem_jingzhe.png | source=slice | crop=no-crop
- elem_chunfen: images/elem_chunfen.png | source=slice | crop=no-crop
- elem_qingming: images/elem_qingming.png | source=slice | crop=no-crop
- elem_guyu: images/elem_guyu.png | source=slice | crop=no-crop
- elem_lixia: images/elem_lixia.png | source=slice | crop=no-crop
- elem_xiaoman: images/elem_xiaoman.png | source=slice | crop=no-crop
- elem_mangzhong: images/elem_mangzhong.png | source=slice | crop=no-crop
- elem_xiazhi: images/elem_xiazhi.png | source=slice | crop=no-crop
- elem_xiaoshu: images/elem_xiaoshu.png | source=slice | crop=no-crop
- elem_dashu: images/elem_dashu.png | source=slice | crop=no-crop
- elem_liqiu: images/elem_liqiu.png | source=slice | crop=no-crop
- elem_chushu: images/elem_chushu.png | source=slice | crop=no-crop
- elem_bailu: images/elem_bailu.png | source=slice | crop=no-crop
- elem_qiufen: images/elem_qiufen.png | source=slice | crop=no-crop
- elem_hanlu: images/elem_hanlu.png | source=slice | crop=no-crop
- elem_shuangjiang: images/elem_shuangjiang.png | source=slice | crop=no-crop
- elem_lidong: images/elem_lidong.png | source=slice | crop=no-crop
- elem_xiaoxue: images/elem_xiaoxue.png | source=slice | crop=no-crop
- elem_daxue: images/elem_daxue.png | source=slice | crop=no-crop
- elem_dongzhi: images/elem_dongzhi.png | source=slice | crop=no-crop
- elem_xiaohan: images/elem_xiaohan.png | source=slice | crop=no-crop
- elem_dahan: images/elem_dahan.png | source=slice | crop=no-crop

## page_rhythm
- P01: anchor
- P02: dense
- P03: anchor
- P04: dense
- P05: dense
- P06: dense
- P07: breathing
- P08: dense
- P09: dense
- P10: anchor
- P11: dense
- P12: dense
- P13: dense
- P14: breathing
- P15: dense
- P16: dense
- P17: anchor
- P18: dense
- P19: dense
- P20: dense
- P21: breathing
- P22: dense
- P23: dense
- P24: anchor
- P25: dense
- P26: dense
- P27: dense
- P28: breathing
- P29: dense
- P30: dense
- P31: anchor

## page_visualizations
- P02: chart/line_chart
- P31: table/record_table

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Use native SVG text for ALL 24 solar-term titles (do NOT generate AI calligraphy text images) (user)
