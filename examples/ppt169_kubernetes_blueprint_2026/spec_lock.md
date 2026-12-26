<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: Backend engineers, platform/SRE engineers, and technical architects learning or reviewing Kubernetes cluster internals
- objective: Present a complete, presentation-ready engineering architecture blueprint of Kubernetes from Control Plane to Pod lifecycle, networking, storage, HA, and self-healing / Understand every layer's exact component boundaries, API Server communication spine, declarative reconciliation, scheduling, Pod termination, Service/DNS routing, CSI storage decoupling, and production HA/redline rules
- core_message: Two planes and one API Server spine: every cluster control action flows through kube-apiserver to etcd, while declarative controllers, CRI/CNI/CSI interfaces, and Raft quorum discipline keep workloads resilient within clear recovery boundaries
- consumption_mode: balanced

## project
- outline_mode: unrestricted
- page_count: 13

## visual_style
- visual_style: blueprint

## colors
- bg: #0B1626
- secondary_bg: #0F1D32
- primary: #38BDF8
- accent: #326CE5
- secondary_accent: #2DD4BF
- text: #E6F0FA
- secondary_text: #94B0CC
- divider: #1F3A5F
- alert: #F59E0B
- danger: #F87171

## typography
- title_family: Arial, Microsoft YaHei
- body_family: Arial, Microsoft YaHei
- body: 18
- title: 34
- subtitle: 22
- annotation: 16
- font_family: Arial, Microsoft YaHei

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No bitmap, photographic, or AI-generated images — pure vector, native diagrams, native charts, and native tables only (user)
- No high-risk missing-glyph Unicode symbols such as ↗ ↘ ▸ ➔ — use standard ASCII/basic arrows (→ ← ↑ ↓) or bundled vector icons (user)
- No tiny 9–10pt clutter; maintain crisp body and label typography at >= 13–14pt median with zero redundant stacked nested boxes (user)
