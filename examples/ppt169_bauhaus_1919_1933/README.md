# ppt169_bauhaus_1919_1933

- Canvas format: ppt169 (1280×720, 13 slides, Simplified Chinese `zh-CN`, `design`)
- Created: 2026-12-11 (rebuilt on the Default 3-stage route from the 2026-10 baseline, preserving its authentic warm-paper Bauhaus exhibition-catalog heritage)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route (`free_design`); strictly zero new AI image generation (reuses the 5 verified CC-licensed Wikimedia/Openverse archival photographs, the ink-and-paper `dessau_duotone.jpg` derivative, and the labelled non-historical AI workshop scene `workshop_scene.jpg` with full attribution in `images/image_sources.json`; `icons: none`)
- Sources: grounded exclusively in `sources/bauhaus_1919_1933_research.md` and `sources/bauhaus_1919_1933_research.facts.json` (30 cited design-history facts)
- Mode / visual style: `narrative` × `instructional` editorial archive ("Bauhaus Exhibition Catalog") — warm archival paper (`#F2EEE5` / `#E4DDCF`), ink black (`#161616`), single Bauhaus vermilion focus (`#C23B22`) per slide, restrained ochre (`#B8862B`), `Microsoft YaHei` + `Arial Black` giant year numerals (`1919`–`1933`) + `SimSun` serif manifesto quotes, zero drop shadows or rounded SaaS cards, paced with a full-bleed Dessau curtain-wall interlude (`P07`) and dark ink-black 1933 closure interlude (`P11`)
- Native craft:
  - **2 native PowerPoint charts** (`data-pptx-replace-with="chart"`, both verified at `0.0 px` drift via `svg_position_calculator.py`): `P03` stacked horizontal duration bar chart comparing the 3 cities (`Weimar 6 yr / Dessau 7 yr / Berlin 1 yr`) against the 3 directors (`Gropius 9 yr / Meyer 2 yr / Mies 3 yr`); `P12` clustered horizontal bar chart contrasting post-1933 diaspora institution longevity (`Black Mountain 16 yr`, `Harvard GSD 15 yr`, `Ulm 15 yr`, `New Bauhaus → IIT 12 yr`) against the `14 yr` Bauhaus benchmark bar
  - **2 native semantic editorial tables** (`ppt-master.semantic-table.v2`, borderless vertical hairline catalog style): `P05` Workshops & Dual-Master Pairing table (`Glass Painting`, `Weaving`, `Metal`, `Furniture`) and `P06` 8-row Directors & Core Masters Roster table
  - **22 Office preset shapes** (`preset_shape_svg.py` across 10 preset families: `rtTriangle`, `leftBracket`, `chevron`, `downArrow`, `mathPlus`, `diamond`, `leftArrow`, `can`, `triangle`, `rightArrow`)
  - **3 clickable native archive hyperlinks** (`P13`): [Bauhaus Dessau Foundation](https://www.bauhaus-dessau.de), [Bauhaus-Archiv Berlin](https://www.bauhaus.de), and [UNESCO World Heritage #729](https://whc.unesco.org/en/list/729)
  - Full 13-slide Simplified Chinese speaker notes (`notes/total.md` + per-slide `.md`)
  - Full-spectrum native motion (`animations.json`): **4 deterministic cross-slide Morph transitions** (`P01→P02` cover circle to manifesto seal; `P08→P09→P10` object pedestal Circle → Square → Triangle; `P12→P13` diaspora origin to closing circle), directional wipes, subtle emphasis on manifesto/closing quotes and `1933.7`, `after_effect: dim` across `P11` closure steps 1–3, and **4 interactive click-to-inspect `trigger_shape` triggers** (`P04` Itten vs. Moholy-Nagy Vorkurs eras; `P12` Mies·IIT & Tel Aviv White City dossiers)

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with chart, table, preset-shape, and hyperlink markers)
- `svg_final/`: self-contained preview SVGs (rendered by the gallery viewer)
- `images/`: 5 verified CC archival photographs, `dessau_duotone.jpg`, `workshop_scene.jpg`, and `image_sources.json`
- `analysis/`: image dimension and aspect-ratio report (`image_analysis.csv`)
- `notes/`: full 13-slide Simplified Chinese lecture speaker notes (`total.md` and per-slide split files)
- `sources/`: cited design-history research notes and facts ledger (`bauhaus_1919_1933_research.md` & `.facts.json`)
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: transitions, 4 Morph chains, emphasis, `dim` after-effects, and 4 click triggers
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_bauhaus_1919_1933.pptx` — shape-based native DrawingML export
  - `ppt169_bauhaus_1919_1933_native_charts_tables.pptx` — editable PowerPoint native charts (`c:chart`), semantic tables (`a:tbl`), and clickable hyperlinks

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_bauhaus_1919_1933.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_bauhaus_1919_1933_native_charts_tables.pptx
```
