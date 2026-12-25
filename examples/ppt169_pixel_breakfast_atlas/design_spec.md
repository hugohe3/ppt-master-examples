<!-- ppt-master-schema: design-spec/v1 -->
# 中国早餐图鉴 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 中国早餐图鉴 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | unrestricted |
| Page Count | 16 |
| Primary Language | zh-CN |
| Target Audience | 大众文化科普与线上/现场趣味分享观众 |
| Communication Intent | 以 8-bit 像素图鉴形式科普中国 11 座城市 11 种经典早餐的风味工艺、可核数据对比与跨地域晨间饮食文化 |
| Desired Audience Outcome | 对 11 地代表性早餐的工艺密码、可核消费数据、风味版图及南北饮食共性与争议建立清晰、有趣、有据可查的认知 |
| Core Message / Ask / Action | 十一城早点各具烟火工艺，背后共享碳水热汤、现做现吃的中国晨间秩序 |
| Delivery Context | 线上与现场趣味文化科普分享 |
| Reading Mode | unrestricted |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit |
| Custom Animations | enabled — explicit |
| Narration Audio | disabled — default |
| Required Coverage | 完整覆盖 11 城 11 种经典早餐（北京豆汁焦圈、天津煎饼馃子、上海四大金刚、武汉热干面、广州肠粉与早茶、长沙米粉、重庆小面、西安肉夹馍与肉丸胡辣汤、兰州牛肉面、云南小锅米线、新疆烤包子与奶茶）的地域、核心食材工艺、年代与可核价格/吃法（肠粉唐代龙龛寺标明传说，无公开可核价格如实标注，耗时不虚构具体分钟数）；呈现 2024 年早餐品类与外出频次数据、跨地区共性与豆腐脑咸甜/胡辣汤流派争议（不含粽子）；末尾附全图鉴原生表格对照 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Visual style**: pixel-art

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| dish_doujiao.png | 8-bit pixel sprite of Beijing douzhi bowl with two crisp jiaoquan rings | no-crop | user | Existing |
| dish_jianbing.png | 8-bit pixel sprite of Tianjin jianbing guozi folded crepe roll | no-crop | user | Existing |
| dish_sidajingang.png | 8-bit pixel sprite of Shanghai Four Great Kings (dabing, youtiao, cifan, soymilk) | no-crop | user | Existing |
| dish_reganmian.png | 8-bit pixel sprite of Wuhan hot dry noodles lifted with chopsticks | no-crop | user | Existing |
| dish_changfen.png | 8-bit pixel sprite of Guangzhou steamed rice noodle rolls with soy sauce | no-crop | user | Existing |
| dish_changshafen.png | 8-bit pixel sprite of Changsha flat rice noodles topped with savory mazi | no-crop | user | Existing |
| dish_xiaomian.png | 8-bit pixel sprite of Chongqing spicy xiaomian with peanuts and chili | no-crop | user | Existing |
| dish_roujiamo.png | 8-bit pixel sprite of Xi'an crispy baijimo pork roujiamo | no-crop | user | Existing |
| dish_niuroumian.png | 8-bit pixel sprite of Lanzhou clear-broth beef noodles with radish and greens | no-crop | user | Existing |
| dish_xiaoguomixian.png | 8-bit pixel sprite of Yunnan small copper-pot rice noodles | no-crop | user | Existing |
| dish_kaobaozi.png | 8-bit pixel sprite of two golden Xinjiang baked samsa buns | no-crop | user | Existing |
| dish_naicha.png | 8-bit pixel sprite of Xinjiang salty milk tea bowl | no-crop | user | Existing |
| dish_doufunao.png | 8-bit pixel sprite of white doufunao tofu pudding bowl | no-crop | user | Existing |
| letter_title.png | 8-bit golden pixel lettering reading 中国早餐图鉴 | no-crop | user | Existing |
| letter_kaichi.png | 8-bit golden pixel lettering reading 开吃！ | no-crop | user | Existing |
| letter_complete.png | 8-bit golden pixel lettering reading 图鉴完成 | no-crop | user | Existing |
| hud_bracket.png | 8-bit golden corner frame bracket | no-crop | user | Existing |
| hud_chili.png | 8-bit red chili pepper stat icon | no-crop | user | Existing |
| hud_clock.png | 8-bit analog clock stat icon | no-crop | user | Existing |
| hud_coin.png | 8-bit square-hole golden coin stat icon | no-crop | user | Existing |
| hud_heart.png | 8-bit red pixel heart stat icon | no-crop | user | Existing |
| hud_rice.png | 8-bit steaming rice bowl stat icon | no-crop | user | Existing |
| hud_star.png | 8-bit golden star stat icon | no-crop | user | Existing |
| hud_steam.png | 8-bit rising steam puff icon | no-crop | user | Existing |
| hud_tile.png | 8-bit teal-slate inventory slot tile | no-crop | user | Existing |
| player_bowl.png | 8-bit pixel explorer holding a bowl | no-crop | user | Existing |
| player_cheer.png | 8-bit pixel explorer cheering with raised arms | no-crop | user | Existing |
| player_eat.png | 8-bit pixel explorer eating with chopsticks | no-crop | user | Existing |
| player_sit.png | 8-bit pixel explorer sitting on a stool | no-crop | user | Existing |
| player_stand.png | 8-bit pixel explorer standing front-facing | no-crop | user | Existing |
| player_walk.png | 8-bit pixel explorer walking right | no-crop | user | Existing |
| prop_bowl.png | 8-bit empty ceramic noodle bowl prop | no-crop | user | Existing |
| prop_chopsticks.png | 8-bit wooden chopsticks prop | no-crop | user | Existing |
| prop_copperpot.png | 8-bit red copper small pot prop | no-crop | user | Existing |
| prop_cup.png | 8-bit takeaway breakfast cup prop | no-crop | user | Existing |
| prop_spoon.png | 8-bit ceramic soup spoon prop | no-crop | user | Existing |
| prop_steamer.png | 8-bit bamboo dim sum steamer prop | no-crop | user | Existing |
| scene_ground.png | 8-bit dark cobblestone brick street tile strip | no-crop | user | Existing |
| scene_signboard.png | 8-bit golden-framed hanging shop signboard | no-crop | user | Existing |
| scene_stall.png | 8-bit striped-awning breakfast street stall cart | no-crop | user | Existing |
| scene_steamcloud.png | 8-bit wide fluffy steam cloud cluster | no-crop | user | Existing |

## Forbidden

- No AI-generated images (user)
- Do not include zongzi sweet-vs-savory debate in the breakfast atlas (user)
- Do not estimate unverified prices or fabricate specific preparation minute counts (user)
