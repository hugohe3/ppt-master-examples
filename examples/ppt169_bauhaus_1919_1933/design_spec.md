<!-- ppt-master-schema: design-spec/v1 -->
# 包豪斯 1919–1933 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | bauhaus_1919_1933_v2_ppt169 |
| Canvas Format | ppt169 (1280×720) |
| Page Count | 13 |
| Primary Language | zh-CN |
| Target Audience | 对设计史感兴趣的大众与设计专业学生：听过“包豪斯”这个词，熟悉现代家具与无衬线字体的样子，但不清楚学校本身的时间线、制度、人物、代表作与流散史 |
| Communication Intent | 先讲清一所学校的来龙去脉（1919 宣言、三地十四年与三任校长），再拆解它真正的发明——预备课程与工坊双导师制、核心人物档案，用四件代表作品让“艺术×工业”的方法可见，最后说明 1933 年被迫关闭后方法如何随流散延续为现代设计的通用语法 |
| Desired Audience Outcome | 听众能说出魏玛→德绍→柏林三阶段与年份以及三任校长任期，说出预备课程与双导师制如何运作，能把德绍校舍、MT8 台灯、B3 钢管椅、通用字体与教学方法联系起来，并知道关闭后理念经由谁、去了哪里且延续了多久 |
| Core Message / Ask / Action | 包豪斯只存在了 14 年、三易其址，但它把“造型教育 + 工坊生产”变成了一套可迁移的方法；1933 年的关闭反而让这套方法随师生流散，在新院校与城市里延续出比本体更长的生命 |
| Delivery Context | 主要为讲者主导的 25 分钟设计史讲座/课堂；次要为会后独立翻阅、可在 PowerPoint 中直接编辑图表/表格并体验交互动画的专题档案讲义 |
| Artifact Afterlife | 作为设计史专题讲义与 ppt-master v6.11.0 标杆示例留存，事实、图片来源、馆藏链接均须可追溯且原生可编辑 |
| Reading Mode | balanced |
| Content Strategy | balanced：以叙事弧重组已验证研究档案，保留全部事实与出处，绝不引入研究文件之外的虚构数字 |
| Design Style | 设计史档案册（custom）：暖白纸本编辑排版 + 编辑式摄影裁切，以包豪斯基本形（圆、方、三角）作页面场与图片窗口，配原生可编辑图表、细线档案表与 Office 预设几何图形 |
| AI Image Acquisition Path | auto（复用既有已生成的 `workshop_scene.jpg`，本轮不新调用 AI 生图） |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction（任务书：13 页完整简体中文讲者备注 `notes/total.md` 与分拆文件） |
| Custom Animations | enabled — explicit user instruction（任务书：≥4 处跨页 Morph、方向擦除/淡入、强调、`after_effect: dim` 与 `trigger_shape` 点击交互） |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-11 |

- **Confirmation provenance**: 用户将 Stage 1 与 Stage 2 确认门明确委派给执行代理；Stage 1 选 `free_design`（无模板意图、无 workspace root，默认 3 阶段 Default 管线），不启动 Confirm UI，无 UI 回执。Stage 2 三个候选方向：① 设计史档案册（选中）——延续 `ppt169_bauhaus_1919_1933` 暖白纸本展览图录基因，将三地十四年与流散延续升级为原生图表、工坊与人物升级为细线语义表、几何母题升级为 Office 预设图形、结语接入官方馆藏超链接并配全谱系原生动效；② 构成主义暗场——墨黑全底与粗几何块、vintage-poster 渲染，放弃：暗场压低历史照片与纸本印刷温度；③ 现代导览图板——高对比双栏信息板与扁平插画、minimalist-swiss 渲染，放弃：过于冷峻，削弱档案图录的叙事节奏。选①理由：完整承袭原版展览图录视觉基因，同时无痕融入 v6.11.0 原生图表、原生表格、预设几何、超链接与全谱系交互动效。

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 64 px left/right, 56 px top, 48 px bottom |
| Content Area | x 64–1216, y 56–672 |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: narrative, instructional
- **Mode Behavior**: 整体走叙事弧——1919 年宣言（起）→ 三地十四年（展开）→ 方法：预备课程、工坊双导师制与关键人物（核心讲解，按 instructional 先基础课、再工坊、再人物拆解）→ 四件代表作品作为方法的证据 → 1933 年被迫关闭（转折）→ 流散延续与结语（解决）；标题写成推进的判断句，方法与档案页使用规整并列结构与细线表格便于对照。
- **Visual style**: custom
- **Visual Style References**: editorial, photo-editorial
- **Visual Style Behavior**: 暖白纸本底色上的展览图录编辑排版：细规则线、栏线、小号大写编号 kicker、大号年份数字（Arial Black）锚定页面；照片做编辑式裁切——放进圆/方/三角窗口、跨越栏线、或以满版铺底（P07）与暗场页（P11）打断节奏；包豪斯基本形（圆、方、三角）作为页面场、图片遮罩与 Office 预设几何锚点出现，每页至多一个主形，朱红只给每页唯一焦点，绝不散布成彩色几何贴纸；零阴影、零圆角 SaaS 卡片，层次靠规则线粗细、纸面色阶与留白建立。
- **Theme**: 设计史专题展览图录——像一本印刷精良的包豪斯档案馆藏画册
- **Tone**: 冷静、精确、克制、带一点暖纸印刷品的温度

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F2EEE5 | 暖白纸本主底 |
| Secondary background | #E4DDCF | 次级纸面、展台基本形底、表头/分带次级底、图注区 |
| Primary | #161616 | 墨黑：标题、粗规则线、表头底、暗场页底（P11）、双色调暗部 |
| Accent | #C23B22 | 朱红：每页唯一焦点（印章圆、关键节点、对照基准条、核心年份） |
| Secondary accent | #B8862B | 赭黄：克制的次级标记（章节标签、阶段刻度、次级数据系列），用量少于朱红 |
| Body text | #1E1E1C | 正文与表格主要文本 |
| Secondary text | #6B665C | 图注、出处、坐标轴刻度、页码与次级注释 |
| Divider | #BDB5A6 | 细规则线、表格水平细线、栏线 |

### AI Image Strategy

- **Image Rendering**: custom
- **Image Rendering References**: corporate-photo, screen-print
- **Image Rendering Behavior**: 以纪实摄影的真实材质与景深描绘无人工坊场景（corporate-photo 负责光线、景深与材质真实感），整体压成墨黑×纸白双色调并带轻微半调网点与纸纹（screen-print 负责有限色与印刷质感）；安静、空旷、无文字无人物，与历史照片同页并置而不突兀（沿用既有 `workshop_scene.jpg`，本轮不重新生成）。
- **Visual**: 晨光中的空旷工坊——木质织机、金属车床与工作台，双色调印刷质感
- **Mood**: 像展览图录里一张翻拍的旧档案照片：安静、克制、有温度

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 几何无衬线粗体，呼应拜耳的无衬线主张 | Microsoft YaHei | Arial | sans-serif |
| Body | 中性无衬线 | Microsoft YaHei | Arial | sans-serif |
| Display | 海报黑体，用于巨型年份与字母样张 | Microsoft YaHei | Arial Black | sans-serif |
| Quote | 衬线引文，宣言与名句 | SimSun | Cambria | serif |

- **Title stack**: "Microsoft YaHei", Arial, sans-serif
- **Body stack**: "Microsoft YaHei", Arial, sans-serif
- **Display stack**: "Arial Black", "Microsoft YaHei", sans-serif
- **Quote stack**: SimSun, Cambria, serif
- **Role rationale**: Display 让 1919/1933 巨型年份与通用字体小写样张成为视觉锚点；Quote 用衬线与无衬线形成编辑式对照，仅用于宣言引语。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 22 |
| Title | 40 |
| Subtitle | 28 |
| Lead | 26 |
| Table cell | 18 |
| Annotation | 16 |
| Kicker | 15 |
| Footnote | 13 |
| Cover title | 72 |
| Display | 120 |
| Quote | 34 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 编号 kicker（章节+德文副标）→ 判断句主标题 → 核心导语或焦点（年份/图像/图表/档案表/基本形）→ 细线分栏证据与出处
- **Composition tendency**: 不对称编辑栏；照片跨栏或嵌入基本形窗口；数据与档案用无竖线的细线图表与语义表呈现；满版照片页（P07）与墨黑暗场页（P11）打断纸本节奏
- **Cross-page continuity**: 朱红圆作为贯穿母题——封面大红圆（P01）在宣言页缩为印章（P02）；三件代表器物（P08–P10）共用同一左侧“展台”结构，底形由圆 → 方 → 三角平滑 Morph；流散原点朱红圆（P12）在结语页放大为结论主圆（P13）；页脚统一右下角“包豪斯 1919–1933 · NN”与左下角来源栏
- **Spacing posture**: 按页面节奏变化——`dense` 页克制紧凑、`anchor`/`breathing` 页大幅留白
- **Spacing anchors**: page margin 64 px · block gap 32 px · column gutter 40 px · corner radius 0 px · body leading 1.5

## VI. Icon Usage Specification

- **Primary bundled library**: none

| Icon Path | Suitable Scenarios |
| --- | --- |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P03 | chart | stacked_bar_chart | 把魏玛、德绍、柏林三阶段历时（6/7/1 年）与三任校长任期（9/2/3 年）按真实 14 年总长堆叠对照，呈现城市迁移与校长更替不同步 |
| P05 | table | record_table | 对照玻璃画、织造、金属、家具四个工坊的导师配置与代表成果，将双导师制落到可查证的具体工坊档案 |
| P06 | table | record_table | 按校长与教员双段索引 8 位核心人物的任期、校内核心职责与 1933 年后去向 |
| P12 | chart | horizontal_bar_chart | 对比包豪斯本体存续 14 年与流散后四大院校/任教周期（黑山 16 年、哈佛 15 年、乌尔姆 15 年、芝加哥至并入 IIT 12 年）的延续年数 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| dessau_building.jpg | 1920×1497 | 1.28 | 德绍校舍原图（衍生母本，P07 原色满版使用） | Photo | 满版铺底，工坊翼玻璃幕墙居画面右侧，标题与落成日期落在左侧渐变暗区 | adaptive | web | Sourced | Bauhaus Dessau building by Walter Gropius, exterior, workshop wing glass curtain wall and bridge visible, daylight, Wikimedia Commons CC BY-SA 4.0 | none | local |
| dessau_duotone.jpg | 1800×1403 | 1.28 | 封面主视觉：校舍墨黑×纸白双色调衍生图 | Photo | 装入右侧大型方形窗口，朱红大圆压住右下角形成封面钩子 | adaptive | web | Sourced | Derived from dessau_building.jpg; treatment=duotone; 墨黑 #161616 × 纸白 #F2EEE5 | none | local |
| feininger_cathedral.jpg | 1279×1920 | 0.67 | P02 宣言封面木刻《大教堂》 | Artwork | 左侧完整展示木刻原件（不裁切），右侧并列衬线宣言引文与合并事实 | no-crop | web | Sourced | Lyonel Feininger, Cathedral (Kathedrale), woodcut, title page of the Bauhaus Manifesto 1919, Wikimedia Commons / Openverse CC BY-SA 4.0 | none | local |
| workshop_scene.jpg | 1920×1072 | 1.79 | P05 工坊场景氛围图（非历史照片，须明确标注） | Scene | 置入右侧大型矩形编辑窗口，与左侧双导师结构及工坊档案表对照，底部明示“示意场景 · AI 生成，非历史照片” | adaptive | ai | Generated | 空旷的魏玛时代工坊：前景木质织机与纱线，中景金属工坊车床与铜器，晨光从高窗斜射；无人物、无文字、无标识；双色调印刷质感 | none | local |
| mt8_lamp.jpg | 1920×1702 | 1.13 | P08 瓦根菲尔德与尤克尔台灯（MT8） | Product | 置入左侧圆形展台之上，灯罩球体与圆形展台呼应 | adaptive | web | Sourced | Wagenfeld & Jucker table lamp MT8, glass base and metal base museum pair, Wikimedia Commons CC BY-SA 3.0 | none | local |
| wassily_chair.jpg | 1920×1500 | 1.28 | P09 布劳耶 B3 钢管椅（瓦西里椅） | Product | 置入左侧方形展台中央，钢管线条与方形展台边界呼应 | adaptive | web | Sourced | Marcel Breuer Wassily chair B3, chrome tubular steel and black leather, three-quarter view, Wikimedia Commons CC BY-SA 2.0 | none | local |
| tel_aviv_white_city.jpg | 1920×1440 | 1.33 | P12 特拉维夫白城建筑（流散的建筑落点） | Photo | 置入右侧斜切几何窗口，作为流散延续图旁的建筑实证落点 | adaptive | web | Sourced | White City Tel Aviv Bauhaus International Style building, curved balconies, white facade, Wikimedia Commons CC BY 2.5 | none | local |

## IX. Content Outline

### Part 1: 起点

#### Slide 01 - 封面

- **Audience move**: 只把“包豪斯”当成一种现代极简风格 → 意识到它是一所仅存在 14 年的学校
- **Relationships**: 书名/巨型年份区间/“14 年 · 3 座城市 · 3 任校长”钩子并列；校舍双色调图是学校身份的直接证据
- **Composition**: 左侧暖白纸面放 kicker、主标题、1919/朱红横杠/1933 巨型海报黑体年份与副标题钩子；右侧大方窗装入双色调德绍校舍，朱红大圆压住窗口右下角，左上角加极克制的纸本裁切角标
- **Title**: 包豪斯 1919–1933
- **Core message**: 一所只存在 14 年的学校，改变了一个世纪的设计
- **Content**:
  - 顶部标引：设计史专题 · STAATLICHES BAUHAUS
  - 主标题：包豪斯 · 巨型年份 1919 — 1933
  - 副标题：一所学校如何成为现代设计的通用语法
  - 钩子摘要：14 年 · 3 座城市 · 3 任校长
  - 图片署名：德绍校舍 · 图 © JensKunstfreund / Wikimedia / CC BY-SA 4.0
- **Cover impact**: 钩子 =“14 年”与德绍校舍双色调实景；构图为 Reference
- **Images**: dessau_duotone.jpg
- **Motion suggestion**: 右下角朱红大圆在 P02 缩小为宣言页的印章（Morph 候选）
- **Fact IDs**: F004, F005

#### Slide 02 - 1919 宣言

- **Audience move**: 不知道包豪斯为何创办 → 明白它始于一份号召艺术家回到工坊的宣言
- **Relationships**: 宣言引文 ← 封面木刻《大教堂》（link）；萨克森大公美术学院 + 工艺美术学校 → 合并为国立包豪斯（order）
- **Composition**: 左侧完整不裁切展示费宁格木刻《大教堂》，右侧上方放章节标题与衬线宣言大引文（配左括号引导与朱红小圆印章），下方用细线分两条列出 1919.4.1 合并与木刻原题事实
- **Title**: 一切从一句话开始
- **Core message**: 1919 年 4 月 1 日，格罗皮乌斯合并两所学校，宣言号召把一切造型活动导向建筑
- **Content**:
  - 宣言引文：“一切造型活动的最终目标是建筑！”（德文原句：Das Endziel aller bildnerischen Tätigkeit ist der Bau!）
  - 合并 · 1919.4.1：格罗皮乌斯在魏玛合并萨克森大公美术学院与工艺美术学校，创办国立包豪斯
  - 宣言封面：费宁格立体主义木刻《大教堂》，原题《社会主义大教堂》
  - 出处与版权：图 © Francesco Bini / Wikimedia / CC BY-SA 4.0；来源：Wikipedia「Bauhaus」· German History in Documents · MoMA
- **Images**: feininger_cathedral.jpg
- **Motion suggestion**: 承接 P01 朱红圆缩为宣言印章（Morph 端点）；随后引文淡入并轻度强调核心词“建筑”
- **Fact IDs**: F001, F002, F003

#### Slide 03 - 三地十四年

- **Audience move**: 把包豪斯当成静止的时期标签 → 看到它在三座城市与三任校长之间不同步地迁移、承压
- **Relationships**: 魏玛（6 年）→ 德绍（7 年）→ 柏林（1 年）（order）；格罗皮乌斯（9 年）→ 迈耶（2 年）→ 密斯（3 年）（order）；城市分界与校长任期交错重叠（overlap）；政治压力触发三次关键节点（link）
- **Composition**: 顶部标题与核心判断句；中部放置 14 年总长原生水平堆叠条形图（上行三座城市 6+7+1=14 年，下行三任校长 9+2+3=14 年），让 1925/1928/1930/1932 的错位一目了然；下方用三条细线节点条列出 1925、1930、1932 政治转折
- **Title**: 三座城市，十四年
- **Core message**: 每一次搬迁都伴随着政治压力，而校长的更替与城市的更替并不同步
- **Content**:
  - 三座城市历时（共 14 年）：魏玛 1919–1925（6 年）· 德绍 1925–1932（7 年）· 柏林 1932–1933（1 年，实际续办约十个月）
  - 三任校长任期（共 14 年）：格罗皮乌斯 1919–1928（9 年）· 迈耶 1928–1930（2 年）· 密斯 1930–1933（3 年）
  - 政治转折节点：1925 魏玛地方政治变化迁往德绍 · 1930 夏德绍市长黑塞以政治丑闻为由解聘迈耶 · 1932 纳粹党接管安哈尔特州，德绍关闭
- **Visualization**: phases-duration-chart：三座城市（6/7/1 年）与三任校长（9/2/3 年）14 年历时堆叠条形图（0–14 年刻度）
- **Native-ready**: phases-duration-chart=yes
- **Motion suggestion**: 14 年堆叠条形图向右展开，随后三个政治转折节点依次淡入
- **Fact IDs**: F004, F005, F016, F017, F030

### Part 2: 方法

#### Slide 04 - 预备课程

- **Audience move**: 以为包豪斯直接教画图或做家具 → 理解所有学生必须先通过共同的基础课才能进入工坊
- **Relationships**: 预备课程 → 选择工坊进入主课程 → 指向最终目标“建筑”（order & parent）；伊顿（1919–1923）→ 莫霍利-纳吉与阿尔伯斯（1923 年后重写主持）（order & contrast）
- **Composition**: 左侧同心三环图展示“预备课程（外环）→ 工坊主课程（中环）→ 建筑（朱红圆心）”；右侧上方为标题与前提规则，下方安排两个交互点击标签与对应课程阶段细目区（伊顿期 / 1923 年后重写期）及最终指向建筑的收束条
- **Title**: 先上同一门基础课
- **Core message**: 学生必须先通过预备课程才有资格选择工坊；1923 年后课程从伊顿转向莫霍利-纳吉与阿尔伯斯
- **Content**:
  - 入学规则：通过预备课程（Vorkurs）→ 选择工坊进入主课程 → 终极指向“建筑”（Bau）
  - 阶段一（伊顿 · 1919–1923）：创办并主持预备课程，兼任多数工坊形式导师；核心训练含自然与材料研究、色彩与形式理论、古代大师作品分析、写生
  - 阶段二（1923 年后 · 莫霍利-纳吉 + 阿尔伯斯）：伊顿 1923 年离任后，莫霍利-纳吉重写预备课程，并与阿尔伯斯共同主持
  - 图注：示意图按 Bauhaus Kooperation 对预备课程的描述整理，非原始课程图
- **Motion suggestion**: 同心环淡入；右侧两个阶段标签可作为点击触发器，分别揭示伊顿期与 1923 年后重写期的教学细目
- **Fact IDs**: F002, F007, F008

#### Slide 05 - 工坊与双导师

- **Audience move**: 不理解“工坊教学”和普通艺校有何不同 → 看清“形式导师 + 工艺导师”的机制以及四个具体工坊的落实
- **Relationships**: 形式导师（艺术家）+ 工艺导师（工匠）→ 共同主持同一个工坊（membership & link）；玻璃画、织造、金属、家具四工坊构成制度落地的并列实证（membership）；施特尔策尔由 1919 年学生成长为首位女性导师（contrast）；1923 年展览与州资助构成生存条件（link）
- **Composition**: 左侧顶部以精简双框汇流图示说明“形式导师 + 工艺导师 → 同一工坊”，其下放置 4 行细线原生档案表对照玻璃画、织造、金属、家具工坊的人物与成果；右侧放置 `workshop_scene.jpg` 编辑窗口（明确标注 AI 示意、非历史照片）与底部 1923 展览/号角屋注记
- **Title**: 一个工坊，两位导师
- **Core message**: 艺术家负责形式、工匠负责工艺——双导师制把艺术与生产绑在同一张工作台上
- **Content**:
  - 机制图示：形式导师（艺术家，如克利）+ 工艺导师（工匠，如 1923 起阿尔伯斯）→ 同一个工坊
  - 工坊档案表（4 行）：玻璃画工坊（克利 / 阿尔伯斯 1923 起 · 双导师制范例）· 织造工坊（施特尔策尔 1919 入学、1927 青年导师 · 首位获“导师”头衔女性）· 金属工坊（魏玛时期瓦根菲尔德 + 尤克尔 · 1924 春 MT8 台灯）· 家具工坊（德绍时期布劳耶 · 1925–1926 B3 钢管椅）
  - 资助节点：1923 年实验作品展（含号角屋 Haus am Horn）是继续获得州政府资助的条件
  - 图片注记：示意场景 · AI 生成，非历史照片
- **Visualization**: workshops-pairing-table：工坊 × 导师与角色 × 代表成果 4 行细线档案表
- **Native-ready**: workshops-pairing-table=yes
- **Images**: workshop_scene.jpg
- **Motion suggestion**: 双导师机制图示先淡入，随后工坊档案表自上而下展开，1923 展览注记收尾
- **Fact IDs**: F009, F010, F013, F014, F028

#### Slide 06 - 关键人物档案

- **Audience move**: 只零散听过一两个大师名字 → 建立校长与教员的完整名录，把任期、校内职责与 1933 后去向一次对上号
- **Relationships**: 3 位校长与 5 位代表教员分组编排（membership）；按任职与加入年份顺序展开（order）；校内角色 → 1933 年后流散去向（link）
- **Composition**: 顶部主标题配简明图例及 1919–1922 早期阵容注（含费宁格、马克斯、施莱默、康定斯基加入年份）；主视觉为通栏 8 行编辑式细线原生档案表（无竖线、墨黑表头、前 3 行校长用次级纸面轻底区分、后 5 行核心教员落暖白纸面）
- **Title**: 谁在这里教书
- **Core message**: 包豪斯把当时最激进的画家与工匠请进工坊，他们日后又成为全球设计教育的火种
- **Content**:
  - 早期阵容简注：1919 首批教员含伊顿、费宁格、马克斯、格罗皮乌斯；1920 施莱默、克利加入；1922 康定斯基加入
  - 人物档案表（8 行 × 4 列：人物 / 身份与年份 / 校内核心职责 / 离任与 1933 后去向）：
    1. 格罗皮乌斯 · 校长 1919–1928 · 创办学校，主持迁校与德绍校舍设计 · 1934 赴英；1937–1952 哈佛设计研究生院
    2. 迈耶 · 校长 1928–1930 · 接任第二任校长 · 1930 年夏被德绍市长以政治丑闻解聘
    3. 密斯·凡德罗 · 校长 1930–1933 · 接任第三任校长，主持柏林续办约十个月 · 1937/38 赴美，主持阿穆尔理工（后并入 IIT）
    4. 伊顿 · 教员 1919–1923 · 首批教员，创办预备课程并任多工坊形式导师 · 1923 年离任
    5. 克利 · 教员 1920 加入 · 画家进工坊，任玻璃画工坊形式导师 · 与康定斯基（1922 加入）构成核心造型教学
    6. 莫霍利-纳吉 · 教员 1923 起 · 重写预备课程，与阿尔伯斯共同主持 · 1937 创办芝加哥新包豪斯（1949 并入 IIT）
    7. 阿尔伯斯 · 教员 1923 起 · 1920 入学；玻璃画工艺导师，共同主持预备课程 · 1933 黑山学院至 1949；1950 主持耶鲁设计系
    8. 施特尔策尔 · 青年导师 1927–1931 · 1919 入学；织造工坊首位获“导师”头衔女性 · 1931 年在政治压力下被迫辞职
- **Visualization**: masters-roster-table：8 位核心校长与教员档案表（人物、身份与年份、校内职责、去向）
- **Native-ready**: masters-roster-table=yes
- **Motion suggestion**: 人物档案表自上而下顺滑显现，早期阵容注记随后补充
- **Fact IDs**: F001, F005, F006, F007, F008, F009, F011, F016, F017, F021, F022, F023, F024, F028

### Part 3: 作品

#### Slide 07 - 德绍校舍

- **Audience move**: 把德绍校舍当作一张普通的现代建筑照片 → 读懂它本身就是学校把功能与材料摊开呈现的宣言
- **Relationships**: 动工（1925.9）→ 封顶（1926.3.21）→ 落成（1926.12.4）（order）；工坊翼、普雷勒楼、桥楼三部分构成完整校舍功能体系（membership）
- **Composition**: 满版 `dessau_building.jpg` 照片铺底打断纸本节奏；左侧墨黑渐变遮罩承载白色标题、三组动工/封顶/落成日期与三部分功能解说；右侧玻璃幕墙位置加一枚朱红精简标注指向工坊翼
- **Title**: 校舍本身就是宣言
- **Core message**: 1926 年落成的德绍校舍把玻璃幕墙、钢与功能分区变成了可以走进去的教材
- **Content**:
  - 营造节点：1925.9 动工 · 1926.3.21 封顶 · 1926.12.4 落成（格罗皮乌斯设计）
  - 功能分区：工坊翼（贯通三层的玻璃幕墙）· 普雷勒楼（五层，28 间师生起居工作室）· 桥楼（行政与格罗皮乌斯的建筑事务所）
  - 遗产注记：1996 年列入世界遗产名录
  - 图片版权：图 © JensKunstfreund / Wikimedia / CC BY-SA 4.0
- **Images**: dessau_building.jpg
- **Motion suggestion**: 营造日期组先淡入，随后建筑分区说明与玻璃幕墙标注依次显现
- **Fact IDs**: F011, F012, F027

#### Slide 08 - MT8 台灯

- **Audience move**: 把经典台灯看成单纯极简设计 → 看出它是球、柱、圆三种基本形的组合，也看到工业化理想在 1924 年的第一次碰壁
- **Relationships**: 球形灯罩 · 圆柱灯杆 · 圆形底座（membership）；工业化批量理想 vs 1924 年仍靠手工组装的现实（contrast）
- **Composition**: 作品展台结构①：左侧大型圆形次级纸面展台承托 `mt8_lamp.jpg`（含左右两版图注与版权）；右侧为标题、4 行细线器物档案卡与底部“球 · 柱 · 圆”三个几何拆解符号
- **Title**: 一盏灯里的圆、柱、球
- **Core message**: 1924 年的 MT8 台灯以纯几何形构成，却因初期仍靠手工组装而推销失败
- **Content**:
  - 器物档案：设计者 瓦根菲尔德 + 尤克尔 · 工坊 魏玛金属工坊 · 首批 1924 年春 · 版本 金属底座与玻璃底座两版
  - 核心转折：1924 年初期推销失败——零件仍需手工组装
  - 几何拆解：灯罩（球）· 灯杆（柱）· 底座（圆）
  - 图片注记与版权：左：尤克尔玻璃底座版（1923–24） 右：瓦根菲尔德金属底座版（1924）；图 © sailko / Wikimedia / CC BY-SA 3.0；来源：V&A Collections · MoMA
- **Images**: mt8_lamp.jpg
- **Motion suggestion**: 左侧圆形展台将在 P09 平滑 Morph 为方形展台（Morph 候选）；本页台灯照片与几何拆解依次淡入
- **Fact IDs**: F013

#### Slide 09 - B3 钢管椅

- **Audience move**: 只把瓦西里椅当成著名家具 → 知道它源于布劳耶 1925 年购买的第一辆自行车车架
- **Relationships**: 自行车钢管车架 → 座椅结构转译（link）；承接 P08 展台结构（order）
- **Composition**: 作品展台结构②：左侧大型方形次级纸面展台承托 `wassily_chair.jpg`；右侧保持同构 4 行细线器物档案卡，底部用双框与朱红右箭头表现“自行车钢管车架 → 钢管座椅结构”
- **Title**: 从自行车到椅子
- **Core message**: 布劳耶在德绍家具工坊把自行车的钢管车架变成了座椅结构
- **Content**:
  - 器物档案：设计者 布劳耶（德绍家具工坊负责人）· 年份 1925–1926 · 型号 B3（后称“瓦西里椅”）· 生产 早期版本由 Thonet 生产
  - 灵感转译（1925）：自行车钢管车架 → 钢管座椅结构
  - 图片版权：图 © Tim Evanson from Cleveland Heights, Ohio, USA / Wikimedia / CC BY-SA 2.0；来源：Wikipedia「Wassily Chair」
- **Images**: wassily_chair.jpg
- **Motion suggestion**: 左侧展台由 P08 圆形 Morph 为方形（Morph 端点），并在 P10 继续 Morph 为三角形；本页椅子照片淡入、灵感箭链向右展开
- **Fact IDs**: F014

#### Slide 10 - 通用字体

- **Audience move**: 以为无衬线只是审美偏好 → 理解拜耳试图通过取消大写字母让书写更高效，同时知道它从未铸字
- **Relationships**: 取消大写 → 一个字母只留一种形状（link）；激进纸面提案 vs 从未铸字的现实（contrast）；承接 P09 展台结构（order）
- **Composition**: 作品展台结构③：左侧大型三角形次级纸面展台承载超大几何无衬线小写字母样张（明确标注仅为示意、非拜耳原稿）；右侧保持同构 4 行细线器物档案卡，底部用“Aa → a”直白呈现单字母形态主张
- **Title**: 只用小写字母
- **Core message**: 1925 年起，拜耳设计的“通用字体”取消大写以追求书写效率，却始终停留在设计稿上
- **Content**:
  - 器物档案：设计者 拜耳（1928 年离开包豪斯）· 年份 1925 年起 · 形式 几何无衬线、取消大写字母 · 命运 只存在于设计稿，从未铸字
  - 核心对照：Aa → a（一个字母，只留一种形状）
  - 样张说明：示意：以几何无衬线小写字母模拟，并非拜耳原稿；来源：Wikipedia「Herbert Bayer」
- **Motion suggestion**: 左侧展台由 P09 方形 Morph 为三角形（Morph 端点）；字母样张淡入，底部 Aa → a 对照随后显现
- **Fact IDs**: F015

### Part 4: 关闭与流散

#### Slide 11 - 关闭

- **Audience move**: 以为学校自然淡出历史 → 看到它在纳粹政治压力下步步收缩、十个月内被迫自行解散
- **Relationships**: 1932 纳粹接管安哈尔特州德绍关闭 → 1932 末柏林废弃电话工厂续办 → 1933.4 盖世太保搜查查封 → 1933.7 密斯与教员投票自行解散（order，因果链）
- **Composition**: 墨黑（#161616）暗场打破纸本连续感，右上角隐现低透明度巨型“1933”；横贯页面的四步断裂式时间链，前三步为纸白描边节点，最后一步“1933.7 自行解散”燃起唯一朱红焦点
- **Title**: 1933：被迫落幕
- **Core message**: 从德绍被关到柏林自行解散，最后的包豪斯只撑了约十个月
- **Content**:
  - 1932：纳粹党接管安哈尔特州地方政府，德绍校区关闭
  - 1932 末：密斯在柏林租下一座废弃电话工厂续办约十个月
  - 1933.4：盖世太保搜查并查封柏林包豪斯
  - 1933.7：密斯与教员投票决定自行解散
- **Motion suggestion**: 四步按时间依次出现，每进入下一步时前一步淡暗退场（`after_effect: dim`），最终节点 1933.7 保持鲜明并轻度强调
- **Fact IDs**: F017, F018

#### Slide 12 - 流散与延续

- **Audience move**: 以为 1933 年关门等于包豪斯结束 → 看到方法随流散在新院校与城市里延续出比本体 14 年更长的教学周期
- **Relationships**: 德国原点（1933 后）→ 欧美与中东多地机构/城市（link）；包豪斯本体 14 年 vs 流散后黑山 16 年、哈佛 15 年、乌尔姆 15 年、芝加哥 12 年（contrast & order）
- **Composition**: 左侧设朱红原点圆“德国 · 1933 后”与 119/15 教员外迁事实；中部放 5 条水平原生条形图对比流散延续年数与包豪斯本体 14 年基准；右侧放斜切窗 `tel_aviv_white_city.jpg`（4,000 余座建筑，2003 世界遗产）及可点击查阅的密斯/白城补充档案卡
- **Title**: 关门之后，方法出发
- **Core message**: 关闭让包豪斯的人四散，却让它的方法在新院校里延续出多个超过 14 年的生命周期
- **Content**:
  - 外迁概览（1933–1938）：119 名教员中约 15 人移居国外
  - 延续年数对照图（单位：年）：阿尔伯斯·黑山学院 1933–1949（16 年，1950 起主持耶鲁设计系）· 格罗皮乌斯·哈佛 GSD 1937–1952（15 年）· 乌尔姆设计学院 1953–1968（15 年，比尔、艾舍-绍尔与艾舍创办）· 包豪斯本体对照 1919–1933（14 年）· 芝加哥新包豪斯至并入 IIT 1937–1949（12 年，莫霍利-纳吉 1937 创办、1944 改名设计学院）
  - 密斯·芝加哥档案：1937/38 年移居美国，主持阿穆尔理工学院建筑系（1940 年并入 IIT）
  - 特拉维夫白城：4,000 余座包豪斯/国际风格建筑，2003 年列入世界文化遗产；图 © Lior Golgher • ליאור גולגר / Wikimedia / CC BY 2.5
- **Visualization**: diaspora-continuity-chart：包豪斯本体（14 年）与流散后四大机构/任教周期（16/15/15/12 年）水平条形对比图
- **Native-ready**: diaspora-continuity-chart=yes
- **Images**: tel_aviv_white_city.jpg
- **Motion suggestion**: 左侧朱红原点圆将在 P13 放大为结语主圆（Morph 候选）；延续年数条形图向右展开，右侧可点击档案标签触发补充说明卡
- **Fact IDs**: F004, F020, F021, F022, F023, F024, F025, F026

#### Slide 13 - 结语

- **Audience move**: 记住若干历史年份与名字 → 带走核心判断：包豪斯留下的是方法而非风格，并可直达官方馆藏继续深究
- **Relationships**: 14 年 · 1,250 余名学生（29 国）· 1996/2017 世界遗产作为三项证据支撑核心结论（membership）；底部三个官方馆藏超链接提供延伸入口（link）
- **Composition**: 中央一枚巨型朱红圆回到画面承载结论句“留下的是方法，不是风格 / 基础课 + 工坊 + 工业”；下方细线三栏并列三组事实证据数字；底部设一行克制的展览档案延伸链接条
- **Title**: 留下的是方法，不是风格
- **Core message**: 基础课 + 工坊 + 工业，这套可迁移的教学与生产方法比任何一件作品都走得更远
- **Content**:
  - 核心结论：留下的是方法，不是风格 · 基础课 + 工坊 + 工业
  - 三项证据：14 年（1919–1933 · 魏玛 · 德绍 · 柏林）· 1,250 余名学生（来自 29 个国家）· 1996 · 2017（魏玛与德绍遗址列入世界遗产，2017 扩展至贝尔瑙联邦工会学校）
  - 延伸馆藏档案：包豪斯德绍基金会 · 柏林包豪斯档案馆 · UNESCO 世界遗产名录 #729
- **Closing impact**: 结论 =“留下的是方法，不是风格”；构图为 Reference
- **Hyperlinks**: 包豪斯德绍基金会 (`https://www.bauhaus-dessau.de`) · 柏林包豪斯档案馆 (`https://www.bauhaus.de`) · UNESCO 世界遗产名录 #729 (`https://whc.unesco.org/en/list/729`)
- **Motion suggestion**: 承接 P12 左侧原点圆放大居中成为结语主圆（Morph 端点）；结论文字淡入并轻度强调，下方证据栏随后显现
- **Fact IDs**: F004, F019, F027

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 以每页最终 SVG 内容为准展开叙事与讲解过渡；严格只使用研究文件中有 fact_id 的事实，冲突口径（伊顿离任时间仅写 1923 年，学生人数采用 Bauhaus Kooperation 累计 1,250 余名口径）按研究文件说明表述
- **Total duration**: 约 25 分钟
- **Notes style**: conversational，叙事 + 教学拆解并重
- **Presentation purpose**: 讲清包豪斯三阶段时间线、教学制度、代表作品与 1933 后流散延续，让听众带走“留下的是方法而非风格”的核心判断
