<!-- ppt-master-schema: design-spec/v1 -->
# 阿波罗：人类离开地球的四年 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 阿波罗：人类离开地球的四年 (`apollo_photo_essay_v2`) |
| Canvas Format | PPT 16:9 (1280 × 720) |
| Page Count | 13 |
| Primary Language | zh-CN |
| Target Audience | 对太空史有兴趣但非专业航空航天背景的中文观众，知道“阿波罗登月”与一两张名照，但不清楚 1968–1972 四年里的关键转折、拍摄者与时间线 |
| Communication Intent | 以档案暗房影像随笔的方式，按时间线重建 1968 年阿波罗 8 号至 1972 年阿波罗 17 号的四年历程：用真实 NASA 公有领域照片建立现场感，用克制的事实、时间与样本账本说明人类如何抵达月球、险些丧生、升级为野外地质考察并最终离开 |
| Desired Audience Outcome | 观众能清晰复述 1968 绕月、1969 登月、1970 遇险返航与 1971–1972 月球车地质收官四个关键节点，记住关键影像的拍摄者与时刻，并意识到自 1972 年 12 月之后人类已逾半个世纪未再踏足月面 |
| Core Message / Ask / Action | 从 1968 年 12 月 21 日到 1972 年 12 月 19 日，1,459 天，人类九次飞抵月球、六次成功落月、十二人走过月面，带回 382 公斤月岩，随后再未重返 |
| Delivery Context | 演讲主导型大屏放映（文化/科普分享会、展映讲座），兼顾课后留存查阅与公开溯源 |
| Artifact Afterlife | 可作为离线博物馆级影像随笔留档、复核原始 NASA 编号与官方链接，且数据表、样本图与文字保持 PowerPoint 原生可编辑 |
| Reading Mode | presentation |
| Content Strategy | 严格基于已导入的事实研究档案与冲突清单重构叙事弧线，严守全部 6 项事实纠偏规则，全册统一人物与航天器简体中文译名，保留人名、任务名、引语与 NASA 照片编号英文原文，零 AI 生成照片 |
| Design Style | Archival Darkroom Photo-Editorial（custom，参考 `narrative` × `photo-editorial`） |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction (full-spectrum native motion: Morph transitions, entrances, emphasis, exit/click trigger) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-11 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 64px horizontal, 48px vertical (full-bleed photographs bleed to `0 0 1280 720`) |
| Content Area | 1152 × 624 (from `x=64, y=48` to `x=1216, y=672`) |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: narrative
- **Mode Behavior**: 以 situation → tension → resolution 贯通四年——1968 设下赌注、1969 兑现承诺、1970 危机与奇迹返航、1971–1972 从插旗迈向野外地质考察并沉静收束；每一页标题都是推动故事前进的完整句子而非静态标签；以具体人物、UTC 时刻、镜头与月岩重量为叙事抓手，拒绝空泛口号。
- **Visual style**: custom
- **Visual Style References**: photo-editorial
- **Visual Style Behavior**: 档案暗房画册美学——10 幅真实 NASA 照片构成全册视觉脊椎，文字只做指认、计数、引言与精确图注；摒弃一切 SaaS 卡片、装饰图标与浮夸投影，只保留发丝细线、锈橙章节编号、等宽胶片档案编号与必要的方向性暗房渐变 scrim（确保浅象牙字压在亮月尘或白色宇航服上仍具备清晰对比度）。构图在满版 L 形暗空文字区、跨明暗交界大标题、右侧竖向 70mm 胶片视窗、带聚焦放大镜的月壤特写、高反差单色暗房印样、无照片时的精准暗房出版排印/轨道制图/原生数据账本之间有节奏轮换，相邻两页绝不重复同一构图。
- **Theme**: 跨页串联的母题是一条克制的锈橙色任务时间轴发丝细线与章节标号（`01 / 1968` → `02 / 1969` → `03 / 1970` → `04 / 1971–1972`），配合等宽字体 NASA 胶片编号条（如 `AS08-14-2383`），在相邻关键页面之间承接 Morph 连续过渡。
- **Tone**: 克制、沉静、有历史重量感的博物馆暗房纪实基调。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | `#0B0E11` | 深空黑曜石主画布，承载暗房摄影底色与无照片出版页 |
| Secondary background | `#161A20` | 暗房衬纸灰，用于编辑栏衬底、图表底域与轨道图暗场 |
| Primary | `#E9E4D9` | 暖档案象牙纸白，用于主标题、核心数字与高对比文字 |
| Accent | `#D2622B` | 任务锈橙，严控仅用于发丝分隔线、章节/年份标号、关键数字与焦距标记 |
| Secondary accent | `#6E7B8A` | 月面冷灰蓝，用于轨道辅助线、非月球车柱条、表头规则与次级刻度 |
| Body text | `#DAD5CA` | 柔和相纸象牙白，用于正文与解说段落 |
| Secondary text | `#98A0A9` | 档案灰，用于图注、器材参数、脚注与次级元数据 |
| Divider | `#39414A` | 暗房发丝细线，用于栏间分割、表格横线与相框描边 |
| Scrim | `#06080B` | 方向性暗房压字遮罩底色（以渐变透明度护航照片上的文字可读性） |
| Surface | `#1E242B` | 克制暗房浮层面板，仅用于表头底色、互动解说注记与档案索引条 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Editorial high-contrast serif with historical gravitas | SimSun | Times New Roman | serif |
| Body | Clean understated grotesque sans for legibility on dark ground | Microsoft YaHei | Arial | sans-serif |
| Display | Monumental serif numerals and opening/closing display lines | SimSun | Times New Roman | serif |
| Code | Crisp archival monospace for NASA catalog IDs, UTC times, telemetry | Microsoft YaHei | Consolas | monospace |

- **Title stack**: Times New Roman, SimSun
- **Body stack**: Arial, Microsoft YaHei
- **Display stack**: Times New Roman, SimSun
- **Code stack**: Consolas, Microsoft YaHei
- **Role rationale**: Added `Display` (sharing the editorial serif stack for monumental dates/metrics) and `Code` (`Consolas, Microsoft YaHei`) to give NASA catalog numbers (`AS08-14-2383`), UTC timestamps (`03:08 UTC`), and orbital telemetry an unmistakable archival-contact-sheet texture across all 13 slides.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 76 |
| Title | 50 |
| Subtitle | 34 |
| Body | 28 |
| Annotation | 22 |
| Footnote | 18 |
| Code | 18 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 影像或核心视觉证据率先建立场域，随后视线落入主标题叙事句、唯一锈橙焦点数字/时刻，最后由安静的胶片编号与图注收尾。
- **Composition tendency**: 非对称画册构图——照片给足出血与主视觉呼吸区，文字主动避让亮部月壤与白色宇航服，仅在需要压字的一侧施加柔和方向性 scrim；无照片页切换为精确的暗房出版栏网与矢量图谱。
- **Cross-page continuity**: 固定 64px 左侧基准线与锈橙任务时间细线贯穿全册，关键转场页保持共用的 Morph 锚点对象；相邻页面切换构图骨架与照片形态（全出血 / 竖向 70mm 视窗 / 双重放大镜 / 矢量轨道图 / 表格+柱图 / 圆形舷窗）。
- **Spacing posture**: variable by page rhythm（`anchor` 与 `breathing` 页极度舒朗，`dense` 页以发丝线与明确栏距维持出版秩序）
- **Spacing anchors**: page margin `64px`, block gap `28px`, column gutter `36px`, corner radius `0px` (sharp darkroom print edges; circular aperture reserved strictly for optical loupe & closing porthole), body leading `42px` (`1.5×` of 28px body)

## VI. Icon Usage Specification

- **Primary bundled library**: none

| Icon Path | Suitable Scenarios |
| --- | --- |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P11 | table | record_table | Six Apollo lunar landing missions ledger (mission, launch month, landing site, returned lunar sample mass, milestone) paired with a native horizontal bar chart of sample-mass growth |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `01_launch.jpg` | `1920x1441` | `1.33` | P01 封面全出血暗夜发射主视觉 | Photograph | Full-bleed dark-sky hero with left L-column title over directional dark scrim leaving Saturn V exhaust plume clear on right | adaptive | web | Sourced | NASA GPN-2000-001150, Apollo 17 Saturn V SA-512 night launch Dec 7 1972 (sole crewed night launch of Saturn V); verified Wikimedia/NASA Public Domain | - | - |
| `02_earthrise.jpg` | `1920x1538` | `1.25` | P02 阿波罗 8 号《地出》全出血主图 | Photograph | Full-bleed dark-space canvas placing headline in upper-left void above lunar horizon and keeping Earth suspended unobstructed | adaptive | web | Sourced | NASA AS08-14-2383, Earthrise photographed by William Anders on Dec 24 1968 16:39:39.3 UTC, Hasselblad 500 EL 250mm; NASA Public Domain | - | - |
| `03_ladder.jpg` | `1897x1920` | `0.99` | P04 阿波罗 11 号下梯竖向画册视窗 | Photograph | Tall right-aligned archival vertical gallery aperture framed by hairline border, keeping bright white suit and ladder isolated from left obsidian text column | adaptive | web | Sourced | NASA AS11-40-5868, Buzz Aldrin descending LM Eagle ladder photographed by Neil Armstrong Jul 20 1969; NASA Public Domain | - | - |
| `04_visor.jpg` | `1908x1920` | `0.99` | P05 阿波罗 11 号金色面罩全出血肖像 | Photograph | Full-bleed portrait anchored right with strong left directional scrim and precision darkroom leader callout pointing into the gold visor reflection | adaptive | web | Sourced | NASA AS11-40-5903, Buzz Aldrin lunar surface portrait by Neil Armstrong Jul 20 1969 reflecting LM Eagle, flag, and Armstrong in visor; NASA Public Domain | - | - |
| `05_bootprint.jpg` | `1912x1920` | `1.00` | P06 阿波罗 11 号月壤靴印全出血底图与同源光学放大镜 | Photograph | Full-bleed lunar regolith close-up under deep left scrim paired with a circular optical loupe magnification reusing the exact same verified frame | adaptive | web | Sourced | NASA AS11-40-5878, Apollo 11 astronaut bootprint soil-mechanics close-up Jul 20 1969; bright grey regolith requires strong left/top scrim; NASA Public Domain | - | - |
| `06_apollo13_sm_mono.jpg` | `1920x1564` | `1.23` | P07 阿波罗 13 号受损服务舱单色暗房印样 | Photograph | Stark full-bleed monochrome darkroom plate with damaged Service Module floating right-of-center and crisp rust-orange UTC timestamp in upper-left black void | adaptive | web | Sourced | NASA AS13-59-8500 (pre-treated high-contrast grayscale darkroom print), jettisoned damaged Apollo 13 Service Module Apr 17 1970; NASA Public Domain | - | - |
| `07_irwin_rover.jpg` | `1920x1317` | `1.46` | P09 阿波罗 15 号月球车与哈德利-亚平宁全出血主图 | Photograph | Full-bleed lunar field spread positioning headline and geology notes strictly inside dark upper-left sky scrim clear of Irwin, flag, Falcon, and Hadley Delta | adaptive | web | Sourced | NASA AS15-88-11866, James Irwin saluting beside flag with LM Falcon, LRV, and Hadley Delta photographed by David Scott 1971; NASA Public Domain | - | - |
| `08_schmitt_boulder.jpg` | `1920x1103` | `1.74` | P10 阿波罗 17 号巨砾与地质学家宽幅全景 | Photograph | Full-bleed 1.74 wide panorama placing editorial title and narrative cleanly across the jet-black lunar sky above Schmitt, split boulder, and parked rover | adaptive | web | Sourced | NASA S73-22871 (panorama from AS17-140-21496 Station 6 EVA-3 sequence), Harrison Schmitt beside giant split boulder & rover photographed by Eugene Cernan Dec 13 1972; NASA Public Domain | - | - |
| `09_blue_marble.jpg` | `1920x1920` | `1.00` | P12 《蓝色弹珠》静谧博物馆收官主图 | Photograph | Quiet asymmetric closing spread with full Earth suspended on right in deep space and hushed serif farewell quotation anchored left | adaptive | web | Sourced | NASA AS17-148-22727, The Blue Marble photographed Dec 7 1972 10:39 UTC at ~29,400 km from Earth, credited to Apollo 17 crew (attributed to Harrison Schmitt); NASA Public Domain | - | - |
| `10_apollo11_liftoff.jpg` | `1530x1920` | `0.80` | P13 溯源尾页圆形舷窗影像 | Photograph | Right-side circular clipped archival porthole framed by hairline orbital ring beside structured catalog index and clickable NASA archive hyperlinks | adaptive | web | Sourced | NASA Apollo 11 Saturn V liftoff Jul 16 1969, Pad 39A Kennedy Space Center; NASA Public Domain | - | - |

## IX. Content Outline

### Opening

#### Slide 01 - Cover: 阿波罗，人类离开地球的四年

- **Audience move**: 从零散的“阿波罗登月”模糊印象 → 建立清晰的时间锚点与肃穆的暗房展映在场感
- **Relationships**: 主标题与副标题构成主题总领，下方 1,459 天时间跨度与“九次抵达 / 六次落月 / 十二人行走”构成事实摘要对照，右侧夜发土星五号照片建立情感张力
- **Cover impact**: 绑定钩子——`从 1968 年 12 月 21 日到 1972 年 12 月 19 日，1,459 天：九次抵达月球，六次落上去，十二个人走过月面，然后再没有回去`；构图建议左侧深空暗遮罩 L 形标题区，右侧完整保留土星五号夜间发射烈焰
- **Composition**: 全出血 `01_launch.jpg` 作底，左侧施加由浓到淡的方向性暗房 scrim，排布超大衬线主标、锈橙任务细线、时间跨度与三行凝练导语，底部保留极细 NASA 档案编号
- **Title**: 阿波罗：人类离开地球的四年
- **Core message**: 1968 至 1972 年间的 1,459 天，是人类迄今唯一走出近地轨道、六次登临另一颗星球的短暂窗口
- **Content**:
  - 档案眉标：`NASA ARCHIVAL PHOTO ESSAY · 1968 — 1972`
  - 主标题：`阿波罗` / 副标题：`人类离开地球的四年`
  - 锈橙时间轴焦点：`1,459 天`（1968.12.21 Apollo 8 发射 — 1972.12.19 Apollo 17 溅落）
  - 导语：`九次飞抵月球，六次成功落月，十二人走过月面，带回 382 公斤月岩——然后半个多世纪再未回去。`
  - 右下角极小图注：`GPN-2000-001150 · Apollo 17 土星五号 SA-512 唯一一次载人夜间发射 · 1972-12-07 · NASA`
- **Images**: `01_launch.jpg`（全出血背景主视觉）
- **Motion suggestion**: 封面主标与副标沉静渐显，锈橙焦距数字 `1,459 天` 轻度强调；底部锈橙任务细线与章节眉标作为 Morph 起点，在下一页平滑滑入第一章 `01 / 1968`
- **Fact IDs**: F001, F061, F076, F077, F078, F079

---

### Part 1: 1968 · 第一次回头看见家园（Apollo 8）

#### Slide 02 - 地出：人类第一次离开地球引力井

- **Audience move**: 意识到阿波罗真正改变人类视角的起点不是登月瞬间，而是 1968 年平安夜第一次绕月回望
- **Relationships**: 画面主体（月球地平线上升起的蓝色地球）与标题叙事句形成因果呼应，底部器材与时间戳提供拍摄现场的实证注脚
- **Composition**: 全出血 `02_earthrise.jpg`，利用左上方纯黑深空排布第一章标号、锈橙横线与两行大号衬线标题，绝对不遮挡地球与月面地平线；左下角置克制暗房底注
- **Title**: 1968 年平安夜，人类第一次回头看见自己的家园
- **Core message**: 威廉·安德斯在阿波罗 8 号第四圈绕月窗边抢拍下《地出》，赋予全人类看待家园的全新视角
- **Content**:
  - 章节标号：`01 / 1968 · APOLLO 8`
  - 主标题：`1968 年平安夜，人类第一次回头看见自己的家园`
  - 简短在场注记：`指令长 Frank Borman、指令舱驾驶员 James Lovell、登月舱驾驶员 William Anders 首次抵达并环绕另一颗天体。Anders 先拍下一张黑白底片，随即急喊递来彩色胶片，定格了这一帧。`
  - 胶片图注：`AS08-14-2383 · William Anders · 1968-12-24 16:39:39 UTC · 改装 Hasselblad 500 EL / 250 mm · 柯达定制 Ektachrome · NASA`
- **Images**: `02_earthrise.jpg`（全出血主图）
- **Motion suggestion**: 承接 P01 的锈橙任务细线与章节眉标做 Morph 连续过渡；主标题沉静淡入，拍摄细节注记稍后出现
- **Fact IDs**: F002, F003, F007, F008, F009

#### Slide 03 - 平安夜广播：当四分之一人类同时仰望月亮

- **Audience move**: 从单张照片的震撼 → 切身体会阿波罗 8 号绕月十圈与平安夜全球广播的文明尺度
- **Relationships**: 左侧三组递增尺度数字（10 圈 / 20 小时 / 1/4 人类）构成时间与影响力的递进序列，右侧平安夜朗读语境与航程起止构成史实对照与收束
- **Composition**: 无照片暗房出版页——非对称双栏：左栏为三组超大衬线数字与锈橙发丝线纵向排布，右栏为窄幅杂志正文栏呈现第九圈平安夜广播背景、乘组刻意选取跨信仰文本的用意及全程起止时间带
- **Title**: 绕月十圈的第九圈，三人向全球四分之一人类朗读《创世记》
- **Core message**: 在没有着陆舱护航的孤军绕月旅途中，阿波罗 8 号把一次高风险试飞变成了当时收听规模空前的全球共同时刻
- **Content**:
  - 章节标号：`01 / 1968 · APOLLO 8 · 平安夜广播`
  - 左侧三组核心数据：`10 圈`（人类首次环绕月球飞行） · `20 小时`（驻留月球轨道） · `1/4 人类`（估计当时全球四分之一活人收听或收看了这次直播及延时转播）
  - 右侧编辑正栏：
    - 小标：`1968 年 12 月 24 日 · 第九圈绕月直播`
    - 叙述：`面对当时全球信仰各异的听众，Borman、Lovell 与 Anders 刻意挑选了具有普遍共鸣的文本，轮流朗读《创世记》前十节。NASA 事后评价，《地出》与这场广播“给了人类看待自己家园的新视角”。`
    - 引语式注脚：`他们此行并没有带登月舱，只凭一次主发动机点火就能决定能否回家。`
  - 底部航程标尺：`1968-12-21 12:51 UTC 发射` → `12-24 第九圈平安夜广播` → `1968-12-27 15:51 UTC 北太平洋溅落（全程 6 天 3 小时 0 分 42 秒）`
- **Motion suggestion**: 左侧三组数据 `10 圈` → `20 小时` → `1/4 人类` 依次稳步入场，`1/4 人类` 轻度脉冲强调，底部航程时间带最后平滑扫入
- **Fact IDs**: F001, F002, F003, F004, F005, F007, F010, F011

---

### Part 2: 1969 · 静海基地与第一道靴纹（Apollo 11 & 12）

#### Slide 04 - 鹰号下梯：从呼号改口到迈出第一步

- **Audience move**: 把“人类登月”的抽象口号还原为精确到秒的着陆改口、六小时等待、下梯时刻与那句漏掉冠词的真实原话
- **Relationships**: 左侧时间序列（着陆改口 → 六小时后第一步 → 全球转播）与右侧垂直下梯影像形成时间与画面的直接对应
- **Composition**: 暗房不对称双区——左 55% 为纯黑曜石出版文字栏，右 45% 为独立竖向 70mm 胶片视窗框住 `03_ladder.jpg`（彻底隔离亮白色宇航服与文字，零遮挡、零对比度冲突），图片下方附精确胶片编号
- **Title**: 静海基地：从呼号改口到迈出第一步，相隔整整六小时
- **Core message**: 1969 年 7 月 20 日鹰号落定静海，Armstrong 主动改呼“Tranquility Base”；约六小时后，全球约 6 至 6.5 亿人守在屏幕前见证了那一小步
- **Content**:
  - 章节标号：`02 / 1969 · APOLLO 11`
  - 主标题：`静海基地：从呼号改口到迈出第一步`
  - 精确时间轴三节点：
    - `1969-07-20 20:17:40 UTC` — 登月舱 Eagle 着陆静海（Mare Tranquillitatis）；Armstrong 将呼号改为 `Tranquility Base` 宣告成功
    - `1969-07-21 02:56:15 UTC` — 着陆约六小时后，Armstrong 左脚踏上月壤；全球约 `6–6.5 亿` 电视观众同步观看
    - 留守轨道：Michael Collins 驾驶指令/服务舱 Columbia 独自环月守望
  - 原话引文块：`"That's one small step for [a] man, one giant leap for mankind"`（录音中听不清冠词 "a"，Armstrong 事后坦言大概率是自己漏掉了）
  - 右侧竖窗图注：`AS11-40-5868 · Buzz Aldrin 沿鹰号梯子下降 · 拍摄：Neil Armstrong · 1969-07-20 · NASA`
- **Images**: `03_ladder.jpg`（右侧竖向胶片视窗）
- **Motion suggestion**: 右侧下梯胶片视窗沉静淡入，左侧三个精确 UTC 节点顺次浮现，原话引文最后轻柔显现
- **Fact IDs**: F012, F013, F014, F015, F016, F017, F018, F022, F023, F088

#### Slide 05 - 金色面罩：一张肖像里的全部现场

- **Audience move**: 发现最著名的阿波罗肖像其实是“双人合影”——通过面罩反光看见站在镜头后的拍摄者与整个静海基地
- **Relationships**: 左侧文字叙事与指向金色面罩的精准标示线构成观察导览，点击器材标牌进一步展开胶片与舱外活动时长档案
- **Composition**: 全出血 `04_visor.jpg`（Aldrin 稳居画面右侧），左侧施加渐进暗房 scrim 承载章节标号、主标题与面罩反光解析，一条极细锈橙折线精准指向头盔金色面罩；左下设克制暗房档案卡作为点击触发器展开拍摄器材参数
- **Title**: 镜头前是 Aldrin，金色面罩里映出整个静海基地
- **Core message**: 这张人类史上流传最广的宇航员肖像由 Armstrong 举机拍下，Aldrin 的镀金面罩把登月舱、国旗与拍摄者本人全部收入同一帧
- **Content**:
  - 章节标号：`02 / 1969 · APOLLO 11 · 静海肖像`
  - 主标题：`镜头前是 Aldrin，金色面罩里映出整个静海基地`
  - 面罩导览标注（带精细指示线）：`金色面罩里的四样细节：鹰号登月舱（Eagle）· 美国国旗 · 举着相机的 Neil Armstrong · 静海地平线`
  - 互动可揭示暗房技术档案（点击面罩档案标牌触发）：`70 mm 月面相机 · 60 mm 镜头 · Ektachrome EF SO168 彩色胶片 · 单次舱外活动全程 2 小时 31 分 40 秒`
  - 胶片图注：`AS11-40-5903 · Buzz Aldrin 月面肖像 · 拍摄：Neil Armstrong · 1969-07-20 · NASA`
- **Images**: `04_visor.jpg`（全出血背景主视觉）
- **Motion suggestion**: 主标题与面罩指示线依次呈现；设置点击触发器（点击器材标牌展开/强调 70 mm 哈苏相机与 2:31:40 舱外活动参数卡）；章节细线与胶片编号标牌作为 Morph 起点延续至下一页 P06
- **Fact IDs**: F013, F014, F019, F085

#### Slide 06 - 靴印与定点落月：从“落上去”到“落在指定点上”

- **Audience move**: 理解月壤靴印背后的科学土壤力学意义，并看到四个月后阿波罗 12 号如何把“能落月”推进到“精确落点”
- **Relationships**: 主图月壤靴印与同源圆形光学放大镜构成宏观/微观细节对照；上部阿波罗 11 号首次采样与下部阿波罗 12 号定点着陆构成四个月内的能力跃迁
- **Composition**: 全出血 `05_bootprint.jpg` 作暗房底图（左侧与顶部施加深邃方向性 scrim，彻底压住亮灰月壤反光确保象牙白字清晰锐利），右中嵌入同源圆形光学放大镜特写靴底肋纹；左栏排布主标题、阿波罗 11 号采样回航事实与底部阿波罗 12 号定点着陆暗房档案栏
- **Title**: 没有风，也没有水：月尘把每一道靴纹原样封存
- **Core message**: 阿波罗 11 号用土壤力学特写证明月面可行走、带回 21.5 公斤月岩；仅仅四个月后，阿波罗 12 号就把能力推进到距目标仅 163 米的定点着陆
- **Content**:
  - 章节标号：`02 / 1969 · APOLLO 11 → 12`
  - 主标题：`没有风，也没有水：月尘把每一道靴纹原样封存`
  - 阿波罗 11 号土壤力学与返回：`AS11-40-5878 原本是一组土壤力学观测序列（与靴底同框的 AS11-40-5877 互为姊妹帧）。乘组带回 21.5 公斤月岩样本，于 1969 年 7 月 24 日安全溅落。`
  - 底部承转栏 `1969 年 11 月 · APOLLO 12 定点跃迁`：`Pete Conrad、Richard Gordon 与 Alan Bean 发射升空时两度遭雷击仍稳住遥测；11 月 19 日降落在距 Surveyor 3 探测器仅 163 米（535 英尺）处，拆回在月面静置两年半的摄像机并带回 33.45 公斤样本。`
  - 胶片图注：`AS11-40-5878 · 静海月壤靴印特写 · 70 mm 月面相机 · 1969-07-20 · NASA`
- **Images**: `05_bootprint.jpg`（全出血底图 + 同源圆形光学放大镜细部剪裁）
- **Motion suggestion**: 承接 P05 的章节细线与胶片编号做 Morph 过渡；圆形光学放大镜连同焦环浮现，底部 Apollo 12 定点档案栏最后稳步入场
- **Fact IDs**: F020, F021, F024, F025, F026, F027, F028, F029, F086, F087

---

### Part 3: 1970 · 危机与绕月求生（Apollo 13）

#### Slide 07 - 03:08 UTC：二号氧罐炸开整块舱壁

- **Audience move**: 骤然从 1969 年的胜利高点跌入 1970 年 4 月深空生死时刻，并纠正广为流传的电影误传台词
- **Relationships**: 超大锈橙时刻 `03:08 UTC` 锚定事故瞬间，左侧真实通话记录与电影误传对照构成史实勘误，右侧单色受损服务舱构成触目惊心的物证
- **Composition**: 全出血单色高反差暗房印样 `06_apollo13_sm_mono.jpg`（受损服务舱悬停在右侧深黑太空中），左上纯黑深空置超大锈橙时刻 `03:08 UTC`、主标题、真实过去完成时通话原文及暗房勘误注记
- **Title**: 二号氧罐在深空爆炸，整块服务舱外壁被掀飞
- **Core message**: 1970 年 4 月 14 日 03:08 UTC，阿波罗 13 号二号氧罐因搅拌风扇导线绝缘受损短路起火；乘组传回的不是电影里的现在时，而是冷静的过去完成时
- **Content**:
  - 章节标号：`03 / 1970 · APOLLO 13`
  - 焦距时间戳：`03:08 UTC`（1970-04-14 · 任务经过时间 `MET 55:54:53`）
  - 主标题：`二号氧罐在深空爆炸，整块服务舱外壁被掀飞`
  - 真实飞行通话原录：
    - Jack Swigert（爆响后 26 秒）：`"Okay, Houston, we've had a problem here"`
    - James Lovell（`MET 55:55:42`）：`"Houston, we've had a problem. We've had a Main B Bus undervolt."`
  - 暗房史实注记：`注：广为流传的 "Houston, we have a problem" 出自电影改编；真实飞行原话使用过去完成时 "we've had"。`
  - 胶片图注：`AS13-59-8500 · 抛弃服务舱后拍摄 · 4 象限整块面板失踪，两组燃料电池暴露在破损区上方 · 1970-04-17 · NASA`
- **Images**: `06_apollo13_sm_mono.jpg`（全出血单色暗房主图）
- **Motion suggestion**: `03:08 UTC` 率先亮起并轻度脉冲强调，随后真实通话原录与电影勘误注记依次显现；锈橙 `03 / 1970 · APOLLO 13` 章节细线与标号作为 Morph 起点延续至下一页 P08 轨道图
- **Fact IDs**: F030, F031, F033, F034, F035, F040, F041

#### Slide 08 - 自由返回轨道：把登月舱当救生艇绕月回家

- **Audience move**: 看懂阿波罗 13 号为何不能原地掉头而是必须飞过月背借引力甩回地球，并记住 400,171 公里的半世纪纪录与后续补课
- **Relationships**: 左侧出版级 8 字形自由返回轨道矢量图（地球发射 → MET 55:54:53 事故 → 400,171 公里月背近月点 → 太平洋溅落）构成因果与空间链路，右侧三段暗房遥测档案（救生艇策略 / 临阵换人 / A14 补课）补充人物与后续脉络
- **Composition**: 无照片暗房精准轨道制图页——左 65% 为纯矢量深空坐标网与清晰 8 字形自由返回轨道示意图（地球、月球、去程、事故爆点、锈橙月背近月点 `400,171 公里` 与返航弧线层次分明），右 32% 由发丝竖线隔开，排布三个凝练的暗房事件注记
- **Title**: 无法原地掉头：他们躲进“宝瓶”号，绕过月背借引力回家
- **Core message**: 放弃登月后，乘组将登月舱 Aquarius 当作救生艇沿自由返回轨道绕月飞行，在距地球 400,171 公里处创下保持半个多世纪的载人最远距离纪录
- **Content**:
  - 章节标号：`03 / 1970 · APOLLO 13 · 自由返回轨道`
  - 轨道矢量图核心标注：
    - `地球（1970-04-11 19:13 UTC 发射）`
    - `事故点 · MET 55:54:53`（2 号氧罐搅拌风扇导线特氟龙绝缘层受损短路起火）
    - `近月点（Pericynthion）· 1970-04-14 · 距地球 400,171 公里`（`这项纪录保持了半个多世纪，直到 2026 年 4 月 6 日才被 Artemis II 以 252,756 英里刷新`）
    - `返回溅落 · 1970-04-17 南太平洋`（全程 `5 天 22 小时 54 分 41 秒`，全员生还）
  - 右栏三则暗房档案：
    - `救生艇方案`：关闭失电的奥德赛号（Odyssey）指令舱，三人转入宝瓶号（Aquarius）登月舱节电保温，借助月球引力完成自由返回。
    - `起飞前两天的换人`：备份乘组 Charles Duke 染风疹，五人中唯一无免疫力的 Ken Mattingly 被 Jack Swigert 顶替（两年后 Mattingly 随 Apollo 16 飞抵月球）。
    - `未竟目标的补课`：1971 年 2 月 5 日，47 岁的 Alan Shepard 率 Apollo 14 降落在 Apollo 13 原定的 Fra Mauro 地层，带回 42.80 公斤月岩。
- **Motion suggestion**: 承接 P07 章节标号与锈橙细线做 Morph 过渡；轨道矢量图分阶段揭示（去程 → 事故标记 → 锈橙月背近月点 `400,171 公里` 轻度强调 → 返回溅落），右栏三则档案随后沉静呈现
- **Fact IDs**: F030, F031, F032, F033, F034, F036, F037, F038, F039, F042, F043, F044, F045, F058

---

### Part 4: 1971–1972 · 车轮、地质锤与最后一步（Apollo 15, 16 & 17）

#### Slide 09 - 月球车登场：登月从插旗变成野外地质考察

- **Audience move**: 看见阿波罗后半程的质变——从短促插旗演变为驾驶月球车深入月谷的长期科学科考
- **Relationships**: 画面主体（Irwin 敬礼、猎鹰号、月球车与亚平宁山体）与左侧三组科考里程碑（月球车驶出 27.9 公里 / 起源石 15415 / 猎鹰羽毛与地质锤）构成实景与科学成果的并列佐证
- **Composition**: 全出血 `07_irwin_rover.jpg`，在左上方纯黑月空及最左侧边缘施以精确暗房 scrim，排布第四章标号、主标题与精炼的阿波罗 15 号三大里程碑，彻底避开右中亮白宇航服、国旗、猎鹰号与亚平宁山坡
- **Title**: 有了车轮，登月从插旗变成真正的野外地质考察
- **Core message**: 1971 年阿波罗 15 号在哈德利-亚平宁区首次开出月球车，将探索半径拓展至 27.9 公里，采回约 41 亿年的“起源石”并在月面验证伽利略落体定律
- **Content**:
  - 章节标号：`04 / 1971–1972 · APOLLO 15`
  - 主标题：`有了车轮，登月从插旗变成野外地质考察`
  - 三项实证里程碑：
    - `首辆月球车（LRV）`：空车 210 公斤、最大载荷 440 公斤、造价 3,800 万美元；Apollo 15 累计行驶 `27.9 公里`，月面舱外活动 `19 小时 7 分 53 秒`，采样 `77 公斤`。
    - `起源石（Genesis Rock · 15415）`：Spur 陨石坑采得的 269 克斜长岩，测年约 `41 亿年`（变质重置年龄），被视为月球原始地壳碎块。
    - `羽毛与地质锤`：David Scott 当着电视镜头同时松手放下猎鹰羽毛与地质锤，在真空月面直观验证伽利略落体定律。
  - 胶片图注：`AS15-88-11866 · James Irwin 向国旗敬礼，身后为登月舱 Falcon 与 Hadley Delta 山体 · 拍摄：David R. Scott · 1971 · NASA`
- **Images**: `07_irwin_rover.jpg`（全出血主图）
- **Motion suggestion**: 主标题在月空暗区沉静淡入，随后三项科考里程碑依次显现
- **Fact IDs**: F046, F047, F048, F049, F051, F053, F054, F055, F056, F057, F092

#### Slide 10 - 最后一次登月：终于送上去一位职业地质学家

- **Audience move**: 站在陶拉斯-利特罗谷巨砾之下，感受阿波罗科考的巅峰体量与 Eugene Cernan 告别月面时的历史尾声
- **Relationships**: 顶部漆黑月空中的叙事与下半幅广角全景（左下角渺小的 Schmitt、巨大裂砾与右侧月球车）形成人物尺度与科学收获的直观呼应
- **Composition**: 全出血宽幅全景 `08_schmitt_boulder.jpg`（1.74 比例近乎贴合 16:9），全部主标题与两栏精炼要点稳坐顶部纯黑月空带（`y=48..255`），绝对零遮挡 Schmitt、巨砾、月球车与右侧亮坡；左下角极浅暗条安置胶片编号与准确时区注记
- **Title**: 最后一次登月，终于送上去一位职业地质学家
- **Core message**: 1972 年 12 月，唯一踏上月球的职业地质学家 Harrison Schmitt 与 Eugene Cernan 在陶拉斯-利特罗谷创下历次最高采样纪录，随后人类最后一次离开月面
- **Content**:
  - 章节标号：`04 / 1971–1972 · APOLLO 17`
  - 主标题：`最后一次登月，终于送上去一位职业地质学家`
  - 顶部双栏精炼纪实：
    - 左栏：`唯一职业地质学家 Harrison Schmitt` — 1972 年 12 月 7 日夜间发射，登陆陶拉斯-利特罗谷（Taurus–Littrow）；在 Shorty 陨石坑发现 35–36 亿年前的橙色火山玻璃珠（样品 `74220`，约 1,180 克）。
    - 右栏：`巅峰科考与最后一步` — 三次月面行走合计 `22 小时 4 分`，月球车穿越 `30.5 公里`（NASA 任务页口径），带回历次最多的 `110.4 公斤` 样品；`1972 年 12 月 14 日 05:40 UTC`，Eugene Cernan 成为最后一个离开月面的人类。
  - 底部胶片图注：`S73-22871（AS17-140-21496 序列全景）· Harrison Schmitt 站在 6 号站撞击熔融角砾岩巨砾旁，右侧为月球车 · 拍摄：Eugene Cernan（EVA-3 · 休斯敦 12 月 13 日）· NASA`
- **Images**: `08_schmitt_boulder.jpg`（全出血 1.74 宽幅全景）
- **Motion suggestion**: 顶部月空主标题率先淡入，左右两栏科考与告别纪实先后平滑显现，左下角档案图注静止保持
- **Fact IDs**: F061, F062, F063, F064, F066, F068, F069, F070, F074, F089

#### Slide 11 - 六次落月总账：四年间，样本量翻了五倍多

- **Audience move**: 把前面零散的故事瞬间收敛为一张精确可核验的六次登月总账，直观看见从 21.5 公斤到 110.4 公斤的五倍科考跃升与整个计划的工业底座
- **Relationships**: 顶部三项计划总量（382 公斤 / 12 人 / 1,459 天）总领全局；左侧六次登月原生明细表与右侧按任务排序的原生样本量水平柱图形成“明细记录 ↔ 视觉涨幅”双证据对照；底部工业底座脚注提供规模语境
- **Composition**: 无照片暗房数据出版页——顶部单行总标题与三组行内核心大数；中区左右非对称双栏：左 56% 为安静暗房风格的原生 PowerPoint 表格（细发丝横线、无重边框），右 40% 为同色系原生 DrawingML 水平柱状图（前三次月球车前任务用月灰蓝 `#6E7B8A`，后三次月球车任务用锈橙 `#D2622B` 凸显跃升）；底部单行工业底座与口径脚注
- **Title**: 六次落月总账：四年间，带回的月岩翻了五倍多
- **Core message**: 从阿波罗 11 号的 21.5 公斤到阿波罗 17 号的 110.4 公斤，六次落月共带回约 382 公斤月岩，背后是 40 万人与 13 枚土星五号的工业托举
- **Content**:
  - 章节标号：`04 / 1971–1972 · 六次落月总账`
  - 顶部行内总计锚点：`382 公斤` 全计划样本 · `12 位` 月面行走者（24 人到过月球）· `1,459 天` 全程跨度
  - 左侧原生表格 `six-landing-ledger`（列：`任务` | `发射日期` | `着陆点` | `样本 (kg)` | `关键突破`）：
    - `Apollo 11` | `1969-07-16` | `静海基地` | `21.5` | `首次载人落月`
    - `Apollo 12` | `1969-11-14` | `距 Surveyor 3 163 m` | `33.45` | `定点精确着陆`
    - `Apollo 14` | `1971-01-31` | `Fra Mauro 地层` | `42.80` | `完成 A13 原定目标`
    - `Apollo 15` | `1971-07-26` | `哈德利-亚平宁区` | `77.0` | `首次启用月球车`
    - `Apollo 16` | `1972-04-16` | `笛卡尔高地` | `95.71` | `否定火山高地假说`
    - `Apollo 17` | `1972-12-07` | `陶拉斯-利特罗谷` | `110.4` | `地质学家与最高采样`
  - 右侧原生柱图 `sample-mass-rise`：六次登月样本重量（kg）水平柱状图（`21.5`, `33.45`, `42.8`, `77.0`, `95.71`, `110.4`），清晰标示 `月球车加入后采样量跃升（A15–A17）`
  - 底部口径与工业底座注记：`口径注：各次取官方单次记录（A17 采用 NASA 任务页 110.4 公斤口径），全计划月岩与月壤总计约 382 公斤（842 磅）。计划峰值雇用 40 万人、依托 2 万余家企业与高校，总耗资 254 亿美元（1973 年美元，约合 2020 年 2,570 亿美元）；土星五号高 111 米，1967–1973 共发射 13 枚。`
- **Visualization**:
  - `six-landing-ledger`: `table/record_table` — 六次阿波罗登月任务原生数据表（任务、发射日期、着陆点、月岩样本重量与关键突破）
  - `sample-mass-rise`: `chart/horizontal_bar_chart` — 六次登月返回月球样本重量（kg）原生水平柱状图，对比月球车启用前后的五倍跃升
- **Native-ready**: `six-landing-ledger=yes; sample-mass-rise=yes`
- **Motion suggestion**: 顶部 `382 公斤` 总量标尺脉冲强调，左侧账本表格与右侧样本柱图先后沉静入场；底部锈橙收束细线与 `1,459 天` 标签作为 Morph 起点平滑过渡到 P12 《蓝色弹珠》
- **Fact IDs**: F012, F016, F020, F024, F027, F029, F042, F045, F046, F048, F057, F058, F059, F060, F061, F064, F070, F077, F078, F079, F080, F081, F082, F084

---

### Closing

#### Slide 12 - 蓝色弹珠：我们按来时的样子离开

- **Audience move**: 从冷静的数据账本回到开篇那颗悬浮在黑暗中的地球，完成从“1968 第一次回头看地球”到“1972 最后一次望见完整地球”的情感闭环
- **Relationships**: 右侧完整的《蓝色弹珠》呼应 P02 残缺升起的《地出》，左侧 Eugene Cernan 临别原话与 1,459 天收束句构成情感余韵
- **Closing impact**: 绑定收束——`1972 年 12 月 19 日挑战者号乘组溅落太平洋，1,459 天的阿波罗登月时代落幕；此后半个多世纪，人类再未踏上月球`；构图建议沉静的博物馆非对称留黑，右侧完整悬停地球，左侧极简衬线告别引语
- **Composition**: 全出血 `09_blue_marble.jpg`（完整地球落位画面右侧深黑太空中），左侧大面积深黑虚空排布收官衬线大标题、Eugene Cernan 原话与极克制的收尾时间注脚，无多余装饰
- **Title**: 我们按来时的样子离开，愿怀着和平与希望归来
- **Core message**: 1972 年 12 月 7 日阿波罗 17 号去程途中拍下完整的《蓝色弹珠》；十二天后溅落太平洋，人类离开地球的四年正式画上句号
- **Content**:
  - 收官标号：`EPILOGUE · 1972 · APOLLO 17`
  - 主标题：`我们按来时的样子离开`
  - Eugene Cernan 月面临别原话（NASA 引用版）：`"we leave as we came and, God willing, as we shall return, with peace and hope for all mankind."`
  - 收尾记事：`1972 年 12 月 14 日 05:40 UTC，Cernan 踏上梯子告别月面；12 月 19 日溅落太平洋（全程 12 天 13 小时 51 分 59 秒）。从 1968 年平安夜到此刻，1,459 天结束。`
  - 胶片图注：`AS17-148-22727 ·《蓝色弹珠》· 1972-12-07 10:39 UTC（发射后 5 小时 6 分，距地表约 29,400 公里）· Hasselblad 500 EL / 80 mm · 归属 Apollo 17 乘组（实际拍摄者指向 Harrison Schmitt）· NASA`
- **Images**: `09_blue_marble.jpg`（全出血右侧悬停地球主图）
- **Motion suggestion**: 承接 P11 底部锈橙收束细线与 `1,459 天` 锚点做 Morph 过渡；主标题与 Cernan 临别原话极缓慢、克制地依次浮现，留出足够静默余韵
- **Fact IDs**: F072, F073, F074, F075, F076

#### Slide 13 - 档案尾页：影像溯源与公开档案

- **Audience move**: 确认全册 10 幅照片的公有领域来源与零 AI 合成承诺，并能一键点击访问 NASA 官方原始档案继续探索
- **Relationships**: 左侧公有领域声明、10 幅胶片编号总索引与 4 条官方可点击链接构成完整溯源体系，右侧圆形舷窗内的阿波罗 11 号起飞影像呼应封面并作为画册封底压轴
- **Composition**: 暗房档案封底——左 65% 为精致双层出版排印（上方版权说明与两栏 10 帧 NASA 编号目录，下方四条带锈橙标识的原生可点击官方档案链接），右 32% 为圆形剪裁 `10_apollo11_liftoff.jpg` 舷窗并绕以发丝轨道细圈及发射注记
- **Title**: 影像溯源与 NASA 公开档案
- **Core message**: 全册 10 幅影像全部取自 NASA 公有领域公开档案，零 AI 生成照片，所有历史数字与胶片编号均可追溯至官方一手记录
- **Content**:
  - 档案眉标：`COLOPHON · PUBLIC DOMAIN ARCHIVE`
  - 主标题：`影像溯源与 NASA 公开档案`
  - 版权与真实性声明：`本册所用全部 10 幅影像均来自 NASA 公有领域档案（美国境内一般不受版权保护，按 NASA 媒体指南注明来源为 NASA；NASA 徽标、可辨识人物商业使用及第三方标注素材另受许可约束），全册不含任何 AI 生成照片。`
  - 10 帧影像目录（双栏紧凑清单）：`P01 GPN-2000-001150 (A17 夜发)` · `P02 AS08-14-2383 (地出)` · `P04 AS11-40-5868 (Aldrin 下梯)` · `P05 AS11-40-5903 (金色面罩)` · `P06 AS11-40-5878 (月壤靴印)` · `P07 AS13-59-8500 (受损服务舱)` · `P09 AS15-88-11866 (Irwin 与月球车)` · `P10 S73-22871 / AS17-140-21496 (Schmitt 与巨砾)` · `P12 AS17-148-22727 (蓝色弹珠)` · `P13 Apollo 11 Liftoff (1969-07-16)`
  - 官方原始档案可点击入口（4 条原生超链接）：
    - `NASA Apollo Program 官方总览`
    - `Apollo 17 官方任务详情`
    - `NASA JSC 载人航天影像数据库`
    - `NASA 影像与媒体使用指南`
  - 右侧圆形舷窗图注：`Apollo 11 · 土星五号升空 · 1969-07-16 13:32 UTC · 肯尼迪航天中心 39A 工位 · NASA`
- **Images**: `10_apollo11_liftoff.jpg`（右侧圆形剪裁档案舷窗）
- **Hyperlinks**:
  - `NASA Apollo Program 官方总览` → `https://www.nasa.gov/the-apollo-program/`
  - `Apollo 17 官方任务详情` → `https://www.nasa.gov/missions/apollo/apollo-17-mission-details/`
  - `NASA JSC 载人航天影像数据库` → `https://eol.jsc.nasa.gov/SearchPhotos/photo.pl?mission=AS11&roll=40&frame=5903`
  - `NASA 影像与媒体使用指南` → `https://www.nasa.gov/nasa-brand-center/images-and-media/`
- **Motion suggestion**: 圆形阿波罗 11 号起飞舷窗沉静淡入，左侧 10 帧索引与四条官方档案链接依次稳步出现，作为全册平稳收尾
- **Fact IDs**: F012, F061, F077, F085, F093

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/` (`01_cover.md` … `13_sources.md`, authored first in `notes/total.md` and split via `total_md_split.py`)
- **Content**: 每页讲稿严格立足该页最终 SVG 的可见信息与导入研究档案，补充画面背后的拍摄故事、乘组细节与转场衔接；严守 6 项事实纠偏规则，绝不捏造档案外事实
- **Total duration**: 12–15 分钟（每页约 50–75 秒，呼吸页略慢、数据与轨道页略深）
- **Notes style**: 克制、有画面感与历史在场感的纪录片旁白口吻（叙事型口语，善用短句、停顿与跨页衔接）
- **Presentation purpose**: 以档案暗房影像随笔的方式重建 1968–1972 阿波罗四年历程，让观众记住四个关键转折、影像拍摄者与半个多世纪未再登月的历史重量
