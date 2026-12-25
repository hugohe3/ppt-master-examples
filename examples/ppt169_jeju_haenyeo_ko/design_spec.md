<!-- ppt-master-schema: design-spec/v1 -->
# 제주 해녀 — 수심의 기록 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 09_rebuild_jeju_haenyeo_ko_20261225 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | unrestricted |
| Page Count | 15 |
| Primary Language | ko-KR |
| Target Audience | 일반 시민 (공개 강연 청중) |
| Communication Intent | 제주 해녀의 물질 방식과 공동체 조직, 유네스코·FAO 유산 지정 이력, 해녀 수·연령 구조 변화와 전승 과제를 데이터와 해양 판화 시각 언어로 전달 |
| Desired Audience Outcome | 제주 해녀 문화를 단순 전통 직업이 아닌 생태 공존 어업 시스템이자 전승의 기로에 선 공동체 유산으로 입체적으로 이해 |
| Core Message / Ask / Action | 숨 한 번, 수심 10m의 공동체 유산 — 50여 년 만에 6분의 1로 줄어든 제주 해녀의 바다를 기록하고 다음 세대로 잇다 |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Required Coverage | 1) 맨몸 물질 방식(수심 10m·잠수 1~2분·숨비소리·테왁·망시리·빗창)과 공동체 조직(상군·중군·하군·불턱·잠수굿·바다밭); 2) 17세기 기록·출향해녀부터 유네스코(2016)·국가무형유산(2017)·FAO GIAHS(2023) 지정 이력; 3) 1970~2025년 현직 해녀 수 장기 추이·고령화 연령 구조·신규 유입 대비 자연 감소·2050년 전망 및 전승 지원 과제(1차 공공 출처 연도 명시, 정리 프레임 '정리' 표기) |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Visual style**: custom
- **Visual Style References**: editorial, vintage-poster
- **Visual Style Behavior**: Depth Record (수심의 기록) maritime print editorial aesthetic combining warm salt-paper and pale sea-mist light surfaces with deep sea navy-teal primary structure, crisp flat silkscreen visual poise, recurring sea-surface waterline and vertical depth-scale ruler motifs across slides, and a restrained tewak buoy-orange focal accent (deepened to terracotta-orange for small text to maintain WCAG AA contrast).

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #EDF3F4 | Primary light sea-mist canvas |
| Secondary background | #F4F1EA | Warm salt-paper print surface and secondary panels |
| Primary | #12414F | Deep sea navy-teal for headlines, anchor cover/closing grounds, and primary series |
| Accent | #E0642A | Tewak buoy orange for focal graphics, highlights, and display numerals (use #B84715 for small text on light surfaces) |
| Secondary accent | #256466 | Deep sea jade for secondary chart series, waterlines, and badges |
| Body text | #16262C | Primary Korean body copy |
| Secondary text | #455D66 | Captions, axis labels, and source attributions |
| Divider | #C2D3D7 | Hairline rules, table borders, and depth-scale ticks |

## IV. Typography System

- **Title stack**: Times New Roman, Batang
- **Body stack**: Segoe UI, Malgun Gothic

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 40 |
| Subtitle | 28 |
| Annotation | 16 |

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/lifebuoy | 테왁·안전·부력 |
| tabler-outline/wave-sine | 수면·파도·바다 |
| tabler-outline/anchor | 연안 어장·정착 |
| tabler-outline/fish | 해산물·바다밭 생태 |
| tabler-outline/flame | 불턱 모닥불·공동체 온기 |
| tabler-outline/users-group | 어촌계·해녀회·협업 |
| tabler-outline/school | 해녀학교·전승 교육 |
| tabler-outline/award | 유네스코·FAO·유산 지정 |
| tabler-outline/book-2 | 문헌 기록·아카이브 |
| tabler-outline/compass | 출향해녀·항해·방향 |
| tabler-outline/clock | 잠수 시간·작업 시간 |
| tabler-outline/wind | 숨비소리·호흡 |
| tabler-outline/world | 국제 유산·세계적 의의 |
| tabler-outline/thermometer | 수온 상승·기후 변화 |
| tabler-outline/coin | 가입비·정착 지원금 |
| tabler-outline/external-link | 1차 공공 출처 원문 링크 |
| tabler-outline/trending-down | 해녀 수 감소 추이 |
| tabler-outline/alert-triangle | 소멸 위기·전승 경고 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_surface.jpg | 수면 위로 떠올라 주황 테왁에 기댄 해녀의 뒷모습 (해양 실크스크린 판화) | adaptive | user | Existing |
| cover_surface_dim.jpg | 저채도 흑백 톤의 수면 위 해녀와 테왁 판화 (회고·마무리 배경) | adaptive | user | Existing |
| dive_column.jpg | 수면 테왁에서 현무암 해저까지 잠수하는 해녀의 수중 단면 아치 판화 | adaptive | user | Existing |
| bulteok_ring_duo.jpg | 위에서 내려다본 둥근 현무암 돌담 불턱과 가운데 모닥불·해녀 공동체 | adaptive | user | Existing |
| sea_field.jpg | 사람 없는 얕은 해저 바다밭 — 현무암·해조류·전복·소라·성게·테왁 | adaptive | user | Existing |
| two_divers.jpg | 현무암 해안에서 바다로 함께 걸어 들어가는 원로 해녀와 젊은 해녀 | adaptive | user | Existing |

## Forbidden

- No AI-generated images — reuse the six provided silkscreen prints only (user)
- Never print internal fact IDs (such as F001) or workspace source filenames (.md, .facts.json) in visible slide text (user)
- Never fabricate unverified figures; label editorial synthesis frameworks explicitly as '정리' (user)
