# ppt169_quantum_error_correction_quick

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Quick Mode, Antigravity)
- Source: Published quantum error-correction benchmarks (Google Quantum AI *Nature* 2023 & Willow *Nature* 2025, Harvard/QuEra *Nature* 2024, Quantinuum/Microsoft 2024, IBM Quantum *Nature* 2024 Bivariate Bicycle qLDPC, Google/DeepMind AlphaQubit *Nature* 2024) compiled in `sources/brief.md`
- Style: high-contrast obsidian quantum-lab aesthetic (`#0A101A` / `#121B2B` / `#172235` dark slate surfaces, luminous `#F2F6FC` / `#BBD0E6` text, dilution-fridge gold-copper `#E5A93C`, coherence cyan `#38D4E8`, emerald `#34D399`, coral `#F4645F`), reusing all 7 bespoke 3D scenes & native-transparent hardware specimens (`hero_qec_chandelier.jpg`, `scene_superconducting_chip.jpg`, `scene_surface_code_lattice.jpg`, `hw_dilution_stage.png`, `hw_transmon_chip.png`, `hw_ion_trap.png`, `hw_neutral_atom_array.png`) + 27 synced `tabler-outline` icons
- Language: English throughout (`en-US`)
- Native objects: **2 native PowerPoint editable OMML equations** (`P03` exponential threshold law $\varepsilon_L \approx C (p/p_{\mathrm{th}})^{(d+1)/2}$ and $\Lambda = 1/(p/p_{\mathrm{th}}) > 1$), **1 calibrated native column chart** with embedded Excel workbook (`P04` Willow below-threshold error suppression `d=3→5→7`, `max_drift_px: 0.00375 px`), **1 high-contrast dark native semantic table** (`P07` six-dimension cross-platform architecture matrix), and **74 Office presets & bound connectors** (`47` expressive presets); `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 7 deterministic adjacent-page Morph pairs threading `P01→P08`, 6 interactive `trigger_shape` click-to-spotlight triggers (`P05` hardware specimens + `P06` decoders/qLDPC), 3 `after_effect: dim` accents, 11 focal emphasis effects (`animations.json`), and complete English technical briefing notes across all 8 slides (`notes/`)

## Directories

- `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --quick-generate --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --native-charts-and-tables
```
