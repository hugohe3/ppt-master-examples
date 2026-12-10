# 01_cover

今天我们以工程蓝图的视角，系统拆解 Kubernetes 集群的完整架构。整套内容的核心可以浓缩为两句话：控制平面负责全局决策，工作节点负责实际运行应用 Pod，而两个平面之间的所有状态流转都严格汇聚在一条中央 API 脊柱上。接下来我们会依次走过双平面拓扑、控制平面五组件、两阶段调度、声明式调和与工作负载控制器、工作节点内部契约、Pod 生命周期与探针、Service 服务网络、持久存储三层解耦、生产高可用与 Raft 法定人数，以及自愈边界，最后将所有部件重新装配回一张全景通信图。全部架构事实均依据 Kubernetes 官方核心文档整理。

---

# 02_two_planes

从宏观结构看，任何 Kubernetes 集群都由控制平面与数据平面两部分组成。控制平面汇聚了 etcd、kube-scheduler、kube-controller-manager 以及云环境可选的 cloud-controller-manager，负责调度工作负载、响应集群事件并保存所有 API 对象的期望状态。数据平面则是运行实际应用 Pod 的工作节点池，每台节点标配 kubelet、容器运行时以及 kube-proxy 或 eBPF 数据面。最关键的架构纪律是两平面之间绝不彼此直接通信，所有状态读写都必须经过中央的 kube-apiserver，并且只有 kube-apiserver 直接通过 gRPC 读写 etcd。在集群规模上，本地验证最小只需一台控制平面主机加一个工作节点；而进入生产环境后，通常至少部署三台控制平面主机并将 API Server 放在负载均衡之后，配合三个或五个奇数成员的 etcd 集群与跨可用区分布的工作节点池，才能保证单可用区中断时集群继续正常调度。

---

# 03_control_plane

把镜头推进到控制平面内部，五个组件呈现清晰的“四星绕日”中心化拓扑，而不是彼此网状互调。中心是 kube-apiserver，它暴露集群的 HTTP API，在完成请求校验与准入控制之后将对象持久化，它本身无状态，可通过多实例加负载均衡水平扩展，同时也是唯一直接与 etcd 建立 gRPC 通信的组件。etcd 是分布式强一致键值存储，保存了集群全部对象、配置与密钥，依靠 Raft 共识协议与三或五个奇数成员维持一致，因此丢失 etcd 法定人数就等于丢失整个集群，持续快照备份是生产运维的硬命脉。kube-scheduler 持续监听尚未写入 nodeName 的 Pod，完成节点挑选后只把绑定对象写回 API Server，从不直连工作节点。kube-controller-manager 将多个逻辑控制器打包在单个二进制中，各自循环执行 watch、比对差异与采取动作，多副本之间依靠 Leader 选举保证同一时刻只有一个活跃实例。至于 cloud-controller-manager 则是仅在云托管集群启用的可选组件，用于封装云厂商的节点、路由与云负载均衡逻辑，使核心二进制保持云厂商中立。

---

# 04_scheduling

当一个新的 Pod 被提交到 API Server 且 spec 中的 nodeName 为空时，kube-scheduler 会立即捕获它并启动两阶段调度流水线。第一阶段是过滤，调度器检查所有候选节点是否满足硬性条件，包括 CPU、内存与 GPU 资源请求、软硬件及安全策略约束、亲和与反亲和规则、污点与容忍、拓扑分布以及数据局部性与工作负载干扰，只要有一项硬条件不满足，该节点便被淘汰。第二阶段是打分，调度器对所有通过过滤的可行节点应用统一规则进行排序，选出综合得分最高的目标节点。第三阶段是绑定写回，调度器仅将选定节点写回 API Server 的 Binding 对象，随后目标节点上的 kubelet 通过 watch 感知到这一变更并拉起容器。理解调度要牢记两条架构铁律：第一，调度器与工作节点零直连；第二，每个 Pod 一生只调度一次，一旦失败不会被原地重调度，而是由所属的 Deployment、StatefulSet 或 Job 控制器创建一个带全新 UID 的替代 Pod，重新完整走一遍过滤与打分流程。

---

# 05_reconcile_workloads

调度之外，驱动 Kubernetes 持续自愈的统一引擎是声明式调和循环。所有控制器都共享三步永不停止的闭环：第一步通过 API Server 订阅自己关心的资源事件流，第二步持续比对期望状态 spec 与实际状态 status 之间的偏差，第三步通过 API 写回动作缩小差距，例如创建替代 Pod、刷新服务端点或标记故障节点，完成后立即重返监听。为了在多副本部署时避免并发写冲突，controller-manager 依靠 Leader 选举保证同一时刻仅有一个活跃副本执行修改。具体到不同业务形态，Deployment 与 ReplicaSet 负责无状态应用的副本维持与滚动升级，Pod 没有固定身份，故障或升级均以新 UID 替换；StatefulSet 面向数据库与分布式存储，配合 Headless Service 与独立持久卷提供稳定域名与有序启停；DaemonSet 确保每个匹配节点运行且仅运行一个守护 Pod，常用于日志与监控代理；Job 驱动有限任务直至全部容器退出码为零；而 Node、EndpointSlice 与 ServiceAccount 等基础设施控制器则在底层维系节点健康、服务映射与默认凭证。

---

# 06_worker_node

现在走进单台工作节点内部，可以看到三个并列协作的组件与清晰的接口契约。首先是 kubelet，它是节点级常驻代理，也是工作节点上唯一持续与 API Server 交换状态的组件。它监听分配到本节点的 PodSpec，指挥容器运行时启停容器、周期执行健康探针，按照 Always、OnFailure 或 Never 的 restartPolicy 处理退出容器，并通过 kube-node-lease 命名空间中的 Lease 对象发送低开销心跳。第二个组件是容器运行时，它通过 CRI 容器运行时接口这一标准契约与 kubelet 解耦，主流实现包括 containerd 与 CRI-O；自 Kubernetes 一点二四版起，内置的 Docker Engine 支持已经移除，因为 kubelet 面向的是开放的 CRI 契约而非特定产品。第三个组件是可选的 kube-proxy，负责维护节点级网络规则，把 Service 虚拟 IP 转发到后端 Pod IP；数据面后端支持默认的 iptables、适合海量服务的内核四层均衡 IPVS 以及新一代 nftables，旧版 userspace 模式已经废弃；同时 Cilium 或 Calico 等 eBPF CNI 插件也可以在内核层完全替代 kube-proxy。

---

# 07_pod_lifecycle

Pod 是共享网络命名空间与存储卷的一组容器，也是集群最小可部署单元。在控制平面视角下，Pod 从已接受但容器尚未全部就绪的 Pending 阶段进入已绑定节点并运行的 Running 阶段，最终分支走向全部容器退出码为零的 Succeeded 或存在非零退出的 Failed；若 API Server 联系不上承载它的节点，则呈现 Unknown 状态，同时每个容器还会独立维护 Waiting、Running 与 Terminated 三种容器状态。运行期健康检查由 kubelet 执行三类探针：startupProbe 负责在慢启动应用初始化完成前屏蔽另外两类探针；livenessProbe 失败会直接重启容器以恢复死锁；readinessProbe 失败则只把 Pod 从 Service 端点摘除流量而绝不重启容器，支持 exec、httpGet、tcpSocket 与 grpc 四种探测方式。删除 Pod 时遵循默认三十秒的优雅终止流水线：API Server 先标记待删除，随后依次执行可选的 preStop 钩子、向主进程发送 SIGTERM 并等待 terminationGracePeriodSeconds 宽限窗口；超时仍未退出才会强制发送 SIGKILL，因此业务连接摘流与清理逻辑必须落在 preStop 与 SIGTERM 阶段。

---

# 08_service_networking

由于 Pod 会随着扩缩容、滚动升级与故障重建不断更换 IP，Service 的核心使命就是在易变的后端 Pod 之前构建稳定的虚拟 IP 与集群域名。从暴露层级看，默认的 ClusterIP 仅在集群内部通过 Service CIDR 虚拟 IP 可达；NodePort 在每台节点开放三万至三万二千七百六十七之间的静态端口并转发至 ClusterIP；LoadBalancer 则由云托管环境的 cloud-controller-manager 供给外部负载均衡器，后端通常指向 NodePort，三者形成逐层依赖。与之独立的 ExternalName 不经过代理转发，只返回外部域名的 DNS CNAME 记录。后端映射则由自一点二一版起替代旧 Endpoints 的 EndpointSlice 实时追踪，随着 Pod 上下线动态重建切片。集群内必选的 CoreDNS 赋予每个 Service 统一的完整域名格式；而当把 clusterIP 设为 None 构成 Headless Service 时，集群不分配虚拟 IP，DNS 直接返回各后端 Pod IP 的 A 记录，这正是 StatefulSet 为有状态副本提供稳定主机名的底层支撑。

---

# 09_storage_architecture

在持久化存储方面，Kubernetes 刻意把存储拆分成请求、实体与配方三类相互解耦的资源。应用 Pod 通过隶属命名空间的 PVC 提出容量与访问诉求；集群级的 PV 代表已经供给且拥有独立生命周期的存储实体；而 StorageClass 则是管理员定义的动态供给配方，能够根据 PVC 请求自动调用驱动创建底层 PV。所有异构后端包括云块存储、NFS 与 Ceph 均通过现代统一的 CSI 容器存储接口驱动接入，旧版树内存储插件已经废弃。配置存储时最容易踩坑的是访问模式语义：RWO 表示单节点可读写，同一节点上的多个 Pod 仍可共享该卷；ROX 与 RWX 分别表示多节点只读与多节点并发读写；只有 RWOP 才严格限定单个 Pod 独占读写，因此 Once 和 Many 默认衡量的是节点维度而非 Pod 数量。此外，PVC 删除后 PV 可按 Retain 保留数据供人工审计或按 Delete 同步销毁，旧 Recycle 策略已废弃；卷模式则默认为格式化挂载目录的 Filesystem，也可按需选择直通裸块设备的 Block。

---

# 10_ha_topology

进入生产高可用设计，核心权衡聚焦在控制平面拓扑选择与 etcd Raft 法定人数数学上。生产集群通常从至少三台控制平面主机起步，跨可用区分散部署控制节点与工作节点，通过负载均衡承载多副本 kube-apiserver，并对调度器与控制器管理器启用 Leader 选举。左侧展示了两种主流控制平面拓扑：方案 A 堆叠式在每台控制平面主机上同机运行 apiserver 与一个 etcd 成员，所需硬件更少、运维更简单，但单台主机宕机将同时损失 API 入口与一份存储成员；方案 B 外置式将 etcd 独立部署在专用主机集群中，使 API Server 与 etcd 故障域完全隔离，容错更优但硬件成本更高。右侧分组柱状图用 Raft 法定人数公式直观揭示了为什么生产必须严守三或五个奇数成员：三成员需要两台确认、可容忍一台故障；而四成员虽然多花了一台主机，法定人数却上升到三台，最大容错能力依然只有一台，直到五成员才能容忍两台同时宕机。

---

# 11_self_healing

接下来从时间尺度与故障边界两个维度看清 Kubernetes 的自愈能力。左上方的横向条形图汇总了官方文档中的四项默认关键时限：Pod 优雅终止宽限期为三十秒，容器崩溃后 kubelet 从十秒起步指数退避重启的上限是三百秒即五分钟，工作节点变为 NotReady 后等待驱逐的默认超时同样是三百秒，而容器持续健康运行六百秒即十分钟后退避计时器才会清零重置。左下方展示了控制器调和自愈的典型替换路径：当旧 Pod 所在容器或节点失败后，控制器检测副本缺口，标记摘除旧 UID 实例并新建带全新 UID 的替代 Pod 重新调度上线。右上方总结了控制器在线时的四类自动恢复场景，涵盖容器崩溃、Pod 失败、节点宕机与负载不均；但更要牢记右中部的两条非自愈红线：一旦 etcd 丧失法定人数，集群状态只能从可靠快照备份手动还原；一旦 API Server 失联，系统便无法作出任何新决策，存量负载只能暂续运行直至 kubelet watch 超时。生产落地时还须补齐 CoreDNS、metrics-server 加 Prometheus、Fluent Bit 或 Fluentd 日志汇聚以及可选的 Dashboard。

---

# 12_api_spine

现在把前面逐一拆解的全部组件重新放回一张全景通信蓝图，Kubernetes 整条架构脊柱便清晰可见。最顶层，kubectl 与各类客户端通过 HTTPS 请求接入中央的 kube-apiserver，同时只有 kube-apiserver 通过 gRPC 与三或五成员组成的 etcd 集群双向读写。中间层，kube-scheduler、kube-controller-manager 以及可选的 cloud-controller-manager 全部通过 API Server 订阅事件并写回决策。底层，分布在各个工作节点上的 kubelet 同样经由 API Server 监听调度绑定与上报节点状态，再在节点内部通过 CRI 驱动容器运行时，并借助 kube-proxy 或 eBPF CNI 实现 Service 数据面转发。整张图里没有任何控制器直接调用另一个控制器，也没有普通组件绕过 API Server 访问 etcd。每一次状态变化都沉淀为一个标准的 API 事件，这正是 Kubernetes 能够做到 CRI、CSI、CNI 全面可插拔以及全链路天然可观测的根源。

---

# 13_takeaways

最后用五条可直接指导架构评审与故障排错的工程黄金法则收束整套蓝图。第一，牢记双平面分工与三节点生产底线：控制平面负责决策，工作节点负责运行 Pod，生产环境至少部署三台控制平面主机并跨可用区分布。第二，认准唯一通信脊柱：所有组件围绕 kube-apiserver 对话，唯有它通过 gRPC 直接读写 etcd，零控制器直连保证了系统可扩展性。第三，理解单次调度与永续调和：调度器对每个 Pod 只调度一次，而控制器通过 Watch、Diff、Act 循环以全新 UID 替换重建持续收敛。第四，善用网络与存储解耦：Service、EndpointSlice 与 CoreDNS 为动态 Pod 筑起稳定入口，PVC、PV、StorageClass 与 CSI 彻底解耦异构存储供给。第五，敬畏自愈边界与备份底线：奇数 etcd 与多副本控制平面能抵御常见故障，但一旦丧失法定人数，可靠且定期演练的 etcd 快照备份永远是集群唯一的生路。
