<!-- ppt-master-schema: design-spec/v1 -->
# 48_opt_kubernetes_blueprint - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 48_opt_kubernetes_blueprint |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | unrestricted |
| Page Count | 13 |
| Primary Language | zh-CN |
| Target Audience | Backend engineers, platform/SRE engineers, and technical architects learning or reviewing Kubernetes cluster internals |
| Communication Intent | Present a complete, presentation-ready engineering architecture blueprint of Kubernetes from Control Plane to Pod lifecycle, networking, storage, HA, and self-healing |
| Desired Audience Outcome | Understand every layer's exact component boundaries, API Server communication spine, declarative reconciliation, scheduling, Pod termination, Service/DNS routing, CSI storage decoupling, and production HA/redline rules |
| Core Message / Ask / Action | Two planes and one API Server spine: every cluster control action flows through kube-apiserver to etcd, while declarative controllers, CRI/CNI/CSI interfaces, and Raft quorum discipline keep workloads resilient within clear recovery boundaries |
| Delivery Context | 16:9 widescreen technical architecture presentation and reusable engineering blueprint reference |
| Reading Mode | balanced |
| Image Usage | none |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Required Coverage | Cover all 11 source sections across 13 slides in Simplified Chinese: dual-plane topology & 1+1 vs Multi-AZ HA; Control Plane 5-component native table; kube-scheduler Filtering/Scoring/Binding pipeline & two iron rules; Watch-Diff-Act loop & 5-workload native table; Worker Node 3-component anatomy (kubelet/CRI/kube-proxy/eBPF); Pod phases, 3 probes & 5-step graceful termination; Service/EndpointSlice/CoreDNS routing & 5-type native table; PVC/PV/StorageClass/CSI & 4 access modes; Stacked vs External HA & etcd Raft quorum native chart (1/3/4/5); Official self-healing & termination default timeouts native chart (30s/300s/300s/600s), 4 auto-heal domains, 2 non-self-healing redlines & observability stack; Full-cluster communication spine & 5 golden rules |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Visual style**: blueprint

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #0B1626 | Deep blueprint navy primary canvas |
| Secondary background | #0F1D32 | Elevated drafting panel and container surface |
| Primary | #38BDF8 | Luminous Kubernetes cyan for schematic paths and focal headers |
| Accent | #326CE5 | Kubernetes blueprint royal blue for control-plane anchors and badges |
| Secondary accent | #2DD4BF | Electric teal for data-plane and worker-node flows |
| Body text | #E6F0FA | High-contrast crisp cool-white primary copy |
| Secondary text | #94B0CC | Blueprint slate-blue annotations, metadata, and secondary labels |
| Divider | #1F3A5F | Architectural drafting grid hairlines and panel strokes |
| Alert | #F59E0B | Warm amber for control-plane write paths and quorum alerts |
| Danger | #F87171 | Restrained coral-red for non-self-healing redlines (`etcd` quorum loss, `SIGKILL`) |

## IV. Typography System

- **Title stack**: Arial, Microsoft YaHei
- **Body stack**: Arial, Microsoft YaHei

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 18 |
| Title | 34 |
| Subtitle | 22 |
| Annotation | 16 |

## Forbidden

- No bitmap, photographic, or AI-generated images — pure vector, native diagrams, native charts, and native tables only (user)
- No high-risk missing-glyph Unicode symbols such as ↗ ↘ ▸ ➔ — use standard ASCII/basic arrows (→ ← ↑ ↓) or bundled vector icons (user)
- No tiny 9–10pt clutter; maintain crisp body and label typography at >= 13–14pt median with zero redundant stacked nested boxes (user)
