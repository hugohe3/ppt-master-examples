# ppt169_heatline_seed_pitch

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode + bundled `investor-pitch` Style workspace, Antigravity)
- Source: Illustrative seed-round company case (*Heatline* — explicitly disclosed throughout) grounded in verified external public data from IEA, European Commission EPBD, EHPA, Nesta, GOV.UK/Ofgem, MCS, IRS (P.L. 119-21), and Jobber compiled in `sources/heatline_pitch_research.md` + `.facts.json`
- Style: warm architectural paper (`#FAF8F4` / `#F2EFE8` panels) framed by Prussian-ink dark bookends (`#132234`), ember accents (`#D9622B`), and alpine green (`#2C6E58`), reusing all 4 bespoke visuals (`cover_heatpump_dawn.jpg`, `problem_installer_yard.jpg`, `solution_site_survey.jpg`, `gtm_regional_crews.jpg`) plus 24 synced `tabler-outline` icons (39 placements)
- Language: English throughout (`en-US`)
- Native objects: **5 calibrated native PowerPoint charts** with embedded Excel workbooks (`P02` 2024 contraction vs 2025 rebound column, `P06` quarterly Live ARR line, `P07` ChartEx `waterfall_chart` unit economics, `P12` 24-month cohort stacked bar, `P13` £4.2M seed allocation donut — all verified `<= 0.01 px` drift), **2 breathable native semantic tables** (`P09` competitive matrix, `P14` public evidence ledger — zero internal ID leaks), **1 native OMML payback equation** (`P07`), an editable 8-week Bristol South Capacity Ledger vector blueprint (`P05`), and **87 Office presets & bound connectors** (`55` expressive presets); `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 5 deterministic adjacent-page Morph transitions (`10` paired `morph.pairs`), restrained investor-grade entrance motion (`animations.json`), and complete English founder pitch speaker notes across all 15 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `template_install.json`, `templates/`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
