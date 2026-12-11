<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en
- audience: Software engineers at an internal tech talk who use client/server databases and may treat SQLite as a toy or test-only store
- objective: Explain why SQLite is the most widely deployed database engine through its evidence, architecture, file format, journaling, testing, and public-domain model so engineers can describe the layer stack and rollback-vs-WAL trade-offs and apply sqlite.org's checklist
- core_message: SQLite is everywhere because it competes with fopen(), not Oracle — an in-process, zero-configuration, single-file engine verified by test code 590× larger than the library and dedicated to the public domain
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: instructional, pyramid
- mode_behavior: Open with conclusion-level deployment evidence, teach the mechanism top-down through the eight-layer stack, B-tree page anatomy, and rollback-vs-WAL trade-offs in ordered annotated steps, establish engineering trust via verified test metrics and public-domain governance, and close with an actionable selection checklist. Titles state what each sheet proves or teaches.

## visual_style
- visual_style: custom
- visual_style_references: blueprint
- visual_style_behavior: Engineering drawing sheets on deep navy paper (#0B1F3A) with a faint drafting grid (#16305A) and hairline border (#2D4C74); single-weight pale-cyan technical linework (#8CC4EE, 2 px corners) with native Office preset cylinders, chevrons, arrows, diamonds, and brackets; one amber focal accent (#FFB547) per sheet; teal (#5ED3C4) for WAL / works-well / test mass and coral (#FF7A6B) for client/server exits and trade-off constraints; lower-right drawing-sheet title block (SHEET 01..10 + clickable sqlite.org source) on every content page; zero drop shadows.

## colors
- background: #0B1F3A
- secondary_bg: #11294B
- primary: #8CC4EE
- accent: #FFB547
- secondary_accent: #5ED3C4
- body_text: #EAF2FB
- secondary_text: #9FB6CF
- divider: #2D4C74
- grid: #16305A
- negative: #FF7A6B

## typography
- font_family: Segoe UI, sans-serif
- title_family: Trebuchet MS, sans-serif
- body_family: Segoe UI, sans-serif
- code_family: Consolas, monospace
- display_family: Trebuchet MS, sans-serif
- hero_family: Trebuchet MS, sans-serif
- body: 22
- title: 40
- subtitle: 28
- lead: 26
- annotation: 16
- footnote: 13
- code: 17
- kicker: 15
- cover_title: 76
- hero: 112

## icons
- library: tabler-outline
- stroke_width: 1.5
- inventory: tabler-outline/database, tabler-outline/file, tabler-outline/server, tabler-outline/device-mobile, tabler-outline/device-desktop, tabler-outline/device-tv, tabler-outline/car, tabler-outline/browser, tabler-outline/code, tabler-outline/binary, tabler-outline/stack-2, tabler-outline/lock, tabler-outline/shield-check, tabler-outline/bug, tabler-outline/test-pipe, tabler-outline/license, tabler-outline/network, tabler-outline/users, tabler-outline/bolt, tabler-outline/refresh, tabler-outline/file-zip, tabler-outline/circle-check, tabler-outline/circle-x, tabler-outline/alert-triangle, tabler-outline/settings-off, tabler-outline/certificate, tabler-outline/cpu, tabler-outline/world, tabler-outline/terminal-2, tabler-outline/feather, tabler-outline/external-link, tabler-outline/click, simple-icons/sqlite, simple-icons/android, simple-icons/apple, simple-icons/windows, simple-icons/firefoxbrowser, simple-icons/googlechrome, simple-icons/safari, simple-icons/skype, simple-icons/itunes, simple-icons/dropbox, simple-icons/python, simple-icons/php, simple-icons/quickbooks

## images
- cover: images/cover_file_stack_fit.jpg | source=user | crop=adaptive
- closing: images/closing_file_stack_dim.jpg | source=user | crop=adaptive

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: breathing
- P11: dense
- P12: anchor

## page_visualizations
- P06: chart/horizontal_bar_chart
- P07: table/comparison_matrix
- P09: table/metric_table
- P11: table/comparison_matrix

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- zero drop shadows (user)
