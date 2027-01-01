# 01_cover

欢迎阅读《Kubernetes 集群架构蓝图》。这套十三张工程图纸以官方架构文档为基础，从控制平面、工作节点、网络存储到高可用仲裁，逐步拆解 Kubernetes 的核心运行机制。整套架构贯穿一条核心主线：Kubernetes 是一个通过 API Server 统一中介的双平面声明式系统，理解了控制平面、通信脊柱与数据平面的边界，就掌握了阅读任何规模集群的钥匙。接下来我们从全局双平面拓扑开始。

---

# 02_two_plane_topology

第一张总览图展示了 Kubernetes 最根本的解耦设计：整个集群被划分为控制平面与工作节点数据平面，中间横贯着一条唯一通信脊柱 kube-apiserver。上方的控制平面负责全局决策和状态持久化，不承载业务容器；下方的工作节点池按负载弹性扩缩，运行真实的应用 Pod。值得注意的是，所有客户端指令、调度绑定、控制器调和与节点上报都要经过 kube-apiserver，etcd 更只接受 API Server 的直接 gRPC 连接。最小集群只需一台控制主机加一台工作节点即可启动，但生产高可用场景要求至少三台控制主机与至少三个奇数 etcd 成员跨可用区部署。

---

# 03_control_plane

镜头推进到控制平面内部，这里由五个职责正交的核心组件构成。居中的 kube-apiserver 是全集群 HTTP API 前端和准入校验入口，可以多实例水平扩展并前置负载均衡，同时也是唯一能直接读写 etcd 的组件。右侧的 etcd 是基于 Raft 协议的分布式强一致键值存储，保存全部集群对象、配置与 Secret，丢失 etcd 就意味着丢失整个集群，因此定期快照备份是运维底线。左侧的 kube-scheduler 监听未分配节点的 Pod 并执行过滤打分，kube-controller-manager 在单进程内运行多个调和循环并通过选主保证同一时刻只有一个副本活跃，底部的 cloud-controller-manager 则是可选组件，仅在托管云集群运行以剥离云厂商逻辑。点击界面上的展开标签，可以查看它的三个子控制器：Node 负责向云端核实节点是否销毁，Route 配置底层 VPC 路由，Service 维护云负载均衡器。

---

# 04_scheduler_pipeline

看清楚全局分工后，我们沿着调度流水线跟踪一个新创建的 Pod 如何找到落脚节点。第一步，kube-scheduler 通过 API Server 监听 nodeName 为空的待调度 Pod，并读取其资源请求、亲和反亲和、污点容忍度与拓扑分布约束。进入第一阶段 Filter 过滤，调度器筛掉资源不足或被污点拒绝的节点，留下所有可行候选；如果无可行节点，Pod 将停留在 Pending。进入第二阶段 Score 打分，调度器结合拓扑分散、数据本地性与干扰隔离等因素为可行节点排序，选出最优的 node-02。最后在 Bind 绑定阶段，调度器把 nodeName 写回 kube-apiserver，而不是直接连接目标节点，再由该节点上的 kubelet 监听到变更后拉起容器。切记一个关键规则：Pod 一生只调度一次，失败后由上层控制器重建。

---

# 05_reconcile_and_controllers

如果说调度器决定了 Pod 去哪里，那么控制器就是保证系统始终收敛到目标态的引擎。左侧的三段式飞轮展示了 Kubernetes 最经典的调和闭环：第一步 Watch 监听 API Server 推送的期望状态变更，第二步 Diff 对比期望规格与当前实际状态，第三步 Act 通过 API 创建或删除对象消除偏差。kube-controller-manager 虽是单一二进制文件，却在内部运行着多个逻辑独立的控制器，包括监测节点失联的 Node Controller、驱动批处理任务的 Job Controller、自 1.21 版本起维护 Service 与 Pod IP 映射的 EndpointSlice Controller、自动创建默认身份的 ServiceAccount Controller，以及维持副本和滚动升级的 ReplicaSet、Deployment、StatefulSet 和 DaemonSet 工作负载控制器。为实现高可用，它采用多副本部署配合 Leader Election 选主，同一时刻仅有一个副本处于活跃状态。

---

# 06_worker_node

现在视角切换到数据平面，剖开一台 Worker 节点观察内部三大组件的协作。左侧的 kubelet 是节点级代理，持续从 API Server 接收分配给本节点的 PodSpec，驱动容器运行时启动容器并执行探针健康检查，同时通过 kube-node-lease 命名空间的 Lease 租约向控制面发送心跳；当容器崩溃时，它会按 Always、OnFailure 或 Never 的 restartPolicy 退避重启。中间下方是遵循 CRI 标准的容器运行时，支持 containerd 和 CRI-O，而内置 Docker Engine 支持已从 1.24 版本起移除。右侧的 kube-proxy 是可选组件，负责将 Service 虚拟 IP 转换为后端 Pod IP，支持默认的 iptables、适合大规模的 IPVS、现代的 nftables 以及已弃用的 userspace；在现代集群中，也可以由 Cilium 或 Calico-eBPF 等 CNI 插件完全替代。节点上运行的 Pod 则是最小可调度单元，多容器共享网络命名空间与存储卷。

---

# 07_pod_lifecycle

顺着刚才的 Pod 单元继续展开，我们需要掌握它在整个生命周期内的状态语义。在底层，Pod 内每个容器独立处于 Waiting、Running 或 Terminated 状态；在顶层，控制平面将 Pod 划分为五种阶段：等待调度或拉镜像的 Pending、至少一个容器活跃的 Running、全部零退出的 Succeeded、存在非零退出的 Failed，以及节点失联时的 Unknown。日常健康治理依靠 kubelet 执行的三类探针：startupProbe 在应用慢启动阶段屏蔽其余探针，livenessProbe 失败会触发容器重启，readinessProbe 失败则只将 Pod 移出 Service 后端而不重启，探测方式涵盖 exec、httpGet、tcpSocket 和 grpc。删除 Pod 时会走默认三十秒的优雅终止链：标记删除、执行 preStop、发送 SIGTERM、等待宽限期，超时仍未退出则发送 SIGKILL 强制结束。

---

# 08_service_networking

Pod 随时可能重建并更换 IP，因此集群必须依靠 Service 提供稳定的虚拟 IP 和域名入口。上方的流量路径展示了外部请求如何逐级进入容器：托管云下由 cloud-controller-manager 配置的 LoadBalancer 指向所有节点的 NodePort，静态端口范围为 30000 到 32767，再路由至内部 ClusterIP 虚拟 IP，最后经 kube-proxy 转发至 EndpointSlice 追踪的后端 Pod IP。集群必装的 CoreDNS 会为每个 Service 解析标准域名，而将 clusterIP 设为 None 的 Headless Service 会直接返回后端 Pod 的 A 记录，特别适合需要独立可解析名称的 StatefulSet。下方的对比表总结了 ClusterIP、NodePort、LoadBalancer 与仅返回 CNAME 的 ExternalName 四种暴露模式。

---

# 09_persistent_storage

解决完无常的网络地址，下一步是如何让有状态应用安全持久化数据。左侧分层栈展示了 Kubernetes 的存储三元解耦模型：Pod 挂载的是命名空间级的存储申请 PVC，PVC 与集群级已供给资源 PV 一一绑定，而 StorageClass 作为管理员定义的动态供给配方，通过标准 CSI 容器存储接口驱动云块存储、NFS 或 Ceph 自动创建底层卷；旧版内置 in-tree 存储插件已经弃用。右侧矩阵列出了四种访问模式：单节点读写的 RWO、多节点只读的 ROX、多节点读写的 RWX 以及严格限定单 Pod 读写的 RWOP。此外，删除 PVC 时 PV 可按 Retain 保留数据或 Delete 同步清理，Recycle 已弃用；卷模式则区分默认的 Filesystem 目录挂载和裸块设备 Block。

---

# 10_ha_topologies_and_quorum

进入生产高可用章节，核心问题围绕控制平面与 etcd 如何容忍主机乃至可用区故障。上方并排对比了两种标准拓扑：堆叠式将控制平面与 etcd 同机部署，架构更简且节省硬件，但单主机宕机会同时损失控制组件与一个 etcd 成员；外部独立式将 etcd 部署在专用主机集群上，硬件成本更高但故障域彻底隔离。下方图表基于 Raft 多数派共识公式直观揭示了奇数法则：一和二成员都容忍零故障，三和四成员都只容忍一台故障，五和六成员都只容忍两台故障。换言之，偶数成员带来零容错收益却徒增投票与硬件成本，因此生产环境通常部署三个或五个奇数 etcd 成员，并将控制主机和工作节点分散到多个可用区。

---

# 11_self_healing_and_observability

理解高可用之后，我们用具体时间阈值厘清 Kubernetes 能自动恢复什么、又在何处需要人工介入。左侧横向柱状图汇集了官方文档中的关键默认时长：容器崩溃重启采用指数退避，从零点一秒起步，封顶五分钟也就是三百秒，只有连续健康运行十分钟即六百秒后才会重置；优雅终止默认宽限三十秒；节点失联后同样在默认五分钟驱逐阈值到达时标记删除并异机重建。右侧明确划出边界：容器崩溃、Pod 故障、节点失联和负载失衡都可自动恢复；但一旦丢失 etcd 多数派，集群状态便不复存在，必须从备份人工还原，而 API Server 全部宕机时会停止新决策，存量 Pod 只能维持到 watch 超时。底部列出了生产标配的可观测插件：必装的 CoreDNS、采集指标的 metrics-server 与 Prometheus、汇聚日志的 Fluent Bit 或 Fluentd，以及可选的 Web Dashboard。

---

# 12_api_communication_spine

这张全链路通信图完整还原了官方架构文档中的流量拓扑，把前面所有组件重新编织进同一张工程网络。顶部客户端 kubectl 经 HTTPS 接入居中的 kube-apiserver，而右侧保存全部集群状态的 etcd 仅通过 gRPC 与 kube-apiserver 独占直连。下方无论是调度器、控制器管理器还是可选的云控制器管理器，亦或是各 Worker 节点上的 kubelet，都只能通过 API Server 订阅 watch 事件并上报状态；容器运行时与 kube-proxy 则在节点本地受控于 kubelet 与 API 规则。正因为全链路没有任何点对点旁路直连，每一项状态变更都是一条统一的 API 事件，赋予了 Kubernetes 极强的可插拔性、可审计性与可观测性。

---

# 13_five_golden_axioms

最后，我们把十三张工程图纸浓缩为五条可迁移的架构铁律，帮助你快速读懂任何规模的 Kubernetes 集群。第一，单入口铁律：所有读写与监听都经由 kube-apiserver，唯独它能直连 etcd。第二，声明式调和：所有控制器都在持续执行 watch、diff、act 闭环来收敛偏差。第三，一次调度原则：Pod 一生只绑定一次节点，故障后由上层控制器以新 UID 重建替换。第四，奇数仲裁法则：生产 etcd 采用三或五个奇数成员跨可用区部署，且备份恢复能力高于一切。第五，契约解耦设计：通过 CRI、CNI、CSI 与云控制器管理器外置实现细节，让核心二进制保持厂商中立。感谢观看，本套蓝图全部事实源自 2026 年 5 月发布的 Kubernetes 官方文档。
