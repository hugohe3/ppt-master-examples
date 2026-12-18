<!-- ppt-master-schema: design-spec/v1 -->
# ds5_04_llm_training_ppt169_20261217 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ds5_04_llm_training_ppt169_20261217 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 12 |
| Primary Language | zh-CN |
| Target Audience | 大模型算法工程师、AI Infra 架构师与研发技术负责人；熟悉预训练、SFT 与 RL 基础概念，关注训练系统架构、推理成本结构与可落地的工程决策 |
| Communication Intent | 先讲清训练期 Scaling 与推理期 Scaling 双轮驱动的范式转移，再依次拆解五阶段训练流水线、四层基础设施、三种对齐路线、Test-Time Scaling 实测、动态预算、推理成本与部署分层，最后以 RLVR 三方协同闭环和四条工程忠告收束为团队实践手册（explain → teach → align） |
| Desired Audience Outcome | 能复述“5 阶段训练流水线 / 4 层基础设施 / 3 条对齐路线 / 512→4,096 Token 陡峭区间 / Decode 占 46%”等核心结论，能为团队选型 SFT、DPO 与 GRPO/RLVR，并认同四条落地原则：验证器优先、算力池解耦、动态思考预算、RL 轨迹反哺蒸馏 |
| Core Message / Ask / Action | 2025–2026 年大模型能力跃升由 RLVR 与测试时推理扩展双轮驱动；真正可复制的工程解法是：用高覆盖验证器与解耦的采样—训练—沙箱闭环，把更多可验证的思考 Token 高效转化为可用推理能力 |
| Delivery Context | 内部 AI 技术架构分享会（主讲约 25 分钟，结论先行），会后作为团队工程实践手册与架构评审参考留存复用（hybrid，主讲与手册并重） |
| Artifact Afterlife | 团队工程实践手册、架构评审参考底稿与新同学 onboarding 阅读材料 |
| Reading Mode | balanced |
| Content Strategy | balanced（委派默认）：忠实保留原稿九部分全部事实、数字、限定条件与四条忠告；按“范式 → 训练 → 架构 → 对齐 → 推理扩展 → 成本与部署 → RLVR 闭环 → 忠告与行动”重排为 12 页；P07 的动态思考预算分层与各页的增量、倍数、合计均由原稿数据直接算术推导并显式标注“工程推演 / 派生读数”，不引入外部事实 |
| Design Style | 「硅基现场手册 · Silicon Field Manual」：自定义视觉风格，以 blueprint 的工程制图线稿与标注语法、swiss-minimal 的锐利栅格与大留白、data-journalism 的图表主脊与边注为基底；暖灰工程纸 + 墨石墨 + 信号橙 + 示波器青，Consolas 技术标签与巨读数搭配微软雅黑；深色墨蓝黑整幅页承担封面、四层架构、RLVR 闭环与封底四次强节拍。委派决策：三套候选方向中比较 A 硅基现场手册（制图线稿 + 瑞士栅格 + 数据新闻）、B 暗夜算力仪表（深色高亮 + 霓虹仪表）、C 实验室白皮书（白色学术排版 + 衬线标题），选定 A，因其在硬核工程感、手册可读性与 12 页节律之间最契合 |
| AI Image Acquisition Path | 不适用（image_usage: none，全部信息图、图表、表格与装饰均为原生可编辑对象） |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — 用户明确要求“默认配齐完整演讲稿”；逐页完整口播稿，含过渡与解读 |
| Custom Animations | enabled — 用户明确要求“克制的页面过渡与原生元素动画” |
| Narration Audio | disabled — 用户未要求音频旁白 |
| Created Date | 2026-12-17 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 左右 64，上 52，下 44 |
| Content Area | x 64–1216，y 52–672（1152 × 620；页脚基线 y≈692） |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional, pyramid
- **Mode Behavior**: 以 pyramid 立论——每页标题先给判断，用证据、结构图与数据展开；以 instructional 拆解——按“范式 → 五阶段流水线 → 四层架构 → 路线对比 → 推理扩展 → 预算分层 → 成本结构 → 部署分层 → RLVR 闭环 → 工程忠告”逐层建立理解，结尾收束为可执行行动清单；讲稿使用“先结论、再解释、再过渡”的讲解节奏
- **Visual style**: custom
- **Visual Style References**: blueprint, swiss-minimal, data-journalism
- **Visual Style Behavior**: 以 blueprint 的工程制图语言为骨——细分规线、组件编号、尺寸括号、引出标注与低对比点阵/坐标网格构成页面骨架，图形只做线框与精确色块，不做重阴影或玻璃质感；以 swiss-minimal 的锐利矩形、非对称栅格、超大留白与大尺度几何字区建立高级排版；以 data-journalism 的图表主脊、侧栏读法、图号图注与来源行处理数据页；Consolas 等宽标签承担坐标、编号、单位与巨读数，微软雅黑承担中文标题与正文。暖灰纸底页与墨黑整幅页交替形成强节拍，信号橙只标记 RLVR、关键读数与行动，示波器青标记验证、通过项与次级数据系列，钢蓝与砂金只在图表中作辅助系列色。
- **Theme**: 「硅基现场手册 · Silicon Field Manual」— 一本在技术分享现场讲解、会后留在工位上的大模型训练与推理工程手册，像工程蓝图与现场操作卡的合订本
- **Tone**: 硬核、克制、精确、结论先行；用结构图与数据说话，不喊口号

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F2F1EB | 暖灰工程纸底，浅色正文页整幅背景 |
| Secondary background | #E6E4DB | 面板、表头带底、次级区块、代码式底框 |
| Primary | #111A1F | 墨石墨：标题、结构线、深色强调与深色页主底色 |
| Accent | #E4572E | 信号橙：RLVR、关键读数、结论与行动指向 |
| Secondary accent | #0F766E | 示波器青：验证通过、沙箱、次级数据系列与结构辅助 |
| Body text | #1D2A2F | 正文 |
| Secondary text | #5C696C | 注释、旁注、坐标标签、脚注 |
| Divider | #C9C6BA | 细规线、边框、发丝线 |
| Dark background | #0A1216 | 深色整幅页背景（封面、四层架构、RLVR 闭环、封底） |
| Dark panel | #122028 | 深色页内的面板与下沉块 |
| On-dark text | #F4F1E8 | 深色页正文与标题 |
| On-dark secondary | #95A6AA | 深色页注释与眉题 |
| On-dark hairline | #24343B | 深色页细规线 |
| Amber highlight | #FFB454 | 仅用于深色页上的预算读数与关键强调 |
| Orange tint | #F7D8CD | 信号橙浅底标注与高亮列底色 |
| Teal tint | #D5E5E0 | 验证通过、正向杠杆与浅底对照块 |
| Steel blue | #4C7C99 | 图表辅助系列与冷色结构辅助 |
| Sand | #C9A25E | 图表第三辅助系列 |
| Grid line | #D8D5CA | 纸面网格与低对比辅助线 |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | 现代无衬线粗体，结论式大标题 | Microsoft YaHei | Microsoft YaHei | — |
| Body | 屏幕可读的无衬线正文与表格 | Microsoft YaHei | Microsoft YaHei | — |
| Display | Arial 粗体大写英文标题与超大技术标签，承担工程铭牌感 | Arial | Arial | Microsoft YaHei |
| Data | Consolas 等宽技术标签、坐标、编号、单位与巨读数 | Consolas | Consolas | Microsoft YaHei |

- **Title stack**: Microsoft YaHei
- **Body stack**: Microsoft YaHei
- **Display stack**: Arial, Microsoft YaHei
- **Data stack**: Consolas, Microsoft YaHei

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 22 |
| Title | 40 |
| Subtitle | 28 |
| Lead | 24 |
| Annotation | 16 |
| Data | 16 |
| Chart label | 14 |
| Diagram title | 20 |
| Diagram body | 15 |
| Eyebrow | 13 |
| Footnote | 12 |
| Cover title | 76 |
| Statement | 56 |
| Stat figure | 88 |
| Cover stat | 44 |
| Callout | 36 |
| Section code | 30 |
| Metric mid | 28 |
| Table cell | 15 |
| Table header | 15 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: 顶部眉题（章节号 §NN + 栏目 + 英文对照）→ 结论式大标题 → 一句导语/口径 → 结构化信息图、原生图表或原生表格 → 底部读法/来源行；数字与判断先于细节
- **Composition tendency**: 非对称技术手册栅格：细规线定义页眉、主栏与侧栏；结构图页以一条主脊或堆叠层带统领，数据页以图表或表格为页面脊柱，侧栏承载编号读法与派生计算；深色整幅页用蓝图式线稿与单点强调色
- **Cross-page continuity**: 固定刊头系统（`§NN · 栏目` + 英文 code + `NN / 12` 页码）、四角定位十字、双规线图注（`FIG. NN` / `TBL. NN`）、Consolas 巨读数与单位标签；封面五阶段轨道在 P03 展开为全宽流水线；信号橙始终代表 RLVR / 关键增量 / 行动，示波器青代表验证 / 通过 / 次级系列
- **Spacing posture**: 随页情节律变化：P02 与 P06 保留大留白与单焦点；流水线、架构、矩阵与闭环页信息密度高但按栅格严格对齐
- **Spacing anchors**: page margin 64 px；block gap 24 px；column gutter 28 px；corner radius 2 px；body leading 32 px

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline（stroke-width 2）
- **Brand-logo library**: 无

| Icon Path | Suitable Scenarios |
| --- | --- |
| tabler-outline/stack-2 | 五阶段流水线与层级总览 |
| tabler-outline/stack-3 | 四层架构与堆叠层带 |
| tabler-outline/brain | 预训练世界知识与推理能力 |
| tabler-outline/route | 范式转移与工程路线 |
| tabler-outline/route-2 | 训练流水线与预算路由 |
| tabler-outline/arrows-exchange | 训练—采样—沙箱数据流 |
| tabler-outline/refresh | 权重热同步与异步闭环 |
| tabler-outline/shield-check | 可验证奖励与验证器质量 |
| tabler-outline/test-pipe | 单测、沙箱与校验器 |
| tabler-outline/code | 代码修复与代码沙箱 |
| tabler-outline/math | 数学判题器 |
| tabler-outline/terminal-2 | 工具执行与沙箱运行时 |
| tabler-outline/bolt | 算力、吞吐与加速 |
| tabler-outline/gauge | 延迟、吞吐与成本仪表 |
| tabler-outline/chart-line | Test-Time Scaling 曲线 |
| tabler-outline/chart-bar | 推理成本结构 |
| tabler-outline/clock | 单请求延迟与思考时长 |
| tabler-outline/currency-yen | 推理成本与单位经济性 |
| tabler-outline/server-2 | Rollout 推理集群 |
| tabler-outline/server-cog | 策略训练集群 |
| tabler-outline/cpu | 算力与 GPU 节点 |
| tabler-outline/cpu-2 | 并行计算与专家切分 |
| tabler-outline/network | NCCL / RDMA 通信 |
| tabler-outline/topology-star-3 | 四层拓扑与集群编排 |
| tabler-outline/database | 全闪并行文件系统与 Checkpoints |
| tabler-outline/cloud | 弹性容器与沙箱池 |
| tabler-outline/target-arrow | 基准评测与目标对齐 |
| tabler-outline/adjustments | 对齐路线与奖励配置 |
| tabler-outline/scale | SFT / DPO / GRPO 路线权衡 |
| tabler-outline/flask | 自动化评测台与实验 |
| tabler-outline/activity | 实验版本追踪与监控 |
| tabler-outline/progress-check | 验收清单与评测通过 |
| tabler-outline/thinking-high | 复杂推理拉满思考预算 |
| tabler-outline/thinking-low | 简单问答零思考直出 |
| tabler-outline/git-branch | 蒸馏分支与轨迹回流 |
| tabler-outline/bug | 防作弊单测与代码修复 |
| tabler-outline/puzzle | 多轮工具编排与 Agent |
| tabler-outline/robot | Agent 编排与工具调用 |
| tabler-outline/checklist | 封底行动清单与落地检查 |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P05 | table | table/comparison_matrix | SFT / DPO / GRPO·RLVR 三条对齐路线 × 五个技术维度的原生对比矩阵 |
| P06 | chart | chart/line_chart | 512–16,384 思考 Token × AIME 与 SWE-bench 准确率双折线（原生 Excel 折线图） |
| P08 | chart | chart/horizontal_bar_chart | Prefill / Decode / KV Cache / 沙箱工具四项阶段成本占比横向条形（原生 Excel 条形图） |
| P09 | table | table/record_table | 2026 四档开源推理模型部署基准分层原生表格 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## IX. Content Outline

### Part 1: 立论 — 范式转移与全链路总览

#### Slide 01 - 封面：从 Pre-Training 到 RLVR

- **Audience move**: 带着“大模型下一步靠什么继续变强”的疑问进入 → 一眼锁定“Pre-Training → RLVR”主线、五阶段流水线与三枚工程锚点数字
- **Relationships**: order（Stage 01 预训练 → 02 退火 → 03 SFT → 04 RLVR → 05 蒸馏）；contrast（Train-Time Scaling vs Test-Time Scaling 双轮）；membership（三枚锚点数字分别对应数据规模、思考预算与采样规模）
- **Composition**: 墨黑整幅工程手册封面：左上刊头与巨大主标题，左下副标题与受众行；右侧约 42% 为纵向“双轮信号图”或大号 5 阶段轨道蓝图，Stage 04 RLVR 用信号橙高亮；底部通栏五阶段轨道与三枚锚点读数
- **Cover impact**: 以 76px 主标题 + 五阶段轨道蓝图 + 信号橙 RLVR 节点构成硬核开场，三枚锚点 `15–30T 预训练 Token`、`512→4,096 思考 Token 陡峭区`、`8–16 条并行 RL 轨迹` 直接抛出全篇工程尺度
- **Title**: 从 Pre-Training 到 RLVR
- **Core message**: 大模型后训练与推理扩展已进入双轮驱动时代：预训练筑牢底座，RLVR 与测试时推理扩展释放复杂推理上限。
- **Content**:
  - 眉题：AI SYSTEMS FIELD MANUAL · VOL. 04 / 2026
  - 主标题：从 Pre-Training 到 RLVR
  - 副标题：大模型后训练与推理扩展工程实践
  - 受众行：大模型算法工程师 · AI Infra 架构师 · 研发技术负责人
  - 五阶段轨道：01 Pre-Training · 02 Mid-Training / Annealing · 03 Cold-Start SFT · 04 RLVR / GRPO · 05 Distillation & Alignment
  - 锚点一：15–30T 高质量清洗语料；锚点二：512→4,096 Token 陡峭区（AIME +44pp / SWE-bench +34pp）；锚点三：8–16 条并行思考与代码轨迹
  - 落款：内部技术分享 · 工程实践手册 · 2026

#### Slide 02 - 范式转移：第二台 Scaling 引擎

- **Audience move**: 以为能力跃升只靠预训练堆参数 → 理解 2025–2026 的突破来自 RLVR 与 Test-Time Compute 双轮驱动
- **Relationships**: contrast（Train-Time Scaling：参数与万亿 Token vs Test-Time Scaling：RLVR 与测试时推理扩展）；link（可自动校验环境 → 自我探索、反思纠错 → 更小基础参数释放接近旗舰上限）；membership（双轮 = 后训练可验证强化学习 + 测试时推理扩展）
- **Composition**: 呼吸页：左侧大标题与两段式论点；右侧两枚对置的圆形“引擎刻度盘”线稿（TRAIN-TIME / TEST-TIME），中间桥接“可验证环境：数学证明 · 代码修复 · 工具执行”，底部一条结论等式带
- **Title**: 第二台 Scaling 引擎：让模型在可验证环境里“想得更久”
- **Core message**: 2024 年以前靠预训练堆叠参数与万亿 Token；2025–2026 年的核心突破来自后训练可验证强化学习（RLVR）与测试时推理扩展（Test-Time Compute），用更小基础参数释放接近旗舰级的复杂推理上限。
- **Content**:
  - 2024 以前：预训练阶段堆叠参数与万亿 Token
  - 2025–2026：后训练可验证强化学习（RLVR）+ 测试时推理扩展（Test-Time Compute）
  - 机制：在数学证明、代码修复与工具执行等可自动校验环境中自我探索、反思纠错
  - 结果：更小的基础参数释放出接近旗舰级的复杂推理上限
  - 视觉等式：小基础参数 × 可验证环境 × 更多思考 Token = 接近旗舰的复杂推理上限

### Part 2: 训练与架构 — 五阶段流水线与四层基础设施

#### Slide 03 - 五阶段全链路训练流水线

- **Audience move**: 把“预训练、SFT、RL”当作孤立步骤 → 看清从 15–30T 语料到线上 FP8 快模型的五阶段连续流水线与每阶段产物
- **Relationships**: order（Stage 01 → 05 单向递进）；membership（每阶段由关键数据/机制与能力产出构成）；contrast（Stage 01–02 建世界知识底座 vs Stage 03–05 打磨推理与上线形态）
- **Composition**: 全宽五阶段流水线：一条带箭头的阶段主脊横贯页面，五个等高阶段舱依次上升/递进，Stage 04 RLVR 用信号橙填色强调；每舱含阶段编号、英文代号、中文标题、关键数据徽标与两行说明；底部一条“数据形态 → 训练目标 → 交付形态”读数带
- **Title**: 五阶段全链路：把“世界知识”炼成“可验证的复杂推理”
- **Core message**: 现代大模型训练是一条五阶段流水线：15–30T 预训练语料建立世界知识与语言底座，中期退火扩至 128K–256K 长上下文，数万条 Long-CoT 冷启动教会格式与反思，RLVR/GRPO 用沙箱确定性奖励激发回溯与策略涌现，最后蒸馏、安全对齐与 FP8 量化走向低延迟服务。
- **Content**:
  - Stage 01 大规模预训练 Pre-Training：15–30T 高质量清洗语料，建立世界知识与通用语言表征底座
  - Stage 02 中期退火与长文扩展 Mid-Training / Annealing：混入高密度代码、数学与 128K–256K 长上下文数据，学习率余弦退火收口
  - Stage 03 监督微调冷启动 Cold-Start SFT：数万条精选高质量长思维链（Long-CoT）示范轨迹，教会规范输出格式与初步反思模式
  - Stage 04 可验证强化学习 RLVR / GRPO：接入代码沙箱与数学校验器，按结果正确性给稀疏确定奖励，激发自发回溯、验算与策略涌现
  - Stage 05 蒸馏与对齐量化 Distillation & Alignment：将大模型推理轨迹蒸馏至轻量快模型，叠加安全拒绝与 FP8 量化，推向线上低延迟服务
  - 读数带：预训练 15–30T 语料 → 退火 128K–256K 上下文 → 冷启动 数万条 Long-CoT → RLVR 沙箱 0/1 奖励 → 上线 轻量快模型 + FP8
  - **Motion suggestion**: 封面 P01 的五阶段迷你轨道在 P03 展开为全宽主流水线（Morph partner: P01）

#### Slide 04 - 四层大模型后训练与推理基础设施架构（深色蓝图页）

- **Audience move**: 只看到“万卡集群”这一层 → 建立从评测编排到算力存储的四层完整栈认知，理解 Rollout 引擎位于算法层、权重热同步位于通信层
- **Relationships**: parent（L4 评测与任务编排层 → L3 算法与 Rollout 引擎层 → L2 并行计算与通信层 → L1 底层算力与存储底座）；link（推理采样集群 ↔ 策略梯度训练器 ↔ 多轮工具沙箱执行器；权重经 NCCL/RDMA 毫秒级热同步）；membership（每层四个核心组件）
- **Composition**: 墨黑蓝图整幅页：四层水平层带自下而上堆叠，底层最厚、向上渐窄，形成基础承重感；每层左侧大号 `L1–L4` 编码与层名，右侧四个线框组件；右缘一条纵向“控制面 / 数据面”标注与毫秒级热同步旁注；L3 用信号橙描边强调为 RLVR 核心
- **Title**: 四层基础设施：从万卡集群到奖励函数插件的完整栈
- **Core message**: 后训练与推理基础设施分为四层——评测与任务编排层负责任务、奖励插件与实验追踪；算法与 Rollout 引擎层负责异步采样、策略梯度与工具沙箱；并行计算与通信层提供 TP/PP/EP、NCCL/RDMA 毫秒级热同步与长序列并行；底层算力与存储底座承接万卡集群、并行文件系统、弹性容器池与 Checkpoint 容灾自愈。
- **Content**:
  - L4 评测与任务编排层：自动化基准评测台（AIME / SWE-bench）、任务队列调度、奖励函数插件中心、实验版本追踪
  - L3 算法与 Rollout 引擎层：分布式 RL 采样集群（vLLM / SGLang 异步生成）、策略梯度训练器（GRPO / PPO）、多轮工具沙箱执行器
  - L2 并行计算与通信层：张量 / 流水线 / 专家并行（TP / PP / EP）、训练推理权重毫秒级热同步（NCCL / RDMA）、长序列上下文并行
  - L1 底层算力与存储底座：万卡 InfiniBand / RoCE 集群、全闪并行文件系统、弹性容器沙箱池、Checkpoints 异步落盘与故障自愈

### Part 3: 对齐与推理扩展 — 路线、曲线、预算与成本

#### Slide 05 - 三种主流后训练对齐路线对比矩阵

- **Audience move**: 把 SFT、DPO、GRPO/RLVR 当作互相替代的选项 → 看清三者在信号来源、算力开销、推理上限、奖励黑客风险与工程定位上的分工
- **Relationships**: contrast（三条路线 × 五个技术维度）；order（核心信号来源 → 显存与算力开销 → 复杂推理突破上限 → 奖励黑客风险 → 工程最佳定位）
- **Composition**: 原生对比矩阵居中占据主栏；左侧或下方留一条“路线分工结论带”：SFT 冷启动 → DPO 偏好对齐 → GRPO / RLVR 核心提分；表头用墨石墨带，GRPO / RLVR 列用信号橙高亮，表格以发丝线分栏不加重边框
- **Title**: 选择对齐路线：SFT 管冷启动，DPO 管偏好，GRPO/RLVR 管推理上限
- **Core message**: 三条路线不是替代关系：SFT 开销最低、适合冷启动与格式规范；DPO 擅长语气风格与安全偏好，但难学长程搜索；GRPO / RLVR 依赖在线 Rollout，开销最高，却能在代码、数学与 Agent 工具编排上突破复杂推理上限，且因硬校验器而奖励黑客风险最低。
- **Content**:
  - 核心信号来源：SFT 人工 / 强模型标准示范答案；DPO 成对偏好数据（Chosen vs Rejected）；GRPO / RLVR 沙箱单测 / 数学判题器确定性奖励
  - 显存与算力开销：SFT 最低（无需采样与 Critic）；DPO 中低（需参考模型前向）；GRPO / RLVR 较高（需高频在线 Rollout 采样）
  - 复杂推理突破上限：SFT 易过拟合示范格式、泛化受限；DPO 擅长语气风格对齐、难学长程搜索；GRPO / RLVR 最高，能涌现自主回溯与新解法
  - 奖励黑客风险：SFT 无；DPO 中（离线分布漂移）；GRPO / RLVR 低（基于硬校验器而非弱奖励模型）
  - 工程最佳定位：SFT 冷启动与格式规范；DPO 通用对话品味与安全偏好；GRPO / RLVR 代码、数学、Agent 工具编排核心提分
  - 结论带：SFT（冷启动）→ DPO（品味与安全）→ GRPO / RLVR（推理上限），按阶段组合而非三选一
  - **Visualization**: alignment-matrix（原生对比矩阵 table/comparison_matrix）
  - **Native-ready**: alignment-matrix=yes

#### Slide 06 - Test-Time Scaling 实测曲线（呼吸页）

- **Audience move**: 认为“思考 Token 越多越好” → 看到 512→4,096 的陡峭收益与 8K 后的边际递减、延迟飙升
- **Relationships**: order（平均思考 Token 512 → 16,384 的单调序列）；contrast（512→4,096 陡峭区：AIME +44pp、SWE-bench +34pp、延迟 1.8→12.2s vs 4,096→16,384 递减区：AIME +10pp、SWE-bench +8pp、延迟 12.2→44.0s）；link（每翻倍 Token 延迟约 ×1.9 → 需要动态思考预算）
- **Composition**: 呼吸页：顶部结论标题，左侧约 68% 为原生双折线图（AIME 与 SWE-bench，6 个 Token 档位，逐点标值），右侧窄栏为“延迟阶梯”读数（1.8s → 44.0s 微条）与两段区间读法；底部一条信号橙结论带给出 Adaptive Reasoning 工程结论
- **Title**: 512 → 4,096 Token 是陡峭区间：数学 +44pp、代码 +34pp
- **Core message**: 在 512–4,096 Token 区间，思考预算带来极其陡峭的准确率收益（AIME 36%→80%，SWE-bench 28%→62%）；超过 8K 后边际收益递减而延迟飙升（8K 为 23.5s、16K 为 44.0s），线上必须用动态思考预算按题目难度分配算力。
- **Content**:
  - 实测表：512 → AIME 36% / SWE 28% / 延迟 1.8s；1,024 → 52% / 41% / 3.4s；2,048 → 68% / 53% / 6.5s；4,096 → 80% / 62% / 12.2s；8,192 → 87% / 67% / 23.5s；16,384 → 90% / 70% / 44.0s
  - 陡峭区读数：512→4,096，AIME +44pp、SWE-bench +34pp；延迟 1.8→12.2s（6.8×）
  - 递减区读数：4,096→16,384，AIME +10pp、SWE-bench +8pp；延迟 12.2→44.0s（3.6×）；8K 后单请求延迟已达 23.5s / 44.0s
  - 工程结论：线上必须靠动态思考预算（Adaptive Reasoning）按题目难度分配算力
  - **Visualization**: tt-scaling-curve（原生双系列折线图 chart/line_chart，逐点标值；右侧延迟阶梯为原生形状微图）
  - **Native-ready**: tt-scaling-curve=yes; latency-stair=no

#### Slide 07 - 动态思考预算：按题难分配算力（工程推演页）

- **Audience move**: 认同“要动态预算”但不知如何分层 → 获得一张可直接用于线上路由的四档思考预算决策表
- **Relationships**: order（L0 零思考直出 → L1 快思考 → L2 深思考 → L3 极限思考）；link（难度路由器 → 预算档位 → 准确率 / 延迟 / 边际收益）；contrast（4K 前每 Token 收益陡峭 vs 4K 后延迟涨 3.6× 仅换 +10pp / +8pp）
- **Composition**: 顶部一条横向“预算路由器”流程（问题 → 难度判定 → 预算档位 → 输出/回流）；下方四档预算垂直阶梯列，每列含档位码、Token 区间、AIME / SWE 实测区间、延迟微条与适用题型；右侧或底部一条信号橙“预算闸门规则”结论；页脚明确标注“工程推演：数值区间均取自 P06 实测表，分档与题型映射为工程建议”
- **Title**: 把思考预算做成路由器：简单题零思考，难题才拉满 Token
- **Core message**: 基于实测曲线，把线上请求路由到四档预算：L0 简单事实问答零思考直出；L1 512–1,024 Token（AIME 36–52% / 28–41%，1.8–3.4s）处理常规请求；L2 2,048–4,096 Token（AIME 68–80%，SWE 53–62%，6.5–12.2s）覆盖高难数学与代码修复；L3 8,192–16,384 Token（AIME 87–90%，SWE 67–70%，23.5–44.0s）只留给最难的证明与 Agent 任务。
- **Content**:
  - Data class: scenario（派生读数）— 四档的 Token / 准确率 / 延迟均来自 P06 原稿实测表区间；分档命名与题型建议为工程推演
  - L0 零思考直出：0 思考 Token；简单问答零思考直出（源自工程忠告 3）；定位：意图路由、事实直达
  - L1 快思考 512–1,024 Token：AIME 36–52%，SWE 28–41%，延迟 1.8–3.4s；定位：常规问答、轻量代码补全
  - L2 深思考 2,048–4,096 Token：AIME 68–80%，SWE 53–62%，延迟 6.5–12.2s；定位：高难数学、代码修复与多步推理（最陡峭收益区）
  - L3 极限思考 8,192–16,384 Token：AIME 87–90%，SWE 67–70%，延迟 23.5–44.0s；定位：最难证明、复杂 Agent 任务；相对 4,096 延迟 3.6×，仅 +10pp / +8pp
  - 闸门规则：4,096 Token 之前，每多思考一点都值得；超过 4,096 先问“这题是否值得多等 30 秒”；8K 后只对可验证的难题开启
  - **Visualization**: budget-router-stair（原生形状微图：四档预算阶梯与延迟刻度，不单独计入 catalog）
  - **Native-ready**: budget-router-stair=no

#### Slide 08 - 线上高并发推理服务的成本结构

- **Audience move**: 以为推理成本主要在模型权重 → 看清 Decode 46% 最大、KV Cache 18% 是架构战场，并知道每一项的降本杠杆
- **Relationships**: membership（100% = Prefill 28% + Decode 46% + KV Cache 18% + 沙箱工具 8%）；contrast（Decode 46% 最大降本区 vs 沙箱工具 8%）；link（Prefill → Prefix Caching；Decode → FP8 量化 + 投机采样；KV Cache → MLA / GQA；沙箱工具 → 调度与网络开销）
- **Composition**: 左侧约 56% 为原生横向条形图（四项成本降序、直接标百分比，Decode 用信号橙强调）；右侧约 44% 为与四项一一对应的“降本杠杆”操作卡列，突出 Prefix Caching 可压降 60%+ 与 Decode 最大降本区；顶部 Georgia/Consolas 巨读数 46% 与“受限于显存带宽”标注
- **Title**: 推理账单的四块成本：Decode 占 46%，是最大降本区
- **Core message**: 线上高并发推理服务成本由四部分构成：Prefill 提示词首字计算占 28%（Prefix Caching 可压降 60%+）；Decode 自回归逐字生成占 46%，受限于显存带宽，是 FP8 量化 + 投机采样的最大降本区；KV Cache 显存占用与换入换出占 18%，是 MLA / GQA 压缩架构的关键战场；沙箱工具调用与网络调度占 8%。
- **Content**:
  - Prefill 提示词首字计算 28% → Prefix Caching 可压降 60%+
  - Decode 自回归逐字生成 46%（受限于显存带宽）→ FP8 量化 + 投机采样（最大降本区）
  - KV Cache 显存占用与换入换出 18% → MLA / GQA 压缩架构关键战场
  - 沙箱工具调用与网络调度开销 8% → 调度与网络开销优化
  - 合计校核：28 + 46 + 18 + 8 = 100%
  - **Visualization**: inference-cost-mix（原生横向条形图 chart/horizontal_bar_chart，直接标百分比）
  - **Native-ready**: inference-cost-mix=yes

### Part 4: 部署与闭环 — 选型分层、三方协同与行动

#### Slide 09 - 2026 主流开源推理模型工程部署基准分层

- **Audience move**: 只按“参数越大越好”选模型 → 用四档基准把综合分、吞吐与每百万输出 Token 成本放在同一张表里做分层选型
- **Relationships**: order（四档按参数与综合分从旗舰到端侧递进）；contrast（综合分 91.5→69.4 与成本 12.8→0.4 元/百万 Token、吞吐 42→290 tok/s 的反向关系）；link（档位 → 推荐落地场景）
- **Composition**: 原生基准表居中占主栏（6 列 × 4 数据行），主力均衡 MoE 行与推理成本列用浅橙/浅青底高亮；底栏一条四段式“选型解码”带：旗舰买上限 / 主力买均衡 / 高性价比买吞吐 / 端侧买时延，并标注“成本每降一档约 ÷3”的派生读数
- **Title**: 四档模型部署基准：从 12.8 元到 0.4 元 / 百万 Token 的分层选型
- **Core message**: 2026 年开源推理模型已形成四档清晰分层：旗舰 MoE（600B+ / ~35B，91.5 分，42 tok/s，12.8 元）用于复杂架构设计、科研与高难代码；主力均衡 MoE（120B / ~12B，85.2 分，96 tok/s，3.6 元）用于生产级 Agent 编排与日常研发；高性价比稠密/小 MoE（32B / ~6B，78.6 分，168 tok/s，1.2 元）用于批处理分类、长文总结与实时客服；端侧/极速蒸馏（7B–9B，69.4 分，290 tok/s，0.4 元）用于意图路由、代码补全与本地隐私部署。
- **Content**:
  - 旗舰 MoE 级：600B+ / ~35B，91.5，42 tok/s，12.8 元，复杂架构设计、科研与高难代码
  - 主力均衡 MoE：120B / ~12B，85.2，96 tok/s，3.6 元，生产级 Agent 编排与日常研发主力
  - 高性价比稠密 / 小 MoE：32B / ~6B，78.6，168 tok/s，1.2 元，批处理分类、长文总结与实时客服
  - 端侧 / 极速蒸馏模型：7B–9B，69.4，290 tok/s，0.4 元，意图路由、代码补全与本地隐私部署
  - 派生读数：从旗舰到端侧，综合分下降 22.1 分，百万 Token 成本降至 1/32（12.8 → 0.4 元），单卡吞吐提升 6.9×（42 → 290 tok/s）
  - 选型解码：旗舰买上限 / 主力买均衡 / 高性价比买吞吐 / 端侧买时延
  - **Visualization**: deployment-tiers（原生分层表 table/record_table）
  - **Native-ready**: deployment-tiers=yes

#### Slide 10 - RLVR 异步训练—采样—沙箱三方协同数据流（深色蓝图页）

- **Audience move**: 把 RL 训练想成“单机同步循环” → 看清推理采样、隔离沙箱验证与策略训练三集群异步协同的完整数据流与反馈闭环
- **Relationships**: order/cycle（Rollout 拉取权重 → 并行采样 8–16 条轨迹 → 沙箱并发编译运行与形式化校验 → 返回 0/1 得分与格式惩罚 → 策略训练集群按组内相对优势 GRPO 更新 → 每 N 步 RDMA 广播新权重回推理集群）；link（三方通过权重流、轨迹流、奖励流闭环）；contrast（Rollout 吃推理吞吐 vs 训练吃显存带宽 vs 沙箱吃隔离与并发）
- **Composition**: 墨黑蓝图整幅页，三角环形协同图：左上 Rollout 推理集群、右上隔离沙箱验证集群、下方宽体策略训练集群，三条带编号的弧形/折线箭头闭合；中心圆环写“GRPO 组内相对优势”；每个集群内部为线框服务器/容器/参数图标 + 关键参数；底部一条三方职责摘要带
- **Title**: RLVR 异步闭环：采样 8–16 条，沙箱给 0/1 分数，GRPO 按组更新
- **Core message**: RLVR 的工程核心是一个异步三方闭环：Rollout 推理集群拉取最新策略权重，对每个复杂问题并行采样 8–16 条完整思考与代码轨迹；隔离沙箱验证集群并发编译运行单元测试与形式化校验器，返回 0/1 确定性得分与格式惩罚；策略训练集群按组内相对优势（GRPO）更新参数，并每 N 步经 RDMA 异步广播新权重回推理集群。
- **Content**:
  - 1 · Rollout 推理集群：拉取最新策略权重；对每个复杂问题并行采样 8–16 条完整思考与代码轨迹；异步生成（vLLM / SGLang）；吃推理吞吐
  - 2 · 隔离沙箱验证集群：并发编译运行单元测试与形式化校验器；返回 0/1 确定性得分与格式惩罚；多场景隔离；吃并发与隔离
  - 3 · 策略训练集群：按组内相对优势（GRPO）更新模型参数；每 N 步经 RDMA 异步广播新权重回推理集群；吃显存带宽
  - 闭环流向：权重 → Rollout → 8–16 条轨迹 → 沙箱校验 → 0/1 + 格式惩罚 → GRPO 更新 → 每 N 步 RDMA 广播 → 回到 Rollout
  - 工程注记：训练与采样算力池解耦，异步更新；对应 P11 忠告 2（可省 35% 算力）

#### Slide 11 - 给工程团队的四条落地忠告

- **Audience move**: 认同技术方向但不知先做什么 → 接受四条按优先级排序的工程原则，并记住 99%、35%、0 Token 与“智商 + 价格”
- **Relationships**: order（01 验证器 → 02 算力池 → 03 动态预算 → 04 蒸馏反哺）；contrast（盲目堆卡 vs 先打磨验证器；统一算力池 vs 异构解耦；always-on 思考 vs 零思考直出）；link（每条忠告 = 原则 + 量化证据 + 工程动作）
- **Composition**: 四条通栏操作台行带，每行左侧巨型序号 01–04 与图标，中段粗体原则 + 一句解释，右侧锚点读数/铭牌（99% / 35% / 0 ↔ MAX / 大模型智商 × 小模型价格）；行间发丝规线，不画独立卡片；底部一条信号橙行动顺序带“先验证器 → 再解耦 → 设闸门 → 反哺小模型”
- **Title**: 四条落地忠告：先把验证器做到 99%，再谈堆卡
- **Core message**: 工程团队落地后训练与推理扩展应按四条原则行动：验证器质量决定 RL 上限，先把单测防作弊与多场景沙箱覆盖度打磨到 99%；解耦训练与采样算力池，异构混部与异步更新可省 35% 算力；永远保留动态思考开关，简单问答零思考直出、复杂推理才拉满预算；把高质量 RL 轨迹反哺蒸馏给小模型，获得“大模型的智商 + 小模型的价格”。
- **Content**:
  - 01 验证器质量决定 RL 上限：与其盲目堆卡，不如先把单测防作弊与多场景沙箱覆盖度打磨到 99%；读数：99% 覆盖度
  - 02 解耦训练与采样算力池：Rollout 吃推理吞吐、训练吃显存带宽；异构混部与异步更新可省 35% 算力；读数：-35% 算力
  - 03 永远保留“动态思考开关”：简单问答零思考直出，复杂推理才拉满思考预算，守住端到端成本红线；读数：0 ↔ MAX
  - 04 把高质量 RL 轨迹反哺蒸馏给小模型：让团队真正享受“大模型的智商 + 小模型的价格”；读数：大模型智商 × 小模型价格
  - 行动顺序：先验证器 → 再解耦 → 设闸门 → 反哺小模型

#### Slide 12 - 封底：把算力花在能被验证的思考上

- **Audience move**: 带走零散知识点 → 把全篇收束为一句行动宣言与四步工程清单，知道回到团队后先做什么
- **Relationships**: link（12 页内容收束为四条行动：验证器 → 解耦 → 预算闸门 → 蒸馏反哺）；membership（全篇数字回顾：5 阶段 / 4 层架构 / 3 条路线 / 8–16 条轨迹 / 0/1 奖励 / 512→4,096 陡峭区）；contrast（“大模型的智商 + 小模型的价格”）
- **Composition**: 墨黑整幅收束页：左侧超大宣言标题与四行行动清单（带复选框式方框），右侧竖向工程铭牌四联：VERIFIER 99% / DECOUPLE -35% / BUDGET 0↔MAX / DISTILL SMALL；底部刊号落款与核心数字条，呼应封面的五阶段轨道小缩略
- **Closing impact**: 以“把算力花在能被验证的思考上”作为核心宣言，用四步行动清单与四个可记忆读数（99% / 35% / 0↔MAX / 智商×价格）把分享会转化为团队下一步动作，不使用“Thank you”
- **Title**: 把算力花在能被验证的思考上
- **Core message**: 回到团队后按四步推进：先把验证器与多场景沙箱做到 99% 覆盖；解耦训练与采样算力池并建立 RDMA 权重热同步；上线动态思考预算闸门；把高质量 RL 轨迹蒸馏给小模型，形成“大模型的智商 + 小模型的价格”的端到端能力。
- **Content**:
  - 主宣言：把算力花在能被验证的思考上
  - 行动 01：先建 99% 覆盖的验证器与多场景沙箱，再扩训练卡数
  - 行动 02：解耦训练池与 Rollout 池，权重经 RDMA 每 N 步异步广播
  - 行动 03：上线动态思考开关：0 思考直出 / 512–4,096 Token / 8K+ 仅留给最难题
  - 行动 04：把高质量 RL 轨迹反哺蒸馏给小模型，覆盖线上低延迟服务
  - 数字回顾：5 阶段 / 4 层架构 / 3 条路线 / 8–16 条并行轨迹 / 0/1 确定性奖励 / 512→4,096 陡峭区
  - 落款：内部技术分享 · 工程实践手册 · ds5_04_llm_training · 2026

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/` (01_cover.md … 12_action_closing.md)
- **Content**: 中文逐页完整演讲稿，每页 260–420 字、口播约 60–95 秒；采用“先结论 → 再解释结构与数字 → 最后过渡”的顺序；只使用原稿事实与页面显式标注的派生读数（P07 说明为工程推演），不引入外部数据；关键数字与英文术语按页面口径口播
- **Total duration**: 约 12–16 分钟（12 页；可按现场节奏扩展至 20–25 分钟）
- **Notes style**: 技术分享型：结论先行、口语自然、有页间过渡与工程类比，不照读页面全文
- **Presentation purpose**: 内部 AI 技术架构分享 + 团队工程实践手册，让听众带走一套可复述、可选型、可落地的后训练与推理扩展框架
