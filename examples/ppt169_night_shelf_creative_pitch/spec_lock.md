<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- format: PPT 16:9
- viewBox: 0 0 1280 720

## communication
- primary_language: en-US
- audience: Owner and core team of Fog & Fern Books (fictional independent bookstore) evaluating a late-autumn flagship creative campaign
- objective: Ground "The Night Shelf" in verified reading and bedtime-screen evidence, prove its creative range across street, bedside, and storefront rituals, and secure approval on an illustrative 6-week rollout, $16,000 production budget, and observable store-owned metrics
- core_message: People have not stopped loving books—screens simply took the night; "The Night Shelf" gives the last hour before sleep back to print, turning Fog & Fern Books into a nightly neighborhood ritual
- consumption_mode: balanced

## mode
- mode: custom
- mode_references: showcase, narrative
- mode_behavior: Combine narrative tension-and-turn persuasion in Act 1 with showcase visual-led impact in Act 2, then shift cleanly into plain factual client-decision clarity in Act 3 before a warm nocturnal closing ask.

## visual_style
- visual_style: custom
- visual_style_references: photo-editorial, editorial
- visual_style_behavior: Pair photo-editorial full-bleed nocturnal campaign spreads (generous quiet margins, subtle scrims only where overlay text requires legibility, zero competing agency frames) with editorial typographic discipline on evidence and production pages (literary serif headlines, clean sans body, monospace metadata, hairline structural rules, and plain factual parchment tables).

## colors
- background: #141A26
- secondary_bg: #F6F0E4
- primary: #1D2536
- accent: #D99B38
- secondary_accent: #4D6E5C
- body_text: #EFE8DA
- secondary_text: #9BA5B8
- divider: #2F3A4F
- ink_text: #1B212C
- parchment_muted: #5A5449
- parchment_surface: #EAE1D0
- parchment_divider: #D8CEBC
- amber_ink: #8C5A0B
- scrim: #0C1018
- image_rendering: custom
- image_rendering_references: warm-scene, editorial
- image_rendering_behavior: Merge warm-scene nocturnal tungsten lighting, deep midnight navy-espresso shadows, and tactile paper-and-wood warmth with editorial documentary framing, honest architectural scale, natural depth of field, and zero synthetic text or logos.

## typography
- font_family: Segoe UI, sans-serif
- title_family: Georgia, serif
- body_family: Segoe UI, sans-serif
- display_family: Segoe UI, sans-serif
- annotation_family: Consolas, monospace
- body: 22
- title: 38
- subtitle: 28
- lead: 26
- annotation: 16
- footnote: 14
- chapter_title: 50
- cover_title: 64
- hero_number: 72

## icons
- library: tabler-outline
- stroke_width: 2
- inventory: tabler-outline/book-2, tabler-outline/moon, tabler-outline/lamp, tabler-outline/device-mobile-off, tabler-outline/bookmark, tabler-outline/building-store, tabler-outline/map-pin, tabler-outline/calendar, tabler-outline/clock, tabler-outline/users, tabler-outline/info-circle, tabler-outline/sparkles

## images
- hero_night_shelf: images/hero_night_shelf.jpg | source=ai | crop=adaptive
- hero_night_shelf_dim: images/hero_night_shelf_dim.png | source=ai | crop=adaptive
- transit_poster_night: images/transit_poster_night.jpg | source=ai | crop=adaptive
- social_night_ritual: images/social_night_ritual.jpg | source=ai | crop=adaptive
- store_window_dusk: images/store_window_dusk.jpg | source=ai | crop=adaptive

## page_rhythm
- P01: anchor
- P02: breathing
- P03: dense
- P04: dense
- P05: breathing
- P06: anchor
- P07: breathing
- P08: breathing
- P09: dense
- P10: breathing
- P11: dense
- P12: dense
- P13: anchor
- P14: dense

## page_visualizations
- P03: chart/grouped_bar_chart
- P04: chart/horizontal_bar_chart
- P11: table/record_table
- P12: table/metric_table

## pptx_structure
- mode: flat
- template_reuse_scope: style

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- Every title is solid-colour native text (no text picture fills) (user)
- NEVER low-contrast gold body text on light (user)
