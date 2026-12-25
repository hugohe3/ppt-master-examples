<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: en-US
- audience: Researchers and engineers in a research lab group meeting and paper reading seminar
- objective: Present ResearchStudio-Reel (arXiv:2607.04438v2) in constructive academic order — research gaps, prior work, five-skill architecture, benchmark results, qualitative comparison, operational costs, applications, and limitations — so peers can verify every claim against source evidence / Understand the shared-grounding, native-editable, and experience-level convergence design, evaluate aesthetics-vs-comprehension and runtime trade-offs, and judge fit for lab dissemination or reading groups
- core_message: ResearchStudio-Reel turns one paper PDF into a print-ready conference poster, narration-aligned talk video, and bilingual Word blog from one Paper2Assets bundle and binds them in Paper2Reel, leading automated poster aesthetics (3.56 vs 3.03 author ground-truth) while keeping every deliverable native-editable
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 18

## mode
- mode: custom
- mode_behavior: Build the argument in the constructive order a research audience expects — question, prior work, system overview, five-skill decomposition, observed results, controlled analysis, operational profile, applications, limitations, and conclusion — while holding every slide to pyramid claim discipline with assertion titles backed directly by on-slide figures, charts, or tables.
- mode_references: instructional, pyramid

## visual_style
- visual_style: swiss-minimal

## colors
- bg: #FFFFFF
- secondary_bg: #F3F5F8
- primary: #111827
- accent: #1D4ED8
- secondary_accent: #0E9F8A
- text: #1F2937
- secondary_text: #526071
- divider: #D8E0EA

## typography
- title_family: Arial
- body_family: Arial
- body: 18
- title: 32
- subtitle: 22
- annotation: 14
- font_family: Arial

## images
- image_01: images/poster_beit.jpg | source=user | crop=no-crop
- image_02: images/video_frame_citransnet.jpg | source=user | crop=no-crop
- image_03: images/blog_docx_en.jpg | source=user | crop=no-crop
- image_04: images/fig2_pipeline.png | source=user | crop=no-crop
- image_05: images/fig3_poster_pipeline.png | source=user | crop=no-crop
- image_06: images/fig4a_fill_initial.png | source=user | crop=no-crop
- image_07: images/fig4b_fill_progress.png | source=user | crop=no-crop
- image_08: images/fig4c_fill_done.png | source=user | crop=no-crop
- image_09: images/fig5_video_pipeline.png | source=user | crop=no-crop
- image_10: images/fig7_blog_pipeline.png | source=user | crop=no-crop
- image_11: images/fig9_reel_interaction.jpg | source=user | crop=no-crop
- image_12: images/fig10a_author_gt.jpg | source=user | crop=no-crop
- image_13: images/fig10b_claude_max.jpg | source=user | crop=no-crop
- image_14: images/fig10c_claude_48.jpg | source=user | crop=no-crop
- image_15: images/fig10d_claude_47.jpg | source=user | crop=no-crop
- image_16: images/fig10e_claude_46.jpg | source=user | crop=no-crop
- image_17: images/fig10f_codex.jpg | source=user | crop=no-crop

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: anchor
- P05: dense
- P06: dense
- P07: dense
- P08: dense
- P09: dense
- P10: dense
- P11: dense
- P12: dense
- P13: dense
- P14: dense
- P15: dense
- P16: breathing
- P17: dense
- P18: anchor

## pptx_structure
- template_reuse_scope: style
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images; reuse extracted paper figures verbatim without redrawing (user)
