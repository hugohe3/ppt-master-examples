<!-- ppt-master-schema: design-spec/v1 -->
# ds5_10_garden_ink_ppt169_20261218 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ds5_10_garden_ink_ppt169_20261218 |
| Canvas Format | PPT 16:9 (1280×720) — `ppt169` |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | 建筑与景观设计师、传统文化美学研究者与人文艺术读者；对江南园林与宋画有基础兴趣，关心可迁移的东方空间方法 |
| Communication Intent | 先以“一亩方塘何以装下万里江山”的审美追问入场，再以四大名园实测数据、四大造园手法、移步换景五重序列、郭熙三远法、五墨留白色谱逐层拆解“咫尺千里”的空间机制，最后落脚于古今共鸣与三条可迁移的当代设计法则 |
| Desired Audience Outcome | 观众能复述“咫尺千里”的核心命题与四组关键结构（四园数据、四法、五重序列、三远法、五墨比例），并在会后以“游园三问”慢读手册与一页速记反复回味、迁移到自己的空间与视觉实践中 |
| Core Message / Ask / Action | 江南园林的“大”与物理占地无关：它借画理入园、移步换景、虚实留白，在有限院墙内以水面、框漏、曲廊与色彩比例造出“咫尺之内再造乾坤”的无尽时空纵深 |
| Delivery Context | 东方空间美学专题分享现场（主讲人引导，约 16–20 分钟，16:9 大屏），会后作为慢读视觉手册供读者逐页细读与查阅 |
| Artifact Afterlife | 会后慢读手册、建筑与景观设计工作坊参考资料、东方美学专题分享归档 |
| Reading Mode | balanced — 现场分享与独立慢读并重：每页一个主断言，配结构化证据与必要细节，页间留出呼吸 |
| Content Strategy | balanced — 封闭材料（`brief_ds5_10_silk_road_ink.md`）的全部事实、引文、数值、年代、手法与关系原样保留；仅做叙事重组、层级提炼与由原文直接转译的版式/提问设计，不引入外部数据或史实 |
| Design Style | “一纸江南 · 咫尺千里”：mode `custom`（narrative + instructional）+ visual_style `ink-wash`；温润宣纸留白、松烟墨阶层次、淡竹青点染、极克制的朱砂印章红，苏州古典园林高清公版实景图作真实证据 |
| AI Image Acquisition Path | not applicable（image_usage: web；全部图像来自 Wikimedia Commons 公版或开放许可园林实景与古画） |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — 用户明确要求完整演讲稿，确认环节已全权委托 |
| Custom Animations | enabled — 用户明确要求克制的页面过渡与原生元素动画，确认环节已全权委托 |
| Narration Audio | disabled — 默认关闭，用户未要求旁白音频 |
| Created Date | 2026-12-18 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 左右 64；上 40；下 36 |
| Content Area | x 64–1216，y 40–684；页脚基线 y≈700 |

## III. Visual Theme

### Theme Style

- **Mode**: `custom`
- **Mode References**: `narrative`, `instructional`
- **Mode Behavior**: 以叙事弧线立境——封面与开篇用“一亩方塘，何以装下万里江山”的追问与郭熙引文建立审美势能；中段转入教学式拆解（实测数据、四法、五重序列、三远法、五墨谱），每页收束为一个可带走的空间单位；末段以古今共鸣与三条“咫尺千里”法则完成迁移，再以慢读三问与深墨收官收束情绪。
- **Visual style**: `ink-wash`
- **Theme**: 一纸江南 —— 温润宣纸为底、松烟墨为骨、淡竹青为气、一点朱砂为印；宣纸留白承担结构，真实园林实景与宋画作为墨色证据嵌入版面
- **Tone**: 清雅、克制、悠远；如展开一册手工装帧的园记，慢而有余味
- **Delegated direction comparison**: Direction A “一纸江南 · 咫尺千里”（`narrative+instructional` × `ink-wash`，selected）——最贴合用户指定的东方水墨留白气质，兼顾慢读密度与分享节奏，公版园林实景与原生图表在纸底上并置；Direction B “素问数据卷”（`pyramid` × `data-journalism`）——图表密度更高，但冲淡水墨留白与诗性开合；Direction C “深墨展卷”（`showcase` × `photo-editorial`）——满幅深色摄影更具戏剧性，但慢读表格与文字检索体验下降。选定 A。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F5EFE4 | 温润宣纸主底（全案默认纸色） |
| Secondary background | #EAE2D1 | 旧纸分区、表头/带底、浅色面板 |
| Paper deep | #DDD3BE | 浅墨痕底、分隔带、选中列底 |
| Primary | #1F2522 | 松烟墨主色：标题、主结构线、深墨块与印章外的主墨 |
| Ink soft | #3F4A44 | 淡墨：次级标题、图标、细笔触 |
| Accent | #AE3B2B | 朱砂印章红：印章、关键数字、点睛强调（极克制） |
| Accent soft | #D48E7D | 深墨底上的朱砂柔化文字/图元 |
| Secondary accent | #557A69 | 淡竹青（深调）：次强调、竹青文字、数据序列 |
| Bamboo light | #86A08E | 浅竹青：图表辅助、淡墨笔触 |
| Body text | #282D29 | 正文与核心说明 |
| Secondary text | #66645A | 副文、图注、注释、轴文 |
| Divider | #D3C9B4 | 发丝线、表格边界、页眉页脚分隔 |
| Dark background | #1B211E | 封面/收官深墨底与反白页 |
| Dark panel | #262D29 | 深墨底上的次级面板 |
| On dark | #F2ECDF | 深墨底主文字（宣纸反白） |
| On dark muted | #A6ADA2 | 深墨底次级文字 |
| Wall white | #E8DFCC | 五墨“粉墙留白”图表段与纸白色块 |
| Water | #7C9A93 | 池水青：理水语义、辅助图元 |
| Bamboo tint | #DEE7DC | 竹青浅底 |
| Seal tint | #EFDCD4 | 朱砂浅底 |
| Gold | #B08A52 | 泥金：点睛雅色辅助与极小面积高光 |
| Muted | #97927F | 弱化注记与次要刻度 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 楷体书写感，清雅骨力，与宋画题跋同调 | KaiTi | Georgia | serif |
| Display | 超大楷体/衬线，封面与收官的第一视觉 | KaiTi | Georgia | serif |
| Body | 干净现代无衬线，长文、表格与注释清晰 | Microsoft YaHei | Arial | sans-serif |
| Hero stat | 大号衬线数字，作为数据锚点 | Georgia | KaiTi | serif |
| Pull quote | 楷体拉引句，放大题跋语气 | KaiTi | Georgia | serif |
| Section numeral | 章节式大号序号与中文数字 | Georgia | KaiTi | serif |

- **Typography upgrade (Reference)**: 若目标设备统一安装思源宋体/霞鹜文楷等开源字族，可在保持楷体标题×黑体正文对比的前提下自行替换；交付导出仍使用下表 PPT 安全字体
- **Title stack**: `Georgia, KaiTi`
- **Display stack**: `Georgia, KaiTi`
- **Body stack**: `Arial, Microsoft YaHei`
- **Hero stat stack**: `Georgia, KaiTi`
- **Pull quote stack**: `Georgia, KaiTi`
- **Section numeral stack**: `Georgia, KaiTi`

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| cover_title | 104 |
| hero_stat | 80 |
| section_num | 56 |
| pull_quote | 32 |
| title | 40 |
| subtitle | 24 |
| body | 22 |
| body_compact | 18 |
| card_title | 28 |
| method_name | 36 |
| stage_title | 27 |
| law_word | 70 |
| emotion_char | 64 |
| annotation | 16 |
| label | 14 |
| footnote | 12 |
| page_number | 12 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 每页左上以朱砂小方印 + 章节题眉定位，落到 40 px 楷体标题；主体由一张“主墨面”（原生图表/表格、四象限、序列图或实景大图）承担意义，页末以发丝线、引句或关键发现收束
- **Composition tendency**: 宣纸留白优先，非对称、卷轴式构图；数据与参考页密度适中但不拥挤，避免重复卡片盒与投影堆叠；深墨仅用于封面边角与收官形成首尾呼吸
- **Cross-page continuity**: 左上朱砂小方印 + 中文数字题眉（壹 至 拾）、右上英文栏目索引、底部发丝线 + “咫尺千里 · 宋代江南园林与山水画的空间哲学” + 页码；P03/P04/P08 图表统一用竹青-墨-朱砂语义色；封面“咫尺千里”与收官“咫尺之内，再造乾坤”呼应
- **Spacing posture**: 留白大而有意；P03/P06/P07 等信息密集页以 18–22 px 正文与 24 px 栏距保持可读；P02/P09/P11 以呼吸为主
- **Spacing anchors**: 页边距 64 px；上 40 px；底 36 px；块间距 24 px；栏间距 24 px；正文行距 33 px（22 × 1.5）；标题行距 48 px
- **Infographic motifs**: P03 实测对照表 + 关键发现；P04 双轴原生图表 + 0.54 ha 数据锚点；P05 四象限图谱（朱砂中心印）；P06 五重节奏序列（收放曲线游线）；P07 三远法对照表 + 三远镜位示意图 + 《早春图》；P08 原生环图 + 四色材质色谱带；P09 双图对页 + 语汇转译对照；P10 三条法则大字竖列；P11 游园三问 + 月洞门实景；P12 深墨收官 + 一页速记

## VI. Icon Usage Specification

- **Primary bundled library**: `tabler-outline`
- **Stroke Width**: `1.5`
- **Brand-logo library**: none

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/mountain | 三远法、远山借景、高远仰视 |
| tabler-outline/door | 入口、尘嚣收束、隔景与障景 |
| tabler-outline/building-arch | 月洞门、框景、苏州博物馆几何转译 |
| tabler-outline/window | 漏窗花窗、漏景、框景 |
| tabler-outline/frame | 框景、画框裁取、版面留白 |
| tabler-outline/ripple | 理水、水面占比、彩霞池 |
| tabler-outline/droplet | 五墨、水墨、淡墨层次 |
| tabler-outline/wind | 虚实相生、竹影与呼吸感 |
| tabler-outline/route | 移步换景、游观动线、五重序列 |
| tabler-outline/plant-2 | 修竹、竹青、花木 |
| tabler-outline/leaf | 青绿、自然、四时 |
| tabler-outline/brush | 画理入园、笔墨、五墨 |
| tabler-outline/compass | 三远法、章法、以小见大 |
| tabler-outline/book-2 | 慢读手册、游园三问 |
| tabler-outline/stairs-up | 登高回望、山亭 |
| tabler-outline/sun | 天光云影、明暗转折 |
| tabler-outline/ruler-measure | 尺度对照、实测数据 |
| tabler-outline/layers-subtract | 几何切片、转译、空间分层 |
| tabler-outline/eye | 游观视线、借景、框景 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P03 | table | table/record_table | 江南四大名园空间尺度与理水占比实测对照：沧浪亭 / 网师园 / 拙政园 / 留园 × 始建年代、占地面积、水面占比、核心空间特征 |
| P04 | chart | chart/dual_axis_line_chart | 四园占地面积（柱，主轴，公顷：1.08 / 0.54 / 5.20 / 2.33）与水面面积占比（线，次轴，%：18 / 31 / 58 / 22）双轴对照 |
| P07 | table | table/comparison_matrix | 郭熙三远法对照：高远 / 深远 / 平远 × 《林泉高致》美学定义、园林实体空间转译手法、引发的观者心境 |
| P08 | chart | chart/donut_chart | 五墨留白比例构成：粉墙留白 42%、水木青绿 28%、黛瓦墨石 20%、点睛雅色 10% |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| zhuozheng_pond.jpg | 4800×3840 | 1.25:1 | P01 封面右侧满高主视觉 | Photo | #P1-02 side image half-bleed + #M2-01 directional scrim | adaptive | web | Sourced | 苏州拙政园临水亭榭实景（Humble Administrator's Garden November 2017）；Wikimedia Commons © King of Hearts，CC BY-SA 4.0，需署名；竖向裁切保留临水亭榭、水面倒影与白墙，左缘以纸色渐隐与文字区衔接 | none | hero_page |
| liuyuan_corridor.jpg | 4000×3000 | 1.33:1 | P02 开篇右侧实景（留园竹径与月门） | Photo | #P1-12 framed figure + #M3-01 restrained frame | adaptive | web | Sourced | 留园竹径夹道实景：两侧修竹与木栏夹出狭长步道，尽处月洞门框住园景；Wikimedia Commons © Another Believer，CC BY-SA 4.0，需署名；横向裁切保留竹径纵深与月门 | none | local |
| wangshiyuan_pool.jpg | 4064×3048 | 1.33:1 | P04 右栏实证配图（网师园彩霞池） | Photo | #P1-12 framed figure | adaptive | web | Sourced | 网师园彩霞池实景：居中水面聚气、睡莲点缀，四周白墙亭榭回廊围合的小见大格局；Wikimedia Commons © Hehua，CC BY 4.0，需署名；横向裁切保留池面、睡莲与临水亭榭 | none | local |
| bamboo_wall.jpg | 2048×1536 | 1.33:1 | P06 第二重·曲廊抑景锚点图 | Photo | #P1-12 framed figure | adaptive | web | Sourced | 苏州古典园林（联合国教科文组织世界遗产）曲廊实景：白墙、木柱与连续漏窗，廊外透出庭院小景；Wikimedia Commons © Francesco Bandarin，CC BY-SA 3.0 IGO，需署名；横向裁切保留廊道漏窗与白墙 | none | local |
| liuyuan_pond.jpg | 5472×3648 | 1.5:1 | P06 第四重·豁然开朗锚点图；P09 传统园林左栏主图 | Photo | #P1-12 framed figure + #P1-02 side image | adaptive | web | Sourced | 留园中心水面实景：宽阔水池、对岸涵碧山房与明瑟楼倒影、叠石与绿荫；Wikimedia Commons © Zhangzhugang，CC BY-SA 4.0，需署名；P06 小图保留池面与亭榭，P09 大图保留水面与山石层次 | none | local |
| moon_gate.jpg | 2816×2112 | 1.33:1 | P11 游园三问主视觉（月洞门） | Photo | #P1-07 / #P1-12 framed figure | adaptive | web | Sourced | 苏州园林博物馆月洞门实景：圆形门洞如天然画框，白墙树影与太湖石、门内园路相映；Wikimedia Commons © Pvt pauline，CC BY-SA 3.0，需署名；横向裁切保留完整圆形洞门 | none | local |
| suzhou_museum.jpg | 3922×2942 | 1.33:1 | P09 当代极简右栏主图（苏州博物馆） | Photo | #P1-02 side image | adaptive | web | Sourced | 贝聿铭苏州博物馆主庭院片石假山实景：白墙为纸、片石为山、水面倒影成双；Wikimedia Commons © lienyuan lee，CC BY 3.0，需署名；横向裁切保留片石假山全线、几何白墙与倒影 | none | local |
| east_spring.jpg | 4272×6240 | 0.68:1 | P07 右侧郭熙《早春图》立轴 | Artwork | #P1-12 framed figure | no-crop | web | Sourced | 北宋郭熙《早春图》立轴全幅：台北故宫博物院藏，Public Domain；保留全幅构图与题跋位置，不裁切 | none | local |

## IX. Content Outline

### Part 1: 入境 · 咫尺之问

#### Slide 01 - 封面：咫尺千里

- **Audience move**: 从“一场东方美学分享” → 被“咫尺千里”四个大字与一池园林实景击中，立刻进入安静、专注的审美状态
- **Relationships**: `contrast`（“咫尺”之小与“千里”之大的张力）；`membership`（画理入园 · 移步换景 · 虚实留白 三词共属一园）
- **Composition**: 左侧大片宣纸留白承载超大楷体“咫尺千里”与朱砂方印，右侧 480 px 满高切入拙政园主水面实景，左缘以纸色渐隐与文字区相接；底部三词题记与页脚收束；不使用通用卡片网格
- **Title**: 咫尺千里
- **Core message**: 宋代江南园林与山水画的“咫尺千里”空间哲学——一份东方空间美学专题分享与慢读手册
- **Content**:
  - 题眉：东方空间美学专题分享 · 慢读手册
  - 主标题：咫尺千里
  - 副标题：宋代江南园林与山水画的空间哲学
  - 引句：一亩方塘，何以装下万里江山？
  - 三词题记：画理入园 · 移步换景 · 虚实留白
  - 朱砂印章：咫尺
  - 底部：2026 · 专题分享 / 十二页慢读
- **Images**: `zhuozheng_pond.jpg`（右侧满高主视觉；图注：拙政园临水亭榭 — © King of Hearts / Wikimedia Commons / CC BY-SA 4.0）
- **Cover impact**: 104 px 楷体“咫尺千里” + 朱砂方印“咫尺” + 拙政园池水亭榭竖向切面 + 追问引句，形成如展开卷首的展览海报级第一眼
- **Fact IDs**: none（封闭简报材料）
- **Motion suggestion**: 主标题与引句依次淡入上移，右侧实景极缓慢放大（Ken Burns 式强调），印章最后轻轻落定；不使用旋转或闪烁

#### Slide 02 - 开篇：一亩方塘，何以装下万里江山？

- **Audience move**: 把江南园林当作“好看的老院子” → 理解它是在局促宅院内以画理、节奏与留白造出无尽纵深的空间哲学，并形成与西方中轴对称传统的对照
- **Relationships**: `contrast`（凡尔赛宫中轴对称、征服自然 vs 宋明江南私家园林咫尺再造乾坤）；`membership`（画理入园、移步换景、虚实留白三法共同支撑“咫尺千里”）
- **Composition**: 左侧 55% 宣纸题跋区：楷体大引句“不下堂筵，坐穷泉壑”与出处、正文、三词竖排题记；右侧 45% 竖幅留园竹径月门实景，底部以小字图注收口；背景一角淡墨山痕
- **Title**: 一亩方塘，何以装下万里江山？
- **Core message**: 郭熙《林泉高致》言君子爱山水在于“不下堂筵，坐穷泉壑”；与凡尔赛宫以中轴对称征服自然不同，宋明江南私家园林在局促城郭宅院之内，借画理入园、移步换景、虚实留白，在不足数亩的庭院里生出“咫尺之内再造乾坤”的无尽时空纵深
- **Content**:
  - 题眉：壹 / 开篇意境
  - 引文：君子爱山水，在于“不下堂筵，坐穷泉壑”。——《林泉高致》· 郭熙（北宋）
  - 正文：与西方凡尔赛宫以中轴对称征服自然不同，宋明江南私家园林追求在局促的城郭宅院之内，借助画理入园、移步换景、虚实留白，让不足数亩的庭院生出“咫尺之内再造乾坤”的无尽时空纵深。
  - 三词题记：画理入园｜以山水画理入园 ／ 移步换景｜游观中的节奏序列 ／ 虚实留白｜粉墙为纸，光影为墨
  - 收束句：不是把山水搬进院子，而是把院子变成山水。
- **Images**: `liuyuan_corridor.jpg`（右侧竖幅实景；图注：留园 · 竹径尽处见月门 — © Another Believer / Wikimedia Commons / CC BY-SA 4.0）
- **Data class: scenario**: none（引文、对照与三词均来自原文）
- **Motion suggestion**: 引文逐行淡入，正文与三词依次上移；右侧实景静止；无跨页 Morph 绑定

### Part 2: 造境 · 四把尺子

#### Slide 03 - 四大名园：江南四大名园空间尺度与理水占比对照

- **Audience move**: 对四大名园只有名字与印象 → 拿到一份可逐项比较的实测数据表，记住网师园 0.54 公顷 / 31% 水面这一反直觉证据
- **Relationships**: `membership`（四座名园构成江南四大名园样本）；`contrast`（占地 0.54–5.20 公顷、水面占比 18%–58% 的悬殊差异）；`link`（水面占比与核心空间特征相互印证）
- **Composition**: 全宽原生实测对照表居中（5 列 × 4 行，水面占比列突出），页顶题眉与标题；页底以细发丝线分出“核心发现”带：超大“0.54 公顷 / 31%”与一句洞察横向展开
- **Title**: 四座名园，四种把山水请进院墙的方法
- **Core message**: 江南四大名园实测对照显示：沧浪亭 1.08 公顷（18%，以园外河水借景为主）、网师园 0.54 公顷（31%）、拙政园 5.20 公顷（58%）、留园 2.33 公顷（22%）——园林的“大”与物理占地无关
- **Content**:
  - 题眉：贰 / 实测对照
  - 副题：江南四大名园空间尺度与理水占比对照（实测空间数据）
  - 表格：园林名录｜始建年代｜占地面积（公顷）｜水面面积占比（%）｜核心空间特征
  - 沧浪亭｜北宋（1044）｜1.08｜18%（以园外河水借景为主）｜未入园先见水，复廊漏窗融通内外
  - 网师园｜南宋（1174）｜0.54｜31%｜以小见大巅峰，彩霞池居中聚气
  - 拙政园｜明代（承宋画理）｜5.20｜58%｜旷远疏朗，水体为骨、岛屿亭榭相望
  - 留园｜明代（1593）｜2.33｜22%｜建筑空间序列收放极致，四区风格递变
  - 核心发现：园林的“大”与物理占地无关——仅 0.54 公顷（约 8 亩）的网师园，凭借 31% 居中水面与四周回廊亭台的多重折转，游览心理尺度宛如置身数十亩山林。
- **Visualization**: `p03-garden-scale` — `table/record_table`（4 条记录 × 5 列；水面占比列右对齐并突出；完整保留核心空间特征）
- **Native-ready**: `p03-garden-scale=yes`
- **Data class: scenario**: none（全部来自原文实测表与核心发现）
- **Motion suggestion**: 表格按行依次淡入；底部“0.54 / 31%”与核心发现句最后上移出现

#### Slide 04 - 尺与景：园林的“大”，不取决于占地

- **Audience move**: 读完表格仍停留在数字表面 → 通过双轴图表一眼看出“占地极差近十倍、水面占比与空间折转决定心理尺度”的悖论
- **Relationships**: `contrast`（占用地面积极小、极值的反差：0.54 vs 5.20 公顷）；`link`（水面占比与围合亭廊的折转共同放大心理尺度）；`order`（按表格顺序：沧浪亭 → 网师园 → 拙政园 → 留园）
- **Composition**: 左侧 62% 原生双轴图（朱砂柱为占地、竹青线为水面占比）；右侧 34% 以“0.54 公顷 · 31%”大号衬线数字与网师园彩霞池实景图形成证据柱，底部一条小字注记收口
- **Title**: 尺与景：园林的“大”，不取决于占地
- **Core message**: 四园占地从 0.54 到 5.20 公顷相差近十倍，水面占比从 18% 到 58%；0.54 公顷（约 8 亩）的网师园以 31% 居中水面与四周回廊亭台的多重折转，让游览心理尺度宛如置身数十亩山林
- **Content**:
  - 题眉：叁 / 数据里的悖论
  - 图表：沧浪亭 / 网师园 / 拙政园 / 留园；占地面积（公顷）：1.08 / 0.54 / 5.20 / 2.33；水面面积占比（%）：18 / 31 / 58 / 22
  - 数据锚点：0.54 公顷（约 8 亩）· 31% 居中水面
  - 解读：占地最大的拙政园（5.20 公顷）以 58% 水面成就旷远疏朗；占地最小的网师园（0.54 公顷）以 31% 居中水面聚气，借四周回廊亭台多重折转，游览心理尺度宛如数十亩山林
  - 注释：数据口径同前页实测对照；面积为公顷，水面占比为百分比
- **Visualization**: `p04-area-water` — `chart/dual_axis_line_chart`（categories：沧浪亭/网师园/拙政园/留园；主序列“占地面积（公顷）”柱：[1.08, 0.54, 5.20, 2.33]；次序列“水面面积占比（%）”线：[18, 31, 58, 22]）
- **Native-ready**: `p04-area-water=yes`
- **Images**: `wangshiyuan_pool.jpg`（右栏实证配图；图注：网师园彩霞池 — © Hehua / Wikimedia Commons / CC BY 4.0）
- **Data class: scenario**: none（全部数值来自原文；极差为直接比较）
- **Motion suggestion**: 柱形按四园顺序升起，折线随后描出；右侧“0.54 / 31%”与实景图最后淡入

#### Slide 05 - 四大造园手法：四象限图谱

- **Audience move**: 知道“借景、框景、漏景、隔景”几个名词 → 在四象限图谱中看清四种手法的关键词、操作与经典案例，理解它们共同如何扩张有限庭院
- **Relationships**: `membership`（借景、框景、漏景、隔景与障景四法同属“造园四法”）；`contrast`（内外连通 ↔ 欲露还藏 ↔ 先抑后扬的不同空间策略）；`link`（各法皆以有限院墙为画框，导向“咫尺千里”）
- **Composition**: 2×2 四象限图谱铺满主体：细墨十字分隔四象限，中心置朱砂方印“四法”；每象限左上为超大淡墨单字水印（借/框/漏/隔）+ 手法名 + 八字关键词，下接两行说明与案例；不用圆角卡片与投影
- **Title**: 园有千法，先记住这四笔
- **Core message**: 借景（内外连通·视觉扩张）、框景（以小见大·空间成画）、漏景（欲露还藏·虚实相生）、隔景与障景（先抑后扬·延展时间）——四种手法从视线、画框、遮掩与时间四个方向，把有限庭院变成无限山水
- **Content**:
  - 题眉：肆 / 造园四法
  - Ⅰ 借景｜内外连通 · 视觉扩张：把园外远山、古塔、天光云影引入院内视线焦点。例：拙政园巧借一公里外的北寺塔，沧浪亭借园外一泓碧水
  - Ⅱ 框景｜以小见大 · 空间成画：以月洞门、八角窗、长方形花窗作天然画框，裁取窗外一枝修竹、一块太湖石，瞬间化立体为宋人小品册页
  - Ⅲ 漏景｜欲露还藏 · 虚实相生：借助冰裂纹、海棠纹空花窗与疏朗竹影，让隔墙山水若隐若现，激发游人移步探幽的好奇心
  - Ⅳ 隔景与障景｜先抑后扬 · 延展时间：入口处设太湖石屏或粉墙曲廊刻意遮挡，先以狭窄低矮空间收敛情绪，转过廊角忽见豁然开朗的平湖山色
  - 中心印：四法
- **Data class: scenario**: none（全部来自原文）
- **Motion suggestion**: 四象限按 Ⅰ→Ⅱ→Ⅲ→Ⅳ 顺序淡入，中心朱砂印最后落定；无跨页 Morph 绑定

#### Slide 06 - 移步换景：游园五重空间节奏序列

- **Audience move**: 把“移步换景”当作一句形容词 → 看清留园入口至中心水庭的五重节奏：收束 → 抑景 → 转折 → 开朗 → 回望，理解空间是如何被“编排”的
- **Relationships**: `order`（第一重尘嚣收束 → 第二重曲廊抑景 → 第三重明暗转折 → 第四重豁然开朗 → 第五重登高回望的线性序列）；`contrast`（收束/压缩 vs 开朗/高潮的张力曲线）；`link`（前四重蓄势最终在登高回望中化为“可步入的立体长卷”）
- **Composition**: 上部以一条宽窄变化的淡墨游线（开合即宽度）贯穿五重节点，节点以朱砂小圆点与“第N重”标注；下部五栏文字依次对应，栏间仅以发丝线分隔；第 02、04 栏上方嵌入留园曲廊与中心水面小实景，形成节奏锚点
- **Title**: 五步游留园：一条被精心编排的情绪曲线
- **Core message**: 以留园入口至中心水庭为例，移步换景是一条五重空间节奏序列：朴素粉墙大门收束尘嚣 → 狭长曲廊压缩尺度、蓄积张力 → 古木交柯小庭明暗转折、脚步放缓 → 穿出涵碧山房豁然开朗、水池叠石扑面而来 → 登高回望，整座园林化作一幅可步入的立体长卷
- **Content**:
  - 题眉：伍 / 移步换景
  - 副题：以留园入口至中心水庭为例
  - 第一重 · 尘嚣收束｜朴素粉墙大门：街巷喧闹骤停，素白粉墙与黑瓦门楼压低心理预期，完成由俗入雅的心理切换
  - 第二重 · 曲廊抑景｜狭长采光天井与曲折长廊：廊道仅容双人并行，两侧漏窗透出零星翠竹与光斑，空间尺度压缩到极致，蓄积视觉张力
  - 第三重 · 明暗转折｜古木交柯小庭：光影由暗转明再微暗，经一处方寸小院短暂停顿，令游人脚步自然放缓
  - 第四重 · 豁然开朗｜中心水面与假山主景：穿出涵碧山房，宽阔水池、倒影亭阁与叠石主峰扑面而来，完成极具戏剧性的“欲扬先抑”空间高潮
  - 第五重 · 登高回望｜山亭俯瞰与余韵留白：沿石径登亭回望来路，层层粉墙与屋脊掩映于绿荫之间，整座园林化作一幅可步入的立体长卷
- **Images**: `bamboo_wall.jpg`（第二重配图；图注：苏州古典园林曲廊与漏窗 — © Francesco Bandarin / Wikimedia Commons / CC BY-SA 3.0 IGO）；`liuyuan_pond.jpg`（第四重配图；图注：留园中心水面 — © Zhangzhugang / Wikimedia Commons / CC BY-SA 4.0）
- **Data class: scenario**: none（全部来自原文；游线宽窄为示意表达）
- **Motion suggestion**: 游线从左至右逐段描出，五个节点依次亮起；对应文字栏随后淡入；无跨页 Morph 绑定

#### Slide 07 - 郭熙三远法：从宋画到园林的构图转译

- **Audience move**: 把“三远法”当作山水画术语 → 通过对照表与镜位示意看清高远、深远、平远各自如何被转译为园林实体空间，并对应不同观者心境
- **Relationships**: `membership`（高远、深远、平远三法共同构成《林泉高致》的观照体系）；`contrast`（仰视/窥视/平视的视线方向差异及对应心境差异）；`link`（每一法由宋画定义转译为园林实体手法）
- **Composition**: 左侧 62% 原生三远法对照表（4 列 × 3 行，高远/深远/平远行首以楷体放大）；右侧 34% 上方为三远镜位手绘水墨示意图（高远仰视、深远窥视、平远平视的视线箭头与山形），下方为郭熙《早春图》立轴窄幅与出处
- **Title**: 郭熙“三远法”：把宋画的透视搬进园林
- **Core message**: 高远“自山下而仰山巅，其色清明”转译为紧贴山脚设低矮亭轩仰望太湖石主峰；深远“自山前而窥山后，其意重叠”转译为多重粉墙、复廊、叠山与拱桥层层递进、藏匿水尾；平远“自近山而望远山，其意冲融”转译为开阔水面为镜、对岸矮坡疏树配低平水榭
- **Content**:
  - 题眉：陆 / 三远法
  - 副题：《林泉高致》三远 × 江南园林构图转译
  - 高远｜自山下而仰山巅，其色清明｜紧贴山脚设低矮亭轩仰望太湖石主峰，利用近大远小拉高孤峰气势｜突兀崇高、仰止清旷
  - 深远｜自山前而窥山后，其意重叠｜多重粉墙、复廊、叠山与拱桥层层递进，藏匿水尾尽头不见边界｜幽深曲折、步移景异
  - 平远｜自近山而望远山，其意冲融｜以开阔水面为镜，对岸矮坡疏树配低平水榭，拉宽水平视线余韵｜冲淡悠远、心境澄明
  - 三远示意：高远·仰视 / 深远·窥视 / 平远·平视
- **Visualization**: `p07-three-distances` — `table/comparison_matrix`（3 行 × 4 列：宋画透视法、美学定义、园林实体空间转译手法、观者心境）
- **Native-ready**: `p07-three-distances=yes`
- **Images**: `east_spring.jpg`（右侧立轴；图注：北宋 郭熙《早春图》· 台北故宫博物院藏 · Public Domain）
- **Data class: scenario**: none（全部来自原文）
- **Motion suggestion**: 表格三行按高远→深远→平远依次淡入，右侧三远示意图的视线箭头随后描出；《早春图》保持静止

#### Slide 08 - 五墨留白：粉墙黛瓦的色彩构成

- **Audience move**: 把江南园林的颜色当作“白墙黑瓦”的笼统印象 → 看清 42 / 28 / 20 / 10 的四色比例与各自承担的材质角色，理解“一点朱砂破沉寂”的克制用色
- **Relationships**: `membership`（粉墙留白 42%、水木青绿 28%、黛瓦墨石 20%、点睛雅色 10% 合计构成“五墨留白”色谱）；`link`（各色对应材质：白墙、池水竹木、小青瓦与太湖石、题额红枫红鲤）；`contrast`（大面积素白 vs 极克制点睛雅色）
- **Composition**: 左侧原生环图（中心“100% / 五墨留白”）；右侧四条横向材质色谱带按比例由宽到窄排列，条内为色名+占比+材质关键词，条外为一句说明；底部一条宽窄比例带示意四色长度，留白为主
- **Title**: 五墨留白：粉墙黛瓦的色彩只用四味
- **Core message**: 经典江南粉墙黛瓦色谱由四色构成：粉墙留白 42%（素白，承接竹影、蕉影与四季晨昏光线的天然画纸）、水木青绿 28%（石绿/竹青，池水倒映松竹夏荷、随风微皱）、黛瓦墨石 20%（松烟灰/深墨，小青瓦屋脊、栗壳色木构与皴皱太湖石压住视觉重心）、点睛雅色 10%（朱砂/泥金/秋枫，一方篆刻题额、一株红枫或几尾红鲤，“一点朱砂破沉寂”）
- **Content**:
  - 题眉：柒 / 五墨留白
  - 粉墙留白｜素白｜42%：白墙不仅是围合，更是承接竹影、蕉影与四季晨昏光线的天然画纸
  - 水木青绿｜石绿 / 竹青｜28%：池水倒映苍松翠竹与夏荷，随风微皱赋予静态建筑以呼吸感
  - 黛瓦墨石｜松烟灰 / 深墨｜20%：小青瓦屋脊、栗壳色木构与皴皱太湖石，压住整幅画面的视觉重心
  - 点睛雅色｜朱砂 / 泥金 / 秋枫｜10%：极克制的一方篆刻题额、秋日一株红枫或几尾红鲤，起到“一点朱砂破沉寂”的画龙点睛之效
  - 色谱总览：42% 粉墙留白 · 28% 水木青绿 · 20% 黛瓦墨石 · 10% 点睛雅色
- **Visualization**: `p08-five-inks` — `chart/donut_chart`（四段：粉墙留白 42、水木青绿 28、黛瓦墨石 20、点睛雅色 10；中心“100% / 五墨留白”）
- **Native-ready**: `p08-five-inks=yes`
- **Data class: scenario**: none（比例、材质与描述均来自原文）
- **Motion suggestion**: 环图与四条色谱带按粉墙→青绿→墨石→点睛顺序依次淡入；点睛雅色条最后以一次轻微强调收束

### Part 3: 回望 · 咫尺千里

#### Slide 09 - 古今共鸣：古典园林与当代极简的对话

- **Audience move**: 把古典园林当作“过去的遗产” → 看到传统江南园林与当代东方极简建筑（贝聿铭苏州博物馆）共享的语汇，理解“极致简”是同一空间哲学在今天的落笔
- **Relationships**: `contrast`（传统江南园林的自然不对称布局 vs 苏州博物馆的几何切片转译）；`link`（三组语汇一一转译：粉墙黛瓦 → 几何切片；米芾山水 → 片石假山墙前立轴；漏窗光影 → 钢木格栅）；`membership`（共属“以有限画框指向画框之外”的东方空间精神）
- **Composition**: 左右对页双图：左栏留园中心水面 + 传统江南园林四条特质；右栏苏州博物馆主庭院 + 当代极简三条转译；两栏之间以发丝线与“共鸣”小印分隔；底部一行“转译对照”三组词对收口
- **Title**: 从园林到苏博：东方极简的两次落笔
- **Core message**: 传统江南园林以自然不对称布局、借天光水影作画、强调“游观时间轴”而非单点打卡、重留白与材料岁月的包浆；当代东方极简建筑（如贝聿铭苏州博物馆）以几何切片转译粉墙黛瓦、用片石假山化米芾山水为墙前立轴、借钢木格栅重构漏窗光影——同一空间精神，两种时代笔墨
- **Content**:
  - 题眉：捌 / 古今共鸣
  - 左栏｜传统江南园林：自然不对称布局；借天光水影作画；空间强调“游观时间轴”而非单点打卡；重留白与材料岁月的包浆
  - 右栏｜当代东方极简 · 贝聿铭苏州博物馆：以几何切片转译粉墙黛瓦；用片石假山化米芾山水为墙前立轴；借钢木格栅重构漏窗光影
  - 转译对照：粉墙黛瓦 → 几何切片｜米芾山水 → 片石假山立轴｜漏窗光影 → 钢木格栅
  - 收束句：同样以有限画框，指向画框之外的辽阔。
- **Images**: `liuyuan_pond.jpg`（左栏；图注：留园中心水面 — © Zhangzhugang / Wikimedia Commons / CC BY-SA 4.0）；`suzhou_museum.jpg`（右栏；图注：苏州博物馆片石假山 — © lienyuan lee / Wikimedia Commons / CC BY 3.0）
- **Data class: scenario**: none（全部来自原文）
- **Motion suggestion**: 左栏实景与特质先淡入，右栏随后对称出现；底部“转译对照”三组词对最后依次上移

#### Slide 10 - 三条「咫尺千里」法则

- **Audience move**: 被古园与苏博打动 → 带走三条可直接用于空间与视觉设计的方法论：留白、节奏、借势
- **Relationships**: `membership`（留白、节奏、借势三条法则共同构成“咫尺千里”的当代转译）；`link`（每条法则对应前文的粉墙竹影、先抑后扬、借势成景）
- **Composition**: 三条横向法则带自上而下铺开：左侧超大“留白 / 节奏 / 借势”两字楷体词牌与序号（壹/贰/叁），右侧法则主句与两行阐释；行间仅以发丝线分隔，大面积留白，不用卡片盒；右下角一枚朱砂小印“千里”
- **Title**: 留给当代设计师的三条“咫尺千里”法则
- **Core message**: ① 留白不是空无，而是让光影与想象入驻的舞台；② 用节奏代替堆砌（先抑后扬）；③ 以小见大，借势成景
- **Content**:
  - 题眉：玖 / 设计法则
  - 壹｜留白不是空无，而是让光影与想象入驻的舞台：粉墙之所以美，在于上面摇曳的那一剪竹影；版面之所以高级，在于敢留出 40% 以上的呼吸感。
  - 贰｜用节奏代替堆砌（先抑后扬）：不要在第一秒把所有信息摊平，学会用尺度对比、明暗切换与焦点收放制造“转角见山”的惊喜。
  - 叁｜以小见大，借势成景：好设计不是炫耀占有面积，而是在有限画框里，用最克制的笔墨指向画框之外的辽阔意境。
- **Data class: scenario**: none（三条法则原文照录）
- **Motion suggestion**: 三条法则按 壹→贰→叁 依次上移淡入，右下角“千里”小印最后落定；无跨页 Morph 绑定

#### Slide 11 - 慢读手册：带着三个问题去游园

- **Audience move**: 已经从分享中获得完整框架 → 在一页安静的慢读页里，把方法化成三个可以带去园林现场的自问，完成从“知道”到“会用眼睛”
- **Relationships**: `order`（入园前 → 行至转角 → 登高回望的三段游园时刻）；`link`（三问分别对应借景/隔景、移步换景、五墨留白/三远法）
- **Composition**: 左侧 45% 月洞门实景小方幅，圆洞如框，门内景致若隐若现；右侧 52% 三条慢读提问纵列，序号以朱砂小字“一问 / 二问 / 三问”标注，每条一句主问 + 一行提示；底部一条“慢读小笺”收束
- **Title**: 慢读手册：带着三个问题去游园
- **Core message**: 把“咫尺千里”带出会场：入园前看边界——这堵粉墙挡下了什么，又借来了什么；行至转角看开合——光线、尺度与视线在哪里收紧，又在哪里放开；登高回望看留白——画面里空着的那 40%，安放了什么
- **Content**:
  - 题眉：拾 / 慢读手册
  - 一问 · 入园前｜看边界：这堵粉墙把什么挡住了，又把什么借了进来？（对应：借景 / 隔景与障景）
  - 二问 · 行至转角｜看开合：光线、尺度与视线，在哪里收紧，又在哪里放开？（对应：移步换景 / 先抑后扬）
  - 三问 · 登高回望｜看留白：画面上真正空着的那 40%，安放了竹影、天光，还是想象？（对应：五墨留白 / 三远法）
  - 慢读小笺：园林不是用来“看完”的，而是用来“慢慢看”的——下一座园子，试着在一扇漏窗前停留一分钟。
- **Images**: `moon_gate.jpg`（左侧主视觉；图注：苏州园林博物馆月洞门 — © Pvt pauline / Wikimedia Commons / CC BY-SA 3.0）
- **Data class: scenario**: none（三问与对应关系由原文四法、五重序列、五墨比例直接转译；40% 取原文“40% 以上呼吸感”）
- **Motion suggestion**: 三问依次淡入，左侧实景静止；底部慢读小笺最后出现

#### Slide 12 - 收官：咫尺之内，再造乾坤

- **Audience move**: 带着完整知识与审美余韵离场 → 以深墨卷尾收束情绪，并用“一页速记”在会后快速回忆全案
- **Relationships**: `membership`（一页速记六组关键结构——四园、四法、五重、三远、五墨、三则——归于“咫尺千里”同一命题）；`link`（“画理入园、移步换景、虚实留白”回应封面三词）
- **Composition**: 深墨底（松烟墨）收官：上方超大宣纸色楷体“咫尺之内，再造乾坤”与朱砂小印“千里”；下方“一页速记”六栏细字（四园 / 四法 / 五重 / 三远 / 五墨 / 三则）；底部图片来源与页脚反白，形成与封面呼应的卷尾
- **Title**: 咫尺之内，再造乾坤
- **Core message**: 咫尺千里，不是尺度的魔术，而是画理、节奏与留白的克制——一亩方塘，足以装下万里江山
- **Content**:
  - 题眉：拾壹 / 收官 · 一页速记
  - 主标题：咫尺之内，再造乾坤
  - 收束句：一亩方塘，足以装下万里江山。
  - 一页速记：四园｜沧浪亭 1.08 · 网师园 0.54 · 拙政园 5.20 · 留园 2.33（公顷；水面占比 18/31/58/22%）　四法｜借景 · 框景 · 漏景 · 隔景与障景　五重｜尘嚣收束 → 曲廊抑景 → 明暗转折 → 豁然开朗 → 登高回望　三远｜高远 · 深远 · 平远　五墨｜粉墙留白 42% · 水木青绿 28% · 黛瓦墨石 20% · 点睛雅色 10%　三则｜留白 · 节奏 · 借势
  - 页脚：咫尺千里 · 宋代江南园林与山水画的空间哲学｜专题分享 · 慢读手册 · 2026
  - 图片来源：Wikimedia Commons（园林实景与郭熙《早春图》，均按实际公版/开放许可署名）
- **Closing impact**: 宣纸色超大“咫尺之内，再造乾坤” + 朱砂“千里”印 + 一页速记六栏 + 反白页脚，既是情绪落点也是会后一页速查；不用空洞“谢谢聆听”作结
- **Fact IDs**: none（封闭简报材料）
- **Motion suggestion**: 主标题与收束句先淡入，一页速记六栏依次上移，朱砂“千里”印最后落定；无跨页 Morph 绑定

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: `notes/01_cover.md` … `notes/12_closing.md`（与 `svg_output/` 逐页文件名一一对应；总稿 `notes/total.md` 在 Step 7.1 拆分）
- **Content**: 由最终定稿 SVG 与 §IX 生成；每页含开场/转场、逐块讲解、关键数据口径与停留提示；约 20–24 分钟，风格为策展人/设计师主导的 conversational-explanatory，现场有对象感、会后可独立慢读；引文、数据与案例仅引用原文与公版/开放许可来源，不添加外部事实
- **Total duration**: 约 16–20 分钟（12 页，慢读节奏平均 80–100 秒/页，P03/P04/P05/P06/P07 可到 100–120 秒）
- **Notes style**: conversational-explanatory（有转场的讲解式，不逐字念屏）
- **Presentation purpose**: 东方空间美学专题分享并作为慢读视觉手册，让观众理解“咫尺千里”的空间哲学，并带走三条可迁移的设计法则与一页速记
