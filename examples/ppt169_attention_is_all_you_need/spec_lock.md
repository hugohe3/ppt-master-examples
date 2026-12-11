<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en-US
- audience: Machine learning engineers, AI researchers, and technical practitioners seeking a rigorous architectural and mathematical walkthrough of the Transformer paper
- objective: Explain the Transformer architecture and its core attention mechanisms step by step, prove its complexity and compute-efficiency breakthroughs with paper benchmarks, and trace its lasting impact so the audience can derive the core equations and cite exact WMT 2014 metrics
- core_message: By dispensing with recurrence and convolutions entirely, the Transformer achieves O(1) path length and full parallelization — reaching 28.4 EN-DE and 41.8 EN-FR BLEU in 3.5 days on 8 GPUs at a fraction of prior training FLOPs
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: instructional
- mode_behavior: Progressive technical exposition: decompose the Transformer from the sequential bottleneck through full Encoder-Decoder architecture, core mathematical sub-layers, Table 1 complexity analysis, WMT 2014 benchmarks and FLOPs efficiency, training recipe, ablations, and 2017–2024 lineage, grounding every mechanism in an exact equation or annotated schematic before advancing.

## visual_style
- visual_style: custom
- visual_style_references: blueprint
- visual_style_behavior: Prussian-Navy Academic Blueprint / Cyanotype Drafting Sheet: deep navy blueprint drafting grounds with subtle coordinate gridlines, crisp single-weight hairline rules and registration ticks, thin outlined schematic geometry and dataflow connectors, flat schematic precision rather than heavy card shadows, academic serif titles optically matched to Cambria Math formulas paired with clean sans body and monospace component codes/sheet stamps, and warm amber-gold highlighter strictly reserved for focal equations, Transformer SOTA breakthroughs, O(1) paths, and active states.

## colors
- background: #0B1F3A
- secondary_bg: #10284A
- surface: #15325A
- grid: #1D3E6B
- primary: #7FB3D5
- accent: #F5A623
- secondary_accent: #38BDF8
- body_text: #E8F1FA
- secondary_text: #B4CBE0
- divider: #3C5A80
- positive: #4ADE80
- negative: #F87171

## typography
- font_family: 'Segoe UI', sans-serif
- title_family: 'Cambria', serif
- body_family: 'Segoe UI', sans-serif
- display_family: 'Cambria', serif
- code_family: 'Consolas', monospace
- annotation_family: 'Consolas', monospace
- footer_family: 'Consolas', monospace
- cover_title: 56
- display: 46
- title: 34
- subtitle: 24
- lead: 22
- body: 20
- code: 16
- annotation: 16
- footnote: 14

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/cpu, tabler-outline/stack-2, tabler-outline/bolt, tabler-outline/clock, tabler-outline/wave-sine, tabler-outline/git-fork, tabler-outline/arrows-split, tabler-outline/lock, tabler-outline/database, tabler-outline/chart-bar, tabler-outline/adjustments-horizontal, tabler-outline/brain, tabler-outline/award, tabler-outline/world-code

## images
- cover_blueprint: images/cover_transformer_blueprint.jpg | source=user | crop=adaptive

## page_rhythm
- P01: anchor
- P02: anchor
- P03: breathing
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: dense
- P11: breathing
- P12: dense
- P13: dense
- P14: dense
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
