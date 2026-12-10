<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en-US
- audience: Site-reliability engineers, platform architects, incident commanders, and engineering leaders relying on global edge infrastructure, plus asynchronous reliability reviewers
- objective: Record a source-anchored forensic reconstruction of the 18 November 2025 Cloudflare outage so readers can state the 11:28–17:06 UTC window, trace the ClickHouse-to-Rust-panic chain, explain the 58× detection-to-diagnosis gap and FL2/FL1 split, recognize the recurring 2019/2025 global-config condition, and audit published commitments and open gaps without fabricated data.
- core_message: A routine ClickHouse permissions change at 11:05 UTC doubled a Bot Management feature file past a hardcoded 200-feature cap, crashing FL2 proxies with HTTP 5xx and zeroing FL1 bot scores, while 5-minute cluster oscillation disguised the internal defect as an attack for nearly three hours.
- consumption_mode: text

## mode
- mode: custom
- mode_references: briefing, narrative
- mode_behavior: Combine briefing factual completeness, blameless neutrality, and scan-ready tabular/chart lookup with a narrative investigative arc from incident verdict and scope through symptom confusion, 5-minute oscillation, code mechanism, four converging factors, 2019 vs 2025 comparison, and closing accountability.

## visual_style
- visual_style: custom
- visual_style_references: swiss-minimal, data-journalism
- visual_style_behavior: Bright flat Swiss-editorial publication aesthetic on stark white (#FFFFFF) and subtle light-paper (#F7F8FA / #F1F4F7) surfaces anchored by a full-height charcoal-slate (#1C2630) structural left spine on P01 and P12, crisp 0–2 px rectangular architectural frames, single-weight hairline rules (#D7DDE3), generous negative space, calibrated inline native charts, ruled semantic tables, verbatim monospace code plates, zero shadows or gradients, and strict 4-state operational severity color discipline.

## colors
- background: #FFFFFF
- secondary_bg: #F7F8FA
- surface: #F1F4F7
- primary: #1C2630
- accent: #B4342C
- secondary_accent: #2E7D5B
- degraded: #B7791F
- normal: #4A5568
- body_text: #1F2933
- secondary_text: #52606D
- divider: #D7DDE3
- grid: #E4E8EC

## typography
- font_family: Arial, sans-serif
- title_family: Arial, sans-serif
- body_family: Arial, sans-serif
- data_family: Consolas, monospace
- code_family: Consolas, monospace
- display_family: Consolas, monospace
- label_family: Consolas, monospace
- cover_title: 48
- display: 44
- title: 32
- subtitle: 22
- lead: 20
- body: 18
- data: 15
- code: 14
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
- P08: breathing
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
