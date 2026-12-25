<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: ar-SA
- audience: جمهور محاضرة ثقافية عامة مهتم بالتراث العربي وفنون الضيافة
- objective: تقديم عرض ثقافي موثّق للقهوة العربية من رمزية المجلس وطقوس التحضير وآداب التقديم إلى التراث غير المادي وزراعة البن الخولاني وإحصاءات الإنتاج السعودي / استيعاب الدلالة الحضارية للقهوة العربية، والتمييز بين أدواتها وآدابها وتنوعها الإقليمي وبياناتها الرسمية الموثّقة
- core_message: القهوة العربية نظام ضيافة حي وتراث إنساني موثّق يجمع بين طقس المجلس ومهارة التحميص وعراقة المدرجات الجبلية
- consumption_mode: balanced

## project
- outline_mode: unrestricted
- page_count: 15

## mode
- mode: narrative

## visual_style
- visual_style: custom
- visual_style_behavior: Majlis Editorial — an RTL Arabic hospitality magazine aesthetic alternating deep roasted-espresso spreads and warm sand-paper pages anchored by a continuous hammered-brass vertical spine on the right edge, crisp editorial serif/sans hierarchy, quiet hairline rules, and full-bleed or arch/oval-framed low-light photography with soft translucent scrims.
- visual_style_references: editorial, photo-editorial

## colors
- bg: #F6EFE6
- secondary_bg: #231610
- primary: #4A2C1D
- accent: #C49A45
- secondary_accent: #7D5A14
- text: #261811
- secondary_text: #665041
- divider: #D9C8B2

## typography
- title_family: Times New Roman
- body_family: Segoe UI
- body: 20
- title: 40
- subtitle: 26
- annotation: 15
- font_family: Segoe UI

## icons
- library: tabler-outline
- inventory: tabler-outline/coffee, tabler-outline/flame, tabler-outline/users, tabler-outline/feather, tabler-outline/scale, tabler-outline/hand-grab, tabler-outline/award, tabler-outline/world, tabler-outline/mountain, tabler-outline/seedling, tabler-outline/tree, tabler-outline/leaf, tabler-outline/sun, tabler-outline/calendar, tabler-outline/map-pin, tabler-outline/external-link, tabler-outline/clock, tabler-outline/sparkles
- stroke_width: 1.5

## images
- image_01: images/dallah_hero.jpg | source=user | crop=adaptive
- image_02: images/dallah_hero_blur.jpg | source=user | crop=adaptive
- image_03: images/finjan_hand.jpg | source=user | crop=adaptive
- image_04: images/roasting_tawa.jpg | source=user | crop=adaptive
- image_05: images/cardamom.jpg | source=user | crop=adaptive
- image_06: images/three_dallahs.jpg | source=user | crop=adaptive
- image_07: images/terraces.jpg | source=user | crop=adaptive
- image_08: images/terraces_duo.jpg | source=user | crop=adaptive

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images — reuse only the 8 provided photos in `images/` (user)
- Never print internal fact IDs (such as F001) or workspace source filenames (such as `.md` or `.facts.json`) in visible SVG text (user)
- Never combine the Feb 2024 Jazan branch production metric (>1000 tons) and the Oct 2025 MEWA five-region pure-coffee metric (870 tons) inside the same chart (user)
