<!-- ppt-master-schema: design-spec/v1 -->
# wechat_typst_series_banners - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | wechat_typst_series_banners |
| Canvas Format | WeChat Article Header (900×383) |
| Page Count | 6 |
| Primary Language | zh-CN |
| Target Audience | 微信公众号“Typst 入门”四篇技术连载的中文读者（高校学生、科研写作者与技术文档作者，尚未系统学过 Typst） |
| Communication Intent | 建立高辨识度的四篇连载公众号头图系列体系；每篇以逐字取自 typst-doc-cn 教程源码的真实语法与即时排版结果对照激发点击阅读兴趣；文末收束完整路线促成关注 |
| Desired Audience Outcome | 读者在信息流缩略图尺寸下能一眼认出同一系列、立刻读懂当前篇目的主题与一条真实 Typst 语法，并在文末明确四篇学习顺序进而关注本号 |
| Core Message / Ask / Action | Typst 让你少配置样式也能排出精良文档——四篇上手导引、标记语法、数学公式与中文排版 |
| Delivery Context | 微信公众号文章头图（900×383 2.35:1 横幅）及原生 PowerPoint 演示复用；缩略图快速扫读优先，保留原生可编辑公式、表格与 Morph 转场 |
| Artifact Afterlife | 作为公众号系列头图母稿长期复用与二次编辑，同时作为原生 PowerPoint 校样台排版与公式/表格/Morph 展示标杆 |
| Reading Mode | presentation |
| Content Strategy | 紧贴 typst-doc-cn 源码事实，所有展示的 Typst 语法片段均逐字取自 archived `.typ` 源文件，文字表达提炼为高辨识度横幅主标与校样注释 |
| Design Style | 校样台（Proof Table）瑞士网格排版系统：暖档案校样纸底、裁切线与极细基线网格、印墨黑宋体大字、校对红插入光标与章轨指示、墨黑等宽排字条；纯平面零位图 |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction (object animations and 10 Morph pairs across 5 transitions) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-13 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | WeChat Article Header |
| Dimensions | 900 × 383 |
| viewBox | `0 0 900 383` |
| Margins | Top 18px (running bar) / Bottom 24px / Left 46px / Right 46px (outer crop marks inset at 16px) |
| Content Area | `x=46..854` (width 808px), `y=66..356` (height 290px) below the running proof bar |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional
- **Mode Behavior**: 系列识别横幅教学组：头图确立系列主标、核心主张与四篇标尺；四张章节横幅遵循“章节序号 + 核心主题 + 逐字源码与排版结果直接对照”的阶梯式入门结构，帮助读者一眼理解语法与结果的因果关系；文末收束为四篇索引与关注动作。标题采用凝练名词短语或短主张。
- **Visual style**: custom
- **Visual Style References**: swiss-minimal
- **Visual Style Behavior**: 校样台（Proof Table）瑞士排版美学：严格模块网格、清晰左对齐与克制留白，叠加印刷校样语言——四角裁切线、极细水平基线网格、校对红插入光标与章轨游标、墨黑等宽排字条配高可读语法色、宋体大字标题配黑体洁净标签；纯平面、无投影、无渐变、零位图，所有视觉记号均服务于排版信息与章节定位。
- **Theme**: 暖档案校样纸与印墨黑构成的瑞士编辑部校样台；跨页母题为“四角裁切线 + 顶栏系列跑头 + 校对红游标章轨”（头图处主标为大字展示、红光标作排字插入符；P02–P06 中系列名缩入左上跑头、红光标滑入右上章轨逐篇推进，作为 Morph 视觉连续锚点）。
- **Tone**: 精确、克制、专业出版质感、高对比缩略图易读。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | `#FAF7F2` | 暖档案校样纸底色（主画布） |
| Secondary background | `#F1ECE3` | 校样结果纸片、表头浅底与次级区隔面 |
| Primary | `#17191C` | 深印墨黑，用于主标题、章号与核心强调字 |
| Accent | `#CF3B2A` | 校对红，用于插入光标、当前章轨游标、重点标引与符号高亮 |
| Secondary accent | `#7EC8A7` | 薄荷青，仅用于墨黑排字条内的值/字符串/参数语法高亮 |
| Body text | `#17191C` | 正文与排版结果样张主字色 |
| Secondary text | `#595E66` | 石墨灰，用于副标、出处行、注释与非当前章号 |
| Divider | `#D8D2C8` | 极细基线网格、四角裁切线、分栏细线与表格水平线 |
| Code background | `#1A1D22` | 墨黑排字条底色 |
| Code text | `#F4F1EA` | 墨黑排字条默认等宽语法字色 |
| Code keyword | `#E8715D` | 墨黑排字条关键字、命令与标记定界符高亮 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Editorial Song serif | SimSun | Georgia | serif |
| Body | Clean grotesque sans | Microsoft YaHei | Arial | sans-serif |
| Display | Monumental Song serif | SimSun | Georgia | serif |
| Code | Crisp technical monospace | Consolas | Microsoft YaHei | monospace |

- **Role rationale**: `Display` 承载封面超大主标与章节编号以保持编辑出版宋体气质；`Code` 专用于墨黑排字条中的逐字 Typst 源码与命令行，确保符号与空格清晰可辨。
- **Title stack**: `SimSun, Georgia, serif`
- **Body stack**: `Microsoft YaHei, Arial, sans-serif`
- **Display stack**: `SimSun, Georgia, serif`
- **Code stack**: `Consolas, Microsoft YaHei, monospace`

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 78 |
| Title | 38 |
| Subtitle | 24 |
| Lead | 22 |
| Body | 20 |
| Code | 18 |
| Annotation | 16 |
| Footnote | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 信息流缩略图第一眼锁定“系列名/章号 + 粗体宋体主题词”，第二眼落入高对比墨黑排字条中的逐字 Typst 语法，第三眼横向或纵向扫读对应的真实排版结果与一句话规则要点。
- **Composition tendency**: 每一张横幅共享同一套校样台外框（裁切线、顶栏跑头与右上五段章轨），但主区版式随内容语义变化——P01 大字展示配底栏四篇标尺，P02 左文右工作台，P03 左右源码/样张双栏对照，P04 上代码条下居中大型数学公式样张，P05 五类中文问题标尺配底部配置条，P06 左关注收尾配右四行原生系列索引表。
- **Cross-page continuity**: `series-title`（“Typst 入门”）从 P01 封面主标 Morph 缩小至 P02–P06 左上跑头；`proof-cursor`（校对红竖标）从 P01 主标右侧排字插入符 Morph 滑入 P02–P06 右上章轨，依序停靠 `01 → 02 → 03 → 04 → 完`。
- **Spacing posture**: 随页面节奏切换——P01 与 P06 为高留白 `anchor` 锚点页，P02–P05 为紧凑清晰的 `dense` 教学对照页。
- **Spacing anchors**: `page_margin=46`, `block_gap=18`, `column_gutter=28`, `corner_radius=2`, `body_leading=30`

## VI. Icon Usage Specification

- **Primary bundled library**: none

| Icon Path | Suitable Scenarios |
| --- | --- |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P06 | table | record_table | Summarize the 4-article Typst tutorial roadmap (chapter index, topic, and core syntax) in a crisp native semantic table |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## IX. Content Outline

### Part 1: 系列封面

#### Slide 01 - 系列头图：Typst 入门

- **Audience move**: 在公众号信息流中掠过封面 → 一眼识别“Typst 入门”四篇系统连载并理解其“少配置、精排版”的核心价值。
- **Relationships**: `series-title`（系列主标）与 `claim`（核心主张）构成主从阐述（parent）；`chapter-ruler` 中的 01–04 四篇节点构成先后学习序列（order）。
- **Composition**: 校样台大留白封面。顶部极细元信息行标注出处与连载编号；视觉中心偏左布置超大宋体系列名“Typst 入门”，紧贴标题右侧竖立高对比校对红排字插入光标；下方附一句核心主张与精简副标；底栏贯穿全宽的四段式校样标尺横向展开 01–04 章节名。
- **Cover impact**: 绑定钩子——用印刷校样台的裁切线、超大宋体字与校对红插入光标直接建立“现代排版语言”的第一视觉直觉，承诺“少配置样式，也能排出精良文档”。
- **Title**: Typst 入门
- **Core message**: 少配置样式，也能排出精良文档——四篇掌握现代排版语言 Typst。
- **Content**:
  - 顶栏元信息：`TYPST-DOC-CN · APACHE-2.0` / `公众号四篇入门连载 · 校样台`
  - 系列主标：`Typst 入门`（配合校对红排字插入光标 `proof-cursor`）
  - 核心主张：`少配置样式，也能排出精良文档`
  - 副说明：`基于 typst-doc-cn 教程源码 · 零前置基础循序上手`
  - 底栏四篇导览标尺：`01 导引 · 即时预览` | `02 标记语法 · 语义先行` | `03 数学公式 · 一对 $ 进入` | `04 中文排版 · 五类常见问题`
- **Motion suggestion**: 主标 `series-title` 与红光标 `proof-cursor` 作为本系列两条跨页 Morph 起点；核心主张与底栏标尺在封面依次清晰显现。

### Part 2: 四篇正文章节横幅

#### Slide 02 - 01 导引：从文档到即时预览

- **Audience move**: 对 Typst 停留在模糊概念 → 立刻了解 Typst 的定位、两条核心命令行指令与本地/网页即时预览工作流。
- **Relationships**: 左侧章节主张（`chapter-head`、`intro-summary`）总领右侧工作台（parent）；墨黑命令行条（`code-strip`）与下方编译输出预览（`preview-specimen`）构成输入→输出因果链路（link）；三种运行环境构成并列对比（contrast）。
- **Composition**: 顶栏跑头与章轨（红光标落于 `01`）；主区采用左右不对称分工——左栏为超大章号 `01`、宋体标题与来源定位概括；右栏上下堆叠墨黑 CLI 排字条与白底校样预览结果，呈现 `file.typ → PDF / SVG / PNG` 及三种推荐编辑环境。
- **Title**: 01 导引：从文档到即时预览
- **Core message**: Typst 既是易学快速的标记语言也是编译器，一条 watch 命令即可获得毫秒级增量预览。
- **Content**:
  - 顶栏跑头：`Typst 入门` + 章轨 `01 · 02 · 03 · 04 · 完`（`01` 激活）
  - 左栏标题与定位：`01` / `导引：从文档到即时预览`；要点：用于排版文档的现代标记语言与编译器，易于学习、编译极快、支持导出 PDF / SVG / PNG（取自 `introduction.typ` L15）
  - 右上墨黑排字条（逐字取自 `introduction.typ` L84, L90）：
    - `typst compile file.typ`
    - `typst watch file.typ`
  - 右下校样结果区：编译产物 `file.typ → file.pdf / .svg / .png`，并列标出三大推荐环境：`官方 WebAPP（WASM 即时预览）` · `VSCode + Tinymist（本地离线）` · `typst-cli（监视模式）`（取自 `introduction.typ` L32–L114）
- **Motion suggestion**: `series-title` 从 P01 封面主标 Morph 缩入左上跑头；`proof-cursor` 从 P01 封面光标 Morph 滑至右上章轨 `01` 位；本页章节标题、命令行排字条与预览结果依次进入。

#### Slide 03 - 02 标记语法：语义先行

- **Audience move**: 误以为排版必须先写复杂格式指令 → 亲眼看到几行极简语义标记即可直接生成层级标题、着重文本与双类列表。
- **Relationships**: 左侧墨黑源码（`code-panel`）与右侧校样结果（`result-panel`）按行一一对应构成“语义源码 ↔ 排版渲染”直接对照（contrast / link）。
- **Composition**: 顶栏跑头与章轨（红光标滑至 `02`）；上方紧凑横幅标题带给出章号 `02`、主题“标记语法：语义先行”及右侧原则注记；主区左右双栏对置，左栏墨黑排字条逐行展示五条逐字语法，中间以红色校对箭头衔接右栏白底校样样张的真实排版形态。
- **Title**: 02 标记语法：语义先行
- **Core message**: Typst 坚持语义先行——用 `=`、`*`、`-`、`+` 标明结构语义，样式自然附着其上。
- **Content**:
  - 顶栏跑头：`Typst 入门` + 章轨 `01 · 02 · 03 · 04 · 完`（`02` 激活）
  - 标题带：`02` / `标记语法：语义先行`；右注：`所有样式都是附加到语义上的`（取自 `writing-markup.typ` L91）
  - 左栏墨黑排字条（逐字取自 `writing-markup.typ` L61, L63, L119, L186, L192）：
    - `= 一级标题`
    - `== 二级标题`
    - `着重语义：这里有一个*重点！*`
    - `- 一级列表项1`
    - `+ 一级列表项1`
  - 右栏校样排版结果（逐行对应）：大号粗体“一级标题”、次号粗体“二级标题”、“着重语义：这里有一个**重点！**”、无编号项 `• 一级列表项1`、有编号项 `1. 一级列表项1`
- **Motion suggestion**: `series-title` 稳定留驻左上跑头，`proof-cursor` 从章轨 `01` Morph 滑至 `02`；源码栏先行擦除呈现，随后校对箭头与右侧排版样张承接展开。

#### Slide 04 - 03 数学公式：用一对 $ 进入

- **Audience move**: 担心数学排版语法繁琐冗长 → 直观体会 Typst 仅用一对 `$` 与可读符号名即可写出干净的行间公式，且在 PPTX 中保持原生可编辑数学对象。
- **Relationships**: 上方全宽墨黑数学源码条（`code-strip`）与下方居中原生数学公式样张（`formula-specimen`）构成上下直接映射（link），源码 `$` 内侧的空格标记与行间公式规则构成因果注释（parent）。
- **Composition**: 顶栏跑头与章轨（红光标滑至 `03`）；标题带强调“用一对 `$` 进入”与右侧空白区分规则；中段铺设全宽墨黑源码条并标出首尾空格校对记号；下段留出充裕校样白纸区，居中放置放大清晰的原生 PowerPoint 数学公式，左右配极简标尺注记。
- **Title**: 03 数学公式：用一对 $ 进入
- **Core message**: 一对 `$` 进入数学模式；内部两侧留空即排为独立行间公式，紧贴内容即为行内公式。
- **Content**:
  - 顶栏跑头：`Typst 入门` + 章轨 `01 · 02 · 03 · 04 · 完`（`03` 激活）
  - 标题带：`03` / `数学公式：用一对 $ 进入`；右注：`两侧留空 → 行间公式 · 紧贴字符 → 行内公式`（取自 `writing-math.typ` L11, L15）
  - 上段全宽墨黑排字条（逐字取自 `writing-math.typ` L21）：
    - `$ A = {x | x in NN and x < 10} $`（源码首尾空格下以校对红括号标出 `␣ 留空触发行间样式 ␣`）
  - 下段原生数学公式样张：居中渲染 `A = {x | x ∈ ℕ ∧ x < 10}`（原生 PowerPoint OMML 公式对象），配注 `行间公式默认居中 · 原生可编辑 OMML 公式`
- **Mathematical content**: `A = \{x \mid x \in \mathbb{N} \land x < 10\}`
- **Motion suggestion**: `series-title` 保持左上跑头，`proof-cursor` 从章轨 `02` Morph 滑至 `03`；源码条先展示，随后原生公式样张与规则注记淡入（Morph 绝不指向公式容器）。

#### Slide 05 - 04 中文排版：五类常见问题

- **Audience move**: 在中文文档中遇到字体回退怪异或首段不缩进无从下手 → 快速建立中文排版的五类问题全景图，并记住两行最小可用的核心配置语句。
- **Relationships**: 中段五类中文常见问题（`five-kinds`）为平行分类结构（membership）；底部最小可用配置排字条（`code-strip`）对应解决最先遭遇的字体与缩进两类高频痛点（link）。
- **Composition**: 顶栏跑头与章轨（红光标滑至 `04`）；上方紧凑标题带；中段采用无重框的五列瑞士细线标尺横向排开“字体 / 空白 / 语义 / 特殊排版 / 参考文献”五类问题；底段贯通墨黑配置排字条并附右侧渲染生效摘要。
- **Title**: 04 中文排版：五类常见问题
- **Core message**: 中文排版聚焦字体、空白、语义、特殊排版与参考文献五类议题，两行 `#set` 规则即可搭起最小可用配置。
- **Content**:
  - 顶栏跑头：`Typst 入门` + 章轨 `01 · 02 · 03 · 04 · 完`（`04` 激活）
  - 标题带：`04` / `中文排版：五类常见问题`；右注：`社区 FAQ 高频痛点与最小配置`（取自 `writing-chinese.typ` L7）
  - 中段五类问题瑞士标尺（取自 `writing-chinese.typ` L9–L13）：
    - `01 字体` — 指定中文与西文回退
    - `02 空白` — 首段缩进与换行空格
    - `03 语义` — 楷体着重替西文斜体
    - `04 特殊排版` — 编号、均排与竖排
    - `05 参考文献` — 国标样式中文适配
  - 底段墨黑排字条（逐字取自 `writing-chinese.typ` L56, L234）：
    - `#set text(font: "Source Han Serif SC", lang: "zh", region: "cn")`
    - `#set par(first-line-indent: (amount: 2em, all: true))`
- **Motion suggestion**: `series-title` 维持左上跑头，`proof-cursor` 从章轨 `03` Morph 滑至 `04`；五类问题标尺横向擦除展开，随后底部最小配置条与说明依次显现。

### Part 3: 系列收尾与关注引导

#### Slide 06 - 文末：关注本号，跟完四篇

- **Audience move**: 读完单篇意犹未尽或刚看到末篇 → 一览四篇连载全貌与核心语法速查，产生清晰行动意愿并关注公众号。
- **Relationships**: 左侧关注号召与系列收束（`cta-panel`）与右侧四篇索引表（`series-index-table`）构成行动引导与路线清单的互补关系（link）；表内四行按 01–04 循序排列（order）。
- **Composition**: 顶栏跑头与章轨（红光标滑至终点 `完`）；主区左右黄金分割——左栏大留白排布醒目宋体号召语“关注本号，跟完四篇”、红色短校线、核心承诺与 Apache-2.0 出处校记；右栏嵌入一张极致精简的 4 行原生语义系列索引表（`篇目` / `核心主题` / `代表语法`），全表格保持瑞士极细水平线与充裕行高，绝不拥挤。
- **Closing impact**: 绑定行动收束——以一张四行可读速查索引收拢完整学习路径，将“看懂一篇”转化为“关注本号、跟完四篇”。
- **Title**: 文末：关注本号，跟完四篇
- **Core message**: 按“导引 → 标记 → 数学 → 中文”四篇循序跟练，零门槛掌握 Typst 现代排版。
- **Content**:
  - 顶栏跑头：`Typst 入门` + 章轨 `01 · 02 · 03 · 04 · 完`（`完` 激活）
  - 左栏行动号召：`系列完结校记 · 01—04` / 主标题 `关注本号` + `跟完四篇` / 副说明 `零前置基础，按四篇顺序从即时预览走到中文成稿` / 底部出处 `源码：typst-doc-cn · Apache-2.0`
  - 右栏四行原生语义系列索引表（`series-index-table`）：
    - `01` | `导引与即时预览` | `typst watch file.typ`
    - `02` | `标记与语义先行` | `= 标题 · *着重* · -/+`
    - `03` | `数学模式公式` | `$ ... $ 行间 / 行内`
    - `04` | `中文排版配置` | `#set text / #set par`
- **Visualization**: `series-index-table` — 4-row Swiss record table (`table/record_table`, 3 columns: `篇目` | `核心主题` | `核心语法`) summarizing the four-part tutorial series.
- **Native-ready**: `series-index-table=yes`
- **Motion suggestion**: `series-title` 保持左上跑头，`proof-cursor` 从章轨 `04` Morph 滑至 `完` 终点位；左栏关注号召淡入，随后右栏系列索引表进入（Morph 绝不指向表格容器）。

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/` (`01_series_cover.md` through `06_follow_cta.md`)
- **Content**: 面向公众号编辑与演示者的中文校样说明：逐页点明横幅的使用场景、逐字源码出处行号（对应 `sources/*.typ`）、信息流缩略图可读性要点及 Morph / 原生对象衔接说明。
- **Total duration**: 3 minutes (approx. 30 seconds per banner when showcased in a live deck walkthrough)
- **Notes style**: concise editorial and publishing notes (精炼专业编辑口吻)
- **Presentation purpose**: 建立高辨识度的四篇连载公众号头图系列体系；每篇以逐字取自 typst-doc-cn 教程源码的真实语法与即时排版结果对照激发点击阅读兴趣；文末收束完整路线促成关注
