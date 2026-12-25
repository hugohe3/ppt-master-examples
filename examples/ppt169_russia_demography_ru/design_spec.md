<!-- ppt-master-schema: design-spec/v1 -->
# Россия в цифрах: 30 лет демографии, 1991–2024 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | rebuild_russia_demography_ru_20261225 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | unrestricted |
| Page Count | 14-16 |
| Primary Language | ru-RU |
| Target Audience | Аналитики, исследователи и руководители, изучающие долгосрочную демографию России |
| Communication Intent | Представить строгий фактологический разбор демографической траектории России за 1991–2024 гг. по данным Всемирного банка (WDI) в международном сопоставлении |
| Desired Audience Outcome | Понять ключевые поворотные точки (русский крест, миграционная подушка, разрыв ожидаемой продолжительности жизни, старение 65+, устойчивость урбанизации) и масштаб структурных вызовов |
| Core Message / Ask / Action | За 1991–2024 гг. население России сократилось на 4,72 млн (до 143,67 млн): чистая миграция (+12,49 млн) долго сглаживала естественную убыль, но при СКР 1,42, росте доли 65+ до 17,2% и развороте миграции в минус в 2024 г. демографическое сжатие усиливается |
| Reading Mode | unrestricted |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user request |
| Custom Animations | enabled — explicit user request (≥3 Morph pairs) |
| Narration Audio | disabled — default |
| Required Coverage | Полное покрытие всех 10 показателей World Bank WDI (1991–2024) строго без выдуманных цифр; русское форматирование чисел в тексте/таблицах (пробел тысяч, запятая дробей) и коды показателей WDI внизу каждого слайда с данными; не менее 7 нативных графиков, 2 нативных таблиц и 1 нативной формулы демографического баланса |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: briefing
- **Visual style**: custom
- **Visual Style References**: swiss-minimal, data-journalism
- **Visual Style Behavior**: Restrained Swiss-minimal statistical bulletin meets editorial data journalism on warm newsprint paper. Crisp modular grids, fine hairline rules instead of heavy card boxes, charts and tables as page spines, classic serif headlines and hero numerals paired with clean sans-serif analytical prose and monospace indicator codes, sparing high-contrast crimson solely for demographic decline and turning points.

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FBFAF7 | Primary warm newsprint paper canvas |
| Secondary background | #F0EDE6 | Secondary editorial strip and subtle highlight band |
| Primary | #1B2B3A | Deep ink navy for headlines, primary data series, and axes |
| Accent | #B3121B | Alert crimson for negative balance, mortality, troughs, and emphasis |
| Secondary accent | #2E6F8E | Steel blue for comparative series, migration, female/secondary series |
| Body text | #232A31 | High-contrast analytical body copy |
| Secondary text | #5A646E | Source footers, axis ticks, captions, and indicator codes |
| Divider | #D4CEC2 | Fine structural hairlines and table borders |

## IV. Typography System

- **Title stack**: Times New Roman
- **Body stack**: Arial

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 18 |
| Title | 34 |
| Subtitle | 22 |
| Annotation | 14 |

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/users | Total population and demographic base |
| tabler-outline/users-group | Cohorts and international peer comparison |
| tabler-outline/baby-carriage | Births and total fertility rate (TFR) |
| tabler-outline/heart | Life expectancy and health outcomes |
| tabler-outline/plane-arrival | Net migration inflows and balance |
| tabler-outline/building-skyscraper | Urbanization and urban/rural share |
| tabler-outline/clock | Population aging (65+) and longevity |
| tabler-outline/globe | Five-country global benchmark (RUS/DEU/JPN/CHN/USA) |
| tabler-outline/chart-line | Longitudinal time-series trajectory |
| tabler-outline/trending-down | Contraction, decline, and deficit |
| tabler-outline/trending-up | Recovery, gain, and surplus |
| tabler-outline/scale | Demographic balance identity and equilibrium |
| tabler-outline/database | World Bank WDI data source and indicator codes |
| tabler-outline/alert-circle | Structural shock or turning point |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| 01_cover_field.jpg | Abstract statistical bulletin cover grid with stepped blocks on right and crimson rule | adaptive | user | Existing |
| 15_closing_band.jpg | Ultra-wide geometric vertical bar footer band with single crimson peak bar | adaptive | user | Existing |

## Forbidden

- No AI-generated images — reuse only the supplied cover and closing visuals (user)
- No fabricated statistics outside the supplied World Bank WDI CSV sources (user)
