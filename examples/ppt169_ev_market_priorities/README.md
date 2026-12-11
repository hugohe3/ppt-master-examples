# ppt169_ev_market_priorities

- Canvas format: ppt169 (1280×720, 14 slides, Simplified Chinese `zh-CN`, `business`)
- Created: 2026-12-11 (rebuilt on the Default 3-stage route with the built-in `mbb-consulting` Style template workspace, preserving its authentic white-ground MBB decision-document heritage)
- Source dataset: [IEA Global EV Outlook 2025 — Global EV Data Explorer](https://www.iea.org/data-and-statistics/data-tools/global-ev-data-explorer) (CC BY 4.0, passenger cars `mode=Cars`, `EV = BEV + PHEV`, 2025 full-year estimate & 2035 STEPS scenario reference; archived in `sources/iea_gevo2025_ev_cars.xlsx`)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route + installed `mbb-consulting` Style template; strictly zero AI images, zero web images, and zero icons (`icons: none`)
- Mode / visual style: `pyramid` × `mbb-consulting` ("MBB Consulting Decision Document", `consumption_mode: text`) — authoritative McKinsey navy full-bleed cover (`#051C2C`) followed by 13 crisp pure-white decision pages (`#FFFFFF`), insight-driven 1–2 line action titles, unit subtitles, section tracker + draft badge, numbered `关键信息` rail (`① ② ③`), highlighted `对决策的含义` callout bar, hairline rules (`#B7B7B7`/`#E3E3E3`), electric cobalt (`#2251FF`) reserved strictly for the single primary focus per slide, risk crimson (`#B3261E`) for US contraction and red-line triggers, and zero rounded cards, shadows, or gradients
- Native craft:
  - **7 distinct native PowerPoint charts** (`data-pptx-replace-with="chart"`, all 7 verified at 0.0 px drift via `svg_position_calculator.py`): dual-axis combo (`P03`), stacked column (`P04`), 4-series line (`P05`, with `above`/`below` PowerPoint-valid cardinal labels), horizontal bar (`P06`), clustered column (`P07`), stacked area (`P08`), and ChartEx waterfall bridge (`P09`, 2025E 21.0M → 2035 STEPS 55.0M)
  - **3 native semantic MBB hairline tables** (`ppt-master.semantic-table.v2`): 12×8 Three-Tier Market Priority Matrix (`P10`), 4×5 Risk & Trigger Audit Table (`P12`), and 16×9 IEA GEVO 2025 Data Appendix (`P14`)
  - **7 Office preset shapes** (`rightBracket`, `homePlate`, `chevron` ×2, `rightArrow` ×3) + **1 clickable native hyperlink** to IEA's Global EV Data Explorer (`P14`)
  - Full 14-slide boardroom-ready Simplified Chinese speaker notes (`notes/total.md` + per-slide `.md`)
  - Executive full-spectrum native motion (`animations.json`): 6 deterministic cross-slide Morph transitions (9 matched pairs across `P01→P02`, `P03→P04`, `P05→P06`, `P10→P11→P12→P13`), directional `entrance_wipe` for exhibits and roadmaps, restrained emphasis on decisive figures, `after_effect: dim` (`#B7B7B7`) on stagnant mature-market backdrops (`P04`–`P06`), and **6 interactive click-to-inspect triggers (`trigger_shape`)** on `P12` (risk stop-loss gates) and `P13` (cost-of-delay checks)

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with chart, table, and hyperlink markers)
- `svg_final/`: self-contained preview SVGs (rendered by the gallery viewer)
- `templates/`: installed `mbb-consulting` Style template workspace (`design_spec.style.mbb-consulting.md` & `template_install.json`)
- `notes/`: full 14-slide Simplified Chinese executive speaker notes (`total.md` and per-slide split files)
- `sources/`: authentic IEA Global EV Outlook 2025 Excel workbook (`iea_gevo2025_ev_cars.xlsx`), converted Markdown, and conversion profile
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: transitions, 6 Morph pairs, executive emphasis, `dim` after-effects, and 6 click triggers
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_ev_market_priorities.pptx` — shape-based native DrawingML export
  - `ppt169_ev_market_priorities_native_charts_tables.pptx` — editable PowerPoint native charts (`c:chart` + ChartEx `cx:chart`), semantic tables (`a:tbl`), and clickable hyperlink

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_ev_market_priorities.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_ev_market_priorities_native_charts_tables.pptx
```
