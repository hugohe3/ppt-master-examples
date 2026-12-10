<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en-US
- audience: Site-reliability engineers, platform architects, incident commanders, and engineering leaders at organizations depending on global edge infrastructure.
- objective: Record a source-anchored forensic reconstruction of the 18 November 2025 Cloudflare outage, explain the SQL-to-Rust-panic mechanism and 5-minute oscillation trap, compare the 2019 vs 2025 systemic condition, and audit controls, commitments, and unresolved gaps so readers can restate every verified fact and open item from memory.
- core_message: A routine ClickHouse permissions change at 11:05 UTC doubled a Bot Management feature file past a hardcoded 200-feature preallocation limit, crashing FL2 proxies with HTTP 5xx and silently zeroing FL1 bot scores; 5-minute cluster oscillation masked the internal defect as a DDoS attack for 2h 53m, exposing the same unstaged global-config propagation risk behind Cloudflare's July 2019 outage.
- consumption_mode: text

## mode
- mode: custom
- mode_references: briefing, narrative
- mode_behavior: Combine briefing factual completeness, neutral non-blaming precision, and scan-ready tabular/chart evidence with a narrative tension-to-breakthrough forensic arc from impact and symptom confusion through root-cause mechanism and 6-year systemic comparison to accountability and unresolved audit gaps.

## visual_style
- visual_style: custom
- visual_style_references: dark-tech, data-journalism
- visual_style_behavior: Alternate high-contrast dark-tech obsidian-slate incident war-room anchor slides (#0B1220 with fine architectural micro-grids, crisp geometric framing, monospace telemetry badges, and luminous semantic accents) against publication-grade data-journalism cool-grey data spreads (#F4F6FA with clean white elevated panels, hairline rules, calibrated native charts, semantic tables, and source footers), reserving color strictly for semantic incident state.

## colors
- background: #F4F6FA
- secondary_bg: #FFFFFF
- dark_bg: #0B1220
- dark_surface: #131E32
- primary: #0F172A
- accent: #F38020
- secondary_accent: #0EA5E9
- critical: #E11D48
- degraded: #D97706
- recovered: #10B981
- body_text: #1E293B
- secondary_text: #475569
- dark_text: #F8FAFC
- dark_muted: #94A3B8
- divider: #CBD5E1
- grid: #1E293B

## typography
- font_family: Arial, sans-serif
- title_family: Arial, sans-serif
- body_family: Arial, sans-serif
- data_family: Consolas, monospace
- code_family: Consolas, monospace
- display_family: Consolas, monospace
- label_family: Consolas, monospace
- cover_title: 52
- display: 48
- title: 34
- subtitle: 24
- lead: 22
- body: 20
- data: 16
- code: 15
- annotation: 14
- footnote: 12

## icons
- library: chunk-filled
- inventory: chunk-filled/clock, chunk-filled/alarm-clock, chunk-filled/triangle-exclamation, chunk-filled/octagon-exclamation, chunk-filled/circle-x, chunk-filled/circle-checkmark, chunk-filled/circle-minus, chunk-filled/circle-question, chunk-filled/shield, chunk-filled/shield-check, chunk-filled/server, chunk-filled/database, chunk-filled/code, chunk-filled/terminal, chunk-filled/bolt, chunk-filled/globe, chunk-filled/lock-closed, chunk-filled/lock-open, chunk-filled/layers, chunk-filled/wrench, chunk-filled/link, chunk-filled/eye, chunk-filled/arrows-rotate-clockwise, chunk-filled/files, simple-icons/cloudflare, simple-icons/clickhouse, simple-icons/rust, simple-icons/cloudflareworkers

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: breathing
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: breathing
- P10: dense
- P11: dense
- P12: anchor

## page_visualizations
- P02: chart/horizontal_bar_chart
- P03: table/record_table
- P05: chart/area_chart
- P07: chart/column_chart
- P10: chart/grouped_bar_chart
- P11: table/record_table

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- NO Cambria (user)
- Zero AI image generation (user)
