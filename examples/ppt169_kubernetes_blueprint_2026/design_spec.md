<!-- ppt-master-schema: design-spec/v1 -->
# kubernetes_blueprint_v2 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | kubernetes_blueprint_v2 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 13 |
| Primary Language | zh-CN |
| Target Audience | 后端研发工程师、SRE / 平台工程师、云原生架构师与希望从第一性原理掌握 Kubernetes 内部协作机制的技术团队成员 |
| Communication Intent | 系统拆解 Kubernetes 集群从控制平面到工作节点与 Pod 的完整架构脊柱，依次阐明双平面拓扑、控制平面五组件、两阶段调度、声明式调和与工作负载控制器、工作节点内部组件、Pod 生命周期与探针、Service 网络抽象、持久存储三层解耦、生产高可用与 Raft 法定人数、自愈时限与恢复边界，最终收束于统一 API 通信脊柱与五条架构法则 |
| Desired Audience Outcome | 听众能够准确描绘双平面拓扑与 kube-apiserver 唯一读写 etcd 的通信脊柱，区分控制平面与工作节点各组件边界，掌握过滤打分单次调度、Watch-Diff-Act 调和、Pod 探针与 30 秒优雅终止、四类 Service 与 EndpointSlice、PV/PVC/StorageClass/CSI 解耦，并明确分辨自动恢复域与必须依靠 etcd 备份人工恢复的红线 |
| Core Message / Ask / Action | 控制平面做全局决策、工作节点运行 Pod，一切状态流转经由 kube-apiserver 单点写入 etcd，由声明式控制循环持续收敛——理解这条 API 脊柱即掌握 Kubernetes 弹性与可观测性的根源 |
| Delivery Context | 混合技术分享与工程培训：讲师投影讲解为主，同时配套完整中文演讲备注与高精度原生矢量蓝图、原生图表和语义表格，供会后作为架构手册复盘与二次编辑 |
| Artifact Afterlife | 团队内部云原生架构参考蓝图、故障排查定位手册与可直接在 PowerPoint 中二次编辑的原生演示资产 |
| Reading Mode | text |
| Content Strategy | 严格忠于 sources/kubernetes_architecture.md 官方文档事实，零虚构数据；围绕架构脊柱构建递进教学结构、工程蓝图视觉体系与原生动画演示 |
| Design Style | Engineering Blueprint / Cloud-Native Technical Drawing（深蓝工程图纸、精细网格与尺寸标注、等轴测矢量装配、青紫语义高亮、纯原生矢量与数据图表） |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction (full-spectrum native transitions, deterministic Morph pairs, entrance/emphasis/path/exit, interactive trigger_shape) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-10 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 48 px left/right, 40 px top, 36 px bottom |
| Content Area | `x=48..1232 (1184 px)` × `y=40..684 (644 px)` |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional
- **Mode Behavior**: Step-by-step architectural decomposition progressing from macro two-plane separation through Control Plane components, scheduling pipeline, reconciliation and workload controllers, Worker Node internals, Pod lifecycle, Service networking, persistent storage, production HA with Raft quorum, self-healing thresholds and boundaries, unifying into the complete API communication spine and five architectural axioms.
- **Visual style**: custom
- **Visual Style References**: blueprint
- **Visual Style Behavior**: Authentic engineering blueprint and cloud-native technical drawing on deep midnight blueprint paper with subtle drafting gridlines, crisp 1–1.5 px schematic frames, chamfered technical corners, architectural dimension brackets, leader callouts, and isometric hexagonal/cubic component assemblies; flat technical line hierarchy with controlled radial ambient back-glow on hero schematics, clean sans-serif Chinese prose paired with strict ASCII monospace component identifiers, and zero AI bitmap imagery.
- **Theme**: Engineering Blueprint / Cloud-Native Technical Drawing — cross-page architectural blueprint coordinate chrome (top-left monospace drawing index code + top-right sheet number `NN / 13` + faint 40 px drafting grid + corner registration crosshairs + recurring hexagonal Control Plane / cubic Worker Node schematic language) uniting all 13 sheets into one engineering blueprint folio.
- **Tone**: Precise, authoritative, architectural, analytical, restrained yet visually luminous.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | `#070D1A` | Deep blueprint midnight slate canvas background |
| Secondary background | `#0D172B` | Blueprint drafting zone fill and panel backdrop |
| Surface | `#101E36` | Elevated technical node container, table header, and schematic card fill |
| Primary | `#38BDF8` | Blueprint technical cyan — primary schematic linework, API spine, Worker Node wireframe, active flow connectors |
| Accent | `#8B5CF6` | Control Plane royal violet — Control Plane hexagonal prism, etcd consensus core, declarative authority highlights |
| Secondary accent | `#10B981` | Emerald green — healthy Running status, active reconciliation, passing readiness/liveness states, safe HA quorum |
| Warning | `#F59E0B` | Engineering amber — Pending phase, probe gating, backoff/eviction timers, operational caution callouts |
| Negative | `#F43F5E` | Signal coral-rose — Failed phase, SIGKILL termination, lost etcd quorum and non-self-healing manual recovery boundaries |
| Body text | `#F1F5F9` | High-contrast chalk white for primary headings and body prose |
| Secondary text | `#94A3B8` | Technical blueprint slate for subtitles, captions, secondary labels, and footnotes |
| Divider | `#1E3252` | Precision drafting dividers, table borders, and schematic frame hairlines |
| Grid | `#13233D` | Faint 40 px engineering drafting gridlines and registration crosshairs |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Geometric technical sans | Microsoft YaHei | Arial | sans-serif |
| Body | Clean technical sans | Microsoft YaHei | Arial | sans-serif |
| Code | Crisp technical monospace (ASCII only) | Consolas | Consolas | monospace |

- **Title stack**: `Microsoft YaHei, Arial, sans-serif`
- **Body stack**: `Microsoft YaHei, Arial, sans-serif`
- **Code stack**: `Consolas, monospace`
- **Role rationale**: `Code` is dedicated strictly to pure ASCII/Latin technical identifiers (`kube-apiserver`, `etcd`, `SIGTERM`, DNS strings, blueprint drawing numbers `03 / 13`) and never contains Chinese or full-width glyphs.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Cover Title | 56 |
| KPI Hero | 36 |
| Title | 34 |
| Subtitle | 24 |
| Lead | 22 |
| Body | 20 |
| Code | 15 |
| Annotation | 15 |
| Footnote | 12 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: Top-left drawing index header (`NN · SECTION CODE`) and crisp Chinese headline anchor reading entry, followed by the dominant architectural schematic or native chart/table carrying structural proof, resolved by a concise engineering takeaway band or invariant callout at bottom/right.
- **Composition tendency**: Let the architectural schematic own the slide layout — full-canvas layered schematics, asymmetric diagram-plus-table splits, horizontal state-machine pipelines, exploded node cutaways, side-by-side HA topology blueprints paired with calibrated charts, and generous dark blueprint grid breathing room.
- **Cross-page continuity**: Consistent top blueprint coordinate bar (`NN · SECTION` + `NN / 13`), subtle 40 px drafting grid, corner registration marks, and deterministic semantic color coding (violet = Control Plane / etcd, cyan = API Spine / Worker Node / Network, emerald = Healthy / Running / Active, amber = Pending / Probe / Timer, rose = Failure / Redline).
- **Spacing posture**: Variable by page rhythm (`anchor` open monumental framing, `dense` structured precision blueprint schematics with clear breathing alleys, `breathing` expansive unified architectural canvas).
- **Spacing anchors**: page margin `48 px`, block gap `20 px`, column gutter `24 px`, corner radius `6 px`, body leading `1.35`.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2
- **Brand-logo library**: simple-icons

| Icon Path | Suitable Scenarios |
| --- | --- |
| `simple-icons/kubernetes` | Cover emblem, Kubernetes cluster identity, API spine crest |
| `simple-icons/etcd` | etcd distributed KV store nodes and Raft quorum diagrams |
| `simple-icons/containerd` | CRI container runtime layer on Worker Nodes |
| `simple-icons/docker` | Legacy Docker Engine removal callout (v1.24 CRI boundary) |
| `simple-icons/cilium` | eBPF CNI replacement for kube-proxy data plane |
| `simple-icons/prometheus` | Metrics observability stack in production addons |
| `simple-icons/fluentbit` | Log aggregation pipeline in production addons |
| `tabler-outline/broadcast` | kube-apiserver HTTP API front-end and watch broadcast hub |
| `tabler-outline/database` | Persistent state, storage volumes, KV store abstraction |
| `tabler-outline/target` | kube-scheduler node targeting and scoring selection |
| `tabler-outline/refresh` | Reconciliation loop, controller watch-diff-act cycle, restart backoff |
| `tabler-outline/cloud` | cloud-controller-manager and cloud load balancer provisioning |
| `tabler-outline/server-2` | Control plane hosts, worker nodes, multi-AZ cluster hosts |
| `tabler-outline/cpu` | Compute resources (CPU/Memory/GPU) and scheduling resource requests |
| `tabler-outline/network` | Cluster networking, Service virtual IP, CNI mesh |
| `tabler-outline/route` | Traffic routing, kube-proxy iptables/IPVS/nftables, cloud routes |
| `tabler-outline/box` | Single Pod unit, container runtime sandbox |
| `tabler-outline/packages` | Multi-container Pod workloads and ReplicaSet collections |
| `tabler-outline/stack-2` | Stacked HA topology, layered storage abstractions |
| `tabler-outline/heartbeat` | livenessProbe health checks and kube-node-lease heartbeats |
| `tabler-outline/circle-check` | readinessProbe passing, healthy state, Succeeded phase |
| `tabler-outline/rocket` | startupProbe initialization gating and Pod launch |
| `tabler-outline/clock` | Graceful termination 30s grace period, eviction timeout, backoff timers |
| `tabler-outline/player-stop` | preStop hook and SIGTERM graceful shutdown |
| `tabler-outline/bolt` | SIGKILL force termination and high-priority event triggers |
| `tabler-outline/disc` | PersistentVolume (PV) and Block/Filesystem storage media |
| `tabler-outline/plug-connected` | CRI and CSI standardized plugin interface contracts |
| `tabler-outline/shield-check` | Leader election HA guard, self-healing guarantees, admission validation |
| `tabler-outline/alert-triangle` | Non-self-healing redlines, lost etcd quorum, node NotReady warnings |
| `tabler-outline/activity` | Cluster telemetry, metrics-server monitoring, live probe pulse |
| `tabler-outline/terminal` | kubectl CLI client, exec probe execution |
| `tabler-outline/topology-star-3` | Hub-and-spoke API server centrality |
| `tabler-outline/topology-ring` | Raft consensus ring and controller reconciliation loop |
| `tabler-outline/scale` | Raft odd-member quorum balance and workload load balancing |
| `tabler-outline/eye` | Watch streams, observability visibility, API event auditing |
| `tabler-outline/adjustments` | Scheduling scoring rules, StorageClass recipes, controller specs |
| `tabler-outline/arrows-split` | Traffic load-balancing fan-out, EndpointSlice mapping, branching phases |
| `tabler-outline/lock` | ReadWriteOncePod exclusive lock, admission security, backup integrity |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P03 | table | record_table | Structured specification of all five Control Plane components, core responsibilities, and communication/HA boundaries |
| P05 | table | comparison_matrix | Comparison of Kubernetes core and workload controllers (Deployment/ReplicaSet, StatefulSet, DaemonSet, Job, Node/EndpointSlice) by target, Pod identity/replacement semantics, and use case |
| P08 | table | comparison_matrix | Comparison of Service types (ClusterIP, NodePort, LoadBalancer, ExternalName) plus Headless Service by reachability, routing mechanism, and DNS/workload role |
| P10 | chart | grouped_bar_chart | Comparison of etcd Raft member counts (1, 3, 4 even counterexample, 5) against required Quorum and maximum Fault Tolerance nodes |
| P11 | chart | horizontal_bar_chart | Comparison of documented Kubernetes default lifecycle and self-healing timing thresholds (30s graceful termination, 300s backoff cap, 300s node eviction timeout, 600s healthy backoff reset) |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## IX. Content Outline

### Part 1: Macro Architecture & Control Plane

#### Slide 01 - Cover: Kubernetes 集群架构蓝图

- **Audience move**: 将 Kubernetes 从模糊的“容器编排黑盒”切换为清晰可读的双平面工程图纸认知框架。
- **Relationships**: Control Plane (parent/decision authority) → API Spine (link: watch/report) → Worker Nodes 1..3 (membership: data plane execution pool).
- **Composition**: Monumental asymmetric engineering blueprint cover — left-side clean title block with horizontal drafting rule, subtitle, source provenance footer, and technical sheet metadata; right-side multi-layered isometric hexagonal Control Plane prism floating above three isometric cubic Worker Nodes linked by glowing cyan watch/report channels and crowned by the Kubernetes wheel emblem.
- **Cover impact**: Binding hook — “两个平面、一条脊柱：从控制平面到 Pod 的每一层组件与它们如何对话” paired with an elevated isometric blueprint assembly showing Control Plane authority over Worker Nodes.
- **Title**: Kubernetes 集群架构蓝图
- **Core message**: 两个平面、一条脊柱：从控制平面到 Pod 的每一层组件与声明式协作路径。
- **Content**:
  - Top engineering tag: `CLUSTER ARCHITECTURE · KUBERNETES.IO DOCS · BLUEPRINT REV 2.0`
  - Main title: `Kubernetes 集群架构蓝图`
  - Subtitle: `两个平面、一条脊柱：从控制平面到 Pod 的每一层组件与它们如何对话`
  - Right isometric assembly: Control Plane hexagonal core (`kube-apiserver · etcd · kube-scheduler · controller-manager`) connected via `WATCH / REPORT` beams to `node-1`, `node-2`, `node-3` Worker Node cubes housing Pod slots
  - Source footer: `资料来源：kubernetes.io 官方文档（Cluster Architecture / Components / Service / Pod Lifecycle / Persistent Volumes）`
- **Motion suggestion**: Subtle entrance of title block, isometric Control Plane prism, watch/report spine beams, and three Worker Nodes; Control Plane prism acts as the outgoing Morph anchor into Slide 02.

#### Slide 02 - 双平面拓扑与 API 脊柱总览

- **Audience move**: 从整体概念建立硬边界意识——明白控制平面与数据平面绝不直连、生产环境与最小环境的拓扑差异。
- **Relationships**: Control Plane (decision plane) ↔ kube-apiserver (sole spine/link) ↔ Data Plane / Worker Nodes (execution plane); Contrast between Minimal Dev Cluster (1 CP + 1 Worker) and Production HA Cluster (≥3 CP behind LB + odd 3/5 etcd + multi-AZ Worker pool).
- **Composition**: Wide architectural blueprint cross-section — upper Control Plane bay with violet isometric anchor (Morph destination from Slide 01) and API Server gateway bar, central highlighted cyan `kube-apiserver` API Spine bridge, lower Data Plane bay displaying three Worker Node bays (`kubelet` + CRI Runtime + `kube-proxy` + Pods), plus bottom right-aligned topology scale strip comparing Minimal (1+1) vs Production HA (≥3 CP + 3/5 etcd + Multi-AZ).
- **Title**: 双平面架构：决策与执行经由 API 脊柱解耦
- **Core message**: 控制平面保存期望状态并作出调度决策，数据平面运行应用 Pod，所有状态读写唯一经由 kube-apiserver 写入 etcd。
- **Content**:
  - Control Plane zone: 全局决策层 — 调度工作负载、响应集群事件、持久化全部 API 对象的期望状态；包含 `kube-apiserver`、`etcd`、`kube-scheduler`、`kube-controller-manager`、`cloud-controller-manager`（可选）
  - Architectural spine callout: `kube-apiserver` 是整个集群唯一的读写入口，也是唯一直接与 `etcd` 通信的组件
  - Data Plane zone: 工作节点执行池 — 承载真实应用 Pod，每个节点标配 `kubelet`、`容器运行时 (CRI)` 与 `kube-proxy`（可由 eBPF CNI 替代）
  - Cluster sizing contrast: 最小学习集群 = `1` 控制平面主机 + `1` 工作节点；生产高可用集群 = `≥3` 控制平面主机（LB 负载均衡）+ `3 或 5` 奇数 `etcd` 成员 + 跨可用区（Multi-AZ）工作节点池
- **Motion suggestion**: Deterministic Morph transition from Slide 01's Control Plane isometric prism into Slide 02's Control Plane bay; then highlight the central API Spine and reveal Data Plane nodes and Minimal vs Production contrast bar.

#### Slide 03 - 控制平面五组件与中心拓扑

- **Audience move**: 理解控制平面内部并非网状互调，而是“四星绕日”——四个组件只围绕 `kube-apiserver` 工作，`etcd` 只与它通过 gRPC 对话。
- **Relationships**: kube-apiserver (central hub) ↔ gRPC ↔ etcd (state store); kube-apiserver ↔ watch/write ↔ kube-scheduler, kube-controller-manager, cloud-controller-manager (optional); 5 component records mapped to roles and HA mechanics.
- **Composition**: Left 42% refined radial hexagonal blueprint diagram (`kube-apiserver` central hexagon, `etcd` top violet vault linked by solid gRPC line, `kube-scheduler` left and `kube-controller-manager` right via watch beams, `cloud-controller-manager` dashed optional bottom node) plus interactive click-to-inspect `etcd` durability badge; Right 58% clean native semantic specification table (`cp-components-table`).
- **Title**: 控制平面五组件：围绕 API Server 的中心化拓扑
- **Core message**: 四个组件全部围绕 kube-apiserver 运转，etcd 仅接受 API Server 的 gRPC 读写，确保集群状态单一真值与厂商中立。
- **Visualization**: `cp-components-table` — `table/record_table` detailing all 5 Control Plane components (`组件`, `核心职责`, `通信与高可用机制`).
- **Native-ready**: `cp-components-table=yes`
- **Content**:
  - Left hub-and-spoke diagram: `kube-apiserver` (唯一读写 etcd) ↔ `gRPC` ↔ `etcd` (全部集群状态)；`watch` 连接 `kube-scheduler`、`kube-controller-manager`；虚线可选连接 `cloud-controller-manager`（仅云托管）
  - Table row 1: `kube-apiserver` | 暴露 HTTP API，校验与准入控制后持久化对象 | 唯一直接读写 etcd；无状态多实例 + LB 水平扩展
  - Table row 2: `etcd` | 分布式强一致 KV 存储，保存全部集群对象/配置/密钥 | Raft 共识，需奇数成员（3 或 5）；备份是集群命脉
  - Table row 3: `kube-scheduler` | 监听未分配 nodeName 的 Pod，经两阶段挑选最佳节点 | 仅将 Binding 写回 API Server，从不直连工作节点
  - Table row 4: `kube-controller-manager` | 单二进制运行多逻辑控制器，持续执行 watch→diff→act | 多副本部署，通过 Leader 选举保持单活执行
  - Table row 5: `cloud-controller-manager` | 封装云厂商 Node/Route/Service 逻辑（可选，仅云托管） | 让核心 Kubernetes 保持厂商中立，本地/裸金属无需部署
  - Interactive inspection callout (trigger_shape): 点击 `etcd` 核心节点高亮关键运维铁律——丢失 etcd 法定人数即丢失整个集群，持续快照备份不可省略
- **Motion suggestion**: Deterministic Morph transition carrying the `kube-apiserver` hub emblem from Slide 02 into Slide 03's radial center; reveal hub connections and table, emphasize `kube-apiserver` spine, plus interactive click trigger on the etcd badge revealing the operational durability alert.

### Part 2: Scheduling, Reconciliation & Worker Execution

#### Slide 04 - 调度流水线：过滤、打分与单次绑定

- **Audience move**: 破除“调度器直接去节点启动容器”的误解，掌握 Filtering → Scoring → Bind 写回的两阶段流水线及“Pod 一生只调度一次”的不变量。
- **Relationships**: Unscheduled Pod (`nodeName: ""`) → Phase 1 Filtering (feasible subset) → Phase 2 Scoring (rank & pick top score) → API Server Binding write-back → Target kubelet watch & start (ordered sequence).
- **Composition**: Left-to-right architectural pipeline blueprint across upper two-thirds — 4 connected technical drafting stages with geometric node-filter funnel indicators (4 candidate nodes → 2 feasible → 1 top-scored winner) and an animated Pod binding packet traveling cleanly above the stage track; bottom dual-strip invariant bar contrasting “调度器只写回 Binding，不直连节点” with “Pod 一生只调度一次：失败由控制器以新 UID 替换重建”.
- **Title**: kube-scheduler 两阶段调度流水线
- **Core message**: 调度器先以硬约束过滤可行节点、再以统一规则打分择优，最后只把绑定决策写回 API Server，绝不直接联系工作节点。
- **Content**:
  - Trigger input: `Unscheduled Pod`（API Server 中 `spec.nodeName` 为空的新建 Pod）
  - Stage 1 Filtering（过滤阶段 — 筛选可行节点）: 检查 CPU / 内存 / GPU 资源请求；校验软硬件与策略约束、亲和与反亲和规则、污点（Taints）与容忍（Tolerations）、拓扑分布与数据局部性；任一硬条件不满足即淘汰
  - Stage 2 Scoring（打分阶段 — 排序择优）: 对全部可行节点运行统一打分插件，综合均衡负载与工作负载干扰最小化，选出总分最高的目标节点
  - Stage 3 Binding Write-back（绑定写回 — API 闭环）: 仅将 `Pod → Node` 绑定结果写回 `kube-apiserver`；目标节点的 `kubelet` 通过 watch 感知后拉起容器
  - Key Invariant 1: 调度器与工作节点零直连，保持控制平面完全解耦
  - Key Invariant 2: 每个 Pod 一生仅调度一次；Pod 失败后由 Deployment / StatefulSet / Job 创建带新 UID 的替代 Pod，重新走完整调度流程
- **Motion suggestion**: Wipe-in pipeline stages sequentially, then animate a dedicated Pod-binding packet along a physically safe horizontal `path_right` track across the open lane above the pipeline stages (verified OOB=False and zero text collision) before pulsing the Binding write-back node.

#### Slide 05 - 声明式调和循环与工作负载控制器

- **Audience move**: 掌握 Kubernetes 声明式自愈的统一发动机（Watch → Diff → Act）以及五大核心/工作负载控制器各自维护的对象语义。
- **Relationships**: Watch (API events) → Diff (Desired spec vs Actual status) → Act (API mutation) → Watch (closed cycle), guarded by Leader Election; 5 controller classes compared across target, Pod identity/replacement, and use case.
- **Composition**: Left 38% precision circular blueprint schematic of the 3-step `Watch → Diff → Act` reconciliation loop with `spec vs status` differential gauge in center and `Leader Election (Active / Standby)` HA lock footer; Right 62% native semantic comparison matrix (`workload-controllers-table`) comparing Workload and Core Controllers.
- **Title**: 声明式调和循环与工作负载控制器矩阵
- **Core message**: 所有控制器共享永不停歇的 Watch → Diff → Act 调和循环，通过 Leader 选举保活，并以差异化副本语义驱动无状态、有状态与批处理负载。
- **Visualization**: `workload-controllers-table` — `table/comparison_matrix` comparing `Deployment / ReplicaSet`, `StatefulSet`, `DaemonSet`, `Job`, and `Node / EndpointSlice / SA`.
- **Native-ready**: `workload-controllers-table=yes`
- **Content**:
  - Left reconciliation loop:
    - `1. WATCH`: 通过 `kube-apiserver` 持续监听目标资源（Pod / Node / Service）事件流
    - `2. DIFF`: 比对声明式期望状态（`spec`）与集群实际运行状态（`status`）的偏差
    - `3. ACT`: 通过 API Server 创建/替换 Pod、更新端点或标记节点状态，随即重返监听
    - HA Guard: `Leader 选举` — 多副本部署，但同一时刻仅 Active 副本执行写操作，避免脑裂
  - Right controller matrix:
    - `Deployment / ReplicaSet` | 维持无状态应用期望副本数与滚动替换 | Pod 无固定身份，失败或升级时以新 UID 替换 | Web 服务、API 微服务
    - `StatefulSet` | 管理有状态副本拓扑、有序启停与稳定网络标识 | 配合 Headless Service 与独立 PVC 保持稳定主机名 | 数据库、分布式存储、消息队列
    - `DaemonSet` | 确保每个匹配节点运行且仅运行一个 Pod 副本 | 随节点加入/退出自动调度或清理 | 日志采集、监控 Agent、CNI 插件
    - `Job` | 驱动有限次数任务运行至全部容器退出码 0 | 失败按策略重建 Pod 直至完成，成功后不再重启 | 批处理计算、数据迁移、定时任务
    - `Node / EndpointSlice / SA` | 基础设施内核控制器：节点健康、服务映射与默认身份 | 维护节点状态、Service→Pod IP 映射、命名空间凭证 | 集群基础自愈与网络服务发现
- **Motion suggestion**: Sequential reveal of the 3 reconciliation arc segments (`Watch → Diff → Act`), emphasis pulse on the central `spec ≠ status` differential hub, followed by smooth entrance of the Workload Controller comparison table.

#### Slide 06 - 工作节点内部解剖：kubelet、运行时与数据面

- **Audience move**: 建立单台工作节点的清晰内部剖面图——知道只有 `kubelet` 和控制平面通信，CRI 将容器运行时解耦，而 `kube-proxy` 可选且可被 eBPF CNI 整体替代。
- **Relationships**: kube-apiserver (external upstream) ↔ kubelet (node agent) → CRI Contract (link) → Container Runtime (containerd / CRI-O) → Running Pods; kube-proxy (iptables/IPVS/nftables or eBPF CNI replacement) → Service VIP to Pod IP routing (parallel node pillars).
- **Composition**: Architectural blueprint cutaway of one Worker Node frame (`WORKER NODE BOUNDARY`) divided into an upper API-server watch/heartbeat umbilical line feeding three distinct vertical engineering bays: Left bay `kubelet` (with Lease heartbeat & `restartPolicy` badges), Center bay `CRI 标准契约` bridging to `containerd / CRI-O` (with crisp v1.24 Docker removal engineering note) and active Pod sandbox container cutaway, Right bay `kube-proxy` network data-plane stack comparing `iptables / IPVS / nftables / eBPF (Cilium·Calico)` vs deprecated `userspace`.
- **Title**: 工作节点内部解剖：三大组件与标准接口契约
- **Core message**: 工作节点由 kubelet、CRI 容器运行时与 kube-proxy 并列协作；其中仅 kubelet 持续与 API Server 对话，CRI 与 CNI 契约确保底层可插拔。
- **Content**:
  - Pillar 1 — `kubelet`（节点代理，唯一与 API Server 交换状态）:
    - 监听分配至本节点的 PodSpec，指挥运行时启停容器并回报节点/Pod 状态
    - 执行存活/就绪/启动健康探针；按 `restartPolicy`（`Always` / `OnFailure` / `Never`）拉起退出容器
    - 通过 `kube-node-lease` 命名空间的 `Lease` 对象向控制平面发送轻量心跳
  - Pillar 2 — `Container Runtime`（通过 CRI 契约运行容器）:
    - **CRI（Container Runtime Interface）** 标准化 `kubelet` 与运行时接口
    - 主流实现：`containerd`、`CRI-O` 及任何符合 CRI 规范的运行时
    - 重要演进：自 Kubernetes `v1.24` 起移除对 `Docker Engine` 的内置直接支持（面向契约而非特定产品）
  - Pillar 3 — `kube-proxy`（可选，实现节点级 Service 转发）:
    - 维护网络规则，将 Service 虚拟 IP 映射至后端 Pod IP
    - 数据面后端：`iptables`（默认，低 CPU 开销）、`IPVS`（内核 L4 均衡，适合超大规模 Service）、`nftables`（现代 netfilter 框架）；旧 `userspace` 模式已废弃
    - 可选替代：`Cilium`、`Calico-eBPF` 等 eBPF CNI 插件可整体替代 `kube-proxy`
- **Motion suggestion**: Entrance of Worker Node blueprint frame, downward `path_down` signal pulse along the open API-to-kubelet umbilical shaft, then staggered reveal of the CRI runtime bay and kube-proxy data-plane bay.

#### Slide 07 - Pod 生命周期、探针与优雅终止

- **Audience move**: 彻底区分 Pod Phase 与容器状态、三类探针的不同处置动作（重启 vs 摘流量 vs 屏蔽），以及 30 秒优雅终止流水线中 `preStop` 与 `SIGTERM` 的工程职责。
- **Relationships**: Pending → Running → Succeeded / Failed (ordered branching state machine) + Unknown (isolated unreachable state); startupProbe gates livenessProbe & readinessProbe; 5-step graceful termination sequence (`Marked Deleted → preStop → SIGTERM → 30s Grace Wait → SIGKILL`).
- **Composition**: Upper 38% horizontal engineering chevron state machine (`Pending → Running` branching to emerald `Succeeded` and rose `Failed`, with dashed isolated `Unknown` node box on far right and container-state bar `Waiting / Running / Terminated` beneath); Lower 56% split into two drafting bays — Left bay: 3 kubelet Probes stacked with clear action arrows (`失败 → 重启容器` / `失败 → 移除端点不重启` / `初始化完成前屏蔽前两者`) + 4 probe methods chip (`exec / httpGet / tcpSocket / grpc`); Right bay: 5-step vertical Graceful Termination sequence (`default 30s`) ending in rose `SIGKILL` warning.
- **Title**: Pod 的一生：阶段流转、三类探针与优雅终止
- **Core message**: Pod 是共享网络与存储卷的最小可部署单元；就绪探针控流量、存活探针控重启，业务清理必须落在 preStop 与 SIGTERM 而非等待 SIGKILL。
- **Content**:
  - Top Phase Machine:
    - `Pending`: API 已接受，容器尚未全部就绪（等待调度或拉取镜像）
    - `Running`: 已绑定节点，至少 1 个容器处于启动/运行/重启中
    - `Succeeded`: 全部容器以退出码 `0` 终止，不会再重启
    - `Failed`: 全部容器已退出，且至少 1 个非零退出码
    - `Unknown`: API Server 无法联系承载该 Pod 的节点
    - Container independent states: 每个容器独立追踪 `Waiting / Running / Terminated`
  - Bottom-Left Probes（由 `kubelet` 执行）:
    - `startupProbe`: 慢启动应用初始化完成前，屏蔽存活与就绪探针
    - `livenessProbe`: 失败 → `kubelet` 直接重启该容器
    - `readinessProbe`: 失败 → 从 Service 端点摘除流量，**不重启**容器
    - 探测方式：`exec`（执行命令）/ `httpGet` / `tcpSocket` / `grpc`
  - Bottom-Right Graceful Termination（默认宽限 `30s`）:
    - `01` API Server 将 Pod 标记为待删除（Terminating）
    - `02` 容器内执行 `preStop` 钩子（若已定义）
    - `03` 向容器主进程发送 `SIGTERM` 信号
    - `04` 最多等待 `terminationGracePeriodSeconds`（默认 30s）自行退出
    - `05` 仍存活 → 强制发送 `SIGKILL` 立即终止
- **Motion suggestion**: Progressive reveal of Phase chevrons (`Pending → Running → Succeeded/Failed`), dimmed/pulsed highlight on `Failed` + `after_effect: dim` demonstration on a terminating Pod container token ending with `exit_fade` at step 05 `SIGKILL`.

### Part 3: Networking, Storage & Production Resilience

#### Slide 08 - Service 网络抽象、EndpointSlice 与 DNS

- **Audience move**: 理清 `LoadBalancer → NodePort → ClusterIP` 的逐层嵌套依赖与 `ExternalName` / `Headless` 的独立定位，并明白 `EndpointSlice`（v1.21+）与 `CoreDNS` 如何粘合易变的 Pod IP。
- **Relationships**: LoadBalancer → NodePort (30000–32767) → ClusterIP → EndpointSlice (v1.21+) → Dynamic Pod IPs (layered traffic parent/link chain); ExternalName (DNS CNAME bypass); Headless (`clusterIP: None`) → Direct Pod DNS A-records for StatefulSet; 5 Service patterns compared in semantic table.
- **Composition**: Left 46% multi-tier blueprint traffic schematic showing concentric/stacked exposure layers (`External LB` → `NodePort 30000–32767` → `ClusterIP VIP` → `EndpointSlice` fan-out to changing Pods) plus a dedicated CoreDNS FQDN box (`<svc>.<namespace>.svc.cluster.local`) and interactive click trigger button to reveal Headless DNS direct Pod A-record mechanics; Right 54% native semantic comparison table (`service-types-table`).
- **Title**: Service 网络抽象：稳定虚拟入口与服务发现
- **Core message**: Service 在动态生灭的 Pod 前构建稳定虚拟 IP 与 DNS 名称，由 EndpointSlice 持续追踪后端映射，CoreDNS 统一集群内域名解析。
- **Visualization**: `service-types-table` — `table/comparison_matrix` comparing `ClusterIP`, `NodePort`, `LoadBalancer`, `ExternalName`, and `Headless (None)`.
- **Native-ready**: `service-types-table=yes`
- **Content**:
  - Left layered traffic blueprint:
    - 逐层封装链路：`LoadBalancer`（云控制器供给外部 LB）→ `NodePort`（所有节点开放 `30000–32767` 静态端口）→ `ClusterIP`（Service CIDR 虚拟 IP）→ `EndpointSlice`（自 `v1.21` 替代旧 `Endpoints`，控制器随 Pod 增减实时重建）→ 后端 `Pod IP`
    - 必选集群 DNS（`CoreDNS`）：每个 Service 均可通过 `<svc>.<namespace>.svc.cluster.local` 完整解析
    - Interactive inspection callout (trigger_shape): 点击 `Headless Service` 检验标签展示详情——设置 `clusterIP: None` 不分配虚拟 IP，由 DNS 直接返回各 Pod IP 的 A 记录，供 `StatefulSet` 维持稳定副本域名
  - Right comparison table:
    - `ClusterIP`（默认） | 仅集群内部可达 | Service CIDR 虚拟 IP + kube-proxy 规则转发 | 内部微服务互调
    - `NodePort` | 任意节点 IP + 静态端口 | 每节点监听 `30000–32767` 并路由至 ClusterIP | 裸金属暴露/开发调试
    - `LoadBalancer` | 公网/外部云负载均衡 | `cloud-controller-manager` 创建云 LB 指向 NodePort | 云托管生产入口
    - `ExternalName` | 外部域名别名 | API 返回 DNS `CNAME` 记录，不经 kube-proxy 代理 | 接入外部托管服务
    - `Headless (None)` | 集群内直连各 Pod | `clusterIP: None`，DNS 直接返回后端 Pod IP 列表 | StatefulSet 有状态集群
- **Motion suggestion**: Cascade reveal of traffic layers from external LoadBalancer down through NodePort, ClusterIP, and EndpointSlice; reveal Service comparison matrix; interactive click trigger (`trigger_shape`) on Headless badge revealing the Headless DNS resolution callout panel cleanly in its reserved non-overlapping blueprint bay.

#### Slide 09 - 持久存储三层解耦与 CSI 插件体系

- **Audience move**: 区分 PVC（请求）、PV（实体）、StorageClass（配方）三类对象的生命周期与作用域，纠正把 RWO/RWX 误解为“Pod 数量”的常见盲区。
- **Relationships**: Pod (uses) → PVC (namespaced claim) ↔ binds ↔ PV (cluster-scoped entity) ← dynamically provisioned by ← StorageClass (admin recipe) → CSI Driver Contract → Storage Backends (Cloud Block / NFS / Ceph); 4 Access Modes (`RWO / ROX / RWX / RWOP`) contrasted by Node vs Pod scope; Reclaim Policies & Volume Modes.
- **Composition**: Upper 46% crisp horizontal 4-stage architectural blueprint schematic (`Pod` → `PVC [命名空间级]` ↔ `PV [集群级]` ← `StorageClass [动态配方]` → `CSI 契约` → `云块存储 / NFS / Ceph`), annotated with scope tags and deprecated in-tree plugin callout; Lower 48% divided into Left 62% 2×2 engineering blueprint matrix of the 4 Access Modes (`RWO / ROX / RWX / RWOP`, highlighting `Once/Many = 节点维度` vs `RWOP = 单 Pod 独占`) and Right 34% vertical specification panel for Reclaim Policies (`Retain` / `Delete` / `Recycle 已废弃`) and Volume Modes (`Filesystem 默认目录挂载` vs `Block 裸块设备`).
- **Title**: 持久存储体系：请求、实体、配方三层解耦
- **Core message**: Kubernetes 将存储拆分为 PVC 请求、PV 实体与 StorageClass 供给配方，经由统一 CSI 契约对接后端；访问模式中的 Once/Many 默认衡量节点数而非 Pod 数。
- **Content**:
  - Top 3-resource + CSI pipeline:
    - `PVC (PersistentVolumeClaim)`: 命名空间级资源，由应用 Pod 声明所需容量与访问模式
    - `PV (PersistentVolume)`: 集群级资源，代表已供给且拥有独立生命周期的存储实体
    - `StorageClass`: 管理员定义的动态供给配方，按 PVC 请求自动创建对应 PV
    - `CSI (Container Storage Interface)`: 现代统一存储插件标准，云块存储、NFS、Ceph 均通过 CSI 驱动接入（旧树内插件已废弃）
  - Bottom-Left 4 Access Modes（区分节点与 Pod 维度）:
    - `RWO (ReadWriteOnce)`: 单节点可读写（同一节点多 Pod 可共享）
    - `ROX (ReadOnlyMany)`: 多节点只读挂载
    - `RWX (ReadWriteMany)`: 多节点同时读写挂载
    - `RWOP (ReadWriteOncePod)`: 仅单个 Pod 独占读写（严格单 Pod 锁）
  - Bottom-Right Policy & Volume Mode Spec:
    - 回收策略（PVC 删除后处理 PV）：`Retain`（保留数据人工清理）/ `Delete`（同步删除底层存储）/ `Recycle`（已废弃）
    - 卷模式：`Filesystem`（默认，挂载为文件系统目录）vs `Block`（直接暴露为裸块设备）
- **Motion suggestion**: Directional `wipe` revealing the `Pod → PVC → PV ← StorageClass → CSI` binding chain, then synchronized staggered entrance of the 4 Access Mode blueprint blocks with amber highlight emphasis on `RWOP` to reinforce the Node-vs-Pod distinction.

#### Slide 10 - 生产高可用：堆叠式、外置式与 Raft 法定人数

- **Audience move**: 能够依据运维复杂度与故障域隔离诉求在 Stacked（堆叠式）与 External（外置式）拓扑间作架构选型，并用 Raft 法定人数数学直观理解为何生产环境必须使用 3 或 5 个奇数 etcd 成员。
- **Relationships**: Stacked Topology vs External etcd Topology (contrast across failure domain & host count); etcd Member Count (`1 / 3 / 4(偶数) / 5`) → Quorum (`1 / 2 / 3 / 3`) & Max Fault Tolerance (`0 / 1 / 1 / 2`) (value-driven grouped bar comparison).
- **Composition**: Left 50% two stacked architectural blueprint schematics comparing **Stacked 堆叠式** (3 Control Plane hosts each co-locating `kube-apiserver` + `etcd` behind LB, shared failure domain, simpler hardware) vs **External 外置式** (3 Control Plane hosts + 3 dedicated `etcd` hosts, isolated failure domain, higher hardware cost), anchored by a Multi-AZ cross-zone deployment strip; Right 46% calibrated **0.0 px native grouped bar chart** (`raft-quorum-chart`) plotting `法定人数 (Quorum)` vs `最大容错故障节点数 (Fault Tolerance)` across `1 / 3 / 4(偶数反例) / 5` etcd members, exposing why 4 members adds cost with zero extra fault tolerance over 3!
- **Title**: 生产高可用拓扑与 etcd Raft 法定人数
- **Core message**: 堆叠式与外置式的唯一核心差异在于 etcd 是否独立部署；Raft 共识决定了 4 节点与 3 节点容错能力完全相同，生产必须部署 3 或 5 个奇数成员并跨可用区分布。
- **Visualization**: `raft-quorum-chart` — `chart/grouped_bar_chart` comparing `法定人数 Quorum` (`1, 2, 3, 3`) and `最大容错节点 Fault Tolerance` (`0, 1, 1, 2`) across `1 成员 (最小)`, `3 成员 (生产标准)`, `4 成员 (偶数反例)`, `5 成员 (高容错)`.
- **Native-ready**: `raft-quorum-chart=yes`
- **Content**:
  - Left Top — `Stacked 堆叠式拓扑`: 每台控制平面主机同机运行 `kube-apiserver` 与 1 个 `etcd` 成员；硬件更少、部署更简，但单机宕机同时损失 API 与存储成员
  - Left Bottom — `External 外置式拓扑`: `etcd` 部署于独立专用主机集群；`apiserver` 与 `etcd` 故障域彻底解耦、隔离性更强，但需要更多主机资源
  - Multi-AZ baseline: 控制平面与工作节点跨可用区（Multi-AZ）分散部署，单可用区故障集群仍保持可用；`apiserver` 经 LB 水平扩展，`scheduler` / `controller-manager` 经 Leader 选举保活
  - Right Native Chart (`raft-quorum-chart`, 0.0 px calibrated):
    - 1 成员（最小学习）：Quorum = 1，容错 = 0
    - 3 成员（生产标准）：Quorum = 2，容错 = 1
    - 4 成员（偶数反例）：Quorum = 3，容错 = 1（多花 1 台主机却未增加任何容错！）
    - 5 成员（高容错生产）：Quorum = 3，容错 = 2
- **Motion suggestion**: Split-compare reveal of Stacked vs External topology frames, followed by entrance of the calibrated Raft Quorum grouped bar chart and focal `emphasis_pulse` on the key takeaway badge explaining why odd members (3 or 5) dominate production.

#### Slide 11 - 自愈机制、关键时限与故障恢复边界

- **Audience move**: 既看清 Kubernetes 默认自愈链路的真实时间尺度和自愈动作，又牢记系统绝不自动恢复的两条硬红线以及生产必备可观测性组件。
- **Relationships**: 4 documented Kubernetes timing thresholds (30s / 300s / 300s / 600s, value-driven horizontal bar chart); Auto-Recovery Domain (4 failure modes) contrasted against Non-Self-Healing Manual Boundary (2 redlines); Live Pod crash→evict→replace demonstration; Production observability stack (4 addons).
- **Composition**: Left 50% top calibrated **0.0 px native horizontal bar chart** (`recovery-timers-chart`) comparing the 4 official default timing thresholds (`优雅终止宽限 30s`, `崩溃退避上限 300s`, `节点驱逐超时 300s`, `退避健康重置 600s`), paired underneath with a compact blueprint **Pod 崩溃自愈演示槽** showing a failed Pod (`uid-a1`, coral) exiting and being replaced by a healthy new Pod (`uid-b2`, emerald) via controller reconcile; Right 46% sharp binary split — upper emerald **自动恢复域** (4 failure modes) vs middle rose **非自愈红线** (`etcd 失法定人数` / `API Server 失联`) + bottom compact **生产可观测性插件带** (`CoreDNS` · `metrics-server + Prometheus` · `Fluent Bit / Fluentd` · `Dashboard`).
- **Title**: 自愈机制、默认时限与不可恢复红线
- **Core message**: 只要仍有控制器能经由 API Server 观察偏差并采取动作，集群就能自动收敛；一旦 etcd 丧失法定人数或 API Server 失联，自愈即终止，必须依靠备份与人工介入。
- **Visualization**: `recovery-timers-chart` — `chart/horizontal_bar_chart` plotting exact documented defaults from `kubernetes_architecture.md`: `Pod 优雅终止宽限 (30s)`, `容器崩溃退避上限 (300s)`, `节点 NotReady 驱逐超时 (300s)`, `退避健康重置周期 (600s)`.
- **Native-ready**: `recovery-timers-chart=yes`
- **Content**:
  - Left Top Native Chart (`recovery-timers-chart`, 0.0 px calibrated, unit: 秒):
    - `Pod 优雅终止宽限 (terminationGracePeriodSeconds)`: `30` 秒
    - `容器崩溃指数退避上限 (100ms 起始倍增)`: `300` 秒（5 分钟）
    - `节点 NotReady 驱逐等待 (pod-eviction-timeout)`: `300` 秒（5 分钟）
    - `退避计时器健康重置周期`: `600` 秒（10 分钟健康运行后清零）
  - Left Bottom Self-Healing Visual Demo: 故障 Pod（旧 UID）被控制器标记移除 → 创建健康替代 Pod（新 UID）重新调度
  - Right Top — 自动恢复域（控制器在线闭环）:
    - 容器崩溃 → `kubelet` 按 `restartPolicy` 指数退避重启（`100ms → 5min`，健康 `10min` 重置）
    - Pod 失败 → 工作负载控制器以新 UID 创建替代 Pod
    - 节点宕机 → Node 控制器标为 `NotReady`，超时 `5min` 后标记删除并在他节点重建
    - 负载失衡 → `kube-scheduler` 将新 Pod 优先调度至低负载节点
  - Right Middle — 非自愈红线（需人工/备份介入）:
    - `etcd 丧失法定人数`: 集群状态丢失，必须从快照备份手动恢复
    - `API Server 失联`: 无法作出任何新调度或自愈决策，存量负载暂继续运行直至 `kubelet` watch 超时
  - Right Bottom — 生产可观测性插件栈: `CoreDNS`（必选 DNS）· `metrics-server + Prometheus`（指标）· `Fluent Bit / Fluentd`（日志汇聚）· `Dashboard`（可选 Web UI）
- **Motion suggestion**: Reveal timing thresholds chart and binary recovery panels, then run the signature self-healing choreography inside the Pod demo bay: coral failed Pod (`pod-failed-old`) executes `emphasis_teeter` → `exit_fade`, followed immediately by emerald replacement Pod (`pod-healthy-new`) executing `entrance_zoom`!

### Part 4: Unified Spine & Architectural Axioms

#### Slide 12 - 全景通信脊柱：一切状态皆为 API 事件

- **Audience move**: 将前 11 页拆解的全部组件重新装配回一张宏观通信全景图，一目了然地看到“所有控制面与数据面路径均经由 `kube-apiserver` 收敛”。
- **Relationships**: kubectl / Clients —HTTPS→ kube-apiserver ◄—gRPC—► etcd (3/5 Raft); kube-apiserver ◄—watch/report—► Control Plane (scheduler, controller-manager, cloud-controller-manager); kube-apiserver ◄—watch/report—► Worker Nodes (kubelet 1..N → CRI Runtime + kube-proxy) (complete architectural spine).
- **Composition**: Expansive `breathing` full-canvas blueprint master schematic arranged cleanly in 4 horizontal architectural tiers joined by crisp orthogonal cyan/violet conduit lines with protocol badges (`HTTPS`, `gRPC`, `WATCH / REPORT`, `CRI / CNI`) and open blueprint lanes allowing an animated API Event telemetry pulse to travel vertically/horizontally along the spine without colliding with any text!
- **Title**: 全景通信脊柱：零直连、全事件化的架构根基
- **Core message**: 没有任何控制器直接调用另一个控制器，也没有普通组件绕过 API Server 读写 etcd——每一次状态跃迁皆为可审计的 API 事件。
- **Content**:
  - Tier 1 (External Entry & Persistence): `kubectl / Clients` —`HTTPS`→ **`kube-apiserver`（集群唯一脊柱中枢）** ◄—`gRPC`—► `etcd (3 / 5 奇数 Raft 集群)`
  - Tier 2 (Control Plane Watchers — 均通过 API Server 监听与写回): `kube-scheduler` · `kube-controller-manager` · `cloud-controller-manager`（可选）
  - Tier 3 (Worker Node Agents — Watch 调度结果并上报心跳与状态): `kubelet (Node 1)` · `kubelet (Node 2)` · `kubelet (Node N)`
  - Tier 4 (Local Execution Plane — 节点内驱动运行时与网络转发): `CRI Container Runtime (containerd / CRI-O)` + `kube-proxy / eBPF CNI`
  - Bottom Architectural Axiom Strip: 无组件间直连耦合 → 任意组件可插拔（CRI / CSI / CNI / CCM）+ 每次状态变更天然可观测、可审计
- **Motion suggestion**: Progressive top-to-bottom reveal of the 4 communication tiers, focal `emphasis_pulse` on `kube-apiserver`, plus a physically safe `path_down` API event signal packet gliding smoothly down the dedicated open vertical spine conduit (zero text collision, OOB=False); the central `kube-apiserver` crest acts as the outgoing Morph anchor into Slide 13.

#### Slide 13 - 架构设计五条黄金法则

- **Audience move**: 用五条可直接指导生产架构评审与故障排查的硬法则收束全篇，让听众带走清晰、稳固的心智模型。
- **Relationships**: 5 parallel architectural axioms ordered from macro topology → API spine → scheduling/reconciliation → networking/storage decoupling → HA & self-healing boundary, unified around the Kubernetes blueprint crest.
- **Composition**: Monumental `anchor` closing blueprint sheet — Left vertical architectural seal column housing the Morphed Kubernetes blueprint crest (continuing from Slide 12) + `5 AXIOMS` monumental index block and official docs provenance; Right stacked 5 precision blueprint specification bands numbered `01`–`05` with distinct semantic accent indicators (cyan, violet, emerald, cyan, rose) and generous blueprint breathing space.
- **Closing impact**: Binding takeaway — 五条可直接落地的 Kubernetes 生产架构心智法则（双平面与三节点底线 · API 唯一脊柱 · 单次调度与永续调和 · 网络稳定入口与存储三层解耦 · 自愈边界与 etcd 备份命脉）。
- **Title**: 架构总览：五条工程黄金法则
- **Core message**: 掌握双平面边界、API 唯一脊柱、声明式调和、网络存储解耦与自愈红线，便能驾驭任何规模的 Kubernetes 集群。
- **Content**:
  - `01 双平面与生产底线` — 控制平面做决策、工作节点跑 Pod；生产集群至少部署 3 台控制平面主机并跨可用区分布
  - `02 唯一通信脊柱` — 一切状态读写经由 `kube-apiserver`，仅它通过 gRPC 直接读写 `etcd`；无控制器间直连
  - `03 单次调度 · 永续调和` — `kube-scheduler` 对每个 Pod 仅调度一次；控制器以 `Watch → Diff → Act` 用新 UID 替换重建并收敛状态
  - `04 网络稳定 · 存储解耦` — Service + EndpointSlice + CoreDNS 为动态 Pod 提供稳定入口；PVC / PV / StorageClass + CSI 彻底解耦存储供给
  - `05 自愈有界 · 备份为纲` — 奇数 `etcd`（3 或 5）与多副本控制平面抵御常见故障，但丧失法定人数后唯一生路是可靠快照备份
  - Footer provenance: `Kubernetes Cluster Architecture Blueprint · Source: kubernetes.io Official Docs`
- **Motion suggestion**: Deterministic Morph transition smoothly carrying the Kubernetes API Spine crest from Slide 12 into Slide 13's left architectural seal column, followed by crisp sequential reveal of Axioms `01`–`05` and subtle final emphasis on Axiom `05`.

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/` (`01_cover.md` through `13_takeaways.md`, unified source in `notes/total.md`)
- **Content**: Full Chinese technical presenter narration grounded strictly in `sources/kubernetes_architecture.md` and each final slide's rendered schematics, charts, tables, and callouts — clear, authoritative, explanatory instructional voice with smooth transitions between consecutive slides.
- **Total duration**: 20–25 minutes (~1.5–2 minutes per slide)
- **Notes style**: instructional technical briefing (define before use, pinpoint architectural invariants, smoothly signpost next slide)
- **Presentation purpose**: 系统拆解 Kubernetes 集群从控制平面到工作节点与 Pod 的完整架构脊柱，阐明声明式调和、调度流水线、网络存储解耦、高可用法定人数与自愈边界
