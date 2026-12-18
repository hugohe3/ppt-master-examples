<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: ppt169

## communication
- primary_language: zh-CN
- audience: 独立游戏发行商、早期游戏投资人与社区核心玩家（关注已验证的愿望单与试玩数据、长尾潜力、团队交付力与清晰交易结构）
- objective: 用 24 万愿望单、96% 好评与 3.8 小时试玩证明需求已被验证，以三环玩法、转化漏斗、玩家热词、对标坐标、精干预算与平台结构逐层举证，推动对方认可 300 万元发行合作/项目制融资诉求与 16 万套回本安全垫并进入下一步洽谈。
- core_message: 12 人团队以 85% 完成度的《星港纪事》验证了高留存像素建造冒险需求；投入 300 万元完成欧美日主播投放与主机实体铺货，2026 Q3 全球发售即可把 24 万愿望单转为 60 万套首年销量，且仅 16 万套即可回本。
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: narrative, pyramid, showcase
- mode_behavior: 封面与收官以 showcase 的巨字与强主视觉先声夺人；正文每页先给一句判断句标题，再以证据图与数据展开（pyramid）；全篇沿“已验证的需求 → 玩家为何停不下来 → 赛道坐标与安全垫 → 300 万如何推上全球货架”的叙事弧推进（narrative），页间以承接句衔接。

## visual_style
- visual_style: custom
- visual_style_references: brutalist, zine
- visual_style_behavior: 以 brutalist 的粗黑框线、非对称分栏、报头巨字、满幅字号跳变与裸露栅格为骨架；以 zine 的剪贴色块、错位套印、半调网点、旋转贴纸与纸纹制造独立刊物拼贴感。暖新闻纸底、近黑墨色与朱红/钴蓝/荧光黄三色高饱和专色，四角半径 0，4–6 px 粗黑描边与 0 模糊硬边偏移色块；Impact/SimHei 压阵、微软雅黑正文、Consolas 数据注记；不使用柔和渐变、模糊软阴影或圆角卡片阵列。

## colors
- background: #F2E9D8
- secondary_bg: #E6DAC3
- surface: #FFF8EA
- primary: #111111
- accent: #FF4B2B
- secondary_accent: #2147FF
- highlight: #FFD84D
- body_text: #15120E
- secondary_text: #5E5548
- divider: #111111
- dark_bg: #111111
- dark_panel: #1C1A17
- on_dark: #F7EFDD
- on_dark_secondary: #C7BBA5
- vermilion_tint: #FFD9CF
- cobalt_tint: #D7DEFF
- yellow_tint: #FFF0B8
- muted_ink: #8B816F
- image_rendering: custom
- image_rendering_references: pixel-art, screen-print
- image_rendering_behavior: 以 16-bit 像素冒险游戏的严格像素栅格与无抗锯齿硬边为主体，所有形体由清晰色块像素构成；叠加丝网印刷式 3–5 色平涂专色、天空与云雾中可见的半调网点、1–2 像素轻微套印错位与约 15% 纸纹颗粒。整体平涂无渐变、无写实光影，像一帧被独立刊物印刷重排的像素游戏海报；画面不出现任何可读文字、数字、标志或水印。

## typography
- font_family: Microsoft YaHei, sans-serif
- title_family: Impact, SimHei, sans-serif
- body_family: Microsoft YaHei, sans-serif
- data_family: Consolas, Microsoft YaHei, monospace
- display_family: Impact, SimHei, sans-serif
- hero_family: Impact, SimHei, sans-serif
- stat_family: Impact, SimHei, sans-serif
- body: 24
- title: 44
- subtitle: 28
- lead: 24
- subhead: 20
- metric: 32
- index: 36
- annotation: 18
- data: 16
- eyebrow: 13
- footnote: 12
- cover_title: 88
- closing_title: 64
- hero: 104
- stat: 48

## icons
- library: chunk-filled
- inventory: chunk-filled/compass, chunk-filled/ship, chunk-filled/hammer, chunk-filled/heart, chunk-filled/users, chunk-filled/mailbox, chunk-filled/coin, chunk-filled/chart-bar, chunk-filled/chart-line, chunk-filled/funnel, chunk-filled/target-arrow, chunk-filled/rocket, chunk-filled/calendar, chunk-filled/globe, chunk-filled/flag, chunk-filled/ticket, chunk-filled/music, chunk-filled/book-open, chunk-filled/language, chunk-filled/fire, chunk-filled/sparkles, chunk-filled/shield-check, chunk-filled/checkmark, chunk-filled/truck, chunk-filled/wrench, chunk-filled/star, chunk-filled/trophy, chunk-filled/lightbulb, simple-icons/steam, simple-icons/steamdeck, simple-icons/nintendoswitch, simple-icons/playstation5, simple-icons/xbox

## images
- cover_starport_hero.jpg: images/cover_starport_hero.jpg | source=ai | crop=no-crop
- closing_fleet_horizon.jpg: images/closing_fleet_horizon.jpg | source=ai | crop=no-crop

## page_rhythm
- P01: anchor
- P02: breathing
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: breathing
- P08: dense
- P09: dense
- P10: dense
- P11: anchor
- P12: anchor

## page_visualizations
- P04: chart/funnel_chart
- P05: chart/scatter_chart
- P06: table/comparison_matrix
- P08: table/metric_table
- P09: chart/donut_chart

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
