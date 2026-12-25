# ppt169_tokaido_shinkansen_60_ja

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode, Antigravity)
- Source: JR Central official fact sheets (2026), news releases (2012, 2017, 2024), N700S vehicle documentation, and the Japan Society of Mechanical Engineers journal (2017) compiled in `sources/tokaido_shinkansen_60_research.md` + `.facts.json`. Every metric carries its source and year; analytical framings are marked 整理
- Style: Showa commemorative-poster look — warm Washi paper (`#F5EFE2`), Shinkansen indigo (`#1F3A6B`), vermilion sun accent (`#C94A29` / `#A8381B`), ochre gold (`#C89B3C`), framed poster borders, and a deep-indigo closing monument (`P15`)
- Language: Japanese throughout (`ja-JP`, `Times New Roman, Yu Mincho` headings + `Segoe UI, Yu Gothic` body)
- Pages (15): arched Showa cover poster, 5-chapter interactive TOC, 4-pillar overview, 1964 opening morning, Tokyo–Osaka travel-time line chart, 7-generation rolling-stock table (`0系 → N700S`), 3-phase technical breakthroughs, Nozomi hourly frequency column chart, fiscal-year passenger-km area chart, 86% vs 14% air-share donut & `1/8` energy / `1/12` CO₂ boolean badges, full-bleed duotone dusk-rails safety divider, 3-tier TERRAS earthquake early-warning architecture, seismic protection & renewal, Chuo Shinkansen 500 km/h circular dawn illustration, and commemorative closing
- Native objects: 4 native charts with embedded Excel workbooks (line, column, area, donut), 1 native rolling-stock comparison table, 31 native preset shapes + 6 bound connectors + 2 boolean subtractions, 8 external primary-source URLs + 5 internal `#slide-N` jumps (69 `hlinkClick` bindings), 20 synced `tabler-outline` vector icons (35 placements), and 4 reused Showa illustrations; `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 9 deterministic adjacent-page Morph transitions (7 paired `!!` anchors) + restrained entrances (`animations.json`), and Japanese speaker notes across all 15 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
