# ppt169_uv_launch

- Canvas format: ppt169 (1280×720, 12 slides, Simplified Chinese `zh-CN`, `technology`)
- Created: 2026-12-10
- Source documents: [Astral uv Documentation](https://docs.astral.sh/uv/), [uv: Python packaging in Rust](https://astral.sh/blog/uv) (2024-02-15), `CHANGELOG.md` (through `0.12.10`, 2026-09-04), and `BENCHMARKS.md`
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route; zero AI image generation (100% pure native DrawingML vectors, charts & tables)
- Mode / visual style: `showcase` + `dark-tech` ("Astral Developer Keynote") — alternating 4 deep obsidian-indigo dark keynote anchors (`#0D0A1A`: Cover P01, Single Rust Binary Consolidation P03, Trio Warm-Cache Speed Arena P08, Zero-Friction Install Finale P12) with 8 crisp engineering studio spreads (`#F5F7FB`), electric violet (`#7C3AED` / `#9D5CFF`), cyber cyan (`#06B6D4`), mint emerald (`#10B981`), rust amber (`#F59E0B`), and `Microsoft YaHei` + `Consolas` typography
- Native craft:
  - 5 native PowerPoint charts (`data-pptx-replace-with="chart"`, verified at 0.0 px error via `svg_position_calculator.py`): Trio warm-cache resolution (`P08`), Trio warm-cache installation (`P08`), empty `.venv` creation latency (`P09`), seeded `.venv` creation latency (`P09`), and 6-module / 38-subcommand CLI surface distribution (`P10`)
  - 2 native semantic tables (`ppt-master.semantic-table.v2`): legacy-to-`uv` command migration matrix (`P07`) and `0.12.0` stabilized vs `--preview-features` boundary matrix (`P11`)
  - 36 Office preset shapes across 10 types, 60 synced vector icons (`phosphor-duotone` + authentic `simple-icons` brand marks), and 13 clickable official hyperlinks
  - Full 12-slide Simplified Chinese speaker notes (`notes/total.md` + per-slide `.md`) consistently attributing Astral macOS benchmark conditions with zero fabricated local measurements
  - Full-spectrum native PowerPoint motion (`animations.json`): 7 distinct transitions (`fade`, `push`, `doors`, `morph`, `pan`, `fly_through`, `uncover`), 7 deterministic Morph pairs across 6 transitions (including a 3-slide chained terminal Morph `P03 → P04 → P05`), 9 distinct entrances, 5 emphasis families across 15+ multi-step `effects[]` chains, 3 dedicated-runway `path_*` pulses (`P04`, `P06`, `P12`), 3 exit animations (`exit_fly`, `exit_dissolve`, `exit_zoom`) retiring 6 legacy tools before `uv` takes over (`P03`), and 3 interactive `trigger_shape` click-to-reveal migration cards (`P07`)

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with chart/table markers and JSON payloads)
- `svg_final/`: self-contained preview SVGs (icons embedded; rendered by the gallery viewer)
- `icons/`: project-local synced icons (`phosphor-duotone` and `simple-icons`)
- `notes/`: full 12-slide Simplified Chinese speaker notes (`total.md` and per-slide split files)
- `sources/`: 8 official uv documentation, launch blog, `CHANGELOG.md`, and `BENCHMARKS.md` Markdown sources
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: multi-transition, chained Morph, differential-speed emphasis, runway motion-path, legacy-tool exit, and click-trigger choreography
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_uv_launch.pptx` — shape-based native DrawingML export
  - `ppt169_uv_launch_native_charts_tables.pptx` — editable PowerPoint native charts (`c:chart`) and semantic tables (`a:tbl`)

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_uv_launch.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_uv_launch_native_charts_tables.pptx
```
