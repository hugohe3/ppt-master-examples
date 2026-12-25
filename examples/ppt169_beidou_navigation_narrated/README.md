# ppt169_beidou_navigation_narrated

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode + `video-design.md` recorded/self-running delivery, Antigravity)
- Source: BeiDou official system documentation (`beidou.gov.cn`), *China's BeiDou Navigation Satellite System in the New Era* (2022 White Paper), China Satellite Navigation Industry White Paper (2025), and Xinhua reports compiled in `sources/beidou_navigation_research.md` + `.facts.json`
- Style: deep-space scientific explainer (`#0B1730` space navy, `#38BDF8` orbital cyan, `#F5B041` BeiDou gold) with native vector GEO/IGSO/MEO orbital diagrams, 3 reused deep-space/application scenes under soft scrims, and presentation-scale typography (`0%` text below `12 pt`, body median `18 pt`)
- **Recorded / self-running narration**: 14-slide natural Chinese narration written to `notes/total.md` ahead of authoring and synthesized via `notes_to_audio.py` (`zh-CN-YunyangNeural`, 7.63 min total, 164 word-timed subtitle cues in `audio/*.srt` + `audio/total.srt`); `narration_sync.py` anchors 51 hero animation groups directly to their spoken subtitle cues in `narration_animations.json` (total narrated runtime 7.93 min, click-free auto-advance)
- Native objects: 3 native charts with embedded Excel workbooks (constellation stacked bar, accuracy grouped bar, 5,758B industry donut), 1 native 3-step comparison matrix table, 1 native Office Math OMML pseudorange equation, 7 clickable official primary-source hyperlinks, 24 synced `tabler-outline` vector icons (43 placements), and 4 deterministic adjacent-page Morph pairs (`P05 → P06 → P07 → P08`, `P10 → P11`)
- Three deliverables in `exports/`: silent DrawingML deck (`ppt169_beidou_navigation_narrated.pptx`), editable native charts/tables build (`_native_charts_tables.pptx`), and self-running narrated audio build (`_narrated.pptx`)

## Directories

- `design_spec.md`, `spec_lock.md`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `audio/`, `sources/`, `analysis/`, `animations.json`, `narration_timing.json`, `narration_animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --recorded-narration audio --narration-start-floor 0.8 --narration-padding 0.5 --animation-config narration_animations.json
```
