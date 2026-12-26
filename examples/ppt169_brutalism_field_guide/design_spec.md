<!-- ppt-master-schema: design-spec/v1 -->
# Brutalism: An Architectural Field Guide - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | Brutalism: An Architectural Field Guide |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 15 |
| Primary Language | en-US |
| Target Audience | Architecture readers, design students, urban heritage practitioners, and cultural audiences |
| Communication Intent | Explain Brutalist architecture's etymology, structural ethic, global postwar reach, public backlash, preservation battles, and post-2015 revival through verified historical cases, architectural photography, and quantitative evidence |
| Desired Audience Outcome | Recognize Brutalism as an ethic of raw structure and material honesty rather than cruelty, situate its canonical landmarks globally, and apply a five-point recognition checklist in the field |
| Core Message / Ask / Action | Brutalism is an ethic of raw structure, material honesty, and civic utility — not an aesthetic of cruelty |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit |
| Custom Animations | enabled — explicit |
| Narration Audio | disabled — default |
| Required Coverage | Wikipedia Brutalist architecture survey (1950–2026); Banham's 1955 triad; three native editable charts (P03 n=37, P06 n=81, P11 n=12); two native editable tables (P10 8×5 dossier, P12 6×3 dialectic); all 7 pre-staged Wikimedia Commons photographs with exact aspect ratios and attribution |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: briefing
- **Visual style**: custom
- **Visual Style References**: brutalist, swiss-minimal
- **Visual Style Behavior**: Raw Concrete Architectural Field Guide (*Béton Brut* Swiss Monograph) — flat architectural Swiss-grid rigor on raw pale concrete paper paired with structural charcoal-black anchor plates (P01 Cover, P05 Section Divider, P15 Checklist spine, and dark focal blocks on P04/P13) and spare architectural vermilion-red punctuation. Hard-edged rectilinear framing, structural hairlines and heavy rules, full-bleed or cleanly framed photographic plates with crisp archival captions, generous gaps between panels (≥18px), readable body type (`p50 >= 13.5 pt`), and strict WCAG AA `>= 4.5:1` contrast on every caption, plate tag, metadata footer, and label.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #ECEAE4 | Raw pale concrete paper canvas |
| Secondary background | #F5F3EE | Light concrete sheet / plate surface and light ink on dark charcoal grounds |
| Primary | #18191B | Structural charcoal-black — anchor grounds (P01, P05, P15), dark focal panels, heavy rules, headlines |
| Accent | #C43423 | Architectural vermilion-red — rules, badges with white/cream text, chart highlights on light surfaces |
| Secondary accent | #F06A57 | High-contrast vermilion-coral for legible red labels and numerals directly on #18191B dark structural plates |
| Body text | #2F343A | Deep slate-grey primary body copy on pale concrete (10.4:1 contrast) |
| Secondary text | #464B52 | High-contrast archival captions, plate tags, axis labels, and metadata footers on light surfaces (7.3:1 contrast) |
| Divider | #BEB9AE | Formwork structural hairlines and grid dividers |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 03 | chart | `chart/column_chart` | Dated Brutalist works by decade (`n = 37`) |
| Slide 06 | chart | `chart/horizontal_bar_chart` | Named Brutalist works across 8 global regions (`n = 81`) |
| Slide 10 | table | `table/record_table` | 8×5 Field Dossier of seven canonical landmarks (1950–2008) |
| Slide 11 | chart | `chart/donut_chart` | 2005 UK TV vote *Demolition* (`n = 12`: 8 Brutalist vs 4 Other) |
| Slide 12 | table | `table/comparison_matrix` | 6×3 Architectural Dialectic comparing Critics vs Defenders across 5 dimensions |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| photo_barbican_cover.jpg | Barbican Estate cantilevered concrete walkway and tower, London (Julian Herzog / CC BY 4.0) | adaptive | user | Existing |
| photo_boston_city_hall.jpg | Boston City Hall projected concrete bays and civic plaza (Daderot / CC0) | adaptive | user | Existing |
| photo_national_theatre.jpg | Royal National Theatre horizontal concrete terraces and flytowers, London (AnnElliot / CC BY-SA 4.0) | adaptive | user | Existing |
| photo_geisel_library.jpg | Geisel Library inverted concrete ziggurat, UC San Diego (Stephen Bay / CC BY 4.0) | adaptive | user | Existing |
| photo_genex_tower.jpg | Western City Gate (Genex Tower) twin Brutalist towers and cylindrical shaft, Belgrade (Fred Romero / CC BY 2.0) | adaptive | user | Existing |
| photo_preston_bus_station.jpg | Preston Bus Station curved concrete cantilevered aprons, Lancashire (Raymond Knapman / CC BY-SA 2.0) | adaptive | user | Existing |
| photo_ningbo_museum.jpg | Ningbo History Museum bamboo-formwork concrete and recycled tile facade by Wang Shu (xiquinhosilva / CC BY 4.0) | adaptive | user | Existing |

## IX. Content Outline

### Part 1: Origins, Etymology & Formal Anatomy

#### Slide 01 - Brutalism: An Architectural Field Guide

- **Audience move**: Reframe Brutalism immediately from popular caricature ("brutal/cruel") into an architectural monograph grounded in raw concrete craft and civic history.
- **Relationships**: Monograph title, thesis quote, Barbican Estate photographic plate, and 3-part structural index (`membership`, `order`).
- **Rhythm**: anchor
- **Cover impact**: Structural charcoal-black (`#18191B`) cover paired with the monochrome Barbican Estate cantilevered colonnade (`photo_barbican_cover.jpg`), vermilion archival index rule, and thesis *"An ethic of raw structure, not an aesthetic of cruelty."*
- **Title**: BRUTALISM: AN ARCHITECTURAL FIELD GUIDE
- **Core message**: Brutalism is a 75-year ethic of raw structure and civic honesty, organized here across origins, global landmarks, and contemporary heritage.
- **Images (binding)**: `photo_barbican_cover.jpg`
- **Hyperlinks**: `01 Origins, Etymology & Formal Anatomy` -> `#slide-2`; `02 Global Landmarks & Civic Case Studies` -> `#slide-5`; `03 Reception, Heritage & Field Checklist` -> `#slide-11`
- **Content**:
  - Tagline: `FIELD MONOGRAPH // 1950–2026`
  - Thesis quote: *"An ethic of raw structure, not an aesthetic of cruelty."*
  - Photograph: Barbican Estate, London — Julian Herzog / CC BY 4.0
  - 3-part index: `01 Origins, Etymology & Formal Anatomy` · `02 Global Landmarks & Civic Case Studies` · `03 Reception, Heritage & Field Checklist`

#### Slide 02 - From Nybrutalism to Béton Brut

- **Audience move**: Trace the precise linguistic and intellectual lineage from 1950 Sweden to 1966 global discourse and dispel the "brutal = cruel" misconception.
- **Relationships**: Four sequential milestones (`1950` → `1953–54` → `1955` → `1966`) contrasted against a bottom Field Correction and pre-1950 precursors (`order`, `contrast`).
- **Rhythm**: dense
- **Title**: From Nybrutalism to Béton Brut
- **Core message**: The movement's name descends from French *béton brut* ("raw concrete") and Swedish *nybrutalism*, not from harshness or cruelty.
- **Content**:
  - Milestone 1 — `1950 · Uppsala, Sweden`: Architect Hans Asplund coins *nybrutalism* describing Bengt Edman & Lennart Holm's Villa Göth.
  - Milestone 2 — `1953–54 · United Kingdom`: Alison & Peter Smithson publish the first printed English use (Nov 1953) and complete Hunstanton School (1954).
  - Milestone 3 — `1955 · Architectural Review`: Critic Reyner Banham publishes *The New Brutalism*, linking Dubuffet's *art brut* with Le Corbusier's *béton brut*.
  - Milestone 4 — `1966 · Global Discourse`: Banham's monograph *The New Brutalism: Ethic or Aesthetic?* codifies Brutalism internationally.
  - Field Correction: Brutalism stems from *béton brut* (board-formed raw concrete), not cruelty; foreshadowed by Le Corbusier, Louis Kahn, Mies van der Rohe (1946 IIT), and Alvar Aalto.

#### Slide 03 - Peak Concrete: The 1960s Civic & Campus Boom

- **Audience move**: See quantitatively that Brutalism peaked explosively in the 1960s during postwar civic and university expansion before receding and reviving in the 2000s–10s.
- **Relationships**: Decade frequency distribution (`n = 37` dated works) paired with the 49% peak callout and three era summaries (`order`, `link`).
- **Rhythm**: dense
- **Title**: Peak Concrete: The 1960s Civic & Campus Boom
- **Core message**: Nearly half (49%, 18 of 37) of Wikipedia's dated canonical works were built in the 1960s — a 3.6× surge over the 1950s.
- **Native-ready**: `p03-decade-works-chart=yes`
- **Content**:
  - Native Column Chart (`n = 37` dated built works profiled in Wikipedia source): `1950s: 5`, `1960s: 18`, `1970s: 9`, `1980s–90s: 2`, `2000s–10s: 3`.
  - Peak KPI callout: `49%` (18 of 37 works built in the 1960s; 3.6× expansion over the 1950s).
  - Era 1 — `1950s Genesis (5 works)`: Postwar British schools, Swedish brick prototypes, and early Corbusian raw concrete.
  - Era 2 — `1960s Peak Expansion (18 works)`: Welfare-state civic centres, rapid higher-education campuses, and mass public housing.
  - Era 3 — `1970s→2010s Shift & Revival (14 works)`: 1970s late monuments (9), 1980s–90s postmodern retreat (2), and 2000s–10s Neobrutalist revival (3).

#### Slide 04 - Reading Raw Concrete: Banham's Triad & Anatomy

- **Audience move**: Internalize Reyner Banham's 1955 three-point ethical definition and connect each principle to four physical cues observable on real buildings.
- **Relationships**: Dark charcoal left manifesto panel (Banham's Triad + Smithson quote) linked to a 2×2 physical anatomy grid on pale concrete (`parent`, `membership`).
- **Rhythm**: dense
- **Title**: Reading Raw Concrete: Banham's Triad & Anatomy
- **Core message**: Banham defined New Brutalism by formal legibility, structural honesty, and "as-found" materials — expressed across concrete, exposed services, modular massing, and raw brick.
- **Content**:
  - Left dark structural panel — Reyner Banham's 1955 Triad: `01 Formal legibility of plan` (clear spatial image), `02 Clear exhibition of structure` (load-bearing frame unadorned), `03 Materials valued "as found"` (unplastered, unmasked surfaces).
  - Peter Smithson quote: *"...the woodness of the wood; the sandiness of sand."*
  - Right 2×2 Anatomy: `A · In-Situ Béton Brut` (poured-in-place concrete retaining timber formwork grain and tie-rod holes); `B · Exposed Services` (visible ducts, water towers, pipes, and vertical circulation cores); `C · Modular Volumes` (repeating structural bays, cantilevers, and deeply recessed glazing); `D · Beyond Concrete / Brickalism` (honest brick, exposed steel, and timber — e.g., Villa Göth and Hunstanton School).

### Part 2: Global Landmarks & Civic Case Studies

#### Slide 05 - Section 02: Civic Monuments & Global Campuses

- **Audience move**: Reset visual pacing before transitioning from origins and theory to geographic reach and real architectural case studies.
- **Relationships**: Ordered preview index of Plates 06 through 10 (`order`).
- **Rhythm**: anchor
- **Title**: Civic Monuments & Global Campuses
- **Core message**: From British welfare-state theatres to American civic halls, Yugoslav towers, and contemporary Chinese museums, Brutalism became a global civic vernacular.
- **Hyperlinks**: `06 Regional Footprint (n = 81)` -> `#slide-6`; `07 Civic Theatre Diptych` -> `#slide-7`; `08 The Concrete University` -> `#slide-8`; `09 Socialist Equality & Global Reach` -> `#slide-9`; `10 Canonical Field Dossier` -> `#slide-10`
- **Content**:
  - Section identifier: `SECTION 02 // PLATES 06–10`
  - Plate index: `06 Regional Footprint (n = 81)` · `07 Civic Theatre Diptych` · `08 The Concrete University` · `09 Socialist Equality & Global Reach` · `10 Canonical Field Dossier`

#### Slide 06 - From Post-War Britain to Five Continents

- **Audience move**: Grasp both the Anglo-American concentration (58% in UK & US) and Brutalism's remarkable diffusion across Canada, the Balkans, Asia, Latin America, and Australia.
- **Relationships**: Ranked 8-region bar chart (`n = 81`) paired with the `58%` KPI callout and 3 geopolitical patronage drivers (`order`, `link`).
- **Rhythm**: dense
- **Title**: From Post-War Britain to Five Continents
- **Core message**: Britain and the United States account for 58% (47 of 81) of profiled landmarks, yet Brutalism adapted across socialist states, Commonwealth democracies, and postcolonial capitals.
- **Native-ready**: `p06-regional-footprint-chart=yes`
- **Content**:
  - Native Horizontal Bar Chart (`n = 81` named built works across 8 global regions): `United Kingdom: 28`, `United States: 19`, `Canada: 8`, `Balkans & E. Bloc: 7`, `Asia: 6`, `Latin America: 5`, `Australia: 4`, `Other Global: 4`.
  - KPI callout: `58%` (47 of 81 profiled works in the UK and US).
  - Driver 1 — `UK Welfare & Culture (28)`: Postwar council estates, national theatres, civic libraries, and new universities.
  - Driver 2 — `North America Civic (27)`: US and Canadian city halls, federal ministries, transit systems, and state campuses.
  - Driver 3 — `Egalitarian Symbolism (26)`: Socialist housing, non-aligned capitals, and modernizing postcolonial civic architecture.

#### Slide 07 - Civic Theatre in Cast Concrete: Two Icons

- **Audience move**: Compare side by side how American and British architects translated raw concrete into monumental democratic performance spaces.
- **Relationships**: Twin photographic diptych comparing Boston City Hall (1962) and Royal National Theatre (1976) (`contrast`).
- **Rhythm**: breathing
- **Title**: Civic Theatre in Cast Concrete: Two Icons
- **Core message**: Both icons externalize public hierarchy in sculpted concrete — Boston through overhanging civic bays, London through horizontal riverfront terraces.
- **Images (binding)**: `photo_boston_city_hall.jpg`, `photo_national_theatre.jpg`
- **Content**:
  - Left plate — `Boston City Hall (1962)`: Kallmann, McKinnell & Knowles. Projected cantilevered bays visibly broadcast the council chambers and mayor's office above an open brick-and-concrete civic plaza. Attribution: Daderot / CC0.
  - Right plate — `Royal National Theatre, London`: Denys Lasdun. Stacked horizontal concrete terraces ("strata") and towering sculptural flytowers frame South Bank public foyers along the Thames. Attribution: AnnElliot / CC BY-SA 4.0.

#### Slide 08 - The Concrete University: Campus Patronage

- **Audience move**: Understand why mid-century universities became Brutalism's most prolific patrons on both sides of the Atlantic.
- **Relationships**: Left hero plate of Geisel Library paired with two parallel regional dossiers (UK Campuses vs North America Campuses) (`membership`, `contrast`).
- **Rhythm**: dense
- **Title**: The Concrete University: Campus Patronage
- **Core message**: Rapid postwar enrollment and tight public budgets made raw reinforced concrete the signature material of modern campus expansion.
- **Images (binding)**: `photo_geisel_library.jpg`
- **Content**:
  - Left plate — `Geisel Library, UC San Diego (1969–70)`: William Pereira pivoted from steel to reinforced concrete for structural economy, creating an iconic six-storey inverted ziggurat on concrete piers. Attribution: Stephen Bay / CC BY 4.0.
  - Right upper — `United Kingdom Campuses`: Oxbridge college pioneers; James Stirling's Red Trilogy (Leicester, Cambridge, Oxford); University of Sussex Falmer House (Grade I listed); University of East Anglia concrete ziggurats; Durham's Kingsgate Bridge (Grade I listed).
  - Right lower — `North America Campuses`: Paul Rudolph's Yale Art & Architecture Building and UMass Dartmouth; Walter Netsch's UIC, Regenstein Library, and Northwestern; Toronto's Robarts Library and Georgetown's Lauinger Library.

#### Slide 09 - Socialist Equality & Global Brutalism

- **Audience move**: Look beyond Britain and the US to see how socialist planners, Latin American modernists, Southeast Asian capitals, and Commonwealth nations forged distinct Brutalist idioms.
- **Relationships**: Four global regional profiles paired with the full-height portrait plate of Belgrade's Genex Tower (`membership`).
- **Rhythm**: dense
- **Title**: Socialist Equality & Global Brutalism
- **Core message**: Across non-aligned Yugoslavia, Latin America, Southeast Asia, and the Commonwealth, raw concrete symbolized egalitarian modernization and sovereign identity.
- **Images (binding)**: `photo_genex_tower.jpg`
- **Content**:
  - Left 4 regional profiles:
    - `Yugoslavia & Eastern Bloc`: Czechoslovak *panelaky* housing; Skopje's Goce Delčev dormitory (1971); Belgrade's monumental civic towers.
    - `Latin America`: Clorindo Testa's Banco de Londres and National Library in Buenos Aires; Caracas's Teresa Carreño Cultural Complex.
    - `Vietnam & SE Asia`: Hanoi Friendship Cultural Palace (1985); Saigon's Independence Palace (1966) combining tropical brise-soleil with concrete structure.
    - `Canada, Australia, Turkey & South Africa`: Arthur Erickson's Simon Fraser University & UBC Museum of Anthropology; High Court of Australia; METU Ankara.
  - Right vertical plate — `Western City Gate / Genex Tower, Belgrade (1977)`: Mihajlo Mitrović. 36 storeys, 117 m tall; twin concrete residential and commercial towers linked by a skybridge and revolving restaurant. Attribution: Fred Romero / CC BY 2.0.

#### Slide 10 - Field Dossier: Seven Canonical Landmarks

- **Audience move**: Synthesize the entire historical arc (1950–2008) in one scannable comparative archive connecting architect, city, material honesty, and heritage status.
- **Relationships**: Chronological 8×5 tabular archive of seven canonical works plus bottom 58-year synthesis bar (`order`, `membership`).
- **Rhythm**: dense
- **Title**: Field Dossier: Seven Canonical Landmarks
- **Core message**: From brick Villa Göth (1950) to bamboo-formed Ningbo Museum (2008), seven landmarks trace 58 years of evolving Brutalist materiality.
- **Native-ready**: `p10-canonical-landmarks-table=yes`
- **Content**:
  - Native 8×5 Table (Header + 7 landmarks): Columns `Landmark | Year | Location | Architect | Architectural Signature & Status`:
    1. `Villa Göth` | `1950` | `Uppsala, Sweden` | `B. Edman & L. Holm` | `Raw brick & concrete lintels; coined "nybrutalism"; listed 1995`
    2. `Hunstanton School` | `1954` | `Norfolk, UK` | `A. & P. Smithson` | `Exposed steel frame, brick infill, visible pipes; Grade II* listed`
    3. `Falmer House` | `1960–62` | `Sussex, UK` | `Basil Spence` | `Vaulted concrete arches paired with warm brick; Grade I listed`
    4. `Kingsgate Bridge` | `1963` | `Durham, UK` | `Ove Arup` | `Cast-in-two-halves swung concrete footbridge; Grade I listed`
    5. `Geisel Library` | `1969–70` | `San Diego, USA` | `William Pereira` | `Cost-driven steel-to-concrete pivot; 6-storey inverted ziggurat`
    6. `Western City Gate` | `1977` | `Belgrade, Serbia` | `Mihajlo Mitrović` | `36-storey, 117 m twin towers, skybridge & revolving restaurant`
    7. `Ningbo Museum` | `2008` | `Ningbo, China` | `Wang Shu` | `Bamboo-formwork concrete & recycled tiles; 2012 Pritzker Prize`
  - Bottom synthesis bar: `58-Year Archive (1950–2008)` — spanning 5 countries, from early Swedish brick honesty through postwar UK/US/Yugoslav civic concrete to contemporary Chinese ecological Neobrutalism.

### Part 3: Reception, Heritage & Field Checklist

#### Slide 11 - Why the Public Turned Against Raw Concrete

- **Audience move**: Understand the concrete physical, social, and media forces behind Brutalism's late-20th-century reputation crisis.
- **Relationships**: Left 2005 *Demolition* vote donut chart (`8/12 = 66.7%`) linked to three explanatory factors on the right (`link`).
- **Rhythm**: dense
- **Title**: Why the Public Turned Against Raw Concrete
- **Core message**: Damp maritime weathering, neglected public maintenance, and media stigma made Brutalism account for two-thirds of Britain's most-reviled buildings by 2005.
- **Native-ready**: `p11-demolition-vote-chart=yes`
- **Content**:
  - Native Donut Chart (2005 UK Channel 4 TV vote *Demolition*, `n = 12` shortlisted buildings): `Brutalist buildings: 8` (`66.7%`) vs `All other styles: 4` (`33.3%`).
  - Right causal factors:
    - `Maritime Climate Weathering`: Unsealed concrete in damp northern climates developed water streaks, moss, lichen, and spalling from rebar rust.
    - `Social Stigma & Neglect`: *The Economist* (2014) noted Brutalist estates became unfairly equated with underfunded urban decay and totalitarian clichés.
    - `Critical Indictment`: Columnist Simon Jenkins (2024) attacked postwar concrete blocks as alienating urban intrusions — capturing enduring popular hostility.

#### Slide 12 - The Concrete Divide: Critics vs. Defenders

- **Audience move**: Weigh both sides of the Brutalist debate systematically across five architectural criteria rather than reducing it to taste.
- **Relationships**: 6×3 dialectic table contrasting Critics' Indictment against Defenders' Ethic across Aesthetic, Weathering, Politics, Urban Fit, and Heritage (`contrast`).
- **Rhythm**: dense
- **Title**: The Concrete Divide: Critics vs. Defenders
- **Core message**: Every charge leveled against Brutalism — bleakness, decay, austerity, scale — corresponds directly to its defenders' case for honesty, patina, egalitarianism, and repair.
- **Native-ready**: `p12-critics-defenders-table=yes`
- **Content**:
  - Native 6×3 Table (Header + 5 criteria): Columns `Dimension | Critics' Indictment | Defenders' Ethic`:
    1. `Aesthetic` | `Cold, harsh, fortress-like, and visually oppressive` | `Sculptural integrity, bold shadow play, and honest materiality`
    2. `Weathering` | `Water streaks, moss, spalling concrete, and premature grime` | `Maintenance failure, not design flaw; patina ages with dignity when cared for`
    3. `Politics` | `Associated with authoritarian blocs and bureaucratic alienation` | `Postwar democratic welfare ethic — libraries, theatres, universities for all`
    4. `Urban Fit` | `Breaks traditional street grids with oversized plinths and walkways` | `Generous public plazas, grade-separated decks, and civic legibility`
    5. `Heritage` | `Obsolete eyesores better cleared for glass-and-steel redevelopment` | `Irreplaceable postwar craft and lower embodied carbon through adaptive reuse`
  - Bottom synthesis bar: Today's preservation consensus shifts the verdict from demolition to adaptive reuse, fabric repair, and embodied-carbon stewardship.

#### Slide 13 - Saved or Razed: The Battle for Heritage

- **Audience move**: Witness the razor-thin margin between statutory protection and irreversible loss across landmark preservation campaigns from 1993 to 2026.
- **Relationships**: Pale concrete left (Preston Bus Station plate + Preservation Victories timeline) contrasted against inverted dark charcoal right (Demolished Registry + 2023 UEA RAAC risk callout) (`contrast`, `order`).
- **Rhythm**: dense
- **Title**: Saved or Razed: The Battle for Heritage
- **Core message**: Landmark listing campaigns have saved icons like Preston Bus Station and Southbank Centre, yet dozens of key postwar works were lost — and RAAC concrete decay poses new risks.
- **Images (binding)**: `photo_preston_bus_station.jpg`
- **Content**:
  - Left — `Preston Bus Station (1969)` plate (Raymond Knapman / CC BY-SA 2.0) + `Preservation Victories`: `1995` Villa Göth listed (Sweden); `2013` Preston Bus Station Grade II listed after demolition threat; `2021` Dunelm House (Durham) granted protection; `2026` Southbank Centre awarded Grade II listing after a 35-year Twentieth Century Society (C20) campaign.
  - Right inverted dark charcoal ledger — `Demolished Registry`: `1993` Queen Elizabeth Square (Glasgow); `2004` Tricorn Centre (Portsmouth); `2014` Third Church of Christ, Scientist (Washington, D.C.); `2016` Birmingham Central Library; `2017` Robin Hood Gardens (London); `2019` Welbeck Street Car Park (London) & Reston API Building (Virginia).
  - Structural Alert callout: `2023 · UEA RAAC Risk` — Reinforced Autoclaved Aerated Concrete (RAAC) deterioration forced emergency closures at the University of East Anglia, highlighting modern conservation engineering challenges.

#### Slide 14 - Neobrutalism: The Post-2015 Revival

- **Audience move**: Discover how publishing, Pritzker laureates, and adaptive ecological design transformed Brutalism from a reviled relic into a vibrant 21st-century vocabulary.
- **Relationships**: Left three revival pillars (`01 Publishing Surge`, `02 Pritzker & Private Patronage`, `03 Softer & Ecological Honesty`) anchored by the full-color Ningbo Museum plate on the right (`membership`, `link`).
- **Rhythm**: dense
- **Title**: Neobrutalism: The Post-2015 Revival
- **Core message**: After 2015, monographs, Pritzker-winning architecture, and ecological concrete craft reframed Brutalism as tactile, adaptive, and culturally celebrated.
- **Images (binding)**: `photo_ningbo_museum.jpg`
- **Content**:
  - Left 3 pillars:
    - `01 · Post-2015 Publishing Surge`: *Brutal London* (2015), *This Brutal World* (2016), *SOS Brutalism* (2017), and *Atlas of Brutalist Architecture* (2018) galvanized global appreciation.
    - `02 · Pritzker & Private Patronage`: Wang Shu's Ningbo History Museum (2008; 2012 Pritzker Prize) and Grafton Architects' Lima UTEC campus (2015; 2020 Pritzker Prize) brought raw concrete into 21st-century cultural acclaim.
    - `03 · Softer & Ecological Honesty`: Adaptive reuse of Sheffield's Park Hill estate, University of Essex Silberrad Student Centre, and Andrés Jaque's Colegio Reggio in Madrid pair raw structure with warmth and ecology.
  - Right full-color plate — `Ningbo History Museum (2008)`: Wang Shu's bamboo-formwork concrete and salvaged local brick (*wapan*) create a monumental "urban icon" rooted in craft memory. Attribution: xiquinhosilva / CC BY 4.0.

#### Slide 15 - How to Spot Brutalism: Field Checklist

- **Audience move**: Leave with a sharp, memorable five-point diagnostic checklist to identify and read Brutalist architecture accurately on any street or campus.
- **Relationships**: Left charcoal monolith spine (closing manifesto quote) paired with 5 numbered recognition criteria on pale concrete (`order`, `membership`).
- **Rhythm**: anchor
- **Title**: How to Spot Brutalism
- **Core message**: Five observable architectural cues — materiality, exposed structure, modular volumes, monolithic silhouette, and civic ethos — let any observer read Brutalism in the field.
- **Content**:
  - Left dark charcoal spine: Closing quote — *"Read raw concrete as an ethic of honesty, utility, and legible structure — not an aesthetic of severity."* + Monograph edition footer (`FIELD GUIDE // 1950–2026 · WIKIPEDIA & WIKIMEDIA COMMONS ARCHIVE`).
  - Right 5 numbered field cues:
    - `01 · As-Found Materiality`: Unpainted board-formed concrete (*béton brut*), bush-hammered ribs, or unadorned structural brick showing craft traces.
    - `02 · Exhibited Structure & Services`: Visible piers, beams, cantilevers, stair towers, roof ducts, and water tanks doing honest architectural work.
    - `03 · Legible Modular Volumes`: Repeated structural bays, stepped terraces, deep shadow reveals, and clearly articulated interior functions.
    - `04 · Monolithic Mass & Silhouette`: Heavy geometric presence, dramatic cantilevers, and sculptural profiles carved by light and shadow.
    - `05 · Civic or Institutional Ethos`: Built for collective public life — theatres, libraries, campuses, transit hubs, town halls, and social housing.

## Forbidden

- No AI-generated images (user)
