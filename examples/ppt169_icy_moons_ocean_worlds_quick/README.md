# ppt169_icy_moons_ocean_worlds_quick

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Quick Mode, Antigravity)
- Source: NASA JPL Ocean Worlds, NASA Europa Clipper, ESA JUICE, and Cassini-Huygens peer-reviewed publications (*Hsu et al.* 2015, *Waite et al.* 2017, *Postberg et al.* 2018 & 2023, *Vance et al.* 2018, *Peale et al.* 1979) compiled in `sources/brief.md`
- Style: crisp high-contrast abyssal deep-space ocean-world aesthetic (`#081120` / `#0F1D34` / `#152845`, luminous `#F2F8FC` / `#BDD3E8` copy, bioluminescent cyan `#38D4EC`, spacecraft amber `#F2B441`, hydrothermal coral `#F07152`), reusing all 10 bespoke 3D scenes, transparent scientific specimens & frosted-ice lettering assets (paired with native editable headings) + 16 synced `tabler-outline` icons (32 placements)
- Language: Simplified Chinese throughout (`zh-CN`)
- Native objects: **2 native PowerPoint editable OMML equations** (`P03` tidal dissipation power equation + `P06` methanogenesis chemosynthesis reaction), **1 calibrated native horizontal bar chart** with embedded Excel workbook (`P02` liquid-water volumes vs Earth oceans, `max_drift_px: 0.0056 px`), **1 high-contrast dark 6-column native semantic table** (`P07` Europa/Enceladus/Titan/Ganymede comparison matrix), and **38 Office presets & bound connectors** (`25` expressive presets); `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 6 deterministic adjacent-page Morph pairs (including chained `spec_europa_cutaway.png` orb glide `P02→P03→P04` and `spec_clipper_probe.png` `P07→P08`), 4 interactive `trigger_shape` click-to-spotlight triggers (`P04`), orbital emphasis (`animations.json`), and complete Simplified Chinese popular-science narration across all 8 slides (`notes/`)

## Directories

- `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --quick-generate --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --native-charts-and-tables
```
