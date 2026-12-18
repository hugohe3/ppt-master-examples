<!-- ppt-master-schema: design-spec/v1 -->
# ds5_01_dunhuang_art_ppt169_20261217 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ds5_01_dunhuang_art_ppt169_20261217 |
| Canvas Format | PPT 16:9 (1280×720) — `ppt169` |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | 博物馆策展人、艺术设计从业者与文化美学爱好者；对敦煌有基础认知，关注视觉语言、保护科学与可迁移的东方设计方法 |
| Communication Intent | 先以审美冲击回答“莫高窟为何是东亚壁画巅峰”，再依次解释矿物色谱、变色机制、病害诊断、修复工艺、实体/数字双轨与十年数据，最终提炼为三条东方美学启示与可执行的设计转译规则 |
| Desired Audience Outcome | 观众能复述敦煌之美的三种秩序（克制色谱、流动叙事、敬畏材质与时间），说出变色、修复与双轨保护的关键事实，并带走一页可查的数据与设计自检清单 |
| Core Message / Ask / Action | 敦煌莫高窟的千年之美，是矿物色谱、流动构图与克制修复共同守住的秩序；理解它的色彩与时间，才能让文明继续呼吸 |
| Delivery Context | 文化美学专题分享现场（主讲人引导，约 18–22 分钟，16:9 大屏），会后作为深度查阅手册供策展与设计团队反复检索 |
| Artifact Afterlife | 会后深度查阅手册、策展与设计工作坊参考资料、文化分享归档 |
| Reading Mode | balanced |
| Content Strategy | balanced — 封闭材料（`brief_ds5_01_dunhuang_art.md`）全部事实、数值、朝代、机制与关系原样保留；仅做叙事重组、层级提炼与由原文三条启示直接转译的设计规则，不引入任何外部数据或史实 |
| Design Style | “纸上莫高 · 矿物色谱”：mode `custom`（narrative + instructional）+ visual_style `custom`（editorial + ink-wash）；暖纸底、墨青重色、朱砂/石青/石绿/土金四色矿物系统、真实壁画摄影与杂志编辑网格 |
| AI Image Acquisition Path | not applicable（image_usage: web；全部图像来自 Wikimedia Commons 公开领域或 CC BY-SA 馆藏/现场照片，不使用 AI 生成图像） |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — 用户明确要求完整演讲稿，确认环节已全权委托 |
| Custom Animations | enabled — 用户明确要求克制的页面过渡与原生元素动画，确认环节已全权委托 |
| Narration Audio | disabled — 默认关闭，用户未要求旁白音频 |
| Created Date | 2026-12-17 |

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
- **Mode Behavior**: 以叙事弧线牵引——先用“千年画廊”建立审美势能，再以“变色谜案”制造认知转折，随后用病害、修复、双轨保护与十年数据给出解释和出路；中后段切换为教学式拆解（五步闭环、三条启示、三组转译规则），每页收束为一个可带走的知识单元。
- **Visual style**: `custom`
- **Visual Style References**: `editorial`, `ink-wash`
- **Visual Style Behavior**: 以杂志编辑设计为骨——十二栏网格、发丝线、题眉、超大衬线标题、拉引句与非对称分栏；以新中式水墨的物质克制为气——暖纸底、墨青重色、大留白、细笔触弧线与单点朱砂印章；真实壁画照片作为“墨与色”的视觉证据嵌入版式，不重复卡片网格，不用投影堆叠；数据与图表保持现代编辑精度。
- **Delegated direction comparison**: Direction A “纸上莫高 · 矿物色谱”（`narrative+instructional` × `editorial+ink-wash`，selected）——兼顾现场审美张力与会后查阅密度，四矿物色贯穿全案，真实壁画与原生数据并重；Direction B “石青数据卷”（`pyramid` × `data-journalism`）——冷调石青数据看板，分析感强但情感势能与文化温度偏弱；Direction C “暗窟金光图录”（`showcase` × `photo-editorial`）——深色洞窟与满幅壁画更震撼，但长文与表格的会后检索体验较差。选定 A。
- **Theme**: 纸上莫高 —— 暖纸为底、墨青为骨、矿物四色为序；封面、变色谜案与收官用深墨青形成章节呼吸，内页以暖纸、细发丝线与真实壁画细节构成可反复翻阅的策展手册
- **Tone**: 克制、庄重、有编辑判断；美而不媚，古而不旧

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F3EDE2 | 暖纸主底 |
| Secondary background | #E7DDCB | 次级纸面、表头/带底、分区 |
| Primary | #1C3035 | 墨青主色：标题、深色面板、主结构线 |
| Accent | #A8432B | 朱砂强调：关键数字、印章、主强调与风险 |
| Secondary accent | #2F6078 | 石青：次强调、数据序列、理性信息 |
| Body text | #25302F | 正文与核心说明 |
| Secondary text | #60625B | 副文、注释、来源与图表轴文 |
| Divider | #CFC2AE | 发丝线、表格边界、分隔 |
| Dark background | #132327 | 封面、变色页、收官深色底 |
| Dark panel | #1D3338 | 深底上的次级面板/卡片 |
| Light surface | #F9F5EC | 纸面上的浅色表面 |
| On dark | #F3EDE2 | 深底主文字 |
| On dark muted | #A9B4AE | 深底次级文字 |
| Accent soft | #D68B6F | 深底上的朱砂柔化文字/图元 |
| Gold | #B98E4A | 土金/金箔：大号数字、图元、深底小标题 |
| Gold ink | #7E5C24 | 浅底上的暗金文字，保证小字号对比度 |
| Malachite | #447A67 | 石绿：图表第四类之外的自然/材质语义与第三强调 |
| Red ochre | #A8432B | 红赭：矿物色谱红赭系与图表主色（同 Accent） |
| Lead black | #2B2522 | 铅系变色终点、深色机制节点 |
| Tint red | #EAD8CF | 红赭浅底 |
| Tint blue | #DCE5E6 | 石青浅底 |
| Tint green | #DEE6DD | 石绿浅底 |
| Tint gold | #EFE3CC | 土金浅底 |
| Status high | #B45F37 | 高紧迫度状态 |
| Status mid | #B98E4A | 中紧迫度状态 |
| Status low | #6D7B73 | 中低紧迫度状态 |
| Muted | #8A8C82 | 弱化注记与次要刻度 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 宋体社论式衬线，碑帖气、庄重清晰 | SimSun | Georgia | serif |
| Body | 中性人文无衬线，长文与表格清晰 | Microsoft YaHei | Arial | sans-serif |
| Hero numeral | 超大衬线数字，作为页面第一视觉锚点 | SimSun | Georgia | serif |
| Section numeral | 编辑式大号数字与章节序号 | SimSun | Georgia | serif |
| Pull quote | 标题字族的拉引句，放大编辑语气 | SimSun | Georgia | serif |

- **Typography upgrade (Reference)**: 若目标设备统一安装思源宋体/思源黑体，可分别升级为 Noto Serif CJK SC / Noto Sans CJK SC；蓝图导出仍使用下表 PPT 安全字体
- **Title stack**: `Georgia, SimSun`
- **Body stack**: `Arial, Microsoft YaHei`
- **Hero numeral stack**: `Georgia, SimSun`
- **Section numeral stack**: `Georgia, SimSun`
- **Pull quote stack**: `Georgia, SimSun`

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| cover_title | 92 |
| hero_stat | 88 |
| section_num | 64 |
| pull_quote | 30 |
| title | 40 |
| subtitle | 24 |
| body | 22 |
| body_compact | 19 |
| annotation | 16 |
| label | 14 |
| footnote | 11 |
| page_number | 12 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 每页先以左上题眉（朱砂小方印 + 编号/栏目）定位，再落到 40px 衬线标题；主体由一个主证据模块与一个辅助模块构成，页末以细发丝线、结论句或矿物四色谱带收束
- **Composition tendency**: 十二栏编辑网格、非对称分栏、跨栏大数字、拉引句与真实壁画图像；避免重复卡片盒；深墨青仅用于封面、变色谜案与收官形成节奏，其余页面以暖纸留白承载密度
- **Cross-page continuity**: 左上题眉与朱砂小方印、右上章节索引、底部发丝线 + “敦煌莫高窟 · 色彩、构图与千年修复密码” + 页码；页脚细四色矿物谱带（红赭/石青/石绿/土金）贯穿全案；封面、P05、P12 深色页以反白延续同一系统
- **Spacing posture**: 数据与参考页紧凑但不拥挤，P05 变色谜案与 P10 美学启示留白更大；正文行距 1.5，标题行距 1.15–1.2
- **Spacing anchors**: 页边距 64 px；顶 40 px；底 36 px；块间距 24 px；栏间距 24 px；圆角 4 px（仅功能需要时）；正文行距 33 px（22 × 1.5）；标题行距 46 px
- **Infographic motifs**: P03 六朝编辑年表（两行时间带 + 三处壁画锚点）、P04 环图 + 四条矿物色谱带、P05 因果链式变色机制图、P06 原生病害普查表 + 62% 拉引、P07 五节点闭环工艺图、P08 实体/数字对页比较、P09 双轴原生趋势图 + 数据年表、P10 三联美学图版、P11 三行规则 + 自检清单；相邻页不重复同一轮廓

## VI. Icon Usage Specification

- **Primary bundled library**: `tabler-outline`
- **Stroke Width**: `1.5`
- **Brand-logo library**: none

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/building-monument | 莫高窟、遗产与洞窟建筑 |
| tabler-outline/mountain | 崖体、地仗、地理环境 |
| tabler-outline/palette | 矿物色谱、配色秩序 |
| tabler-outline/droplet | 水墨/矿物色、湿度与盐分 |
| tabler-outline/flask-2 | 颜料化学、氧化机制 |
| tabler-outline/microscope | 科学检测、修复研究 |
| tabler-outline/scan-eye | 多光谱无损体检 |
| tabler-outline/temperature | 微环境温湿度监测 |
| tabler-outline/sun | 光照作用 |
| tabler-outline/wind | 空气与微环境作用 |
| tabler-outline/vaccine | 精准灌浆与注射加固 |
| tabler-outline/bandage | 起甲回贴与修复 |
| tabler-outline/brush | 审慎除尘与克制补色 |
| tabler-outline/database | 数字归档与数据库 |
| tabler-outline/clock | 长期监测与时间感 |
| tabler-outline/cloud | 数字敦煌与在线开放 |
| tabler-outline/camera | 300 DPI 高精采集 |
| tabler-outline/users | 游客承载与公共触达 |
| tabler-outline/chart-line | 数据趋势与双轴图表 |
| tabler-outline/trending-up | 触达增长与 19 倍洞察 |
| tabler-outline/alert-triangle | 病害风险与紧迫度 |
| tabler-outline/shield-check | 最小干预、可逆与保护底线 |
| tabler-outline/route | 流动的空间叙事与阅读路径 |
| tabler-outline/feather | 飞天、线条与飘逸动势 |
| tabler-outline/leaf | 材质、时间与自然 |
| tabler-outline/layers-subtract | 空间分层与构图切分 |
| tabler-outline/compass | 设计转译罗盘与方向 |
| tabler-outline/checklist | 会后自检清单 |
| tabler-outline/book-2 | 会后查阅手册与档案 |
| tabler-outline/refresh | 五步闭环反馈与持续监测 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P04 | chart | chart/donut_chart | 天然矿物颜料四大色谱占比：红赭 28%、蓝青 26%、绿翠 24%、白金 22%，合计 100% |
| P06 | table | table/record_table | 五类壁画病害实测普查：占比、主要成因、典型高发朝代洞窟、修复紧迫度 |
| P09 | chart | chart/dual_axis_line_chart | 2016–2026E 双轴趋势：数字展馆与线上观览（柱，主轴，万人；180→3400）对比年度实窟预约限流（线，次轴，万人；142→220） |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cave428_apsaras.jpg | 1585×838 | 1.89:1 | P01 封面右侧主视觉 + P05 变色谜案语境图 | Photo | #P1-02 side image half-bleed + #M2-01 directional scrim | adaptive | web | Sourced | 莫高窟第428窟北周壁画：中央佛陀与胁侍菩萨、上方飞天；深蓝黑色肌肤与土红底色、石青飘带形成强烈矿物对比；Wikimedia Commons 公开领域；封面竖向裁切保留中央佛陀与上方飞天，P05 横向展示深色肌肤与飞天语境 | none | hero_page |
| cave217_lotus.jpg | 1341×832 | 1.61:1 | P02 千年画廊右侧图像锚点 | Photo | #P1-02 side image + #M3-01 restrained frame | adaptive | web | Sourced | 莫高窟第217窟南壁《法华经变》盛唐壁画：中央对称佛说法会与两侧青绿山水、建筑回廊；Wikimedia Commons 公开领域；呈现以宫殿建筑为骨的盛唐经变构图 | none | local |
| cave257_deer.jpg | 1609×1417 | 1.14:1 | P03 北魏年表锚点 + P10 材质时间配图 | Photo | #P1-12 framed figure + #M3-01 restrained frame | adaptive | web | Sourced | 莫高窟第257窟北魏《九色鹿本生》局部：土红底、石绿山峦、九色鹿与骑马人物；Wikimedia Commons 照片 © Ismoon，CC BY-SA 4.0，需署名；裁切保留鹿与马背人物 | none | local |
| cave220_officials.jpg | 1477×995 | 1.48:1 | P03 盛唐年表锚点 | Photo | #P1-12 framed figure + #M3-01 restrained frame | adaptive | web | Sourced | 莫高窟第220窟东壁门北初唐/盛唐君臣帝王图：朱红、石青、石绿与黑褐矿物色层次；Wikimedia Commons 公开领域；裁切保留中央帝王与左右群臣 | none | local |
| cave156_battle.jpg | 2048×1396 | 1.47:1 | P03 晚唐年表锚点 + P10 流动叙事配图 | Photo | #P1-12 framed figure + #M3-01 restrained frame | adaptive | web | Sourced | 莫高窟第156窟晚唐《张议潮统军出行图》局部：青蓝底、朱红马队与连续行军叙事；Wikimedia Commons 公开领域；裁切保留横向马队与旗仗 | none | local |
| cave220_ceiling.jpg | 3910×2930 | 1.33:1 | P04 矿物色谱右侧图像条 + P10 色彩秩序配图 | Photo | #P1-02 narrow side image strip + #M3-01 restrained frame | adaptive | web | Sourced | 莫高窟第220窟壁画藻井纹样与千佛行列（临摹展示局部）：石青、石绿、朱红与土黄的秩序化重复；Wikimedia Commons 照片 © Hiroooooo，CC BY-SA 3.0，需署名；竖向条裁切保留藻井边饰与千佛行列 | none | local |
| cave96_exterior.jpg | 7046×4697 | 1.50:1 | P08 实体洞窟原址保护左栏图像 | Photo | #P1-02 side image half-bleed + #M2-01 directional scrim | adaptive | web | Sourced | 莫高窟第16–17窟（藏经洞）外立面与参观人群：土黄崖体、木构窟檐与现场游客；Wikimedia Commons 照片 © N509FZ，CC BY-SA 4.0，需署名；裁切保留窟檐、崖体与人群关系 | none | local |

## IX. Content Outline

### Part 1: 看见敦煌

#### Slide 01 - 封面：敦煌色谱

- **Audience move**: 从“一场文化分享” → 立刻被“千年矿物色在洞窟中相遇”的视觉与尺度击中，进入审美专注
- **Relationships**: `membership`（492 窟、45,000 ㎡、1,000+ 年共同构成“敦煌色谱”主题）；`order`（公元 366 年乐僔开窟 → 元代，跨越千余年）
- **Composition**: 深墨青全幅左侧压出巨幅衬线主标题与朱砂“敦”印，右侧竖向满幅切入第428窟北周壁画；底部以三组尺度数字与四色矿物谱带收口，不使用通用卡片网格
- **Title**: 敦煌色谱
- **Core message**: 莫高窟壁画的色彩、构图与千年修复密码——一份兼供现场分享与会后查阅的文化美学专题
- **Content**:
  - 题眉：文化美学专题 · 2026 / 会后深度查阅手册
  - 主标题：敦煌色谱
  - 副标题：莫高窟壁画的色彩、构图与千年修复密码
  - 英文眉题：DUNHUANG · COLOR, COMPOSITION & THE CODE OF RESTORATION
  - 引句：从公元 366 年乐僔开凿第一窟，到元代跨越千余年，矿物色与时间在 492 个洞窟里相遇。
  - 底部数字：492 个现存壁画与彩塑洞窟；45,000 ㎡ 壁画总面积；1,000+ 年 营建跨度（366–1368）
  - 朱砂印章：敦
- **Images**: `cave428_apsaras.jpg`（右侧满高主视觉；图注：莫高窟第428窟 北周壁画（局部）· Wikimedia Commons / Public Domain）
- **Cover impact**: 巨型“敦煌色谱”宋体标题 + 朱砂方印 + 第428窟深蓝黑肌肤与石青飘带的真实壁画切面 + 底部 492 / 45,000 / 1,000+ 尺度带，形成展览海报级第一眼
- **Fact IDs**: none（封闭简报材料）
- **Motion suggestion**: 封面标题与三组数字依次淡入上移；右侧壁画做极缓慢 Ken Burns 式强调（不动画则保持静止），不使用花哨旋转

#### Slide 02 - 千年画廊：为什么莫高窟是东亚壁画艺术的巅峰？

- **Audience move**: 知道莫高窟“很大” → 理解它为何是东亚壁画巅峰：规模、连续性与三重档案价值
- **Relationships**: `membership`（492 窟承载 45,000 ㎡ 壁画，跨越 366–1368 千余年）；`parent`（三重价值支撑“巅峰”判断：佛教美术本土化、中古矿物色谱、建筑与市井图景）
- **Composition**: 左侧以超大“45,000 ㎡”与 22.5 km 展陈换算形成数据锚点，下方三条编号价值纵列；右侧竖幅《法华经变》盛唐壁画与底部拉引句形成编辑对页
- **Title**: 一座沙漠里的千年画廊，为何成为东亚壁画巅峰？
- **Core message**: 492 个洞窟、45,000 ㎡ 壁画与千余年连续营建，使莫高窟成为佛教美术本土化、矿物色谱、建筑与市井生活的立体档案
- **Content**:
  - 题眉：01 / 千年画廊
  - 起点：公元 366 年，乐僔开凿第一窟；此后延续至元代，跨越千余年
  - 规模：现存有壁画与彩塑的洞窟 492 个；壁画总面积约 45,000 ㎡
  - 换算：若按 2 米高展陈，可绵延 22.5 公里
  - 价值 01｜佛教美术的本土化演进：从西域凹凸法到中原秀骨清像、再到盛唐经变，风格在敦煌持续融合
  - 价值 02｜中古时期最完整的矿物颜料色谱：蓝青、绿翠、红赭、白金四大体系在洞窟中保存至今
  - 价值 03｜建筑制式与市井生活图景：宫殿回廊、山水树石、出行仪仗与供养人像共同构成可走进去的视觉百科
  - 拉引：它不只是壁画，更是一部可以走进去的中古视觉百科。
- **Images**: `cave217_lotus.jpg`（右侧图像锚点；图注：莫高窟第217窟 南壁《法华经变》盛唐 · Wikimedia Commons / Public Domain）
- **Data class: scenario**: none（全部来自原文；“22.5 公里”为原文换算）
- **Motion suggestion**: “45,000 ㎡”数字与三条价值依次淡入；无跨页 Morph 绑定

#### Slide 03 - 六个朝代：色彩与构图的千年演变

- **Audience move**: 把“敦煌风格”当成单一印象 → 看见六个阶段在底色、线条、空间与题材上的连续变化
- **Relationships**: `order`（北凉与北魏 → 西魏与北周 → 隋 → 盛唐 → 中晚唐与五代 → 西夏与元，按时间递进）；`contrast`（早期土红底/西域凹凸法与盛唐金碧青绿、后期青绿淡雅之间的色彩与气质迁移）
- **Composition**: 两行三段式编辑年表，中间以细墨线贯穿时间顺序；三幅真实壁画锚点（九色鹿、220 窟君臣、156 窟出行）分别落在北魏、盛唐、晚唐阶段；每期以“底色/笔法/题材/构图”关键词展开，不用等宽卡片
- **Title**: 从土红到青绿：六个朝代，六次观看世界方式的更替
- **Core message**: 敦煌风格不是线性进步，而是底色、线条、空间与题材在六个阶段持续交融的结果
- **Content**:
  - 题眉：02 / 色彩与构图演变
  - 01 北凉与北魏（366–534）：土红底色；西域凹凸法、晕染立体感强；题材以本生故事为主（九色鹿、萨埵太子舍身饲虎）；横卷连环画式构图
  - 02 西魏与北周（535–581）：白粉底色登场；人物走向中原“秀骨清像”；飞天线条飘逸灵动；山水树石成为分隔叙事的自然边界
  - 03 隋代（581–618）：过渡与融合高峰；石青、石绿大面积铺陈；藻井图案几何化繁复华丽；单窟壁画尺度陡增
  - 04 盛唐（705–781）：黄金巅峰；净土经变画以宏大对称宫殿建筑为骨、绚丽舞乐为魂；金箔、青金石与朱砂交相辉映，设色明丽富贵
  - 05 中晚唐与五代（781–960）：张议潮归义军时期出现大规模现实题材《出行图》与巨幅供养人像；程式化增强，但历史纪实价值极高
  - 06 西夏与元代（1036–1368）：密宗曼荼罗与淡雅青绿山水风并行；线条趋向工细沉静，为千年营建画上句号
  - 拉引：底色变，线条变，空间变——但矿物色始终是敦煌的骨架。
- **Images**: `cave257_deer.jpg`（北魏锚点；图注：第257窟《九色鹿本生》北魏 · Ismoon / CC BY-SA 4.0）；`cave220_officials.jpg`（盛唐锚点；图注：第220窟 君臣帝王图 · Public Domain）；`cave156_battle.jpg`（晚唐锚点；图注：第156窟《出行图》晚唐 · Public Domain）
- **Data class: scenario**: none（全部来自原文）
- **Motion suggestion**: 时间节点沿年表从左到右依次出现；三幅壁画锚点淡入；不改变版面位置

#### Slide 04 - 矿物色谱：千年不褪的四种大地颜色

- **Audience move**: 把“敦煌色”当成风格配色 → 理解它是四种天然矿物体系构成的物质色谱：红赭 28% / 蓝青 26% / 绿翠 24% / 白金 22%
- **Relationships**: `membership`（四类矿物颜料合计 100%，构成敦煌色谱）；`parent`（各色谱下的具体矿物：朱砂、土红、铅丹；青金石、蓝铜矿石青；孔雀石、氯铜矿；高岭土、蛤粉、金箔与墨线）；`contrast`（天然矿物颜料 vs 易褪色的植物染料）
- **Composition**: 左侧 4 段式原生环图与中心“100% 矿物色谱”形成数据锚点；中部四条横向色谱带按占比排列，标注矿物与用途；最右侧窄幅第220窟藻井临摹图条提供真实物质证据
- **Title**: 千年不褪的底色，来自大地的四种矿物
- **Core message**: 敦煌壁画历经千年仍艳丽夺目，核心在于天然矿物颜料：红赭 28%、蓝青 26%、绿翠 24%、白金 22%，而非易褪色的植物染料
- **Content**:
  - 题眉：03 / 矿物色谱
  - 总述：历经千年仍艳丽夺目，核心在于天然矿物颜料而非易褪色的植物染料
  - 红赭系 28%：朱砂（硫化汞）、土红（氧化铁）与铅丹（四氧化三铅）
  - 蓝青系 26%：阿富汗青金石（最昂贵、永不褪色）与本土蓝铜矿石青
  - 绿翠系 24%：孔雀石（石绿）与氯铜矿——构成盛唐经变画的青绿主调
  - 白金系 22%：高岭土、蛤粉、贴金金箔与墨线
  - 色彩秩序：盛唐壁画虽浓烈，却始终以土红、石青、石绿三色构成稳固骨架，小面积贴金提亮而不杂乱
- **Visualization**: `p04-pigment-share` — `chart/donut_chart`（四段：红赭 28、蓝青 26、绿翠 24、白金 22；中心“100% / 天然矿物色谱”）
- **Native-ready**: `p04-pigment-share=yes`
- **Images**: `cave220_ceiling.jpg`（右侧窄幅图像条；图注：第220窟壁画藻井纹样与千佛（临摹展示局部）· Hiroooooo / CC BY-SA 3.0）
- **Data class: scenario**: none（比例与矿物均来自原文）
- **Motion suggestion**: 环图与四条色谱带按红赭→蓝青→绿翠→白金顺序淡入；P04→P05 的“红赭/铅丹”起点可作为克制的 Morph 配对锚点（若启用 Morph，红赭横带对应 P05 铅丹起点）

#### Slide 05 - 变色谜案：为什么壁画里的飞天脸变黑了？

- **Audience move**: 以为壁画变色只是“脏了/旧了” → 理解铅丹/铅白在湿度、光照与硫化物作用下的化学逆转，并重新看待“黑面飞天”的沧桑美学
- **Relationships**: `order`（铅丹/铅白肌肤 → 湿度波动、光照、微量硫化物 → 氧化转化为二氧化铅 → 红润转黑褐）；`link`（三类环境因素共同作用于铅系颜料）；`contrast`（原本红润肤色 vs 今日棕黑肌肤）
- **Composition**: 深墨青全幅形成全案色彩转折；左侧第428窟壁画横切展示深色肌肤与飞天；右侧以“铅丹红点 → 三条环境作用带 → 棕黑终点”构成横向因果机制链，底部以拉引重新定义“黑面飞天”的美学价值
- **Title**: 飞天为何变黑？一场跨越千年的化学逆转
- **Core message**: 并非岁月弄脏了壁画：廉价鲜艳的铅丹与铅白受洞窟湿度波动、光照与空气中微量硫化物作用，氧化转化为棕黑色二氧化铅，把红润肤色反转为黑褐色，形成今天独有的“黑面飞天”沧桑美学
- **Content**:
  - 题眉：04 / 变色谜案
  - 问题：为什么壁画里的飞天脸变黑了？
  - 起点：古代画师常用廉价鲜艳的铅丹（红）与铅白（白）勾勒人物肌肤
  - 触发条件：千年间洞窟湿度波动、光照与空气中微量硫化物共同作用
  - 关键转化：铅丹（四氧化三铅）氧化转化为二氧化铅（棕黑色）
  - 结果：原本红润的肤色反转为黑褐色，形成今天独有的“黑面飞天”沧桑美学
  - 拉引：变黑不是美的损失，而是时间在壁画上写下的第二层真实。
- **Images**: `cave428_apsaras.jpg`（左侧语境图；图注：第428窟 北周壁画（局部）· Public Domain；标注为深色肌肤与飞天的今日视觉语境，不指认该局部为铅丹变色样本）
- **Data class: scenario**: none（机制与化学名词均来自原文）
- **Motion suggestion**: 因果链节点按“起点 → 条件 → 终态”三段依次出现；终点“棕黑”色块做一次轻微颜色强调（不闪烁）

#### Slide 06 - 病害分布：最脆弱的不是颜色，而是承载颜色的地仗

- **Audience move**: 把保护理解为“给壁画补色” → 看到 38% 起甲酥碱与 24% 空鼓脱落合计 62% 的极高紧迫度，理解结构病害优先
- **Relationships**: `membership`（五类病害构成实测普查全集：38+24+19+12+7=100%）；`contrast`（极高 / 高 / 中 / 中低四级紧迫度）；`link`（两类结构相关病害合计 62%，均属极高紧迫度）
- **Composition**: 左侧以超大“62%”与“38% + 24%”算式作为编辑拉引，配紧迫度色阶；右侧原生表格完整承载体检式记录（类型、占比、成因、高发朝代、紧迫度），表头以墨青底反白
- **Title**: 最脆弱的，不是颜色，而是承载颜色的地仗
- **Core message**: 起甲与酥碱 38%、空鼓与脱落 24% 是“极高”紧迫度病害；两项合计 62%，远高于颜料变色粉化 19%，保护首先要守住壁画的物质结构
- **Content**:
  - 题眉：05 / 病害普查
  - 数据口径：莫高窟壁画病害类型分布与面积占比（实测普查统计）
  - 表格：病害类型｜占比（%）｜主要成因｜典型高发朝代洞窟｜修复紧迫度
  - 起甲与酥碱｜38%｜地仗层可溶盐随温湿度反复结晶膨胀｜盛唐 / 晚唐｜极高
  - 空鼓与脱落｜24%｜泥层与砾岩崖体黏结失效产生空腔｜北朝 / 隋代｜极高
  - 颜料变色粉化｜19%｜胶结材料老化 + 铅系颜料氧化｜北魏 / 西魏｜高
  - 烟熏与水渍污损｜12%｜历史宗教供香熏染与古代渗水｜五代 / 宋元｜中
  - 裂隙与生物侵蚀｜7%｜崖体微震动与早期鸟虫栖息｜全时期零星｜中低
  - 拉引：起甲酥碱 38% + 空鼓脱落 24% = 62%，两项均为极高紧迫度；保护的首要对象，是壁画赖以存在的“身体”。
- **Visualization**: `p06-damage-registry` — `table/record_table`（5 条病害记录 × 5 列，表头 + 五行；占比列右对齐；完整普查数据）
- **Native-ready**: `p06-damage-registry=yes`
- **Data class: scenario**: none（全部来自原文实测普查表；62% 为原文两行相加）
- **Motion suggestion**: 62% 数字与算式先出现，紧接着表格按行显现；不改变行列顺序

#### Slide 07 - 修复工艺：最小干预的五步闭环

- **Audience move**: 以为修复是“补全画面” → 理解五步闭环如何从无损体检、诊断、灌浆回贴、克制补色走到长期监测与数字归档，并记住“修旧如旧、可识别、可逆”
- **Relationships**: `order`（01→02→03→04→05 的闭环流程）；`link`（05 长期监测与数字归档反馈回 01 持续体检，形成闭环）；`membership`（五步共属“最小干预”原则）
- **Composition**: 顶部以“最小干预”大号宋体与三枚原则印章定调；中部五个节点横向排列，以细墨线与箭头串联；底部一条回折反馈线从 05 返回 01 标注“持续监测 · 动态修正”，形成闭环而非单向流程图
- **Title**: 最小干预：修复不是重画，而是让时间停止恶化
- **Core message**: 从多光谱无损体检到长期监测与数字归档，五步闭环以“修旧如旧、可识别、可逆”为底线，用最小干预守住壁画的物质真实
- **Content**:
  - 题眉：06 / 修复五步闭环
  - 原则：最小干预；修旧如旧、可识别、可逆；绝不重绘补全缺失人物
  - 01 多光谱无损体检：红外成像、拉曼光谱与 X 荧光无接触摸清底层线稿、颜料分子与空鼓范围
  - 02 微环境与盐分诊断：监测洞窟全年温湿度曲线，评估酥碱活跃度，制定“一窟一策”修复档案
  - 03 精准灌浆与起甲回贴：改性天然澄板土与低浓度明胶/纤维素溶液，注射加固空鼓并逐片回贴起甲
  - 04 审慎除尘与克制补色：仅清除危害安全的浮尘盐析；遵循“修旧如旧、可识别、可逆”，绝不重绘补全缺失人物
  - 05 长期监测与数字归档：修复后持续接入传感器追踪微变，并同步完成毫米级高精度数字化扫描入库
  - 反馈：05 → 01，持续监测，动态修正
- **Data class: scenario**: none（全部来自原文）
- **Motion suggestion**: 五个节点按 01→05 顺序淡入，反馈回路最后描出；无跨页 Morph 绑定

#### Slide 08 - 双轨保护：原址守住真实，数字延长抵达

- **Audience move**: 把数字敦煌当作实体洞窟的“替代品” → 理解二者各有不可替代的核心价值与现实约束，是互补的双轨
- **Relationships**: `contrast`（实体原址保护 vs 数字敦煌：核心价值与现实约束在共同语义轴上对照）；`link`（二者共同服务于保护与公共触达的同一目标）
- **Composition**: 左右对页：左栏以第16–17窟外立面与参观人群照片压深色渐层，承载实体保护的价值/约束；右栏深墨青数字场，以 300 DPI 超大数字与节点矩阵承载数字采集的价值/约束；中央竖向朱砂细线连接“不是替代，而是互补”
- **Title**: 原址守住真实，数字延长抵达
- **Core message**: 实体洞窟承载不可替代的历史真实性、空间包裹感与材质肌理，却受旺季 6,000 人/日上限与呼出二氧化碳、湿气威胁；数字敦煌以 300 DPI 超清图像定格当下、让全球零距离观摩，但每窟需数月拍摄拼接、单大窟数据量超 TB 级，屏幕仍难完全还原自然光影与敬畏感
- **Content**:
  - 题眉：07 / 实体与数字
  - 左栏｜实体洞窟原址保护
  - 核心价值：不可替代的历史真实性、空间包裹感与材质肌理，承载千年香火与建筑尺度
  - 现实约束：每日游客承载量硬上限（旺季 6,000 人/日）；呼出二氧化碳与湿气直接威胁脆弱壁画
  - 右栏｜数字敦煌高精采集与沉浸展陈
  - 核心价值：300 DPI 超清图像永久定格当下状态；全球学者与观众可零距离放大观摩细节，实现文化“走出去”
  - 现实约束：每窟需数月分块拍摄与人工拼接（单大窟数据量超 TB 级）；屏幕难以完全还原洞窟自然光影与敬畏感
  - 中间/底部：不是替代，而是互补——原址减压 + 数字分流
- **Images**: `cave96_exterior.jpg`（左栏照片；图注：莫高窟第16–17窟外立面与参观人群 · N509FZ / CC BY-SA 4.0）
- **Data class: scenario**: none（全部来自原文）
- **Motion suggestion**: 左栏实体 → 右栏数字 → 底部“双轨互补”结论依次淡入

#### Slide 09 - 十年数据：文化触达规模放大近 19 倍

- **Audience move**: 知道“数字敦煌很重要” → 用 2016–2026 数据看到实窟限流被守住、数字触达从 180 万升到 3400 万，十年放大近 19 倍
- **Relationships**: `order`（2016→2018→2020→2022→2024→2026E 双年序列）；`contrast`（实窟预约限流在 125–220 万人间波动 vs 数字展馆与线上观览从 180 万升至 3400 万）；`link`（数字化洞窟累计从 120 增至 320 个，支撑线上触达扩张）
- **Composition**: 左侧 2/3 原生双轴图：数字展馆与线上观览为石青柱（主轴，0 基线），年度实窟预约限流为朱砂折线（次轴，100–250 万刻度）；右侧以“19×”超大数字、220 万红线与 320 个洞窟三项洞察收束；底部横向“数据年表”细带完整列出三年列全部数值供会后查阅
- **Title**: 十年，文化触达规模放大近 19 倍
- **Core message**: 在坚守实体洞窟游客上限（约 220 万人/年）的红线下，数字展馆与全球在线开放让文化触达从 180 万人次升至 3400 万人次，十年间放大近 19 倍；累计数字化洞窟同步从 120 个增至 320 个
- **Content**:
  - 题眉：08 / 十年数据 2016–2026
  - 年份：2016、2018、2020、2022、2024、2026E
  - 累计完成数字化洞窟（个）：120、180、230、278、295、320
  - 年度实窟预约限流人次（万人）：142、198、125、138、215、220
  - 数字展馆与线上观览人次（万人）：180、420、860、1450、2380、3400
  - 核心洞察：在坚守实体洞窟游客上限（约 220 万人/年）的红线下，借助数字展陈与全球在线开放，十年间文化触达规模放大近 19 倍（3400 ÷ 180 ≈ 18.9）
  - 数据年表：按年份完整列出三列原始数值，标注 2026E 为预测值
- **Visualization**: `p09-visitor-diverge` — `chart/dual_axis_line_chart`（categories：2016/2018/2020/2022/2024/2026E；主序列“数字展馆与线上观览（万人）”柱（主轴）：[180,420,860,1450,2380,3400]；次序列“年度实窟预约限流（万人）”线（次轴）：[142,198,125,138,215,220]）
- **Native-ready**: `p09-visitor-diverge=yes`
- **Data class: scenario**: none（全部来自原文趋势表；2026E 为原文预测；19 倍为原文结论，18.9 为直接相除校验）
- **Motion suggestion**: 双轴图柱与折线依次显现，右侧“19×”最后强调；数据年表不动画

#### Slide 10 - 三条东方美学启示

- **Audience move**: 记住许多历史与数据 → 把它们收束为三条可迁移的东方美学秩序，并产生“想用在工作里”的冲动
- **Relationships**: `membership`（三条启示共同构成敦煌的当代美学遗产）；`link`（每条启示都由前文的色谱、构图或保护事实支撑）
- **Composition**: 三联画式杂志图版：三条不等宽纵栏（36% / 34% / 30%），每栏上方为真实壁画局部、中间超大宋体序号、下方一条启示与阐释；栏间仅以发丝线分隔，无卡片阴影；底部以一行金色拉引收束
- **Title**: 留给当代设计的三条东方美学启示
- **Core message**: 敦煌的美不是“更多装饰”，而是三种秩序：克制的矿物色彩秩序、流动的空间叙事视野、敬畏材质与时间感
- **Content**:
  - 题眉：09 / 东方美学
  - 01 克制的矿物色彩秩序：盛唐壁画虽浓烈，却始终以土红、石青、石绿三色构成稳固骨架，小面积贴金提亮而不杂乱
  - 02 流动的空间叙事视野：不拘泥于西方单点透视，用山水、祥云与建筑回廊自然切分时间与空间
  - 03 敬畏材质与时间感：好的保护不是抹去岁月痕迹，而是在科学边界内让文明继续呼吸
  - 拉引：浓烈而不杂乱，流动而有边界，古老而仍能呼吸。
- **Images**: `cave220_ceiling.jpg`（01 色彩秩序）；`cave156_battle.jpg`（02 流动叙事）；`cave257_deer.jpg`（03 材质与时间；三图图注同前）
- **Data class: scenario**: none（三条启示原文照录，仅重排为并列结构）
- **Motion suggestion**: 三栏按 01→02→03 依次上移淡入，底部拉引最后出现；P10→P11 的三条序号可作为 Matched Anchor 延续

#### Slide 11 - 会后查阅：把敦煌带回工作室

- **Audience move**: 被三条美学打动 → 拿到一组可执行的设计转译规则与自检清单，能在下一次策展/视觉项目中直接调用
- **Relationships**: `order`（A 配色 → B 构图 → C 材质与时间，对应 P10 的 01→02→03）；`link`（每条启示转译为一条规则 + 三项自检）；`membership`（三组规则共同组成“敦煌设计转译卡”）
- **Composition**: 编辑式工作手册页：三行横向规则表，每行左侧大号字母 A/B/C 与对应启示、中部“转译规则”短句、右侧三条 checkbox 自检；最右窄栏放“取色 → 排路 → 留痕”三步工作流；底部一条总则收束，无图像以形成纯排版节奏
- **Title**: 把敦煌带回工作室：三条转译规则与自检清单
- **Core message**: 先定三色骨架，再排叙事路径，最后为时间和材质留出位置——把敦煌美学转成可执行、可自检的当代设计方法
- **Content**:
  - 题眉：10 / 会后查阅 · 设计转译
  - A｜配色：先立土红、石青、石绿三色骨架，再以小面积金箔/土金提亮；自检：是否先确定三色主骨架？金色是否只做小面积高光？色彩是否服务内容层级而非装饰？
  - B｜构图：用山水、祥云、回廊式分段组织连续信息，让边界承担时间/空间转场；自检：是否给读者一条连续行进路线？分段是否承担叙事转场？是否避免僵硬单点透视？
  - C｜材质与时间：保留可识别的时间层与纸感/留白，不把“旧”修成“新”；数字层坚持可逆、可识别、可持续更新；自检：是否区分“修复”与“重绘”？是否保留可识别的年代层？数字归档是否可更新、可逆？
  - 三步工作流：取色（建立矿物色谱与面积比）→ 排路（设计连续叙事路径）→ 留痕（为材质与时间留下证据）
  - 总则：先有秩序，再有华丽；先有边界，再有流动；先有敬畏，再有创新。
- **Data class: scenario**: none（由原文第八节三条启示直接转译，不新增史实或数据）
- **Motion suggestion**: A/B/C 三行依次淡入；自检清单逐项轻微上移；无跨页 Morph 绑定

#### Slide 12 - 收官：让文明继续呼吸

- **Audience move**: 带着完整知识离场 → 把“色彩—时间—保护”收束成一句可记住的文明观，并用“一页速记”在会后快速回忆全案
- **Relationships**: `membership`（千年密码一页速记：规模、色谱、病害、修复、数字触达五组关键数字归于同一结论）；`link`（保护 = 克制色彩 + 流动叙事 + 可逆科学 → 文明继续呼吸）
- **Composition**: 深墨青全幅收官，右侧以第217窟《法华经变》青绿山水与宫殿回廊收束“建筑为骨”的盛唐气象；左侧以巨幅“让文明继续呼吸”压阵，下方五栏“千年密码速记”小字与图片来源收口，形成与封面呼应的展览海报式结尾但不重复封面
- **Title**: 让文明继续呼吸
- **Core message**: 敦煌的千年密码，不是把美封存，而是用克制的色彩、流动的叙事与可逆的科学，让它在时间中继续被看见、被理解、被传递
- **Content**:
  - 题眉：11 / 收官 · 会后速记
  - 主标题：让文明继续呼吸
  - 收束句：保护不是抹去岁月，而是让时间成为作品的一部分。
  - 千年密码一页速记：492 窟 / 45,000 ㎡ / 1,000+ 年；矿物四色谱 28% 红赭 · 26% 蓝青 · 24% 绿翠 · 22% 白金；62% 极高紧迫度结构病害（起甲酥碱 38% + 空鼓脱落 24%）；五步闭环：体检 → 诊断 → 灌浆回贴 → 克制补色 → 监测归档；数字触达近 19 倍（180 万 → 3400 万）
  - 页脚：敦煌莫高窟 · 色彩、构图与千年修复密码｜会后查阅手册 · 2026
  - 图片来源：Wikimedia Commons — 莫高窟第428窟、第217窟、第220窟、第156窟（Public Domain）；第257窟 © Ismoon（CC BY-SA 4.0）；第220窟壁画临摹 © Hiroooooo（CC BY-SA 3.0）；第96窟外立面 © N509FZ（CC BY-SA 4.0）
- **Images**: `cave217_lotus.jpg`（右侧满高收束图；图注同前）
- **Closing impact**: 巨型“让文明继续呼吸”宋体标题 + 第217窟青绿山水宫殿 + “千年密码一页速记”五栏数据带，既是情绪落点也是会后一页速查，不以空洞“谢谢”收尾
- **Fact IDs**: none（封闭简报材料）
- **Motion suggestion**: 收束标题与速记带依次淡入；右侧壁画保持静止，最后出现朱砂小印“敦煌”收尾

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: `notes/01_cover.md` … `notes/12_closing.md`（与 `svg_output/` 逐页文件名一一对应；总稿 `notes/total.md` 在 Step 7.1 拆分）
- **Content**: 由最终定稿 SVG 与 §IX 生成；每页含开场/转场、逐块讲解、关键数据口径与停留提示；约 18–22 分钟，风格为策展人主导的 conversational-explanatory，现场有对象感、会后可独立阅读；图片与数据仅引用原文与公版/开放许可来源，不添加外部事实
- **Total duration**: 约 18–22 分钟（12 页，平均 90–110 秒/页，P03/P07/P09 可到 2 分钟）
- **Notes style**: conversational-explanatory（有转场的讲解式，不逐字念屏）
- **Presentation purpose**: 文化美学专题分享并作为会后深度查阅手册，让观众理解敦煌的色彩、构图与修复密码，并带走三条可迁移的设计原则
