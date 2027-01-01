<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en-US
- audience: Machine learning engineers, AI researchers, and technical practitioners seeking a rigorous architectural walkthrough of the 2017 Transformer paper
- objective: Explain the problem the Transformer solved, its encoder-decoder architecture, scaled dot-product and multi-head equations, Table 1 complexity bounds, WMT 2014 empirical benchmarks, training recipe, ablations, and long-term impact / Understand why pure self-attention eliminates sequential bottlenecks, trace Q/K/V and positional encoding math, verify BLEU and FLOPs dominance, and connect the 2017 paper to modern foundation models
- core_message: Dispensing with recurrence and convolutions entirely via multi-head self-attention achieves O(1) sequential operations and path length while setting new WMT 2014 state of the art (28.4 EN-DE, 41.8 EN-FR BLEU) in 3.5 days on 8×P100 GPUs
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 15

## mode
- mode: custom
- mode_behavior: Rigorous academic paper architectural walkthrough combining first-principles mechanism explanation, native OMML equations, quantitative empirical benchmarks, and reproducible training specifications across all 15 sheets.
- mode_references: instructional

## visual_style
- visual_style: custom
- visual_style_behavior: Unified Prussian-Navy academic cyanotype drafting-sheet identity across all 15 slides (`#0B1F3A` deep navy ground, subtle transparent blueprint drafting grid, crisp thin hairline frames, coordinate registration ticks, open schematic breathing room, elevated `#15325A` formula/table bays, and restrained `#F5A623` amber-gold focal highlights).
- visual_style_references: blueprint

## colors
- bg: #0B1F3A
- secondary_bg: #10284A
- primary: #7FB3D5
- accent: #F5A623
- secondary_accent: #38BDF8
- text: #E8F1FA
- secondary_text: #B4CBE0
- divider: #3C5A80

## typography
- title_family: Cambria, serif
- body_family: Segoe UI, sans-serif
- code_family: Consolas, monospace
- body: 20
- title: 38
- subtitle: 26
- annotation: 15
- code: 16
- font_family: Source Serif 4 / Inter

## icons
- library: tabler-outline
- inventory: tabler-outline/cpu, tabler-outline/stack-3, tabler-outline/network, tabler-outline/math, tabler-outline/chart-bar, tabler-outline/clock, tabler-outline/bolt, tabler-outline/eye, tabler-outline/book-2, tabler-outline/compass, tabler-outline/adjustments, tabler-outline/git-branch, tabler-outline/table, tabler-outline/wave-sine, tabler-outline/lock, tabler-outline/alert-triangle, tabler-outline/external-link, tabler-outline/route
- stroke_width: 2

## images
- image_01: images/cover_transformer_blueprint.jpg | source=user | crop=adaptive

## page_rhythm
- P01: anchor
- P02: anchor
- P03: breathing
- P04: dense
- P05: dense
- P06: dense
- P07: breathing
- P08: dense
- P09: dense
- P10: dense
- P11: dense
- P12: dense
- P13: dense
- P14: breathing
- P15: anchor

## page_visualizations
- P09: table/comparison_matrix
- P10: chart/horizontal_bar_chart
- P11: chart/scatter_chart
- P12: chart/line_chart
- P13: chart/column_chart

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Never print internal Fact IDs (F001–F099) or source filenames in any slide SVG or speaker note (user)
- Never use literal `!!` inside any SVG `id` attribute (user)
- No AI-generated images — reuse only the supplied cover blueprint and pure native vector/chart/table/math elements (user)
