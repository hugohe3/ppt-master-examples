# ppt169_nev_export_bilingual_zh_en

- Canvas format: ppt169 (1280×720, 15 slides, Bilingual `zh-CN` / `en-US`, `business`)
- Created: 2026-12-12 (rebuilt on the Default 3-stage route from the 2026-09 baseline, preserving its authentic "双语公报 / Bilingual Gazette" Economist-style grid heritage and strict CAAM/CPCA dual-calibre rigor)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route (`free_design`); strictly zero new AI image generation (reuses the 3 flat editorial vector illustrations `cover_port_roro.jpg`, `local_plant.jpg`, `charging_array.jpg`; 20 synced `chunk-filled` icons via `icon_sync.py`)
- Sources: grounded exclusively in `sources/nev_export_2025_research.md` and `sources/nev_export_2025_research.facts.json` (CAAM 2023–2026, CPCA Cui Dongshu Jan 2026, NDRC, European Commission Definitive CVD Oct 2024 & Jan 2026 MIP guidance, USTR Section 301 Sep 2024, OEM disclosures)
- Mode / visual style: `briefing` × `pyramid` bilingual data-journalism gazette ("双语公报") — publication white (`#FFFFFF`), pale ledger tint (`#F2F4F7`), maritime navy (`#0E3A66`), single signal-orange focus (`#D4541E`), overseas teal (`#2E7D8F`), crisp stacked Chinese-over-English typography (`SimSun` + `Microsoft YaHei` paired with `Cambria` English & lining figures), sharp 0 px corners, zero drop shadows, and a persistent bilingual bottom source bar on every slide
- Native craft:
  - **4 distinct native PowerPoint charts** (`data-pptx-replace-with="chart"`, all 4 verified at `0.00 px` drift via `svg_position_calculator.py`, zero `bestFit`): `P04` 2025 CAAM export-mix doughnut (`709.8` total / `261.5` NEV 36.8% vs. `448.3` ICE 63.2%); `P05` 2022–2025 CAAM NEV 4-year step column chart (`67.9 → 120.3 → 128.4 → 261.5 万辆`); `P07` 2025 CPCA top-3 destination markets horizontal bar chart (`Mexico 62.52 / Russia 58.27 / UAE 57.2`); `P12` combined EV tariff walls horizontal bar chart (US Section 301 `100.0%` + EU 6-tier duties stacked on `10%` base from `45.3%` down to `10.0%`)
  - **3 native semantic bilingual tables** (`ppt-master.semantic-table.v2`): `P06` CAAM vs. CPCA 4-dimension calibre comparison; `P08` top-5 Chinese OEM exporters 2025 table (strictly source-verified); `P10` 4 overseas localized manufacturing plants matrix (Rayong, Camaçari, Szeged, Barcelona)
  - **54 Office preset shapes** (`preset_shape_svg.py` across 11 types: `snip1Rect`, `homePlate`, `rightArrow`, `chevron`, `diamond`, `leftBracket`, `rightBracket`, `downArrow`, `stripedRightArrow`, `wedgeRectCallout`, `mathNotEqual`)
  - **4 clickable native source hyperlinks** (`P15`): CAAM 2025 statistical release, NDRC 2022 baseline citing CAAM, EU definitive anti-subsidy duties summary, and US Section 301 100% EV tariff release
  - Full 15-slide Bilingual Chinese + English speaker notes (`notes/total.md` + 15 split `.md` files)
  - Full-spectrum bilingual executive native motion (`animations.json`): **6 deterministic cross-slide Morph transitions** (`P03→P04→P05` calibre anchor, `P05→P06` `261.5` figure, `P09→P10→P11` localization pillar, `P12→P13` tariff→MIP pivot), directional gazette wipes, 7 focal emphasis highlights, 2 `after_effect: dim` highlights (`P09` pure CBU shipping & `P13` static tariff path), and **5 interactive `trigger_shape` click triggers** (`P13` Tariff Path vs. Price Undertaking comparison; `P14` 3 strategic 2026 watchpoints)

## Directories

- `svg_output/`: hand-authored bilingual SVG slides (native-export source with chart, table, preset-shape, and hyperlink markers)
- `svg_final/`: self-contained preview SVGs (icons and illustrations embedded; rendered by the gallery viewer)
- `images/`: 3 reused Economist-style flat editorial illustrations (`cover_port_roro.jpg`, `local_plant.jpg`, `charging_array.jpg`) plus prompt records
- `icons/`: project-local `chunk-filled` icons synced via `icon_sync.py`
- `analysis/`: image dimension and aspect-ratio report (`image_analysis.csv`)
- `notes/`: full 15-slide Chinese + English bilingual speaker notes (`total.md` and per-slide split files)
- `sources/`: verified NEV export 2025 research brief and facts ledger (`nev_export_2025_research.md` & `.facts.json`)
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: transitions, 6 Morph pairs, emphasis, `dim` highlights, and 5 interactive click triggers
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_nev_export_bilingual_zh_en.pptx` — shape-based native DrawingML export
  - `ppt169_nev_export_bilingual_zh_en_native_charts_tables.pptx` — editable PowerPoint native charts (`c:chart`), semantic tables (`a:tbl`), and clickable source links

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_nev_export_bilingual_zh_en.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_nev_export_bilingual_zh_en_native_charts_tables.pptx
```
