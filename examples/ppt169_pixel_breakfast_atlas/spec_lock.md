<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 对饮食文化感兴趣的普通观众
- objective: 图鉴式并列陈述中国 11 座城市代表性早餐的地域、食材、定型年代、可核价格、口味与吃法，以及全国早餐共性与南北争议，无中心论点 / 观众可快速扫读并对照 11 种中国代表性早餐的可核事实与地域差异，明确区分带年份的可核数据与标为 NO DATA 的未公开核验项
- core_message: 11 座城市，11 种碳水的醒法；11 条不同的碳水，同一件事：一天从一碗热的开始
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 16

## mode
- mode: briefing

## visual_style
- visual_style: pixel-art

## colors
- bg: #1B1D3A
- secondary_bg: #252850
- surface_elevation: #2E3263
- primary: #F7B94B
- accent: #EF5350
- secondary_accent: #4DD0E1
- tertiary_accent: #66BB6A
- text: #F4F1E8
- secondary_text: #A6B0D6
- divider: #4A528C

## images
- image_01: images/dish_doujiao.png | source=user | crop=no-crop
- image_02: images/dish_jianbing.png | source=user | crop=no-crop
- image_03: images/dish_sidajingang.png | source=user | crop=no-crop
- image_04: images/dish_reganmian.png | source=user | crop=no-crop
- image_05: images/dish_changfen.png | source=user | crop=no-crop
- image_06: images/dish_changshafen.png | source=user | crop=no-crop
- image_07: images/dish_xiaomian.png | source=user | crop=no-crop
- image_08: images/dish_roujiamo.png | source=user | crop=no-crop
- image_09: images/dish_niuroumian.png | source=user | crop=no-crop
- image_10: images/dish_xiaoguomixian.png | source=user | crop=no-crop
- image_11: images/dish_kaobaozi.png | source=user | crop=no-crop
- image_12: images/dish_naicha.png | source=user | crop=no-crop
- image_13: images/dish_doufunao.png | source=user | crop=no-crop
- image_14: images/prop_bowl.png | source=user | crop=no-crop
- image_15: images/prop_chopsticks.png | source=user | crop=no-crop
- image_16: images/prop_steamer.png | source=user | crop=no-crop
- image_17: images/prop_cup.png | source=user | crop=no-crop
- image_18: images/prop_copperpot.png | source=user | crop=no-crop
- image_19: images/prop_spoon.png | source=user | crop=no-crop
- image_20: images/hud_chili.png | source=user | crop=no-crop
- image_21: images/hud_coin.png | source=user | crop=no-crop
- image_22: images/hud_clock.png | source=user | crop=no-crop
- image_23: images/hud_rice.png | source=user | crop=no-crop
- image_24: images/hud_steam.png | source=user | crop=no-crop
- image_25: images/hud_star.png | source=user | crop=no-crop
- image_26: images/hud_tile.png | source=user | crop=no-crop
- image_27: images/hud_bracket.png | source=user | crop=no-crop
- image_28: images/hud_heart.png | source=user | crop=no-crop
- image_29: images/scene_ground.png | source=user | crop=no-crop
- image_30: images/scene_signboard.png | source=user | crop=no-crop
- image_31: images/scene_stall.png | source=user | crop=no-crop
- image_32: images/scene_steamcloud.png | source=user | crop=no-crop
- image_33: images/player_stand.png | source=user | crop=no-crop
- image_34: images/player_walk.png | source=user | crop=no-crop
- image_35: images/player_bowl.png | source=user | crop=no-crop
- image_36: images/player_eat.png | source=user | crop=no-crop
- image_37: images/player_cheer.png | source=user | crop=no-crop
- image_38: images/player_sit.png | source=user | crop=no-crop
- image_39: images/letter_title.png | source=user | crop=no-crop
- image_40: images/letter_kaichi.png | source=user | crop=no-crop
- image_41: images/letter_complete.png | source=user | crop=no-crop

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: breathing
- P08: dense
- P09: dense
- P10: dense
- P11: dense
- P12: breathing
- P13: dense
- P14: dense
- P15: dense
- P16: anchor

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Rounded corners (rx > 0) on pixel HUD frames and blocks — keep strict 0px sharp corners or 8-bit chamfered Office presets (user)
- Smooth gradients and blur or drop-shadow filters (user)
- AI-generated images — reuse existing 41 pixel-art PNG assets only (user)
- Internal fact IDs (F001–F052) or source filenames in visible slide text (user)
- Unverified price or minute estimates — display NO DATA in muted slate when no verifiable public source exists, and attach source year to every verified figure (user)
- Lettering PNGs without paired native editable text titles (user)
