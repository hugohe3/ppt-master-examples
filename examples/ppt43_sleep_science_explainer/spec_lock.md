<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1024 768
- format: PPT 4:3

## communication
- primary_language: en-US
- audience: Non-specialist adult readers and public-science lecture attendees curious about everyday sleep biology without jargon
- objective: Explain the two-process biological engine, overnight sleep architecture, memory consolidation vs. active brain-clearance debate, real-world safety/health stakes, and evidence-tested sleep myths so listeners leave able to explain sleep biology accurately and distinguish settled consensus from active scientific debate.
- core_message: Sleep is an active, two-engine biological cycle (homeostatic pressure plus circadian clock) that organizes distinct stages, consolidates memory, and guards health and road safety, even as brain waste clearance remains actively debated.
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: instructional
- mode_behavior: Step-by-step science-explainer exposition anchored in instructional progression — open on familiar experience, pose an unresolved puzzle, introduce one concept before its technical term, ground abstractions in explicit visual analogy with a stated breaking point, test everyday myths calmly against lab evidence, spotlight active scientific debate honestly, and return to tonight's sleep with actionable clarity.

## visual_style
- visual_style: custom
- visual_style_references: paper-cut
- visual_style_behavior: Tactile layered cut-paper craft on a warm matte ivory paper ground (#FAF7F0), where stacked cardstock sheets, soft inter-layer shadows, tabbed headings, and subtle organic cut edges physically separate biological concepts without monotonous card grids; fixed semantic paper colors (Night Indigo for Process S & deep N3, Solar Amber for Process C & circadian timing, Terracotta Coral for REM, active debate & hazard, Sage Teal for settled consensus) always paired with text labels or duotone icons, zero decorative floating molecules or glowing sci-fi brains.

## colors
- background: #FAF7F0
- secondary_bg: #F0E9DC
- primary: #1F3A5F
- accent: #C97A16
- secondary_accent: #C84B31
- body_text: #1B2432
- secondary_text: #4E5B6E
- divider: #D8CEBC
- positive: #2A7B6F
- surface: #FFFFFF
- grid: #E6DEC9
- image_rendering: custom
- image_rendering_references: paper-cut, vector-illustration
- image_rendering_behavior: Tactile layered cut-paper craft combined with clean flat explanatory zoning — slightly organic scissor-cut cardstock silhouettes with soft 8-12% inter-layer shadows and subtle matte paper grain, strictly keyed to Night Indigo (#1F3A5F), Solar Amber (#C97A16), Terracotta Coral (#C84B31), Sage Teal (#2A7B6F), and Warm Ivory (#FAF7F0), zero outlines on paper edges, zero embedded text, zero sci-fi ornament.

## typography
- font_family: Segoe UI, Arial, sans-serif
- title_family: Trebuchet MS, Segoe UI, sans-serif
- body_family: Segoe UI, Arial, sans-serif
- display_family: Trebuchet MS, Segoe UI, sans-serif
- cover_title_family: Trebuchet MS, Segoe UI, sans-serif
- hero_number_family: Trebuchet MS, Segoe UI, sans-serif
- cover_title: 54
- hero_number: 52
- title: 34
- subtitle: 26
- lead: 24
- body: 22
- annotation: 16
- footnote: 14

## icons
- library: phosphor-duotone
- inventory: phosphor-duotone/moon-stars, phosphor-duotone/sun-horizon, phosphor-duotone/clock, phosphor-duotone/hourglass-high, phosphor-duotone/gauge, phosphor-duotone/coffee, phosphor-duotone/lock-key, phosphor-duotone/eye, phosphor-duotone/brain, phosphor-duotone/waves, phosphor-duotone/waveform, phosphor-duotone/bed, phosphor-duotone/flask, phosphor-duotone/scales, phosphor-duotone/car, phosphor-duotone/heartbeat, phosphor-duotone/warning, phosphor-duotone/dna, phosphor-duotone/shield-check, phosphor-duotone/book-open-text, phosphor-duotone/question, phosphor-duotone/drop-half-bottom

## images
- p01: images/cover_sleep_night.jpg | source=ai | crop=adaptive
- p06: images/circadian_clock_cut.png | source=ai | crop=no-crop
- p10: images/memory_transfer_cut.png | source=ai | crop=no-crop

## page_rhythm
- P01: anchor
- P02: dense
- P03: breathing
- P04: dense
- P05: dense
- P06: dense
- P07: breathing
- P08: dense
- P09: dense
- P10: breathing
- P11: dense
- P12: dense
- P13: dense
- P14: dense
- P15: anchor

## page_visualizations
- P02: chart/grouped_bar_chart
- P03: chart/column_chart
- P05: chart/line_chart
- P08: chart/donut_chart
- P13: table/comparison_matrix
- P14: table/record_table

## pptx_structure
- mode: flat
- template_reuse_scope: style

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
