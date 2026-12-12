<!-- ppt-master-schema: design-spec/v1 -->
# Sleep Science Explainer - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | Sleep Science Explainer 2026 |
| Canvas Format | PPT 4:3 (1024 × 768) |
| Page Count | 15 |
| Primary Language | en-US |
| Target Audience | Non-specialist adult readers and public-science lecture attendees who experience sleep and caffeine daily and want clear, honest biological explanations without medical jargon |
| Communication Intent | Explain why humans spend roughly a third of life asleep by building step-by-step from familiar daily experience into the two-process biological engine (Process S sleep pressure and Process C circadian timing), overnight sleep architecture, core functional evidence (memory consolidation and the active brain-clearance debate), measurable safety and health risks of sleep debt, and common myths tested against evidence — keeping settled consensus, working models, rare genetic exceptions, and active debates cleanly separated |
| Desired Audience Outcome | Listeners can explain in plain language how Process S (adenosine/sleep pressure) and Process C (SCN/light/melatonin) jointly set bedtime, distinguish slow-wave deep sleep from REM across 90–110 minute cycles, evaluate caffeine, weekend catch-up, and brain-clearance claims with scientific literacy, and retain the 7+ hour adult sleep consensus |
| Core Message / Ask / Action | Sleep is not passive shutdown — it is an active, two-engine biological cycle that organizes distinct brain stages, consolidates memory, and guards daily health and road safety, even as scientists still actively debate how brain waste clearance works |
| Delivery Context | Primary: presenter-led 15–18 minute public-science explainer talk projected on a 4:3 hall screen; Secondary: self-contained visual explainer deck read asynchronously with full citations and speaker notes |
| Artifact Afterlife | Reusable public-science showcase and reference deck whose empirical figures, caveats, schematic disclaimers, and consensus-vs-debate boundaries remain transparent and verifiable after the talk |
| Reading Mode | balanced |
| Content Strategy | Balanced translation and narrative restructuring from the researched source pair (`sleep_science_research.md` and `sleep_science_research.facts.json`) into 100% English public-science storytelling with strict factual fidelity to F001–F016 — no invented numbers, every species/scope/underestimation caveat preserved explicitly |
| Design Style | Tactile Paper-Cut Science Explainer (`tactile-paper-museum`, selected from three complete Stage-2 directions over Editorial Science Journal and Lecture Sketchnote Notebook as the strongest fit for the installed `science-explainer` style workspace) |
| AI Image Acquisition Path | api |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction (explanatory diagram/chart reveals and deterministic cross-slide Morph pairs connecting the two-process model and night cycle) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-12 |

- **Template Application**: Adopt the installed `science-explainer` style workspace wholesale for communication method (familiar ground -> puzzle -> step-by-step build -> visual analogy with explicit breaking points -> evidence -> misconceptions -> edge of knowledge -> real-world stakes -> going further), plain-language page titling (idea before technical term, definition beside first occurrence), explicit epistemic-tier labeling (consensus, working model, rare exception, active debate), fixed semantic color coding across all 15 slides, hall-legible warm humanist typography, and tactile layered paper-cut visual restraint on a flat 4:3 canvas with no invented prototypes.

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 4:3 |
| Dimensions | 1024 × 768 |
| viewBox | `0 0 1024 768` |
| Margins | 48 px left/right, 40 px top/bottom |
| Content Area | 928 × 688 px (x: 48..976, y: 40..728) |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional
- **Mode Behavior**: Follows the `instructional` step-by-step exposition skeleton shaped by the `science-explainer` method: open on familiar nightly experience, pose an unresolved puzzle, introduce one biological building block per slide before naming its technical term, ground abstractions in visual analogy with an explicit breaking point, test everyday myths against controlled evidence, spotlight an active scientific frontier without false certainty, and return to tonight's sleep with actionable scientific literacy.
- **Visual style**: custom
- **Visual Style References**: paper-cut
- **Visual Style Behavior**: Realizes the tactile layered `paper-cut` aesthetic over a warm matte ivory paper ground (`#FAF7F0`): concepts sit on stacked cardstock sheets with subtle inter-layer elevation shadows, tabbed edges, and organic scissor-cut accents rather than uniform corporate card grids. Color carries a strict, deck-wide semantic contract — Deep Night Indigo (`#1F3A5F`) for Process S / sleep pressure and deep N3 sleep, Warm Solar Amber (`#C97A16`) for Process C / daylight clock and melatonin timing, Terracotta Coral (`#C84B31`) for REM sleep, active debate, and sleep-debt hazard, and Sage Teal (`#2A7B6F`) for settled health consensus — always paired with text labels or icons so color never encodes meaning alone. Zero decorative floating molecules, glowing sci-fi brains, or cluttered chrome.
- **Theme**: Nocturnal-to-Dawn Tactile Paper Museum — a recurring subtle top-edge paper tab and layered horizon cut motif guides orientation across all 15 slides while keeping 35%+ open backing paper for hall legibility.
- **Tone**: Curious, warm, precise, and intellectually honest — explaining mechanisms cleanly without dumbing them down or overstating scientific certainty.

### AI Image Strategy

- **Image Rendering**: custom
- **Image Rendering References**: paper-cut, vector-illustration
- **Image Rendering Behavior**: Combines `paper-cut` layered cardstock craft (crisp slightly organic scissor-cut silhouettes, soft 8–12% inter-layer drop shadows, light matte paper grain) with `vector-illustration` explanatory clarity (clean semantic color zoning strictly mapped to the deck's Night Indigo `#1F3A5F`, Solar Amber `#C97A16`, Terracotta Coral `#C84B31`, Sage Teal `#2A7B6F`, and Warm Ivory `#FAF7F0` paper sheets, balanced negative space, zero outlines on paper edges, zero embedded text, and zero sci-fi neon ornament).
- **Visual**: Stacked matte colored cardstock shapes arranged as tactile museum-exhibit science plates with clean negative space and crisp inter-layer shadows.
- **Mood**: Warm, tactile, curious, and trustworthy — like a hands-on natural history museum diorama paired with a clear science magazine diagram.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF7F0 | Warm ivory matte paper primary canvas field |
| Secondary background | #F0E9DC | Layered cream cardstock backing sheet and subtle framing band |
| Primary | #1F3A5F | Deep Night Indigo — Process S (sleep pressure), adenosine buildup, deep slow-wave N3 sleep, primary structural headers |
| Accent | #C97A16 | Warm Solar Amber — Process C (circadian clock), daylight/SCN/melatonin cues, rare genetic exception callouts |
| Secondary accent | #C84B31 | Terracotta Coral — REM sleep, active scientific debate, caffeine blockade alert, sleep-debt hazard and analogy breaking points |
| Body text | #1B2432 | Deep charcoal ink for primary copy and high-contrast data labels (>13:1 on #FAF7F0) |
| Secondary text | #4E5B6E | Muted slate ink for captions, axis annotations, and citations (>6.2:1 on #FAF7F0) |
| Divider | #D8CEBC | Warm sand hairline rules, subtle table grid borders, and sheet separators |
| Positive | #2A7B6F | Botanical Sage Teal — settled health consensus, 7+ hour baseline, memory consolidation transfer |
| Surface | #FFFFFF | Crisp top cut-paper sheet for native charts, semantic tables, and high-contrast callout cards |
| Grid | #E6DEC9 | Soft warm chart gridlines and schematic guide marks |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Warm humanist sans-serif with clean lining numerals for approachable public-science authority | Trebuchet MS | — | Segoe UI, sans-serif |
| Body | Clean neutral humanist sans-serif for crisp body copy, diagram labels, and tables | Segoe UI | — | Arial, sans-serif |
| Display | Oversized warm humanist display and hero numerals matching title character with lining digits | Trebuchet MS | — | Segoe UI, sans-serif |

- **Title stack**: Trebuchet MS, Segoe UI, sans-serif
- **Body stack**: Segoe UI, Arial, sans-serif
- **Display stack**: Trebuchet MS, Segoe UI, sans-serif
- **Role rationale**: `Display` mirrors the `Title` humanist family (`Trebuchet MS`) so hero numerals (such as `91,000`, `5 hr`, `7+ hrs`) keep clean lining figures and match slide titles rather than falling back to neutral body text.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Cover title | 54 |
| Hero number | 52 |
| Title | 34 |
| Subtitle | 26 |
| Lead | 24 |
| Body | 22 |
| Annotation | 16 |
| Footnote | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: Top-left plain-language kicker and idea title establish the single question or finding -> central dominant visual (native chart, bespoke paper-cut plate, schematic pathway, or semantic table) carries the explanation -> concise side or lower cut-paper takeaway slip delivers the boundary, caveat, or term meaning -> quiet bottom-left source citation + bottom-right slide number anchor traceability.
- **Composition tendency**: Varied 4:3 visual compositions tailored to each slide's communication job (full-bleed layered cover, horizontal bar + consensus card, vertical column + puzzle strip, horizontal causal pathway + persistent gauge, split receptor-lock + decay curve, circular illustration + causal ladder, converging two-engine analogy + breaking-point slip, donut + stacked stage strips, wide stepped hypnogram, brain-transfer specimen + 3-step arc, balanced courtroom study split, asymmetric hero-stat vs. health-web layout, clean comparison matrices, and warm layered closing return). Never repeat a monotonous multi-card grid across adjacent slides.
- **Cross-page continuity**: Three deterministic Morph anchors maintain the mental map across explanatory sequences — `morph-process-s-bar` (Night Indigo Process S gauge across P04 -> P05 -> P07), `morph-process-c-wave` (Solar Amber Process C curve across P06 -> P07), and `morph-stage-legend` (4-stage color key across P08 -> P09) — alongside a consistent subtle top-left chapter tab and bottom citation baseline.
- **Spacing posture**: Variable by page rhythm — generous open paper fields on `anchor` (P01, P15) and `breathing` (P03, P07, P10) slides; crisp structured separation with ample chart/table breathing room on `dense` slides.
- **Spacing anchors**: page margin 48 px, block gap 24 px, column gutter 28 px, corner radius 12 px, body leading 30 px.

## VI. Icon Usage Specification

- **Primary bundled library**: phosphor-duotone

| Icon Path | Suitable Scenarios |
| --- | --- |
| phosphor-duotone/moon-stars | Nighttime sleep, melatonin rise, restorative darkness, cover & closing themes |
| phosphor-duotone/sun-horizon | Daylight input, dawn transition, circadian entrainment cues |
| phosphor-duotone/clock | Sleep duration standards, 24-hour cycle timing, half-life milestones |
| phosphor-duotone/hourglass-high | Accumulating waking hours and rising sleep pressure |
| phosphor-duotone/gauge | Process S homeostatic drive indicator and intensity levels |
| phosphor-duotone/coffee | Caffeine intake and afternoon alertness borrowing |
| phosphor-duotone/lock-key | Adenosine receptor binding and caffeine A2a receptor blockade |
| phosphor-duotone/eye | Retinal light detection (Process C) and rapid eye movement (REM) |
| phosphor-duotone/brain | Neural metabolism, hypothalamic SCN, memory consolidation, clearance debate |
| phosphor-duotone/waves | Daily circadian tide analogy and slow-wave neural oscillations |
| phosphor-duotone/waveform | EEG slow-wave activity, sleep architecture stages, hypnogram cycles |
| phosphor-duotone/bed | Restorative sleep recovery and adult sleep duration target |
| phosphor-duotone/flask | Controlled lab experiments, mouse clearance studies, sleep trials |
| phosphor-duotone/scales | Active scientific debate weighing conflicting evidence |
| phosphor-duotone/car | Drowsy driving road-safety crashes, injuries, and fatalities |
| phosphor-duotone/heartbeat | Cardiovascular, hypertensive, and metabolic health consequences |
| phosphor-duotone/warning | Analogy breaking points, underestimation caveats, hazard flags |
| phosphor-duotone/dna | Rare DEC2 (P384R) genetic mutation and orexin regulation |
| phosphor-duotone/shield-check | Settled scientific consensus tier and verified baselines |
| phosphor-duotone/book-open-text | Going further reading list and primary public-health sources |
| phosphor-duotone/question | The opening sleep puzzle and open scientific frontiers |
| phosphor-duotone/drop-half-bottom | Filling container metaphor for Process S and brain interstitial fluid |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | chart | grouped_bar_chart | Compare NHLBI recommended minimum and maximum daily sleep hours across six life stages |
| P03 | chart | column_chart | Compare 2022 U.S. CDC adult insufficient-sleep prevalence across state extremes and key demographics |
| P05 | chart | line_chart | Plot modeled caffeine clearance over 0–15 hours from StatPearls ~5-hour adult half-life |
| P08 | chart | donut_chart | Show approximate adult night sleep stage shares across N1, N2, N3, and REM |
| P13 | table | comparison_matrix | Contrast two common sleep myths against controlled metabolic and genetic evidence |
| P14 | table | record_table | Map the talk's claims across four scientific certainty tiers from settled consensus to active debate |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cover_sleep_night.jpg | 2336x1752 | 4:3 | Tactile paper-cut night-to-dawn layered landscape anchoring the P01 cover and returning as an editorial closing frame on P15 | Hero Background | Full-bleed atmospheric backdrop with calm upper-left title space on P01; cropped side/top editorial strip on P15 | adaptive | ai | Generated | Layered tactile paper-cut landscape transitioning from deep night indigo hills and a warm ivory crescent moon on the right toward a soft golden amber dawn glow along the lower right horizon; upper-left 55% is calm deep indigo-slate matte cardstock leaving uncluttered space for overlaid English typography; crisp scissor-cut paper edges with soft inter-layer shadows, subtle matte grain, zero text, zero numbers, zero floating icons or molecules | none | hero_page |
| circadian_clock_cut.png | 1024x1024 | 1:1 | Explanatory tactile paper-cut 24-hour sun-to-moon circadian dial illustrating daylight cueing of Process C on P06 | Supporting Illustration | Isolated circular paper-cut specimen anchored in left zone beside native SCN-to-melatonin causal pathway | no-crop | ai | Generated | Isolated layered tactile cut-paper circular 24-hour sun-and-moon dial centered on a pure transparent background: upper warm solar amber cardstock arc with a cut-paper sun disc seamlessly rotating into a lower deep night indigo cardstock arc with a warm cream crescent moon and subtle directional light beam; crisp scissor-cut paper silhouettes with soft inter-layer shadows, matte cardstock texture, generous margin so nothing touches edges, zero text, zero numbers, zero clock digits | none | local |
| memory_transfer_cut.png | 1024x1024 | 1:1 | Explanatory tactile paper-cut brain cross-section illustrating slow-wave reactivation from inner hippocampus to outer neocortex on P10 | Supporting Illustration | Isolated layered paper-cut anatomical silhouette anchored on left beside three-step systems-consolidation pathway | no-crop | ai | Generated | Isolated layered tactile cut-paper minimalist human brain side-profile cross-section centered on a pure transparent background: stacked warm cream and soft sand cardstock outer neocortex shell surrounding a distinct deep night indigo inner seahorse-curve hippocampus core, with gentle concentric botanical sage-teal cut-paper ripple arcs radiating outward from core to cortex; crisp scissor-cut edges with soft inter-layer shadows, matte paper grain, generous padding around silhouette, zero text, zero labels, zero glowing circuits | none | local |

## IX. Content Outline

### Part 1: The Nightly Puzzle

#### Slide 01 - Cover: Why Do We Sleep?

- **Audience move**: Everyday familiarity with going to bed -> curiosity about why biology commits roughly a third of every day to an active nocturnal cycle.
- **Relationships**: Core question linked to derived 1/3-of-life arithmetic anchor and four-part talk preview.
- **Composition**: Full-bleed tactile paper-cut night-to-dawn backdrop (`cover_sleep_night.jpg`) with calm upper-left breathing space holding native title, subtitle, arithmetic hook badge, and minimal talk roadmap chips; visual crescent & dawn layers balance the right side.
- **Cover impact**: Binding hook — "7–9 hours out of every 24: by recommended duration, roughly one-third of a human life spent offline — yet the brain never shuts down." Composition is a Reference.
- **Title**: Why Do We Sleep?
- **Core message**: Spending roughly a third of life asleep is not idle downtime — it is a structured biological program that science is still actively mapping.
- **Content**:
  - Kicker: PUBLIC SCIENCE EXPLAINER
  - Main title: Why Do We Sleep?
  - Subtitle: Spending roughly a third of life in the dark — what biology actually does overnight
  - Hook badge: 7–9 hrs / 24 hrs ≈ 1/3 of life (arithmetic derived from NHLBI adult duration guidance, not an institutional statistic)
  - Four-beat legend strip: 1. Two Engines · 2. Night Architecture · 3. Memory & Debate · 4. Stakes & Myths
  - Source note: Grounded in AASM/SRS, NHLBI, CDC, NIGMS, NHTSA, StatPearls & peer-reviewed sleep research
- **Images**: `images/cover_sleep_night.jpg` (full-bleed cover atmosphere, calm upper-left typography zone).
- **Fact IDs**: F002

#### Slide 02 - Sleep Need Across a Lifetime

- **Audience move**: Vague sense that everyone "needs 8 hours" -> concrete age-scaled spectrum anchored by the 7+ hour adult medical consensus.
- **Relationships**: Ordered life-stage progression (Infants -> Adults) paired with adult consensus health threshold and arithmetic 1/3-of-life derivation.
- **Composition**: Dominant left-center white paper sheet carrying the horizontal clustered bar chart (`p02-sleep-age-chart`) explaining axes clearly; right layered Sage Teal consensus card presenting the 7+ hr adult standard and explicit arithmetic note on "one-third of life".
- **Title**: Sleep need shrinks across life, yet adults still need 7+ hours
- **Core message**: Daily sleep needs step down steadily from infancy to adulthood, and major sleep-medicine consensus puts the adult floor at 7 hours per night.
- **Content**:
  - Claim badge: SETTLED CONSENSUS
  - Chart data (NHLBI/NIH recommended daily hours, Min vs Max): Infants (4–12 mo) 12–16 h; Toddlers (1–2 yr) 11–14 h; Preschool (3–5 yr) 10–13 h; School-age (6–12 yr) 9–12 h; Teens (13–18 yr) 8–10 h; Adults (18+) 7–9 h.
  - Consensus panel: AASM & SRS (2015) joint consensus and CDC advise 7 or more hours regularly for adults aged 18–60 for optimal health.
  - Honest scale note: Why "one-third of life"? Dividing 7–9 recommended hours by 24 hours gives roughly a third — simple arithmetic from guidance, not a separate survey.
  - Source line: Sources: NHLBI/NIH (How Much Sleep Is Enough?); AASM & SRS Consensus Statement (2015); CDC About Sleep.
- **Visualization**: `p02-sleep-age-chart` (`chart/grouped_bar_chart`, horizontal clustered bar showing Recommended Min vs Recommended Max hours across 6 age brackets, direct end labels, unbroken 0–18 hr axis).
- **Native-ready**: `p02-sleep-age-chart=yes`
- **Motion suggestion**: Reveal consensus callout after the age-range bars establish the downward slope across life.
- **Fact IDs**: F001, F002, F016

#### Slide 03 - The Puzzle: Why Millions Still Fall Short

- **Audience move**: Accepting 7+ hours as consensus -> feeling the puzzle of why 30%–46% of U.S. adults chronically fall short despite knowing sleep matters.
- **Relationships**: Contrast across U.S. CDC adult insufficient-sleep groups (state low vs. demographic cuts vs. state high) linked to an unresolved mechanistic question.
- **Composition**: Breathing composition with crisp vertical column chart (`p03-us-short-sleep-chart`) spanning upper-left/center, a clean decade-stability sidebar ("2013–2022: broadly flat"), and a warm Terracotta puzzle card along the lower band framing the mechanistic mystery without resolving it yet.
- **Title**: If sleep is vital, why do 30%–46% of U.S. adults fall short?
- **Core message**: Roughly one in three to nearly half of U.S. adults across states sleep too little — a stubborn 10-year gap showing that willpower alone doesn't explain how sleep turns on.
- **Content**:
  - Claim badge: U.S. PUBLIC HEALTH DATA
  - Chart data (U.S. CDC 2022 adult insufficient sleep, % sleeping <7 h): Lowest state — Vermont 30%; U.S. Men 37%; Ages 45–64 39%; Highest state — Hawaii 46%.
  - Scope & trend note: Figures reflect U.S. adults only (not global averages); U.S. national prevalence stayed broadly stable from 2013 to 2022.
  - The Puzzle callout: If sleep is biologically essential, why can we lie awake exhausted — or push past bedtime with a single cup of coffee? To answer that, we need the two biological engines running under the hood.
  - Source line: Source: U.S. CDC, Adults Sleep Facts and Stats (2022 state & demographic data; 2013–2022 national trend).
- **Visualization**: `p03-us-short-sleep-chart` (`chart/column_chart`, 4 bars with unbroken 0–50% axis, direct percentage labels above bars).
- **Native-ready**: `p03-us-short-sleep-chart=yes`
- **Motion suggestion**: Present the four CDC prevalence columns first, then reveal the decade-trend note and bottom puzzle prompt.
- **Fact IDs**: F003

### Part 2: The Two Biological Engines

#### Slide 04 - Engine 1: Biological Sleep Pressure (Process S)

- **Audience move**: Treating sleepiness as vague tiredness -> understanding it as a physical metabolic debt mediated by accumulating adenosine (**Process S**).
- **Relationships**: Causal sequence from waking neuronal energy use -> extracellular adenosine buildup -> rising sleep pressure -> clearance during restorative sleep.
- **Composition**: Step-by-step left-to-right cut-paper causal ribbon using layered preset shapes and `phosphor-duotone` icons across the upper/mid field, anchored by a rising Deep Night Indigo horizontal pressure bar (`morph-process-s-bar`) along the lower band plus plain-language glossary tags defining **Adenosine** and **Process S** right where they first appear.
- **Title**: Every waking hour quietly builds biological "sleep pressure"
- **Core message**: As neurons burn energy during wakefulness, extracellular adenosine accumulates in regions like the basal forebrain — creating homeostatic sleep pressure (**Process S**) that only restorative sleep clears.
- **Content**:
  - Claim badge: MAINSTREAM MODEL
  - Step 1 — Awake & Active: Neurons burn energy continuously throughout every waking hour.
  - Step 2 — Chemical Signal Builds: Extracellular **adenosine** (*a cellular energy byproduct acting as a sleep-pressure messenger*) accumulates in the basal forebrain and related areas.
  - Step 3 — Sleep Pressure Peaks: Homeostatic sleep drive — formally called **Process S** (*the drive that rises the longer you stay awake*) — pushes the brain toward sleep.
  - Step 4 — Restorative Reset: During restorative sleep, extracellular adenosine levels decline and pressure resets.
  - Persistent Process S Gauge (`morph-process-s-bar`): Morning low -> Afternoon steady climb -> Late-evening high -> Sleep drop.
  - Source line: Sources: Basheer et al., Prog Neurobiol (2004); Borbély et al., J Sleep Res (2016).
- **Motion suggestion**: Step through the four causal blocks sequentially; carry `morph-process-s-bar` as a deterministic Morph endpoint onto Slide 05 and Slide 07.
- **Fact IDs**: F007, F015

#### Slide 05 - Caffeine: Blocking the Sensor Without Clearing the Debt

- **Audience move**: Believing coffee "gives energy" or erases tiredness -> seeing that caffeine merely parks inside adenosine receptors for hours while sleep pressure keeps mounting behind the block.
- **Relationships**: Molecular blockade mechanism (caffeine vs. adenosine at A2a receptor) paired with quantitative exponential clearance curve over 0–15 hours.
- **Composition**: Left vertical cut-paper mechanism panel illustrating receptor blockade (native preset shapes: Adenosine key blocked by Caffeine cap on **A2a** receptor) plus the morphed Deep Night Indigo `morph-process-s-bar` showing pressure still rising underneath; right dominant white paper sheet carrying the modeled caffeine decay line chart (`p05-caffeine-decay-chart`).
- **Title**: Caffeine doesn't erase pressure — it blocks the sensor for hours
- **Core message**: Caffeine antagonizes all four adenosine receptor subtypes (most directly A2a) and clears with a ~5-hour adult half-life, leaving a quarter of an afternoon dose still active 10 hours later.
- **Content**:
  - Claim badge: SETTLED MECHANISM & PHARMACOKINETICS
  - Receptor blockade panel: Caffeine blocks all 4 adenosine receptors (**A1, A2a, A2b, A3**), with **A2a** antagonism most directly promoting wakefulness. Meanwhile, adenosine keeps accumulating (Process S never pauses).
  - Chart data (Modeled clearance from StatPearls ~5-hr adult half-life, % of initial dose): 0 h = 100%, 5 h = 50%, 10 h = 25%, 15 h = 12.5%.
  - Explicit modeling disclaimer: Curve shows mathematical halving every 5 hours (typical healthy adult average); individual clearance varies.
  - Source line: Sources: Caffeine — StatPearls, NCBI Bookshelf; Basheer et al., Prog Neurobiol (2004).
- **Visualization**: `p05-caffeine-decay-chart` (`chart/line_chart`, marked decay curve from 100% to 12.5% across 0, 5, 10, 15 h, direct percentage labels, unbroken 0–100% Y-axis).
- **Native-ready**: `p05-caffeine-decay-chart=yes`
- **Motion suggestion**: Morph `morph-process-s-bar` from Slide 04 into the lower-left Process S strip, then reveal the receptor blockade and 5-hour half-life curve.
- **Fact IDs**: F006, F007

#### Slide 06 - Engine 2: The Master Clock Set by Daylight (Process C)

- **Audience move**: Thinking sleepiness depends only on hours awake -> discovering a second, light-synced 24-hour pacemaker (**Process C**) that times alertness and melatonin independently.
- **Relationships**: Four-stage physiological signaling pathway (Daylight -> Eyes -> Hypothalamus SCN -> Melatonin & ~24-hr cycle) anchored by the circular 24-hour sun/moon specimen.
- **Composition**: Left focal paper-cut illustration (`circadian_clock_cut.png`, `no-crop`) inside a clean circular/ivory breathing field with warm Solar Amber (`#C97A16`) wave bar (`morph-process-c-wave`) below; right four-step vertical causal ladder defining **SCN**, **Melatonin**, and **Process C** in plain English on first use.
- **Title**: A 24-hour brain clock reads daylight to schedule drowsiness
- **Core message**: Independent of waking hours, the brain's master clock — the **suprachiasmatic nucleus (SCN)** — reads light through the eyes and raises **melatonin** at dusk to coordinate ~24-hour rhythms (**Process C**).
- **Content**:
  - Claim badge: SETTLED CONSENSUS
  - Step 1 — Light Enters the Eyes: Light intensity acts as the daily calibration cue.
  - Step 2 — Master Clock Reads the Signal: The **SCN** (*suprachiasmatic nucleus, a tiny pacemaker cluster in the hypothalamus*) tracks the 24-hour light-dark cycle.
  - Step 3 — Evening Darkness Triggers Melatonin: As light fades in the evening, the SCN prompts greater secretion of **melatonin** (*the hormone that signals night and invites drowsiness*).
  - Step 4 — Whole-Body Rhythm (**Process C**): Circadian rhythms coordinate physical, mental, and behavioral shifts roughly every 24 hours.
  - Persistent Process C Wave anchor (`morph-process-c-wave`): Solar Amber ~24-hour rise-and-dip ribbon ready to converge on Slide 07.
  - Source line: Sources: Circadian Rhythms Fact Sheet — NIGMS, NIH; Borbély et al., J Sleep Res (2016).
- **Images**: `images/circadian_clock_cut.png` (isolated circular paper-cut 24-hour sun/moon specimen on left, `no-crop`).
- **Motion suggestion**: Reveal the four daylight-to-melatonin steps in sequence; carry `morph-process-c-wave` as a deterministic Morph endpoint onto Slide 07.
- **Fact IDs**: F012, F015

#### Slide 07 - Visual Analogy: Filling Tank Meets Daily Tide (Two-Process Model)

- **Audience move**: Holding Process S and Process C separately -> seeing how they interact to open and close the sleep gate, while knowing exactly where the metaphor stops being literally true.
- **Relationships**: Convergence of two independent engines (Process S tank + Process C tide) into Borbély's Two-Process schematic, contrasted explicitly with the analogy's scientific boundary.
- **Composition**: Breathing central schematic where `morph-process-s-bar` (Night Indigo tank, morphed from P04/P05) and `morph-process-c-wave` (Solar Amber daily tide, morphed from P06) converge on a clearly labeled **Conceptual Schematic** showing bedtime at the maximum gap between rising S and dipping C; anchored across the bottom by a dedicated, high-contrast **Where This Analogy Breaks Down** paper slip with a Terracotta warning edge.
- **Title**: Two engines set bedtime: a filling tank meeting a daily tide
- **Core message**: In Borbély's **Two-Process Model**, sleep arrives easily when rising homeostatic pressure (**Process S**) aligns with the evening trough of the circadian clock (**Process C**).
- **Content**:
  - Claim badge: ANALOGY + MAINSTREAM MODEL
  - Left analogy cue — **Process S ≈ "A container that fills all day"**: Builds steadily from morning wake-up and drains during sleep.
  - Center graphic (explicitly badged **Conceptual Schematic — Two-Process Model, Borbély et al., 2016**): Illustrative curves showing rising Process S (Night Indigo) meeting oscillating 24-h Process C (Solar Amber); widest bedtime gap opens sleep, morning intersection triggers waking.
  - Right analogy cue — **Process C ≈ "A daily ocean tide"**: Rises and ebbs on a ~24-hour clock regardless of how tired you feel.
  - Explicit Analogy Breaking Point (required by `science-explainer`): **Where the analogy breaks down:** Process S is *not* a literal weighable fluid inside a tank — mathematically, the model tracks EEG slow-wave brain activity, and adenosine is only one well-studied biochemical mediator.
  - Source line: Sources: Borbély, Daan, Wirz-Justice & Deboer, J Sleep Res 25:131–143 (2016); Basheer et al., Prog Neurobiol (2004).
- **Motion suggestion**: Morph both `morph-process-s-bar` and `morph-process-c-wave` into the unified schematic; reveal the "Where the analogy breaks down" slip last as an explicit epistemic checkpoint.
- **Fact IDs**: F007, F015

### Part 3: Inside One Night — Architecture, Memory & Debate

#### Slide 08 - Four Distinct Sleep Stages Inside One Night

- **Audience move**: Imagining sleep as one uniform blackout -> seeing a finely proportioned mix of four physiologically distinct stages.
- **Relationships**: Part-to-whole night composition (N1 ~5%, N2 ~45%, N3 ~25%, REM ~25%) linked to plain-language stage roles and fixed color keys carried into Slide 09.
- **Composition**: Left crisp white paper sheet holding the native donut chart (`p08-sleep-stage-share`) with direct companion callouts and center label ("1 Night · 4 Stages"); right four staggered cut-paper stage strips ordered from entry to dreaming (`morph-stage-legend`), each pairing its fixed stage color, approximate share, and plain-language meaning.
- **Title**: Sleep isn't one flat state — it splits into four distinct stages
- **Core message**: Across a typical adult night, light N2 accounts for nearly half of total sleep (~45%), while deep slow-wave N3 (~25%) and dreaming REM (~25%) split most of the rest.
- **Content**:
  - Claim badge: SETTLED PHYSIOLOGY
  - Chart data (StatPearls adult night shares): **N1** ~5% (brief entry transition), **N2** ~45% (light, stabilizing bulk of the night), **N3** ~25% (deep slow-wave restorative sleep), **REM** ~25% (Rapid Eye Movement — active dreaming brain).
  - Plain-language note: N1–N3 are Non-REM stages; REM stands for *Rapid Eye Movement*, when brain activity looks surprisingly wake-like while muscles stay calm.
  - Persistent Stage Key (`morph-stage-legend`): Color-and-label chips for N1 (Warm Sand), N2 (Slate Blue), N3 Deep (Night Indigo `#1F3A5F`), and REM (Terracotta `#C84B31`).
  - Source line: Source: Physiology, Sleep Stages — StatPearls, NCBI Bookshelf (NBK526132).
- **Visualization**: `p08-sleep-stage-share` (`chart/donut_chart`, 4 slices with companion labels and center title, zero overlapping callouts).
- **Native-ready**: `p08-sleep-stage-share=yes`
- **Motion suggestion**: Reveal stage descriptions beside the donut; carry `morph-stage-legend` as a deterministic Morph endpoint onto Slide 09.
- **Fact IDs**: F004

#### Slide 09 - Overnight Architecture: 4–5 Cycles Shift From Deep Sleep to REM

- **Audience move**: Knowing the 4 percentages -> seeing how those stages unfold dynamically across 90–110 minute cycles and why early night differs dramatically from pre-dawn hours.
- **Relationships**: Ordered cyclic progression (`N1 -> N2 -> N3 -> N2 -> REM`) repeated 4–5 times across the night, contrasting early deep-sleep dominance with late-night REM lengthening.
- **Composition**: Wide full-measure white paper sheet framing a crisp custom native SVG **Illustrative Schematic Hypnogram** (explicitly stamped *"Illustrative Schematic — directional cycle trend from StatPearls, not an individual EEG recording"*), carrying `morph-stage-legend` from P08 along the top edge and two bottom directional callout banners contrasting **Early Night (Deep N3 dominant)** vs. **Late Night (REM stretches longer)**.
- **Title**: Four to five 90–110 minute cycles shift from deep sleep to REM
- **Core message**: Each night repeats a structured loop (`N1 -> N2 -> N3 -> N2 -> REM`) every 90–110 minutes — front-loading deep N3 sleep early and expanding REM segments toward morning.
- **Content**:
  - Claim badge: SETTLED ARCHITECTURE · ILLUSTRATIVE SCHEMATIC
  - Cycle sequence strip: `N1 -> N2 -> N3 -> N2 -> REM` · ~90–110 min per cycle · typically 4–5 cycles/night.
  - Schematic hypnogram visual: 5 stepped cycles over an illustrative 8-hour night showing tall deep-indigo N3 valleys in Cycles 1–2 giving way to progressively wider Terracotta REM peaks in Cycles 3–5.
  - Explicit disclaimer badge: *Illustrative schematic based on StatPearls directional trends — not a single patient's minute-by-minute EEG recording.*
  - Why architecture matters: Because deep sleep dominates early cycles and REM expands late, cutting sleep short doesn't trim every stage evenly.
  - Source line: Source: Physiology, Sleep Stages — StatPearls, NCBI Bookshelf (NBK526132).
- **Motion suggestion**: Morph `morph-stage-legend` from Slide 08 into the hypnogram header, then highlight Early Night (N3) followed by Late Night (REM) trend zones.
- **Fact IDs**: F004, F005

#### Slide 10 - Brain Function 1: Moving Fresh Memories Into Long-Term Storage

- **Audience move**: Wondering what those deep slow-wave stages actually accomplish -> seeing the mainstream **systems consolidation** framework transferring fragile memories from hippocampus to neocortex.
- **Relationships**: Sequential biological transfer (Daytime encoding in hippocampus -> Slow-wave reactivation during N3 -> Gradual redistribution to neocortex for durable storage).
- **Composition**: Breathing editorial split — left focal paper-cut brain cross-section (`memory_transfer_cut.png`, `no-crop`) highlighting the Night Indigo inner core radiating Sage Teal waves to the outer shell; right three numbered vertical paper tabs explaining **Systems Consolidation** with an honest epistemic badge noting this is a broadly accepted review framework rather than a single experiment's percentage.
- **Title**: During slow-wave sleep, fresh memories migrate to long-term storage
- **Core message**: Under the mainstream **systems consolidation** model, slow-wave sleep reactivates newly encoded memories so they gradually shift from temporary hippocampal traces into durable neocortical networks.
- **Content**:
  - Claim badge: MAINSTREAM FRAMEWORK (REVIEW SYNTHESIS)
  - Stage 1 — Daytime Encoding: New experiences are rapidly logged as fragile traces in the **hippocampus** (*short-term memory hub*).
  - Stage 2 — Slow-Wave Reactivation: During deep slow-wave sleep, those newly encoded neural patterns replay and reactivate.
  - Stage 3 — Neocortical Transfer: Over repeated sleep cycles, representations gradually redistribute to the **neocortex** (*long-term cortical storage*).
  - Epistemic note: This is a widely supported synthesis framework (Rasch & Born, 2013), describing a multi-stage biological process rather than a single trial metric.
  - Source line: Source: Rasch & Born, "About Sleep's Role in Memory," Physiological Reviews (2013).
- **Images**: `images/memory_transfer_cut.png` (isolated layered paper-cut brain cross-section on left, `no-crop`).
- **Motion suggestion**: Step sequentially through Stages 1 -> 2 -> 3 beside the tactile brain-transfer illustration.
- **Fact IDs**: F010

#### Slide 11 - Edge of Knowledge: The "Brain Washing" Debate

- **Audience move**: Assuming the popular "sleep washes toxins out of the brain" headline is settled human fact -> recognizing an active, unresolved scientific controversy based on conflicting mouse studies.
- **Relationships**: Direct contrast between two peer-reviewed mouse studies (Xie et al. 2013 *Science* vs. Miao et al. 2024 *Nature Neuroscience*) bridged by shared species boundary and open frontier synthesis.
- **Composition**: Balanced courtroom split on two tactile raised white paper sheets divided by a central `scales` icon — Left sheet (Sage Teal top strip: **2013 · Science · Xie et al.**) vs. Right sheet (Terracotta top strip: **2024 · Nature Neuroscience · Miao et al.**) — united beneath by a dark-bordered **Species & Frontier Reality Check** ribbon emphasizing both are **mouse experiments**.
- **Title**: Does sleep "wash" the brain? Scientists still actively disagree
- **Core message**: A landmark 2013 mouse study found faster clearance during sleep, while a 2024 mouse study found slower clearance — proving "brain washing" is an active scientific debate, not settled human consensus.
- **Content**:
  - Claim badge: ACTIVE SCIENTIFIC DEBATE
  - Left Study — **Xie et al., *Science* (2013)** [Mice]: During sleep and anesthesia, cortical interstitial space expanded by **>60%** (~14% awake -> 23–24%), and **β-amyloid clearance roughly doubled** compared with wakefulness.
  - Right Study — **Miao et al., *Nature Neuroscience* (2024)** [Male Mice]: Clearance of fluorescent tracer molecules **significantly decreased** during sleep and anesthesia — explicitly challenging waste clearance as sleep's core function.
  - Shared Scientific Boundary: **Both studies are mouse experiments** using different tracers and imaging methods. Translating either headline into "how much toxin the human brain washes each night" outruns current evidence.
  - Source line: Sources: Xie et al., Science (2013, PMC3880190); Miao et al., Nature Neuroscience (2024, s41593-024-01638-y).
- **Motion suggestion**: Present the 2013 clearance result first, then reveal the 2024 counter-finding and the bottom mouse-model boundary ribbon.
- **Fact IDs**: F008, F009

### Part 4: Real-World Stakes, Myths & What Holds True

#### Slide 12 - Why It Matters: Road Safety & Long-Term Health Toll

- **Audience move**: Viewing sleep science as academic curiosity -> feeling the concrete immediate safety toll and chronic disease risks documented when adults routinely sleep under 7 hours.
- **Relationships**: Split contrast between acute road-safety evidence (NHTSA 2017 crash/injury/death toll + underestimation warning) and chronic medical risk cluster (AASM/SRS 2015 & CDC).
- **Composition**: Asymmetric two-zone layout — Left tall Deep Night Indigo cut-paper monolith highlighting the three NHTSA 2017 figures (`~91,000` crashes, `~50,000` injuries, `795` deaths) with an inline amber-bordered underestimation caveat; Right warm cream paper panel arranging the six AASM/SRS & CDC chronic <7 h health risks into crisp paired icon-and-label rows.
- **Title**: Chronic sleep debt compounds health risks and costs lives on the road
- **Core message**: Regularly sleeping under 7 hours raises long-term cardiometabolic and mental-health risks — and drowsy driving causes tens of thousands of U.S. crashes every year.
- **Content**:
  - Claim badge: SETTLED EPIDEMIOLOGY & SAFETY DATA
  - Left Zone — **Immediate Toll: U.S. Drowsy Driving (NHTSA, 2017)**:
    - **~91,000** police-reported crashes
    - **~50,000** people injured
    - **795** lives lost
    - Explicit Caveat: *NHTSA notes police-report figures alone underestimate the true scale of drowsy driving.*
  - Right Zone — **Chronic <7 h Adult Risks (AASM/SRS 2015 & CDC)**:
    - Type 2 diabetes & metabolic disruption
    - Weight gain & obesity
    - Hypertension (high blood pressure)
    - Heart disease & stroke
    - Depression
    - Increased risk of death (all-cause mortality)
  - Source line: Sources: NHTSA Drowsy Driving (2017); AASM & SRS Consensus Statement (2015); CDC About Sleep.
- **Motion suggestion**: Reveal the immediate NHTSA road-safety monolith and its underestimation caveat first, then step in the chronic medical risk rows.
- **Fact IDs**: F001, F011, F016

#### Slide 13 - Common Misconceptions Tested Against Lab Evidence

- **Audience move**: Relying on comforting folklore ("I'll catch up Sunday" or "I only need 5 hours") -> seeing calmly why both intuition traps fail under controlled testing.
- **Relationships**: Direct row-by-row contrast between two widely held beliefs, why each feels believable, and what controlled lab/genetic evidence actually demonstrates.
- **Composition**: Dominant crisp white native semantic table (`p13-myths-evidence-table`, `ppt-master.semantic-table.v2`, 4 columns × 2 rich body rows with warm paper borders and color-coded status markers) anchored above a calm bottom synthesis slip ("Why the mistake is natural — and why biology doesn't bend to willpower").
- **Title**: Two comforting sleep myths fail when tested in the lab
- **Core message**: Controlled studies show weekend catch-up sleep fails to stop metabolic disruption, and true natural short sleepers rely on an exceedingly rare genetic mutation — not self-training.
- **Content**:
  - Claim badge: COMMON MISCONCEPTIONS VS. EVIDENCE
  - Table (`p13-myths-evidence-table`):
    - Columns: `Common Myth` | `Why It Feels True` | `What Controlled Evidence Shows` | `Source`
    - Row 1: `"Weekend catch-up erases weekday sleep debt"` | Sleeping late on weekends briefly eases subjective fatigue | Under repeated weekday restriction + weekend recovery, weekend sleep **failed to prevent metabolic dysregulation** — muscle & liver insulin sensitivity ended **worse** than continuous short sleep | Depner et al., *Current Biology* (2019)
    - Row 2: `"I trained myself to thrive on 5 hours"` | Caffeine and routine mask perceived drowsiness | Natural short sleepers (~6 h vs ~8 h) carry a **rare DEC2 point mutation (P384R)** that lifts inhibition on wake-promoting **orexin** — biologically real, but far too rare to train | UCSF / Fu Lab (2018)
  - Bottom takeaway note: Feeling less sleepy after coffee or a Sunday lie-in does not mean metabolism or genetics have adapted.
  - Source line: Sources: Depner et al., Current Biology (2019); UCSF News / Ying-Hui Fu Lab (2018).
- **Visualization**: `p13-myths-evidence-table` (`table/comparison_matrix`, native semantic table `ppt-master.semantic-table.v2`).
- **Native-ready**: `p13-myths-evidence-table=yes`
- **Motion suggestion**: Present the myth-vs-evidence table cleanly, then reveal the bottom takeaway slip.
- **Fact IDs**: F013, F014

#### Slide 14 - Edge of Knowledge: What Science Agrees On vs. What's Open

- **Audience move**: Leaving with a blurred impression that every claim has equal certainty -> walking away with an explicit four-tier epistemic map distinguishing consensus, models, rarities, and debates.
- **Relationships**: Ordered four-tier epistemic classification (`Settled Consensus` -> `Mainstream Model` -> `Rare Genetic Exception` -> `Active Debate`) mapping every major claim of the deck to its honest confidence level.
- **Composition**: Full-width refined white paper sheet carrying the four-row native semantic table (`p14-certainty-map-table`, `ppt-master.semantic-table.v2`) with distinct color-coded Tier pills on column 1 (Sage Teal, Night Indigo, Solar Amber, Terracotta) and crisp plain-language interpretation rules in column 3.
- **Title**: Knowing what science agrees on — and where certainty stops
- **Core message**: Good science communication separates reliable public-health consensus from evolving biological models, rare genetic exceptions, and live experimental debates.
- **Content**:
  - Claim badge: EPISTEMIC MAP · FULL TALK SYNTHESIS
  - Table (`p14-certainty-map-table`):
    - Columns: `Certainty Tier` | `Claims in This Talk` | `How to Read & Use It`
    - Row 1 — **Settled Consensus** | 7+ hr adult floor; age-scaled ranges; 4 stages & 90–110 min cycles; ~5-hr caffeine half-life; SCN–melatonin clock; drowsy-driving toll | Solid baseline for everyday sleep habits and public-health policy (AASM/SRS, NHLBI, CDC, StatPearls, NIGMS, NHTSA)
    - Row 2 — **Mainstream Model** | Two-Process Model (S + C); adenosine as sleep-pressure mediator; sleep-driven systems memory consolidation | Best working explanatory frameworks — powerful maps, not complete single-molecule laws (Borbély 2016; Basheer 2004; Rasch & Born 2013)
    - Row 3 — **Rare Exception** | `DEC2` (P384R) natural short sleepers averaging ~6 hrs/night via orexin disinhibition | Genuine genetic phenotype, yet far too rare to generalize into training advice (UCSF)
    - Row 4 — **Active Debate** | Whether sleep accelerates or reduces brain metabolic waste clearance | Conflicting mouse results (*Science* 2013 vs *Nature Neuroscience* 2024) — keep an open mind pending further human research
  - Source line: Sources: Synthesizes F001–F016 across NIH (NHLBI, NIGMS), CDC, NHTSA, AASM/SRS, StatPearls, UCSF & peer-reviewed journals.
- **Visualization**: `p14-certainty-map-table` (`table/record_table`, native semantic table `ppt-master.semantic-table.v2`).
- **Native-ready**: `p14-certainty-map-table=yes`
- **Motion suggestion**: Fade cleanly into the certainty map without flashy distractions, letting the four epistemic tiers speak clearly.
- **Fact IDs**: F001, F002, F003, F004, F005, F006, F007, F008, F009, F010, F011, F012, F013, F014, F015, F016

#### Slide 15 - Closing Return: Tonight, a Third of Your Life Goes Back to Work

- **Audience move**: Returning to the ordinary act of going to bed tonight -> seeing bedtime differently as two biological engines handing the brain over to structured work, with real sources to explore further.
- **Relationships**: Return callback to Slide 01's night-to-dawn motif paired with three concrete takeaways and a quiet curated reading list ("Going Further").
- **Composition**: Calm asymmetric closing canvas — left vertical cropped editorial window reusing `cover_sleep_night.jpg` (`adaptive`) anchoring the opening return; right generous warm ivory field carrying three clear takeaway slips (Consensus Floor, Both Engines, Honest Science) above a quiet horizontal **Going Further** source strip.
- **Closing impact**: Binding takeaway — "Protect the 7+ hour adult floor, respect both biological engines (daylight timing + caffeine's 5-hour tail), and keep settled consensus distinct from active brain-clearance debates." Composition is a Reference.
- **Title**: Tonight, a third of your life goes back to work
- **Core message**: Sleep is not lost hours — it is an active two-engine biological cycle worth protecting, and a frontier worth watching with honest scientific curiosity.
- **Content**:
  - Kicker: RETURNING TO FAMILIAR GROUND
  - Takeaway 1 (Sage Teal) — **Protect the 7+ Hour Floor**: Adult consensus (AASM/SRS, CDC) links 7+ regular hours to cardiovascular, metabolic, mental, and road safety.
  - Takeaway 2 (Night Indigo & Solar Amber) — **Work With Both Engines**: Morning/daytime light anchors Process C (SCN & melatonin), while respecting caffeine's ~5-hour half-life stops hidden Process S debt.
  - Takeaway 3 (Terracotta) — **Keep Consensus & Debate Apart**: Memory consolidation and two-process timing stand on strong foundations; brain waste clearance remains an active research frontier.
  - Going Further (Real, Reachable Sources):
    - NIH / NHLBI — *How Much Sleep Is Enough?* (`nhlbi.nih.gov`)
    - NIH / NIGMS — *Circadian Rhythms Fact Sheet* (`nigms.nih.gov`)
    - U.S. CDC — *Adults Sleep Facts & Stats* (`cdc.gov/sleep`) · NHTSA *Drowsy Driving* (`nhtsa.gov`)
    - Primary Reviews — Borbély et al. (*J Sleep Res* 2016); Rasch & Born (*Physiol Rev* 2013); Xie (*Science* 2013) & Miao (*Nat Neurosci* 2024)
- **Images**: `images/cover_sleep_night.jpg` (cropped left editorial window echoing Slide 01).
- **Fact IDs**: F001, F002, F006, F012, F015

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/` (`notes/total.md` split into per-slide `notes/NN_*.md` in Step 7.1)
- **Content**: Grounded strictly in the final authored SVGs and F001–F016; no unverified claims or outside statistics; every technical term introduced conversationally after its plain-language intuition; explicit vocal signposting of schematic figures, analogy breaking points, U.S.-only data scopes, mouse-model boundaries, and police-report underestimation caveats.
- **Total duration**: 15–18 minutes (~60–75 seconds per slide)
- **Notes style**: Warm, patient, conversational public-science lecture — speaking directly to curious adults without jargon or condescension, bridging smoothly from slide to slide.
- **Presentation purpose**: Explain why humans spend roughly a third of life asleep by walking from familiar daily experience through the two-process biological engine, overnight sleep architecture, memory consolidation vs. active brain-clearance debate, real-world safety/health stakes, and evidence-tested misconceptions.
