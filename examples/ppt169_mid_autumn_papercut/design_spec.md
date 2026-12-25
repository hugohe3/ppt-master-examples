<!-- ppt-master-schema: design-spec/v1 -->
# 中秋：一枚月饼里的八百年 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 中秋：一枚月饼里的八百年 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 16 |
| Primary Language | zh-CN |
| Target Audience | 普通中文读者，关注传统文化与可考史实，非专业史学受众 |
| Communication Intent | 以四幕16页叙事讲述中秋节八百年文化史，串联礼制成型、月饼流变、神话文献考据、各地民俗与非遗及现代假期规模 |
| Desired Audience Outcome | 理解中秋节由祭仪演变为全民佳节的历史进程、月饼词早于俗三百年的转折、三则传说的最早古籍归属，以及非遗分列与法定假日口径 |
| Core Message / Ask / Action | 一枚月饼里藏着八百年文化叠层：中秋不是静止的旧模板，而是历代礼俗、市井烟火、神话想象与现代制度共同剪裁出的活态节日 |
| Delivery Context | 演讲者主导的中屏/大屏文化史分享，同时适合会后独立阅读与收藏 |
| Artifact Afterlife | 文化史演示留存与独立阅读参考 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user request |
| Custom Animations | enabled — user request |
| Narration Audio | disabled — default |
| Required Coverage | 2026年9月25日时间基点；周唐宋节庆成型（含全唐诗111首/65人、开封与临安夜市）；月饼四次文献转折与GB/T 19855—2023五大流派原生对照表及五仁/纯莲蓉国标规则；嫦娥（归藏易/淮南子姮娥无蟾/灵宪化蟾/避刘恒讳）、吴刚（酉阳杂俎/安天论）、玉兔（董逃行蛤蟆丸）；五地民俗与非遗Ⅹ-5主扩项vsⅦ-47兔儿爷分列；法定1天vs调休3天、2024独立假期与月饼协会数据；1076年密州苏轼《水调歌头》收束 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: narrative
- **Visual style**: paper-cut

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #131A33 | Deep indigo night shadow-box ground |
| Secondary background | #1E2748 | Raised indigo cut-paper sheet layer (deep scrim #0C1026, elevated sheet #26305A) |
| Primary | #E8B04B | Moonlight gold celestial focus and primary accent |
| Accent | #D4453A | Cinnabar red archival seals and narrative turning points |
| Secondary accent | #7FA8C9 | Moonlight slate-blue middle paper layer and secondary accents |
| Body text | #F2ECE0 | Rice-paper ivory primary copy on dark indigo |
| Secondary text | #B9C2D8 | Muted mist captions, citations, and annotations |
| Divider | #33406B | Cut-paper seam lines and structural hairlines |

## IV. Typography System

- **Title stack**: KaiTi, Georgia, serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif
- **Data stack**: Georgia, serif

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 38 |
| Subtitle | 26 |
| Annotation | 15 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P09 | table | table/comparison_matrix | GB/T 19855—2023 五大月饼流派（广/苏/京/潮/滇）产地、饼皮工艺、口感与代表品种对照矩阵 |
| P15 | chart | chart/horizontal_bar_chart | 现行《全国年节及纪念日放假办法》七大全体公民放假节日法定放假天数对比（突出中秋法定1天） |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_night_field.jpg | Layered cut-paper night sky, stars, and undulating indigo-gold landscape hills | adaptive | user | Existing |
| cover_night_field_dawn.jpg | Layered cut-paper twilight-dawn landscape hills in warm gold and deep night | adaptive | user | Existing |
| kaifeng_night_market.jpg | Cut-paper Northern Song Kaifeng night market with lanterns, pavilions, and revelers | adaptive | user | Existing |
| mooncake_mold_wash.png | Low-contrast charcoal cut-paper mooncake wooden mold silhouette wash | no-crop | user | Existing |
| changee_flight_scrim.png | Low-contrast dark cut-paper flying Chang'e silhouette backdrop scrim | no-crop | user | Existing |
| moon_crescent.png | Cut-paper waxing crescent gold moon | no-crop | user | Existing |
| moon_half.png | Cut-paper half gold moon | no-crop | user | Existing |
| moon_gibbous.png | Cut-paper waxing gibbous gold-and-ivory moon | no-crop | user | Existing |
| moon_veiled.png | Cut-paper gold moon partially veiled by indigo and slate clouds | no-crop | user | Existing |
| moon_full.png | Cut-paper layered full moon disc with ivory paper halo | no-crop | user | Existing |
| moon_reflection.png | Cut-paper moon disc with rippling water reflection slices | no-crop | user | Existing |
| cloud_band.png | Cut-paper auspicious cloud cluster in ivory and slate-blue | no-crop | user | Existing |
| osmanthus_sprig.png | Cut-paper blooming golden osmanthus twig | no-crop | user | Existing |
| mountain_ridge.png | Cut-paper layered indigo distant mountain ridge | no-crop | user | Existing |
| change_e.png | Cut-paper flying Chang'e with gold and ivory flowing ribbons | no-crop | user | Existing |
| wu_gang.png | Cut-paper Wu Gang raising axe silhouette in ivory and gold | no-crop | user | Existing |
| osmanthus_tree.png | Cut-paper moon osmanthus tree with layered gold and slate foliage | no-crop | user | Existing |
| jade_rabbit.png | Cut-paper kneeling Jade Rabbit pounding elixir in mortar | no-crop | user | Existing |
| toad.png | Cut-paper slate-blue lunar toad | no-crop | user | Existing |
| elixir_jar.png | Cut-paper red-ribboned gold elixir jar | no-crop | user | Existing |
| fire_dragon.png | Cut-paper Tai Hang golden fire dragon bristling with glowing incense | no-crop | user | Existing |
| lantern_tower.png | Cut-paper brick-and-tile burning pagoda tower with flame crown | no-crop | user | Existing |
| lantern_pole.png | Cut-paper tall bamboo pole hung with festive paper lanterns | no-crop | user | Existing |
| dice_bowl.png | Cut-paper porcelain bowl containing six Bo Bing dice | no-crop | user | Existing |
| rabbit_lord.png | Cut-paper Beijing Rabbit Lord Tu'er Ye in red general robe and armor | no-crop | user | Existing |
| walking_pair.png | Cut-paper two moon-strolling figures in ivory and gold robes | no-crop | user | Existing |
| cake_guang.png | Cut-paper Cantonese embossed floral mooncake | no-crop | user | Existing |
| cake_su.png | Cut-paper Suzhou flaky multi-layer crust mooncake | no-crop | user | Existing |
| cake_jing.png | Cut-paper Beijing mooncake with red center stamp | no-crop | user | Existing |
| cake_chao.png | Cut-paper Chaoshan spiral flaky crust mooncake | no-crop | user | Existing |
| cake_dian.png | Cut-paper Yunnan ham mooncake cutaway showing filling | no-crop | user | Existing |
| cake_mold.png | Cut-paper carved wooden mooncake mold | no-crop | user | Existing |
| letter_zhongqiu.png | Cut-paper calligraphic display lettering Zhongqiu | no-crop | user | Existing |
| letter_yuexi.png | Cut-paper calligraphic display lettering Yuexi | no-crop | user | Existing |
| letter_yuebing.png | Cut-paper calligraphic display lettering Yuebing | no-crop | user | Existing |
| letter_tuanyuan.png | Cut-paper calligraphic display lettering Tuanyuan | no-crop | user | Existing |

## IX. Content Outline

### 序幕：今夕何夕

#### Slide 01 - 中秋：一枚月饼里的八百年

- **Audience move**: 打破「月饼自古代表中秋团圆」的直觉，用南宋菜单冷事实点燃好奇心，并锚定 2026 年 9 月 25 日当下节点
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: 剪纸夜幕中「中秋」立体剪纸字与可编辑楷书主标题并置，抛出悬念副题「南宋一张菜单上，月饼还只是四时皆有的点心，与团圆毫无关系」，右下蛾眉初月开启全篇升月弧线
- **Title**: 中秋：一枚月饼里的八百年
- **Core message**: 八百年前月饼与中秋尚无瓜葛，今夜我们将沿月相渐圆之弧回溯节日成型史
- **Content**: 主标题「中秋：一枚月饼里的八百年」；悬念引语：南宋吴自牧《梦粱录》的食店菜单里，「月饼」还是「四时皆有，任便索唤」的日常小吃，与团圆无关；四大传统节日之一（与春节、清明、端午并列）；时间基点：2026 年中秋 · 公历 9 月 25 日（周五，连休 3 天）。Fact IDs: F006, F017, F075
- **Motion suggestion**: 蛾眉月 `!!moon_phase` 与云带 `!!cloud_drift` 为后续 P02 Morph 升月铺设起始端点

#### Slide 02 - 为什么是八月十五：三秋恰半，蟾兔正圆

- **Audience move**: 从时序与天象双维度理解「中秋」「月夕」得名依据，并将古典释名拉回 2026 年秋分后的公历日期
- **Relationships**: contrast（时序之半「中秋」与天象之明「月夕」双因并举，共同锁定农历八月十五）
- **Rhythm**: breathing
- **Title**: 三秋恰半，蟾兔正圆
- **Core message**: 古人选定八月十五，既因秋季过半寒暑均平，也因望夜月色倍明于常时
- **Content**: 别称「月夕」「秋节」「仲秋节」「八月节」；南宋《梦粱录》卷四释名：「此日三秋恰半，故谓之『中秋』。此夜月色倍明于常时，又谓之『月夕』」；唐·欧阳詹《玩月》诗序：「稽于天道，则寒暑均，取于月数，则蟾兔圆……埃尘不流，太空悠悠，婵娟徘徊，桂华上浮」；2026 年中秋落在公历 9 月 25 日（周五），与 10 月 1 日国庆假期彼此分离不相连。Fact IDs: F002, F009, F014, F075, F076
- **Motion suggestion**: 承接 P01 `!!moon_phase`（蛾眉月→上弦半月升起）与 `!!cloud_drift` Morph，向 P03 继续升移

### 第一幕 · 起：从一场祭仪到一个节日

#### Slide 03 - 第一幕转场：从一场祭仪到一个节日

- **Audience move**: 切换章节节奏，预告第一幕将跨越周代礼制、唐代诗坛到两宋不夜城，回答中秋如何成为真正的全民节日
- **Relationships**: order（周代祭仪 → 唐代赏月风尚 → 两宋定节与全民夜游）
- **Rhythm**: anchor
- **Title**: 一 · 起：从一场祭仪到一个节日
- **Core message**: 「中秋」二字先是礼典里的时令与祭仪，历经千余年才在唐宋真正变成一座城市的狂欢之夜
- **Content**: 章节剪纸字「月夕」配原生标题「一 · 起：从一场祭仪到一个节日」；章节导语：从周代秋分夕月、唐代文人望月，到北宋定节、南宋不宵禁的全民之夜；三阶段路标（周·礼制 / 唐·风尚 / 宋·定节）。Fact IDs: F001, F003, F004
- **Motion suggestion**: 承接 P02 `!!moon_phase`（半月→盈凸月升至右上）与 `!!cloud_drift` Morph 过渡

#### Slide 04 - 周礼到唐诗：111 首望月诗里的风尚大兴

- **Audience move**: 厘清周代只是祭仪而唐代才兴起浪漫赏月风尚，用《全唐诗》量化数字证明其普及度
- **Relationships**: order（远古敬月与周代三类礼仪 → 唐代神话融入与文人士大夫普遍赏月）
- **Rhythm**: dense
- **Title**: 周代只是祭仪，唐人让赏月成为风尚
- **Core message**: 《全唐诗》中 65 位诗人写下 111 首八月十五赏月诗，标志着中秋从冷峻礼仪走向浪漫雅集
- **Content**: 礼制源头：远古敬月习俗，周代已有「中秋夜迎寒」「中秋献良裘」「秋分夕月（拜月）」三类活动，尚非民俗节日；唐代转折：将中秋与嫦娥、吴刚等神话结合，赏月之风大兴；核心量化数据：《全唐诗》四万余首中，写八月十五赏月者 111 首，出自 65 位诗人；六类唐诗赏月场景：寺院与观星台赏月、泛舟水滨、登山望月、值宿宫禁观月、置酒赋诗联句、借月思念远人。Fact IDs: F001, F003, F008, F010

#### Slide 05 - 北宋开封：午未间家家无酒，拽下望子

- **Audience move**: 沉浸式感受北宋「定八月十五为中秋节」后的都市盛景，看到节日首次正式跻身岁时历卷
- **Relationships**: order（节前新酒抢购 → 节夜台榭酒楼玩月 → 夜市骈阗至通晓）
- **Rhythm**: breathing
- **Title**: 至午未间，家家无酒，拽下望子
- **Core message**: 北宋正式定八月十五为中秋节，开封城从午后沽空新酒到通宵丝篁鼎沸，节日彻底成型
- **Content**: 全出血开封剪纸夜市底图配深靛半透明遮罩与云遮月；北宋定八月十五为中秋节，《东京梦华录》卷八将「中秋」与端午、七夕、中元、重阳并列成条；节前酒市：「诸店皆卖新酒，重新结络门面彩楼花头……市人争饮，至午未间，家家无酒，拽下望子」；节夜盛况：「贵家结饰台榭，民间争占酒楼玩月。丝篁鼎沸……闾里儿童，连宵嬉戏。夜市骈阗，至于通晓」。Fact IDs: F004, F011, F012, F013

#### Slide 06 - 南宋临安：陋巷贫窭之人，亦不肯虚度

- **Audience move**: 看见中秋从贵胄文人下沉至全城各阶层的社会切片，以及「金吾不禁」彻夜通明的城市豁免
- **Relationships**: contrast（王孙公子富家巨室 vs 铺席之家 vs 陋巷贫窭之人三层同乐，共赴金吾不禁之夜）
- **Rhythm**: dense
- **Title**: 虽陋巷贫窭之人，亦不肯虚度
- **Core message**: 南宋临安中秋实现了跨阶层的全民共享，连平日宵禁也为赏月游人整夜敞开
- **Content**: 南宋吴自牧《梦粱录》卷四三阶层对照：① 王孙公子、富家巨室——登危楼，临轩玩月；② 铺席之家——登小小月台，安排家宴，团子女以酬佳节；③ 陋巷贫窭之人——解衣市酒，勉强迎欢，不肯虚度；宵禁豁免：「此夜天街卖买，直到五鼓，玩月游人，婆娑于市，至晚不绝。盖金吾不禁故也」；次日余韵：周密《武林旧事》记钱塘观潮「自既望以至十八日为盛」（八月十六至十八）。Fact IDs: F015, F016, F065

### 第二幕 · 饼：这个词，比这个习俗早三百年

#### Slide 07 - 第二幕转场：这个词，比这个习俗早三百年

- **Audience move**: 呼应封面悬念，把叙事焦点从「节」切入「食」，准备揭示月饼从日常蒸食变成团圆信物的历史跃迁
- **Relationships**: contrast（「月饼」一词出现于南宋 vs 中秋互赠月饼定型于明代，相隔约三百年）
- **Rhythm**: anchor
- **Title**: 二 · 饼：这个词，比这个习俗早三百年
- **Core message**: 「月饼」一词早见于南宋临安食肆，但把月饼与中秋团圆绑定互赠，要等到三百年后的明代
- **Content**: 章节剪纸字「月饼」配原生标题「二 · 饼：这个词，比这个习俗早三百年」；剪纸木饼模与盈凸月；核心悬念重申：南宋食肆点心如何演变为明代社交礼赠与现代百亿产业。Fact IDs: F017, F019
- **Motion suggestion**: 木饼模 `!!mold_hero` 与盈凸月 `!!moon_phase` 建立向 P08 的 Morph 衔接

#### Slide 08 - 一枚月饼的四次文献转折

- **Audience move**: 沿着四部明宋古籍原文，清晰追溯月饼从四季小吃→团圆赠礼→高价商品→二尺巨饼的四步演化
- **Relationships**: order（南宋《梦粱录》/《武林旧事》日常蒸食 → 明《西湖游览志余》绑定中秋团圆 → 明万历《宛署杂记》馈赠成风与分层 → 明末《帝京景物略》径二尺巨饼）
- **Rhythm**: dense
- **Title**: 从市井蒸食到社交货币：四次文献转折
- **Core message**: 四条古籍记录完整刻画出月饼从无节令小吃跃升为中秋团圆核心礼物的商品史轨迹
- **Content**: 节点 1（南宋）《梦粱录》卷十六「荤素从食店」最早见「月饼」一词，与芙蓉饼、菊花饼并列，「四时皆有，任便索唤」；《武林旧事》亦将其列于临安五十余种蒸食中；节点 2（明代转折）田汝成《西湖游览志余》：「八月十五日谓之中秋，民间以月饼相遗，取团圆之义」——首次齐备时间、互赠行为与团圆寓意；节点 3（明万历）沈榜《宛署杂记》（最早北京地方史之一）「八月馈月饼」条：「士庶家俱以是月造面饼相遗……市肆至以果为馅，巧名异状，有一饼值数百钱者」；节点 4（明末）刘侗、于奕正《帝京景物略》：「饼有径二尺者」。Fact IDs: F017, F018, F019, F020, F021, F022
- **Motion suggestion**: 承接 P07 `!!mold_hero` 缩小定位至右侧演进轴终端，形成 Morph 呼应

#### Slide 09 - 五大月饼流派与 GB/T 19855—2023 国标冷知识

- **Audience move**: 通过标准化的五派对照矩阵横向比较风味与工艺差异，并用「广式五仁」「纯莲蓉」国标硬规则留下深刻记忆点
- **Relationships**: contrast（GB/T 19855—2023 九大地方派式中五种主流流派在产地、饼皮工艺、口感与代表品种上的横向对照）
- **Rhythm**: dense
- **Title**: 写进国标的五种月饼，与两条硬规则
- **Core message**: 现行国标 GB/T 19855—2023 将地方派式分为九类，广、苏、京、潮、滇五派各有清晰的工艺边界与命名红线
- **Content**: 依据：现行国家标准 GB/T 19855—2023《月饼质量通则》（2023-09-07 发布，2024-04-01 实施，六十余家企业与机构起草，按工艺分四类、按地方派式分九类：广/京/苏/潮/滇/晋/琼/台/哈）；原生对照表覆盖广式、苏式、京式、潮式、滇式五派（产地、饼皮工艺、口感特色、代表品种），左侧列对应五枚剪纸月饼；底部国标冷知识条：①「广式五仁」须果仁总添加量 ≥20% 且仅核桃仁、杏仁、橄榄仁、瓜子仁、芝麻仁五种配广东工艺；②「纯莲蓉」除油糖水外莲子须达 100%（≥60% 称莲蓉）。Fact IDs: F032, F033, F034, F035, F036, F037, F038, F039, F040, F041, F042, F043
- **Native-ready**: mooncake-schools-matrix=yes

### 第三幕 · 说：月亮里的三个人，各自来自不同的书

#### Slide 10 - 第三幕转场：月亮里的三个人，各自来自不同的书

- **Audience move**: 打破「嫦娥、吴刚、玉兔出自同一个童话」的合并记忆，把视角切入文献考古，月亮此刻首次升为满月
- **Relationships**: membership（月亮神话矩阵包含嫦娥、吴刚、玉兔三条不同朝代与典籍来源的独立脉络）
- **Rhythm**: anchor
- **Title**: 三 · 说：月亮里的三个人，各自来自不同的书
- **Core message**: 嫦娥见于先秦两汉、玉兔出于汉乐府、吴刚晚至唐代笔记，三位月宫住民跨越近千年才在同一轮满月里相逢
- **Content**: 满月 `moon_full.png` 首次完整亮相与祥云交叠；引言：嫦娥（战国秦简/汉）、玉兔（汉乐府）、吴刚（唐笔记）各自出自不同时代典籍，后来才在唐代被合编进中秋想象。Fact IDs: F003, F023, F027, F029, F031
- **Motion suggestion**: 满月 `!!moon_phase` 与云带 `!!cloud_drift` 向 P11 形成 Morph 衔接

#### Slide 11 - 嫦娥的文献考古：从「恒我」到化蟾的三重改写

- **Audience move**: 纠正流传最广的「《淮南子》写嫦娥化蟾」误传，并收获「避汉文帝刘恒讳」这一高光考据
- **Relationships**: order（秦简《归藏易》恒我奔月 → 西汉《淮南子》姮娥奔月无蟾蜍 → 东汉张衡《灵宪》托身化蟾）
- **Rhythm**: dense
- **Title**: 嫦娥不是一开始就叫嫦娥，也没在《淮南子》里变成蟾蜍
- **Core message**: 「恒我→姮娥/嫦娥」源于避汉文帝刘恒讳，而「化为蟾蜍」的出处实为东汉张衡《灵宪》而非西汉《淮南子》
- **Content**: 层一（更早源头）：1993 年出土秦简《归藏易·归妹》残简「昔者恒我窃毋死之……奔月，而攴占……」；刘勰《文心雕龙》亦称其「羿毙十日，恒娥奔月」；层二（现存最早完整记载）：西汉《淮南子·览冥训》「譬若羿请不死之药于西王母，姮娥窃以奔月，怅然有丧，无以续之」——用字「姮娥」且全段无「蟾蜍」；更名关键：刘安编《淮南子》避汉文帝刘恒之讳，改「恒」为「嫦」，后世「嫦娥」「姮娥」混用；层三（化蟾真出处）：东汉张衡《灵宪》「姮娥遂托身于月，是为蟾蜍」。配 `changee_flight_scrim.png` 低对比剪影、`change_e.png`、`elixir_jar.png`、`toad.png`。Fact IDs: F023, F024, F025, F026, F027, F028
- **Motion suggestion**: 承接 P10 满月 `!!moon_phase` 移至右上角作为月宫悬镜

#### Slide 12 - 吴刚伐桂与玉兔捣药：树创随合，长跪捣药

- **Audience move**: 将另外两位月宫角色还原到原始古籍语境——看到吴刚伐树的徒劳惩罚与汉乐府玉兔捣「蛤蟆丸」的奇趣细节
- **Relationships**: contrast（吴刚伐桂：晋《安天论》月桂→唐《酉阳杂俎》学仙有过谪伐五百丈桂树 vs 玉兔捣药：汉乐府《董逃行》长跪捣蛤蟆丸）
- **Rhythm**: breathing
- **Title**: 树创随合，长跪捣药
- **Core message**: 月桂早见晋代而吴刚晚至唐代《酉阳杂俎》才登场，汉乐府里的玉兔捣的则是令人意外的「蛤蟆丸」
- **Content**: 左翼·吴刚伐桂：晋代虞喜《安天论》先记「俗传月中仙人桂树」；唐人段成式《酉阳杂俎》始载吴刚：「月桂高五百丈，下有一人常斫之，树创随合。人姓吴名刚，西河人，学仙有过，谪令伐树」（中秋饮桂花酒亦与此相连）；右翼·玉兔捣药：汉乐府《董逃行》：「玉兔长跪捣药蛤蟆丸，奉上陛下一玉盘，服此药可得神仙」。配 `wu_gang.png`、`osmanthus_tree.png`、`jade_rabbit.png`、`moon_reflection.png`。Fact IDs: F029, F030, F031, F064

### 第四幕 · 俗与今：同一个月亮，五种过法与当代回响

#### Slide 13 - 五地中秋民俗：有人扎火龙，有人掷骰子

- **Audience move**: 走出「赏月吃月饼」的单一叙事，一览香港、两广、江西、厦门与古今夜游五种截然不同的地方欢庆方式
- **Relationships**: membership（同一中秋夜下的五种地方活态习俗：大坑舞火龙、瓦子灯与树中秋、江西烧塔、厦门博饼、夜游走月）
- **Rhythm**: dense
- **Title**: 同一个晚上，有人扎火龙，有人掷骰子
- **Core message**: 中秋并非只有静坐赏月，各地以火龙、灯杆、瓦塔、骰碗与夜游把同一夜过出了五种热烈的形态
- **Content**: ① 香港大坑舞火龙：始于光绪六年（1880）驱瘟，龙骨插满燃香，八月十四莲花宫开光、连巡三晚，十六晚「游大运」后入海称「龙归天」；② 瓦子灯与树中秋：湖广瓦片叠塔燃「瓦子灯」，江南灯船，粤港将彩灯高悬竹杆称「树中秋/竖中秋」；③ 江西烧塔：赣州、吉安安福等地最盛，分垒塔（碎瓦六角塔）、烧塔（柚子月饼供祭后点火）、封塔（子夜爆竹收束）；④ 厦门博饼：六骰轮掷，博状元至秀才六等第分月饼，源于厦门、盛行闽南金门，清《台湾府志》有载；⑤ 走月：盛装结伴游市、泛舟、登望月楼或玩月桥赏月华。配齐 5 件剪纸民俗器物图。Fact IDs: F047, F048, F054, F055, F056, F057, F062, F063

#### Slide 14 - 国家级非遗名录：同一个编号 Ⅹ-5，写着五个地方的名字

- **Audience move**: 读懂非遗体系里「主项+扩展项」共号逻辑，并厘清北京兔儿爷独立列于传统美术 Ⅶ-47 的易混事实
- **Relationships**: parent（2006 第一批 518 项名录中民俗类 Ⅹ-5/453 主项统领厦门、泽州、延边、香港 4 项扩展）与 contrast（对照 2014 第四批传统美术类 Ⅶ-47/346 泥塑·北京兔儿爷）
- **Rhythm**: dense
- **Title**: 同一个编号 Ⅹ-5，写着五个地方的名字
- **Core message**: 2006 年中秋节跻身首批 518 项国家级非遗，主项与四地扩展项共用 Ⅹ-5，而北京兔儿爷另属传统美术 Ⅶ-47
- **Content**: 左侧主档案：国发〔2006〕18 号（2006-05-20）首批国家级非遗共 518 项（民俗类 70 项）；项目编号 Ⅹ-5、序号 453（民俗类）包含 1 主项 + 4 扩展项——2006 第一批中秋节主项（文化部/文旅部）、2008 第二批福建厦门中秋博饼、2011 第三批山西泽州中秋习俗（珏山吐月、拜月婆婆）、2011 第三批吉林延边朝鲜族秋夕（茶礼、省墓、松饼、摔跤秋千）、2011 第三批香港大坑舞火龙；右侧独立对照栏：泥塑（北京兔儿爷）独立编号 Ⅶ-47、序号 346、传统美术类、2014 第四批（北京朝阳），红袍金甲手持药杵，「三分塑七分彩」，绝不与 Ⅹ-5 混并。配 `rabbit_lord.png`。Fact IDs: F044, F045, F046, F049, F050, F051, F052, F053, F059, F060, F061

#### Slide 15 - 法定假日与现代规模：法定是一天，我们过的是三天

- **Audience move**: 理清 1949→2008→2025→2026 放假办法脉络与七大节日法定天数差异，用权威可比口径呈现当代中秋的亿级出行与百亿消费规模
- **Relationships**: order（放假办法 1949 发布 → 2007 修订/2008 施行入法 → 2024 修订/2025 施行仍为 1 天 → 2026 调休连休 3 天）与 contrast（七大节日法定天数横向柱图 + 2024 独立假期可比规模，严区分 2025 合并 8 天口径）
- **Rhythm**: dense
- **Title**: 法定是一天，我们过的是三天
- **Core message**: 中秋自 2008 年起成为法定假日（法定始终 1 天，3 天系连休安排），2024 年独立假期撬动 1.07 亿出游人次与约 200 亿元月饼消费
- **Content**: 制度沿革轴：1949-12-23 发布《全国年节及纪念日放假办法》→ 2007 国务院令第 513 号（2008-01-01 施行）新增中秋节放假 1 天 → 2024 国令第 795 号（2025-01-01 施行）增除夕与 5 月 2 日，中秋法定仍为 1 天 → 2026 年 9 月 25 日（周五）至 27 日放假 3 天（独立成假，不与国庆相连）；原生横向柱图展示现行七大全体公民放假节日法定天数（春节 4 天、国庆 3 天、劳动 2 天、中秋/端午/清明/元旦各 1 天）；2024 独立假期规模卡片（文旅部 & 中焙糖协预计）：1.07 亿国内出游人次（较 2019 同期 +6.3%）、510.47 亿元出游总花费（+8.0%）、月饼产量约 30 万吨、销售额约 200 亿元（相关企业约 1.89 万家，广东居首）；小注提示 2025 年 8.88 亿人次系国庆中秋合并 8 天口径，不可直接同比。Fact IDs: F071, F072, F073, F074, F075, F076, F077, F078, F080
- **Native-ready**: statutory-holiday-days=yes
- **Motion suggestion**: 右上盈凸月 `!!moon_phase` 为 P16 居中大满月 Morph 升至天顶做终章铺垫

#### Slide 16 - 尾声：但愿人长久，千里共婵娟

- **Audience move**: 从宏大史实与数据收束回千年前一个普通的思亲之夜，让 1076 年密州苏轼的豁达祝愿成为全篇余音
- **Relationships**: none
- **Rhythm**: anchor
- **Title**: 但愿人长久，千里共婵娟
- **Core message**: 八百年前后，月饼会变、假期会变、城市会变，唯有仰望同一轮圆月时的怀人之情穿越千年不改
- **Content**: 晨曦剪纸夜原底图 `cover_night_field_dawn.jpg` + 全篇最大居中满月 `moon_full.png` + 剪纸字「团圆」`letter_tuanyuan.png` 配原生可编辑结语；1076 年（北宋熙宁九年丙辰）中秋，苏轼在密州（今山东诸城）任太守，与胞弟苏辙（字子由）分别已七年未聚，大醉至天明作《水调歌头》；小序：「丙辰中秋，欢饮达旦，大醉，作此篇，兼怀子由」；终句：「人有悲欢离合，月有阴晴圆缺，此事古难全。但愿人长久，千里共婵娟。」；尾注落款：2026 年 9 月 25 日 · 中秋安康。Fact IDs: F066, F068, F069, F070, F075
- **Motion suggestion**: 承接 P15 `!!moon_phase` Morph 放大归中，完成全篇新月→半月→凸月→满月归中的视觉闭环

## Forbidden

- Never print internal F001-F080 fact IDs or source filenames in visible slide text (user)
- Never mix 2025 8-day combined National Day and Mid-Autumn tourism data with 2024 3-day standalone Mid-Autumn data as directly comparable figures (user)
- Never state that the statutory Mid-Autumn holiday length is 3 days instead of 1 statutory day (user)
- Never attribute the tale of Chang'e turning into a toad to Huainanzi instead of Zhang Heng's Lingxian (user)
- Never merge Beijing Rabbit Lord (VII-47, 2014 4th batch, Traditional Fine Arts) into the Mid-Autumn X-5 Folk Customs registry entry (user)
