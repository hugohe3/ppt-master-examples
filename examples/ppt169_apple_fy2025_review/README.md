# ppt169_apple_fy2025_review

- Canvas format: ppt169 (1280×720, 12 slides, Simplified Chinese `zh-CN`, `business`)
- Created: 2026-12-10
- Source documents: [Apple FY2025 Q1–Q4 Condensed Consolidated Financial Statements (Unaudited)](https://www.apple.com/newsroom/pdfs/fy2025-q4/FY25_Q4_Consolidated_Financial_Statements.pdf) compiled into `sources/apple_fy2025_quarterly.xlsx` and `sources/apple_fy2025_product_categories.csv`
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route; zero AI image generation (100% pure native DrawingML vectors, charts, table & OMML formula)
- Mode / visual style: `briefing` × `pyramid` + `data-journalism` × `swiss-minimal` ("Paper-White Financial Ledger Editorial") — crisp publication-white paper field (`#FFFFFF`) with restrained tonal bands (`#F7F9FC` / `#FBF9F4` / `#FDF6F5` / `#F4F8F6`), razor-sharp hairline horizontal ledger rules (`#14213D` / `#D8DEE6`), institutional cobalt (`#1D569C`), pine emerald (`#1E7E53`), brick crimson (`#B4342C`), amber (`#9A6700`), and `Microsoft YaHei` + `Consolas` tabular figures
- Native craft:
  - 8 native PowerPoint charts (`data-pptx-replace-with="chart"`, verified at 0.0 px error via `svg_position_calculator.py`): ChartEx incremental revenue bridge waterfall (`P03`), FY24 vs FY25 Q1–Q4 clustered columns (`P04`), monotonic 8-quarter Services column chart + 8-quarter Services-vs-Products gross-margin dual line (`P05`), zero-axis diverging product-category YoY bars (`P06`), zero-axis diverging geographic-segment YoY columns (`P07`), 8-quarter Greater China trajectory line (`P08`), and 8-quarter R&D vs SG&A opex-ratio dual line (`P09`)
  - 1 native 9-KPI semantic ledger table (`ppt-master.semantic-table.v2`, `P02`), 1 native Office Math (OMML) like-for-like net income reconciliation equation (`P10`), plus custom gross-margin structural lever diagram (`P09`) and 8-quarter effective tax rate (ETR) 50.23% spike reconciliation strip (`P10`)
  - 6 Office preset shapes (`foldedCorner`, `rightArrow`, `rightBrace`), 27 synced vector icons (`tabler-outline` + `simple-icons/apple`), and 4 direct clickable Apple Newsroom PDF hyperlinks (`P12`)
  - Full 12-slide Simplified Chinese speaker notes (`notes/total.md` + per-slide `.md`) deriving every ratio from the source workbook without fabricating owners or due dates
  - Full-spectrum native PowerPoint motion (`animations.json`): 7 distinct transitions (`fade`, `morph`, `push`, `reveal`, `uncover`, `pan`, `cover`), 3 deterministic Morph pairs (`ledger-rule`, `hero-revenue`, `china-alert`), 8 distinct entrances, 5 emphasis types across multi-step `effects[]` chains, 3 zero-collision `path_right` directional sweeps (`P03`, `P09`, `P10`), 1 exit-replacement distortion reveal (`P10`: headline `+19.50%` exits via `exit_dissolve` as comparable `+7.72%` enters and emphasizes), and 3 interactive `trigger_shape` click-to-reveal missing-data board lenses (`P11`)

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with chart/table/OMML markers and JSON payloads)
- `svg_final/`: self-contained preview SVGs (icons embedded; rendered by the gallery viewer)
- `icons/`: project-local synced icons (`tabler-outline` and `simple-icons`)
- `notes/`: full 12-slide Simplified Chinese speaker notes (`total.md` and per-slide split files)
- `sources/`: compiled official Apple FY2025 XLSX workbook, product-category CSV, Markdown extract, and conversion profile
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: multi-transition, Morph, emphasis, directional sweep, distortion exit-replacement, and board-lens click-trigger choreography
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_apple_fy2025_review.pptx` — shape-based native DrawingML export
  - `ppt169_apple_fy2025_review_native_charts_tables.pptx` — editable PowerPoint native charts (`c:chart` + ChartEx waterfall), semantic table (`a:tbl`), and native OMML equation

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_apple_fy2025_review.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_apple_fy2025_review_native_charts_tables.pptx
```
