# ppt169_sub2_marathon_quick

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Quick Mode, Antigravity)
- Mode / visual style: dark sports-data explainer (`#080D12` obsidian canvas, `#7CFF4F` laser neon-green accent, cyan secondary metrics, large tabular timing figures)
- Pages (12): 1:59:40.2 cover, Monza 2017 vs Vienna 2019 gap, 5-point upgrade comparison table, 6-stage scientific breakdown rail (laser pacing splits, 41-pacer inverted-V CFD formation, four independent drafting studies, super-shoe lab economy & World Athletics 2020 rule cap, Prater course/weather/mobile fuelling, honest evidence boundary audit), why 1:59:40 is not an official world record, the 2026 official sub-2 era, and runner takeaways
- Honest estimates: only drafting and super-shoes carry published estimates (marked explicitly as non-additive research models); pacing, course/weather, and fuelling stay qualitative
- Assets: 3 Wikimedia race/course photos (`kipchoge_vienna_fit.jpg`, `prater_hauptallee_fit.jpg`, `sawe_berlin_fit.jpg`) + 1 AI-labelled shoe cutaway diagram (`shoe_cutaway_fit.jpg`), recorded in `images/image_sources.json`; 15 synced `tabler-outline` vector icons
- Native objects: 3 native charts (pacing splits line, drafting estimates horizontal bar, official WR gap column) with embedded Excel workbooks, 2 native semantic tables, 1 native Office Math formula (`Δv ≈ (2/3) ΔE`), and 14 expressive clipped-corner preset shapes; `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 9 Morph transitions (including the 6-stage top progress rail and laser beam) + custom click-triggered object animations (`animations.json`); Chinese speaker notes across all 12 slides (`notes/`)

## Directories

- `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/` (no `design_spec.md` / `spec_lock.md` in Quick Mode)

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --quick-generate --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --native-charts-and-tables
```
