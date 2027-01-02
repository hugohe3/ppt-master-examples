<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: zh-CN
- audience: Natural-history museum exhibition visitors, science briefing audiences, and marine science enthusiasts
- objective: Systematically reveal Earth's vertical ocean column from sea level (0 m) to the 10,909 m Challenger Deep through verified oceanographic measurements, physical laws, extreme biological adaptations, and deep-submergence exploration milestones / Build an accurate mental scale of vertical ocean depth, grasp hydrostatic pressure and light attenuation laws, and appreciate how modern submersibles and Seabed 2030 map Earth's last frontier
- core_message: Although oceans cover 70.8% of Earth and 90% of marine life crowds into the sunlit top 1.8% (0–200 m), chemosynthesis, piezophilic biology, and full-ocean-depth crewed submersibles prove that life and human discovery extend down to 1,100 atm in the Mariana Trench
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 14

## colors
- bg: #F6F8FA
- secondary_bg: #EDF2F7
- primary: #0D243B
- accent: #C84B28
- secondary_accent: #1D5B8C
- text: #133B5C
- secondary_text: #4A657D
- divider: #CBD5E1

## typography
- display_family: Space Grotesk, Noto Sans SC
- title_family: Source Serif 4, Noto Serif SC
- body_family: Inter, Noto Sans SC
- data_family: IBM Plex Mono, Noto Sans SC
- body: 18
- title: 36
- subtitle: 22
- annotation: 13
- display: 200
- font_family: Inter, Noto Sans SC

## images
- image_01: images/sperm_whale_cutout.png | source=ai | crop=no-crop
- image_02: images/manta_ray_cutout.png | source=ai | crop=no-crop
- image_03: images/giant_squid_cutout.png | source=ai | crop=no-crop
- image_04: images/submersible_cutout.png | source=ai | crop=no-crop
- image_05: images/hydrothermal_vent_plate.jpg | source=ai | crop=adaptive
- image_06: images/seabed_horizon_plate.jpg | source=ai | crop=adaptive
- image_07: images/world_trenches_map.png | source=script | crop=no-crop

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: breathing
- P05: dense
- P06: dense
- P07: breathing
- P08: dense
- P09: dense
- P10: breathing
- P11: anchor
- P12: dense
- P13: dense
- P14: anchor

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No tinted card boxes with top or left accent stripes (`0` box-stripe cards across all 14 slides) (user)
- No invented oceanographic statistics or unverified numbers (user)
- No vivid bioluminescent cyan text or muddied cyan accents on light paper grounds (user)
- No raw LaTeX braces (`_{...}` / `^{...}`) inside visible `<text>` fallback strings (user)
- No decorative irregular clip paths on fine charts, maps, or specimen cutouts that distort scientific fidelity (user)
