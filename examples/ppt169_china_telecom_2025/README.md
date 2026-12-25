# ppt169_china_telecom_2025

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Quick Mode + bundled `中国电信` Deck template, Antigravity)
- Structure: `structured` Master/Layout/slot packaging (`2` brand/content Masters × `5` Layouts: Cover, Agenda, Section Header, Title and Content, Closing; 100% utilized, 0 unused prototypes)
- Source: `sources/china_telecom_2025_results.md` (China Telecom 2025 full-year results, released 2026-03-24)
- Pages (14): corporate cover with 4 KPI anchors, interactive `#slide-N` agenda, 3 section dividers, financial overview table, dual-engine revenue structure, profitability/capex/cash-flow with OMML ratio formulas, emerging engines & frontier growth dual charts, 5-layer "XiRang" intelligent cloud architecture, AI+ scale-out value flow, four future tracks (quantum, low-altitude, AI security, satellite), intelligent infrastructure & 2026 Token-service value chain, and executive closing
- Native objects: 4 native charts with embedded Excel workbooks (revenue structure, profit/capex/FCF, emerging business scale, frontier growth rates), 1 native financial summary table, 2 native Office Math OMML formulas, 14 native chevron/homePlate/round2SameRect presets + bound `straightConnector1` connectors, and 4 internal `#slide-N` hyperlinks; `exports/` carries both the regular DrawingML build (`china_telecom_2025.pptx`) and `_native_charts_tables.pptx`
- Motion & notes: section push transitions, 3 deterministic adjacent-page Morph anchors (`fin-anchor`, `cloud-core`, `frontier-bridge`), restrained entrance animations (`animations.json`), 29 `tabler-outline` icons, and Chinese executive speaker notes across all 14 slides (`notes/`)

## Directories

- `svg_output/`, `svg_final/`, `templates/`, `images/`, `icons/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --quick-generate --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --native-charts-and-tables
```
