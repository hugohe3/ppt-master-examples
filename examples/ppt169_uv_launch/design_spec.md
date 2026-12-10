<!-- ppt-master-schema: design-spec/v1 -->
# uv_launch_v2 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | uv_launch_v2 |
| Canvas Format | ppt169 (1280×720) |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | 中文 Python 开发者、基础架构工程师与技术负责人：日常依赖 pip / venv / pip-tools / pyenv / poetry / pipx，关心工具链碎片化痛点、基准性能真实口径、0.12.x 稳定边界与零风险迁移路径 |
| Communication Intent | 1) 以开发者发布会节奏清晰剖析 7 件传统 Python 工具间的结构裂缝，并展示 uv 以单一 Rust 静态二进制收编全生命周期的架构与实操（说明，最高优先级）；2) 用 Astral 官方 macOS 基准实测（Trio 热缓存解析/安装、venv 创建耗时及冷/热倍率与平台告诫）和 0.12.x 稳定/Preview 边界建立可核验的工程可信度（说服）；3) 给出跨平台零 Python 前置安装与零锁定渐进式迁移的第一步（动员） |
| Desired Audience Outcome | 听完能准确说出 uv 收编的 7 类传统工具与 6 大模块化能力区，能复述 init→add→lock→sync 项目工作流与 PEP 723 / uvx / uv python 核心用法，能区分 0.12.0 已稳定能力与 --preview-features 试验边界，理解 Astral 基准测试条件，并愿意在现有项目上执行 uv venv + uv pip install |
| Core Message / Ask / Action | uv 0.12.10 是由 Astral 打造的单一 Rust 静态二进制，将 pip / pip-tools / pipx / poetry / pyenv / twine / virtualenv 收进统一入口，提供跨平台 uv.lock 与 10–100× 加速（Astral macOS 实测：冷缓存 8–10×、热缓存 80–115×）；无需全盘重写，今天即可用一行独立安装脚本在现有项目中跑通 uv pip |
| Delivery Context | 主用途：25 分钟开发者技术发布会 / 内部工程评审主讲（presenter-led keynote），含丰富原生动态演示与交互触发；次要用途：会后作为团队迁移评估与命令速查参考文档（reader-led reference） |
| Artifact Afterlife | 团队内部传阅、新项目脚手架评审参考、可点击核验官方文档/CHANGELOG/基准链接与直接复制命令 |
| Reading Mode | balanced |
| Content Strategy | 严格基于导入的 8 份官方文档、发布博文、BENCHMARKS.md 与 CHANGELOG.md 原文事实：全部命令行、终端耗时输出、版本号（uv 0.12.10 / 2026-09-04、0.12.0 / 2026-07-28）、Astral 基准秒数/毫秒数（Trio 0.01s/0.60s/1.56s/3.37s 等）与 38 条命令分布均精确取自源文档，绝不杜撰数据，中文仅用于工程叙事与解读 |
| Design Style | Direction 1「Astral Rust Velocity × Dark-Lab Engineering Keynote」：showcase 发布会揭示节奏 + dark-tech 深色实验锚点与 data-journalism 浅色工程图表跨页交替，纯原生矢量、原生图表与语义表格呈现 |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction (12-slide Simplified Chinese speaker notes in notes/total.md and per-slide files) |
| Custom Animations | enabled — explicit user instruction (full native PowerPoint motion showcase: diverse transitions, Morph pairs, exit-and-replace, differential speed race, motion paths, interactive trigger_shape) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-10 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | ppt169 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 左右 56px，上下 44px |
| Content Area | x 56–1224，y 44–676（可用 1168 × 632） |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: showcase
- **Mode Behavior**: 采用开发者主题发布会的强揭示节奏：以暗场锚点页（P01 封面、P03 单二进制架构收编、P08 Trio 基准竞技场、P12 零依赖行动闭环）锁定情绪峰值与核心主张，穿插高密度浅色工程规范页呈现真实架构图、终端会话、可点击命令矩阵、双轴对照图表与生产边界表；每页保留单一视觉主角，先呈现证据与机制再收束行动口径。
- **Visual style**: custom
- **Visual Style References**: dark-tech, data-journalism
- **Visual Style Behavior**: 深浅双极工程美学：4 页暗场锚点使用深邃星际靛黑底面（#0D0A1A）、精密工程微网格、高光星紫（#9D5CFF）与赛博青（#06B6D4）发光几何轮廓与终端控制台；8 页浅色工程展开页使用超净研发工作室底面（#F5F7FB）、纯白抬升卡片、1px 精密发丝线分隔、杂志级原生数据图表、Office 预设几何流程与高对比度等宽终端窗口；薄荷绿（#10B981）专司 uv 性能胜出与已稳定标记，锈迹琥珀（#F59E0B）专司旧工具裂缝摩擦与 Preview 警示。
- **Theme**: 单个 Rust 二进制收编 7 件碎片工具——以「星紫核心徽标」与「精密等宽终端条」作为跨页连续母题，贯穿架构融合、项目生命周期、基准速度竞赛直至最终一键安装。
- **Tone**: 硬核、克制、实证导向的 Rust 系统工程口吻；每个性能数字紧邻测量平台、对象与日期，绝不夸大或省略边界。

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F5F7FB | 浅色工程规范页主画布（P02、P04–P07、P09–P11） |
| Secondary background | #FFFFFF | 浅色页抬升卡片、图表容器与数据表底面 |
| Dark background | #0D0A1A | 深色发布会锚点页画布（P01、P03、P08、P12） |
| Dark surface | #17122E | 深色面板、终端控制台窗口底与深色数据卡底面 |
| Primary | #7C3AED | Electric UV Violet — 主品牌色、浅底主强调、核心按钮与流程主节点 |
| Primary bright | #9D5CFF | 高亮电光紫 — 深底主高亮、发光描边与深色图表强调 |
| Accent | #06B6D4 | Hyper Cyan — 技术遥测标签、交互提示、Rust 工具链辅助强调 |
| Secondary accent | #10B981 | Acid Mint — uv 速度胜出柱、已稳定状态徽章与成功输出 |
| Warning | #F59E0B | Warm Rust Amber — 传统工具链裂缝、低信心痛点与 Preview 试验边界 |
| Body text | #111827 | 浅色画布主正文与主标题墨色 |
| Secondary text | #4B5563 | 浅色画布辅助说明、表注与出处文字 |
| Dark text | #F3F4F6 | 深色画布与终端窗口主文字 |
| Dark muted | #A5A3C2 | 深色画布次级说明、遥测注记与出处文字 |
| Divider | #CBD5E1 | 浅色页 1px 发丝分隔线、卡片描边与表框 |
| Dark divider | #2E2554 | 深色页 1px 结构细线、微网格与终端边框 |
| Grid | #E2E8F0 | 浅色页建筑微网格与图表辅助基准线 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Display | 无衬线/粗体，封面与暗场主宣称尺度 | Microsoft YaHei | Arial | sans-serif |
| Title | 无衬线/粗体，页眉主结论尺度 | Microsoft YaHei | Arial | sans-serif |
| Subtitle | 无衬线/半粗，分栏标题与次级宣称 | Microsoft YaHei | Arial | sans-serif |
| Lead | 无衬线/常规，导语与核心主张句 | Microsoft YaHei | Arial | sans-serif |
| Body | 无衬线/常规，工程要点与表格正文 | Microsoft YaHei | Arial | sans-serif |
| Data | 等宽/粗体，超大基准倍率与关键毫秒读数 | Consolas | Consolas | monospace |
| Code | 等宽/常规，CLI 命令、终端输出与文件名 | Consolas | Consolas | monospace |
| Annotation | 无衬线/小号，图表标注、徽章与口径注记 | Microsoft YaHei | Arial | sans-serif |
| Footnote | 无衬线/微号，页脚出处与页码 | Microsoft YaHei | Arial | sans-serif |

- **Display stack**: Microsoft YaHei, Arial, sans-serif
- **Title stack**: Microsoft YaHei, Arial, sans-serif
- **Subtitle stack**: Microsoft YaHei, Arial, sans-serif
- **Lead stack**: Microsoft YaHei, Arial, sans-serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif
- **Data stack**: Consolas, monospace
- **Code stack**: Consolas, monospace
- **Annotation stack**: Microsoft YaHei, Arial, sans-serif
- **Footnote stack**: Microsoft YaHei, Arial, sans-serif
- **Role rationale**: 主中文与英文界面统一采用 Microsoft YaHei + Arial 保持无衬线现代工程感（禁用 Cambria）；Data 与 Code 独立声明 Consolas 等宽族，确保所有 CLI 命令、终端输出与基准秒数/毫秒数严格等宽列对齐；Display 与 Title 独立确立字号锚点以支撑 4 页暗场发布会视觉冲击力。

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 56 |
| Data | 48 |
| Title | 36 |
| Subtitle | 26 |
| Lead | 24 |
| Body | 22 |
| Code | 16 |
| Annotation | 16 |
| Footnote | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 顶部左上角确立 1–2 行结论式标题与等宽遥测眉标，视线立即落入本页唯一视觉主角（架构拓扑、实时终端、基准双图、交互命令表或闭环控制台），底部留白承载口径出处与页码。
- **Composition tendency**: 连续相邻页严禁复用相同宏构图——在非对称英雄分栏、左图右卡、中枢汇聚放射、顶部流水线+底部双窗、超大终端主舞台、左右对照流程图、表+交互点击卡、暗场双图竞技场、双柱图+方法论侧栏、左图右6格矩阵、全宽稳定表+守卫栏、双平台终端闭环间形成强烈节奏切换。
- **Cross-page continuity**: 顶部微网格与页脚编号栏保持统一工程刻度；星紫 `uv` 核心徽标与深色终端窗壳作为跨页 Morph 连续锚点，在架构、流程、演示与收束页间平滑形变。
- **Spacing posture**: variable by page rhythm — 暗场 anchor 页大幅留白凸显核心尺度，浅色 dense 页靠 1px 网格线与明确模块间距维持高密度清晰度。
- **Spacing anchors**: 页边距 56px；块间距 24px；栏间距 28px；圆角 8px；正文行高 1.45（32px）。

## VI. Icon Usage Specification

- **Primary bundled library**: phosphor-duotone
- **Brand-logo library**: simple-icons

| Icon Path | Suitable Scenarios |
| --- | --- |
| phosphor-duotone/terminal-window | 终端窗口、CLI 会话演示、控制台标题 |
| phosphor-duotone/terminal | 命令行入口、单行命令提示 |
| phosphor-duotone/package | 依赖包管理、Wheel/分发归档 |
| phosphor-duotone/lightning | Rust 极速性能、毫秒级解析与安装 |
| phosphor-duotone/lock-key | 跨平台通用锁文件 uv.lock 与安全哈希校验 |
| phosphor-duotone/rocket-launch | 零依赖发布、快速启动与行动闭环 |
| phosphor-duotone/file-py | PEP 723 单文件 Python 脚本与内联依赖 |
| phosphor-duotone/wrench | 命令行工具运行（uvx / uv tool）与维护 |
| phosphor-duotone/cube | 隔离虚拟环境 .venv 与项目构件 |
| phosphor-duotone/stack | 6 大模块化能力分层与 Workspaces 架构 |
| phosphor-duotone/gauge | 基准测试竞技场与性能指标读数 |
| phosphor-duotone/shield-check | 0.12.0 已稳定特性与生产安全加固 |
| phosphor-duotone/flask | --preview-features 试验性能力标记 |
| phosphor-duotone/warning | 旧工具链痛点、基准边界告诫与 Preview 警示 |
| phosphor-duotone/arrows-merge | 7 合 1 架构收编与统一入口 |
| phosphor-duotone/link-simple-break | 传统工具间的结构性裂缝与断裂依赖 |
| phosphor-duotone/cursor-click | 交互式点击揭示触发器（trigger_shape）提示 |
| phosphor-duotone/download-simple | 独立安装脚本与按需下载 Python 解释器 |
| phosphor-duotone/hard-drives | 全局缓存、reflink/hardlink 磁盘去重 |
| phosphor-duotone/globe | 跨平台通用解析与多体系架构支持 |
| phosphor-duotone/check-circle | 校验通过、零锁定兼容性确认 |
| phosphor-duotone/cpu | Rust 原生二进制与系统级优化（PGO/PubGrub） |
| phosphor-duotone/folder-open | 项目目录结构与工作区成员管理 |
| phosphor-duotone/arrow-right | 命令映射转换与流程递进箭头 |
| phosphor-duotone/clock-countdown | 冷/热缓存耗时对比与响应延迟 |
| phosphor-duotone/book-open | 官方文档、CHANGELOG 与基准来源索引 |
| simple-icons/rust | uv 由 Rust 编写的技术底座 |
| simple-icons/python | Python 生态与 CPython 解释器管理 |
| simple-icons/astral | Astral 官方团队标识（Ruff 缔造者） |
| simple-icons/pypi | PyPI 包索引与发布目标 |
| simple-icons/github | 源码仓库、CHANGELOG 与 BENCHMARKS 出处 |
| simple-icons/apple | macOS 平台与 Astral 基准测试环境 |
| simple-icons/linux | Linux 平台与 hardlink 去重支持 |
| simple-icons/windows | Windows 平台与 PowerShell 独立安装 |
| simple-icons/poetry | 传统工具对照项（Poetry 基准对比） |
| simple-icons/homebrew | 备选安装渠道（Homebrew） |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P07 | table | comparison_matrix | 逐行映射 6 类日常 Python 传统命令与 uv 等价命令，呈现零重学迁移路径 |
| P08 | chart | horizontal_bar_chart | 对比 Astral 实测 Trio 依赖热缓存解析与安装耗时（uv vs poetry / pip-compile / pdm / pip-sync） |
| P09 | chart | column_chart | 对比虚拟环境创建耗时（不含 Seed 与含 pip/setuptools Seed 两套实测：uv venv vs virtualenv vs python -m venv） |
| P10 | chart | horizontal_bar_chart | 统计单一 uv 二进制内建 38 条模块化子命令在 6 大能力区块的分布结构 |
| P11 | table | feature_matrix | 区分 0.12.0 已稳定生产特性与 0.12.x 需显式开启的 --preview-features 试验能力 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

> 本 deck 图像来源为 `none`（零 AI 生图）：全部视觉载体由纯原生 DrawingML 矢量图形、Office 预设形状、5 张经 0.0 px 校准的原生 PowerPoint 数据图表、2 张原生语义表格、自定义架构拓扑图及 36 枚已同步 `phosphor-duotone` / `simple-icons` 图标构成。

## IX. Content Outline

### Part 1: 痛点破局与统一架构

#### Slide 01 - 封面：uv — Rust 驱动的一体化 Python 工具链

- **Audience move**: 以为 uv 只是又一个普通包管理器 → 瞬间建立“单一 Rust 静态二进制收编 7 件 Python 工具并提速 10–100×”的发布会级心智锚点
- **Relationships**: 主张（单一 Rust 二进制一体化工具链）与核心身份遥测（uv 0.12.10 · 2026-09-04 · Astral / Ruff 团队 · 10–100× 加速）构成 parent 关系；7 件被收编的传统工具（pip / pip-tools / pipx / poetry / pyenv / twine / virtualenv）彼此为 membership，与 uv 中枢构成 contrast
- **Cover impact**: hook = 「一个 Rust 二进制，终结 Python 7 工具碎片时代」与官方开门原句 “An extremely fast Python package and project manager, written in Rust.” 及 `10–100×` 核心倍率徽章同屏震慑；composition Reference = 深邃星际靛黑非对称暗场画布，左侧大尺度中文标题 + 版本遥测芯片 + `10–100×` 口径徽章，右侧电光紫/赛博青几何轨道环托举 `uv` 核心徽标并环绕 7 枚暗化旧工具标签
- **Composition**: 深色暗场锚点页（#0D0A1A）；左 58% 发布会级主视觉标题与身份遥测，右 38% 发光 `uv` Rust 核心徽标与 7 枚传统工具轨道阵列，底部通栏标注版本、发布日期与基准口径纪律
- **Title**: 一个 Rust 二进制，终结 Python 工具链碎片化
- **Core message**: uv 0.12.10 将 pip、pip-tools、pipx、poetry、pyenv、twine、virtualenv 七大职责收归单一入口，由 Astral 打造，提供 10–100× 级性能跃迁
- **Content**:
  - 顶眉遥测标：`ASTRAL LAUNCH KEYNOTE · UV 0.12.10 · 2026-09-04`
  - 主标题：`一个 Rust 二进制，终结 Python 工具链碎片化`
  - 官方英文副标：`An extremely fast Python package and project manager, written in Rust.`
  - 3 枚高对比核心遥测芯片：`7 合 1 单一静态二进制` / `10–100× 加速（Astral macOS 实测）` / `零 Python / Rust 前置依赖`
  - 右侧核心徽标区：发光 `uv` 徽标（搭配 Rust / Python / Astral 品牌标）+ 7 枚被收编旧工具芯片（`pip` · `pip-tools` · `pipx` · `poetry` · `pyenv` · `twine` · `virtualenv`）
  - 底部纪律注记：版本依据 `CHANGELOG.md`（0.12.10, 2026-09-04）；全卷所有性能倍率均标注测量者、平台与日期，未做本机复测
- **Motion suggestion**: 封面背景轨道/微网格装饰元素做极缓环境漂移；`uv` 核心徽标缩放聚焦并带动 `10–100×` 倍率徽章高光闪烁；主标题按序拉伸入场
- **Fact IDs**: `sources/uv.md` Highlights, `sources/uv_CHANGELOG.md` 0.12.10
- **page_rhythm**: anchor

#### Slide 02 - 痛点解剖：你每天在修的，不是包，是 7 件工具之间的缝

- **Audience move**: 习惯性地认为现有 pip + venv + pyenv 凑合能用 → 清晰看见时间与可靠性损耗恰恰发生在工具边界的三条结构裂缝上
- **Relationships**: 7 件传统工具各自承担单一环节构成 membership，彼此间由断续故障缝连接；这 7 件工具的割裂直接导致三条结构裂缝（安装割裂 / 锁文件不跨平台 / 重建极慢导致环境腐化），并与 Astral 官方「低信心体验」论断构成 link
- **Composition**: 浅色研发工作室画布（#F5F7FB）；左 60% 自定义矢量「7 工具胶水碎片化拓扑图」（7 个分散工具节点 + 锈迹琥珀虚线裂缝 + 断裂连接图标），右 36% 纵向 3 张编号痛点诊断卡，底部全宽深色引用条呈现 Charlie Marsh 原话与 Rye 共治愿景
- **Title**: 你每天在修的，不是包，是 7 件工具之间的缝
- **Core message**: 传统 Python 链路没有单一工具对“从零到可运行”负全责，工具边界的割裂把日常研发拖入低信心体验
- **Content**:
  - 左侧 7 工具碎片拓扑：`pyenv`（装解释器）⇄ `virtualenv`（建隔离目录）⇄ `pip`（装依赖）⇄ `pip-tools`（锁版本）⇄ `poetry`（管项目）⇄ `pipx`（跑 CLI）⇄ `twine`（发包上传），节点间标注 3 处琥珀色裂缝警示
  - 右侧 3 条核心裂缝：
    - `01 解释器与装包割裂`：装 Python 与装依赖分属两套体系，常陷入 `pip` / `pip3` / `pip3.x` 多版本失配
    - `02 锁文件难以跨平台`：`requirements.txt` 绑定当前 OS 与解释器版本，换机或进 CI 必须反复重解析
    - `03 重建慢导致环境腐化`：传统 `venv` + `pip` 同步耗时过长，开发者不敢清环境重建，残留依赖持续污染
  - 底部原话引述栏（深色卡片）：“Python tooling can be a low-confidence experience: it's a significant amount of work to stand up a new or existing project, and commands fail in confusing ways.” —— Charlie Marsh，Astral 发布博文（2024-02-15）；Astral 同时接管 Armin Ronacher 的 Rye，共同迈向 “Cargo for Python”
- **Motion suggestion**: 7 枚工具节点依次探头入场暴露各自为政状态，琥珀裂缝连线擦除显现，右侧 3 条诊断卡与底部引述条逐层升起并轻晃警示标
- **Fact IDs**: `sources/uv_Python_packaging_in_Rust.md`, `sources/uv.md`
- **page_rhythm**: dense

#### Slide 03 - 统一架构：单个 Rust 静态二进制收编全局

- **Audience move**: 认识到工具链存在结构性裂缝 → 直观见证 uv 不是再添一件工具，而是用 Rust 单二进制把 6/7 件旧工具彻底收编消融
- **Relationships**: 被淘汰的传统碎片工具组与居中的统一 `uv` Rust 单二进制中枢构成强烈 contrast 与取代关系；`uv` 中枢向下展开四大底层架构支柱（单静态二进制+PubGrub、跨平台 uv.lock、全局缓存去重、完整 PEP 标准实现）构成 parent 关系
- **Composition**: 深色暗场锚点页（#0D0A1A）；左 54% 大尺度中枢收编架构图（顶部与外环排列 6 枚即将退场的旧工具芯片，中央发光六边形 `uv` Rust 单二进制核心与内部引擎层），右 42% 纵向 4 条深色精密架构支柱卡片，底部嵌入可点击官方文档链接条与连续终端条锚点
- **Title**: 单个 Rust 静态二进制，收编全链路入口
- **Core message**: uv 将 7 类传统工具能力集成于零依赖的单一 Rust 静态二进制，依托 PubGrub 求解器、跨平台锁文件与全局硬链/克隆缓存重构 Python 研发体验
- **Content**:
  - 左侧收编中枢可视化：6 枚传统工具芯片（`pip` / `pip-tools` / `pipx` / `pyenv` / `virtualenv` / `twine`）退场并汇聚至中央发光 `uv` 单一二进制核心（标示 Official Highlights 原句：“A single tool to replace pip, pip-tools, pipx, poetry, pyenv, twine, virtualenv, and more.”）
  - 右侧四大架构支柱：
    - `01 单静态二进制 + PubGrub 求解器`：Rust 原生编译，采用 `pubgrub-rs` 版本求解引擎；安装 uv 无需预装 Python 或 Rust
    - `02 跨平台通用锁文件 uv.lock`：单份人类可读 TOML 锁文件，跨 macOS / Linux / Windows 确定性复现
    - `03 全局模块缓存 + 零拷贝去重`：全局缓存避免重复下载构建，macOS 用 Copy-on-Write (`reflink`)、Linux 用 `hardlink` 极致省盘
    - `04 完整标准协议栈`：从零用 Rust 原生实现 PEP 440 / 508 / 517 / 405 / 621 / 723 / 735 规范，环境完全标准兼容
  - 底部链接条与连续终端条锚点：`https://docs.astral.sh/uv/` + 口径承诺提示
- **Hyperlinks**: `docs.astral.sh/uv` → `https://docs.astral.sh/uv/`
- **Motion suggestion**: 标志性退场与接管编排：6 枚旧工具芯片先在画面呈现随后依次退场消融，中央 `uv` 核心缩放聚焦并放大脉动闪耀；右侧四支柱依序展开。`uv` 核心徽标与底部命令条作为 Morph 锚点无缝衔接 P04
- **Fact IDs**: `sources/uv.md`, `sources/uv_Python_packaging_in_Rust.md`, `sources/uv_BENCHMARKS.md`
- **page_rhythm**: anchor

### Part 2: 全生命周期能力与实时演示

#### Slide 04 - 项目全生命周期：四条命令从零到锁版本

- **Audience move**: 理解统一架构定位 → 立即掌握 `uv init → uv add → uv lock → uv sync / run` 四步项目闭环及其自动维护的三元产物
- **Relationships**: 四个项目动作（init / add / lock / sync·run）构成严格 order 流程；命令流与下方自动生成的三元项目结构（`pyproject.toml` / `uv.lock` / `.venv/`）及 `hello-world` 终端示例构成 link 关系
- **Composition**: 浅色研发工作室画布（#F5F7FB）；顶部承接 P03 的 `uv` 徽标与横贯全宽的 4 阶箭头管道图（Office `chevron` 流程）；下半部左 48% 承接 P03 终端条展开为深色 `hello-world` 项目终端预览，右 48% 展示三元产物目录树解剖图与分发/工作区扩展注记
- **Title**: 从零到锁版本：四条命令贯通项目全周期
- **Core message**: 首次执行任意项目命令时，uv 自动初始化 `.venv` 与跨平台 `uv.lock`，彻底消除手动建环境与手动 `activate` 的心智负担
- **Content**:
  - 顶部 4 步工程流：
    - `01 uv init`：初始化项目，0.12.0 起默认生成 `uv_build` 构建声明、`src/` 布局与 `.python-version`
    - `02 uv add`：声明依赖并自动同步 `.venv` 与 `uv.lock`；支持 `--dev`（PEP 735）、`--group`、Git / Path / Index / Workspace 源
    - `03 uv lock`：生成或局部升级（`--upgrade-package`）跨平台通用 `uv.lock`（建议提交 Git）
    - `04 uv run / sync`：运行前自动校验 `pyproject.toml` 与锁文件一致性，确保隔离环境零漂移；配合 `uv build` / `uv publish` 完成分发
  - 左下深色终端预览（源自 `Working_on_projects_uv.md`）：`$ uv init hello-world` → `$ uv add requests` → `$ uv run hello-world` → `Hello from hello-world!`
  - 右下三元产物解剖：`pyproject.toml`（PEP 621 声明 + `[tool.uv.sources]`）+ `uv.lock`（跨平台精确版本锁定）+ `.venv/`（自动托管标准隔离环境）；附 Cargo 风格 Monorepo Workspaces 支撑说明
- **Motion suggestion**: 承接 P03 的 `uv` 核心徽标与终端条做 Morph 过渡；顶部 4 阶管道依序拉伸显现，并有一枚数据脉冲沿流程管道向右穿行。左下终端预览窗作为 Morph 锚点在 P05 放大为主舞台
- **Fact IDs**: `sources/Working_on_projects_uv.md`, `sources/Managing_dependencies_uv.md`, `sources/uv_CHANGELOG.md` 0.12.0
- **page_rhythm**: dense

#### Slide 05 - 官方端到端演示：五条命令的毫秒级真实会话

- **Audience move**: 记住四条命令的抽象分工 → 亲眼核对官方文档原样端到端终端会话与每一阶段的毫秒级耗时读数
- **Relationships**: 会话中的五条连续命令（init / add / run / lock / sync）构成严格 order；每条命令与其真实标准输出构成 parent；右侧 4 枚关键耗时读数卡片与终端中对应高亮输出行构成 link 关系
- **Composition**: 浅色研发工作室画布（#F5F7FB）；左 63% 超大深色精密终端主舞台（由 P04 终端预览窗 Morph 放大而来），逐行原样展示 `docs.astral.sh/uv/` Projects 官方示例会话并配语法着色；右 33% 纵向 4 枚等宽毫秒级遥测分解卡 + 琥珀边框方法论口径声明
- **Title**: 官方实录：五条命令的毫秒级完整会话
- **Core message**: 逐字照录官方文档 Projects 首页会话——解析 170ms、安装 1ms、二次复锁 0.33ms、环境校验 0.02ms，直观展现数量级差异
- **Content**:
  - 左侧超大终端原样会话（源自 `sources/uv.md` Projects 段，零删改）：
    - `$ uv init example` → `Initialized project 'example' at '/home/user/example'`
    - `$ cd example && uv add ruff` → `Creating virtual environment at: .venv` / `Resolved 2 packages in 170ms` / `Built example @ file:///home/user/example` / `Prepared 2 packages in 627ms` / `Installed 2 packages in 1ms` / `+ example==0.1.0` / `+ ruff==0.5.4`
    - `$ uv run ruff check` → `All checks passed!`
    - `$ uv lock` → `Resolved 2 packages in 0.33ms`
    - `$ uv sync` → `Resolved 2 packages in 0.70ms` / `Checked 1 package in 0.02ms`
  - 右侧 4 枚关键耗时拆解卡：`170 ms`（首次解析依赖） / `1 ms`（2 包写入 .venv） / `0.33 ms`（锁文件热复算） / `0.02 ms`（同步状态核验）
  - 右下口径声明卡：上述耗时均原样引自 `docs.astral.sh/uv/` 首页示例输出；官方未公布该示例的机器与网络条件，本分享未在本机复测，仅作数量级直观示意
- **Motion suggestion**: 终端主舞台由 P04 左下预览窗 Morph 放大到位；会话命令组逐段揭示，右侧 `0.33ms` 与 `0.02ms` 读数卡依序弹入并高光强调
- **Fact IDs**: `sources/uv.md` Projects
- **page_rhythm**: dense

#### Slide 06 - 脚本与工具：PEP 723 内联依赖 + `uvx` 零污染执行

- **Audience move**: 认为隔离依赖只适用于正规工程项目 → 掌握单文件脚本自带依赖声明与 CLI 工具“即用即走/常驻安装”的统一解法
- **Relationships**: 单文件脚本中“写入内联元数据 → 隔离解析执行 → 返回结果”构成 order 流水线；CLI 工具侧 `uvx`（临时隔离执行）与 `uv tool install`（常驻用户级安装）构成 contrast 决策对
- **Composition**: 浅色研发工作室画布（#F5F7FB）；左 52% 纵向自定义矢量「PEP 723 单文件脚本执行流水线图」（脚本代码框 → `# /// script` 声明注入 → 临时隔离环境 12ms 装 5 包 → `<Response [200]>` 输出）；右 44% 上下双对比决策卡（上：`uvx` 临时运行 `pycowsay`；下：`uv tool install ruff` 常驻安装）+ 底部「独立采用无需整套迁移」原则条
- **Title**: 脚本自带依赖，工具即用即走：告别污染全局环境
- **Core message**: uv 将单文件脚本（PEP 723）与独立 CLI 工具（uvx / uv tool）纳入同一套零手工环境管理，无需先建项目或虚拟环境
- **Content**:
  - 左侧 PEP 723 单文件脚本流水线（源自 `sources/uv.md` Scripts 段）：
    - Step 1 创建脚本：`example.py` 导入 `requests`
    - Step 2 注入内联元数据：`uv add --script example.py requests`（自动写入 `# /// script` PEP 723 声明块）
    - Step 3 零手工隔离运行：`uv run example.py` → `Reading inline script metadata from: example.py` → `Installed 5 packages in 12ms` → `<Response [200]>`
  - 右上 `uvx` 临时沙箱卡（`uv tool run` 别名，对标 `pipx run`）：`$ uvx pycowsay 'hello world!'` → `Resolved 1 package in 167ms` / `Installed 1 package in 9ms`，跑完不污染系统环境
  - 右下 `uv tool install` 常驻安装卡：`$ uv tool install ruff` → `Resolved 6ms` / `Installed 2ms` / `Installed 1 executable: ruff`（`ruff 0.5.4`），直达 `$PATH`；选型口诀：临时跑一次用 `uvx`，日常高频用 `uv tool install`
  - 右侧底部原则芯片：脚本、工具、项目、`pip` 接口各自解耦，可按需单项切入
- **Motion suggestion**: 左侧 PEP 723 管道采用分裂展开，附带一枚向下运动路径令牌演示元数据到隔离运行的流转；右侧 `uvx` 与 `install` 决策卡依次展开，高光强调 `12ms` 与 `uvx`。底部 CLI 徽章作为 Morph 锚点衔接 P07
- **Fact IDs**: `sources/uv.md` Scripts & Tools, `sources/Features_uv.md`
- **page_rhythm**: dense

#### Slide 07 - 接管 Python 运行时 & 零门槛 `uv pip` 迁移对照（交互揭示）

- **Audience move**: 担心切换到 uv 需要重构团队习惯与 CI 脚本 → 看到 Python 版本本身也可由 uv 接管，并通过逐行映射表与交互式命令点击揭示确认“换命令不换心智”
- **Relationships**: 顶部 Python 版本管理（install / on-demand venv / pin）构成 order；左侧对照表各行传统命令与 uv 等价命令构成 link；右侧 3 组旧命令触发按钮与对应 uv 等价揭晓卡构成交互式 link 与 contrast
- **Composition**: 浅色研发工作室画布（#F5F7FB）；顶部全宽紧凑「Managed Python 运行时通栏」（由 P06 徽章 Morph 衔接，展示 `uv python install 3.10 3.11 3.12` 3.42s、按需拉取与 `.python-version` 锁定）；主体左 57% 放置原生语义对照表 `migration-command-matrix`（6 行命令映射 + 不调用 pip 兼容性注记）；主体右 39% 打造「交互点击揭示面板」（3 枚可点击旧命令胶囊按钮配 3 张对应 `uv` 实测揭晓卡）
- **Title**: 接管 Python 版本，并用熟悉命令零成本平滑迁移
- **Core message**: `uv python` 一并接管多版本解释器，`uv pip` 以高度兼容的低层命令形态提供 10–100× 提速与跨平台解析扩展
- **Content**:
  - 顶部 Managed Python 通栏：`uv python install 3.10 3.11 3.12`（`3.42s` 装齐 3 版本，官方示例输出含 `macos-aarch64` 平台标识）· `uv venv --python 3.12.0` 按需自动下载 · `uv python pin 3.11` 写入 `.python-version` · 0.12.9 已支持 CPython `3.15.0rc2` 与 Linux `s390x`/`ppc64le`/`loongarch64`
  - 左侧原生对照表（`migration-command-matrix`，6 行）：
    - 建虚拟环境：`python -m venv .venv` → `uv venv`
    - 安装依赖包：`pip install <pkg>` → `uv pip install <pkg>`
    - 编译锁文件：`pip-compile requirements.in` → `uv pip compile --universal`
    - 同步依赖环境：`pip-sync requirements.txt` → `uv pip sync requirements.txt`
    - 临时跑 CLI：`pipx run <tool>` → `uvx <tool>`
    - 装 Python 版本：`pyenv install 3.12` → `uv python install 3.12`
  - 左下兼容性与进阶能力注记：uv 绝不依赖或调用 `pip`；偏离常规工作流可能存在差异（如不支持 `.egg`）；额外支持 `--resolution=lowest`、`--python-version` 与 `-o overrides.txt`
  - 右侧交互式点击揭示面板（点击左侧旧命令按钮即刻揭示右侧对应 `uv` 方案）：
    - 触发 1 `pip-compile + sync` → 揭示 `uv pip compile --universal`（43 包解析 `12ms`）+ `uv pip sync`（解析 `11ms` / 安装 `208ms`）
    - 触发 2 `python -m venv` → 揭示 `uv venv --python 3.12.0`（按需拉解释器，完全兼容 PEP 405，零厂商锁定）
    - 触发 3 `pyenv install` → 揭示 `uv python install 3.10 3.11 3.12`（`3.42s` 三版本并发就绪 + `uv python pin`）
- **Visualization**: 原生语义对照表 `migration-command-matrix`（`table/comparison_matrix`，列：日常任务 / 传统命令 / uv 等价命令）
- **Native-ready**: migration-command-matrix=yes
- **Motion suggestion**: 顶部 Python 通栏承接 P06 徽章 Morph 到位；右侧三枚旧命令胶囊设为点击触发器（trigger_shape），点击每枚旧命令即动态揭示对应的 uv 实测收益卡片
- **Fact IDs**: `sources/uv.md` Python versions & The pip interface, `sources/The_pip_interface_uv.md`, `sources/Features_uv.md`, `sources/uv_CHANGELOG.md` 0.12.7/0.12.9
- **page_rhythm**: dense

### Part 3: 实测性能证据与工程边界

#### Slide 08 - 速度竞技场：Trio 真实依赖集热缓存基准实测

- **Audience move**: 听过“uv 很快”的笼统传闻 → 看到 Astral 在真实项目（Trio）上针对 Poetry / pip-compile / PDM / pip-sync 的精确秒级实测，直观震撼于 60–337× 与 16–77× 的量级鸿沟
- **Relationships**: 热缓存依赖解析（左图）与热缓存依赖安装（右图）构成并列 contrast；每张图内 uv 与 3 款主流工具的实测耗时构成直接数量级对比；顶部三枚总览倍率芯片与底部统一测量条件构成 membership
- **Composition**: 深色暗场锚点页（#0D0A1A）；顶部并列 3 枚发光倍率遥测条（`10–100×` 文档总览 / `80–115×` 热缓存实测 / `8–10×` 冷缓存实测）；中段左右对称双暗色实验室图卡分别承载 2 张 0.0 px 校准的原生水平柱状图（左：Warm Resolution；右：Warm Installation）；底部通栏深色测量口径遥测带（Morph 衔接 P09）
- **Title**: 速度竞技场：Trio 真实依赖集热缓存实测
- **Core message**: 在 Astral 公布的 Trio 依赖热缓存实测中，uv 解析仅需 0.01s（较 pip-compile 快 156×），安装仅需 0.06s（较 pip-sync 快 77×）
- **Content**:
  - 顶部 3 枚总览倍率芯片：`80–115×`（热缓存综合提速，Astral 2024-02-15 博文） · `8–10×`（无缓存冷启动提速） · `10–100×`（官方文档首页总览口径）
  - 左原生水平柱状图 `trio-warm-resolve`（Trio 热缓存依赖解析，秒，越低越快）：
    - `uv`: `0.01s`
    - `poetry`: `0.60s`（60× 慢于 uv）
    - `pip-compile`: `1.56s`（156× 慢于 uv）
    - `pdm`: `3.37s`（337× 慢于 uv）
  - 右原生水平柱状图 `trio-warm-install`（Trio 热缓存依赖安装，秒，越低越快）：
    - `uv`: `0.06s`
    - `poetry`: `0.99s`（16.5× 慢于 uv）
    - `pdm`: `1.90s`（31.7× 慢于 uv）
    - `pip-sync`: `4.63s`（77.2× 慢于 uv）
  - 底部测量口径通栏：测量者 Astral（`hyperfine` 基准套件） · 平台 macOS · 对照环境 Python 3.12.4 · 目标依赖 Trio `docs-requirements.in` · 出处 2024-02-15 博文与 `BENCHMARKS.md` · 本卷未做本机复测
- **Visualization**: 左原生水平柱状图 `trio-warm-resolve`（`chart/horizontal_bar_chart`，4 工具秒数）；右原生水平柱状图 `trio-warm-install`（`chart/horizontal_bar_chart`，4 工具秒数）
- **Native-ready**: trio-warm-resolve=yes; trio-warm-install=yes
- **Motion suggestion**: 差速竞速编排：uv 速度领先条与 `80–115×` 核心徽章以极速瞬时冲出并缩放闪耀强调，两张对照图卡与传统工具标注以显著更慢的节拍展开以映衬数量级鸿沟；底部测量口径条作为 Morph 锚点衔接 P09
- **Fact IDs**: `sources/uv_Python_packaging_in_Rust.md`, `sources/uv_BENCHMARKS.md`, `sources/uv.md`
- **page_rhythm**: anchor

#### Slide 09 - 毫秒级环境重建 & 基准边界：为什么不能只看单一倍数

- **Audience move**: 看到热缓存极速数字后容易误以为所有环境都恒定 100× → 看清 `uv venv` 的真实毫秒级优势，并掌握操作系统、文件系统与源码编译对基准的真实制约边界
- **Relationships**: 无 Seed 建环境（左图）与含 Seed 建环境（中图）构成递进 contrast，证明 `uv venv` 相对 `python -m venv` 快约 80×、相对 `virtualenv` 快约 7×；右侧三条基准边界与工程演进论据对前两页所有性能数字构成限定 link
- **Composition**: 浅色研发工作室画布（#F5F7FB）；顶部承接 P08 测量口径条做 Morph 过渡；主体左 63% 并列 2 张 0.0 px 校准原生垂直柱状图卡（左：无 Seed 包 4.1 / 24.1 / 74.4 ms；中：含 pip+setuptools Seed 18.2 / 141.4 / 1540 ms）；主体右 33% 纵向 3 张深浅对比工程方法论与 0.12.x 性能演进卡
- **Title**: 毫秒级重建 `.venv`，并看清基准测试的真实边界
- **Core message**: `uv venv` 创建虚拟环境较 `python -m venv` 快约 80×、较 `virtualenv` 快约 7×；但真实收益受冷/热缓存、文件系统机制与 sdist 构建瓶颈共同决定
- **Content**:
  - 左原生柱状图 `venv-no-seed-latency`（创建空 `.venv`，无 Seed 包，单位 ms，越低越快）：`uv venv` `4.1` / `virtualenv` `24.1` / `python -m venv` `74.4`
  - 中原生柱状图 `venv-with-seed-latency`（含 pip/setuptools Seed 包，单位 ms，越低越快）：`uv venv` `18.2` / `virtualenv` `141.4` / `python -m venv` `1540`（`1.54s`，uv 快约 `80×` vs `venv`、约 `7×` vs `virtualenv`）
  - 右侧 3 张方法论与工程演进卡（源自 `uv_BENCHMARKS.md` 与 `uv_CHANGELOG.md`）：
    - `01 冷热缓存与构建瓶颈`：无缓存（新机/CI）约 `8–10×`；若依赖包含重型源码包（sdist）编译，瓶颈转向编译器，各工具耗时趋近
    - `02 OS 与文件系统差异`：uv 按文件系统自适应安装策略——macOS 采用 Copy-on-Write (`reflink`)，Linux 采用 `hardlink`，跨平台结果不可直接套用
    - `03 0.12.x 持续底层提速`：0.12.6 全平台二进制启用 PGO；0.12.8 防并发重复下载解压与大锁文件索引遍历；0.12.9 流式 ZIP 复用缓冲加速冷安装
- **Visualization**: 左原生柱状图 `venv-no-seed-latency`（`chart/column_chart`，3 工具 ms）；中原生柱状图 `venv-with-seed-latency`（`chart/column_chart`，3 工具 ms）
- **Native-ready**: venv-no-seed-latency=yes; venv-with-seed-latency=yes
- **Motion suggestion**: 顶部口径条承接 P08 Morph 过渡；`~80×` 速度徽章极速升起并闪光强调，两张实测柱图对比呈现，右侧三条边界卡片依次展开
- **Fact IDs**: `sources/uv_Python_packaging_in_Rust.md`, `sources/uv_BENCHMARKS.md`, `sources/uv_CHANGELOG.md` 0.12.6/0.12.8/0.12.9
- **page_rhythm**: dense

### Part 4: 模块全景、稳定边界与行动闭环

#### Slide 10 - 模块化能力全景：6 大区块 38 条命令，可拆分亦可合用

- **Audience move**: 担心引入 uv 是“全有或全无”的绑架式迁移 → 直观看到 38 条命令被官方清晰划分为 6 个可独立采用的模块，能够按团队节奏分步切入
- **Relationships**: 左侧 38 条命令分布统计图与右侧 6 个模块卡片构成一一映射 link；6 个模块彼此独立且可组合构成 membership；底部官方解耦原则与 Workspaces 扩展构成总结 parent
- **Composition**: 浅色研发工作室画布（#F5F7FB）；左 40% 放置 0.0 px 校准原生水平柱状图 `cli-command-surface`（按 6 大能力区块统计 `Features_uv.md` 列出的 38 条官方子命令）+ 底部官方引文芯片；右 56% 采用 2×3 精密工程卡片矩阵呈现每个区块的核心子命令清单；右下角设治理标签作为 P11 Morph 锚点
- **Title**: 6 大模块 38 条命令：可单项切入，亦可整套合用
- **Core message**: 官方将 uv 接口清晰切分为 6 个模块，团队既可以只用 `uv pip` 替换安装环节，也可以全面启用项目、脚本、工具与 Python 版本管理
- **Content**:
  - 左原生水平柱状图 `cli-command-surface`（单一二进制内建 38 条子命令，精确统计自 `Features_uv.md`）：`pip 兼容接口` `10` / `项目管理` `9` / `系统工具 Utility` `6` / `Python 版本` `5` / `CLI 工具` `5` / `独立脚本` `3`
  - 左下官方原话引述：“uv's interface can be broken down into sections, which are usable independently or together.” —— `docs.astral.sh/uv/getting-started/features/`
  - 右侧 2×3 模块命令矩阵：
    - `Projects 项目管理 (9)`：`init / add / remove / sync / lock / run / tree / build / publish`（含 Cargo 风格 Workspaces）
    - `pip Interface 兼容层 (10)`：`venv / pip install / show / freeze / check / list / uninstall / tree / compile / sync`
    - `Python Versions 版本 (5)`：`python install / list / find / pin / uninstall`
    - `Tools 命令行工具 (5)`：`uvx (tool run) / tool install / uninstall / list / update-shell`
    - `Scripts 独立脚本 (3)`：`run / add --script / remove --script`（PEP 723 内联元数据）
    - `Utility 状态维护 (6)`：`cache clean / prune / dir` · `tool dir` · `python dir` · `self update`
- **Visualization**: 原生水平柱状图 `cli-command-surface`（`chart/horizontal_bar_chart`，6 区块命令数分布）
- **Native-ready**: cli-command-surface=yes
- **Motion suggestion**: 中心架构轮标旋转展开，右侧 6 张模块卡片按序拉伸呈现，解耦原则徽章缩放脉动；治理导引标签作为 Morph 锚点衔接 P11
- **Fact IDs**: `sources/Features_uv.md`, `sources/uv.md`
- **page_rhythm**: dense

#### Slide 11 - 生产边界：0.12.x 已稳定特性 vs Preview 试验边界

- **Audience move**: 误以为文档和更新日志里出现的能力都能直接写进团队 CI → 清楚划定 0.12.0 生产稳定能力与需显式 `--preview-features` 开启的试验边界，并掌握升级与出处核验入口
- **Relationships**: 表格内「0.12.0 已稳定」与「0.12.x Preview 试验中」两大阵营构成鲜明 contrast；每项特性与其所属版本号构成 link；右侧升级提醒、显式调用命令及 4 处原始出处超链接构成执行守卫 parent
- **Composition**: 浅色研发工作室画布（#F5F7FB）；顶部承接 P10 治理标签 Morph 过渡；左 62% 放置 7 行原生语义状态矩阵表 `stability-boundary-matrix`（薄荷绿 Stable 徽章 vs 琥珀色 Preview 徽章 + 精确出处版本）；右 34% 纵向排布「Preview 显式语法警示卡」「0.12 `uv_build` 升级上界提示卡」及「4 处可点击溯源索引卡」+ 底部待展开安装命令条（Morph 衔接 P12）
- **Title**: 生产边界：分清 0.12 已稳定能力与 Preview 试验项
- **Core message**: uv 0.12.0（2026-07-28）已将多项高价值安全与打包特性转正，而前沿缓存/索引优化仍受 `--preview-features` 显式隔离，切勿盲目固化进团队标准流程
- **Content**:
  - 左侧原生语义状态表 `stability-boundary-matrix`（源自 `uv_CHANGELOG.md` 0.12.0–0.12.10 与 `Managing_dependencies_uv.md`）：
    - `packaged-init` | `已稳定 · 0.12.0` | `uv init` 默认声明 `uv_build` 与 `src/` 包布局
    - `venv-safe-clear` | `已稳定 · 0.12.0` | `uv venv --clear` 拒绝误删非虚拟环境目录（需 `--force`）
    - `target-workspace-discovery` | `已稳定 · 0.12.0` | `uv run` 按目标脚本所在目录自动定位所属项目
    - `供应链安全与合规加固` | `已稳定 · 0.12.0` | 拒 `.tar.bz2`/`.tar.xz`、禁 MD5-only `--require-hashes`、防覆盖解释器、TOML 1.0 兼容
    - `content-addressed-cache` | `Preview · 0.12.7/0.12.8` | 按内容哈希对已解压 wheel 文件跨包去重缓存
    - `index-by-name` | `Preview · 0.12.5` | 通过已配置名称选择专用包索引（如 `--index pytorch`）
    - `cache-physical-space` 等 | `Preview · 0.12.2/0.12.10` | 物理回收磁盘统计、锁文件省略无关 `exclude-newer-package`
  - 右上 Preview 警示与语法示例：`uv add --preview-features index-by-name torch --index pytorch` —— Preview 特性无稳定性承诺，禁止写入团队标准 CI 模板
  - 右中 0.12 升级提示：已有项目若在 `[build-system]` 限制了 `uv_build` 上界，仅需放宽至 `uv_build>=0.11.32,<0.13`（配置零破坏性变更）
  - 右下 4 处原始核验入口（原生超链接）：官方文档（`docs.astral.sh/uv`）、CHANGELOG（`CHANGELOG.md`）、Astral 博文（`astral.sh/blog/uv`）、基准说明（`BENCHMARKS.md`）
- **Visualization**: 原生语义状态表 `stability-boundary-matrix`（`table/feature_matrix`，列：特性项 / 当前状态与版本 / 核心行为与边界）
- **Native-ready**: stability-boundary-matrix=yes
- **Hyperlinks**: `docs.astral.sh/uv` → `https://docs.astral.sh/uv/`；`CHANGELOG.md` → `https://raw.githubusercontent.com/astral-sh/uv/main/CHANGELOG.md`；`astral.sh/blog/uv` → `https://astral.sh/blog/uv`；`BENCHMARKS.md` → `https://raw.githubusercontent.com/astral-sh/uv/main/BENCHMARKS.md`
- **Motion suggestion**: 顶部治理标承接 P10 Morph 到位；状态表溶解显现，琥珀 Preview 警示块轻晃提醒；底部安装命令条作为 Morph 锚点在 P12 展开为双平台控制台
- **Fact IDs**: `sources/uv_CHANGELOG.md` 0.12.0–0.12.10, `sources/Managing_dependencies_uv.md`
- **page_rhythm**: dense

#### Slide 12 - 行动闭环：跨平台零依赖安装，今天先换一条命令

- **Audience move**: 认可 uv 的速度、架构与生产边界 → 立即拿到可复制的跨平台一键安装脚本和零风险渐进试点三步法，今天就能在一个现有项目上跑通第一条命令
- **Relationships**: 三大平台（macOS / Linux / Windows）与备选安装渠道构成 membership；三步渐进试点动作（装单二进制 → 跑 `uv venv + uv pip install` → 择机转项目流）构成严格 order；所有动作与「标准兼容、零锁定、无需先装 Python」前提构成 link
- **Closing impact**: 唯一核心行动 = 一行独立脚本装好 uv，挑一个现有项目执行 `uv venv` + `uv pip install -r requirements.txt`；收束金句 = 「先换一条命令，再谈换一套流程」；composition Reference = 深色暗场锚点页，上半幅为由 P11 Morph 展开的双平台发光独立安装终端，下半幅为三步渐进试点轨道与收束金句通栏
- **Composition**: 深色暗场锚点页（#0D0A1A）；顶部跨平台身份带（Apple / Linux / Windows 品牌标 + 零 Python/Rust 声明）；中段并列两块发光安装终端卡（macOS/Linux `curl` 与 Windows `PowerShell`）配右侧备选渠道芯片（`pip` / `pipx` / `Homebrew`）；下段为横向 3 步零风险试点轨道（带沿轨向右的动效脉冲）与电光紫/薄荷绿高光收束金句条 + 4 处溯源链接脚注
- **Title**: 跨平台零依赖安装：今天先换一条命令
- **Core message**: 安装 uv 无需预先配置 Python 或 Rust；从单个现有项目的 `uv venv` 与 `uv pip install` 起步，标准兼容、随时可回退、零迁移风险
- **Content**:
  - 跨平台声明：全面支持 **macOS / Linux / Windows** —— 官方独立二进制安装，无需预装 Rust 或 Python
  - macOS & Linux 独立安装：`curl -LsSf https://astral.sh/uv/install.sh | sh`
  - Windows (PowerShell) 独立安装：`powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
  - 备选安装渠道：`pip install uv` · `pipx install uv` · `Homebrew`（详见官方文档安装页）
  - 三步零风险试点路径：
    - `STEP 01 装二进制`：运行上方一行官方脚本，10 秒内独立就绪，不触碰现有 Python 环境
    - `STEP 02 换两条命令`：进入任一现有仓库，运行 `uv venv` 与 `uv pip install -r requirements.txt`（PEP 405 标准环境，可随时与其他工具互换，无锁定）
    - `STEP 03 按需演进`：团队验证收益后，再逐步迁入 `uv init / uv add / uv.lock` 全项目工作流
  - 收束金句：**「先换一条命令，再谈换一套流程。」**
  - 底部核验脚注与超链接：官方文档 `docs.astral.sh/uv` · 博文 `astral.sh/blog/uv` · `CHANGELOG.md`（v0.12.10, 2026-09-04） · `BENCHMARKS.md`（全卷基准均为 Astral macOS 实测，未做本机复测）
- **Hyperlinks**: `docs.astral.sh/uv` → `https://docs.astral.sh/uv/`；`astral.sh/blog/uv` → `https://astral.sh/blog/uv`；`CHANGELOG.md` → `https://raw.githubusercontent.com/astral-sh/uv/main/CHANGELOG.md`；`BENCHMARKS.md` → `https://raw.githubusercontent.com/astral-sh/uv/main/BENCHMARKS.md`
- **Motion suggestion**: 双平台安装控制台由 P11 底部命令条 Morph 放大聚焦；试点三步轨道亮起并由一枚高光节点沿轨道向右推进至收束金句，最终金句缩放闪耀定格
- **Fact IDs**: `sources/uv.md` Installation & The pip interface, `sources/uv_Python_packaging_in_Rust.md`, `sources/uv_CHANGELOG.md`
- **page_rhythm**: anchor

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: 严格对齐 12 页最终 SVG 可见内容，以简体中文撰写地道、克制且有节奏感的开发者发布会讲稿；补足工具链工程背景与页间衔接（包含 P03 退场接管、P07 交互点击演示提示与 P08/P09 基准口径声明——凡提及性能倍数必须口头复述测量者 Astral、平台 macOS、对照版本 Python 3.12.4、日期 2024-02-15 及未做本机复测），不引入源文档之外的事实
- **Total duration**: 约 25 分钟（12 页，平均每页约 2 分钟，P03、P05、P08、P09 各留 2.5–3 分钟）
- **Notes style**: conversational（资深 Python/Rust 工程师同行分享口吻，硬核实证、零营销空话）
- **Presentation purpose**: 清晰揭示传统 Python 7 工具碎片裂缝，演示 uv 单一 Rust 二进制的全生命周期工作流与实测性能口径，划清 0.12.x 稳定与 Preview 边界，推动听众今天在一个现有项目上跑通第一条 `uv pip` 命令
