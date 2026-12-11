# ppt169_sqlite_everywhere

- Canvas format: ppt169 (1280×720, 12 slides, English `en`, `technology`)
- Created: 2026-12-11 (rebuilt on the Default 3-stage route from the 2026-10 baseline, preserving its authentic deep-navy "Drafting Sheet" engineering blueprint heritage)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route (`free_design`); strictly zero new AI image generation (reuses the bespoke isometric exploded-file artwork `cover_file_stack_fit.jpg` and `closing_file_stack_dim.jpg`; synced `tabler-outline` + `simple-icons` libraries via `icon_sync.py`)
- Sources: grounded exclusively in 8 official `sqlite.org` documentation pages archived in `sources/` (`About_SQLite.md`, `Most_Widely_Deployed_SQL_Database_Engine.md`, `Architecture_of_SQLite.md`, `Database_File_Format.md`, `Write-Ahead_Logging.md`, `How_SQLite_Is_Tested.md`, `Appropriate_Uses_For_SQLite.md`, `SQLite_Copyright.md`)
- Mode / visual style: `instructional` × `pyramid` engineering drafting-sheet blueprint ("Drafting Sheet") — deep blueprint navy (`#0B1F3A`), panel lift (`#11294B`), faint 32 px drafting grid (`#16305A`), crisp pale-cyan linework (`#8CC4EE`), single amber focal accent (`#FFB547`), semantic teal (`#5ED3C4` for WAL / SQLite Fit) and coral (`#FF7A6B` for Client/Server), PPT-safe `Trebuchet MS` + `Segoe UI` + `Consolas` monospace, zero drop shadows, and a lower-right drawing-sheet title block (`SHEET 00`–`SHEET 11`) on every content slide
- Native craft:
  - **3 native PowerPoint charts** (`data-pptx-replace-with="chart"`, all verified at `0.0 px` drift via `svg_position_calculator.py`): `P06` 100-Byte Database File Header byte allocation (`fileformat2.html` §1.3), `P09` Compiled C source volume (`TH3 1,055.4` vs. `SQLite core 155.8` vs. `TCL C harness 27.2` KSLOC from `testing.html`), and `P11` documented SQLite web traffic benchmarks (`100K` / `400K` / `500K` / `1,000K` requests/day from `whentouse.html`)
  - **3 native semantic blueprint tables** (`ppt-master.semantic-table.v2`): `P07` Rollback Journal vs. WAL trade-off matrix, `P09` four independent test harnesses (`TCL`, `TH3` 100% branch + 100% MC/DC, `SQL Logic Test`, `dbsqlfuzz`), and `P11` Workload Domain decision matrix (`SQLite Fit` vs. `Client/Server Fit`)
  - **43 Office preset shapes** (`preset_shape_svg.py` across all 4 families: `can`, `snip1Rect`, `snip2DiagRect`, `flowChartDocument`, `homePlate`, `chevron`, `rightArrow`, `downArrow`, `leftArrow`, `flowChartDecision`, `flowChartTerminator`, `leftBracket`, `rightBracket`, `rightBrace`, `mathMultiply`, `mathEqual`)
  - **21 clickable native `https://www.sqlite.org/...` hyperlinks**: live source documentation links inside every sheet's title block (`P01`–`P11`) plus a full 8-page clickable official reference directory on `P12`
  - Full 12-slide English engineering speaker notes (`notes/total.md` + per-slide `.md`)
  - Full-spectrum native motion (`animations.json`): **5 deterministic Morph pairs across 4 transitions** (`P03→P04→P05→P06` architecture stack rail highlighting compile then storage layers; `P07→P08` WAL database & frame timeline expansion), directional blueprint wipes, amber focal emphasis, `after_effect: dim` (`P03` Client/Server IPC lane & `P07` Rollback Journal lane), and **4 interactive click-to-inspect `trigger_shape` triggers** (`P08` Checkpoint 1,000-page rule & `P11` three-question interactive selection checklist verdicts)

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with chart, table, preset-shape, and hyperlink markers)
- `svg_final/`: self-contained preview SVGs (icons and images embedded; rendered by the gallery viewer)
- `images/`: reused isometric blueprint cover & closing artwork (`cover_file_stack_fit.jpg`, `closing_file_stack_dim.jpg`) plus prompt records
- `icons/`: project-local `tabler-outline` and `simple-icons` assets synced via `icon_sync.py`
- `analysis/`: image dimension and aspect-ratio report (`image_analysis.csv`)
- `notes/`: full 12-slide English engineering speaker notes (`total.md` and per-slide split files)
- `sources/`: 8 official `sqlite.org` Markdown source documents and conversion profiles
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: transitions, 5 Morph pairs, emphasis, `dim` after-effects, and 4 click triggers
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_sqlite_everywhere.pptx` — shape-based native DrawingML export
  - `ppt169_sqlite_everywhere_native_charts_tables.pptx` — editable PowerPoint native charts (`c:chart`), semantic tables (`a:tbl`), and clickable hyperlinks

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_sqlite_everywhere.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_sqlite_everywhere_native_charts_tables.pptx
```
