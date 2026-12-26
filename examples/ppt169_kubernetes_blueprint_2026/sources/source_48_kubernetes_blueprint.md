# Kubernetes 集群架构蓝图：从控制平面到 Pod 的每一层组件与协作路径

> **文档定位**：16:9 宽屏中文工程蓝图技术详解（13 页，Guided Mode，零图片——100% 纯原生 DrawingML 矢量架构图、原生图表与语义表格）。全部架构事实依据 Kubernetes 官方核心文档（`kubernetes.io`：Cluster Architecture / Components / Service / Pod Lifecycle / Persistent Volumes）。

---

## 1. 总纲与双平面架构（Control Plane vs. Worker Nodes）

- **核心论点**：两个平面、一条脊柱——控制平面负责全局决策与保存期望状态，数据平面（工作节点）负责运行应用 Pod，两平面**绝不直连**，全部状态读写严格经由中央 **`kube-apiserver`** 通信脊柱，且**唯有 `kube-apiserver` 通过 gRPC 直接读写 `etcd`**。
- **组成规模**：**5 大控制组件** + **3 类节点组件** + **1 条唯一 API 脊柱**。
- **最小验证 vs 生产高可用底线**：
  - **最小学习与验证环境（1 + 1）**：1 台控制平面主机 + 1 台工作节点；无控制平面冗余，单机故障即中断集群决策。
  - **生产级高可用底线**：**≥ 3 台**控制平面主机（API Server 置于负载均衡后）、**3 或 5 个奇数 `etcd` 成员**（Raft 共识法定人数防脑裂）、**跨可用区（Multi-AZ）**分布控制平面与工作节点，单可用区宕机仍可正常调度。

---

## 2. 控制平面五组件：围绕 API Server 的中心化拓扑

| 控制平面组件 | 核心职责 | 通信路径与高可用机制 |
|---|---|---|
| `kube-apiserver` | 暴露 HTTP API，完成请求校验与准入控制后持久化对象 | **唯一直接读写 `etcd`**；无状态，支持多实例加负载均衡水平扩展 |
| `etcd` | 分布式强一致 KV 存储，保存全部集群对象、配置与密钥 | Raft 共识需 **3 或 5 奇数成员**；支持堆叠或外置拓扑 |
| `kube-scheduler` | 监听未分配 `nodeName` 的 Pod，经两阶段挑出最佳节点 | 只把 `Binding` 写回 API Server，从不直接联系工作节点 |
| `kube-controller-manager` | 单二进制运行多个逻辑控制器，持续执行 `watch → diff → act` | 多副本部署，通过 **Leader 选举**保证同一时刻仅 1 个活跃实例 |
| `cloud-controller-manager` | **可选 · 仅云托管启用**，封装云厂商 Node / Route / Service 逻辑 | 使核心二进制保持厂商中立，本地与裸金属环境无需部署 |

- **运维红线**：丢失 `etcd` 法定人数即丢失整个集群状态，**持续快照备份**是生产级运维不可省略的命脉。

---

## 3. 调度流水线（`kube-scheduler`）：过滤 → 打分 → 绑定写回

- **00 · 待调度 Pod**：调度器通过 API Server 持续 Watch `nodeName: ""` 的 Pending Pod。
- **01 · Filtering（硬条件过滤）**：淘汰任一硬条件不满足的候选节点——检查 CPU/内存/GPU 资源请求、软硬件与安全策略、亲和/反亲和（Affinity / Anti-Affinity）、污点与容忍（Taints & Tolerations）、拓扑分布与数据局部性。
- **02 · Scoring（打分择优）**：对所有可行节点按空闲资源余额、镜像本地性、拓扑均衡度与负载干扰综合打分，选出最高分目标节点。
- **03 · Binding 写回**：仅向 `kube-apiserver` 写回 `Binding` 对象（设置 `nodeName`），目标节点 `kubelet` 通过 Watch 感知并拉起容器。
- **两条架构铁律**：
  1. **调度器绝不直连工作节点**，决策异步落盘 `etcd`，支持安全替换或并行自定义调度器。
  2. **每个 Pod 一生仅调度一次**：失败 Pod 永不原地重调度，由 Deployment / StatefulSet / Job 创建**全新 UID** 的替代 Pod 重新走完过滤与打分。

---

## 4. 声明式调和循环与工作负载控制器矩阵

- **三步永续闭环**：`01 WATCH`（经 API Server 订阅对象事件流）→ `02 DIFF`（持续比对期望状态 `spec` 与实际状态 `status`）→ `03 ACT`（创建替代 Pod / 刷新端点 / 标记节点），每轮结束后重返 Watch；多副本由 **Leader 选举**保单活。
- **五大控制器对照**：
  | 控制器类型 | 核心管控目标 | Pod 身份与替换语义 | 典型适用场景 |
  |---|---|---|---|
  | Deployment / ReplicaSet | 维持无状态副本数并编排声明式滚动升级 | 无固定身份，故障或升级以新 UID 替换重建 | Web 前端、无状态 API 服务 |
  | StatefulSet | 管理有状态副本拓扑、有序启停与持久卷 | 配合 Headless Service 与独立 PVC 保留稳定域名 | 数据库、分布式存储、消息队列 |
  | DaemonSet | 确保每个匹配节点运行且仅运行一个 Pod | 随工作节点加入自动调度，节点移除自动清理 | 日志采集、监控与 CNI 代理 |
  | Job | 创建 Pod 驱动有限任务直至全部退出码 0 | 失败按策略新建 Pod 重试，完成后不再重启 | 离线批处理、数据迁移任务 |
  | Node / EndpointSlice / SA | 处理节点故障、维护服务映射与默认凭证 | 不直接创建业务 Pod，维系集群基础拓扑与权限 | 节点自愈、服务发现与身份 |

---

## 5. 工作节点内部解剖：三大组件与标准接口契约

1. **`kubelet`（节点级常驻代理 · 唯一与 API Server 通信）**：HTTPS Watch 分配至本节点的 PodSpec、指挥运行时拉起容器、周期执行存活/就绪/启动探针、按 `restartPolicy`（`Always` / `OnFailure` / `Never`）处理退出容器，并在 `kube-node-lease` 命名空间更新轻量 **`Lease`** 对象上报心跳。
2. **Container Runtime（容器运行时 · CRI 标准契约）**：经由 **CRI（Container Runtime Interface）** 解耦，主流实现为 **`containerd`** 与 **`CRI-O`**。重要演进：**v1.24 起移除内置 Docker Engine 支持**，面向开放 CRI 契约而非特定产品。
3. **`kube-proxy`（可选 · 节点级 Service VIP 转发）**：支持 `iptables`（默认，低 CPU）、`IPVS`（内核 L4，海量 Service）、`nftables`（新一代框架）；旧 `userspace` 已废弃。**Cilium / Calico-eBPF** 等 eBPF CNI 可在内核层完全替代 `kube-proxy`。
- **Local Pod Sandbox Layer**：共享网络命名空间（`netns`）与存储卷的应用容器组（单容器 / `app + sidecar` / Daemon Agent）。

---

## 6. Pod 生命周期、三类健康探针与优雅终止

- **五大 Pod 阶段（Phase）**：`Pending`（已接受，等待调度/拉镜像）→ `Running`（已绑定节点，至少 1 容器运行中）→ `Succeeded`（全部退出码 0） / `Failed`（至少 1 容器非零退出）；失联承载节点时呈 `Unknown`。每个容器独立追踪 `Waiting` / `Running` / `Terminated` 状态。
- **三类健康探针（`kubelet` 周期执行；支持 `exec` / `httpGet` / `tcpSocket` / `grpc`）**：
  - `startupProbe`：慢启动初始化完成前屏蔽存活与就绪探针。
  - `livenessProbe`：失败 → `kubelet` **直接重启容器**恢复死锁。
  - `readinessProbe`：失败 → **仅从 Service 端点摘除流量，绝不重启容器**。
- **优雅终止五步流水线（默认宽限 `terminationGracePeriodSeconds = 30s`）**：
  1. API Server 标记 Pod 为 `Terminating`
  2. 执行容器内可选 `preStop` 钩子摘流
  3. 向主进程发送 `SIGTERM`
  4. 最多等待宽限窗口（默认 **30s**）
  5. 超时未退出 → 强制发送 `SIGKILL` 立即杀死（清理逻辑应落在 `preStop` 与 `SIGTERM`）。

---

## 7. Service 网络抽象、EndpointSlice 与 CoreDNS

- **层级暴露链路**：`LoadBalancer`（云 LB）→ `NodePort`（每节点 `30000–32767`）→ `ClusterIP`（默认稳定 VIP）→ **`EndpointSlice`**（v1.21 起替代 Endpoints，动态追踪就绪 Pod IP）→ 后端 Pod。
- **必选集群 DNS（CoreDNS）**：`<svc>.<namespace>.svc.cluster.local`。
- **Service 类型 / 变体对照**：
  | Service 类型 | 可达范围 | 路由机制与典型用途 |
  |---|---|---|
  | ClusterIP（默认） | 仅集群内部网络 | 分配 Service CIDR VIP，由 `kube-proxy`/eBPF 转发，微服务互调 |
  | NodePort | 任意节点 IP + 静态端口 | 全节点开放 `30000–32767` 转至 ClusterIP，适合裸金属暴露或调试 |
  | LoadBalancer | 公网 / 外部云负载均衡 | `cloud-controller-manager` 供给外部云 LB，用于云托管生产入口 |
  | ExternalName | 外部域名 DNS 别名 | 不经代理转发，仅返回指定外部域名的 DNS `CNAME` 记录 |
  | Headless（`clusterIP: None`） | 集群内直连各 Pod IP | 无 VIP，CoreDNS 直返各 Pod `A` 记录，为 StatefulSet 提供稳定主机名 |

---

## 8. 持久存储体系：PVC / PV / StorageClass 三层解耦与 CSI

- **三层解耦链路**：`Pod` 挂载消费 → **`PVC`**（命名空间级存储请求：容量、访问模式、卷模式）绑定 → **`PV`**（集群级存储实体，独立于 Pod 生命周期）← **`StorageClass`**（动态供给配方）经由统一 **CSI（Container Storage Interface）** 驱动按需创建（旧树内 In-Tree 插件已废弃）。
- **四种访问模式（Access Modes — 区分“节点”与“单 Pod”）**：
  - `RWO`（`ReadWriteOnce`）：**单节点**可读写挂载（同节点多个 Pod 仍可共享）。
  - `ROX`（`ReadOnlyMany`）：多节点并发只读（共享配置、模型权重）。
  - `RWX`（`ReadWriteMany`）：多节点并发读写（需 NFS / CephFS 等共享文件系统）。
  - `RWOP`（`ReadWriteOncePod`）：**唯一精确到单个 Pod 独占读写**的锁定模式。
- **回收策略与卷模式**：回收策略含 `Retain`（保留 PV 与数据待人工清理）、`Delete`（同步销毁 PV 与底层卷），旧 `Recycle` 已废弃；卷模式含 `Filesystem`（默认目录挂载）与 `Block`（裸块设备直通）。

---

## 9. 生产高可用拓扑与 etcd Raft 法定人数数学

- **两种主流生产控制平面拓扑（均须跨 Multi-AZ 部署 + 负载均衡）**：
  - **方案 A · Stacked 堆叠式**：每台控制主机同机运行 `apiserver` + `etcd`；硬件少、运维简，但单机故障同时损失 API 入口与一份 `etcd` 成员。
  - **方案 B · External 外置式 `etcd`**：`etcd` 独立部署在专用主机集群，经 gRPC 与控制平面连接；故障域完全隔离，但需双倍主机成本。
- **`etcd` Raft 成员数 vs 法定人数（Quorum）与最大容错节点数**：
  | `etcd` 成员数 | 法定人数（Quorum） | 最大容错故障节点数 | 生产评估 |
  |---|---:|---:|---|
  | 1 成员 | 1 | 0 | 仅单机测试，无容错 |
  | 3 成员（奇数） | 2 | 1 | 生产高可用起点 |
  | 4 成员（偶数） | 3 | 1 | 容错同 3 成员却增写入与运维成本 |
  | 5 成员（奇数） | 3 | 2 | 大型生产集群推荐，容忍双机故障 |

---

## 10. 自愈默认时限、不可恢复红线与可观测性

- **官方默认终止与自愈关键时限（单位：秒）**：
  - 优雅终止宽限期（`terminationGracePeriodSeconds`）：**30 s**
  - 容器崩溃指数退避上限（10s 起步）：**300 s**（5 分钟）
  - 节点 `NotReady` 驱逐超时：**300 s**（5 分钟）
  - 崩溃退避健康重置窗口：**600 s**（10 分钟持续健康后清零）
- **四类自动自愈域**：容器崩溃（指数退避重启）、Pod 失败（控制器新建 UID 替代）、节点宕机（5 min 超时驱逐至他节点）、负载不均（调度器将后续新建 Pod 导向低负载节点）。
- **两条非自愈红线**：① **`etcd` 丧失法定人数**（无法自动恢复，只能依赖可靠快照备份手动还原）；② **API Server 失联**（无法作出任何新决策，存量负载暂续运行直至 `kubelet` watch 超时）。
- **生产可观测性插件栈**：`CoreDNS`（必选 DNS）、`Prometheus + metrics-server`（指标采集）、`Fluent Bit / Fluentd`（日志汇聚）、Dashboard UI（可选面板）。

---

## 11. 全景通信脊柱与五条架构黄金法则

- **全景通信脊柱**：`kubectl / Clients` —HTTPS→ **`kube-apiserver`** ←gRPC→ **`etcd (3/5 Raft)`**；中间层 `scheduler` / `controller-manager` / `cloud-cm` 全部经 API 事件协作；底层各节点 `kubelet` 经 HTTPS Watch/Report 对接，再由 CRI 驱动 `containerd/CRI-O`、由 `kube-proxy/eBPF` 转发服务流量。零控制器直连、零绕过访问 `etcd`，这是 CRI/CSI/CNI/CCM 全面可插拔与全链路可审计的架构根基。
- **五条工程黄金法则**：
  1. 双平面分工与三节点跨 AZ 生产底线。
  2. 唯一 API 通信脊柱与 `etcd` 独占 gRPC 写权。
  3. 单次调度与永续 `Watch → Diff → Act` 新 UID 替换调和。
  4. `Service + EndpointSlice + CoreDNS` 网络稳定抽象与 `PVC / PV / StorageClass + CSI` 存储三层解耦。
  5. 自愈有界——奇数 `etcd`（3/5）与定期演练的可靠快照备份为纲。
