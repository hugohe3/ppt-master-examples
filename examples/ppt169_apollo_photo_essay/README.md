# ppt169_apollo_photo_essay

- Canvas format: ppt169 (1280×720, 13 slides, Simplified Chinese `zh-CN`, `design`)
- Created: 2026-12-11 (rebuilt on the Default 3-stage route from the 2026-09 baseline, preserving its archival darkroom NASA photo-essay heritage)
- Source archive: [NASA — The Apollo Program](https://www.nasa.gov/the-apollo-program/) & [NASA Apollo 17 Mission Details](https://www.nasa.gov/missions/apollo/apollo-17-mission-details/)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route; strictly zero AI image generation (100% genuine NASA public-domain photographs)
- Mode / visual style: `narrative` + `photo-editorial` ("Archival Darkroom NASA Photo Essay") — deep space obsidian (`#0B0E11` / `#161A20`), archival warm ivory typography (`#E9E4D9` / `#DAD5CA`), muted lunar slate (`#6E7B8A` / `#98A0A9`), and restrained mission rust-orange (`#D2622B`) exclusively for thin hairlines, mission/year tags, and focal counts (`1,459天`, `03:08 UTC`, `400,171 公里`, `382 公斤`), pairing `Times New Roman / SimSun` editorial serif display with `Arial / Microsoft YaHei` sans body text and zero decorative icons (`icons: none`)
- Real photography: 10 authentic NASA public-domain photographs (`01_launch.jpg` – `10_apollo11_liftoff.jpg`, `≤1920px` JPEG, recorded in `images/image_sources.json`), featuring top-anchored non-cropping framing (`04_visor.jpg`), a 70mm vertical gallery aperture with native `halfFrame` brackets (`04_ladder.svg`), an inverted-L darkroom spread protecting bright lunar regolith (`09_rover.svg`), a magnified circular optical tread loupe (`06_bootprint.svg`), monochrome darkroom tension (`07_problem.svg`), and a circular porthole colophon (`13_sources.svg`)
- Native craft:
  - **1 native semantic table** (`ppt-master.semantic-table.v2` on `P11`): Six-Landing Ledger covering Apollo 11, 12, 14, 15, 16, and 17 launch dates, landing sites, returned sample mass, and mission milestones
  - **1 native PowerPoint bar chart** (`data-pptx-replace-with="chart"` on `P11`, verified at ≤0.05 px drift via `svg_position_calculator.py`): returned lunar rock & soil mass rising 5× from `21.5 kg` (Apollo 11) to `110.4 kg` (Apollo 17), distinguishing walking vs. LRV-equipped missions
  - **Publication-grade orbital trajectory schematic** (`P08`): Apollo 13 figure-8 free-return lunar trajectory marking MET `55:54:53` tank rupture, `400,171 km` pericynthion record (explicitly noting Artemis II's 2026-04-06 record update), and Aquarius lifeboat recovery
  - **4 native clickable hyperlinks** (`P13`): direct links to NASA's Apollo Program portal, Apollo 17 Mission Details, JSC Human Spaceflight Imagery Database, and NASA Media Usage Guidelines
  - Full 13-slide Simplified Chinese speaker notes (`notes/total.md` + per-slide `.md`)
  - Cinema-grade restrained native motion (`animations.json`): 4 deterministic cross-slide Morph transitions (8 matched pairs across `P01→P02`, `P05→P06`, `P07→P08`, `P11→P12`), deliberate documentary entrances (`entrance_fade`, `entrance_wipe`, `entrance_zoom`), subtle emphasis (`emphasis_grow_shrink`, `emphasis_flash_bulb`, `emphasis_bold_flash`) on iconic timestamps and totals, and an interactive `trigger_shape` camera/EVA archive drawer with `exit_fade` toggle (`P05`)

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with table, chart, and hyperlink markup)
- `svg_final/`: self-contained preview SVGs (photographs embedded; rendered by the gallery viewer)
- `images/`: 10 verified NASA public-domain photographs (`≤1920px` JPEG) plus `image_sources.json`
- `analysis/`: image dimension and aspect-ratio report (`image_analysis.csv`)
- `notes/`: full 13-slide Simplified Chinese speaker notes (`total.md` and per-slide split files)
- `sources/`: grounded research brief and facts ledger (`apollo_photo_essay_research.md` & `.facts.json`)
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: documentary transitions, 4 deterministic Morph pairs, and restrained per-object choreography
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_apollo_photo_essay.pptx` — shape-based native DrawingML export (with clickable NASA hyperlinks)
  - `ppt169_apollo_photo_essay_native_charts_tables.pptx` — editable PowerPoint native table (`a:tbl`), native bar chart (`c:chart`), and clickable hyperlinks

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_apollo_photo_essay.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_apollo_photo_essay_native_charts_tables.pptx
```
