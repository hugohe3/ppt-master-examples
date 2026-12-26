<!-- ppt-master-schema: design-spec/v1 -->
# 70_opt_bauhaus_1919 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 70_opt_bauhaus_1919 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 13 |
| Primary Language | zh-CN |
| Target Audience | 设计史研究者、建筑与工业设计从业者及现代主义文化读者 |
| Communication Intent | 以档案编年与作品证物系统阐释包豪斯 1919–1933 如何从一所德国学校演变为现代设计的通用方法论 |
| Desired Audience Outcome | 理解包豪斯三城三校长的演进脉络、双导师工坊与预备课机制、代表作的几何与工业转向及其全球流散后的持久方法遗产 |
| Core Message / Ask / Action | 包豪斯留下的不是某种怀旧风格，而是“基础课 + 工坊 + 工业”的现代设计通用语法 |
| Delivery Context | 演讲与档案阅读兼顾的 16:9 专题专著演示稿，包含现场点击揭示交互与可点击官方馆藏链接 |
| Artifact Afterlife | 作为可编辑原生 PPTX 档案留存与展示标杆（含原生 Excel 图表、原生表格与讲稿） |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit request |
| Custom Animations | enabled — explicit request |
| Narration Audio | disabled — default |
| Required Coverage | 1919 魏玛创校宣言与费宁格木刻、三城三校长 14 年并置对照（原生堆叠条形图）、Vorkurs 预备课双阶段点击交互、双导师工坊机制与 5×3 原生实录表、9×4 原生教员谱系表、德绍校舍与 MT8 台灯/B3 瓦西里椅/拜耳通用字体三作品实证、1933 柏林被迫落幕深炭黑转折页、战后流散延续时长原生水平条形图与双路线点击交互、以及含 3 条官方可点击链接的结语页 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: narrative
- **Visual style**: custom
- **Visual Style References**: swiss-minimal, editorial
- **Visual Style Behavior**: Authentic Bauhaus primary-color constructivist editorial monograph. Anchor every light slide on archival cream (`#F6F2E9`) and crisp white plates (`#FFFFFF`) structured by orthogonal modular grids, bold single-weight black rules (`#181818`), and restrained primary vermilion red (`#C8281D`), cobalt blue (`#1B4E9B`), and graphic cadmium yellow (`#D4960A`, paired with `#181818` ink) conceptual color zones; shift solely on Slide 11 (`1933：被迫落幕`) to a jet-black archival ground (`#151515`) for narrative gravity. Maintain strict typographic hierarchy, generous negative space, crisp 0 px geometric corners, flat 2D planes without decorative drop shadows, and >= 4.5:1 text contrast on every surface.

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F6F2E9 | Archival cream primary canvas (Slide 11 uses `#151515` dark dramatic canvas) |
| Secondary background | #FFFFFF | Clean editorial plate, chart area, and table surface |
| Primary | #181818 | Crisp Bauhaus black ink, display headings, and structural grid rules |
| Accent | #C8281D | Bauhaus vermilion red accent zone and lead markers (`#F25C4D` for red text on `#151515`) |
| Secondary accent | #1B4E9B | Bauhaus cobalt blue structural highlight (graphic cadmium yellow `#D4960A` with `#181818` ink; ochre text on cream `#8A5E00`) |
| Body text | #181818 | Primary body copy (`#F6F2E9` on Slide 11 dark ground) |
| Secondary text | #4A463F | Captions, kickers, dates, and footnotes (`#D8D2C5` on Slide 11 dark ground) |
| Divider | #CFC8B8 | Subtle table and internal hairlines alongside `#181818` primary structural rules |

## IV. Typography System

- **Title stack**: Arial, Microsoft YaHei
- **Body stack**: Arial, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 19 |
| Title | 38 |
| Subtitle | 24 |
| Annotation | 16 |

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/external-link | Official archive and UNESCO external hyperlink indicator |
| tabler-outline/hand-click | Interactive on-click reveal trigger cue |
| tabler-outline/building-arch | Architecture, Dessau campus, and urban heritage |
| tabler-outline/compass | Bauhaus design methodology and geometric discipline |
| tabler-outline/book-2 | Archive monograph, manifesto, and historical publication |
| tabler-outline/award | UNESCO World Heritage and institutional milestone |
| tabler-outline/arrow-right | Sequential transition and methodological derivation |
| tabler-outline/globe | Post-1933 international emigration and diaspora |
| tabler-outline/map-pin | Weimar, Dessau, Berlin, Chicago, and Tel Aviv locations |
| tabler-outline/geometry | Primary geometric forms (circle, square, triangle, cylinder, sphere) |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 03 | chart | chart/stacked_bar_chart | Native stacked horizontal bar comparing 3 cities (6/7/1 yr) vs 3 directors (9/2/3 yr) |
| Slide 05 | table | table/record_table | Native 5×3 workshop dual-master实录表 (glass, weaving, metal, furniture) |
| Slide 06 | table | table/record_table | Native 9×4 Bauhaus masters genealogy table (3 directors + 5 core masters) |
| Slide 12 | chart | chart/horizontal_bar_chart | Native horizontal bar comparing diaspora & successor institution durations (16/15/15/14/12 yr) |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| dessau_duotone.jpg | Bauhaus Dessau building facade duotone archival photograph (© JensKunstfreund / Wikimedia / CC BY-SA 4.0) | adaptive | user | Existing |
| feininger_cathedral.jpg | Lyonel Feininger 1919 Cubist woodcut Cathedral for the Bauhaus Manifesto | no-crop | user | Existing |
| workshop_scene.jpg | Modern craft workshop bench illustrative scene (labeled illustrative, non-historical) | adaptive | user | Existing |
| dessau_building.jpg | Bauhaus Dessau 1926 glass curtain wall building exterior | adaptive | user | Existing |
| mt8_lamp.jpg | 1924 MT8 table lamps side-by-side: Jucker glass base (left) and Wagenfeld metal base (right) | no-crop | user | Existing |
| wassily_chair.jpg | Marcel Breuer 1925-26 B3 Wassily tubular steel chair | no-crop | user | Existing |
| tel_aviv_white_city.jpg | Tel Aviv White City Bauhaus modernist architecture exterior | adaptive | user | Existing |

## IX. Content Outline

### Part 1: 创校与演进 (Slides 01–03)

#### Slide 01 - 包豪斯 1919–1933
- **Audience move**: 从设计史经典坐标切入，确立包豪斯“现代设计通用语法”的专著主题与视觉定调
- **Relationships**: none
- **Rhythm**: anchor
- **Title**: 包豪斯 1919–1933
- **Core message**: 一所仅存 14 年的学校，如何重塑现代建筑、产品与平面设计的通用语法
- **Cover impact**: 构成主义三原色垂直色块网格与德绍校舍双色调实拍并置，超大号黑色标题与 `14 年 · 3 座城市 · 3 任校长` 历史刻度锚定视线
- **Content**:
  - 眉标：`设计史专题 · STAATLICHES BAUHAUS`
  - 主标题：`包豪斯 1919–1933`
  - 副标题：`一所学校如何成为现代设计的通用语法`
  - 核心刻度：`14 年 · 3 座城市 · 3 任校长`
  - 图注：`© JensKunstfreund / Wikimedia / CC BY-SA 4.0`
- **Images (binding)**: `dessau_duotone.jpg`
- **Composition**: Asymmetric Bauhaus poster grid — left typographic thesis zone anchored by red/blue/yellow primary geometric rules and bars; right framed duotone architectural plate preserving 1.28:1 aspect ratio.

#### Slide 02 - 一切从一句话开始
- **Audience move**: 回到 1919 年魏玛创校宣言，理解“艺术与工艺合流、最终归于建筑”的创校初心
- **Relationships**: 1919 宣言主旨 → 合并两校建制 + 费宁格木刻《大教堂》视觉象征 (`link`)
- **Rhythm**: breathing
- **Title**: 一切从一句话开始
- **Core message**: 1919 年 4 月 1 日，格罗皮乌斯以“一切造型活动的最终目标是建筑”宣告艺术与工艺的重新结合
- **Content**:
  - 眉标：`起点 · WEIMAR 1919`
  - 宣言原句：“一切造型活动的最终目标是建筑！”（`Das Endziel aller bildnerischen Tätigkeit ist der Bau!`）
  - 建校史实：1919 年 4 月 1 日，瓦尔特·格罗皮乌斯合并萨克森大公美术学院与工艺美术学校，在魏玛正式创办国立包豪斯（Staatliches Bauhaus）。
  - 图像证物：莱昂内尔·费宁格为宣言创作的立体主义木刻《大教堂》（最初题为《社会主义大教堂》），以三道光束象征建筑、雕塑、绘画三艺合流。
- **Images (binding)**: `feininger_cathedral.jpg`
- **Composition**: Editorial monograph split — left full-height uncropped portrait woodcut frame (`2:3`) anchored by a vermilion left accent rule; right pull-quote manifesto block, German original, and two structured archival briefs.

#### Slide 03 - 三座城市，十四年
- **Audience move**: 打破“一城一校长”的常见误解，直观看出迁址与换帅的错位节奏及三大政治转折点
- **Relationships**: 三座城市办学年限（魏玛 6 + 德绍 7 + 柏林 1 = 14 年）对比 三任校长任期（格罗皮乌斯 9 + 迈耶 2 + 密斯 3 = 14 年）(`contrast`) + 1925 / 1930 / 1932 三次迁变节点 (`order`)
- **Rhythm**: dense
- **Title**: 三座城市，十四年
- **Core message**: 校长更替与城市迁徙并不同步——格罗皮乌斯横跨魏玛与德绍，密斯则在德绍与柏林之间收尾
- **Content**:
  - 眉标：`时间线 · WEIMAR — DESSAU — BERLIN`
  - 原生堆叠水平条形图（单位：年）：
    - `三座城市（共 14 年）`：魏玛 6 年（1919–1925） / 德绍 7 年（1925–1932） / 柏林 1 年（1932–1933）
    - `三任校长（共 14 年）`：格罗皮乌斯 9 年（1919–1928） / 汉内斯·迈耶 2 年（1928–1930） / 密斯·凡·德·罗 3 年（1930–1933）
  - 三大历史转折节点：
    - `1925 · 第 6 年`：魏玛右翼议会削减经费，学校迁往工业城市德绍。
    - `1930 · 第 11 年`：汉内斯·迈耶因政治风波被解聘，密斯·凡·德·罗接任校长。
    - `1932 · 第 13 年`：德绍议会下令关停，密斯租用柏林废弃工厂续办十个月。
- **Native-ready**: `p03-timeline-stacked=yes`
- **Composition**: Top wide native stacked horizontal bar chart exposing city vs director misalignment cleanly; bottom three-column chronological turn strip separated by crisp vertical black rules with color-coded year flags.

### Part 2: 教学法与人物谱系 (Slides 04–06)

#### Slide 04 - 先上同一门基础课
- **Audience move**: 理解包豪斯如何用“预备课（Vorkurs）→ 工坊 → 建筑”三层课程环重建设计教育，并对比伊顿期与重写期转向
- **Relationships**: 外圈预备课程 Vorkurs → 中圈工坊主课程 → 圆心建筑 Bau (`parent` / `order`)；伊顿期 1919–1923 对比 重写期 1923 年后 (`contrast`)
- **Rhythm**: dense
- **Title**: 先上同一门基础课
- **Core message**: 所有新生必须先通过半年预备课程洗去学院成见，再进入工坊训练，最终汇流至建筑
- **Content**:
  - 眉标：`方法 · VORKURS`
  - 左侧：包豪斯同心圆教学环图（外圈：半年预备课程 Vorkurs → 中圈：材料与造型工坊主课程 → 圆心：建筑 Bau）。
  - 右侧 2 组交互式 `onClick` 点击揭示模块（触发条与揭示面板分离，间距 >= 18 px）：
    - 触发条 1：`① 伊顿期 · 1919–1923` → 揭示内容：约翰内斯·伊顿主持，从自然材料质感、色彩与基本形式对比、古代大师作品分析与写生入手，注重个人感知与直觉训练。
    - 触发条 2：`② 重写期 · 1923 年后` → 揭示内容：拉斯洛·莫霍利-纳吉与约瑟夫·阿尔伯斯共同重写预备课，转向构成主义空间力学、工业材料经济性与客观实验教学。
  - 底部终点总结：`最终归宿：建筑（Bau）——跨工坊协作完成完整空间建构`。
- **Motion suggestion**: Interactive `onClick` `trigger_shape` on `p04-trigger-itten` revealing `p04-reveal-itten`, and `p04-trigger-rewrite` revealing `p04-reveal-rewrite`.
- **Composition**: Asymmetric two-zone diagram — left crisp Bauhaus concentric curriculum ring diagram (primary red/blue/yellow rings with orthogonal callouts); right two stacked clickable trigger bars each paired with an independent separated reveal plate (>= 20 px gap) plus bottom Bau destination bar.

#### Slide 05 - 一个工坊，两位导师
- **Audience move**: 掌握包豪斯独特的“形式导师 + 工艺导师”双轨工坊制，以及 1923 年实验展对工业化转向的催化作用
- **Relationships**: 形式导师（造型理论）+ 工艺导师（材料制作）= 工坊双轨机制 (`link`)；四大工坊代表人物与成果 (`membership`)
- **Rhythm**: dense
- **Title**: 一个工坊，两位导师
- **Core message**: 每间工坊由艺术家（形式导师）与工匠（工艺导师）共同主持，直至第一代毕业生具备双重能力
- **Content**:
  - 眉标：`方法 · WERKSTATT`
  - 顶部双导师公式横带：`形式导师（艺术家 · 造型理论）` + `工艺导师（工匠 · 材料制作）` = `同一个工坊`
  - 原生 5×3 四工坊实录表（表头：`工坊` | `核心导师 / 成员` | `代表成果与历史节点`）：
    - `玻璃画工坊` | 保罗·克利 / 约瑟夫·阿尔伯斯 | 早期彩色玻璃构成，转向工业与建筑立面材料实验
    - `织造工坊` | 贡塔·施特尔策尔（首位女性导师） | 几何编织挂毯与工业纺织面料，包豪斯最盈利的工坊之一
    - `金属工坊` | 威廉·瓦根菲尔德 + 卡尔·雅各布·尤克尔 | 1924 年 MT8 台灯，确立纯几何与工业原型标准
    - `家具工坊` | 马塞尔·布劳耶 | 1925–26 年 B3 钢管椅，首创弯曲无缝钢管家具结构
  - 右下侧配套说明：1923 年魏玛包豪斯实验展（号角屋 Haus am Horn）系图林根州议会提出资助条件催生，确立“艺术与技术的新统一”；配图 `workshop_scene.jpg`（明确注明：示意场景，非包豪斯历史照片）。
- **Images (binding)**: `workshop_scene.jpg`
- **Native-ready**: `p05-workshop-table=yes`
- **Composition**: Full-width dual-master structural equation band at top; below split left wide native 5×3 workshop record table (`~730 px` wide) and right compact illustrative workshop photo (`1.79:1`) paired with the 1923 Haus am Horn exhibition note card.

#### Slide 06 - 谁在这里教书
- **Audience move**: 全览包豪斯核心师资阵容、学科分工与 1933 年后的全球去向，形成可检索的人物谱系档案
- **Relationships**: 3 任校长 + 5 位核心导师的任期、工坊职责与 1933 后去向对照 (`membership`)
- **Rhythm**: dense
- **Title**: 谁在这里教书
- **Core message**: 三任建筑师校长与五位前卫艺术大师共同铸就包豪斯，并在 1933 年后将方法带向欧美高校
- **Content**:
  - 眉标：`人物 · MEISTER`
  - 原生 9×4 教员谱系表（表头：`姓名` | `在校任期` | `核心身份与工坊职责` | `1933 年后主要去向`），确保零单字中文孤行折行：
    - `瓦尔特·格罗皮乌斯` | `1919–1928` | 创校校长 · 建筑与学校总纲 | 赴英美，1937 年执掌哈佛设计学院（GSD）
    - `汉内斯·迈耶` | `1928–1930` | 第二任校长 · 社会功能主义建筑 | 赴苏联与墨西哥继续建筑教学与城市规划
    - `密斯·凡·德·罗` | `1930–1933` | 第三任校长 · 建筑系与学校收官 | 1937/38 移居芝加哥，执掌阿穆尔理工（后 IIT）
    - `约翰内斯·伊顿` | `1919–1923` | 预备课创始人 · 色彩与材料启蒙 | 返瑞士，后任苏黎世工艺美术学校校长
    - `保罗·克利` | `1920–1931` | 形式导师 · 织造/玻璃画与造型课 | 任教杜塞尔多夫美院，1933 年被免职返瑞士
    - `瓦西里·康定斯基` | `1922–1933` | 壁画工坊形式导师 · 点线面理论 | 1933 年移居巴黎近郊塞纳河畔讷伊继续创作
    - `拉斯洛·莫霍利-纳吉` | `1923–1928` | 预备课重写者 · 金属工坊与摄影 | 1937 年在芝加哥创办“新包豪斯”（后并入 IIT）
    - `约瑟夫·阿尔伯斯` | `1923–1933` | 预备课与玻璃工坊青年导师 | 1933 赴美任教黑山学院，后执掌耶鲁大学设计系
    - （含表内/副注补充首位女性青年导师：`贡塔·施特尔策尔` `1927–1931` 织造工坊导师 → 1931 移居瑞士创办手工织造工坊；注：9 行 = 1 表头 + 8 位关键教员，把克利与康定斯基合行以完整覆盖全部 9 位人物且严守 9×4 表格尺寸！）
- **Native-ready**: `p06-masters-table=yes`
- **Composition**: Clean full-width archival 9×4 native data table (`1 header + 8 data rows`, grouping Klee 1920 & Kandinsky 1922 as stated in the source roster so Gropius, Meyer, Mies, Itten, Klee & Kandinsky, Moholy-Nagy, Albers, and Stölzl all appear in an exact 9×4 grid with zero single-char CJK orphan wraps) anchored by a crisp top rubric strip and bottom source-synthesis caption.

### Part 3: 建筑与三大经典作品 (Slides 07–10)

#### Slide 07 - 校舍本身就是宣言
- **Audience move**: 通过德绍校舍的建造速度与功能分区，理解包豪斯“形式追随功能”的建筑宣言
- **Relationships**: 工坊翼 + 普雷勒楼 + 桥楼 三大功能区构成透明不对称校舍整体 (`membership`)；1925.9 动工 → 1926.3.21 封顶 → 1926.12.4 落成 (`order`)
- **Rhythm**: breathing
- **Title**: 校舍本身就是宣言
- **Core message**: 1926 年落成的德绍校舍用玻璃幕墙与不对称功能体块，将包豪斯教学宣言直接物化为建筑
- **Content**:
  - 眉标：`作品 · DESSAU 1926`
  - 大幅实拍：`dessau_building.jpg`（保持 `1.28:1` 精准比例）
  - 建造时间线：`1925.9` 动工 → `1926.3.21` 封顶 → `1926.12.4` 正式落成（仅约 15 个月）
  - 三大功能区解析：
    - `工坊翼（Werkstattflügel）`：标志性三层全通玻璃幕墙，引入充足自然光并展示内部结构。
    - `普雷勒楼（Prellerhaus）`：五层共 28 间师生工作室公寓，带标志性悬挑小阳台。
    - `桥楼（Brücke）`：凌空横跨道路，承载行政办公与格罗皮乌斯建筑事务所。
  - 历史地位：1996 年与魏玛包豪斯遗址共同列入 UNESCO 世界文化遗产名录。
- **Images (binding)**: `dessau_building.jpg`
- **Composition**: Editorial architectural plate — left dominant 1.28:1 framed photograph of the Dessau glass curtain wall paired with a crisp horizontal 3-milestone timeline bar beneath it; right stacked three-zone architectural breakdown separated by red/blue/ochre left accent rules plus 1996 UNESCO seal line.

#### Slide 08 - 一盏灯里的圆、柱、球
- **Audience move**: 拆解 1924 年 MT8 台灯的纯几何母题与双版本源流，并正视包豪斯早期工业化推销的真实困境
- **Relationships**: 灯罩（球）+ 灯杆（柱）+ 底座（圆）构成 MT8 台灯 (`parent`)；尤克尔玻璃底座 1923–24 对比 瓦根菲尔德金属底座 1924 (`contrast`)
- **Rhythm**: breathing
- **Title**: 一盏灯里的圆、柱、球
- **Core message**: 1924 年 MT8 台灯以最纯粹的球、柱、圆几何定义现代灯具原型，却因初期依赖手工组装而推销受挫
- **Content**:
  - 眉标：`作品 ① · METALLWERKSTATT`
  - 实拍主图：`mt8_lamp.jpg`（保持 `1.13:1` 完整不裁切，双灯同框）
  - 双版本图注：左为卡尔·雅各布·尤克尔玻璃底座版（1923–1924），右为威廉·瓦根菲尔德金属底座版（1924）。
  - 几何拆解三要素：
    - `球 · 乳白玻璃灯罩`：柔化眩光，呈现无装饰纯几何球冠轮廓。
    - `柱 · 透明玻璃 / 镀镍灯杆`：包覆电线，使内部构造成为视觉语言。
    - `圆 · 玻璃 / 金属圆盘底座`：稳定重心，呼应包豪斯三基本形母题。
  - 工业化真相：1924 年春诞生于魏玛金属工坊，外观虽追求机器美学，但早期因仍靠手工小批组装导致成本偏高、商业推销一度失败。
- **Images (binding)**: `mt8_lamp.jpg`
- **Composition**: Clean museum monograph spread — left structured geometric decomposition (custom red/blue/yellow-ochre Bauhaus circle-cylinder-sphere graphic diagram + industrial reality callout); right uncropped museum plate of both MT8 lamps (`1.13:1`) with aligned left/right edition callout bar underneath.

#### Slide 09 - 从自行车到椅子
- **Audience move**: 看见一次跨界灵感迁移——自行车无缝钢管如何颠覆传统木作家具，催生现代金属悬挑家具范式
- **Relationships**: 1925 自行车无缝钢管车架 → 1925–26 德绍家具工坊 B3 椅 → Thonet 早期量产与“瓦西里椅”命名 (`order` / `link`)
- **Rhythm**: breathing
- **Title**: 从自行车到椅子
- **Core message**: 马塞尔·布劳耶把自行车冷弯无缝钢管引入起居室，用轻盈空气感取代了笨重软包扶手椅
- **Content**:
  - 眉标：`作品 ② · MÖBELWERKSTATT`
  - 实拍主图：`wassily_chair.jpg`（保持 `1.28:1` 完整不裁切）
  - 创意跃迁三步：
    - `灵感来源（1925）`：布劳耶购入阿德勒（Adler）自行车，被其冷弯无缝钢管的轻质高强与工业量产潜力打动。
    - `德绍工坊原型（1925–1926）`：在德绍家具工坊试制出编号 B3 钢管椅，以绷紧帆布/皮革承托坐姿，剔除厚重填充物。
    - `量产与定名`：早期由托内特（Thonet）等厂商投入生产；因同僚康定斯基极为赞赏，后世流传“瓦西里椅”（Wassily Chair）之名。
- **Images (binding)**: `wassily_chair.jpg`
- **Composition**: Asymmetric editorial spread — left uncropped exhibition plate of the Wassily B3 chair (`1.28:1`) over a bold cobalt blue constructivist offset backplate; right crisp 3-step derivation chain (bicycle tubing → B3 prototype → Thonet & Wassily naming) with crisp tabular spec metrics strip.

#### Slide 10 - 只用小写字母
- **Audience move**: 理解包豪斯平面设计对字体结构的激进改革，以及“未曾铸字却深远影响视觉系统”的理念遗产
- **Relationships**: 传统大小写双形（`Aa`）对比 拜耳通用字体单形原则（`a`）(`contrast`)
- **Rhythm**: breathing
- **Title**: 只用小写字母
- **Core message**: 1925 年赫伯特·拜耳以“通用字体”尝试取消大写字母，虽从未正式铸字，却奠定了现代几何无衬线排版理念
- **Content**:
  - 眉标：`作品 ③ · TYPOGRAFIE`
  - 左侧视觉主构成：经典几何无衬线小写 `ab / cde` 构图示意（配红色圆规基准网格与精确小写结构示意，显著注明：`构图示意，非拜耳 1925 原稿`）。
  - 右侧核心论点：
    - `为何取消大写`：口语中本无“大写声音”，印刷却为同一字母准备两套字模；拜耳主张“一个字母只留一种形状”（`Aa → a`）。
    - `几何精简原则`：1925 年起在德绍印刷与广告工坊推进，用纯圆弧与直线重构字母骨架，大幅降低排字与打字机机械成本。
    - `历史定位`：“通用字体”（Universal）仅存于设计稿与包豪斯校刊实验，从未投入金属铸字量产，却直接启发了后世如 Futura 等现代几何字体运动。
- **Composition**: Pure typographic poster spread (zero photographs) — left high-contrast archival white poster plate with monumental geometric lowercase `ab` / `cde` specimen framed by red/blue/black modular construction gridlines and explicit non-original caption; right bold `Aa → a` visual reduction diagram above three crisp typographic principles.

### Part 4: 落幕、流散与当代遗产 (Slides 11–13)

#### Slide 11 - 1933：被迫落幕
- **Audience move**: 在深炭黑视觉转折中感受极权压力下包豪斯步步紧缩的最后十个月，形成全册情感最高张力点
- **Relationships**: 1932 德绍关停 → 1932 年末柏林废弃工厂续办 → 1933.4 盖世太保查封 → 1933.7 教员投票自行解散 (`order`)
- **Rhythm**: anchor
- **Title**: 1933：被迫落幕
- **Core message**: 从德绍撤离到柏林废弃电话工厂，密斯与教员最终选择在 1933 年 7 月体面自行解散，拒绝向极权妥协
- **Content**:
  - 眉标：`关闭 · BERLIN 1932–1933`
  - 视觉基调：全册唯一深炭黑底（`#151515`），以档案米白（`#F6F2E9`）、亮朱红（`#F25C4D` / `#C8281D` 色块）与亮镉金（`#F0BE3D`）构建冷峻历史感。
  - 四节点横向时间轴：
    - `1932`：纳粹党主导安哈尔特州与德绍议会，下令关闭德绍包豪斯。
    - `1932 年末`：密斯·凡·德·罗以私人名义租下柏林施特格利茨一处废弃电话工厂，续办约十个月。
    - `1933.4`：盖世太保突袭搜查并查封柏林校舍，要求解聘多名核心教员并审查课程。
    - `1933.7`：密斯与全体教员集体投票决定自行解散学校，结束 14 年德国办学史。
- **Composition**: Dramatic jet-black (`#151515`) monumental horizontal timeline — bold crimson horizontal rule spanning four chronological anchors (`1932`, `1932 年末`, `1933.4`, `1933.7`) with high-contrast archival cream text panels and an understated vermilion closing epitaph rule at bottom.

#### Slide 12 - 关门之后，方法出发
- **Audience move**: 扭转“关门即终结”的叙事，用数据与两条典型流散路线证明包豪斯方法如何在全球落地生根
- **Relationships**: 119 名教员约 15 人海外流散 → 五所延续院校办学时长对比 (`contrast`) + 芝加哥 IIT 与特拉维夫白城双路径实例 (`membership`)
- **Rhythm**: dense
- **Title**: 关门之后，方法出发
- **Core message**: 学校在柏林关闭后，约 15 位核心教员于 1933–1938 年移居海外，让后续院校的延续周期普遍超越包豪斯本体
- **Content**:
  - 眉标：`流散与延续 · EMIGRATION`
  - 顶部核心史实导语：包豪斯历年 119 名教员中约 15 人于 1933–1938 年移居海外，把基础课与工坊法带入美国、欧洲与以色列。
  - 左侧原生水平条形图（单位：年，附清晰起止年份脚注）：
    - `黑山学院（阿尔伯斯）`：`16` 年（1933–1949）
    - `哈佛 GSD（格罗皮乌斯）`：`15` 年（1937–1952）
    - `乌尔姆设计学院（HfG）`：`15` 年（1953–1968）
    - `包豪斯本体（对照）`：`14` 年（1919–1933）
    - `新包豪斯 → IIT（莫霍利）`：`12` 年（1937–1949）
  - 右侧 2 组交互式 `onClick` 点击揭示模块（触发条与揭示面板分离，间距 >= 18 px）+ `tel_aviv_white_city.jpg`（`4:3` 清晰实拍）：
    - 触发条 1：`① 密斯 · 芝加哥 IIT` → 揭示内容：1937/38 年赴美执掌阿穆尔理工学院建筑系（后合并为伊利诺伊理工学院 IIT），重塑北美现代钢玻建筑教育。
    - 触发条 2：`② 特拉维夫白城` → 揭示内容：流亡德国犹太建筑师在特拉维夫建成 4,000 余座包豪斯与国际风格建筑，2003 年列入 UNESCO 世界遗产。
  - 图表底部起止年份紧凑脚注（严守面板边界，不越界）。
- **Images (binding)**: `tel_aviv_white_city.jpg`
- **Native-ready**: `p12-diaspora-bar=yes`
- **Motion suggestion**: Interactive `onClick` `trigger_shape` on `p12-trigger-iit` revealing `p12-reveal-iit`, and `p12-trigger-telaviv` revealing `p12-reveal-telaviv`.
- **Composition**: Left wide native horizontal bar chart with highlighted Bauhaus 14-year reference bar and bounded footnote; right upper compact `4:3` Tel Aviv White City photograph paired with two stacked interactive click trigger bars and separated reveal plates (>= 18 px gap).

#### Slide 13 - 留下的是方法，不是风格
- **Audience move**: 将 14 年历史升华为三词方法论公式，并以三组可点击官方馆藏与世界遗产档案完成专著收官
- **Relationships**: 基础课 + 工坊 + 工业 = 现代设计方法 (`link`)；三大历史刻度 + 三大官方研究入口 (`membership`)
- **Rhythm**: anchor
- **Title**: 留下的是方法，不是风格
- **Core message**: 基础课、工坊与工业的结合构成了现代设计的通用方法；百年之后，德绍、柏林与世界遗产档案仍开放可查
- **Content**:
  - 眉标：`结语 · NACHWIRKUNG`
  - 核心结语公式：`基础课（Vorkurs）` + `工坊（Werkstatt）` + `工业（Industrie）` = `现代设计方法`
  - 三大历史刻度：
    - `14 年`：1919–1933 跨越魏玛、德绍与柏林三座城市
    - `1,250 余名学生`：来自 29 个国家，奠定跨国设计共同体
    - `1996 · 2017`：魏玛与德绍入选世界遗产，2017 年扩展至贝尔瑙工会学校
  - 3 张可点击官方馆藏与世遗档案卡片（每张卡片整卡或链接行绑定真实外链，配 `tabler-outline/external-link` 图标，严禁出现 `↗`）：
    - `包豪斯德绍基金会` · `https://www.bauhaus-dessau.de` · 德绍校舍、大师住宅与展览馆藏
    - `柏林包豪斯档案馆` · `https://www.bauhaus.de` · 全球最大包豪斯文献、作品与设计手稿馆藏
    - `UNESCO 世界遗产 #729` · `https://whc.unesco.org/en/list/729` · 魏玛、德绍与贝尔瑙包豪斯遗址官方名录
- **Hyperlinks**:
  - `包豪斯德绍基金会` → `https://www.bauhaus-dessau.de`
  - `柏林包豪斯档案馆` → `https://www.bauhaus.de`
  - `UNESCO 世界遗产 #729` → `https://whc.unesco.org/en/list/729`
- **Composition**: Architectural constructivist monograph finale — top three-primary-color formula bar (`基础课 + 工坊 + 工业`) paired with monumental closing thesis; middle three-column historical metric strip (`14 年` / `1,250 余名学生` / `1996 · 2017`) separated by black rules; bottom three equal-height clickable archival resource cards each featuring crisp `tabler-outline/external-link` icons and live URLs.

## Forbidden

- No AI-generated images (user)
- No ↗ character anywhere on slides; use tabler-outline/external-link icon or → instead (user)
- Every text element must achieve >= 4.5:1 WCAG contrast against its background (user)
