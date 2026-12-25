# ppt169_taiwan_super_aged_society_zh_hant

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode, Antigravity)
- Source: National Development Council *中華民國人口推估（2026年至2075年）* (report & press release conversions with source URL profiles under `sources/`), five-year age-by-sex CSV (`sources/ndc_popproj_5yr_age_sex_1980_2026_2075.csv`), and verified research notes (`taiwan_super_aged_research.md` + `.facts.json`). Minguo years converted to Western calendar; projections state 中推估; compiled frameworks marked 整理
- Style: "Scale & Evidence · 刻度與證據" — warm cream paper (`#F5F2EB`), deep navy ink (`#1E3A5F`), brick-red threshold/elderly accent (`#B83B2A`), a recurring horizontal time-scale ruler (`7% → 14% → 20% → 30% → 40% → 50%`), and a deep-navy closing anchor (`P15`)
- Language: Traditional Chinese (Taiwan) throughout (`zh-Hant-TW`, `Segoe UI, Microsoft JhengHei`)
- Pages (15): duotone street cover with soft left scrim, 20.06% super-aged threshold, century timeline ruler, 8-country speed comparison table, 4-country long-term trajectory line chart, demographic-drivers divider with circular hand-in-hand illustration, births-vs-deaths scissors line chart, 1980→2026 & 2026→2075 population pyramids (exact 21 five-year sex cohorts), dual-axis dependency & potential support ratio chart, stacked working-age structure chart, 85+ super-old care slide with arched illustration, grouped education-pipeline chart, 4-pillar policy strategy, and deep-navy closing horizon
- Native objects: 5 native charts with embedded Excel workbooks (line, dual-axis line, stacked bar, grouped bar), 1 native international comparison table, 16 synced `tabler-outline` vector icons (19 placements), 3 reused illustrations (`cover_street_duotone.jpg`, `hands_generations.jpg`, `care_home.jpg`); `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 4 deterministic adjacent-page Morph anchor groups (11 paired `!!` objects, including the time-scale ruler progression and 2026→2075 population-pyramid flip) + restrained staggered entrances (`animations.json`), and Traditional Chinese speaker notes across all 15 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
