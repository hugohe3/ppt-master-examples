# ppt169_dujiangyan_zh_sparse

- Canvas format: ppt169 (1280×720, 14 slides, Simplified Chinese `zh-CN`, `culture`)
- Created: 2026-12-12 (rebuilt on the Default 3-stage route from the 2026-09 baseline, preserving its authentic "工程图纸 · 活体水工蓝图" hydraulic blueprint heritage)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route (`free_design`); strictly zero AI image generation (reuses 2 verified real photographs `dujiangyan_weir_aerial.jpg` and `dujiangyan_channel_scene.jpg` with full CC BY-SA 4.0 / Pixabay provenance in `images/image_sources.json`; 16 synced `tabler-outline` stroke-2 icons via `icon_sync.py`)
- Sources: grounded exclusively in `sources/dujiangyan_research.md`, `.facts.json`, and 7 archived official source pages (UNESCO World Heritage Centre `#1001`, People's Daily, Sichuan Online, China News, Water Civilization Portal, Sichuan irrigation district reports)
- Mode / visual style: `instructional` × `narrative` hydraulic blueprint & data journalism ("活体水工蓝图") — deep hydraulic navy (`#0B1B2E`), blueprint cyan linework (`#4A90C2`), single warm amber focus (`#E8A33D`), floodwater teal (`#7FD1C3`), crisp ice-white body (`#D6E4F0`), `SimHei` + `Microsoft YaHei` + `Consolas` numerals, 2 px corners, zero drop shadows, and a recurring `DWG-01..14` drawing title block on every slide
- Native craft:
  - **2 native PowerPoint charts** (`data-pptx-replace-with="chart"`, both verified at `0.0 px` drift via `svg_position_calculator.py`, zero `bestFit`): `P05` Yuzui automatic seasonal 60/40 flow-split stacked horizontal bar chart (`枯水期 内江 60%/外江 40%` vs. `洪水期 内江 40%/外江 60%`); `P11` 2,280-year irrigation-area milestone line chart (`100 → 280 → 1,076 → 1,090.6 → 1,133.2 → 1,154.8 → 1,164.7 万亩`, with PowerPoint-valid `above` data labels)
  - **2 native semantic blueprint tables** (`ppt-master.semantic-table.v2`): `P04` 3×4 hydraulic subsystem ledger (`鱼嘴` / `飞沙堰` / `宝瓶口`); `P12` 4×3 canal-network & 18-reservoir operational ledger
  - **56 Office preset shapes** (`preset_shape_svg.py` across 13 types: `snip1Rect`, `homePlate`, `leftBracket`, `diamond`, `downArrow`, `rightArrow`, `chevron`, `plaque`, `rightBracket`, `snip2DiagRect`, `leftBrace`, `leftRightArrow`, `upArrow`)
  - **9 clickable native hyperlinks**: 4 internal agenda slide-jumps (`P02`) + 5 verified official archive links (`P13` & `P14`: UNESCO `#1001`, China News 2018 World Heritage Irrigation Structure report, Sichuan Online 2025 spring irrigation report, Water Civilization Portal)
  - Full 14-slide Simplified Chinese engineering-explainer speaker notes (`notes/total.md` + 14 split `.md` files)
  - Full-spectrum hydraulic blueprint native motion (`animations.json`): **5 deterministic cross-slide Morph transitions** (`P04→P05→P06→P07→P08` continuous river-channel blueprint chain + `P11→P12` `1,164.7 万亩` anchor), directional water-flow wipes, 2 amber emphasis highlights, 5 `after_effect: dim` highlights (`P03` & `P08`), and **4 interactive `trigger_shape` click triggers** (`P05` dry-season vs. flood-season flow flip; `P09` 「深淘滩」 / 「低作堰」 hydraulic physics inspection)

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with chart, table, preset-shape, and hyperlink markers)
- `svg_final/`: self-contained preview SVGs (icons and photographs embedded; rendered by the gallery viewer)
- `images/`: 2 verified real photographs (`dujiangyan_weir_aerial.jpg`, `dujiangyan_channel_scene.jpg`) plus `image_sources.json`
- `icons/`: project-local `tabler-outline` icons synced via `icon_sync.py`
- `analysis/`: image dimension and aspect-ratio report (`image_analysis.csv`)
- `notes/`: full 14-slide Simplified Chinese speaker notes (`total.md` and per-slide split files)
- `sources/`: verified research ledger plus 7 converted official web pages
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: transitions, 5 Morph transitions, wipes, emphasis, `dim` highlights, and 4 click triggers
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_dujiangyan_zh_sparse.pptx` — shape-based native DrawingML export
  - `ppt169_dujiangyan_zh_sparse_native_charts_tables.pptx` — editable PowerPoint native charts (`c:chart`), semantic tables (`a:tbl`), and clickable hyperlinks

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_dujiangyan_zh_sparse.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_dujiangyan_zh_sparse_native_charts_tables.pptx
```
