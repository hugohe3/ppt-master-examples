<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en-US
- audience: Systems engineers, software architects, and backend/edge developers
- objective: Present an authoritative technical architecture talk and field reference on why SQLite is everywhere: its deployment scale, serverless in-process model, 8-layer engine, file format, WAL concurrency, 590x testing culture, public-domain governance, and official selection criteria / Engineers accurately understand SQLite internals and apply the official 3-question checklist to decide between SQLite and client/server databases
- core_message: SQLite is not a replacement for Oracle — it is a zero-configuration, single-file, 590x-tested replacement for fopen() built for local, edge, and moderate-traffic web workloads
- consumption_mode: balanced

## project
- outline_mode: unrestricted
- page_count: 12

## mode
- mode: custom
- mode_behavior: Technical architecture briefing paired with progressive systems decomposition — each slide opens with a crisp engineering claim, unfolds internal mechanics visually, and retains standalone field-reference accuracy.
- mode_references: briefing, instructional

## visual_style
- visual_style: custom
- visual_style_behavior: Engineering field-reference aesthetic pairing deep SQLite blueprint navy bookends (Cover and Closing) with luminous crisp technical-paper inner spreads, hairline architectural grids, disciplined SQLite azure and WAL emerald teal functional accents, amber tradeoff highlights, generous breathing room, and elevated body/label legibility (>= 13.5 pt median) without redundant card-box stacking.
- visual_style_references: blueprint, data-journalism

## colors
- bg: #F8FAFC
- secondary_bg: #EDF2F7
- primary: #0F2B46
- accent: #0073B7
- secondary_accent: #0D9488
- text: #0F2B46
- secondary_text: #475569
- divider: #CBD5E1

## images
- image_01: images/cover_file_stack_fit.jpg | source=user | crop=adaptive
- image_02: images/closing_file_stack_dim.jpg | source=user | crop=adaptive

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images or newly fetched web images (user)
- No high-risk missing-glyph Unicode symbols such as ↗ ↘ ▸ ➔ (user)
