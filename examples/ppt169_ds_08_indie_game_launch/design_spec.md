<!-- ppt-master-schema: design-spec/v1 -->
# ds5_08_indie_game_launch - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ds5_08_indie_game_launch_ppt169_20261218 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | 独立游戏发行商、早期游戏投资人与社区核心玩家；关注可验证的愿望单与试玩数据、长尾潜力、团队交付力与清晰交易结构 |
| Communication Intent | 先以 24 万愿望单、96% 好评与 3.8 小时平均试玩证明需求已被验证，再用三环玩法、转化漏斗、玩家热词、对标坐标、精干预算与平台结构逐层举证，最后以 300 万元发行合作/项目制融资诉求与 16 万套回本安全垫推动进入下一步洽谈（persuade → decide） |
| Desired Audience Outcome | 能复述“24 万愿望单 → 16 万套回本 → 60 万套首年目标”的核心逻辑，认可 300 万元诉求与项目安全垫，并愿意就全球发行宣发合作或轻量项目制分成融资进入下一轮沟通 |
| Core Message / Ask / Action | 12 人团队以 85% 完成度的《星港纪事》验证了高留存像素建造冒险需求；现在投入 300 万元完成欧美日主播投放与主机实体铺货，2026 Q3 全球发售即可把 24 万愿望单转为 60 万套首年销量，且仅 16 万套即可回本 |
| Delivery Context | 约 20–25 分钟有主讲的全球发售路演（发行商、早期投资人与核心玩家），会后作为独立阅读的发行策略材料（hybrid，主讲为主、会后查阅） |
| Artifact Afterlife | 发行合作与融资洽谈依据、项目评审与后续跟进材料 |
| Reading Mode | balanced |
| Content Strategy | balanced：忠实保留原始简报全部事实、数字、口径与阶段关系，按“结论 → 需求验证 → 玩家证据 → 对标与商业模型 → 路线与诉求”重组；仅做可由源数据直接复核的加总、占比与倍数测算并标注口径，不引入外部事实或数字 |
| Design Style | 选定方向二「星港拼贴报」：新粗野主义报纸栅格 × 独立刊物/riso 撞色拼贴；高饱和朱红、钴蓝、荧光黄印在暖新闻纸上，粗黑描边、硬朗 0 模糊偏移色块、半调网点与像素阶梯；另两套候选方向（「霓虹档案室」「暖纸漂流手帐」）及委托确认记录见 validation/delegated_confirmation.md |
| AI Image Acquisition Path | auto（优先宿主原生图像生成工具） |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — 用户明确要求“默认配齐完整演讲稿” |
| Custom Animations | enabled — 用户明确要求“克制的页面过渡与原生元素动画” |
| Narration Audio | disabled — 用户未要求，默认关闭 |
| Created Date | 2026-12-18 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 左右 56，上 40，下 44 |
| Content Area | x 56–1224，y 40–676（1168 × 636；页脚基线 y≈694） |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: narrative, pyramid, showcase
- **Mode Behavior**: 封面与收官用 showcase 的大字号、强主视觉先声夺人；每个正文页以一句可争论的判断句作标题，再用证据图和数据（pyramid）展开；全篇沿“已验证的需求 → 玩家为何停不下来 → 赛道坐标与安全垫 → 300 万如何把星港推上全球货架”的叙事弧推进（narrative），页间用一句承接句完成起承转合。
- **Visual Style**: custom
- **Visual Style References**: brutalist, zine
- **Visual Style Behavior**: 以 brutalist 的粗黑框线、非对称分栏、报头巨字、满幅字号跳变与裸露栅格建立新粗野主义骨架；以 zine 的剪贴色块、错位套印、半调网点、旋转贴纸、条码式期号与粉彩纸纹制造独立刊物拼贴感。全篇使用暖新闻纸底、近黑墨色与朱红/钴蓝/荧光黄三色高饱和专色，四角半径 0，以 4–6 px 粗黑描边和 0 模糊硬边色块偏移阴影制造张力；大数字与英文报头用 Impact/SimHei 压阵，正文用微软雅黑，数字与眉题用 Consolas 打字机气质；不使用柔和渐变、模糊软阴影或圆角卡片阵列。
- **Theme**: 「星港拼贴报」— 一份在独立游戏展现场散发的 riso 路演特刊：暖新闻纸承载硬数据，墨黑整幅撕开节奏，朱红负责热度与交易诉求，钴蓝负责产品、验证与平台证据，荧光黄负责高光数字与贴纸；像素游戏画面被像邮票/海报一样贴在粗黑框与错位色块上。
- **Tone**: 直接、有冲劲、像独立工作室创始人的现场路演；用大数字、短句和可核验的账本说话，不端着。

### AI Image Strategy

- **Image Rendering**: custom
- **Image Rendering References**: pixel-art, screen-print
- **Image Rendering Behavior**: 以 16-bit 像素冒险游戏的严格像素栅格与无抗锯齿硬边为主体，所有形体由清晰色块像素构成；叠加丝网印刷式的 3–5 色平涂专色、天空与云雾中可见的半调网点、1–2 像素轻微套印错位和约 15% 纸纹颗粒。整体平涂无渐变、无写实光影，像一帧被独立刊物印刷重排的像素游戏海报；画面不出现任何可读文字、数字、标志或水印。
- **Visual**: 暖新闻纸、近黑墨、朱红、钴蓝、荧光黄五色限定的像素场景：复古改装飞艇、漂浮星港、灯塔茶馆工坊与空中农场、住民剪影与层叠云海；像素块边缘清楚，天空用网点过渡，色版略有错位。
- **Mood**: 像 90 年代 16-bit 冒险游戏卡带封面被独立杂志用 riso 印刷机重新套印——怀旧、滚烫、带手工印刷的粗粝与“飞船即将靠港”的期待感。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F2E9D8 | 暖新闻纸底，正文页整幅背景 |
| Secondary background | #E6DAC3 | 次级纸面分区、表头侧栏与低对比底块 |
| Surface | #FFF8EA | 图表与表格净底、白纸贴片 |
| Primary | #111111 | 墨黑：标题、粗描边、结构栅格、深色页背景基调 |
| Accent | #FF4B2B | 朱红：核心数字、热度、发售节点与交易诉求 |
| Secondary accent | #2147FF | 钴蓝：产品验证、平台结构与正向证据第二系列 |
| Highlight | #FFD84D | 荧光黄：高光数字、贴纸底、重点行标记（只配墨黑字） |
| Body text | #15120E | 正文与主文字 |
| Secondary text | #5E5548 | 注释、旁注、图注 |
| Divider | #111111 | 粗黑框线、分栏线与表格主边框 |
| Dark background | #111111 | 封面墨场、热词云页与诉求页深色整幅背景 |
| Dark panel | #1C1A17 | 深色页内面板与图表底 |
| On-dark text | #F7EFDD | 深色底上的标题与正文 |
| On-dark secondary | #C7BBA5 | 深色底上的注释与次要文字 |
| Vermilion tint | #FFD9CF | 朱红浅底：风险/诉求侧栏与弱化底块 |
| Cobalt tint | #D7DEFF | 钴蓝浅底：数据侧栏与弱化底块 |
| Yellow tint | #FFF0B8 | 荧光黄浅底：高亮行与安全垫标记 |
| Muted ink | #8B816F | 弱化刻度、网格线与非核心标注 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 海报黑体，粗重、压缩、对抗感强 | SimHei | Impact | sans-serif |
| Body | 屏幕高可读无衬线，平实清晰 | Microsoft YaHei | Microsoft YaHei | sans-serif |
| Data | 打字机/等宽数据标注，数字齐整 | Microsoft YaHei | Consolas | monospace |
| Display | 英文报头、巨型数字与贴纸字，压缩重黑 | SimHei | Impact | sans-serif |

- **Title stack**: `Impact, SimHei, sans-serif`
- **Body stack**: `Microsoft YaHei, sans-serif`
- **Data stack**: `Consolas, Microsoft YaHei, monospace`
- **Display stack**: `Impact, SimHei, sans-serif`
- **Hero stack**: `Impact, SimHei, sans-serif`
- **Stat stack**: `Impact, SimHei, sans-serif`
- **Role rationale**: `Title` / `Display` / `Hero` / `Stat` 以 `Impact` 排英文报头、拉丁数字与百分号，以 `SimHei` 排中文标题与巨型汉字；`Body` 统一用 `Microsoft YaHei` 保证高密度中文阅读与跨平台可移植；`Data` 以 `Consolas` 排数字、英文标签与期号，中文回落到 `Microsoft YaHei`，形成打字机注记对比。全篇仅使用 Impact / SimHei / Microsoft YaHei / Consolas 四个字体家族。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 24 |
| Title (页标题) | 44 |
| Subtitle (副题/导语) | 28 |
| Lead (导语/核心判断) | 24 |
| Subhead (栏目标题) | 20 |
| Metric (指标数字) | 32 |
| Index (环号/步骤号) | 36 |
| Annotation (注释/贴纸/标签) | 18 |
| Data (表格/图表/数据标签) | 16 |
| Eyebrow (眉题/期号) | 13 |
| Footnote (脚注/页码) | 12 |
| Cover title (封面主标题) | 88 |
| Closing title (收官页主标题) | 64 |
| Hero numeral (主视觉巨数字) | 104 |
| Stat (次级指标数字) | 48 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 顶部报头带（英文刊名/眉题 + 期号 + 粗黑通栏线）→ 海报级判断句标题 → 高亮数据或主图形（图表/表格/循环/词云/时间轴）→ 侧栏硬核解读 → 底部来源/口径脚注与 `NN / 12` 页码；所有页面先把最大视觉重量压在一个主角上，再以粗黑线与错位色块组织次级信息。
- **Composition tendency**: 相邻页交替使用非对称 55/45 分栏、整幅墨黑反转、横向表格脊柱、阶梯时间轴与大字报式数字场；所有内容装进裸露的粗黑栅格而不是统一圆角卡片；封面与收官用粗黑框像素画贴片配错位色块，中段用墨黑词云页和巨型 300 万诉求页形成两次节奏爆破。
- **Cross-page continuity**: 每页固定左上英文刊名 `STARPORT CHRONICLES / FIELD NOTES` 与右上 `ISSUE 01 · 2026` 报头带；正文页沿用暖新闻纸底、4 px 粗黑通栏分隔线与右下页码贴纸；重点数据始终用朱红/荧光黄底块，验证与平台数据用钴蓝，星港纪事自身永远以朱红+荧光黄标记；硬边偏移阴影统一为 8 px 墨黑或专色位移、0 模糊。
- **Spacing posture**: 随 page rhythm 变化：数据页紧凑、分栏明确，但保留至少 20 px 块间距与 24 px 栏沟；封面、热词云、诉求与收官大开大合，让大字与整幅色场呼吸。
- **Spacing anchors**: page margin 56 px；block gap 20 px；column gutter 24 px；corner radius 0 px；body leading 32 px；粗框 4 px；细线 2 px；硬边偏移阴影 8 px。

## VI. Icon Usage Specification

- **Primary bundled library**: chunk-filled
- **Brand-logo library**: simple-icons（仅用于 Steam / Steam Deck / Nintendo Switch / PlayStation 5 / Xbox 真实平台标识）

| Icon Path | Suitable Scenarios |
| --- | --- |
| chunk-filled/compass | 未知星域探索、探索环 |
| chunk-filled/ship | 飞艇、改装、航线 |
| chunk-filled/hammer | 星港模块建造、工坊 |
| chunk-filled/heart | 住民羁绊、情感叙事、玩家好评 |
| chunk-filled/users | 40+ 住民、社区、团队 |
| chunk-filled/mailbox | 漂流信件、支线任务 |
| chunk-filled/coin | 定价、预算、回本、收入 |
| chunk-filled/chart-bar | 市场数据、销量结构 |
| chunk-filled/chart-line | 增长、转化、首年目标 |
| chunk-filled/funnel | 愿望单转化漏斗 |
| chunk-filled/target-arrow | 对标定位、交易诉求 |
| chunk-filled/rocket | 全球发售、路线图发射节点 |
| chunk-filled/calendar | 季度路线图与时间窗 |
| chunk-filled/globe | 全球发行、区域分布 |
| chunk-filled/flag | 里程碑、发售节点 |
| chunk-filled/ticket | 买断制定价、平台首发标签 |
| chunk-filled/music | 原声配乐、黑胶周边 |
| chunk-filled/book-open | 8 语种本地化、文本润色 |
| chunk-filled/language | 多语种本地化与翻译口碑 |
| chunk-filled/fire | 社区热度、玩家热词 |
| chunk-filled/sparkles | 像素光影、品质感、创意工坊 |
| chunk-filled/shield-check | 核心保障、低风险安全垫 |
| chunk-filled/checkmark | 完成项、已过审或已达成证据 |
| chunk-filled/truck | 主机实体版铺货与交付 |
| chunk-filled/wrench | 飞艇改装、MOD 工具、QA 适配 |
| chunk-filled/star | 好评率、标杆口碑 |
| chunk-filled/trophy | 对标神作、标杆案例 |
| chunk-filled/lightbulb | 创意工坊、自定义建筑与角色 |
| simple-icons/steam | Steam PC 平台标签与占比 |
| simple-icons/steamdeck | Steam Deck 掌机/绿标认证 |
| simple-icons/nintendoswitch | Nintendo Switch 平台标签与首发 |
| simple-icons/playstation5 | PlayStation 5 平台标签与移植 |
| simple-icons/xbox | Xbox / XGP 授权合作标签 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 04 | chart | chart/funnel_chart | 发售前 90 天愿望单与试玩转化漏斗：全网曝光 3,000,000 → 商店页 480,000 → 愿望单 240,000 → Demo 96,000 四阶实测收敛；首月预计付费 132,000 套作为漏斗外结果块呈现 |
| Slide 05 | chart | chart/scatter_chart | 四款对标独立神作 + 星港纪事：国区定价（X）× 首年销量（Y）定位散点，点旁标注首年销量与好评率，星港目标点高亮 |
| Slide 06 | table | table/comparison_matrix | 四款标杆与星港纪事的定价、发售首年销量、好评率与核心长尾秘诀对照矩阵 |
| Slide 08 | table | table/metric_table | 720 万元研发与发行预算表：科目、金额（万元）、占比、核心用途与里程碑控制，含合计行 |
| Slide 09 | chart | chart/donut_chart | 首年 60 万套销量平台结构环形图（Steam 62% / Switch 24% / PS5 9% / Xbox·XGP 5%）；同页横向柱图呈现区域结构（北美 34% / 大中华 26% / 欧洲 22% / 日韩 14% / 其他 4%） |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cover_starport_hero.jpg | 1817×2272 | 4:5 | P01 封面右侧全高像素主视觉 | Illustration | #P1-02 side image with content field + #M3-01 restrained frame | no-crop | ai | Generated | 16-bit 像素冒险游戏主视觉：一艘带补丁气球、木质船身与黄铜管线的可改装旧式像素飞艇，从左下驶向悬浮星港；星港由木质平台、红白灯塔、茶馆、工坊与温室/空中农场组成，浮岛间有绳索栈桥，甲板上有 2–3 个微小像素住民剪影；背景层叠云海、深钴蓝夜空、朱红落日地平线与暖黄灯光，天空带可见半调网点；限暖新闻纸、近黑、朱红、钴蓝、荧光黄五色，严格像素栅格、无抗锯齿、无渐变、轻微套印错位和纸纹；4:5 竖构图，飞艇与灯塔为双焦点，四周留足安全边，无任何文字、数字、标志或水印 | none | hero_page |
| closing_fleet_horizon.jpg | 2496×1664 | 3:2 | P12 收官页发射远航主视觉 | Illustration | #P1-02 side image with content field + #M3-01 restrained frame | no-crop | ai | Generated | 与封面同一像素游戏世界的续章：像素飞艇小队从已点亮的漂浮星港启航，向画面右侧发光的未知群岛与朝阳飞去；前景是码头、塔楼与送行住民像素剪影，中景为三艘大小错落的飞艇，远景云海与星岛剪影；钴蓝夜空过渡到荧光黄/朱红日出，半调网点与轻微色版错位、纸纹颗粒；同一限定五色、严格像素栅格、无抗锯齿、无渐变；3:2 横构图，右侧留出向前的明亮动势，无任何文字、数字、标志或水印 | none | local |

## IX. Content Outline

### Part 1: 定调 · 已被验证的机会

#### Slide 01 - 封面：星港纪事 STARPORT CHRONICLES

- **Audience move**: 带着陌生与审视进入 → 第一眼被高饱和拼贴报与像素星港抓住，并记住“24 万愿望单、96% 好评、60 万套首年目标、300 万诉求”
- **Relationships**: none（封面；数字作为并列锚点而非关系图）
- **Cover impact**: 左 58% 暖新闻纸大字报：`STARPORT CHRONICLES / FIELD NOTES` 报头、眉题 `INDIE GAME GLOBAL LAUNCH · PITCH DECK 2026`、巨号 `星港纪事`（88–104 px，跨栏压线）、英文名与一句 `让 24 万愿望单，长成 60 万套的像素神作`；右 42% 为 4:5 像素主视觉贴片，外有 6 px 墨黑粗框、朱红/钴蓝/荧光黄错位硬边色块与半调网点，贴斜角 `96% 好评如潮` 荧光黄贴纸；底部四格硬数字条：`240,000 全球愿望单` / `3.8h 平均试玩` / `600,000 首年目标` / `¥3M 融资诉求`；左下条码式装饰与 `VOL. 01`。全页无柔和阴影、无渐变。
- **Title**: 星港纪事 STARPORT CHRONICLES
- **Core message**: 一个 12 人独立团队做出了 96% 好评、3.8 小时平均试玩与 24 万愿望单的像素建造冒险，现在要把验证过的需求推向全球 60 万套首年销量。
- **Content**:
  - 眉题：INDIE GAME GLOBAL LAUNCH / PITCH DECK 2026
  - 主标题：星港纪事 STARPORT CHRONICLES
  - 副标题：让 24 万愿望单，长成 60 万套的像素神作
  - 定位标签：复古像素美术 × 轻度星际探索 × 漂浮港湾生态建造；纯买断制、无抽卡微交易
  - 底部锚点：240,000 全球愿望单 / 3.8h 平均试玩 / 600,000 套首年目标 / 净流水目标 >6,800 万元 / 300 万元发行或项目制融资诉求
  - 受众：独立游戏发行商 · 早期游戏投资人 · 社区核心玩家
- **Images**: cover_starport_hero.jpg

#### Slide 02 - 投资摘要：12 人团队，已经把需求验证到 24 万愿望单

- **Audience move**: 只记得封面数字 → 理解“需求已被验证、产品接近完成、回本线很低”三条投资逻辑，并愿意继续听证据
- **Relationships**: membership（四项硬证据同属“已验证需求”）；contrast（3.8 小时平均试玩 vs 独立游戏 45 分钟基准）；order（团队与产品事实 → 市场验证 → 财务目标）
- **Composition**: 报头下用一句判断句标题压顶；主体为非对称 2×2 拼贴证据板：左上 96% 好评巨数字（朱红底+硬边墨影），右上 3.8h/45min 对比条（钴蓝块），左下 240,000 愿望单打字机数据票（荧光黄底），右下 85% 完成度阶梯块；底部一条墨黑通栏写出 12 人、纯买断制、首年 60 万套 / 净流水 >6,800 万元与 16 万套回本预告；所有模块保留粗黑描边与纸面留白。
- **Title**: 12 人团队，已经把需求验证到 24 万愿望单
- **Core message**: 团队、口碑、试玩时长与完成度同时到位：这是一项已被用户需求验证、且离交付只剩最后一公里的发行与投资机会。
- **Content**:
  - 产品定位：12 人独立团队打造的复古像素美术 × 轻度星际探索 × 漂浮港湾生态建造买断制游戏；坚持纯买断、无抽卡微交易
  - 已验证：Steam Demo 上线 14 天，96% 好评如潮；平均试玩 3.8 小时，远超独立游戏 45 分钟基准；全球愿望单突破 24 万
  - 交付现状：核心版本已完成度 85%；零外包烂尾风险；目标 2026 Q3 全球同步发售
  - 财务目标：发售首年全平台销量突破 60 万套、净流水超 6,800 万元；仅 16 万套即可覆盖全部研发与宣发成本

#### Slide 03 - 核心玩法：三环自驱，探索养活建造，住民打开新星域

- **Audience move**: 知道数据很热 → 理解热度来自可重复、可投入时间的“探索 → 建造 → 羁绊”自驱循环，相信 3.8 小时试玩时长不是偶然
- **Relationships**: closed loop（01 探索 → 02 建造 → 03 羁绊/世界演变 → 回流并打开更深航线回到 01）；link（战利品输入建造，建筑吸引住民，住民触发支线/节庆/科技解锁）；membership（6 大生态星岛、4 类核心建筑、40+ 住民）
- **Composition**: 页面以“三环”三角/环形动线为唯一主角：三个大色块节点呈三角排布，用粗黑箭头首尾相接成闭环；中心是朱红圆形/齿轮状核心章 `单局 15 分钟强正反馈`；每个节点含大环号 `01/02/03`、chunk-filled 图标、标题、输入/输出物与关键数字；底部一条窄栏把三环映射到“15 分钟正反馈 / 40+ 住民 / 更长航线”作收束。
- **Title**: 三环自驱：探索养活建造，住民打开新星域
- **Core message**: 探索产出资源、建造吸纳住民、住民反哺叙事与科技并解锁更深星域，三环互相供能，构成高口碑长尾的玩法发动机。
- **Content**:
  - 环 01 · 未知星域轻度探索：驾驶可改装旧式飞艇深入 6 大生态星岛，收集失落蓝图、稀有矿石与漂流信件；单局 15 分钟强正反馈
  - 环 02 · 漂浮星港模块建造：把战利品转化为灯塔、茶馆、工坊与空中农场，动态吸引 40+ 位性格迥异的像素住民定居与互动
  - 环 03 · 住民羁绊与世界演变：住民间自动触发支线任务、节日庆典与飞艇科技解锁，反过来打开更深层的未知星域航线，回到环 01
  - 核心数字：6 大生态星岛 / 4 类核心建筑模块 / 40+ 位住民 / 单局 15 分钟强正反馈

#### Slide 04 - 愿望单转化：300 万次曝光，换来 24 万愿望单与 132,000 套首月预期

- **Audience move**: 怀疑 24 万愿望单含金量 → 看到从曝光到试玩的实测漏斗与 50% 页转愿望单、2.3 倍首图点击率，认可获客效率，并把 132,000 套视为有依据的首月预测
- **Relationships**: order/narrowing（4 阶实测漏斗：曝光 3,000,000 → 商店页 480,000 → 愿望单 240,000 → Demo 96,000）；link（愿望单阶段经 32% 首月转化 + 自然流量导向漏斗外结果节点 132,000 套）；
- **Composition**: 左侧约 58% 为原生漏斗图（粗黑描边、朱红→荧光黄→钴蓝分段标签与纸面净底），每阶右侧附打字机口径 `(100%) / (16.0%) / (8.0%) / (3.2%)` 与说明；右侧约 42% 为纵向“转化凭据”票夹：2.3× 首图点击率、50% 页转愿望单、3.8h vs 45min 试玩；底部一条朱红结果带冲出：`首月预计付费 132,000 套 = 愿望单首月转化 32% + 自然流量`，明确它不是第 5 阶实测。
- **Title**: 300 万次曝光，换来 24 万愿望单
- **Core message**: 基于 300 万次全网曝光实测，漏斗在商店页到愿望单环节保持 50% 高转化、Demo 试玩 3.8 小时；首月 132,000 套付费预测由 32% 愿望单转化叠加自然流量支撑。
- **Content**:
  - 实测漏斗（基于 300 万次全网曝光）：全网预告片与主播曝光 3,000,000（100%），B站/YouTube 实机预告 + Steam 新品节推荐位；Steam 商店页访问 480,000（16.0%），复古撞色像素首图点击率达行业均值 2.3 倍；加入 Steam 愿望单 240,000（8.0%），页面到愿望单转化率 50%；下载并启动免费 Demo 96,000（3.2%），平均单人试玩 3.8 小时、远超 45 分钟基准
  - 漏斗外预测：预计首月买断付费转化 132,000 套 = 愿望单首月转化 32% + 自然流量
- **Visualization**: chart/funnel_chart（原生漏斗，4 阶实测值）
- **Native-ready**: p04-wishlist-funnel=yes

#### Slide 05 - 对标定位：78 元、60 万套，星港落在高口碑中价位甜点区

- **Audience move**: 认可需求但担心 60 万套目标夸张 → 在对标散点图上看到星港处于 48–110 元与 80–300 万套标杆之间，且 78 元定价更低、60 万套目标更保守，从而判定目标有据
- **Relationships**: contrast/position（5 款作品在“国区定价 × 发售首年销量”平面上的相对位置）；weight（好评率 95%–98% 以标注与点形强调）；星港纪事为被高亮的目标点
- **Composition**: 左侧约 64% 为原生散点图，纸白图底 + 粗黑坐标轴，对标作品用钴蓝圆点、星港纪事用朱红大菱形/星标并加荧光黄贴纸标签 `OUR TARGET`；每点旁标作品名、首年销量与好评率；图内用虚线框出 48–110 元、60–100 万套的“中价位高口碑区”并用小字标注（不依赖外部市场数据，仅框定本组对标）；右侧 36% 为“定价与目标”解读票：`¥78 国区定价（首发 9 折 ¥70）`、`60 万套 首年保守目标`、`96% Demo 好评`，以及两条读图句：低于潜水员戴夫/渔帆暗涌/灵魂旅人定价、目标仅为四款标杆首年销量 80–300 万套的下沿。
- **Title**: 78 元、60 万套：星港落在高口碑中价位甜点区
- **Core message**: 78 元（首发 70 元）处于四款标杆 48–110 元区间的中位偏下，60 万套首年保守目标低于四款标杆的 80–300 万套；高口碑 + 中价位 + 保守目标构成可防御的定位。
- **Content**:
  - 星露谷物语：48 元 / 首年 200 万套 / 98% 好评；经典标杆
  - 潜水员戴夫：80 元 / 首年 300 万套 / 97% 好评；融合标杆
  - 渔帆暗涌：110 元 / 首年 100 万套 / 95% 好评；克苏鲁轻冒险
  - 灵魂旅人：108 元 / 首年 80 万套 / 95% 好评；温情建造
  - 星港纪事（我方目标）：78 元（首发 9 折 70 元）/ 首年 60 万套（保守）/ Demo 96% 好评
- **Visualization**: chart/scatter_chart（原生散点，5 个目标/对标点与标注）
- **Native-ready**: p05-benchmark-scatter=yes

#### Slide 06 - 对标矩阵：四款标杆的长尾公式，星港准备抄全并加上创意工坊

- **Audience move**: 看到定位合理 → 进一步看清每款神作的长尾抓手，并确认星港不是单点模仿，而是把耐玩循环、双循环节奏、风格辨识度、情感叙事与 MOD 生态组合进自家产品
- **Relationships**: comparison（5 行作品 × 4 列指标：定价、首年销量、好评率、长尾秘诀）；membership（四款标杆共享“高口碑长尾”特征）；星港行以荧光黄底高亮
- **Composition**: 页面上 2/3 为整幅原生对照表：粗黑表头、0 圆角、交替纸面底，星港纪事整行荧光黄反转墨字；下方 1/3 为三条硬边“长尾公式”贴纸（`耐玩循环 + MOD 生态`、`探索+经营双循环`、`强风格/情感 + 美术音乐`）与一张朱红总结票 `星港的答案 = 探索+星港建造+创意工坊`；保持表格为主角，贴纸不抢列宽。
- **Title**: 四款标杆的长尾公式，星港准备抄全并加上创意工坊
- **Core message**: 四款标杆证明高口碑长尾来自耐玩循环、探索经营双节奏、强风格与情感叙事；星港把三者收进“探索 + 星港建造 + 创意工坊”，并把首年目标设在保守的 60 万套。
- **Content**:
  - 星露谷物语（经典标杆）：48 元 / 200 万套 / 98% / 极致耐玩循环 + MOD 生态
  - 潜水员戴夫（融合标杆）：80 元 / 300 万套 / 97% / 探索+经营双循环节奏极佳
  - 渔帆暗涌（克苏鲁轻冒险）：110 元 / 100 万套 / 95% / 强风格辨识度 + 紧凑 15 小时体验
  - 灵魂旅人（温情建造）：108 元 / 80 万套 / 95% / 情感叙事 + 极致美术音乐
  - 星港纪事（我方目标）：78 元（首发 70 元）/ 60 万套（首年保守）/ 96%（Demo）/ 探索+星港建造 + 创意工坊支持
- **Visualization**: table/comparison_matrix（原生表格，6 行 × 5 列）
- **Native-ready**: p06-benchmark-table=yes

#### Slide 07 - 玩家之声：8,500 条评论只说明一件事——玩家停不下来

- **Audience move**: 被定位与数据说服但仍隔着理性 → 在看到满墙玩家原声热词后感到社区情绪与真实购买理由，情绪被点燃、节奏得到一次深呼吸
- **Relationships**: membership（16 个热词按四类主题聚类：玩法循环/沉浸、视听质感、角色与内容、购买与期待）；overlap（“种田+探险”跨玩法与内容）；weight（字号与权重 100→42 对应）
- **Composition**: 整页墨黑反转，形成全篇唯一无图表纯字体海报：16 个热词像剪贴贴纸错落铺满中心，字号严格按权重缩放、允许 -5°~+5° 微旋转；`停不下来` 以荧光黄巨字最大，`像素光影绝了` 朱红字、`配乐治愈` 纸白字、`飞艇改装爽` 钴蓝块白字；部分高权重词坐在硬边色块上，部分低权重词用纸白描边字；左上角大字 `8,500` 与说明 `条真实 Demo 评论`，右下列四类主题色标；不画常规边框，以粗黑/纸白标签条固定视觉。
- **Title**: 8,500 条评论只说明一件事：玩家停不下来
- **Core message**: 玩家用 8,500 条真实评论投票：最打动他们的是停不下来的循环、像素光影、治愈配乐与飞艇改装；这正是长尾口碑与创意工坊的土壤。
- **Content**:
  - 样本：Demo 试玩区 8,500 条真实玩家评论
  - 全部 16 个热词及权重：停不下来 100、像素光影绝了 96、配乐治愈 92、飞艇改装爽 88、一玩就天亮 85、住民好可爱 80、UI 有质感 76、SteamDeck 丝滑 72、剧情有反转 68、期待创意工坊 64、定价良心 60、节奏舒服 56、种田+探险 52、求快点发售 50、中文翻译地道 46、没有强制肝 42
  - 聚类图例：玩法循环/沉浸（停不下来、飞艇改装爽、一玩就天亮、节奏舒服、种田+探险、没有强制肝）；视听质感（像素光影绝了、配乐治愈、UI 有质感、中文翻译地道）；角色与内容（住民好可爱、剧情有反转、期待创意工坊）；购买与期待（SteamDeck 丝滑、定价良心、求快点发售）

#### Slide 08 - 预算与回本：720 万预算、16 万套回本，一笔算得清的安全生意

- **Audience move**: 认可产品与市场 → 看到预算高度精干、回本线仅 16 万套（当前愿望单的 66%），把“投进去会不会亏”转化为“下行风险有明确安全垫”
- **Relationships**: part-to-whole（720 万元预算拆为 4 项：420 / 90 / 140 / 70 万元，占比 58.3% / 12.5% / 19.4% / 9.8%，合计 100%）；contrast（回本线 16 万套 vs 当前愿望单 24 万套 = 66%；vs 首年目标 60 万套）；link（预算投入支撑 60 万套目标与 16 万套回本线）
- **Composition**: 左 36% 为墨黑大数字海报栏：`¥720万` 总预算巨字、`160,000 套` 回本线朱红块、`66%` 当前愿望单覆盖刻度条（硬边分段）与两行说明；右 64% 为原生预算表，纸白表底、粗黑表头、合计行荧光黄底；不重复画预算饼图，让表格与巨数字形成对撞。
- **Title**: 720 万预算、16 万套回本：一笔算得清的安全生意
- **Core message**: 总预算 720 万元、12 人 × 18 个月精干配置；按首年 60 万套测算，回本线仅需 16 万套——相当于当前 24 万愿望单的 66%，下行安全垫清晰。
- **Content**:
  - 核心研发人力（12 人 × 18 个月）：420 万元 / 58.3% / 程序 4 人、像素美术与动画 5 人、策划叙事 3 人
  - 原创配乐、音效与多语种本地化：90 万元 / 12.5% / 含中/英/日/韩/德/法/西/俄 8 语种深度本地化
  - 全球发行营销与 KOL 实况合作：140 万元 / 19.4% / 新品节冲榜、欧美日核心独立主播联播与线下展会
  - 主机移植、QA 测试与不可预见费：70 万元 / 9.8% / Steam Deck 绿标认证 + Switch 2 / PS5 同步适配
  - 合计：720 万元 / 100.0% / 按首年 60 万套估算，回本线仅需 16 万套（当前愿望单 24 万套的 66%）
- **Visualization**: table/metric_table（原生预算表，含合计行）
- **Native-ready**: p08-budget-table=yes

#### Slide 09 - 平台与区域：Steam 扛 62%，北美与大中华区贡献首年六成

- **Audience move**: 相信能回本 → 看清 60 万套增量从哪来：Steam PC 主力 + 主机 38% 第二增长曲线，北美与大中华区合计 60%，为后续主机实体铺货与欧美日投放提供依据
- **Relationships**: part-to-whole（平台 4 项合计 100%：Steam 62% / Switch 24% / PS5 9% / Xbox·XGP 5%；区域 5 项合计 100%：北美 34% / 大中华 26% / 欧洲 22% / 日韩 14% / 其他 4%）；contrast（Steam PC 62% vs 主机与授权 38%；北美+大中华 60% vs 其他区域 40%）
- **Composition**: 左右双栏但不等宽：左栏 44% 原生环形图（星港朱红中心写 `600,000 套` 与 `首年目标`），下接四个平台 logo chip 与占比/测算套数；右栏 56% 原生横向柱图（5 个区域），柱端标百分比与测算套数，北美与大中华区用朱红/荧光黄强调；底部通栏一条墨黑“读数带”：`Steam Deck 掌机是 Steam 主力场景`、`主机与授权合计 38%`、`北美+大中华=60%`（后两项为据简报测算）。两图均用纸白图底、粗黑轴与清晰数据标签。
- **Title**: Steam 扛 62%，北美与大中华区贡献首年六成
- **Core message**: 首年 60 万套目标中，Steam PC 以 62% 为主力（含 Steam Deck 掌机），Switch 24% / PS5 9% / Xbox·XGP 5% 构成 38% 主机与授权增量；区域上北美 34% 与大中华 26% 合计贡献 60%。
- **Content**:
  - 平台占比：Steam PC 62%（含 Steam Deck 掌机主力）；Nintendo Switch 24%；PlayStation 5 9%；Xbox / XGP 授权 5%
  - 区域销量预期：北美 34%；中国大陆与港澳台 26%；欧洲 22%；日本与韩国 14%；其他地区 4%
  - 口径：占比为原始简报；括号内套数为按 60 万套首年目标测算（Steam 37.2 万、Switch 14.4 万、PS5 5.4 万、Xbox·XGP 3.0 万；北美 20.4 万、大中华 15.6 万、欧洲 13.2 万、日韩 8.4 万、其他 2.4 万）
- **Visualization**: chart/donut_chart（平台结构原生环形图）+ 同页原生横向柱图（区域结构）
- **Native-ready**: p09-platform-mix=yes; p09-region-mix=yes

#### Slide 10 - 发售路线图：四个季度、三级火箭——先冲刺，再破圈，后拉长尾

- **Audience move**: 理解商业盘子 → 看到 2026 Q2 到 2027 Q1 每一步都有明确动作与验收物，尤其 Q3 首发与 Q4 免费更新+创意工坊构成连续破圈节奏，增强对执行确定性的信心
- **Relationships**: order（2026 Q2 → 2026 Q3 → 2026 Q4 → 2027 Q1 四个季度顺序推进）；link（Q2 愿望单/过审为 Q3 首发蓄水；Q3 首发为 Q4 免费更新与创意工坊导流；Q4 二次破圈为 Q1 付费 DLC 与实体典藏预热）；contrast（Q3 全球发售=收入峰；Q4 免费更新=生态破圈；Q1 付费资料片=长尾变现）
- **Composition**: 横向四段阶梯/折页时间轴：每季一张粗黑框大色块票（Q2 荧光黄、Q3 朱红、Q4 钴蓝、Q1 墨黑反白），顶部超大季度章 `2026 Q2`…`2027 Q1`，阶梯高度与箭头呼应“三级火箭”上升；每票内列 2–3 个动作与关键数字（40 万愿望单、Steam+Switch、78 元/$19.99、120 位主播、极光群岛、$7.99、3 年长尾）；底部一条纸面基线标 `冲刺收官` → `全球同步发售` → `免费大型更新 + 创意工坊` → `付费资料片 + 原声黑胶`。
- **Title**: 四个季度、三级火箭：先冲刺，再破圈，后拉长尾
- **Core message**: 2026 Q2 冲刺 40 万愿望单与主机过审，Q3 Steam+Switch 全球同步发售并联动 120 位主播，Q4 以“极光群岛”免费扩展与创意工坊工具借秋促/冬促二次破圈，2027 Q1 用 $7.99 剧情 DLC 与实体典藏开启 3 年长尾。
- **Content**:
  - 2026 Q2 · 冲刺收官：参加 Steam 六月新品节；冲刺 40 万愿望单；完成 8 语种文本润色与主机过审
  - 2026 Q3 · 全球同步发售：Steam + Switch 双平台首发（国区 78 元 / 美区 $19.99）；联动 120 位全球独立主播同步开播
  - 2026 Q4 · 首次免费大型更新 + 创意工坊：上线“极光群岛”免费扩展包与玩家自制建筑/像素角色 MOD 工具；借秋促/冬促二次破圈
  - 2027 Q1 · 付费资料片 + 原声黑胶周边：推出大型剧情 DLC（$7.99）并开启实体典藏版预售；拉长 3 年长尾生命周期

#### Slide 11 - 交易诉求：300 万元，补齐全球发行的最后一公里

- **Audience move**: 被产品与数字说服 → 明确知道“要多少钱、怎么合作、钱花在哪、下行怎么保”，进入愿意谈条款的状态
- **Relationships**: contrast（两种合作结构并列：300 万元全球发行宣发合作 vs 轻量项目制分成融资）；link（300 万元 → 欧美日核心主播投放 + 主机实体版铺货）；membership（三项核心保障：85% 完成度、零外包烂尾风险、16 万套回本=愿望单 66%）
- **Composition**: 整页墨黑反转，左 58% 巨字 `¥3,000,000`（荧光黄，Impact 104+ px）压场，下接两张剪贴选项票（A 全球发行宣发合作 / B 轻量项目制分成融资）与用途说明；右 42% 为纸白“CAN WE TRUST IT?”保障清单，三行粗黑大数字 `85%` 核心版本完成度、`0` 外包烂尾风险、`66%` 回本线仅为当前愿望单占比，每行带荧光黄/朱红块；底部一条朱红 CTA 带 `DISCUSS TERM SHEET →` 与 `合作窗口 2026 Q2–Q3`。
- **Title**: 300 万元，补齐全球发行的最后一公里
- **Core message**: 寻求 300 万元全球发行宣发合作或轻量项目制分成融资，定向用于欧美日核心主播投放与主机实体版铺货；85% 完成度、零外包与 16 万套回本线（当前愿望单 66%）构成清晰下行保护。
- **Content**:
  - 诉求金额：300 万元
  - 合作结构（二选一）：A. 全球发行宣发合作；B. 轻量项目制分成融资
  - 资金用途：欧美日核心主播投放；主机实体版铺货
  - 核心保障：核心版本完成度 85%；零外包烂尾风险；仅需 16 万套即可覆盖全部研发与宣发成本，为当前 24 万愿望单规模的 66%
  - 时间窗：2026 Q2–Q3 发售前

#### Slide 12 - 收官：2026 Q3，把星港开进全球玩家的愿望单

- **Audience move**: 已被说服 → 带着明确画面与下一步行动离开：与星港团队就 300 万元发行合作或项目制融资继续洽谈，共同把 24 万愿望单变成 60 万套首年销量
- **Relationships**: none（收官 CTA；关键数字为并列回扣）
- **Closing impact**: 左侧墨黑大色块+荧光黄/朱红拼贴：`LET'S SHIP THE NEXT HARBOR.` 巨型英文报头压顶、`2026 Q3 / 星港见` 巨字、最终 CTA `寻找 300 万元全球发行伙伴`、`联合把 24 万愿望单变成 60 万套首年销量`；右侧 3:2 像素续章主视觉贴片（粗黑框 + 朱红/钴蓝错位色块），下方或图角压一枚荧光黄 `96% 好评如潮` 贴纸；底部三格回扣 `240,000 愿望单` / `85% 已完成` / `16 万套回本` 与 `STARPORT CHRONICLES · GLOBAL LAUNCH 2026`；不得出现空洞 Thank You。
- **Title**: 2026 Q3，把星港开进全球玩家的愿望单
- **Core message**: 需求已由 24 万愿望单验证，产品完成度 85%，回本只需 16 万套；现在需要 300 万元全球发行伙伴，在 2026 Q3 一起把星港推向 60 万套首年销量。
- **Content**:
  - 最终 CTA：寻找 300 万元全球发行宣发合作或轻量项目制分成融资伙伴
  - 目标回扣：24 万愿望单 / 85% 核心版本完成度 / 16 万套回本 / 2026 Q3 全球同步发售 / 首年 60 万套 · 净流水 >6,800 万元
  - 行动号召：2026 Q3，星港见；LET'S SHIP THE NEXT HARBOR.
- **Images**: closing_fleet_horizon.jpg

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: 每页 SVG 对应 `notes/<same_basename>.md` 与 `notes/total.md`
- **Content**: 从最终 12 页 SVG 逐页撰写中文完整演讲稿；保留全部关键数字、比例与口径，口语化但不念稿，每页 2–4 段含开场钩子、证据解释、页间承接与明确下一步；不引入简报之外的数字或事实，不把未提供联系方式或承诺写进讲稿
- **Total duration**: 约 18–22 分钟（12 页，含封面与收官）
- **Notes style**: 路演型、直接、有画面感，关键处像创始人对发行商/投资人说话；数据处给出口径与对比
- **Presentation purpose**: 推动独立游戏发行商、早期投资人与社区核心玩家认可已验证需求与 300 万元诉求，并进入发行合作或项目制融资的下一步洽谈
