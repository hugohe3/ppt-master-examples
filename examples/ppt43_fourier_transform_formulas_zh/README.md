# ppt43_fourier_transform_formulas_zh

- Canvas format: `ppt43` (1024×768)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode, Antigravity)
- Source: Fourier (1807/1822), Shannon (1949), Cooley & Tukey (1965), Heideman et al. (1984), NIST DLMF §1.14, Stanford EE261, ITU-T T.81 JPEG, Twieg (1983) MRI, and IEEE 802.11a OFDM compiled in `sources/fourier_transform_research.md` + `.facts.json`
- Style: crisp 4:3 scientific-journal / university lecture handout (`#FFFFFF` print ground, `#F2F4F7` shaded formula ledger bands anchored by a 3 px `#123B63` Prussian-blue left bar, time-domain teal `#2E7D7B`, frequency-domain brick-red `#C2452D`, sharp `0px` corners, zero drop shadows, `SimSun, Cambria` headings + `Microsoft YaHei` body + `Cambria Math` formulas), reusing `cover_wave_band.jpg` + 17 synced `tabler-outline` vector icons (30 placements)
- Language: Simplified Chinese throughout (`zh-CN`)
- Native objects: **62 native PowerPoint editable OMML equations** (`51` display `m:oMathPara` blocks + `11` inline `m:oMath` expressions across `P02`–`P15`, from Fourier series & orthogonal integrals to Cooley–Tukey radix-2 butterfly & 8×8 2D DCT), **2 native charts** with embedded Excel workbooks (`P05` square-wave odd harmonics, `P12` DFT $O(N^2)$ vs FFT $O(N\log_2 N)$ ops, both verified `< 0.009 px` drift), **2 native 3-line academic semantic tables** (`P08` five classic transform pairs, `P14` four engineering applications), **51 Office presets**, and **3 clickable academic reference hyperlinks** (`P15` Stanford EE261, NIST DLMF §1.14, Cooley & Tukey 1965); `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 7 deterministic adjacent-page Morph transitions (`10` paired `morph.pairs`), 5 interactive `trigger_shape` click-to-inspect derivations (`P09` properties + `P13` even/odd FFT sub-transforms), focal emphasis (`P10`/`P12`), `after_effect: dim` (`P12` brute-force DFT), and full 15-slide Simplified Chinese public-lecture speaker notes (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
