<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en-US
- audience: Seed-stage climate-tech and B2B SaaS investors in Europe
- objective: Persuade seed investors that Europe's residential heat-pump rollout is constrained by installer capacity rather than demand, prove Heatline's multi-month capacity OS wedge (illustrative company), and advance diligence toward a £4.2M seed round / Investors verify Europe's policy and workforce bottleneck from cited public sources, clearly distinguish illustrative Heatline metrics from verified public evidence, and engage on the £4.2M seed round
- core_message: Raising £4.2M Seed for a 24-month UK & DACH plan to scale Heatline's capacity operating system to £3.2M ARR across 180 installer branches (all Heatline figures explicitly illustrative; all external market, policy, and workforce facts verified from public sources)
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 15

## mode
- mode: narrative

## visual_style
- visual_style: custom
- visual_style_behavior: Architectural investor-pitch visual system combining Swiss-minimal modular grid precision with publication-grade data-journalism discipline. Deep Prussian-ink slate bookends (`P01` cover and `P15` closing appendix) frame crisp warm architectural paper interior spreads (`P02`–`P14`) structured by thin hairline rules, tabular lining figures, generous margins, and restrained semantic color punctuation — ember orange reserved for gaps, bottlenecks, and decisive asks, alpine green reserved for rebounds, positive growth, and Heatline advantage — with zero ornamental clutter or repeated card dumps.
- visual_style_references: swiss-minimal, data-journalism

## colors
- bg: #FAF8F4
- secondary_bg: #F2EFE8
- primary: #132234
- accent: #D9622B
- secondary_accent: #2C6E58
- text: #152538
- secondary_text: #5B6875
- divider: #D8D3C8

## typography
- title_family: Arial
- body_family: Calibri
- body: 20
- title: 38
- subtitle: 24
- annotation: 15
- font_family: Space Grotesk / Inter

## icons
- library: tabler-outline
- inventory: tabler-outline/flame, tabler-outline/thermometer, tabler-outline/home, tabler-outline/building, tabler-outline/users, tabler-outline/user-plus, tabler-outline/tool, tabler-outline/calendar, tabler-outline/clock, tabler-outline/shield-check, tabler-outline/checklist, tabler-outline/chart-bar, tabler-outline/trending-up, tabler-outline/coin, tabler-outline/school, tabler-outline/truck, tabler-outline/map-pin, tabler-outline/target, tabler-outline/alert-triangle, tabler-outline/database, tabler-outline/scale, tabler-outline/file-check, tabler-outline/award, tabler-outline/flag
- stroke_width: 2

## images
- image_01: images/cover_heatpump_dawn.jpg | source=user | crop=adaptive
- image_02: images/problem_installer_yard.jpg | source=user | crop=adaptive
- image_03: images/solution_site_survey.jpg | source=user | crop=adaptive
- image_04: images/gtm_regional_crews.jpg | source=user | crop=adaptive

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
- P10: breathing
- P11: breathing
- P12: dense
- P13: anchor
- P14: dense
- P15: anchor

## page_visualizations
- P02: chart/column_chart
- P06: chart/line_chart
- P07: chart/waterfall_chart
- P09: table/comparison_matrix
- P12: chart/stacked_bar_chart
- P13: chart/donut_chart
- P14: table/record_table

## pptx_structure
- template_reuse_scope: style
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Printing internal fact IDs (`F001`–`F099`) or source filenames in any slide SVG, table cell, or speaker note (user)
- Presenting illustrative Heatline company, product, team, traction, or financial metrics without explicit Illustrative labeling or mixing contracted Live ARR with pilots, pipeline, or projections (user)
- Presenting UK installer staffing shortage as the top barrier for all installers without preserving the 41% overall customer-demand nuance from Nesta's 345-firm survey (user)
- Generating new AI images or editing files outside `/root/ppt-master/projects/18_rebuild_heatline_seed_pitch_20261225` (user)
- Exceeding 2 full-width native tables across the 15-slide deck (user)
