<!-- ppt-master-schema: spec-lock/v1 -->
# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## communication
- primary_language: ja-JP
- audience: 一般聴衆（公開講演参加者）
- objective: 東海道新幹線開業60年の歴史・車両技術・大量高速輸送・安全防災・次の60年（中央新幹線）を一次資料の検証可能な数字で立体的に伝える / 速度・本数・定時性・乗客死傷事故ゼロという60年の到達点と、大規模改修・大動脈の二重系化に向けた現在地を正確に理解する
- core_message: 1964年開業以来、日本の大動脈を支え続けた東海道新幹線は、車両進化と多重の地震防災で安全と定時性を磨き上げ、次の60年へ向けた二重系化へ挑んでいる
- consumption_mode: presentation

## project
- outline_mode: unrestricted
- page_count: 15

## mode
- mode: custom
- mode_behavior: 昭和の記念公開講演として、歴史の転換点と一次資料の数字を静かな余白と力強い見出し・大きな数字で語り継ぎ、詳しい解説はスピーカーノートへ委ねる
- mode_references: narrative

## visual_style
- visual_style: custom
- visual_style_behavior: 昭和の記念ポスター調（木版・平塗り印刷の温もり）。温かな生成り紙地を余白のまま活かし、新幹線濃紺・朱色・黄土の限られた色面、明朝体の記念見出しと特大数字、細い罫線で構成する（重厚な外枠や画一的なカード箱詰めを排する）
- visual_style_references: vintage-poster

## colors
- bg: #F6F1E5
- secondary_bg: #ECE5D5
- primary: #183B66
- accent: #C83E2B
- secondary_accent: #D49A3A
- text: #1F2933
- secondary_text: #52606D
- divider: #D3C8B2

## typography
- title_family: Times New Roman, Yu Mincho
- body_family: Segoe UI, Yu Gothic
- body: 24
- title: 44
- subtitle: 30
- annotation: 18
- font_family: Segoe UI, Yu Gothic

## images
- image_01: images/cover_poster.jpg | source=user | crop=adaptive
- image_02: images/era_1964.jpg | source=user | crop=adaptive
- image_03: images/rails_dusk_duotone.jpg | source=user | crop=adaptive
- image_04: images/guideway_dawn.jpg | source=user | crop=adaptive

## pptx_structure
- mode: flat

## forbidden
- `mask`, `<style>`, `class`, external CSS, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<set>`, `<script>` / event attributes, `<iframe>`
- HTML named entities in text; write typography as raw Unicode and escape XML reserved characters
- No AI-generated images — reuse the four provided retro illustrations only (user)
- Never print internal .facts.json IDs (such as F001) or workspace source filenames in visible slide text (user)
