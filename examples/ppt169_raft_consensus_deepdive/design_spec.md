<!-- ppt-master-schema: design-spec/v1 -->
# 347_neon_raft_consensus_deepdive_20270102 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 347_neon_raft_consensus_deepdive_20270102 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | Distributed-systems engineers, graduate systems researchers, and infrastructure architects |
| Communication Intent | Explain the complete Raft consensus algorithm (USENIX ATC '14) from first principles through state transitions, safety proofs, practical engineering extensions, and controlled empirical evidence |
| Desired Audience Outcome | Understand Raft's orthogonal decomposition, exact Figure 2 RPC/state contract, Figure 8 subtle commit pitfall, Figure 3 safety invariants, joint consensus, CoW snapshots, and empirical evaluation |
| Core Message / Ask / Action | Understandability is a first-class systems-design goal: strong leadership, unidirectional log flow, and state-space reduction yield a consensus protocol as fast and safe as Paxos yet demonstrably easier to learn, verify, and implement |
| Delivery Context | Presenter-led technical deep-dive seminar and post-session engineering reference deck (14 slides, 16:9 widescreen) |
| Artifact Afterlife | Technical study reference and architectural review handbook |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user confirmed |
| Custom Animations | enabled — user confirmed |
| Narration Audio | disabled — default |
| Required Coverage | Exact Figure 2 RPC/state fields & Figure 3 five safety invariants; Figure 4–8 mechanisms (FSM, Terms, Election, Log Replication, Commit Pitfall) & Figure 9 contradiction proof; Joint Consensus (§6), CoW Snapshots & Linearizable Clients (§7–§8), Figure 15 User Study, Figure 16 Downtime CDF, and broadcastTime << electionTimeout << MTBF OMML timing inequality |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style (Reference)
- **Mode**: instructional
- **Visual style**: custom
- **Visual Style References**: blueprint, swiss-minimal, data-journalism, dark-tech
- **Visual Style Behavior**: Stanford Systems Blueprint — alternate deep midnight-navy engineering blueprint plates (`#0B1524`) for anchor covers, structural pivots, and live state-machine sequences with crisp light engineering paper (`#F6F8FB`) for dense Figure 2/3 reference tables, Figure 8 step-by-step counterexamples, and Figure 15/16 empirical data spreads. Enforce strict Swiss grid alignment, solid native Office preset geometric massing for diagram spines and arrows, monospace technical identifiers, and calm publication typography.

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #0B1524 | Deep blueprint ground for covers, section pivots, and state-machine sequences |
| Secondary background | #F6F8FB | Crisp light engineering paper for tables, charts, and dense proofs |
| Primary | #1D6FA5 | Engineering cobalt blue — Leader state, committed logs (solid), primary RPC, Raft series |
| Accent | #D97706 | Surgical complementary warm amber-copper — Candidate transitions, Term/Conflict/Split-Vote focus, recommended 150–300 ms series |
| Secondary accent | #0EA5E9 | Vivid blueprint sky-cyan — active signals and Leader fills on dark blueprint grounds |
| Body text | #141B24 | High-contrast charcoal ink on light engineering paper |
| Secondary text | #4A5A6D | Muted slate ink for captions, Follower metadata, and comparison baselines on light paper |
| Divider | #CBD5E1 | Hairline structural rules and grid borders on light paper |

### Supporting Palette (Reference)
- **Dark-ground inks & surfaces**: Elevated dark surface `#122033`, tertiary dark tint `#1A2D45`, dark-ground bright cyan `#38BDF8`, dark-ground vivid amber `#F59E0B`, dark-ground primary ink `#F1F5F9`, dark-ground secondary ink `#94A3B8`, dark-ground structural divider `#283C54`.
- **Light-ground inks & surfaces**: Elevated light surface `#FFFFFF`, subtle table/card tint `#EDF2F7`, deep cobalt header/label ink `#0C4A7A`, dark copper-amber callout badge `#B45309` (never use bright amber/cyan for tiny body text on light ground), hollow/dashed uncommitted log slate `#64748B` / `#94A3B8`.
- **RYB discipline**: Strictly 2 chromatic families (cool cobalt-cyan + warm amber-copper) over neutral architectural slates. Express Committed vs Uncommitted via solid cobalt fill vs hollow dashed slate rather than green/red traffic lights.

### AI Image Strategy (Reference)
- **Image Rendering**: 3d-isometric

## IV. Typography System (Reference)

- **Title stack**: 'Space Grotesk', 'Noto Sans SC'
- **Body stack**: 'Inter', 'Noto Sans SC'
- **Code stack**: 'IBM Plex Mono', 'Noto Sans SC'

| Purpose | Anchor Size (px) |
| --- | ---: |
| Hero | 56 |
| Title | 34 |
| Subtitle | 18 |
| Body | 16 |
| Label | 14 |
| Code | 13 |

## V. Layout Principles (Reference)

- Maintain a clean 12-column architectural grid with 56 px left/right margins (`x=56..1224`) and consistent top title baseline (`y=44..98`) on content slides, preserving open whitespace and hairline blueprint registration marks.
- Use solid native Office presets (`homePlate`, `chevron`, `rightArrow`, `curvedRightArrow`, `curvedLeftArrow`, `circularArrow`, `snip1Rect`) and bound native connectors (`data-pptx-connect`) for primary diagram spines rather than thin wireframe skeletons.
- Integrate transparent 3D isometric specimens organically (including foreground `data-pptx-depth-layer="foreground"` pop-out over giant display typography on the architectural pivot) without enclosing them in redundant borders.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/server | Cluster node / server replica |
| tabler-outline/cpu | Deterministic state machine |
| tabler-outline/network | Consensus RPC network |
| tabler-outline/shield | Safety invariant / protection |
| tabler-outline/clock | Election timeout / logical term clock |
| tabler-outline/database | Persistent log / snapshot storage |
| tabler-outline/code | C++ implementation / TLA+ specification |
| tabler-outline/check | Quorum reached / committed entry |
| tabler-outline/alert-circle | Split vote / conflict / safety hazard |
| tabler-outline/lock | Append-only / linearizability lock |
| tabler-outline/users-group | Cluster quorum / membership |
| tabler-outline/layers-linked | Replicated log entries |
| tabler-outline/git-branch | Log divergence / branch conflict |
| tabler-outline/refresh | Heartbeat / retry / recovery |
| tabler-outline/file-text | Algorithm contract / paper specification |
| tabler-outline/chart-bar | Empirical benchmark / user study |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 04 | table | table/record_table | Figure 2 complete state variables and 2+1 RPC contract table |
| Slide 09 | table | table/comparison_matrix | Figure 3 five global safety invariants matrix |
| Slide 12 | chart | chart/grouped_bar_chart | Figure 15 controlled user study 5-level preference counts (Implement vs Explain) |
| Slide 13 | chart | chart/line_chart | Figure 16 five-node election downtime CDF across 4 timeout ranges |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_iso_fit.jpg | Dark navy 3D isometric distributed server cluster with slate-blue stacks, cyan highlights, and single amber leader cube on right | adaptive | user | Existing |
| iso_rack_fit.png | Transparent 3D isometric server rack module in steel-blue with cyan LED trim | no-crop | user | Existing |
| iso_logstack_fit.png | Transparent 3D isometric stacked replicated log layers in steel-blue with cyan top highlight | no-crop | user | Existing |
| iso_shield_fit.png | Transparent 3D isometric security shield emblem in steel-blue with cyan outer bevel | no-crop | user | Existing |
| iso_snapshot_fit.png | Transparent 3D isometric storage drum cylinder in steel-blue with amber indicator pill | no-crop | user | Existing |

## IX. Content Outline

### Part 1: 问题起点与架构蓝图

#### Slide 01 - Raft 共识算法深度解析

- **Audience move**: Anchor authority in the USENIX ATC '14 Stanford systems paper and establish the blueprint aesthetic immediately.
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: Full-bleed dark isometric cluster (`cover_iso_fit.jpg`) with a wide directional dark navy scrim on the left hosting monumental Swiss-blueprint typography and a bottom specification strip; the right glowing blue cluster and solitary warm amber node stay completely unobstructed.
- **Composition**: Headerless asymmetric full-bleed cover (#P1-01 + #M2-01). Title block anchored left (`x=64..640`) with wide-tracked metadata kicker, oversized title, paper citation, and 3 key quantitative engineering credentials at the lower-left footer; right half opens directly onto the illuminated isometric cluster.
- **Title**: Raft 共识算法深度解析
- **Core message**: 以“可理解性”为第一性原理，重构分布式复制状态机的工程共识基座。
- **Content**: Diego Ongaro & John Ousterhout (Stanford University, USENIX ATC '14 · Extended Version May 20, 2014) — *In Search of an Understandable Consensus Algorithm*；核心工程指标：4 种核心消息、约 2,000 行 C++ 实现、约 400 行 TLA+ 形式化证明。

#### Slide 02 - 复制状态机模型与 Paxos 的双重困境

- **Audience move**: Establish why practical replicated state machines need consensus and why Paxos fails engineering understandability and architecture fit.
- **Relationships**: order (Client -> Consensus Module -> Replicated Log -> Deterministic State Machine -> Identical Output); contrast (Paxos obscurity & P2P architectural mismatch vs practical RSM requirements)
- **Rhythm**: dense
- **Composition**: Light engineering paper spread. Upper band runs a solid-mass horizontal RSM pipeline built from Office `homePlate`/`rightArrow` presets with the 4 practical consensus properties lined beneath; lower band splits cleanly into Paxos's dual structural dilemma on the left and the Google Chubby quote anchored beside the transparent `iso_rack_fit.png` specimen on the right.
- **Title**: 复制状态机模型与 Paxos 的双重困境
- **Core message**: 实用共识需同时满足容错、无时钟依赖与高吞吐，而 Paxos 因两阶段耦合与对称 P2P 架构在工程落地中形成理论与实现的鸿沟。
- **Content**: Figure 1 复制状态机流程（Client → 共识模块 → 多机严格同序日志 → 确定性状态机 → 相同输出；代表系统 Chubby / ZooKeeper / GFS / HDFS）；§2 四项实用共识性质（非拜占庭安全、过半多数派高可用、安全性不依赖物理时钟、单轮多数派 RPC 提交且慢节点不拖累）；§3 Paxos 双重困境：① Single-Decree 两阶段耦合叠加 Multi-Paxos 极度晦涩（NSDI 2012 调研资深研究者吃力，作者耗时近一年）；② 对称 P2P 模型与顺序追加日志天然失配，落地重构偏离理论证明；引用 Google Chubby 原话 [4]。

#### Slide 03 - 设计哲学：正交分解与状态空间缩减

- **Audience move**: Map the whole Raft architecture into three orthogonal core subproblems and three practical extensions so the audience holds a clear mental index before diving into mechanics.
- **Relationships**: parent (2 design levers -> 3 strong-leader core subproblems + 3 practical system extensions)
- **Rhythm**: anchor
- **Composition**: Dark blueprint architectural pivot with giant low-opacity `01 // ARCHITECTURE` display type layered behind the transparent `iso_logstack_fit.png` specimen (`data-pptx-depth-layer="foreground"` #A2-02 pop-out) on the right third; left two-thirds organize the 2 design levers above a sharp 2×3 modular navigation grid linking directly to downstream mechanism slides.
- **Title**: 设计哲学：正交分解与状态空间缩减
- **Core message**: 通过问题正交分解与状态空间缩减，Raft 以强领导者收拢协调权，将共识拆解为可独立推演的清晰模块。
- **Content**: 两条核心设计抓手（正交分解；状态空间缩减：严禁日志空洞、限制不一致形态、随机化简化对称竞态）；强领导者三大核心子问题（§5.2 领导者选举 → Slide 06、§5.3 日志复制 → Slide 07、§5.4 安全性保障 → Slide 08–09）；三项实用系统工程扩展（§6 共同一致成员变更 → Slide 10、§7 独立 CoW 日志快照 → Slide 11、§8 线性一致客户端 → Slide 11）。
- **Hyperlinks**: §5.2 领导者选举 -> #slide-6; §5.3 日志复制 -> #slide-7; §5.4 安全性保障 -> #slide-8; §6 共同一致 -> #slide-10; §7–§8 工程扩展 -> #slide-11; §9 实证评估 -> #slide-12

#### Slide 04 - Figure 2 算法契约：3 组状态变量与 2+1 核心 RPC

- **Audience move**: Give engineers the exact, complete Figure 2 protocol contract on one scannable reference plate before tracing runtime dynamics.
- **Relationships**: membership (3 state groups + 3 RPC contracts under Figure 2 specification)
- **Rhythm**: dense
- **Composition**: Light engineering paper publication spread dominated by one crisp borderless-column native semantic table (`fig2-rpc-table`) occupying the primary stage, paired with a dark-cobalt/amber lower telemetry ribbon anchoring the 4-message minimalism stat (vs VR/ZK 10) and the §5.1 universal term monotonicity invariant.
- **Title**: Figure 2 算法契约：3 组状态变量与 2+1 核心 RPC
- **Core message**: Raft 将全部基础共识与成员变更收敛至 3 组状态变量与 4 种基础消息，以单调任期号作为全节点通用律令。
- **Content**: Figure 2 完整六行契约表（全节点持久状态 `currentTerm`/`votedFor`/`log[]` 落盘；全节点易失状态 `commitIndex`/`lastApplied`；Leader 易失状态 `nextIndex[]`/`matchIndex[]`；`RequestVote` RPC；`AppendEntries` RPC；`InstallSnapshot` RPC）；§10 仅 4 种基础消息（对比 VR 与 ZooKeeper 各 10 种）；§5.1 全节点通用铁律：任意请求/响应含 `term > currentTerm` 立即更新并退化为 Follower，拒绝过期任期。
- **Native-ready**: fig2-rpc-table=yes

### Part 2: 核心共识机制与状态演化

#### Slide 05 - 节点三态有限自动机（Fig. 4）与单调逻辑时钟（Fig. 5）

- **Audience move**: Trace how every Raft server transitions among Follower, Candidate, and Leader while logical Terms partition time without synchronized clocks.
- **Relationships**: link (Follower <-> Candidate <-> Leader state transitions); order (Term 1 -> Term 2 -> Term 3 Split Vote -> Term 4 Election)
- **Rhythm**: dense
- **Composition**: Dark blueprint schematic plate introducing the persistent top-right `term-state-hud` Morph anchor (`TERM 1→4 · FSM / CLOCK`). Upper stage presents the 3-node finite state machine using solid geometric state modules connected by native thick curved arrows (`curvedRightArrow`/`curvedLeftArrow`/`circularArrow`) and bound connectors; lower stage traces Figure 5's four consecutive Terms with solid `homePlate`/`chevron` bars highlighting Term 3 Split Vote in surgical amber.
- **Title**: 节点三态有限自动机（Fig. 4）与单调逻辑时钟（Fig. 5）
- **Core message**: 所有节点仅在 Follower、Candidate、Leader 三态间按单调递增的逻辑任期号确定性流转，无需物理时钟对齐。
- **Content**: Figure 4 三态自动机（启动进入 Follower → 超时自增 Term 转 Candidate 并自投拉票 → 获多数派晋升 Leader；遇当前主或更高 Term 退回 Follower；Split Vote 超时开新任期重选；Leader 遇更高 Term 退位）；Figure 5 逻辑任期时钟（Term 1 正常治理 → Term 2 正常治理 → Term 3 选票瓜分无主 → Term 4 随机超时破局选出新主；RPC 携带 Term 自动对齐逻辑时钟）。
- **Motion suggestion**: Establish `term-state-hud` Morph anchor on Slide 05 for deterministic Morph chain into Slide 06 and Slide 07.

#### Slide 06 - §5.2 领导者选举：RequestVote 与随机超时破局

- **Audience move**: See concretely how randomized timeouts break symmetry and elect a unique Leader in one quorum round without waiting for slow or offline nodes.
- **Relationships**: link (S1 broadcasts RequestVote(T2) to S2..S5; S2 & S3 grant votes forming 3/5 majority)
- **Rhythm**: dense
- **Composition**: Dark blueprint schematic continuing `term-state-hud` via Morph (`TERM 2 · QUORUM 3/5 ELECTED`). Left two-thirds map the 5-node cluster (S1 at center-left timed out at 168 ms radiating clear non-overlapping RequestVote RPC packets to S2 235 ms, S3, delayed S4, and offline S5 284 ms, with solid cobalt quorum arc wrapping S1+S2+S3); right telemetry column explains the 150–300 ms randomization design choice and Election Safety proof.
- **Title**: §5.2 领导者选举：RequestVote 与随机超时破局
- **Core message**: 150–300 ms 随机选举超时彻底消除对称竞态，配合每任期落盘单票与多数派交集，确保极速且唯一的选主结果。
- **Content**: 五节点实例：S1 抽中 168 ms（早于 S2 235 ms、S5 284 ms），率先超时 Term 1→2、自投并向其余 4 节点并行发 `RequestVote(T2)`；收集 S1+S2+S3 达成 3/5 多数派当选 Leader（无须等待延迟 S4 或离线 S5），即刻广播空 `AppendEntries` 心跳重置计时器；选举安全性（每任期落盘 `votedFor` 最多 1 票，两多数派必交集）；设计取舍（淘汰易出死角的固定排名系统，采用 150–300 ms 随机超时）。
- **Motion suggestion**: Morph `term-state-hud` from Slide 05; animate `RequestVote` packet travel (`rpc-packets`) and 3/5 quorum confirmation (`quorum-confirm`) cleanly with zero overlap.

#### Slide 07 - §5.3 日志复制：Figure 6 提交界线与 Figure 7 冲突回溯

- **Audience move**: Grasp unidirectional Leader-to-Follower log replication, the exact committed vs uncommitted boundary, and conflict-tail truncation.
- **Relationships**: order (Log indices 1..8 across S1..S5; nextIndex decrement & tail truncation on conflict)
- **Rhythm**: dense
- **Composition**: Dark blueprint schematic completing the `term-state-hud` Morph chain (`TERM 3 · COMMIT INDEX = 7`). Left 64% renders the exact Figure 6 5-node log grid (indices 1–8) using solid cobalt blocks for committed entries (1–7 across S1/S3/S5) vs hollow dashed neutral slate blocks for uncommitted index 8 (no green/red), bisected by a crisp vertical `commitIndex = 7` rule, with a compact Figure 7 Follower conflict-tail repair strip underneath; right 32% presents the 2-step Log Matching induction and per-term fast-backtrack optimization.
- **Title**: §5.3 日志复制：Figure 6 提交界线与 Figure 7 冲突回溯
- **Core message**: 强领导者以单向日志流维护一致性：前驱校验归纳保证前缀同构，未提交分歧在 Follower 端回溯截断覆写。
- **Content**: Figure 6 五节点快照（Term 3，索引 1–8）：S1 Leader (`1:T1 x←3`, `2:T1 y←1`, `3:T1 y←9`, `4:T2 x←2`, `5:T3 x←0`, `6:T3 y←7`, `7:T3 x←5`, `8:T3 x←4`)、S2 (1–5)、S3 (1–8)、S4 (1–2)、S5 (1–7)；索引 1–7 存 S1/S3/S5 达 3/5 多数派已提交，索引 8 仅 S1/S3 未提交；Log Matching 两步归纳（同索引同任期同指令 + `AppendEntries` 校验 `prevLogIndex/Term`）；Figure 7 冲突修复（递减 `nextIndex` 回溯、截断旧主未提交冲突尾部并覆写；优化：返回冲突任期与首索引整段跳跃）。
- **Motion suggestion**: Morph `term-state-hud` from Slide 06; animate unidirectional replication wave and pedagogical log-truncation exit (`conflict-tail-truncate`) on the conflicted Follower suffix.

### Part 3: 安全性证明与工业级扩展

#### Slide 08 - §5.4 安全性深水区：选举限制与 Figure 8 提交陷阱

- **Audience move**: Confront Raft's subtlest edge case — why counting replicas on a previous-term entry is unsafe — and see exactly why committing only current-term entries closes the hole.
- **Relationships**: order (Figure 8a -> 8b -> 8c -> 8d danger vs 8e safe resolution); contrast (8d unsafe previous-term commit vs 8e safe current-term commit)
- **Rhythm**: dense
- **Composition**: Light engineering paper spread for razor-sharp diagram legibility. Top full-width bar states §5.4.1 Election Restriction (compare last log term, then length); main canvas arranges Figure 8 `(a)`, `(b)`, `(c)` as three crisp aligned upper-to-mid schematic panels connected by solid `rightArrow` presets, forking into two high-contrast bottom/right verdict panels: `(d)` warm amber hazard outline (S5 with T3 overwrites replicated T2) vs `(e)` solid cobalt locked frame (T4 commits current term, indirectly securing T2).
- **Title**: §5.4 安全性深水区：选举限制与 Figure 8 提交陷阱
- **Core message**: 仅凭旧任期条目过半不可直接提交；Raft 规定只能按多数派计数提交当前任期条目，借日志匹配性质安全锁定所有前置历史。
- **Content**: §5.4.1 选举限制（候选人末条日志至少与投票者一样新：先比末任期大者新，同任期比长度长者新，确保新主上任即持全部已提交日志）；Figure 8 演化 (a)–(e)：(a) S1(T2) 复制索引 2(T2) 至 S2；(b) S1 宕机，S5 当选 T3 写入索引 2(T3)；(c) S5 宕机，S1 重启当选 T4 将旧条目 2(T2) 复制至 S3 达 3/5 仍不可直接提交；(d) 危险路径：S1 宕机后 S5 凭末任期 T3 > T2 获 S2/S3/S4 票当选覆写 T2；(e) 安全解法：仅对当前任期 T4 条目计数提交，锁定后 S5 无法胜选，T2 借 Log Matching 间接安全提交且保留原任期号。

#### Slide 09 - Figure 3 五大安全不变量与 §5.4.3 反证核查

- **Audience move**: Consolidate all five formal safety properties in one native reference table and let presenters interactively verify the Figure 9 proof by contradiction on demand.
- **Relationships**: membership (5 formal safety invariants); link (Q1/Q2 contradiction proof buttons -> verification panels)
- **Rhythm**: dense
- **Composition**: Light engineering paper spread. Upper-left 76% carries the crisp native semantic table (`fig3-safety-table`) detailing all five Figure 3 safety properties, flanked on the upper-right by the transparent `iso_shield_fit.png` specimen on a subtle blueprint plinth; lower band houses two side-by-side interactive proof-by-contradiction cards (`btn-q1` / `ans-q1` for Fig. 9 Quorum Intersection, `btn-q2` / `ans-q2` for Leader Append-Only & 400-line TLA+ verification).
- **Title**: Figure 3 五大安全不变量与 §5.4.3 反证核查
- **Core message**: 五大安全不变量层层递进构成完整证明链，确保任意两台状态机在同一日志索引绝不执行不同指令。
- **Content**: Figure 3 五大安全不变量表（Election Safety §5.2、Leader Append-Only §5.3、Log Matching §5.3、Leader Completeness §5.4、State Machine Safety §5.4.3 论文定义与保障机制）；交互反证核查 Q1（Fig. 9 多数派交集反证 Leader Completeness：任期 T 提交集 ∩ 最小更高任期 U 投票集必含公共投票者 S3，由日志新旧比较与 Log Matching 导出矛盾）与 Q2（为何 Leader 绝不覆写自身日志仍能收敛：选举限制 + 400 行 TLA+ 证明新主必含全部已提交日志，分歧仅在 Follower 端截断）。
- **Native-ready**: fig3-safety-table=yes
- **Motion suggestion**: Bind interactive `trigger_shape` click toggles: clicking `btn-q1` reveals `ans-q1` and clicking `btn-q2` reveals `ans-q2`.

#### Slide 10 - §6 集群成员变更：两阶段共同一致（C_old,new）

- **Audience move**: Understand why naive cluster reconfiguration splits brains and how Joint Consensus (`C_old,new`) transitions membership online without downtime.
- **Relationships**: contrast (Figure 10 direct switch split-brain vs Figure 11 two-phase joint consensus); order (C_old -> C_old,new -> C_new)
- **Rhythm**: dense
- **Composition**: Dark blueprint engineering pivot. Upper half splits cleanly across a vertical divider: Left diagrams Figure 10's unsafe direct 3→5 cutover where S1+S2 (`C_old` 2/3) and S3+S4+S5 (`C_new` 3/5) elect dual leaders in the amber hazard window; Right diagrams Figure 11's two-phase `C_old → C_old,new → C_new` timeline with solid `chevron`/`homePlate` blocks marking dual-majority commit checkpoints (`入日志即生效`). Lower third lines up the 3 operational edge guardrails in 3 modular blueprint cards.
- **Title**: §6 集群成员变更：两阶段共同一致（C_old,new）
- **Core message**: 经由 `C_old,new` 双重多数派过渡阶段，集群可在零停服前提下安全增删节点，彻底消除切换瞬间的双主裂脑窗口。
- **Content**: Figure 10 直接切换裂脑风险（3 节点切 5 节点无法原子同步，S1+S2 2/3 与 S3+S4+S5 3/5 同任期双主击穿 Election Safety）；Figure 11 两阶段共同一致（`C_old → C_old,new → C_new`，配置条目入日志即生效，过渡期选举与提交均需双重多数派，提交 `C_old,new` 后再写并提交 `C_new`）；三项实操边界（① 新节点 Non-Voting 静默追平日志；② 不在 `C_new` 的原 Leader 坚持复制到 `C_new` 提交后退位；③ 收到现主心跳后的最小选举超时内忽略外部 `RequestVote`）。

#### Slide 11 - §7 独立 CoW 日志快照与 §8 线性一致客户端语义

- **Audience move**: Connect core consensus to production systems engineering: bounded disk growth via non-blocking snapshots and end-to-end linearizable client semantics.
- **Relationships**: order (Log 1..5 -> CoW Snapshot + Tail 6..7 -> InstallSnapshot to lagging follower); membership (3 client linearizability mechanisms)
- **Rhythm**: dense
- **Composition**: Light engineering paper asymmetric two-zone spread. Left half pairs the Figure 12 log-to-snapshot compaction schematic (solid cobalt committed prefix collapsing via a solid `rightArrow` into the transparent `iso_snapshot_fit.png` storage drum showing `lastIncludedIndex/Term` + `Config` + active tail) with Linux `fork()` CoW & `InstallSnapshot` chunked catch-up notes; Right half stacks the 3 client guarantees (routing, unique-serial idempotency, `no-op` + majority-heartbeat clockless linearizable reads) in clean ruled tiers.
- **Title**: §7 独立 CoW 日志快照与 §8 线性一致客户端语义
- **Core message**: 各节点借写时复制独立压缩日志控制存储边界，客户端靠唯一序号幂等写与无时钟心跳读实现端到端线性一致。
- **Content**: §7 独立 CoW 快照（Fig. 12–13：达字节阈值各自落盘状态机状态 + `lastIncludedIndex/Term` + 最新配置，借 Linux `fork()` 写时复制后台落盘不阻塞前台；极慢/新节点走 `InstallSnapshot` 按序分块同步并重置计时器）；§8 客户端三项保障（① 路由与 `leaderId` 重定向及超时重试；② 每条指令分配唯一序列号，状态机缓存已执行响应防重试双写 Exactly-Once；③ 任期初提交空 `no-op` 确定 `commitIndex` + 读前多数派心跳确认主权，零物理时钟依赖实现线性一致读）。

### Part 4: 实证评估、时序性能与工程启示

#### Slide 12 - §9.1 受控教学实证：斯坦福 & 伯克利用户研究（n = 43）

- **Audience move**: Ground Raft's "understandability" claim in rigorous controlled empirical data from Stanford CS240 and UC Berkeley CS294-91 rather than opinion.
- **Relationships**: contrast (Implement vs Explain preference distribution across 5 levels; Raft vs Paxos quiz score)
- **Rhythm**: dense
- **Composition**: Light engineering paper data-journalism spread. Left 60% displays the calibrated native Excel grouped bar chart (`fig15-study-chart`) of Figure 15's 5-level preference distribution (n=41) in strict 2-hue cobalt (`#1D6FA5`) vs warm amber-copper (`#D97706`); Right 36% leads with an architectural hero-KPI stack (`80.5%`, `33/43`, `+4.9 分`, `+12.5 分`) above a concise Table 1 anti-bias methodology block.
- **Title**: §9.1 受控教学实证：斯坦福 & 伯克利用户研究（n = 43）
- **Core message**: 斯坦福与伯克利跨校受控实验证实：80.5% 参与者认为 Raft 更易实现与讲解，且零先验新生测验成绩领先 Paxos 12.5 分。
- **Content**: Figure 15 课后 5 级偏好问卷（n = 41，两项均恰好 33/41 = 80.5% 偏好 Raft）：易于工程实现（Implement：1, 4, 3, 20, 13）、易于讲解（Explain：0, 3, 5, 15, 18）；Figure 14 测验成绩（满分 60）：33/43 (76.7%) 学生 Raft 得分更高，均分 25.7 vs 20.8 (+4.9 分，配对 t 检验 95% 置信下界 ≥ +2.5 分)，控制 Paxos 先验经验后新生差距 +12.5 分；Table 1 控偏设计（交叉学习顺序、同讲师配对命题；两项条件反而偏向 Paxos：部分学生有先验经验且 Paxos 视频长 14%；视频试卷公开复核）。
- **Native-ready**: fig15-study-chart=yes

#### Slide 13 - §5.6 可用性时序不等式与 §9.3 五节点故障恢复 CDF

- **Audience move**: Connect Raft's formal timing requirement to measured 5-node failover CDF latency curves and understand why 150–300 ms is the recommended production sweet spot.
- **Relationships**: order (broadcastTime << electionTimeout << MTBF scale hierarchy); contrast (4 timeout configuration CDF curves & 0 ms livelock vs +5 ms/+50 ms jitter)
- **Rhythm**: dense
- **Composition**: Light engineering paper quantitative systems spread. Upper band showcases the editable native OMML block formula `broadcastTime << electionTimeout << MTBF` anchored by three aligned scale callouts (`0.5–20 ms` / `10–500 ms` / `数月以上`); Lower-left 60% plots Figure 16's 4-curve election downtime CDF as a calibrated native Excel line chart (`fig16-cdf-chart`) with the recommended `150–300 ms` curve highlighted in surgical amber-copper against 3 cool cobalt/slate tonal peers; Lower-right 36% contrasts the Fig. 16 upper livelock-breaking jitter evidence (`>10,000 ms` → `287 ms` → `513 ms`).
- **Title**: §5.6 可用性时序不等式与 §9.3 五节点故障恢复 CDF
- **Core message**: 仅需少量随机化抖动即可将选举活锁提速 35 倍；150–300 ms 生产超时在低误切与百毫秒级恢复间取得最佳平衡。
- **Content**: §5.6 可用性时序不等式 `broadcastTime << electionTimeout << MTBF`（典型量级 0.5–20 ms << 10–500 ms << 数月以上；安全性零时钟依赖）；§9.3 Fig. 16 上 随机化消除活锁（5 节点 `broadcastTime ≈ 15 ms`：`150–150 ms` > 10,000 ms 反复瓜分；`150–155 ms` +5 ms 抖动中位骤降 287 ms 提速 35×；`150–200 ms` 1,000 次试验最坏 513 ms）；Fig. 16 下 四组超时宕机恢复 CDF（`12–24 ms` 均值 35 ms 最坏 152 ms 易误切；`50–100 ms` P50 67 ms；`100–200 ms` P50 120 ms；`150–300 ms` 生产推荐 P50 171 ms）。
- **Mathematical content**: \text{broadcastTime} \ll \text{electionTimeout} \ll \text{MTBF}
- **Native-ready**: fig16-cdf-chart=yes

#### Slide 14 - 共识算法横向对比与核心工程启示（§10–§11）

- **Audience move**: Close with a crisp architectural comparison across Raft, Paxos/EPaxos, and VR/ZooKeeper plus the paper's enduring engineering takeaway.
- **Relationships**: contrast (Raft vs Paxos/EPaxos vs VR/ZooKeeper ZAB across 4 architectural dimensions)
- **Rhythm**: anchor
- **Composition**: Dark blueprint closing spread echoing Slide 01's visual world. Left 60% presents a crisp 3-row architectural comparison grid (Raft/LogCabin vs Paxos/EPaxos vs VR/ZAB) above the §11 verbatim closing quotation framed by a surgical amber vertical rule and a subtle `#slide-3` return navigation pill; Right 34% frames a chamfered blueprint aperture (`#M1-01` `snip1Rect`) revealing the illuminated cluster & amber leader block from `cover_iso_fit.jpg` with 3 key adoption credentials (`~2,000 行 C++` · `~400 行 TLA+` · `25+ 开源实现`) below.
- **Title**: 共识算法横向对比与核心工程启示（§10–§11）
- **Core message**: 唯有真正理解算法并建立起清晰直觉，工程团队才能在长期演化与扩展中守住系统正确性。
- **Content**: §9.2/§10 横向对比：Raft (LogCabin · 2014：强领导者、单向日志流、4 种核心消息、共同一致不停服、~2,000 行 C++、~400 行 TLA+、发表时已约 25 个独立开源实现) vs Paxos / EPaxos（对等架构缺 Multi-Paxos 标准，EPaxos 无主降 WAN 延迟但复杂度剧增）vs VR / ZooKeeper ZAB（10 种核心消息、双向日志流，VR 成员变更须暂停常规请求）；§11 结语原话：“除非开发者真正理解算法并建立起直觉，否则在不可避免的工程扩展与演进中，很难守住其优良特性。”
- **Hyperlinks**: 返回架构总览 -> #slide-3

## X. Speaker Notes Plan (Reference)

- Write 14 complete Simplified Chinese engineering deep-dive speaker notes in `notes/total.md` (pure natural spoken prose, 3–5 sentences per slide), bridging transitions smoothly across the four acts while explaining subtle system mechanics (such as why Figure 8(c) cannot commit T2 directly, how `C_old,new` prevents split-brain, and why `+5 ms` jitter breaks livelock by 35×) without reciting bullet lists verbatim.

## Forbidden

- No AI-generated images (user)
- No 4-color neon cyan+emerald+amber+red traffic-light rainbow palette (user)
- No gratuitous every-box entrance animations on static tables, charts, or reference slides (user)
