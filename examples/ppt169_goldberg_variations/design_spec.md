<!-- ppt-master-schema: design-spec/v1 -->
# goldberg_variations_v2_ppt169_20261212 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | goldberg_variations_v2_ppt169_20261212 |
| Canvas Format | ppt169 (1280×720) |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | 公司古典音乐爱好者小组成员：喜欢听古典音乐，多数没学过乐理，听过或听说过古尔德的录音 |
| Communication Intent | 导赏：先让零乐理听众看懂全曲结构（咏叹调首尾、30 个变奏、每三首一首卡农、卡农音程逐级上升、背后的低音线、第 16 变奏转折与三首 g 小调），再对比古尔德 1955 与 1981 两次录音，最后给出带着结构地图去听的导赏速查与参考档案 |
| Desired Audience Outcome | 听完后能说出“咏叹调 + 30 变奏 + 咏叹调”的框架，找到卡农的位置并知道它的音程从同度一路升高到九度，理解所有变奏共用同一条低音线，识别第 16 首法国序曲与三首 g 小调，并能说出古尔德两版的主要差别 |
| Core Message / Ask / Action | 《哥德堡变奏曲》是一座以低音线为地基、以卡农为梁柱的对称建筑；看懂这张结构图，就能听出它的秩序与自由 |
| Delivery Context | 主讲人现场分享（兴趣小组活动，约 30–40 分钟，可穿插播放片段与点击式声部拆解）；次要用途为会后在小组内传阅留存 |
| Artifact Afterlife | 小组内部留存，作为之后自己聆听时的“结构地图”与可靠档案入口 |
| Reading Mode | balanced |
| Content Strategy | balanced（以导赏叙事重组已核实调研事实，不增加来源之外的事实；严禁在页面或图表中写入未经权威来源核实的古尔德录音时长） |
| Design Style | 「铜版纸上的建筑」— mode custom（instructional 为基底、narrative 收束古尔德与回环段落）+ visual style custom（editorial + ink-notes）；奶油纸底、墨色铜版细线、暗红批注、灰蓝小调标记，五线谱与对称拱形为贯穿母题 |
| AI Image Acquisition Path | auto（复用历史档案已生成的 2 张铜版画与 2 张 Wikimedia 公共领域文献扫描，不再新增生图） |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction（包含跨页 Morph、乐谱扫入、克制强调、dim 变暗聚焦与交互式点击触发器） |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-12 |
| Delegated Confirmation | Stage 1 与 Stage 2 确认门均已显式委托执行，采用 free_design 与 Default 三阶段路线，未启动确认页、无 UI 回执；完整保留经典「铜版纸上的建筑」视觉基因，并按 v6.11.0 能力升级原生图表、原生语义表格、Office 预设图形、外部档案超链接与乐理原生动效 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 左右 60 px，上 48 px，下 40 px |
| Content Area | x 60–1220，y 48–680 |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional, narrative
- **Mode Behavior**: 以 instructional 为主轴——先全景总图、再逐层拆解（10×3 分组 → 9 首卡农音程阶梯 → 放大拆解三度卡农与三层声部 → 低音线地基与和声地图 → 第 16 变奏转折与三处小调阴影 → 民歌集腔曲与咏叹调回环），每页只教一件事、标题直说本页结论；古尔德两版对照、导赏速查与收束段落借 narrative 的“同一作品、两次人生”张力与回到起点的回环结构落点。
- **Visual style**: custom
- **Visual Style References**: editorial, ink-notes
- **Visual Style Behavior**: 奶油色铜版纸面上的墨色线条系统：editorial 负责衬线标题与无衬线正文的对位、铜版细线账簿表格、页边批注与出处小字；ink-notes 负责以墨线与几何轮廓而非圆角 SaaS 卡片承载结构——五根平行谱线作为贯穿母题，拱形、阶梯、乐句括号、对称指示箭头、楔石标记与声部块由墨线与原生预设轮廓勾勒；暗红只用于卡农与当页唯一焦点，灰蓝严格限定于三首 g 小调变奏，旧铜金标记年份与集腔曲；全篇零阴影、零圆角卡片网格。
- **Theme**: 乐谱即建筑——咏叹调是两端的柱脚，30 个变奏是拱身，每三首一根卡农梁柱，低音线是整座建筑的地基；五线谱线与对称拱形跨页回响。
- **Tone**: 安静、精确、带 18 世纪铜版乐谱手稿温度的古典音乐导赏语气

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F4EFE4 | 奶油铜版纸主底 |
| Secondary background | #E9E1D0 | 纸面深一阶：批注带、表格首列与分组底 |
| Primary | #1F2A36 | 铜版墨青：标题、谱线、结构线、咏叹调与表头 |
| Accent | #9E2A2B | 巴洛克暗红批注色：卡农与当页唯一重点 |
| Secondary accent | #A88452 | 旧铜金：年份、轶事批注与第 30 变奏集腔曲标记 |
| Body text | #2B2621 | 墨褐正文 |
| Secondary text | #6E655A | 注释、出处、页码与图例辅助字 |
| Divider | #CBBFA8 | 铜版细规则线、表格横线与浅色谱线 |
| Minor key | #4F6A80 | 灰蓝：严格仅用于三首 g 小调变奏（第 15、21、25 首）与 e 小调和声区标记 |

### AI Image Strategy

- **Image Rendering**: custom
- **Visual**: 18 世纪铜版雕刻/蚀刻插画线条，细密平行排线与交叉排线塑形，墨线印在奶油纸上，极少量暗红点缀
- **Mood**: 安静庄重而精确，像 1741 年铜版印刷乐谱扉页旁的插画
- **Image Rendering Behavior**: Copperplate engraving and etching aesthetic: fine parallel hatching and cross-hatching build every form, uniform dark-ink line weight with tapered stroke ends, no gradients, no photographic texture, no color fills except the warm cream paper and at most one tiny muted red touch; depth comes only from hatch density; calm archival mood like an illustration beside an 18th-century engraved music title page.

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 印刷衬线，庄重典雅 | SimSun | Cambria | serif |
| Body | 清晰无衬线，投影易读 | Microsoft YaHei | Segoe UI | sans-serif |
| Display | 衬线等高数字，建筑碑铭感 | SimSun | Cambria | serif |

- **Title stack**: SimSun, Cambria, serif
- **Body stack**: Microsoft YaHei, Segoe UI, sans-serif
- **Display stack**: SimSun, Cambria, serif
- **Role rationale**: Display 角色用于封面主标题、1741 年份、1 + 30 + 1 结构碑铭数字与章节大号数字，与 Title 同属衬线等高数字族以强化铜版印刷质感。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 22 |
| Title | 38 |
| Subtitle | 28 |
| Lead | 26 |
| Annotation | 16 |
| Footnote | 14 |
| Display | 88 |
| Cover title | 60 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 顶部暗红眉题与左侧衬线标题 → 页面主结构图/原生图表/铜版表格 → 页边批注与底部来源细字
- **Composition tendency**: 以贯穿页面的五线谱、对称拱形、水平时间轴或左右对页账簿组织区域，拒绝均匀圆角卡片网格；图表与表格保持细线铜版风格，留白克制舒展
- **Cross-page continuity**: 五根平行细谱线在封面、放大谱例、低音线与收束页贯穿回响；P03 的 32 段拱形向 P04 分组矩阵变形，P04 的卡农底行向 P05 阶梯呼应，P05 焦点阶梯向 P06 缩略定位延续，P08 的第 16 变奏中轴向 P09 的回环拱形收束
- **Spacing posture**: 结构与数据页 dense 但秩序开阔，概念放大与回环页 breathing，封面与收束页 anchor 留白充裕
- **Spacing anchors**: 页边距 60 px；块间距 28 px；栏间距 40 px；圆角 4 px；正文行距 1.55

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Suitable Scenarios |
| --- | --- |
| icons/tabler-outline/headphones.svg | 聆听任务、听什么 |
| icons/tabler-outline/ear.svg | 听辨提示、声部抓手 |
| icons/tabler-outline/vinyl.svg | 唱片、录音版本对照 |
| icons/tabler-outline/piano.svg | 键盘乐器、双键盘羽管键琴 |
| icons/tabler-outline/repeat.svg | 反复、倒影与咏叹调再现 |
| icons/tabler-outline/moon.svg | 失眠轶事、小调阴影 |
| icons/tabler-outline/feather.svg | 巴赫手稿、自用本批注 |
| icons/tabler-outline/calendar.svg | 出版年份、时间线索 |
| icons/tabler-outline/microphone.svg | 录音室现场 |
| icons/tabler-outline/stairs-up.svg | 卡农音程递升 |
| icons/tabler-outline/building-arch.svg | 对称建筑母题 |
| icons/tabler-outline/quote.svg | 乐评引语 |
| icons/tabler-outline/clock.svg | 速度、时间感 |
| icons/tabler-outline/music.svg | 民歌旋律、集腔曲 |
| icons/tabler-outline/external-link.svg | 外部权威乐谱与档案链接 |
| icons/tabler-outline/compass.svg | 听众导赏地图与定位 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P05 | chart | column_chart | 以 1 到 9 柱状阶梯定量呈现 9 首卡农从同度递升至九度的音程结构，并区分大调（暗红）与 g 小调（灰蓝） |
| P07 | chart | line_chart | 以精确 G 大调音级高度定量绘制咏叹调开头 8 个低音（G–F♯–E–D–B–C–D–G）的下行起步与落点轨迹 |
| P10 | table | comparison_matrix | 以相同维度对照古尔德 1955 与 1981 两次录音的可查证事实（不含未经权威来源核实的时长数字） |
| P11 | table | record_table | 零乐理听众导赏速查表：汇总 6 个核心听辨地标、段落位置、结构角色与耳朵抓手 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cover_arch.jpg | 1920×1072 | 1.79 | P01 封面主视觉 | Illustration | 全幅铜版拱廊画面作底，左侧柔和奶油纸过渡留出原生标题与谱线区 | adaptive | ai | Generated | 一座由细墨线雕刻出的古典石拱廊从右向左延伸，拱券横梁上隐约排着五根平行谱线；右侧细节最密，左侧约 45% 为安静奶油纸面 | none | hero_page |
| studio_chair.jpg | 848×1264 | 0.67 | P10 录音对比页侧栏氛围图 | Illustration | 左侧竖向侧栏插图，与右侧古尔德两版对照表并置，标注非历史照片 | adaptive | ai | Generated | 空旷老式录音室里，一架三角钢琴前放着一把矮旧木折叠椅，远处是高大墙面与一支立式话筒；无人物；竖构图 | none | local |
| bach_portrait.jpg | 1461×1920 | 0.76 | P02 巴赫肖像 | Photo | 左侧历史文献双图并置之一，带细铜版框线与公共领域署名 | adaptive | web | Sourced | Elias Gottlob Haussmann 所绘巴赫油画肖像（1746），手持乐谱，半身，Wikimedia Commons 公共领域 | none | local |
| title_page_1741.jpg | 1276×1920 | 0.66 | P02 1741 年初版扉页 | Photo | 与巴赫肖像并置的初版乐谱扉页扫描，完整无裁切显示 | no-crop | web | Sourced | 巴赫《键盘练习曲》第四卷（哥德堡变奏曲）1741 年初版印本扉页（法国国家图书馆藏本），Wikimedia Commons 公共领域 | none | local |

## IX. Content Outline

### Part 1: 进入作品

#### Slide 01 - 封面

- **Audience move**: 只听说过“哥德堡变奏曲”这个名字 → 期待看到一张零乐理也能读懂的建筑结构地图
- **Relationships**: none
- **Cover impact**: 钩子“32 段音乐，同一条低音线”；构图参考：全幅铜版拱廊向右展开，左侧安静纸面承载衬线大标题、副标题与 8 音低音谱线母题
- **Title**: 哥德堡变奏曲：一座对称的建筑
- **Core message**: 这是一座用 32 段音乐搭起来的对称建筑
- **Content**: 眉题“J. S. BACH · BWV 988 · 1741” / 主标题“哥德堡变奏曲：一座对称的建筑” / 副标题“巴赫 · 1741 年出版 · 给零乐理听众的结构导赏” / 钩子“32 段音乐，同一条低音线”与开头八音示意五线谱
- **Images**: cover_arch.jpg
- **Fact IDs**: F001, F007, F022

#### Slide 02 - 作品档案

- **Audience move**: 以为这是一首为失眠伯爵写就的钢琴催眠曲 → 知道它是 1741 年出版的《键盘练习曲》第四卷，为双键盘羽管键琴而作，“失眠伯爵”只是存疑轶事
- **Relationships**: 出版史实与相传轶事为 contrast（可查证 vs 存疑传闻）；巴赫肖像与初版扉页为 membership（同属 1741 作品档案）
- **Composition**: 左栏肖像与初版扉页双图并置配完整出处；中栏以 1741 碑铭数字统领三条史实；右栏以细括号划分“相传·存疑”批注栏
- **Title**: 1741 年，一部写给双键盘羽管键琴的练习曲
- **Core message**: 它首先是巴赫亲自出版的《键盘练习曲》第四卷，“哥德堡”之名来自一个学界存疑的传记故事
- **Content**: 1741 年出版（另有 1742 年之说），《键盘练习曲》第四卷即最后一卷，“一首咏叹调，加上多种变奏” · 扉页指定两排手键盘的羽管键琴，在单排钢琴上双手交叠段落更难 · 巴赫 1685 生于爱森纳赫，1750 卒于莱比锡 / 相传栏（福克尔 1802 传记）：失眠的凯瑟林伯爵令府中键盘手哥德堡夜奏，酬以盛百枚金路易金杯；存疑：乐谱无题献，出版时哥德堡仅 14 岁
- **Images**: bach_portrait.jpg, title_page_1741.jpg
- **Fact IDs**: F001, F002, F003, F005, F026, F027, F028, F029, F042

### Part 2: 看懂结构

#### Slide 03 - 结构全景

- **Audience move**: 以为是 30 首零散变奏 → 看清首尾同一首咏叹调、中间 30 个变奏、在第 16 变奏处对折的对称拱形建筑
- **Relationships**: 咏叹调 → 30 个变奏 → 咏叹调再现为 order；首尾咏叹调为 overlap（同一首）；第 16 变奏开启后半为对称中轴；卡农（每第 3 首）、三首 g 小调（15/21/25）、第 30 首集腔曲为 membership 标记
- **Composition**: 跨页大拱形排列 32 个节点，两端柱脚为咏叹调，拱顶 15|16 之间立第 16 变奏楔石与左右对称指示箭头，拱心放“1 + 30 + 1 = 32 段”碑铭，底部放四色图例
- **Title**: 全景：首尾同一首咏叹调，中间 30 个变奏
- **Core message**: 全曲 32 段像一座对称拱桥：咏叹调立于两端，第 16 变奏将它对折成前后两半
- **Content**: 咏叹调（主题）→ 30 个变奏 → 咏叹调再现（Aria da capo） · 32 段呼应咏叹调的 32 小节 · 每第 3 首是卡农（暗红） · 第 15、21、25 为 g 小调（灰蓝） · 第 16 变奏法国序曲开启后半 · 第 30 为集腔曲（旧铜金）
- **Motion suggestion**: 建立全曲拱形地图；本页 32 段拱形结构场在下一页 Morph 重排为 10×3 分组矩阵（arch-map → var-grid）
- **Fact IDs**: F006, F007, F011, F012, F016, F018

#### Slide 04 - 每三首一组

- **Audience move**: 面对 30 个变奏无从记忆 → 发现它们严格按 10 组 × 3 首循环，每组以卡农作梁柱收束
- **Relationships**: 10 组按顺序推进为 order；每组内“触技曲式炫技 / 温和性格小品 / 严格卡农”为 membership；第 30 变奏集腔曲取代第十首卡农为 contrast
- **Composition**: 上方 10 列 × 2 行网格呈现组内第 1、2 首，中段以乐句括号标出每三首循环节奏，底行以暗红卡农梁贯穿第 1–9 组并在第 10 组转为旧铜金集腔曲；下方左右双注栏
- **Title**: 每三首一组：一首炫技、一首小品、一首卡农
- **Core message**: 30 个变奏排成 10 组，每组第三首都是卡农，构成全曲 9 根规律梁柱
- **Content**: 10 组 × 3 首矩阵（组内第 1 首、第 2 首、第 3 首卡农） · 第 15、21 首兼为 g 小调卡农，第 25 首为 g 小调 · 常见概括：炫技的触技曲式 + 温和优雅的性格小品 + 严格复调卡农（注：并非每组严格如此） · 第十组例外：第 30 变奏以集腔曲取代第十首卡农
- **Motion suggestion**: 承接 P03 拱形场（Morph: arch-map → var-grid）；本页卡农底行标尺在下一页 Morph 衔接到 P05 卡农主题引导条（canon-row → canon-lead-bar）
- **Fact IDs**: F011, F012, F016

#### Slide 05 - 卡农音程阶梯

- **Audience move**: 知道每三首有一首卡农 → 定量看清 9 首卡农的音程从 1（同度）到 9（九度）逐级攀升，并记住倒影、小调与无低音例外
- **Relationships**: 9 首卡农按音程 1→9 递升为 order；第 12、15 倒影为 membership；第 15、21 落入 g 小调为 membership；第 27 无低音支撑为 contrast
- **Composition**: 顶部一行简明定义卡农与“几度”；左侧宽区放置原生柱状阶梯图（Var. 3 到 Var. 27，音程值 1→9，暗红标大调卡农、灰蓝标第 15 与 21 两首 g 小调卡农）；右侧两段边栏批注第 27 首无低音与第 12、15 首倒影，配方向箭头指示逐级爬升
- **Title**: 卡农的音程：从同度一级级升到九度
- **Core message**: 第 3 变奏为同度卡农，此后每首卡农升高一级，到第 27 变奏升至九度
- **Content**: 一句定义：卡农＝一个声部追着另一个唱同一旋律，“几度”＝后起声部比先起高多少 · 原生柱状数据：第 3 首同度(1)、第 6 首二度(2)、第 9 首三度(3)、第 12 首四度(4，倒影)、第 15 首五度(5，倒影·g 小调)、第 18 首六度(6)、第 21 首七度(7，g 小调)、第 24 首八度(8)、第 27 首九度(9，无低音)
- **Visualization**: canon-stairs-chart — 9 首卡农音程递升原生柱状图（3=1, 6=2, 9=3, 12=4, 15=5[g 小调], 18=6, 21=7[g 小调], 24=8, 27=9）
- **Native-ready**: canon-stairs-chart=yes
- **Motion suggestion**: 承接 P04 卡农行标尺（Morph: canon-row → canon-lead-bar）；本页右侧定位徽标在下一页 Morph 缩为右上角当前位置标尺（step-focus → step-focus）
- **Fact IDs**: F013, F014, F015, F016

#### Slide 06 - 放大一级：三度卡农

- **Audience move**: “几度卡农”仍偏抽象 → 直观看到三层乐谱怎样咬合：领奏先行、卡农应答晚一步并抬高三度、低音基石在下方托底
- **Relationships**: 领奏声部 → 应答声部为 order（晚进入）与 overlap（同形旋律）；音高差为 contrast（高三度）；低音基石与两声部为 parent（托底和声）
- **Composition**: 右上角承接缩略定位标尺（当前：第 9 首·三度）；主体为三层清晰乐谱结构（应答声部、领奏声部、低音基石），配合左括号与上升箭头标示“晚一步进来”与“抬高三度”；下方设三个点击式声部检视签（声部一领奏 / 声部二卡农应答 / 低音基石）及《两只老虎》类比说明
- **Title**: 放大一级：“三度卡农”是怎么追的
- **Core message**: 卡农就是轮唱；“三度”指追随声部晚一步进入，并把同一段旋律整体抬高三度
- **Content**: 类比：像轮唱《两只老虎》，差别在于后起声部整体换一个音高 · 三层结构：声部一（领奏）先行给出旋律轮廓；声部二（卡农应答）晚一步进入且高出三度、起伏形状完全一致；低音基石在下方维持 32 小节和声骨架（除第 27 首外其余卡农皆有） · 标注：本页为整理的简化示意谱，不是巴赫原谱
- **Motion suggestion**: 承接 P05 焦点标尺（Morph: step-focus → step-focus）；声部谱例从左向右如读谱般展开，并提供三个点击触发按钮分别点亮讲解“声部一（领奏）”“声部二（卡农应答）”“低音基石”
- **Fact IDs**: F013, F015

### Part 3: 地基与转折

#### Slide 07 - 地基：32 小节低音线

- **Audience move**: 以为变奏是在改写高音旋律 → 明白巴赫变奏的是低音线撑起的和声骨架，开头八音下行起步且衍生出 BWV 1087
- **Relationships**: 低音线为 32 段变奏的 parent；开头八音为 order（逐级下行后折返落回主音 G）；32 小节按 4×8 分为 G—D—e—G 四段 order；前八音与 BWV 1087 十四首卡农为 link
- **Composition**: 左上为主体原生折线图，精确绘制 Kirkpatrick 版开头 8 个低音的 G 大调音级起伏（G=8, F♯=7, E=6, D=5, B=3, C=4, D=5, G=1），右上并置 BWV 1087 史实边栏；中段为 32 小节四色和声地图带；底部暗红左竖线结论带
- **Title**: 地基：所有变奏共用一条低音线
- **Core message**: 巴赫变奏的不是咏叹调旋律，而是每小节低音线所暗示的和声进行
- **Content**: 开头八个低音：G–F♯–E–D–B–C–D–G（据 Kirkpatrick 1938 版记谱，前四音逐级下行） · 32 小节两半等长各 16 小节、各奏两遍，每 8 小节依次落在 G 大调 → D 大调 → e 小调 → G 大调 · 1974 年发现的巴赫自用初版印本末页手书《十四首卡农》（BWV 1087），全部建在这前八个低音之上
- **Visualization**: bass-line-chart — 咏叹调低音开头八音音级轨迹原生折线图（1·G=8, 2·F♯=7, 3·E=6, 4·D=5, 5·B=3, 6·C=4, 7·D=5, 8·G=1）
- **Native-ready**: bass-line-chart=yes
- **Motion suggestion**: 原生低音折线图与 32 小节和声带自左向右展开，随后呈现 BWV 1087 手稿故事与核心结论
- **Fact IDs**: F008, F009, F010, F022, F023, F024

#### Slide 08 - 转折与阴影

- **Audience move**: 以为 30 个变奏情绪明亮统一 → 听出第 16 首法国序曲把全曲“翻页”，以及 15、21、25 三首 g 小调阴影，尤其第 25 首“黑珍珠”
- **Relationships**: 第 1–15 前半 → 第 16 法国序曲中轴 → 第 16–30 后半为 order；第 15、21、25 为 membership（全曲仅有的三首 g 小调）；第 25 首 Adagio 为三者中的情绪深点 contrast
- **Composition**: 顶部中央以楔石形状突出第 16 首法国序曲“后半大门”；中段横贯 30 格变奏带，分立前半（1–15）与后半（16–30）两组并由对称中轴劈开，三格 g 小调以灰蓝深标；下方三栏注释分别指向 15、21、25 首，第 25 首视觉最重
- **Title**: 第 16 首翻开后半，三首小调是三处阴影
- **Core message**: 第 15 首（首支小调兼五度倒影卡农）收束前半，第 16 首法国序曲开启后半；第 25 首 Adagio 被称作“黑珍珠”
- **Content**: 前半 1–15（第 15 首：首支 g 小调、五度倒影卡农） · 中轴第 16 首：法国序曲，标志全曲后半开场 · 后半 16–30：第 21 首（七度卡农，g 小调）；第 25 首（巴赫自用本标 Adagio，兰多夫斯卡称“黑珍珠”）；第 30 首集腔曲 · 全曲仅 15、21、25 三首为 g 小调
- **Motion suggestion**: 变奏带先全览呈现，随后前半段（Var. 1–15）以 dim 退暗，让第 16 首法国序曲楔石（克制脉冲强调）与三处灰蓝 g 小调注释跳出；本页第 16 首对称中轴标志在下一页 Morph 过渡到 P09 回环拱顶（symmetry-axis → symmetry-axis）
- **Fact IDs**: F014, F016, F017, F018

#### Slide 09 - 终点回到起点

- **Audience move**: 以为第 30 首会用最难的十度卡农炫技收尾 → 看到巴赫用两首民歌叠合低音线开了一场温情玩笑，随即咏叹调原样归来闭合圆环
- **Relationships**: 第 30 首集腔曲取代第十首卡农为 contrast；两首民歌与低音主题为 overlap（同时叠加）；第 30 首 → 咏叹调再现为 order；再现与开头咏叹调为 overlap（同一首）
- **Composition**: 左栏三条平行声部带以右侧花括号束起，展示两首德国民歌与低音主题同时叠合，下方保留 Kittel 1801 口述孤证提醒；右栏承接对称中轴展开 32 段回环拱形，以回返虚线弧线与强调光环标示咏叹调原样归来
- **Title**: 终点回到起点：民歌玩笑之后，咏叹调原样回来
- **Core message**: 第 30 变奏把两首民歌叠在低音主题上，随后咏叹调原样再现，32 段首尾相接合成回环
- **Content**: 第 30 变奏集腔曲（Quodlibet，拉丁语“随心所欲”）：延续巴赫家族聚会拼接流行歌曲即兴合唱的习俗 · 相传叠入的两首民歌：“Ich bin so lang nicht bey dir g'west”（我好久没和你在一起）与“Kraut und Rüben haben mich vertrieben”（白菜萝卜把我赶走了），同叠在低音主题上 · 史料审慎注：两歌认定仅见于巴赫学生 Kittel 约 1801 年口述，宜作“相传” · 最后：咏叹调再现（Aria da capo）原样回到开头
- **Motion suggestion**: 承接 P08 对称中轴（Morph: symmetry-axis → symmetry-axis）；三条民歌叠加轨道向右展开，右花括号收束，最终咏叹调再现节点获得克制强调
- **Fact IDs**: F006, F012, F019, F020, F021

### Part 4: 两次录音与聆听

#### Slide 10 - 古尔德两次录音

- **Audience move**: 听说过古尔德有 1955 与 1981 两版 → 能准确说出两版在年龄、速度气质、反复处理、奖项与人生终点上的可查证差别，并知道时长数字因缺乏权威来源不列入
- **Relationships**: 1955 版与 1981 版在同一维度上形成 contrast；1981 版发行（1982-09-02）→ 古尔德去世（1982-10-04）为 order
- **Composition**: 左侧竖栏放置录音室空椅铜版插图并明确标注“非历史照片”；右侧为主体铜版细线原生对照表格（7 行 × 3 列）；表下置 Tim Page“天真之歌”引语、逝世日期与不列未核实时长说明
- **Title**: 古尔德 1955 与 1981：同一间录音室，两种时间感
- **Core message**: 22 岁的 1955 版快而锋利，48 岁的 1981 版慢而细密；后者发行约一个月后古尔德去世
- **Content**: 地点：均在纽约哥伦比亚 30 街录音室 · 录制：1955 年 6 月 10–16 日间 4 天 / 1981 年 4–5 月分多次 · 年龄：22 岁 / 48 岁（按 1932 年 9 月生推算） · 发行：1956 年 1 月 / 1982 年 9 月 2 日 · 气质（Sony 官方）：快速冲劲十足且可闻哼唱 / 缓慢细腻刻画细节 · 反复：1955 版据维基百科不奏反复 / 1981 版奏部分前半段反复（Sony 称 15 个，Bazzana/维基称 13 个） · 荣誉：2003 入选美国国家录音登记册 / 1983 获两项格莱美奖 · 引语：Tim Page 称 1955 版为“天真之歌”；1982 年 10 月 4 日古尔德去世；未核实权威时长不列
- **Visualization**: gould-compare — 古尔德 1955 vs 1981 可查证事实对照表
- **Native-ready**: gould-compare=yes
- **Images**: studio_chair.jpg
- **Fact IDs**: F031, F032, F033, F034, F035, F036, F037, F038, F039, F040

#### Slide 11 - 带着地图去听

- **Audience move**: 听懂了乐曲架构 → 拿到一份下次戴上耳机就能直接对照的铜版导赏速查账簿，并可交互查看听辨小贴士
- **Relationships**: 六个听辨地标按全曲聆听时间顺次排布为 order；每条地标 link 回前文核心建筑零件
- **Composition**: 主体为宽幅铜版细线原生速查表格（零乐理听众导赏速查表，6 行 × 4 列：地标、位置、建筑角色、耳朵抓手）；表格上方为轻量化五线谱步序导引条，底部提供两个点击式实战听辨锦囊（初听 10 分钟路线 / 双版对照法）
- **Title**: 带着地图去听：零乐理导赏速查表
- **Core message**: 抓住六个听辨地标，就能在不看五线谱的情况下听出全曲的建筑秩序
- **Content**: 1 开头咏叹调（第 1 段，地基，留意左手前四音逐级下行） · 2 每三首循环（Var. 1–30，模块，感受炫技/小品/卡农的节奏交替） · 3 9 首卡农阶梯（Var. 3–27 每第 3 首，梁柱，听后起声部追随且越起越高） · 4 法国序曲（Var. 16，对称中轴，紧接第 15 首小调后骤然宏阔翻页） · 5 三首 g 小调（Var. 15/21/25，三处阴影，第 25 首 Adagio 最慢最深） · 6 集腔曲与再现（Var. 30 + Aria da capo，回环，欢快民歌后回到宁静起点） · 标注：本页为根据前文事实整理的导赏速查，不是原始文献的说法
- **Visualization**: listening-ledger — 零乐理听众导赏速查表（6 行 × 4 列铜版账簿）
- **Native-ready**: listening-ledger=yes
- **Motion suggestion**: 速查账簿先整体展开，底部两枚“聆听路线锦囊”交互按钮可按需点击展开具体操作提示
- **Fact IDs**: F006, F011, F013, F016, F017, F018, F022, F035

#### Slide 12 - 收束

- **Audience move**: 消化了全曲信息 → 带走一句话记忆（地基不变、上层万变）和三个可点击的权威原始档案入口
- **Relationships**: 低音线（恒定地基）与 30 种变奏（无穷变化）为 contrast；回到咏叹调与开头形成 order（闭合回环）
- **Closing impact**: 结论“同一条低音线，撑起 32 段音乐——结构是地图，耳朵才是终点”；构图参考：上方宽阔留白承载大号衬线结论，中段三支柱（地基 / 梁柱 / 回环）以细规则线与箭头呼应，下方重现封面八音低音谱线，并列三处权威乐谱与文献可点击档案链接
- **Title**: 同一条低音线，撑起 32 段音乐
- **Core message**: 记住“地基不变、上层万变”，就能在每一次聆听中同时听出秩序与自由
- **Content**: 结论句“同一条低音线，撑起 32 段音乐 / 结构是地图，耳朵才是终点” · 三关键词回顾：地基（32 小节低音线）、梁柱（9 首卡农同度→九度）、回环（咏叹调首尾再现） · 封面八音谱线回响 · 权威原始档案与扩展阅读入口（IMSLP 原谱档案、莱比锡巴赫档案馆、美国国会图书馆国家录音登记册）
- **Hyperlinks**: IMSLP 原谱档案（BWV 988） → https://imslp.org/wiki/Goldberg_Variations,_BWV_988_%28Bach,_Johann_Sebastian%29 ; 莱比锡巴赫档案馆年表 → https://www.bach-leipzig.de/en/neutral/johann-sebastian-bach-%E2%94%80-chronology ; 美国国会图书馆（古尔德 1955 评述） → https://www.loc.gov/static/programs/national-recording-preservation-board/documents/GoldbergVar.pdf
- **Fact IDs**: F006, F009, F013, F033, F042

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 以耐心口语化的古典音乐导赏语气承担乐理解释：术语（卡农、音程、倒影、集腔曲、低音线、法国序曲）首次出现时用生活类比讲清；自然提及权威出处；明确标注福克尔失眠伯爵与 Kittel 两首民歌为“相传/存疑”，说明不列古尔德录音时长的原因；提示现场可点击 P06 声部按钮与 P11 聆听锦囊；不朗读页码与装饰
- **Total duration**: 约 30–35 分钟（不含音频播放片段）
- **Notes style**: conversational，温和精确、零乐理友好的现场导赏
- **Presentation purpose**: 导赏——看懂《哥德堡变奏曲》的建筑结构、对比古尔德两版录音、带着结构地图去听
