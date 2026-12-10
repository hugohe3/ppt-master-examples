# ppt169_icy_moons_ocean_worlds_quick

- Canvas format: ppt169 (1280×720)
- Created: 20261209
- Runtime: Quick Generate (free design; no Design Spec or lock)
- Agent & models: authored by Antigravity; image generation by Google Gemini gemini-nano-banana-3 (MINIMAL thinking)
- Visual style: deep-space ocean-world museum monograph aesthetic — abyssal space navy `#08111F` ground with dark ice-blue `#101E33` surfaces, bioluminescent cyan `#38BDF8`, frost-ice blue `#BFE8FF`, aerospace amber gold `#F5A623`, and hydrothermal warm orange `#E86F3A` accents
- Source: public NASA JPL / ESA planetary science brief (`sources/brief.md`) covering Europa and Enceladus subsurface ocean volumes (Vance et al. 2018), Laplace 1:2:4 orbital resonance and Peale-Cassen-Reynolds tidal heating physics, Cassini INMS/CDA Enceladus cryovolcanic plume chemistry (Hsu et al. 2015, Waite et al. 2017, Postberg et al. 2018 & 2023), seafloor alkaline serpentinization and methanogenesis, four-moon comparative parameters, and the 2023–2034 JUICE / Europa Clipper / Dragonfly exploration roadmap
- Visual assets (`images/`, generated with Google Gemini `gemini-nano-banana-3`; prompts in `images/image_prompts.json`):
  - Three cinematic scientific editorial scenes anchored to the cover visual style: `hero_icy_moons_anchor.jpg` (1920×1080 JPEG), `scene_enceladus_plumes.jpg` (1600×900 JPEG, reference-edited from cover anchor), and `scene_hydrothermal_vent.jpg` (1280×720 JPEG, reference-edited from cover anchor)
  - Three native-transparent 3D Chinese glacial-ice sculptural display titles sliced via strict native alpha (`title_icy_ocean.png`, `title_tidal_heat.png`, `title_life_search.png`), scaled to 2× max slide render size
  - Four native-transparent 3D deep-space scientific specimen models sliced via strict native alpha (`spec_europa_cutaway.png`, `spec_clipper_probe.png`, `spec_ice_plume_crystal.png`, `spec_hydrothermal_chimney.png`), scaled to 2× max slide render size
- Native objects: one editable clustered horizontal bar chart (`02_ocean_volume_chart`, verified to 0.0px coordinate error), one native OMML astrophysical tidal-dissipation formula (`03_tidal_heating_physics`), one editable 6-column `semantic-table.v2` comparative matrix (`07_ocean_worlds_matrix`), and 10 native Office preset shapes (`homePlate` ×2, `chevron` ×5, `snip1Rect` ×3)
- Motion & Morph (`animations.json`): 5 canonical transitions (`reveal`, `zoom`, `morph`, `pan`, `orbit`, plus `fade` default) with all 4 deterministic Morph pairs (`europa-orb` chained across Slides 2 → 3 → 4, `ice-crystal` across Slides 4 → 5, and `clipper-probe` across Slides 7 → 8); 40 animated semantic content groups (54 click-free main-sequence rows + 13 interactive `trigger_shape` click-to-spotlight rows; headers, footers, and backgrounds static) featuring 13 distinct `entrance_*` keys, 5 `emphasis_*` keys across 11 focal moments (including tidal libration `emphasis_spin` on `europa-orb-p03`), 3 collision-free `auto_reverse` `path_*` orbital/flyby/plume motions (`europa-orb-p02` `path_arc_right`, `pillar-probe-specimen` `path_down`, `ice-crystal-p05` `path_down`), and `exit_dissolve` + `after_effect: dim` (`ice-crystal-p05` mass-spec vaporization & re-condensation, `p03-formula-label`, `p05-sampling-lead`)
- Language: Simplified Chinese (`zh-CN`) throughout (slides and speaker notes)

## Directories

- `svg_output/`: editable raw SVG slides
- `svg_final/`: self-contained SVG visual previews (icons and media embedded)
- `images/`: compressed runtime image pool (3 JPEG scenes, 7 transparent RGBA PNGs, `image_prompts.json`, and `image_prompts.md`; unreferenced parent sheets removed)
- `icons/`: project icon subset (`tabler-outline`)
- `notes/`: per-slide Simplified Chinese speaker notes (`01_cover.md`–`08_exploration_roadmap.md`) and `total.md`
- `sources/`: public scientific data brief (`brief.md`)
- `analysis/`: `image_analysis.csv`
- `animations.json`: full-spectrum per-object animations (entrances, emphases, orbital/flyby `path_*`, `exit_*`/`after_effect: dim`, interactive `trigger_shape` spotlights), deep-space transitions, and deterministic Morph pairing sidecar
- `exports/`: final native DrawingML PPTX deliverables (standard and `_native_charts_tables`)

## Regenerate the PPTX

```bash
# 1. Final SVG quality gate (writes the report read by the exporter)
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --quick-generate --canonical-authoring --stage final --json

# 2. Standard native DrawingML PPTX (with speaker notes, animations, and Morph)
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes -o <this_dir>/exports/ppt169_icy_moons_ocean_worlds_quick.pptx

# 3. Native editable chart, table, and OMML formula edition
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes --native-charts-and-tables -o <this_dir>/exports/ppt169_icy_moons_ocean_worlds_quick_native_charts_tables.pptx
```
