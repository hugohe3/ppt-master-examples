<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en-GB
- audience: Seed-stage climate-tech and B2B vertical SaaS venture capital partners and principals evaluating European decarbonization infrastructure, reading both live and forwarded asynchronously
- objective: Persuade seed investors that Europe's legislated residential heat-pump rebound is now constrained by certified installer capacity rather than demand and that Heatline solves multi-month crew scheduling, so they distinguish verified public evidence from illustrative company projections and advance to diligence on the £4.2M seed ask
- core_message: Europe's residential heat-pump rollout is limited by installer capacity, not demand; Heatline is the capacity-planning operating system for multi-crew installation firms and is raising a £4.2M illustrative seed round
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: narrative, pyramid
- mode_behavior: Run the fundraising pitch as a disciplined narrative arc with a visual turn from the European capacity bottleneck into Heatline's planning layer; inside that arc every slide states its conclusion directly in the title backed by immediate evidence so forwarded decks read alone, while Appendix A and B drop the arc to act as high-density diligence retrieval ledgers.

## visual_style
- visual_style: custom
- visual_style_references: editorial, blueprint
- visual_style_behavior: Warm architectural paper structured by an editorial column grid, a consistent top claim hairline rule, and fine evidence closures rather than repetitive rounded-card grids; the blueprint layer supplies technical leader lines, dimension ticks, monospace measurement tags, and clean orthogonal product schematics; decoration stays near zero, thermal ember appears sparingly only on decisive evidence and the seed ask, and achieved vs illustrative/projected figures always differ in both color and shape/texture.

## colors
- background: #FAF6EF
- secondary_bg: #EFE8DC
- primary: #142238
- accent: #D4551B
- secondary_accent: #256B5B
- body_text: #1C2430
- secondary_text: #635B4F
- divider: #CFC3B1
- surface: #FFFFFF
- grid: #E4DDD0
- scrim: #142238
- image_rendering: custom
- image_rendering_references: corporate-photo, editorial
- image_rendering_behavior: Documentary-grade European architectural and industrial photography in crisp low-angle morning daylight with natural depth of field, authentic brick, copper, steel, and workwear textures graded softly toward warm paper highlights, deep slate shadows, and subtle copper accents matching the deck palette; one clear real-world subject with a quiet negative-space zone on one side for framing; no studio gloss, no posed stock smiles, no identifiable faces, and no synthetic text, logos, or rendered UI screens in frame.

## typography
- font_family: Calibri, sans-serif
- title_family: Segoe UI, sans-serif
- body_family: Calibri, sans-serif
- display_family: Segoe UI, sans-serif
- data_family: Consolas, monospace
- annotation_family: Consolas, monospace
- display: 88
- cover_title: 58
- title: 36
- subtitle: 28
- lead: 26
- body: 24
- data: 20
- annotation: 18
- footnote: 16

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/flame, tabler-outline/bolt, tabler-outline/tools, tabler-outline/users, tabler-outline/calendar, tabler-outline/clock, tabler-outline/route, tabler-outline/certificate, tabler-outline/building-factory, tabler-outline/home, tabler-outline/trending-up, tabler-outline/chart-line, tabler-outline/target, tabler-outline/alert-triangle, tabler-outline/coin, tabler-outline/file-text, tabler-outline/shield-check, tabler-outline/stack-2

## images
- p01: images/cover_heatpump_dawn.jpg | source=ai | crop=adaptive
- p03: images/problem_installer_yard.jpg | source=ai | crop=adaptive
- p04: images/solution_site_survey.jpg | source=ai | crop=adaptive
- p10: images/gtm_regional_crews.jpg | source=ai | crop=adaptive

## page_visualizations
- P02: chart/column_chart
- P03: chart/column_chart
- P06: chart/line_chart
- P07: chart/waterfall_chart
- P08: table/record_table
- P09: table/comparison_matrix
- P12: chart/stacked_bar_chart
- P14: table/record_table
- P15: table/metric_table

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: breathing
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: dense
- P11: breathing
- P12: dense
- P13: anchor
- P14: dense
- P15: dense

## pptx_structure
- mode: flat
- template_reuse_scope: style

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
