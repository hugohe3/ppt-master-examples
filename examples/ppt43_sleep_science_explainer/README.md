# ppt43_sleep_science_explainer

- Canvas format: `ppt43` (1024×768)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode + bundled `science-explainer` Style workspace, Antigravity)
- Source: NIH/NHLBI, AASM/SRS, CDC (2013–2022), NIGMS, NHTSA drowsy-driving statistics, StatPearls, and peer-reviewed trials (*Xie et al.* Science 2013; *Miao et al.* Nature Neuroscience 2024; *Rasch & Born* 2013; *Depner et al.* 2019; *He et al.* DEC2 P384R) compiled in `sources/sleep_science_research.md` + `.facts.json`
- Style: warm ivory tactile paper-cut science explainer (`#FAF6EE` / `#F3ECDF` paper layers, `#152238` twilight cover/closing, `#C85A32` Process S terracotta, `#2B6B7C` Process C circadian teal, `#C68B2C` gold, `#4F8A70` sage), tailored tightly for 4:3 (`1024×768`) proportions with zero bottom/right voids and reusing all 3 bespoke cut-paper illustrations (`cover_sleep_night.jpg`, `circadian_clock_cut.png`, `memory_transfer_cut.png`) plus 25 synced `phosphor-duotone` icons (61 placements)
- Language: English throughout (`en-US`)
- Native objects: 4 native PowerPoint charts with embedded Excel workbooks (`P02` recommended sleep by age horizontal bar, `P03` U.S. CDC short-sleep column, `P05` ~5-hr caffeine half-life line, `P08` 4-stage sleep mix doughnut), 2 native semantic tables (`P13` myths vs lab evidence, `P14` four-tier scientific certainty map), 76 Office presets & bound connectors (`64` expressive presets), and 6 clickable primary-source reference hyperlinks (`P15`); `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 5 deterministic adjacent-page Morph pairs (`P04→P05`, `P06→P07`, `P08→P09`, `P10→P11`, `P13→P14`), educational entrance motion (`animations.json`), and complete conversational English lecture notes across all 15 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `template_install.json`, `templates/`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
