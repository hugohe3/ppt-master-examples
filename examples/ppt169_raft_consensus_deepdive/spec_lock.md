<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- format: PPT 16:9
- viewBox: 0 0 1280 720

## communication
- primary_language: zh-CN
- audience: 分布式系统工程师、后端架构师及计算机科学高年级本科生/研究生
- objective: 以斯坦福扩展版论文为基准系统拆解 Raft 的可理解性设计、核心共识机制、工程扩展与实证评估，使听众能独立推演三态机、随机超时选主、Figure 8 安全性边界与工程落地细节。
- core_message: Raft 通过强领导者单向日志流与正交问题分解，在不牺牲安全性与效率前提下把分布式共识压缩为可直觉推理、可工程落地的清晰协议。
- consumption_mode: text

## mode
- mode: custom
- mode_references: instructional
- mode_behavior: Decompose the Stanford Raft paper into an ordered engineering progression from RSM & Paxos flaws through methodology, Figure 2 specification, core consensus mechanics, production extensions, and empirical proof, signposting each step clearly.

## visual_style
- visual_style: custom
- visual_style_references: blueprint
- visual_style_behavior: Cool slate-indigo distributed-systems engineering paper aesthetic using thin architectural hairlines, crisp zero-to-slight corner geometry, subtle blueprint grid cues, ASCII-only monospace kickers, transparent isometric 3D specimens, and varied per-slide technical macro layouts.

## colors
- background: #0D1623
- secondary_bg: #142235
- primary: #38BDF8
- accent: #F59E0B
- secondary_accent: #34D399
- danger: #F87171
- body_text: #E6EDF5
- secondary_text: #94A3B8
- divider: #1F354D
- grid: #152538

## typography
- font_family: Microsoft YaHei, Arial, sans-serif
- title_family: Microsoft YaHei, Trebuchet MS, sans-serif
- body_family: Microsoft YaHei, Arial, sans-serif
- display_family: Microsoft YaHei, Trebuchet MS, sans-serif
- code_family: Consolas, monospace
- body: 18
- title: 34
- subtitle: 22
- lead: 20
- annotation: 14
- footnote: 13
- display: 52

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/server, tabler-outline/crown, tabler-outline/clock, tabler-outline/shield-check, tabler-outline/git-branch, tabler-outline/git-merge, tabler-outline/database, tabler-outline/bolt, tabler-outline/alert-triangle, tabler-outline/circle-check, tabler-outline/send, tabler-outline/refresh, tabler-outline/stack-2, tabler-outline/users, tabler-outline/terminal-2, tabler-outline/camera, tabler-outline/chart-bar, tabler-outline/lock

## images
- p01: images/cover_iso_fit.jpg | source=user | crop=adaptive
- p02: images/iso_rack_fit.png | source=user | crop=no-crop
- p07: images/iso_logstack_fit.png | source=user | crop=no-crop
- p08: images/iso_shield_fit.png | source=user | crop=no-crop
- p11: images/iso_snapshot_fit.png | source=user | crop=no-crop

## page_visualizations
- P04: table/record_table
- P09: table/record_table
- P12: chart/grouped_bar_chart
- P13: chart/line_chart

## page_rhythm
- P01: anchor
- P02: dense
- P03: breathing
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

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- NEVER nest `<tspan>` inside a `<text>` that has (or inherits) `text-anchor="end"` or `text-anchor="middle"` (user)
- NEVER put Chinese/full-width characters inside `Consolas, monospace` (user)
- NEVER use tofu-prone Unicode symbols (`▾`, `▸`, `▪`) (user)
