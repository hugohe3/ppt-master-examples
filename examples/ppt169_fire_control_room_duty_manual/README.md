# ppt169_fire_control_room_duty_manual

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode + bundled `duty-manual` Style workspace, Antigravity)
- Source: GB 25506-2010, GB 50116-2013, *Fire Protection Law*, National Fire and Rescue Administration 2024 statistics (`sources/fire_control_room_duty_manual_research.md` + `.facts.json`), and the national occupational standard *消防设施操作员（2026年版）* (`sources/1778399688277005154.md` + `.conversion_profile.json`). Compiled four-level judgment axis marked 整理
- Style: bundled `duty-manual` dark operational training manual (`#0E1B2E` navy console canvas, `#D8F04A` active signal highlight, `#E85D2B` fault/counterexample alert, left-edge section indicator shifting to alert red on the P11 counterexample page, judgment-sentence titles, mechanism before statute)
- Pages (16): night control-room cover, day-vs-night fire lethality chart, 7-device closed-loop matrix, 10s/100s signal-chain blueprint, 3 physical guarantees, alarm-panel section divider, 5-page continuous four-level judgment axis & counterexample (`P07 → P11`), duty-log section divider, 6-item handover checklist table, 24h dual-certified staffing & 5-level occupational matrix table, 8-category archive & legal penalties, and closing 12-rule-to-4-mechanism traceability map
- Native objects: 1 native grouped bar chart with embedded Excel workbook, 2 dark-styled native semantic tables (`shift-handover-checklist`, `duty-staffing-matrix`), 5 native flowchart presets + 4 bound connectors (8 bound endpoints), 4 clickable primary-source external hyperlinks, 17 synced `tabler-outline` icons (39 placements), and 5 reused operational illustrations; `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 5-page continuous deterministic Morph chain (`P07 → P11`, 4 paired `!!` objects advancing the axis and shifting to alert red on P11) + restrained automatic entrances (`animations.json`), and Chinese training speaker notes across all 16 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `templates/`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
