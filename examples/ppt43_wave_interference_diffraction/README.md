# ppt43_wave_interference_diffraction

- Canvas format: ppt43 (1024×768, 20 slides, Simplified Chinese `zh-CN`, `education`)
- Created: 2026-12-11 (rebuilt on the Default 3-stage route from the 2026-08 Quick baseline, preserving its authentic 4:3 high-school physics chalkboard heritage)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route; strictly zero AI image generation (6 verified real physics experiment photographs with full provenance and CC BY / CC BY-SA attributions recorded in `images/image_sources.json`)
- Mode / visual style: `instructional` × `chalkboard` ("4:3 Classroom Chalkboard Physics Courseware") — matte slate-green blackboard (`#1F3D33` / `#173028` / `#26493D`), warm chalk-white writing (`#F3EFE4`), chalk yellow (`#F6D77A`) for laws and constructive crests, chalk sky-cyan (`#9DDCE6`) for wavefronts and optical paths, chalk coral-pink (`#F4A9A3`) for destructive nodes and skepticism, `KaiTi` blackboard headings paired with clean `Microsoft YaHei` body typography, and 12 synced `tabler-outline` chalk icons
- Real physics photography (6 genuine experiment images, zero AI images):
  - `ripple_interference.jpg` (water-wave dual-source interference, CC0)
  - `young_sketch.jpg` (Thomas Young's 1803 original wavefront sketch, Public Domain)
  - `double_slit_fringes.jpg` (red laser double-slit fringes, Yuri Filippov, CC BY 4.0)
  - `single_slit_diffraction.jpg` (single-slit width comparison `b/λ`, MikeRun, CC BY-SA 4.0)
  - `arago_spot.jpg` (Arago/Poisson bright spot photograph, Aleksandr Berdnikov, CC BY-SA 4.0)
  - `soap_bubble_film.jpg` (macro soap-film color interference, Pexels License)
- Native craft:
  - **9 native PowerPoint OMML physics formulas** (5 block + 4 inline across `P04`, `P08`, `P14`, `P19`): superposition $y = y_1 + y_2$, path difference $\Delta r = |r_1 - r_2|$, constructive $\Delta r = k\lambda$, destructive $\Delta r = (2k+1)\frac{\lambda}{2}$, Young's fringe spacing $\Delta x = \frac{L\lambda}{d}$, and step-by-step practice calculations
  - **1 native PowerPoint scatter-line intensity chart** (`P15`, verified at 0.0 px drift via `svg_position_calculator.py`): double-slit $\cos^2(\pi u)$ vs. single-slit $\mathrm{sinc}^2(\pi u)$ normalized relative intensity distribution
  - **1 native semantic comparison table** (`P18`, `ppt-master.semantic-table.v2`): 4-row Interference vs. Diffraction matrix with native `col_span: 2` bottom essence row
  - **14 Office preset shapes** + **25 `tabler-outline` icon placements**
  - Full 20-slide conversational Simplified Chinese teacher lesson notes (`notes/total.md` + per-slide `.md`)
  - Classroom-interactive full-spectrum native motion (`animations.json`): **5 deterministic cross-slide Morph transitions** (`P02→P03`, `P06→P07`, `P11→P12`, `P14→P15`, `P18→P19`), directional chalk-wipe entrances, formula emphasis, Poisson skepticism fade-back (`P16`), and **3 interactive click-to-reveal classroom practice triggers (`trigger_shape`)** on `P19` (`点击显示解析` → step-by-step OMML solutions)

## Directories

- `svg_output/`: hand-authored 4:3 SVG slides (native-export source with OMML formula, chart, and table markers)
- `svg_final/`: self-contained preview SVGs (icons and photographs embedded; rendered by the gallery viewer)
- `images/`: 6 verified real physics experiment photographs plus `image_sources.json`
- `icons/`: project-local `tabler-outline` icons synced via `icon_sync.py`
- `analysis/`: image dimension and aspect-ratio report (`image_analysis.csv`)
- `notes/`: full 20-slide Simplified Chinese teacher lesson notes (`total.md` and per-slide split files)
- `sources/`: grounded physics research brief and facts ledger (`wave_interference_diffraction_research.md` & `.facts.json`)
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: transitions, 5 deterministic Morph pairs, chalk-wipe entrances, and 3 interactive classroom practice triggers
- `exports/`: dual native DrawingML PPTX deliverables:
  - `wave_interference_diffraction.pptx` — shape-based native DrawingML export (with native OMML formulas)
  - `wave_interference_diffraction_native_charts_tables.pptx` — editable PowerPoint native chart (`c:chart`), semantic table (`a:tbl`), and OMML formulas

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/wave_interference_diffraction.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/wave_interference_diffraction_native_charts_tables.pptx
```
