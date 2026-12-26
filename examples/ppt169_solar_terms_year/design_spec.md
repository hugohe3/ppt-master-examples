<!-- ppt-master-schema: design-spec/v1 -->
# 二十四节气·全年手账（2026 岁时物候图鉴） - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 二十四节气·全年手账（2026 岁时物候图鉴） |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 31 |
| Primary Language | zh-CN |
| Target Audience | 对中国传统岁时文化、物候观察、节气饮食与生活手账感兴趣的读者与演示观众 |
| Communication Intent | 按「立春起、大寒收」的传统节气年顺序，完整呈现 2026 年全年 24 节气精确交节时刻、黄经度数、太阳上中天仰角脉络、《月令七十二候集解》三候物候、南北传统食俗与手账小事，打造兼具观赏性与速查价值的岁时水彩图鉴 |
| Desired Audience Outcome | 读懂一年四时黄道循环与太阳仰角节律，能按节气查阅 2026 精确交节时刻、辨识七十二候自然信号，并在生活中落地一件应季食俗或手账小事 |
| Core Message / Ask / Action | 一年是一个循黄道而行的环——2026 年从立春至大寒，以二十四节气七十二候为刻度，观察草木虫鱼变化，过有节律的四季生活 |
| Delivery Context | 双场景使用：既适合屏幕沉浸浏览与文化分享演示，也适合作为全年可查阅的 2026 岁时手账图鉴留存 |
| Artifact Afterlife | 全年查阅与典藏、可编辑图表与总表复用、按节气翻阅手账小事 |
| Content Divergence | stay close |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — default |
| Custom Animations | enabled — default |
| Narration Audio | disabled — default |
| Required Coverage | 1) 2026 年全年 24 节气精确 UTC+8 交节时刻（中国科学院紫金山天文台与《香港天文台年曆2026》交叉校验）、黄经度数、《月令七十二候集解》三候物候、南北食俗与手账小事完整覆盖；2) P02 原生可编辑十二中气太阳上中天仰角折线图（夏至峰 89° / 冬至谷 44°）与节气年小寒/大寒编排口径注（严禁出现 F075 或任何 F0xx 编号）；3) P31 原生可编辑四季二十四节气 4×6 速查总表与全部 6 条权威可点击超链接 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: briefing
- **Visual style**: custom
- **Visual Style References**: ink-wash, editorial
- **Visual Style Behavior**: Seasonal Botanical Rice-Paper Almanac synthesizing `ink-wash` literati rice-paper calmness, delicate seal accents, and organic botanical breathing room with `editorial` magazine typographic hierarchy, crisp hairline column dividers, and scannable metadata bars. Warm rice-paper ivory ground (`#FAF6EE` / `#FCF9F2`) evolves smoothly across four high-contrast East Asian seasonal accent pairs (`Spring` celadon `#2D6A4F` + apricot vermilion `#B85038`; `Summer` lotus teal `#1F6E6C` + pomegranate `#B83B28`; `Autumn` persimmon `#A64B24` + ginkgo `#9A6B1E`; `Winter` pine-soot blue `#2C4968` + wintersweet crimson `#A83228`), with open editorial zones and tight content-fitted frames rather than tall empty boxes.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF6EE | Warm rice-paper ivory primary canvas |
| Secondary background | #F2EBDD | Warm parchment band and soft paper wash |
| Primary | #2D6A4F | Primary structural accent (Spring celadon green) |
| Accent | #B85038 | Seal-stamp vermilion highlight (Spring apricot) |
| Secondary accent | #1F6E6C | Secondary structural accent (Summer lotus teal) |
| Body text | #23211E | High-contrast ink-charcoal primary copy |
| Secondary text | #5A5349 | Warm ink-gray captions, metadata, and footnotes |
| Divider | #DDD3C2 | Hairline editorial rules and subtle frames |
| Card surface | #FCF9F2 | Elevated rice-paper card surface |
| Summer accent | #B83B28 | Summer pomegranate crimson accent |
| Autumn primary | #A64B24 | Autumn persimmon terracotta primary |
| Autumn accent | #9A6B1E | Autumn ginkgo ochre decorative & large accent |
| Winter primary | #2C4968 | Winter pine-soot mountain blue primary |
| Winter accent | #A83228 | Winter wintersweet crimson accent |

## IV. Typography System

- **Title stack**: Cambria, KaiTi
- **Body stack**: Calibri, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 64 |
| Title | 38 |
| Quote | 30 |
| Subtitle | 24 |
| Body | 20 |
| Annotation | 17 |

## V. Layout Principles

- Warm rice-paper full-canvas base (`#FAF6EE`) with subtle editorial header/footer rhythm and a small seasonal seal or progress bar so every slide reads immediately in season and sequence.
- Vary macro compositions rhythmically within each 6-slide season (e.g., left botanical specimen + right editorial spread, right botanical specimen + left split columns, vertical three-phenology scroll column, centered specimen + symmetrical side metadata, top panoramic strip + dual lower editorial panels) while keeping astronomical timestamp, solar longitude, three phenologies, custom/food, and journal prompt scannable at a glance.
- Preserve natural aspect ratios of all 25 transparent watercolor PNGs (`fit="contain"`) with generous breathing room on the rice-paper canvas and zero overlapping text.
- Size every surface frame tightly to its actual copy or separate sections with crisp hairline rules — never draw tall empty bordered boxes.

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 02 | chart | chart/line_chart | 2026 年十二中气太阳上中天仰角全年变化曲线（雨水 56° 至冬至 44° 至大寒 48°，夏至峰顶 89°） |
| Slide 31 | table | table/comparison_matrix | 2026 四季二十四节气 4×6 全景速查总表 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| orn_ring.png | 四季花草岁时年轮透明水彩环（柳桃荷柿松梅） | no-crop | user | Existing |
| elem_lichun.png | 立春水彩植物标本（迎春花枝） | no-crop | user | Existing |
| elem_yushui.png | 雨水水彩植物标本 | no-crop | user | Existing |
| elem_jingzhe.png | 惊蛰水彩植物标本 | no-crop | user | Existing |
| elem_chunfen.png | 春分水彩植物标本 | no-crop | user | Existing |
| elem_qingming.png | 清明水彩植物标本 | no-crop | user | Existing |
| elem_guyu.png | 谷雨水彩植物标本 | no-crop | user | Existing |
| elem_lixia.png | 立夏水彩植物标本 | no-crop | user | Existing |
| elem_xiaoman.png | 小满水彩植物标本 | no-crop | user | Existing |
| elem_mangzhong.png | 芒种水彩植物标本 | no-crop | user | Existing |
| elem_xiazhi.png | 夏至水彩植物标本（盛夏荷花） | no-crop | user | Existing |
| elem_xiaoshu.png | 小暑水彩植物标本 | no-crop | user | Existing |
| elem_dashu.png | 大暑水彩植物标本 | no-crop | user | Existing |
| elem_liqiu.png | 立秋水彩植物标本 | no-crop | user | Existing |
| elem_chushu.png | 处暑水彩植物标本 | no-crop | user | Existing |
| elem_bailu.png | 白露水彩植物标本 | no-crop | user | Existing |
| elem_qiufen.png | 秋分水彩植物标本 | no-crop | user | Existing |
| elem_hanlu.png | 寒露水彩植物标本 | no-crop | user | Existing |
| elem_shuangjiang.png | 霜降水彩植物标本 | no-crop | user | Existing |
| elem_lidong.png | 立冬水彩植物标本 | no-crop | user | Existing |
| elem_xiaoxue.png | 小雪水彩植物标本 | no-crop | user | Existing |
| elem_daxue.png | 大雪水彩植物标本 | no-crop | user | Existing |
| elem_dongzhi.png | 冬至水彩植物标本（腊梅与汤圆） | no-crop | user | Existing |
| elem_xiaohan.png | 小寒水彩植物标本 | no-crop | user | Existing |
| elem_dahan.png | 大寒水彩植物标本 | no-crop | user | Existing |

## IX. Content Outline

### Part 1: 序章与全年总览

#### Slide 01 - 二十四节气 · 全年手账

- **Audience move**: 从封面四季水彩年轮与非遗岁时坐标切入，建立整册 2026 岁时物候手账的诗意与考据质感
- **Relationships**: 四季循环（春生、夏长、秋收、冬藏）构成一个完整的太阳黄道 360° 岁时环
- **Rhythm**: anchor
- **Title**: 二十四节气 · 全年手账
- **Core message**: 循太阳黄道二十四度，记 2026 四时交节、《月令七十二候》物候与传统食俗风物
- **Cover impact**: 左侧大幅透明四季花草水彩年轮 `orn_ring.png` 与右侧新中式杂志排版标题区呼应，点出「2026 岁时物候图鉴」与「2016 年 11 月 30 日列入 UNESCO 人类非物质文化遗产代表作名录」权威定位
- **Images (binding)**: orn_ring.png
- **Content**: 主标题「二十四节气 · 全年手账」；副标题「2026 岁时物候图鉴」；导语「循太阳黄道二十四度，记 2026 四时交节、《月令七十二候》物候与传统食俗风物」；底栏标识「2016 年 11 月 30 日列入 UNESCO 人类非遗 · 紫金山天文台与香港天文台 2026 历表交叉校验 · 立春起大寒收」
- **Composition**: 左图右文非对称宣纸封面：左侧约 46% 宽度居中呼吸式呈现 `orn_ring.png`（内嵌「岁时 · 2026」竖印或小印章），右侧为细线栏眉、大号楷体主标、朱砂印章徽记、四季色点序条与权威出处底注

#### Slide 02 - 一年是一个环 · 太阳高度与四季脉络

- **Audience move**: 通过原生十二中气太阳仰角折线图与四季脉络，直观理解二十四节气的天文几何本质（黄道 360° 每 15° 一节）
- **Relationships**: 十二中气太阳上中天仰角沿时间序列形成单峰正弦节律（雨水 56° 攀升至夏至峰 89°，回落至冬至谷 44°，落差 45°），与春/夏/秋/冬四卷一一对应
- **Rhythm**: dense
- **Title**: 一年是一个环 · 太阳高度与四季脉络
- **Core message**: 太阳沿黄道运行 360°、每 15° 定一节气，上中天仰角在夏至 89° 与冬至 44° 间完成 45° 年度起伏
- **Native-ready**: solar-elevation-curve=yes
- **Content**: 顶部三个关键天文指标（黄道 360° · 每 15° 一节；夏至峰顶 89° · 冬至谷底 44°；全年仰角落差 45°）；左侧原生可编辑折线图展示 2026 年十二中气香港太阳上中天仰角（雨水 56、春分 68、谷雨 79、小满 88、夏至 89、大暑 88、处暑 79、秋分 68、霜降 56、小雪 48、冬至 44、大寒 48，单位 `°`）；右侧四季脉络四条细线导览（春生发 315°→30°、夏繁茂 45°→120°、秋收敛 135°→210°、冬闭藏 225°→300°）；页脚清晰注明数据来源《香港天文台年曆2026》与「按立春起大寒收传统节气年编排，2026 公历小寒（1月5日）与大寒（1月20日）排于冬卷末尾，以 * 标注」
- **Composition**: 上方紧凑三联天文数标栏 + 下方左宽右窄编辑分栏（左侧原生折线图占约 63% 宽，右侧为四季色标脉络纵览 + 底部干净来源与历法口径细注）

### Part 2: 春卷 · 生发（立春至谷雨）

#### Slide 03 - 春卷 · 生发（立春 — 谷雨）

- **Audience move**: 切换至青瓷绿与杏桃朱红的春日色调，一览春卷六节气黄经跨度与仰角攀升脉络
- **Relationships**: 春卷六节气（立春→雨水→惊蛰→春分→清明→谷雨）按时间与黄经 315°→30° 递进，太阳仰角由 56° 升至 79°
- **Rhythm**: anchor
- **Title**: 春 · 生发
- **Core message**: 「草木蔓发，春山可望」——从立春 2/4 04:02 至谷雨 4/20 09:39，万物解冻苏醒、昼夜均分而入暮春
- **Content**: 卷首诗句「草木蔓发，春山可望」；天文跨度：立春 2月4日 04:02 — 谷雨 4月20日 09:39，黄经 315°→30°，上中天仰角 56°→79°；六节气时间轴索引（立春 2/4、雨水 2/18、惊蛰 3/5、春分 3/20、清明 4/5、谷雨 4/20）
- **Composition**: 青瓷绿微染宣纸扉页：左侧大字楷体「春」字配「生发」朱砂印章与诗意副题，右侧以六节气横纵阶梯节点呈现时间与黄经跨度，留白舒展

#### Slide 04 - 立春 · 岁首咬春

- **Audience move**: 认识全年第一候的解冻物候与咬春仪式，开启 2026 岁时手账第一页
- **Relationships**: 天文时刻（2026-02-04 04:02 · 黄经 315°）驱动三候递进（东风解冻→蛰虫始振→鱼陟负冰），并映照咬春食俗与今日手账
- **Rhythm**: breathing
- **Title**: 立春
- **Core message**: 2026 年 2 月 4 日 04:02 交节（黄经 315°），东风解冻、咬春启岁
- **Images (binding)**: elem_lichun.png
- **Content**: 节气标识：春卷第 1 节（节气） · 2026-02-04 04:02 (UTC+8) · 黄经 315°；《月令七十二候》三候：一候东风解冻、二候蛰虫始振、三候鱼陟负冰；传统食俗：咬春吃春饼、打春鞭土牛；手账小事：卷春饼写春日愿望
- **Composition**: 左图右文经典手账跨页（布局型 A）：左侧迎春花水彩 `elem_lichun.png` 呼吸式浮于宣纸并配淡青竖标，右侧以细线分隔「交节刻度 / 三候物候 / 岁时食俗 / 手账小事」

#### Slide 05 - 雨水 · 润物回春

- **Audience move**: 感受春雨初降后的水暖雁归物候与川西暖心亲情习俗
- **Relationships**: 2026-02-18 23:52（黄经 330° · 中气 · 仰角 56°）对应三候自然递进（獭祭鱼→候雁北→草木萌动）与亲情食俗、手账行动
- **Rhythm**: breathing
- **Title**: 雨水
- **Core message**: 2026 年 2 月 18 日 23:52 交节（黄经 330° · 仰角 56°），春雨润泽、草木萌动
- **Images (binding)**: elem_yushui.png
- **Content**: 节气标识：春卷第 2 节（中气） · 2026-02-18 23:52 (UTC+8) · 黄经 330° · 太阳仰角 56°；三候：一候獭祭鱼、二候候雁北、三候草木萌动；食俗：川西「雨水节，回娘家」；手账小事：听春雨致电家人、添防风衫
- **Composition**: 右图左文反对称跨页（布局型 B）：左侧分栏排布节气大字、天文徽章、三候横排色条与食俗手账，右侧大幅呈现 `elem_yushui.png` 与垂直小字注

#### Slide 06 - 惊蛰 · 春雷启蛰

- **Audience move**: 体会仲春桃华黄鹂之生机，记住「吃梨离虫」的民俗谐音与应季养护
- **Relationships**: 2026-03-05 21:59（黄经 345° · 节气）串联三候声色变化（桃始华→仓庚鸣→鹰化为鸠）与食梨习俗
- **Rhythm**: breathing
- **Title**: 惊蛰
- **Core message**: 2026 年 3 月 5 日 21:59 交节（黄经 345°），春雷惊蛰、桃华始绽
- **Images (binding)**: elem_jingzhe.png
- **Content**: 节气标识：春卷第 3 节（节气） · 2026-03-05 21:59 (UTC+8) · 黄经 345°；三候：一候桃始华、二候仓庚鸣、三候鹰化为鸠；食俗：惊蛰吃梨（谐音“离”远灾虫）；手账小事：炖冰糖雪梨赏桃花
- **Composition**: 居中标本对照式（布局型 C）：中央安放水彩标本 `elem_jingzhe.png`，左侧为节气大字、天文刻度与三候纵列，右侧为食俗与手账双润笺

#### Slide 07 - 春分 · 昼夜均分

- **Audience move**: 把握黄经 0° 昼夜平分的天文枢纽，体验竖蛋与放风筝的春日雅趣
- **Relationships**: 2026-03-20 22:46（黄经 0° · 中气 · 仰角 68°）作为全年春分枢纽，三候（玄鸟至→雷乃发声→始电）呈现阳气渐盛
- **Rhythm**: dense
- **Title**: 春分
- **Core message**: 2026 年 3 月 20 日 22:46 交节（黄经 0° · 仰角 68°），春分昼夜平、玄鸟归来
- **Images (binding)**: elem_chunfen.png
- **Content**: 节气标识：春卷第 4 节（中气） · 2026-03-20 22:46 (UTC+8) · 黄经 0° · 太阳仰角 68°；三候：一候玄鸟至、二候雷乃发声、三候始电；食俗：竖蛋、放风筝、食春菜；手账小事：桌面竖鸡蛋调作息
- **Composition**: 顶部全景刻度带 + 下方左右错落双区（布局型 D）：上方以水平黄道 0° 昼夜平分标尺串联节气大字与天文刻度，下方左呈 `elem_chunfen.png`、右设三候三列横卡与紧凑食俗手账栏

#### Slide 08 - 清明 · 踏青青团

- **Audience move**: 理解清明兼具节气物候与人文祭扫的双重意蕴，适配宽幅水彩标本构图
- **Relationships**: 2026-04-05 02:40（黄经 15° · 节气）串联桐花、田鼠化鴽与春虹三候及踏青食俗
- **Rhythm**: breathing
- **Title**: 清明
- **Core message**: 2026 年 4 月 5 日 02:40 交节（黄经 15°），气清景明、踏青尝青团
- **Images (binding)**: elem_qingming.png
- **Content**: 节气标识：春卷第 5 节（节气） · 2026-04-05 02:40 (UTC+8) · 黄经 15°；三候：一候桐始华、二候田鼠化为鴽、三候虹始见；食俗：扫墓祭祖、踏青插柳、食艾草青团；手账小事：尝青团走柳荫路
- **Composition**: 宽幅画幅主导版式（布局型 E，专为 1.54 横图 `elem_qingming.png` 优化）：左上大标题与天文铭牌，右上宽幅呼吸展示 `elem_qingming.png`，下半区采用三列开放式细线排版并列呈现「三候」「食俗」「手账小事」

#### Slide 09 - 谷雨 · 新茶收春

- **Audience move**: 伴随暮春雨生百谷的物候与牡丹新茶风物，从容收束春卷
- **Relationships**: 2026-04-20 09:39（黄经 30° · 中气 · 仰角 79°）为春卷收官，三候（萍始生→鸣鸠拂其羽→戴胜降于桑）过渡向初夏
- **Rhythm**: breathing
- **Title**: 谷雨
- **Core message**: 2026 年 4 月 20 日 09:39 交节（黄经 30° · 仰角 79°），雨生百谷、饮茶收春
- **Images (binding)**: elem_guyu.png
- **Content**: 节气标识：春卷第 6 节（中气） · 2026-04-20 09:39 (UTC+8) · 黄经 30° · 太阳仰角 79°；三候：一候萍始生、二候鸣鸠拂其羽、三候戴胜降于桑；食俗：南饮谷雨茶、北食香椿、赏牡丹；手账小事：沏谷雨新茶收春卷
- **Composition**: 左侧竖卷三候轴 + 右侧主画与双笺（布局型 F）：左侧以竖向细线时间柱清晰排列三候物候，中上放置节气大字与交节铭牌，中下为食俗与手账小笺，右侧展示 `elem_guyu.png`

### Part 3: 夏卷 · 繁茂（立夏至大暑）

#### Slide 10 - 夏卷 · 繁茂（立夏 — 大暑）

- **Audience move**: 切换至荷绿湖蓝与石榴红的盛夏色盘，预告全年太阳仰角攀升至夏至 89° 峰顶的夏日六节
- **Relationships**: 夏卷六节气（立夏→小满→芒种→夏至→小暑→大暑）横跨黄经 45°→120°，于夏至达全年最高仰角 89°
- **Rhythm**: anchor
- **Title**: 夏 · 繁茂
- **Core message**: 「绿树阴浓，荷风送香」——从立夏 5/5 19:49 至大暑 7/23 03:13，夏至日影最短、万物蕃秀
- **Content**: 卷首诗句「绿树阴浓，荷风送香」；天文跨度：立夏 5月5日 19:49 — 大暑 7月23日 03:13，黄经 45°→120°，夏至仰角峰顶 89°；六节气索引（立夏 5/5、小满 5/21、芒种 6/5、夏至 6/21、小暑 7/7、大暑 7/23）
- **Composition**: 荷绿湖蓝清凉宣纸扉页：顶部横阔水波细线与「夏 · 繁茂」大字居中呼应，下方以六联荷叶节点标示时间与夏至 89° 峰顶坐标

#### Slide 11 - 立夏 · 称人斗蛋

- **Audience move**: 感受蛙鸣瓜长的入夏信号与童趣斗蛋风俗，顺应换季节奏
- **Relationships**: 2026-05-05 19:49（黄经 45° · 节气）对应三候（蝼蝈鸣→蚯蚓出→王瓜生）与称人斗蛋食俗
- **Rhythm**: breathing
- **Title**: 立夏
- **Core message**: 2026 年 5 月 5 日 19:49 交节（黄经 45°），天地始交、称人斗蛋迎盛夏
- **Images (binding)**: elem_lixia.png
- **Content**: 节气标识：夏卷第 1 节（节气） · 2026-05-05 19:49 (UTC+8) · 黄经 45°；三候：一候蝼蝈鸣、二候蚯蚓出、三候王瓜生；食俗：称人祈福、孩童斗蛋；手账小事：洗鲜樱桃换棉麻夏衫
- **Composition**: 宽幅画幅主导版式（布局型 E，适配 1.27 横图 `elem_lixia.png`）：左上大标与交节铭牌，右上 `elem_lixia.png` 舒展留白，下半区三列细线并列三候、食俗与手账

#### Slide 12 - 小满 · 留白松弛

- **Audience move**: 从麦粒渐满而未盈的物候哲思中获得生活留白启发
- **Relationships**: 2026-05-21 08:37（黄经 60° · 中气 · 仰角 88°）串联苦菜秀、靡草死、麦秋至三候与江南动三车民俗
- **Rhythm**: breathing
- **Title**: 小满
- **Core message**: 2026 年 5 月 21 日 08:37 交节（黄经 60° · 仰角 88°），小得盈满、日程留二分松弛
- **Images (binding)**: elem_xiaoman.png
- **Content**: 节气标识：夏卷第 2 节（中气） · 2026-05-21 08:37 (UTC+8) · 黄经 60° · 太阳仰角 88°；三候：一候苦菜秀、二候靡草死、三候麦秋至；食俗：江南「小满动三车」、食苦菜；手账小事：有小满无大满，日程留二分松弛
- **Composition**: 左图右文经典手账跨页（布局型 A，专为 0.76 竖图 `elem_xiaoman.png` 优化）：左侧修长水彩自然垂落，右侧开放式细线排版展现三候与「有小满无大满」手账哲思

#### Slide 13 - 芒种 · 煮梅仲夏

- **Audience move**: 感知忙收忙种的仲夏节律与煮青梅、饯花神的江南雅事
- **Relationships**: 2026-06-05 23:48（黄经 75° · 节气）串联螳螂生、鵙始鸣、反舌无声三候与仲夏盘点
- **Rhythm**: breathing
- **Title**: 芒种
- **Core message**: 2026 年 6 月 5 日 23:48 交节（黄经 75°），有芒之谷可稼种、青梅煮酒盘年中
- **Images (binding)**: elem_mangzhong.png
- **Content**: 节气标识：夏卷第 3 节（节气） · 2026-06-05 23:48 (UTC+8) · 黄经 75°；三候：一候螳螂生、二候鵙始鸣、三候反舌无声；食俗：饯花神、南方煮青梅；手账小事：泡冰青梅饮盘点上半年
- **Composition**: 右图左文反对称跨页（布局型 B）：左侧节气大字、天文条、三候与食俗手账层次分明，右侧呈现 `elem_mangzhong.png`

#### Slide 14 - 夏至 · 盛夏峰顶

- **Audience move**: 聚焦全年太阳仰角 89° 峰顶与最长白昼，感受盛夏荷开与夏至面的清爽仪感
- **Relationships**: 2026-06-21 16:25（黄经 90° · 中气 · 全年仰角峰顶 89°）作为年度至点，三候（鹿角解→蜩始鸣→半夏生）标志阳极阴生
- **Rhythm**: dense
- **Title**: 夏至
- **Core message**: 2026 年 6 月 21 日 16:25 交节（黄经 90° · 仰角峰顶 89°），全年白昼最长、凉面赠扇度盛夏
- **Images (binding)**: elem_xiazhi.png
- **Content**: 节气标识：夏卷第 4 节（中气 · 全年至点） · 2026-06-21 16:25 (UTC+8) · 黄经 90° · 太阳仰角峰顶 89°；三候：一候鹿角解、二候蜩始鸣、三候半夏生；食俗：「冬至饺子夏至面」、互赠折扇；手账小事：吃过水凉面守全年最长日落
- **Composition**: 顶部全景刻度带 + 下方左右双区（布局型 D）：顶部高亮「全年仰角峰顶 89° · 白昼最长」金红刻标，左呈盛夏荷花 `elem_xiazhi.png`，右设三候横卡与紧凑食俗手账区

#### Slide 15 - 小暑 · 温风入伏

- **Audience move**: 识别三伏将至的暑热物候，收下午憩与莲子绿豆汤的清凉处方
- **Relationships**: 2026-07-07 09:57（黄经 105° · 节气）串联温风至、蟋蟀居壁、鹰始击三候与食新米、头伏饺子习俗
- **Rhythm**: breathing
- **Title**: 小暑
- **Core message**: 2026 年 7 月 7 日 09:57 交节（黄经 105°），小暑大暑、上蒸下煮，宜午憩消夏
- **Images (binding)**: elem_xiaoshu.png
- **Content**: 节气标识：夏卷第 5 节（节气） · 2026-07-07 09:57 (UTC+8) · 黄经 105°；三候：一候温风至、二候蟋蟀居壁、三候鹰始击；食俗：食新米、北方头伏饺子；手账小事：午憩二十分钟剥鲜莲子配绿豆汤
- **Composition**: 居中标本对照式（布局型 C）：中央展示 `elem_xiaoshu.png`，左侧为节气大字与三候纵列，右侧为食俗与清夏手账笺

#### Slide 16 - 大暑 · 萤火雷雨

- **Audience move**: 在盛夏最热的雷雨萤火意象与各地消暑美食中，为夏卷画上浓墨重彩的句点
- **Relationships**: 2026-07-23 03:13（黄经 120° · 中气 · 仰角 88°）对应腐草为萤、土润溽暑、大雨时行三候与南北消暑风味
- **Rhythm**: breathing
- **Title**: 大暑
- **Core message**: 2026 年 7 月 23 日 03:13 交节（黄经 120° · 仰角 88°），萤火夜雨、冰瓜仙草收盛夏
- **Images (binding)**: elem_dashu.png
- **Content**: 节气标识：夏卷第 6 节（中气） · 2026-07-23 03:13 (UTC+8) · 黄经 120° · 太阳仰角 88°；三候：一候腐草为萤、二候土润溽暑、三候大雨时行；食俗：广东仙草冻、陕西安康酸菜面；手账小事：切冰镇西瓜听夏夜雷雨
- **Composition**: 左侧竖卷三候轴 + 右侧标本与食俗手账（布局型 F）：左侧竖线三候卷，中间标题铭牌与食俗手账，右侧展现 `elem_dashu.png`

### Part 4: 秋卷 · 收敛（立秋至霜降）

#### Slide 17 - 秋卷 · 收敛（立秋 — 霜降）

- **Audience move**: 过渡到柿红金赭与银杏赭金的丰收秋色，一览秋卷六节气由酷暑转向清凉霜降的脉络
- **Relationships**: 秋卷六节气（立秋→处暑→白露→秋分→寒露→霜降）黄经 135°→210°，太阳仰角由 79° 回落至 56°
- **Rhythm**: anchor
- **Title**: 秋 · 收敛
- **Core message**: 「清风入怀，稻熟柿红」——从立秋 8/7 19:43 至霜降 10/23 17:38，暑退露凝、硕果满枝
- **Content**: 卷首诗句「清风入怀，稻熟柿红」；天文跨度：立秋 8月7日 19:43 — 霜降 10月23日 17:38，黄经 135°→210°，仰角 79°→56°；六节气索引（立秋 8/7、处暑 8/23、白露 9/7、秋分 9/23、寒露 10/8、霜降 10/23）
- **Composition**: 柿红金赭秋意扉页：左侧秋叶色带与「秋 · 收敛」楷体大标，右侧呈现六节气秋实时间线与仰角回落标注

#### Slide 18 - 立秋 · 梧桐啃秋

- **Audience move**: 捕捉初秋凉风与寒蝉的微凉转折，体会贴秋膘与啃秋吃瓜的南北趣味
- **Relationships**: 2026-08-07 19:43（黄经 135° · 节气）串联凉风至、白露降、寒蝉鸣三候与立秋习俗
- **Rhythm**: breathing
- **Title**: 立秋
- **Core message**: 2026 年 8 月 7 日 19:43 交节（黄经 135°），一叶知秋、啃秋迎凉
- **Images (binding)**: elem_liqiu.png
- **Content**: 节气标识：秋卷第 1 节（节气） · 2026-08-07 19:43 (UTC+8) · 黄经 135°；三候：一候凉风至、二候白露降、三候寒蝉鸣；食俗：贴秋膘与啃秋吃瓜；手账小事：夹梧桐落叶做书签
- **Composition**: 左图右文经典手账跨页（布局型 A）：左侧呈现 `elem_liqiu.png`，右侧开放细线排布三候与食俗手账

#### Slide 19 - 处暑 · 出暑高云

- **Audience move**: 领略「出暑」后天地始肃、新谷登场的清朗初秋气象
- **Relationships**: 2026-08-23 10:19（黄经 150° · 中气 · 仰角 79°）串联鹰乃祭鸟、天地始肃、禾乃登三候与吃鸭放河灯民俗
- **Rhythm**: breathing
- **Title**: 处暑
- **Core message**: 2026 年 8 月 23 日 10:19 交节（黄经 150° · 仰角 79°），暑气至此而止、禾谷登熟
- **Images (binding)**: elem_chushu.png
- **Content**: 节气标识：秋卷第 2 节（中气） · 2026-08-23 10:19 (UTC+8) · 黄经 150° · 太阳仰角 79°；三候：一候鹰乃祭鸟、二候天地始肃、三候禾乃登；食俗：处暑吃鸭、中元放河灯；手账小事：傍晚慢走仰望初秋高云
- **Composition**: 右图左文反对称跨页（布局型 B）：左侧节气大字、天文徽章、三候与食俗手账，右侧安放 `elem_chushu.png`

#### Slide 20 - 白露 · 凝露品茶

- **Audience move**: 关注昼夜温差拉大的露凝候鸟信号，记下护踝肩颈与品白露茶的起居关照
- **Relationships**: 2026-09-07 22:41（黄经 165° · 节气）串联鸿雁来、玄鸟归、群鸟养羞三候与收清露、饮白露茶习俗
- **Rhythm**: breathing
- **Title**: 白露
- **Core message**: 2026 年 9 月 7 日 22:41 交节（黄经 165°），阴气渐重、露凝而白，白露茶甘醇
- **Images (binding)**: elem_bailu.png
- **Content**: 节气标识：秋卷第 3 节（节气） · 2026-09-07 22:41 (UTC+8) · 黄经 165°；三候：一候鸿雁来、二候玄鸟归、三候群鸟养羞；食俗：收清露、江南饮白露茶；手账小事：护脚踝肩颈泡白露秋茶
- **Composition**: 居中标本对照式（布局型 C）：中央展现 `elem_bailu.png`，左右分置三候纵轴与食俗手账双笺

#### Slide 21 - 秋分 · 桂香平秋

- **Audience move**: 把握黄经 180° 秋季昼夜平分节点，在金桂香气与滚秋汤中安顿身心
- **Relationships**: 2026-09-23 08:05（黄经 180° · 中气 · 仰角 68°）作为秋分枢纽，与春分形成 180° 对称，三候（雷始收声→蛰虫坏户→水始涸）展现收敛之势
- **Rhythm**: dense
- **Title**: 秋分
- **Core message**: 2026 年 9 月 23 日 08:05 交节（黄经 180° · 仰角 68°），平分秋色、桂香秋汤暖人间
- **Images (binding)**: elem_qiufen.png
- **Content**: 节气标识：秋卷第 4 节（中气） · 2026-09-23 08:05 (UTC+8) · 黄经 180° · 太阳仰角 68°；三候：一候雷始收声、二候蛰虫坏户、三候水始涸；食俗：秋祭月、滚「秋汤」；手账小事：闻金桂清香煲鲜甜热汤
- **Composition**: 顶部全景刻度带 + 下方左右双区（布局型 D）：顶部高亮「黄经 180° · 昼夜再均分」秋分刻标，左呈 `elem_qiufen.png`，右为三候横列与食俗手账栏

#### Slide 22 - 寒露 · 登高赏菊

- **Audience move**: 体会深秋露寒菊黄的朗润画意，联动黑芝麻滋润与郊野登高雅兴
- **Relationships**: 2026-10-08 14:29（黄经 195° · 节气）串联鸿雁来宾、雀入大水为蛤、菊有黄华三候与登高品蟹风物
- **Rhythm**: breathing
- **Title**: 寒露
- **Core message**: 2026 年 10 月 8 日 14:29 交节（黄经 195°），露气寒冷将欲凝结，赏菊登高正当时
- **Images (binding)**: elem_hanlu.png
- **Content**: 节气标识：秋卷第 5 节（节气） · 2026-10-08 14:29 (UTC+8) · 黄经 195°；三候：一候鸿雁来宾、二候雀入大水为蛤、三候菊有黄华；食俗：吃黑芝麻、登高赏菊品秋蟹；手账小事：冲黑芝麻糊周末郊野登高
- **Composition**: 左侧竖卷三候轴 + 右侧主画与双笺（布局型 F）：左侧竖排三候细线轴，中间标题与食俗手账，右侧安放 `elem_hanlu.png`

#### Slide 23 - 霜降 · 红柿收秋

- **Audience move**: 以枝头软甜红柿与草木黄落意象温润收束秋卷，为入冬做好温暖铺垫
- **Relationships**: 2026-10-23 17:38（黄经 210° · 中气 · 仰角 56°）作为秋卷收官，三候（豺祭兽→草木黄落→蛰虫咸俯）衔接入冬闭藏
- **Rhythm**: breathing
- **Title**: 霜降
- **Core message**: 2026 年 10 月 23 日 17:38 交节（黄经 210° · 仰角 56°），露结为霜、红柿温补收秋卷
- **Images (binding)**: elem_shuangjiang.png
- **Content**: 节气标识：秋卷第 6 节（中气） · 2026-10-23 17:38 (UTC+8) · 黄经 210° · 太阳仰角 56°；三候：一候豺祭兽、二候草木黄落、三候蛰虫咸俯；食俗：摘红柿、食羊肉温补；手账小事：挑软甜红柿晒秋阳围巾
- **Composition**: 左图右文收官跨页（布局型 A 变体）：左侧展示 `elem_shuangjiang.png` 与秋卷终章印章，右侧三候卡片与红柿温补手账紧致呼应

### Part 5: 冬卷 · 闭藏（立冬至大寒）

#### Slide 24 - 冬卷 · 闭藏（立冬 — 大寒）

- **Audience move**: 切换至远山松烟蓝与腊梅朱砂的静谧冬色，清晰说明传统节气年冬卷涵盖冬至谷底 44° 及 2026 公历小寒/大寒
- **Relationships**: 冬卷六节气（立冬→小雪→大雪→冬至→小寒*→大寒*）黄经 225°→300°，于冬至达全年仰角谷底 44° 后微升至大寒 48°
- **Rhythm**: anchor
- **Title**: 冬 · 闭藏
- **Core message**: 「万物静藏，岁暮盼春」——从立冬 11/7 17:52 至大寒 1/20* 09:45，冬至一阳生、静候春归
- **Content**: 卷首诗句「万物静藏，岁暮盼春」；天文跨度：立冬 11月7日 17:52 — 大寒 1月20日* 09:45，黄经 225°→300°，冬至谷底 44°；六节气索引（立冬 11/7、小雪 11/22、大雪 12/7、冬至 12/22、小寒 1/5*、大寒 1/20*）；标注 * 为 2026 公历年初日期、依立春起大寒收节气年排于冬末
- **Composition**: 松烟蓝冬卷扉页：右上腊梅红印与「冬 · 闭藏」楷体主标，中下横展六节气冬日坐标与冬至 44° 谷底标注，底部附简洁 * 号历法注

#### Slide 25 - 立冬 · 补冬书单

- **Audience move**: 感知水冰地冻的入冬序曲，用一盘热饺与暖灯书单安稳入冬
- **Relationships**: 2026-11-07 17:52（黄经 225° · 节气）串联水始冰、地始冻、雉入大水为蜃三候与立冬补冬习俗
- **Rhythm**: breathing
- **Title**: 立冬
- **Core message**: 2026 年 11 月 7 日 17:52 交节（黄经 225°），万物收藏、补冬启冬日书单
- **Images (binding)**: elem_lidong.png
- **Content**: 节气标识：冬卷第 1 节（节气） · 2026-11-07 17:52 (UTC+8) · 黄经 225°；三候：一候水始冰、二候地始冻、三候雉入大水为蜃；食俗：立冬补冬、北方吃饺子；手账小事：煮热饺调暖灯开冬日书单
- **Composition**: 左图右文经典手账跨页（布局型 A）：左侧展示 `elem_lidong.png`，右侧松烟蓝细线排布三候与食俗手账

#### Slide 26 - 小雪 · 暖室红枣

- **Audience move**: 领会天地闭塞而成冬的静气，借腌菜糍粑与暖处养植照顾冬日身心
- **Relationships**: 2026-11-22 15:23（黄经 240° · 中气 · 仰角 48°）串联虹藏不见、天气上升地气下降、闭塞而成冬三候与小雪饮食风物
- **Rhythm**: breathing
- **Title**: 小雪
- **Core message**: 2026 年 11 月 22 日 15:23 交节（黄经 240° · 仰角 48°），寒未深而雪未大，暖饮护植入寒天
- **Images (binding)**: elem_xiaoxue.png
- **Content**: 节气标识：冬卷第 2 节（中气） · 2026-11-22 15:23 (UTC+8) · 黄经 240° · 太阳仰角 48°；三候：一候虹藏不见、二候天气上升地气下降、三候闭塞而成冬；食俗：小雪腌菜、品糍粑酿小雪酒；手账小事：绿植入向阳暖处温红枣桂圆饮
- **Composition**: 右图左文反对称跨页（布局型 B）：左侧节气大字、天文徽章、三候与食俗手账，右侧展现 `elem_xiaoxue.png`

#### Slide 27 - 大雪 · 腌腊候雪

- **Audience move**: 感受仲冬腊味飘香与静候瑞雪的温暖烟火气
- **Relationships**: 2026-12-07 10:53（黄经 255° · 节气）串联鹖鴠不鸣、虎始交、荔挺出三候与腌肉进补风俗
- **Rhythm**: breathing
- **Title**: 大雪
- **Core message**: 2026 年 12 月 7 日 10:53 交节（黄经 255°），至此而雪盛、挂腊煲汤候瑞雪
- **Images (binding)**: elem_daxue.png
- **Content**: 节气标识：冬卷第 3 节（节气） · 2026-12-07 10:53 (UTC+8) · 黄经 255°；三候：一候鹖鴠不鸣、二候虎始交、三候荔挺出；食俗：大雪腌肉挂腊味、赏雪进补；手账小事：煲白萝卜排骨汤静候瑞雪
- **Composition**: 居中标本对照式（布局型 C）：中央呈现 `elem_daxue.png`，左侧节气大字与三候纵列，右侧腌腊食俗与煲汤手账

#### Slide 28 - 冬至 · 一阳复始

- **Audience move**: 聚焦全年太阳仰角 44° 谷底与「冬至大如年」团圆仪感，见证白昼自次日起渐长
- **Relationships**: 2026-12-22 04:50（黄经 270° · 中气 · 全年仰角谷底 44°）与夏至 89° 遥相呼应，三候（蚯蚓结→麋角解→水泉动）蕴含阴极阳生
- **Rhythm**: dense
- **Title**: 冬至
- **Core message**: 2026 年 12 月 22 日 04:50 交节（黄经 270° · 仰角谷底 44°），冬至大如年、明日起白昼渐长
- **Images (binding)**: elem_dongzhi.png
- **Content**: 节气标识：冬卷第 4 节（中气 · 全年至点） · 2026-12-22 04:50 (UTC+8) · 黄经 270° · 太阳仰角谷底 44°；三候：一候蚯蚓结、二候麋角解、三候水泉动；食俗：冬至大如年、北饺子南汤圆；手账小事：端热饺或汤圆记明日起白昼渐长
- **Composition**: 顶部全景刻度带 + 下方左右双区（布局型 D）：顶部高亮「全年仰角谷底 44° · 一阳复始」朱砂刻标，左呈腊梅汤圆水彩 `elem_dongzhi.png`，右为三候横卡与南北团圆食俗手账

#### Slide 29 - 小寒 · 腊八寻梅

- **Audience move**: 在岁暮极寒中体会四方丰盛食俗与早梅破寒的生机
- **Relationships**: 2026-01-05 16:23*（黄经 285° · 节气）串联雁北乡、鹊始巢、雉雊三候（禽鸟已感阳气）与京、宁、闽、东北四地风俗
- **Rhythm**: dense
- **Title**: 小寒
- **Core message**: 2026 年 1 月 5 日 16:23* 交节（黄经 285°），寒极而禽鸟始感阳气，腊八暖粥寻早梅
- **Images (binding)**: elem_xiaohan.png
- **Content**: 节气标识：冬卷第 5 节（节气） · 2026-01-05 16:23* (UTC+8) · 黄经 285°；三候：一候雁北乡、二候鹊始巢、三候雉雊；食俗：北京腊八粥、南京矮脚黄菜饭、福建晒鱼干、东北冰戏；手账小事：熬腊八粥寻早绽腊梅；注：* 为 2026 公历年初交节时刻
- **Composition**: 左侧竖卷三候轴 + 右侧主画与四地食俗（布局型 F）：左侧竖排三候轴，中间紧凑呈现标题铭牌、四地食俗两两并置与手账小事，右侧安放 `elem_xiaohan.png`

#### Slide 30 - 大寒 · 养水仙待春

- **Audience move**: 走完二十四节气最后一站，在扫尘备年与水仙含苞中回到下一轮立春的起点
- **Relationships**: 2026-01-20 09:45*（黄经 300° · 中气 · 仰角 48°）完成 360° 黄道闭环，三候（鸡乳→征鸟厉疾→水泽腹坚）静待立春再启
- **Rhythm**: breathing
- **Title**: 大寒
- **Core message**: 2026 年 1 月 20 日 09:45* 交节（黄经 300° · 仰角 48°），岁终扫尘备年、静待立春归来
- **Images (binding)**: elem_dahan.png
- **Content**: 节气标识：冬卷第 6 节（中气 · 岁终） · 2026-01-20 09:45* (UTC+8) · 黄经 300° · 太阳仰角 48°；三候：一候鸡乳、二候征鸟厉疾、三候水泽腹坚；食俗：扫尘备年、北方消寒糕、南方老鸡汤；手账小事：整理书桌养含苞水仙待立春；注：* 为 2026 公历年初交节时刻
- **Composition**: 右图左文闭环终章版式（布局型 B 变体）：左侧呈现大寒铭牌、三候、扫尘备年食俗与「待立春」闭环手账，右侧呼吸展示 `elem_dahan.png`

### Part 6: 全年索引与权威出处

#### Slide 31 - 全年索引 · 2026 四季二十四节气速查与权威出处

- **Audience move**: 一页速查全年 24 节气 2026 精确日期，并一键直达 6 条公开权威天文、古籍与非遗数据源
- **Relationships**: 4 季 × 6 节气形成完整 24 节点全景矩阵，下方 6 条权威链接按天文历表、古籍物候与气象非遗归类支撑全册考据可信度
- **Rhythm**: dense
- **Title**: 全年索引 · 2026 四季速查与权威出处
- **Core message**: 一表收纳 2026 全年四季二十四节气，六条权威公开链接支撑天文历表、古籍物候与非遗出处
- **Native-ready**: seasonal-solar-terms-table=yes
- **Hyperlinks**: 紫金山天文台 2026 交节时刻 -> https://finance.sina.com.cn/jjxw/2026-01-05/doc-inhffsfn9506531.shtml; 《香港天文台年曆2026》PDF -> https://www.hko.gov.hk/en/gts/astron2026/files/2026SolarTerms24.pdf; 新华社立春报道 -> https://finance.sina.com.cn/jjxw/2026-02-03/doc-inhkpvfi7233217.shtml; 维基文库《月令七十二候集解》 -> https://zh.wikisource.org/wiki/%E6%9C%88%E4%BB%A4%E4%B8%83%E5%8D%81%E4%BA%8C%E5%80%99%E9%9B%86%E8%A7%A3; 中国气象网二十四节气专题 -> https://www.cma.gov.cn/ztbd/2025zt/24jq/lichun/index.html; UNESCO 人类非遗名录（2016） -> https://www.unesco.org/zh/articles/ershisijieqiruxuanrenleifeiwuzhiwenhuayichandaibiaominglu
- **Content**: 上半区原生可编辑 4 行 × 6 列四季总表（春：立春 2/4、雨水 2/18、惊蛰 3/5、春分 3/20、清明 4/5、谷雨 4/20；夏：立夏 5/5、小满 5/21、芒种 6/5、夏至 6/21、小暑 7/7、大暑 7/23；秋：立秋 8/7、处暑 8/23、白露 9/7、秋分 9/23、寒露 10/8、霜降 10/23；冬：立冬 11/7、小雪 11/22、大雪 12/7、冬至 12/22、小寒 1/5*、大寒 1/20*）；下半区 6 条可点击权威公开链接（两行三列整齐排布）+ 底部口径与「玄鸟」用字注记（* 为 2026 公历年初交节日期，依立春起大寒收节气年排于冬末；《月令七十二候集解》中「玄鸟」指燕子，春分一候「玄鸟至」、白露二候「玄鸟归」沿用古籍正字）
- **Composition**: 上表下链双层收官页：上方原生 4×6 四季速查总表配季色首列与零孤行折行宽列，下方为 3×2 开放式细线权威出处链接栏与紧凑历法/用字底注

## Forbidden

- No AI-generated images — reuse only the 25 pre-staged botanical watercolor PNGs in images/ (user)
- No internal fact IDs such as F075 or any F0xx code anywhere on visible slides (user)
- No awkward cropping of botanical watercolor PNGs — preserve natural proportions with fit=contain (user)
- No stretched empty bordered boxes or top-heavy dead-void cards (user)
