<!-- ppt-master-schema: design-spec/v1 -->
# 中国早餐图鉴 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 中国早餐图鉴 (Pixel Breakfast Atlas) |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 16 |
| Primary Language | zh-CN |
| Target Audience | 对饮食文化感兴趣的普通观众 |
| Communication Intent | 图鉴式并列陈述中国 11 座城市代表性早餐的地域、食材、定型年代、可核价格、口味与吃法，以及全国早餐共性与南北争议，无中心论点 |
| Desired Audience Outcome | 观众可快速扫读并对照 11 种中国代表性早餐的可核事实与地域差异，明确区分带年份的可核数据与标为 NO DATA 的未公开核验项 |
| Core Message / Ask / Action | 11 座城市，11 种碳水的醒法；11 条不同的碳水，同一件事：一天从一碗热的开始 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Required Coverage | 11 座城市早餐图鉴条目（北京豆汁焦圈、天津煎饼馃子、上海四大金刚、武汉热干面、广州肠粉与早茶、长沙米粉、重庆小面、西安肉夹馍与肉丸胡辣汤、兰州牛肉面、云南小锅米线、新疆烤包子与奶茶）；2024 年早餐共性调查数据（50.62%、46.40%、56.97%、3元）；豆腐脑咸甜与胡辣汤南北两大争议；全图鉴 7×12 原生对照表与诚实数据规则（核验数值标年份，无公开来源标 NO DATA） |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: briefing
- **Visual style**: pixel-art

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #1B1D3A | Arcade midnight primary canvas |
| Secondary background | #252850 | Stepped HUD panels and entry containers |
| Surface elevation | #2E3263 | Active HUD headers, inset trays, and table header |
| Primary | #F7B94B | Warm breakfast gold — titles, entry badges, active progress slots |
| Accent | #EF5350 | Chili red — spice meters, debate contrast, warning callouts |
| Secondary accent | #4DD0E1 | Pixel cyan — city tags, HUD labels, secondary data marks |
| Tertiary accent | #66BB6A | Pixel mint — verified indicators, herbal marks, completion chips |
| Body text | #F4F1E8 | Steam ivory — primary copy on dark ground |
| Secondary text | #A6B0D6 | Muted slate — source years, metadata, captions, NO DATA |
| Divider | #4A528C | Crisp 2–3px solid pixel panel borders and stepped rules |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| dish_doujiao.png | Pixel-art Beijing Douzhi and Jiaoquan dish sprite | no-crop | user | Existing |
| dish_jianbing.png | Pixel-art Tianjin Jianbing Guozi dish sprite | no-crop | user | Existing |
| dish_sidajingang.png | Pixel-art Shanghai Four Heavenly Kings breakfast set sprite | no-crop | user | Existing |
| dish_reganmian.png | Pixel-art Wuhan Hot Dry Noodles dish sprite | no-crop | user | Existing |
| dish_changfen.png | Pixel-art Guangzhou Rice Noodle Roll dish sprite | no-crop | user | Existing |
| dish_changshafen.png | Pixel-art Changsha Flat Rice Noodles dish sprite | no-crop | user | Existing |
| dish_xiaomian.png | Pixel-art Chongqing Xiaomian dish sprite | no-crop | user | Existing |
| dish_roujiamo.png | Pixel-art Xi'an Roujiamo dish sprite | no-crop | user | Existing |
| dish_niuroumian.png | Pixel-art Lanzhou Beef Noodles dish sprite | no-crop | user | Existing |
| dish_xiaoguomixian.png | Pixel-art Yunnan Small-Pot Rice Noodles dish sprite | no-crop | user | Existing |
| dish_kaobaozi.png | Pixel-art Xinjiang Baked Buns (Samsa) dish sprite | no-crop | user | Existing |
| dish_naicha.png | Pixel-art Xinjiang Salted Milk Tea sprite | no-crop | user | Existing |
| dish_doufunao.png | Pixel-art Doufunao / Douhua bowl sprite | no-crop | user | Existing |
| prop_bowl.png | Pixel-art ceramic bowl prop | no-crop | user | Existing |
| prop_chopsticks.png | Pixel-art chopsticks prop | no-crop | user | Existing |
| prop_steamer.png | Pixel-art bamboo steamer prop | no-crop | user | Existing |
| prop_cup.png | Pixel-art breakfast cup prop | no-crop | user | Existing |
| prop_copperpot.png | Pixel-art Yunnan red copper pot prop | no-crop | user | Existing |
| prop_spoon.png | Pixel-art soup spoon prop | no-crop | user | Existing |
| hud_chili.png | Pixel-art chili spice HUD icon | no-crop | user | Existing |
| hud_coin.png | Pixel-art coin price HUD icon | no-crop | user | Existing |
| hud_clock.png | Pixel-art clock preparation rhythm HUD icon | no-crop | user | Existing |
| hud_rice.png | Pixel-art grain/carb HUD icon | no-crop | user | Existing |
| hud_steam.png | Pixel-art hot steam HUD icon | no-crop | user | Existing |
| hud_star.png | Pixel-art star badge HUD icon | no-crop | user | Existing |
| hud_tile.png | Pixel-art floor tile pattern unit | no-crop | user | Existing |
| hud_bracket.png | Pixel-art HUD corner bracket ornament | no-crop | user | Existing |
| hud_heart.png | Pixel-art heart completion HUD icon | no-crop | user | Existing |
| scene_ground.png | Pixel-art tiled arcade street ground band | no-crop | user | Existing |
| scene_signboard.png | Pixel-art hanging golden breakfast shop signboard | no-crop | user | Existing |
| scene_stall.png | Pixel-art street breakfast stall cart | no-crop | user | Existing |
| scene_steamcloud.png | Pixel-art rising steam cloud backdrop accent | no-crop | user | Existing |
| player_stand.png | Pixel-art explorer character standing pose | no-crop | user | Existing |
| player_walk.png | Pixel-art explorer character walking pose | no-crop | user | Existing |
| player_bowl.png | Pixel-art explorer character holding bowl pose | no-crop | user | Existing |
| player_eat.png | Pixel-art explorer character eating pose | no-crop | user | Existing |
| player_cheer.png | Pixel-art explorer character cheering pose | no-crop | user | Existing |
| player_sit.png | Pixel-art explorer character sitting neutral pose | no-crop | user | Existing |
| letter_title.png | Pixel-art decorative lettering 中国早餐图鉴 | no-crop | user | Existing |
| letter_kaichi.png | Pixel-art decorative lettering 开吃！ | no-crop | user | Existing |
| letter_complete.png | Pixel-art decorative lettering 图鉴完成 | no-crop | user | Existing |

## IX. Content Outline

### Part 1: 图鉴开篇与读法

#### Slide 01 - 中国早餐图鉴

- **Audience move**: 建立 8-bit 街机饮食图鉴的世界观与诚实数据口径（带年份可核、无据标 NO DATA）
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: 像素招牌《中国早餐图鉴》+ 副题「11 座城市，11 种碳水的醒法」，配街机地砖与热气蒸腾的豆汁焦圈及探险主角，悬挂招牌内压印清晰深色图鉴编码与诚实数据规则
- **Title**: 中国早餐图鉴
- **Core message**: 收录 11 座城市代表性早餐的 8-bit 图鉴，所有可核数据附来源年份，未核项统一标 NO DATA
- **Content**: 主标题「中国早餐图鉴」（像素字图 `letter_title.png` 与独立原生可编辑 `<text>` 标题并置）；副标题「11 座城市，11 种碳水的醒法」；悬挂木牌 `scene_signboard.png` 内写明「NO.01–11 城市早餐收录 · 核验数值标年份 · 无据项记 NO DATA」；前景展示 `player_stand.png`、`dish_doujiao.png`、`scene_steamcloud.png` 与底部像素地砖 `scene_ground.png`；底栏标注图鉴结构（11 城条目 · 2 组南北争议 · 7×12 原生对照表）。
- **Composition**: 左侧 62% 为标题像素字与悬挂木牌规则区，右侧 35% 为热气云朵托起的豆汁焦圈与站立主角舞台，底部贯通像素地砖带与状态条。
- **Motion suggestion**: 封面主角与招牌像素硬切入场（配 8-bit 确认音效）

#### Slide 02 - 图鉴读法与全国早餐共性

- **Audience move**: 掌握条目页 4 项 HUD 属性栏读法，并建立全国早餐 4 大共性的 2024 年量化基线
- **Relationships**: membership(全国早餐四大共性: 碳水为主, 一碗热汤, 现做现吃, 在外早餐常态)
- **Rhythm**: dense
- **Title**: 图鉴读法与全国早餐共性
- **Core message**: 2024 年全国早餐调查呈现四大共性：碳水占主导、热汤热饮跨南北、现做现吃为主流、每周在外吃早餐成常态
- **Native-ready**: p02-breakfast-types-chart=yes
- **Content**:
  - 像素字标 `letter_kaichi.png`（「开吃！」）配独立原生标题「图鉴读法与全国早餐共性」；右侧配街边早餐车 `scene_stall.png`。
  - 4 大共性像素 HUD 卡：1）碳水为主 — 50.62% 居民早餐为面食类（2024）；2）一碗热汤/热饮 — 46.40% 含奶类与豆制品（2024），热汤热饮横跨南北；3）现做现吃 — 现摊/现抻/现煮/现蒸/现烤（无权威分钟计时，耗时仅作定性刻度）；4）在外早餐常态 — 56.97% 每周在外吃 3–4 次（1–2次 21.81%、5–6次 16.50%、每天 4.72%，2024），2024 餐饮降价潮现 3元 自助早餐（如南城香）。
  - 原生水平条形图（`p02-breakfast-types-chart`）：2024 年中国居民早餐食物类型占比（%）：面食类 50.62%、奶类及豆制品 46.40%、蛋类 45.17%、粗粮 42.18%、粥 42.00%。
  - Fact IDs: F001, F005, F008, F018, F032, F033, F036, F041, F042, F043, F044, F045
- **Composition**: 上方为「开吃！」像素字标与双栏结构——左半为 2×2 共性 HUD 卡片区（配 `hud_rice`/`hud_steam`/`hud_clock`/`hud_coin`），右半为 2024 早餐类型原生水平条形图 + 底部早餐摊位插画与图鉴 4 栏读法图例。
- **Motion suggestion**: 4 张共性卡与原生条形图顺序硬切揭示（配 8-bit 选择音效）

### Part 2: 11 城早餐图鉴条目（No.01 – No.11）

#### Slide 03 - No.01 北京 · 豆汁 焦圈

- **Audience move**: 浏览第 1 号条目，识别绿豆发酵残渣工艺、1753 年入宫时令与焦圈搭配
- **Relationships**: membership(北京豆汁焦圈条目: 绿豆发酵豆汁, 焦圈配食, 清宫时令)
- **Rhythm**: dense
- **Title**: No.01 北京 · 豆汁 焦圈
- **Core message**: 老北京绿豆残渣发酵饮品与焦脆油炸面圈组合，文字记载约三百年，1753 年前后入宫成秋冬时令饮品
- **Content**:
  - 左侧展台：`dish_doujiao.png` + `prop_bowl.png`。
  - 4 行 HUD 属性条：碳水主料（绿豆滤渣发酵饮品 + 油炸面圈焦圈）、口味/辣度（酸、微馊气，佐咸菜丝｜辣度 0/5）、可核价格（NO DATA，无公开可核价格）、制作节奏（发酵预制 + 现炸焦圈｜耗时 NO DATA）。
  - 可核事实：绿豆滤出淀粉制粉条后的残渣发酵而成，文字记载约三百年；清乾隆十八年（1753 年）前后传入宫内，御膳房与寿膳房每年旧历九月至次年立夏后五天制作解油腻；焦圈又叫「小油鬼」，圈小如镯、焦脆酥香，常配豆汁同食。
  - 专属像素微图：清宫制作时令条（旧历九月 → 次年立夏后五天）与接受门槛提示标尺。
  - 底栏：11 格图鉴进度条第 1 格点亮，`player_walk.png` 位于第 1 格。
  - Fact IDs: F001, F002, F003
- **Composition**: 左 38% 像素展台框（菜品主图+器物+专属时令微图），右 58% 为 4 行 HUD 属性面板 + 历史工艺要点卡，底栏为 11 格像素进度条与行走主角。
- **Motion suggestion**: Morph 锚点起始页（`!!hud-shell`, `!!player-walker`, `!!progress-cursor`）

#### Slide 04 - No.02 天津 · 煎饼馃子

- **Audience move**: 了解天津煎饼馃子的 1933 年文献记载、38–45 cm 团体标准与 2026 年街边价差
- **Relationships**: contrast(街边日常价约10元 vs 1380元天价噱头)
- **Rhythm**: dense
- **Title**: No.02 天津 · 煎饼馃子
- **Core message**: 源于天津码头文化，1933 年《大公报》首见记载，团体标准锁定绿豆杂粮薄饼 38–45 cm 与现摊现卷
- **Content**:
  - 左侧展台：`dish_jianbing.png` + `prop_chopsticks.png`。
  - 4 行 HUD 属性条：碳水主料（绿豆面/小米面/面粉薄饼 + 油条馃子或薄片馃篦）、口味/辣度（咸香、面酱腐乳辣酱｜辣度 2/5）、可核价格（街边约 10 元/套，2026 报道语境）、制作节奏（现摊现卷，站着或边走边吃｜耗时 NO DATA）。
  - 可核事实：起源与天津码头文化相关，1933 年 11 月 20 日《大公报》天津版副刊首见文字记载；团体标准原料为绿豆面、小米面、鸡蛋、面粉，辅料含面酱、葱末、辣酱、腐乳、芝麻，薄饼直径 38–45 cm；2026 年报道天价噱头最高 1380 元/套，当地网民指出街边仍约 10 元。
  - 专属像素微图：38–45 cm 薄饼直径像素卡尺刻度条 + 10 元街边与 1380 元噱头对比标签。
  - 底栏：11 格进度条推进至第 2 格，`player_walk.png` 右移至第 2 格。
  - Fact IDs: F004, F005, F006, F007
- **Composition**: 保持图鉴双栏骨架，左下切换为 38–45 cm 直径卡尺像素组件，右下展示码头渊源与团体标准配料清单。
- **Motion suggestion**: 从 Slide 03 平滑 Morph 过渡（`!!hud-shell`, `!!player-walker`, `!!progress-cursor` 右移推进）

#### Slide 05 - No.03 上海 · 四大金刚

- **Audience move**: 识别上海大饼、油条、粢饭、豆浆的组合谱系及 1912→1936→1980s 三段年代坐标
- **Relationships**: order(1912 兴隆记开店 -> 1936 社会日报大众化 -> 1980s 四大金刚定名)
- **Rhythm**: dense
- **Title**: No.03 上海 · 四大金刚
- **Core message**: 大饼、油条、粢饭、豆浆（淡/甜/咸）构成上海通勤早点矩阵，1912 年开店起步并于 20 世纪 80 年代定名
- **Content**:
  - 左侧展台：`dish_sidajingang.png` + `prop_cup.png`。
  - 4 行 HUD 属性条：碳水主料（大饼、油条、粢饭 + 豆浆[淡/甜/咸]）、口味/辣度（咸甜兼备，咸豆浆为咸党代表｜辣度 0/5）、可核价格（NO DATA，无公开可核价格）、制作节奏（现烤现炸、手持边走边吃｜耗时 NO DATA）。
  - 可核事实：1912 年南码头街 108 号开设上海最早大饼店「兴隆记」；1936 年 11 月 13 日《社会日报》指出大饼、油条、豆浆为上海最大众化早餐；「四大金刚」借佛教四护法天神比喻，称谓形成于 20 世纪 80 年代。
  - 专属像素微图：四格像素编队矩阵（大饼/油条/粢饭/豆浆三味）+ 1912→1936→1980s 阶梯时间标。
  - 底栏：11 格进度条推进至第 3 格，`player_walk.png` 右移至第 3 格。
  - Fact IDs: F008, F009, F010, F011
- **Composition**: 左侧展台下方嵌入四格编队像素卡，右侧下方为 1912→1936→1980s 阶梯年代节点条。
- **Motion suggestion**: 从 Slide 04 平滑 Morph 过渡（`!!hud-shell`, `!!player-walker`, `!!progress-cursor`）

#### Slide 06 - No.04 武汉 · 热干面

- **Audience move**: 掌握碱水面 pH 区间、黑/白芝麻酱流派与 2025 年 4.5–6 元价格仪表
- **Relationships**: membership(热干面核心要素: 碱水面 pH 7.2-9.2, 芝麻酱灵魂, 4.5-6元价格带)
- **Rhythm**: dense
- **Title**: No.04 武汉 · 热干面
- **Core message**: 1930 年蔡林记发轫汉口，碱水面（pH 7.2–9.2）配芝麻酱，2025 年 4 月仍守在 4.5–6 元亲民价格带
- **Content**:
  - 左侧展台：`dish_reganmian.png` + `prop_chopsticks.png`。
  - 4 行 HUD 属性条：碳水主料（碱水面，含食用碱色淡黄，煮后爽利不坨）、口味/辣度（咸香麻酱，可加辣萝卜丁与酸豆角｜辣度 2/5）、可核价格（4.5–6 元/碗，2025 年 4 月进入 5 元时代）、制作节奏（烫面现拌、站着趁热吃｜耗时 NO DATA）。
  - 可核事实：起源于 20 世纪 30 年代初汉口，1930 年蔡明纬夫妇开「蔡林记」（取自门前两棵茂树）；标准碱水面 pH 7.2–9.2；芝麻酱是灵魂，蔡林记用黑芝麻酱、他摊多用白或混合芝麻酱；蔡林记单店日销可超 5000 碗（2024 年报道）。
  - 专属像素微图：2025 年 4.5–6 元像素价格仪表 + pH 7.2–9.2 碱度刻度条与单店日销 5000+ 碗徽章。
  - 底栏：11 格进度条推进至第 4 格，`player_walk.png` 右移至第 4 格。
  - Fact IDs: F012, F013, F014, F015, F052
- **Composition**: 左侧展台配 4.5–6 元像素价格仪表，右侧下方并列 pH 刻度条与黑白芝麻酱流派拆解块。
- **Motion suggestion**: 从 Slide 05 平滑 Morph 过渡（`!!hud-shell`, `!!player-walker`, `!!progress-cursor`）

#### Slide 07 - No.05 广州 · 肠粉与早茶

- **Audience move**: 区分肠粉的民间传说与清末确证史料，理解早茶慢食节奏
- **Relationships**: contrast(唐代龙龛糍传说叙述 vs 清末广州街头咸甜叫卖确证)
- **Rhythm**: breathing
- **Title**: No.05 广州 · 肠粉与早茶
- **Core message**: 现蒸现刮佐豉油与早茶慢吃；谨慎区隔唐代龙龛寺传说与清末广州街头咸甜叫卖的近代确证
- **Content**:
  - 左侧展台：`dish_changfen.png` + `prop_steamer.png`。
  - 4 行 HUD 属性条：碳水主料（现蒸米浆肠粉，佐茶楼点心）、口味/辣度（清鲜豉油，清末分咸甜两味｜辣度 0/5）、可核价格（NO DATA，无公开可核价格）、制作节奏（现蒸现刮；早茶讲究慢吃佐茶｜耗时 NO DATA）。
  - 可核事实：永庆坊肠粉博物馆录有唐代罗定龙龛寺「龙龛糍」、清乾隆品尝改名「肠粉」之说（按民间传说标注、不作定论）；清末广州街头已有咸、甜两种肠粉叫卖声；肠粉现为茶楼、酒家、夜市与早餐常客。
  - 专属像素微图：「传说 vs 确证」双轨像素印章盒（严格区分口传与史实）。
  - 底栏：11 格进度条推进至第 5 格，`player_walk.png` 右移至第 5 格。
  - Fact IDs: F016, F017, F018
- **Composition**: 更舒展的呼吸感条目版式，右侧以双轨「传说/确证」像素对比卡片替代密集列表。
- **Motion suggestion**: 从 Slide 06 平滑 Morph 过渡（`!!hud-shell`, `!!player-walker`, `!!progress-cursor`）

#### Slide 08 - No.06 长沙 · 米粉

- **Audience move**: 厘清湖南扁粉/圆粉之选、煨码/炒码之分与 1883 年甘长顺技艺源流
- **Relationships**: contrast(扁粉易入味 vs 圆粉; 煨码预制直盖 vs 炒码现点现炒)
- **Rhythm**: dense
- **Title**: No.06 长沙 · 米粉
- **Core message**: 长沙偏爱更易入味的扁粉，配长熬猪/牛骨汤与熟猪油酱油，浇头「码子」分煨码与现炒炒码两路
- **Content**:
  - 左侧展台：`dish_changshafen.png` + `prop_bowl.png`。
  - 4 行 HUD 属性条：碳水主料（扁形米粉为主，较圆粉更易入味）、口味/辣度（骨汤鲜咸、熟猪油酱油提香、可重辣｜辣度 3/5）、可核价格（NO DATA，无公开可核价格）、制作节奏（煨码即盖 / 炒码现炒｜耗时 NO DATA）。
  - 可核事实：湖南米粉分圆粉与扁粉，长沙市民偏好扁粉；浇头称「码子」，煨码事先做好直盖、炒码现炒；汤底以猪骨或牛骨长熬，配熟猪油与酱油；有两千余年历史之说，甘长顺传统手工米粉及五大炒码技艺源于 1883 年（清光绪九年）。
  - 专属像素微图：粉型 × 码子 2×2 像素点单切换器（扁粉高亮 + 煨码/炒码双路径）。
  - 底栏：11 格进度条推进至第 6 格，`player_walk.png` 右移至第 6 格。
  - Fact IDs: F019, F020, F021, F022, F023
- **Composition**: 左侧展台下方嵌入「粉型×码子」像素切换器，右侧呈现骨汤底与 1883 甘长顺技艺要点。
- **Motion suggestion**: 经典 8-bit 硬切切换（进度条过半点亮第 6 格）

#### Slide 09 - No.07 重庆 · 小面

- **Audience move**: 看见十余种佐料构成的麻辣满格体系、两部地方标准与素面/臊子面价梯
- **Relationships**: membership(十余种佐料底味矩阵 -> 重庆小面标准定义)
- **Rhythm**: dense
- **Title**: No.07 重庆 · 小面
- **Core message**: 2016/2022 两度写入地方标准，碱水鲜面配十余种佐料成麻辣满格底味，素面约 7 元、带臊子 10–22 元
- **Content**:
  - 左侧展台：`dish_xiaomian.png` + `prop_chopsticks.png`。
  - 4 行 HUD 属性条：碳水主料（面粉+食用碱+水制成鲜面条，配时令蔬菜）、口味/辣度（麻辣鲜香、十余种佐料｜辣度 5/5 满格）、可核价格（清/红汤素面约 7 元；杂酱/牛肉/肥肠等臊子面 10–22 元）、制作节奏（沸水现煮现调｜耗时 NO DATA）。
  - 可核事实：2016 年 1 月《重庆小面烹饪技术指南》获批；2022 年《重庆小面门店经营服务规范》明确定义；核心佐料含酱油、味精、猪油、芽菜、姜水、蒜水、油酥花生、红油辣椒、花椒面等十余种。
  - 专属像素微图：9 格像素佐料背包槽 + 7 元素面 / 10–22 元臊子面价格阶梯条。
  - 底栏：11 格进度条推进至第 7 格，`player_walk.png` 右移至第 7 格。
  - Fact IDs: F024, F025, F026, F027
- **Composition**: 右侧下方以 3×3 像素物品格子直观陈列 9 种代表佐料，左侧下方显示 5/5 满格辣度与价位阶梯。
- **Motion suggestion**: 从 Slide 08 平滑 Morph 过渡（`!!hud-shell`, `!!player-walker`, `!!progress-cursor`）

#### Slide 10 - No.08 西安 · 肉夹馍与肉丸胡辣汤

- **Audience move**: 识别白吉馍「铁圈虎背菊花心」三征、肉丸胡辣汤配菜结构与肉夹馍 4–20 元价域
- **Relationships**: membership(西安碳水双件: 白吉馍腊汁肉夹馍 + 坨坨馍配肉丸胡辣汤)
- **Rhythm**: dense
- **Title**: No.08 西安 · 肉夹馍与肉丸胡辣汤
- **Core message**: 白吉馍三层花纹配糜而不烂腊汁肉，搭蔬菜丰富的肉丸胡辣汤与坨坨馍；肉夹馍现售多在 4–13 元区间
- **Content**:
  - 左侧展台：`dish_roujiamo.png` + `prop_spoon.png`。
  - 4 行 HUD 属性条：碳水主料（白吉馍配腊汁肉 + 坨坨馍泡肉丸胡辣汤）、口味/辣度（咸香浓醇、胡椒微辣｜辣度 2/5）、可核价格（肉夹馍多为 4–13 元，老店 6 元、新店低至 4 元、连锁 13 元、个别 20 元）、制作节奏（现烤白吉馍 + 炖肉现斩 + 熬汤现盛｜耗时 NO DATA）。
  - 可核事实：白吉馍讲究「铁圈虎背菊花心」，皮薄松脆内心软绵；西安肉丸胡辣汤除肉丸外加白菜、土豆块、胡萝卜、菜花、西葫芦等大量蔬菜，配坨坨馍（或白吉饼）。
  - 专属像素微图：「铁圈 · 虎背 · 菊花心」三连像素工艺徽章 + 4/6/13/20 元价格标尺。
  - 底栏：11 格进度条推进至第 8 格，`player_walk.png` 右移至第 8 格。
  - Fact IDs: F028, F029, F030
- **Composition**: 左侧下方放白吉馍三征像素徽章，右侧下方呈现肉丸胡辣汤配菜清单与价格四档阶梯。
- **Motion suggestion**: 经典 8-bit 硬切切换，三征徽章依次点亮

#### Slide 11 - No.09 兰州 · 牛肉面

- **Audience move**: 记忆「一清二白三红四绿五黄」五色标准、1915 年马保子革新及本地/一线 3 倍以上价差
- **Relationships**: contrast(兰州本地 6-8 元 vs 超一线城市均价 24 元, 2020)
- **Rhythm**: dense
- **Title**: No.09 兰州 · 牛肉面
- **Core message**: 1915 年马保子改凉面为现抻并立「一清二白三红四绿五黄」标准，2020 年数据显示本地 6–8 元与一线均价 24 元悬殊
- **Content**:
  - 左侧展台：`dish_niuroumian.png` + `prop_bowl.png`。
  - 4 行 HUD 属性条：碳水主料（现场抻拉微黄面条，按粗细现报面型）、口味/辣度（汤清味鲜、红油辣子提香｜辣度 3/5）、可核价格（本地 6–8 元；一线城市均价 24 元/碗，2020 年报告）、制作节奏（1915 年起现场抻拉、趁热吃｜耗时 NO DATA）。
  - 可核事实：近代地方志记载由马保子始创，1915 年开店推免费「进店一碗汤」并改现场抻拉、换秘制肉汤；「一清二白三红四绿五黄」即汤清、萝卜片白、辣子油红、蒜苗香菜绿、面条微黄；《兰州牛肉面大数据报告（1.0）》（2020 年）披露一线城市均价 24 元/碗，本地普遍 6–7 元（高端 8 元）。
  - 专属像素微图：五色像素色块条（清/白/红/绿/黄）+ 本地 6–8 元 vs 一线 24 元（2020）比例像素条。
  - 底栏：11 格进度条推进至第 9 格，`player_walk.png` 右移至第 9 格。
  - Fact IDs: F031, F032, F033, F034, F035
- **Composition**: 右侧下方醒目展开 5 色像素色谱条与本地/一线双条价格对比模块。
- **Motion suggestion**: 从 Slide 10 平滑 Morph 过渡（`!!hud-shell`, `!!player-walker`, `!!progress-cursor`）

#### Slide 12 - No.10 云南 · 小锅米线

- **Audience move**: 记住 18 cm × 10 cm 红铜小锅一锅一碗现煮特征，并关联同省过桥米线百年传播与非遗脉络
- **Relationships**: order(1851-1861 建水始售 -> 光绪末滇越铁路传蒙自 -> 2014 国家级非遗)
- **Rhythm**: breathing
- **Title**: No.10 云南 · 小锅米线
- **Core message**: 直径约 18 cm、深约 10 cm 的红铜小锅一锅一碗现煮，与同省 300 余年历史、2014 年入非遗的蒙自过桥米线遥相呼应
- **Content**:
  - 左侧展台：`dish_xiaoguomixian.png` + `prop_copperpot.png`。
  - 4 行 HUD 属性条：碳水主料（云南米线，红铜小锅单锅现煮）、口味/辣度（汤热味鲜爽口、酸辣可调｜辣度 3/5）、可核价格（NO DATA，无公开可核价格）、制作节奏（一锅一碗现煮即上｜耗时 NO DATA）。
  - 可核事实：红铜锅直径约 18 cm、深约 10 cm，一锅一碗现煮，汤热味鲜爽口；同省蒙自过桥米线有 300 多年历史，清咸丰年间（1851–1861）刘家庆始售于建水，光绪末年因滇越铁路开通传至蒙自，2014 年列入国家级非物质文化遗产代表性项目名录。
  - 专属像素微图：18 cm × 10 cm 红铜小锅像素剖面尺寸标尺 + 建水→蒙自→2014 非遗三节点坐标条。
  - 底栏：11 格进度条推进至第 10 格，`player_walk.png` 右移至第 10 格。
  - Fact IDs: F036, F037, F038
- **Composition**: 左侧放红铜锅 18×10 cm 像素标尺卡，右侧用三段非遗时间阶梯保持通透呼吸感。
- **Motion suggestion**: 经典 8-bit 硬切切换，红铜锅尺寸标尺与非遗节点依次呈现

#### Slide 13 - No.11 新疆 · 烤包子与奶茶

- **Audience move**: 了解维语 samsa 死面贴馕坑烤制、早高峰首炉 1000+ 产能与咸口砖茶奶茶搭档
- **Relationships**: membership(新疆早间双件: 馕坑死面烤包子 samsa + 咸口砖茶牛奶奶茶)
- **Rhythm**: dense
- **Title**: No.11 新疆 · 烤包子与奶茶
- **Core message**: 死面擀薄贴馕坑壁烤出金黄脆皮 samsa，早高峰首炉常备千余个，配咸口熬煮砖茶奶茶构成新疆人熟悉的清晨
- **Content**:
  - 左侧展台：`dish_kaobaozi.png` + `dish_naicha.png`（双菜品同台展陈）。
  - 4 行 HUD 属性条：碳水主料（不发酵死面烤包子 samsa + 咸口砖茶奶茶）、口味/辣度（羊肉洋葱孜然胡椒咸香 + 咸奶茶｜辣度 1/5）、可核价格（NO DATA，无公开可核价格）、制作节奏（馕坑贴壁现烤，首炉常备 1000+ 个｜耗时 NO DATA）。
  - 可核事实：维吾尔语称 samsa（萨木萨），多为方形或三角形，馅以羊肉洋葱为主（亦见牛/鸡/奶酪/土豆/南瓜）；死面不发酵贴馕坑壁烤至金黄皮脆肉嫩；新疆奶茶多为咸口，本地砖茶或红茶煮开加纯牛奶反复熬搅至茶奶交融。
  - 专属像素微图：早高峰首炉「1000+ 个」像素产能条 + 咸奶茶熬煮双步流程标签。
  - 底栏：11 格进度条 11/11 全满点亮，`player_walk.png` 抵达终点第 11 格。
  - Fact IDs: F039, F040, F041, F042
- **Composition**: 左侧双图错落呈现烤包子与咸奶茶，右侧下方凸显 1000+ 首炉产能条与咸奶茶工艺块。
- **Motion suggestion**: 经典 8-bit 硬切切换，进度条第 11 格点亮完成收集

### Part 3: 南北争议、全表检索与图鉴收官

#### Slide 14 - 两大南北争议：豆腐脑咸甜 & 胡辣汤南北

- **Audience move**: 在同一页对位看清豆腐脑咸甜（名称/点卤/口感/餐次）与胡辣汤河南/陕西两派的具体工艺差异
- **Relationships**: contrast(北方咸豆腐脑 vs 南方甜豆花; 河南肉丁胡辣汤 vs 陕西肉丸胡辣汤)
- **Rhythm**: dense
- **Title**: 两大南北争议：豆腐脑咸甜 & 胡辣汤南北
- **Core message**: 甜咸之争背后是卤水 vs 石膏点制与早餐 vs 甜品的定位差异；胡辣汤则分化为河南肉丁三流派与陕西蔬菜肉丸派
- **Content**:
  - 上半区（62% 高）：豆腐脑咸甜擂台（2011 年 6 月微博引发热议）——居中放置 `dish_doufunao.png` 与中立坐姿 `player_sit.png`；左侧「咸党 · 北方豆腐脑」（卤水点制、质地细腻勺碰即碎、加酱油香菜或葱花、作早餐）；右侧「甜党 · 南方豆花」（石膏点制、紧实筷子可夹、加红豆或白糖、作甜品）。
  - 下半区（28% 高）：胡辣汤南北对照带——左块「河南派」（肉丁胡辣汤；分逍遥镇[宋代名镇、胡椒为主角]、北舞渡、开封素胡辣汤三派）；右块「陕西派」（肉丸胡辣汤；加白菜、土豆、胡萝卜、菜花、西葫芦等大量蔬菜，配坨坨馍）。
  - 底注明确边界：粽子甜咸之争不属早餐范围，本图鉴不纳入。
  - Fact IDs: F046, F047, F048, F049, F050, F051
- **Composition**: 上方经典街机 VS 对战双翼布局（中置碗图与中立主角，左右对等红/青色块列 4 维差异），下方水平双栏胡辣汤南北对照带。
- **Motion suggestion**: 中置豆腐脑先现，咸党/甜党双翼与下方胡辣汤对照带同步硬切展开（配 8-bit 切换音效）

#### Slide 15 - 全图鉴总索引表（11 城对照）

- **Audience move**: 一屏检索全部 11 种早餐的碳水主料、口味、定型年代与带年份可核价格，直观验证诚实数据口径
- **Relationships**: membership(11 条图鉴条目 -> 7 列统一结构化检索矩阵)
- **Rhythm**: dense
- **Title**: 全图鉴总索引表（11 城对照）
- **Core message**: 7 列 × 12 行原生可编辑表格汇总 11 城早餐全部可核字段，5 项价格附来源年份、6 项无公开来源统一标 NO DATA
- **Native-ready**: p15-atlas-index-table=yes
- **Content**:
  - 7×12 原生表格（`p15-atlas-index-table`）：表头「编号 | 名称 | 城市 | 碳水主料 | 口味标签 | 定型年代 | 可核价格(年份)」，覆盖 No.01 至 No.11 全部 11 行完整可核数据；所有无公开可核价格项显示 `NO DATA`（次级灰蓝 `#A6B0D6`）。
  - 底部口径说明条：核验价格均标注原始报道或报告年份，不跨年估算；耗时维度缺乏权威分钟计时来源，已在各条目页以现做节奏定性呈现。
  - Fact IDs: F001–F042, F052
- **Composition**: 顶部紧凑街机标题栏 + 居中全幅深色高对比 7×12 像素风格原生数据表 + 底部口径标注栏。
- **Motion suggestion**: 索引表整体简洁出现，与下一页收官完成页衔接 Morph 进度徽章

#### Slide 16 - 图鉴完成 · 11 / 11

- **Audience move**: 完成 11 城早餐图鉴收集闭环，带走跨地域碳水与热食的共同记忆
- **Relationships**: none
- **Rhythm**: anchor
- **Title**: 图鉴完成 · 11 / 11
- **Core message**: 11 条不同的碳水，同一件事：一天从一碗热的开始
- **Content**:
  - 像素字图 `letter_complete.png`（「图鉴完成」）与独立原生可编辑 `<text>` 标题「图鉴完成 · 11 / 11」并置。
  - 全满 11 格黄金进度条 + `hud_star.png` / `hud_heart.png` 达成徽章 + 4 枚收官数据卡（11 城收录完成 / 5 项可核价格标年份 / 6 项诚实标 NO DATA / 2 组南北风味对照）。
  - 庆祝舞台：`player_cheer.png` 与 `player_eat.png` 立于 `scene_ground.png` 像素地砖之上，环绕多城代表菜品精灵（`dish_jianbing.png`、`dish_reganmian.png`、`dish_niuroumian.png`、`dish_kaobaozi.png`）。
  - 收官金句：「11 条不同的碳水，同一件事：一天从一碗热的开始」。
- **Composition**: 居中庆典式街机通关画面——上方像素完成字标与全满进度条，中段收官金句横幅与 4 枚统计勋章，底部贯通像素街砖舞台承载欢呼主角与代表早餐陈列。
- **Motion suggestion**: 从 Slide 15 平滑 Morph 过渡收官元素，配 8-bit 通关确认音效 `confirmation_002.wav`

## Forbidden

- Rounded corners (rx > 0) on pixel HUD frames and blocks — keep strict 0px sharp corners or 8-bit chamfered Office presets (user)
- Smooth gradients and blur or drop-shadow filters (user)
- AI-generated images — reuse existing 41 pixel-art PNG assets only (user)
- Internal fact IDs (F001–F052) or source filenames in visible slide text (user)
- Unverified price or minute estimates — display NO DATA in muted slate when no verifiable public source exists, and attach source year to every verified figure (user)
- Lettering PNGs without paired native editable text titles (user)
