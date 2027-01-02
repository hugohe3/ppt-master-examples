<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en-US
- audience: Working designers, developers, and marketers who choose colors weekly but want grounded visual mechanics
- objective: Teach color from physical light and human physiology through perceptual contrast, harmony conventions, accessibility standards, and hands-on palette repair / Learners can diagnose failing contrast and CVD barriers, distinguish physical law from design convention, and build accessible palettes from real references
- core_message: Color is a biological and contextual signal, not paint on a static wheel — let luminance hierarchy lead, test for CVD and WCAG, and treat harmony rules as conventions
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 14

## mode
- mode: instructional

## visual_style
- visual_style: custom
- visual_style_behavior: Quiet optical-lab workshop grid on warm unbleached paper with strict achromatic slide chrome (charcoal ink, stone rules, recessed paper plinths) so saturated color appears exclusively inside optical physics demos, perceptual illusions, data specimens, CVD simulations, and artwork; reserve one quiet structural cobalt accent strictly for the two timed Studio Lab workbench slides (`P09` & `P12`), lab timer badges, and primary active links, following `workshop-teaching` functional callout and exercise-distinction discipline without ornamental clutter.
- visual_style_references: swiss-minimal, editorial, data-journalism, sketch-notes

## colors
- bg: #FAF8F4
- secondary_bg: #F0EDE6
- primary: #1D2024
- accent: #1E40AF
- secondary_accent: #4B5563
- text: #1D2024
- secondary_text: #525860
- divider: #D8D2C5

## typography
- title_family: 'Space Grotesk', sans-serif
- display_family: 'Space Grotesk', sans-serif
- body_family: 'Inter', sans-serif
- code_family: 'IBM Plex Mono', monospace
- body: 18
- title: 34
- subtitle: 20
- display: 56
- metric: 30
- data: 17
- annotation: 15
- code: 15
- footer: 12
- font_family: 'Inter', sans-serif

## icons
- library: tabler-outline
- inventory: tabler-outline/eye, tabler-outline/sun, tabler-outline/palette, tabler-outline/flask, tabler-outline/checklist, tabler-outline/alert-triangle, tabler-outline/check, tabler-outline/link, tabler-outline/compass, tabler-outline/contrast, tabler-outline/book, tabler-outline/layers-union, tabler-outline/clock, tabler-outline/tool, tabler-outline/chart-bar, tabler-outline/shield-check, tabler-outline/external-link, tabler-outline/microscope, tabler-outline/target-arrow
- stroke_width: 2

## images
- image_01: images/cover_prism_optics.jpg | source=user | crop=adaptive
- image_02: images/optical_eye_diagram.png | source=user | crop=no-crop
- image_03: images/hokusai_great_wave.jpg | source=user | crop=no-crop
- image_04: images/studio_color_deck_plate.png | source=user | crop=no-crop

## page_rhythm
- P01: anchor
- P02: anchor
- P03: dense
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
- P14: anchor

## page_visualizations
- P04: chart/column_chart
- P05: table/comparison_matrix
- P06: chart/horizontal_bar_chart
- P10: chart/horizontal_bar_chart
- P11: table/record_table

## pptx_structure
- template_reuse_scope: style
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Do not generate new AI images; reuse only the four provided visual assets (user)
- Do not crop or apply decorative geometric clip masks to Katsushika Hokusai's *Under the Wave off Kanagawa* (`hokusai_great_wave.jpg`); keep intact `no-crop` framing preserving the full print and calligraphy cartouche (user)
- Do not leak internal `F0xx` research fact IDs into visible slides or speaker notes (user)
- Do not introduce ambient chromatic chrome or unmotivated RGB traffic-light accents outside teaching specimens, data proofs, CVD demos, and the quiet cobalt Studio Lab chrome on `P09` and `P12` (user)
- Do not fabricate intermediate spectral curve data points for the Stockman & Sharpe (2000) cone fundamentals; chart only verified Bowmaker & Dartnall (1980) peak wavelengths (user)
