# evtol_low_altitude_2026_quick

- Canvas format: ppt169 (1280×720)
- Created: 20261209
- Runtime: Quick Generate from a topic brief with topic research; free design
- Agent & models: authored by Antigravity; image generation by Google Gemini `gemini-nano-banana-3` (`thinking_level=MINIMAL`; 2K `16:9` anchor + three `reference_image` style-chained scenes + `2048×2048` native RGBA `background="transparent"` 2×2 subsystem sheet)
- Mode / visual style: an aerospace strategic briefing for decision-makers and investors, in a dark midnight-blue studio look (`#08111F` / `#111E33`) with luminous tech cyan (`#06B6D4`), emerald (`#10B981`), and aerospace amber (`#F59E0B`) accents, chamfered preset cards, and tabular numerals
- Pages: 2026 industry inflection cover, China low-altitude market trajectory (2023–2035), distributed electric propulsion and solid-state battery architecture, four aviation-grade core hardware subsystems, rooftop Vertiport and 5G-A digital airspace synergy, US–China airworthiness and commercialization matrix, unit cost and 40 km intercity efficiency economics, and a 2026–2030 three-phase strategic roadmap
- Images (generated with Gemini `gemini-nano-banana-3`): eight cohesive 3D aerospace visuals — one cover hero anchor (`hero_evtol_anchor.jpg`), three reference-consistent engineering and urban scenes (`scene_propulsion_arch.jpg`, `scene_vertiport_hub_fit.jpg`, `scene_airspace_corridor_fit.jpg`), and four transparent RGBA hardware cutouts sliced from a 2×2 sheet (`part_tilt_rotor.png`, `part_solid_battery.png`, `part_flight_avionics.png`, `part_phased_radar.png`), documented in `images/image_prompts.json`
- Native objects: two charts (`evtol-market-scale` column chart on Slide 02, `uam-cost-comparison` horizontal bar chart on Slide 07) and one comparison table (`evtol-cert-matrix` on Slide 06); `exports/` carries both the standard editable DrawingML edition and the `_native_charts_tables` edition
- Motion & Morph (`animations.json`): 6 canonical transitions (`fade`, `morph`, `fly_through`, `pan`, `cover`, `push`) preserving 3 deterministic Morph transitions (5 object pairs: header `accent-beacon` across 01→02 and 07→08, plus three architecture-pillar-to-hardware-bay continuations across 03→04); 36 animated groups / 52 rows across 8 slides spanning 12 entrance presets, 5 emphasis presets (17 focal/spotlight rows), 3 bounded `path_*` telemetry/dispatch sweeps (`accent-beacon` on 01/07, `p05-bridge-group` on 05), 2 `after_effect: dim` recedes (`cover-kicker`, `p02-driver-1`), and 7 interactive `trigger_shape` Q&A spotlight rows; Chinese speaker notes

## Directories

- `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/` as in the other examples; no spec or lock (Quick runtime)

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --quick-generate --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes -o <this_dir>/exports/ppt169_evtol_low_altitude_2026_quick.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes --native-charts-and-tables -o <this_dir>/exports/ppt169_evtol_low_altitude_2026_quick_native_charts_tables.pptx
```
