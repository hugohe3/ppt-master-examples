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
- consumption_mode: balanced

## project
- outline_mode: unrestricted
- page_count: 15

## visual_style
- visual_style: vintage-poster

## colors
- bg: #F5EFE2
- secondary_bg: #EAE0CC
- primary: #1F3A6B
- accent: #C94A29
- secondary_accent: #C89B3C
- text: #1C2434
- secondary_text: #525E73
- divider: #CFC2A8

## typography
- title_family: Times New Roman, Yu Mincho
- body_family: Segoe UI, Yu Gothic
- body: 20
- title: 38
- subtitle: 24
- annotation: 16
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
