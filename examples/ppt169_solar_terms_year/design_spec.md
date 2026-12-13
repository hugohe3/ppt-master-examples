<!-- ppt-master-schema: design-spec/v1 -->
# 二十四节气·全年手账 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ppt169_solar_terms_year |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 31 |
| Primary Language | zh-CN |
| Target Audience | 关注中国传统岁时文化、自然物候与时令生活美学的普通读者与文化分享听众 |
| Communication Intent | 以 2026 年权威天文交节时刻、《月令七十二候集解》三候与四季习俗为实证主线，系统拆解全年二十四节气：先总览黄道周期与太阳高度节律，再按春、夏、秋、冬四季逐节气呈现可查、可读、可收藏的手账式文化图鉴，最后以四季总表与权威出处收束 |
| Desired Audience Outcome | 读者能够看懂二十四节气作为太阳黄道年轮的天文规律，准确查阅 2026 年全部 24 个节气的交节日期与时刻、三候物候与代表习俗，并获得与时令同频的日常手账参考 |
| Core Message / Ask / Action | 二十四节气不是孤立的日历标签，而是一条随太阳高度角起伏运转的完整自然年轮——顺应四时物候与饮食风俗，把一年过成一本有节律的手账 |
| Delivery Context | 读者自阅与线下/线上文化分享兼顾的混合阅读长卷；需清晰层级、舒适留白、可逐页翻阅查阅，并配完整讲稿与细腻动效 |
| Artifact Afterlife | 长期留存作为 2026 全年节气参考图鉴、可编辑原生 PPTX 模板标杆与文化讲演底稿 |
| Reading Mode | balanced |
| Content Strategy | 严格忠于源资料中的 2026 交节日期与分钟、三候原文、习俗记载、12 中气香港上中天仰角数据及权威出处 URL；在忠实实证基础上以温暖克制的手账语态串联 |
| Design Style | Soft-Rounded Seasonal Botanical Journal（四季水彩手账）：未漂白棉纸底色 + 柔和圆角卡片 + 楷体诗意大题与雅黑清晰正文 + 四季专属水彩植物物候插画 |
| AI Image Acquisition Path | api |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-13 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | Left/Right 56px, Top/Bottom 44px |
| Content Area | 1168 × 632 (x: 56–1224, y: 44–676) |

## III. Visual Theme

### Theme Style

- **Mode**: instructional
- **Visual style**: custom
- **Visual Style References**: soft-rounded
- **Visual Style Behavior**: 柔和圆角四季水彩植物手账美学——以未漂白棉纸 `#FAF7F0` 为全卷底纸，搭配圆角卡片（`rx="16"` / `rx="20"`）、药丸时间徽章、轻量暖灰细线与克制的柔和浮层；每季 6 页节气手账在共享清晰手账网格与页眉/页脚秩序的同时，交替变化插画方位、色块底衬与版式节奏，避免机械复制；全部 24 个节气大题使用原生楷体矢量文字确保清晰锐利与 100% 可编辑。
- **Theme**: 以「四季年轮徽章 + 季节色彩过渡 + 一节一画水彩标本」贯穿全卷的跨页视觉母题：封面与总览用年轮徽章呼应天文闭环，四个季节分隔页的季节圆章通过 Morph 平滑延续至各季首节气（立春、立夏、立秋、立冬）。
- **Tone**: 温润、雅致、沉静、博物手账感，既有天文与古籍的实证严谨，又具四季流转的日常诗意。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF7F0 | 全卷未漂白棉纸主底色 |
| Secondary background | #F2ECE0 | 暖亚麻次级底块与温和分区衬底 |
| Surface | #FFFFFF | 纯净手账内容卡片底面 |
| Primary | #2F6B5E | 全卷主色与春季青瓷嫩绿主轴 |
| Accent | #A85527 | 暖柿红重点强调色与秋季主轴 |
| Secondary accent | #344E6B | 远山青蓝结构色与冬季主轴 |
| Body text | #222624 | 炭墨主正文与大标题字色（棉纸底对比度 >14:1） |
| Secondary text | #5C645E | 温润石青灰副标题、元数据与注脚字色（对比度 >5.5:1） |
| Divider | #DDD5C7 | 羊皮纸分隔细线与卡片轻描边 |
| Spring primary | #2F6B5E | 春季青瓷主色（P03–P09） |
| Spring wash | #E6F2EE | 春季柔和底晕与徽章浅底 |
| Spring accent | #D98245 | 春季杏桃点缀色 |
| Summer primary | #1D6A6E | 夏季荷绿湖蓝主色（P10–P16） |
| Summer wash | #E4F1F2 | 夏季清凉湖水浅底 |
| Summer accent | #C95B48 | 夏季石榴红点缀色 |
| Autumn primary | #A85527 | 秋季柿红金赭主色（P17–P23） |
| Autumn wash | #F6ECE4 | 秋季暖秋米浅底 |
| Autumn accent | #C68B2C | 秋季银杏金点缀色 |
| Winter primary | #344E6B | 冬季远山松烟蓝主色（P24–P30） |
| Winter wash | #E8EEF5 | 冬季雾雪浅蓝底 |
| Winter accent | #B8423A | 冬季腊梅朱砂点缀色 |

### AI Image Strategy

- **Image Rendering**: watercolor
- **Visual**: 细腻东方博物水彩手绘插画——轻盈水彩晕染与柔和湿画边缘，自然颜料聚散与细微冷压水彩纸肌理，无粗重黑线框、无厚重阴影、无文字，独立悬置于原生透明背景之上，便于自由融入棉纸手账版面。
- **Mood**: 沉静、雅致、草木有灵，宛如二十四节气植物标本图谱与古典岁时水彩手账画册。

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 书法韵味中文楷体 + 衬线数字 | KaiTi | Cambria | serif |
| Display | 诗意大字号节气名与章节大字 | KaiTi | Cambria | serif |
| Body | 现代清晰中文无衬线 + 人文西文 | Microsoft YaHei | Segoe UI | sans-serif |

- **Title stack**: KaiTi, Cambria
- **Display stack**: KaiTi, Cambria
- **Body stack**: Microsoft YaHei, Segoe UI
- **Role rationale**: Display 与 Title 共享 `KaiTi, Cambria`，确保封面主标题、四季大字、24 个节气名保持一致的书法手账风骨；Body、三候、时刻与索引数据使用 `Microsoft YaHei, Segoe UI` 保持极佳屏幕阅读清晰度与对齐数字。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Cover title | 68 |
| Term title | 56 |
| Chapter title | 54 |
| Title | 42 |
| Subtitle | 28 |
| Lead | 24 |
| Body | 20 |
| Annotation | 16 |
| Footnote | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 阅读视线从左上季节/序号锚点与大号节气主标题起笔，经由交节时刻徽章与水彩物候主视觉落定情感基调，再自然流向「三候物候 → 传统习俗 → 今日小事」三层手账笔记区。
- **Composition tendency**: 在全卷统一棉纸底与圆角手账语言下，每季 6 页按 6 种互补构图节奏排布（Morph 承接左图右文 → 右侧 specimens 竖卡 → 顶带+非对称阶梯 → 二分二至居中呼吸展开 → 左竖书签+右双层网格 → 对角画廊收束），避免连续页面结构雷同。
- **Cross-page continuity**: 顶部轻质季节标识与序号进度脉络、右下角极简页码注脚、圆角半径家族与四季配色平稳接续；5 组焦点 Morph 徽章（01→02 年轮徽章，03→04、10→11、17→18、24→25 四季圆章）在跨页切换时形成视觉牵引。
- **Spacing posture**: 随 `page_rhythm` 动态变化——`anchor` 封面/分隔页与 `breathing` 二分二至页留出大面积棉纸呼吸感，`dense` 常规节气与总览页保持规整内边距与清晰信息密度。
- **Spacing anchors**: page margin 56px, block gap 20px, column gutter 24px, corner radius 18px, body leading 30px

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/calendar-event | 2026 公历交节日期标签 |
| tabler-outline/clock | 精确到分钟的北京时间交节时刻 |
| tabler-outline/compass | 黄经度数、天文定位与全年方向 |
| tabler-outline/sun-high | 太阳上中天仰角、日照与夏至标记 |
| tabler-outline/leaf | 草木生长、三候物候与春季气息 |
| tabler-outline/flower | 花信物候（迎春、桃花、牡丹、菊花、梅花） |
| tabler-outline/seedling | 萌动、农事耕作与播种时节 |
| tabler-outline/droplet | 雨水、白露、寒露、降水与湿润物候 |
| tabler-outline/wind | 东风、凉风与季风气候转换 |
| tabler-outline/flame | 盛夏暑热、三伏与温润气息 |
| tabler-outline/snowflake | 霜降、小雪、大雪、严寒冬令 |
| tabler-outline/tools-kitchen-2 | 节气食俗、时令佳肴与民间风味 |
| tabler-outline/cup | 节气茶饮（谷雨茶、白露茶、消寒热饮） |
| tabler-outline/sparkles | 今日小事、手账生活仪式感提示 |
| tabler-outline/book-2 | 《月令七十二候集解》古籍物候出处 |
| tabler-outline/external-link | 权威来源页超链接外链提示 |
| tabler-outline/chart-line | 太阳高度角折线图标识 |
| tabler-outline/table | 四季 24 节气总表索引标识 |
| tabler-outline/award | UNESCO 人类非物质文化遗产标识 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | chart | line_chart | 绘制《香港天文台年曆2026》实证的 12 个中气日太阳上中天仰角全年变化曲线，呈现一年光热起伏的量化主轴 |
| P31 | table | record_table | 汇总四季 24 节气起止日期、核心交节时段与代表物候/习俗脉络的结构化总索引表 |

## VIII. Image Resource List

> 注：四张 2×3 季节水彩母表（`sheet_spring.png`、`sheet_summer.png`、`sheet_autumn.png`、`sheet_winter.png`）已在 Step 5 经 `gemini-nano-banana-3` 原生透明通道生成并切分为下方 24 张独立透明切片，完整生成记录留存于 `images/image_prompts.json` 与 `images/image_prompts.md`，未切母表文件已清理以保持成包轻盈。

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| orn_ring.png | 680x680 | 1.00:1 | 封面与总览页核心四季年轮水彩花环主视觉 | Illustration | 封面居右大尺度漂浮展示，总览页通过 Morph 缩移为右上轻盈徽章，四周保持棉纸呼吸留白 | no-crop | ai | Generated | Delicate Chinese botanical watercolor circular wreath representing four seasons in continuous cycle on native transparent background | none | local |
| elem_lichun.png | 415x540 | 0.77:1 | 立春水彩主视觉：迎春花与嫩柳芽 | Illustration | 悬置在左侧青瓷浅晕圆章之上，承接春季分隔页 Morph 节奏 | no-crop | slice | Generated | Derived from sheet_spring.png; treatment=slice; cell=(1,1) | none | local |
| elem_yushui.png | 455x540 | 0.84:1 | 雨水水彩主视觉：柳芽春雨露珠 | Illustration | 置入右侧竖向圆角浅底手账标本框内，与左侧三候形成平衡 | no-crop | slice | Generated | Derived from sheet_spring.png; treatment=slice; cell=(1,2) | none | local |
| elem_jingzhe.png | 523x540 | 0.97:1 | 惊蛰水彩主视觉：桃花枝与初醒蝶虫 | Illustration | 自由漂浮于中左轻圆底晕上，无框融入棉纸留白 | no-crop | slice | Generated | Derived from sheet_spring.png; treatment=slice; cell=(1,3) | none | local |
| elem_chunfen.png | 540x467 | 1.16:1 | 春分水彩主视觉：春燕与彩蛋 | Illustration | 居中大圆章呼吸构图的核心标本，左右均衡分列三候与习俗 | no-crop | slice | Generated | Derived from sheet_spring.png; treatment=slice; cell=(2,1) | none | local |
| elem_qingming.png | 540x351 | 1.54:1 | 清明水彩主视觉：青团与柳枝 | Illustration | 置于左侧竖向青瓷书签带下半区，呼应右侧双层卡片 | no-crop | slice | Generated | Derived from sheet_spring.png; treatment=slice; cell=(2,2) | none | local |
| elem_guyu.png | 540x538 | 1.00:1 | 谷雨水彩主视觉：牡丹与春茶嫩芽 | Illustration | 置入右侧画廊开放留白区，为春季收束注入饱满生机 | no-crop | slice | Generated | Derived from sheet_spring.png; treatment=slice; cell=(2,3) | none | local |
| elem_lixia.png | 540x425 | 1.27:1 | 立夏水彩主视觉：樱桃与青梅 | Illustration | 悬置在左侧荷绿浅晕圆章之上，承接夏季分隔页 Morph 节奏 | no-crop | slice | Generated | Derived from sheet_summer.png; treatment=slice; cell=(1,1) | none | local |
| elem_xiaoman.png | 409x540 | 0.76:1 | 小满水彩主视觉：饱满麦穗与苦菜花 | Illustration | 置入右侧竖向圆角浅底手账标本框内 | no-crop | slice | Generated | Derived from sheet_summer.png; treatment=slice; cell=(1,2) | none | local |
| elem_mangzhong.png | 540x532 | 1.02:1 | 芒种水彩主视觉：麦镰麦穗与螳螂 | Illustration | 自由漂浮于中左湖蓝轻晕之上 | no-crop | slice | Generated | Derived from sheet_summer.png; treatment=slice; cell=(1,3) | none | local |
| elem_xiazhi.png | 500x540 | 0.93:1 | 夏至水彩主视觉：荷花与翠绿荷叶 | Illustration | 居中大圆章呼吸构图的核心标本，左右均衡分列三候与习俗 | no-crop | slice | Generated | Derived from sheet_summer.png; treatment=slice; cell=(2,1) | none | local |
| elem_xiaoshu.png | 493x540 | 0.91:1 | 小暑水彩主视觉：蒲扇与青莲蓬 | Illustration | 置于左侧竖向湖绿书签带下半区 | no-crop | slice | Generated | Derived from sheet_summer.png; treatment=slice; cell=(2,2) | none | local |
| elem_dashu.png | 540x475 | 1.14:1 | 大暑水彩主视觉：清凉西瓜与流萤 | Illustration | 置入右侧画廊开放留白区，收束盛夏篇章 | no-crop | slice | Generated | Derived from sheet_summer.png; treatment=slice; cell=(2,3) | none | local |
| elem_liqiu.png | 540x513 | 1.05:1 | 立秋水彩主视觉：梧桐一叶知秋 | Illustration | 悬置在左侧暖秋浅晕圆章之上，承接秋季分隔页 Morph 节奏 | no-crop | slice | Generated | Derived from sheet_autumn.png; treatment=slice; cell=(1,1) | none | local |
| elem_chushu.png | 495x540 | 0.92:1 | 处暑水彩主视觉：金黄稻穗与苍鹰 | Illustration | 置入右侧竖向圆角暖米手账标本框内 | no-crop | slice | Generated | Derived from sheet_autumn.png; treatment=slice; cell=(1,2) | none | local |
| elem_bailu.png | 490x540 | 0.91:1 | 白露水彩主视觉：蒹葭草叶与晨露 | Illustration | 自由漂浮于中左暖秋浅晕之上 | no-crop | slice | Generated | Derived from sheet_autumn.png; treatment=slice; cell=(1,3) | none | local |
| elem_qiufen.png | 528x504 | 1.05:1 | 秋分水彩主视觉：桂花清茶与秋月 | Illustration | 居中大圆章呼吸构图的核心标本，左右均衡分列三候与习俗 | no-crop | slice | Generated | Derived from sheet_autumn.png; treatment=slice; cell=(2,1) | none | local |
| elem_hanlu.png | 532x540 | 0.99:1 | 寒露水彩主视觉：秋菊与红枫叶 | Illustration | 置于左侧竖向柿红书签带下半区 | no-crop | slice | Generated | Derived from sheet_autumn.png; treatment=slice; cell=(2,2) | none | local |
| elem_shuangjiang.png | 540x483 | 1.12:1 | 霜降水彩主视觉：枝头红柿与霜枫 | Illustration | 置入右侧画廊开放留白区，收束深秋篇章 | no-crop | slice | Generated | Derived from sheet_autumn.png; treatment=slice; cell=(2,3) | none | local |
| elem_lidong.png | 535x540 | 0.99:1 | 立冬水彩主视觉：热腾饺子与落杏 | Illustration | 悬置在左侧雾蓝浅晕圆章之上，承接冬季分隔页 Morph 节奏 | no-crop | slice | Generated | Derived from sheet_winter.png; treatment=slice; cell=(1,1) | none | local |
| elem_xiaoxue.png | 518x540 | 0.96:1 | 小雪水彩主视觉：初雪飘落与腌菜陶坛 | Illustration | 置入右侧竖向圆角雾蓝手账标本框内 | no-crop | slice | Generated | Derived from sheet_winter.png; treatment=slice; cell=(1,2) | none | local |
| elem_daxue.png | 540x496 | 1.09:1 | 大雪水彩主视觉：落雪青松与雪檐 | Illustration | 自由漂浮于中左松烟蓝浅晕之上 | no-crop | slice | Generated | Derived from sheet_winter.png; treatment=slice; cell=(1,3) | none | local |
| elem_dongzhi.png | 522x540 | 0.97:1 | 冬至水彩主视觉：寒梅枝与暖碗汤圆 | Illustration | 居中大圆章呼吸构图的核心标本，左右均衡分列三候与习俗 | no-crop | slice | Generated | Derived from sheet_winter.png; treatment=slice; cell=(2,1) | none | local |
| elem_xiaohan.png | 530x540 | 0.98:1 | 小寒水彩主视觉：金黄腊梅与冰凌 | Illustration | 置于左侧竖向远山蓝书签带下半区 | no-crop | slice | Generated | Derived from sheet_winter.png; treatment=slice; cell=(2,2) | none | local |
| elem_dahan.png | 474x540 | 0.88:1 | 大寒水彩主视觉：凌波水仙与年味红灯 | Illustration | 置入右侧画廊开放留白区，以待春新意收尾全年二十四节气 | no-crop | slice | Generated | Derived from sheet_winter.png; treatment=slice; cell=(2,3) | none | local |

## IX. Content Outline

### Part 1: 全年序幕与天文总览

#### Slide 01 - 封面 · 二十四节气全年手账

- **Audience move**: 从把节气视为零散日历词条 → 建立“2026 四季流转博物手账”的整体仪式感与阅读期待
- **Relationships**: 封面主标题、2026 年度标识、UNESCO 非遗背书与四季年轮主视觉共同构成总领意象（membership）
- **Cover impact**: 绑定钩子——「二十四节气 · 全年手账 | 2026 岁时物候图鉴」，以四季花环年轮水彩标本作为视觉中心，传达「一年是一个圆」的核心隐喻
- **Composition**: 左文右图不对称手账封面——左侧开阔棉纸区排布楷体大标题、副题与四季色点徽章，右侧大幅漂浮四季年轮水彩花环（内含原生年轮字标）
- **Title**: 二十四节气 · 全年手账
- **Core message**: 循太阳黄道二十四度，记 2026 四时物候、传统习俗与人间烟火
- **Content**:
  - 主标：二十四节气 · 全年手账
  - 副标：2026 岁时交节时刻 · 《月令七十二候》物候 · 时令风俗图鉴
  - 四季脉络胶囊：春·生发（立春–谷雨） / 夏·繁茂（立夏–大暑） / 秋·收敛（立秋–霜降） / 冬·闭藏（立冬–大寒）
  - 底部背书：2016 年 11 月 30 日列入联合国教科文组织人类非物质文化遗产代表作名录 · 紫金山天文台 & 香港天文台 2026 交节数据
- **Images**: `orn_ring.png`（右侧主视觉年轮花环）
- **Motion suggestion**: 年轮徽章组（`year_ring_emblem`）作为 Morph 起点，平滑缩移至 P02 右上角参考徽章
- **Fact IDs**: F074, F075

#### Slide 02 - 全年总览 · 一年是一个环

- **Audience move**: 理解二十四节气为什么每隔约 15 天精准轮转，并从实证曲线看懂太阳高度起伏如何驱动四季
- **Relationships**: 12 个中气太阳仰角数据序列（order）与春/夏/秋/冬四象限节气分布（membership）形成因果对应
- **Composition**: 左宽右窄两栏总览——左侧核心区展示校准原生折线图（12 个中气日太阳上中天仰角曲线），右上承接 P01 Morph 缩移的年轮小徽章，右侧纵向排布四季卡片摘要与 2026 节气年顺序说明
- **Title**: 一年是一个环 · 2026 太阳高度与四季脉络
- **Core message**: 二十四节气均分太阳黄道 360°（每 15° 一节，12 节气与 12 中气相间），太阳仰角从冬至 44° 升至夏至 89°，构成四季冷暖的量化主轴
- **Content**:
  - 折线图数据（《香港天文台年曆2026》12 中气日太阳上中天仰角，按节气年立春起大寒收排列）：雨水 56° → 春分 68° → 谷雨 79° → 小满 88° → 夏至 89° → 大暑 88° → 处暑 79° → 秋分 68° → 霜降 56° → 小雪 48° → 冬至 44° → 大寒 48°
  - 四季六节摘要：春（2/4–4/20 青瓷生发）· 夏（5/5–7/23 荷绿繁茂）· 秋（8/7–10/23 柿红丰收）· 冬（11/7–1/20 青蓝静藏）
  - 2026 编排口径注记：公历 2026 年小寒（1月5日）与大寒（1月20日）落在立春（2月4日）之前；本手账依传统“立春起、大寒收”节气年顺序编排，日期仍标注 2026 实际公历日期
- **Visualization**: `sun-elevation-curve`（`chart/line_chart`，12 中气太阳上中天仰角实证折线图，含夏至 89° 峰顶与冬至 44° 谷底标注）
- **Native-ready**: sun-elevation-curve=yes
- **Images**: `orn_ring.png`（右上年轮徽章 Morph 落点）
- **Motion suggestion**: `year_ring_emblem` 承接 P01 Morph；右侧四季摘要依次轻柔入场
- **Fact IDs**: F001, F010, F022, F023, F024, F075

### Part 2: 春 · 生发之季（立春至谷雨）

#### Slide 03 - 春 · 四季分隔页

- **Audience move**: 切换至春季青瓷温润视觉语境，总览春季六节的时间跨度与气候意象
- **Relationships**: 春季主轴与立春、雨水、惊蛰、春分、清明、谷雨六个时间节点呈包含与先后关系（membership, order）
- **Composition**: 大留白青瓷浅晕章节分隔页——左侧大号楷体「春」字与春令诗意导语，右侧青瓷圆章（Morph 起点）与 6 枚春季圆角节气时间胶囊横向/弧形排布
- **Title**: 春 · 草木蔓发，春山可望
- **Core message**: 2026.02.04 立春启岁至 04.20 谷雨收春，太阳黄经自 315° 跨越 0° 春分至 30°，阳气渐升、万物萌动
- **Content**:
  - 季节标识：第一卷 · 春季六节（青瓷色系 #2F6B5E）
  - 六节一览：01 立春 2/4 · 02 雨水 2/18 · 03 惊蛰 3/5 · 04 春分 3/20 · 05 清明 4/5 · 06 谷雨 4/20
  - 季节导语：东风解冻启开岁首，桃始华、玄鸟至、桐花开，在春雨与新茶间记录草木复苏的六段节拍
- **Motion suggestion**: 春季青瓷圆章（`spring_medallion`）作为 Morph 起点，平滑延续至 P04 立春左侧水彩插画衬底圆章
- **Fact IDs**: F001, F002, F003, F004, F005, F006

#### Slide 04 - 立春（第 1 节气）

- **Audience move**: 掌握 2026 立春精确交节时刻、三候解冻脉络与咬春打春风俗
- **Relationships**: 交节时刻锚定岁首，三候按解冻→虫振→鱼陟递进（order），并列对应习俗与手账小事（membership）
- **Composition**: 节奏 A（Morph 承接左图右文）——左区承接 P03 Morph 青瓷圆章并悬置立春水彩插画，右区顶部大号楷体标题+时间胶囊，中段三候竖向卡片条，底部习俗与今日小事双栏
- **Title**: 立春
- **Core message**: 2026 年 2 月 4 日 04:02 交节（黄经 315°），东风破冰、岁首启新
- **Content**:
  - 交节时刻：2026 年 2 月 4 日 04:02（北京时间 · 黄经 315° · 节气）
  - 三候物候：一候东风解冻 · 二候蛰虫始振 · 三候鱼陟负冰
  - 传统习俗：咬春——吃春饼、赠春盘、品尝春菜；古代官方礼仪有鞭土牛（打春），劝农祈丰
  - 今日小事：卷一张薄春饼夹鲜嫩时蔬，在手账扉页写下新一年的第一个心愿
- **Images**: `elem_lichun.png`（迎春花与嫩柳芽）
- **Motion suggestion**: `spring_medallion` 承接 P03 Morph；立春插画与三候条依次淡入
- **Fact IDs**: F001, F025, F026, F050

#### Slide 05 - 雨水（第 2 节气）

- **Audience move**: 了解雨水时节降水增多、草木萌动与川西回娘家温情习俗
- **Relationships**: 交节时刻、三候水土复苏序列（order）与民间亲情风俗对照（membership）
- **Composition**: 节奏 B（左文右竖卡标本）——左侧为楷体标题、时间胶囊、三候横向三联药丸与底部习俗/今日小事宽卡，右侧为通高圆角青瓷浅底标本框托举雨水插画
- **Title**: 雨水
- **Core message**: 2026 年 2 月 18 日 23:52 交节（黄经 330°），好雨知时、草木萌动
- **Content**:
  - 交节时刻：2026 年 2 月 18 日 23:52（北京时间 · 黄经 330° · 中气 · 香港太阳仰角 56°）
  - 三候物候：一候獭祭鱼 · 二候候雁北 · 三候草木萌动
  - 传统习俗：“雨水节，回娘家”——川西一带出嫁女儿带礼物回娘家拜望父母，感念养育之恩
  - 今日小事：留心一场不期而至的春雨，给家人打一通问候电话，添一件防春寒薄衫
- **Images**: `elem_yushui.png`（柳芽春雨露珠）
- **Fact IDs**: F002, F027, F051, F075

#### Slide 06 - 惊蛰（第 3 节气）

- **Audience move**: 读懂惊蛰春雷初动、百虫苏醒的物候转折与吃梨谐音寓意
- **Relationships**: 三候按桃华→仓庚鸣→鹰化鸠层层展开春意（order），与吃梨民俗形成自然—生活映照（link）
- **Composition**: 节奏 C（顶带徽章+中左自由浮图+右阶梯三候+底宽习俗条）——顶部通栏标题与时间/黄经带，中左无框水彩插画配偏心浅圆晕，中右三张错落阶梯式三候卡片，底部习俗与今日小事横带
- **Title**: 惊蛰
- **Core message**: 2026 年 3 月 5 日 21:59 交节（黄经 345°），春雷惊百虫、桃花始灼灼
- **Content**:
  - 交节时刻：2026 年 3 月 5 日 21:59（北京时间 · 黄经 345° · 节气）
  - 三候物候：一候桃始华 · 二候仓庚鸣 · 三候鹰化为鸠
  - 传统习俗：惊蛰吃梨——生津滋阴清肺，“梨”谐音“离”，取远离害虫与灾病的美好祈愿
  - 今日小事：炖一碗清润冰糖雪梨，傍晚去公园看看初绽的桃花与新吐的嫩芽
- **Images**: `elem_jingzhe.png`（桃花与初醒蝶虫）
- **Fact IDs**: F003, F028, F052

#### Slide 07 - 春分（第 4 节气 · 呼吸页）

- **Audience move**: 在春分昼夜平分的节点停顿片刻，感受阴阳平衡、玄鸟归来与竖蛋踏青的轻盈春意
- **Relationships**: 居中标本为视觉支点，左列三候物候序列（order）与右列交节时刻/民俗体验对称平衡（contrast）
- **Composition**: 节奏 D（二分二至居中呼吸展开）——棉纸大留白中轴对称构图，中央大幅青瓷圆环托举春燕彩蛋插画，左侧纵向三候诗行，右侧时间印章与竖蛋踏青手记
- **Title**: 春分
- **Core message**: 2026 年 3 月 20 日 22:46 交节（黄经 0°），昼夜均分、春色正中
- **Content**:
  - 交节时刻：2026 年 3 月 20 日 22:46（北京时间 · 黄经 0° · 中气 · 香港太阳仰角 68°）
  - 三候物候：一候玄鸟至 · 二候雷乃发声 · 三候始电
  - 传统习俗：“春分到，蛋儿俏”竖蛋游戏；踏青放风筝、采食嫩绿春菜
  - 今日小事：挑一枚新鲜鸡蛋试着在桌面竖起，趁昼夜平分调整早睡早起的春日作息
- **Images**: `elem_chunfen.png`（春燕与彩蛋）
- **Fact IDs**: F004, F029, F053, F075

#### Slide 08 - 清明（第 5 节气）

- **Audience move**: 体会清明兼具缅怀慎终与踏青游春的双重文化意涵及青团柳枝风味
- **Relationships**: 左侧身份书签归属清明主视觉（parent），右侧上层三候递进（order）与下层双面民俗并行（membership）
- **Composition**: 节奏 E（左竖书签+右双层网格）——左侧通高圆角青瓷书签列放置节气大字、交节时刻与清明水彩插画；右侧上排三列并排三候卡片，下排宽幅习俗与今日小事卡片
- **Title**: 清明
- **Core message**: 2026 年 4 月 5 日 02:40 交节（黄经 15°），气清景明、慎终亦游春
- **Content**:
  - 交节时刻：2026 年 4 月 5 日 02:40（北京时间 · 黄经 15° · 节气）
  - 三候物候：一候桐始华 · 二候田鼠化为鴽 · 三候虹始见
  - 传统习俗：扫墓祭祖之外有踏青、荡秋千、蹴鞠、插柳；时令点心食艾草青团、清明花饼
  - 今日小事：尝一枚带着艾草清香的青团，在清朗天光里走一段有柳荫的小路
- **Images**: `elem_qingming.png`（青团与柳枝）
- **Fact IDs**: F005, F030, F054

#### Slide 09 - 谷雨（第 6 节气）

- **Audience move**: 感受暮春雨生百谷的丰润收尾，记住南茶北椿与牡丹花事
- **Relationships**: 左上节气主标与三候横向脉络（order）、左下南北时令食俗对照（contrast）、右侧大尺度水彩插画收束春季
- **Composition**: 节奏 F（对角画廊收束）——左上大号楷体标题、时间章与三候圆角胶囊条，左下厚实白底习俗/手账卡，右侧大片无框棉纸画廊区舒展牡丹与茶芽插画
- **Title**: 谷雨
- **Core message**: 2026 年 4 月 20 日 09:39 交节（黄经 30°），雨生百谷、惜春饮新茶
- **Content**:
  - 交节时刻：2026 年 4 月 20 日 09:39（北京时间 · 黄经 30° · 中气 · 香港太阳仰角 79°）
  - 三候物候：一候萍始生 · 二候鸣鸠拂其羽 · 三候戴胜降于桑
  - 传统习俗：南方喝谷雨茶，北方食香椿（亦称“吃春”）；赏盛放牡丹、乡村“走谷雨”
  - 今日小事：沏一杯清鲜谷雨新茶，趁春末夏初定格今年最盛的一场花事
- **Images**: `elem_guyu.png`（牡丹与春茶嫩芽）
- **Fact IDs**: F006, F031, F055, F075

### Part 3: 夏 · 繁茂之季（立夏至大暑）

#### Slide 10 - 夏 · 四季分隔页

- **Audience move**: 过渡至清凉明朗的荷绿湖蓝夏季视觉，把握夏季六节从初夏生机到盛夏极热的演变
- **Relationships**: 夏季主轴统摄立夏至大暑六个有序节点（membership, order）
- **Composition**: 大留白荷绿湖蓝浅晕章节分隔页——左侧楷体大字「夏」与夏令导语，右侧荷绿圆章（Morph 起点）与 6 枚夏季节气时间胶囊
- **Title**: 夏 · 绿树阴浓，荷风送香
- **Core message**: 2026.05.05 立夏入夏至 07.23 大暑极盛，太阳黄经自 45° 升至 90° 夏至峰顶再行至 120°，万物繁茂生长
- **Content**:
  - 季节标识：第二卷 · 夏季六节（荷绿湖蓝色系 #1D6A6E）
  - 六节一览：07 立夏 5/5 · 08 小满 5/21 · 09 芒种 6/5 · 10 夏至 6/21 · 11 小暑 7/7 · 12 大暑 7/23
  - 季节导语：樱桃红、麦穗满、荷花盛放、流萤点夏，太阳升至一年最高处，大地铺开浓绿与丰盈
- **Motion suggestion**: 夏季荷绿圆章（`summer_medallion`）作为 Morph 起点，平滑延续至 P11 立夏左侧水彩插画衬底圆章
- **Fact IDs**: F007, F008, F009, F010, F011, F012

#### Slide 11 - 立夏（第 7 节气）

- **Audience move**: 了解立夏告别春天、万物并秀的物候以及称人与斗蛋童趣民俗
- **Relationships**: 交节时刻、三候草虫生长序列（order）与民间祈福习俗并列呈现（membership）
- **Composition**: 节奏 A（Morph 承接左图右文）——左区承接 P10 Morph 荷绿圆章悬置樱桃青梅插画，右区标题+时刻+三候竖条+习俗/今日小事
- **Title**: 立夏
- **Core message**: 2026 年 5 月 5 日 19:49 交节（黄经 45°），蛙鸣初起、天地始盛
- **Content**:
  - 交节时刻：2026 年 5 月 5 日 19:49（北京时间 · 黄经 45° · 节气）
  - 三候物候：一候蝼蝈鸣 · 二候蚯蚓出 · 三候王瓜生
  - 传统习俗：立夏称人祈愿健康长寿、不疰夏；孩童胸前挂立夏蛋、与伙伴兴致勃勃“斗蛋”
  - 今日小事：洗一小碗当季鲜红樱桃，收起厚外套换上轻盈透气的初夏衣衫
- **Images**: `elem_lixia.png`（樱桃与青梅）
- **Motion suggestion**: `summer_medallion` 承接 P10 Morph；立夏插画与三候条依次入场
- **Fact IDs**: F007, F032, F056

#### Slide 12 - 小满（第 8 节气）

- **Audience move**: 领会“小满未满”的东方智慧，以及江南动三车、麦粒渐饱的农忙节拍
- **Relationships**: 三候作物成熟序列（order）与江南农事习俗（link）共同诠释“将满未满”
- **Composition**: 节奏 B（左文右竖卡标本）——左侧大题、时刻、三候横向药丸与底部习俗宽卡，右侧通高湖蓝浅底标本框悬置麦穗苦菜插画
- **Title**: 小满
- **Core message**: 2026 年 5 月 21 日 08:37 交节（黄经 60°），麦粒初盈、小得盈满
- **Content**:
  - 交节时刻：2026 年 5 月 21 日 08:37（北京时间 · 黄经 60° · 中气 · 香港太阳仰角 88°）
  - 三候物候：一候苦菜秀 · 二候靡草死 · 三候麦秋至
  - 传统习俗：江南“小满动三车”（水车灌溉、榨油车榨菜籽、缫丝车缫新丝）；采食清新苦菜清热
  - 今日小事：给日程留出二分余白，享受“将满未满、尚有生长余地”的舒展心境
- **Images**: `elem_xiaoman.png`（饱满麦穗与苦菜花）
- **Fact IDs**: F008, F033, F057, F075

#### Slide 13 - 芒种（第 9 节气）

- **Audience move**: 感受仲夏抢收抢种的明快节奏与饯花神、煮青梅的风雅食俗
- **Relationships**: 交节时刻与三候鸟虫鸣寂交替（order）、农忙收种与雅俗并行（membership）
- **Composition**: 节奏 C（顶带徽章+中左自由浮图+右阶梯三候+底宽习俗条）
- **Title**: 芒种
- **Core message**: 2026 年 6 月 5 日 23:48 交节（黄经 75°），有芒之谷可稼种，忙收亦忙播
- **Content**:
  - 交节时刻：2026 年 6 月 5 日 23:48（北京时间 · 黄经 75° · 节气）
  - 三候物候：一候螳螂生 · 二候鵙始鸣 · 三候反舌无声
  - 传统习俗：祭花神、饯送百花神归位，盼来年再会；南方梅雨季有“煮梅”去涩品酸甜的雅俗
  - 今日小事：泡一壶冰镇青梅饮，整理上半年的阶段收获并播下新的计划种子
- **Images**: `elem_mangzhong.png`（麦镰麦穗与螳螂）
- **Fact IDs**: F009, F034, F058

#### Slide 14 - 夏至（第 10 节气 · 呼吸页）

- **Audience move**: 在全年日照最长、太阳仰角达峰顶（香港 89°）的盛夏节点感受静谧荷风
- **Relationships**: 居中荷花标本统领画面，左侧三候物候序列（order）与右侧天文极值/吃面赠扇习俗呼应（contrast）
- **Composition**: 节奏 D（二分二至居中呼吸展开）——开阔棉纸中轴对称，中央荷绿圆章托举盛放荷花插画，左右舒展分列三候与夏至食俗
- **Title**: 夏至
- **Core message**: 2026 年 6 月 21 日 16:25 交节（黄经 90°），日北至、影最短，蝉鸣荷风盛
- **Content**:
  - 交节时刻：2026 年 6 月 21 日 16:25（北京时间 · 黄经 90° · 中气 · 香港太阳仰角全年峰值 89°）
  - 三候物候：一候鹿角解 · 二候蜩始鸣 · 三候半夏生
  - 传统习俗：北方“冬至饺子夏至面”，新麦登场吃凉面尝鲜；古时女子互赠折扇脂粉以避暑气
  - 今日小事：吃一碗爽滑过水凉面，傍晚七点半看一场拉得很长很温柔的夏至日落
- **Images**: `elem_xiazhi.png`（荷花与翠绿荷叶）
- **Fact IDs**: F010, F035, F059, F075

#### Slide 15 - 小暑（第 11 节气）

- **Audience move**: 感知盛夏热风渐盛、入伏将至的物候变化及食新尝米习俗
- **Relationships**: 左侧竖向湖绿书签承托插画（parent），右侧上排三候升温序列（order）与下排食新习俗（membership）
- **Composition**: 节奏 E（左竖书签+右双层网格）
- **Title**: 小暑
- **Core message**: 2026 年 7 月 7 日 09:57 交节（黄经 105°），温风携暑至，新米飘清香
- **Content**:
  - 交节时刻：2026 年 7 月 7 日 09:57（北京时间 · 黄经 105° · 节气）
  - 三候物候：一候温风至 · 二候蟋蟀居壁 · 三候鹰始击
  - 传统习俗：“食新”尝新收稻米、祭五谷大神祈福；北方入伏则流行“头伏饺子”开胃补力
  - 今日小事：午间小憩二十分钟养心神，剥几颗清甜鲜莲子拌一盏冰凉绿豆汤
- **Images**: `elem_xiaoshu.png`（蒲扇与青莲蓬）
- **Fact IDs**: F011, F036, F060

#### Slide 16 - 大暑（第 12 节气）

- **Audience move**: 体会全年最热时节里“腐草为萤、大雨时行”的野趣与南北消暑食味
- **Relationships**: 左上标题与三候（order）、左下广东仙草与陕西安康酸菜面南北对照（contrast）、右侧大尺度西瓜流萤画廊
- **Composition**: 节奏 F（对角画廊收束）
- **Title**: 大暑
- **Core message**: 2026 年 7 月 23 日 03:13 交节（黄经 120°），溽暑极盛、雷雨洗清夜
- **Content**:
  - 交节时刻：2026 年 7 月 23 日 03:13（北京时间 · 黄经 120° · 中气 · 香港太阳仰角 88°）
  - 三候物候：一候腐草为萤 · 二候土润溽暑 · 三候大雨时行
  - 传统习俗：广东食清凉仙草冻消暑降火；陕西安康以酸菜面配油泼辣子醒脾开胃
  - 今日小事：切一块冰镇沙瓤西瓜，在夏夜阵雨过后推开窗听蛙声与风声
- **Images**: `elem_dashu.png`（清凉西瓜与流萤）
- **Fact IDs**: F012, F037, F061, F075

### Part 4: 秋 · 收敛之季（立秋至霜降）

#### Slide 17 - 秋 · 四季分隔页

- **Audience move**: 切换至柿红金赭的温厚秋色视觉，鸟瞰从初秋凉风到深秋霜柿的六段丰收节拍
- **Relationships**: 秋季主轴统摄立秋至霜降六个有序节点（membership, order）
- **Composition**: 大留白暖秋米浅晕章节分隔页——左侧楷体大字「秋」与秋令导语，右侧柿红圆章（Morph 起点）与 6 枚秋季节气时间胶囊
- **Title**: 秋 · 清风入怀，稻熟柿红
- **Core message**: 2026.08.07 立秋报秋至 10.23 霜降暮秋，太阳黄经自 135° 经 180° 秋分移至 210°，暑退凉生、万物成实
- **Content**:
  - 季节标识：第三卷 · 秋季六节（柿红金赭色系 #A85527）
  - 六节一览：13 立秋 8/7 · 14 处暑 8/23 · 15 白露 9/7 · 16 秋分 9/23 · 17 寒露 10/8 · 18 霜降 10/23
  - 季节导语：梧桐一叶落而天下知秋，稻浪泛金、白露凝珠、桂香满城、柿红枝头，一年迎来最丰盈的收获
- **Motion suggestion**: 秋季柿红圆章（`autumn_medallion`）作为 Morph 起点，平滑延续至 P18 立秋左侧水彩插画衬底圆章
- **Fact IDs**: F013, F014, F015, F016, F017, F018

#### Slide 18 - 立秋（第 13 节气）

- **Audience move**: 把握立秋暑热未尽但凉风初起的微妙转折与贴秋膘、啃秋习俗
- **Relationships**: 交节时刻、三候早秋征兆序列（order）与双项食俗并列（membership）
- **Composition**: 节奏 A（Morph 承接左图右文）——左区承接 P17 Morph 柿红圆章悬置梧桐一叶插画，右区标题+时刻+三候竖条+习俗/今日小事
- **Title**: 立秋
- **Core message**: 2026 年 8 月 7 日 19:43 交节（黄经 135°），一叶梧桐落，凉风初度秋
- **Content**:
  - 交节时刻：2026 年 8 月 7 日 19:43（北京时间 · 黄经 135° · 节气）
  - 三候物候：一候凉风至 · 二候白露降 · 三候寒蝉鸣
  - 传统习俗：贴秋膘——吃炖肉、烤肉补回苦夏损耗；啃秋——啃食西瓜香瓜，寓意“咬住秋天”
  - 今日小事：挑一枚落下的梧桐叶夹进书页，晚餐为自己加一道温润可口的肉菜或香瓜
- **Images**: `elem_liqiu.png`（梧桐一叶知秋）
- **Motion suggestion**: `autumn_medallion` 承接 P17 Morph；立秋插画与三候条依次淡入
- **Fact IDs**: F013, F038, F062

#### Slide 19 - 处暑（第 14 节气）

- **Audience move**: 理解“处暑”意为出暑，秋高气爽、禾谷登熟，伴吃鸭与放河灯民俗
- **Relationships**: 三候收成肃清序列（order）与暑退食俗对照（membership）
- **Composition**: 节奏 B（左文右竖卡标本）——左侧大题、时刻、三候横向药丸与底部习俗宽卡，右侧通高暖秋浅底标本框托举稻穗苍鹰插画
- **Title**: 处暑
- **Core message**: 2026 年 8 月 23 日 10:19 交节（黄经 150°），暑气至此止，天高禾乃登
- **Content**:
  - 交节时刻：2026 年 8 月 23 日 10:19（北京时间 · 黄经 150° · 中气 · 香港太阳仰角 79°）
  - 三候物候：一候鹰乃祭鸟 · 二候天地始肃 · 三候禾乃登
  - 传统习俗：处暑吃鸭子滋阴益血、润燥除余暑；逢中元前后庆赞中元、临水放河灯寄思念
  - 今日小事：趁着晚风不再黏热，出门散步仰望初秋格外高远澄澈的流云
- **Images**: `elem_chushu.png`（金黄稻穗与苍鹰）
- **Fact IDs**: F014, F039, F063, F075

#### Slide 20 - 白露（第 15 节气）

- **Audience move**: 感受昼夜温差拉大、草木凝露与鸿雁南飞的清朗诗意，记住白露茶俗
- **Relationships**: 三候候鸟迁徙序列（order）与采露饮茶风雅习惯（link）
- **Composition**: 节奏 C（顶带徽章+中左自由浮图+右阶梯三候+底宽习俗条）
- **Title**: 白露
- **Core message**: 2026 年 9 月 7 日 22:41 交节（黄经 165°），蒹葭凝清露，鸿雁向南行
- **Content**:
  - 交节时刻：2026 年 9 月 7 日 22:41（北京时间 · 黄经 165° · 节气）
  - 三候物候：一候鸿雁来 · 二候玄鸟归 · 三候群鸟养羞
  - 传统习俗：清晨收草木清露；江南盛行饮甘醇白露茶——民谚道“春茶苦，夏茶涩，要喝茶，秋白露”
  - 今日小事：早晚记得护好脚踝与肩颈，午后慢泡一壶甘润温热的白露秋茶
- **Images**: `elem_bailu.png`（蒹葭草叶与晨露）
- **Fact IDs**: F015, F040, F064

#### Slide 21 - 秋分（第 16 节气 · 呼吸页）

- **Audience move**: 在秋分昼夜再一次平分之际，感受雷收水涸的静雅秋韵与祭月滚秋汤温情
- **Relationships**: 居中桂花秋月标本为视觉圆心，左侧三候静敛序列（order）与右侧平分天文/祭月风俗对称呼应（contrast）
- **Composition**: 节奏 D（二分二至居中呼吸展开）——棉纸留白中轴构图，中央暖金秋圆章托举桂花清茶秋月插画，左右平衡排布三候与秋分习俗
- **Title**: 秋分
- **Core message**: 2026 年 9 月 23 日 08:05 交节（黄经 180°），平分九十秋，桂子月中落
- **Content**:
  - 交节时刻：2026 年 9 月 23 日 08:05（北京时间 · 黄经 180° · 中气 · 香港太阳仰角 68°）
  - 三候物候：一候雷始收声 · 二候蛰虫坏户 · 三候水始涸
  - 传统习俗：古有秋分祭月、送秋牛图、放风筝；岭南采嫩绿秋菜与鲜鱼片同滚“秋汤”祈家宅平安
  - 今日小事：循着街角桂花香慢走一段路，煲一锅清鲜热汤慰劳忙碌的秋日
- **Images**: `elem_qiufen.png`（桂花清茶与秋月）
- **Fact IDs**: F016, F041, F065, F075

#### Slide 22 - 寒露（第 17 节气）

- **Audience move**: 感知露气渐寒将欲凝结、菊有黄华的深秋景致以及登高赏菊吃蟹食芝麻风俗
- **Relationships**: 左侧竖向柿红书签承载插画（parent），右侧上排三候深秋物候（order）与下排重阳风物（membership）
- **Composition**: 节奏 E（左竖书签+右双层网格）
- **Title**: 寒露
- **Core message**: 2026 年 10 月 8 日 14:29 交节（黄经 195°），露冷菊始黄，登高望晴空
- **Content**:
  - 交节时刻：2026 年 10 月 8 日 14:29（北京时间 · 黄经 195° · 节气）
  - 三候物候：一候鸿雁来宾 · 二候雀入大水为蛤 · 三候菊有黄华
  - 传统习俗：“寒露吃芝麻”养阴防秋燥；时近重阳节，登高望远、赏秋菊、品肥美秋蟹
  - 今日小事：冲一杯醇香黑芝麻糊，找一个晴朗周末去郊外登高赏秋色
- **Images**: `elem_hanlu.png`（秋菊与红枫叶）
- **Fact IDs**: F017, F042, F066

#### Slide 23 - 霜降（第 18 节气）

- **Audience move**: 感受暮秋霜降叶落、枝头红柿挂霜的浓烈美感，完成秋季收尾并迎接初冬
- **Relationships**: 左上主标与三候冬备序列（order）、左下柿子与羊肉双食俗（membership）、右侧大尺度红柿霜枫画廊收束秋卷
- **Composition**: 节奏 F（对角画廊收束）
- **Title**: 霜降
- **Core message**: 2026 年 10 月 23 日 17:38 交节（黄经 210°），气肃露成霜，柿红映暮秋
- **Content**:
  - 交节时刻：2026 年 10 月 23 日 17:38（北京时间 · 黄经 210° · 中气 · 香港太阳仰角 56°）
  - 三候物候：一候豺祭兽 · 二候草木黄落 · 三候蛰虫咸俯
  - 传统习俗：“霜降摘柿子，立冬打软枣”，食甜柿御寒润肺；民间亦称“霜降羊肉赛金丹”，温补迎冬
  - 今日小事：挑两颗霜打过的软甜红柿，把衣橱里的羊绒围巾与暖大衣晒一晒秋阳
- **Images**: `elem_shuangjiang.png`（枝头红柿与霜枫）
- **Fact IDs**: F018, F043, F067, F075

### Part 5: 冬 · 闭藏之季（立冬至大寒）

#### Slide 24 - 冬 · 四季分隔页

- **Audience move**: 切换至远山青蓝与松烟朱砂的静谧冬色，总览冬季六节从立冬初冰到冬至阳生、大寒迎年的完整闭环
- **Relationships**: 冬季主轴统摄立冬至大寒六个有序节点（membership, order），兼注 2026 小寒大寒公历前置说明
- **Composition**: 大留白雾雪浅蓝章节分隔页——左侧楷体大字「冬」与冬令导语，右侧松烟蓝圆章（Morph 起点）与 6 枚冬季节气时间胶囊
- **Title**: 冬 · 万物静藏，岁暮盼春
- **Core message**: 2026.11.07 立冬入冬至 12.22 冬至极寒转阳，再接 2026.01.05 小寒与 01.20 大寒岁末收官，积蓄待春之力
- **Content**:
  - 季节标识：第四卷 · 冬季六节（远山松烟蓝色系 #344E6B）
  - 六节一览：19 立冬 11/7 · 20 小雪 11/22 · 21 大雪 12/7 · 22 冬至 12/22 · 23 小寒 1/5* · 24 大寒 1/20*（*为 2026 年公历一月实际日期）
  - 季节导语：水始冰、地始冻、梅花凌寒独开，一碗热饺子与一盏腊八粥里，藏着中国人围炉待春的温暖哲学
- **Motion suggestion**: 冬季松烟蓝圆章（`winter_medallion`）作为 Morph 起点，平滑延续至 P25 立冬左侧水彩插画衬底圆章
- **Fact IDs**: F019, F020, F021, F022, F023, F024

#### Slide 25 - 立冬（第 19 节气）

- **Audience move**: 把握立冬水冰地冻的入冬信号与“补冬”“端饺子碗”的温暖仪式
- **Relationships**: 交节时刻、三候封冻序列（order）与补冬食俗呼应（membership）
- **Composition**: 节奏 A（Morph 承接左图右文）——左区承接 P24 Morph 松烟蓝圆章悬置热饺子与银杏插画，右区标题+时刻+三候竖条+习俗/今日小事
- **Title**: 立冬
- **Core message**: 2026 年 11 月 7 日 17:52 交节（黄经 225°），水始冰、冬已立，围炉补岁寒
- **Content**:
  - 交节时刻：2026 年 11 月 7 日 17:52（北京时间 · 黄经 225° · 节气）
  - 三候物候：一候水始冰 · 二候地始冻 · 三候雉入大水为蜃
  - 传统习俗：“立冬补冬，补嘴空”；北方盛行吃饺子——民谚云“立冬不端饺子碗，冻掉耳朵没人管”
  - 今日小事：煮一盘热气腾腾的饺子，把案头灯光调成暖黄色，安心开启冬日阅读清单
- **Images**: `elem_lidong.png`（热腾饺子与落杏）
- **Motion suggestion**: `winter_medallion` 承接 P24 Morph；立冬插画与三候条依次淡入
- **Fact IDs**: F019, F044, F068

#### Slide 26 - 小雪（第 20 节气）

- **Audience move**: 读懂小雪虹藏闭塞的天地气象与“小雪腌菜”、晒鱼干酿新酒的冬藏生活
- **Relationships**: 三候闭藏递进（order）与家常腌藏风俗（membership）
- **Composition**: 节奏 B（左文右竖卡标本）——左侧大题、时刻、三候横向药丸与底部习俗宽卡，右侧通高雾蓝浅底标本框托举初雪陶坛插画
- **Title**: 小雪
- **Core message**: 2026 年 11 月 22 日 15:23 交节（黄经 240°），虹藏不见、天地闭塞而成冬
- **Content**:
  - 交节时刻：2026 年 11 月 22 日 15:23（北京时间 · 黄经 240° · 中气 · 香港太阳仰角 48°）
  - 三候物候：一候虹藏不见 · 二候天气上升地气下降 · 三候闭塞而成冬
  - 传统习俗：“小雪腌菜”——腌咸菜、品手工糍粑、晒鱼干、吃农家刨汤、酿小雪酒
  - 今日小事：给窗台绿植挪进向阳暖处，傍晚温一小杯热饮听风声掠过窗棂
- **Images**: `elem_xiaoxue.png`（初雪飘落与腌菜陶坛）
- **Fact IDs**: F020, F045, F069, F075

#### Slide 27 - 大雪（第 21 节气）

- **Audience move**: 感受仲冬寒意加深、雪落青松的沉静景致与“大雪腌肉”的岁暮烟火
- **Relationships**: 三候沉寂与萌芽暗伏（order）和腌肉进补民俗并列（membership）
- **Composition**: 节奏 C（顶带徽章+中左自由浮图+右阶梯三候+底宽习俗条）
- **Title**: 大雪
- **Core message**: 2026 年 12 月 7 日 10:53 交节（黄经 255°），寒鸟噤声、松柏映霜雪
- **Content**:
  - 交节时刻：2026 年 12 月 7 日 10:53（北京时间 · 黄经 255° · 节气）
  - 三候物候：一候鹖鴠不鸣 · 二候虎始交 · 三候荔挺出
  - 传统习俗：“小雪腌菜，大雪腌肉”——家家腌腊风干备年味；赏雪景、打雪仗、温补御寒
  - 今日小事：煲一锅暖身萝卜排骨汤，在清冷冬夜里早些钻进温暖被窝
- **Images**: `elem_daxue.png`（落雪青松与雪檐）
- **Fact IDs**: F021, F046, F070

#### Slide 28 - 冬至（第 22 节气 · 呼吸页）

- **Audience move**: 在全年昼最短、太阳仰角最低（香港 44°）却“一阳生”的转折点感受团圆暖意
- **Relationships**: 居中梅花汤圆标本为视觉圆心，左侧三候阳气初萌（order）与右侧南北饺子汤圆民俗对照（contrast）
- **Composition**: 节奏 D（二分二至居中呼吸展开）——棉纸大留白中轴对称，中央远山蓝圆章托举红梅汤圆插画，左侧三候诗行，右侧天文谷底与南北团圆习俗
- **Title**: 冬至
- **Core message**: 2026 年 12 月 22 日 04:50 交节（黄经 270°），日短之极、水泉暗动一阳生
- **Content**:
  - 交节时刻：2026 年 12 月 22 日 04:50（北京时间 · 黄经 270° · 中气 · 香港太阳仰角全年谷底 44°）
  - 三候物候：一候蚯蚓结 · 二候麋角解 · 三候水泉动
  - 传统习俗：北方吃饺子——“冬至不端饺子碗，冻掉耳朵没人管”；南方吃软糯汤圆取团圆美意
  - 今日小事：无论在北吃饺子还是在南煮汤圆，记得庆祝“白昼自明日起一天长过一天”
- **Images**: `elem_dongzhi.png`（寒梅枝与暖碗汤圆）
- **Fact IDs**: F022, F047, F071, F075

#### Slide 29 - 小寒（第 23 节气）

- **Audience move**: 了解“小寒胜大寒”的隆冬物候（雁北乡、鹊始巢）以及南北腊八粥、菜饭与冰戏风物
- **Relationships**: 左侧竖向远山蓝书签托举腊梅冰凌（parent），右侧上排三候微暖暗兆（order）与下排大江南北习俗（contrast）
- **Composition**: 节奏 E（左竖书签+右双层网格）
- **Title**: 小寒
- **Core message**: 2026 年 1 月 5 日 16:23 交节（黄经 285°），寒极雁北向，鹊巢待春风
- **Content**:
  - 交节时刻：2026 年 1 月 5 日 16:23（2026 公历一月实际日期 · 黄经 285° · 节气）
  - 三候物候：一候雁北乡 · 二候鹊始巢 · 三候雉雊
  - 传统习俗：福建沿海趁晴冷晒鱼干；北京熬腊八粥、南京炊香喷喷菜饭、东北冰上嬉戏
  - 今日小事：慢火熬一锅软糯腊八杂粮粥，留意枝头暗香浮动的早绽腊梅
- **Images**: `elem_xiaohan.png`（金黄腊梅与冰凌）
- **Fact IDs**: F023, F048, F072

#### Slide 30 - 大寒（第 24 节气）

- **Audience move**: 走完二十四节气最后一站，在扫尘备年、水仙盛放与待春新意中感受岁末轮回圆满
- **Relationships**: 左上大寒主标与三候极寒序列（order）、左下扫尘与南北食俗（contrast）、右侧水仙红灯开放画廊收束全年二十四节气
- **Composition**: 节奏 F（对角画廊收束）
- **Title**: 大寒
- **Core message**: 2026 年 1 月 20 日 09:45 交节（黄经 300°），水泽腹坚寒至极，扫尘备年又逢春
- **Content**:
  - 交节时刻：2026 年 1 月 20 日 09:45（2026 公历一月实际日期 · 黄经 300° · 中气 · 香港太阳仰角 48°）
  - 三候物候：一候鸡乳 · 二候征鸟厉疾 · 三候水泽腹坚
  - 传统习俗：扎帚扫屋、洗涤杂物迎新春；北方吃暖胃消寒糕，南方慢火煨滋补老鸡汤
  - 今日小事：整理书桌、清扫旧物，养一盆含苞待放的水仙，静候下一轮立春东风归来
- **Images**: `elem_dahan.png`（凌波水仙与年味红灯）
- **Fact IDs**: F024, F049, F073, F075

### Part 6: 全年总索引与权威出处

#### Slide 31 - 全年索引与权威出处

- **Audience move**: 获得一张可一眼速查的四季 24 节气总表，并能点击直达全部 5 处权威一手信源
- **Relationships**: 上方四季总表汇总全年四卷核心数据（membership），下方 5 条带真实超链接的权威信源形成完整溯源闭环（link）
- **Closing impact**: 绑定收束——以四季 24 节气原生总表 + 5 处权威一手出处超链接完成全卷可查、可溯、可留存的手账闭环
- **Composition**: 上表下源清晰收束页——上方为 1 张原生语义四季索引总表（春夏秋冬 4 行 × 6 列汇总每季起止日期、黄经跨度、代表交节、核心物候与代表食俗），下方为两栏圆角权威出处卡（含 5 条真实可点击 `<a>` 超链接）及 2026 历法口径注记
- **Title**: 全年索引与权威出处
- **Core message**: 全部 24 节气 2026 交节时刻、七十二候原文、民俗记载与太阳高度数据均严格源自权威公开天文与文化机构
- **Content**:
  - 四季原生总表（行：春·生发 / 夏·繁茂 / 秋·收敛 / 冬·闭藏；列：季节与主色 / 节气名录 / 2026 公历跨度 / 黄经区间 / 关键天文极值 / 代表食俗脉络）
  - 权威出处与直达超链接：
    1. 中国科学院紫金山天文台 2026 二十四节气精确交节时刻（荔枝新闻报道）
    2. 《香港天文台年曆2026》二十四节气与 12 中气太阳上中天仰角（PDF）
    3. 新华社《星空有约丨立春日期为啥“变来变去”？》立春独立佐证
    4. 维基文库《月令七十二候集解》三候古籍全文（通行简体“玄鸟”口径已注明）
    5. 中国气象网《二十四节气专题》与 UNESCO 人类非物质文化遗产代表作名录（2016.11.30）
- **Visualization**: `seasonal-index-table`（`table/record_table`，四季 24 节气全景总索引表）
- **Native-ready**: seasonal-index-table=yes
- **Hyperlinks**:
  - 紫金山天文台 2026 交节时刻报道 → `https://finance.sina.com.cn/jjxw/2026-01-05/doc-inhffsfn9506531.shtml`
  - 香港天文台年曆 2026（24 Solar Terms PDF） → `https://www.hko.gov.hk/en/gts/astron2026/files/2026SolarTerms24.pdf`
  - 新华社立春报道 → `https://finance.sina.com.cn/jjxw/2026-02-03/doc-inhkpvfi7233217.shtml`
  - 维基文库《月令七十二候集解》 → `https://zh.wikisource.org/wiki/%E6%9C%88%E4%BB%A4%E4%B8%83%E5%8D%81%E4%BA%8C%E5%80%99%E9%9B%86%E8%A7%A3`
  - 中国气象网二十四节气专题 → `https://www.cma.gov.cn/ztbd/2025zt/24jq/lichun/index.html`
  - UNESCO 人类非遗名录 → `https://www.unesco.org/zh/articles/ershisijieqiruxuanrenleifeiwuzhiwenhuayichandaibiaominglu`
- **Fact IDs**: F001–F075

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`（先汇总写入 `notes/total.md`，Step 7.1 拆分为 31 个同名 `.md`）
- **Content**: 严格紧扣每页最终 SVG 中的真实 2026 交节时刻、三候物候、习俗风味与今日小事，补充自然衔接与古籍语境解读，不虚构任何源外数据
- **Total duration**: 约 25–30 分钟（单页约 45–60 秒，封面与总览约 70 秒，四季分隔页约 35 秒）
- **Notes style**: 温润、娓娓道来、富有人文诗意与清晰解说节奏的中文手账播讲口吻
- **Presentation purpose**: 系统拆解 2026 全年二十四节气的天文节律、七十二候物候与民间时令风俗，带领听众把一年过成一本与自然同频的手账
