# xiaohongshu_song_diancha

- Canvas format: `xiaohongshu` (3:4 portrait, 1242×1660)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Quick Mode, Antigravity)
- Mode / visual style: New-Chinese Song tea-book editorial cards — warm Xuan paper `#F5F0E6`, ink `#1F211E`, celadon `#5F7464`, vermilion seal `#B3352B`, and a dramatic Jian-kiln black-glaze closing card (`#141513`)
- Pages (9): brush-calligraphy "七湯" full-bleed cover, Song *Da Guan Cha Lun* origin & East-Asian lineage diagram, four tea utensils & pre-whisking preparation, paste & Pour 1, Pours 2–3, Pours 4–5, Pour 6 & complete 7-pour rhythm reference table, full-bleed Pour 7 (*yaozhan*) hero, and 4-grade tea-foam color spectrum & *cha baixi* closing card
- Assets: all 13 original watercolor & ink illustrations reused (zero re-generation; 4 treated cleanly via `image_treat.py` grayscale/duotone + edge fade; 7 overhead tea-bowl slices clipped cleanly to circles) + 6 synced `tabler-outline` vector icons
- Structure & motion: native sequence diagram on P02 (`straightConnector1`), native semantic `record_table` on P07, 6 deterministic adjacent-page Morph transitions (vermilion seal, 7-pour progress slider, and concentric bowl focus ring across 10 paired anchors), 29 restrained entrance effects (`animations.json`), and Chinese speaker notes across all 9 slides (`notes/`)

## Directories

- `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --quick-generate --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate
```
