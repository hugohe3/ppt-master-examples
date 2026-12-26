# 01_cover

欢迎来到 Kubernetes 集群架构蓝图专题分享。今天我们将以工程蓝图的视角，从控制平面一路向下拆解到工作节点与单个 Pod 的生命周期，理清五大控制组件、三类节点组件以及唯一中央 API 通信脊柱之间的协作边界。整套内容严格依据 Kubernetes 官方核心文档，帮助你在设计生产集群、排查调度与网络故障时，脑中始终有一张清晰的全局架构图。

---

# 02_dual_plane_architecture

理解 Kubernetes 架构的第一步，是牢记双平面加一条脊柱的铁律。左侧的控制平面负责全局决策和持久化期望状态，右侧的数据平面也就是工作节点负责真正运行业务 Pod。两个平面之间绝不直接通信，所有状态读写、事件监听和准入校验都必须汇总到中央的 kube-apiserver，而且唯有它通过 gRPC 直接读写 etcd。在部署形态上，学习验证可以用一台控制机加一台工作节点的最小拓扑跑通全链路，但生产高可用底线必须具备至少三台控制平面主机前置负载均衡，搭配三或五个奇数 etcd 成员防脑裂，并且跨可用区分布以确保单机房故障不影响持续调度。

---

# 03_control_plane_matrix

接下来我们逐一核对控制平面五个核心组件的职责与高可用机制。最核心的 kube-apiserver 暴露标准 HTTP API，完成认证鉴权与准入控制后写入状态，自身完全无状态，可前置负载均衡水平扩展。etcd 作为分布式强一致键值存储保存全部集群对象与密钥，依托 Raft 共识必须采用三或五个奇数成员。kube-scheduler 专门监听尚未绑定节点的待调度 Pod，但只把 Binding 写回 API Server，从不直连工作节点。kube-controller-manager 将多个逻辑控制器打包在单个二进制内持续执行调和闭环，多副本部署时靠 Leader 选举保证单活。而 cloud-controller-manager 则是可选的云厂商解耦层，本地和裸金属集群无需部署。最后务必牢记底部的运维红线：一旦丢失 etcd 法定人数就会丧失整个集群的控制状态，定期快照和恢复演练不可省略。

---

# 04_scheduler_pipeline

当一个新的 Pod 创建出来但还没有指定运行节点时，kube-scheduler 就会沿着过滤、打分、绑定三步流水线接管调度。首先通过 Watch 捕获 Pending Pod 进入队列，接着在 Filtering 阶段严格淘汰不满足 CPU、内存、GPU 请求、亲和反亲和、污点容忍或拓扑约束的候选节点，然后在 Scoring 阶段对可行节点按空闲资源余额、镜像本地性与拓扑均衡度综合打分并挑出最优目标，最后在 Binding 阶段向 API Server 写回绑定结果，交给目标节点的 kubelet 异步拉起容器。这里有两条决定集群解耦度的架构铁律：第一，调度器绝不直连工作节点，因此平台可以安全热替换或并行运行多个自定义调度器；第二，每个 Pod 一生只调度一次，运行失败后绝不原地重调度，而是交由上层控制器以全新 UID 重建替代。

---

# 05_reconciliation_and_controllers

如果说调度器负责一次性落位，那么 kube-controller-manager 则是驱动集群自我收敛的永动机。左侧的调和闭环不断循环执行三步动作：先通过 API Server 订阅事件流完成 Watch，再持续比对期望状态 spec 与实际状态 status 的差异完成 Diff，最后通过新建替代 Pod、刷新端点或标记失联节点完成 Act，同时多副本之间靠 Leader 选举保证单活。右侧矩阵汇总了五大类核心控制器：无状态 Web 与 API 服务交由 Deployment 和 ReplicaSet 用新 UID 替换滚动升级；数据库与存储等有状态负载由 StatefulSet 搭配 Headless Service 和独立 PVC 维系稳定域名；日志和监控代理通过 DaemonSet 覆盖每个匹配节点；有限批处理任务由 Job 驱动直至全部退出码为零；而 Node、EndpointSlice 与 ServiceAccount 控制器则默默维系节点自愈、服务发现与默认凭证。

---

# 06_worker_node_anatomy

穿过控制平面之后，我们切开一台工作节点的内部构造。节点上只有 kubelet 这一位常驻代理通过 HTTPS 与 API Server 通信，负责监听分配到本机的 PodSpec、周期执行健康探针、按 restartPolicy 处置退出容器，并在 kube-node-lease 命名空间刷新轻量心跳。往下看，kubelet 并不直接绑定某一款容器产品，而是通过开放的 CRI 容器运行时接口驱动 containerd 或 CRI-O，这也正是 Kubernetes 从 1.24 版本起移除内置 Docker Engine 支持的根本原因。右侧的 kube-proxy 负责在节点层维护 Service 虚拟 IP 的转发规则，支持默认的 iptables、适合海量服务的 IPVS 以及新一代 nftables，旧的 userspace 模式已废弃；而在采用 Cilium 等 eBPF 网络插件的现代集群中，内核层甚至可以直接替代 kube-proxy。最底层则是共享网络命名空间与存储卷的本地 Pod 沙箱。

---

# 07_pod_lifecycle_probes

在工作节点内部，一个 Pod 会经历清晰可见的五阶段生命周期。提交后先进入 Pending 等待调度和镜像拉取，容器启动后转入 Running，任务正常结束归入 Succeeded，任意容器非零退出则落入 Failed，而当承载它的工作节点彻底失联时状态会呈现 Unknown，同时每个容器还会独立追踪 Waiting、Running 和 Terminated 三种微观状态。为了精准识别应用健康度，kubelet 周期性运行三类探针并支持命令、HTTP、TCP 端口与 gRPC 四种协议：startupProbe 专门为慢启动应用护航，在启动成功前屏蔽其余探针；livenessProbe 捕获死锁与假死，一旦失败会直接重启容器；而 readinessProbe 则是流量门控开关，失败时只把该 Pod 从 Service 端点摘除，绝不会重启容器，这一处置差异在生产排障中至关重要。

---

# 08_graceful_termination

有启动就有退出，滚动升级和节点缩容能否做到用户无感，全看这五步优雅终止流水线。当收到删除请求后，API Server 首先把 Pod 标记为 Terminating 并同步通知端点摘流，紧接着节点按顺序触发容器内可选的 preStop 钩子平滑排空在途请求，再向容器主进程发送温和的 SIGTERM 信号启动资源清理，并在默认的三十秒宽限窗口内持续等待进程自行退出。一旦超过这个默认三十秒窗口进程仍未结束，内核就会发出无法拦截的 SIGKILL 强制杀死容器。需要特别留意的是，preStop 与 SIGTERM 共享同一份宽限计时，因此业务清理逻辑务必落在前两步，而数据库刷盘或长连接任务则必须显式调大宽限期。

---

# 09_service_networking_dns

由于 Pod 在重建后会不断更换临时 IP，Kubernetes 通过 Service 抽象为客户端提供永不漂移的访问入口。顶部的暴露链路清晰展示了流量逐级下沉的路径：云端入口由 LoadBalancer 接管，转发到节点静态端口范围三万至三万二千七百六十七的 NodePort，再汇聚至默认集群内虚拟 IP 即 ClusterIP，最终借助从 1.21 版本起替代传统 Endpoints 的 EndpointSlice 动态映射到健康的后端 Pod。配合必选的 CoreDNS，集群内服务只需通过标准域名就能稳定互访。下方的五类 Service 对照表涵盖了全部选型：ClusterIP 承接内部微服务互调，NodePort 面向裸金属暴露与调试，LoadBalancer 由云控制器供给公网入口，ExternalName 仅返回外部域名的 CNAME 别名，而将 clusterIP 设为 None 的 Headless 服务则直接返回各 Pod 的 A 记录，为 StatefulSet 提供稳定主机名。

---

# 10_persistent_storage_csi

解决完无状态网络路由，我们再看有状态应用最核心的持久存储解耦体系。Kubernetes 没有让 Pod 直接硬编码底层磁盘地址，而是拆成三层：Pod 挂载消费命名空间级的存储声明 PVC，PVC 动态或静态绑定到独立于 Pod 生命周期的集群级持久卷 PV，而 StorageClass 则作为供给配方，经由统一的 CSI 容器存储接口驱动按需创建底层卷，老旧的树内存储插件现已废弃。选型时务必区分下方四种访问模式的锁定粒度：RWO 允许单节点读写挂载，但同节点上的多个 Pod 依然可以共享同一卷；ROX 和 RWX 分别提供多节点只读与多节点并发读写；唯有 RWOP 能够精确锁定到单个 Pod 独占读写。右侧同时标明了 Retain 保留、Delete 销毁两种主流回收策略，以及 Filesystem 目录挂载和 Block 裸块直通两种卷模式。

---

# 11_ha_topology_raft_quorum

面向生产环境落地时，控制平面高可用拓扑与 etcd 法定人数数学是必须算清的硬账。左侧对比了两种主流多可用区部署方案：堆叠式拓扑把 API Server 和 etcd 共置在三台控制机上，硬件最省、运维最简，但单机宕机会同时损失一个 API 入口和一份 etcd 成员；外置式拓扑将 etcd 独立部署到专用节点池，彻底隔离控制面与存储故障域，代价是主机与运维成本接近翻倍。右侧的分组柱状图揭示了 Raft 共识为何坚持奇数成员原则：一成员毫无容错，三成员需要两票法定人数即可容忍一台故障；加到四成员时法定人数跃升至三票，最大容错却依然只有一台，反而徒增写入延迟与成本；只有扩到五成员才将容错提升至两台，适合大型核心生产集群。

---

# 12_self_healing_redlines_obs

Kubernetes 的强大在于声明式自愈，但成熟的架构师同样清楚自愈的边界与默认时限。左侧柱状图汇总了四个必须牢记的官方默认参数：优雅终止宽限期默认三十秒，容器崩溃重启的指数退避从十秒起步、封顶三百秒即五分钟，节点失联进入 NotReady 后同样在三百秒后自动驱逐负载，而容器持续健康运行满六百秒也就是十分钟后退避计时器才会清零。依托这套机制，容器崩溃、Pod 失败、节点宕机和负载不均四类场景都能由控制闭环自动收敛。然而右侧红框划出了两条绝无法自动恢复的红线：一是 etcd 丧失法定人数，只能依靠可靠快照备份人工还原；二是 API Server 完全失联，新决策停摆、存量负载只能暂续运行。因此底部以 CoreDNS、Prometheus、metrics-server 以及 Fluent Bit 日志栈构成的可观测性底座，是生产运维兜底的关键。

---

# 13_spine_summary_golden_rules

最后，我们把前面十二页浓缩回这张全景通信脊柱与五条架构黄金法则。左侧从上到下贯穿全集群的通信路径印证了贯穿全篇的设计哲学：所有客户端、调度器、控制器与节点 kubelet 都严格绕道 kube-apiserver 协作，零控制器直连工作节点，零组件绕过 API 触碰 etcd，这正是 CRI、CSI、CNI 与云控制器全面可插拔以及全链路可审计的根本基石。右侧的五条工程法则可以作为落地清单随时复核：坚持双平面分工与三节点跨可用区底线，守住唯一 API 脊柱与 etcd 独占写权，善用单次调度与新 UID 调和重建，依托 Service 与 CSI 完成网络和存储解耦，并以三或五奇数 etcd 成员加上定期演练的快照备份守住最后一道防线。感谢聆听。
