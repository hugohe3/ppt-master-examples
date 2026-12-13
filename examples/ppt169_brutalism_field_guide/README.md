# Brutalism: An Architectural Field Guide

A 15-slide 16:9 (`1280×720`, `ppt169`) architectural monograph and field guide generated on **PPT Master v6.11.0** using the **Default Generate** pipeline (`free_design`, `flat` structure, 100% English).

## Source Grounding

- **Primary text corpus**: `sources/Brutalist_architecture_Wikipedia.md` (Wikipedia *Brutalist architecture* article).
- Every date, etymological milestone (*nybrutalism* 1950, Alison & Peter Smithson 1953–54, Reyner Banham 1955 & 1966, Le Corbusier's *béton brut*), building record, chart count (`n = 37` dated built works across five eras; `n = 81` named built works across eight global regions; `8 of 12` Brutalist structures voted for demolition on the 2005 UK TV programme *Demolition*), verbatim quotation, demolition record, and 2026 preservation listing is strictly grounded in the archived Wikipedia source.

## Authentic Architectural Photography & `image_treat.py` Pipeline

All seven featured landmarks are authentic, openly licensed architectural photographs acquired from Wikimedia Commons via `image_search.py` (with multimodal thumbnail review and full provenance recorded in `images/image_sources.json`) and processed into lightweight, print-grade monograph plates via `image_treat.py` (no AI-generated fake landmarks):

| Slide | Treated Plate | Subject | Photographer & License | `image_treat.py` Pipeline |
| --- | --- | --- | --- | --- |
| 01 | `photo_barbican_cover.jpg` | Barbican Estate, City of London | Julian Herzog / Wikimedia Commons / CC BY 4.0 | `--fit 1600x1067 --grayscale --contrast 1.25 --brightness 0.88` |
| 07 | `photo_boston_city_hall.jpg` | Boston City Hall (1962) | Daderot / Wikimedia Commons / CC0 | `--fit 1400x933 --desaturate 0.85 --contrast 1.18` |
| 07 | `photo_national_theatre.jpg` | Royal National Theatre, London | AnnElliot / Wikimedia Commons / CC BY-SA 4.0 | `--fit 1400x933 --desaturate 0.85 --contrast 1.18` |
| 08 | `photo_geisel_library.jpg` | Geisel Library, UC San Diego (1969–70) | Stephen Bay / Wikimedia Commons / CC BY 4.0 | `--fit 1400x933 --grayscale --contrast 1.22` |
| 09 | `photo_genex_tower.jpg` | Western City Gate / Genex Tower, Belgrade (1977) | Fred Romero from Paris, France / Wikimedia / CC BY 2.0 | `--fit 1050x1400 --duotone #141210 #ECE8DF --contrast 1.18` |
| 13 | `photo_preston_bus_station.jpg` | Preston Bus Station, Lancashire (1969) | Raymond Knapman / Wikimedia / CC BY-SA 2.0 | `--fit 1400x933 --desaturate 0.82 --contrast 1.18` |
| 14 | `photo_ningbo_museum.jpg` | Ningbo Museum, China (Wang Shu, 2008) | xiquinhosilva / Wikimedia Commons / CC BY 4.0 | `--fit 1400x933 --desaturate 0.55 --contrast 1.12` |

## Visual System & Native Craft Receipt

- **Palette**: Warm cast-concrete stone paper (`#EFECE6` / `#E3DFD6`), carbon-ink structural black (`#141210`), structural-warning vermilion (`#C83E2B`), and weathered civic slate (`#3D4F5F`).
- **Typography**: `Arial Black` monumental display headings & numerals, `Arial` neo-grotesque body, `Consolas` monospace catalog codes & credits, and `Georgia` italic serif for attributed architectural criticism.
- **Native PowerPoint Charts (3, verified to `0.0 px` via `svg_position_calculator.py`)**:
  - Slide 03: `wave-by-decade` (`chart/column_chart`, `n = 37` dated built works across five eras)
  - Slide 06: `regional-footprint` (`chart/horizontal_bar_chart`, `n = 81` named built works across eight regions)
  - Slide 11: `demolition-poll` (`chart/donut_chart`, 2005 *Demolition* TV public vote: 8 of 12 Brutalist)
- **Native Semantic Tables (2, `ppt-master.semantic-table.v2`)**:
  - Slide 10: `canonical-dossier` (`table/record_table`, 7 canonical landmarks spanning 1950–2008)
  - Slide 12: `critics-defenders` (`table/comparison_matrix`, 5-dimension architectural dialectic)
- **Native Office Preset Shapes**: 32 helper-authored fragments across 7 presets (`snip1Rect` ×21, `chevron` ×3, `snip2DiagRect` ×2, `leftBracket` ×2, `rightBracket` ×2, `homePlate` ×1, `rightArrow` ×1).
- **Icons**: 35 embedded `chunk-filled` SVG icons from a 25-icon synced pool.
- **Motion & Narration**: 15 curated speaker-note files (`notes/total.md` + `notes/01_cover.md`–`15_field_checklist.md`) and validated `animations.json` featuring crisp architectural directional wipes and 3 deterministic cross-slide Morph pairs (`01→02`, `05→06`, `14→15`).

## Deliverables & Regeneration Commands

- Standard DrawingML PPTX: `exports/ppt169_brutalism_field_guide.pptx`
- Native PowerPoint Charts & Tables PPTX: `exports/ppt169_brutalism_field_guide_native_charts_tables.pptx`

```bash
# 1. Validate SVG authoring & native chart/table parity
python3 skills/ppt-master/scripts/svg_quality_checker.py projects/brutalism_field_guide_2026_ppt169_20261213 --canonical-authoring --stage final --json

# 2. Validate animations sidecar & split notes
python3 skills/ppt-master/scripts/animation_config.py validate projects/brutalism_field_guide_2026_ppt169_20261213
python3 skills/ppt-master/scripts/total_md_split.py projects/brutalism_field_guide_2026_ppt169_20261213

# 3. Build self-contained SVG preview
python3 skills/ppt-master/scripts/finalize_svg.py projects/brutalism_field_guide_2026_ppt169_20261213

# 4. Export both PPTX deliverables
python3 skills/ppt-master/scripts/svg_to_pptx.py projects/brutalism_field_guide_2026_ppt169_20261213 -o projects/brutalism_field_guide_2026_ppt169_20261213/exports/ppt169_brutalism_field_guide.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py projects/brutalism_field_guide_2026_ppt169_20261213 --native-charts-and-tables -o projects/brutalism_field_guide_2026_ppt169_20261213/exports/ppt169_brutalism_field_guide_native_charts_tables.pptx
```
