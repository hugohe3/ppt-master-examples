<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: ru-RU
- audience: Аналитики, исследователи и руководители, изучающие долгосрочную демографию России
- objective: Представить строгий фактологический разбор демографической траектории России за 1991–2024 гг. по данным Всемирного банка (WDI) в международном сопоставлении / Понять ключевые поворотные точки (русский крест, миграционная подушка, разрыв ожидаемой продолжительности жизни, старение 65+, устойчивость урбанизации) и масштаб структурных вызовов
- core_message: За 1991–2024 гг. население России сократилось на 4,72 млн (до 143,67 млн): чистая миграция (+12,49 млн) долго сглаживала естественную убыль, но при СКР 1,42, росте доли 65+ до 17,2% и развороте миграции в минус в 2024 г. демографическое сжатие усиливается

## project
- outline_mode: unrestricted
- page_count: 14-16

## mode
- mode: briefing

## visual_style
- visual_style: custom
- visual_style_behavior: Restrained Swiss-minimal statistical bulletin meets editorial data journalism on warm newsprint paper. Crisp modular grids, fine hairline rules instead of heavy card boxes, charts and tables as page spines, classic serif headlines and hero numerals paired with clean sans-serif analytical prose and monospace indicator codes, sparing high-contrast crimson solely for demographic decline and turning points.
- visual_style_references: swiss-minimal, data-journalism

## colors
- bg: #FBFAF7
- secondary_bg: #F0EDE6
- primary: #1B2B3A
- accent: #B3121B
- secondary_accent: #2E6F8E
- text: #232A31
- secondary_text: #5A646E
- divider: #D4CEC2

## typography
- title_family: Times New Roman
- body_family: Arial
- body: 18
- title: 34
- subtitle: 22
- annotation: 14
- font_family: Source Serif 4 / Inter

## icons
- library: tabler-outline
- inventory: tabler-outline/users, tabler-outline/users-group, tabler-outline/baby-carriage, tabler-outline/heart, tabler-outline/plane-arrival, tabler-outline/building-skyscraper, tabler-outline/clock, tabler-outline/globe, tabler-outline/chart-line, tabler-outline/trending-down, tabler-outline/trending-up, tabler-outline/scale, tabler-outline/database, tabler-outline/alert-circle
- stroke_width: 1.5

## images
- image_01: images/01_cover_field.jpg | source=user | crop=adaptive
- image_02: images/15_closing_band.jpg | source=user | crop=adaptive

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images — reuse only the supplied cover and closing visuals (user)
- No fabricated statistics outside the supplied World Bank WDI CSV sources (user)
