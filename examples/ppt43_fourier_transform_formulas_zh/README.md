# ppt43_fourier_transform_formulas_zh

- Canvas format: ppt43 (1024×768, 15 slides, Simplified Chinese `zh-CN`, `education`)
- Created: 2026-12-12 (rebuilt on the Default 3-stage route from the 2026-09 baseline, preserving its authentic 4:3 scientific-journal / university-lecture handout heritage)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route (`free_design`); strictly zero new AI image generation (reuses `images/cover_wave_band.jpg`; synced `tabler-outline` stroke-2 icons via `icon_sync.py`)
- Sources: grounded exclusively in `sources/fourier_transform_research.md` and `sources/fourier_transform_research.facts.json` (Fourier 1807/1822, Shannon 1949, Cooley & Tukey 1965, Heideman et al. 1984, NIST DLMF §1.14, Stanford EE261, ITU-T T.81 JPEG, Twieg 1983 MRI, IEEE 802.11a OFDM)
- Mode / visual style: `instructional` × `briefing` scientific-journal 4:3 lecture handout ("科学期刊 / 大学讲义") — crisp projection white (`#FFFFFF`), pale formula-band ledger tint (`#F2F4F7`), deep Prussian ink (`#123B63` with 3 px left bars), frequency-domain brick-red (`#C2452D`), time-domain teal (`#2E7D7B`), `SimSun` + `Cambria` serif headings paired with `Microsoft YaHei` body and `Cambria Math` formulas, sharp 0 px corners, zero drop shadows
- Native craft:
  - **58 native PowerPoint OMML math equations** (`18` display block `m:oMathPara` + `40` inline `m:oMath` across `P02`–`P15`): harmonic sum, Fourier series, orthogonal integral coefficients $a_n/b_n/c_n$, square-wave odd harmonics, continuous Fourier transform pair, Gaussian self-duality, linearity/time-shift/modulation properties, convolution theorem, DFT, Cooley–Tukey radix-2 even/odd butterfly equations with twiddle factor $W_N^k$, and 8×8 2D DCT
  - **2 native PowerPoint charts** (`data-pptx-replace-with="chart"`, both verified at `0.0 px` drift via `svg_position_calculator.py`, zero `bestFit`): `P05` square-wave first five odd-harmonic relative amplitudes (`k=1,3,5,7,9`); `P12` direct DFT $O(N^2)$ vs. FFT $O(N\log_2 N)$ operation count comparison (`N=256, 512, 1024`)
  - **2 native semantic 3-line academic tables** (`ppt-master.semantic-table.v2`): `P08` 5 classic Fourier Transform Pairs table; `P14` 4-domain engineering applications matrix (JPEG, MRI, Wi-Fi OFDM, Audio EQ)
  - **51 Office preset shapes** (`preset_shape_svg.py` across 15 preset types: `rightArrow`, `homePlate`, `chevron`, `downArrow`, `leftBracket`, `snip1Rect`, `leftBrace`, `rightBrace`, `rightBracket`, `leftRightArrow`, `mathPlus`, `upDownArrow`, `diamond`, `mathMultiply`, `wedgeRectCallout`)
  - **3 clickable native academic reference hyperlinks** (`P15`): [Stanford EE261](https://see.stanford.edu/Course/EE261), [NIST DLMF §1.14](https://dlmf.nist.gov/1.14), and [Cooley & Tukey 1965](https://ui.adsabs.harvard.edu/abs/1965MaCom..19..297C)
  - Full 15-slide Simplified Chinese public-lecture speaker notes (`notes/total.md` + 15 split `.md` files)
  - Full-spectrum pedagogical native motion (`animations.json`): **5 deterministic cross-slide Morph transitions** (`P03→P04`, `P06→P07`, `P09→P10`, `P11→P12→P13`), directional textbook wipes, focal emphasis (`P10` convolution theorem, `P12` ~102× theoretical op-count gap), `after_effect: dim` (`P12` brute-force $O(N^2)$ block), and **5 interactive `trigger_shape` click triggers** (`P09` linearity/time-shift/modulation intuition cards; `P13` Cooley–Tukey even $E[k]$ / odd $O[k]$ sub-transform derivations)

## Directories

- `svg_output/`: hand-authored 4:3 SVG slides (native-export source with OMML formula, chart, table, preset-shape, and hyperlink markers)
- `svg_final/`: self-contained preview SVGs (icons and cover graphic embedded; rendered by the gallery viewer)
- `images/`: reused `cover_wave_band.jpg` plus prompt records
- `icons/`: project-local `tabler-outline` icons synced via `icon_sync.py`
- `analysis/`: image dimension and aspect-ratio report (`image_analysis.csv`)
- `notes/`: full 15-slide Simplified Chinese lecture speaker notes (`total.md` and per-slide split files)
- `sources/`: verified Fourier research brief and facts ledger (`fourier_transform_research.md` & `.facts.json`)
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: transitions, 5 Morph transitions, emphasis, `dim` highlight, and 5 interactive click triggers
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt43_fourier_transform_formulas_zh.pptx` — shape-based native DrawingML export (with 58 editable PowerPoint OMML equations)
  - `ppt43_fourier_transform_formulas_zh_native_charts_tables.pptx` — editable PowerPoint OMML equations, native charts (`c:chart`), semantic tables (`a:tbl`), and clickable reference links

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt43_fourier_transform_formulas_zh.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt43_fourier_transform_formulas_zh_native_charts_tables.pptx
```
