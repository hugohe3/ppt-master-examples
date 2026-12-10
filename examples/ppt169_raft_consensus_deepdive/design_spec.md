<!-- ppt-master-schema: design-spec/v1 -->
# Raft 共识算法深度解析 (v2) - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | raft_consensus_v2 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | 分布式系统工程师、后端架构师及计算机科学高年级本科生/研究生（具备基础并发与网络通信概念，希望系统吃透 Raft 论文全貌与工程落地细节） |
| Communication Intent | 以 Diego Ongaro 与 John Ousterhout 斯坦福扩展版论文（2014-05-20）为唯一事实基准，系统拆解 Paxos 的理解/实现痛点与 Raft 的“可理解性”设计方法论，逐步推演状态机、领导者选举、日志复制、Figure 8 安全性陷阱、五大安全不变量、成员变更与快照压缩，并以论文实证数据收束工程启示。 |
| Desired Audience Outcome | 听众读完后能够独立画出 Raft 三态转移、解释随机超时如何破除选票瓜分、推演 Figure 8 为何禁止直接提交旧任期日志、讲清 Joint Consensus 与 Snapshot 工程边界，并能复述斯坦福受控实验与选举耗时实测结论。 |
| Core Message / Ask / Action | Raft 通过强领导者单向日志流与正交问题分解，在不牺牲与 Paxos 等价的安全性和效率前提下，把分布式共识压缩为可直觉推理、可工程落地的清晰协议。 |
| Delivery Context | 混合场景：既支持技术分享/研究生课程的现场演示（借助自定义动画直观演示 RPC 报文流动、任期跃迁、日志截断与安全性质互动核查），又支持课后与团队内作为自包含论文精讲蓝图留存查阅。 |
| Artifact Afterlife | 技术分享课件、团队内部架构评审参考与长期归档的论文精讲知识资产。 |
| Reading Mode | text |
| Content Strategy | 忠实保留斯坦福扩展版论文 §1–§11 的全部核心机制、原图案例（Figure 1–16）与精确实验数值，重组为递进式教学叙事，不编造任何论文外数据。 |
| Design Style | Cool Slate-Indigo Isometric Distributed-Systems Engineering Blueprint（沿袭原版冷蓝灰工程蓝图与等轴测立体组件视觉基因，全面升级版式多样性、排版可读性、原生图表/表格精度与交互动效） |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction (full Chinese speaker notes in `notes/total.md` and per-slide `.md`) |
| Custom Animations | enabled — explicit user instruction (full-spectrum native PowerPoint motion: transitions, deterministic Morph chain, safe RPC paths, emphasis, exit, interactive trigger_shape Q&A) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-10 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | Top 44px, Right 56px, Bottom 42px, Left 56px |
| Content Area | `x=56..1224` (1168px), `y=44..678` (634px) |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional
- **Mode Behavior**: Decompose the Stanford Raft paper into an ordered engineering progression — problem origin (RSM & Paxos flaws) → methodology & specification → core consensus mechanics (states/terms, election, log replication, Figure 8 safety, five invariants) → production extensions (joint consensus, snapshots, linearizable clients) → empirical proof (user study, timing/downtime) → architectural synthesis — building each mechanism directly on the prior page's mental model while signposting transitions clearly.
- **Visual style**: custom
- **Visual Style References**: blueprint
- **Visual Style Behavior**: Cool slate-indigo distributed-systems engineering paper aesthetic combining thin architectural hairlines, crisp zero-to-slight corner geometry, subtle low-opacity coordinate grid accents, monospace ASCII technical kickers (`§5.3 LOG REPLICATION`), and clean isometric 3D technical specimens. Avoid repeating one uniform card grid: vary macro compositions per slide across full-bleed hero, asymmetric split schematics, precision specification tables, state-machine & timeline stacks, 5-node cluster topologies, Figure 6/8 matrix diagrams, interactive verification strips, and calibrated native data charts.
- **Theme**: Cool Slate-Indigo Isometric Distributed-Systems Blueprint — cross-page continuity anchored by a crisp monospace section kicker at upper left, subtle blueprint corner ticks, and an evolving top-right Term/State HUD badge that deterministically morphs across the four core algorithm slides (P05→P06→P07→P08).
- **Tone**: Rigorous, lucid, engineering-precise, calm yet authoritative Stanford CS seminar register.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | `#0D1623` | Primary deep slate-indigo engineering paper canvas |
| Secondary background | `#142235` | Elevated schematic panels, table headers, interactive control surfaces |
| Primary | `#38BDF8` | Luminous cyan for Leader state, active RPC flow, primary data series, key structural highlights |
| Accent | `#F59E0B` | Warm engineering amber for conflicts, uncommitted log entries, election timeout alerts, Paxos drawbacks |
| Secondary accent | `#34D399` | Crisp emerald for committed log boundaries, verified safety invariants, positive Raft evaluation results |
| Danger | `#F87171` | Coral alert for crashed nodes, Figure 8 illegal overwrite path, split-brain danger |
| Body text | `#E6EDF5` | Primary light off-white typography (contrast >13:1 on canvas) |
| Secondary text | `#94A3B8` | Muted slate-gray for captions, axis ticks, provenance footnotes, secondary labels |
| Divider | `#1F354D` | Structural hairlines, table rules, schematic outlines |
| Grid | `#152538` | Ultra-subtle blueprint coordinate grid lines |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Clean geometric technical sans | Microsoft YaHei | Trebuchet MS | sans-serif |
| Body | High-legibility neutral sans | Microsoft YaHei | Arial | sans-serif |
| Display | Bold geometric display for cover & hero KPIs | Microsoft YaHei | Trebuchet MS | sans-serif |
| Code | Strict ASCII-only monospace for RPC/state/term tags | Consolas | Consolas | monospace |

- **Title stack**: Microsoft YaHei, Trebuchet MS, sans-serif
- **Body stack**: Microsoft YaHei, Arial, sans-serif
- **Display stack**: Microsoft YaHei, Trebuchet MS, sans-serif
- **Code stack**: Consolas, monospace
- **Role rationale**: `Display` separates cover headline and empirical KPI numerals from slide titles; `Code` renders strictly ASCII-only protocol symbols (`RequestVote`, `AppendEntries`, `currentTerm`, `§5.2`, `RAFT / 07`) without ever carrying CJK characters.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 18 |
| Title | 34 |
| Subtitle | 22 |
| Lead | 20 |
| Annotation | 14 |
| Footnote | 13 |
| Display | 52 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: Top-left monospace section kicker + concise Chinese thesis title establish cognitive context immediately, flowing into a dominant primary technical artifact (architecture diagram, native table, log matrix, temporal sequence, or calibrated chart) supported by an asymmetric explanatory column or structured synthesis strip.
- **Composition tendency**: Non-binding macro blueprint diversity — alternate full-bleed cover, asymmetric 40/60 splits, breathing three-pillar manifesto, full-width specification table, stacked state-machine + timeline, cluster topology + rules sidebar, Figure 6 log matrix + isometric companion, Figure 8 five-stage strip, table + interactive Q&A bar, two-phase Joint Consensus timeline, log-to-snapshot compaction + client safeguards, and chart + empirical KPI panels.
- **Cross-page continuity**: Consistent monospace section kicker (`§X.Y TOPIC`), clean bottom provenance line + `RAFT / NN` folio, and a deterministic Morph-paired `term-state-hud` pill evolving across P05 → P06 → P07 → P08.
- **Spacing posture**: Variable by page rhythm — open breathing margins on anchor/breathing slides (`P01`, `P03`, `P14`), disciplined modular gutters on dense technical diagrams and data slides.
- **Spacing anchors**: Page margin 56px, block gap 20px, column gutter 24px, corner radius 4px, body leading 26px.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| `tabler-outline/server` | Cluster node, follower/leader server representations |
| `tabler-outline/crown` | Elected Leader authority and strong-leadership cues |
| `tabler-outline/clock` | Election timeout, randomized timers, logical term clock, timing scale |
| `tabler-outline/shield-check` | Safety invariants, formal TLA+ verification, linearizable guarantees |
| `tabler-outline/git-branch` | Log divergence, split votes, conflicting uncommitted tails |
| `tabler-outline/git-merge` | Joint consensus overlap, log convergence, majority quorum intersection |
| `tabler-outline/database` | Persistent stable storage (`currentTerm`, `votedFor`, `log[]`) and state machine |
| `tabler-outline/bolt` | Fast failover, single-RTT replication, performance benchmarks |
| `tabler-outline/alert-triangle` | Paxos flaws, Figure 8 commit trap, split-brain warnings |
| `tabler-outline/circle-check` | Committed entries, verified checks, passing proofs |
| `tabler-outline/send` | `RequestVote` / `AppendEntries` / `InstallSnapshot` RPC transmission |
| `tabler-outline/refresh` | `nextIndex` backtracking retry, client retry idempotency |
| `tabler-outline/stack-2` | Replicated log entries, layered state architecture |
| `tabler-outline/users` | Stanford & Berkeley 43-student controlled user study, quorum majorities |
| `tabler-outline/terminal-2` | Client commands, state machine execution (`x←3`, `y←1`) |
| `tabler-outline/camera` | Log compaction snapshots and Copy-on-Write (`fork`) |
| `tabler-outline/chart-bar` | Quantitative study comparison and empirical evaluation |
| `tabler-outline/lock` | Linearizable read/write consistency and durable commitment |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P04 | table | record_table | Summarize Figure 2 condensed Raft server states and core RPC contracts |
| P09 | table | record_table | Present Figure 3 five core Raft safety invariants with definitions and mechanisms |
| P12 | chart | grouped_bar_chart | Compare Figure 15 controlled user-study 5-point ratings (n=41) on ease of implementing vs explaining Raft and Paxos |
| P13 | chart | line_chart | Plot Figure 16 five-node cluster election downtime CDF across four timeout ranges (1,000 trials each) |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cover_iso_fit.jpg` | 1600x893 | 1.79 | Cover isometric distributed cluster backdrop on P01 | Hero Visual | Full-bleed dark isometric backdrop with left gradient scrim so the title lockup sits cleanly over the quiet left zone while the 3D cluster illuminates the right | adaptive | user | Existing | Provided isometric distributed-cluster architecture illustration preserving the original Raft deep-dive cover heritage | none | hero_page |
| `iso_rack_fit.png` | 520x433 | 1.20 | Replicated server cluster specimen anchoring RSM overview on P02 | Technical Specimen | Transparent isometric cluster rack positioned cleanly inside the lower-left RSM architecture column with clear margins | no-crop | user | Existing | Provided transparent isometric replicated server rack illustration | none | local |
| `iso_logstack_fit.png` | 400x455 | 0.88 | Stacked replicated log specimen accenting Log Replication sidebar on P07 | Technical Specimen | Transparent isometric stacked log-layer figure placed cleanly at the top of the right Log Matching companion panel beside the 5-server matrix | no-crop | user | Existing | Provided transparent isometric stacked replicated log layers illustration | none | local |
| `iso_shield_fit.png` | 320x470 | 0.68 | Consensus safety shield specimen accenting Election Restriction block on P08 | Technical Specimen | Transparent isometric safety shield anchoring the compact left safety-rule panel beside Figure 8's five-step sequence | no-crop | user | Existing | Provided transparent isometric consensus safety shield illustration | none | local |
| `iso_snapshot_fit.png` | 356x460 | 0.77 | Compacted snapshot cube specimen anchoring Log Compaction panel on P11 | Technical Specimen | Transparent isometric snapshot cube paired cleanly beside the Figure 12 log-to-snapshot compaction schematic | no-crop | user | Existing | Provided transparent isometric log snapshot compaction cube illustration | none | local |

## IX. Content Outline

### Part 1: 问题背景与设计哲学

#### Slide 01 - 封面：Raft 共识算法深度解析

- **Audience move**: 仅听说过 Raft 或被 Paxos 劝退 → 建立“以可理解性为第一设计目标的斯坦福工程共识论文”整体认知锚点。
- **Relationships**: Title lockup + paper provenance anchored over the full-bleed isometric cluster architecture (`parent` cover identity).
- **Composition**: Full-bleed dark isometric cluster canvas on right with smooth left scrim; clean architectural title block on left with monospace kicker, bold Chinese headline, original English subtitle, authors/venue metadata, and bracketed scope badge.
- **Cover impact**: Binding hook — “寻找一种易于理解的一致性算法：把分布式共识拆解为可直觉推理的工程蓝图”；adaptable left-editorial over right-isometric composition.
- **Title**: Raft 共识算法深度解析
- **Core message**: Diego Ongaro & John Ousterhout (Stanford, 2014) 将“可理解性”确立为首要目标，以强领导者与正交分解重塑复制日志共识协议。
- **Content**:
  - Kicker: `UNDERSTANDABLE CONSENSUS · STANFORD CS PAPER DEEP-DIVE`
  - Subtitle: `In Search of an Understandable Consensus Algorithm (Extended Version)`
  - Authors & Date: `Diego Ongaro · John Ousterhout | Stanford University · 2014-05-20`
  - Scope Tag: `论文精讲 §1–§11 · 14 页完整推演 · 图表与实证全还原`
- **Images**: `cover_iso_fit.jpg` (full-bleed cover visual, `adaptive`).
- **Motion suggestion**: Smooth crisp opening reveal of title block and metadata badge over the luminous isometric architecture.

#### Slide 02 - 复制状态机与 Paxos 的双重困境 (§2–§3)

- **Audience move**: 模糊了解共识用于容错 → 明确复制状态机（RSM）模型及工业界为何需要替代 Paxos 的两大结构性根因。
- **Relationships**: `contrast` between practical Replicated State Machine requirements (left) and Paxos's two structural flaws + Chubby field evidence (right); `order` inside the RSM pipeline (Client → Consensus Module → Log → State Machine → Output).
- **Composition**: Asymmetric 40/60 split — left column holds the Figure 1 RSM pipeline + four consensus properties + `iso_rack_fit.png` specimen; right column stacks Paxos Flaw 01 & Flaw 02 panels above a highlighted Chubby implementers pull-quote.
- **Title**: 起点与痛点：复制状态机与 Paxos 的双重困境
- **Core message**: 工业界依赖复制日志构建容错状态机，但 Paxos 因以 Single-Decree 为底座而既难理解又难落地，迫使团队自行魔改未经证明的协议。
- **Content**:
  - Left — 复制状态机模型 (§2 · Fig. 1): 客户端指令经共识模块写入多机一致日志，确定性状态机按序执行产出相同结果；实用共识四性质：非拜占庭安全、过半存活（5 节点容忍 2 宕机）、不依赖时钟保一致、单轮多数派 RPC 即完成。
  - Right Top — 缺陷 01 极度晦涩难懂: Single-Decree Paxos 两阶段缺乏独立直觉，Multi-Paxos 组合规则再添复杂性；NSDI 2012 非正式调研中资深研究者亦普遍不适应，作者耗时近一年才彻底吃透。
  - Right Mid — 缺陷 02 工程架构失配: Lamport 未给出公认的 Multi-Paxos 完整标准；对等 P2P 架构与顺序日志天然背离，真实系统（如 Chubby、ZooKeeper）与原论文相去甚远。
  - Right Bottom — Chubby 团队原话 (§3 [4]): “Paxos 算法描述与真实系统需求之间存在巨大鸿沟……最终系统往往建立在未经证明的协议之上。”
- **Images**: `iso_rack_fit.png` (`no-crop`, lower-left technical specimen).
- **Motion suggestion**: Left RSM pipeline builds first, then Paxos Flaw 01 & Flaw 02 reveal sequentially, culminating with subtle emphasis on the Chubby engineering warning quote.

#### Slide 03 - 为可理解性而设计：问题分解与状态空间缩减 (§4–§5)

- **Audience move**: 知道 Paxos 为什么难 → 掌握 Raft 用“正交分解 + 强领导者缩减状态空间”重塑共识的顶层设计方法论。
- **Relationships**: `parent` design methodology (two core techniques) decomposing into three `order`/`parallel` core subproblems (Election, Replication, Safety) plus three `link` production extensions (Membership, Compaction, Client).
- **Composition**: Breathing blueprint manifesto — top dual-principle banner above three clean tall architectural pillars (`01 Leader Election`, `02 Log Replication`, `03 Safety`) bridged by a single-direction flow conduit (`Leader → Followers`), grounded by a slim §6–§8 extension bar.
- **Title**: 设计哲学：正交分解与状态空间缩减
- **Core message**: Raft 放弃通用对等对称性，以强领导者、禁止日志空洞和随机超时三招，把共识拆解为可独立推演的清晰模块。
- **Content**:
  - Top Method Bar — 两大设计抓手 (§4): ① 问题分解（将共识切分为可独立理解的自治子问题）；② 状态空间缩减（禁止日志空洞、限制日志分歧形态、用随机化替代复杂仲裁）。
  - Pillar 01 — Leader Election (§5.2): 故障时通过随机超时与多数派投票快速选主，把复杂对称协调收敛为单一协调点。
  - Pillar 02 — Log Replication (§5.3): 日志条目严格单向从 Leader 流向 Follower，Leader 决定落盘位置并强制拉齐不一致日志。
  - Pillar 03 — Safety (§5.4): 通过选举限制与当前任期提交规则，确保任意状态机在同一索引绝不执行不同指令。
  - Bottom Extension Strip: 工程完备性三扩展 — 集群成员变更 (`§6 Joint Consensus`) · 日志压缩 (`§7 Snapshotting`) · 线性一致客户端 (`§8 Client Interaction`)。
- **Motion suggestion**: Top design principles anchor first, followed by sequential wipe of the three core pillars along the unidirectional Leader→Follower conduit.

### Part 2: 核心共识机制深度推演

#### Slide 04 - 算法全景：Figure 2 状态变量与核心 RPC 契约 (§5.1)

- **Audience move**: 理解三大子问题轮廓 → 拿到完整可编码的 Raft 节点状态表与 2+1 个核心 RPC 精确契约。
- **Relationships**: `membership` grouping all Figure 2 server state variables (persistent vs volatile) and RPC contracts into a structured specification grid, paired with `contrast` on message-type minimalism (`4 vs 10`).
- **Composition**: Full-width precision engineering table (`table/record_table`) occupying upper-middle body, anchored below by a two-card callout strip highlighting Raft's minimal 4-message core and the universal term-update invariant.
- **Title**: 算法契约全景：Figure 2 节点状态与核心 RPC
- **Core message**: 完整 Raft 协议仅需 3 组状态变量与 2 个基础 RPC（外加快照 RPC），全部服务器规则可浓缩在一页纸内无歧义实现。
- **Content**:
  - Native Table (`fig2-spec-table`): 6 rows covering ① 全节点持久状态 (`currentTerm, votedFor, log[]` — 回复 RPC 前必须落盘)；② 全节点易失状态 (`commitIndex, lastApplied` — 单调递增)；③ Leader 易失状态 (`nextIndex[], matchIndex[]` — 选后重置)；④ `RequestVote RPC` (Candidate 拉票，携带 `lastLogIndex/Term` 校验新旧)；⑤ `AppendEntries RPC` (Leader 复制日志与心跳，携带 `prevLogIndex/Term` 与 `leaderCommit`)；⑥ `InstallSnapshot RPC` (§7 分块同步快照给极度落后节点)。
  - Bottom Left Callout — 消息极简主义 (§10): 基础共识与成员变更仅需 4 种消息类型（2 组请求/响应），远少于 VR 与 ZooKeeper 各自的 10 种消息。
  - Bottom Right Callout — 全节点通用规则 (§5.1): 任意 RPC 请求或响应包含 `term > currentTerm` 时，节点立即更新 `currentTerm` 并退化为 Follower；收到过期任期 RPC 则直接拒绝。
- **Visualization**: `fig2-spec-table` (`table/record_table`) — Figure 2 condensed state and RPC reference specification.
- **Native-ready**: `fig2-spec-table=yes`
- **Motion suggestion**: Native specification table enters cleanly as the unified reference sheet, followed by the two bottom invariant callouts.

#### Slide 05 - 节点三态机与逻辑任期时钟 (§5.1–§5.2 · Fig. 4 & Fig. 5)

- **Audience move**: 了解状态变量定义 → 建立“三态有限自动机 + 逻辑任期时钟（Term）”的动态时间轴心智模型。
- **Relationships**: `link` and `order` among the 3 server states (`Follower`, `Candidate`, `Leader`) with transition guards (Figure 4), mapped directly onto `order` along the monotonic Term timeline with election & split-vote intervals (Figure 5).
- **Composition**: Top-right Morph HUD (`TERM 1 · FOLLOWER → CANDIDATE`); upper stage draws Figure 4's clean 3-state transition schematic with labeled directional arcs; lower stage draws Figure 5's segmented Term 1–4 logical clock bar highlighting split-vote Term 3 and stale-leader detection.
- **Title**: 节点三态流转与逻辑任期时钟
- **Core message**: 节点仅在 Follower、Candidate、Leader 三态间确定性切换；单调递增的 Term 充当逻辑时钟，无需物理时钟同步即可识别过期领导者。
- **Content**:
  - Upper Stage — 服务器三态转移 (Fig. 4): 启动均为 `Follower`（被动响应）；选举超时无心跳 → `Candidate`（自增任期、投自己、发拉票）；获多数派选票 → `Leader`（接管读写并周期发心跳）；发现更高任期或新主 → 立即退回 `Follower`；选票瓜分超时 → 留在 `Candidate` 开启下一任期。
  - Lower Stage — 任期逻辑时钟 (Fig. 5): 时间被划分为连续编号的任意长度 Term；每任期始于选举，最多产生 1 位 Leader；Term 3 发生选票瓜分则无主结束、迅速开启 Term 4；不同节点观察到任期切换的物理时刻可以不同，交换消息时自动同步更高 Term。
  - Stale Leader Guard: 陈旧 Leader 收到更高任期响应后即刻主动退位，杜绝过期指令污染集群。
- **Motion suggestion**: Morph anchor `term-state-hud` initializes here as `TERM 1 · FOLLOWER`; election-timeout trigger flashes briefly, Term 1–4 timeline wipes left-to-right, and stale-leader step-down badge dims/exits to show obsolete authority retiring.

#### Slide 06 - 领导者选举：RequestVote 与随机超时破局 (§5.2)

- **Audience move**: 理解三态切换规则 → 看清 5 节点集群如何通过并行 RequestVote RPC 达成 3/5 多数派当选，以及为何用随机超时替代候选人排名。
- **Relationships**: `link` from Candidate S1 to Followers S2–S5 via parallel `RequestVote` RPCs reaching a 3/5 `membership` majority quorum; `contrast` between randomized timeouts (150–300 ms) and the abandoned candidate-ranking design.
- **Composition**: Top-right Morph HUD evolves to `TERM 2 · CANDIDATE (3/5 VOTES)`; left 60% presents a crisp 5-node cluster election schematic with an unobstructed horizontal RPC transmission lane from S1 to S2–S5 and quorum tally; right 36% stacks the 3 election safety rules and the "Why Randomization > Ranking" engineering footnote.
- **Title**: 领导者选举：RequestVote 与随机超时破局
- **Core message**: 每任期一票先到先得保证至多一位胜出者；150–300 ms 随机选举超时以极小机制打散竞争，快速终结选票瓜分。
- **Content**:
  - Left Stage — 5 节点拉票拓扑与多数派收敛: S1 选举超时率先触发（Term 1→2），自投 1 票并向 S2–S5 并行发送 `RequestVote(T=2, lastIdx, lastTerm)`；S2、S3 先到先得同意投票，S1 凑齐 3/5 多数派即刻胜选，随即广播空 `AppendEntries` 心跳确立权威。
  - Right Rule 01 — 选举安全性 (Election Safety): 每个节点同一任期最多投出 1 票；两个多数派必有交集，因此同一任期绝不可能出现两位 Leader。
  - Right Rule 02 — 三种候选结局: ① 获多数派胜选转 Leader；② 收到 `term ≥ currentTerm` 新主心跳退回 Follower；③ 超时仍未过半（Split Vote）则重抽随机超时发起新任期。
  - Right Rule 03 — 为何放弃排名制 (§5.2): 作者最初尝试给候选人分配唯一优先级排名，但高排名节点宕机时低排名重试不断引入微妙可用性边界；最终随机超时以更简机制完胜。
- **Motion suggestion**: Deterministic Morph continues `term-state-hud` from P05 into `TERM 2 · CANDIDATE`; election-timeout badge teeters to signal expiry; `RequestVote` RPC packet travels cleanly rightward across the open corridor toward Followers (`path_right`, zero text collision), then quorum-elected badge zooms in.

#### Slide 07 - 日志复制：AppendEntries、提交界线与 nextIndex 回溯 (§5.3 · Fig. 6 & Fig. 7)

- **Audience move**: 明白如何选出 Leader → 掌握 Leader 如何单向复制日志、推进 commitIndex，并在宕机重选后用 `nextIndex` 回溯强制修复冲突日志。
- **Relationships**: `order` across sequential log indices `1..8` across `membership` of 5 servers (Leader S1 + Followers S2–S5), divided by the committed boundary after index 7; `link` via `AppendEntries` consistency check (`prevLogIndex/Term`) and `nextIndex` backtracking.
- **Composition**: Top-right Morph HUD evolves to `TERM 3 · LEADER REPLICATING`; left 68% renders the exact Figure 6 5-server × 8-index log matrix (`x←3, y←1, y←9, x←2, x←0, y←7, x←5, x←4`) with vertical amber committed-boundary line between index 7 & 8 and a clean vertical AppendEntries delivery lane beside S1–S5; right 28% combines `iso_logstack_fit.png` with Log Matching induction rules and Figure 7 conflict backtracking summary.
- **Title**: 日志复制：单向同步、提交界线与冲突回溯
- **Core message**: Leader 经由 `AppendEntries` 的 `prevLogIndex/Term` 一致性归纳校验单向复制日志；遇旧主遗留冲突时逐条递减 `nextIndex` 截断覆写。
- **Content**:
  - Left Matrix — Figure 6 精确日志矩阵 (5 节点 × 索引 1–8): S1(Leader) 含 `[1:x←3, 1:y←1, 1:y←9, 2:x←2, 3:x←0, 3:y←7, 3:x←5, 3:x←4]`；S2(1–5)、S3(1–8)、S4(1–2)、S5(1–7)；索引 1–7 已在 S1/S3/S5 形成 3/5 多数派而安全提交，索引 8 仅存 S1/S3 尚未提交。
  - Right Top — 日志匹配性质归纳证明: ① 不同日志同索引同任期必存相同指令；② `AppendEntries` 校验前驱 `(prevLogIndex, prevLogTerm)`，由数学归纳法推出该位置之前所有前缀完全一致。
  - Right Bottom — `nextIndex` 回溯修复 (Fig. 7 场景 a–f): 新主上任将各 Follower `nextIndex` 初始化为 `lastLogIndex+1`；若校验失败则递减重试直至找到共同前缀，随后删除 Follower 冲突未提交尾部并追加 Leader 日志（可选按冲突任期整段跳跃优化）。
- **Images**: `iso_logstack_fit.png` (`no-crop`, right companion panel specimen).
- **Motion suggestion**: Deterministic Morph continues `term-state-hud` from P06 into `TERM 3 · LEADER`; `AppendEntries` packet moves smoothly downward in the open lane beside the server rows (`path_down`, zero collision); conflicting uncommitted follower-tail marker dissolves away (`exit_dissolve`) illustrating conflict truncation.

#### Slide 08 - 安全性深水区：选举限制与 Figure 8 提交陷阱 (§5.4)

- **Audience move**: 误以为“日志复制到多数派就能提交” → 彻底看透 Figure 8 的旧任期覆写反例，理解“选举限制 + 仅通过当前任期计数提交”的双重铁律。
- **Relationships**: `parent` Election Restriction rule (top) governing `order` across Figure 8's 5-stage temporal sequence `(a) → (b) → (c)`, branching into a `contrast` between `(d)` dangerous overwrite of a majority-replicated old-term entry and `(e)` safe indirect commit via a current-term entry.
- **Composition**: Top-right Morph HUD evolves to `TERM 4 · SAFETY CHECK (FIG. 8)`; upper strip pairs `iso_shield_fit.png` with the exact 2-step Up-to-Date Log rule; lower wide stage displays all 5 Figure 8 mini-clusters `(a)`–`(e)` side-by-side with stark coral danger framing on `(d)` versus emerald safe-commit framing on `(e)`.
- **Title**: 安全性深水区：选举限制与 Figure 8 提交陷阱
- **Core message**: 仅靠日志新旧投票限制仍不足以保护旧任期副本；Raft 绝不通过计数直接提交旧任期日志，只能借提交当前任期新条目间接提交历史日志。
- **Content**:
  - Upper Rule — 5.4.1 选举限制 (日志新旧判定): `RequestVote` 携带候选人末条日志 `(lastLogTerm, lastLogIndex)`；投票者若自身日志更新则拒票。比较准则：① 末条任期更大者更新；② 末条任期相同则日志更长者更新。保证新主当选即含全部已提交条目，无需反向补日志。
  - Figure 8 (a)–(c) 陷阱前置: (a) S1(Term 2) 仅将 index 2 复制到 S2；(b) S1 宕机，S5(Term 3) 获 S3/S4/S5 票当选并在 index 2 写入 Term 3；(c) S5 宕机，S1 重启在 Term 4 当选并把旧任期 Term 2 的 index 2 复制到 S3（此时已达 3/5 多数派！）。
  - Figure 8 (d) 致命覆写警示: 若 S1 在 (c) 后立即宕机，S5 凭 `Term 3 > Term 2` 仍可获 S2/S3/S4 选票当选，用 Term 3 覆写 S1–S3 已“过半”的 Term 2 条目！
  - Figure 8 (e) Raft 安全铁律 (§5.4.2): Leader 只能对**当前任期 (Term 4)** 的日志按多数派计数提交；一旦 Term 4 新条目复制过半提交，S5 再无法赢得选举，所有先前条目借 Log Matching 性质安全间接提交。
- **Images**: `iso_shield_fit.png` (`no-crop`, compact safety specimen beside top rule).
- **Motion suggestion**: Deterministic Morph continues `term-state-hud` from P07 into `TERM 4 · SAFETY CHECK`; stages (a)→(c) reveal sequentially, danger panel (d) flashes (`emphasis_flash_bulb`) while the overwritten Term-2 tag fades out (`exit_fade`), then safe rule (e) emphasizes (`emphasis_grow_shrink`).

#### Slide 09 - 五大核心安全不变量与反证核查 (§5.4.3 · Fig. 3)

- **Audience move**: 记住单个机制细节 → 把全部机制收敛为 Figure 3 五条互锁不变量，并通过互动反证检验自身理解深度。
- **Relationships**: `membership` of Raft's 5 global safety invariants in Figure 3 (top native table), paired with two `contrast`/`link` interactive verification checks below linking Election Restriction and Quorum Intersection to Leader Completeness.
- **Composition**: Upper 58% holds the crisp native semantic table (`table/record_table`) detailing all 5 Figure 3 properties; lower 28% provides two side-by-side non-overlapping interactive Q&A verification bars (`trigger_shape` click button on left of each box, proof reveal card cleanly beside/below it with zero overlap).
- **Title**: 五大安全不变量与形式化反证链
- **Core message**: 五条环环相扣的不变量构成完整证明链——只要满足 Leader Completeness 与顺序应用，即可推导出全集群 State Machine Safety。
- **Content**:
  - Native Table (`fig3-safety-table`): Figure 3 完整五项安全性质：
    1. `Election Safety` (§5.2) — 同一任期最多选出一位 Leader — 每节点每任期一票 + 多数派交集
    2. `Leader Append-Only` (§5.3) — Leader 绝不删除或覆写自身日志，只追加 — 单向日志流 + 新主完备性
    3. `Log Matching` (§5.3) — 同索引同任期必同指令且所有前缀完全一致 — `AppendEntries` 前驱归纳校验
    4. `Leader Completeness` (§5.4) — 某任期已提交条目必存在于所有更高任期 Leader 日志中 — 投票新旧限制 + 当前任期提交规则
    5. `State Machine Safety` (§5.4.3) — 任一节点在某索引应用条目后，无其他节点在同一索引应用不同条目 — Leader Completeness + 按序应用
  - Interactive Check Q1 (`qa-trigger-1` → `qa-answer-1`): 点击核查“为何多数派交集能反证 Leader Completeness？” → 展开 §5.4.3 反证法（Fig. 9）：任期 T 提交多数派与任期 U 投票多数派必交于至少一名公共投票者 S3；S3 必先接受条目再投票，故 U 的日志至少与 S3 一样新，推出矛盾。
  - Interactive Check Q2 (`qa-trigger-2` → `qa-answer-2`): 点击核查“为何 Leader 绝不覆写自身日志却不会丢数据？” → 展开答案：选举限制保证当选时刻所有已提交条目已在 Leader 日志中；任何未提交冲突仅存在于 Follower，截断 Follower 绝不破坏已提交状态。
- **Visualization**: `fig3-safety-table` (`table/record_table`) — Figure 3 five core Raft safety invariants.
- **Native-ready**: `fig3-safety-table=yes`
- **Motion suggestion**: Top invariant table enters cleanly; the two bottom Q&A verification answers stay hidden until the presenter clicks `qa-trigger-1` or `qa-trigger-2` (`trigger_shape` interactive click-to-reveal).

### Part 3: 生产级工程扩展

#### Slide 10 - 集群成员变更：两阶段共同一致 (§6 · Fig. 10 & Fig. 11)

- **Audience move**: 认为增删节点直接改配置重启即可 → 理解直接切换导致双主裂脑的根本原因，并掌握 `C_old → C_old,new → C_new` 不停服变更与三大实操防坑机制。
- **Relationships**: `contrast` between unsafe direct configuration switch (Figure 10 split brain, left) and safe two-phase Joint Consensus timeline (Figure 11 `C_old → C_old,new → C_new`, right), followed by `membership` of 3 operational edge-case fixes below.
- **Composition**: Upper asymmetric 34/64 split — left danger schematic shows 3→5 node direct switch creating disjoint majorities; right main stage renders Figure 11's dashed/solid dual-track timeline proving zero overlap of unilateral decision windows; lower full-width band stacks 3 equal engineering edge-case panels.
- **Title**: 工程落地 (一)：成员变更与共同一致
- **Core message**: 直接切换配置会在同一任期撕裂出两个独立多数派；Raft 将过渡态 `C_old,new` 写入复制日志，要求新旧双重多数派同意，全程不停服且绝对安全。
- **Content**:
  - Left — 直接切换的裂脑风险 (Fig. 10): 服务器无法原子同时切换；3 节点扩至 5 节点瞬间，S1/S2 可凭 `C_old` 多数派选主，S3/S4/S5 同时可凭 `C_new` 多数派选出第二位同任期 Leader。
  - Right — 两阶段共同一致时间轴 (Fig. 11): 阶段 1 写入并提交 `C_old,new`（选举与提交须同时满足 `C_old` 多数派 ∩ `C_new` 多数派）；阶段 2 `C_old,new` 提交后再写入并提交 `C_new`。配置条目**入日志即生效**（无需等提交），时间轴上不存在 `C_old` 与 `C_new` 可各自独立决策的交叠点。
  - Bottom 3 Edge Cases (§6): ① **新节点冷启动追赶**：先以 Non-Voting 成员同步日志，追平再入表决避免可用性空窗；② **Leader 不在 `C_new`**：继续管理直至提交 `C_new` 条目后自行退位为 Follower；③ **被移除节点干扰**：节点收到当前主心跳后的最小选举超时内忽略外部 `RequestVote`，防止孤立旧节点凭高任期打断集群。
- **Motion suggestion**: Unsafe direct-switch box emphasizes warning; Figure 11 two-phase timeline wipes smoothly from `C_old` through `C_old,new` to `C_new`; the old-leader step-down marker exits cleanly (`exit_dissolve`) once `C_new` commits.

#### Slide 11 - 日志压缩快照与线性一致客户端 (§7–§8 · Fig. 12–13)

- **Audience move**: 担心日志无限膨胀及客户端重试造成脏读/双写 → 掌握独立快照、`InstallSnapshot` 分块追赶与无日志线性一致读的完整工程闭环。
- **Relationships**: `order` log-to-snapshot compaction transformation (Figure 12, left) paired with `link` to `InstallSnapshot RPC` for lagging followers, contrasted beside `membership` of 3 linearizable client interaction guarantees (§8, right).
- **Composition**: Balanced 54/42 architectural split — left zone illustrates Figure 12 before/after log compaction (`Entries 1..5` collapsed into Snapshot + `lastIncludedIndex=5, Term=3` + Config) alongside `iso_snapshot_fit.png` and Linux `fork()` CoW / `InstallSnapshot` chunk notes; right zone stacks 3 numbered client-consistency safeguard bands.
- **Title**: 工程落地 (二)：日志快照与线性一致客户端
- **Core message**: 各节点借 Copy-on-Write 独立落盘快照截断已提交前缀，仅对极度落后节点发送分块快照；客户端则通过序列号去重与心跳确认实现严格线性一致。
- **Content**:
  - Left — 日志压缩与快照机制 (§7 · Fig. 12–13): 每个节点达到日志字节阈值后独立将已提交状态机（如 `x=0, y=9`）写入快照并附带 `lastIncludedIndex=5`、`lastIncludedTerm=3` 及最新配置，随即丢弃索引 1–5 历史日志；通过操作系统 `fork()` 写时复制（CoW）避免阻塞正常请求；仅当 Leader 已丢弃落后节点所需日志时才通过 `InstallSnapshot RPC` 按序分块发送（每块同时重置 Follower 选举计时器）。
  - Right 01 — Leader 发现与重定向 (§8): 客户端启动随机连节点，若非 Leader 则被拒绝并获知最近 `leaderId` 地址；Leader 宕机超时后随机重连。
  - Right 02 — 写请求精确一次语义 (At-Most-Once): 客户端为每条命令分配唯一递增序列号；状态机记录各客户端最新已执行序列号与响应，重试时直接返回缓存结果防双写。
  - Right 03 — 无日志线性一致读 (Linearizable Read): 新主当选先提交一条空 `no-op` 日志获知最新 `commitIndex`；处理只读请求前与多数派交换一轮心跳确认未被罢免，无需写日志即可杜绝陈旧主脏读。
- **Images**: `iso_snapshot_fit.png` (`no-crop`, left compaction schematic companion).
- **Motion suggestion**: Compaction diagram wipes from raw log entries into the compact snapshot block; the three right-hand client safeguards cascade cleanly in order.

### Part 4: 实证评估与工程启示

#### Slide 12 - 实证评估 (一)：43 名高校学生受控实验 (§9.1 · Fig. 14–15)

- **Audience move**: 怀疑“更易理解”只是作者主观宣称 → 看到斯坦福与伯克利 43 名学生的双盲测验数据、回归模型与 5 级偏好分布，信服 Raft 的实证优势。
- **Relationships**: `contrast` across 5 Likert preference tiers between `Implement` and `Explain` surveys (Figure 15 native grouped bar chart, left), corroborated by `membership` of Figure 14 quiz KPI statistics and Table 1 anti-bias controls (right).
- **Composition**: Dominant 62% left calibrated native chart (`chart/grouped_bar_chart`) plotting Figure 15's exact 41-student Likert distribution; right 34% evidence panel featuring 3 high-impact display KPI callouts from Figure 14 plus a compact Table 1 anti-bias methodology footer.
- **Title**: 实证评估 (一)：斯坦福与伯克利受控教学实验
- **Core message**: 在多项设置偏向 Paxos 的受控对比实验中，76.7% 学生 Raft 测验得分更高，80.5% 认为 Raft 更易工程实现与讲解。
- **Content**:
  - Left Native Chart (`user-study-survey-chart` · Fig. 15, n=41): 5 级量表横轴（Paxos 容易得多 / Paxos 略容易 / 基本相当 / Raft 略容易 / Raft 容易得多），双系列对比“易于工程实现” `[1, 4, 3, 20, 13]` 与“易于向研究生讲解” `[0, 3, 5, 15, 18]`，两项均恰好 **33 / 41 (80.5%)** 倾向 Raft。
  - Right KPI 01 (Fig. 14): **33 / 43 (76.7%)** 学生 Raft 测验成绩高于 Paxos（散点位于对角线上方）。
  - Right KPI 02 (Fig. 14 均值与回归): Raft 平均 **25.7 分** vs Paxos **20.8 分**（满分 60，净高 **+4.9 分**，95% CI ≥ +2.5 分）；线性回归控制先验 Paxos 经验与学习顺序后，新生预期差距扩大至 **+12.5 分**。
  - Right Control Box (Table 1 公平性控制): 同一讲师授课、配对等价试题、打乱顺序盲评；实验甚至在两处偏向 Paxos——**15/43** 人已有 Paxos 经验，且 Paxos 教学视频比 Raft 长 **14%**。
- **Visualization**: `user-study-survey-chart` (`chart/grouped_bar_chart`) — Figure 15 5-point user study ratings on ease of implementing and explaining Raft vs Paxos (n=41).
- **Native-ready**: `user-study-survey-chart=yes`
- **Motion suggestion**: Native survey chart enters first, followed by the three Figure 14 KPI callout cards cascading sequentially with subtle emphasis on the `+12.5` regression gain.

#### Slide 13 - 实证评估 (二)：时序不等式与选举恢复耗时 (§5.6 & §9.3 · Fig. 16)

- **Audience move**: 担心随机超时会导致选主慢或频繁抖动 → 掌握安全与可用性的时序边界不等式，从 1,000 次实测 CDF 曲线读懂为何 `150–300 ms` 是工程甜点区。
- **Relationships**: `parent` timing inequality formula (top) governing `order`/`contrast` across 4 election-timeout CDF curves over 0–400 ms (Figure 16 native line chart, left) and randomization ablation benchmarks (Figure 16 top findings, right).
- **Composition**: Top formula banner housing the native math inequality with production scale annotations; lower asymmetric 60/36 split with calibrated native `chart/line_chart` (Figure 16 bottom CDF) on left and randomization impact benchmarks + engineering recommendation on right.
- **Title**: 实证评估 (二)：时序边界与故障恢复耗时
- **Core message**: 安全性完全不依赖时钟，而可用性只需满足 `broadcastTime ≪ electionTimeout ≪ MTBF`；仅加入 5 ms 随机化即可将 10 秒级活锁压至 287 ms。
- **Content**:
  - Top Native Formula (§5.6): `broadcastTime (0.5–20 ms) ≪ electionTimeout (10–500 ms) ≪ MTBF (数月以上)` — 广播耗时须远小于选举超时以稳发心跳，选举超时须远小于平均故障间隔以保证高可用。
  - Left Native Chart (`election-downtime-cdf` · Fig. 16 下, 5 节点 / broadcastTime≈15 ms / 各 1,000 次试验): 累计恢复完成率 CDF 曲线（0–400 ms）：`12–24ms` (均值 35ms, P50 30ms)、`50–100ms` (P50 67ms, P90 96ms)、`100–200ms` (P50 120ms, P90 166ms)、`150–300ms` (推荐配置 · P50 171ms, P90 244ms)。
  - Right Randomization Panel (Fig. 16 上):
    - 无随机化 (`150–150 ms`): 持续选票瓜分，故障恢复普遍 **> 10,000 ms (10s+)**；
    - 仅加 5 ms (`150–155 ms`): 中位恢复耗时骤降至 **287 ms**；
    - 加 50 ms (`150–200 ms`): 1,000 次试验最坏仅 **513 ms**；
    - 工程选型建议: `12–24 ms` 虽可低至 35 ms 均值（最坏 152 ms），但逼近 15 ms 广播延迟易引发误切换；生产环境推荐保守配置 **`150–300 ms`**。
- **Mathematical content**: \text{broadcastTime} \ll \text{electionTimeout} \ll \text{MTBF}
- **Visualization**: `election-downtime-cdf` (`chart/line_chart`) — Figure 16 five-node cluster leader-crash election downtime CDF curves across four timeout configurations (1,000 trials each).
- **Native-ready**: `election-downtime-cdf=yes`
- **Motion suggestion**: Timing inequality anchors top stage; native CDF chart enters smoothly, followed by the randomization comparison benchmarks highlighting the drop from >10s to 287ms.

#### Slide 14 - 结语：可理解性是一等公民的工程遗产 (§9.2, §10–§11)

- **Audience move**: 吸收完整算法与实证细节 → 升华为可迁移到日常分布式架构设计的三条方法论原则，并看清 Raft 在共识协议谱系中的定位。
- **Relationships**: `contrast` comparing Raft against Paxos and VR/ZooKeeper across key protocol complexity axes (top strip), synthesizing into 3 `membership` architectural takeaways and a closing thesis statement.
- **Composition**: Spacious `anchor` closing sheet — top compact horizontal comparative benchmark strip (§10 Related Work + §9.2 Formal Verification), middle 3 sculpted blueprint takeaway columns, and bottom high-contrast closing thesis quote bar with `RAFT / 14 · END`.
- **Closing impact**: Binding takeaway — “可理解性不是锦上添花，而是让正确性在真实工程演进中存活的前提”；adaptable comparative strip + 3 architectural pillars + closing quote composition.
- **Title**: 结语：让“可理解性”成为系统设计的一等公民
- **Core message**: 与正确性和效率同等重要的是直觉清晰度——唯有开发者真正看懂协议，工程实现在必然的扩展与演进中才不会偏离安全边界。
- **Content**:
  - Top Comparative Benchmark (§9.2 & §10):
    - **Raft**: 强领导者 · 单向日志流 · **4 种核心消息** · 变更不停服 · ~2,000 行 C++ (LogCabin) + ~400 行 TLA+ 形式化证明（论文发表时已涌现 ~25 个第三方开源实现）。
    - **Paxos / EPaxos**: 对等架构 · 缺 Multi-Paxos 统一规范（EPaxos 无主可降 WAN 延迟但复杂度激增）。
    - **VR / ZooKeeper**: 领导者制但**双向传日志** · **10 种核心消息** · VR 成员变更需暂停常规请求处理。
  - Three Engineering Takeaways:
    1. **以约束换确定性**: 强领导者与禁止日志空洞牺牲了极少数无主优化，却换来全局状态空间的指数级简化。
    2. **正交边界利于形式化与演进**: 选举、复制、安全性、变更、快照清晰解耦，400 行 TLA+ 规范直接成为工程实现蓝图。
    3. **直觉先于技巧**: 用 150–300 ms 随机超时替换复杂排名仲裁，证明“简单且显而易见为何正确”胜过脆弱精巧。
  - Closing Quote (§11): “唯有开发者建立起对算法的深刻直觉，才能在不可避免的工程扩展中守住其正确性与可靠性。” — Diego Ongaro & John Ousterhout, 2014
- **Motion suggestion**: Top comparative strip reveals first, followed by sequential entrance of the three architectural takeaways and calm final focus on the closing thesis quote.

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: Grounded strictly in the Stanford Extended Version paper (`sources/raft.md`) and each finalized slide's visible content; explain subtle mechanisms patiently in natural spoken Chinese (define before using, anticipate engineering questions, highlight exact numbers and transitions to the next slide).
- **Total duration**: 20–25 分钟（约 1.5–2 分钟/页技术深度分享节奏）
- **Notes style**: formal-instructional（严谨清晰、娓娓道来的研究生研讨课与高级工程分享风格）
- **Presentation purpose**: 系统拆解 Paxos 痛点与 Raft 可理解性设计方法论，逐步推演选举、复制、Figure 8 安全性、成员变更、快照与实证评估，建立可工程落地的共识直觉。
