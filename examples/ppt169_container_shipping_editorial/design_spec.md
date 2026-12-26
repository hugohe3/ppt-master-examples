<!-- ppt-master-schema: design-spec/v1 -->
# container_shipping_editorial_v2_ppt169_20261212 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | container_shipping_editorial_v2_ppt169_20261212 |
| Canvas Format | PPT 16:9 (ppt169) 1280 × 720 |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | 公司读书会成员，来自不同部门、非物流专业；读过或没读过《集装箱改变世界》都有，对“一个铁盒子怎么会那么重要”普遍存疑 |
| Communication Intent | 先用 1956 年那一船的具体场景把话题从“物流常识”拉到“历史转折”，再以量化对照与体系比较解释标准化与多式联运两个机制，最后交代代价与今天的量级，并留下可现场点击展开讨论的问题；顺序不可颠倒，机制部分优先于规模数字 |
| Desired Audience Outcome | 能复述集装箱化成立的三个条件（箱、标准、整条链路），能说出至少两组带年份的量化对照（5.83 美元/吨 → 0.16 美元/吨；完全集装箱化当期 +248%、15 年累计 +517%），并愿意就“今天什么东西可能是下一个集装箱”现场发言 |
| Core Message / Ask / Action | 改变世界的不是那个铁盒子，而是所有人同意用同一个盒子——真正稀缺的是让各方放弃自有方案的那套标准 |
| Delivery Context | 主要为读书会现场主讲约 25 分钟，有投影、可随时打断并用末页讨论触点展开现场问答；次要为会后单独翻阅并可点击溯源的读书笔记 |
| Artifact Afterlife | 读书会记录留档，内部分享转发，后续读书会的选题参考与原生可编辑 PowerPoint 示范卷 |
| Reading Mode | balanced |
| Content Strategy | 平衡默认：以研究补充包（`sources/container_shipping_research.md` 与 `.facts.json`）的核实事实为准重新组织叙事线，不照抄来源顺序；所有外部事实保留出处与年份，自建归类框架在页面上标注「整理」 |
| Design Style | 杂志式满幅照片编辑体（custom mode + custom visual style），满幅夜港与纪实照片承担论证，文字反白压在黑色渐变 scrim 上；无照片深底页与分栏暗面承托原生数据图表与细线对比表，绝不使用圆角 SaaS 卡片或投影 |
| AI Image Acquisition Path | auto（本卷 15 张核定摄影素材已就绪于 `images/`，沿用 `image_prompts.json` 与 `image_prompts.md` 归档，不触发新 AI 生图） |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — 委托确认下的最终 Stage-2 主动值 true（工作流默认亦为 enabled）；读书会主讲需要 12 页完整的口语讲述线、口径冲突提醒与现场讨论抓手 |
| Custom Animations | enabled — 委托确认下的最终 Stage-2 主动值 true；全卷包含 6 处跨页 Slide-local `chapter-rail` Morph 链（P01→P05 与 P07→P09）、方向性擦除、核心数字轻度强调、旧体系退暗（`after_effect: dim`）与 P12 读书会 3 项交互式点击讨论触发器；结构化页面的 picture/text 槽为版式占位符，绝不参与 Morph |
| Narration Audio | disabled — 委托确认下的最终 Stage-2 主动值 false；现场主讲人讲述，无需旁白音轨 |
| Created Date | 2026-12-12 |

- **Template Application**: 委托确认后已安装库版式 `skills/ppt-master/templates/layouts/editorial_bleed/` 至本工程 `templates/`，完整使用其全部 10 个原型，`chapter_full`（P02、P07）与 `full_statement`（P06、P10）各用两次、其余 8 个各用一次，共 12 页。严格遵守结构化契约：Master 键 `editorial_bleed_master`、10 个 Layout 键、固定原子 `id`/几何与全部槽位 `id`/类型/`idx`/默认 `bounds` 一律保持不变；每页 scrim 仍作为 Slide 本地 `decoration` 置于图片槽之后。允许改动的为：(1) 将原型预览配色替换为本卷锁定的港口夜色板（`master-background` `#0B1220`，`split-bleed-accent`/`split-bleed-reverse-accent`/`full-statement-accent` `#E2761C`）；(2) 文字载体采用本卷锁定的字体栈与角色字号，并保证基线落在原槽位框内；(3) 照片载体 `preserveAspectRatio` 改为 `xMidYMid slice` 实现满幅出血裁切；(4) 按需微调 Slide 本地 scrim 渐变停靠点（含 P12 顶部浅天空的克制暗带），确保照片上文字对比度全部超过 4.5:1。Slide 本地新增的原生图表（P04、P10）、原生语义对照表（P06）、Office 预设编辑几何标记、来源行、「整理」徽标、P12 交互讨论触点与官方参考超链接均作为 Slide 本地对象排布于暗面留白或压暗安全区，不侵入任何版式占位符契约。

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 文字四边 80 px；图片不留边，至少触及一条画布边 |
| Content Area | 文字 80,80 – 1200,640；图片为整幅或原型声明的分幅区域 |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: narrative, showcase
- **Mode Behavior**: 以 1956 年 4 月 26 日那一船的三个具体数字开场，按“旧世界的代价 → 那一船与 97% 成本断崖 → 为什么它没有立刻改变世界 → 体系对照与标准三件事 → 战争把箱子推向亚洲 → 量化验证与代价量级 → 留给读书会的三个现场讨论题”推进张力弧；每章以可争论判断收束。页面节奏保持 showcase 的克制：一页一个核心主张，关键量化对照用原生横向条形图与暗底细线表直接呈现，解释留给讲者与备注。
- **Visual style**: custom
- **Visual Style References**: photo-editorial, editorial, data-journalism
- **Visual Style Behavior**: 满幅照片承担论证（photo-editorial）：每页图片至少触及一条画布边，文字反白压在黑色渐变 scrim 上，版面绝不出现圆角卡片或投影。层级由 editorial 杂志规矩建立：6 px/8 px 集装箱橙短棒作为章节与断言起笔，辅以克制的 Office 预设编辑几何（切角徽标 `snip1Rect`、引用方括号 `leftBracket`/`rightBracket`、流向箭头 `chevron`/`rightArrow`/`downArrow`、章节菱形 `diamond`）。证据层按 data-journalism 处理：无照片深底与分栏暗面承载原生横向条形图与细横线对照表，每一页外部事实附 16 px 来源行与年份，自建归类框架标「整理」，唯一热点色集装箱橙 `#E2761C` 只给核心数字、关键条柱与一个关键词。
- **Theme**: 港口夜色里的杂志长报道——深海蓝黑 `#0B1220` 作为底板，历史段落走暖灰单色调、当代段落走冷色夜景，同一张照片以“压暗预告 → 全幅展开”和“四格右下巨轮 → 整幅收束”构成跨页视觉连续性，Slide 本地 `chapter-rail` 携带橙色菱形标通过 Morph 在章节内部平滑迁移。
- **Tone**: 克制、具体、有实证分量、可现场争论；像《经济学人》或《国家地理》的跨页深度图版。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #0B1220 | 深海蓝黑底板，Master 背景；在分栏文字半幅与两张 `full_statement` 完整显现 |
| Secondary background | #16212F | 次级暗面，供表格表头、编辑呼出带与互动按钮底面使用 |
| Primary | #4A86B4 | 港口钢蓝，次级强调：对照条柱、方括号、徽标描边与次级路径标记 |
| Accent | #E2761C | 集装箱橙，全卷唯一热点：核心数字、主角条柱、章节短棒与关键判断词 |
| Secondary accent | #BCD4E8 | 浅钢蓝，章节眉标、`整理` 标记、图表标题与可点击参考链接 |
| Body text | #E8EFF6 | 反白主标题、正文与表格核心文本 |
| Secondary text | #C7D3DE | 来源行、归属行、章节描述与表格辅助说明 |
| Divider | #2B3A4C | 细横分隔线、图表轴线与表格水平细线 |
| Scrim | #000000 | 所有照片压字渐变的墨色（以 stop-opacity 分级，绝不用实心 rect） |
| Surface | #16212F | 暗面表头与克制编辑面板承托 |

### AI Image Strategy

- **Image Rendering**: custom
- **Image Rendering References**: corporate-photo, editorial
- **Image Rendering Behavior**: 沿用既有 15 张纪实摄影素材（已归档于 `images/`）：真实焦段与自然/码头工业光影，保留金属、混凝土与海面质感，不插画化、无画面文字与商标；历史段落降饱和偏暖灰，当代段落冷色夜景与集装箱橙暖点呼应。
- **Visual**: 港口、码头、岸桥门机、旧式散杂货作业、Ideal X 甲板、标准箱门、角件旋锁、军用补给码头与黎明超大集装箱船
- **Mood**: 工业的、有历史重量的纪实摄影图版

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 硬朗等粗黑体，压在照片上不被高光吃掉 | SimHei | Cambria | sans-serif |
| Body | 屏读与投影都稳的现代无衬线黑体 | Microsoft YaHei | Cambria | sans-serif |
| Display | 反白大字断言，方正收边 | SimHei | Cambria | sans-serif |
| Chapter title | 与 Title 同轴，放大至章节与断言尺度 | SimHei | Cambria | sans-serif |
| Chapter number | 衬线数字起笔，强化编辑杂志感 | Cambria | Cambria | serif |
| Quote | 引语居中对称，庄重清晰 | SimHei | Cambria | sans-serif |
| Hero number | 版面焦点衬线等高大数字 | Cambria | Cambria | serif |

- **Title stack**: SimHei, Cambria, sans-serif
- **Body stack**: Microsoft YaHei, Cambria, sans-serif
- **Display stack**: SimHei, Cambria, sans-serif
- **Chapter title stack**: SimHei, Cambria, sans-serif
- **Chapter number stack**: Cambria, SimHei, serif
- **Quote stack**: SimHei, Cambria, sans-serif
- **Hero number stack**: Cambria, SimHei, serif
- **Role rationale**: `chapter_number` 与 `hero_number` 采用 Cambria 衬线数字承担编辑刊物的视觉重量，中文标题与断言采用 SimHei 保证压图与远距投影的笔画稳固，正文、表格与图表标注使用 Microsoft YaHei 保证清晰度，全部为 Windows PowerPoint 预装字体。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 24 |
| Title | 40 |
| Subtitle | 30 |
| Annotation | 20 |
| Footnote | 16 |
| Display | 64 |
| Chapter title | 52 |
| Chapter number | 56 |
| Quote | 44 |
| Hero number | 150 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 照片页视线先落摄影主体，再沿渐变 scrim 由暗处进入文字；数据页与对比页遵循“大断言/大数字在左，实证图表/细线表在右”的杂志双栏读序，橙色只落在唯一焦点数与关键条柱上。
- **Composition tendency**: 每页只完成一个核心主张；照片全部按 `editorial_bleed` 原型满幅、半幅、三分幅或四分幅出血；图表与表格直接落在深海蓝底板上，用细横线与留白定边界，不用厚重圆角卡片。
- **Cross-page continuity**: Slide 本地组 `chapter-rail`（含橙色 `diamond` 预设标与章节文字）是全卷唯一 Morph 载体，在 P01→P02→P03→P04→P05 与 P07→P08→P09 之间实现 6 段平滑迁移；同一照片的“压暗预告 → 全幅展开”（P02→P03、P04→P05）与四格巨轮放大至整幅（P11→P12）保持静态取景延续；橙色短棒与切角 `snip1Rect`「整理」标跨页呼应。
- **Spacing posture**: 随 `page_rhythm` 呼吸变化——anchor 页简洁大气，dense 页以数据图表、细线表或三分/四分图版建立实证密度，breathing 页以居中引语或大数字配合精炼条形对照留出思考空间。
- **Spacing anchors**: 页边距 80 px；块间距 24 px；分栏栏距 80 px；圆角半径 3 px（仅用于原型强调短棒，不用于卡片）；正文行距 38 px。

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| icons/tabler-outline/ruler.svg | 尺寸、ISO 668 规格与度量口径 |
| icons/tabler-outline/lock.svg | 角件、旋锁、免版税公开接口 |
| icons/tabler-outline/stack-2.svg | 箱堆阵列、TEU 计量与可数性 |
| icons/tabler-outline/ship.svg | 船舶改装、航线与运力演进 |
| icons/tabler-outline/clock.svg | 装卸工时、在港周转与时间成本 |
| icons/tabler-outline/world.svg | 国际标准化与全球贸易影响 |
| icons/tabler-outline/message-circle.svg | 读书会现场讨论问题与交互触点 |
| icons/tabler-outline/anchor.svg | 港口枢纽、靠泊与地理变迁 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P04 | chart | horizontal_bar_chart | 直观对比 1956 年普通中型货船传统散杂货（$5.83/吨）与 Ideal X 集装箱估算（低于 $0.16/吨）单吨装卸成本断崖 |
| P06 | table | comparison_matrix | 按成本、工时、周转与系统衔接四项指标对比 1956 散杂货旧体系与 ISO 集装箱标准体系 |
| P10 | chart | horizontal_bar_chart | 对比 Bernhofen 等（2016）同一回归下 15 年累计双边贸易效应：完全集装箱化 517%、仅港口 258%、GATT 101%、FTA 60% |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cover_night_gantry.jpg | 1920×1072 | 16:9 | P01 封面主视觉：夜港门机与箱堆 | Photo | 整幅出血，画面下半保持低反差，让书名与三个数字压在最暗处 | adaptive | ai | Generated | 夜晚的集装箱码头，岸桥门机钢结构由下向上占据上半，远处箱堆泛出暖点，下半暗水面承托反白标题 | none | hero_page |
| breakbulk_1950s.jpg | 1920×1072 | 16:9 | P03 分栏页左半幅：集装箱之前的散杂货作业 | Photo | 半幅出血放在左侧，主体搬运动作居中，左右保留安全裁切余量 | adaptive | ai | Generated | 1950 年代杂货码头，码头工人从吊网搬卸麻袋与木箱，暖灰单色调纪实质感 | none | local |
| chapter1_duotone.jpg | 1920×1072 | 16:9 | P02 第一章底图：旧世界的单色调预告 | Derivative | 整幅出血，配合渐变洗片压暗成剪影预告，下一页全幅展开 | adaptive | ai | Generated | Derived from breakbulk_1950s.jpg; treatment=duotone; 将散杂货照片压成暖灰单色调预告 | none | local |
| idealx_deck.jpg | 1920×1072 | 16:9 | P04 分栏页右半幅：Ideal X 甲板上的铝箱 | Photo | 半幅出血放在右侧，铝箱队列沿透视线向甲板深处延伸 | adaptive | ai | Generated | 1950 年代改装油轮甲板，成排无标识铆接铝箱沿透视线排列 | none | local |
| quote_blur.jpg | 1920×1072 | 16:9 | P05 引语页底图：同一甲板的失焦版本 | Derivative | 整幅出血并大半径失焦，作为居中引语的均匀暗色场 | adaptive | ai | Generated | Derived from idealx_deck.jpg; treatment=blur; 对甲板照片做高斯模糊并降饱和 | none | local |
| iso_container_doors.jpg | 1920×1072 | 16:9 | P07 第二章底图：标准箱门与堆场 | Photo | 整幅出血，均匀洗片下箱门锁杆与角件块面依然清晰 | adaptive | ai | Generated | 黄昏集装箱堆场，素色标准箱门正对镜头，锁杆铰链与角件清晰可见 | none | hero_page |
| std_band_size.jpg | 1098×1920 | 0.57:1 | P08 左带：尺寸 | Photo | 竖带满高出血，钢尺量度箱角动作居中 | adaptive | slice | Generated | Sliced from sheet_standard_trio.png (1x3, cell 1) | none | local |
| std_band_lock.jpg | 1097×1920 | 0.57:1 | P08 中带：角件与旋锁 | Photo | 竖带满高出血，铸钢角件与旋锁特写居中 | adaptive | slice | Generated | Sliced from sheet_standard_trio.png (1x3, cell 2) | none | local |
| std_band_count.jpg | 1098×1920 | 0.57:1 | P08 右带：可数的箱堆 | Photo | 竖带满高出血，高空俯拍堆场箱阵居中 | adaptive | slice | Generated | Sliced from sheet_standard_trio.png (1x3, cell 3) | none | local |
| vietnam_supply_port.jpg | 1920×1072 | 16:9 | P09 整幅底图：军用补给码头 | Photo | 整幅出血，左侧方向性 scrim 压暗承托文字列，货轮与起重机偏右 | adaptive | ai | Generated | 1960 年代末军用补给码头，主体偏右三分之一，左侧开阔地坪供压字 | none | local |
| scale_cell_piers.jpg | 1920×1072 | 16:9 | P11 左上：空置的旧码头 | Photo | 四分之一幅出血，空置木栈桥透视居中 | adaptive | slice | Generated | Sliced from sheet_scale_quad.png (2x2, cell 1) | none | local |
| scale_cell_elizabeth.jpg | 1920×1072 | 16:9 | P11 右上：新建集装箱码头 | Photo | 四分之一幅出血，新建岸桥阵列居中 | adaptive | slice | Generated | Sliced from sheet_scale_quad.png (2x2, cell 2) | none | local |
| scale_cell_yard.jpg | 1920×1072 | 16:9 | P11 左下：当代港口夜间箱堆 | Photo | 四分之一幅出血，夜间超大箱堆阵列居中 | adaptive | slice | Generated | Sliced from sheet_scale_quad.png (2x2, cell 3) | none | local |
| scale_cell_megaship.jpg | 1920×1072 | 16:9 | P11 右下：黎明的超大集装箱船 | Photo | 四分之一幅出血，巨轮侧舷居中，与 P12 同主体放大呼应 | adaptive | slice | Generated | Sliced from sheet_scale_quad.png (2x2, cell 4) | none | local |
| closing_shanghai_dawn.jpg | 1920×1072 | 16:9 | P12 收束页整幅：黎明的超大船与港口 | Photo | 整幅出血，中段巨轮完整无遮挡，顶部浅天压克制暗带承托讨论触点，下三分之一暗水承托收束问句与出处链接 | adaptive | ai | Generated | 黎明海面超大集装箱船驶离港口，与 P11 右下格同一主体放大为整幅 | none | hero_page |

## IX. Content Outline

### Part 1: 那一船

#### Slide 01 - 封面

- **Audience move**: 以为这是一场枯燥的物流科普 → 被三个精确到日与小时的数字拽进 1956 年的历史转折现场
- **Relationships**: 书名与三个数字之间是 link（数字是“改变世界”断言的第一份证据）；三个数字之间是 order（日期 → 数量 → 工时）
- **Composition**: 使用原型 `01_hero_full`：整幅夜港门机照片，底部渐变 scrim 托起书名与三个数字，Slide 本地 `chapter-rail` 位于主标题上方，右上角配克制切角年份徽标 `1956 — 2025`
- **Title**: 集装箱如何改变世界
- **Core message**: 一艘改装油轮在 1956 年 4 月 26 日用不到 8 小时装完 58 个箱，这件事改写了整个现代世界经济
- **Content**:
  - 眉标（`chapter-rail`）：公司读书会 · 深度导读
  - 右上纪年徽标：`1956 — 2025`
  - 主标题：集装箱如何改变世界
  - 副标题（钩子）：1956 年 4 月 26 日 · 58 个铝箱 · 不到 8 小时
- **Images**: cover_night_gantry.jpg
- **Motion suggestion**: 照片淡入，随后 `chapter-rail`、主标题与副标题依次落位；`chapter-rail` 将向 P02 执行 Morph 迁移
- **Cover impact**: 钩子（binding）为“1956 年 4 月 26 日 · 58 个铝箱 · 不到 8 小时”这组具体数字；构图为 Reference
- **Fact IDs**: F004, F005, F007

#### Slide 02 - 第一章：一艘油轮改装的船

- **Audience move**: 不确定为什么从 1956 年讲起 → 接受“先看清集装箱出现之前把货装上船有多贵”的叙事起点
- **Relationships**: 章节号、章节名与章节描述为 parent（描述限定本章要回答的核心问题）
- **Composition**: 使用原型 `05_chapter_full`：整幅暖灰单色调压暗预告图，左对齐排布 `chapter-rail`、衬线章节号 `01` 与橙色切角短标、大号章节名与一行描述
- **Title**: 一艘油轮改装的船
- **Core message**: 在集装箱出现之前，把货装上船是全世界最贵、最慢的一段路
- **Content**:
  - 眉标（`chapter-rail`）：第一章 那一船
  - 章节号：01
  - 章节名：一艘油轮改装的船
  - 章节描述：在集装箱出现之前，把货装上船是全世界最贵的一段路
- **Images**: chapter1_duotone.jpg（P03 同一照片彩色半幅展开）
- **Motion suggestion**: `chapter-rail` 自 P01 Morph 迁移至本页左上；照片与 P03 构成静态压暗预告 → 展开延续，不参与 Morph
- **Fact IDs**: F006

#### Slide 03 - 旧世界的装卸

- **Audience move**: 只模糊听说“以前装船很慢” → 掌握成本、工时、人力与船期四组可复述的具体数字
- **Relationships**: 四条证据是 membership（同属“散杂货旧世界的代价”），并以 contrast 指向“陆海接口比海上航行更耗时间”的核心瓶颈
- **Composition**: 使用原型 `03_split_bleed`：左半幅满高 `breakbulk_1950s.jpg`，右半幅深海蓝黑承托 `chapter-rail`、橙色短棒、标题、四条量化事实、底部切角瓶颈呼出带与来源行
- **Title**: 装一吨货 5.83 美元
- **Core message**: 集装箱化之前，港口装卸本身就是全球运输里最贵、最慢、最耗人的一段
- **Content**:
  - 眉标（`chapter-rail`）：第一章 那一船
  - 成本：1956 年传统方式装一艘中型货船，约每吨 5.83 美元
  - 工时：20–25 吨货，散杂货方式需 18–20 个工时
  - 人力：码头工人单件负重常达 30–50 公斤，个别达 80 公斤
  - 船期：装卸耗时数天至数周，港口周转有时超过海上航行
  - 瓶颈呼出条：旧世界核心瓶颈——反复装卸打包使船停在港里比航行更久
  - 来源行：来源：Levinson《The Box》(2006)；Harold M. Levinson 等 (1971)
- **Images**: breakbulk_1950s.jpg
- **Motion suggestion**: `chapter-rail` 自 P02 Morph 迁移至右栏；主体证据先显现并在瓶颈呼出条切入后对旧世界列表执行退暗（dim），突出成本与周转痛点
- **Fact IDs**: F012, F013, F015, F016, F017

#### Slide 04 - 那一船：不到 8 小时

- **Audience move**: 记住旧世界普通中型货船每吨 5.83 美元 → 在 Ideal X 集装箱装船估算对照中亲眼看见约 97% 成本断崖的直观条形落差
- **Relationships**: 三条航行事实为 order（启航 → 载货 → 抵港），与下方横向成本条形图构成 contrast（传统 $5.83/吨 vs Ideal X <$0.16/吨）
- **Composition**: 使用原型 `04_split_bleed_reverse`：右半幅满高 `idealx_deck.jpg`，左半幅深海蓝黑上部排布 `chapter-rail`、橙色短棒、标题与精炼航次事实，下部暗面嵌入原生横向条形图与 `-97%` 下降箭头标，底部贴来源行
- **Title**: 那一船：不到 8 小时
- **Core message**: 同一条船、同一个航次，装卸成本从每吨 5.83 美元断崖式跌至 0.16 美元以下
- **Content**:
  - 眉标（`chapter-rail`）：第一章 那一船
  - 1956 年 4 月 26 日，Ideal X 由二战 T2 油轮改装，自纽瓦克港驶往休斯敦
  - 甲板 58 个 35 英尺铝箱，甲板下同载 15,000 吨散装石油
  - 不到 8 小时装船完毕，五天后抵达休斯敦
  - 成本断崖对照图（1956 单吨装卸成本，美元/吨）：传统散杂货 $5.83 vs Ideal X 集装箱估算低于 $0.16（降幅约 97%）
  - 来源行：来源：美国国家发明家名人堂；Levinson《The Box》(2006)
- **Visualization**: p04-loading-cost-chart（chart/horizontal_bar_chart）：1956 年单吨装卸成本横向条形对比图（传统散杂货 5.83 美元/吨 vs Ideal X 集装箱估算 0.16 美元/吨）
- **Native-ready**: p04-loading-cost-chart=yes
- **Images**: idealx_deck.jpg
- **Motion suggestion**: `chapter-rail` 自 P03 Morph 迁移至左栏；航次事实先出，随后原生条形图向右擦除展开，并对 `-97%` 成本断崖徽标执行轻度强调
- **Fact IDs**: F004, F005, F006, F007, F008, F012

#### Slide 05 - 无法量化？

- **Audience move**: 以为故事停在“省下 97% 装卸费” → 被作者本人的权威断言吊起“十年后到底怎么量化它”的悬念
- **Relationships**: 引语与归属行为 link，并与后半卷 Bernhofen 等（2016）的实证量化形成 contrast
- **Composition**: 使用原型 `06_quote_over_image`：整幅失焦甲板照片加径向暗角，左右以港口钢蓝 Office 预设方括号框住居中引语，`chapter-rail` 居中悬浮于引语上方
- **Title**: 无法量化？
- **Core message**: 连《The Box》作者本人都曾说它无法量化——这正是后半卷实证数字的张力所在
- **Content**:
  - 眉标（`chapter-rail`）：第一章 那一船
  - 引语：「集装箱对世界经济究竟有多重要，无法量化。」
  - 归属：马克·莱文森《The Box》(2006) 第 8 页 —— 十年后，有人把它量化了
- **Images**: quote_blur.jpg
- **Motion suggestion**: `chapter-rail` 自 P04 Morph 迁移至画面中轴；左右方括号与引语渐显，归属行延迟切入留下悬念
- **Fact IDs**: F019

### Part 2: 让所有人用同一个箱子

#### Slide 06 - 改变世界的不是铁盒子

- **Audience move**: 把集装箱理解成一件聪明的硬件发明 → 转向把它理解为一套替代旧体系的集体协议
- **Relationships**: 左栏大断言与“十年时间差”支撑行为 link；右栏四维对照表与左栏断言为 contrast（1956 散杂货旧体系 vs ISO 集装箱标准体系）
- **Composition**: 使用原型 `09_full_statement`：无照片深海蓝黑双栏编辑版面，左栏承托眉批、橙色短棒、三行大字断言与十年支撑行，右栏承托「整理」切角标、向右箭头桥接提示与暗底细横线原生语义对照表，底部贴来源行
- **Title**: 改变世界的不是铁盒子
- **Core message**: 光有箱子不够；直到 1965 年所有人同意用同一个盒子，集装箱才真正改写国际贸易
- **Content**:
  - 眉批：国际标准化 1965 年完成，国际贸易集装箱化采用 1966 年开始、1983 年结束
  - 大字断言：改变世界的不是铁盒子，而是所有人同意用同一个盒子
  - 支撑行：1956 到 1966，集装箱在美国国内走了十年才走向世界
  - 体系对照表（整理）：对比 1956 散杂货旧体系 vs ISO 集装箱标准体系——装卸成本（$5.83/吨 vs <$0.16/吨）、20–25 吨工时（18–20 工时 vs 约 2.5 分钟）、在港周转（数天至数周 vs Ideal X 不到 8 小时）、系统衔接（各家箱型不通用 vs 1965 定标 · 港铁一体）
  - 右端标注：整理
  - 来源行：来源：Levinson《The Box》(2006)；Harold M. Levinson 等 (1971)；Bernhofen、El-Sahli、Kneller (2016)
- **Visualization**: p06-system-comparison-table（table/comparison_matrix）：深海蓝细横线原生语义对照表（4 维度 × 2 体系）
- **Native-ready**: p06-system-comparison-table=yes
- **Motion suggestion**: 眉批先出并在核心断言与原生对照表入场时退暗（dim），用视觉权重聚焦“集体协议”与新旧体系落差
- **Fact IDs**: F007, F012, F013, F016, F017, F028, F046

#### Slide 07 - 第二章：让所有人用同一个箱子

- **Audience move**: 接受“标准重要”的抽象结论 → 准备拆解标准究竟靠哪三件具体设计立起来
- **Relationships**: 章节号、章节名与描述为 parent
- **Composition**: 使用原型 `05_chapter_full`：整幅黄昏箱门照片加渐变洗片，左对齐排布 `chapter-rail`、衬线章节号 `02` 与橙色切角短标、章节名与一行描述
- **Title**: 让所有人用同一个箱子
- **Core message**: 标准化不是技术难题，是一次关于放弃自有方案的集体决定
- **Content**:
  - 眉标（`chapter-rail`）：第二章 让箱子通用
  - 章节号：02
  - 章节名：让所有人用同一个箱子
  - 章节描述：标准化不是技术问题，是一次关于放弃的集体决定
- **Images**: iso_container_doors.jpg
- **Motion suggestion**: 本页重启第二段 `chapter-rail` Morph 链（向 P08、P09 连续迁移）
- **Fact IDs**: F028

#### Slide 08 - 让标准成立的三件事

- **Audience move**: 以为标准只是“统一长宽高” → 看清尺寸、接口（免版税旋锁）与计量语言（TEU）三者环环相扣
- **Relationships**: 三条竖带为 membership（同属“标准成立的三个条件”）且内部为 order（01 尺寸 → 02 角件与旋锁 → 03 计量单位 TEU），由两枚橙色 `chevron` 标明递进方向
- **Composition**: 使用原型 `07_triptych`：三条等宽满高竖带照片配顶部与底部强渐变 scrim，顶部放置标题、`chapter-rail`、`整理` 切角标与来源行，底部三格以 `tabler-outline` 线性图标、橙色 `chevron` 递进箭头与字幕呈现三件事
- **Title**: 让标准成立的三件事
- **Core message**: 尺寸、免版税接口与 TEU 计量同时成立，箱子才从“某家公司的箱”变成“所有人的箱”
- **Content**:
  - 眉标（`chapter-rail`）：第二章 让箱子通用；右端标注：整理
  - 字幕一（01 尺寸）：ISO 668 把 20 英尺箱定为 6058×2438×2591 mm，40 英尺箱长 12192 mm
  - 字幕二（02 角件）：ISO/R 1161（1970）首发；坦特林格说服 Sea-Land 放弃旋锁专利、免版税公开
  - 字幕三（03 计量）：有 20 英尺基准才有 TEU——20 英尺箱记 1，40 英尺箱记 2
  - 来源行：来源：ISO 668:2020 / ISO 1161:2016 目录；Eurostat 与 UN ESCWA 统计定义；毫米数值经百科条目转引
- **Images**: std_band_size.jpg、std_band_lock.jpg、std_band_count.jpg（同母版三格，光影与色温统一）
- **Motion suggestion**: `chapter-rail` 自 P07 Morph 迁移至本页标题下方；三格按 01 → 02 → 03 顺序依次亮出图标与字幕
- **Fact IDs**: F020, F024, F026, F027, F029, F030, F031

#### Slide 09 - 战争把箱子推到亚洲

- **Audience move**: 以为标准定好后全球航线就自然水到渠成 → 发现真正引爆跨太平洋网络的是军方补给合同与回程空箱
- **Relationships**: 三条事实为 order（国防部合同 → 收入占比 → 回程空箱开出横滨航线），底部条纹箭头路径条把因果链路压缩为一眼可读的机制图式
- **Composition**: 使用原型 `02_hero_side_scrim`：整幅军用补给码头照片，左侧强方向性 scrim 承托 `chapter-rail`、标题、三条量化事实、底部 `stripedRightArrow` 回程路径条与来源行
- **Title**: 战争把箱子推到亚洲
- **Core message**: 把集装箱推向亚洲的不是和平贸易，而是越战补给合同与为避免空驶而生的回程航线
- **Content**:
  - 眉标（`chapter-rail`）：第二章 让箱子通用
  - 1967–1973 年，Sea-Land 每月向中南半岛运送 1,200 个集装箱，累计自美国国防部获 4.5 亿美元
  - 1971 财年越南合同收入 1.02 亿美元，占公司销售额 30%
  - 1968 年 3 月开通日本航线，每月自横滨发六个航次——回程空箱造就亚洲出口干线
  - 机制路径条：美军补给去程 → 回程空箱 → 横滨亚洲出口干线
  - 来源行：来源：Marc Levinson, Forbes (2006)；Bernhofen 等 (2016) 工具变量设定
- **Images**: vietnam_supply_port.jpg
- **Motion suggestion**: `chapter-rail` 自 P08 Morph 迁移至本页标题上方；主体事实淡入后，底部机制路径条向右擦除收束本章因果
- **Fact IDs**: F065, F066, F068, F069

### Part 3: 代价与今天的量级

#### Slide 10 - 被量化的那个数

- **Audience move**: 回想起 P05 那句“无法量化” → 拿到一个可复述、且有同回归贸易政策标尺与港铁多式联运对照的权威数字
- **Relationships**: 左侧巨型 `+248%`（当期效应）与右侧 15 年累计条形图构成 parent + contrast（既证明远超 FTA/GATT，又证明完全集装箱化 517% 相对仅港口 258% 的翻倍差距）
- **Composition**: 使用原型 `09_full_statement`：无照片深海蓝黑双栏编辑版面，左栏保留橙色短棒、巨大 Cambria 衬线 `+248%` 与当期/累计支撑行，右栏嵌入深底原生横向条形图对比同回归四项 15 年累计效应，辅以 `整理` 切角标与多式联运放大提示
- **Title**: 被量化的那个数
- **Core message**: 完全集装箱化（港口＋铁路）使工业化国家双边贸易当期提高 248%、15 年累计提高 517%，量级远超同期贸易自由化
- **Content**:
  - 眉批（当期对照）：同一回归当期效应：自由贸易协定 +37% · GATT 双边成员 +40.2% · 完全集装箱化 +248%
  - 焦点主数字：+248%
  - 支撑行：完全集装箱化（港口＋铁路）：当期 +248%，15 年累计 +517%
  - 15 年累计平均处理效应（ATE）原生横向条形图：完全集装箱化（港+铁）517%、仅港口集装箱化 258%、GATT 双边成员 101%、自由贸易协定（FTA）60%
  - 右端标注：整理
  - 来源行：来源：Bernhofen、El-Sahli、Kneller，《Journal of International Economics》2016 年第 98 卷
- **Visualization**: p10-trade-impact-chart（chart/horizontal_bar_chart）：工业化国家 15 年累计双边贸易平均处理效应横向条形图（517% / 258% / 101% / 60%）
- **Native-ready**: p10-trade-impact-chart=yes
- **Motion suggestion**: 眉批先行，巨型 `+248%` 淡入后做轻度放大强调，随后右侧 15 年累计条形图向右擦除展开，与支撑行共同收束核心结论
- **Fact IDs**: F041, F043, F045, F046, F047

#### Slide 11 - 代价与量级

- **Audience move**: 只看到贸易红利 → 同时直面码头岗位与旧港消逝的代价，以及今天单港五千万与单船两万四千箱的巨量尺度
- **Relationships**: 四格既是 contrast（上排历史代价与新港原型 ↔ 下排当代巨量规模），内部又是 order（01 旧码头衰落 → 02 新码头原型 → 03 单港吞吐 → 04 最大船型），第四格与 P12 为 link（同一巨轮放大为整幅）
- **Composition**: 使用原型 `08_image_grid_four`：四格等分照片满幅出血，每格底部强渐变 scrim 承托字幕（遵循该原型无页面标题约定），上下排中缝处以精巧橙/蓝 `chevron` 标明时序演进，右下角贴来源行
- **Title**: 代价与量级
- **Core message**: 同一场变革，一面是纽约港码头岗位减半与曼哈顿货运消失，另一面是今天上海港 5,151 万 TEU 与单船 24,346 TEU
- **Content**:
  - 字幕一：纽约港在册码头工人从 1953 年 5 万余人降到 1967 年 2.3 万人
  - 字幕二：1962 年伊丽莎白港启用，90 英亩 Sea-Land 码头成为此后集装箱码头原型
  - 字幕三：上海港 2024 年 5,151 万 TEU，全球首个突破 5,000 万 TEU 的港口
  - 字幕四：MSC Irina 24,346 TEU，长 399.9 米；1956 年那一船约合 100 TEU
  - 来源行：来源：纽新港务局；Seatrade Maritime (2024)；Port Houston；1971 年专著转引
- **Images**: scale_cell_piers.jpg、scale_cell_elizabeth.jpg、scale_cell_yard.jpg、scale_cell_megaship.jpg（同母版四格冷调统一；右下格与 P12 同主体）
- **Motion suggestion**: 四格按 01 → 02 → 03 → 04 顺序依次显现，每条字幕紧随所解释的图像之后进场
- **Fact IDs**: F009, F053, F059, F071, F073

#### Slide 12 - 下一个集装箱

- **Audience move**: 把集装箱当成一段已经结束的历史 → 现场点击展开三个读书会讨论切口，并带着“今天谁在制定下一个集装箱标准”的问题离场
- **Relationships**: 船队运力七倍增长的眉批与收束问句为 link；顶部三组交互讨论触点为 membership（分别从标准让利、转型代价、当下映射三个角度切入现场讨论）；底部三条官方出处链接为参考溯源
- **Composition**: 使用原型 `10_closing_full`：整幅黎明巨轮照片居中完整呈现，顶部浅天空以克制暗带承托 3 组左右并列的读书会点击讨论触点（按钮在上、揭示追问在下，彼此无重叠且不遮挡巨轮），下三分之一暗水与底部渐变 scrim 承托船队眉批、大号收束问句、讨论主线与三条可点击原生参考超链接
- **Title**: 下一个集装箱
- **Core message**: 真正稀缺的从来不是运力，而是让各方愿意放弃自有方案的那套标准——下一个集装箱会出现在哪里？
- **Content**:
  - 顶部读书会现场讨论触点（点击按钮展开追问）：
    - 议题 01（点击展开）：标准谁来让利？—— 坦特林格放弃旋锁专利费，今天谁愿开放接口？
    - 议题 02（点击展开）：代价谁来承担？—— 纽约码头工人 14 年减半，效率红利如何再分配？
    - 议题 03（点击展开）：下一个盒子在哪？—— 哪个行业正处在 1956 年那艘船的节点？
  - 眉批：全球集装箱船队运力：2000 年 450 万 TEU → 2025 年约 3,360 万 TEU（增长逾七倍）
  - 收束句：下一个集装箱，会是什么？
  - 讨论行：讨论：标准带来的红利由谁拿走，代价又由谁承担？
  - 参考溯源与出处行：来源：AXSMarine 引 Alphaliner (2025) ｜ 延伸核对：Bernhofen 等 (JIE 2016) · ISO 668:2020 标准目录 · UNCTAD 海运述评 (2024)
- **Hyperlinks**: Bernhofen 等 (JIE 2016) → https://econpapers.repec.org/RePEc:eee:inecon:v:98:y:2016:i:c:p:36-50 ; ISO 668:2020 标准目录 → https://www.iso.org/standard/76912.html ; UNCTAD 海运述评 (2024) → https://unctad.org/publication/review-maritime-transport-2024
- **Images**: closing_shanghai_dawn.jpg
- **Motion suggestion**: 照片、船队眉批、收束问句与讨论行按阅读顺序进场；顶部 3 枚讨论按钮随页常驻可见，现场主讲人可按任意顺序点击各自按钮（`trigger_shape`）逐条揭开对应追问
- **Closing impact**: 收束判断（binding）为“真正稀缺的不是运力，而是让各方愿意共用的那套标准”，以开放问句与三枚现场可点击讨论触点交给读书会讨论；构图为 Reference
- **Fact IDs**: F020, F039, F041, F050

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 每页写给主讲人的简体中文口语讲述线：先自然承接上一页，再展开页面上图表、对照表与摄影图版背后的因果细节，最后给出可抛给现场的停顿或点击讨论引导。所有外部数字在备注中保持与 `sources/container_shipping_research.facts.json` 一致的出处与年份，绝不引入研究包之外的新事实；相关页明确提醒研究补充包末节的口径冲突（第二作者实为 El-Sahli、1956 成本取 5.83 美元/吨、越南月运量取 1,200 个、麦克莱恩生年取 1913、ISO 668 首版年份三说并存、就业数字出自 1971 年专著二级转引）。
- **Total duration**: 约 25 分钟（12 页，平均每页约 2 分钟，P05、P10 与 P12 点击讨论环节留出互动停顿）
- **Notes style**: conversational — 读书会主讲口吻，自然顺口，可现场直接讲述
- **Presentation purpose**: 先用 1956 年那一船把话题从物流常识拉到历史转折，再以量化图表与体系对照解释标准化与多式联运两个机制，最后交代代价与今天的量级，并留下可现场互动讨论的开放问题
