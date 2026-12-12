# ppt169_container_shipping_editorial

- Canvas format: ppt169 (1280×720, 12 slides, Simplified Chinese `zh-CN`, `business`)
- Created: 2026-12-12 (rebuilt on the Default 3-stage route with the bundled `editorial_bleed` structured Layout template workspace, preserving its authentic full-bleed night-harbor photo-editorial heritage)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route + installed `editorial_bleed` Layout template (`1 master / 10 layouts / 39 placeholders`, `pptx_structure.mode: structured`, `template_adherence: strict`); strictly zero new AI image generation (reuses all 15 curated documentary port/shipping images in `images/`; 8 synced `tabler-outline` icons via `icon_sync.py`)
- Sources: grounded exclusively in `sources/container_shipping_research.md` and `sources/container_shipping_research.facts.json` (Marc Levinson *The Box*, Harold M. Levinson et al. 1971, Bernhofen–El-Sahli–Kneller *JIE* 2016, ISO 668 / ISO 1161, UNCTAD 2024, Port of Shanghai / Alphaliner)
- Mode / visual style: `narrative` × `showcase` full-bleed photo-editorial ("港口夜色编辑图版") — deep harbor navy (`#0B1220`), steel blue (`#4A86B4`), single container-orange accent (`#E2761C`), crisp white copy over multi-stop black directional scrims, `SimHei` + `Microsoft YaHei` + `Cambria` serif hero numbers (`+248%`), zero rounded SaaS cards or shadows
- Native craft:
  - **Structured PowerPoint Master/Layout fidelity**: preserves all 10 `editorial_bleed` layout prototypes (`01_hero_full` through `10_closing_full`) as native PowerPoint Slide Layouts (`1 master / 10 layouts`)
  - **2 native PowerPoint horizontal bar charts** (`data-pptx-replace-with="chart"`, both verified at `0.0 px` drift via `svg_position_calculator.py`): `P04` 1956 breakbulk (`$5.83/ton`) vs. *Ideal X* (`$0.16/ton`) stevedoring cost collapse (~97% drop); `P10` Bernhofen et al. (2016) 15-year cumulative bilateral trade ATE (`Full containerization 517%`, `Port-only 258%`, `GATT 101%`, `FTA 60%`)
  - **1 native semantic hairline comparison table** (`ppt-master.semantic-table.v2`, `P06`): 4-dimension comparison of 1956 breakbulk vs. ISO standardized container system
  - **33 Office preset shapes** (`preset_shape_svg.py` across 9 types: `snip1Rect`, `diamond`, `chevron`, `homePlate`, `rightArrow`, `stripedRightArrow`, `downArrow`, `leftBracket`, `rightBracket`)
  - **3 clickable native archive hyperlinks** (`P12`): [Bernhofen et al. (JIE 2016)](https://econpapers.repec.org/RePEc:eee:inecon:v:98:y:2016:i:c:p:36-50), [ISO 668:2020](https://www.iso.org/standard/76912.html), and [UNCTAD Review of Maritime Transport 2024](https://unctad.org/publication/review-maritime-transport-2024)
  - Full 12-slide Simplified Chinese book-club speaker notes (`notes/total.md` + 12 split `.md` files)
  - Full-spectrum editorial native motion (`animations.json`): **6 deterministic cross-slide Morph transitions** (`chapter-rail` across `P01→P05` & `P07→P09`, strictly on Slide-local groups), directional wipes, 2 restrained hero-number emphasis effects (`P04`, `P10`), 2 `after_effect: dim` highlights (`P03`, `P06`), and **3 interactive click-to-reveal book-club discussion probes (`trigger_shape`)** on `P12`

## Directories

- `svg_output/`: hand-authored structured SVG slides (`editorial_bleed` Layout placeholders + Slide-local charts, table, preset shapes, and hyperlinks)
- `svg_final/`: self-contained preview SVGs (rendered by the gallery viewer)
- `templates/`: installed `editorial_bleed` Layout workspace (`10` layout prototypes + `design_spec.layout.editorial_bleed.md`)
- `images/`: 15 curated documentary harbor/shipping images plus prompt records
- `icons/`: project-local `tabler-outline` icons synced via `icon_sync.py`
- `analysis/`: image dimension and aspect-ratio report (`image_analysis.csv`)
- `notes/`: full 12-slide Simplified Chinese book-club speaker notes (`total.md` and per-slide split files)
- `sources/`: verified shipping-history research brief and facts ledger (`container_shipping_research.md` & `.facts.json`)
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: transitions, 6 Morph chains, emphasis, `dim` after-effects, and 3 interactive discussion triggers
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_container_shipping_editorial.pptx` — structured Master/Layout native DrawingML export
  - `ppt169_container_shipping_editorial_native_charts_tables.pptx` — structured Master/Layout export with editable PowerPoint native charts (`c:chart`), semantic table (`a:tbl`), and clickable hyperlinks

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_container_shipping_editorial.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_container_shipping_editorial_native_charts_tables.pptx
```
