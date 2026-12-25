<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en-US
- audience: Infrastructure, SRE, and engineering leadership
- objective: Blameless technical postmortem dossier establishing root cause, systemic risk, and verification gaps / Understand the ClickHouse-to-FL2 failure chain, systemic 2019→2025 propagation risk, and concrete engineering guardrails
- core_message: Validate self-generated config like untrusted input, eliminate panicking runtime caps, and ship kill switches before global config push

## project
- outline_mode: unrestricted
- page_count: 12

## visual_style
- visual_style: swiss-minimal

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No images or AI-generated imagery (user)
- No F0xx internal identifier codes anywhere on slides or notes (user)
- No fabricated quantitative metrics; preserve NO DATA and UNCONFIRMED markers verbatim (user)
- No top-heavy hollow cards or excessive small boxed clutter; favor typographic hairlines and open grids with readable body and chart text (p50 >= 13.5 pt) (user)
