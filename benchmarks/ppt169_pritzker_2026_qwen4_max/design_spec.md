<!-- ppt-master-schema: design-spec/v1 -->
# ppt169_pritzker_2026_qwen4_max - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ppt169_pritzker_2026_qwen4_max |
| Canvas Format | ppt169 (1280×720) |
| Page Count | 13 |
| Primary Language | zh-CN |
| Target Audience | 建筑/设计从业者、建筑院校师生与建筑文化爱好者；具备基本建筑审美素养，关注当代大师作品与美学思潮 |
| Communication Intent | 先以 8 座 2026 普利兹克大师新作逐一呈现各家美学语言与背景（inform+explain），再提炼共通的"深耕"精神并落地核心判断（persuade）；兼顾现场分享的感染力与会后独立查阅的资料性 |
| Desired Audience Outcome | 观众能记住 8 座新作及其建筑师、理解每座作品的一个核心美学命题，并认同"传世经典源于日复一日的坚守"；会后可凭本 PPT 独立复习全部作品要点与关键数据 |
| Core Message / Ask / Action | 2026 年 8 座普利兹克大师新作证明：顶级建筑不是转瞬即逝的网红造型，而是建筑、自然、人文与时代深度结合的匠心深耕——所有传世的经典，皆源于日复一日的坚守 |
| Delivery Context | 主讲人现场建筑美学专题分享（约 28–32 分钟，16:9 投影）为主；次要为会后留存查阅的独立阅读材料（混合偏现场） |
| Artifact Afterlife | 会后留存查阅：作为专题分享的复习与参考资料，需自含作品、建筑师、普奖年份、地点、启用时间、关键数据、美学要点与图源 |
| Reading Mode | balanced |
| Content Strategy | balanced（默认）：充分提炼原文、重组为图录式叙事，事实与数字全部来自原文，不引入外部claim；结语三组"坚守"为基于原文的编辑解读 |
| Design Style | 方向0「画廊图录」：photo-editorial×editorial 视觉，showcase×narrative 叙事，暖纸底+赭红点缀，衬线标题×无衬线正文，全幅实景主导 |
| AI Image Acquisition Path | not applicable（配图全部为原文 provided 实景，无 AI/web 行） |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — 用户明确要求"配齐演讲稿" |
| Custom Animations | enabled — 用户明确要求"克制的动画过渡" |
| Narration Audio | disabled — 用户未要求旁白音频（默认 false） |
| Created Date | 2026-12-18 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | ppt169 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 上下左右安全边距 64px；全幅图页允许出血，文字保持在安全区内 |
| Content Area | x:64–1216, y:64–656（全幅图页文字叠加区另受 scrim 保护） |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: showcase, narrative
- **Mode Behavior**: showcase 负责每页一个美学命题+主视觉的展示节奏（大图/大数字主导、文字点到即止、bold 与 quiet 交替的情绪节奏）；narrative 负责贯穿框架——封面立"网红转瞬即逝 vs 大师匠心深耕"的张力，8 座案例逐一举证，结语把张力resolve为"所有传世经典皆源于日复一日的坚守"。标题用短语/命题而非长句。
- **Visual style**: custom
- **Visual Style References**: photo-editorial, editorial
- **Visual Style Behavior**: photo-editorial 主导——大幅全幅/出血实景是页面脊柱，文字退为克制的标题栏、图注、kicker 与直接证据标注，杂志摄影散文节奏；editorial 补充图录级层级——细发丝线、章节编号 01–08、衬线标题×无衬线正文的 role 对比、档案速查表与综合页的多栏结构。装饰极少：细线、编号、小图注；照片承载色彩与肌理，文字侧保持安静中性，单一赭红 accent 标记编号/规则/关键词。无装饰性阴影，叠加可读性用方向性 scrim。
- **Theme**: 画廊图录——把 8 座大师新作当作一场纸上建筑展，暖纸底如同展墙，实景照片如同展品，编号与图注如同展签
- **Tone**: 克制、考究、有人文温度；致敬而不煽情，专业而不冷峻

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F7F4ED | 暖纸底（展墙），内容页/档案页主背景 |
| Secondary background | #ECE7DB | 深一度纸色，面板/表头/分组底 |
| Primary | #23282E | 深墨蓝炭，标题、发丝线、深色字段 |
| Accent | #AD4E28 | 赭红（terracotta），编号 01–08、关键规则、强调词 |
| Secondary accent | #5B6B73 | 石板灰蓝，次级数据、图注强调、第二系列 |
| Body text | #2A2A26 | 暖墨正文 |
| Secondary text | #66625A | 暖灰，图注/批注/脚注/来源行 |
| Divider | #D8D2C2 | 纸色发丝线、边框、分隔 |

全幅图页叠加文字使用纸白 #F7F4ED（深底/照片上）并以方向性 scrim 保护；照片本身承载主色，文字侧保持安静。

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 编辑衬线（图录标题） | SimSun | Georgia | serif |
| Body | 干净无衬线 | Microsoft YaHei | Arial | sans-serif |
| Data | 数字专用无衬线（lining figures） | Arial | Microsoft YaHei | sans-serif |

- **Title stack**: SimSun, Georgia, serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif
- **Data stack**: Arial, Microsoft YaHei, sans-serif
- **Role rationale**: 衬线标题（SimSun×Georgia）承载图录/编辑气质；无衬线正文（YaHei×Arial）保证投影与阅读清晰；Data 用 Arial lining figures 避免 Georgia 旧式数字，用于关键数据 chips 与大数字。Annotation/Footnote 继承 Body stack。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 24 |
| Cover Title | 64 |
| Page Title | 40 |
| Subtitle | 30 |
| Lead | 28 |
| Data | 48 |
| Annotation | 18 |
| Footnote | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 先看主视觉（实景/大数字）→ 再读命题标题 → 再扫证据 bullets 与数据 chips → 落到底部图注/来源
- **Composition tendency**: 图录式非对称杂志构图；案例页主视觉占主导、文字栏退让；避免机械均分栏；封面/结语全幅出血，案例页大图+侧栏，综合页三栏分组，档案页表格
- **Cross-page continuity**:  recurring 章节编号 01–08 + kicker + 底部图注/页码；案例页统一"建筑师·作品"标题语法与数据 chips；结语静水呼应安藤屋顶水面（matched framing）
- **Spacing posture**: variable by page rhythm——封面/结语 breathing 大留白，案例页 moderate，档案/综合 dense
- **Spacing anchors**: page margin 64px, block gap 24px, column gutter 32px, corner radius 4px, body leading 36px

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/map-pin | 地点/城市数据 chip |
| tabler-outline/calendar | 启用/通车/开幕时间 chip |
| tabler-outline/ruler | 面积/长度/规模 chip |
| tabler-outline/coin | 造价 chip |
| tabler-outline/users | 座位/容量 chip |
| tabler-outline/award | 普利兹克获奖年份标识 |
| tabler-outline/tree | 本土/自然/猴面包树语义 |
| tabler-outline/wind | 自然通风语义 |
| tabler-outline/hourglass | 时间深耕/20年语义 |
| tabler-outline/building-bridge | 桥梁/基建语义 |
| tabler-outline/sun | 光影/采光语义 |
| tabler-outline/building | 美术馆/建筑语义 |
| tabler-outline/droplet | 水/屋顶水面语义 |
| tabler-outline/quote | 结语/命题引言 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P12 | table | record_table | 8 座新作档案速查表（编号/建筑师·普奖年/作品/地点/启用/关键数据） |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 640.jpg | 1080×810 | 1.33:1 | P03 安藤临河鸟瞰次图 | Photo | #P3-11 asymmetric collage | adaptive | user | Existing | 苏州H+美术馆临河而立鸟瞰：白色几何体量嵌入姑苏老城河道与绿树肌理；图源H+美术馆；保留建筑与河道关系 | none | local |
| 640_1.jpg | 667×937 | 0.71:1 | P03 安藤内部竖幅次图 | Photo | #P1-12 framed figure | adaptive | user | Existing | 美术馆内部清水混凝土柱墙与顶部天光，极简静谧；图源H+美术馆；竖幅保留混凝土肌理与光缝 | none | local |
| 640_2.jpg | 685×514 | 1.33:1 | P03 屋顶水面主图；P13 结语静水主视觉 | Photo | #P1-02 side image + #P1-01 full-bleed | adaptive | user | Existing | 屋顶水面倒影天空与绿苹果雕塑，宁静空灵；图源H+美术馆；保留水面倒影与雕塑焦点 | none | hero_page |
| 640_3.jpg | 1080×810 | 1.33:1 | P04 冰球馆外部主图 | Photo | #P1-02 side image | adaptive | user | Existing | 米兰圣朱利亚冰球馆外部：弧形金属环带立面与人群尺度；图源David Chipperfield Architects；保留环带与入口人群 | none | local |
| 640_4.jpg | 640×400 | 1.60:1 | P02 时间轴冰球馆缩略图 | Photo | #P3-15 image-navigation thumbnail | adaptive | user | Existing | 场馆整体椭圆形态效果图；图源David Chipperfield Architects；小图保留椭圆轮廓 | none | local |
| 640_5.jpg | 800×533 | 1.50:1 | P04 古罗马剧场对照图 | Photo | #P3-03 comparison | adaptive | user | Existing | 古罗马圆形剧场石砌看台（历史原型对照）；图源Unsplash；保留看台弧形与石砌肌理 | none | local |
| 640_6.jpg | 1024×1365 | 0.75:1 | P04 立面竖幅细节 | Photo | #P1-12 framed figure | adaptive | user | Existing | 场馆立面金属环带近景竖幅；图源David Chipperfield Architects；保留环带层叠与玻璃腰线 | none | local |
| 640_7.jpg | 960×640 | 1.50:1 | P05 淡江大桥日景主图 | Photo | #P1-02 side image | adaptive | user | Existing | 淡江大桥日景：单塔斜拉横跨淡水河口；图源Zaha Hadid Architects摄影Paddy Chao；保留主塔与桥面全线 | none | local |
| 640_8.jpg | 960×640 | 1.50:1 | P05 拉索结构次图 | Photo | #P1-12 framed figure | adaptive | user | Existing | 淡江大桥主塔与扇形拉索结构概览，远山背景；图源Zaha Hadid Architects摄影Paddy Chao；保留拉索扇形 | none | local |
| 640_9.jpg | 831×554 | 1.50:1 | P01 封面全幅主视觉；P05 日落次图 | Photo | #P1-01 full-bleed + #M2-01 scrim | adaptive | user | Existing | 淡江大桥日落：金色夕阳悬于主塔之后，水面金光；图源Zaha Hadid Architects摄影Paddy Chao；封面fill-crop保留主塔与落日焦点，左下scrim保护标题 | none | hero_page |
| 640_10.jpg | 1080×652 | 1.66:1 | P06 嘉艺术花瓣入口次图 | Photo | #P1-12 framed figure | adaptive | user | Existing | 上海嘉艺术两片花瓣状曲面与中部入口，暖木格栅；图源Foster + Partners；保留花瓣对称与入口 | none | local |
| 640_11.jpg | 1080×1368 | 0.79:1 | P06 嘉艺术黄昏竖幅主图 | Photo | #P1-02 side image | adaptive | user | Existing | 上海嘉艺术黄昏：有机层叠曲面、暖光与水面倒影；图源Foster + Partners；竖幅保留生长轨迹与倒影 | none | local |
| 640_12.jpg | 1080×809 | 1.33:1 | P07 新美术馆扩建前街景 | Photo | #P3-03 before/after | adaptive | user | Existing | 扩建前街景：SANAA白色堆叠体块主楼与城市肌理；图源OMA摄影Dean Kaufman；保留主楼体块与街道 | none | local |
| 640_13.jpg | 1080×921 | 1.17:1 | P07 新美术馆扩建后街景 | Photo | #P3-03 before/after | adaptive | user | Existing | 扩建后街景：白色主楼+OMA新翼角部衔接；图源OMA摄影Jason O'Rear；保留新旧体块衔接 | none | local |
| 640_14.jpg | 1080×608 | 1.78:1 | P02 时间轴新美术馆缩略图 | Photo | #P3-15 image-navigation thumbnail | adaptive | user | Existing | 新美术馆体块模型：白色 foam 体块与手置蓝色新翼；图源OMA；小图保留体块模型 | none | local |
| 640_15.jpg | 1080×896 | 1.21:1 | P07 新美术馆内部次图 | Photo | #P1-12 framed figure | adaptive | user | Existing | 美术馆内部：绿色半透明玻璃中庭与树干、自动扶梯；图源OMA摄影Jason O'Rear；保留中庭绿意与树干 | none | local |
| 640_16.jpg | 1080×720 | 1.50:1 | P08 LACMA鸟瞰主图 | Photo | #P1-02 side image | adaptive | user | Existing | LACMA格芬画廊鸟瞰：低平水平体量横跨威尔希尔大道、城市肌理；图源Archdaily摄影Iwan Baan；保留水平方舟与城市关系 | none | local |
| 640_17.jpg | 1080×608 | 1.78:1 | P08 LACMA外观次图 | Photo | #P1-12 framed figure | adaptive | user | Existing | 格芬画廊外观：混凝土亭子曲面屋檐与玻璃、前广场雕塑；图源Archdaily摄影Iwan Baan；保留亭子与屋檐 | none | local |
| 640_18.jpg | 1080×720 | 1.50:1 | P08 LACMA内部次图 | Photo | #P1-12 framed figure | adaptive | user | Existing | 格芬画廊内部：环绕曲面玻璃窗与混凝土顶、展厅空间；图源Archdaily摄影Iwan Baan；保留曲面玻璃与天光 | none | local |
| 640_19.jpg | 1080×608 | 1.78:1 | P09 古根海姆鸟瞰次图 | Photo | #P1-12 framed figure | adaptive | user | Existing | 阿布扎比古根海姆鸟瞰效果图：白色帆状体块与 waterfront；图源Gehry Partners；保留帆形体块群 | none | local |
| 640_20.jpg | 1080×607 | 1.78:1 | P09 古根海姆黄昏主图 | Photo | #P1-02 side image | adaptive | user | Existing | 古根海姆黄昏水岸效果图：锥体与帆面、暖光；图源Gehry Partners；保留锥体帆面与水面 | none | local |
| 640_21.jpg | 1000×1000 | 1.00:1 | P09 古根海姆曲面细部方形图 | Photo | #P1-12 framed figure | adaptive | user | Existing | 古根海姆曲面细部效果图：锥体、半透明帆面与金色光；图源Gehry Partners；方形保留曲面褶皱 | none | local |
| 640_22.jpg | 818×546 | 1.50:1 | P10 歌德学院院落主图 | Photo | #P1-02 side image | adaptive | user | Existing | 塞内加尔歌德学院院落：红土砖建筑与核心猴面包树、绿茵；图源Archdaily摄影Iwan Baan；保留猴面包树与土砖建筑 | none | local |
| 640_23.jpg | 630×944 | 0.67:1 | P10 夯土屏风竖幅次图 | Photo | #P1-12 framed figure | adaptive | user | Existing | 歌德学院穿孔夯土砖"屏风"墙、暖光与挑檐；图源Archdaily摄影Iwan Baan；竖幅保留砖屏风采光 | none | local |
| 640_24.jpg | 980×654 | 1.50:1 | P10 内部图书空间次图 | Photo | #P1-12 framed figure | adaptive | user | Existing | 歌德学院内部图书空间：圆形顶灯、书架与阅读人群、暖砖；图源Archdaily摄影Iwan Baan；保留阅读场景与顶灯 | none | local |

## IX. Content Outline

### Part 1: 开篇

#### Slide 01 - 封面：2026普利兹克大师季

- **Audience move**: 陌生 → 被"8座新作/8种深耕"钩住，建立对大师季的期待
- **Relationships**: none
- **Cover impact**:  binding 钩子="2026年，8位普利兹克奖大师的新作不约而同揭幕——从苏州河畔到沙漠腹地"；主视觉=淡江大桥日落(640_9)全幅。Composition Reference: 全幅日落大桥，左下标题区以方向性 scrim 保护，kicker+主副标题+引子。
- **Title**: 2026 普利兹克大师季
- **Core message**: 8座新作，8种深耕——读懂顶级建筑师的思考与坚守
- **Content**:
  - kicker：建筑美学专题分享
  - 主标题：2026 普利兹克大师季
  - 副标题：8座新作，8种深耕
  - 引子：从苏州河畔到沙漠腹地，读懂顶级建筑师的思考与坚守
- **Images**: 640_9.jpg（全幅主视觉）

#### Slide 02 - 导览：2026大师季启用时间轴

- **Audience move**: 无全局 → 建立全年地图，知道 8 座作品何时何地启用
- **Relationships**: order（8座按2026启用时间排序；6座有明确月份，2座仅年份）；membership（8座同属2026大师季）
- **Composition**: Reference——8 卡导航网格（2行×4列，#P3-15），按分享顺序 01–08 排列；每卡含编号 badge+缩略图+作品+建筑师+城市·启用时间；底部图源行。启用集中于 1–5 月作为 lead 提示。
- **Title**: 2026 大师季 · 8座新作导览
- **Core message**: 8位普利兹克奖得主新作导览，启用集中于2026年1–5月（另有冬奥场馆与预计开幕各1座）
- **Content**:
  - 01月 苏州H+美术馆 · 安藤忠雄 · 苏州（缩略640_2）
  - 03月21日 纽约新美术馆扩建 · OMA×SANAA · 纽约（缩略640_14）
  - 04月 上海嘉艺术 · 福斯特 · 上海（缩略640_11）
  - 04月 塞内加尔歌德学院 · 凯雷 · 达喀尔（缩略640_22）
  - 05月04日 LACMA格芬画廊 · 卒姆托 · 洛杉矶（缩略640_16）
  - 05月12日 淡江大桥 · 扎哈 · 淡水河口（缩略640_9）
  - 2026冬奥 米兰圣朱利亚冰球馆 · 奇普菲尔德 · 米兰（月份未公布，缩略640_4）
  - 2026预计 阿布扎比古根海姆 · 盖里 · 阿布扎比（预计开幕，缩略640_20）
- **Images**: 640_2.jpg, 640_4.jpg, 640_9.jpg, 640_11.jpg, 640_14.jpg, 640_16.jpg, 640_20.jpg, 640_22.jpg（8 缩略）

### Part 2: 8座新作

#### Slide 03 - 安藤忠雄 · 苏州H+美术馆

- **Audience move**: 好奇 → 理解"混凝土诗×江南园林"的融合与回游叙事
- **Relationships**: contrast（混凝土冷峻vs光线温柔；几何秩序vs园林自由）；link（屋顶水空间→完整空间叙事）
- **Composition**: Reference——屋顶水面大图主导，临河鸟瞰+内部竖幅小图侧列，右侧文字栏+数据chips。
- **Title**: 安藤忠雄 · 苏州H+美术馆
- **Core message**: 在江南园林里写一首混凝土诗——以"立体园林—回游性"让建筑归于自然
- **Content**:
  - 安藤忠雄（1995年普利兹克奖）；2026年1月开馆于苏州姑苏区上塘河畔
  - 标志性清水混凝土肌理，纯粹几何线条+光影留白，静谧空灵
  - 核心"立体园林—回游性"：借园林"有限空间创造深度/设计视线与步行体验/以水和光传递时间"
  - 屋顶以水为主题：穿行城市→回游建筑内部→抵达面向天空与水的场所，完整空间叙事
  - 东方美学×西方现代主义对话；"让建筑归于自然，让艺术治愈人心"
  - 数据chips：苏州·姑苏区 / 2026.01开馆 / 清水混凝土
- **Images**: 640_2.jpg（主）, 640.jpg, 640_1.jpg

#### Slide 04 - 戴卫·奇普菲尔德 · 米兰圣朱利亚冰球馆

- **Audience move**: 好奇 → 理解"千年竞技场现代回响"的克制秩序与公共性
- **Relationships**: contrast（古罗马圆形剧场vs当代椭圆场馆）；link（历史原型→当代语汇）
- **Composition**: Reference——古今对照（场馆外部+罗马剧场）为主，立面竖幅细节次图，文字栏+数据chips。
- **Title**: 戴卫·奇普菲尔德 · 米兰圣朱利亚冰球馆
- **Core message**: 以极致克制与精确，让公共建筑服务人、融入城市——千年竞技场的现代回响
- **Content**:
  - 戴卫·奇普菲尔德（2023年普利兹克奖）；为2026米兰-科尔蒂纳丹佩佐冬奥会设计，本届唯一新建永久场馆
  - 可容纳16,000名观众的椭圆形场馆，呼应米兰古罗马圆形剧场经典形态
  - 外立面三道金属环带+层间玻璃腰线，LED灯带将立面转为城市尺度动态屏幕
  - 兼顾大型赛事/公众运动/文化展演；通透布局+柔和光影消解厚重感
  - 极简秩序美学：规整结构、温润材质、均衡比例；功能与美学最优平衡
  - 数据chips：16,000座 / 2026冬奥 / 三道金属环带
- **Images**: 640_3.jpg（主）, 640_5.jpg（古罗马对照）, 640_6.jpg

#### Slide 05 - 扎哈·哈迪德遗作 · 淡江大桥

- **Audience move**: 好奇 → 感受"跨越江河的流动态势"与遗作的生命力
- **Relationships**: contrast（硬朗结构vs柔和线条）；order（方案调整→技术攻坚→近100%还原）
- **Composition**: Reference——大幅日景/日落主视觉+拉索结构细节，文字精简（breathing）。
- **Title**: 扎哈·哈迪德遗作 · 淡江大桥
- **Core message**: 永不设限、突破边界——以近100%还原度把理想化设计呈现于世
- **Content**:
  - 2004年普利兹克奖得主扎哈·哈迪德生前所属事务所设计；2026年5月12日通车
  - 全长920米单塔不对称斜拉桥，全球同类型跨度最长
  - 流畅曲线+解构造型，颠覆传统桥梁刻板形态；宛若翩翩舞者横跨淡水河口
  - 历经多次方案调整与技术攻坚，近100%还原度
  - 工程力学×先锋美学；大师已逝，思想仍延续生命力
  - 数据chips：920m / 2026.05.12通车 / 单塔不对称斜拉
- **Images**: 640_7.jpg（主）, 640_8.jpg, 640_9.jpg

#### Slide 06 - 诺曼·福斯特 · 上海嘉艺术

- **Audience move**: 好奇 → 感受"钢铁花瓣"有机生长与三重体验
- **Relationships**: order（扎根地面→向天空延展）；link（自然采光+河畔景致→观展观景观城）
- **Composition**: Reference——黄昏竖幅主视觉+花瓣入口次图，诗意留白（breathing）。
- **Title**: 诺曼·福斯特 · 上海嘉艺术
- **Core message**: 苏州河畔绽放的钢铁花瓣——高技派外壳下，古典人文精神以现代材料重生
- **Content**:
  - 诺曼·福斯特（1999年普利兹克奖）及团队设计；2026年4月揭幕于上海普陀区苏州河畔，"普陀新地标"
  - 非传统白盒子，像城市中缓慢生长的生命体；有机感外立面+内部结构
  - 模拟花朵扎根地面、向天空延展的生长轨迹，"由内而外"结构美学→舒展花瓣立面
  - 最大限度引入自然采光与河畔景致，"观展、观景、观城"三重体验
  - 数据chips：上海·普陀 / 2026.04 / 花瓣立面
- **Images**: 640_11.jpg（主）, 640_10.jpg

#### Slide 07 - OMA × SANAA · 纽约新美术馆扩建

- **Audience move**: 好奇 → 理解"双强联动、新旧共生"的迭代逻辑
- **Relationships**: contrast（扩建前vs扩建后；OMA先锋解构vs SANAA轻盈通透）；link（新翼↔主楼无缝衔接）
- **Composition**: Reference——扩建前后对比 diptych 为主，内部次图，文字栏+数据chips。
- **Title**: OMA × SANAA · 纽约新美术馆扩建
- **Core message**: 新旧建筑共生、传统与先锋碰撞——当代建筑"迭代更新、兼容并蓄"
- **Content**:
  - 2026年3月21日向公众开放；耗资8200万美元，总面积60,000平方英尺（约5574㎡）
  - 新翼由2000年得主雷姆·库哈斯领衔OMA完成；原主楼由2010年得主妹岛和世、西泽立卫的SANAA完成
  - OMA先锋解构×SANAA轻盈通透碰撞交融，为百年美术馆注入活力
  - 新翼与标志性主楼无缝衔接，极大拓展展示空间
  - 摒弃封闭格局：通透立面、错落空间、开放布局打破内外壁垒，城市街景与艺术空间相互渗透
  - 年轻化、国际化设计语言适配当代艺术多元表达
  - 数据chips：$82M / 5574㎡ / 2026.03.21
- **Images**: 640_12.jpg（扩建前）, 640_13.jpg（扩建后）, 640_15.jpg

#### Slide 08 - 彼得·卒姆托 · LACMA大卫·格芬画廊

- **Audience move**: 好奇 → 理解"20年打磨的艺术方舟"与平等共生
- **Relationships**: order（20年反复打磨→落成）；contrast（取代4座分散建筑→1座水平方舟）；membership（7个混凝土亭子）
- **Composition**: Reference——鸟瞰主视觉+外观/内部次图，大数字"20年"锚点，文字栏+数据chips。
- **Title**: 彼得·卒姆托 · LACMA大卫·格芬画廊
- **Core message**: 20年打磨的诗意艺术方舟——建筑是场所的诗意容器，让艺术与洛杉矶天空对话
- **Content**:
  - 彼得·卒姆托（2009年普利兹克奖）；2026年5月4日对公众开放
  - 耗资7.24亿美元，总建筑面积347,600平方英尺（约32293㎡）；历经20年反复打磨
  - 低平舒展水平线条横跨威尔希尔大道上方，取代原有4座分散建筑，"悬浮于城市之上的艺术方舟"
  - 清水混凝土核心材质，7个极简混凝土亭子错落排布，下方留开阔公共空间（餐饮/展厅/公共活动）
  - 打破层级化格局，摒弃艺术品等级划分，古典与当代艺术平等共生、自由对话
  - 通透环绕玻璃窗消解城市与展馆边界，光影/建筑/艺术/城市融为一体
  - 数据chips：$724M / 32293㎡ / 20年 / 7个亭子
- **Images**: 640_16.jpg（主）, 640_17.jpg, 640_18.jpg

#### Slide 09 - 弗兰克·盖里 · 阿布扎比古根海姆博物馆

- **Audience move**: 好奇 → 感受"解构主义绝唱"的致敬与震撼
- **Relationships**: order（近20年心血→生命尾声收官）；contrast（传统博物馆规整vs解构曲面）
- **Composition**: Reference——黄昏渲染主视觉+曲面细部方形图，致敬语气（breathing）。
- **Title**: 弗兰克·盖里 · 阿布扎比古根海姆博物馆
- **Core message**: 沙漠中的解构主义绝唱——"建筑无边界、创意无极限"的终极诠释
- **Content**:
  - 弗兰克·盖里（1989年普利兹克奖）2025年12月逝世；最后巨型遗作预计2026年正式开幕
  - 标志性大体块碰撞+解构语言：不规则曲面、灵动褶皱、冲击力几何形态，打破传统博物馆规整肃穆
  - 针对沙漠极端气候量身打造先进遮阳与隔热系统
  - 金属外立面随日光流转变换肌理，形态随视角改变不断变化
  - 倾注近20年心血，为当代艺术在古老中东寻得震撼心灵的安身之所；解构主义收官之作
  - 数据chips：2026预计开幕 / 近20年 / 遮阳隔热系统
- **Images**: 640_20.jpg（主）, 640_19.jpg, 640_21.jpg

#### Slide 10 - 迪埃贝多·弗朗西斯·凯雷 · 塞内加尔歌德学院

- **Audience move**: 好奇 → 理解"夯土砖屏风、扎根乡土"的人文坚守
- **Relationships**: link（猴面包树→核心院落）；contrast（本土材料vs全球同质化）；link（自然通风→摆脱空调）
- **Composition**: Reference——院落猴面包树主视觉+夯土屏风竖幅/内部次图，文字栏+数据chips。
- **Title**: 迪埃贝多·弗朗西斯·凯雷 · 塞内加尔歌德学院
- **Core message**: 扎根土地、温暖人心——顺应自然而非与之对抗的人文坚守
- **Content**:
  - 凯雷（2022年普利兹克奖）；2026年4月在达喀尔开幕
  - 将象征生命的猴面包树置于核心院落；本土压制土砖构筑主体，自然通风系统摆脱传统空调依赖
  - "顺应自然，而非与之对抗"的设计哲学
  - 出生非洲，坚持以本土材料与可持续建造服务社区；扎根非洲地域文化与自然环境
  - 兼顾节能、通风、采光；空间开放包容，承担文化交流/教育传播/艺术展演，连接社区、服务民众
  - 在全球建筑日趋同质化当下，证明顶级建筑是扎根土地、温暖人心的人文坚守
  - 数据chips：达喀尔 / 2026.04 / 本土夯土砖 / 自然通风
- **Images**: 640_22.jpg（主）, 640_23.jpg, 640_24.jpg

### Part 3: 综合与留存

#### Slide 11 - 综合：8种深耕 · 三种坚守

- **Audience move**: 8个案例 → 抽象出共通精神，接受核心判断
- **Relationships**: membership（8座归入3组，编辑解读）；contrast（三种深耕路径）
- **Composition**: Reference——三栏分组信息图，每组列作品+一句精髓，底部核心判断横贯。
- **Title**: 8种深耕 · 三种坚守
- **Core message**: 极致耐心、本土人文、突破边界——所有传世经典皆源于日复一日的坚守
- **Content**:
  - 时间的耐心（对抗时代浮躁）：卒姆托·LACMA（20年）/ 盖里·古根海姆（近20年）
  - 土地的温度（扎根本土人文）：凯雷·歌德学院（本土夯土）/ 安藤·H+美术馆（江南园林）
  - 边界的突破（先锋与当代转译）：扎哈·淡江大桥（解构曲线）/ OMA×SANAA·新美术馆（新旧共生）/ 福斯特·嘉艺术（有机花瓣）/ 奇普菲尔德·冰球馆（历史原型当代转译）
  - 收束：2026大师季不仅是全球美学盛宴，更让人明白——所有传世的经典，皆源于日复一日的坚守，源于对空间、自然、人文的极致敬畏与深度思考
- **Images**: none

#### Slide 12 - 档案速查：8座新作一览

- **Audience move**: 现场听过 → 会后可快速查阅全部作品关键信息
- **Relationships**: membership（8条记录同属2026大师季）；order（按编号01–08）
- **Title**: 档案速查 · 8座新作一览
- **Core message**: 8座作品的建筑师/普奖年/地点/启用/关键数据速查
- **Content**:
  - native record table（8行×6列）：编号 | 建筑师(普奖年) | 作品 | 地点 | 启用 | 关键数据
  - 01 安藤忠雄(1995) 苏州H+美术馆 苏州·姑苏区 2026.01 清水混凝土·立体园林
  - 02 奇普菲尔德(2023) 米兰圣朱利亚冰球馆 米兰 2026冬奥 16,000座·三道环带
  - 03 扎哈·哈迪德(2004) 淡江大桥 淡水河口 2026.05.12 920m·单塔斜拉
  - 04 福斯特(1999) 上海嘉艺术 上海·普陀 2026.04 花瓣立面·三重体验
  - 05 OMA×SANAA(2000/2010) 纽约新美术馆扩建 纽约 2026.03.21 $82M·5574㎡
  - 06 卒姆托(2009) LACMA格芬画廊 洛杉矶 2026.05.04 $724M·32293㎡·20年
  - 07 盖里(1989) 阿布扎比古根海姆 阿布扎比 2026预计 近20年·遮阳隔热
  - 08 凯雷(2022) 塞内加尔歌德学院 达喀尔 2026.04 夯土砖·自然通风
  - 底部来源行：原文《2026"普利兹克奖大师季"：8座新作，8种深耕》（公众号·孙琬童）；参考《12座艺术新地标…》(丹尼尔先生)、《上海新开一座绝美艺术馆…》(一条艺术)
- **Visualization**: table/record_table（key=works-archive）
- **Native-ready**: works-archive=yes
- **Images**: none

#### Slide 13 - 结语：日复一日的坚守

- **Audience move**: 认同 → 情感落点，愿意回看与分享
- **Relationships**: none
- **Closing impact**: binding takeaway="所有传世的经典，皆源于日复一日的坚守，源于对空间、自然、人文的极致敬畏与深度思考。" 主视觉=安藤屋顶水面(640_2)宁静呼应。Composition Reference: 全幅静水+中央takeaway，scrim保护。
- **Title**: 结语 · 日复一日的坚守
- **Core message**: 所有传世的经典，皆源于日复一日的坚守
- **Content**:
  - 引导：2026这场普利兹克大师新作季，不仅是一场全球美学盛宴，更让我们明白——
  - takeaway：所有传世的经典，皆源于日复一日的坚守，源于对空间、自然、人文的极致敬畏与深度思考
  - 落款：建筑美学专题分享 · 2026普利兹克大师季
- **Images**: 640_2.jpg（全幅静水）
- **Motion suggestion**: 与 P03 屋顶水面 matched framing 呼应（C3-01），Morph 候选

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 由最终 SVG 与原文提炼撰写；每页含开场衔接、命题展开、关键数据口播、图注/图源说明与过渡；事实与数字以原文为准，不引入外部claim；结语三组"坚守"标注为编辑解读
- **Total duration**: 约 28–32 分钟（13 页，案例页约 2–3 分钟/页）
- **Notes style**: conversational + evocative（showcase×narrative：短句、有画面感、设问与衔接，让视觉做功）
- **Presentation purpose**: 以 8 座新作为线索呈现各家美学语言，提炼共通"深耕"精神并落地核心判断；兼顾现场感染力与会后独立查阅