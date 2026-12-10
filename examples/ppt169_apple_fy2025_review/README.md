# ppt169_apple_fy2025_review

- Canvas format: ppt169 (1280×720, 12 slides, Simplified Chinese `zh-CN`, `business`)
- Created: 2026-12-10
- Source documents: [Apple FY2025 Q1–Q4 Condensed Consolidated Financial Statements (Unaudited)](https://www.apple.com/newsroom/pdfs/fy2025-q4/FY25_Q4_Consolidated_Financial_Statements.pdf) compiled into `sources/apple_fy2025_quarterly.xlsx` and `sources/apple_fy2025_product_categories.csv`
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route; zero AI image generation (100% pure native DrawingML vectors, charts & tables)
- Mode / visual style: `pyramid` + `modern-corporate-editorial` ("Apple Titanium Dark × Cupertino Editorial Finance") — alternating 4 deep titanium-black anchors (`#0E1015`: Cover P01, 8-Quarter Services Engine P05, Greater China Structural Monitor P08, Executive Verdict & Official Provenance P12) with 8 Cupertino porcelain-white spreads (`#F5F5F7` + `#FFFFFF` hairline modules), electric blue (`#0071E3` / `#2997FF`), emerald (`#15803D` / `#34D399`), alert crimson (`#DC2626` / `#F87171`), and `Microsoft YaHei` + `Consolas` typography
- Native craft:
  - 7 native PowerPoint charts (`data-pptx-replace-with="chart"`, verified at 0.0 px error via `svg_position_calculator.py`): ChartEx incremental revenue bridge waterfall (`P03`), FY24 vs FY25 Q1–Q4 clustered columns (`P04`), monotonic 8-quarter Services column chart (`P05`), zero-axis diverging product-category YoY bars (`P06`), zero-axis diverging geographic-segment YoY columns (`P07`), 8-quarter Greater China trajectory line (`P08`), and 8-quarter R&D vs SG&A opex-ratio dual line (`P09`)
  - 1 native semantic scorecard table (`ppt-master.semantic-table.v2`, `P02`: all 9 annual financial KPIs across FY25, FY24, YoY delta, and YoY %) plus custom gross-margin structural lever diagram (`P09`) and 8-quarter effective tax rate (ETR) 50.23% spike reconciliation strip (`P10`)
  - 38 Office preset shapes across 10 types, 30 synced vector icons (`tabler-outline` + `simple-icons/apple`), and 4 direct clickable Apple Newsroom PDF hyperlinks (`P12`)
  - Full 12-slide Simplified Chinese speaker notes (`notes/total.md` + per-slide `.md`) deriving every ratio from the source workbook without fabricating owners or due dates
  - Full-spectrum native PowerPoint motion (`animations.json`): 7 distinct transitions (`fade`, `morph`, `push`, `reveal`, `uncover`, `pan`, `cover`), 7 deterministic Morph pairs across 4 transitions (including a 3-slide chained revenue anchor `P01 → P02 → P03`), 6 distinct entrances, 4 emphasis types across 12+ multi-step `effects[]` chains, 3 non-colliding `path_*` directional sweeps (`P05`, `P08`, `P09`), 1 exit-replacement distortion reveal (`P10`: headline `+19.50%` exits via `exit_dissolve` as comparable `+7.72%` enters and flashes), and 3 interactive `trigger_shape` click-to-reveal missing-data board lenses (`P11`)

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with chart/table markers and JSON payloads)
- `svg_final/`: self-contained preview SVGs (icons embedded; rendered by the gallery viewer)
- `icons/`: project-local synced icons (`tabler-outline` and `simple-icons`)
- `notes/`: full 12-slide Simplified Chinese speaker notes (`total.md` and per-slide split files)
- `sources/`: compiled official Apple FY2025 XLSX workbook, product-category CSV, Markdown extract, and conversion profile
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: multi-transition, chained Morph, emphasis, directional sweep, distortion exit-replacement, and board-lens click-trigger choreography
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_apple_fy2025_review.pptx` — shape-based native DrawingML export
  - `ppt169_apple_fy2025_review_native_charts_tables.pptx` — editable PowerPoint native charts (`c:chart` + ChartEx waterfall) and semantic table (`a:tbl`)

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_apple_fy2025_review.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_apple_fy2025_review_native_charts_tables.pptx
```
