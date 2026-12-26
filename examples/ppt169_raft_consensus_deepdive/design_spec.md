<!-- ppt-master-schema: design-spec/v1 -->
# 49_opt_raft_consensus - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 49_opt_raft_consensus |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | Distributed systems engineers, computer science graduate students, and technical architects studying Raft |
| Communication Intent | Explain the Raft consensus algorithm (USENIX ATC'14 §1–§11) systematically with engineering rigor, native tables/charts/equations, and interactive safety proofs |
| Desired Audience Outcome | Understand why Raft decomposes Paxos into leader election, log replication, and safety, verify core invariants and Fig. 8/Fig. 10 failure traps, and apply production extensions and timing parameters |
| Core Message / Ask / Action | Understandability is a first-class systems goal: strong leadership, orthogonal decomposition, and state-space reduction deliver Paxos-equivalent safety in a directly implementable protocol |
| Delivery Context | Presenter-led technical deep-dive talk and standalone post-session engineering reference deck |
| Artifact Afterlife | Standalone engineering study guide and shareable technical reference |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Required Coverage | Faithful coverage of USENIX ATC'14 §1–§11 across 14 slides; Figure 2 contract and Figure 3 invariants as native editable tables; Figure 15 (n=41) preference and Figure 16 4-config CDF as native editable charts; §5.6 availability inequality as native OMML math; interactive trigger_shape click-to-reveal Q1/Q2 proofs on P09; all 5 pre-staged 3D isometric assets cleanly integrated |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: instructional
- **Visual style**: custom
- **Visual Style References**: blueprint, swiss-minimal
- **Visual Style Behavior**: Academic distributed-systems engineering blueprint marrying deep navy bookend cover/closing canvases (`#0B192C` / `#0F223D`) with crisp pale-blueprint and paper-white inner slides (`#F8FAFC` / `#FFFFFF`), sharp Swiss-grid alignment, single-weight schematic rules, clean monospace protocol identifiers, generous negative space, and transparent 3D isometric assets floating cleanly without dark backing boxes or nested card bloat.

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F8FAFC | Primary inner-slide pale-blueprint canvas |
| Secondary background | #0B192C | Deep engineering navy bookend cover and closing ground (with `#FFFFFF` clean inner panels) |
| Primary | #1D4ED8 | Authoritative Stanford cobalt blue (`#1E40AF` structural deep cobalt) |
| Accent | #0D9488 | Commit-safe teal for committed state, verified invariants, and safe solutions |
| Secondary accent | #D97706 | Amber candidate and split-vote signal (`#DC2626` crimson reserved for Fig. 8 & Fig. 10 safety hazards) |
| Body text | #0F172A | Primary high-contrast slate ink on light ground (`#F8FAFC` on dark bookends) |
| Secondary text | #475569 | Subtitles, protocol metadata, and technical annotations |
| Divider | #CBD5E1 | Crisp schematic hairlines, blueprint rules, and table dividers |

## IV. Typography System

- **Title stack**: Microsoft YaHei, Segoe UI
- **Body stack**: Microsoft YaHei, Segoe UI
- **Code stack**: Consolas, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 18 |
| Title | 36 |
| Subtitle | 20 |
| Annotation | 15 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_iso_fit.jpg | Deep navy 3D isometric distributed server cluster consensus hero visual (subject on right, clean dark field on left) | adaptive | user | Existing |
| iso_rack_fit.png | Transparent RGBA 3D isometric server rack cluster module slice | no-crop | user | Existing |
| iso_logstack_fit.png | Transparent RGBA 3D isometric replicated log stack slice | no-crop | user | Existing |
| iso_shield_fit.png | Transparent RGBA 3D isometric consensus safety shield slice | no-crop | user | Existing |
| iso_snapshot_fit.png | Transparent RGBA 3D isometric disk snapshot compaction slice | no-crop | user | Existing |

## IX. Content Outline

### Part 1: 问题起点与架构蓝图（§1–§5.1）

#### Slide 01 - Raft 共识算法深度解析
- **Audience move**: Establish authority and scope of the USENIX ATC'14 paper with concrete engineering scale anchors
- **Relationships**: none
- **Rhythm**: anchor
- **Title**: Raft 共识算法深度解析
- **Cover impact**: Full-bleed deep engineering navy isometric cluster (`cover_iso_fit.jpg`) with wide translucent left scrim, bold Chinese title + original paper subtitle (*In Search of an Understandable Consensus Algorithm — Diego Ongaro & John Ousterhout, Stanford University, USENIX ATC'14*), and 4 metric anchors (`4 种核心消息`, `~2,000 行 C++`, `~400 行 TLA+`, `80.5% 易理解`)
- **Core message**: 可理解性是分布式共识系统的第一设计原则，Raft 以强领导者与正交分解实现与 Paxos 等价的工业级容错共识
- **Content**: 论文完整出处（Extended Version, May 20, 2014, §1–§11）；四大工程实证锚点：4 种核心消息类型、LogCabin ~2,000 行 C++ 核心实现、~400 行 TLA+ 形式化证明、斯坦福/伯克利 80.5% 师生偏好易理解
- **Composition**: Deep navy `#0B192C` full-bleed backdrop using `cover_iso_fit.jpg` with smooth horizontal left scrim (`s.scrim`), left-aligned academic title block and 4 crisp bottom blueprint KPI markers

#### Slide 02 - 起点与痛点：复制状态机（§2）与 Paxos 的双重困境（§3）
- **Audience move**: Connect replicated state machine goals to why Paxos failed as a practical foundation
- **Relationships**: Client → Consensus Module → Replicated Log → State Machine (order/link); Practical Consensus 4 properties vs Paxos 2 structural dilemmas (contrast)
- **Rhythm**: dense
- **Title**: 复制状态机与 Paxos 的双重工程困境
- **Core message**: 实用共识需在异步容错下保持确定性同序，而 Paxos 因晦涩耦合与对称架构失配难以直接落地
- **Content**: Figure 1 复制状态机链路（Client 提交写指令 → 共识模块写入同序复制日志 → 确定性状态机执行；代表系统 Chubby/ZooKeeper/GFS·HDFS）；§2 四项实用共识性质（非拜占庭安全、过半存活高可用、不依赖物理时钟、单轮多数派 RPC 提交）；§3 Paxos 双重困境（① Single-Decree 紧密耦合极度晦涩，NSDI 2012 资深研究者吃力，作者耗时近一年；② 缺乏 Multi-Paxos 工程细节，对称 P2P 与顺序日志失配）；Google Chubby 团队原话引用（[4]）
- **Composition**: Top horizontal schematic of Figure 1 RSM flow paired with floating transparent `iso_rack_fit.png` on pale blueprint ground; bottom asymmetric two-column split contrasting 4 practical properties (left) against Paxos's dual dilemma + highlighted Chubby quote bar (right)

#### Slide 03 - 设计哲学：正交分解与状态空间缩减（§4–§5）
- **Audience move**: Reframe consensus from tangled P2P voting into a clean strong-leader modular architecture
- **Relationships**: 2 design levers (正交分解, 状态空间缩减) → 3 Strong Leader sub-problems (§5.2/§5.3/§5.4) + 3 engineering extensions (§6/§7/§8) (parent/membership)
- **Rhythm**: breathing
- **Title**: 设计哲学：正交分解与状态空间缩减
- **Core message**: Raft 用强领导者收拢协调权，将共识解耦为选举、复制、安全三大独立子问题并显著压缩状态空间
- **Content**: 两条设计抓手：① 问题正交分解（选举、日志复制、安全性、成员变更独立推演）；② 状态空间缩减（严禁日志空洞、限制不一致形态、随机化破对称竞态）；强领导者三大子问题（§5.2 领导者选举、§5.3 日志复制单向流、§5.4 安全性保障）；三大实用系统扩展（§6 共同一致成员变更 `C_old,new`、§7 CoW 独立快照 `InstallSnapshot`、§8 线性一致客户端 `no-op` + 序列号幂等）
- **Composition**: Editorial Swiss-blueprint asymmetric split — left vertical architectural pillar carrying the 2 design levers with generous whitespace, right clean horizontal modular layers for §5.2–§5.4 core above §6–§8 engineering rail

#### Slide 04 - Figure 2 算法契约全景：状态变量与核心 RPC
- **Audience move**: Give engineers a single-page complete state and RPC protocol specification
- **Relationships**: 3 state groups (All Persistent, All Volatile, Leader Volatile) + 3 RPCs (RequestVote, AppendEntries, InstallSnapshot) (membership)
- **Rhythm**: dense
- **Title**: Figure 2 算法契约：3 组状态变量与 2+1 核心 RPC
- **Core message**: 完整共识与成员变更仅需 4 种基础消息（对比 VR/ZK 10 种）与严格落盘的 3 个持久字段
- **Native-ready**: p04-figure2-contract=yes
- **Content**: Figure 2 全景表：全节点持久状态（`currentTerm`, `votedFor`, `log[]`，回复前必落盘）、全节点易失状态（`commitIndex`, `lastApplied`）、Leader 易失状态（`nextIndex[]`, `matchIndex[]` 选后重置）、`RequestVote`（`term, candidateId, lastLogIndex/Term`）、`AppendEntries`（`term, prevLogIdx/Term, entries[], leaderCommit`）、`InstallSnapshot`（`lastIncludedIndex/Term, offset, data[], done`）；底部 §10 消息面对比（Raft 4 种 vs VR/ZooKeeper 10 种）与 §5.1 全节点通用任期铁律（`term > currentTerm` 立刻更新并退化为 Follower，过期任期直接拒绝）
- **Composition**: Full-width native editable table occupying upper 72% with crisp CJK column proportions, anchored by a clean 2-part blueprint specification bar along the bottom

### Part 2: 核心机制与安全性证明（§5.1–§5.4）

#### Slide 05 - 节点三态流转（Fig. 4）与逻辑任期时钟（Fig. 5）
- **Audience move**: Build mental model of how roles transition and how terms act as a logical clock
- **Relationships**: Follower ↔ Candidate ↔ Leader state transitions (link/order); Term 1 → Term 2 → Term 3 (Split Vote) → Term 4 timeline (order)
- **Rhythm**: breathing
- **Title**: 节点三态有限自动机与逻辑任期时钟
- **Core message**: 任意节点仅处 Follower、Candidate、Leader 三态之一，并借单调递增的逻辑任期号检测过期主节点
- **Content**: Figure 4 三态自动机（启动进入 Follower 被动响应/重定向 → 选举超时自增 Term 转为 Candidate 自投并拉票 → 获多数派晋升 Leader / 发现现主或更高 Term 退回 Follower / 选票瓜分超时开启新任期；Leader 遇更高 Term 立即退位）；Figure 5 单调逻辑时钟（Term 1 正常治理、Term 2 正常治理、Term 3 Split Vote 无主、Term 4 随机超时破局选主；节点观察切换的物理时刻可不同，靠 RPC 携带 Term 对齐）
- **Composition**: Upper half spacious vector 3-state FSM diagram with cobalt/amber/teal semantic nodes and clear labeled transitions; lower third full-width Figure 5 horizontal term axis timeline

#### Slide 06 - 领导者选举：RequestVote 与随机超时破局（§5.2）
- **Audience move**: Trace a concrete 5-node election race to see why randomized timeouts eliminate split-vote deadlocks
- **Relationships**: S1 (168ms) → RequestVote(T2) → S2 (235ms) + S3 quorum (3/5) → Leader heartbeat vs S4 slow / S5 (284ms) offline (order/link)
- **Rhythm**: dense
- **Title**: 领导者选举：RequestVote 与随机超时破局
- **Core message**: 150–300 ms 随机选举超时取代脆弱排名规则，配合每任期单票落盘确保快速选出唯一 Leader
- **Content**: 5 节点并发选举实景：S1 抽中 168 ms（早于 S2 的 235 ms、S5 的 284 ms）率先超时自增 Term 1→2、自投并向其余 4 节点并行发 `RequestVote(T2)`；收集 S1+S2+S3 达成 3/5 多数派即刻当选（无需等延迟 S4 或离线 S5），立即广播空 `AppendEntries` 心跳重置计时器；选举安全性（每任期落盘 `votedFor` 先到先得至多 1 票 + 多数派必交集）；设计取舍（放弃固定候选人排名死角，改用 150–300 ms 随机超时）
- **Composition**: Left 58% crisp 5-node swimlane election race schematic showing 168ms/235ms/284ms timers and 3/5 quorum; right 38% open typographic breakdown of Election Safety and randomized timeout rationale

#### Slide 07 - 日志复制：单向同步、提交界线与冲突修复（§5.3 · Fig. 6–7）
- **Audience move**: Visually distinguish committed vs uncommitted log prefixes and trace deterministic conflict rollback
- **Relationships**: Leader S1 → Follower S2..S5 replicated log matrix (Idx 1–8, committed 1–7 vs uncommitted 8) (membership/order); Log Matching induction + nextIndex rollback (link)
- **Rhythm**: dense
- **Title**: 日志复制：单向同步、提交界线与冲突修复
- **Core message**: 日志严格单向由 Leader 流向 Follower，靠前驱校验归纳保证前缀一致并借 nextIndex 回溯拉齐冲突尾部
- **Content**: Figure 6 五节点 Term 3 快照（索引 1–8：S1 Leader 全 8 条 `x←3, y←1, y←9, x←2, x←0, y←7, x←5, x←4`；S2 1–5；S3 1–8；S4 1–2；S5 1–7；索引 1–7 存 S1/S3/S5 达 3/5 多数派已提交，索引 8 仅 S1/S3 未提交）；Log Matching 两步数学归纳（同索引同任期同指令 + `prevLogIndex/Term` 前驱校验）；Figure 7 冲突修复（校验失败递减 `nextIndex` 回溯至最大公共前缀，截断旧主冲突尾部并覆写；优化：拒绝附带冲突任期及首索引整段跳跃）
- **Composition**: Upper wide Figure 6 colored 5-node log matrix with bold teal vertical Commit line after index 7 + floating transparent `iso_logstack_fit.png` on right margin; lower two open blueprint prose columns for Log Matching induction and Fig. 7 conflict rollback

#### Slide 08 - 安全性深水区：选举限制与 Figure 8 提交陷阱（§5.4.1–§5.4.2）
- **Audience move**: Expose the subtle Figure 8 bug so the current-term-only commit law feels inevitable rather than arbitrary
- **Relationships**: Fig. 8 (a) → (b) → (c) → branch (d) unsafe overwrite vs (e) safe current-term commit (order/contrast)
- **Rhythm**: dense
- **Title**: 安全性深水区：选举限制与 Figure 8 提交陷阱
- **Core message**: 严禁直接按多数派计数提交旧任期日志；仅计数提交当前任期条目才能封死旧主回滚覆写路径
- **Content**: §5.4.1 选举限制（投票者仅授票给末条日志至少一样新的候选人：先比末任期大者新，同任期比日志长者新，免双向补日志）；Figure 8 反例五步演化：(a) S1(T2) 将索引 2(T2) 复制给 S2；(b) S1 宕机，S5 获 S3/S4/S5 票当选 T3 写索引 2(T3)；(c) S5 宕机，S1 重启当选 T4 将旧条目 2(T2) 复制至 S3 达 3/5 多数派（绝不可直接提交）；(d) 危险路径：S1 宕机后 S5 凭 T3 > T2 获 S2/S3/S4 票当选覆写过半 T2；(e) 安全解法：仅计数提交当前任期 `log[N].term == currentTerm`（T4），借 Log Matching 间接提交前置 T2 且保留原任期号
- **Composition**: Top compact §5.4.1 election restriction formula bar; main 5-panel visual progression showing Fig. 8 `(a)→(b)→(c)` leading to split crimson `(d) 危险覆写` vs teal `(e) 安全解法` mini-log diagrams

#### Slide 09 - 五大全局安全不变量（Fig. 3）与反证核查（§5.4.3）
- **Audience move**: Consolidate all five safety guarantees in a reference table and interactively verify the core contradiction proof
- **Relationships**: 5 global invariants (Election Safety → Leader Append-Only → Log Matching → Leader Completeness → State Machine Safety) (order/membership); Q1/Q2 click-to-reveal proofs (link)
- **Rhythm**: dense
- **Title**: 五大全局安全不变量与 §5.4.3 反证核查
- **Core message**: 五大不变量层层锁死状态机一致性，其中 Leader Completeness 由多数派交集反证与 400 行 TLA+ 严格确立
- **Native-ready**: p09-figure3-invariants=yes
- **Content**: Figure 3 五大不变量表（Election Safety §5.2、Leader Append-Only §5.3、Log Matching §5.3、Leader Completeness §5.4、State Machine Safety §5.4.3 精确定义与核心机制）；两道原生点击揭示反证（Q1：Fig. 9 任期 T 提交集 ∩ 最小更高任期 U 投票集 ≥ 1 公共投票者 S3，S3 先收条目再授票 → U 日志至少一样新 → 由 Log Matching 导出 U 必含该条目产生矛盾；Q2：选举限制 + 400 行 TLA+ 保证新主含全部已提交条目，绝无已提交冲突需撤销，未提交分歧仅在 Follower 端由 `nextIndex` 单向覆写）
- **Composition**: Top-left native editable Figure 3 table paired with floating transparent `iso_shield_fit.png` on the right; bottom side-by-side interactive Q1 and Q2 clickable trigger headers separated by >= 20px vertical gap from their reveal truth panels
- **Motion suggestion**: Interactive `trigger_shape` on-click reveal binding `p09-q1-trigger` → `p09-q1-answer` and `p09-q2-trigger` → `p09-q2-answer`

### Part 3: 工程扩展与实证评估（§6–§11）

#### Slide 10 - 集群成员变更：共同一致不停服协议（§6 · Fig. 10–11）
- **Audience move**: Diagnose direct-switch split-brain and master two-phase Joint Consensus plus its three operational edges
- **Relationships**: Fig. 10 direct switch split-brain vs Fig. 11 two-phase C_old → C_old,new → C_new (contrast/order); 3 operational edge cases (membership)
- **Rhythm**: dense
- **Title**: 集群成员变更：共同一致不停服协议
- **Core message**: 两阶段共同一致（C_old → C_old,new → C_new）要求过渡期双重多数派批准，在零停服前提下彻底杜绝裂脑双主
- **Content**: Figure 10 直接切换裂脑风险（3 节点切 5 节点无法原子同步，S1+S2 构成 `C_old` 2/3 与 S3+S4+S5 构成 `C_new` 3/5 同任期选出双主）；Figure 11 两阶段共同一致（配置条目入日志即生效，`C_old,new` 期间选举与提交须同时获新旧双重多数派，待 `C_old,new` 提交后再写入并提交 `C_new`）；三项工程边界：① 新节点 Non-Voting 预热追平日志；② 不在 `C_new` 的原 Leader 待 `C_new` 提交后即刻退位；③ 收到现主心跳后的最小选举超时内忽略外部 `RequestVote`，屏蔽移除节点干扰
- **Composition**: Upper split schematic contrasting crimson Figure 10 split-brain (left 44%) against cobalt/teal Figure 11 Joint Consensus phase timeline (right 52%); lower clean 3-column numbered blueprint strip for the three operational boundaries

#### Slide 11 - 日志快照压缩（§7 · Fig. 12–13）与线性一致客户端（§8）
- **Audience move**: Complete the practical production loop from bounded disk growth to exact linearizable client semantics
- **Relationships**: §7 independent CoW snapshot + InstallSnapshot vs §8 client routing, serial idempotency, and clock-free linearizable reads (membership)
- **Rhythm**: dense
- **Title**: 日志快照压缩与线性一致客户端交互
- **Core message**: 节点独立 CoW 快照与分块 InstallSnapshot 控制日志膨胀，唯一序列号与 no-op 多数派心跳交付严格线性一致语义
- **Content**: §7 日志快照压缩（Figure 12–13：各节点达字节阈值独立落盘状态机状态 + `lastIncludedIndex/Term` + 最新成员配置，借 Linux `fork()` 写时复制后台写盘不阻塞前台；极慢或新节点走 `InstallSnapshot` 分块同步并重置计时器）；§8 线性一致客户端三项保障：① 路由与重定向（命中 Follower 返回最近 `leaderId`，超时重探）；② 幂等防双写 Exactly-Once（指令唯一序列号 + 状态机缓存最近已执行响应）；③ 无日志线性一致读（任期初提交空 `no-op` 确定 `commitIndex` + 读前多数派心跳确认主权，零物理时钟依赖）
- **Composition**: Left 46% blueprint schematic of Figure 12 snapshot layout paired cleanly with floating transparent `iso_snapshot_fit.png`; right 48% clean vertical ruled sequence of the 3 linearizable client guarantees

#### Slide 12 - 实证评估（一）：斯坦福与伯克利教学对照实验（§9.1 · Fig. 14–15）
- **Audience move**: Prove Raft's understandability claim with controlled university classroom evidence rather than intuition
- **Relationships**: Implement vs Explain 5-level preference distribution (n=41, Fig. 15) + Exam score advantage (n=43, Fig. 14) & anti-bias controls (Table 1) (contrast/link)
- **Rhythm**: dense
- **Title**: 实证评估（一）：斯坦福与伯克利教学对照实验
- **Core message**: 跨两校 n=43 受控实验证实 80.5% 学生认为 Raft 更易实现与讲解，新生测验均分显著高出 +12.5 分
- **Native-ready**: p12-fig15-preference=yes
- **Content**: Figure 15 课后 5 级偏好问卷（Stanford CS240 & Berkeley CS294-91, n=41，Implement / Explain 人数：Paxos 容易得多 1/0、Paxos 略容易 4/3、基本相当 3/5、Raft 略容易 20/15、Raft 容易得多 13/18；两项均 33/41 = 80.5% 偏好 Raft）；Figure 14 测验成绩（满分 60，33/43 = 76.7% 学生 Raft 更高分，均分 25.7 vs 20.8 / +4.9 分，配对 t 检验 95% 置信下界 ≥ +2.5 分，控制 Paxos 先验经验后新生差距 +12.5 分）；Table 1 控偏设计（交叉学习顺序、同讲师配对命题、Paxos 视频反长 14% 且部分学生有先验经验仍落后、全部材料公开复核）
- **Composition**: Left 60% native editable grouped bar/column chart for Figure 15 (n=41); right 36% editorial quantitative sidebar featuring oversized KPI numerals for Figure 14 and compact Table 1 bias-control verification

#### Slide 13 - 实证评估（二）：可用性时序不等式（§5.6）与故障恢复 CDF（§9.3 · Fig. 16）
- **Audience move**: Connect theoretical liveness bounds to real 5-node failover latency curves and production timeout tuning
- **Relationships**: broadcastTime << electionTimeout << MTBF (order); 4 timeout configs CDF curves (0–350 ms, Fig. 16 bottom) + randomization livelock ablation (Fig. 16 top) (contrast)
- **Rhythm**: dense
- **Title**: 可用性时序不等式与 5 节点故障恢复 CDF
- **Core message**: 满足三级量级不等式与适度随机抖动即可消除选票活锁，150–300 ms 生产推荐配置中位 171 ms 恢复服务
- **Native-ready**: p13-fig16-cdf=yes
- **Mathematical content**: \text{broadcastTime} \ll \text{electionTimeout} \ll \text{MTBF}
- **Content**: §5.6 可用性时序不等式（原生 OMML 公式 `\text{broadcastTime} \ll \text{electionTimeout} \ll \text{MTBF}`，量级 0.5–20 ms / 10–500 ms / 数月以上，安全性零时钟依赖）；Figure 16 下 4 组超时配置 5 节点宕机无主耗时 CDF（`12–24 ms` 均值 35ms/最坏 152ms 易误切：`0:0, 50:82, 100:97, 150:99, 200:100`；`50–100 ms` P50 67ms：`0:0, 50:14, 100:94, 150:98, 200:100`；`100–200 ms` P50 120ms：`0:0, 50:0, 100:22, 150:74, 200:96, 250:100`；`150–300 ms 生产推荐` P50 171ms：`0:0, 50:0, 100:0, 150:28, 200:68, 250:89, 300:97, 350:100`）；Figure 16 上随机化消除活锁（`broadcastTime ≈ 15 ms`：`150–150 ms` 0ms 随机化 >10,000 ms 活锁；`150–155 ms` +5ms 中位骤降至 287 ms 提速 35×；`150–200 ms` 1,000 次最坏 513 ms）
- **Composition**: Top focal blueprint formula band hosting the native OMML equation with 3 crisp scale anchors; lower-left 58% native editable 4-series CDF line chart (Fig. 16 bottom); lower-right 37% randomization livelock elimination breakdown (Fig. 16 top)

#### Slide 14 - 全景对比与结语：以可理解性护航分布式工程演进（§9.2, §10–§11）
- **Audience move**: Close the deep-dive by positioning Raft against Paxos/EPaxos/VR/ZAB and landing Ongaro & Ousterhout's final thesis
- **Relationships**: Raft (LogCabin) vs Paxos / EPaxos vs VR / ZooKeeper (ZAB) (contrast)
- **Rhythm**: anchor
- **Title**: 全景对比与结语：以可理解性护航工程演进
- **Core message**: 唯有真正理解算法并建立直觉，才能在长期工程演进中始终守住分布式共识系统的安全不变量
- **Content**: §9.2 & §10 横向架构对比：Raft（LogCabin 2014：强领导者 + 单向日志流 + 4 种核心消息 + ~2,000 行 C++ / ~400 行 TLA+ + 共同一致不停服 + 发表时 ~25 个独立开源实现）vs Paxos/EPaxos（对等架构缺 Multi-Paxos 标准，EPaxos 无主降 WAN 延迟但复杂度剧增）vs VR/ZooKeeper ZAB（10 种核心消息 + 双向日志流，新主需双向补日志，VR 变更须暂停常规请求）；§11 结语原话：“除非开发者真正理解算法并建立起直觉，否则在不可避免的工程扩展与演进中，很难守住其优良特性。”
- **Composition**: Deep engineering navy `#0B192C` closing bookend echoing P01 with subtle translucent `cover_iso_fit.jpg` backdrop + wide dark scrim; upper clean 3-column architectural comparison on refined dark blueprint rules; lower prominent §11 closing quote bar and paper attribution

## Forbidden

- Do not generate or fetch any new external images; reuse only the 5 pre-staged isometric assets (user)
- Do not place dark backdrop boxes behind transparent RGBA isometric slices (user)
- Do not use tiny 10pt body text or high-risk missing-glyph Unicode symbols such as ↗ ↘ ▸ ➔ (user)
