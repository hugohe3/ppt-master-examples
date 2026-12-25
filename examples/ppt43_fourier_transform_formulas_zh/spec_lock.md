<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1024 768
- format: PPT 4:3

## communication
- primary_language: zh-CN
- audience: 有高中数学基础的大学新生与工程技术人员
- objective: 公开课讲授傅里叶变换的直觉、数学推导、快速算法与工程应用，以 PowerPoint 原生可编辑公式为主角 / 理解波形分解为频率分量的物理与几何直觉，掌握级数、连续变换、卷积定理、DFT 与 FFT 核心公式及四大工程映射
- core_message: 傅里叶变换用正交投影把信号拆成频率，借卷积定理化滑动积分为逐点相乘，并借 FFT 成为现代数字工程的底层引擎
- consumption_mode: balanced

## project
- outline_mode: planned
- page_count: 15

## mode
- mode: instructional

## visual_style
- visual_style: custom
- visual_style_behavior: Scientific-journal and university lecture handout aesthetic on crisp projection white, structured by fine hairline dividers, pale ledger formula bands anchored by a 3px Prussian blue left accent bar, sharp rectangular geometry, serif display headings paired with crisp sans-serif annotations, and restrained semantic teal (time domain) vs brick-red (frequency domain) color coding.
- visual_style_references: editorial, swiss-minimal

## colors
- bg: #FFFFFF
- secondary_bg: #F2F4F7
- primary: #123B63
- accent: #C2452D
- secondary_accent: #2E7D7B
- text: #1B2027
- secondary_text: #5A6472
- divider: #D6DBE1

## typography
- title_family: SimSun, Cambria, serif
- body_family: Microsoft YaHei, Arial, sans-serif
- body: 18
- title: 30
- subtitle: 20
- annotation: 15
- footnote: 13
- font_family: Microsoft YaHei, Arial, sans-serif

## icons
- library: tabler-outline
- inventory: tabler-outline/music, tabler-outline/wave-sine, tabler-outline/wave-square, tabler-outline/flame, tabler-outline/math-function, tabler-outline/math-pi, tabler-outline/chart-bar, tabler-outline/book, tabler-outline/cpu, tabler-outline/bolt, tabler-outline/photo, tabler-outline/brain, tabler-outline/wifi, tabler-outline/adjustments, tabler-outline/click, tabler-outline/layers-linked, tabler-outline/link
- stroke_width: 1.5

## images
- image_01: images/cover_wave_band.jpg | source=user | crop=no-crop

## page_rhythm
- P01: anchor
- P02: breathing
- P03: dense
- P04: dense
- P05: dense
- P06: breathing
- P07: dense
- P08: dense
- P09: dense
- P10: breathing
- P11: dense
- P12: dense
- P13: dense
- P14: dense
- P15: anchor

## page_visualizations
- P05: chart/column_chart
- P08: table/record_table
- P12: chart/grouped_bar_chart
- P14: table/comparison_matrix

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No internal fact IDs (F001-F099) or source filenames in slide SVGs or speaker notes (user)
- No rounded corners (rx="0" strictly) (user)
- No drop shadows or glossy SaaS cards (user)
- No AI-generated images (user)
