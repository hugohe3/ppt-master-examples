# ppt169_quantum_error_correction_quick

- Canvas format: ppt169 (1280×720)
- Created: 20261209
- Runtime: Quick Generate (free design; no Design Spec or lock)
- Agent & models: authored by Antigravity; image generation by Google Gemini gemini-nano-banana-3 (MINIMAL thinking)
- Visual style: cryogenic quantum-physics editorial dark-lab palette — obsidian lab `#090E18`, deep slate surfaces `#111A2B` (`#23334F` hairlines), brushed dilution-fridge gold-copper `#E2A84B`, coherence cyan `#2DD4BF`, surface-code cobalt `#60A5FA`, and warm coral error highlight `#F06449`
- Source: published quantum error correction benchmarks & public milestones (`sources/brief.md`) — Google Quantum AI (*Nature* 2023 & *Nature* 2025 Willow `Λ = 2.14`), Harvard/QuEra (*Nature* 2024, 48 logical qubits), IBM Quantum (*Nature* 2024, `[[144,12,12]]` Bivariate Bicycle qLDPC gross code), Quantinuum/Microsoft (2024, 12 logical qubits & `800×` error reduction), and AlphaQubit (*Nature* 2024)
- Visual assets (`images/`, generated in one single-batch manifest with Google Gemini `gemini-nano-banana-3`; prompts in `images/image_prompts.json`):
  - Full-bleed dark-laboratory cover hero (`hero_qec_chandelier.jpg`, 1920×1080 JPEG q82)
  - Two reference-chained (`reference_image: hero_qec_chandelier.jpg`) cryogenic scenes: `scene_surface_code_lattice.jpg` (1280×720) and `scene_superconducting_chip.jpg` (1120×630)
  - Four native-transparent RGBA 3D hardware slices cut via `--trim --alpha --strict-alpha` from a 2×2 sprite sheet and scaled to 2× max slide render size: `hw_dilution_stage.png`, `hw_transmon_chip.png`, `hw_ion_trap.png`, and `hw_neutral_atom_array.png`
- Native objects: one editable native OMML threshold equation (`03_surface_code_threshold`), one editable clustered column chart verified to 0.0 px (`04_error_suppression_chart`), one editable 6-column `semantic-table.v2` cross-platform comparison matrix (`07_platform_comparison_matrix`), and 11 native Office preset shapes (`homePlate`, `chevron`, `snip1Rect`, `rightArrow`)
- Motion & Morph (`animations.json`): 5 canonical transitions (`reveal`, `morph`, `split`, `fly_through`, `uncover`, plus `fade` default) with all 4 deterministic cross-slide Morph pairs (`coherence-beacon` P01→P02, `lattice-visual` P03→P04, `transmon-specimen` P05→P06, `cryo-specimen` P07→P08); 43 animated semantic groups (58 click-free main-sequence rows + 14 interactive `trigger_shape` click-to-spotlight rows; headers, footers, backgrounds, and decorations static) featuring 12 distinct `entrance_*` keys, 5 `emphasis_*` keys across 11 breakthrough focal moments, 3 collision-free `auto_reverse` `path_*` motions (`p01-coherence-beacon`, `p05-stage-atom`, `p07-cryo-specimen`), and noise-vs-corrected contrast via `exit_dissolve` (decoherence break & syndrome restoration on `p02-coherence-beacon`) + `after_effect: dim` (`p01-anchor-gap`, `p02-physics-barriers`)
- Language: English throughout (slides and speaker notes)

## Directories

- `svg_output/`: editable raw SVG slides (8/8 pass, 0 errors, 0 warnings)
- `svg_final/`: self-contained SVG visual previews (icons and media embedded)
- `images/`: optimized runtime image pool (3 JPEG scenes, 4 RGBA transparent hardware slices, `image_prompts.json` / `.md`; unreferenced parent sheet removed)
- `icons/`: project icon subset (`tabler-outline`)
- `notes/`: per-slide English speaker notes and `total.md`
- `sources/`: published benchmark source summary (`brief.md`)
- `analysis/`: `image_analysis.csv`
- `animations.json`: full-spectrum per-object animations (entrances, emphases, `path_*`, `exit_*`/`after_effect: dim`, interactive `trigger_shape` spotlights), domain transitions, and deterministic Morph pairing sidecar
- `exports/`: final native DrawingML PPTX deliverables (standard and `_native_charts_tables`)

## Regenerate the PPTX

```bash
# 1. Final SVG quality gate (writes the report read by the exporter)
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --quick-generate --canonical-authoring --stage final --json

# 2. Standard native DrawingML PPTX (with speaker notes, animations, and Morph)
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes -o <this_dir>/exports/ppt169_quantum_error_correction_quick.pptx

# 3. Native editable chart, table, and OMML formula edition
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes --native-charts-and-tables -o <this_dir>/exports/ppt169_quantum_error_correction_quick_native_charts_tables.pptx
```
