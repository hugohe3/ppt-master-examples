<!-- ppt-master-schema: design-spec/v1 -->
# 346_neon_uv_launch_20270102 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 346_neon_uv_launch_20270102 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | Python 开发者、基础设施工程师、开源社区与技术团队负责人 |
| Communication Intent | 以开发者主题发布会形式全面呈现 Astral `uv`（基于 Rust 的 Python 包与项目管理器）的性能跃迁、一体化工程工作流、`uv pip` 平滑迁移路径与 `0.12.x` 生产级安全稳态边界，促成团队立即上手试用与迁移 |
| Desired Audience Outcome | 掌握 `uv` 取代七大传统工具的核心原理与官方 macOS/Trio 实测依据，熟悉 `uv init`/`uv run`/`uv pip` 日常命令及 `0.12.x` 稳态与预览边界，会后 60 秒内完成安装并开展迁移评估 |
| Core Message / Ask / Action | 单一 Rust 静态二进制统一 Python 包、虚拟环境、解释器与项目全生命周期，带来 10–100× 提速与高确定性工程体验；立即通过官方脚本安装 `uv` 并启动渐进迁移 |
| Delivery Context | 开发者技术发布会现场主题演讲（Presenter-led Keynote），会后作为团队技术参考与命令迁移手册留存 |
| Artifact Afterlife | 研发团队内部传阅、命令映射速查与 `0.12.x` 升级治理参考 |
| Reading Mode | balanced |
| Image Usage | none |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user confirmed |
| Custom Animations | enabled — user confirmed |
| Narration Audio | disabled — default |
| Required Coverage | 完整覆盖 Astral 官方 macOS/Python 3.12.4/Trio 基准条件与解析/安装/`.venv` 实测数值；官方 Features 文档 6 大能力域 38 项核心命令分布；旧工具到 `uv` 迁移对照表与 `0.12.x` 稳态 vs 预览边界矩阵；官方文档可点击超链接 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style (Reference)

- **Mode**: showcase
- **Visual style**: custom
- **Visual Style Behavior**: High-craft Astral developer launch keynote alternating deep obsidian-indigo dark anchor canvases with crisp cool-alabaster light engineering evidence spreads; sharp geometric precision, solid-massing architectural diagrams, localized luminous accents on dark canvases, Swiss modular grid and data-journalism discipline on light chart/table pages, and crisp monospace terminal surfaces with zero decorative clutter.
- **Visual Style References**: dark-tech, swiss-minimal, data-journalism, blueprint

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #0E0A1C | Deep obsidian-indigo dark keynote anchor ground |
| Secondary background | #F6F7FA | Crisp cool-alabaster light engineering spread ground |
| Primary | #6D28D9 | Iconic Astral electric violet lead structural & `uv` benchmark highlight |
| Accent | #F59E0B | Surgical complementary Astral solar amber focal highlight on dark grounds & graphical callouts |
| Secondary accent | #A78BFA | Luminous soft ultraviolet highlight for dark-ground syntax, borders & secondary accents |
| Body text | #18181B | Crisp high-contrast obsidian ink for all light-ground body copy & labels |
| Secondary text | #52525B | Neutral slate ink for light-ground captions, provenance notes & muted competitor labels |
| Divider | #D8DCE6 | Clean structural hairlines on light engineering spreads |

### Supporting Palette (Reference)

- Dark elevated terminal / card ground: `#1A1130` · Deep violet radial accent wash: `#261230` · Dark divider / subtle grid line: `#2E2448`
- Dark primary ink: `#F8FAFC` · Dark secondary ink: `#A1A1AA`
- Light pure card ground: `#FFFFFF` · Light subtle band / header tint: `#ECEEF4` · Light soft violet tint: `#EDE9FE`
- Legacy tool neutral tonal grays (charts & tables): `#94A3B8` (mid slate), `#64748B` (deep slate), `#CBD5E1` (light slate)
- Burnished amber graphical rule/badge on light (never small body text): `#B45309`

## IV. Typography System (Reference)

- **Title stack**: Space Grotesk, Noto Sans SC
- **Body stack**: Inter, Noto Sans SC
- **Code stack**: IBM Plex Mono, Noto Sans SC

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 18 |
| Title | 34 |
| Subtitle | 20 |
| Display | 56 |
| Code | 14 |
| Annotation | 13 |

## V. Layout Principles (Reference)

- Alternate dark obsidian keynote anchors/live demos (8 slides: P01–P03, P06–P08, P10, P12) with crisp alabaster light engineering evidence spreads (4 slides: P04–P05, P09, P11) for clear act cadence and visual relief.
- Maintain strict outer margins (`x=60..1220`, `y=48..680`) and clean typographic alignment without repetitive boxed card grids.
- Use solid-massing native geometry (directional flow chevrons, architectural stacked plates, orbital focal gauges) rather than thin wireframe boxes.
- Keep `uv` highlighted in electric violet `#6D28D9` (or luminous solar amber `#F59E0B` on dark key metrics) while legacy tools (`poetry`, `pip-compile`, `pdm`, `pip-sync`, `virtualenv`, `venv`) sit strictly in neutral cool-slate tonal grays to preserve immediate grayscale value hierarchy.

## VI. Icon Usage Specification

- **Primary bundled library**: phosphor-duotone

| Icon Path | Meaning |
| --- | --- |
| phosphor-duotone/terminal-window | CLI terminal and shell execution |
| phosphor-duotone/lightning | Extreme Rust performance and warm-cache speed |
| phosphor-duotone/package | Distributions, wheels, and packaging backend |
| phosphor-duotone/folder-lock | Project workspace and universal lockfile |
| phosphor-duotone/rocket-launch | Product launch and 60-second quickstart |
| phosphor-duotone/shield-check | Supply-chain security and stabilized baselines |
| phosphor-duotone/file-code | PEP 723 inline scripts and pyproject.toml |
| phosphor-duotone/wrench | Ephemeral tools and uvx |
| phosphor-duotone/cpu | Single static Rust binary and PGO compilation |
| phosphor-duotone/stack | Workspaces and layered engine architecture |
| phosphor-duotone/gear-six | Cache, utility commands, and configuration |
| phosphor-duotone/link-simple | Reflinking, hardlinking, and official links |
| phosphor-duotone/seal-check | Production-stabilized 0.12.x features |
| phosphor-duotone/flask | Opt-in preview features |
| phosphor-duotone/git-branch | Git dependency sources and resolution |
| phosphor-duotone/database | Global deduplicated module cache and indexes |
| phosphor-duotone/tree-structure | Dependency tree and PubGrub solver |
| phosphor-duotone/book-open | Official Astral documentation |
| phosphor-duotone/arrow-up-right | Clickable external references and migration |
| phosphor-duotone/download-simple | Standalone installer commands |
| simple-icons/python | Python ecosystem brand mark |
| simple-icons/rust | Rust language brand mark |
| simple-icons/github | GitHub repository brand mark |
| simple-icons/pypi | PyPI registry brand mark |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P04 | chart | horizontal_bar_chart | Side-by-side warm-cache resolution & installation latency comparison (`uv` vs `poetry`, `pip-compile`, `pdm`, `pip-sync`) |
| P05 | chart | horizontal_bar_chart | Stacked two-scale `.venv` creation latency comparison (without seed vs with seed packages) |
| P06 | chart | horizontal_bar_chart | Official `Features` documentation 6-domain CLI subcommand count breakdown (38 total entries) |
| P09 | table | comparison_matrix | 7 legacy Python workflows mapped to modern `uv` commands and `uv pip` drop-in equivalents |
| P11 | table | feature_matrix | `uv 0.12.x` production-stabilized baselines vs `--preview-features` opt-in boundary matrix |

## VIII. Image Resource List

None planned.

## IX. Content Outline

### Part 1: Opening & Consolidation Vision

#### Slide 01 - uv：用 Rust 重写 Python 包与项目管理

- **Audience move**: Capture developer attention immediately with Astral's flagship promise — a single Rust static binary delivering 10–100× faster Python packaging and project management.
- **Relationships**: contrast (legacy fragmented 7-tool stack vs single Rust binary `uv`)
- **Rhythm**: anchor
- **Cover impact**: Monumental `uv` display wordmark paired with `10–100×` solar-amber performance callout, an orbital deep-violet quarter-arc horizon (`C003`-inspired dark-tech geometry), and a floating obsidian quick-install terminal hero card (`curl -LsSf https://astral.sh/uv/install.sh | sh` → `uv 0.12.10`).
- **Composition**: Inspired by `C003` quarter-circle-corner inverted into a subtle orbital violet-indigo horizon sweeping across the lower-right dark obsidian canvas. Left column carries monumental `uv` geometric display mark, Chinese keynote title, subtitle naming the 7 replaced tools, brand badges (`Python × Rust`), and clickable official doc links; lower-right anchors the live obsidian install terminal card (`id="hero-terminal"`) with solar-amber highlight badge. Generous dark negative space above right keeps the silhouette architectural and stage-ready.
- **Title**: uv：用 Rust 重写 Python 包与项目管理
- **Core message**: 一个用 Rust 编写的极速 Python 包与项目管理器，以单一静态二进制统一替代 `pip`、`pip-tools`、`pipx`、`poetry`、`pyenv`、`twine` 与 `virtualenv`。
- **Content**:
  - 产品定位：由 Astral（Ruff 背后团队）打造，最新版本 `0.12.10`（2026-09-04 发布），支持 macOS、Linux 与 Windows，无需预装 Python 或 Rust 即可独立安装。
  - 核心指标：比 `pip` 快 10–100×；单命令安装 `curl -LsSf https://astral.sh/uv/install.sh | sh`。
  - 生态标识：Python 生态 × Rust 引擎 · 官方文档与 GitHub 仓库直达入口。
- **Hyperlinks**: `docs.astral.sh/uv` → `https://docs.astral.sh/uv/`；`github.com/astral-sh/uv` → `https://github.com/astral-sh/uv`
- **Motion suggestion**: Subtle staggered hero reveal (`uv` mark & title → install terminal → clickable official links); `hero-terminal` establishes the recurring terminal visual grammar.

#### Slide 02 - 告别七工具碎片化：Python 生态的“Cargo 时刻”

- **Audience move**: Validate every Python engineer's daily friction across fragmented tools and prove why `uv` consolidates them into one high-confidence toolchain.
- **Relationships**: membership + contrast (7 fragmented legacy tools converging into 1 unified static binary `uv`)
- **Rhythm**: dense
- **Composition**: Left-to-right solid-massing convergence architecture on dark obsidian `#0E0A1C`. Left half stacks 7 muted slate-gray legacy tool blocks (`pip`, `pip-tools`, `pipx`, `poetry`, `pyenv`, `twine`, `virtualenv`) annotated with real pain points (`多解释器割裂`、`锁文件不统一`、`解析缓慢`、`低确定性报错`); wide solid-fill violet-tinted convergence chevrons funnel visually into a bold right-hand monolithic `uv` core pillar carrying the unified value props and Rye stewardship milestone.
- **Title**: 告别七工具碎片化：Python 生态的“Cargo 时刻”
- **Core message**: 将 Python 工具链从“多工具拼装、低确定性折腾”升级为如 Rust Cargo 般单一、快速、可信赖的一体化工程体验。
- **Content**:
  - 传统痛点：包安装（`pip`）、锁依赖（`pip-tools`）、虚拟环境（`virtualenv`）、全局工具（`pipx`）、解释器版本（`pyenv`）、项目管理（`poetry`）与构建发布（`twine`）各自为政，且强依赖本机已有 Python 环境（`pip` vs `pip3`）。
  - 统一方案：`uv` 以单一静态二进制交付，既提供高层项目管理工作流，也保留模块化低层接口，零 Python 前置依赖。
  - 生态协同：2024 年 2 月首发即携手 Armin Ronacher 接管 Rye，共同推进“Python 版 Cargo”统一继任者愿景。
- **Hyperlinks**: `Astral 首发博客` → `https://astral.sh/blog/uv`
- **Motion suggestion**: Legacy 7-tool group enters then cleanly dims/exits (`fade-out` / subtle recede) as the convergence chevrons and monolithic `uv` core animate into focus.

### Part 2: Act I — Extreme Performance & Rust Architecture

#### Slide 03 - 01 · 极致性能：从秒级等待到毫秒响应

- **Audience move**: Pivot cleanly into Act I with unmistakable stage presence, framing the benchmark numbers before revealing the full data spreads.
- **Relationships**: none (chapter anchor with 3 proof metrics)
- **Rhythm**: anchor
- **Composition**: Inspired by `B527` circular-medallion-split reinterpreted as a dark-tech precision orbital ring gauge on the left (`x=90..480`) enclosing a monumental solar-amber `"10–100×"` hero figure against deep violet `#1A1130`, balanced on the right by crisp Swiss-aligned chapter typography (`01 / EXTREME PERFORMANCE`), 3 horizontal rule-separated proof KPIs (`0.01s 热缓存解析` · `0.06s 热缓存安装` · `4.1ms 空环境创建`), and an explicit bottom provenance bar citing Astral's macOS / Python 3.12.4 / Trio benchmark methodology.
- **Title**: 01 · 极致性能：从秒级等待到毫秒响应
- **Core message**: 借助 Rust 原生实现与全局零拷贝缓存，依赖解析与环境重建从数秒级跃迁至毫秒级。
- **Content**:
  - 章节定位：Act I — 实测基准与底层 Rust 性能架构拆解。
  - 三项官方标杆实测：热缓存解析 `0.01s`（较 `pdm` 快 337×）、热缓存安装 `0.06s`（较 `pip-sync` 快 77×）、无预装包创建 `.venv` 仅 `4.1ms`（较 `python -m venv` 快 18×）。
  - 严谨口径声明：全部基准来自 Astral 官方 `BENCHMARKS.md` 与首发博客（macOS、Python 3.12.4、`hyperfine`、Trio 依赖集）。
- **Hyperlinks**: `BENCHMARKS.md` → `https://github.com/astral-sh/uv/blob/main/BENCHMARKS.md`

#### Slide 04 - Trio 真实依赖实测：热缓存解析 0.01s，安装 0.06s

- **Audience move**: Convince skeptical engineers with transparent, calibrated side-by-side benchmark charts showing exact timings and explicit benchmark caveats.
- **Relationships**: contrast (tool-by-tool latency across warm resolution and warm installation)
- **Rhythm**: dense
- **Composition**: Crisp cool-alabaster `#F6F7FA` data-journalism spread. Top header band states the headline finding alongside two compact ratio badges (`冷缓存 8–10×` / `热缓存 80–115×`). Middle canvas splits evenly into two clean white chart cards with zero visual noise, each hosting a calibrated native horizontal bar chart (`uv` in electric Astral violet `#6D28D9` vs legacy tools in neutral slate gray `#94A3B8`/`#CBD5E1`). Bottom editorial strip states exact test conditions and caveats from `BENCHMARKS.md`.
- **Title**: Trio 真实依赖实测：热缓存解析 0.01s，安装 0.06s
- **Core message**: 在真实项目 Trio 依赖集热缓存场景下，`uv` 解析耗时仅 0.01s、安装耗时仅 0.06s，大幅领先同类工具。
- **Content**:
  - 热缓存依赖解析（`docs-requirements.in`，越小越快）：`uv` **0.01s**、`poetry` **0.60s**（60×）、`pip-compile` **1.56s**（156×）、`pdm` **3.37s**（337×）。
  - 热缓存依赖安装（重建 `.venv` 并安装，越小越快）：`uv` **0.06s**、`poetry` **0.99s**（16.5×）、`pdm` **1.90s**（31.7×）、`pip-sync` **4.63s**（77.2×）。
  - 官方对比口径与边界说明：无缓存冷启动整体快 **8–10×**，热缓存整体快 **80–115×**；全部数据为 Astral 在 macOS（APFS Reflink）+ Python 3.12.4 下通过 `hyperfine` 测得，Linux 采用 Hardlink 策略，而重度源码编译（sdist）受限于编译器本身，各工具耗时趋近。
- **Native-ready**: `p04-warm-resolve=yes; p04-warm-install=yes`
- **Hyperlinks**: `Astral BENCHMARKS.md` → `https://github.com/astral-sh/uv/blob/main/BENCHMARKS.md`

#### Slide 05 - 为什么快 80 倍：Rust 架构与 4.1ms 虚拟环境创建

- **Audience move**: Explain the engineering mechanisms behind the speed so the audience sees durable systems engineering rather than benchmark tricks.
- **Relationships**: contrast (`.venv` creation latencies across 3 tools) + parent/layers (4 architectural layers of `uv`'s Rust engine)
- **Rhythm**: dense
- **Composition**: Asymmetric 54/46 light engineering spread on `#F6F7FA`. Left column stacks two independent calibrated native horizontal bar charts on separate linear scales so small millisecond values stay legible: top chart (`0–80ms`) compares `.venv` creation without seed packages (`uv 4.1ms` vs `virtualenv 24.1ms` vs `venv 74.4ms`); bottom chart (`0–1600ms`) compares with seed packages (`uv 18.2ms` vs `virtualenv 141.4ms` vs `venv 1540ms`). Right column renders a 4-layer solid-massing architectural stack with electric-violet index spine detailing the Rust engine internals.
- **Title**: 为什么快 80 倍：Rust 架构与 4.1ms 虚拟环境创建
- **Core message**: `uv venv` 创建环境最高快约 80 倍，背后是 PubGrub 求解器、全局零拷贝缓存、原生 PEP 实现与全平台 PGO 的系统工程合力。
- **Content**:
  - 虚拟环境创建基准（`scripts/benchmarks/venv.sh`，macOS / Python 3.12.4）：
    - 无预装种子包（无 `pip`/`setuptools`）：`uv` **4.1ms**、`virtualenv` **24.1ms**（5.9×）、`python -m venv` **74.4ms**（18.1×）。
    - 含预装种子包（含 `pip`/`setuptools`）：`uv` **18.2ms**、`virtualenv` **141.4ms**（约 7×）、`python -m venv` **1,540ms / 1.54s**（约 80×），生成标准兼容 PEP 405 环境、无厂商锁定。
  - 四层 Rust 性能引擎：
    1. **PubGrub 冲突驱动求解器**：基于 `pubgrub-rs`，支持版本区间空洞合并与索引化锁文件遍历（`0.12.4/0.12.8`）。
    2. **全局去重模块缓存**：macOS 使用 Copy-on-Write Reflink、Linux 使用 Hardlink，避免重复下载、解压与磁盘占用。
    3. **原生 Rust 标准实现**：零 Python 进程开销实现 PEP 440/508/517/518/405/621/625/723/735。
    4. **PGO 静态二进制编译**：`0.12.6` 起对 Linux x86-64/ARM64、Windows x86-64、macOS ARM64 全量启用 Profile-Guided Optimization。
- **Native-ready**: `p05-venv-bare=yes; p05-venv-seed=yes`

### Part 3: Act II — Unified Workflow & Zero-Friction Migration

#### Slide 06 - 02 · 一体化工具链：六大能力域与 38 项核心命令

- **Audience move**: Transition into Act II by showing that `uv` is not merely a fast `pip` clone, but a complete, cleanly modular 6-domain developer interface.
- **Relationships**: membership (38 documented CLI commands grouped into 6 modular domains)
- **Rhythm**: dense
- **Composition**: Dark obsidian `#0E0A1C` panoramic chapter + data overview. Top left displays Act II chapter badge (`02 / UNIFIED TOOLCHAIN`) and title. Left 52% presents a dark-themed calibrated native horizontal bar chart (`p06-cli-surface`) showing exact command counts across all 6 official `Features` sections (`The pip interface 10`, `Projects 9`, `Utility 6`, `Python versions 5`, `Tools 5`, `Scripts 3`, totaling 38 documented entries). Right 44% aligns 6 crisp horizontal rule-separated domain rows with `phosphor-duotone` icons, monospace command pills, and single-line capability summaries.
- **Title**: 02 · 一体化工具链：六大能力域与 38 项核心命令
- **Core message**: `uv` 将 Python 开发拆分为 6 个既可独立调用、又能无缝协同的能力域，共覆盖官方 Features 文档 38 项核心命令入口。
- **Content**:
  - **The pip interface（10 项）**：`uv venv`、`uv pip install/show/freeze/check/list/uninstall/tree/compile/sync` — 低层手工控制与旧工作流直接加速。
  - **Projects（9 项）**：`uv init/add/remove/sync/lock/run/tree/build/publish` — `pyproject.toml` + `uv.lock` 全生命周期管理。
  - **Utility（6 项）**：`uv cache clean/prune/dir`、`uv tool dir`、`uv python dir`、`uv self update` — 缓存与自身状态维护。
  - **Python versions（5 项）**：`uv python install/list/find/pin/uninstall` — 自动安装与多版本切换（3.42s 同时装 3 个版本）。
  - **Tools（5 项）**：`uvx`/`uv tool run`、`install/uninstall/list/update-shell` — 瞬时或全局运行 `ruff`/`pycowsay` 等 CLI 工具。
  - **Scripts（3 项）**：`uv run`、`uv add --script`、`uv remove --script` — PEP 723 单文件脚本隔离依赖执行。
- **Native-ready**: `p06-cli-surface=yes`
- **Hyperlinks**: `Features 官方文档` → `https://docs.astral.sh/uv/getting-started/features/`

#### Slide 07 - 现代项目工作流：从 `uv init` 到 `uv run` 的零漂移闭环

- **Audience move**: Make the daily developer workflow tangible through real official terminal output and the deterministic lock-sync-run invariant.
- **Relationships**: order (`uv init` → `uv add` → `uv lock` → `uv run` → `uv build`) + parent (project directory anatomy)
- **Rhythm**: dense
- **Composition**: Dark developer live-demo stage on `#0E0A1C`. Left 54% places the signature obsidian terminal window (`id="hero-terminal"`, deterministic Morph source for P08) executing the official `uv init` → `uv add ruff` → `uv lock` → `uv run` → `uv build` sequence with exact documented millisecond timings highlighted in solar amber `#F59E0B`. Right 42% shows the clean blueprint project directory tree (`pyproject.toml`, `.python-version`, `uv.lock`, `.venv/`, `src/`) above a highlighted solid-spine callout explaining `uv run`'s automatic lock+sync guarantee.
- **Title**: 现代项目工作流：从 `uv init` 到 `uv run` 的零漂移闭环
- **Core message**: 每次执行 `uv run` 前自动校验 `pyproject.toml → uv.lock → .venv` 一致性，彻底省去手动激活环境与环境漂移烦恼。
- **Content**:
  - 真实终端流水线（来自 `uv.md` 与 `Working_on_projects_uv.md`）：
    - `$ uv init hello-world && cd hello-world`（`0.12.0+` 默认启用 `uv_build` 构建后端与 `src/` 包布局）
    - `$ uv add ruff` → `Resolved 2 packages in 170ms` · `Installed 2 packages in 1ms`
    - `$ uv lock` → `Resolved 2 packages in 0.33ms` · `$ uv sync` → `Checked 1 package in 0.02ms`
    - `$ uv run ruff check` → `All checks passed!` · `$ uv build` → 生成 `.whl` 与 `.tar.gz`
  - 核心工程文件剖析：`pyproject.toml`（元数据与依赖声明）、`.python-version`（锁定解释器版本）、`uv.lock`（跨平台可读 TOML 锁文件，纳入 Git 版本控制）、`.venv/`（自动维护的隔离环境，无需手动 `source .venv/bin/activate`）。
- **Hyperlinks**: `Working on projects 指南` → `https://docs.astral.sh/uv/guides/projects/`
- **Motion suggestion**: `hero-terminal` serves as the Morph source pairing with `hero-terminal` on Slide 08 (`transition: morph` on Slide 08).

#### Slide 08 - 统一依赖源、Cargo 式工作区与 PEP 723 单文件脚本

- **Audience move**: Show that `uv` scales smoothly in both directions — up to multi-package Cargo-style monorepos with platform-split GPU indexes, and down to zero-boilerplate single-file scripts and ephemeral tools.
- **Relationships**: membership (5 `[tool.uv.sources]` types + 3 dependency tables + Scripts & `uvx` tools)
- **Rhythm**: dense
- **Composition**: Direct Morph continuation from Slide 07 on `#0E0A1C`. The obsidian terminal (`id="hero-terminal"`) morphs cleanly from left to right-top (displaying `pyproject.toml` `[tool.uv.sources]` platform-split PyTorch index + `[dependency-groups]` + `uv run example.py` `Installed 5 packages in 12ms`), while the left 52% stacks three clean typographic architecture bands separated by subtle violet-slate rules covering Sources, PEP 735 Groups, and Scripts/`uvx`.
- **Title**: 统一依赖源、Cargo 式工作区与 PEP 723 单文件脚本
- **Core message**: 向上支撑 Cargo 式多包工作区与分平台索引，向下覆盖 PEP 723 单文件脚本与 `uvx` 瞬时工具调用。
- **Content**:
  - **五类扩展依赖源（`[tool.uv.sources]`）**：Index（支持 `explicit = true` 与按平台 marker 自动分轨 PyTorch CPU/CUDA 索引）、Git（`tag`/`branch`/`rev`/`subdirectory`/`lfs`）、URL、Path（`--editable` 或 `package = false` 虚拟依赖）、Workspace（`{ workspace = true }` 默认可编辑）。
  - **标准化分层依赖表**：`project.dependencies`（PEP 621 发布依赖）、`optional-dependencies`（Extras）、`dependency-groups`（PEP 735 本地开发组，支持 `include-group` 嵌套与组级 `requires-python`）。
  - **轻量化脚本与瞬时工具**：`uv add --script example.py requests` 写入 PEP 723 内联元数据，`uv run example.py` 仅 `12ms` 完成 5 包隔离安装；`uvx pycowsay` / `uv tool install ruff`（`6ms` 解析、`2ms` 安装）取代 `pipx`。
- **Hyperlinks**: `Managing dependencies 文档` → `https://docs.astral.sh/uv/concepts/projects/dependencies/`
- **Motion suggestion**: Slide enters via native `morph` transition from Slide 07 (`hero-terminal` repositions and reshapes seamlessly from left stage to right code panel), followed by crisp staggered reveal of the three capability bands.

#### Slide 09 - 零配置平滑迁移：旧工具命令到 `uv` 的一一映射

- **Audience move**: Remove adoption fear by giving teams a concrete command lookup table plus a safe low-level `uv pip` drop-in bridge.
- **Relationships**: contrast (7 legacy tools mapped side-by-side to modern `uv` commands and `uv pip` equivalents)
- **Rhythm**: dense
- **Composition**: Crisp cool-alabaster `#F6F7FA` migration workbench. Left 68% houses the full-height native semantic comparison table (`p09-migration-table`) mapping 7 legacy tools to modern `uv` workflow, `uv pip` drop-in interface, and concrete benefits. Right 28% holds a concise `uv pip` power-feature column (`--universal`、`--resolution=lowest`、`--python-version`、`-o overrides.txt`、`--cert`) above an interactive clickable pill button (`id="drawer-trigger"`) that toggles a dark obsidian quick-migration command drawer (`id="drawer-panel"`) via `trigger_shape`.
- **Title**: 零配置平滑迁移：旧工具命令到 `uv` 的一一映射
- **Core message**: 既可用 `uv pip` 零改造替代既有 `requirements.txt` 流水线，也可按需逐步迁入 `uv.lock` 现代项目工作流。
- **Content**:
  - 七大旧工具映射表（`pip install`、`pip-compile`/`pip-sync`、`venv`/`virtualenv`、`pipx`、`pyenv`、`poetry`、`build`/`twine` → 现代 `uv` 命令与 `uv pip` 低层对应命令及收益）。
  - `uv pip` 兼容声明与超集能力：完全用 Rust 实现、绝不调用 `pip`；额外支持 `--universal` 跨平台锁文件（43 包解析 `12ms`）、`--resolution=lowest` 最低版本测试、`--python-version` 跨目标版本解析、`-o overrides.txt` 覆盖错误上界与 `--cert` PEM 证书包。
  - 交互抽屉示例：`requirements.txt` 一键迁入项目（`uv add -r requirements.txt -c constraints.txt`）或低层编译同步（`uv pip compile` `12ms` / `uv pip sync` `208ms`）。
- **Native-ready**: `p09-migration-table=yes`
- **Hyperlinks**: `The pip interface 文档` → `https://docs.astral.sh/uv/pip/`
- **Motion suggestion**: Interactive `trigger_shape`: clicking `drawer-trigger` reveals `drawer-panel` (`requirements.txt` 3-line migration recipe) on stage without crowding the initial view.

### Part 4: Act III — `0.12.x` Production Maturity & Quickstart

#### Slide 10 - 03 · 生产级成熟度：`uv 0.12.x` 演进与安全基线

- **Audience move**: Shift focus from initial speed to enterprise/production readiness, demonstrating disciplined engineering maturation from `0.12.0` to `0.12.10`.
- **Relationships**: order (4 core pillars of the `0.12.0` → `0.12.10` release series)
- **Rhythm**: anchor
- **Composition**: Inspired by `C022` staggered slanted planes on dark obsidian `#0E0A1C`. Bold architectural slanted deep-violet planes frame the giant white + solar-amber release headline **`v0.12.10`** (`2026-07-28 → 2026-09-04 · 十个密集迭代`) at upper-left/center, anchored below by a clean precision horizontal timeline/milestone bar showcasing the 4 major engineering breakthroughs (`默认 uv_build`、`供应链安全加固`、`四平台 PGO`、`CPython 3.15rc2 & ty 预览`).
- **Title**: 03 · 生产级成熟度：`uv 0.12.x` 演进与安全基线
- **Core message**: 从 `0.12.0` 到 `0.12.10` 的十个迭代全面夯实了默认打包规范、供应链安全校验、全平台 PGO 性能与前沿生态兼容。
- **Content**:
  - 版本跨度：`0.12.0`（2026-07-28）至 `0.12.10`（2026-09-04），兼容绝大多数现有项目平滑升级。
  - 四大生产里程碑：
    1. **开箱即用打包布局**：`uv init` 默认启用 `uv_build` 构建后端，TOML 1.0 兼容 sdist 正式稳定。
    2. **纵深供应链安全**：禁用 `.tar.bz2`/`.tar.xz` 与 MD5-only 哈希、拦截覆盖解释器的恶意 wheel、强制生效 `--require-hashes`、后量子 TLS 密钥交换与发布后自动吊销 PyPI Token。
    3. **底层极限性能**：四平台正式启用 PGO（`0.12.6`）、规范 `uv.lock` 直接解析器、并发下载去重与流式 ZIP 解压优化。
    4. **新运行时与生态前沿**：支持 CPython `3.14.7` / `3.15.0rc2`、Linux `s390x`/`ppc64le`/`loongarch64` 跨平台解析，以及 `content-addressed-cache` 与 `uv check`（`ty`）预览演进。

#### Slide 11 - 生产稳态 vs 预览前沿：`0.12.x` 能力边界清单

- **Audience move**: Equip technical leads with an accurate governance boundary so teams adopt stabilized `0.12.x` capabilities immediately while opting into `--preview-features` deliberately.
- **Relationships**: contrast (Production-stabilized defaults vs opt-in `--preview-features` across 6 engineering domains)
- **Rhythm**: dense
- **Composition**: Crisp cool-alabaster `#F6F7FA` governance spread. Top title bar introduces the exact `0.12.0–0.12.10` split. Center 72% hosts a high-clarity native semantic feature matrix table (`p11-stability-matrix`) with clean color-coded status headers (Astral violet `#6D28D9` for `生产默认稳定 (Stabilized)` vs obsidian-slate `#334155` + subtle amber dot accent for `可选预览 (--preview-features)`), covering 6 clear dimensions without visual clutter. Bottom single-line governance bar summarizes safe team rollout policy.
- **Title**: 生产稳态 vs 预览前沿：`0.12.x` 能力边界清单
- **Core message**: `0.12.x` 清晰划分了默认开启的生产稳态能力与需显式声明 `--preview-features` 的前沿特性，便于团队分级落地。
- **Content**:
  - 6 维对照矩阵（来源：`uv_CHANGELOG.md` `0.12.0`–`0.12.10`）：
    - **项目初始化与构建**：稳定 = `uv init` 默认 `uv_build` + TOML 1.0 sdist（`0.12.0`）｜ 预览 = `uv workspace metadata --sync --exact` 与流式 JSON（`0.12.3/0.12.6`）
    - **脚本与环境安全**：稳定 = 脚本相对路径发现项目 + `venv --clear` 防误删需 `--force` + 断链 `.venv` 即刻报错（`0.12.0`）｜ 预览 = `uv check` 集成 `ty` 类型检查与 `--fix`（`0.12.1/0.12.4`）
    - **缓存与系统资源**：稳定 = Reflink/Hardlink 缓存 + Unix 自动提升 `ulimit` 至 1,048,576（`0.12.0`）｜ 预览 = `content-addressed-cache` 跨 wheel 文件去重 + `cache-physical-space`（`0.12.2/0.12.7-8`）
    - **供应链与哈希**：稳定 = 禁 `.tar.bz2`/`.tar.xz`、禁 MD5-only、禁覆盖解释器 wheel、严格 `pylock.toml`、发布后吊销 PyPI Token（`0.12.0/0.12.10`）｜ 预览 = `artifact-hash-filtering` + `uv tool audit` 工具审计（`0.12.2/0.12.6`）
    - **索引与依赖升级**：稳定 = 传递预发布回退 `if-necessary`、`--prerelease-package`、后量子 TLS 密钥交换（`0.12.0/0.12.1/0.12.4`）｜ 预览 = `index-by-name` 按名选索引 + `uv upgrade` 批量升级（`0.12.0/0.12.5`）
    - **解析器与运行时**：稳定 = 四平台 PGO + 规范 `uv.lock` 直解 + CPython 3.14.7/3.15rc2（`0.12.1–9`）｜ 预览 = `uv tree --invert` 循环依赖展示 + `missing-exclude-newer-package-lock`（`0.12.10`）
- **Native-ready**: `p11-stability-matrix=yes`

#### Slide 12 - 60 秒切换到 `uv`：开启高确定性 Python 工程时代

- **Audience move**: Close the keynote with immediate developer agency — exact copy-paste install/run commands and clickable official links to start within one minute.
- **Relationships**: order (3-step 60-second adoption ladder: Install → Init/Migrate → Run & Ship)
- **Rhythm**: anchor
- **Composition**: Inspired by `B450` split-focus echoing P01's obsidian-indigo keynote aura. Left 56% anchors the closing thesis and three crisp monospace terminal step bars (`01 安装` · `02 新建或接管` · `03 运行与发布`) numbered in luminous solar amber `#F59E0B` on dark `#1A1130` tracks; right 40% presents an elevated deep-violet official resource hub card with 5 verified clickable hyperlinks, `Python / Rust / GitHub / PyPI` brand marks, and Astral release signature (`uv 0.12.10 · Backed by Astral`).
- **Title**: 60 秒切换到 `uv`：开启高确定性 Python 工程时代
- **Core message**: 无需改造现有 Python 环境，今天就能用一条命令安装 `uv`，从“低确定性折腾”迈向“高确定性交付”。
- **Content**:
  - **01 独立安装（无需 Python/Rust）**：macOS/Linux `curl -LsSf https://astral.sh/uv/install.sh | sh` · Windows `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`（亦支持 `pip` / Homebrew）。
  - **02 立即启用**：新项目 `uv init my-app && cd my-app && uv add httpx pytest`；存量项目零改造 `uv pip sync requirements.txt`。
  - **03 闭环交付**：`uv run pytest && uv build && uv publish` — 解析、测试、打包、发布一站到底。
  - **官方直达入口**：官方文档、GitHub 源码、首发技术博客、官方 Benchmark 仓库与 Astral 主页。
- **Hyperlinks**: `docs.astral.sh/uv` → `https://docs.astral.sh/uv/`；`github.com/astral-sh/uv` → `https://github.com/astral-sh/uv`；`astral.sh/blog/uv` → `https://astral.sh/blog/uv`；`BENCHMARKS.md` → `https://github.com/astral-sh/uv/blob/main/BENCHMARKS.md`；`astral.sh` → `https://astral.sh`

## X. Speaker Notes Plan (Reference)

- Simplified Chinese (`zh-CN`) developer keynote voice: crisp, technically grounded, energetic yet free of marketing fluff.
- Follow the `showcase` pacing: connect adjacent slides smoothly (e.g., bridging from 7-tool chaos to the 0.01s benchmark reveal, explaining why macOS APFS reflink and Linux hardlink save gigabytes in CI, walking live through the P07→P08 terminal Morph, introducing the interactive P09 migration drawer, and advising tech leads on the P11 `0.12.x` governance boundary).
- Every spoken benchmark figure explicitly preserves Astral's macOS / Python 3.12.4 / Trio provenance and never fabricates local test runs.

## Forbidden

- No AI-generated images or web raster images (user)
- No 4-hue neon rainbow palette mixing violet, cyan, emerald, and amber simultaneously (user)
- No fabricated local benchmark numbers outside Astral official published sources (user)
