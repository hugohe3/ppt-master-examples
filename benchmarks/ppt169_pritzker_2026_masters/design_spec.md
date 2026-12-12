<!-- ppt-master-schema: design-spec/v1 -->
# 2026“普利兹克奖大师季”：8座新作，8种深耕 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 2026“普利兹克奖大师季”：8座新作，8种深耕 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 15 |
| Primary Language | zh-CN |
| Target Audience | 建筑与艺术设计爱好者、文化策划人、设计机构团队及关注全球当代建筑地标的读者；具备基本建筑美学鉴赏力，关注建筑师的长期哲思、材料建造创新以及建筑与城市/自然的关系 |
| Communication Intent | 系统梳理并深度赏析 2026 年集中揭幕的 8 座普利兹克奖大师新作，以“水岸文脉—结构共生—时间土地”三重策展脉络解码 9 位大师跨越 37 年代际的匠心深耕，让观众在赏析建筑实景的同时读懂“反网红、重坚守”的当代建筑精神 |
| Desired Audience Outcome | 观众能清晰记忆 8 座 2026 大师地标与对应普利兹克得主，理解各作品在在地转译、结构突破、新旧共生与气候顺应上的核心方法，并获得一份可留存查阅与分享的建筑画册级专题档案 |
| Core Message / Ask / Action | 2026 年亮相的 8 座普利兹克大师新作跨越水岸、都市与沙漠，证明所有传世建筑经典皆非转瞬即逝的网红奇观，而是对空间、自然、人文与时间长达数十年深耕的结晶 |
| Delivery Context | 混合场景：主讲人现场建筑沙龙/专题分享为主（约 12–15 分钟），兼顾会后读者独立翻阅与收藏传播 |
| Artifact Afterlife | 作为建筑美学专题画册与文化沙龙留档资料，支持会后独立查阅全景参数对照与二次分享 |
| Reading Mode | balanced |
| Content Strategy | Balanced default — 忠实保留原文全部 8 座建筑事实、获奖年份、开馆时间、造价/尺度参数、建筑师理念与摄影署名，重构为“全景导览—三大策展篇章—全景档案—结语”的画册叙事，剔除文末无关图书推销广告 |
| Design Style | 建筑专刊画册（Architectural Monograph Gallery）— 融合 `showcase` 视觉引领节奏与 `narrative` 三幕策展弧线，以 `photo-editorial` 摄影主导构图与 `editorial` 杂志细线网格为骨，暖雪花石膏纸底配深画廊炭黑幕间转换与赤陶建筑标注色，依托真实建筑实景摄影、定制建筑几何裁切视口及色调派生底版营造博物馆图录质感 |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — final Stage-2 proactive policy |
| Custom Animations | enabled — final Stage-2 proactive policy |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-10 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | Top 44 px, Bottom 40 px, Left/Right 56 px (full-bleed photography may extend to canvas edge) |
| Content Area | 1168 × 636 px safe text zone |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: showcase, narrative
- **Mode Behavior**: Combine showcase's visual-led architectural presence and rhythmic build-and-release pacing with narrative's three-act curatorial arc (regional water & historical memory → structural boundary-breaking & urban coexistence → twenty-year devotion & earth-rooted climate wisdom), opening with a quantitative generational panorama and closing with a reference dossier and reflective synthesis.
- **Visual style**: custom
- **Visual Style References**: photo-editorial, editorial
- **Visual Style Behavior**: Museum-monograph architectural editorial combining photo-editorial full-bleed and shaped photographic plates (architectural arch, elliptical amphitheatre, diagonal tension-blade, faceted polygon, and stepped apertures paired with tonal before/after and archival derivatives) with editorial magazine columns, hairline architectural rules, oversized serif exhibition numerals, disciplined negative space, and flat-to-scrim elevation with zero decorative drop shadows on cards.
- **Theme**: 建筑专刊画册 — 跨页延续一根赤陶色建筑基准细线与高位 serif 展品编号体系（`01`–`08` / `ACT I`–`III`），在亮色雪花石膏纸底与深炭黑幕间/纪念页之间形成展厅明暗呼吸
- **Tone**: 克制、诗意、理性深邃、博物馆图录质感

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F6F3EE | 暖雪花石膏纸主画布（日间展厅与杂志正文底色） |
| Secondary background | #EAE4DA | 温润石灰石/清水混凝土浅灰面（侧栏、信息带、底栏衬底） |
| Primary | #1C1B19 | 深画廊炭黑（封面/第二幕/盖里纪念页/封底主底色，以及亮底页核心标题主色） |
| Accent | #B55436 | 窑变赤陶/夯土砖红（展品编号、建筑基准细线、关键参数与图表强调色） |
| Secondary accent | #4A6173 | 建筑蓝图青灰（水岸/结构/对比标签与图表辅助系列色） |
| Body text | #2B2926 | 高对比度暖炭墨正文（在 `#F6F3EE` 上对比度 > 12:1） |
| Secondary text | #666058 | 建筑石墨灰（摄影署名、图注、页眉页脚与辅助注释） |
| Divider | #D6CEC2 | 建筑细线分割符、表格横线与相框轮廓线 |
| Surface | #FFFFFF | 纯净白底卡垫（数据面板、表格抬升面与模型底衬） |
| Scrim | #141311 | 满幅摄影文字叠加区的定向渐隐遮罩色 |
| Grid | #E2DBD0 | 极浅建筑比例网格线与图表辅助刻度线 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Architectural editorial serif with lining figures | SimSun | Cambria | serif |
| Body | Clean legible modernist humanist sans | Microsoft YaHei | Segoe UI | sans-serif |
| Display | Oversized exhibition serif for chapter numerals & hero figures | SimSun | Cambria | serif |
| Annotation | Technical drawing-ledger sans/mono for credits, dates & metrics | Microsoft YaHei | Consolas | monospace |

- **Title stack**: SimSun, Cambria, serif
- **Body stack**: Microsoft YaHei, Segoe UI, sans-serif
- **Display stack**: SimSun, Cambria, serif
- **Annotation stack**: Microsoft YaHei, Consolas, monospace
- **Role rationale**: `Display` ensures oversized numerals (`01`–`08`, `920m`, `37年`, `20年`) inherit Cambria's lining-figure serif geometry rather than body sans; `Annotation` gives architectural dates, metric units, and photography credits a crisp drawing-index register via Consolas.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Hero numeral | 64 |
| Cover title | 54 |
| Chapter title | 46 |
| Title | 36 |
| Subtitle | 26 |
| Lead | 24 |
| Body | 22 |
| Annotation | 16 |
| Footnote | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 视觉主图或核心数据率先捕获视线，随后通过赤陶展品编号与衬线主标题定调，再落入精炼的三点结构化解读与摄影署名注脚
- **Composition tendency**: 拒绝机械等分卡片网格；以非对称杂志双栏、跨边缘摄影视口、竖向建筑缝隙构图、全景地平线长带与明暗双色调对比呼应每座建筑自身的空间原型
- **Cross-page continuity**: 顶部纤细建筑眉标（篇章名称 + 大师获奖年份/作品编号）与赤陶 2px 建筑基准线跨页延续，成为 Morph 转场与展厅导视线索
- **Spacing posture**: 随页面节奏动态切换——`anchor` 与 `breathing` 页保持大面积留白与满幅视觉呼吸，`dense` 页依托清晰栏栅与细线隔断容纳多图与建筑参数
- **Spacing anchors**: Page margin 56 px, block gap 24 px, column gutter 28 px, corner radius 0 px (architectural sharp corners; shaped apertures use explicit geometry), body leading 1.45

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/building-arch | 建筑原型、门廊与空间营造主题标注 |
| tabler-outline/building-bridge | 跨度工程与桥梁结构参数标注 |
| tabler-outline/map-pin | 建筑所在城市与地理坐标标注 |
| tabler-outline/calendar | 普利兹克获奖年份与 2026 揭幕时间标注 |
| tabler-outline/award | 普利兹克奖荣誉与大师身份标识 |
| tabler-outline/compass | 策展维度、规划方向与空间秩序标注 |
| tabler-outline/ruler-2 | 建筑面积、长度与造价尺度参数标注 |
| tabler-outline/wind | 自然通风、气候适应与零空调生态设计标注 |
| tabler-outline/sun | 自然采光、光影留白与沙漠日照遮阳标注 |
| tabler-outline/clock | 二十年打磨周期与跨代际时间深耕标注 |
| tabler-outline/layers-intersect | 新旧建筑共生、材质交融与立体空间层叠标注 |
| tabler-outline/eye | 观展、观景、观城与步行视线体验标注 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | chart | horizontal_bar_chart | 对比 9 位（组）普利兹克得主自获奖年份（1989–2023）至 2026 新作揭幕的深耕跨度（年），揭示 37 年代际同框的历史纵深 |
| P14 | table | record_table | 汇总 2026 普利兹克大师季 8 座新作的建筑师、获奖年、城市、揭幕时间、核心材料原型与关键参数，提供一页式全景档案对照 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 640_19_darkplate.jpg | 1080x608 | 1.78 | 封面与结语深炭暗调建筑肌理底版 | Photo | Full-bleed darkened atmospheric architectural plate behind cover and closing typography | adaptive | user | Existing | Derived from 640_19.jpg; treatment=brightness 0.36, desaturate 0.62, blur 3; moody architectural backdrop preserving horizon quietness for dark gallery cover and epilogue | none | hero_page |
| 640_2_mist.jpg | 685x514 | 1.33 | 第一幕篇章页屋顶水面淡雅雾化底版 | Photo | Soft desaturated luminous water-reflection canvas framing Chapter 1 divider | adaptive | user | Existing | Derived from 640_2.jpg; treatment=desaturate 0.72, brightness 1.24, blur 4; quiet pale architectural water mist for light chapter transition | none | local |
| 640_8_slate.jpg | 960x640 | 1.50 | 第二幕篇章页蓝图青灰桥塔双色调底版 | Photo | Blueprint-slate duotone structural backdrop behind Chapter 2 tension divider | adaptive | user | Existing | Derived from 640_8.jpg; treatment=duotone #1C232B #4A6173, brightness 0.68, blur 2; deep structural slate tone signaling shift to engineering daring | none | local |
| 640_5.png | 800x533 | 1.50 | 古罗马圆形剧场原图（仅作色调派生母源） | Source | Source plate feeding archival monochrome derivative 640_5_mono.jpg | adaptive | user | Existing | Ancient Roman amphitheatre architectural archetype (unsplash) | none | local |
| 640_5_mono.jpg | 800x533 | 1.50 | P06 古罗马剧场历史原型暖棕黑白档案图 | Photo | Elliptical stadium-pill aperture juxtaposing monochrome antiquity against 2026 color arena | adaptive | user | Existing | Derived from 640_5.png; treatment=duotone #3B3530 #EFE9E0, contrast 1.12; warm archival sepia-monochrome rendering encoding historical archetype | none | local |
| 640_12.png | 1080x809 | 1.33 | 纽约新美术馆扩建前原图（仅作对比派生母源） | Source | Source plate feeding desaturated before-state derivative 640_12_before.jpg | adaptive | user | Existing | New Museum Bowery streetscape before OMA expansion (OMA, photo Dean Kaufman) | none | local |
| 640_12_before.jpg | 1080x809 | 1.33 | P09 纽约新美术馆扩建前去饱和度历史街景 | Photo | Left half of architectural Before/After tonal split comparing 2007 SANAA building to 2026 wing | adaptive | user | Existing | Derived from 640_12.png; treatment=desaturate 0.85, contrast 1.08; muted archival tone visually coding the pre-expansion state | none | local |
| 640.jpg | 1080x810 | 1.33 | P01 封面视口及 P04 苏州H+美术馆临河外观主图 | Photo | Asymmetric gallery hero frame with stepped architectural corner and concrete rhythm | adaptive | user | Existing | 临河而立的苏州H+美术馆外观（图源：H+美术馆） | none | hero_page |
| 640_1.jpg | 667x937 | 0.71 | P04 苏州H+美术馆竖向内部光影空间 | Photo | Tall vertical architectural slit frame echoing concrete light-well depth | adaptive | user | Existing | 苏州H+美术馆清水混凝土内部空间（图源：H+美术馆） | none | local |
| 640_2.jpg | 685x514 | 1.33 | P04 苏州H+美术馆屋顶水面镜池细节 | Photo | Horizontal recessed rooftop-water inset anchoring bottom-right narrative closure | adaptive | user | Existing | 苏州H+美术馆屋顶以水为主题的空间（图源：H+美术馆） | none | local |
| 640_10.jpg | 1080x652 | 1.66 | P05 上海嘉艺术苏州河畔宽幅全景外观 | Photo | Wide upper-right architectural horizon band showing riverfront urban context | adaptive | user | Existing | 上海嘉艺术苏州河畔外观全景（图源：Foster + Partners） | none | local |
| 640_11.jpg | 1080x1368 | 0.79 | P05 上海嘉艺术竖向钢铁花瓣主立面 | Photo | Tall arched-petal shaped aperture echoing organic steel-petal elevation growth | adaptive | user | Existing | 上海嘉艺术有机生长钢铁花瓣立面（图源：Foster + Partners） | none | hero_page |
| 640_3.jpg | 1080x810 | 1.33 | P06 米兰圣朱利亚冰球馆主外观 | Photo | Primary color oval-arena plate paired beside monochrome Roman amphitheatre | adaptive | user | Existing | 米兰圣朱利亚冰球馆外部实景（图源：David Chipperfield Architects） | none | local |
| 640_4.jpg | 640x400 | 1.60 | P06 米兰圣朱利亚冰球馆整体鸟瞰效果图 | Photo | Compact calibrated aerial inset illustrating elliptical stadium footprint (kept within native pixel density) | adaptive | user | Existing | 米兰圣朱利亚冰球馆整体效果图（图源：David Chipperfield Architects） | none | local |
| 640_6.jpg | 1024x1365 | 0.75 | P06 米兰圣朱利亚冰球馆竖向金属环带立面细节 | Photo | Tall right-edge architectural elevation column highlighting three metallic rings and glass clerestory | adaptive | user | Existing | 米兰圣朱利亚冰球馆三道金属环带与玻璃腰线立面（图源：David Chipperfield Architects） | none | local |
| 640_7.jpg | 960x640 | 1.50 | P01 封面视口及 P08 淡江大桥主视觉横跨图 | Photo | Dramatic diagonal tension-blade clipped hero canvas echoing single-pylon cable geometry with dusk scrim | adaptive | user | Existing | 淡江大桥横跨淡水河口主视觉（图源：Zaha Hadid Architects，摄影：Paddy Chao） | none | hero_page |
| 640_8.jpg | 960x640 | 1.50 | P08 淡江大桥结构概览工程图 | Photo | Calibrated engineering ledger inset detailing asymmetric single-tower cable-stay geometry | adaptive | user | Existing | 淡江大桥结构概览（图源：Zaha Hadid Architects，摄影：Paddy Chao） | none | local |
| 640_9.jpg | 831x554 | 1.50 | P08 淡江大桥流动态势远景图 | Photo | Paired horizon inset reinforcing graceful dancer-like river silhouette | adaptive | user | Existing | 淡江大桥全景姿态（图源：Zaha Hadid Architects，摄影：Paddy Chao） | none | local |
| 640_13.jpg | 1080x921 | 1.17 | P09 纽约新美术馆扩建后实景街景 | Photo | Vivid full-color right half of Before/After split celebrating OMA new wing symbiosis | adaptive | user | Existing | 纽约新美术馆扩建后街景（图源：OMA，摄影：Jason O'Rear） | none | hero_page |
| 640_14.jpg | 1080x608 | 1.78 | P09 纽约新美术馆体块关系模型图 | Photo | Uncropped full-visibility architectural massing model plate in clean frame | no-crop | user | Existing | 纽约新美术馆新旧体块模型（图源：OMA） | none | local |
| 640_15.jpg | 1080x896 | 1.21 | P09 纽约新美术馆通透内部展厅 | Photo | Luminous gallery interior inset demonstrating porous street-to-art threshold | adaptive | user | Existing | 纽约新美术馆内部空间（图源：OMA，摄影：Jason O'Rear） | none | local |
| 640_16.jpg | 1080x720 | 1.50 | P10 第三幕横向切片及 P11 LACMA 外观实景 | Photo | Grounded concrete pavilion facade beneath horizontal Wilshire floating ark | adaptive | user | Existing | 洛杉矶LACMA大卫·格芬画廊外观（图源：Archdaily，摄影：Iwan Baan） | none | local |
| 640_17.jpg | 1080x608 | 1.78 | P11 LACMA 横跨威尔希尔大道全景主图 | Photo | Full-width panoramic horizontal ribbon echoing the floating concrete ark bridging Wilshire Blvd | adaptive | user | Existing | 洛杉矶LACMA大卫·格芬画廊全景（图源：Archdaily，摄影：Iwan Baan） | none | hero_page |
| 640_18.jpg | 1080x720 | 1.50 | P11 LACMA 环绕玻璃窗内部展厅 | Photo | Serene daylight interior plate paired beside architectural scale dossier | adaptive | user | Existing | 洛杉矶LACMA大卫·格芬画廊内部（图源：Archdaily，摄影：Iwan Baan） | none | local |
| 640_19.jpg | 1080x608 | 1.78 | P12 阿布扎比古根海姆博物馆沙漠主透视图 | Photo | Faceted deconstructivist polygonal clipped hero canvas on dark memorial ground | adaptive | user | Existing | 阿布扎比古根海姆博物馆主效果图（图源：Gehry Partners） | none | hero_page |
| 640_20.jpg | 1080x607 | 1.78 | P12 阿布扎比古根海姆博物馆光影立面视角 | Photo | Secondary angular chamfered plate capturing shifting desert sunlight on metal folds | adaptive | user | Existing | 阿布扎比古根海姆博物馆立面光影效果图（图源：Gehry Partners） | none | local |
| 640_21.jpg | 1000x1000 | 1.00 | P12 阿布扎比古根海姆博物馆体块碰撞特写 | Photo | Chamfered diamond/octagonal geometric detail framing colliding volumes | adaptive | user | Existing | 阿布扎比古根海姆博物馆体块特写效果图（图源：Gehry Partners） | none | local |
| 640_22.jpg | 818x546 | 1.50 | P13 塞内加尔歌德学院夯土砖屏风外观 | Photo | Sunlit warm terracotta-toned exterior plate anchored against alabaster paper field | adaptive | user | Existing | 塞内加尔歌德学院外观（图源：Archdaily，摄影：Iwan Baan） | none | local |
| 640_23.jpg | 630x944 | 0.67 | P13 塞内加尔歌德学院竖向院落与猴面包树 | Photo | Tall vertical portrait aperture paired with pierced-brick geometric screen motif | adaptive | user | Existing | 塞内加尔歌德学院核心院落与建筑立面（图源：Archdaily，摄影：Iwan Baan） | none | hero_page |
| 640_24.jpg | 980x654 | 1.50 | P13 塞内加尔歌德学院自然通风内部空间 | Photo | Warm community interior inset closing the architectural journey on human warmth | adaptive | user | Existing | 塞内加尔歌德学院内部空间（图源：Archdaily，摄影：Iwan Baan） | none | local |

## IX. Content Outline

### Part 0: 序幕与全景导览

#### Slide 01 - 封面：2026“普利兹克奖大师季”

- **Audience move**: 从日常快餐式“网红地标”印象 → 进入沉静、庄重、充满时间厚度的世界顶级建筑专刊语境
- **Relationships**: 主题命题与空间跨度（苏州河畔 → 沙漠腹地）及核心视角（8座新作 · 8种深耕）构成总领与定调关系
- **Cover impact**: Binding hook — “8座新作，8种深耕：从苏州河畔到沙漠腹地，读懂顶级建筑师的思考与坚守”；Composition Reference — 深炭黑画廊底版叠加微雾化古根海姆暗调肌理（`640_19_darkplate.jpg`），右侧以双建筑几何视口拼映苏州H+美术馆（`640.jpg`）与淡江大桥（`640_7.jpg`），左侧大号衬线主标题配赤陶基准线与画册刊头元数据
- **Title**: 2026“普利兹克奖大师季”：8座新作，8种深耕
- **Core message**: 一批普利兹克奖大师新作于 2026 年集中揭幕，以岁月沉淀的匠心回应时代浮躁
- **Content**:
  - 刊头眉标：`2026 ARCHITECTURE MONOGRAPH · PRITZKER LAUREATES SEASON`
  - 主标题：`2026“普利兹克奖大师季”` / 副主标题：`8座新作，8种深耕`
  - 导语：从苏州河畔到沙漠腹地，读懂顶级建筑师的思考与坚守
  - 核心摘要注记：涵盖 1989–2023 年 9 位（组）普利兹克奖得主 · 亚洲 / 欧洲 / 美洲 / 非洲 / 中东 · 来源：凤凰空间（文/孙琬童）
- **Images**: `640_19_darkplate.jpg`（暗调全幅氛围底版）、`640.jpg` 与 `640_7.jpg`（右侧东西方水岸建筑双几何视口，呈现江南混凝土与现代斜拉桥的张力呼应）
- **Motion suggestion**: 暗调底版与赤陶基准线先静谧铺陈，主标题逐行浮现后右侧双建筑视口错落推入；赤陶基准线作为 Morph 线索延续至 P02

#### Slide 02 - 全景导览：37 年普利兹克代际同框与三大策展脉络

- **Audience move**: 模糊感知“很多大师今年有新作品” → 建立清晰的 37 年代际纵深坐标，并掌握全篇三大策展主线
- **Relationships**: 左侧 9 位得主获奖年至 2026 落成的历时跨度构成有序数值对比（order/comparison）；右侧三大篇章（水岸文脉 / 结构共生 / 时间土地）构成对 8 座作品的平行归类（membership）
- **Composition**: Reference — 亮色雪花石膏画布左右 62:38 非对称杂志版式；左侧承载原生水平条形图呈现 1989–2023 代际跨度，右侧以细线分隔三大策展篇章导览卡片与核心洞察
- **Title**: 跨越 37 年代际同框：为什么 2026 是“普利兹克大师季”
- **Core message**: 从 1989 年得主盖里的收官遗作到 2023 年得主奇普菲尔德的冬奥新馆，9 位（组）大师以不同代际的长期主义在同一年度交汇
- **Content**:
  - 数据洞察：9 位（组）得主获奖年份横跨 1989–2023（37 年跨度）；最漫长单项目打磨耗时 20 年（LACMA / 阿布扎比古根海姆）
  - 原生水平条形图（获奖年至 2026 落成跨度）：弗兰克·盖里(1989) 37年 · 安藤忠雄(1995) 31年 · 诺曼·福斯特(1999) 27年 · 雷姆·库哈斯/OMA(2000) 26年 · 扎哈·哈迪德(2004) 22年 · 彼得·卒姆托(2009) 17年 · SANAA(2010) 16年 · 弗朗西斯·凯雷(2022) 4年 · 戴卫·奇普菲尔德(2023) 3年
  - 第一幕·水岸与历史转译：苏州H+美术馆 / 上海嘉艺术 / 米兰圣朱利亚冰球馆
  - 第二幕·结构突破与新旧共生：淡江大桥 / 纽约新美术馆扩建
  - 第三幕·时间容器与土地坚守：洛杉矶LACMA / 阿布扎比古根海姆 / 塞内加尔歌德学院
- **Visualization**: `pritzker-span-chart` (`chart/horizontal_bar_chart`) — 九位（组）普利兹克得主获奖年份至 2026 新作揭幕的深耕跨度（单位：年，数值均由 2026 减原文获奖年份精确计算）
- **Native-ready**: `pritzker-span-chart=yes`
- **Motion suggestion**: 左侧跨度条形图配合主标稳步入场，随后右侧三大策展篇章按 I→II→III 顺序渐次点亮，建立全篇导航预期

### Part 1: 第一幕 · 水岸与历史的转译

#### Slide 03 - 第一幕导言：水岸与历史的现代转译

- **Audience move**: 完成宏观导览 → 沉入“水、光、园林与古典原型”的静谧氛围，准备品鉴前三座与水岸或历史文脉对话的作品
- **Relationships**: 第一幕命题与下辖三座建筑（苏州H+、上海嘉艺术、米兰冰球馆）构成父子统领关系（parent）
- **Composition**: Reference — 柔和亮调篇章过渡页，以去饱和淡雅屋顶水面底版（`640_2_mist.jpg`）铺设柔和光感，左侧大号衬线 `01` 与赤陶细线引导中文篇章题，右侧简洁列出本幕三座作品坐标
- **Title**: 第一幕 · 水岸与历史的现代转译
- **Core message**: 当顶级建筑师面对江南古城、苏州河畔与古罗马历史原型，他们不复制旧符号，而是转译空间秩序与步行体验
- **Content**:
  - 篇章序数：`ACT I / 01`
  - 篇章副题：从江南立体园林到古罗马圆形剧场，传统在当代材质中重获新生
  - 收录作品：01 安藤忠雄·苏州H+美术馆（2026.01）· 02 诺曼·福斯特·上海嘉艺术（2026.04）· 03 戴卫·奇普菲尔德·米兰圣朱利亚冰球馆（2026冬奥）
- **Images**: `640_2_mist.jpg`（淡雅水面雾化全幅底版，右侧叠加微透纸白渐层保持文字清朗）
- **Motion suggestion**: 大号衬线序数 `01` 与赤陶长线平滑展开，三座作品坐标条目随后依次淡入

#### Slide 04 - 01 安藤忠雄 · 苏州H+美术馆：在江南园林里写一首混凝土诗

- **Audience move**: 认识“安藤忠雄 = 清水混凝土”的刻板印象 → 理解其如何将江南园林的“立体回游、水与光”转译为纯粹的现代建筑构建方式
- **Relationships**: 空间叙事（城市穿行 → 建筑内部回游 → 屋顶水面与天空）构成递进序列（order）；混凝土冷峻与光线温柔、几何秩序与园林自由构成张力对照（contrast）
- **Composition**: Reference — 左侧建筑档案文字与三段空间叙事轴，右侧三图错落画册组合：主图临河外观（`640.jpg`）呈切角宽画幅，中栏竖向光影缝隙视口置入内部空间（`640_1.jpg`），右下横幅镜池视口呼应屋顶水面（`640_2.jpg`）
- **Title**: 苏州H+美术馆：在江南园林里写一首混凝土诗
- **Core message**: 安藤忠雄以“立体园林—回游性”取代形式仿古，在苏州上塘河畔让冷峻清水混凝土承载东方光影与水的时间感
- **Content**:
  - 建筑档案：1995年普利兹克奖得主 · 安藤忠雄 · 2026年1月开馆 · 苏州姑苏区上塘河畔
  - 核心理念：“立体园林—回游性”——不流于形式仿古，而是将“有限空间造深度、步行视线体验、以水与光传递时间”作为构建方式
  - 完整空间叙事：穿行古城城市肌理 → 步入清水混凝土静谧回游展厅 → 最终抵达以水为主题的屋顶场所，面向天空与水面
  - 美学对话：混凝土冷峻 × 光线温柔，几何秩序 × 园林自由，诠释“让建筑归于自然，让艺术治愈人心”
  - 图源标注：临河外观 / 内部空间 / 屋顶水面（图源：H+美术馆）
- **Images**: `640.jpg`（临河外景主图）、`640_1.jpg`（竖向内部空间缝隙构图）、`640_2.jpg`（屋顶水面横向镜池副图）——三图按“外—内—顶”步行游线排布
- **Motion suggestion**: 主外观图与建筑档案先定场，随后竖向内部图与屋顶水面图按“城市→入馆→登顶见水”的游线顺序依次呈现

#### Slide 05 - 02 诺曼·福斯特 · 上海嘉艺术：苏州河畔绽放的钢铁花瓣

- **Audience move**: 将美术馆默认为封闭“白盒子” → 感受高技派建筑如何以有机生长的钢铁花瓣打开城市与河畔的公共视野
- **Relationships**: 有机建筑形式（“由内而外”钢铁花瓣）与三重空间体验（观展 / 观景 / 观城）构成因果与递进放大关系（link/order）
- **Composition**: Reference — 左侧高耸弧顶花瓣裁切视口置入竖向立面主图（`640_11.jpg`），直观呼应“向天空延展的钢铁花瓣”；右上方宽幅河畔全景（`640_10.jpg`），右下方以细线并列呈现“观展—观景—观城”三重体验与人文结语
- **Title**: 上海嘉艺术：苏州河畔绽放的钢铁花瓣
- **Core message**: 诺曼·福斯特以“由内而外”生长的有机钢铁花瓣打破传统白盒子，让高技派结构外壳包裹古典人文与河畔城景
- **Content**:
  - 建筑档案：1999年普利兹克奖得主 · 诺曼·福斯特（Foster + Partners）· 2026年4月揭幕 · 上海普陀区苏州河畔（“普陀新地标”）
  - 有机形态突破：摒弃封闭“白盒子”，模拟花朵扎根地面、向天空延展的生长轨迹，将结构美学直接绽放为舒展花瓣立面
  - 三重空间体验：观展（引入自然采光激活展品）· 观景（最大化引入苏州河畔水景）· 观城（打破室内边界融入都市天际）
  - 哲学内核：在高技派美学外壳之下，思考古典人文精神如何借由现代材料重获新生
  - 图源标注：上海嘉艺术外观全景及立面特写（图源：Foster + Partners）
- **Images**: `640_11.jpg`（左侧高耸弧顶花瓣裁切立面主图）、`640_10.jpg`（右上宽幅苏州河畔外观图）——竖向仰望与横向河景互补
- **Motion suggestion**: 左侧弧顶花瓣立面向上舒展入场，随后右上全景与“观展·观景·观城”三阶要点渐次浮现

#### Slide 06 - 03 戴卫·奇普菲尔德 · 米兰圣朱利亚冰球馆：千年罗马竞技场的现代回响

- **Audience move**: 认为奥运体育场馆必须靠夸张异形博眼球 → 认同以极致克制、均衡比例与历史原型转译成就恒久公共建筑的力量
- **Relationships**: 古罗马圆形剧场原型（历史）与 2026 米兰椭圆形冰球馆（当代）构成跨千年映射对比（contrast/link）；立面三要素（金属环带 + 玻璃腰线 + LED动态屏）构成整体与局部构成关系（membership）
- **Composition**: Reference — 上方构建“古今椭圆形对话轴”：左侧暖棕黑白椭圆裁切视口呈现古罗马剧场（`640_5_mono.jpg`），以细线箭头直连中央全彩冰球馆外观（`640_3.jpg`）；最右侧满高竖幅立面细节（`640_6.jpg`）展示三道金属环带韵律；左下置入尺度克制的鸟瞰全景（`640_4.jpg`）与核心参数
- **Title**: 米兰圣朱利亚冰球馆：千年罗马竞技场的现代回响
- **Core message**: 戴卫·奇普菲尔德以极致克制的椭圆形秩序重塑 2026 冬奥唯一新建永久场馆，让千年古罗马剧场原型融入当代城市生活
- **Content**:
  - 建筑档案：2023年普利兹克奖得主 · 戴卫·奇普菲尔德 · 2026米兰-科尔蒂纳丹佩佐冬奥会唯一新建永久场馆 · 容纳 16,000 名观众
  - 历史原型转译：椭圆形平面直接呼应米兰古罗马圆形剧场经典形态，摒弃夸张炫技，以规整结构、温润材质与均衡比例定义公共建筑
  - 三层动态立面：环绕三道金属环带 + 层间嵌入通透玻璃腰线 + LED 灯带将立面转化为城市尺度动态屏幕，消解大型场馆厚重感
  - 多元永续价值：超越冬奥赛事本身，赛后长久服务大型赛事、公众运动与文化展演，真正融入城市公共生活
  - 图源标注：场馆外景/整体/立面（图源：David Chipperfield Architects）· 古罗马剧场原型（图源：unsplash，暖棕单色处理）
- **Images**: `640_5_mono.jpg`（黑白椭圆原型图）、`640_3.jpg`（全彩场馆主图）、`640_6.jpg`（右侧竖幅环带立面细节）、`640_4.jpg`（左下精巧鸟瞰小图，宽度控制在原生分辨率安全区内）
- **Motion suggestion**: 先呈现黑白椭圆古罗马剧场原型，连线向右点亮全彩现代冰球馆与右侧环带立面，强化“千年回响”的视觉因果

### Part 2: 第二幕 · 突破边界的结构与共生

#### Slide 07 - 第二幕导言：突破边界的结构与都市共生

- **Audience move**: 走出第一幕温润的亮色调水岸与历史秩序 → 进入深青灰工程张力氛围，切换至结构极限实验与都市新旧碰撞的高能篇章
- **Relationships**: 第二幕核心命题统领两座先锋突破作品（淡江大桥、纽约新美术馆扩建）（parent）
- **Composition**: Reference — 深蓝图炭黑节奏重置页，铺设蓝图青灰双色调大桥结构底版（`640_8_slate.jpg`）配斜向细线张力构图，左侧亮白大号 `02` 与中文篇章题，右侧两座作品坐标与核心张力关键词
- **Title**: 第二幕 · 突破边界的结构与共生
- **Core message**: 当大师挑战力学极限与百年艺术街区边界，建筑不再是静止体块，而是跨越江河的流动张力与新旧对话的开放界面
- **Content**:
  - 篇章序数：`ACT II / 02`
  - 篇章副题：单塔斜拉的力学诗篇，与两位普利兹克得主跨越十六年的同台对话
  - 收录作品：04 扎哈·哈迪德遗作·淡江大桥（2026.05.12 通车）· 05 OMA × SANAA·纽约新美术馆扩建（2026.03.21 开放）
- **Images**: `640_8_slate.jpg`（蓝图青灰双色调大桥结构全幅底版）
- **Motion suggestion**: 深色蓝图底版平滑切入，斜向细线如拉索般划出后亮出序数 `02` 与两座先锋作品导览

#### Slide 08 - 04 扎哈·哈迪德遗作 · 淡江大桥：跨越江河的流动态势

- **Audience move**: 习惯传统对称桥梁的刻板工程印象 → 被 920 米单塔不对称斜拉桥的极致张力与近乎 100% 理想还原度震撼
- **Relationships**: 核心工程数据（920m / 全球最长单塔不对称跨度 / 近100%还原度）与桥梁流动态势构成视觉互证（link）
- **Composition**: Reference — 低文字、高冲击 `breathing` 视觉主舞台：上半至右部以斜切张力视口满幅展示淡江大桥跨江主图（`640_7.jpg`）并叠合暗色江岸渐隐遮罩，左上部托出大号 `920m` 英雄数字与凝练标题；底栏齐整嵌置结构概览（`640_8.jpg`）与远景姿态（`640_9.jpg`）双图谱及精炼评述
- **Title**: 淡江大桥：跨越江河的流动态势
- **Core message**: 扎哈·哈迪德遗作以 920 米全球最长单塔不对称斜拉跨度与近乎 100% 还原度，将硬朗基建升华为淡水河口翩翩起舞的艺术地标
- **Content**:
  - 建筑档案：2004年普利兹克奖得主 · 扎哈·哈迪德（Zaha Hadid Architects）· 2026年5月12日正式通车 · 淡水河口
  - 核心尺度：`920m` 全长 · 全球同类型跨度最长单塔不对称斜拉桥 · 近乎 `100%` 设计还原度
  - 设计精髓：宛若翩翩舞者横跨河口，流畅解构曲线打破传统桥梁刻板形态；历经多轮技术攻坚，让近乎理想化的前卫构想落地成真
  - 大师余韵：硬朗工程力学与柔和线条激情碰撞，大师虽逝，其永不设限、突破边界的建筑思想仍在江河之上延续生命
  - 图源标注：淡江大桥主景、结构概览与全景（图源：Zaha Hadid Architects，摄影：Paddy Chao）
- **Images**: `640_7.jpg`（斜切张力主视觉大图）、`640_8.jpg`（左下结构概览）、`640_9.jpg`（右下河口远景）——主辅配合突出斜拉张力
- **Motion suggestion**: 主桥斜切画幅沿拉索方向舒展显现，`920m` 英雄数字率先聚焦，随后底部两幅工程辅图与简短铭文沉稳落位

#### Slide 09 - 05 OMA × SANAA · 纽约新美术馆扩建：双强联动，新旧艺术共生

- **Audience move**: 担忧地标级旧馆扩建会出现风格割裂 → 看懂 OMA 先锋解构如何与 SANAA 轻盈通透无缝缝合，打开街区与当代艺术的边界
- **Relationships**: 扩建前原主楼（SANAA, 2010得主）与扩建后新翼（OMA, 2000得主）构成鲜明新旧对比与共生对话（contrast/overlap）；体块模型与内部展厅验证其空间开放逻辑（link）
- **Composition**: Reference — 上半区构建标志性 **BEFORE / AFTER 色调对比双联画**：左幅去饱和灰调街景（`640_12_before.jpg`）标注 `BEFORE · SANAA 原主楼`，中置赤陶对比分割线，右幅全彩实景（`640_13.jpg`）标注 `2026 · OMA 新翼共生`；下半区左侧呈现核心造价/面积与设计评述，右侧并置完整无裁切体块模型（`640_14.jpg`）与通透内部展厅（`640_15.jpg`）
- **Title**: 纽约新美术馆扩建：双强联动，新旧艺术共生
- **Core message**: 两位普利兹克得主雷姆·库哈斯（OMA）与妹岛和世/西泽立卫（SANAA）罕见同台，以 8,200 万美元新翼实现当代艺术空间的开放迭代
- **Content**:
  - 建筑档案：2000年得主 OMA（雷姆·库哈斯）× 2010年得主 SANAA（妹岛和世、西泽立卫）· 2026年3月21日开放 · 纽约
  - 关键参数：耗资 `8,200万美元` · 新增面积 `60,000平方英尺`（约 `5,574㎡`）
  - 双强碰撞：OMA 先锋解构思维与 SANAA 轻盈通透美学无缝衔接，摒弃传统美术馆封闭格局，以通透立面与错落布局让城市街景与艺术空间相互渗透
  - 当代启示：新旧共生、传统与先锋对话，生动诠释当代建筑“迭代更新、兼容并蓄”的发展逻辑
  - 图源标注：扩建前街景（OMA，摄影：Dean Kaufman，去饱和处理）· 扩建后及内部（OMA，摄影：Jason O'Rear）· 体块模型（OMA）
- **Images**: `640_12_before.jpg`（去饱和扩建前街景）与 `640_13.jpg`（全彩扩建后街景）组成直观前后对比；`640_14.jpg`（完整无裁切体块模型）与 `640_15.jpg`（通透展厅内部）构成下方空间佐证
- **Motion suggestion**: 先亮出灰调扩建前街景，随即以赤陶中轴展开全彩扩建后新貌，下方体块模型与展厅实景同步跟进验证空间渗透逻辑

### Part 3: 第三幕 · 二十年深耕与土地的回响

#### Slide 10 - 第三幕导言：二十年深耕与土地的回响

- **Audience move**: 从都市先锋的锋利节奏回归沉静 → 准备迎接最富时间厚度与人文温度的三座收官压轴之作
- **Relationships**: 第三幕命题统领卒姆托、盖里与凯雷三座代表“长期主义与本土共生”的作品（parent）
- **Composition**: Reference — 回归暖雪花石膏纸底，横向水平建筑条带嵌入 LACMA 清水混凝土建筑局部切片（`640_16.jpg`），上方大号 `03` 与赤陶细线导引篇章题，下方平铺三座收官作品的年份跨度与地域坐标（洛杉矶 · 阿布扎比 · 达喀尔）
- **Title**: 第三幕 · 二十年深耕与土地的回响
- **Core message**: 二十年磨一剑的诗意耐心、一生创意的沙漠绝唱，与回归夯土和猴面包树的社区温情，共同勾勒建筑的终极尊严
- **Content**:
  - 篇章序数：`ACT III / 03`
  - 篇章副题：耗时二十年对抗时代浮躁，让建筑成为场所的诗意容器与土地的温暖守护
  - 收录作品：06 彼得·卒姆托·洛杉矶LACMA大卫·格芬画廊（2026.05.04）· 07 弗兰克·盖里·阿布扎比古根海姆博物馆（2026 遗作开幕）· 08 弗朗西斯·凯雷·塞内加尔歌德学院（2026.04）
- **Images**: `640_18.jpg`（中段水平全景长带裁切，展现清水混凝土与环绕玻璃光影意象）
- **Motion suggestion**: 水平建筑长带自左向右徐徐展卷，序数 `03` 与三座压轴地标条目随后平稳呈现

#### Slide 11 - 06 彼得·卒姆托 · 洛杉矶LACMA大卫·格芬画廊：20年打磨的诗意艺术方舟

- **Audience move**: 惊讶于一座展馆竟需耗时二十年 → 读懂卒姆托如何以水平悬浮方舟打破美术馆等级，让艺术品与洛杉矶天空平等对话
- **Relationships**: 工程体量参数（20年 / 7.24亿美元 / 32,293㎡ / 7座亭子取代4座旧馆）与空间哲学（架空公共空间 + 平等展陈 + 环绕玻璃消解边界）构成支撑关系（link）
- **Composition**: Reference — 顶部通栏宽幅全景条带呈现横跨威尔希尔大道的悬浮方舟（`640_17.jpg`），直观传达水平舒展气势；中段紧接四项建筑尺度指标铭文栏；下半区左文右双图并置外观混凝土亭体（`640_16.jpg`）与通透日光内部（`640_18.jpg`）
- **Title**: 洛杉矶LACMA大卫·格芬画廊：20年打磨的诗意艺术方舟
- **Core message**: 彼得·卒姆托历时 20 年以七座清水混凝土亭子横跨威尔希尔大道，摒弃艺术品等级划分，打造让艺术与城市天空平等对话的纯净居所
- **Content**:
  - 建筑档案：2009年普利兹克奖得主 · 彼得·卒姆托 · 2026年5月4日正式开放 · 洛杉矶威尔希尔大道
  - 关键尺度：`20年` 反复打磨 · 耗资 `7.24亿美元` · 总面积 `347,600平方英尺`（约 `32,293㎡`）· 取代原有 `4座` 分散建筑
  - 空间构想：清水混凝土铸就 `7座` 错落极简亭子，低平水平线条悬浮大道之上；架空底层化为开阔公共餐饮与活动空间
  - 策展革命：彻底打破传统美术馆层级格局，让古典与当代艺术平等共生；环绕通透玻璃窗消解城市与展馆边界，践行“建筑是场所的诗意容器”
  - 图源标注：LACMA大卫·格芬画廊全景、外观与内部（图源：Archdaily，摄影：Iwan Baan）
- **Images**: `640_17.jpg`（上部全宽水平悬浮方舟主图）、`640_16.jpg`（下部外观图）、`640_18.jpg`（下部日光内部图）——上下呼应“跨城尺度→材质细节”
- **Motion suggestion**: 全宽悬浮方舟主图先平缓铺开，四项核心参数带依次落标，随后下方混凝土亭体与内部光影图同步点亮

#### Slide 12 - 07 弗兰克·盖里 · 阿布扎比古根海姆博物馆：沙漠中的“解构主义绝唱”

- **Audience move**: 怀着对建筑鬼才辞世的惋惜 → 在深邃肃穆的暗调画廊氛围中，致敬其倾注近 20 年心血、融合解构造型与沙漠气候智慧的终极收官巨作
- **Relationships**: 大师生平时间轴（1989普利兹克 → 近20年耕耘 → 2025.12逝世 → 2026遗作开幕）构成叙事纪念脉络（order）；造型张力与沙漠隔热技术构成表里互济（link）
- **Composition**: Reference — 深画廊炭黑底色（`#1C1B19`）形成全篇情感高潮 `breathing` 纪念页：左侧留白排布纪念时间线、大师引言与精炼要义，右侧三幅建筑图分别采用多面体解构切角视口（`640_19.jpg` 主透视、`640_20.jpg` 日光褶皱立面、八角菱切特写 `640_21.jpg`），呼应盖里标志性碰撞体块
- **Title**: 阿布扎比古根海姆博物馆：沙漠中的“解构主义绝唱”
- **Core message**: 2025 年底辞世的建筑鬼才弗兰克·盖里倾注近 20 年心血，在极端沙漠中以自由褶皱与遮阳隔热系统写下“建筑无边界”的终极绝唱
- **Content**:
  - 纪念档案：1989年普利兹克奖得主 · 弗兰克·盖里（2025年12月逝世）· 预计 2026 年正式开幕 · 近 `20年` 倾注心血 · 最后巨型遗作
  - 解构造型语言：标志性大体块碰撞、不规则曲面与灵动褶皱打破传统博物馆肃穆格局，建筑形态随视角与日光流转不断变换金属肌理
  - 沙漠气候智慧：针对中东极端沙漠气候量身定制先进遮阳与隔热系统，在奔放艺术造型下隐藏精密环境工程回应
  - 历史定位：为当代艺术在古老中东寻得震撼安身之所，是对“建筑无边界、创意无极限”的终极诠释
  - 图源标注：阿布扎比古根海姆博物馆三视角效果图（图源：Gehry Partners）
- **Images**: `640_19.jpg`（多面体切角主透视）、`640_20.jpg`（斜角光影立面）、`640_21.jpg`（八角菱切体块特写）——以几何多面切面语言致敬解构主义
- **Motion suggestion**: 暗调纪念时间线率先亮起，随后三幅多面体切角建筑图错落沉稳浮现，配以克制光影节奏致敬大师收官之作

#### Slide 13 - 08 迪埃贝多·弗朗西斯·凯雷 · 塞内加尔歌德学院：夯土砖“屏风”，扎根乡土的温暖建筑

- **Audience move**: 刚经历沙漠巨型博物馆的震撼 → 转向返璞归真的温暖土地，深切体会“顶级建筑从不是千篇一律的奢华，而是扎根社区的人文坚守”
- **Relationships**: 三大在地营造策略（核心猴面包树院落 / 本土压制夯土砖屏风 / 零空调自然通风）共同支撑“顺应自然、服务社区”的设计哲学（membership/link）
- **Composition**: Reference — 重返温暖雪花石膏与窑变赤陶主调；左侧满高竖向院落摄影（`640_23.jpg`）配右侧镂空夯土砖几何纹理细线框呼应“砖屏风”意象；右上方夯土立面外景（`640_22.jpg`）与温暖社区内部（`640_24.jpg`）双图并列，右下方精炼展开三大乡土生态支柱与人文格言
- **Title**: 塞内加尔歌德学院：夯土砖“屏风”，扎根乡土的温暖建筑
- **Core message**: 弗朗西斯·凯雷围绕核心院落猴面包树筑起本土压制夯土砖与自然通风系统，摆脱空调依赖，证明顶级建筑本质是温暖人心的土地坚守
- **Content**:
  - 建筑档案：2022年普利兹克奖得主 · 迪埃贝多·弗朗西斯·凯雷 · 2026年4月开幕 · 塞内加尔达喀尔
  - 生命院落：将一棵象征生命的猴面包树置于建筑核心院落，空间向社区开放包容，承载文化交流、教育传播与艺术展演
  - 本土生态建造：采用当地压制夯土砖构筑主体与呼吸感“屏风”，搭配自然通风与采光系统，彻底摆脱对传统空调的依赖
  - 人文坚守：践行“顺应自然，而非与之对抗”哲学；在建筑日趋同质化的时代，以温润亲和的地域营造连接民众、对抗千篇一律的奢华
  - 图源标注：塞内加尔歌德学院院落、外景与内部（图源：Archdaily，摄影：Iwan Baan）
- **Images**: `640_23.jpg`（左侧竖向院落主景）、`640_22.jpg`（右上夯土外立面）、`640_24.jpg`（右上社区内部空间）——形成由院落至立面再到室内社区的温暖动线
- **Motion suggestion**: 左侧竖向院落主图与赤陶夯土砖格细线先行立稳，随后右上双景与三大乡土生态支柱依次温和呈现

### Part 4: 全景档案与结语

#### Slide 14 - 全景档案：2026 普利兹克大师季 8 座新作核心对照

- **Audience move**: 逐一赏析完 8 座大师建筑 → 在一页之内完成横向检索、记忆巩固与收藏留档
- **Relationships**: 8 座建筑记录（行）与 6 项核心建筑维度（列：作品、大师与获奖年、城市、2026揭幕、核心材料与原型、关键尺度/突破）构成标准记录型二维对照网格（membership/comparison）
- **Composition**: Reference — 纯净编辑出版型数据对照页（`editorial` 退场回落），顶部简洁标明档案编号与三幕色彩标识，主体为高可读性原生记录表格，底部标注全部原文资料与摄影机构致谢
- **Title**: 2026 普利兹克大师季全景档案：8 座新作核心参数对照
- **Core message**: 八座建筑横跨四大洲、覆盖公共美术馆、奥运场馆、超级桥梁与文化学院，共同勾勒 2026 全球当代建筑坐标
- **Content**:
  - 表格列结构：编号与作品 · 普利兹克得主（获奖年） · 所在城市 · 2026 揭幕 · 核心材质与原型 · 关键尺度与亮点
  - 01 苏州H+美术馆 | 安藤忠雄 (1995) | 中国苏州 | 2026年1月 | 清水混凝土·立体园林回游 | 屋顶水景空间，东方美学现代转译
  - 02 上海嘉艺术 | 诺曼·福斯特 (1999) | 中国上海 | 2026年4月 | 有机钢铁花瓣·自然采光 | 普陀新地标，观展/观景/观城三重体验
  - 03 米兰圣朱利亚冰球馆 | 戴卫·奇普菲尔德 (2023) | 意大利米兰 | 2026冬奥 | 椭圆形剧场·三道金属环带 | 16,000座，冬奥唯一新建永久场馆
  - 04 淡江大桥 | 扎哈·哈迪德 (2004) | 淡水河口 | 2026年5月12日 | 单塔不对称斜拉·流动态势 | 全长920m，全球同型最长跨度，近100%还原
  - 05 纽约新美术馆扩建 | OMA(2000)×SANAA(2010) | 美国纽约 | 2026年3月21日 | 解构新翼×通透原楼 | 耗资8,200万美元，新增约5,574㎡
  - 06 洛杉矶LACMA画廊 | 彼得·卒姆托 (2009) | 美国洛杉矶 | 2026年5月4日 | 清水混凝土·七座悬浮亭子 | 20年打磨，耗资7.24亿美元，约32,293㎡
  - 07 阿布扎比古根海姆 | 弗兰克·盖里 (1989) | 阿布扎比 | 预计2026年 | 解构金属褶皱·沙漠隔热 | 近20年心血，2025年底辞世大师收官遗作
  - 08 塞内加尔歌德学院 | 弗朗西斯·凯雷 (2022) | 塞内加尔达喀尔 | 2026年4月 | 夯土砖屏风·核心猴面包树 | 零空调自然通风，顺应自然服务社区
- **Visualization**: `works-archive-table` (`table/record_table`) — 8 行 × 6 列 2026 普利兹克大师季全景建筑参数对照表
- **Native-ready**: `works-archive-table=yes`
- **Motion suggestion**: 表头及三幕色标先定位，随后原生对照表格平稳淡入供观众整体查阅

#### Slide 15 - 结语：所有传世经典，皆源于日复一日的坚守

- **Audience move**: 拥有 8 座建筑的知识档案 → 升华为对“长期深耕、敬畏土地、突破边界”的恒久美学共鸣，带着余韵离场
- **Relationships**: 三重建筑师精神（耐心对抗浮躁 · 本土温暖人心 · 边界拓展可能）汇流指向核心结语命题（parent/membership）
- **Closing impact**: Binding takeaway — “所有传世的经典，皆源于日复一日的坚守，源于对空间、自然、人文的极致敬畏与深度思考”；Composition Reference — 首尾呼应深炭黑画廊底色与暗调建筑底版（`640_19_darkplate.jpg`），中部以纤细赤陶横线分隔核心箴言与三栏精神提炼，底部置放完整原文出处与摄影致谢版权栏
- **Title**: 所有传世经典，皆源于日复一日的坚守
- **Core message**: 2026 普利兹克大师季不仅是一场全球美学盛宴，更以时间、土地与勇气回应了这个浮躁的时代
- **Content**:
  - 核心结语：所有传世的经典，皆源于日复一日的坚守，源于对空间、自然、人文的极致敬畏与深度思考
  - 三重深耕精神：
    - 时间的耐心：耗时二十年打磨一座场馆，用极致定力对抗时代浮躁（卒姆托 · 盖里）
    - 土地的温度：坚守本土材料与人文气候，让建筑扎根土地、温暖人心（凯雷 · 安藤 · 奇普菲尔德）
    - 边界的勇气：颠覆常规、新旧共生，以结构与创意拓展建筑的无限可能（扎哈 · 福斯特 · OMA×SANAA）
  - 刊尾版权与致谢：原文《2026“普利兹克奖大师季”：8座新作，8种深耕》（作者：孙琬童 / 凤凰空间）· 参考：丹尼尔先生、一条艺术 · 摄影及图源：H+美术馆、David Chipperfield Architects、Zaha Hadid Architects (Paddy Chao)、Foster + Partners、OMA (Dean Kaufman / Jason O'Rear)、Archdaily (Iwan Baan)、Gehry Partners、Unsplash
- **Images**: `640_19_darkplate.jpg`（与封面首尾呼应的深炭黑暗调建筑肌理全幅底版）
- **Motion suggestion**: 暗调肌理与核心结语缓缓定格，三重深耕精神分栏按顺序渐进点亮，最终以柔和的版权铭文收束全场

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 立足每页最终 SVG 画面与原文事实，自然衔接跨页策展动线，融合画册赏析感与讲者口语节奏；讲透图面未展开的建筑师原话、营造背景与观展细节，避免逐字照读幻灯片标题和要点
- **Total duration**: 约 12–15 分钟（每页 40–70 秒，篇章过渡页约 20–30 秒）
- **Notes style**: 建筑沙龙导赏风格——温润沉静、富有画面感与启发性的叙述口吻，兼顾专业建筑词汇的通俗转译
- **Presentation purpose**: 系统梳理并深度赏析 2026 年集中揭幕的 8 座普利兹克奖大师新作，以“水岸文脉—结构共生—时间土地”三重策展脉络解码 9 位大师跨越 37 年代际的匠心深耕，让观众在赏析建筑实景的同时读懂“反网红、重坚守”的当代建筑精神
