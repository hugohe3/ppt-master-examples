<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: Distributed-systems engineers, graduate systems researchers, and infrastructure architects
- objective: Explain the complete Raft consensus algorithm (USENIX ATC '14) from first principles through state transitions, safety proofs, practical engineering extensions, and controlled empirical evidence / Understand Raft's orthogonal decomposition, exact Figure 2 RPC/state contract, Figure 8 subtle commit pitfall, Figure 3 safety invariants, joint consensus, CoW snapshots, and empirical evaluation
- core_message: Understandability is a first-class systems-design goal: strong leadership, unidirectional log flow, and state-space reduction yield a consensus protocol as fast and safe as Paxos yet demonstrably easier to learn, verify, and implement
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 14

## colors
- bg: #0B1524
- secondary_bg: #F6F8FB
- primary: #1D6FA5
- accent: #D97706
- secondary_accent: #0EA5E9
- text: #141B24
- secondary_text: #4A5A6D
- divider: #CBD5E1

## icons
- library: tabler-outline
- inventory: tabler-outline/server, tabler-outline/cpu, tabler-outline/network, tabler-outline/shield, tabler-outline/clock, tabler-outline/database, tabler-outline/code, tabler-outline/check, tabler-outline/alert-circle, tabler-outline/lock, tabler-outline/users-group, tabler-outline/layers-linked, tabler-outline/git-branch, tabler-outline/refresh, tabler-outline/file-text, tabler-outline/chart-bar
- stroke_width: 2

## images
- image_01: images/cover_iso_fit.jpg | source=user | crop=adaptive
- image_02: images/iso_rack_fit.png | source=user | crop=no-crop
- image_03: images/iso_logstack_fit.png | source=user | crop=no-crop
- image_04: images/iso_shield_fit.png | source=user | crop=no-crop
- image_05: images/iso_snapshot_fit.png | source=user | crop=no-crop

## page_rhythm
- P01: anchor
- P02: dense
- P03: anchor
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: dense
- P11: dense
- P12: dense
- P13: dense
- P14: anchor

## page_visualizations
- P04: table/record_table
- P09: table/comparison_matrix
- P12: chart/grouped_bar_chart
- P13: chart/line_chart

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images (user)
- No 4-color neon cyan+emerald+amber+red traffic-light rainbow palette (user)
- No gratuitous every-box entrance animations on static tables, charts, or reference slides (user)
