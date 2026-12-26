<!-- ppt-master-schema: design-spec/v1 -->
# 74_opt_goldberg_variations - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 74_opt_goldberg_variations |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | 对巴赫与古典音乐有好奇心、但无专业乐理训练的普通听众与导赏参与者 |
| Communication Intent | 以建筑图录的直观视角拆解巴赫《哥德堡变奏曲》（BWV 988）的整体对称骨架、十组三联结构、九首递增卡农、共享低音线地基、三首 g 小调阴影与古尔德双版录音对照，让零乐理听众获得一张可带走聆听的结构地图 |
| Desired Audience Outcome | 听众能用肉眼看懂 1+30+1 对称拱弧与 10×3 变奏格局，听辨卡农追逐、第 16 首法国序曲分界与第 25 首“黑珍珠”等关键坐标，并能按导赏速查表自主展开初听与双版对比聆听 |
| Core Message / Ask / Action | 32 段音乐由同一条 32 小节低音线撑起；结构是地图，耳朵才是终点 |
| Delivery Context | 现场导赏演示兼可独立阅读的精装图录式参考讲义（附 12 页中文逐页讲稿与原生动画/点击交互演示） |
| Artifact Afterlife | 导赏课后听众可反复查阅的聆听速查手册与档案索引（保留原生可编辑图表、表格与公开档案直链） |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user requirement |
| Custom Animations | enabled — explicit user requirement |
| Narration Audio | disabled — default |
| Required Coverage | 1741 初版史料与凯瑟林/哥德堡传说审慎注记；1+30+1 对称全景与 10×3 分组方阵；P05 九首卡农音程阶梯原生柱状图与第 12/15/27 首特例；P06 第 9 首三度卡农三声部交互点击演示；P07 咏叹调低音线开头八音原生折线图（Kirkpatrick 1938）与 BWV 1087；第 16 首法国序曲中轴与 15/21/25 三首 g 小调阴影；第 30 首集腔曲两条德语民歌与咏叹调原样再现；P10 古尔德 1955 vs 1981 原生 8×3 对照表与 Tim Page 注记（不列无权威来源的总时长）；P11 零乐理原生 7×4 导赏速查表与 2 组交互听法锦囊；P12 3 条权威公开档案可点击超链接（IMSLP / 莱比锡巴赫档案馆 / 美国国会图书馆） |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: instructional
- **Visual style**: editorial

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF6EE | 18 世纪巴洛克乐谱象牙羊皮纸主底色 |
| Secondary background | #FFFFFF | 纯净乐谱内页、数据画布与对比面板底色 |
| Primary | #1E1C1A | 古典刻版炭墨黑，主标题、结构骨架线与正文基准色 |
| Accent | #A63429 | 巴洛克朱砂红，标示九首卡农、低音前四音下行与交互高光 |
| Secondary accent | #23476A | 深午夜普鲁士蓝，标示第 15/21/25 三首 g 小调阴影与学术注解 |
| Tertiary accent | #8C6218 | 古铜暗金，标示第 30 首集腔曲、和声地基与古尔德录音对照焦点 |
| Body text | #1E1C1A | 正文与表格主体文字（在象牙底对比度 15.76:1） |
| Secondary text | #524B42 | 注释、出处、坐标轴与页脚文字（在象牙底对比度 7.97:1，全册严格 >= 4.5:1） |
| Divider | #D8CEBC | 乐谱五线细格、栏间细线与卡片轻描边（仅作线条，不作文字色） |

## IV. Typography System

- **Title stack**: Times New Roman, Microsoft YaHei
- **Body stack**: Arial, Microsoft YaHei
- **Quote stack**: Times New Roman, SimSun

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 36 |
| Subtitle | 22 |
| Annotation | 16 |

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/external-link | 外部公开档案直链指示（严禁使用 ↗ 符号） |
| tabler-outline/arrow-up-right | 延伸跳转与指向箭头 |
| tabler-outline/music | 乐段、声部与音乐主题 |
| tabler-outline/file-music | 乐谱初版与 IMSLP 原谱档案 |
| tabler-outline/book-2 | 年表文献与莱比锡巴赫档案馆 |
| tabler-outline/library | 国家录音典藏与美国国会图书馆档案 |
| tabler-outline/building-arch | 建筑拱廊、对称结构与柱梁体系 |
| tabler-outline/headphones | 聆听指南与双版录音对比 |
| tabler-outline/vinyl | 唱片录音版本与历史录制 |
| tabler-outline/compass | 零乐理聆听地图与坐标导航 |
| tabler-outline/repeat | 咏叹调首尾回环与段落反复 |
| tabler-outline/click | 原生 onClick 点击交互提示 |
| tabler-outline/ear | 听觉专注与耳朵验证 |
| tabler-outline/columns-3 | 三声部结构与三联分组骨架 |
| tabler-outline/clock | 速度节奏与两种时间感 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 05 | chart | chart/column_chart | 九首卡农音程阶梯（1–9 度攀升，突出第 15/21 两首 g 小调） |
| Slide 07 | chart | chart/line_chart | 咏叹调低音线开头八音 G 大调音级轮廓（Kirkpatrick 1938 版） |
| Slide 10 | table | table/comparison_matrix | 古尔德 1955 vs 1981 两次录音 8×3 系统对照表 |
| Slide 11 | table | table/record_table | 零乐理听众 7×4 导赏速查地图表 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_arch.jpg | 18 世纪铜版画风古典建筑拱廊与乐谱音符立面（左侧留白羊皮纸构图） | no-crop | user | Existing |
| bach_portrait.jpg | 1746 年 Elias Gottlob Haussmann 绘巴赫手持六声部三重卡农乐谱肖像 | no-crop | user | Existing |
| title_page_1741.jpg | 1741 年纽伦堡 Balthasar Schmid 初版《键盘练习曲》第四卷扉页刻版 | no-crop | user | Existing |
| studio_chair.jpg | 铜版画风哥伦比亚 30 街录音室大钢琴、低矮折叠琴凳与麦克风示意（AI 示意非历史照） | no-crop | user | Existing |

## IX. Content Outline

### Part 1: 缘起与建筑蓝图

#### Slide 01 - 哥德堡变奏曲：一座对称的建筑

- **Audience move**: 用“建筑拱廊即乐谱结构”的第一视觉印象打破古典音乐高冷壁垒，建立全册核心隐喻
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: 将 32 段宏大键盘巨著凝练为“一座对称的建筑”与“32 段音乐，同一条低音线”，配合铜版画拱廊与低音前八音简谱建立典藏图录气质
- **Title**: 哥德堡变奏曲：一座对称的建筑
- **Core message**: 巴赫 1741 年出版的 BWV 988 是用同一条低音线搭起的 32 段对称音乐建筑
- **Images (binding)**: `cover_arch.jpg`
- **Content**: 眉标 `J. S. BACH · BWV 988 · 1741`；主标题《哥德堡变奏曲：一座对称的建筑》；副题：巴赫 1741 年出版 · 给零乐理听众的结构导赏；核心钩子：32 段音乐，同一条低音线；简洁五线谱示意低音线开头八音 G–F♯–E–D–B–C–D–G
- **Composition**: 全幅保持 `cover_arch.jpg` 原比例铺底，左侧洁净羊皮纸区域排布刻版风纵向标题、朱砂红细线与低音八音建筑标尺，右侧完整敞开铜版画拱廊与音符楣饰

#### Slide 02 - 1741 年，一部写给双键盘羽管键琴的练习曲

- **Audience move**: 厘清作品的真实出版身份与乐器前提，并用史料审慎态度拆解流传最广的“助眠传说”
- **Relationships**: 双文献证物（肖像与初版扉页）与两层史实（出版背景 vs 凯瑟林/哥德堡传说辨析）的并置对照（contrast + membership）
- **Rhythm**: dense
- **Title**: 1741 年，一部写给双键盘羽管键琴的练习曲
- **Core message**: BWV 988 是巴赫 1741 年出版的《键盘练习曲》第四卷，专为双键盘羽管键琴而作；“哥德堡助眠”传说来自半世纪后传记，学界存疑
- **Images (binding)**: `bach_portrait.jpg`, `title_page_1741.jpg`
- **Content**: 左侧并置两幅原比例历史图版并配中文注记（1746 年 Haussmann 绘巴赫手持卡农谱像，巴赫 1685–1750；1741 年纽伦堡初版扉页 *Clavier-Übung* 第四卷）；右侧分两栏展开：① 真实身份与乐器：1741 年纽伦堡出版，《键盘练习曲》第四卷，专为上下两层键盘的羽管键琴（2 Manualen）创作，左右手可交叉演奏不同音色与声部而不互相碰撞；② 传说与史料辨析：1802 年福克尔（Forkel）在巴赫传记中记录凯瑟林伯爵失眠、命年轻琴师哥德堡弹奏的轶事；但初版扉页无任何题献，且出版当年哥德堡仅 14 岁，现代学界普遍对此传说存疑
- **Composition**: 左侧双幅原比例雕版式展陈配细框与出处标尺，右侧以刻版细线分上下双区（出版实证 + 蓝色史料辨析栏）

#### Slide 03 - 全景：首尾同一首咏叹调，中间 30 个变奏

- **Audience move**: 先鸟瞰整座建筑的对称全景，记住 1+30+1=32、第 16 首中轴、9 首卡农与 3 首小调四大坐标
- **Relationships**: 32 段乐曲沿半圆对称拱弧按时间顺序展开，以第 16 变奏法国序曲为中轴镜像对称，并标出 9 首卡农、3 首 g 小调与第 30 首集腔曲（order + contrast）
- **Rhythm**: anchor
- **Title**: 全景：首尾同一首咏叹调，中间 30 个变奏
- **Core message**: 1 首开头咏叹调 + 30 个变奏 + 1 次原样再现 = 32 段，精准呼应咏叹调的 32 小节，第 16 首法国序曲把建筑正中对折
- **Content**: 核心架构图：定制巴洛克半圆建筑拱弧，左侧起点为开头咏叹调（Aria），弧顶经 1–15 变奏升至正中第 16 变奏（法国序曲 · 下半场大门），右侧经 17–30 变奏落回终点咏叹调原样再现（Aria da capo）；拱弧节点明确以颜色与标记区分 9 首卡农（3/6/9/12/15/18/21/24/27 朱红）、3 首 g 小调阴影（15/21/25 普鲁士蓝，其中 15 与 21 兼具卡农与小调）及第 30 首集腔曲（古铜金）；底部四项图例与核心数字注解（1+30+1=32 段呼应 32 小节）
- **Composition**: 中央大幅半圆建筑拱弧作为唯一视觉主角，下方以无重框的细线四列图注提炼四大建筑坐标
- **Motion suggestion**: 半圆拱弧核心坐标延展至 P04 的 10×3 矩阵与 P08 的对折轴

### Part 2: 建筑的梁柱与地基

#### Slide 04 - 每三首一组：一首炫技、一首小品、一首卡农

- **Audience move**: 从宏大拱弧拉近到中观模块，发现 30 个变奏不是散乱堆砌，而是工整的 10×3 循环方阵
- **Relationships**: 30 个变奏按 10 组 × 3 角色（组内循环顺序）归组，第 10 组第 30 首以集腔曲替代第十首卡农形成结构例外（membership + order + contrast）
- **Rhythm**: dense
- **Title**: 每三首一组：一首炫技、一首小品、一首卡农
- **Core message**: 30 个变奏严格按“每 3 首一单元”排成 10 列方阵，每组末首必为卡农，唯独第 30 首以民歌集腔曲打破循环收束全曲
- **Content**: 主体为 10×3 建筑方阵图（第 1–10 组为列，清晰的 1–30 编号与行角色标识）：第 1/2 行交替呈现风格各异的舞曲小品（赋格、萨拉班德、吉格等性格小品）与双键盘炫技托卡塔（双手交叉、快速跑动、颤音等）；第 3 行第 3/6/9/12/15/18/21/24/27 首全部以巴洛克朱砂红标为卡农（第 15/21 首加蓝边标 g 小调）；右下角第 30 格以古铜暗金凸显为集腔曲（Quodlibet）；右侧或底部三栏精简说明：性格小品、炫技变奏、每组第三首卡农与第十组例外注记
- **Composition**: 上半主画幅展示高辨识度 10×3 建筑方阵矩阵（所有格号 >= 18px），下方以三段细线竖栏拆解角色交替规律与第 30 首例外

#### Slide 05 - 卡农的音程：从同度一级级升到九度

- **Audience move**: 通过精确阶梯数据看见巴赫惊人的数学工程感——9 首卡农的追逐音程逐级攀升 1 到 9 度
- **Relationships**: 9 首卡农按编号顺序（3, 6, 9, 12, 15, 18, 21, 24, 27）构成 1–9 度严格递增的阶梯序列，并突出第 12/15 首倒影、第 15/21 首小调与第 27 首两声部例外（order + contrast）
- **Rhythm**: dense
- **Title**: 卡农的音程：从同度一级级升到九度
- **Core message**: 9 首卡农像九级台阶从同度一路攀升到九度，其中第 15 与 21 首沉入 g 小调，第 27 首卸去低音成为唯一纯两声部卡农
- **Native-ready**: `canon-intervals-chart=yes`
- **Content**: 左侧为原生柱状图（横轴 9 首卡农 `3·同度` 至 `27·九度`，纵轴音程级数 1–9，7 首 G 大调柱为巴洛克朱砂红，第 15 与 21 首 g 小调柱为深午夜普鲁士蓝并加清晰图例与数值标签）；右侧三张精炼注记（无重框重底，用细线与色条区分）：① 九级阶梯规律（每过三首，两个卡农声部的音高距离扩大一度）；② 第 12 首（四度）与第 15 首（五度）为“倒影卡农”——追赶声部上下翻转，第 15 首同时首次转入 g 小调；③ 第 27 首（九度）是全套唯一没有独立低音声部的纯两声部卡农，轻盈通透直通终点
- **Composition**: 左 62% 原生柱状图画布 + 右 34% 三条纵向结构注解，主图表内仅含原生数据与轴标签，图例与注释置外侧清晰分区

#### Slide 06 - 放大一级：“三度卡农”是怎么追的

- **Audience move**: 用《两只老虎》类比和可点击分声部演示，让完全不识谱的听众亲眼看懂“卡农追逐”的机械原理
- **Relationships**: 第 9 变奏三声部（声部一领奏、声部二高三度晚一步应答、低音基石 G–F♯–E–D 托底）在时间轴与音高轴上的并行追逐关系（link + order）
- **Rhythm**: breathing
- **Title**: 放大一级：“三度卡农”是怎么追的
- **Core message**: 卡农就像《两只老虎》的轮唱：在第 9 变奏中，声部二晚一小节起唱，且每个音都比声部一高三度，下方仍有低音线稳稳托底
- **Content**: 上半区：清晰的三声部时间-音高钢琴卷帘示意图（第 1–4 小节横轴；朱砂红声部一领奏旋律阶梯；炭墨/深蓝声部二向右平移一小节并向上抬高三度紧追；古铜暗金低音基石标 G–F♯–E–D 四音下行托底），旁附通俗类比徽标（“就像《两只老虎》轮唱，但后唱的人高出三度”）；下半区：3 组原生 `onClick` 交互按钮（`点击演示：声部一（领奏）`、`点击演示：声部二（卡农应答）`、`点击演示：低音基石（托底）`）及与按钮严格相隔 `>= 18 px` 的 3 张独立揭示说明面板，每张各用一句话点明听辨诀窍
- **Composition**: 上区 54% 定制乐谱钢琴卷帘图解 + 下区 38% 三列交互按钮与独立下方揭示卡（按钮组与揭示组独立 `<g id>`，间距 22 px）
- **Motion suggestion**: 3 组 `onClick` `trigger_shape` 分别点击揭示对应声部详解面板（演示模式下自由分声部讲解，静态版三张面板同时完整可读）

#### Slide 07 - 地基：所有变奏共用一条低音线

- **Audience move**: 揭开《哥德堡变奏曲》最核心的秘密——30 个变奏并非变奏主旋律，而是围绕同一条低音线及其和声骨架不断重建
- **Relationships**: 开头八音低音轮廓（顺序音级起伏）与 32 小节四段和声地形（1–8 / 9–16 / 17–24 / 25–32 顺序分段）共同支撑全曲变奏（order + parent）
- **Rhythm**: dense
- **Title**: 地基：所有变奏共用一条低音线
- **Core message**: 变奏的不是上方旋律，而是低音线暗示的 32 小节和声骨架；仅凭开头八音，巴赫晚年还写出了额外的 14 首卡农（BWV 1087）
- **Native-ready**: `bassline-contour-chart=yes`
- **Content**: 左上主区为原生折线图：咏叹调低音线开头八音 G 大调音级轮廓（`1·G: 8`, `2·F♯: 7`, `3·E: 6`, `4·D: 5`, `5·B: 3`, `6·C: 4`, `7·D: 5`, `8·G: 1`，Kirkpatrick 1938 版，前四音以朱砂红圆点突出稳健下行四音列，后四音以古铜暗金承接回落主音）；右侧核心洞察与史料：① 核心原理：巴赫把低音线当作建筑承重柱，上方旋律、节奏与情绪自由重建；② 1974 年发现：在巴赫自用初版乐谱末页手写着基于这开头八音的 14 首隐藏卡农（BWV 1087）；底部通栏四段和声地基标尺：第 1–8 小节（G 大调启程）→ 第 9–16 小节（转入属调 D 大调）→ 第 17–24 小节（转向关系小调 e 小调）→ 第 25–32 小节（回归主调 G 大调收束）
- **Composition**: 上左 58% 原生折线图 + 上右 38% 原理与 BWV 1087 史料栏 + 底部通栏 4 段式和声地形带

### Part 3: 转折、回环与聆听

#### Slide 08 - 第 16 首翻开后半，三首小调是三处阴影

- **Audience move**: 感受整座对称建筑在情绪与调性上的明暗起伏，锁定后半场大门与最动人的三处 g 小调坐标
- **Relationships**: 上下半部 1–15 与 16–30 以第 16 首法国序曲居中对折（contrast + order），三首 g 小调（第 15/21/25 首）作为明调大厦中的三处深色阴影并列比较（membership + contrast）
- **Rhythm**: dense
- **Title**: 第 16 首翻开后半，三首小调是三处阴影
- **Core message**: 第 16 变奏以庄严的法国序曲仪式般推开下半场；全曲 30 首变奏中仅第 15、21、25 三首转入 g 小调，如阳光长廊中的三处深影
- **Content**: 上部通栏：1–15（上半部）与 16–30（下半部）对称长轴，居中高耸第 16 首“法国序曲”（庄严附点节奏 + 活泼赋格段）作中轴大门，长轴上以普鲁士蓝锚点精准标出 15 / 21 / 25 所在位置；下部三列深午夜普鲁士蓝顶线阴影卡片：① 第 15 首 · 五度倒影卡农：紧接上半场尾声，以幽暗沉思为前 15 首画上问号；② 第 21 首 · 七度卡农：下半场首处小调阴影，低音线半音下行，哀婉克制；③ 第 25 首 · Adagio（柔板）：全曲最慢、最具歌唱性的情感高潮，羽管键琴大师兰多夫斯卡（Landowska）誉之为全套的“黑珍珠”
- **Composition**: 上 34% 建筑对折长轴与第 16 首中轴大门图示 + 下 58% 三等宽普鲁士蓝细框阴影卡片（保持象牙浅底、深蓝文字与图标，确保高对比与统一浅底极性）

#### Slide 09 - 终点回到起点：民歌玩笑之后，咏叹调原样回来

- **Audience move**: 体会巴赫在理性巅峰处的幽默温情与终极闭环——从两首德语民歌的欢乐叠唱无缝落回最初的咏叹调
- **Relationships**: 左侧第 30 变奏集腔曲两首民间小调的对位叠加（overlap）与右侧首尾闭环拱桥的时间回返（order + link）
- **Rhythm**: breathing
- **Title**: 终点回到起点：民歌玩笑之后，咏叹调原样回来
- **Core message**: 第 30 首用两首幽默德语民歌的集腔曲替代第十首卡农，随后开头的咏叹调一音不改地归来，听众的耳朵已历经整座建筑
- **Content**: 左栏（古铜暗金基调）：第 30 变奏集腔曲（Quodlibet）——打破每三首卡农惯例，将两首当时德国流行的世俗民歌无缝缝合在原有低音线上：民歌一 *"Ich bin so lang nicht bey dir g'west"*（“我已许久不在你身旁”）；民歌二 *"Kraut und Rüben haben mich vertrieben"*（“卷心菜和萝卜把我赶跑了”）；附史料审慎注：据巴赫学生基特尔（Kittel, 1801）记述，巴赫家族聚会时常即兴叠唱此类民歌玩笑；右栏：简洁优雅的建筑闭环拱桥图（开头咏叹调 → 第 16 首中轴 → 第 30 首民歌集腔曲 → 咏叹调原样再现 Aria da capo，用回环弧线连回起点），配结语：“乐谱分毫未变，听者却已不同”
- **Composition**: 左 50% 集腔曲民歌双引文卡片（Times New Roman 斜体德语原词 + 中文意译）+ 右 46% 大气闭环回返建筑拱桥图

#### Slide 10 - 古尔德 1955 与 1981：同一间录音室，两种时间感

- **Audience move**: 走进现代聆听史最著名的双版坐标，理解为何同一位钢琴家相隔 26 年会在同一间录音室录出判若两人的两座建筑
- **Relationships**: 1955 年与 1981 年两次录音在 7 个维度上的逐项对照（contrast）
- **Rhythm**: dense
- **Title**: 古尔德 1955 与 1981：同一间录音室，两种时间感
- **Core message**: 1955 年 22 岁的凌厉青春与 1981 年 48 岁的深沉内省，同在纽约哥伦比亚 30 街录音室留下不朽对照
- **Images (binding)**: `studio_chair.jpg`
- **Native-ready**: `gould-comparison-table=yes`
- **Content**: 左侧配原比例 `studio_chair.jpg`（清晰注明：铜版风示意，非历史实拍）及底部精简史料栏：乐评人 Tim Page 称 1955 版如“天真之歌”；1981 版发行次月，古尔德于 1982 年 10 月 4 日去世；右侧为原生 8×3 对照表（含表头共 8 行 × 3 列：维度 / 1955 版 / 1981 版）：录制地点（哥伦比亚 30 街录音室 / 同为哥伦比亚 30 街录音室）、录制时间（1955 年 6 月 / 1981 年 4–5 月）、演奏年龄（22 岁 / 48 岁）、发行年份（1956 年 1 月 / 1982 年 9 月）、速度气质（明快凌厉、锐利灵动 / 沉静内省、强调整体连贯）、段落反复（均不奏反复 / 奏部分前半段反复）、历史荣誉（入选美国国家录音登记册 / 获两项格莱美奖）；严守史料口径不列无权威来源的总时长
- **Composition**: 左 31% 录音室铜版画与 Tim Page/1982 史料框 + 右 66% 原生 8×3 对照表（宽列排版确保零中文孤字换行）

#### Slide 11 - 带着地图去听：零乐理听众导赏速查表

- **Audience move**: 把前面十页的结构知识压缩成一张可直接随身对照的 6 坐标速查表，并提供两条交互展开的实战听法路线
- **Relationships**: 6 处关键乐段特征在结构角色、听辨线索与体验重点三个维度上的清单映射（membership），辅以 2 组独立交互听法路线（contrast）
- **Rhythm**: dense
- **Title**: 带着地图去听：零乐理听众导赏速查表
- **Core message**: 无需识谱，只需抓住咏叹调、三联循环、9 首卡农、法国序曲、三首 g 小调与集腔曲再现六个路标，就能听出整座建筑
- **Native-ready**: `listener-map-table=yes`
- **Content**: 上部通栏为原生 7×4 零乐理听众导赏速查表（含表头共 7 行 × 4 列：坐标段落 / 建筑角色 / 零乐理听辨线索 / 重点留意）：① 开头咏叹调（建筑地基与起点 / 温柔缓慢的装饰旋律 / 记住低音缓慢下行的步伐）；② 每三首循环（十组三联模块 / 炫技与小品交替推进 / 听辨每第三首变严谨）；③ 9 首卡农 3–27（九级递增梁柱 / 两个声部一前一后模仿 / 第 27 首仅余两声部最轻盈）；④ 第 16 首法国序曲（正中对折大门 / 庄严附点后骤转欢快 / 标志下半场正式启程）；⑤ 第 15/21/25 首（三处 g 小调阴影 / 色彩骤暗、节奏舒缓 / 第 25 首“黑珍珠”情感最深）；⑥ 第 30 首与再现（民歌玩笑与回环 / 欢快曲调后重回寂静 / 原样咏叹调带来全新回味）；下部为 2 组原生 `onClick` 交互听法锦囊按钮（`点击展开：初听精选路线` 与 `点击展开：古尔德双版听法`）及间距 `>= 18 px` 的 2 张独立揭示面板（初听路线推荐：咏叹调 → 第 3/9/15/16/25/30 首 → 咏叹调再现，约 20 分钟建立全景；双版对比建议：挑选咏叹调、第 1 首与第 25 首交替对比 1955 与 1981 两种时间感）
- **Composition**: 上 62% 通栏宽幅原生 7×4 导赏表（确保零孤字折行与 >= 17px 清晰字号）+ 下 30% 双列交互锦囊（触发按钮在左/上、独立揭示面板隔 >= 20 px 排布）
- **Motion suggestion**: 2 组 `onClick` `trigger_shape` 分别点击展开对应听法锦囊面板

#### Slide 12 - 同一条低音线，撑起 32 段音乐

- **Audience move**: 升华整套导赏的聆听信念，并交付 3 条可一键直达的权威公开乐谱、年表与录音档案链接
- **Relationships**: 三大建筑支柱（地基 / 梁柱 / 回环）汇聚至“耳朵才是终点”，并配 3 个平行权威公开档案入口（membership）
- **Rhythm**: anchor
- **Title**: 同一条低音线，撑起 32 段音乐
- **Core message**: 结构是地图，耳朵才是终点；从免费原谱、权威年表到国家录音档案，现在就可以推门听见这座巴洛克建筑
- **Hyperlinks**: IMSLP 原谱档案卡片 → `https://imslp.org/wiki/Goldberg_Variations,_BWV_988_%28Bach,_Johann_Sebastian%29`；莱比锡巴赫档案馆卡片 → `https://www.bach-leipzig.de/en/neutral/johann-sebastian-bach-%E2%94%80-chronology`；美国国会图书馆录音档案卡片 → `https://www.loc.gov/static/programs/national-recording-preservation-board/documents/GoldbergVar.pdf`
- **Content**: 顶部建筑收束金句：“同一条低音线，撑起 32 段音乐”，副题：“结构是地图，耳朵才是终点”；中段三柱收束（无重框，以细线与 `tabler-outline` 图标引领）：① 地基 · 32 小节低音线（G–F♯–E–D 撑起全部变奏）；② 梁柱 · 9 首递增卡农（从同度到九度的对称秩序）；③ 回环 · 咏叹调原样再现（30 次变奏后重逢最初的旋律）；底段 3 张独立整卡可点击的权威公开档案链接卡（每张配 `tabler-outline/file-music` / `book-2` / `library` 与右上角 `tabler-outline/external-link` 图标，绝不使用 `↗`）：IMSLP 原谱档案（BWV 988 免费乐谱与 1741 初版扫描）、莱比锡巴赫档案馆（权威生平与作品年表）、美国国会图书馆（国家录音登记册 1955 版专题文献）
- **Composition**: 对称古典建筑收束版式：上方留白居中刻版金句 + 中部三柱无重框结构回望 + 下部三张细框整卡超链接档案卡

## Forbidden

- No AI-generated images (user)
- Never use the Unicode ↗ glyph on P12 or elsewhere; use clean tabler-outline icons instead (user)
- Never fabricate unverified recording total durations on P10 (user)
