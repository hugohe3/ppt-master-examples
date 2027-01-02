<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en-US
- audience: Machine learning engineers, researchers, and technical practitioners seeking a rigorous architectural breakdown of the original 2017 Transformer paper
- objective: Explain the Transformer architecture, mathematical mechanisms, computational complexity proof, training recipe, WMT 2014 empirical benchmarks, ablations, and post-2017 lineage / Understand why dispensing with recurrence and convolutions unlocked O(1) parallel training and constant-length dependency routing, and retain exact dimensions, formulas, and empirical evidence
- core_message: Self-attention replaces sequential recurrence with constant-depth parallel routing—delivering 28.4 BLEU on WMT 2014 EN–DE and 41.8 BLEU on EN–FR at a fraction of prior compute while establishing the architectural blueprint for modern AI
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 15

## colors
- bg: #F7F9FC
- secondary_bg: #FFFFFF
- primary: #14355E
- accent: #D99326
- secondary_accent: #4A74A8
- text: #162231
- secondary_text: #4B5D73
- divider: #CBD5E1

## icons
- library: tabler-outline
- inventory: tabler-outline/adjustments, tabler-outline/bolt, tabler-outline/book-2, tabler-outline/chart-bar, tabler-outline/clock, tabler-outline/compass, tabler-outline/cpu, tabler-outline/eye, tabler-outline/filter, tabler-outline/git-branch, tabler-outline/layers-linked, tabler-outline/link, tabler-outline/lock, tabler-outline/math, tabler-outline/network, tabler-outline/rocket, tabler-outline/table, tabler-outline/target, tabler-outline/wave-sine
- stroke_width: 2

## images
- image_01: images/cover_transformer_blueprint.jpg | source=user | crop=adaptive

## page_rhythm
- P01: anchor
- P02: anchor
- P03: dense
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
- P14: breathing
- P15: anchor

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images (user)
- No 3-way RGB color soup — stay within dominant Prussian blueprint navy plus warm complementary drafting gold over technical neutrals (user)
- Never leak internal F0xx fact IDs into visible slides or speaker notes (user)
