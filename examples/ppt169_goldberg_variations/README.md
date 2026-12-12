# ppt169_goldberg_variations

- Canvas format: ppt169 (1280×720, 12 slides, Simplified Chinese `zh-CN`, `education`)
- Created: 2026-12-12 (rebuilt on the Default 3-stage route from the 2026-09 baseline, preserving its authentic "铜版纸上的建筑" copperplate-engraving musicology heritage)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route (`free_design`); strictly zero new AI image generation (reuses the 2 public-domain Wikimedia images `bach_portrait.jpg` and `title_page_1741.jpg` plus the 2 existing copperplate engraving illustrations `cover_arch.jpg` and `studio_chair.jpg` with provenance in `images/image_sources.json`; fine-stroke `tabler-outline` icons synced via `icon_sync.py`)
- Sources: grounded exclusively in `sources/goldberg_variations_research.md` and `sources/goldberg_variations_research.facts.json` (strictly omitting unverified recording durations for Glenn Gould's 1955/1981 studio albums)
- Mode / visual style: `instructional` × `narrative` copperplate editorial ("铜版纸上的建筑") — warm cream paper (`#F4EFE4` / `#E9E1D0`), deep engraving ink (`#1F2A36`), baroque vermilion (`#9E2A2B`) reserved for Canons and single focal emphasis, antique brass (`#A88452`), slate-blue (`#4F6A80`) strictly for the three g-minor variations (`Var. 15, 21, 25`), `SimSun` + `Cambria` engraved serif headings paired with `Microsoft YaHei` + `Segoe UI` body typography, recurring 5-line musical staff & architectural arch motifs, zero drop shadows
- Native craft:
  - **2 native PowerPoint charts** (`data-pptx-replace-with="chart"`, both verified at `0.0 px` drift via `svg_position_calculator.py`, zero `bestFit`): `P05` 9-Canon ascending interval column chart (`Var. 3 Unison=1` … `Var. 27 Ninth=9`, highlighting g-minor canons `Var. 15` and `Var. 21` in `#4F6A80`); `P07` opening 8-note descending G-major bass pitch contour line chart (`G→F♯→E→D→B→C→D→G` scale degrees `8,7,6,5,3,4,5,1` with PowerPoint-valid `above` cardinal data labels)
  - **2 native semantic copperplate tables** (`ppt-master.semantic-table.v2`): `P10` Glenn Gould 1955 vs. 1981 verifiable factual comparison matrix; `P11` 6-row zero-music-theory listener's quick-reference guide
  - **39 Office preset shapes** (`preset_shape_svg.py` across 12 preset types: `arc`, `diamond`, `leftBracket`, `rightBracket`, `leftBrace`, `rightBrace`, `chevron`, `homePlate`, `leftRightArrow`, `leftArrow`, `rightArrow`, `upArrow`)
  - **3 clickable native archive hyperlinks** (`P12`): [IMSLP BWV 988 Score](https://imslp.org/wiki/Goldberg_Variations,_BWV_988_%28Bach,_Johann_Sebastian%29), [Bach-Archiv Leipzig](https://www.bach-leipzig.de/en/neutral/johann-sebastian-bach-%E2%94%80-chronology), and [Library of Congress National Recording Registry Essay](https://www.loc.gov/static/programs/national-recording-preservation-board/documents/GoldbergVar.pdf)
  - Full 12-slide Simplified Chinese music-appreciation speaker notes (`notes/total.md` + 12 split `.md` files)
  - Full-spectrum musical native motion (`animations.json`): **4 deterministic cross-slide Morph transitions** (`P03→P04` arch to 3×10 grid, `P04→P05` canon row to staircase beam, `P05→P06` step focus zoom, `P08→P09` Var. 16 symmetry axis to Aria da Capo return), left-to-right score wipes, `after_effect: dim` on `P08` first-half variations (`Var. 1–15`), restrained emphasis on `Var. 16` keystone & `Aria da Capo`, and **5 interactive `trigger_shape` click triggers** (`P06` 3 voice-layer demonstration buttons & `P11` 2 listening-tip cards)

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with chart, table, preset-shape, and hyperlink markers)
- `svg_final/`: self-contained preview SVGs (icons and images embedded; rendered by the gallery viewer)
- `images/`: 2 public-domain Wikimedia archival scans (`bach_portrait.jpg`, `title_page_1741.jpg`), 2 copperplate illustrations (`cover_arch.jpg`, `studio_chair.jpg`), `image_sources.json`, and prompt records
- `icons/`: project-local fine-stroke `tabler-outline` icons synced via `icon_sync.py`
- `analysis/`: image dimension and aspect-ratio report (`image_analysis.csv`)
- `notes/`: full 12-slide Simplified Chinese listening-guide speaker notes (`total.md` and per-slide split files)
- `sources/`: cited musicology research brief and facts ledger (`goldberg_variations_research.md` & `.facts.json`)
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: transitions, 4 Morph pairs, score wipes, `dim` highlight, emphasis, and 5 interactive triggers
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_goldberg_variations.pptx` — shape-based native DrawingML export
  - `ppt169_goldberg_variations_native_charts_tables.pptx` — editable PowerPoint native charts (`c:chart`), semantic tables (`a:tbl`), and clickable archive hyperlinks

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_goldberg_variations.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_goldberg_variations_native_charts_tables.pptx
```
