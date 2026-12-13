<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en-US
- audience: Designers, developers, marketers, and product builders who make weekly color choices in interfaces, presentations, and print without formal color-science training
- objective: Teach the practical mechanics of color—light physics, retinal cones, perceptual spaces, simultaneous contrast, CVD, and WCAG engineering—through live optical demonstrations and two studio exercises so participants can diagnose and build accessible palettes unaided
- core_message: Color is not pigment magic—it is light interpreted by three retinal cones, shifted by surrounding context, and governed by measurable luminance and accessibility rules rather than fixed color-wheel formulas
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: instructional
- mode_behavior: Builds on instructional under the workshop-teaching pedagogical arc: state observable outcomes, establish the minimum physical or perceptual mechanism needed to act, prove it with worked specimens and real data, hand it over in two distinct timed studio exercises, and close with an actionable toolkit while separating physical fact, accessibility standard, and design convention.

## visual_style
- visual_style: custom
- visual_style_references: swiss-minimal, editorial
- visual_style_behavior: Combines swiss-minimal modular grid precision, hairline rules, and architectural negative space with editorial specimen typography, margin kickers, and structured reference columns on strictly neutral warm studio paper so saturated color appears exclusively inside optical diagrams, live contrast specimens, data charts, and artwork studies, while exercise slides shift into a crisp studio-lab frame with an explicit timing header.

## colors
- background: #FAF8F4
- secondary_bg: #F0EDE6
- primary: #1D2024
- accent: #2563EB
- secondary_accent: #D9532F
- body_text: #1D2024
- secondary_text: #575C66
- divider: #D8D2C5
- surface: #FFFFFF
- grid: #E8E3D8
- positive: #1F7A4D
- warning: #B45309
- negative: #B91C1C
- image_rendering: custom
- image_rendering_references: minimalist-swiss, editorial
- image_rendering_behavior: Synthesizes minimalist-swiss geometric clarity, crisp optical alignments, and generous negative space with editorial paper-and-glass studio materiality and restrained flat shading; optical specimens display accurate spectral colors against strictly neutral warm off-white or transparent plates, with uniform charcoal structural outlines where diagrammatic and zero synthetic text inside generated pixels.

## typography
- font_family: Segoe UI, sans-serif
- title_family: Cambria, serif
- body_family: Segoe UI, sans-serif
- display_family: Cambria, serif
- code_family: Consolas, monospace
- cover_title: 64
- display: 48
- title: 34
- subtitle: 24
- lead: 22
- body: 20
- label: 16
- annotation: 14
- footnote: 13

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/prism-light, tabler-outline/sun, tabler-outline/eye, tabler-outline/eye-off, tabler-outline/device-desktop, tabler-outline/printer, tabler-outline/layers-intersect, tabler-outline/adjustments, tabler-outline/contrast-2, tabler-outline/palette, tabler-outline/color-swatch, tabler-outline/flask, tabler-outline/clock, tabler-outline/accessible, tabler-outline/scale, tabler-outline/ruler-2, tabler-outline/circle-check, tabler-outline/alert-triangle, tabler-outline/bulb, tabler-outline/book, tabler-outline/tools, tabler-outline/external-link

## images
- p01: images/cover_prism_optics.jpg | source=ai | crop=adaptive
- p04: images/optical_eye_diagram.png | source=ai | crop=no-crop
- p08: images/hokusai_great_wave.jpg | source=web | crop=no-crop
- p14: images/studio_color_deck_plate.png | source=ai | crop=no-crop

## page_visualizations
- P04: chart/column_chart
- P05: table/comparison_matrix
- P06: chart/column_chart
- P10: chart/horizontal_bar_chart
- P11: table/record_table

## page_rhythm
- P01: anchor
- P02: breathing
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: breathing
- P08: dense
- P09: anchor
- P10: dense
- P11: dense
- P12: anchor
- P13: dense
- P14: breathing

## pptx_structure
- mode: flat
- template_reuse_scope: style

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
