# ppt169_deep_ocean_photonics_quick

- Canvas format: ppt169 (1280×720)
- Created: 20261209
- Runtime: Quick Generate (free design; no Design Spec or lock)
- Agent & models: authored by Antigravity; image & GIF generation by OpenAI `gpt-image-2.6-sunburst` (cover hero, soft-glow RGBA beacon, 6 native-transparent 3D slices, 2 native animated GIFs); English voice narration by OpenAI Realtime `gpt-realtime-2.1-mini` (`cedar` voice)
- Visual style: deep abyssal `#08111E` ground with `#101D30` titanium surfaces, 470 nm cyan (`#38BDF8`), bio-teal (`#2DD4BF`), and amber (`#F59E0B`) technical telemetry accents
- Source: scenario-model technical architecture brief (`sources/brief.md`) on 450–500 nm subsea laser telemetry — Beer-Lambert attenuation across Jerlov I–5C waters, six-module signal chain, pulse-packet dynamics, three-stage optical lock, omnidirectional relay topology, modality trade-offs, and a 2026–2028 deployment roadmap
- Visual assets (`images/`, authored with OpenAI `gpt-image-2.6-sunburst`; prompts in `images/image_prompts.json`):
  - Full-bleed 3D isometric cover hero (`cover_optics_hero.jpg`, compressed to 1920×1080 JPEG)
  - Two text-free looping GIFs preserved unmodified: `optical_pulse_link.gif` (9-frame 16:9 laser burst cycle) and `relay_orb_spin.gif` (8-frame 1:1 native-transparent spinning relay sphere)
  - Soft volumetric RGBA tracking beacon (`glow_beacon.png`) preserving its feathered alpha halo directly on `#08111E`
  - Six native-transparent 3D isometric hardware slices (`icon_laser.png`, `icon_cable.png`, `icon_relay.png`, `icon_auv.png`, `icon_photodiode.png`, `icon_buoy.png`) scaled to 2× max slide render size
- Native objects: one editable horizontal bar chart (`02_blue_green_window`), one native OMML Beer-Lambert formula (`02_blue_green_window`), one editable 5×5 modality table (`07_channel_tradeoffs`), and 13 native preset shapes
- Motion & Morph (`animations.json`): 6 canonical transitions (`fade`, `ripple`, `reveal`, `uncover`, `morph`, `cover`) preserving 3 deterministic Morph pairs — `optical-core` chained across Slides 4 → 5 → 6 and `verdict-banner` across Slides 7 → 8; 46 click-free animated object groups / 62 rows (strictly `after-previous` / `with-previous`, zero `on-click` and zero `trigger_shape` for recorded narration) spanning 12 entrance presets, 5 emphasis presets (15 focal moments), 2 bounded `path_*` optical-beam/beacon sweeps (`p03-arrow-3-4` on 03, `p05-stage-1-badge` on 05), and 2 `after_effect: dim` recedes (`p01-kicker-label`, `p04-gif-caption`)
- **Delivery: English recorded narration (`audio/*.mp3`)**: synthesized with OpenAI Realtime (`gpt-realtime-2.1-mini`, `cedar` voice) and transcoded locally to 128 kbps MP3 (8 slides, 4.72 min total); `exports/ppt169_deep_ocean_photonics_quick_narrated.pptx` embeds all 8 audio tracks, speaker notes, native charts/tables/OMML, click-free animations, Morph transitions, and audio-timed auto-advance
- Language: English throughout (slides, speaker notes, audio narration)

## Directories

- `svg_output/`: editable raw SVG slides
- `svg_final/`: self-contained SVG visual previews (icons and media embedded)
- `images/`: optimized runtime image pool (`cover_optics_hero.jpg`, 7 transparent RGBA PNGs, 2 unmodified GIFs, and `image_prompts.json` / `.md`; unreferenced contact sheets removed)
- `icons/`: project icon subset (`tabler-outline`)
- `notes/`: per-slide English speaker notes and `total.md`
- `audio/`: per-slide 128 kbps MP3 narration (`01_cover.mp3`–`08_closing_deployment.mp3`) and `manifest.json`
- `sources/`: scenario brief (`brief.md`)
- `analysis/`: `image_analysis.csv`
- `animations.json`: click-free per-object animations and deterministic Morph pairing sidecar
- `exports/`: final native DrawingML PPTX deliverables (standard, `_native_charts_tables`, `_narrated`)

## Regenerate the PPTX

```bash
# 1. Final SVG quality gate (writes the report read by the exporter)
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --quick-generate --canonical-authoring --stage final --json

# 2. Standard native DrawingML PPTX (with speaker notes, animations, and Morph)
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes -o <this_dir>/exports/ppt169_deep_ocean_photonics_quick.pptx

# 3. Native editable chart, table, and OMML formula edition
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes --native-charts-and-tables -o <this_dir>/exports/ppt169_deep_ocean_photonics_quick_native_charts_tables.pptx

# 4. Self-running narrated edition (embeds MP3 narration, auto-advance timings, native objects, and canonical animations.json)
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes --native-charts-and-tables --recorded-narration audio --animation-config animations.json -o <this_dir>/exports/ppt169_deep_ocean_photonics_quick_narrated.pptx
```
