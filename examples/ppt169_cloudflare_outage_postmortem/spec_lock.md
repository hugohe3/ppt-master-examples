<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en-US
- audience: Site Reliability Engineers, infrastructure architects, and engineering leadership reviewing global edge outage resilience
- objective: Reconstruct the Nov 18, 2025 Cloudflare global outage from primary evidence, trace its ClickHouse and FL2 Rust mechanisms, compare systemic patterns with Jul 2, 2019, and audit published corrective actions including NO DATA governance gaps / Accept verified UTC facts without blame, recognize recurring global-config-push failure patterns, and enforce validation, progressive rollout, and independent kill switches
- core_message: Treat internal configuration pipelines like untrusted input with hard schema filters, progressive rollout, and independent kill switches so no metadata change can crash edge proxies globally
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 12

## mode
- mode: briefing

## visual_style
- visual_style: swiss-minimal

## colors
- bg: #FFFFFF
- secondary_bg: #F6F7F9
- primary: #18222D
- accent: #B92B27
- secondary_accent: #B45309
- text: #18222D
- secondary_text: #4A5568
- divider: #CBD5E1

## icons
- library: tabler-outline
- inventory: tabler-outline/alert-triangle, tabler-outline/alert-circle, tabler-outline/clock, tabler-outline/database, tabler-outline/database-x, tabler-outline/server, tabler-outline/cpu, tabler-outline/shield, tabler-outline/shield-check, tabler-outline/activity, tabler-outline/terminal, tabler-outline/power, tabler-outline/route, tabler-outline/refresh, tabler-outline/help-circle, tabler-outline/check, tabler-outline/external-link, simple-icons/cloudflare
- stroke_width: 2

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: dense
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: breathing
- P10: dense
- P11: dense
- P12: anchor

## pptx_structure
- template_reuse_scope: style
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images or web raster images (user)
- No green or teal status colors mixed alongside red and slate; express healthy, baseline, or recovered states through deep slate, neutral gray, and explicit text labels (user)
- No fabricated owners, target dates, or verification gates for unpublished Nov 18, 2025 remediation items; mark missing governance fields explicitly as NO DATA (user)
- No unlabeled schematic curves; any illustrative 5-minute oscillation chart must be explicitly tagged schematic/illustrative (user)
