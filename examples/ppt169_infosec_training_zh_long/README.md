# ppt169_infosec_training_zh_long

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode, Antigravity)
- Source: 2025 revision of the *Cybersecurity Law* (effective 2026-01-01), *Data Security Law*, *Personal Information Protection Law*, 2025 *National Cybersecurity Incident Reporting Measures*, NIST SP 800-63B-4 (2025), IBM/Verizon 2026 breach reports, and CNCERT/MPS notices compiled in `sources/infosec_training_zh_research.md` + `.facts.json`
- Style: 28-slide zero-image editorial archival training courseware (`#F7F5F0` warm archival paper, `#1F2A37` ink-dark chapter dividers with oversized numerals `01`–`05`, `#B83B2A` seal red, `#2E6B62` compliance teal) with locked left-edge archival rail, header, and footer coordinates across all 28 pages
- Language: Chinese throughout (`zh-CN`, `Times New Roman, SimSun` headings + `Arial, Microsoft YaHei` body)
- Native objects: 5 native charts with embedded Excel workbooks (breach causes donut, initial vectors horizontal bar, 3-year breach cost line, personal fine-ladder column, SilverFox phishing TLD pie), 5 native legal/compliance tables (2016 vs 2025 CSL article mapping, 4-law matrix, NIST password comparison, 4-tier data classification, incident reporting SLA), 63 native presets & bound connectors, 50 clickable internal `#slide-N` jumps (TOC + closing back-to-TOC), and 22 synced `chunk-filled` vector icons (52 placements); `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 6 deterministic adjacent-page Morph transitions (14 paired `!!` objects across the 5 chapter dividers + 4-card quiz→answers reveal) + restrained entrances (`animations.json`), and Chinese training speaker notes across all 28 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `svg_output/`, `svg_final/`, `icons/`, `images/` (empty by zero-image style choice), `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
