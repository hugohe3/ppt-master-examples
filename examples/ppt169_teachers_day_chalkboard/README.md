# ppt169_teachers_day_chalkboard

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode, Antigravity)
- Source: Ministry of Education *2025 National Education Development Statistical Bulletin* (`1,870.10 万` full-time teachers, `2.80 亿` students, `44.07 万所` schools), 1931–1985 historical archival records, UNESCO World Teachers' Day, *Analects* (`《论语》`), *History of Song* (`《宋史·杨时传》`), and Han Yu's *Shishuo* (`《师说》`, preserving original `受业`) compiled in `sources/chalkboard_teachers_day_research.md` + `.facts.json`
- Style: tactile slate-green classroom chalkboard wall-newspaper (`#1B3128` / `#223C31` board ground, chalk white `#F3F1E6`, chalk yellow `#F2C96B`, chalk coral `#E88D72`, chalk sky-blue `#89C4D8`, dashed chalk frames), reusing all 7 existing chalkboard & transparent chalk-drawn vignette assets (`cover_chalkboard_bg.jpg`, `art_podium.png`, `art_eraser_chalk.png`, `art_desk_lamp.png`, `art_globe_books.png`, `art_snow_gate.png`, `art_carnation_card.png`) + 18 synced `tabler-outline` icons (48 placements)
- Language: Simplified Chinese throughout (`zh-CN`)
- Native objects: **2 calibrated native charts** with embedded Excel workbooks (`P08` 7-tier teacher scale column chart with explicit `0.68 万` residual note; `P09` 4-tier bachelor+ horizontal bar chart isolating non-comparable preschool/vocational definitions — both verified `< 0.009 px` drift), **2 dark-chalkboard native semantic tables** (`P04` 1931–1985 historical lineage; `P10` UNESCO & 5-country World Teachers' Day matrix — zero internal ID leaks), and **123 Office presets** (`111` expressive presets); `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 5 deterministic adjacent-page Morph transitions (`12` paired `morph.pairs`), crisp chalk-wipe entrances (`animations.json`), and complete Simplified Chinese classroom speaker notes across all 13 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
