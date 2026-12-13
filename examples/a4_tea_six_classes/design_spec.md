<!-- ppt-master-schema: design-spec/v1 -->
# 中国茶六大类 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | tea_six_classes_2026_a4_20261213 |
| Canvas Format | A4 Print (1240×1754) |
| Page Count | 10 |
| Primary Language | zh-CN |
| Target Audience | 喜爱喝茶、希望系统建立六大茶类认知的普通饮茶者与入门茶友，关注实际买茶辨识与日常冲泡参数 |
| Communication Intent | 以“一张纸讲清楚”的单页速查手册形态，先以国标与发酵光谱建立全局坐标，再逐页讲透绿、白、黄、青、红、黑六大茶类的核心工序、发酵定位、汤色特征、代表名茶、冲泡参数与选购要点，最后以全景对照矩阵、逐泡出汤曲线与权威出处索引收束 |
| Desired Audience Outcome | 读者能够按发酵程度正确排列中国茶六大类，说清每类决定归属的核心工序（杀青/萎凋/闷黄/做青/揉捻/渥堆），在日常冲泡时准确区分工夫盖碗与大杯/壶的水温、出汤时间及冲突区间，并能按单页打印夹入笔记本长期速查 |
| Core Message / Ask / Action | 中国茶六大类由制作工艺与发酵路径决定而非按茶树品种划分；读懂关键工序与发酵坐标，就能同时掌握辨茶、选茶与冲泡 |
| Delivery Context | 主要为读者近距离翻阅或逐页打印夹入笔记本的 A4 竖版印刷速查手册（reader-led print handout）；次要为茶席分享、茶课投影或移动端放大阅读 |
| Artifact Afterlife | 作为可反复翻阅、单页打印存档、附完整国标与公开资料来源索引（GB/T 30766-2014 等）的个人茶谱手账与冲泡参考页 |
| Reading Mode | text |
| Content Strategy | 严格忠于核查资料库 tea_six_classes_research.md 与 tea_six_classes_research.facts.json，不编造缺失的发酵百分数、汤色术语或未核查冲泡参数；源中标注 NO DATA 或两说冲突的条目如实呈现 |
| Design Style | 新中式水墨茶谱手账（ink-notes × editorial 融合定制，暖宣纸底色、松烟墨细线与“一茶一汤色”六类语意色标） |
| AI Image Acquisition Path | auto |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction (object and transition motion) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-13 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | A4 Print |
| Dimensions | 1240 × 1754 |
| viewBox | `0 0 1240 1754` |
| Margins | 60 px left/right, 56 px top, 52 px bottom |
| Content Area | `x=60..1180` (1120 px width) × `y=56..1702` (1646 px height) |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional, briefing
- **Mode Behavior**: 以 instructional 搭建“发酵光谱总览→六大茶类逐页拆解→全景对照与冲泡来源收束”的递进教学骨架，辅以 briefing 的客观事实标引、单页独立速查结构与平行参数区块；六类单页共享同一发酵度坐标条以降低翻页认知切换成本，同时忠实标注来源冲突与 NO DATA 边界，不做臆断式修辞。
- **Visual style**: custom
- **Visual Style References**: ink-notes, editorial
- **Visual Style Behavior**: 以 ink-notes 的暖宣纸底色、松烟墨精细线条、克制留白与手账标注气韵作为整体基调，结合 editorial 的清晰印刷栏线、眉标、宋体/黑体对比排版与严谨信息层级；每类茶单页仅启用该茶专属茶汤语意色作为结构强调与工艺焦点，搭配水墨淡彩茶枝茶器透明插画与简洁原生几何工艺流，保持平面印刷质感而不堆砌厚重网页卡片或装饰阴影。
- **Theme**: 新中式水墨茶谱手账（跨页连续视觉母题为“六大茶类发酵光谱定位轴”，在 P02 首次全景展开并作为连续心智地图贯穿 P03–P08 顶部，同时每页配以对应茶类的茶汤色签与宋体序号眉标）。
- **Tone**: 温润、静谧、博物图鉴级专业严谨、兼具茶席手账可读性与印刷收藏感。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF8F3 | 暖宣纸主底色，承载大面积呼吸留白 |
| Secondary background | #F2EEE5 | 生宣浅米灰，用于静谧编辑分栏、数据注释区与表格交替浅底 |
| Primary | #1F2421 | 深松烟墨，用于大标题、核心墨线、表头与强对比结构锚点 |
| Accent | #3D6B4F | 嫩碧茶绿，全册协调主强调色及绿茶专属汤色语意锚点 |
| Secondary accent | #A8442C | 琥珀朱红，印章朱砂点缀、红茶专属汤色及参数冲突警示锚点 |
| Body text | #2C322E | 润墨深灰，印刷级高对比正文排版 |
| Secondary text | #5A625D | 浅墨烟灰，用于页眉页脚、图表坐标轴、边注与出处小字 |
| Divider | #D6CEC0 | 暖宣细线，用于栏线、表格细网格与图表辅助线 |
| Tea green | #3D6B4F | 绿茶（不发酵）专属嫩碧汤色与工艺强调色 |
| Tea white | #8A7956 | 白茶（微发酵）专属银毫杏清语意强调色 |
| Tea yellow | #B28218 | 黄茶（轻发酵）专属明黄橙黄语意强调色 |
| Tea oolong | #B85D1F | 青茶/乌龙（半发酵）专属金橙岩韵语意强调色 |
| Tea black | #A8442C | 红茶（全发酵）专属琥珀红艳语意强调色 |
| Tea dark | #5C3828 | 黑茶（后发酵）专属陈褐红浓语意强调色 |

### AI Image Strategy

- **Image Rendering**: custom
- **Image Rendering References**: ink-notes, watercolor
- **Image Rendering Behavior**: 由 ink-notes 主导细腻松烟墨线稿、克制留白与博物手账构图秩序，由 watercolor 负责茶芽、干茶、茶器与茶汤的湿润淡彩晕染与通透层次；画面严格顺应暖宣纸底色与六类真实茶汤色相，保持极简纯白/透明净底与柔和笔触边界，无厚重投影、无照片杂景、无多余文字，与原生印刷排版无缝融合。
- **Visual**: 宣纸淡彩水墨植物与茶器图谱，纤细墨线勾勒叶脉器形，轻透矿物水彩晕染茶芽与汤色，大面积留白呼吸感。
- **Mood**: 如宋代茶谱手卷与博物馆特展植物图录般宁静、雅致、清透可信。

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Classical Chinese Song serif × book serif for monograph headings | SimSun | Cambria | serif |
| Body | Clean legible Chinese humanist sans × neutral Latin sans for close print reading | Microsoft YaHei | Calibri | sans-serif |
| Display | Monumental serif numerals and cover title lockup | SimSun | Cambria | serif |
| Data | Lining-figure sans and tabular precision for temperatures, seconds, and fact IDs | Microsoft YaHei | Consolas | sans-serif |

- **Role rationale**: `Display` 承接封面主标题与六大茶类页序大号数字（01–06）以统一典藏书卷气；`Data` 承接水温区间（80–85℃）、出汤递进秒数（15/20/30/40s）与事实编号（F001–F036）以确保等宽等高清晰读数。
- **Title stack**: SimSun, Cambria, serif
- **Body stack**: Microsoft YaHei, Calibri, sans-serif
- **Display stack**: SimSun, Cambria, serif
- **Data stack**: Microsoft YaHei, Consolas, sans-serif

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Cover title | 72 |
| Hero numeral | 56 |
| Title | 44 |
| Subtitle | 30 |
| Lead | 28 |
| Body | 24 |
| Annotation | 20 |
| Footnote | 16 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 竖版 A4 由上至下展开：顶部眉标与发酵光谱定位条建立坐标 → 标题与核心判词立意 → 中段主视觉/工艺流或原生图表/矩阵承载核心信息 → 下段冲泡实操参数与选购/避坑细栏落脚 → 底部细墨线与出处页码收束。
- **Composition tendency**: 遵循印刷手账的不对称栏格与留白秩序，避免千篇一律的等宽圆角卡片阵；六类单页在保留顶部共同发酵轴的同时，主动变换图文左右关系、工艺流比重与留白密度。
- **Cross-page continuity**: 顶部六段发酵光谱轴（绿→白→黄→青→红→黑）从 P02 延续至 P03–P08 并作为 Morph 锚点逐页点亮当前茶类；每页底栏保持统一的页码、国标眉注与细线基准。
- **Spacing posture**: 按页面节奏变化（`anchor` 封面与结页舒朗大气，`breathing` 白茶/红茶页大留白呼吸，`dense` 总览、矩阵与复杂工艺页紧凑但保持充足行距与栏距）。
- **Spacing anchors**: page margin 60 px, block gap 28 px, column gutter 32 px, corner radius 4 px, body leading 36 px.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Suitable Scenarios |
| --- | --- |
| `tabler-outline/leaf` | 鲜叶原料、芽叶形态与茶叶外观要点 |
| `tabler-outline/temperature` | 常规冲泡水温、细分品类水温与水温冲突标示 |
| `tabler-outline/clock` | 工夫盖碗出汤时间、逐泡递增节奏与煮饮时长 |
| `tabler-outline/hourglass` | 闷黄历时、渥堆数月至数年微生物后发酵过程 |
| `tabler-outline/flame` | 杀青灭活酶、烘焙干燥火候工序 |
| `tabler-outline/sun` | 日光萎凋、自然晒青工序 |
| `tabler-outline/wind` | 摊晾散热、室内萎凋与做青摇青走水 |
| `tabler-outline/droplet` | 茶汤色泽特征、洗茶润茶与水质注水 |
| `tabler-outline/mug` | 日常大杯或茶壶冲泡场景区分 |
| `tabler-outline/cup` | 盖碗工夫冲泡与品茗杯鉴赏 |
| `tabler-outline/award` | 代表名茶、四绝与名丛产区条目 |
| `tabler-outline/eye` | 干茶/叶底/汤色观察与买茶辨识要点 |
| `tabler-outline/alert-triangle` | 参数两说冲突提示、冲泡误区与 NO DATA 诚实声明 |
| `tabler-outline/book` | 国家标准 GB/T 30766-2014 与权威资料出处档案 |
| `tabler-outline/compass` | 六大茶类发酵光谱总览与全局分类坐标 |
| `tabler-outline/scale` | 投茶比例（1:30、1:80–1:100）与冲泡参数权衡 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | chart | grouped_bar_chart | 对比六大茶类常规冲泡建议水温的下限与上限区间（℃） |
| P09 | table | comparison_matrix | 横向全景对照六大茶类的发酵程度、关键工艺、代表名茶、汤色特征、冲泡水温与选购要点 |
| P10 | chart | line_chart | 展示碧螺春、新白茶、武夷岩茶工夫冲泡第 1 至第 4 泡出汤时间的逐泡递进曲线（秒） |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cover_tea_ink_bg.jpg | 1664x2496 | 0.67 | 封面宣纸水墨茶山与茶枝氛围背景 | Hero Background | Full-bleed atmospheric xuan-paper background with generous clean upper-left rice-paper negative space for vertical cover typography and red seal | adaptive | ai | Generated | Traditional Chinese ink-wash and delicate mineral watercolor landscape on warm xuan-paper alabaster background (#FAF8F3): soft misty layered tea-terrace hills receding gently along the bottom-right third in pale pine-soot ink washes, and one graceful drooping camellia tea branch with tender jade-green buds extending lightly from the upper-right edge; the entire upper-left and center-left two-thirds remain clean open warm xuan paper for editorial title typography; quiet museum monograph atmosphere, zero text, zero seal stamps, zero borders | none | hero_page |
| tea_botanical_sheet.png | 2496x1664 | 1.50 | 六大茶类专属水墨淡彩植物与茶器切片母表（2行×3列，供切分为6枚透明素材，不直接入页） | Illustration Sheet | Unplaced 2x3 transparent illustration sheet sliced into six standalone tea-class botanical and teaware vignettes | no-crop | ai | Generated | 2 rows by 3 columns clean illustration sheet on pure transparent RGBA background with generous empty margin between every cell and zero grid lines, boxes, frames, labels, or text. Six cohesive Chinese ink-wash and delicate mineral watercolor vignettes in matching pine-soot fine ink line and translucent wash style: (Row 1 Col 1) flat tender jade-green Longjing tea buds beside a clear slender glass teacup with pale tender-green tea liquor; (Row 1 Col 2) silvery-downy Baihao Yinzhen white tea needle buds beside a pale celadon gaiwan holding luminous pale-apricot infusion; (Row 1 Col 3) upright golden-yellow Junshan Yinzhen buds inside a tall clear glass cup with bright golden-yellow tea liquor; (Row 2 Col 1) tightly rolled roasted oolong tea leaves beside a small terracotta Chaozhou teapot and golden-orange tasting cup; (Row 2 Col 2) fine dark curled Qimen black tea strands beside a white porcelain teacup brimming with radiant amber-crimson tea liquor; (Row 2 Col 3) dark aged Pu'er tea cake wedge with loose dark tea leaves beside a matte brown Zisha clay teapot and deep mahogany tea cup | none | local |
| slice_01_green_tea.png | 568x409 | 1.39 | P03 绿茶单页茶芽与玻璃杯嫩绿茶汤插画 | Illustration | Free-floating transparent botanical ink-wash vignette anchored to the upper-right editorial margin beside green tea definition | no-crop | slice | Generated | Sliced cell (1,1) from tea_botanical_sheet.png: flat tender jade-green Longjing buds and glass cup of pale tender-green liquor | none | local |
| slice_02_white_tea.png | 650x459 | 1.42 | P04 白茶单页银毫芽叶与素青盖碗插画 | Illustration | Free-floating transparent botanical ink-wash vignette anchoring the serene left breathing column of the white tea spread | no-crop | slice | Generated | Sliced cell (1,2) from tea_botanical_sheet.png: silvery-downy Baihao Yinzhen buds and pale celadon gaiwan | none | local |
| slice_03_yellow_tea.png | 518x487 | 1.06 | P05 黄茶单页君山银针立芽与清黄茶汤插画 | Illustration | Free-floating transparent botanical ink-wash vignette integrated beside yellow tea liquor swatch and famous tea notes | no-crop | slice | Generated | Sliced cell (1,3) from tea_botanical_sheet.png: upright Junshan Yinzhen golden buds in tall glass cup with bright yellow liquor | none | local |
| slice_04_oolong_tea.png | 618x429 | 1.44 | P06 青茶乌龙干茶条索与朱泥小壶插画 | Illustration | Free-floating transparent botanical ink-wash vignette balancing the oolong fermentation range and famous tea column | no-crop | slice | Generated | Sliced cell (2,1) from tea_botanical_sheet.png: rolled oolong leaves, terracotta Chaozhou teapot, and golden-orange tasting cup | none | local |
| slice_05_black_tea.png | 560x378 | 1.48 | P07 红茶祁门纤细条索与白瓷红艳茶汤插画 | Illustration | Free-floating transparent botanical ink-wash vignette paired with the red-tea amber liquor specimen on the left editorial column | no-crop | slice | Generated | Sliced cell (2,2) from tea_botanical_sheet.png: fine curled Qimen black tea strands and white porcelain cup of bright crimson-amber liquor | none | local |
| slice_06_dark_tea.png | 626x464 | 1.35 | P08 黑茶普洱熟茶砖角与紫砂茶壶插画 | Illustration | Free-floating transparent botanical ink-wash vignette grounding the lower-right brewing and aging section of the dark tea sheet | no-crop | slice | Generated | Sliced cell (2,3) from tea_botanical_sheet.png: aged dark Pu'er tea cake wedge, loose leaves, matte Zisha teapot, and deep mahogany cup | none | local |

## IX. Content Outline

### Part 1: 封面与全局坐标

#### Slide 01 - 封面：一张纸讲清楚 · 中国茶六大类

- **Audience move**: 从“六大茶类名称繁多、记混工艺与水温”的模糊印象 → 建立“工艺与发酵轴统领全册、每页可独立速查”的清晰阅读预期
- **Relationships**: 封面主标题与副标题构成主从总纲，底部六大茶类汤色色签按发酵由浅入深构成有序预览（绿→白→黄→青→红→黑），国标锚点为全册权威背书
- **Cover impact**: 绑定钩子——“一片鲜叶，六种工艺命运：按 GB/T 30766-2014 与发酵光谱，一页看懂辨茶、选茶与冲泡”；参考构图——宣纸水墨茶山与茶枝铺陈于右下与右上，左上大面积清雅留白承载宋体大标题、朱红印章与六色茶汤微谱。
- **Composition**: 全出血暖宣纸水墨氛围底图配合左上非对称印刷排版：顶部细墨眉标“茶谱速查手账 · A4 单页典藏版”，中上区大号宋体主标题与副标题辅以朱红小印，中下区横向排列六枚茶汤色签预览（不发酵至后发酵），底部以细墨线列出国标 GB/T 30766-2014 与 10 页阅读导览。
- **Title**: 中国茶六大类
- **Core message**: 一张纸讲清楚：以制作工艺与发酵程度为轴，系统掌握中国六大基本茶类的辨识、选购与冲泡。
- **Content**:
  - 顶部眉标：一张纸讲清楚 · 中国茶谱速查手账（A4 单页可打印版）
  - 主标题：中国茶六大类
  - 副标题：从不发酵到后发酵——工艺工序、汤色特征、代表名茶与冲泡参数一册通览
  - 核心导语：同一片鲜叶，因杀青、萎凋、闷黄、做青、揉捻、渥堆等核心工序分道扬镳，演变为风味迥异的六大茶类。
  - 六大茶类发酵序列色签预览：01 绿茶（不发酵）· 02 白茶（微发酵）· 03 黄茶（轻发酵）· 04 青茶/乌龙（半发酵）· 05 红茶（全发酵）· 06 黑茶（后发酵）
  - 底部权威锚点：分类依据 GB/T 30766-2014《茶叶分类》（2014-03-27 发布，2014-10-27 实施）及中国茶叶博物馆公众科普框架；全册 10 页（总览 + 六类单页 + 全景矩阵 + 冲泡曲线与出处）
- **Images**: `cover_tea_ink_bg.jpg` 作为全出血宣纸水墨主视觉底图，左上留白区域直接承载深墨标题与导语。
- **Motion suggestion**: 封面主视觉与标题静谧显现，六色茶汤色签作为总览页发酵光谱轴的前导呼应。
- **Fact IDs**: F001, F002, F003

#### Slide 02 - 总览：六大茶类发酵光谱与常规水温对照

- **Audience move**: 从零散记忆六个茶类名 → 掌握“国标按工艺分类”的核心原则，记住六类发酵度排序与常规冲泡水温整体走向
- **Relationships**: 顶部分类原则与术语说明为前提条件；中上六段发酵光谱轴按氧化加深顺序排列六大茶类（order）；中下常规水温双柱图将六大茶类映射到具体水温上下限对比（contrast）；底部三则阅读须知约束后文理解边界
- **Composition**: 自上而下三层印刷图谱布局：顶部为国标分类原则与“乌龙茶/青茶”同义提示条；中上为横贯全幅的六段发酵光谱定位轴（含唯一有量化的青茶 8%–85% 标注及余五类 NO DATA 透明说明）；中下为主体原生分组柱状图对比六大茶类常规建议水温区间；底部为三栏简明读表指南（核心工序定位、冲泡方式区分、参数冲突两说）。
- **Title**: 六大茶类总览：以发酵光谱看清工艺与水温
- **Core message**: 国家标准以加工工艺和产品特性为核心划定六大茶类；沿不发酵至后发酵排轴，常规冲泡水温整体呈阶梯走高态势。
- **Content**:
  - 分类总纲：GB/T 30766-2014《茶叶分类》以加工工艺和产品特性为主要依据，结合茶树品种、鲜叶原料与生产地域，将茶叶分为绿、红、黄、乌龙（青）、白、黑六大类（F001）；国标称“乌龙茶”，传统六类排序常称“青茶”，两者同指一类（F001、F003）。
  - 六大茶类发酵光谱定位轴（Morph 跨页连续锚点）：
    1. 绿茶 · 不发酵（核心：杀青）
    2. 白茶 · 微发酵（核心：萎凋、干燥）
    3. 黄茶 · 轻发酵（核心：闷黄）
    4. 青茶/乌龙 · 半发酵（核心：做青；氧化度 8%–85%，F008）
    5. 红茶 · 全发酵（核心：揉捻后全程发酵）
    6. 黑茶 · 后发酵（核心：渥堆微生物发酵）
    - 数据边界声明：仅青茶在核查来源中存在 8%–85% 氧化百分数区间，其余五类具体百分数区间为 NO DATA，绝不臆造。
  - 原生分组柱状图（六大茶类常规冲泡建议水温上下限，℃，据 F027）：绿茶 80–85、白茶 85–90、黄茶 80–85、青茶 90–95、红茶 85–90、黑茶 95（下限与上限同记 95）。图注明确提示两处来源冲突：红茶工夫冲泡另说 95℃（第 5 泡 100℃，F030）；青茶另说 80–95℃（F036）。
  - 底部速查三原则：一看关键工序定归属；二按工夫盖碗与大杯/壶分法读时长；三遇冲突参数兼列两说按原料调整。
- **Visualization**: `p02-brew-temp-chart` — 原生分组柱状图（`chart/grouped_bar_chart`），横轴为绿、白、黄、青、红、黑六大茶类，纵轴为水温 70–100℃，双系列并列呈现常规冲泡下限水温与上限水温（F027），附冲突伴随注释。
- **Native-ready**: `p02-brew-temp-chart=yes`
- **Motion suggestion**: 顶部六段发酵光谱定位轴（`tea-spectrum-axis`）建立为跨页 Morph 起点，自 P02 平滑延续至 P03–P08 并在每页逐段点亮对应茶类。
- **Fact IDs**: F001, F003, F008, F027, F030, F036

### Part 2: 六大茶类单页详解

#### Slide 03 - 01 绿茶：不发酵 · 高温杀青锁住鲜嫩绿叶

- **Audience move**: 理解绿茶“不发酵”的本质是杀青灭活酶，并学会用 80–85℃ 控温避免把茶汤烫黄烫苦，分清工夫快出汤与大杯慢泡
- **Relationships**: 顶部发酵轴定位第 1 阶；五步工艺呈严格先后工序（order），其中杀青为核心转折节点；下方左栏（汤色特征与代表名茶）与右栏（水温时长、冲泡法辨析与选购要点）构成“认识茶→泡好茶”的因果对照（link / contrast）
- **Composition**: 顶部连续发酵定位条高亮绿茶嫩碧色；上区左文右图（左上 01 序号、大标题与“清汤绿叶”核心判词，右上悬浮透明水墨绿茶芽与玻璃杯插画）；中段贯通式五步燕尾工艺流并高亮第 3 步“杀青”；下区非对称双栏（左栏汤色色签+代表名茶西湖龙井四绝与碧螺春，右栏水温/工夫出汤参数、大杯与工夫区分警示卡及选购避坑要点）。
- **Title**: 01 绿茶 · 不发酵，杀青锁鲜
- **Core message**: 绿茶以高温杀青及时灭活氧化酶、阻断发酵，呈现“清汤绿叶”本味；冲泡核心是控温 80–85℃ 防烫熟变苦。
- **Content**:
  - 顶部坐标：发酵光谱第 1 位 · 不发酵（F003）
  - 核心定义：不发酵茶，关键差异在于高温杀青迅速灭活鲜叶中的酶，彻底阻断氧化反应（F003、F004）。
  - 五步核心工艺流（燕尾箭头序列）：鲜叶采摘 → 摊晾 → **杀青（关键：灭活酶、阻断氧化）** → 揉捻（做形） → 干燥（F004）。
  - 汤色与外观：“清汤绿叶”（F011）；冲泡得当时“茶汤一定嫩绿明亮”，若水温过高则茶汤容易变黄、滋味较苦（F012）。
  - 代表名茶：西湖龙井——以“色绿、香郁、味甘、形美”四绝而名扬天下（F020）；另有螺形茶如碧螺春（F031）。
  - 冲泡参数与方式辨析：
    - 常规建议水温：80–85℃（F027）
    - 工夫盖碗出汤：12 秒内起；螺形茶（碧螺春）按 15、20、30、40 秒逐泡递进（F031）
    - 冲泡方式警示：大杯日常冲泡通行“2–3 分钟”与工夫盖碗“12 秒内出汤”属不同投茶量与冲泡法，不可混作矛盾数字。
  - 选购与实操要点：细看干茶与叶底是否清亮嫩绿；宁可稍凉（80℃）不可沸水直冲嫩芽。
- **Images**: `slice_01_green_tea.png` 置放于右上留白区，以水墨淡彩呈现扁平嫩绿茶芽与清透玻璃杯嫩绿茶汤。
- **Motion suggestion**: 顶部 `tea-spectrum-axis` 承接 P02 进行 Morph 平滑过渡并高亮“01 绿茶”段；主插画与杀青关键节点温和显现。
- **Fact IDs**: F003, F004, F011, F012, F020, F027, F031

#### Slide 04 - 02 白茶：微发酵 · 不揉不炒的极简萎凋

- **Audience move**: 打破“工艺越复杂越讲究”的惯性认知，记住白茶“仅萎凋与干燥两步、不揉不炒”的极简特色，并掌握银针/牡丹与新茶/老茶的细分冲泡参数
- **Relationships**: 顶部发酵轴推进至第 2 阶；极简两步工序（萎凋→干燥，order）直接决定叶表完整保留银毫（link）；下方品类水温细分（银针 vs 牡丹）与新老出汤节奏构成条件对照（contrast）
- **Composition**: 呼吸感（`breathing`）大留白手账版式，主动与 P03 变换左右重心：顶部连续发酵条高亮白茶杏清色；中上区左图右文（左侧大片留白托出透明水墨白毫银针与素青盖碗插画，右侧呈现 02 标题、“不揉不炒”两步工艺燕尾流与银毫外观特征）；下区清爽三栏水平排版（代表名茶与 NO DATA 诚实标注 / 细分冲泡水温 / 新老白茶工夫出汤递进），留足宣纸呼吸空间。
- **Title**: 02 白茶 · 微发酵，不揉不炒
- **Core message**: 白茶工艺最简，只有萎凋和干燥两步，不经揉捻与炒青，因而完整保留满披叶表的白色银毫。
- **Content**:
  - 顶部坐标：发酵光谱第 2 位 · 微发酵（F003）
  - 极简两步工艺流：鲜叶 → **萎凋（关键：自然走水微氧化）** → 干燥；全过程不揉不炒（F005）。
  - 外观与汤色说明：叶表完整保留银毫，呈现白色（F014）；本手账严守来源边界——白茶通用茶汤颜色的权威审评表述在核查来源中记为 NO DATA，不予臆造。
  - 代表名茶：白毫银针、白牡丹（F014）。
  - 细分冲泡水温：
    - 常规参考水温：85–90℃（F027）
    - 品类细分：白毫银针以 85–95℃ 为宜；白牡丹适宜 90–100℃ 之间（F028）
  - 工夫出汤节奏（新老有别）：
    - 新白茶：前 3 泡各 10 秒，第 4 泡 20 秒，第 5 泡 30 秒（F033）
    - 老白茶：在以上基础上每泡延长 3–5 秒（F033）
  - 选购与实操要点：辨识芽叶是否完整保留银白毫毛、无揉捻破碎痕迹；按芽茶（银针）与带叶（牡丹）及年份微调水温与坐杯时间。
- **Images**: `slice_02_white_tea.png` 置于中上左侧大留白区，呈现银毫芽针与素青盖碗淡杏茶汤，营造白茶特有的静谧轻盈感。
- **Motion suggestion**: 顶部 `tea-spectrum-axis` 承接 P03 进行 Morph 平滑高亮至“02 白茶”段。
- **Fact IDs**: F003, F005, F014, F027, F028, F033

#### Slide 05 - 03 黄茶：轻发酵 · 独门“闷黄”造就黄叶黄汤

- **Audience move**: 彻底分清黄茶与绿茶的本质界线在于独有工序“闷黄”，并记住君山银针、蒙顶黄芽、霍山黄芽三大代表及“黄叶黄汤”特征
- **Relationships**: 顶部发酵轴推进至第 3 阶；顶部对比条阐明黄茶相对于绿茶的工艺增量（contrast）；中段工序流以“闷黄”双时机分支（杀青后 / 毛火后）构成有序核心（order + membership）；底部左栏三黄特征与名茶、右栏水墨立芽插画与冲泡参数相互呼应
- **Composition**: 顶部连续发酵条高亮黄茶明黄色；上区全幅核心标题与“比绿茶多一道关键工序——闷黄”对比提要带；中段五步工艺流（鲜叶→杀青→**闷黄[杀青后 / 毛火后两种节点]**→揉捻→干燥）加注支架说明；下区不对称结构：左大栏分设“黄叶黄汤与三黄特征”和“三大知名名茶+两类拓展”，右下区域安放透明水墨君山银针玻璃杯插画，上方紧贴 80–85℃ 与“比绿茶稍长 2–3 秒”简洁冲泡铭牌。
- **Title**: 03 黄茶 · 轻发酵，闷黄定色
- **Core message**: 黄茶在绿茶工艺基础上独增“闷黄”工序，在湿热作用下轻度转化，形成标志性的“黄叶黄汤”。
- **Content**:
  - 顶部坐标：发酵光谱第 3 位 · 轻发酵（F003）
  - 核心差异工序：闷黄是黄茶区别于绿茶的独有关键工序，可分为“杀青后闷黄”与“毛火后闷黄”两种路径（F006、F007）。
  - 工艺脉络：鲜叶 → 杀青 → **闷黄（关键节点：杀青后或毛火后）** → 揉捻/做形 → 干燥（F006、F007）。
  - 汤色与外观特征：主要特点为“黄叶黄汤”（F015）；君山银针“汤色橙黄明净”（F016）；霍山黄芽形似雀舌，素有“外观金黄、叶底嫩黄、汤色黄绿”的“三黄”之称（F017）。
  - 代表名茶：最广为人知的三款为君山银针、蒙顶黄芽、霍山黄芽；此外还有平阳黄汤、皖西黄大茶等（F016、F024）。
  - 冲泡参数：
    - 常规建议水温：80–85℃（F027）
    - 工夫出汤时间：比绿茶稍长两三秒（F032，即约 14–15 秒起）
  - 选购与辨识要点：认准自然闷黄而成的明净黄汤与嫩黄叶底，区分于高温烫熟或陈化发黄的绿茶。
- **Images**: `slice_03_yellow_tea.png` 置于下区右侧，描绘透明玻璃杯中直立舒展的金黄君山银针芽头与橙黄明净茶汤。
- **Motion suggestion**: 顶部 `tea-spectrum-axis` 承接 P04 进行 Morph 平滑高亮至“03 黄茶”段。
- **Fact IDs**: F003, F006, F007, F015, F016, F017, F024, F027, F032

#### Slide 06 - 04 青茶（乌龙茶）：半发酵 · 做青控温定夺花果岩韵

- **Audience move**: 理解青茶（国标称乌龙茶）横跨 8%–85% 宽广氧化区间的秘密在于精细“做青”，并看懂两套冲泡水温与工夫出汤法如何兼容使用
- **Relationships**: 顶部发酵轴推进至第 4 阶；中上氧化标尺（8%–85%）与六步工艺流（核心“做青：摇青、碰青”）共同解释风味跨度（link + order）；下区将四大名茶特色（membership）与两说水温/工夫节奏冲突（contrast）并置呈现
- **Composition**: 顶部连续发酵条高亮青茶金橙色；上区大标题（显式并标“青茶 · 国标类名：乌龙茶”）配合横跨式 **8%–85% 氧化度跨度标尺**（标出六类中唯一核查量化氧化区间）；中段五步工艺燕尾流突出第 2 步“做青（摇青/碰青造成局部氧化）”并附与红茶的温时精度对照；下区左宽右精布局——左侧上方为四大代表名茶条目（武夷岩茶/大红袍、安溪铁观音、凤凰单丛、阿里山乌龙），左侧下方为双栏冲泡参数与“90–95℃ vs 80–95℃”两说冲突提示卡；右侧上下叠放汤色界定说明（通用 NO DATA / 阿里山金黄）与透明水墨乌龙朱泥壶插画。
- **Title**: 04 青茶（乌龙茶）· 半发酵，做青生香
- **Core message**: 青茶氧化度宽达 8%–85%，依靠精密的“摇青、碰青”做青工序造就局部氧化，演绎出从清雅花香到醇厚岩韵的丰富谱系。
- **Content**:
  - 顶部坐标：发酵光谱第 4 位 · 半发酵 · 氧化区间 8%–85%（唯一核查量化区间，F003、F008）
  - 术语锚点：国标类名用“乌龙茶”，传统六类排序常称“青茶”，两者同指一类（F001、F003）。
  - 五步核心工艺流：萎凋（日光/室内） → **做青（摇青、碰青，局部氧化）** → 杀青 → 揉捻做形 → 干燥；其萎凋、揉捻、做形与烘焙虽与红茶相近，但对时间与温度的把控要求高得多（F008）。
  - 汤色说明：整类通用汤色权威表述记为 NO DATA；单品层面，阿里山乌龙被描述为金黄色茶汤（golden yellow tea，F018）。
  - 代表名茶：武夷岩茶（其中大红袍为四大名丛之一，F021、F022）、安溪铁观音（F021）、凤凰单丛（以能天然模拟多种花果香气著称，F023）、阿里山乌龙（F018）。
  - 冲泡参数（两说并列说明）：
    - 常规水温：90–95℃（F027）
    - 另说参数（Wikipedia）：80–95℃，单次冲泡 1–5 分钟（F036，偏大壶/西方冲泡法）
    - 工夫盖碗出汤：10 秒内起；武夷岩茶按 5、10、20、40 秒逐泡递进；铁观音先 10 秒浸润，随后同武夷岩茶节奏（F034）。
  - 选购要点：轻发酵清香型与重焙火岩茶跨度极大，购茶先问产区与烘焙程度，再匹配对应水温与快出汤节奏。
- **Images**: `slice_04_oolong_tea.png` 置于下区右侧，呈现紧结乌龙干茶、朱泥小壶与金橙茶汤品茗杯。
- **Motion suggestion**: 顶部 `tea-spectrum-axis` 承接 P05 进行 Morph 平滑高亮至“04 青茶（乌龙茶）”段。
- **Fact IDs**: F001, F003, F008, F018, F021, F022, F023, F027, F034, F036

#### Slide 07 - 05 红茶：全发酵 · 酶促氧化成就红艳明亮

- **Audience move**: 把握红茶“不杀青、揉捻后全程酶促氧化”的工艺本质，辨识“汤色红艳明亮”的审评标准，并理性理解红茶 85–90℃ 与 95/100℃ 两种水温主张
- **Relationships**: 顶部发酵轴推进至第 5 阶；左栏视觉图谱与红艳汤色标本作为感官锚点，与右栏五步工艺（order）和名茶/冲泡两说对比（contrast）形成清晰左右双栏对话
- **Composition**: 呼吸感（`breathing`）书卷双栏版式，打破连续密集页疲劳：顶部连续发酵条高亮红茶琥珀红色；主体采用 42:58 竖向不对称分栏——左侧大留白承载透明水墨祁门红茶条索与白瓷红艳茶杯插画，其下配“汤色红艳明亮”大号宋体引文牌与红艳琥珀色签，以及祁门红茶名茶铭牌；右侧上方为竖向/阶梯式五步工艺流（强调无杀青、第 4 步“发酵：全程酶促氧化”），右侧下方专设“水温两说对照框”（85–90℃ vs 95℃/第5泡100℃）与工夫 1:30 投茶节奏及选购贴士。
- **Title**: 05 红茶 · 全发酵，红艳明亮
- **Core message**: 红茶跳过杀青工序，在揉捻破坏细胞后进行全程酶促氧化，造就“汤色红艳明亮”的温润醇厚。
- **Content**:
  - 顶部坐标：发酵光谱第 5 位 · 全发酵（F003、F013）
  - 五步核心工艺流：鲜叶采摘 → 萎凋 → 揉捻 → **发酵（关键：全程酶促氧化，不经杀青）** → 干燥（F004）。
  - 汤色与代表名茶：“汤色红艳明亮”（F013）；代表名茶为祁门红茶（F013）。
  - 冲泡参数（显式标明材料冲突两说）：
    - 常规大杯/盖碗说：水温 85–90℃（F027）
    - 工夫冲泡说：水温约 95℃（第 5 泡提至 100℃），投茶比 1:30，出汤约 10 秒起、第 5 泡 15 秒，通常冲泡 5 泡（F030）
  - 选购与冲泡要点：优质红茶茶汤应红艳通透、明亮不发暗浑浊；日常大杯久泡可用 85–90℃ 降苦涩，工夫快出汤可取 95℃ 激发香气。
- **Images**: `slice_05_black_tea.png` 置于左侧主视觉栏，以淡彩水墨展现细紧红茶条索与盛满琥珀红艳茶汤的素白瓷杯。
- **Motion suggestion**: 顶部 `tea-spectrum-axis` 承接 P06 进行 Morph 平滑高亮至“05 红茶”段。
- **Fact IDs**: F003, F004, F013, F027, F030

#### Slide 08 - 06 黑茶：后发酵 · 温湿渥堆与时光陈化

- **Audience move**: 区分黑茶的“微生物后发酵”与红茶的“内源酶全发酵”，记住渥堆核心工序、三大代表名茶以及“先洗茶、分老嫩调温、煮饮不超 3 分钟”的实操法
- **Relationships**: 顶部发酵轴抵达终点第 6 阶；四步工艺序列（order）以“渥堆”为核心机制（霉菌主导微生物发酵+内源/外源双氧化）；下方双区结构左侧统筹代表名茶与泡饮/煮饮双路径（contrast），右侧承接紫砂茶器视觉与选购提醒
- **Composition**: 顶部连续发酵条高亮黑茶陈褐红色（完成六阶闭环）；上区深松烟墨与陈褐红双色标标题，附“微生物后发酵 ≠ 酶促全发酵”概念辨析；中段四步宽幅燕尾工艺流重点突出第 3 步“渥堆（温湿环境，主要由霉菌主导，历时数月至数年）”；下区左宽右精布局——左侧分为“汤色演化与三大名茶（普洱熟茶、湖南茯砖、广西六堡茶）”及“冲泡双模式：盖碗泡饮（先洗茶≤20s）vs 壶煮（1:80–1:100，≤3分钟）+ 原料老嫩水温分层”；右侧置放透明水墨普洱熟茶砖角与紫砂壶插画及选购要点卡。
- **Title**: 06 黑茶 · 后发酵，渥堆陈韵
- **Core message**: 黑茶先杀青揉捻、再经温湿“渥堆”进行以霉菌为主导的微生物后发酵，陈化可历数月至数年，冲泡须先洗茶且可泡可煮。
- **Content**:
  - 顶部坐标：发酵光谱第 6 位 · 后发酵（F003、F010）
  - 四步核心工艺流：杀青 → 揉捻 → **渥堆（关键：温湿环境微生物发酵，主要由霉菌主导，兼有内源酶与微生物外源氧化，历时数月至数年）** → 干燥（F009、F010）。
  - 汤色与外观说明：茶叶与茶汤随氧化加深而逐渐变深（F019）；本手账严守资料边界，“红浓”等具体审评术语在核查来源中为 NO DATA。
  - 代表名茶：普洱熟茶、湖南茯砖（F025）；广西六堡茶（常以散茶形态售卖，F026）。
  - 冲泡双模式与老嫩分层：
    - 常规建议水温：95℃（F027）；品类细分——普洱幼嫩叶用 80–85℃，粗老原料用 90–100℃（F029）
    - 工夫泡饮：先洗茶，出汤 20 秒内（F035）
    - 煮饮方式：茶水比 1:80–1:100，每次煮饮不超过 3 分钟（F035）
  - 选购与实操要点：辨明散茶（如常见六堡）与紧压茶（砖/饼）及原料嫩度；务必先洗茶润醒，煮茶切忌久煮过浓。
- **Images**: `slice_06_dark_tea.png` 置于下区右侧，呈现黑茶熟普茶砖角、干茶与紫砂茶壶深褐茶杯。
- **Motion suggestion**: 顶部 `tea-spectrum-axis` 承接 P07 进行 Morph 平滑高亮至终点“06 黑茶”段，完成六大茶类全光谱闭环。
- **Fact IDs**: F003, F009, F010, F019, F025, F026, F027, F029, F035

### Part 3: 全景速查与冲泡来源档案

#### Slide 09 - 全景对照：中国茶六大类一表速查矩阵

- **Audience move**: 将前六页分散知识整合为一张可打印贴墙或夹页的横向速查总表，同时牢记三处常见参数冲突边界
- **Relationships**: 主体六行七列矩阵构成六大茶类 × 六大维度的交叉对照（contrast / membership）；底部三栏冲突速记带对矩阵中的水温与时长边界作强制补充（link）
- **Composition**: 高度秩序感的印刷速查表版式：顶部紧凑眉标与标题；中段铺展全幅原生语义对照矩阵（占画布主体高度，每行以茶类专属汤色小竖标领起，行高充裕无拥挤）；底部细墨线区隔出三栏“冲泡参数冲突与边界速记”（红茶水温两说 / 青茶水温两说 / 绿茶工夫与大杯区分）。
- **Title**: 六大茶类全景对照速查矩阵
- **Core message**: 沿发酵程度自浅入深一表贯通六大茶类的关键工序、代表名茶、汤色特征、建议水温与辨识冲泡要点。
- **Content**:
  - 原生全景对照表（6 行茶类 × 7 列维度）：
    - 列头：茶类 | 发酵程度 | 关键工艺 | 代表名茶 | 汤色 / 外观 | 冲泡水温 | 选购与冲泡要点
    - 绿茶：不发酵 | 摊晾→杀青(灭酶)→揉捻→干燥 | 西湖龙井、碧螺春 | 清汤绿叶、嫩绿明亮 | 80–85℃（工夫≤12s起） | 选嫩绿清亮；忌沸水烫黄变苦
    - 白茶：微发酵 | 仅萎凋与干燥（不揉不炒） | 白毫银针、白牡丹 | 叶表满披银毫（汤色 NO DATA） | 85–90℃（银针85–95/牡丹90–100） | 看完整银毫；老白茶每泡+3–5s
    - 黄茶：轻发酵 | 绿茶工艺+独有“闷黄” | 君山银针、蒙顶/霍山黄芽 | 黄叶黄汤；橙黄明净/三黄 | 80–85℃（比绿茶长2–3s） | 辨自然黄汤；区分于烫黄绿茶
    - 青茶(乌龙)：半发酵(8–85%) | 萎凋→做青(摇/碰青)→杀青→揉捻→干燥 | 武夷岩茶(大红袍)、铁观音、凤凰单丛 | 通用 NO DATA（阿里山金黄） | 90–95℃（另说80–95℃） | 先问焙火度；岩茶5/10/20/40s
    - 红茶：全发酵 | 萎凋→揉捻→全程发酵→干燥 | 祁门红茶 | 汤色红艳明亮 | 85–90℃（工夫95/100℃） | 看红艳通透；1:30工夫约5泡
    - 黑茶：后发酵 | 杀青→揉捻→渥堆(霉菌发酵)→干燥 | 普洱熟茶、湖南茯砖、广西六堡 | 随氧化加深变深（红浓 NO DATA） | 95℃（嫩叶80–85/粗老90–100） | 务必先洗茶；煮饮≤3分钟
  - 底部三处源数据冲突速记：
    - 冲突 1 · 红茶水温：常规 85–90℃（F027）vs 工夫 95℃、第 5 泡 100℃（F030）
    - 冲突 2 · 青茶水温：常规 90–95℃（F027）vs 另说 80–95℃、1–5 分钟（F036）
    - 冲突 3 · 绿茶时长：大杯 2–3 分钟 vs 工夫 ≤12 秒起（不同冲泡法，不可混写）
- **Visualization**: `p09-tea-comparison-matrix` — 原生语义对照表（`table/comparison_matrix`，schema `ppt-master.semantic-table.v2`），完整编码表头样式、行交替底色、第一列茶类强调色与细墨线网格。
- **Native-ready**: `p09-tea-comparison-matrix=yes`
- **Motion suggestion**: 全景矩阵整体平稳入场，底部三栏冲突速记随逻辑顺次显现。
- **Fact IDs**: F001, F003, F004, F005, F006, F007, F008, F009, F010, F011, F012, F013, F014, F015, F016, F017, F018, F019, F020, F021, F022, F023, F024, F025, F026, F027, F028, F029, F030, F031, F032, F033, F034, F035, F036

#### Slide 10 - 冲泡出汤曲线与权威来源索引

- **Audience move**: 将冲泡时间规律具象为直观递进曲线，并带走一份经得起核查的国标与公开资料溯源清单，完成从学习到日常查用的闭环
- **Relationships**: 上区工夫出汤递进折线图呈现三类代表茶在第 1–4 泡上的节奏对比（order + contrast），并附其余三类补充参数（membership）；中区四条冲泡总则提炼全册实操要点（link）；下区双栏出处档案锚定全部 F001–F036 证据链
- **Closing impact**: 绑定收束结论——“看懂工艺定茶类，按嫩度控水温，分工夫与大杯控出汤：一张经得起溯源的茶谱，就是最好的日常饮茶指南”；参考构图——上段原生折线图与三类补充条，中段清爽四则实操口诀，下段编辑体双栏文献来源档案与朱红完结印。
- **Composition**: 印刷尾页图鉴与文献档案合璧布局：顶部眉标与标题；上半幅（约 46% 高度）为原生折线图展示碧螺春、新白茶、武夷岩茶工夫第 1–4 泡出汤秒数递进及另三类简要参数条；中段（约 16% 高度）为四栏精炼冲泡口诀带；下半幅（约 30% 高度）为浅宣纸底双栏权威文献出处清单（F001–F036 完整归类）及透明 NO DATA 编纂说明与尾印。
- **Title**: 工夫出汤节奏曲线与权威来源索引
- **Core message**: 工夫冲泡遵循“前泡快出、逐泡递增”的客观节律；全册每一项工艺、汤色与冲泡数值均对应公开国标与权威文献出处。
- **Content**:
  - 原生折线图（代表茶类工夫冲泡第 1–4 泡出汤时间递进，单位：秒）：
    - 碧螺春（绿茶·F031）：第 1 泡 15s → 第 2 泡 20s → 第 3 泡 30s → 第 4 泡 40s
    - 新白茶（白茶·F033）：第 1 泡 10s → 第 2 泡 10s → 第 3 泡 10s → 第 4 泡 20s（注：第 5 泡 30s；老白茶每泡延长 3–5s）
    - 武夷岩茶（青茶·F034）：第 1 泡 5s → 第 2 泡 10s → 第 3 泡 20s → 第 4 泡 40s（注：铁观音先 10s 浸润后同节奏）
  - 其余三类出汤补记：黄茶比绿茶稍长 2–3 秒（F032）；红茶 1:30 投茶约 10 秒起、第 5 泡 15 秒（F030）；黑茶先洗茶、出汤 20 秒内，煮饮 1:80–1:100 且每次不超过 3 分钟（F035）。
  - 日常冲泡四则速记：
    1. 嫩芽低温（80–85℃ 防烫熟），粗老高温（90–100℃ 析内质）
    2. 工夫盖碗快出汤（5–20 秒起），大杯闷泡降投茶延时长
    3. 遇两说水温不死记，依茶条老嫩与出汤快慢灵活取舍
    4. 宁缺毋滥守事实，未载百分数与审评词如实留白不臆测
  - 权威资料与事实出处档案（F001–F036）：
    - 国家标准全文公开：GB/T 30766-2014《茶叶分类》（2014-03-27 发布，2014-10-27 实施）— F001, F002
    - 中国茶叶博物馆《空中茶课堂（二）：茶的分类》— F003, F005, F006, F011, F013, F014, F020, F021, F024, F025
    - 科普中国·人民网《中国六大茗茶的制作工艺与保存方法》— F004, F009
    - 界面新闻《不同茶类茶叶冲泡原理及水温》— F012, F027, F028, F029
    - 爱普茶网《六大茶类冲泡方法：泡好一杯茶，出汤时间很重要》— F030, F031, F032, F033, F034, F035
    - Wikipedia（Oolong / Fermented tea）— F008, F010, F018, F019, F022, F023, F026, F036
    - 百度百科《黄茶》与饮茶者之家《中国四大黄茶》— F007, F015, F016, F017
- **Visualization**: `p10-steep-progression-chart` — 原生折线图（`chart/line_chart`），横轴为第 1 泡至第 4 泡，纵轴为出汤时间 0–45 秒，三条折线以绿茶嫩碧、白茶杏清、青茶金橙区分绘制，数据点精确标出秒数。
- **Native-ready**: `p10-steep-progression-chart=yes`
- **Motion suggestion**: 折线图与文献档案沉稳收束，全册以典藏茶谱尾印画上句点。
- **Fact IDs**: F001, F002, F003, F004, F005, F006, F007, F008, F009, F010, F011, F012, F013, F014, F015, F016, F017, F018, F019, F020, F021, F022, F023, F024, F025, F026, F027, F028, F029, F030, F031, F032, F033, F034, F035, F036

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 以温柔耐心的茶席讲解员口吻，严格基于每页最终 SVG 内容与 F001–F036 核查事实撰写全简体中文讲稿；自然带出工艺因果、冲泡体感提醒、两说冲突的实操选择及页间衔接，不编造页外未经核实的数据。
- **Total duration**: 约 8–10 分钟（每页 45–65 秒，适合茶课分享或配合单页手账语音导览）
- **Notes style**: 温润、通俗、有茶席画面感的教学式口语说明，兼顾事实准确与听众记忆点。
- **Presentation purpose**: 以“一张纸讲清楚”的单页速查手册形态，帮助普通饮茶者建立中国茶六大类的发酵光谱坐标，掌握核心工序、辨识特征与科学冲泡方法。
