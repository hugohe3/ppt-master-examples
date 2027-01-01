<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: Distributed systems engineers, computer science graduate students, and technical architects studying Raft
- objective: Explain the Raft consensus algorithm (USENIX ATC'14 §1–§11) systematically with engineering rigor, native tables/charts/equations, and interactive safety proofs / Understand why Raft decomposes Paxos into leader election, log replication, and safety, verify core invariants and Fig. 8/Fig. 10 failure traps, and apply production extensions and timing parameters
- core_message: Understandability is a first-class systems goal: strong leadership, orthogonal decomposition, and state-space reduction deliver Paxos-equivalent safety in a directly implementable protocol
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 14

## mode
- mode: instructional

## visual_style
- visual_style: custom
- visual_style_behavior: Academic distributed-systems engineering blueprint marrying deep navy bookend cover/closing canvases (`#0B192C` / `#0F223D`) with crisp pale-blueprint and paper-white inner slides (`#F8FAFC` / `#FFFFFF`), sharp Swiss-grid alignment, single-weight schematic rules, clean monospace protocol identifiers, generous negative space, and transparent 3D isometric assets floating cleanly without dark backing boxes or nested card bloat.
- visual_style_references: blueprint, swiss-minimal

## colors
- bg: #F8FAFC
- secondary_bg: #0B192C
- primary: #1D4ED8
- accent: #0D9488
- secondary_accent: #D97706
- text: #0F172A
- secondary_text: #475569
- divider: #CBD5E1

## typography
- title_family: Microsoft YaHei, Segoe UI
- body_family: Microsoft YaHei, Segoe UI
- code_family: Consolas, Microsoft YaHei
- body: 18
- title: 36
- subtitle: 20
- annotation: 15
- font_family: Space Grotesk, Noto Sans SC / Inter, Noto Sans SC

## images
- image_01: images/cover_iso_fit.jpg | source=user | crop=adaptive
- image_02: images/iso_rack_fit.png | source=user | crop=no-crop
- image_03: images/iso_logstack_fit.png | source=user | crop=no-crop
- image_04: images/iso_shield_fit.png | source=user | crop=no-crop
- image_05: images/iso_snapshot_fit.png | source=user | crop=no-crop

## page_rhythm
- P01: anchor
- P02: dense
- P03: breathing
- P04: dense
- P05: breathing
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: dense
- P11: dense
- P12: dense
- P13: dense
- P14: anchor

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Do not generate or fetch any new external images; reuse only the 5 pre-staged isometric assets (user)
- Do not place dark backdrop boxes behind transparent RGBA isometric slices (user)
- Do not use tiny 10pt body text or high-risk missing-glyph Unicode symbols such as ↗ ↘ ▸ ➔ (user)
