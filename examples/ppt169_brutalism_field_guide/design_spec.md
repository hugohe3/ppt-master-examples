<!-- ppt-master-schema: design-spec/v1 -->
# Brutalism: An Architectural Field Guide - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | brutalism_field_guide_2026 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 15 |
| Primary Language | en-US |
| Target Audience | Architecture enthusiasts, design students, urban-history readers, and cultural-heritage audiences seeking an authoritative visual field guide to Brutalist architecture |
| Communication Intent | Inform and teach readers how to read, contextualize, and evaluate Brutalist architecture — tracing its 1950s etymology and structural ethic, mapping its global civic and campus footprint, weighing public reception alongside demolition and preservation battles, examining 21st-century neobrutalism, and concluding with a practical field-identification rubric |
| Desired Audience Outcome | Readers can trace Brutalism from nybrutalism and béton brut to neobrutalism, decode its formal anatomy on real buildings, weigh its cultural debates with factual evidence, and recognize canonical works on sight |
| Core Message / Ask / Action | Brutalism began not as harsh ornament but as a radical ethic of material honesty and civic utility — and after decades of backlash and demolition, its surviving monuments and neobrutalist successors are finally being re-read as enduring architectural heritage |
| Delivery Context | Primary: presenter-led 15–20 minute illustrated museum or architecture-seminar talk; secondary: standalone digital architectural monograph and field guide read on screen |
| Artifact Afterlife | Durable editorial showcase monograph, illustrated reference deck, and reusable lecture resource with full photographic attribution and source-grounded data |
| Reading Mode | balanced |
| Content Strategy | Balanced — re-architect the Wikipedia survey into a structured architectural field guide with anatomy, case studies, verified quantitative charts, comparative matrices, and a diagnostic checklist while keeping every date, quote, architect, landmark, and claim strictly grounded in sources/Brutalist_architecture_Wikipedia.md |
| Design Style | Concrete Monograph (custom instructional-narrative mode + custom brutalist-editorial visual style; chosen over Civic Blueprint Archive and Gallery Retrospective for combining raw structural honesty with museum-grade editorial clarity and rich documentary photography) |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction (object-level reveals + cross-slide Morph continuity) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-13 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 48px left/right, 40px top, 44px bottom |
| Content Area | x: 48..1232 (1184px wide), y: 40..676 (636px tall) |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional, narrative
- **Mode Behavior**: Combine an instructional concept-and-anatomy progression (etymology, formal rules, typologies, field identification checklist) inside a chronological narrative arc from 1950 post-war ethic through 1960s expansion, late-20th-century backlash and demolition, to 21st-century heritage listing and neobrutalist revival. Headlines advance clear architectural assertions or teaching beats; evidence moves sequentially from origin to form, geography, controversy, and field practice.
- **Visual style**: custom
- **Visual Style References**: brutalist, editorial
- **Visual Style Behavior**: Pair brutalist structural candor — exposed carbon-ink grid rules, sharp zero-radius rectilinear and chamfered geometry, monumental heavy sans display headers, inverted solid-ink focal cells, and strictly flat elevation — with editorial monograph discipline: warm cast-concrete paper ground, generous readable gutters, monospace catalog stamps and plate numbers, disciplined hairline dividers, and italic serif pull quotes. Accent vermilion functions strictly as architectural punctuation, status flagging, and structural register lines rather than decorative fill.
- **Theme**: Architectural Field Monograph — tactile cast-concrete stone paper anchored by carbon-ink structural geometry, monochrome/duotone architectural photography plates, and a single structural-vermilion survey accent. Cross-page motif: a crisp top-edge catalog register line paired with monospace plate codes (`CAT. 01`–`15`) and a sharp vermilion datum bar that shifts scale between structural anchor pages and dense analytical spreads.
- **Tone**: Authoritative, unsentimental, curatorial, structurally honest, and visually arresting.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #EFECE6 | Warm cast-concrete stone paper canvas |
| Secondary background | #E3DFD6 | Weathered aggregate stone tint for structural bands, alternating table rows, and schematic fields |
| Primary | #141210 | Carbon-ink structural black for heavy rules, mastheads, inverted anchor monoliths, and primary headings |
| Accent | #C83E2B | Structural-warning vermilion / survey oxide for register bars, focal callouts, demolition alerts, and primary chart highlights |
| Secondary accent | #3D4F5F | Weathered civic steel slate for preservation status, institutional tags, and comparative chart/table contrast |
| Body text | #1E1C1A | Deep charcoal ink (>13:1 contrast on #EFECE6) for high-legibility monograph prose |
| Secondary text | #59544D | Muted stone graphite for captions, metadata, axis labels, and photo credits |
| Divider | #B8B2A6 | Architectural hairline rule and gridline neutral |
| Surface | #F7F5F0 | Clean monograph inset paper surface for quote blocks, plate mats, and contrast panels |
| Scrim | #141210 | High-opacity dark plate overlay (used with alpha) for guaranteed contrast over architectural photography |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Monumental heavy display grotesque | Arial Black | — | sans-serif |
| Display | Oversized architectural poster numerals and hero stats | Arial Black | — | sans-serif |
| Data hero | High-impact archival KPI numerals and milestone years | Arial Black | — | sans-serif |
| Body | Crisp neo-grotesque exhibition body | Arial | — | sans-serif |
| Annotation | Technical surveyor and catalog monospace | Consolas | — | monospace |
| Footnote | Compact archival citation and photo-credit monospace | Consolas | — | monospace |
| Quote | Classical editorial serif for attributed architectural criticism | Georgia | — | serif |

- **Role rationale**: `Display` and `Data hero` share `Arial Black` with `Title` for monumental cover headlines, section numerals, and hero statistics; `Annotation` and `Footnote` adopt `Consolas` for field-guide catalog codes, axis labels, and photo credits; `Quote` adopts `Georgia` for attributed verbatim criticism and architectural theory quotes.
- **Title stack**: Arial Black, sans-serif
- **Display stack**: Arial Black, sans-serif
- **Data hero stack**: Arial Black, sans-serif
- **Body stack**: Arial, sans-serif
- **Annotation stack**: Consolas, monospace
- **Footnote stack**: Consolas, monospace
- **Quote stack**: Georgia, serif

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Cover title | 56 |
| Chapter title | 48 |
| Data hero | 44 |
| Title | 36 |
| Subtitle | 28 |
| Lead | 24 |
| Body | 22 |
| Quote | 22 |
| Annotation | 16 |
| Footnote | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: Top-left catalog datum and monumental headline establish architectural authority immediately, guiding the eye into the dominant visual anchor (photograph, native chart, schematic diagram, or semantic matrix) before resolving into concise supporting field notes and monospace attribution.
- **Composition tendency**: Varied editorial-architectural spreads — asymmetric photographic monoliths, full-height rule dividers, inverted solid-ink manifesto columns, clean two-plate diptychs, chart-led data pages, and full-width archival tables; avoid repetitive uniform card grids.
- **Cross-page continuity**: Consistent warm-stone ground (`#EFECE6`), 1px–3px carbon-ink structural rules, monospace top-bar catalog identifiers (`FIELD GUIDE // SECTION`), and bottom pagination + inline photo credit discipline. Selected cross-slide Morph pairs preserve the vermilion datum bar and structural rules across key transitions.
- **Spacing posture**: Variable by page rhythm — stark monumental voids on anchor spreads, disciplined structured density on analytical and dossier pages, and open crisp clarity on the closing field checklist.
- **Spacing anchors**: Page margin 48px, block gap 24px, column gutter 28px, corner radius 0px, body leading 1.35×.

## VI. Icon Usage Specification

- **Primary bundled library**: chunk-filled

| Icon Path | Suitable Scenarios |
| --- | --- |
| chunk-filled/building | Civic buildings, architectural landmarks, institutional typologies |
| chunk-filled/city | Urban estates, housing developments, metropolitan brutalism |
| chunk-filled/museum | Cultural complexes, museums, theatres, galleries |
| chunk-filled/bridge | Infrastructure, bridges, transit structures |
| chunk-filled/compass-drafting | Architectural planning, formal legibility, design principles |
| chunk-filled/ruler | Structural modularity, proportion, measurement |
| chunk-filled/cube | Monolithic concrete mass, cast-in-situ volumes |
| chunk-filled/layers | Material honesty, shuttering texture, tiered elevations |
| chunk-filled/grid-masonry | Brickalism, masonry, modular facade grids |
| chunk-filled/columns | Exposed structure, colonnades, piers |
| chunk-filled/hammer | Construction, demolition, urban redevelopment |
| chunk-filled/book-open | Universities, libraries, architectural publications |
| chunk-filled/globe | International spread, cross-continental brutalism |
| chunk-filled/map-pin | Geographic coordinates, site identification |
| chunk-filled/shield-check | Heritage listing, Grade I/II preservation victories |
| chunk-filled/triangle-exclamation | Demolition threats, weathering hazards, RAAC crisis |
| chunk-filled/cloud-rain | Maritime climate weathering, water stains, moss and lichen |
| chunk-filled/leaf | Ecological neobrutalism, timber and recycled materials |
| chunk-filled/recycle | Adaptive reuse, soft renovations, reclaimed materials |
| chunk-filled/eye | Visual observation, exposed inner workings, field sight |
| chunk-filled/square-checkmark | Field identification checklist verification items |
| chunk-filled/badge-check | Pritzker citations, official heritage recognition |
| chunk-filled/quote-left | Editorial criticism and architect manifesto pull quotes |
| chunk-filled/clock | Chronological span, preservation campaign timelines |
| chunk-filled/flag | Cultural milestones, public campaigns |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P03 | chart | column_chart | Compare the chronological wave of 37 dated built works profiled in the Wikipedia source across five historical eras |
| P06 | chart | horizontal_bar_chart | Compare the geographic distribution of 81 named built works cited in the Wikipedia source across eight global regions |
| P10 | table | record_table | Present a structured archival field dossier of seven canonical brutalist landmarks from 1950 to 2008 |
| P11 | chart | donut_chart | Visualize the 2005 UK TV Demolition public vote showing 8 of 12 buildings chosen for demolition were brutalist |
| P12 | table | comparison_matrix | Contrast critics' indictments against defenders' ethic across five documented architectural dimensions |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| photo_barbican_raw.jpg | 8189x5459 | 3:2 | Canonical source photograph of Barbican Estate / Centre concrete architecture in London | Source | Full-bleed cover source feeding treated monograph plate | adaptive | web | Sourced | Barbican Estate London raw concrete towers and brutalist balconies exterior architectural photograph, dramatic geometric lines, crisp detail | none | local |
| photo_barbican_cover.jpg | 1600x1067 | 3:2 | Treated cover hero photograph of Barbican Estate raw concrete facade for Slide 01 | Photo | Full-bleed left monolith photographic field paired with carbon-ink title block | adaptive | web | Sourced | Derived from photo_barbican_raw.jpg; treatment=fit 1600x1067, grayscale, contrast 1.25, brightness 0.88; stark raw-concrete editorial cover plate | none | hero_page |
| photo_boston_city_hall_raw.jpg | 4320x3240 | 4:3 | Canonical source photograph of Boston City Hall exterior concrete cantilevers | Source | Diptych source feeding treated monograph plate | adaptive | web | Sourced | Boston City Hall exterior brutalist concrete facade and cantilevered upper floors from City Hall Plaza, sharp daylight architectural photograph | none | local |
| photo_boston_city_hall.jpg | 1244x933 | 4:3 | Treated civic case-study plate of Boston City Hall for Slide 07 | Photo | Framed left monograph plate in two-landmark transatlantic diptych | adaptive | web | Sourced | Derived from photo_boston_city_hall_raw.jpg; treatment=fit 1400x933, desaturate 0.85, contrast 1.18; warm monochrome architectural plate | none | local |
| photo_national_theatre_raw.jpg | 4160x3120 | 4:3 | Canonical source photograph of Royal National Theatre South Bank London | Source | Diptych source feeding treated monograph plate | adaptive | web | Sourced | Royal National Theatre South Bank London exterior brutalist concrete terraces and flytowers, crisp architectural view | none | local |
| photo_national_theatre.jpg | 1244x933 | 4:3 | Treated civic case-study plate of Royal National Theatre London for Slide 07 | Photo | Framed right monograph plate in two-landmark transatlantic diptych | adaptive | web | Sourced | Derived from photo_national_theatre_raw.jpg; treatment=fit 1400x933, desaturate 0.85, contrast 1.18; warm monochrome architectural plate | none | local |
| photo_geisel_library_raw.jpg | 6000x4000 | 3:2 | Canonical source photograph of Geisel Library at UC San Diego | Source | Campus case-study source feeding treated monograph plate | adaptive | web | Sourced | Geisel Library UC San Diego exterior brutalist cantilevered concrete piers and glazed upper levels, crisp architectural photograph | none | local |
| photo_geisel_library.jpg | 1400x933 | 3:2 | Treated campus landmark plate of Geisel Library for Slide 08 | Photo | Asymmetric left photographic anchor paired with right-column campus dossier | adaptive | web | Sourced | Derived from photo_geisel_library_raw.jpg; treatment=fit 1400x933, grayscale, contrast 1.22; stark architectural monochrome plate | none | local |
| photo_genex_tower_raw.jpg | 3456x5184 | 2:3 | Canonical source photograph of Western City Gate Genex Tower in Belgrade | Source | Global brutalism source feeding treated vertical plate | adaptive | web | Sourced | Western City Gate Genex Tower Belgrade Serbia exterior brutalist twin concrete skyscrapers connected by skybridge and top crown, sharp architectural view | none | local |
| photo_genex_tower.jpg | 933x1400 | 2:3 | Treated vertical monolith plate of Western City Gate Belgrade for Slide 09 | Photo | Tall right-edge architectural plate contrasting with left-side global typology notes | adaptive | web | Sourced | Derived from photo_genex_tower_raw.jpg; treatment=fit 1050x1400, duotone #141210:#ECE8DF, contrast 1.18; stark carbon-and-stone architectural plate | none | local |
| photo_preston_bus_station_raw.jpg | 1600x1191 | 4:3 | Canonical source photograph of Preston Bus Station Lancashire UK | Source | Preservation case-study source feeding treated plate | adaptive | web | Sourced | Preston Bus Station Lancashire England brutalist curved concrete facade exterior architectural photograph, clean geometric view | none | local |
| photo_preston_bus_station.jpg | 1253x933 | 4:3 | Treated preservation milestone plate of Preston Bus Station for Slide 13 | Photo | Top-left architectural evidence plate anchored above UK heritage listing victories | adaptive | web | Sourced | Derived from photo_preston_bus_station_raw.jpg; treatment=fit 1400x933, desaturate 0.82, contrast 1.18; editorial stone-gray concrete plate | none | local |
| photo_ningbo_museum_raw.jpg | 3000x2000 | 3:2 | Canonical source photograph of Wang Shu's Ningbo History Museum China | Source | Neobrutalism source feeding treated architectural plate | adaptive | web | Sourced | Ningbo History Museum China by Wang Shu exterior monumental concrete facade and reclaimed brick walls, crisp architectural view | none | local |
| photo_ningbo_museum.jpg | 1400x933 | 3:2 | Treated 21st-century neobrutalism plate of Ningbo Museum for Slide 14 | Photo | Dominant right-half architectural plate showcasing bamboo-cast concrete and reclaimed masonry | adaptive | web | Sourced | Derived from photo_ningbo_museum_raw.jpg; treatment=fit 1400x933, desaturate 0.55, contrast 1.12; subtly muted architectural color preserving reclaimed tile warmth | none | local |

## IX. Content Outline

### Part 1: Origins & Structural Ethic

#### Slide 01 - Cover: Brutalism Architectural Field Guide

- **Audience move**: Casual perception of concrete buildings as harsh or accidental → framed curiosity to read Brutalism as a coherent post-war architectural movement and heritage discipline
- **Relationships**: none
- **Cover impact**: Binding hook — "An Ethic of Raw Structure, Not an Aesthetic of Cruelty" paired with real London concrete monumentality (`photo_barbican_cover.jpg`); composition Reference: left photographic monolith bleeding to top/bottom/left edges, right architectural title plate divided by a stark vermilion register bar, catalog serial stamp (`FIELD MONOGRAPH // 1950–2026`), and concise inline photo credit.
- **Title**: BRUTALISM: AN ARCHITECTURAL FIELD GUIDE
- **Core message**: From 1950s post-war ethic of material honesty to 21st-century contested heritage — a structured visual guide to reading raw concrete architecture.
- **Content**:
  - Catalog masthead: `EDITION 1950–2026 // SOURCE: WIKIPEDIA ARCHITECTURAL SURVEY`
  - Main stacked title: `BRUTALISM` + subtitle `An Architectural Field Guide`
  - Standfirst hook: "Born in post-war Britain as an ethic of bare structure and honest materials, Brutalism reshaped civic halls, universities, and social housing worldwide — before sparking fierce demolition battles and a 21st-century revival."
  - Three concise scope markers: `01 ORIGINS & ANATOMY` · `02 GLOBAL LANDMARKS` · `03 CONTESTED HERITAGE`
- **Images**: `photo_barbican_cover.jpg` — high-contrast raw concrete hero photograph of the Barbican Estate/Centre, London, with clean inline attribution.
- **Motion suggestion**: Subtle entrance of title plate and structural vermilion datum bar; the top catalog rule and vermilion register bar act as a Morph continuity anchor into Slide 02.

#### Slide 02 - Etymology & Intellectual Lineage (1950–1966)

- **Audience move**: Assumed link between "Brutalism" and the English word "brutal" → accurate grasp of its Swedish coinage (*nybrutalism*), British manifesto, and French concrete etymology (*béton brut*)
- **Relationships**: Four ordered chronological milestones (`1950 Uppsala` → `1953–54 UK Manifesto` → `1955 Codification` → `1966 Global Formula`) linked by intellectual transmission from Sweden to Britain to Western architectural discourse, contrasted with the common "brutal = harsh" misconception.
- **Composition**: Editorial chronology led by oversized monospace year monoliths connected across a sharp horizontal datum track with directional sequence chevrons, backed by a bottom inverted-ink misconception callout strip separating *béton brut* ("raw concrete") and *art brut* ("raw art") from "cruelty".
- **Title**: From Nybrutalism to Béton Brut: How a Movement Got Its Name
- **Core message**: "Brutalism" originated not as a slur for harshness, but from Swedish architect Hans Asplund's *nybrutalism* (1950) and Le Corbusier's French term *béton brut* ("raw concrete").
- **Content**:
  - **1950 · Villa Göth, Uppsala**: Swedish architect Hans Asplund coins *nybrutalism* for Bengt Edman and Lennart Holm's brick-and-concrete house displaying exposed I-beams and board-marked concrete; visiting English architects (Michael Ventris, Oliver Cox, Graeme Shankland) bring the term to Britain.
  - **1953–1954 · Alison & Peter Smithson**: First published English use appears in *Architectural Design* (Nov 1953) for their unbuilt Soho house ("structure exposed entirely, without interior finishes"); Hunstanton School (Norfolk, 1954) becomes the first completed building titled "new brutalist" by its architects.
  - **1955 · Reyner Banham's Essay**: Critic Reyner Banham popularizes the term in *Architectural Review* (*The New Brutalism*), framing it as both ethic and aesthetic and linking it to *art brut* ("raw art") and *béton brut* ("raw concrete").
  - **1966 · The Global Verbal Formula**: Banham's book *The New Brutalism: Ethic or Aesthetic?* credits Le Corbusier's phrase *béton-brut* as the single formula that made the concept admissible across Western languages.
  - **Field Note (Bottom Band)**: Influenced by earlier modernists Le Corbusier, Louis Kahn, Ludwig Mies van der Rohe (1946 IIT Alumni Memorial Hall), and Alvar Aalto — a deliberate reaction against 1940s architectural nostalgia.
- **Motion suggestion**: Preserve the vermilion top register bar as a Morph endpoint from Slide 01; sequentially reveal the four chronological milestone columns left-to-right.

#### Slide 03 - The Chronological Wave (1950s–2010s)

- **Audience move**: Vague sense of Brutalism as "old mid-century concrete" → quantitative mental model of its sharp 1960s expansion, 1970s tapering, and post-2008 revival
- **Relationships**: Ordered decade-by-decade distribution of 37 explicitly dated built works from the Wikipedia source (`1950s` → `1960s` → `1970s` → `1980s–90s` → `2000s–10s`), linked to three historical drivers (post-war civic/campus expansion, late-1970s shift to high-tech/deconstructivism, and 21st-century neobrutalist revival).
- **Composition**: Dominant left-hand calibrated native column chart (`62%` width) highlighting the 1960s peak bar in structural vermilion against carbon-ink and slate bars; right-hand ruled editorial commentary column with three concise era diagnostics and transparent scope citation.
- **Title**: Peak Concrete: The 1960s Civic & Campus Wave
- **Core message**: Nearly half (18 of 37) of all dated built landmarks documented in the Wikipedia survey were completed or designed in the 1960s, before popularity declined in the late 1970s and resurged after 2008.
- **Content**:
  - Chart data — Dated built works profiled in `Brutalist_architecture_Wikipedia.md` (n = 37, grouped by completion/design decade): `1950s: 5` · `1960s: 18` · `1970s: 9` · `1980s–90s: 2` · `2000s–10s: 3`.
  - **1950s Genesis (5 works)**: Small experimental houses and schools — Villa Göth (1950), Hunstanton School (1954), Sugden House (1955), Milwaukee War Memorial (1957), Cambridge Architecture extension (1959).
  - **1960s Expansion (18 works)**: Post-war UK new universities, civic centers, and municipal housing drive a 3.6× surge across Britain, North America, Australia, and Southeast Asia.
  - **Late-1970s Decline to Revival (9 → 2 → 3)**: By the early 1980s the original movement yielded to structural expressionism (high-tech) and deconstructivism — until 21st-century neobrutalism (Ningbo Museum 2008, UTEC Lima 2015, Silberrad Centre 2015) rekindled interest.
- **Visualization**: `wave-by-decade` (`chart/column_chart`) — vertical column chart of 37 explicitly dated built works across five eras (1950s: 5, 1960s: 18, 1970s: 9, 1980s–90s: 2, 2000s–10s: 3).
- **Native-ready**: `wave-by-decade=yes`

#### Slide 04 - Formal Anatomy & Banham's Triad

- **Audience move**: Seeing concrete blocks as monolithic sameness → recognizing the four structural signatures and Banham's three formal criteria that define a true Brutalist work
- **Relationships**: Parent-child decomposition linking the overarching philosophy ("an ethic, not an aesthetic") to Banham's three codified criteria on the left and four observable architectural anatomy traits on the right.
- **Composition**: Left inverted carbon-ink manifesto slab (`36%` width) framing Banham's 1955 three-part codification and Peter Smithson's material quote; right structured 2×2 architectural anatomy blueprint panel with sharp ruled frames, `chunk-filled` icons, and chamfered catalog badges.
- **Title**: Reading Raw Concrete: Banham's Triad & Formal Anatomy
- **Core message**: Reyner Banham codified Brutalism around legible plan, exhibited structure, and materials "as found" — realized through board-marked concrete, exposed services, modular massing, and even raw brick.
- **Content**:
  - **Left Manifesto Slab — Banham's 1955 Criteria**:
    - `01` Formal legibility of plan (whole-site graphic clarity of functions & people-flows).
    - `02` Clear exhibition of structure (load-bearing frames and piers fully visible).
    - `03` Valuation of materials for their inherent qualities "as found" + visual coherence ("image").
    - Verbatim quote (Peter Smithson): *"the seeing of materials for what they were: the woodness of the wood; the sandiness of sand."* — echoing the Smithsons' creed: *"an ethic, not an aesthetic."*
  - **Right 4-Part Formal Anatomy**:
    - **A · In-Situ Béton Brut**: Low-cost unpainted concrete cast in situ, preserving rough timber "shuttering" board marks on exterior and interior planes.
    - **B · Exposed Services & Circulation**: Hidden infrastructure made legible — Hunstanton School's visible water-tank tower and exposed pipes/conduits; Smithsons' elevated "streets in the sky".
    - **C · Modular Functional Volumes**: Recurring geometric modules and projected exterior masses telegraphing special interior rooms (e.g., Boston City Hall's council chambers).
    - **D · Beyond Concrete ("Brickalism")**: Honest structural palettes also span steel, glass, timber, rough-hewn stone, gabions, and load-bearing brick — from Soho (1952) to Colin St John Wilson's British Library (1982–1998).

### Part 2: Global Footprint & Canonical Landmarks

#### Slide 05 - Section Divider: Civic Monuments & Global Campuses

- **Audience move**: Completing theoretical/etymological foundation → shifting perspective to Brutalism's real-world global geography and monumental case studies
- **Relationships**: Four parallel regional arcs (`UK Welfare State`, `North America Civic & Campus`, `Eastern Bloc Egalitarianism`, `Global Adaptations`) organized under Part II.
- **Composition**: Stark high-contrast section anchor spread — warm-stone left field dominated by an oversized monumental `02` numeral in carbon-ink with a full-height vermilion structural rule bisecting a right carbon-ink preview strip listing the four global chapters ahead.
- **Title**: CIVIC MONUMENTS & GLOBAL CAMPUSES
- **Core message**: Born in post-war British reconstruction, Brutalism traveled rapidly across ideological lines — shaping capitalist civic halls, socialist housing estates, and expanding universities on five continents.
- **Content**:
  - Part marker: `PART 02 // GEOGRAPHY, TYPOLOGIES & CASE STUDIES`
  - Monumental numeral: `02`
  - Preview index of Slides 06–10: `06 Global Distribution` · `07 Civic Case Studies` · `08 University Campuses` · `09 Eastern Bloc & Global` · `10 Canonical Field Dossier`
- **Motion suggestion**: Monumental numeral and vermilion vertical datum bar serve as a Morph anchor transitioning into the regional chart header on Slide 06.

#### Slide 06 - Geographic Footprint Across Eight Regions

- **Audience move**: Viewing Brutalism as strictly British or Soviet → appreciating its wide international diffusion and institutional dominance in Britain, North America, and beyond
- **Relationships**: Ranked horizontal comparison of 81 named built works cited across eight global regions in the Wikipedia source, linked to three institutional adoption drivers (welfare state, public universities, socialist egalitarianism).
- **Composition**: Left `58%` calibrated native horizontal bar chart ranking all eight regions with vermilion emphasis on the UK birthplace and slate/charcoal tonal gradation; right `38%` structured synthesis column of ideological & institutional drivers.
- **Title**: From Post-War Britain to Five Continents
- **Core message**: Britain (28) and the United States (19) anchor more than half of the 81 named built works in the Wikipedia survey, yet Brutalism took root across Canada, Eastern Europe, Asia, Latin America, Australia, and Africa.
- **Content**:
  - Chart data — Named built works cited in `Brutalist_architecture_Wikipedia.md` (n = 81): `United Kingdom: 28` · `United States: 19` · `Canada: 8` · `Balkans & Eastern Bloc: 7` · `Asia: 6` · `Latin America: 5` · `Australia: 4` · `Other Europe, Turkey & Africa: 4`.
  - **United Kingdom (28)**: Utilitarian social housing, cultural complexes (Barbican, National Theatre, Southbank), and 1960s university expansions led by the Smithsons, Ernő Goldfinger, Chamberlin Powell & Bon, Denys Lasdun, and Basil Spence.
  - **North America (27 combined)**: Civic monuments (Boston City Hall, Winnipeg Civic Centre) and ambitious brutalist libraries & whole-campus plans (Yale, UMass Dartmouth, UIC, UC San Diego, Toronto, Simon Fraser).
  - **Socialist & Post-Colonial States**: Embraced across communist Europe (*panelaky*, Belgrade, Skopje) and Vietnam's *bao cấp* era because bare concrete rejected bourgeois ornament and emphasized social equality.
- **Visualization**: `regional-footprint` (`chart/horizontal_bar_chart`) — ranked horizontal bar chart of 81 named built works across 8 regions.
- **Native-ready**: `regional-footprint=yes`
- **Motion suggestion**: Preserve the vermilion datum accent from Slide 05 via Morph; reveal regional bars and right-side synthesis sequentially.

#### Slide 07 - Civic Case Study Diptych: Boston City Hall & Royal National Theatre

- **Audience move**: Abstract descriptions of exposed structure → seeing side-by-side how real civic monuments express public function and horizontal concrete drama on opposite sides of the Atlantic
- **Relationships**: Parallel visual and functional comparison of two iconic public institutions (`Boston City Hall, 1962` vs. `Royal National Theatre, London`).
- **Composition**: Crisp architectural exhibition diptych — two equal-width landscape photographic plates (`photo_boston_city_hall.jpg` and `photo_national_theatre.jpg`) mounted in stark ruled frames with monospace plate codes, each anchored above a structured field-spec block and clean inline photo credit.
- **Title**: Civic Theatre in Cast Concrete: Two Transatlantic Icons
- **Core message**: Both Boston City Hall and London's Royal National Theatre prove Brutalism's civic ambition — turning raw cast concrete into unmistakable public legibility and sculptural urban plazas.
- **Content**:
  - **Plate 01 · Boston City Hall (Designed 1962 · Boston, US)**:
    - *Architectural move*: Projected, dramatically differentiated upper volumes explicitly broadcast the special civic rooms behind the walls — including the mayor's office and city council chambers.
    - *Field cue*: Deep structural overhangs and monumental brick-to-concrete plaza transition showcase Brutalism's commitment to making inner civic workings readable from the street.
  - **Plate 02 · Royal National Theatre (Sir Denys Lasdun · South Bank, London)**:
    - *Architectural move*: Interlocking horizontal board-marked concrete terraces and sculpted flytowers compose an open cultural landscape along the Thames.
    - *Field cue*: Anchors London's wider South Bank cultural precinct alongside Norman Engleback's Hayward Gallery and Queen Elizabeth Hall — demonstrating monumental concrete tuned for public gathering.
- **Images**: `photo_boston_city_hall.jpg` (left plate) and `photo_national_theatre.jpg` (right plate), paired as a symmetric transatlantic diptych with per-plate inline credits.

#### Slide 08 - The Concrete University: Campuses as Patronage

- **Audience move**: Associating Brutalism mostly with grey council flats → discovering that universities were Brutalism's boldest patrons, producing Grade I listed works and iconic libraries
- **Relationships**: Focal visual case study (`Geisel Library, UC San Diego`) paired with a parallel two-region campus roster (`British New Universities & Oxbridge` vs. `North American Libraries & Whole Campuses`).
- **Composition**: Asymmetric editorial spread — left `46%` stark monochrome photograph of Geisel Library (`photo_geisel_library.jpg`) topped by a chamfered catalog tag and cost-to-concrete backstory; right `50%` two-tier structured campus synthesis separating UK listed monuments from North American megastructures.
- **Title**: The Concrete University: Campuses as Architectural Patronage
- **Core message**: Rapid post-war higher-education expansion turned British and North American campuses into Brutalism's premier testing ground — yielding Grade I listed icons alongside famously polarising libraries.
- **Content**:
  - **Left Case Study — Geisel Library (William Pereira, 1969–70 · UC San Diego)**:
    - Bridges brutalism and futurism: originally conceived in steel and glass before cost constraints moved its structural frame outside in sculpted concrete piers.
  - **Right Upper — British University Patronage**:
    - Early Oxbridge pioneers: St John's College 'beehives' (Oxford, 1958–60) & Cambridge Architecture extension (1959).
    - James Stirling's *Red Trilogy*: Leicester Engineering (1959–63), Cambridge History Faculty (Grade II*, 1964–67), Florey Building Oxford (1966–71).
    - Iconic 1960s campuses: Basil Spence's Grade I Falmer House (Sussex, 1960–62), Denys Lasdun's UEA 'ziggurats' (1968), and Durham's Ove Arup Grade I Kingsgate Bridge (1963) + saved Dunelm House (1964–66).
  - **Right Lower — North American Campuses & Libraries**:
    - Whole-campus concrete visions: Paul Rudolph's Yale Art & Architecture Building (1963) & UMass Dartmouth (1964); Walter Netsch's UIC Circle Campus and Regenstein & Northwestern libraries.
    - Polarising monumental libraries: Toronto's Robarts Library (1968–73, opened 1974 — "crowning achievement" vs. "blunder on the grandest scale") and Georgetown's Lauinger Library (1970 — 1976 AIA Merit Award vs. later "ugliest" lists).
- **Images**: `photo_geisel_library.jpg` — high-contrast monochrome exterior plate on left column with inline photo credit.

#### Slide 09 - Eastern Bloc Egalitarianism & Global Expressions

- **Audience move**: Western-centric view of Brutalism → global understanding of how socialist Europe, Latin America, Asia, Canada, and Australia localized raw concrete
- **Relationships**: Four parallel regional adaptations (`Yugoslavia & Eastern Bloc`, `Latin America`, `Vietnam & Southeast Asia`, `Canada, Australia & Beyond`) anchored visually by Belgrade's Western City Gate (Genex Tower).
- **Composition**: Left `54%` crisp four-band architectural field digest with sharp carbon-ink horizontal rules and `chunk-filled` typology icons; right `42%` full-height vertical duotone photograph of Western City Gate (`photo_genex_tower.jpg`) with overlaid monospace elevation metrics (`36 STOREYS · 117M / 135–140M`).
- **Title**: Socialist Equality & Global Adaptations
- **Core message**: From Yugoslav concrete skyscrapers and Czechoslovak *panelaky* to Buenos Aires, Hanoi, Vancouver, and Canberra, architects fused brutalist honesty with local climate, politics, and monumentality.
- **Content**:
  - **Yugoslavia & Eastern Bloc (mid-1960s–late 1980s)**: Communist states embraced concrete for egalitarian modernity — Czechoslovakia's prefabricated *panelaky*; Skopje's Goce Delčev dormitory (Georgi Konstantinovski, 1971); Belgrade's "TV buildings" and **Western City Gate / Genex Tower** (Mihajlo Mitrović, 1977: 36 storeys, twin towers joined by a 2-storey bridge & revolving restaurant, 117m / 135–140m tall); Bosnia's Lamela in Zenica (Slobodan Jovandić).
  - **Latin America**: Clorindo Testa's sculptural **Banco de Londres y América del Sur HQ** and **National Library of Argentina** in Buenos Aires, alongside Caracas's Teresa Carreño Cultural Complex.
  - **Vietnam & Southeast Asia**: Hanoi's *bao cấp* era shaped by Soviet-trained architects — Garol Isakovich's **Vietnam-Soviet Friendship Palace** (1985) — contrasted with South Vietnam's **Independence Palace** (Ngô Viết Thụ, 1966) and university campuses in Ho Chi Minh City, Phnom Penh, and Hue.
  - **Commonwealth & Global Reach**: Arthur Erickson's Simon Fraser University, UBC Museum of Anthropology, and Vancouver Law Courts; Australia's High Court (Christopher Kringas), Fisher Library (Ken Woolley), and Melbourne's Harold Holt Swimming Centre (1967); Turkey's METU Ankara (Behruz & Altuğ Çinici) and Johannesburg's Rand Afrikaans University.
- **Images**: `photo_genex_tower.jpg` — tall vertical carbon-and-stone duotone plate of Western City Gate, Belgrade, with clean inline photo credit.

#### Slide 10 - Canonical Landmarks Field Dossier

- **Audience move**: Dispersed examples across chapters → one clean, scannable reference catalog spanning Brutalism's complete 1950–2008 arc
- **Relationships**: Structured row-by-column archival catalog of seven source-verified landmarks ordered chronologically from 1950 to 2008.
- **Composition**: Full-width museum-grade native semantic table (`table/record_table`) crowned by a crisp monospace catalog bar (`ARCHIVE INDEX · 7 SOURCE-VERIFIED MONUMENTS`) and supported by a concise structural synthesis strip along the bottom edge.
- **Title**: Field Dossier: Seven Canonical Brutalist Landmarks
- **Core message**: Across six decades and four continents, seven canonical works chart Brutalism's evolution from exposed domestic brick and civic infrastructure to global museum icons.
- **Content**:
  - Table columns: `Landmark` | `Architect` | `Year` | `Location` | `Field Distinction & Documented Status`
  - Row 1: `Villa Göth` | `B. Edman & L. Holm` | `1950` | `Uppsala, Sweden` | `First called "nybrutalism"; listed historic (1995)`
  - Row 2: `Hunstanton School` | `A. & P. Smithson` | `1954` | `Norfolk, UK` | `First completed "new brutalist" work; exposed pipes & tank`
  - Row 3: `Falmer House` | `Basil Spence` | `1960–62` | `Sussex, UK` | `Grade I listed; board-marked concrete arches on brick piers`
  - Row 4: `Kingsgate Bridge` | `Ove Arup` | `1963` | `Durham, UK` | `Grade I listed; one of only six post-1961 works listed Grade I by 2017`
  - Row 5: `Geisel Library` | `William Pereira` | `1969–70` | `UC San Diego, US` | `Exterior concrete piers after steel-and-glass cost redesign`
  - Row 6: `Western City Gate` | `Mihajlo Mitrović` | `1977` | `Belgrade, Serbia` | `36-storey twin towers (117m); skybridge & revolving crown`
  - Row 7: `Ningbo Museum` | `Wang Shu` | `2008` | `Ningbo, China` | `Bamboo-cast neobrutalist concrete; 2012 Pritzker "urban icon"`
- **Visualization**: `canonical-dossier` (`table/record_table`) — structured 7-row × 5-column archival reference table.
- **Native-ready**: `canonical-dossier=yes`

### Part 3: Contested Heritage, Revival & Field Identification

#### Slide 11 - Public Backlash & Climate Decay

- **Audience move**: Dismissing public hostility toward Brutalism as pure ignorance → understanding the tangible material, climatic, and cultural drivers behind its unpopularity
- **Relationships**: Quantitative public verdict (`2005 Demolition TV vote: 8 of 12 Brutalist`) linked to three root causes of backlash (maritime weathering, totalitarian/decay associations, and changing public taste).
- **Composition**: Left `42%` calibrated native donut chart (`chart/donut_chart`) with bold centered hero ratio `8 / 12` (`67%`) in structural vermilion; right `54%` ruled diagnostic analysis plus a `Georgia` italic critical quote box from Simon Jenkins (2024) and *The Economist* (2014).
- **Title**: Why the Public Turned Against Raw Concrete
- **Core message**: Brutalism drew unmatched hostility — accounting for 8 of 12 buildings chosen for destruction in the 2005 UK TV vote *Demolition* — driven by poor weathering in damp climates and associations with urban decay.
- **Content**:
  - Chart data — 2005 UK TV programme *Demolition* public vote (n = 12 buildings selected for demolition): `Brutalist buildings: 8 (66.7%)` · `All other styles: 4 (33.3%)`.
  - **Maritime Weathering Pathology**: Unpainted concrete ages poorly in damp, cloudy climates (NW Europe, New England), accumulating dark water streaks, moss, lichen, and orange rust stains bleeding from internal steel reinforcing bars.
  - **Cultural & Political Stigma**: Critics read stark facades as "cold" and reminiscent of totalitarianism; vast raw walls also proved prone to graffiti and became symbols of urban decay.
  - **Editorial Voices**: *The Economist* (2014) noted that public demolition campaigns overwhelmingly target brutalist works; historian Simon Jenkins (2024) wrote: *"Few styles in history can have been met with so many pleas from its users to see it destroyed."*
- **Visualization**: `demolition-poll` (`chart/donut_chart`) — native donut chart of the 2005 *Demolition* TV vote (8 Brutalist vs. 4 Other, n = 12).
- **Native-ready**: `demolition-poll=yes`

#### Slide 12 - Critics vs. Defenders: The Concrete Divide

- **Audience move**: Binary "ugly vs. cool" argument → balanced architectural vocabulary for debating Brutalism across five concrete analytical dimensions
- **Relationships**: Five-row structured contrast comparing `Critics' Indictment` against `Defenders' Ethic` across aesthetic, material, political, social, and heritage dimensions.
- **Composition**: Full-width native comparison matrix (`table/comparison_matrix`) with contrasting vermilion (`CRITICS' INDICTMENT`) and civic-slate (`DEFENDERS' ETHIC`) column headers, grounded by a dual-quote bottom dialectic strip contrasting Nikolaus Pevsner's praise for Dunelm House and Catherine Croft's 2026 Southbank victory against Simon Heffer's demolition call.
- **Title**: The Concrete Divide: Critics vs. Defenders
- **Core message**: Brutalism remains uniquely polarising because the exact qualities defenders revere as structural honesty and egalitarian craft are the ones critics condemn as bleak and alienating.
- **Content**:
  - Table columns: `Dimension` | `Critics' Indictment` | `Defenders' Ethic`
  - Row 1 (`Aesthetic`): `"Cold", monumental eyesores ("facade only a mother could love" — SIU Faner Hall)` | `Coherent sculptural "image" rejecting 1940s nostalgia; honest geometry over ornament`
  - Row 2 (`Material Aging`): `Streaks, moss, lichen, rebar rust, and graffiti in damp maritime climates` | `Reverence for raw materials "as found"; patina of timber-cast concrete & brick`
  - Row 3 (`Political Meaning`): `Associated with totalitarianism, bureaucracy, and imposed urban decay` | `Post-war socialist egalitarianism — civic dignity & affordable housing without bourgeois facade`
  - Row 4 (`Landscape & Fit`): `Condemned as alienating bulk ("a blunder on the grandest scale" — Robarts, 1974)` | `Can honor site vernacular ("Brutal by tradition but not brutal to the landscape" — Pevsner on Dunelm House)`
  - Row 5 (`Heritage Verdict`): `Target of public demolition polls & editorials (e.g. Simon Heffer calling to raze Southbank, 2026)` | `Protected via Grade I/II listings & 20th Century Society campaigns ("finally come of age" — Catherine Croft, 2026)`
- **Visualization**: `critics-defenders` (`table/comparison_matrix`) — 5-row × 3-column structured comparison matrix.
- **Native-ready**: `critics-defenders=yes`

#### Slide 13 - Demolition Losses & Preservation Victories (1993–2026)

- **Audience move**: Abstract heritage debate → concrete timeline of irreplaceable icons already demolished versus hard-won conservation victories culminating in 2026
- **Relationships**: Direct contrast between `Saved & Listed Landmarks` (left, led by Preston Bus Station & Southbank Centre 2026) and `Notable Demolished Losses` (right, 1993–2019), plus active structural vulnerability (UEA ziggurats RAAC closure 2023).
- **Composition**: Asymmetric two-column ledger split by a thick carbon-ink vertical divider — left `48%` treated plate of Preston Bus Station (`photo_preston_bus_station.jpg`) over a civic-slate heritage victories checklist; right `48%` vermilion-headered **Demolished Registry** with crisp monospace dates and an amber/vermilion structural risk note on UEA's 2023 RAAC crisis.
- **Title**: Saved or Razed: The Battle for Brutalist Heritage
- **Core message**: High-profile losses like Robin Hood Gardens (2017) and Birmingham Central Library (2016) galvanized conservationists — culminating in historic Grade II protections for Preston Bus Station (2013), Dunelm House (2021), and London's Southbank Centre (2026).
- **Content**:
  - **Left · Heritage Victories (Listed & Protected)**:
    - Photo plate: **Preston Bus Station (1969)** — survived two demolition bids to win **Grade II listing (Sept 2013)**.
    - **Villa Göth (Uppsala)** — listed historically significant (3 March 1995).
    - **Dunelm House (Durham)** — saved from demolition in **2021 (Grade II)** after a 5-year Twentieth Century Society campaign.
    - **Southbank Centre (London, incl. QEH & Hayward Gallery)** — won **Grade II listing (Feb 2026)** after a **35-year** campaign; C20 Director Catherine Croft: *"The battle has been won and brutalism has finally come of age."*
    - Active conservation spotlights: Scotland's St. Peter's Seminary (Cardross) & New Haven's Pirelli Tire Building.
  - **Right · Notable Demolished Losses**:
    - `1993` · **Queen Elizabeth Square flats** (Glasgow, built 1962)
    - `2004` · **Tricorn Centre** (Portsmouth — Owen Luder & Rodney Gordon; plus Gateshead's Trinity Square car park of *Get Carter* fame)
    - `2014` · **Third Church of Christ, Scientist** (Washington, D.C. — Araldo Cossutta)
    - `2016` · **Birmingham Central Library** (John Madin)
    - `2017` · **Robin Hood Gardens** (East London — Alison & Peter Smithson)
    - `2019` · **Welbeck Street Car Park** (London) & Marcel Breuer's American Press Institute (Reston, VA)
    - *Ongoing Risk*: UEA's Grade II* ziggurats closed in 2023 due to the UK RAAC concrete crisis (refurbishment unscheduled as of Feb 2025).
- **Images**: `photo_preston_bus_station.jpg` — editorial treated photograph of Preston Bus Station anchored at top-left with inline photo credit.

#### Slide 14 - 21st-Century Revival & Neobrutalism

- **Audience move**: Thinking of Brutalism as a dead 20th-century artifact → seeing how post-2015 publishing, Pritzker-winning commissions, and softer ecological materials birthed *neobrutalism*
- **Relationships**: Three linked revival strands (`Post-2015 Cultural Resurgence`, `Pritzker-Era Private & Cultural Commissions`, `Softer & Ecological Material Adaptation`) visually anchored by Wang Shu's Ningbo Museum (2008).
- **Composition**: Left `48%` three-tier editorial progression separated by crisp carbon-ink rules and monospace tags; right `48%` subtly muted color-retained photograph of Ningbo Museum (`photo_ningbo_museum.jpg`) with a carbon-ink museum caption plate detailing its bamboo-formwork concrete and 2012 Pritzker citation.
- **Title**: Neobrutalism: The 21st-Century Revival
- **Core message**: Since 2015, Brutalism has surged back into architectural culture — evolving into *neobrutalism*, where exposed structural honesty meets Pritzker-winning cultural icons, private commissions, and ecological materials.
- **Content**:
  - **1 · The Post-2015 Publishing Wave**: Renewed fascination propelled by landmark guides and atlases — *Brutal London* (2015), *Brutalist London Map* (2015), *This Brutal World* (2016), *SOS Brutalism: A Global Survey* (2017), and *Atlas of Brutalist Architecture* (2018).
  - **2 · Pritzker Icons & Private Commissioning**: Unlike post-war state welfare housing, neobrutalist works are often privately or culturally commissioned — including **Wang Shu's Ningbo Museum (2008)** (bamboo-cast concrete; 2012 Pritzker citation: *"an urban icon"*) and **UTEC Campus in Lima, Peru (2015)** by Yvonne Farrell & Shelley McNamara (2020 Pritzker Prize citation).
  - **3 · Softened Finishes & Ecological Honesty**: Newer works and adaptive renovations (like Sheffield's **Park Hill**) soften concrete via sandblasting, stucco, or patterned precast panels — while **University of Essex's Silberrad Student Centre (2015)** uses contextual board-marked concrete and Madrid's **Colegio Reggio** applies exposed honesty to ecological recycled brick and timber.
- **Images**: `photo_ningbo_museum.jpg` — subtly desaturated architectural photograph of Wang Shu's Ningbo Museum on right half with inline photo credit.
- **Motion suggestion**: Preserve the horizontal vermilion datum line into Slide 15's colophon bar via Morph.

#### Slide 15 - Closing: The Five-Point Field Identification Checklist

- **Audience move**: Absorbed historical narrative and examples → equipped with an immediately usable five-point rubric to spot and evaluate Brutalist buildings in the field
- **Relationships**: Five parallel diagnostic identification criteria (`01`–`05`) synthesizing the entire guide's ethos and visual taxonomy.
- **Closing impact**: Binding takeaway — "Read raw concrete as an architectural ethic of honesty, utility, and legible structure — not merely an aesthetic of severity" — paired with a five-point portable field rubric; composition Reference: inverted carbon-ink left colophon slab (`34%` width) carrying the core synthesis and archival provenance, paired with five crisp horizontal numbered verification strips on warm stone paper using `chunk-filled` icons and chamfered tags.
- **Title**: THE FIELD CHECKLIST: FIVE TESTS FOR BRUTALISM
- **Core message**: Before labeling a concrete building "Brutalist", test it against five structural and material signatures — from *as-found* surfaces and exposed systems to civic clarity.
- **Content**:
  - **Left Colophon Monolith (Inverted Ink)**:
    - Closing synthesis: *"Brutalism is an ethic before it is an aesthetic: every beam, pipe, board mark, and mass declares how a building stands and whom it serves."*
    - Source provenance: Grounded strictly in `Brutalist_architecture_Wikipedia.md` (retrieved 2026) and openly licensed Wikimedia Commons architectural photography.
  - **Right Five-Point Field Identification Rubric**:
    - `01 · AS-FOUND MATERIALITY` — Look for unpainted cast-in-situ concrete (*béton brut*) showing timber shuttering grain, raw structural brick (*brickalism*), or honest timber/steel/stone without decorative veneer.
    - `02 · EXHIBITED STRUCTURE & SERVICES` — Load-bearing piers, cantilevered beams, stair towers, water tanks, or utility conduits stand openly legible rather than concealed behind facades.
    - `03 · LEGIBLE MODULAR VOLUMES` — Distinct functional rooms or repetitive dwelling modules telegraph the interior plan cleanly on the exterior elevation.
    - `04 · MONOLITHIC MASS & SILHOUETTE` — Angular, heavy geometric presence — massive in character even at modest domestic scale (e.g., Villa Göth) — rejecting retrospective ornament.
    - `05 · CIVIC OR INSTITUTIONAL ETHOS` — Look for social housing, public theatres, universities, libraries, city halls, and transit hubs built to project democratic utility and structural permanence.
- **Motion suggestion**: Preserve the vermilion datum accent from Slide 14 via Morph; sequentially stamp checklist items `01` through `05`.

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: Author curated architectural-historian and field-guide narration for all 15 slides grounded strictly in `sources/Brutalist_architecture_Wikipedia.md` and each final slide's visible visual/data elements; never include image license strings or credit lines in speaker notes.
- **Total duration**: 18 minutes (~60–85 seconds per slide)
- **Notes style**: Authoritative, engaging museum-curator and architectural-seminar voice — connecting historical facts, verbatim quotes, and visual sightlines seamlessly between slides.
- **Presentation purpose**: Inform and teach readers how to read, contextualize, and evaluate Brutalist architecture — from 1950s etymology and structural anatomy through global landmarks, reception debates, heritage battles, and 21st-century neobrutalism to a practical five-point field checklist.
