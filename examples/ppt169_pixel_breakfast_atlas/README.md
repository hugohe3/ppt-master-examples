# ppt169_pixel_breakfast_atlas

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode, Antigravity)
- Source: Regional Chinese breakfast documentary & historical records compiled in `sources/china_breakfast_atlas_research.md` + `.facts.json` (every verified figure dated with source year; unverified fields explicitly marked `NO DATA`)
- Style: 8-bit retro Pokédex field-guide on arcade midnight `#1B1D3A` with stepped HUD panels (`#252850`/`#2E3263`), warm breakfast gold `#F7B94B`, chili red `#EF5350`, steam ivory `#F4F1E8`, and strict pixel-art discipline (`0px` corner radius, zero gradients, zero blur/drop-shadow filters), reusing all 41 sliced pixel-art sprites & pixel lettering assets
- Language: Chinese throughout (`zh-CN`, `Microsoft YaHei, Arial` + pixel display lettering paired with native editable titles)
- Native objects: 1 native horizontal bar chart with embedded Excel workbook (`P02` 2024 national breakfast food types), 1 native 7×12 atlas index table (`P15` dark arcade theme with muted `NO DATA`), and 188 native chamfered HUD presets (`snip1Rect`, `snip2SameRect`, `plaque`, `homePlate`, `rightArrow`); `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion, sound & notes: 7 deterministic adjacent-page Morph transitions (`31` paired `!!` objects advancing the walking player sprite & 11-city progress cursor), 3 synced bundled Kenney 8-bit `.wav` cues (`sounds/kenney-interface/select_003.wav`, `sounds/kenney-ui/switch2.wav`, `sounds/kenney-interface/confirmation_002.wav`), crisp retro `appear`/`wipe` animations (`animations.json`), and Chinese broadcast presenter notes across all 16 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `svg_output/`, `svg_final/`, `images/`, `sounds/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
