# ppt169_jeju_haenyeo_ko

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode, Antigravity)
- Source: Jeju Haenyeo Museum, Jeju Special Self-Governing Province statistics, Korea Heritage Service, Jeju Provincial Council review report, UNESCO ICH, and FAO GIAHS compiled in `sources/jeju_haenyeo_ko_research.md` + `.facts.json`. Every statistic cites its source and year; analytical syntheses are marked 정리
- Style: "Depth Record · 수심의 기록" — deep Jeju sea teal (`#12414F`), pale sea-mist ground (`#EDF3F4`), tewak-buoy orange accent (`#E0642A`), and a continuous waterline/depth-scale narrative running from `0m` down to `-10m`
- Language: Korean throughout (`ko-KR`, `Times New Roman, Batang` headings + `Segoe UI, Malgun Gothic` body)
- Pages (15): full-bleed diver cover with deep-teal scrim, 4-depth interactive TOC (`#slide-3/5/8/10`), dive mechanics & vertical depth gauge, breath & tools 4-step sequence, lifetime hierarchy cycle (`상군·중군·하군`), circular bulteok community hearth, sea-field commons, 400-year documentary & UNESCO/FAO heritage table, deep-sea crisis divider (`14,143 → 2,371`), 55-year population area chart, 2025 age-structure bar chart, annual new-entrants column chart, 2050 outlook & climate pressures, transmission support system, and monochrome diver closing with primary-source link dock
- Native objects: 3 native charts with embedded Excel workbooks (area, horizontal bar, column), 1 native heritage-designation table, 10 external primary-source hyperlinks (7 unique URLs) + 4 internal `#slide-N` jumps, 8 native presets & connectors, 18 synced `tabler-outline` vector icons (36 placements), and 6 reused screen-print illustrations; `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 5 deterministic adjacent-page Morph transitions (`!!waterline`, `!!depth-marker`, `!!crisis-bar`, `!!stat-badge`, `!!orange-beacon`) + restrained entrances (`animations.json`), and Korean speaker notes across all 15 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
