# ppt169_russia_demography_ru

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode, Antigravity)
- Source: ten World Bank WDI indicator CSVs (`sources/API_*.csv`) sliced in `sources/ru_demography_slice.csv` and compiled in `sources/ru_demography_facts.md`; every metric carries its WDI indicator code and year with no external facts added
- Style: Russian statistical bulletin / data-journalism layout (`#F7F5F0` warm paper, `#1B2B3A` slate ink, `#A61C1C` crimson emphasis) with Russian typographic numerals in text and tables, crisp integer axis ticks in charts, and `ru-RU` language tags throughout
- Pages (15): Constructivist geometric cover, 33-year summary ledger table, three-phase population trajectory, the "Russian Cross" (CBR vs CDR), 34-year natural balance columns, demographic balance equation (`ΔP_t = (B_t - D_t) + M_t`) + waterfall decomposition, net migration & 2024 reversal, four-country TFR dynamics, life expectancy & male-female gap, five-country gender-gap dumbbell chart, 65+ aging comparison, 1991 vs 2024 urbanization grouped bars, five-country 2024 scorecard matrix, 65+ vs TFR structural scatter frontier, and three-column closing synthesis
- Native objects: 10 native charts with embedded Excel workbooks (9 Classic `c:chart` + 1 ChartEx `cx:chart` waterfall), 1 SVG-only dumbbell chart, 2 native semantic tables, and 1 native Office Math OMML equation; `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Assets, motion & notes: 2 reused geometric images (`01_cover_field.jpg`, `15_closing_band.jpg`), 14 synced `tabler-outline` vector icons, 4 deterministic adjacent-page Morph anchor groups (5 paired `!!` objects) + restrained staggered animations (`animations.json`), and Russian speaker notes across all 15 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
