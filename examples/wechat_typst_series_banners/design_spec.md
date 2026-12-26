<!-- ppt-master-schema: design-spec/v1 -->
# 《Typst 入门》公众号连载头图系列（校样台） - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 52_opt_wechat_typst_banners_wechat_20261226 |
| Canvas Format | WeChat Article Header (900×383) |
| Outline Mode | planned |
| Page Count | 6 |
| Primary Language | zh-CN |
| Target Audience | 关注现代文档排版与技术写作的微信公众号读者（零 Typst 前置基础，移动端信息流缩略图浏览） |
| Communication Intent | 制作《Typst 入门》四篇连载文章及封面/完结关注引导的 6 帧公众号横幅系列，清晰传达 Typst 极速编译、语义标记、数学直写与中文排版最小配置 |
| Desired Audience Outcome | 在手机信息流缩略图尺寸下迅速识别连载期号与核心亮点，点击阅读并关注公众号完整跟读四篇教程 |
| Core Message / Ask / Action | 少配置样式，也能排出精良文档；关注本号，跟完四篇《Typst 入门》 |
| Reading Mode | balanced |
| Image Usage | none |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Required Coverage | 完整呈现 typst-doc-cn 封面总览、01 导引、02 标记语法、03 数学公式（含原生 OMML 集合公式）、04 中文排版（五大痛点与最小配置）及 06 关注引导（含原生四篇索引表），全部 6 帧兼顾移动端缩略图高可读性与跨页 Morph 连续性 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | WeChat Article Header |
| viewBox | `0 0 900 383` |

## III. Visual Theme

### Theme Style
- **Mode**: instructional
- **Visual style**: swiss-minimal

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF8F5 | 宣纸温白校样台主底色 |
| Secondary background | #FFFFFF | 纯白校样卡片与排印预览区底色 |
| Primary | #141619 | 印刷墨黑排字条、代码区底色与主标题墨色 |
| Accent | #D92D20 | 校对红竖标（排字插入光标）、当前章轨高亮与关键语义强调 |
| Secondary accent | #C82820 | 深校对红辅助标注与收束重点 |
| Body text | #1C1F24 | 正文与对照条目主文字色 |
| Secondary text | #575B63 | 眉标、出处注记与辅助说明文字色 |
| Divider | #D8D5CE | 瑞士网格细分割线与校样台标尺线 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| 06 | table | table/record_table | 四篇连载核心主题与代表语法速查索引表 |

## IX. Content Outline

### Part 1: 封面与四篇连载导览

#### Slide 01 - 系列封面：Typst 入门 · 少配置样式，也能排出精良文档

- **Audience move**: 建立《Typst 入门》瑞士校样台品牌第一印象，一眼看懂连载价值与四篇结构
- **Relationships**: 四篇连载顺序导览（01 导引 → 02 标记语法 → 03 数学公式 → 04 中文排版）与三项校样规格并列摘要
- **Rhythm**: anchor
- **Title**: Typst 入门
- **Core message**: 少配置样式，也能排出精良文档——逐字取自 typst-doc-cn，零前置基础四篇上手
- **Cover impact**: 左侧高反差大号标题「Typst 入门」紧贴校对红排字插入光标，右侧印刷墨黑校样规格板与底部四篇连载导览标尺形成鲜明出版级校样台气质
- **Content**:
  - 眉标：`TYPST-DOC-CN · 公众号入门连载` | `校样台 · 01—04 四篇导览`
  - 主标题：`Typst 入门`（紧贴校对红竖标光标）
  - 副标题：`少配置样式，也能排出精良文档`
  - 说明：`逐字取自 typst-doc-cn 教程源码 · 零前置基础循序上手`
  - 校样规格摘要（`PROOF · 校样规格`）：导出格式 `PDF · SVG · PNG`；三种模式 `标记 · 脚本 · 数学`；开源许可 `Apache-2.0`
  - 四篇导览标尺：`01 导引` 从文档到即时预览 · `02 标记语法` 语义先行 · 少配样式 · `03 数学公式` 一对 `$` 进入数学模式 · `04 中文排版` 五类问题与最小配置
- **Motion suggestion**: 系列主标「Typst 入门」与校对红光标建立跨页 Morph 起点，为第 2 帧顶栏跑头与章轨 01 光标衔接铺路

#### Slide 02 - 第 01 篇：导引 — 从文档到即时预览

- **Audience move**: 理解 Typst 的双重身份，记住两条核心 CLI 命令并知道三种运行环境如何选择
- **Relationships**: Typst 核心定义 → 两条 CLI 编译/监视命令（compile / watch）→ 产物格式（pdf/svg/png）与三种运行环境（WebAPP / VSCode / typst-cli）并列对照
- **Rhythm**: dense
- **Title**: 导引：从文档到即时预览
- **Core message**: Typst 既是现代标记语言也是极速编译器，一条 `typst watch` 即可实现增量编译与即时预览
- **Content**:
  - 顶栏跑头与章轨：`Typst 入门` · `TYPST-DOC-CN · 校样台` · 章轨高亮 `01`（`01 / 02 / 03 / 04 / 完`）
  - 篇章标号：`01` · `PART 01 · INTRODUCTION`
  - 核心定义（`introduction.typ · L15`）：Typst 既是现代标记语言，也是极速编译器——易于学习、编译快、可编程
  - 核心 CLI 命令（`introduction.typ · L84, L90`）：`typst compile file.typ`（单次编译）；`typst watch file.typ`（增量监视 · 即时预览）
  - 排版产物：`file.pdf` · `.svg` · `.png`
  - 三大运行环境：`WebAPP`（WASM 即时预览，开箱即用）；`VSCode`（Tinymist 插件，本地离线编辑）；`typst-cli`（原生命令行，灵活组合阅读）
- **Motion suggestion**: 从第 1 帧通过 Morph 将主标平滑收缩至左上顶栏跑头，校对红光标推进至章轨 `01`

#### Slide 03 - 第 02 篇：标记语法 — 语义先行

- **Audience move**: 通过源码与排印效果逐行对照，直观感受「样式附加到语义上」的极简写法
- **Relationships**: 核心原则统领左侧 5 行 Typst 源码与右侧 5 行排版结果的 1 对 1 对比映射（contrast）
- **Rhythm**: dense
- **Title**: 标记语法：语义先行
- **Core message**: 所有样式都是附加到语义上的——5 条轻符号即可写出标题、强调与两类列表
- **Content**:
  - 顶栏跑头与章轨：`Typst 入门` · `TYPST-DOC-CN · 校样台` · 章轨高亮 `02`
  - 篇章标号：`02` · `PART 02 · MARKUP`
  - 核心原则（`writing-markup.typ · L91`）：`所有样式都是附加到语义上的`
  - 源码与排版结果逐行对照（`writing-markup.typ · L61, L63, L119, L186, L192`）：
    1. `= 一级标题` → 一级标题（`H1`）
    2. `== 二级标题` → 二级标题（`H2`）
    3. `着重语义：这里有一个 *重点！*` → 着重语义：这里有一个 **重点！**（`strong`）
    4. `- 无编号列表` → `• 无编号列表`（`list`）
    5. `+ 有编号列表` → `1. 有编号列表`（`enum`）
- **Motion suggestion**: 沿用第 2 帧顶栏跑头与章轨，校对红光标通过 Morph 平滑移至 `02`

#### Slide 04 - 第 03 篇：数学公式 — 用一对 `$` 进入数学模式

- **Audience move**: 掌握 `$` 行间/行内留空规则及英文直写数学符号，看到清爽的数学排印校样
- **Relationships**: 留空/紧贴规则 + 暗色源码条（含符号直写映射）→ 下方纯白校样区的居中排印结果（order）
- **Rhythm**: breathing
- **Title**: 数学公式：用一对 `$` 进入数学模式
- **Core message**: `$` 内侧留空即居中行间公式、紧贴即行内公式，数学符号用英文直写即可排印
- **Mathematical content**: A = \{x \mid x \in \mathbb{N} \land x < 10\}
- **Content**:
  - 顶栏跑头与章轨：`Typst 入门` · `TYPST-DOC-CN · 校样台` · 章轨高亮 `03`
  - 篇章标号：`03` · `PART 03 · MATH`
  - 核心规则（`writing-math.typ · L15`）：`$` 内侧两侧留空排为行间公式（默认居中），紧贴字符排为行内公式；数学符号按英文直写
  - Typst 集合定义源码（`writing-math.typ · L21`）：`$ A = {x | x in NN and x < 10} $`
  - 符号直写映射：`in → ∈` · `NN → ℕ` · `and → ∧`
  - 居中排印校样区：呈现标准行间集合公式 `A = {x | x ∈ ℕ ∧ x < 10}`（原生 OMML 渲染，不附带技术元文案，不绑定 Morph）
- **Motion suggestion**: 顶栏跑头保持稳定，校对红光标通过 Morph 移至 `03`；Morph 严禁绑定数学公式容器

#### Slide 05 - 第 04 篇：中文排版 — 五类常见问题与最小配置

- **Audience move**: 快速扫清中文排版五大高频痛点，直接抄走两行最小 `#set` 配置并看到真实首段缩进效果
- **Relationships**: 左侧五大高频痛点清单（突出 01 字体与 02 空白）与右侧两行最小配置源码及生效校样预览左右呼应（link）
- **Rhythm**: dense
- **Title**: 中文排版：五类常见问题与最小配置
- **Core message**: 两行 `#set text` 与 `#set par` 即可解决字体回退与中文首段缩进两大核心痛点
- **Content**:
  - 顶栏跑头与章轨：`Typst 入门` · `TYPST-DOC-CN · 校样台` · 章轨高亮 `04`
  - 篇章标号：`04` · `PART 04 · CHINESE`
  - 五大高频痛点（`writing-chinese.typ · L9–13`）：`01 字体`（思源宋体与西文回退 · 重点）；`02 空白`（首段缩进与换行空格 · 重点）；`03 语义`（楷体着重替西文斜体）；`04 特殊排版`（中文编号均排与竖排）；`05 参考文献`（国标样式与中文著录）
  - 最小可用配置（`writing-chinese.typ · L56, L234`）：
    - `#set text(font: "Source Han Serif SC", lang: "zh", region: "cn")`
    - `#set par(first-line-indent: (amount: 2em, all: true))`
  - 生效校样预览：展示「首段也缩进。」的真实中文段落首行缩进与全角标点排印效果（思源宋体 · `zh` · `2em` 首行缩进）
- **Motion suggestion**: 顶栏跑头保持稳定，校对红光标通过 Morph 移至 `04`

#### Slide 06 - 系列完结与关注引导（四篇合集速查索引）

- **Audience move**: 浏览四篇核心主题与代表语法总览，产生收藏与关注公众号跟完连载的行动意愿
- **Relationships**: 左侧系列完结校记与关注号召配对右侧四篇合集三列速查表（membership）
- **Rhythm**: anchor
- **Title**: 关注本号，跟完四篇
- **Core message**: 零前置基础，按 01—04 四篇顺序从即时预览走到中文成稿
- **Native-ready**: p06-series-index-table=yes
- **Content**:
  - 顶栏跑头与章轨：`Typst 入门` · `TYPST-DOC-CN · 校样台` · 章轨高亮 `完`
  - 眉标：`系列完结校记 · 01—04`
  - 行动号召：`关注本号，跟完四篇`
  - 副文：`零前置基础，按四篇顺序从即时预览走到中文成稿。`
  - 出处校记：`typst-doc-cn · Apache-2.0`
  - 四篇合集速查索引表（原生表格 `p06-series-index-table`，三列 `篇目 | 核心主题 | 代表语法`）：
    - `01` | `导引与即时预览` | `typst watch file.typ`
    - `02` | `标记与语义先行` | `= 标题 · *着重* · -/+`
    - `03` | `数学模式公式` | `$ ... $ 行间 / 行内`
    - `04` | `中文排版配置` | `#set text / #set par`
- **Motion suggestion**: 顶栏跑头保持稳定，校对红光标通过 Morph 推进至终点 `完`；Morph 严禁绑定原生索引表容器

## Forbidden

- No bitmap, photo, or AI-generated images (user)
- No technical meta-text such as "PowerPoint 原生可编辑 OMML 公式" or "PPT Master" on visible banners (user)
- Do not bind Morph anchors to the OMML equation or the native table container (user)
- Do not use high-risk missing-glyph Unicode symbols such as ↗, ↘, ▸, or ➔ (user)
