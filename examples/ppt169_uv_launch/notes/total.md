# 01_cover

先看屏幕上的官方开门句：一个极快的 Python 包与项目管理器，用 Rust 写成。uv 由打造 Ruff 的 Astral 团队出品，今天我们拆解的版本是零点十二点十，发布日期为二零二六年九月四日，取自官方 CHANGELOG。它不是又一个普通包管理器，而是用单个静态二进制直接收编 pip、pip-tools、pipx、poetry、pyenv、twine、virtualenv 这七类日常工具，同时带来十到一百倍的速度跃迁，且安装本身不需要先有 Python 或 Rust。整场分享我会严格守住一条口径纪律：凡是出现性能倍数，都会标明测量者是 Astral、测试平台是 macOS 以及发布日期，本分享未在本机做任何复测。

---

# 02_toolchain_fissures

在介绍 uv 之前，先回头看我们每天都在面对的工具链现实。传统 Python 开发往往要拼装七件独立工具：pyenv 管解释器版本，virtualenv 建虚拟环境，pip 装依赖包，pip-tools 锁版本，poetry 管项目，pipx 跑命令行工具，twine 负责发布上传。每件工具单独看都能跑，真正消耗团队时间的是它们之间的三条结构裂缝：解释器安装与装包割裂，常常陷入 pip、pip3 和小版本路径失配；requirements.txt 绑定本机系统与 Python 版本，换一台机器或进入 CI 就要重新解析；虚拟环境重建太慢，慢到没人敢删掉重来，结果残留依赖越积越脏。正如 Charlie Marsh 在二零二四年二月十五号 Astral 发布博文中所说，Python 工具链常给人一种低信心体验，搭建项目耗时繁琐且报错令人困惑。也在同一天，Astral 宣布接管 Armin Ronacher 的 Rye，共同把“Cargo for Python”的愿景推向现实。

---

# 03_single_binary

面对这堆接缝，uv 的解法不是再添一件胶水工具，而是直接用单一 Rust 静态二进制收编全局。随着屏幕上方六个传统工具入口依次退场，中央接管的正是官方 Highlights 第一条的定位原话：用一个工具替代 pip、pip-tools、pipx、poetry、pyenv、twine、virtualenv 等一整套链路。撑起这个定位的是右侧四根底层支柱：第一，Rust 原生编译并搭载 pubgrub-rs 版本求解器，独立于 Python 存在，彻底摆脱环境自举死锁；第二，单份人类可读的跨平台通用锁文件 uv.lock，在 macOS、Linux、Windows 上确定性复现；第三，全局模块缓存叠加文件系统级去重，macOS 上采用 Copy-on-Write 的 reflink，Linux 上采用 hardlink，极大节省磁盘与安装耗时；第四，从零用 Rust 完整实现 PEP 440、508、517、405、621、723 与 735 标准，建出来的虚拟环境完全兼容其他工具，不存在任何厂商锁定。右下角附有官方文档直达链接，点击即可核验原文。

---

# 04_project_lifecycle

架构清楚了，日常写项目到底怎么用？其实只需要按顺序记住四条命令。第一步 uv init 初始化项目骨架，从零点十二点零起默认声明 uv_build 构建系统、采用 src 目录布局并生成 .python-version。第二步 uv add 声明依赖，它会自动创建虚拟环境并同步更新锁文件，同时支持 PEP 735 的开发依赖分组以及 Git、本地路径、私有索引和工作区源。第三步 uv lock 生成或通过 --upgrade-package 局部升级跨平台通用锁文件，建议直接提交进 Git。第四步 uv run 与 uv sync 保证每次执行命令前自动校验 pyproject.toml 和 uv.lock 的一致性，无需手动 activate 虚拟环境，配合 uv build 与 uv publish 就能闭环分发。下方的 hello-world 示例直接引自官方项目指南，首次跑项目命令时，uv 就会自动把 pyproject.toml、uv.lock 和 .venv 三元产物配齐，同时还原生支持 Cargo 风格的 Monorepo Workspaces，让多包仓库共享同一份锁文件。

---

# 05_live_demo

把刚才的终端窗口放大，我们来逐行看一遍官方文档首页 Projects 段的完整示例会话，这里一字未改，也没有任何剪辑加速。uv init example 建好工程后，执行 uv add ruff，它先自动创建 .venv，解析两个包用了 170 毫秒，准备构建用了 627 毫秒，而真正写入虚拟环境只用了 1 毫秒。紧接着 uv run ruff check 一次性通过。再往下看最后两条命令的读数变化：uv lock 复算锁文件只用了 0.33 毫秒，uv sync 重新解析 0.70 毫秒、核验已安装包仅需 0.02 毫秒。需要特别说明的是，这些耗时全部逐字引自 docs.astral.sh/uv 首页示例输出，官方并未公布这段演示所用的机型与网络条件，我们今天也没有在本机复测，因此请把它当作感受毫秒级量级的直观窗口。

---

# 06_scripts_and_tools

很多时候我们并不是在做大型工程，只是随手写一个几十行的工具脚本，或者临时跑一个命令行检查器。uv 同样把这两类高频场景纳入了零手工隔离管理。先看左侧的 PEP 723 单文件脚本流水线：对一个引用 requests 的 example.py 执行 uv add --script example.py requests，uv 会自动把内联依赖元数据写进脚本头部；接下来只需敲 uv run example.py，uv 自动读取内联声明、12 毫秒装好 5 个包并直接返回 HTTP 200，整个过程不需要提前建虚拟环境或维护 requirements.txt。再看右侧命令行工具的两种姿势：临时跑一次用 uvx，它是 uv tool run 的别名，就像示例里的 pycowsay，167 毫秒解析、9 毫秒装完跑完即走，完全不污染全局；高频日常工具则用 uv tool install ruff，6 毫秒解析、2 毫秒安装后直达 PATH 且各自依赖独立隔离。更重要的是，脚本、工具、项目和 pip 接口彼此解耦，不必整套迁移。

---

# 07_python_and_pip_migration

继续往下看更底层的一层：Python 解释器本身以及团队现有的 pip 习惯。顶部通栏展示的是 uv python 系列命令，一条 uv python install 3.10 3.11 3.12 在官方示例中 3.42 秒就并发装齐三个 CPython 版本，uv venv 还能按需自动下载缺失的解释器，uv python pin 3.11 则把版本钉进 .python-version，而且在零点十二点九已经跟进到 CPython 3.15.0rc2 及多种 Linux 架构。这里输出里的 macos-aarch64 也在提醒我们不同操作系统的运行差异。再看左下方的迁移对照表：建环境、装包、编译锁文件、同步环境、跑工具到装 Python，每一条熟悉命令都有极相似的 uv 等价形式，几乎零学习门槛。不过有两条工程边界要记清：第一，uv 从不依赖也不调用 pip，偏离常规工作流时可能存在兼容差异，比如不支持老旧的 .egg；第二，uv pip 还提供了 --resolution=lowest、跨目标版本解析和 overrides 覆写等高阶扩展。右侧设有三枚交互触发胶囊，在放映模式下逐个点击旧命令，就能实时揭晓对应的 uv 实测提速方案。

---

# 08_benchmark_arena

现在来到大家最关心的性能实测竞技场。先重申完整口径：本页全部秒级数据均取自 Astral 在二零二四年二月十五号发布博文以及官方 BENCHMARKS.md，由 Astral 使用 hyperfine 在 macOS 平台上实测，非 uv 对照工具使用 Python 3.12.4，测试目标是 Trio 项目的 docs-requirements.in，本分享未在本机复测。看顶部的三组总览倍率：无缓存冷启动快八到十倍，热缓存重装或更新依赖快八十到一百一十五倍，官方文档首页则概括为比 pip 快十到一百倍。把视线落到下方两张实测柱图，数量级鸿沟一目了然：在热缓存依赖解析环节，uv 仅需 0.01 秒，而 poetry 要 0.60 秒、pip-compile 要 1.56 秒、pdm 要 3.37 秒，uv 较 pip-compile 快 156 倍；在热缓存依赖安装环节，uv 仅需 0.06 秒，poetry 0.99 秒、pdm 1.90 秒，而 pip-sync 高达 4.63 秒，uv 较 pip-sync 快 77 倍。

---

# 09_venv_and_caveats

光看热缓存大数字容易产生一切场景都恒定百倍的错觉，所以这一页我们把虚拟环境创建实测与基准测试边界摊开讲透。左侧和中间两张图来自 Astral 官方 venv.sh 在 macOS 上的实测：不带 Seed 包创建空虚拟环境时，uv venv 只要 4.1 毫秒，virtualenv 需要 24.1 毫秒，自带 python -m venv 需要 74.4 毫秒；一旦加上 pip 和 setuptools 这类 Seed 包，python -m venv 拉长到 1540 毫秒即 1.54 秒，virtualenv 141.4 毫秒，而 uv venv 只需 18.2 毫秒，较自带 venv 快约八十倍、较 virtualenv 快约七倍。右侧三条边界同样关键：首先，无缓存新机或 CI 下提速为八到十倍，若遇到需要现场编译的重型源码包 sdist，瓶颈在编译器本身，各工具差距会收窄；其次，不同操作系统与文件系统机制差异巨大，macOS 用 reflink，Linux 用 hardlink，不能照搬同一倍数；最后，进入零点十二系列后工程优化仍在提速，零点十二点六为全平台二进制开启了 PGO，零点十二点八解决了并发重复解压与大锁文件索引遍历，零点十二点九又通过流式 ZIP 复用缓冲加速了冷安装。

---

# 10_capability_landscape

把前面分散介绍过的命令拉回全局俯瞰，官方在 Features 文档中把 uv 单一二进制内的 38 条子命令切成了六个清晰模块。左侧柱图给出了精确的命令分布：pip 兼容接口 10 条最多，项目管理 9 条紧随其后，系统维护 Utility 6 条，Python 版本和 CLI 工具各 5 条，独立脚本 3 条。右侧六宫格把每个模块的核心子命令完整列了出来，包括项目里的 build、publish 与 Workspaces，工具里的 uvx 与 update-shell，以及 Utility 里的缓存清理和 self update。请记住左下角那句官方原话：uv 的界面可以被拆成若干部分，既能独立使用，也能组合起来一起用。这意味着团队推进落地时完全不需要一刀切，可以从最痛的一块先试水。

---

# 11_stability_and_sources

工程落地不仅要看能力清单，更要看清稳定与试验的红线。左侧状态表依据零点十二点零到零点十二点十的 CHANGELOG 梳理了关键特性边界。上半部分四行全部在二零二六年七月二十八号发布的零点十二点零中正式稳定：packaged-init 让 uv init 默认生成 uv_build 打包布局，venv-safe-clear 防止 uv venv --clear 误删非虚拟环境目录，target-workspace-discovery 让 uv run 按脚本所在目录自动发现所属项目，同时还落地了拒绝老旧压缩格式、禁止纯 MD5 哈希校验以及防覆盖解释器等供应链安全加固。下半部分三行则是仍处于 Preview 阶段的前沿能力，包括按内容哈希跨包去重的 content-addressed-cache、按名选索引的 index-by-name 以及物理磁盘回收统计。右侧特别提醒：Preview 能力必须像示例那样显式传入 --preview-features 才生效，没有任何稳定性承诺，切勿写进团队标准 CI；已有项目升级到零点十二时，如果锁定了 uv_build 上界，只需放宽到大于等于零点十一点三二且小于零点十三即可。右下角集中列出了官方文档、CHANGELOG、发布博文和 BENCHMARKS 四个可点击核验入口。

---

# 12_install_and_next_step

最后用一张可直接上手的行动闭环页收尾。uv 全面支持 macOS、Linux 和 Windows 三大平台，核心控制台给出了官方一行独立安装脚本——macOS 与 Linux 用 curl，Windows 用 PowerShell，整个安装过程完全不需要预先存在 Python 或 Rust，也可以按需通过 pip、pipx 或 Homebrew 获取。落地方案极简且零风险：第一步先装好单个二进制，它绝不碰你系统里现有的 Python 环境；第二步挑一个手头现成的仓库，进去执行 uv venv 和 uv pip install -r requirements.txt，生成的依然是符合 PEP 405 标准的虚拟环境，随时可以无痛退回原工具；第三步等团队亲眼验证收益后，再按需逐步迁入 uv init、uv add、uv.lock 与 Workspaces。今天只带走一句话：先换一条命令，再谈换一套流程。底部四个出处链接均可在 PowerPoint 中直接点击查证。
