# 01_cover

欢迎来到今天的开发者产品发布会。今天我们要正式介绍由 Astral 团队打造、完全使用 Rust 编写的 Python 包与项目管理器 uv。如果你曾经为了搭建一个 Python 环境而在 pip、virtualenv、pyenv、poetry 和 pipx 之间来回切换，uv 的目标非常直接：用一个无需预装 Python 或 Rust 的独立静态二进制文件，彻底终结工具链的碎片化，并带来十倍到一百倍的性能跃升。无论是热缓存下零点零一秒完成依赖解析、零点零六秒完成环境同步，还是四点一毫秒创建虚拟环境，现在只需要一行独立安装脚本就能立刻体验。

---

# 02_agenda_landscape

在展开技术细节之前，先看清我们为什么必须重构 Python 工具链。长期以来，Python 打包与环境管理给开发者的是一种低信心体验：项目常常要同时拼接 pip、pip-tools、pipx、poetry、pyenv、twine 与 virtualenv 七套工具，跨版本冲突和漫长的持续集成等待成为常态。Astral 在推出极速代码检查器 Ruff 之后，携手 Armin Ronacher 接手了 Rye 项目，并将 uv 演进为统一的继承者，致力于交付 Python 界的 Cargo。接下来我们将沿五个核心议题推进：工具链归一替代矩阵、官方冷热性能基准、全生命周期开发流、Rust 底层引擎与安全演进，以及零配置平滑迁移路径。

---

# 03_tool_replacement_matrix

先看第一部分：uv 究竟用这一个静态二进制替代了哪些传统工具。左侧这张替代矩阵清晰映射了七大高频痛点：用 uv pip 与 uv add 替代 pip 且彻底脱离系统 Python 依赖；用 uv pip compile 与 sync 替代 pip-tools 实现跨平台百倍提速；用 uv venv 在四点一毫秒内替代 virtualenv；用 uv init、lock 与 sync 替代 poetry 与 rye 并原生提供工作区；用 uvx 和 uv tool install 取代 pipx 毫秒级隔离运行命令行工具；用 uv python install 在三点四二秒内并行装好三个 Python 版本替代 pyenv；最后用内置 uv_build 与安全发布流程替代 twine 与 build。更重要的是，uv 既可以全栈接管，也允许团队按模块单独切入，彻底告别 pip 与 pip3 的版本混乱。

---

# 04_benchmark_resolution

口说无凭，来看 Astral 官方基于真实项目 Trio 的依赖清单、在 macOS 与 Python 三点一二点四环境下使用 hyperfine 复现的解析基准数据。数值越短代表速度越快。左侧是热缓存场景，也就是本地重建锁文件：uv 仅耗时零点零一秒，相比 Poetry 的零点五七秒、pip-compile 的一点二二秒以及 PDM 的二点零一秒，领先超过一百倍。右侧是冷缓存场景，对应全新持续集成构建机零缓存启动：uv 仅需零点三六秒，依然比 PDM、Poetry 和 pip-compile 快九到十一倍。这种跨越数量级的表现，源于底层基于 Rust 的 PubGrub 求解引擎零全局解释器锁剪枝、并发直读 PyPI Simple API 元数据，同时原生支持跨平台通用锁文件与最低版本兼容测试策略。需要注意，如果依赖树包含耗时的源码编译包，整体瓶颈仍会受编译本身影响。

---

# 05_benchmark_installation

解析之后紧接着就是环境安装。同样基于 Trio 的官方基准，先看左上方的热缓存安装：当你在本机删掉并重建虚拟环境时，uv sync 仅耗时零点零六秒，比 pip-sync 的三点七九秒快六十三倍，也比 Poetry 快十五倍、比 PDM 快三十倍。再看左下方的冷缓存安装：哪怕在没有任何缓存的全新持续集成机器上，uv 也只需要一点一一秒，对比 pip-sync 的七点一七秒快了六点五倍。背后的关键机制有三点：首先是跨项目共享的全局去重缓存，大幅节省磁盘空间；其次是根据操作系统自动启用零复制挂载，在 macOS 上走写时复制 Reflink，在 Linux 上走硬链接 Hardlink；最后是并发流式 ZIP 单任务解压并复用缓冲区，同时阻止多进程重复拉取和提取。

---

# 06_section_unified_workflow

速度只是入场券，真正的生产力跃迁来自统一而连贯的开发体验。接下来我们进入第三章，完整走一遍 uv 如何以同一个底层引擎，覆盖从单个脚本到大型仓库的全生命周期。右侧六个并行命令域构成了完整的工具版图：现代项目工程、遵循 PEP 723 的单文件脚本、免装即用的命令行工具链、多版本 Python 解释器管理、零门槛 pip 兼容层，以及面向复杂工程的 Cargo 风格多包工作区。

---

# 07_project_lifecycle

在现代项目工程中，uv 把日常工作收敛成四个紧密咬合的步骤：init、add、lock 与 sync。右侧终端展示的是官方实测流程：uv init example 初始化项目，从零点一二版本起默认采用规范的 src 目录与 Astral 自研的 uv_build 构建后端；执行 uv add ruff 时，uv 自动建好隔离虚拟环境并在一毫秒内完成安装；随后 uv lock 在零点三三毫秒内生成人类可读且跨平台的 uv.lock 锁文件，适合直接提交进 Git 仓库；此后每次执行 uv run，uv 都会自动校验锁文件与环境一致性，无需手工激活虚拟环境，如需局部升级只需加上 upgrade-package 参数即可精准更新单包。

---

# 08_venv_python_scripts

除了完整项目，日常开发还有三个高频轻量场景同样被 uv 彻底重塑。先看左侧的虚拟环境创建实测：在不装基础种子包的情况下，uv venv 仅需四点一毫秒，而 virtualenv 需要二十四点一毫秒，标准库 venv 需要七十四点四毫秒；在包含 pip 等种子包的常见场景下，uv 耗时十八点二毫秒，比标准库 venv 的一点五四秒快了大约八十倍，比 virtualenv 快约七倍。再看右侧终端演示的解释器与脚本能力：一行 uv python install 能在三点四二秒内同时装好三个 Python 版本并通过 pin 锁定；给单文件脚本用 uv add 加上 script 参数即可按 PEP 723 标准写入内联依赖，十二毫秒内隔离跑通；而 uvx 则像极速版 pipx，让 pycowsay 或 ruff 等工具即调即用。

---

# 09_workspaces_dependencies

面对企业级大型代码库和人工智能工程中的复杂依赖，uv 借鉴 Cargo 引入了原生工作区与多源依赖路由。左侧配置文件展示了真实写法：我们用 PEP 735 的 dependency-groups 清晰隔离本地测试与检查工具，并支持分组嵌套复用；在 tool.uv.sources 中，既可以通过 workspace 等于 true 以可编辑模式引用同仓成员包，共享唯一一份锁文件，也能按系统环境标记将 PyTorch 在 macOS 自动路由到 CPU 索引、在 Linux 自动切换到 GPU 索引，同时无缝支持 Git 标签、LFS 与本地路径。发布公开包时，执行带 no-sources 参数的构建命令即可隔离开发期本地源，遇到上游错误版本上限还可用 overrides 文件安全覆写。

---

# 10_rust_engine_security

支撑上述一切的，是自底向上用 Rust 打造的工程内核以及零点一二系列在供应链安全上的全面加固。左侧三层架构展示了技术底座：顶层是零全局解释器锁的 PubGrub 解析层，中层是支持内容寻址去重与流式解压的全局缓存层，底层基于 Rust 一点九八构建并在 Linux、macOS 和 Windows 全平台启用了基于剖析的编译优化 PGO，且在类 Unix 系统自动拉高文件句柄上限。更重要的是，uv 原生完整实现 PEP 405 到 735 系列开放标准，绝不制造私有锁定。右侧列出了零点一二版本的核心安全演进：强哈希校验拒绝仅 MD5 摘要并禁用非标压缩归档，拦截可能覆盖解释器的恶意包并在发布后自动撤销 PyPI 短期令牌，默认优先后量子 TLS 与严格企业证书接管，并率先支持 CPython 三点一五候选版与多架构交叉解析。

---

# 11_migration_cheatsheet

也许你的团队已经维护了上百个存量仓库，担心切换成本过高。uv 的设计哲学正是渐进式零配置迁移。上方速查表对照了五个最常见场景：在第一阶段，你完全不需要改写现有的 requirements 文件或目录结构，只要把原有命令换成 uv venv、uv pip install、uv pip compile 或 uv pip sync，就能在零改动下立刻拿到十到一百倍的加速，注意 uv pip 底层完全是 Rust 独立实现、绝不调用 pip，仅放弃了诸如 egg 等极少数历史遗留格式。等你准备好升级现代工程流时，再用 uv add 配合 -r 参数一键导入现有依赖清单。点击下方金色按钮，还可以随时展开持续集成与生产环境最常用的四条速查命令。

---

# 12_closing_launch_cta

最后，把这一切浓缩成今天就能落地的三步行动。现在就可以在终端运行屏幕上的独立安装脚本，无论是 macOS、Linux、Windows，还是容器与持续集成流水线，都不需要任何前置环境。第一步，今天先在手头的存量仓库用 uv pip sync 替换原有安装步骤，直接感受数十倍提速；第二步，下个新项目直接用 uv init 和 uv add 建立标准的 pyproject 与跨平台锁文件；第三步，把持续集成流水线切换到带 locked 参数的严格同步并开启哈希校验。欢迎访问 docs.astral.sh/uv 与 GitHub 仓库，用这一个静态 Rust 二进制，开启属于团队的高信心 Python 工程时代。
