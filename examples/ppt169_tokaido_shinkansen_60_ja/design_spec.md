<!-- ppt-master-schema: design-spec/v1 -->
# 東海道新幹線 60年 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 東海道新幹線 60年 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | unrestricted |
| Page Count | 15 |
| Primary Language | ja-JP |
| Target Audience | 一般聴衆（公開講演参加者） |
| Communication Intent | 東海道新幹線開業60年の歴史・車両技術・大量高速輸送・安全防災・次の60年（中央新幹線）を一次資料の検証可能な数字で立体的に伝える |
| Desired Audience Outcome | 速度・本数・定時性・乗客死傷事故ゼロという60年の到達点と、大規模改修・大動脈の二重系化に向けた現在地を正確に理解する |
| Core Message / Ask / Action | 1964年開業以来、日本の大動脈を支え続けた東海道新幹線は、車両進化と多重の地震防災で安全と定時性を磨き上げ、次の60年へ向けた二重系化へ挑んでいる |
| Delivery Context | 一般向け講演（スクリーン投影） |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Required Coverage | 1964年開業と60年の到達点（4本柱）；最速所要時間変遷グラフと0系〜N700S車両世代比較表；列車本数・輸送人員・輸送人キロ推移グラフ・対航空シェアと環境性能；乗客死傷事故ゼロと地震防災（テラス・脱線防止・耐震補強・大規模改修）；中央新幹線（超電導リニア500km/h・所要時間・総工事費・進捗と静岡工区課題） |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style

- **Visual style**: vintage-poster

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F5EFE2 | Primary warm washi-paper canvas |
| Secondary background | #EAE0CC | Aged cream timetable and framed panel surface |
| Primary | #1F3A6B | Shinkansen deep indigo structural color |
| Accent | #C94A29 | Vermilion rising-sun highlight |
| Secondary accent | #C89B3C | Commemorative retro ochre-gold badge and rule |
| Body text | #1C2434 | Deep ink-navy primary copy |
| Secondary text | #525E73 | Muted slate-indigo captions and source lines |
| Divider | #CFC2A8 | Warm paper timetable hairlines and borders |

## IV. Typography System

- **Title stack**: Times New Roman, Yu Mincho
- **Body stack**: Segoe UI, Yu Gothic

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 38 |
| Subtitle | 24 |
| Annotation | 16 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_poster.jpg | 朝日と富士山を背に高架橋を渡る白い高速列車のポスター画（イメージ） | adaptive | user | Existing |
| era_1964.jpg | 開業の朝のプラットホームと丸い先頭の列車（イメージ） | adaptive | user | Existing |
| rails_dusk_duotone.jpg | 夕暮れに収束する複線の軌道と架線柱・二色刷り（イメージ） | adaptive | user | Existing |
| guideway_dawn.jpg | 夜明けの山あいを貫くガイドウェイ（イメージ） | adaptive | user | Existing |

## Forbidden

- No AI-generated images — reuse the four provided retro illustrations only (user)
- Never print internal .facts.json IDs (such as F001) or workspace source filenames in visible slide text (user)
