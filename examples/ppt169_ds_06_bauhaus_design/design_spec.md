<!-- ppt-master-schema: design-spec/v1 -->
# ds5_06_bauhaus_design_ppt169_20261218 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ds5_06_bauhaus_design_ppt169_20261218 |
| Canvas Format | PPT 16:9 (1280×720) — `ppt169` |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | 工业设计师、UI/UX 设计团队与设计学院师生；具备基础设计史认知，关心包豪斯如何转化为今天可用的网格、色彩、字体与设计系统方法 |
| Communication Intent | 先以“只办 14 年的学校定义整个世纪”建立历史张力，再依次讲清三城迁徙、同心课程、四大原型、学生与授权数据、就业去向与三代谱系，最终收束为四条可执行法则、发布前自检与会后一页速查 |
| Desired Audience Outcome | 能复述包豪斯的关键年代、人物、作品与数据；理解“形式追随功能、几何基础造型、无衬线网格排版、批量工业化生产”四条公理如何演化为当代设计系统；带走可直接用于 UI/PPT 评审的四条法则与七项自检 |
| Core Message / Ask / Action | 包豪斯把“艺术与技术的新统一”压缩成可复制的网格、几何、三原色与无衬线秩序；百年后的设计师仍可用四条法则做同一件事——网格先于装饰、三原色克制点睛、字号级差驱动层级、删掉一切不服务信息的装饰 |
| Delivery Context | 设计史专题分享现场（主讲人引导，约 16–18 分钟，16:9 大屏），会后作为 UI/UX 团队与设计学院的设计系统参考手册 |
| Artifact Afterlife | 会后查阅手册、团队设计评审参考、设计史课程讲义与归档 |
| Reading Mode | balanced |
| Content Strategy | stay close / balanced — 以封闭简报 `brief_ds5_06_bauhaus_design.md` 为唯一事实源，完整保留全部年代、人名、机构、作品、数字、比例、四分法与原有关系；仅做叙事重组、标题提炼、图表可视化与由原文四条法则直接展开的 7 项发布前自检，不引入外部史实或新数据 |
| Design Style | Bauhaus Grid 100：mode `custom`（narrative + instructional） × visual_style `custom`（swiss-minimal + brutalist）；纯白大留白、12 栏数学网格、Arial Black / 微软雅黑、红黄蓝极克制点睛、黑白历史实景照片 |
| AI Image Acquisition Path | not applicable（image_usage: web；仅使用 Wikimedia Commons 公有领域与 CC BY-SA 4.0 经典建筑/器物实景照片，不使用 AI 生成图像） |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — 用户明确要求配齐完整演讲稿；确认环节全权委托，chat/delegated 分支决策 |
| Custom Animations | enabled — 用户明确要求克制的页面过渡与原生元素动画；确认环节全权委托，chat/delegated 分支决策 |
| Narration Audio | disabled — 用户未要求旁白音频，采用默认关闭 |
| Created Date | 2026-12-18 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 左右 64；上 44；下 36 |
| Content Area | x 64–1216，y 44–684；页脚基线 y≈704 |

## III. Visual Theme

### Theme Style

- **Mode**: `custom`
- **Mode References**: `narrative`, `instructional`
- **Mode Behavior**: 以叙事弧线开场——用“只办 14 年却定义整个世纪”的悬念建立张力，沿三城迁徙与四大原型推进历史故事；中段切换为教学式拆解——同心课程、双轴数据、就业去向、三代谱系逐层建立理解；后段回到行动——四条法则、七项自检与一页速查，让听众带着可执行工具离场。
- **Visual style**: `custom`
- **Visual Style References**: `swiss-minimal`, `brutalist`
- **Visual Style Behavior**: 以瑞士极简的严格数学网格、尖锐直角、大量纯白留白与单一无衬线层级为骨；引入包豪斯构成主义的红黄蓝三原色锚点、粗细对比的墨线分栏、超大数字和实景照片。所有面保持 2D 平面，零圆角、零阴影、零渐变；颜色只做焦点与分类路标，总占比控制在 10% 以内。
- **Delegated confirmation**: 用户明确要求全部确认环节由执行方自行决定，不启动确认页面、不中途等待；采用 chat/delegated 分支一次完成 Stage-1 沟通契约与 Stage-2 方案。`free_design`，不套用模板；`ppt169`；`zh-CN`；12 页；`balanced`；连续生成；`refine_spec: false`；演讲稿开启、自定义动画开启、旁白音频关闭。
- **Delegated Stage-2 direction comparison**: Direction A「Bauhaus Grid 100」（`narrative + instructional` × `swiss-minimal + brutalist`，selected / index 0）——纯白 12 栏网格、超大黑字、红黄蓝 ≤10% 点睛，最贴合“瑞士极简 × 包豪斯构成主义网格”的明确要求，也能同时承载现场冲击与会后查阅密度；Direction B「魏玛图录」（`narrative` × `editorial + swiss-minimal`）——暖纸、档案图录、衬线标题，历史感强但对当代 UI 转译的锐度偏弱；Direction C「数字蓝图」（`instructional + briefing` × `blueprint + swiss-minimal`）——冷色蓝图线稿与工程感更强，但偏离用户指定的纯白与红黄蓝视觉契约。选定 Direction A。
- **Image strategy (delegated, not activated for AI)**: `image_usage: web`；候选渲染 A `minimalist-swiss` / B `editorial` / C `blueprint` 仅作比较，不启用 AI 生图；三张实景照片统一做黑白/低饱和档案化处理，并以原构图或最小裁切嵌入网格。
- **Theme**: Bauhaus Grid 100 —— 纯白纸面 + 近黑墨字 + 12 栏数学网格；红 `#E1251B`、黄 `#F5C400`、蓝 `#0057B8` 只作为编号、色块、图表序列与焦点标记；超大 Arial Black 数字、无衬线粗体中文标题与等宽微标签构成瑞士海报式层级；P11 整页反转为近黑底白字作为章节重置，P12 用右侧黑场收束
- **Tone**: 锋利、克制、精确、可传授；像一张现代主义展览海报，也像一份能直接照着改稿的设计规范

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FFFFFF | 纯白主底与大面积留白 |
| Secondary background | #F4F2EC | 纸感分区、照片说明条、表格外的次级底 |
| Primary | #111111 | 近纯黑：主标题、墨线、深色面板与主结构 |
| Accent | #E1251B | 包豪斯红：关键数字、焦点色块、图表主强调 |
| Secondary accent | #0057B8 | 包豪斯蓝：理性信息、分类锚点与图表次强调 |
| Tertiary accent | #F5C400 | 包豪斯黄：仅作色块/底上的高亮与深底文字，不用于白底小字 |
| Body text | #1A1A1A | 正文与核心说明 |
| Secondary text | #5A5A5A | 副文、注释、图注与页脚 |
| Divider | #D9D7D2 | 发丝线、表格边界与分隔 |
| Grid line | #E9E6E0 | 精密数学网格的浅色辅助线 |
| Light surface | #FAF9F6 | 照片衬底、浅色面板 |
| Dark background | #111111 | P11 速查页与 P12 右侧黑场 |
| Dark panel | #1B1B1B | 深底上的次级分区 |
| On dark | #FFFFFF | 深底主文字 |
| On dark muted | #B8B8B8 | 深底次级文字与发丝线 |
| Accent on dark | #FF6A5C | 深底上的红色文字与图元 |
| Blue on dark | #6FA8FF | 深底上的蓝色文字与图元 |
| Yellow on dark | #F5C400 | 深底上的黄色文字与图元 |
| Red text | #C91F16 | 白底小字号红色标签，保证 5.69:1 对比度 |
| Gold text | #8C6D00 | 图表第 4 类别在白底上的深印刷黄，保证 4.88:1 对比度 |
| Tint red | #F8E6E3 | 红色浅底、表格高亮列底色 |
| Tint blue | #E6EEF8 | 蓝色浅底、分区 |
| Tint yellow | #FCF3D2 | 黄色浅底、标记底 |
| Muted | #8C8C8C | 极弱注记与辅助刻度 |
| White | #FFFFFF | 图表绘图区、反白文字 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Display / numeral | 极粗几何无衬线，承担海报级数字与英文大字 | Arial Black | Arial Black | sans-serif |
| Title | 中性无衬线粗体，清晰锋利，适合中文标题 | Arial | Microsoft YaHei | sans-serif |
| Body | 中性无衬线常规体，长说明、图注与表格清晰 | Arial | Microsoft YaHei | sans-serif |
| Data / mono label | 等宽数据字与瑞士式微标签 | Consolas | Microsoft YaHei | monospace |

- **Typography upgrade (Reference)**: 若目标设备统一安装 Helvetica Now / Neue Haas Grotesk 与思源黑体，可将标题与正文升级为对应字体；导出仍使用 PPT 安全的 Arial / Arial Black / Microsoft YaHei / Consolas
- **Display stack**: `Arial Black, Microsoft YaHei`
- **Title stack**: `Arial, Microsoft YaHei`
- **Body stack**: `Arial, Microsoft YaHei`
- **Data stack**: `Consolas, Microsoft YaHei`

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| cover_display | 126 |
| hero_stat | 210 |
| cover_title | 56 |
| city_title | 54 |
| section_num | 64 |
| path_stat | 46 |
| stat_num | 34 |
| title | 38 |
| subtitle | 26 |
| lead | 24 |
| card_title | 28 |
| subhead | 22 |
| body | 22 |
| body_compact | 18 |
| card_body | 17 |
| table_data | 16 |
| annotation | 15 |
| chart_label | 14 |
| label | 13 |
| footnote | 12 |
| page_number | 12 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 每页先在 y≈48 以红色小方块 + 栏目编号 kicker 与右上等宽微标签定位，标题落在 y≈110；主体从 y≈160 开始，以一个大数字、大图或强结构承担第一视觉，右下或底部以一句洞察/结论收束
- **Composition tendency**: 严格 12 栏数学网格（栏宽 74、栏距 24）；封面为左字右图海报式分割，P02 为超大数字 + 四公理双区，P03 为三列时间线，P04 为同心圆放射图 + 右侧层级说明，P05 为四列错落画廊，P06 为双轴图 + 黑场洞察栏，P07 为环形图 + 四条路径索引，P08 为全宽原生对照表，P09 为 2×2 田字格法则，P10 为 90/10 色比 + 七项清单，P11 深底三栏一页速查，P12 左宣言右黑场书挡；相邻页面不重复同一构图
- **Cross-page continuity**: 统一红色 10px 方块 kicker、右上 `BAUHAUS 100 / DESIGN HISTORY` 等宽微标签、底部发丝线 + “包豪斯百年 / 1919–1933 → 2026” + 页码；超大黑色数字、细网格辅助线与红黄蓝小色块作为跨页母题；P11 深底反转与 P12 右侧黑场形成收束节奏
- **Spacing posture**: 大面积纯白留白；文字块左对齐并紧贴栏线，段落行距 1.5 左右，标题行距 1.15；数据与清单页紧凑但栏间保留 24px 呼吸
- **Spacing anchors**: 页边距左右 64 px；上 44 px；下 36 px；12 栏 × 74 px + 11 × 24 px 栏距；块间距 24 px；基线模数 8 px；直角圆角 0 px；发丝线 1 px；正文行距 32–34 px；页脚线 y=688
- **Infographic motifs**: P01 网格 + 几何数字；P02 超大 14 + 四公理栈；P03 三城时间轴；P04 同心圆课程体系；P05 四列错落作品画廊；P06 双轴组合图 + 黑场 9× 数据栏；P07 环形占比 + 四条去向索引；P08 三代对照矩阵；P09 2×2 法则田字格；P10 90/10 色比条 + 七项自检；P11 深底三栏速查卡；P12 宣言 + 黑场核对清单

## VI. Icon Usage Specification

- **Primary bundled library**: `none`
- **Brand-logo library**: none

| Icon Path | Suitable Scenarios |
| --- | --- |
| — | 全案不使用图标库；以原生几何、数字编号、网格线、色块与实景照片承担全部语义提示，避免装饰性图标削弱构成主义精度 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P06 | chart | chart/dual_axis_line_chart | 1919–1933 六个年份的在校学生人数（柱，左轴）与工业量产授权原型累计（线，右轴） |
| P07 | chart | chart/donut_chart | 建筑与城市规划 34%、工业与家具产品设计 26%、平面排版/广告/出版 21%、艺术教育与设计学院 19% |
| P08 | table | table/comparison_matrix | 包豪斯 / 博朗与瑞士国际主义 / 现代数字设计系统在核心代表、排版秩序、色彩哲学、材质诚实四个维度的对照 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| bauhaus_dessau_src.jpg | 2048×1536 | 4:3 | P01 与 P05 黑白影像的未上版源文件 | Source | — | adaptive | web | Sourced | Bauhaus-Dessau main building：德绍包豪斯校舍玻璃幕墙与 BAUHAUS 字标实景；Wikimedia Commons 公有领域；仅作灰度处理源，不直接上版 | none | local |
| bauhaus_dessau_bw.jpg | 1600×1200 | 4:3 | P01 封面右侧竖向满幅 + P05 德绍校舍卡片 | Photo | #P1-03 edge-bleed image + #P3-04 small multiples | adaptive | web | Sourced | Derived from bauhaus_dessau_src.jpg; treatment=grayscale,contrast(+); 黑白高反差保留玻璃幕墙网格与 BAUHAUS 字标；公有领域；封面 380×720 与卡片 270×220 分别 adaptive 裁切 | none | hero_page |
| breuer_portrait.jpg | 992×1469 | 0.68:1 | P05 瓦西里椅卡片人像 | Photo | #P3-04 small multiples + #M3-01 restrained frame | adaptive | web | Sourced | Marcel Breuer sitting in a Wassily chair：马塞尔·布劳耶坐于瓦西里椅的黑白历史人像，钢管扶手与椅背清晰；Wikimedia Commons 公有领域；270×328 卡片内 adaptive 裁切保留人物与椅框 | none | local |
| wagenfeld_lamp.jpg | 2912×4336 | 0.67:1 | P05 MT8 台灯卡片 | Photo | #P3-04 small multiples + #M3-01 restrained frame | adaptive | web | Sourced | Buch mit Wagenfeld Tischlampe：乳白球形灯罩、圆柱灯杆与圆形底座的 Wagenfeld 台灯实景（书本前景）；Wikimedia Commons 摄影 Casteniel，CC BY-SA 4.0，需署名；270×300 卡片内 adaptive 裁切保留灯罩、灯杆与底座 | none | local |

## IX. Content Outline

### Part 1: 历史与体系

#### Slide 01 - 封面：包豪斯百年

- **Audience move**: 从“听一场设计史分享” → 立刻被百年尺度、构成主义网格与德绍校舍影像击中，预期这是一场关于当代设计语法的分享
- **Relationships**: `contrast`（黑白历史影像 × 红黄蓝几何色块）；`order`（1919 → 1933 → 2026）
- **Composition**: 左侧纯白网格场承载超大 `BAUHAUS` 字标与由“1、0、红色圆盘”组成的 100 数字雕塑，右侧 380px 黑白德绍校舍竖向满幅；底部收中文标题、副标题与手册定位，不使用通用封面卡片
- **Title**: 包豪斯百年
- **Core message**: 包豪斯百年：从魏玛工坊到现代数字产品设计语言——一份兼供现场分享与会后查阅的设计史专题手册
- **Content**:
  - 主字标：`BAUHAUS` / 几何数字 `100`（红圆盘作末位 0）
  - 中文标题：包豪斯百年；副标题：从魏玛工坊到现代数字产品设计语言
  - 定位：设计史专题分享 · 会后参考手册；对象：工业设计师 / UI·UX 设计团队 / 设计学院师生
  - 年代锚点：1919—1933（WEIMAR · DESSAU · BERLIN）→ 2026
- **Images**: `bauhaus_dessau_bw.jpg` P01 右侧 x=900–1280 竖向满幅，沿裁切保留玻璃幕墙与 BAUHAUS 字标；底部叠黑色图注条 “Dessau / 1926”
- **Cover impact**: 以“巨大字标 + 几何 100 + 真实校舍”构成展览海报级第一眼；钩子来自简报最核心的反差——只办 14 年，却塑造从宜家到 iPhone 与现代 Web 的一切

#### Slide 02 - 历史原点：14 年与四条公理

- **Audience move**: 从审美冲击 → 理解“14 年 / 约 1,250 人 / 4 条公理”的反常比例，相信包豪斯的方法比它的历史更长
- **Relationships**: `contrast`（短暂办学 14 年 × 持续百年的影响）；`membership`（四条现代设计公理组成包豪斯遗产内核）；`order`（1919 创校 → 1933 关闭）
- **Composition**: 左侧超大 `14` 占主导，下接“艺术与技术的新统一”引语与 1,250 人说明；右侧四行公理栈以 2px 黑顶线和发丝线分隔，编号 01–04 与红/黄/蓝/黑小方块做锚点
- **Title**: 一所只办 14 年的学校，定义了整个世纪
- **Core message**: 1919 年格罗皮乌斯在魏玛创校，1933 年被迫关闭；14 年、约 1,250 名学生，却确立了四条现代设计公理
- **Content**:
  - 巨型数字：14 年（1919 魏玛创校 → 1933 柏林闭校）；约 1,250 名累计培养学生
  - 纲领引语：“艺术与技术的新统一” —— 沃尔特·格罗皮乌斯，1919
  - 说明：它确立了“形式追随功能”、几何基础造型、无衬线字体网格排版与批量工业化生产四大现代设计公理，深刻塑造从宜家家具到 iPhone 与现代 Web 设计系统的一切
  - 四条公理：01 形式追随功能（Form follows function）；02 几何基础造型（Geometric fundamentals）；03 无衬线字体与网格排版（Sans-serif & grid）；04 批量工业化生产（Industrial mass production）

#### Slide 03 - 三城迁徙：1919–1933

- **Audience move**: 从“一所学校” → 看见一条 14 年的迁徙路线与三次办学转向，理解历史压力如何塑造设计方法
- **Relationships**: `order`（魏玛 1919–1925 → 德绍 1925–1932 → 柏林 1932–1933）；`membership`（每城对应一组人物、主张与代表作）；`link`（政治压力导致 1933 解散并触发师生全球流散）
- **Composition**: 顶部三节点时间轴（1919 / 1925 / 1932 / 1933）以蓝、红、黄三色节点与细线贯穿；下方三列按 4 / 5 / 3 栏分配，城市名以 54px 大字压阵，每列列出主题与事实点
- **Title**: 十四年，三座城市，三次转向
- **Core message**: 魏玛的表现主义工坊启蒙，转向德绍的工业标准与玻璃幕墙巅峰，最终在柏林由密斯以“少即是多”极简收官并流散全球
- **Content**:
  - 魏玛（1919–1925）· 表现主义与工坊启蒙：伊顿创立基础课 Vorkurs，强调材质肌理与色彩直觉；康定斯基与克利执教色彩几何；确立双导师制（形式导师 + 工艺导师）
  - 德绍（1925–1932）· 工业标准与玻璃幕墙巅峰：格罗皮乌斯建成德绍玻璃幕墙校舍；布劳耶发明钢管瓦西里椅；拜耶确立全小写无衬线实验字体；全面转向面向大众的工业原型量产
  - 柏林（1932–1933）· 密斯与极简收官：密斯出任末任校长，以“少即是多（Less is More）”聚焦现代建筑空间；1933 年迫于政治压力自行解散，师生流散全球，开启现代主义全球扩散
- **Motion suggestion**: 时间轴节点与三列城市块依次入场，形成“向左到右”的迁徙阅读方向

#### Slide 04 - 核心课程同心体系

- **Audience move**: 从“工坊很多” → 看清外圈预科、中圈七工坊、内核建筑的同心结构，理解包豪斯如何把艺术训练组织成可建造的总设计
- **Relationships**: `parent`（Vorkurs 预科为入口；七大工艺工坊在中层展开；Bau 建筑与总设计为内核）；`membership`（7 个工坊同属中圈）；`order`（外圈 → 中圈 → 内核的向心递进）
- **Composition**: 左侧以大尺度同心圆图（外圈 r≈188、中圈 r≈126、内核 r≈64）为视觉中心，圆周配 12 等分刻度与蓝/红/黄弧段；右侧三块层级说明按 01–03 自上而下排列，中圈完整列出 7 个工坊名称
- **Title**: 从基础课到建筑总成：三层同心课程
- **Core message**: 半年预科打开感官与材料，七大工坊训练工艺，内核 Bau 把所有成果统一于空间建造与工业化居住体系
- **Content**:
  - 外圈 · 半年预科基础课（Vorkurs）：色彩理论、点线面构成、材质质感实验（木 / 金属 / 玻璃 / 织物）
  - 中圈 · 七大工艺工坊（Workshops）：金属工坊、木工家具、编织印染、印刷排版、壁画色彩、舞台实验、陶艺雕塑
  - 内核 · 建筑与总设计（Bau）：将所有工坊成果统一于空间建造与工业化居住体系
  - 图中文字：`VORKURS` / `7 WERKSTÄTTEN` / `BAU`

#### Slide 05 - 经典原型：四件代表作

- **Audience move**: 从抽象体系 → 看到四件可触摸、可制造的物件，理解“几何 + 工业 + 诚实材料”如何同时出现在椅子、灯、建筑与字体里
- **Relationships**: `membership`（四件作品共同构成包豪斯设计语言突破）；`contrast`（产品/建筑实景 × 字体海报构成）；`link`（每件作品连接“设计师—年代—材料/形式突破”）
- **Composition**: 四列 3 栏等宽画廊（270px），图片高度错落（328 / 300 / 220 / 300）形成节拍；每列序号 + 年份/设计师微标签、28px 标题、17px 说明；第 4 列用原生 SVG 构成一张非对称字体海报
- **Title**: 四件作品，把现代设计语言落到可制造的尺度
- **Core message**: 瓦西里椅、MT8 台灯、德绍校舍、通用字体与非对称网格海报，分别在材料、装配、空间与信息排版上完成现代设计语言的突破
- **Content**:
  - 01 / 1925 / 马塞尔·布劳耶 —— 瓦西里椅（B3）：受自行车无缝钢管启发，首次将冷弯镀铬钢管与帆布带引入家居，彻底抛弃笨重木框架
  - 02 / 1924 / 威廉·华根菲尔德 —— 包豪斯金属玻璃台灯（MT8）：乳白球形灯罩 + 圆柱灯杆 + 圆形底座，纯几何元件组合实现可批量装配
  - 03 / 1926 / 瓦尔特·格罗皮乌斯 —— 德绍校舍建筑群：非对称功能分区、转角无柱透明玻璃幕墙与钢筋混凝土框架，成为现代主义建筑教科书
  - 04 / 1925 / 赫伯特·拜耶 —— 通用字体与非对称网格海报：取消冗余衬线装饰，采用红黑强对比、几何引导线与精密对齐网格传递信息层级；配图为原创原生几何示意，不复刻历史海报
  - 图像署名：德绍校舍与布劳耶人像为 Wikimedia Commons 公有领域；MT8 台灯摄影 Casteniel / Wikimedia Commons / CC BY-SA 4.0
- **Images**: `breuer_portrait.jpg` P05 列 1（270×328，xMidYMid slice）；`wagenfeld_lamp.jpg` P05 列 2（270×300，xMidYMin slice，附署名）；`bauhaus_dessau_bw.jpg` P05 列 3（270×220）

### Part 2: 证据与谱系

#### Slide 06 - 数据证据：小作坊撬动大工业

- **Audience move**: 从“精英小校”的直觉 → 看到学生规模始终在 200 人以内，而工业授权原型 7 年激增 9 倍，修正对“小作坊”的认知
- **Relationships**: `contrast`（在校生低位波动 × 授权原型持续陡升）；`order`（1919 → 1922 → 1926 → 1929 → 1931 → 1933）；`link`（1919–1933 累计授权原型由 4 增至 145 项）
- **Composition**: 左侧 832px 原生双轴组合图（柱=在校学生，线=累计工业授权原型），右侧 288px 黑场洞察栏以 9× 巨型数字与三枚次级指标压住重心；图下沿铺一条 6 列“国际学生占比”数据带，完整保留第三列数据
- **Title**: 小作坊撬动大工业：原型授权 7 年激增 9 倍
- **Core message**: 德绍搬迁后在校人数始终维持在 200 人以内，但工业量产授权原型 7 年从 16 项激增到 145 项（约 9 倍），印证“小作坊撬动大工业”的爆发力
- **Content**:
  - 图表类别与数据：1919（148 人 / 4 项 / 12%）、1922（175 / 16 / 19%）、1926（162 / 48 / 27%）、1929（206 / 95 / 31%）、1931（171 / 128 / 34%）、1933（112 / 145 / 29%）
  - 系列：在校学生人数（柱，左轴 0–220 人）；工业量产授权原型累计（线，右轴 0–160 项）
  - 洞察栏：`9×` 工业授权原型 7 年增长（16 → 145 项，1926 → 1933）；峰值在校生 `206` 人（1929）；闭校年 `112` 人（1933）；国际学生占比峰值 `34%`（1931）
  - 图下数据带：国际学生占比 1919 12% → 1922 19% → 1926 27% → 1929 31% → 1931 34% → 1933 29%
  - 口径说明：数据来自专题简报第六节；授权原型为累计值，“7 年激增 9 倍”指 1926→1933 的 16→145 项
- **Visualization**: `chart/dual_axis_line_chart`；object key `student-prototype-dual`；原生组合图（柱+线，次坐标轴）嵌入 Excel 工作簿
- **Native-ready**: `student-prototype-dual=yes`
- **Data class**: source (closed brief)

#### Slide 07 - 毕业生去向与全球影响

- **Audience move**: 从“学校关闭” → 看到四条职业路径把包豪斯方法带向全球，理解影响力的扩散机制
- **Relationships**: `membership`（四个去向共同构成 100% 的就业去向分布）；`link`（每个去向连接具体流向城市/机构与全球影响）；`contrast`（最大宗建筑 34% × 最小宗艺术教育 19%）
- **Composition**: 左侧 520px 原生环形图（中心 100% / 毕业生去向），右侧 584px 四条职业路径索引，每行以颜色方块 + 大百分比 + 去向说明 + 流向地/影响标签组成；纯白底 + 发丝线，不用卡片盒
- **Title**: 毕业生走向哪里，包豪斯就扩散到哪里
- **Core message**: 建筑与城市规划 34%、工业与家具产品设计 26%、平面排版/广告/出版 21%、艺术教育与设计学院 19%，四个方向合计 100%，把包豪斯方法带向全球
- **Content**:
  - 环形图序列：建筑与城市规划 34%（黑）；工业与家具产品设计 26%（红）；平面排版、广告与出版 21%（蓝）；艺术教育与设计学院 19%（深印刷黄 #8C6D00）
  - 建筑与城市规划 34%：流向美国芝加哥、特拉维夫白城与欧洲战后重建
  - 工业与家具产品设计 26%：奠定德国工业设计标准
  - 平面排版、广告与出版 21%：催生现代企业 VI 与瑞士平面风格
  - 艺术教育与设计学院 19%：在哈佛、黑山学院与芝加哥新包豪斯薪火相传
  - 底部口径：占比合计 100%；数据来自专题简报第七节
- **Visualization**: `chart/donut_chart`；object key `alumni-destination-donut`；原生环形图嵌入 Excel 工作簿
- **Native-ready**: `alumni-destination-donut=yes`

#### Slide 08 - 三代设计语言演进对照

- **Audience move**: 从“包豪斯是历史” → 看到一条清晰谱系：包豪斯 → 博朗与瑞士国际主义 → 现代数字设计系统，理解当代 UI 的来处
- **Relationships**: `contrast`（三个时代在四个维度上的平行比较）；`order`（1919–1933 → 1955–1975 → 2010–2026 的时间传承）；`link`（网格、克制、诚实材料等原则跨代延续）
- **Composition**: 全宽 1152px 原生对照表（5 行 × 4 列），第 4 列“现代数字设计系统”以红色表头与浅红高亮列指向当下；表格下方一行黑体结论句收束谱系
- **Title**: 三代设计语言：同一条公理，三种时代表达
- **Core message**: 从包豪斯的几何无衬线与三原色，到博朗/瑞士的模块化数学网格与中性灰，再到现代数字设计系统的 8pt 栅格、Design Tokens 与语义色彩，原则一脉相承
- **Content**:
  - 表头：演进维度｜德国包豪斯（1919–1933）｜博朗与瑞士国际主义（1955–1975）｜现代数字设计系统（2010–2026）
  - 核心代表：格罗皮乌斯 / 康定斯基 / 拜耶｜迪特·拉姆斯 / 约瑟夫·米勒-布罗克曼｜Apple HIG / Material / Swiss Web UI
  - 排版与秩序：几何无衬线 + 非对称动态平衡｜严格模块化数学网格（Grid System）｜8pt 基准栅格 + 响应式令牌（Design Tokens）
  - 色彩哲学：红黄蓝三原色 + 黑白灰高对比｜克制中性灰底 + 单一功能强调色｜语义色彩系统（Surface / Ink / Accent）
  - 材质与诚实：暴露钢管、玻璃与混凝土本真结构｜哑光金属与直观旋钮刻度｜扁平克制层级、清晰状态反馈与无障碍对比度
  - 底句：变的是媒介与技术，不变的是网格、层级、诚实与克制
- **Visualization**: `table/comparison_matrix`；object key `lineage-comparison-matrix`；PowerPoint 原生表格（semantic-table.v2）
- **Native-ready**: `lineage-comparison-matrix=yes`

### Part 3: 当代转译

#### Slide 09 - 四条可执行法则

- **Audience move**: 从“理解历史” → 拿到四条可以直接说给团队听、也能直接改稿的行动法则
- **Relationships**: `membership`（四条法则构成当代转译的完整操作集）；`order`（先立网格 → 再用色彩 → 以字号级差建层级 → 最后删除）；`contrast`（每条法则配一个“做法 vs 不做什么”的微示例）
- **Composition**: 2×2 田字格由 1px 墨线十字分隔（x=640、y=408），每格左上巨型编号 01–04 + 28px 法则标题 + 18px 解释 + 小型原生微示例（12 栏网格 / ≤10% 三色块 / 字号阶梯 / 被删除的装饰符号）
- **Title**: 真正可带走的，是四条可执行法则
- **Core message**: 网格先于装饰；三原色克制点睛且占比不超过 10%；字号级差驱动层级；去掉一切不服务信息的装饰
- **Content**:
  - 01 网格先于装饰：先立定清晰的栅格基线与对齐轴，所有色块和文字严丝合缝落在模数上
  - 02 三原色克制点睛：大面积留白 + 纯黑墨字打底，高饱和红 / 黄 / 蓝只用于指示关键焦点与分类锚点，占比不超过 10%
  - 03 字号级差驱动层级：靠字号倍数、粗细反差与留白距离分出主次，而非靠花哨边框、阴影和渐变堆砌
  - 04 去掉一切不服务信息的装饰：每一条线、每一个圆角或色块，都必须回答“它帮读者省了什么认知成本”

#### Slide 10 - 发布前自检：7 个问题

- **Audience move**: 从“记住四条法则” → 能在下一次评审前逐项自检，把抽象原则转成可回答的 yes/no 问题
- **Relationships**: `parent`（7 个问题分别从属于四条法则）；`contrast`（留白与墨字 ≥90% × 三原色 ≤10%）；`order`（从网格 → 色彩 → 级差 → 删除的检查顺序）
- **Composition**: 左侧 496px 以巨型 `≤10%` 与 90/10 色比条建立视觉锚点，下接“每条线都要回答认知成本”的引句；右侧 608px 七行清单以空心方框、问题文本与分类微标签排列，行间发丝线分隔
- **Title**: 发布前，用 7 个问题删掉多余
- **Core message**: 用 7 个可回答的问题检查一页 UI 或 PPT：网格、唯一对齐轴、字号级差、删除装饰、三原色只做焦点、三原色 ≤10%、每条线/色块都能回答它省下的认知成本
- **Content**:
  - 色比锚点：留白 + 纯黑墨字 ≥90%｜红 / 黄 / 蓝 ≤10%；引句：每一条线、每一个色块，都必须回答“它帮读者省了什么认知成本”
  - 自检 01（网格）：所有色块与文字是否落在同一套栅格基线与模数上
  - 自检 02（网格）：这一页能否指出唯一的对齐轴，而不是多处随意对齐
  - 自检 03（级差）：主次是否只靠字号倍数、粗细反差与留白距离建立
  - 自检 04（色彩）：红 / 黄 / 蓝是否只出现在关键焦点与分类锚点上
  - 自检 05（色彩）：三原色总面积是否控制在 10% 以内，而不是铺成装饰
  - 自检 06（去装饰）：边框、阴影、渐变与圆角是否都在服务信息，而非堆砌风格
  - 自检 07（去装饰）：每一条线、每一个圆角或色块，是否都能回答“它帮读者省了什么认知成本”
  - 注：7 项自检由简报第八节四条法则直接展开，用于 UI 界面与 PPT 页面评审

### Part 4: 速查与收束

#### Slide 11 - 一页速查：百年包豪斯

- **Audience move**: 从“刚听完” → 拥有一张可截图保存、会后快速检索的一页知识地图
- **Relationships**: `membership`（时间线、方法/作品/数据、当代法则三大板块构成一页速查）；`order`（每栏内部按时间或步骤排序）；`link`（历史事实 → 当代法则的迁移关系）
- **Composition**: 整页 #111111 深底，与内页形成章节级反转；三栏以深灰发丝线分隔，每栏顶部 01/02/03 编号用红/蓝/黄点色；巨型 14 年、9×、145 项、四条法则以白字与红黄蓝交替出现；无图片，纯信息架构
- **Title**: 把一百年，压缩成一页
- **Core message**: 1919 魏玛创校 → 1925 德绍 → 1932 柏林 → 1933 闭校；14 年、约 1,250 名学生、145 项授权原型、9 倍增长；网格、三原色、字号级差、去装饰四条法则直通今天
- **Content**:
  - 栏 01 时间线：1919 魏玛创校（格罗皮乌斯 · “艺术与技术的新统一”）；1925 德绍新校（玻璃幕墙校舍 / 瓦西里椅 / 无衬线实验）；1932 柏林（密斯 · “少即是多”）；1933 闭校（政治压力解散，师生流散全球）
  - 栏 02 方法与作品：同心课程 = Vorkurs → 7 大工坊 → Bau；四大原型 = 瓦西里椅 B3 / MT8 台灯 / 德绍校舍 / 通用字体与网格海报；数据 = 14 年 / 约 1,250 名学生 / 145 项授权原型 / 9× 增长
  - 栏 03 当代法则：01 网格先于装饰；02 三原色克制点睛（≤10%）；03 字号级差驱动层级；04 去掉一切不服务信息的装饰；迁移线：1919 包豪斯 → 1955 博朗/瑞士国际主义 → 2010–2026 数字设计系统（8pt 栅格 / Design Tokens / 语义色彩）
  - 页脚：WEIMAR · DESSAU · BERLIN / 1919–1933 → 2026

#### Slide 12 - 结语：少一点装饰，多一点秩序

- **Audience move**: 从“知识收获” → 被一句可带走的宣言与四步行动收束，准备把包豪斯带回下一张页面
- **Relationships**: `contrast`（白场宣言 × 黑场行动清单）；`order`（1919 → 2026；01 → 04 行动顺序）；`link`（百年历史收束为当下行动）
- **Composition**: 左侧 864px 纯白场以两行超大黑体宣言“少一点装饰，多一点秩序。”压阵，配 22px 收束段与细网格基线；右侧 416px 全高黑场承载 1919→2026、四条行动与最后一句“把包豪斯带回你的下一张页面”
- **Title**: 少一点装饰，多一点秩序
- **Core message**: 一百年前包豪斯把装饰减到最少，把结构、材料与信息放到最大；今天我们可以用同一套网格、三原色、字号级差与删除动作，把下一张页面做得更清楚
- **Content**:
  - 宣言：少一点装饰，多一点秩序。
  - 收束段：从魏玛工坊到你的下一张页面——先立网格，再用三原色点睛，让字号级差承担层级，删掉一切不服务信息的装饰
  - 右侧黑场：1919 → 2026；01 先立网格；02 用三原色点睛；03 让字号级差说话；04 删除不服务信息的装饰；把包豪斯带回你的下一张页面
  - 页脚：图像：Wikimedia Commons（公有领域）；MT8 台灯摄影：Casteniel / CC BY-SA 4.0；资料：专题简报《包豪斯百年》
- **Closing impact**: 以“少一点装饰，多一点秩序”作为可复述的最终 takeaway，并以右侧黑场四条行动形成 CTA；不是空泛的“谢谢聆听”

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`（`01_cover.md` … `12_closing.md`）
- **Content**: 中文完整演讲稿：每页包含开场钩子、口播解释、数据/关系串讲与过渡句；忠实使用简报事实与数字，补充演讲节奏、听众互动提示与自然过渡，不新增外部史实；按纯口播散文撰写，不写项目符号、舞台标签或时长标记
- **Total duration**: 约 16–18 分钟（12 页，平均每页 1.2–1.7 分钟）
- **Notes style**: 对话式讲解 + 教学设计，像在现场带着听众看海报，同时在关键节点给出可记录的短句
- **Presentation purpose**: 设计史专题分享（现场主讲人引导）并兼作会后查阅手册
