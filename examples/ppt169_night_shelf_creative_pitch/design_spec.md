<!-- ppt-master-schema: design-spec/v1 -->
# The Night Shelf — Fog & Fern Books Creative Pitch - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | The Night Shelf — Fog & Fern Books Creative Pitch |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 14 |
| Primary Language | en-US |
| Target Audience | Owner and core team of Fog & Fern Books (fictional independent bookstore in a mid-size English-speaking city) evaluating a late-autumn flagship campaign that honors print culture while driving measurable evening footfall on an indie budget |
| Communication Intent | Ground one unforgettable creative campaign idea ("The Night Shelf") in verified reading and bedtime-screen evidence, make the bookstore team feel the idea emotionally, prove its real-world range across OOH, social, bookmark, and storefront rituals, and secure approval to begin late-autumn production with transparent illustrative scope, budget, and measurement |
| Desired Audience Outcome | The owner and team adopt "The Night Shelf" as Fog & Fern's late-autumn campaign, recognize bedtime screen displacement as a concrete attention opportunity rather than a fading love of books, trust that every touchpoint fits an independent store's craft and budget, and sign off on the illustrative 6-week rollout and observable success signals |
| Core Message / Ask / Action | People have not stopped loving books—screens simply took the night; "The Night Shelf" gives the last hour before sleep back to print, turning Fog & Fern Books into a nightly neighborhood ritual — approve concept and production quotes for an October launch |
| Delivery Context | Primary: 15-minute presenter-led agency-to-client creative pitch around the bookstore table with spoken creative-director narration and cinematic slide reveals. Secondary: standalone leave-behind deck for post-meeting review of evidence, rollout schedule, illustrative budget, and source citations |
| Artifact Afterlife | Client decision leave-behind, creative-direction alignment reference for print, window, and social fabrication, and transparent provenance record separating verified public research from fictional client figures |
| Reading Mode | balanced |
| Content Strategy | Balanced — build a tight creative-pitch arc from the researched evidence in `night_shelf_research.md` and `night_shelf_research.facts.json` while faithfully preserving all figures, national-instrument boundaries, methodological caveats, and explicit fictional/illustrative disclosures |
| Design Style | Nocturnal Lamplight Editorial (Custom: `showcase` + `narrative` mode; `photo-editorial` + `editorial` visual style; `warm-scene` + `editorial` AI image rendering; guided by installed `creative-pitch` Style) |
| AI Image Acquisition Path | api |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction (full English creative-director pitch notes) |
| Custom Animations | enabled — explicit user instruction and continuity-aware pitch solution (3 focal-subject Morph arcs plus restrained pitch reveals) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-13 |

- **Template Application**: Adopt the installed `creative-pitch` Style (`templates/design_spec.style.creative-pitch.md`) as the governing communication method and register discipline across all 14 slides: follow its audience truth → tension/task → one-line idea → hero execution → range/context → plain factual production/measurement arc, keep creative pages sparse and visually unobstructed, enforce a sharp tonal shift from midnight nocturnal creative spreads to plain warm-parchment daylight tables for rollout and budget, maintain strict disclosure between verified public research and fictional/mocked-up client material, and compose every slide freely on a flat 16:9 canvas with no Master/Layout structure.

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | Top/Bottom 48 px, Left/Right 64 px (full-bleed photography permitted to canvas edges on hero and environmental spreads) |
| Content Area | `x=64..1216` (1152 px wide) × `y=48..672` (624 px tall) |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: showcase, narrative
- **Mode Behavior**: Combine `narrative` tension-and-turn persuasion in Act 1 (grounded audience truth building cleanly to a sharp strategic task) with `showcase` visual-led impact in Act 2 (one restrained manifesto reveal followed by spacious, full-frame campaign executions), then shift cleanly into plain, transparent client-decision clarity in Act 3 before a warm nocturnal closing ask.
- **Visual style**: custom
- **Visual Style References**: photo-editorial, editorial
- **Visual Style Behavior**: Pair `photo-editorial` full-bleed nocturnal campaign spreads (generous quiet margins, subtle gradient scrims only where overlay text requires contrast, zero agency frames competing with artwork) with `editorial` typographic discipline on evidence and production pages (literary serif headlines against clean sans body and monospace metadata, hairline structural rules, asymmetric column splits, and plainly styled factual tables on warm reading-lamp parchment).
- **Theme**: Nocturnal Lamplight Editorial — embodying "The Night Shelf" art direction directly inside the pitch deck through an intentional alternation between midnight library navy (`#141A26`) for nocturnal emotion and campaign executions and warm reading-lamp parchment (`#F6F0E4`) for daylight research charts, sleep proof, and factual production ledgers. Cross-page motif: a luminous amber crescent moon mark (`moon` preset) paired with a fine lamplight rule that guides the reader from cover to bedtime tension, campaign manifesto, and evening touchpoint hours (5:30 PM commute → 9:30 PM bedside → Friday 7:00 PM storefront).
- **Tone**: Literary, observant, warm, honest, and grounded — persuasive through evidence and tactile craft rather than advertising hype.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | `#141A26` | Deep midnight library navy — primary canvas for cover, bedtime tension, manifesto, campaign executions, and closing ask |
| Secondary background | `#F6F0E4` | Warm reading-lamp parchment — daylight canvas for evidence charts, sleep proof, production tables, and provenance appendix |
| Primary | `#1D2536` | Elevated midnight navy-espresso surface on dark slides, and deep literary ink for primary structures on parchment slides |
| Accent | `#D99B38` | Glowing lamplight amber-gold — strictly for illumination accents, hairline rules, crescent emblem, key badges, and highlights on dark grounds (never used for body text on light parchment) |
| Secondary accent | `#4D6E5C` | Muted botanical sage — Fog & Fern Books store identity, reading-positive data series, ritual badges, and calm editorial anchors |
| Body text | `#EFE8DA` | Warm ivory parchment text on midnight dark backgrounds (high WCAG AAA legibility) |
| Secondary text | `#9BA5B8` | Moonlight slate for captions, metadata, and subdued labels on midnight dark backgrounds |
| Divider | `#2F3A4F` | Subtle midnight structural hairline rule on dark grounds |
| Ink text | `#1B212C` | Deep charcoal-navy primary ink on warm parchment (`#F6F0E4` / `#EAE1D0`) backgrounds |
| Parchment muted | `#5A5449` | Warm archival slate-taupe for captions, axis labels, and source lines on parchment backgrounds |
| Parchment surface | `#EAE1D0` | Subtle elevated parchment fill for table headers, callout bands, and source panels on light slides |
| Parchment divider | `#D8CEBC` | Hairline editorial rules and table gridlines on warm parchment backgrounds |
| Amber ink | `#8C5A0B` | Deep burnished ochre for warm accent labels and badges on light parchment backgrounds (ensures ≥5.4:1 contrast) |
| Scrim | `#0C1018` | Deep midnight gradient scrim behind overlay text on full-bleed campaign photography |

### AI Image Strategy

- **Image Rendering**: custom
- **Image Rendering References**: warm-scene, editorial
- **Image Rendering Behavior**: Merge `warm-scene` nocturnal tungsten lighting, deep midnight navy-espresso shadows, and tactile paper-and-wood warmth with `editorial` documentary framing, honest real-world architectural scale, crisp natural surfaces, and deliberate negative space for clean native typography. Every generated plate stays completely free of synthetic text or logos so all headlines, captions, and disclosures remain crisp native editable SVG text.
- **Visual**: Cinematic twilight-to-midnight editorial scenes anchored in deep library navy (`#141A26`), warm brass reading-lamp amber (`#D99B38`), aged cream paper (`#F6F0E4`), and muted botanical sage (`#4D6E5C`), shot with natural depth of field and honest street, bedside, and storefront proportions.
- **Mood**: Quiet, tactile, nocturnal, and human — like an acclaimed late-autumn photo essay in *Kinfolk* or *The New Yorker* capturing a neighborhood just after dusk.

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Literary editorial serif | Georgia | — | serif |
| Body | Clean modern humanist sans | Segoe UI | — | sans-serif |
| Display | Crisp lining sans numerals | Segoe UI | — | sans-serif |
| Annotation | Archival technical monospace | Consolas | — | monospace |

- **Title stack**: `Georgia, serif`
- **Body stack**: `Segoe UI, sans-serif`
- **Display stack**: `Segoe UI, sans-serif`
- **Annotation stack**: `Consolas, monospace`
- **Role rationale**: `Display` uses `Segoe UI` rather than `Georgia` because Georgia renders old-style hanging figures, whereas hero statistics and chart callouts require crisp lining numerals; `Annotation` uses `Consolas` for section kickers, evening timestamps, source attributions, and fictional-disclosure tags to separate editorial metadata from narrative voice.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 22 |
| Title | 38 |
| Subtitle | 28 |
| Lead | 26 |
| Annotation | 16 |
| Footnote | 14 |
| Chapter Title | 50 |
| Cover Title | 64 |
| Hero Number | 72 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: Lead every page with one unmistakable focal anchor — a full-bleed lamplight plate, one statement-scale statistic, a calibrated data chart, or a single manifesto line — then let concise editorial framing and archival monospace attribution support it without competing.
- **Composition tendency**: Alternate spacious photo-editorial nocturnal spreads (L-shaped text zones, asymmetric 65/35 splits, full-bleed reveals) with crisp column-ruled parchment spreads for evidence charts and plain factual production tables; never place two competing creative executions on one slide.
- **Cross-page continuity**: Three planned focal-subject Morph arcs link adjacent pages (`P01→P02` crescent emblem scaling into top-right signature, `P06→P07` bedside lamplight plate expanding from restrained manifesto preview into full-bleed hero artwork, and `P08→P09→P10` nocturnal ritual beacon gliding across the 5:30 PM street commute, 9:30 PM bedside table, and Friday 7:00 PM storefront).
- **Spacing posture**: Variable by page rhythm — ultra-sparse on `anchor` and `breathing` creative reveals, disciplined and scannable on `dense` evidence charts and production tables.
- **Spacing anchors**: Page margin 64 px, block gap 28 px, column gutter 32 px, corner radius 4 px, body leading 1.38× (30 px at 22 px body).

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| `tabler-outline/book-2` | Print book reading, evening chapter ritual, print share callouts |
| `tabler-outline/moon` | Night ritual markers, late-autumn evening indicators |
| `tabler-outline/lamp` | Reading-lamp cues, illuminated storefront and bedside lighting |
| `tabler-outline/device-mobile-off` | Bedtime screen pause, phone face-down social ritual |
| `tabler-outline/bookmark` | Letterpress bookmark giveaway, reading-log return signal |
| `tabler-outline/building-store` | Fog & Fern storefront window, in-store programming |
| `tabler-outline/map-pin` | Local neighborhood radius, OOH bus-shelter sites |
| `tabler-outline/calendar` | 6-week late-autumn rollout schedule and milestone dates |
| `tabler-outline/clock` | Evening ritual hours (5:30 PM, 9:30 PM, 7:00 PM) and time-use contrast |
| `tabler-outline/users` | Communal reading, Friday Night Shelf browsing, book-club gap |
| `tabler-outline/info-circle` | Provenance notes, methodological cautions, fictional client disclosures |
| `tabler-outline/sparkles` | Editorial lighting highlights and tactile craft markers |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P03 | chart | grouped_bar_chart | Compare U.S. daily hours spent reading for personal interest versus watching television across age groups (BLS ATUS 2025) |
| P04 | chart | horizontal_bar_chart | Rank U.S. adult 12-month book engagement across all books, print, e-book, audiobook, and book-club participation (Pew Research Center Oct 2025) |
| P11 | table | record_table | Map the illustrative 6-week integrated touchpoint rollout across role, format/placement, timing, and owner |
| P12 | table | metric_table | Present the illustrative USD 16,000 production budget breakdown by workstream, scope, cost, and share |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `hero_night_shelf.jpg` | 1920×1080 | 16:9 | Cover hero field (P01), restrained manifesto preview (P06), and full-bleed Hero Execution reveal (P07) | Hero | Full-bleed right-weighted editorial backdrop on P01 with quiet left dark field, cropped right-side focal plate on P06, expanding into unobstructed full-bleed hero artwork on P07 | adaptive | ai | Generated | Nocturnal bedside reading vignette: warm brass reading lamp casting focused golden-amber tungsten pool onto an open cream-paged paperback book and botanical sage woven ribbon bookmark on a dark walnut nightstand beside a ceramic teacup, deep midnight indigo-navy shadows filling the left third cleanly for headline legibility, softly blurred rain-flecked autumn window in deep background; zero text, zero logos, zero faces | none | hero_page |
| `hero_night_shelf_dim.png` | 1280×720 | 16:9 | Hushed atmospheric dusk background for Closing Approval slide (P13) | Derivative | Full-bleed dimmed atmospheric twilight backdrop keeping closing native typography and approval sequence razor-sharp | adaptive | ai | Generated | Derived from hero_night_shelf.jpg; treatment=brightness:0.42,blur:3,fit:1280x720; quiet dimmed lamplight dusk texture for closing commitment slide | none | local |
| `transit_poster_night.jpg` | 1600×1200 | 4:3 | Environmental street-level OOH bus-shelter poster mockup (P08) | Execution | Left-dominant 65/35 photo-editorial environmental showcase at honest urban pedestrian scale beside concise dark rationale column | adaptive | ai | Generated | Honest dusk street photograph of an illuminated glass bus-shelter poster vitrine on a misty late-autumn city sidewalk at blue hour; inside the vitrine sits a minimalist text-free print poster showing a single warm brass reading lamp glowing over an open paperback book against midnight navy; softly motion-blurred pedestrians in autumn coats pass in light drizzle, amber light reflecting on wet pavement; honest urban scale, zero readable text or brand signage | none | local |
| `social_night_ritual.jpg` | 1600×1200 | 4:3 | Editorial bedside still life representing the 9:30 PM social prompt and letterpress bookmark ritual (P09) | Execution | Right-stage moody still life complementing left-column night-mode social and bookmark ritual specs | adaptive | ai | Generated | Atmospheric three-quarter overhead editorial still life of a dark walnut nightstand at late evening: a dark smartphone turned face-down beside a neat stack of tactile clothbound and paperback novels, an open book held by a blank textured botanical-sage woven bookmark card, warm amber pool from a brass bedside lamp, small stoneware mug on linen coaster; rich midnight shadows, zero text, zero screen glow, zero logos | none | local |
| `store_window_dusk.jpg` | 1920×1080 | 16:9 | Architectural dusk photograph of Fog & Fern Books illuminated storefront window display (P10) | Execution | Wide architectural dusk plate framed with an L-shaped midnight editorial rationale band | adaptive | ai | Generated | Architectural dusk photograph of a cozy independent neighborhood bookstore storefront viewed from across a quiet wet twilight street in late autumn; deep charcoal-sage timber framing around a wide glowing glass window revealing tiered warm cedar bookshelves, hanging brass pendant lamps casting amber pools, potted indoor ferns, and warm silhouetted browsers inside against cool deep-indigo evening sky; honest street scale, zero readable text on signs or books | none | hero_page |

## IX. Content Outline

### Part 1: Audience Truth & Tension

#### Slide 01 - Cover: The Night Shelf
- **Audience move**: Curious bookstore owner expecting a routine seasonal promo → immediately immersed in an unmistakable, tactile nocturnal literary world.
- **Relationships**: Cover identity lockup (campaign title + client pairing + subtitle) grounded against the nocturnal hero scene and explicit fictional-pitch disclosure.
- **Composition**: Full-bleed right-weighted `hero_night_shelf.jpg` with soft left-to-right midnight scrim; prominent luminous amber crescent emblem (`moon` preset, Morph origin) above left-aligned Georgia display title, concise tagline, and archival monospace pitch metadata + explicit fictional disclosure pill along the lower-left edge.
- **Title**: The Night Shelf
- **Core message**: A late-autumn creative campaign pitch to give the last hour before sleep back to print — crafted for Fog & Fern Books.
- **Cover impact**: Binding hook — "Give the night back to reading" paired with a glowing lamplight paperback emerging out of midnight darkness; composition adaptable.
- **Content**:
  - Kicker: `CREATIVE CAMPAIGN PITCH · LATE AUTUMN · FOG & FERN BOOKS`
  - Title: `The Night Shelf`
  - Subtitle: `Giving the last hour before sleep back to print`
  - Metadata & Disclosure: `Agency Creative Pitch · Fictional Client & Illustrative Campaign Proposal · Research Grounded in Verified Public Data`
- **Images**: `hero_night_shelf.jpg` (full-bleed nocturnal hero backdrop, right-weighted focal lamp & open book)
- **Motion suggestion**: Amber crescent brand emblem acts as Morph source (`P01 → P02`), scaling smoothly into the top-right editorial signature on Slide 02.
- **Data class**: scenario (Fog & Fern Books and "The Night Shelf" are fictional client/campaign entities; explicitly disclosed on slide)

#### Slide 02 - Audience Truth: The Night Is Already Spoken For
- **Audience move**: General worry that people are "too busy to read" → sharp realization that bedtime already exists as a universal daily media slot currently captured by glowing screens at a real sleep cost.
- **Relationships**: contrast between bedtime screen prevalence (U.S. adults) and measured sleep penalty per extra hour in bed (Norwegian student cohort), kept strictly separated by instrument.
- **Composition**: Dark midnight breathing spread with the Morph-landed amber crescent emblem top-right; left focal hero metric block (`50%` daily + `33%` most/several nights = `83%` combined bedtime screen use; `26%` prioritize phone over sleep), vertical hairline divider, right dose-response sleep penalty callout (`+59%` higher insomnia odds, `−24 min` less sleep per +1 hr in bed) anchored by a crisp nocturnal clock-arc native graphic.
- **Title**: The night is already spoken for
- **Core message**: Bedtime is already a daily habit—screens simply claimed it first, and people pay for every extra hour with lost sleep.
- **Content**:
  - Kicker: `01 · AUDIENCE TRUTH · BEDTIME BEHAVIOR`
  - Statement metric 1 (U.S. Adults, AASM June 2025, n = 2,007, ±2 pp): `50%` use a screen in bed every single night; another `33%` most or several nights a week (`83%` total); `26%` prioritize phone screen time over recommended sleep.
  - Statement metric 2 (Norwegian Students aged 18–28, SHOT2022 / *Frontiers in Psychiatry* Mar 2025, n = 45,202): Each `+1 hour` of screen time after going to bed is associated with `59%` higher odds of insomnia symptoms (`OR 1.59`) and `24 minutes` less sleep.
  - Methodological footer: Separate national studies (U.S. self-reported survey vs Norwegian university cohort); cited independently, never merged.
- **Motion suggestion**: Morph destination (`P01 → P02`) for the amber crescent emblem gliding into the upper-right corner; restrained sequential fade for the two evidence zones.
- **Fact IDs**: F010, F011

#### Slide 03 - Time-Diary Proof: A Time Problem, Not a Love-of-Books Problem
- **Audience move**: Assumes reading is losing because books feel obsolete → sees hard time-diary measurement proving TV consumes nearly 10× as much of the average day as reading, widest among young adults.
- **Relationships**: comparison across three age groups (15–24, All 15+, 65+) contrasting daily hours reading for personal interest versus watching television (time-diary values drive chart geometry).
- **Composition**: Crisp shift to warm reading-lamp parchment (`#F6F0E4`) signaling daylight factual evidence; left 68% holds the calibrated native grouped column chart (`chart/grouped_bar_chart`), right 32% editorial column carries the key takeaway ("9.7× more daily time goes to television than to reading") and the 15–24 youth gap (`0.16 hrs` = ~10 min/day).
- **Title**: A time problem, not a love-of-books problem
- **Core message**: Time-diary measurement shows U.S. adults spend nearly ten times longer watching television than reading for personal interest—and among ages 15–24, reading shrinks to ten minutes a day.
- **Content**:
  - Kicker: `02 · TIME-USE EVIDENCE · BLS ATUS 2025`
  - Chart data (`daily-leisure-gap`, U.S. Bureau of Labor Statistics American Time Use Survey, 2025 annual averages, hours/day):
    - Ages 15–24: Reading `0.16` hrs/day (`~10 min`) vs Television `1.77` hrs/day (`~106 min`)
    - All Ages 15+: Reading `0.27` hrs/day (`~16 min`) vs Television `2.61` hrs/day (`~157 min`)
    - Ages 65+: Reading `0.53` hrs/day (`~32 min`) vs Television `4.30` hrs/day (`~258 min`)
  - Editorial takeaway callout: Time-diary evidence (observed daily logs, not self-reported opinion) gives the campaign its sharpest edge: Fog & Fern does not have to persuade people to like books—only to reclaim one hour of the evening.
- **Visualization**: `daily-leisure-gap`: grouped vertical bar chart (`chart/grouped_bar_chart`) plotting Reading vs Television average hours/day across Ages 15–24, All 15+, and Ages 65+.
- **Native-ready**: `daily-leisure-gap=yes`
- **Fact IDs**: F005, F006

#### Slide 04 - The Opening: Print Still Leads, Yet Habits Are Slipping
- **Audience move**: Sees a time gap → discovers a double strategic opening: print remains more than twice as popular as e-books, while communal reading (7%) is nearly untouched and youth enjoyment is at a 20-year low.
- **Relationships**: ranked comparison of U.S. adult 12-month book engagement by format and communal book-club participation (chart), contrasted beside separate U.S. (NEA) and UK (NLT) trend caveats in a sidebar.
- **Composition**: Warm parchment editorial spread; left 62% features the calibrated native horizontal bar chart (`chart/horizontal_bar_chart`) ranking Pew Oct 2025 engagement shares (`75%` any book, `64%` print, `31%` e-book, `26%` audiobook, `7%` book club) plus a concise callout on depth (`25%` read 0 books, `38%` read 1–5); right 38% editorial panel separates the NEA U.S. trend (with honest audiobook caveat) and UK NLT youth enjoyment record.
- **Title**: Print still leads—but the daily habit is thinning
- **Core message**: Three in four U.S. adults still touch a book and print leads e-books two-to-one, yet communal reading sits at just 7% and next-generation daily reading has hit a twenty-year low.
- **Content**:
  - Kicker: `03 · FORMAT & PARTICIPATION · SEPARATE NATIONAL SURVEYS`
  - Chart data (`reading-format-reach`, Pew Research Center Oct 6–16, 2025, n = 8,046 U.S. adults, past 12 months):
    - Any book (all or part): `75%`
    - Print book: `64%`
    - E-book: `31%`
    - Audiobook: `26%`
    - Book club participant: `7%` (women `10%` vs men `5%`)
  - Depth note (Pew Oct 2025): `25%` read zero books in the past year; `38%` read between 1 and 5.
  - Trend sidebar — two distinct instruments:
    - U.S. NEA SPPA (2022): Only `38%` read novels/short stories; total reading-or-listening dipped from `55%` to `52%` over five years — honest nuance: audiobook listening softens the drop, showing attention shifted surfaces rather than abandoning stories.
    - UK National Literacy Trust (early 2025, n = 114,970 aged 8–18): Free-time enjoyment hit a 20-year low at `32.7%` (−36% since 2005); daily free-time reading fell to `18.7%` (under 1 in 5).
- **Visualization**: `reading-format-reach`: horizontal bar chart (`chart/horizontal_bar_chart`) plotting U.S. adult 12-month reading formats and book-club participation (Pew Oct 2025).
- **Native-ready**: `reading-format-reach=yes`
- **Fact IDs**: F001, F002, F003, F004, F007, F008, F009

#### Slide 05 - Strategic Proof & The Task: Better Nights, Living Trade
- **Audience move**: Recognizes the problem → sees randomised evidence that reading in bed genuinely helps sleep and that independent bookstores are a living 3,700+ store trade, making the creative task feel inevitable.
- **Relationships**: contrast between randomised bed-reading sleep outcome (42% vs 28%) and trade vitality (3,700+ ABA stores) converging into one sharp strategic task statement.
- **Composition**: Warm parchment left/center evidence zone paired with a dramatic deep midnight (`#141A26`) right-hand "The Task" monolith card bridged by a clean amber directional chevron preset — visually heralding the shift from daylight proof into the nocturnal creative world.
- **Title**: Reading in bed works—and independent stores are ready to lead it
- **Core message**: Randomised trial evidence shows reading in bed delivers a modest, real sleep benefit, and a 3,700+ store independent trade gives Fog & Fern momentum to claim the evening hour.
- **Content**:
  - Kicker: `04 · STRATEGIC THOUGHT & THE TASK`
  - Proof Block 1 — Randomised Trial (*The People's Trial*, *Trials* 2021, n = 991): `42%` (`156/369`) who read a book in bed felt their sleep improved versus `28%` (`112/405`) who did not — a `+14 percentage-point` difference (`95% CI: 8 to 22 pp`). Honest framing: a modest, self-reported improvement—credible precisely because we do not overclaim it as a medical cure.
  - Proof Block 2 — Living Independent Trade (American Booksellers Association): ABA supports `3,700+` independent member bookstores (a membership count, not a full national census)—positioning Fog & Fern inside a vital cultural movement rather than a rescue story.
  - Right Midnight Monolith — **The Task**: Move Fog & Fern Books from a daytime errand into a nightly neighborhood ritual—without preaching against technology, and on an independent store's budget.
- **Fact IDs**: F012, F013

### Part 2: The Idea & Campaign World

#### Slide 06 - The Idea: Give the Night Back to Reading
- **Audience move**: Anticipates a campaign concept → feels the idea land in one unforgettable, repeatable sentence with zero competing clutter.
- **Relationships**: Single central manifesto idea paired with its restrained nocturnal visual preview (`hero_night_shelf.jpg`), acting as the emotional fulcrum of the entire pitch.
- **Composition**: The most restrained slide in the deck (`creative-pitch` Style §III): vast deep midnight navy (`#141A26`) canvas; left/center carries the glowing amber crescent mark (`moon` preset, Morph origin), oversized Georgia manifesto statement with authored spoken line breaks ("Give the night / back to reading."), campaign title ("The Night Shelf"), and one-line strategic bridge; far-right vertical edge holds a quiet cropped preview of `hero_night_shelf.jpg` (`morph-hero-book` Morph origin).
- **Title**: Give the night back to reading.
- **Core message**: One repeatable campaign platform — "The Night Shelf" turns the last hour before sleep into Fog & Fern's signature late-autumn ritual.
- **Content**:
  - Kicker: `05 · THE IDEA · FOG & FERN BOOKS`
  - Statement line: `Give the night` / `back to reading.`
  - Campaign platform line: `The Night Shelf — a late-autumn neighborhood ritual turning a phone-lit bedside into a lamp-lit chapter.`
  - Footnote disclosure: `Fictional creative concept for Fog & Fern Books · Concept preview artwork AI-generated`
- **Images**: `hero_night_shelf.jpg` (restrained right-edge cropped preview plate serving as Morph origin for Slide 07)
- **Motion suggestion**: Focal-subject Morph origin (`P06 → P07`) — both the cropped bedside lamp plate (`morph-hero-book`) and the amber crescent emblem (`morph-idea-mark`) expand and reposition smoothly onto Slide 07.
- **Data class**: scenario (fictional campaign platform)

#### Slide 07 - Hero Execution: One Hour. One Lamp. One Chapter.
- **Audience move**: Understands the idea verbally → experiences the full emotional mood and craft of "The Night Shelf" at uncropped cinema scale.
- **Relationships**: Full-frame campaign hero artwork anchored by a quiet lower-left campaign lockup and subtle rights/concept caption.
- **Composition**: Full-bleed `hero_night_shelf.jpg` (`morph-hero-book` Morph expansion across 1280×720) with a soft bottom-left nocturnal gradient scrim; zero agency framing or box borders; lower-left holds the Morph-landed amber crescent emblem (`morph-idea-mark`), crisp Georgia campaign headline ("One hour. One lamp. One chapter."), store signature ("Fog & Fern Books · The Night Shelf"), and quiet bottom-right archival caption identifying AI-generated concept artwork.
- **Title**: One hour. One lamp. One chapter.
- **Core message**: The hero key visual lets warm lamplight and tactile paper carry the promise—inviting rather than lecturing.
- **Content**:
  - Kicker: `06 · HERO EXECUTION · KEY VISUAL`
  - Campaign lockup: `One hour. One lamp. One chapter.`
  - Signature: `THE NIGHT SHELF · FOG & FERN BOOKS`
  - Attribution caption: `Concept key visual (AI-generated, text-free base + native type) · Fictional campaign execution`
- **Images**: `hero_night_shelf.jpg` (full-bleed 1280×720 hero expansion)
- **Motion suggestion**: Focal-subject Morph destination (`P06 → P07`) expanding the cropped bedside preview into the full-bleed hero key visual while gliding the amber crescent mark into the lower-left campaign lockup.
- **Data class**: scenario (fictional concept artwork)

#### Slide 08 - Out-of-Home: Catching the Dusk Commute at 5:30 PM
- **Audience move**: Loves the bedside visual → sees how the idea meets real commuters outdoors at dusk in honest neighborhood scale.
- **Relationships**: Environmental street-shelter poster execution (left 65%) linked to its evening-ritual timing role and transparent mockup disclosure (right 35%).
- **Composition**: Midnight dark asymmetric 65/35 photo-editorial spread; `transit_poster_night.jpg` occupies the left showcase zone cleanly with zero heavy frame; right column anchors the nocturnal ritual beacon (`morph-ritual-crest`, 5:30 PM Commute — Morph origin for P08→P09→P10), concise execution copy, placement logic (12 bus shelters within 1.5 miles of the shop), and honest "Concept mockup — no media placement implied" note.
- **Title**: 5:30 PM · Meet them on the dusk walk home
- **Core message**: Twelve illuminated neighborhood transit posters plant the bedside invitation right as autumn darkness falls and screens begin competing for the evening.
- **Content**:
  - Kicker: `07 · ENVIRONMENT & CONTEXT · OUT-OF-HOME`
  - Ritual beacon: `5:30 PM · THE COMMUTE`
  - Execution note: Warm tungsten poster glow stands out against blue-hour rain and cold transit LEDs—using minimal visual poetry rather than dense retail copy.
  - Illustrative placement: `12 neighborhood bus-shelter vitrines within 1.5 miles of Fog & Fern Books · Weeks 1–4 (Illustrative)`
  - Disclosure line: `Environmental concept mockup (AI-generated scene) · No media buy or transit partnership implied`
- **Images**: `transit_poster_night.jpg` (left 65% environmental bus-shelter showcase)
- **Motion suggestion**: Focal-subject Morph origin (`P08 → P09 → P10`) for the nocturnal ritual beacon (`morph-ritual-crest`), tracking the campaign across three evening hours.
- **Data class**: scenario (illustrative OOH placement and concept mockup)

#### Slide 09 - Social & Bookmark Ritual: Phone Face-Down at 9:30 PM
- **Audience move**: Sees outdoor awareness → sees how the campaign reaches right onto the customer's nightstand through a dark-mode social cue and a physical letterpress bookmark.
- **Relationships**: parallel pairing of two nocturnal bedside touchpoints (9:30 PM Night-Mode Social Cards + Letterpress Bedside Bookmark) grounded alongside the bedside still-life photograph.
- **Composition**: Midnight editorial split; left 46% layers two structured hairline-separated touchpoint blocks with crisp `tabler-outline` icons (`device-mobile-off`, `bookmark`) plus an illustrative 15-minute bedside reading log card preview; right 54% frames `social_night_ritual.jpg` with the Morph-landed nocturnal ritual beacon (`morph-ritual-crest`, 9:30 PM Bedside) anchoring the upper-right corner.
- **Title**: 9:30 PM · One last scroll, then phone face-down
- **Core message**: Rather than fighting social feeds during the day, Fog & Fern posts one quiet dark-mode cue at 9:30 PM—and puts a tactile bookmark right on the nightstand.
- **Content**:
  - Kicker: `08 · RANGE & EXTENSION · SOCIAL & BEDSIDE OBJECT`
  - Ritual beacon: `9:30 PM · THE BEDSIDE`
  - Touchpoint A — Night-Mode Social Cards (Illustrative: 18 posts over 6 weeks): Deep midnight graphics posted exclusively at 9:30 PM with a single line ("Put me face-down. Open page one.")—designed to end the scroll rather than extend it.
  - Touchpoint B — The Bedside Bookmark (Illustrative: 3,000 letterpress sage cards): Tucked into every in-store and local delivery order; includes a 7-night 15-minute reading tally—return a completed bookmark for `$5` off your next Night Shelf paperback.
  - Disclosure: `Illustrative campaign mechanics & counts · Bedside still life AI-generated`
- **Images**: `social_night_ritual.jpg` (right-stage editorial bedside still life)
- **Motion suggestion**: Focal-subject Morph bridge (`P08 → P09 → P10`) moving the nocturnal ritual beacon (`morph-ritual-crest`) from the left commute panel to the upper-right bedside stage.
- **Data class**: scenario (illustrative social cadence, print run, and $5 voucher mechanic)

#### Slide 10 - In-Store Experience: The Dusk Window & Friday Night Shelf
- **Audience move**: Sees street and bedside reach → sees the campaign culminate inside Fog & Fern Books itself, turning the 7% book-club gap into an approachable Friday evening habit.
- **Relationships**: Storefront physical beacon (`store_window_dusk.jpg`) connected to in-store communal programming ("Friday Night Shelf") and grounded in Pew's 7% book-club opportunity (`F004`).
- **Composition**: Midnight photo-editorial architectural showcase; `store_window_dusk.jpg` commands the upper-right and right canvas at honest street scale while an L-shaped midnight editorial band along the left and bottom houses the Morph-landed nocturnal ritual beacon (`morph-ritual-crest`, Friday 7:00 PM Storefront), concise programming details, and the Pew `7%` communal-reading insight anchor.
- **Title**: Friday 7:00 PM · A lit window and a quiet shelf
- **Core message**: At dusk the storefront flips into an amber neighborhood lantern, hosting extended Friday Night Shelf hours that make shared reading welcoming without formal book-club pressure.
- **Content**:
  - Kicker: `09 · IN-STORE ENVIRONMENT · THE LANTERN`
  - Ritual beacon: `FRIDAY 7:00 PM · THE STOREFRONT`
  - Window Installation: Tiered cedar "Night Shelf" table and hanging brass pendant lamps set on an automatic 5:00 PM dusk timer—curated strictly around slim, absorbing paperbacks built for a one-hour bedtime read.
  - Friday Night Shelf (Illustrative: Weeks 2–6, 7–9 PM): Quiet extended browsing, warm herbal tea, staff-handwritten night cards, and zero-pressure solo-together reading tables—answering the untapped communal space where only `7%` of U.S. adults currently join formal book clubs (Pew 2025).
  - Disclosure: `Concept storefront visual (AI-generated) · Illustrative store hours & programming`
- **Images**: `store_window_dusk.jpg` (architectural dusk bookstore window showcase)
- **Motion suggestion**: Focal-subject Morph destination (`P09 → P10`) landing the nocturnal ritual beacon (`morph-ritual-crest`) into the lower-left storefront lockup.
- **Fact IDs**: F004
- **Data class**: scenario (illustrative window installation and Friday evening programming; `F004` is verified Pew data)

### Part 3: Production Reality, Measurement & Provenance

#### Slide 11 - Production Reality: Illustrative 6-Week Rollout Matrix
- **Audience move**: Inspired by the creative work → reassured by a sharp shift into plain daylight operational clarity showing every touchpoint, format, timing window, and owner on one editable table.
- **Relationships**: 5 campaign touchpoints organized across 5 structured columns (Touchpoint, Role in Ritual, Format & Placement, Timing, Owner) as a clean record grid.
- **Composition**: Plain warm reading-lamp parchment (`#F6F0E4`) following `creative-pitch` Style §IV—sharp visual register shift away from nocturnal drama; concise top header with explicit illustrative badge, full-width native semantic table (`table/record_table`), and clean bottom production note on press lead times and local vendors.
- **Title**: Six weeks from press check to final Friday night
- **Core message**: Every touchpoint runs on simple local print, store-team curation, and reusable assets—keeping execution practical for an independent bookstore.
- **Content**:
  - Kicker: `10 · PRODUCTION REALITY · ILLUSTRATIVE ROLLOUT PLAN`
  - Disclosure banner: `ILLUSTRATIVE SCHEDULE — Fictional client plan for Fog & Fern Books (Late Autumn, Oct–Nov)`
  - Table (`touchpoint-matrix`, 5 rows × 5 columns):
    - Out-of-Home Posters | Spark recognition on dusk commute | 12 neighborhood bus shelters (1.5 mi) | Weeks 1–4 | Agency + Local Print
    - Dusk Window Display | Turn storefront into 5 PM lantern | Cedar shelf + brass lamps + dusk timer | Weeks 1–6 | Store Team + Fabricator
    - Night-Mode Social | Daily 9:30 PM "phone down" cue | 18 dark-ground cards & short reels | Weeks 1–6 | Agency + Store Social
    - Bedside Bookmark | Carry store onto the nightstand | 3,000 letterpress sage reading-log cards | Weeks 1–6 | Counter + Local Orders
    - Friday Night Shelf | Turn solo habit into neighborhood ritual | Extended 7–9 PM quiet browse + picks | Weeks 2–6 | Fog & Fern Booksellers
  - Production note: Print mechanicals and window fixtures lock two weeks prior to launch; all creative templates hand over in editable native formats for future seasonal reuse.
- **Visualization**: `touchpoint-matrix`: semantic record table (`table/record_table`, `ppt-master.semantic-table.v2`) mapping all 5 campaign touchpoints across Role, Format, Timing, and Owner.
- **Native-ready**: `touchpoint-matrix=yes`
- **Data class**: scenario (illustrative 6-week schedule, quantities, and owners)

#### Slide 12 - Illustrative Budget & Observable Measurement
- **Audience move**: Sees operational sequence → inspects transparent illustrative production costs alongside honest, store-owned success metrics free of inflated ROI promises.
- **Relationships**: Left-side illustrative cost table (`budget-allocation`, metric grid with workstream totals) paired beside right-side four observable store-owned measurement signals.
- **Composition**: Plain warm parchment (`#F6F0E4`) two-zone factual spread; left 62% carries the editable native semantic metric table (`table/metric_table`) with currency, scope, and explicit exclusions (excludes paid transit media buy and local taxes); right 38% displays four concise, hairline-separated observable success signals with subtle `tabler-outline` cues.
- **Title**: Honest budget, observable neighborhood proof
- **Core message**: An illustrative $16,000 production scope concentrates spend on durable physical craft, judged strictly by four numbers the bookstore already counts at the register.
- **Content**:
  - Kicker: `11 · BUDGET & MEASUREMENT · ILLUSTRATIVE CLIENT FIGURES`
  - Disclosure tag: `ILLUSTRATIVE — Fictional USD budget, valid 30 days; excludes paid OOH media buy & local sales tax`
  - Table (`budget-allocation`, 5 workstreams + Total row):
    - Print & OOH Production | 12 shelter prints + 3,000 letterpress bookmarks | `$4,800` | `30.0%`
    - Storefront Window Install | Cedar shelf build, brass lamps, dusk timer | `$3,600` | `22.5%`
    - Social & Editorial Kit | Bespoke photography, dark templates, 18 assets | `$3,200` | `20.0%`
    - Friday Evening Hosting | Extended staff stipends & warm tea hospitality | `$2,400` | `15.0%`
    - Creative Direction & PM | Concept finish, art direction, local press check | `$2,000` | `12.5%`
    - Total Illustrative Scope | 6-week local rollout (excl. paid media & tax) | `$16,000` | `100%`
  - Right panel — Four Observable Success Signals (zero invented revenue multiples):
    - Evening Footfall: Friday 7–9 PM door count versus prior late-autumn Fridays.
    - Bookmark Returns: Completed 7-night bookmarks redeemed at the counter.
    - Night Shelf Basket Share: Evening paperback unit share from the curated cedar table.
    - Habit Carryover: Repeat Friday browsers and post-campaign newsletter sign-ups.
- **Visualization**: `budget-allocation`: semantic metric table (`table/metric_table`, `ppt-master.semantic-table.v2`) detailing the illustrative $16,000 production allocation.
- **Native-ready**: `budget-allocation=yes`
- **Data class**: scenario (all budget figures, shares, and measurement targets are illustrative fictional-client planning assumptions)

#### Slide 13 - Closing & Approval Ask: Light the First Shelf This October
- **Audience move**: Convinced on emotion, craft, and budget practicality → ready to give a clear green light on the three immediate next steps toward launch.
- **Relationships**: Central binding closing pledge paired with three sequential approval milestones (order: Approve concept → Lock print & window quotes → Open Friday Night Shelf).
- **Composition**: Return to hushed nocturnal atmosphere using the dimmed atmospheric `hero_night_shelf_dim.png` derivative across full bleed with subtle midnight vignette; luminous amber crescent emblem anchors the upper-left, large Georgia closing pledge commands the middle, and three crisp hairline-separated approval steps span the lower band with clear illustrative-proposal attribution.
- **Title**: Let's light the first shelf this October.
- **Core message**: Approve the Night Shelf direction today so local press checks and window fabrication can open in time for late-autumn darkness.
- **Closing impact**: Binding takeaway — "Give the night back to reading—starting with one lit window and one Friday table this October"; composition adaptable.
- **Content**:
  - Kicker: `12 · NEXT STEPS · DECISION ASK`
  - Closing pledge: `Let's light the first shelf this October.`
  - Sub-line: `Three practical sign-offs move The Night Shelf from pitch table to dusk storefront:`
  - Sequential steps (Illustrative timeline):
    - `01 · Week −3 · Approve Concept & Copy` — Sign off on hero line, curated 24-book Night Shelf list, and bookmark mechanics.
    - `02 · Week −2 · Lock Print & Window Quotes` — Release local letterpress bookmarks, shelter poster prints, and cedar window build.
    - `03 · Week 1–2 · Flip the Dusk Switch` — Hang transit posters Week 1; open the first Friday Night Shelf evening Week 2.
  - Footer disclosure: `Fictional agency pitch for Fog & Fern Books · Illustrative timeline & production ask`
- **Images**: `hero_night_shelf_dim.png` (full-bleed dimmed atmospheric dusk backdrop)
- **Data class**: scenario (illustrative approval sequence and launch schedule)

#### Slide 14 - Appendix: Research Provenance & Creative Disclosure
- **Audience move**: Wants to verify every number after the meeting → leaves with complete, unmerged source citations, honest methodological caveats, and explicit fictional/AI rights disclosure.
- **Relationships**: Two-column reference ledger separating Verified External Research (`F001`–`F013`) from Fictional Client & AI Artwork Disclosure.
- **Composition**: Crisp archival warm parchment (`#F6F0E4`) two-column reference page with monospace citation tags, fine horizontal rules, and clear separation between empirical studies (left 62%) and client/rights disclosure (right 38%).
- **Title**: Provenance, caveats, and creative disclosure
- **Core message**: Every audience statistic traces to a named public study with its sample and country intact; every bookstore figure, schedule, and visual execution is transparently disclosed as fictional or AI-generated concept work.
- **Content**:
  - Kicker: `APPENDIX · EVIDENCE & RIGHTS LEDGER`
  - Left Column — Verified Public Research (`F001`–`F013`, never merged across countries):
    - `F001–F004` · Pew Research Center (Oct 6–16, 2025; n = 8,046 U.S. adults): 75% read ≥1 book; 64% print, 31% e-book, 26% audio; 25% read 0, 38% read 1–5; 7% book club (10% W vs 5% M).
    - `F005–F006` · U.S. BLS American Time Use Survey (2025 annual averages, time-diary): 0.27 hrs/day reading vs 2.61 hrs TV (15+); 0.16 vs 1.77 hrs (15–24); 0.53 vs 4.30 hrs (65+).
    - `F007` · National Endowment for the Arts (2022 SPPA, U.S.): 38% literary reading; 52% reading/listening vs 55% five years prior (audiobooks cushion decline).
    - `F008–F009` · National Literacy Trust (early 2025; n = 114,970 UK 8–18s): 32.7% enjoy reading (20-year low, −36% since 2005); 18.7% read daily.
    - `F010–F011` · SHOT2022 (*Frontiers in Psychiatry* Mar 2025, n = 45,202 Norwegian students 18–28): +1 hr bed screen = OR 1.59 insomnia, −24 min sleep. AASM (June 2025, n = 2,007 U.S. adults, ±2 pp): 50% daily bed screen, 33% most/several nights, 26% prioritize phone over sleep.
    - `F012–F013` · *The People's Trial* (*Trials* 2021, n = 991 RCT): 42% vs 28% felt sleep improved (+14 pp, 95% CI 8–22 pp). American Booksellers Association: supports 3,700+ member stores (membership count, not census).
  - Right Column — Fictional Client & Rights Disclosure:
    - **Fictional Client & Economics**: Fog & Fern Books, "The Night Shelf" campaign, the 6-week rollout, the `$16,000` budget, and `$5` bookmark voucher are fictional illustrative pitch constructs.
    - **Concept Artwork & Rights**: All four campaign visual plates (`hero_night_shelf.jpg`, `transit_poster_night.jpg`, `social_night_ritual.jpg`, `store_window_dusk.jpg`) plus the dimmed backdrop derivative are AI-generated concept illustrations created solely for pitch visualization; production photography and talent/location releases would be commissioned upon client approval.
    - **No Implied Endorsements**: Transit shelter and storefront mockups do not represent contracted media placements or third-party endorsements.
- **Fact IDs**: F001, F002, F003, F004, F005, F006, F007, F008, F009, F010, F011, F012, F013
- **Data class**: scenario (disclosure column documents fictional client/campaign scope alongside verified `F001`–`F013`)

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: Creative-director live pitch narration in natural spoken English grounded strictly in each slide's visible facts and creative work; preserve all methodological caveats (separate U.S./UK/Norwegian studies, audiobook nuance, self-reported RCT sleep effect, ABA membership vs census) and explicitly voice the fictional-client/illustrative-budget disclosure on opening, rollout/budget, and closing slides.
- **Total duration**: 15 minutes (~60–75 seconds per slide, allowing breathing pauses on the manifesto and hero visual reveals)
- **Notes style**: Conversational creative-director pitch — warm, literary, concise, with crisp spoken bridges between slides and deliberate silence cues on Slide 06 and Slide 07.
- **Presentation purpose**: Ground one unforgettable creative campaign idea ("The Night Shelf") in verified reading and bedtime-screen evidence, make the bookstore team feel the idea emotionally, prove its real-world range across OOH, social, bookmark, and storefront rituals, and secure approval to begin late-autumn production with transparent illustrative scope, budget, and measurement.
