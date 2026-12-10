# ppt169_cloudflare_outage_postmortem

- Canvas format: ppt169 (1280×720, 12 slides, English `en-US`, `business`)
- Created: 2026-12-10
- Source documents: [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/) (Matthew Prince, Cloudflare Blog) & [Details of the Cloudflare outage on July 2, 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/) (John Graham-Cumming, Cloudflare Blog)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route; zero AI image generation (100% pure native DrawingML vectors, charts & tables)
- Mode / visual style: `briefing` + `swiss-minimal` ("Blameless Swiss-Minimal Engineering Dossier") — crisp white editorial field (`#FFFFFF` / `#F7F8FA`), authoritative deep charcoal-slate left architectural spine (`#1C2630`) bookending Cover P01 and Closing P12, disciplined 4-state severity palette (slate normal `#4A5568`, brick crimson critical `#B4342C`, ochre degraded `#B7791F`, forest recovered `#2E7D5B`), sharp zero-radius structural rules, and `Arial` + `Consolas` technical typography
- Native craft:
  - 4 native PowerPoint charts (`data-pptx-replace-with="chart"`, verified at 0.0 px error via `svg_position_calculator.py`): elapsed incident milestones horizontal bar (`P02`), schematic 5-min oscillation combo area/line explicitly tagged as Scenario Data (`P05`), exact 338-min outage phase breakdown column (`P07`), and 2019 vs 2025 outage response grouped bar (`P10`)
  - 2 native semantic tables (`ppt-master.semantic-table.v2`): 6 impacted product surfaces (`P03`: 4 Critical + 2 Degraded) and 4 published corrective actions with explicit `NO DATA` audit columns for Owner, Due Date, and Verification (`P11`)
  - 18 Office preset shapes across 5 types (`chevron`, `downArrow`, `homePlate`, `rightArrow`, `snip1Rect`), 38 synced vector icons (`chunk-filled` + authentic `simple-icons` brand marks), and 3 clickable primary-source hyperlinks (`P12`)
  - Full 12-slide English speaker notes (`notes/total.md` + per-slide `.md`)
  - Full-spectrum native PowerPoint motion (`animations.json`): 8 distinct transitions (`fade`, `morph`, `cover`, `split`, `clock`, `push`, `uncover`, `reveal`), 6 deterministic Morph pairs across 5 transitions, 8 distinct entrances, 5 emphasis types across multi-step `effects[]` chains, 3 zero-collision in-bounds `path_right` causal flows (`P04`, `P06`, `P09`), 2 exit-replacement state transitions (`exit_fade`, `exit_dissolve`), 1 `after_effect: dim`, and 3 interactive `trigger_shape` click-to-reveal forensic truth cards (`P07`)

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with chart/table markers and JSON payloads)
- `svg_final/`: self-contained preview SVGs (icons embedded; rendered by the gallery viewer)
- `icons/`: project-local synced icons (`chunk-filled` and `simple-icons`)
- `notes/`: full 12-slide English speaker notes (`total.md` and per-slide split files)
- `sources/`: primary Cloudflare 2025 and 2019 postmortem Markdown sources
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: multi-transition, Morph, emphasis, motion-path, exit-replacement, and click-trigger choreography
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_cloudflare_outage_postmortem.pptx` — shape-based native DrawingML export
  - `ppt169_cloudflare_outage_postmortem_native_charts_tables.pptx` — editable PowerPoint native charts (`c:chart`) and semantic tables (`a:tbl`)

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_cloudflare_outage_postmortem.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_cloudflare_outage_postmortem_native_charts_tables.pptx
```
