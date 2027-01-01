<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: 后端研发工程师、SRE / 平台工程师、云原生架构师与技术团队成员
- objective: 系统拆解 Kubernetes 控制平面与工作节点架构脊柱、调度与声明式调和、Pod 生命周期、Service 网络、持久存储、生产高可用 Raft 法定人数与自愈边界，使听众能准确复述全链路通信路径并区分自动恢复与人工恢复红线
- core_message: 控制平面做全局决策、工作节点运行 Pod，一切状态流转经由 kube-apiserver 单点写入 etcd，由声明式控制循环持续收敛
- consumption_mode: text

## mode
- mode: custom
- mode_references: instructional
- mode_behavior: Step-by-step architectural decomposition progressing from two-plane topology through Control Plane, scheduling, reconciliation and workload controllers, Worker Node internals, Pod lifecycle, Service networking, persistent storage, production HA with Raft quorum, and self-healing boundaries, culminating in the unified API Spine and five axioms.

## visual_style
- visual_style: custom
- visual_style_references: blueprint
- visual_style_behavior: Authentic engineering blueprint and cloud-native technical drawing on deep midnight blueprint paper with subtle 40 px drafting gridlines, crisp 1-1.5 px schematic frames, chamfered technical corners, architectural dimension ticks, leader callouts, and isometric hexagonal/cubic assemblies; flat technical line hierarchy with controlled radial ambient back-glow on hero schematics and clean sans-serif Chinese paired with strict ASCII monospace identifiers.

## colors
- background: #070D1A
- secondary_bg: #0D172B
- surface: #101E36
- primary: #38BDF8
- accent: #8B5CF6
- secondary_accent: #10B981
- warning: #F59E0B
- negative: #F43F5E
- body_text: #F1F5F9
- secondary_text: #94A3B8
- divider: #1E3252
- grid: #13233D

## typography
- font_family: Space Grotesk, Noto Sans SC / Inter, Noto Sans SC
- title_family: Microsoft YaHei, Arial, sans-serif
- body_family: Microsoft YaHei, Arial, sans-serif
- code_family: Consolas, monospace
- cover_title: 56
- kpi_hero: 36
- title: 34
- subtitle: 24
- lead: 22
- body: 20
- code: 15
- annotation: 15
- footnote: 12

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: simple-icons/kubernetes, simple-icons/etcd, simple-icons/containerd, simple-icons/docker, simple-icons/cilium, simple-icons/prometheus, simple-icons/fluentbit, tabler-outline/broadcast, tabler-outline/database, tabler-outline/target, tabler-outline/refresh, tabler-outline/cloud, tabler-outline/server-2, tabler-outline/cpu, tabler-outline/network, tabler-outline/route, tabler-outline/box, tabler-outline/packages, tabler-outline/stack-2, tabler-outline/heartbeat, tabler-outline/circle-check, tabler-outline/rocket, tabler-outline/clock, tabler-outline/player-stop, tabler-outline/bolt, tabler-outline/disc, tabler-outline/plug-connected, tabler-outline/shield-check, tabler-outline/alert-triangle, tabler-outline/activity, tabler-outline/terminal, tabler-outline/topology-star-3, tabler-outline/topology-ring, tabler-outline/scale, tabler-outline/eye, tabler-outline/adjustments, tabler-outline/arrows-split, tabler-outline/lock

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: dense
- P11: dense
- P12: breathing
- P13: anchor

## page_visualizations
- P03: table/record_table
- P05: table/comparison_matrix
- P08: table/comparison_matrix
- P10: chart/grouped_bar_chart
- P11: chart/horizontal_bar_chart

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Zero AI image generation — 100% pure native DrawingML architectural vector diagrams, native charts/tables, Office presets, and synced icons (user)
- NEVER nest <tspan> inside a <text> that has (or inherits) text-anchor="end" or text-anchor="middle" (user)
- NEVER put Chinese/full-width characters inside Consolas, monospace (user)
- NEVER use tofu-prone Unicode symbols (▾, ▸, ▪) (user)
