<!-- ppt-master-schema: design-spec/v1 -->
# How Color Works: 90-Minute Hands-On Workshop - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | How Color Works: 90-Minute Hands-On Workshop |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 14 |
| Primary Language | en-US |
| Target Audience | Designers, developers, marketers, and product builders who make weekly color choices in interfaces, presentations, and print without formal color-science training |
| Communication Intent | Teach the practical mechanics of color—from light physics and retinal physiology to perceptual color spaces, simultaneous contrast, color-vision deficiency, and WCAG contrast engineering—through worked optical demonstrations and two hands-on studio exercises so participants can diagnose and build accessible palettes unaided |
| Desired Audience Outcome | Participants can distinguish physical laws from design conventions, explain why relative luminance governs legibility, audit and fix low-contrast or CVD-failing interfaces, extract structured color weight from visual specimens, and apply 60-30-10 and WCAG 2.1/2.2 thresholds in daily work |
| Core Message / Ask / Action | Color is not pigment magic—it is light interpreted by three retinal cones, shifted by surrounding context, and governed by measurable luminance and accessibility rules rather than fixed color-wheel formulas |
| Delivery Context | Primary: 90-minute presenter-led interactive hands-on workshop projected on a 16:9 screen with live optical illusions and two timed studio labs; Secondary: self-contained post-workshop field reference and self-study deck |
| Artifact Afterlife | Post-workshop studio reference guide and reusable audit toolkit with live verification links (WebAIM, W3C WCAG Quick Reference, Coblis, ColorBrewer 2.0, Adobe Color, UCL CVRL) |
| Reading Mode | balanced |
| Content Strategy | Balanced — organize researched color-science facts into a clear four-module workshop arc with live optical proofs and two guided labs while keeping every wavelength, prevalence rate, luminance coefficient, and WCAG threshold strictly grounded in the source research pair |
| Design Style | Quiet Optical-Lab Workshop Grid — custom instructional mode paired with a Swiss-minimal + editorial visual system on warm neutral optical paper (`#FAF8F4` / `#F0EDE6`) so saturated pixels appear solely inside color specimens, optical proofs, and data encodings |
| AI Image Acquisition Path | api |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction for full workshop facilitator notes with timing cues and audience interaction prompts |
| Custom Animations | enabled — explicit user instruction for pedagogical stepwise reveals on illusions and studio exercises plus deterministic cross-slide Morph continuity |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-13 |

- **Template Application**: Apply the installed `workshop-teaching` Style workspace (`design_spec.style.workshop-teaching.md`) as the deck's pedagogical direction—sequencing learning objective, minimum concept anchor, worked optical demonstration, timed guided practice, reference cards, and objective-mirrored takeaways—with explicit claim discipline separating physical law, standard, and design convention, and visually unmistakable studio-lab frames on Exercise 1 (P09) and Exercise 2 (P12). Keep pages flat free-design and calibrate the visual system to optical neutrality (`#FAF8F4` / `#F0EDE6` warm paper, charcoal `#1D2024` ink, muted warm-gray rules) rather than pastel sketchnote fills so every saturated hue belongs strictly to the color phenomena being taught.

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 56 px left/right, 44 px top, 40 px bottom |
| Content Area | 1168 × 636 (x: 56..1224, y: 44..680) |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional
- **Mode Behavior**: Builds on `instructional` under the `workshop-teaching` pedagogical arc: state what participants will master, establish the minimum physical or perceptual mechanism needed to act, prove it with a worked optical specimen or real data, hand it over in two distinct timed exercises, and close with an actionable toolkit while explicitly separating physical fact, accessibility standard, and historical design convention.
- **Visual style**: custom
- **Visual Style References**: swiss-minimal, editorial
- **Visual Style Behavior**: Combines `swiss-minimal` modular grid precision, hairline rules, and architectural negative space with `editorial` specimen typography, margin kickers, and structured reference columns on strictly neutral warm studio paper (`#FAF8F4` / `#F0EDE6`); saturated color appears exclusively inside optical diagrams, live contrast specimens, data charts, and artwork studies, while exercise slides shift into a crisp studio-lab frame with an explicit timing header and numbered task zone.
- **Theme**: Quiet Optical-Lab Workshop Grid — intentional optical-neutrality calibration where the slide chrome stays achromatic warm-paper and charcoal so the audience's eye evaluates every chromatic demonstration without ambient color bias. Cross-page motif: a crisp 1 px hairline optical registration rule paired with a calibrated modular slide-tag kicker (`MODULE 01 · PHYSICS`, `STUDIO LAB 01 · 10 MIN`) that echoes a laboratory specimen plate across all 14 slides.
- **Tone**: Calm, curious, studio-practical, and scientifically honest—demystifying color mechanics without jargon or preaching.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | `#FAF8F4` | Primary quiet warm-paper studio field calibrated for optical neutrality |
| Secondary background | `#F0EDE6` | Subtle recessed specimen tray, sidebar rail, and studio-lab workbench surface |
| Primary | `#1D2024` | Deep charcoal ink for titles, architectural rules, primary borders, and high-contrast structure |
| Accent | `#2563EB` | Optical cobalt accent reserved for studio-lab badges, active indicators, and functional teaching callouts |
| Secondary accent | `#D9532F` | Vermilion studio signal reserved for highlight pointers, contrast-failure cues, and paired comparisons |
| Body text | `#1D2024` | High-contrast body copy (>15:1 on `#FAF8F4`) |
| Secondary text | `#575C66` | Captions, axis labels, source citations, and muted annotations (>6.3:1 on `#FAF8F4`) |
| Divider | `#D8D2C5` | Crisp hairline rules, grid rails, and specimen framing strokes |
| Surface | `#FFFFFF` | Elevated optical specimen cards, print-paper plates, and native table cells |
| Grid | `#E8E3D8` | Hairline chart gridlines and quiet architectural table borders |
| Positive | `#1F7A4D` | Verified pass states (paired with checkmark icon and explicit PASS label) |
| Warning | `#B45309` | Caution or convention flags (paired with explicit label) |
| Negative | `#B91C1C` | Failure states in WCAG/CVD audits (paired with alert icon and explicit FAIL label) |

*Design Direction Selection Note (Delegated Stage 2)*: Three distinct directions were authored against the installed `workshop-teaching` Style—(0) **Optical-Lab Studio Grid** (`swiss-minimal` + `editorial`, `Cambria` + `Segoe UI` + `Consolas`, `tabler-outline`), (1) **Bauhaus Sketchbook Workshop** (`sketch-notes`, `Segoe UI` concord + `Consolas`, `phosphor-duotone`), and (2) **Data-Journalism Optical Field Guide** (`data-journalism` + `swiss-minimal`, `Trebuchet MS` + `Calibri` + `Consolas`, `tabler-outline`). Direction 0 was selected because simultaneous-contrast and WCAG luminance demonstrations require an optically neutral studio field (`#FAF8F4` / `#F0EDE6`) with razor-sharp alignment and serif/sans/mono specimen typography rather than pastel doodle fills or dense financial multi-columns.

### AI Image Strategy

- **Image Rendering**: custom
- **Image Rendering References**: minimalist-swiss, editorial
- **Visual**: Precision optical-studio diagrams and minimalist physical apparatus plates on neutral warm paper or transparent grounds, paired with authentic museum artwork photography.
- **Mood**: Calm, tactile Bauhaus-meets-optics laboratory manual—crisp studio illumination, architectural stillness, zero decorative noise so chromatic behavior reads unambiguously.
- **Image Rendering Behavior**: Synthesizes `minimalist-swiss` geometric clarity, crisp optical alignments, and generous negative space with `editorial` paper-and-glass studio materiality and restrained flat shading; optical specimens display accurate spectral colors against strictly neutral warm off-white `#FAF8F4` or transparent plates, with uniform charcoal `#1D2024` structural outlines where diagrammatic and zero synthetic text or numbers inside generated pixels.

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Editorial specimen serif with lining figures | Cambria | — | serif |
| Body | Neutral humanist UI sans-serif | Segoe UI | — | sans-serif |
| Display | Architectural serif for cover and hero numerals | Cambria | — | serif |
| Code | Technical monospace for HEX, nm, ratios, and lab tags | Consolas | — | monospace |

- **Title stack**: `Cambria, serif`
- **Body stack**: `Segoe UI, sans-serif`
- **Display stack**: `Cambria, serif`
- **Code stack**: `Consolas, monospace`
- **Role rationale**: `Display` shares `Cambria` for cover headlines and oversized studio figures with lining numerals; `Code` adds `Consolas` as a recurring monospace companion (explicitly recommended by `workshop-teaching` §V) for exact wavelengths, HEX values, WCAG ratios, and lab-module tags.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Cover title | 64 |
| Display | 48 |
| Title | 34 |
| Subtitle | 24 |
| Lead | 22 |
| Body | 20 |
| Label | 16 |
| Annotation | 14 |
| Footnote | 13 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: Left-to-right and top-to-bottom laboratory specimen reading—module kicker and clear action/concept title anchor the top edge, followed by a dominant optical specimen, native chart, or interactive lab stage paired with concise structured interpretation and an explicit claim-type or source footer.
- **Composition tendency**: Modular asymmetric splits (60/40, 55/45, full-width optical strip over split breakdown) anchored by 1 px warm-gray hairlines rather than repetitive boxed card grids; breathing optical illusion slides strip chrome to the minimum so the phenomenon dominates the canvas.
- **Cross-page continuity**: Consistent top-left uppercase monospace module kicker + subtle hairline rule (`#D8D2C5`), bottom-right slide index (`01 / 14`), fixed semantic color meanings (`#1F7A4D` + check = pass, `#B91C1C` + alert = fail, `#2563EB` = lab action), and three deterministic Morph continuity anchors across P03→P04, P06→P07, and P11→P12.
- **Spacing posture**: Variable by page rhythm—spacious architectural openness on `anchor` and `breathing` slides (cover, roadmap, simultaneous contrast, toolkit), crisp modular alignment on `dense` science and reference slides, and unmistakable dual-zone task/specimen framing on both studio lab slides.
- **Spacing anchors**: page margin `56` px, block gap `24` px, column gutter `28` px, corner radius `6` px, body leading `28` px (1.4× body).

## VI. Icon Usage Specification

- **Primary bundled library**: `tabler-outline`
- **Stroke Width**: `2`

| Icon Path | Suitable Scenarios |
| --- | --- |
| `tabler-outline/prism-light` | Optical dispersion, light physics, visible spectrum |
| `tabler-outline/sun` | Radiant light, additive illumination, wavelength source |
| `tabler-outline/eye` | Retinal perception, human cone vision, visual inspection |
| `tabler-outline/eye-off` | Color-vision deficiency, inaccessible contrast, perceptual blindness |
| `tabler-outline/device-desktop` | Digital screens, RGB additive display emission |
| `tabler-outline/printer` | Physical print, CMYK subtractive ink absorption |
| `tabler-outline/layers-intersect` | Mixing overlap, additive/subtractive color synthesis |
| `tabler-outline/adjustments` | Color-space axes (HSL, CIELAB, OKLCH), luminance tuning |
| `tabler-outline/contrast-2` | Simultaneous contrast, luminance separation, WCAG contrast |
| `tabler-outline/palette` | Color harmony, extracted artwork swatches, palette architecture |
| `tabler-outline/color-swatch` | Swatch specimens, 60-30-10 ratios, studio reference cards |
| `tabler-outline/flask` | Hands-on studio lab exercises and live optical experiments |
| `tabler-outline/clock` | Workshop timing cues and timed exercise indicators |
| `tabler-outline/accessible` | WCAG 2.1/2.2 accessibility conformance and inclusive UI |
| `tabler-outline/scale` | Visual weight, proportional balance, measurement standards |
| `tabler-outline/ruler-2` | Calibrated wavelength scales, perceptual uniformity, ratios |
| `tabler-outline/circle-check` | Passing WCAG ratios, verified accessible choices, safe coding |
| `tabler-outline/alert-triangle` | Contrast failures, rainbow-map distortion, CVD traps |
| `tabler-outline/bulb` | Key studio insight, mental-model takeaway, facilitator cue |
| `tabler-outline/book` | Further reading, standards documentation, primary research |
| `tabler-outline/tools` | Practical verification utilities and post-workshop toolkit |
| `tabler-outline/external-link` | Live external reference tool links on closing slide |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P04 | chart | column_chart | Compare Bowmaker & Dartnall (1980) mean photopigment peak absorbance wavelengths across S (420 nm), M (534 nm), and L (563 nm) retinal cones |
| P05 | table | comparison_matrix | Compare Additive RGB, Subtractive CMYK, and Perceptual HSL/OKLCH models across base state, primaries, mixing direction, and primary medium |
| P06 | chart | column_chart | Prove non-uniform perceived luminance across six pure hues at identical HSL L=50% using WCAG relative luminance weights |
| P10 | chart | horizontal_bar_chart | Display worldwide red-green CVD prevalence split across male subtypes (5% deuteranomaly, 1% deuteranopia, 1% protanomaly, 1% protanopia) and women (0.5%) |
| P11 | table | record_table | Present exact WCAG 2.1/2.2 Level AA and AAA contrast ratio thresholds across SC 1.4.3, SC 1.4.6, and SC 1.4.11 |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cover_prism_optics.jpg` | 1920×1080 | 16:9 | Cover visual hook depicting physical light dispersion through a minimalist glass prism on warm neutral paper | Hero scene | Editorial full-canvas warm-paper studio plate with optical prism and spectral beam weighted on the right half, leaving clean quiet paper on the left for typography | adaptive | ai | Generated | Minimalist triangular optical glass prism resting on a calm warm off-white paper studio surface (#FAF8F4), splitting a single crisp incident white light ray into a calibrated spectral rainbow band fanning to the right with clean optical precision, generous empty warm-paper negative space across the left half, studio flat-lay photography meets Swiss architectural minimalism, zero text or markings | none | hero_page |
| `optical_eye_diagram.png` | 953×672 | 1.42:1 | Clean cross-section optical diagram of a human eye showing light rays focusing onto the retinal fovea beside the S/M/L peak chart | Supporting diagram | Transparent floating studio diagram plate aligned cleanly beside the native S/M/L cone wavelength bar chart | no-crop | ai | Generated | Minimalist Swiss-editorial anatomical cross-section diagram of a human eye in clean side profile on a solid transparent background, crisp deep-charcoal ink lines (#1D2024), subtle frosted glass cornea and lens refracting three fine spectral light rays (cobalt blue, emerald green, vermilion red) onto the small back retinal fovea, clean modern laboratory manual aesthetic, zero text, zero numbers, zero arrows or labels | none | local |
| `hokusai_great_wave.jpg` | 1600×1094 | 1.46:1 | Authentic public-domain woodblock print specimen for live 5-color palette extraction and visual-weight analysis on Slide 08 | Documentary artwork | Crisp museum-framed complete woodblock print specimen above an aligned 5-swatch pixel-extracted proportional weight bar | no-crop | web | Sourced | Katsushika Hokusai, Under the Wave off Kanagawa (The Great Wave), c. 1830-32, Metropolitan Museum of Art Open Access CC0 polychrome woodblock print, complete uncropped composition with Prussian blue waves, boats, foam, and Mount Fuji | none | local |
| `studio_color_deck_plate.png` | 686×626 | 1.10:1 | Minimalist optical studio swatch deck and charcoal loupe cutout anchoring the closing Workshop Toolkit slide | Supporting object | Clean transparent floating studio object plate paired beside the three takeaway pillars and live verification toolkit | no-crop | ai | Generated | Minimalist overhead studio photograph of a sleek fanned swatch deck showing neutral warm-paper cards and calibrated primary color chips resting beside a matte charcoal optical loupe on a pure transparent background, crisp soft studio illumination, Swiss design-lab aesthetic, zero text, zero numbers, zero logos | none | local |

## IX. Content Outline

### Part 1: Opening & Light Physics

#### Slide 01 - Cover: How Color Works

- **Audience move**: Curious practitioner picking colors intuitively → focused workshop participant ready to examine color as measurable optics and perception
- **Relationships**: Title, subtitle, and optical prism light-refraction hook unify as one cohesive opening statement paired with workshop session metadata
- **Cover impact**: Binding hook — physical white light dispersing through a minimalist optical prism on neutral studio paper proves color begins as light wavelength, not pigment magic. Composition Reference: left-anchored Cambria display title and workshop metadata over the quiet warm-paper left field of the prism plate, with the refracted spectrum opening cleanly to the right.
- **Title**: How Color Works
- **Core message**: A 90-minute hands-on studio workshop moving from light physics and retinal cones to perceptual illusions, CVD-safe palettes, and WCAG contrast engineering.
- **Content**:
  - Kicker: `OPTICAL-LAB WORKSHOP · 90 MINUTES · HANDS-ON`
  - Title: How Color Works
  - Subtitle: From Light Physics & Retinal Cones to Accessible, High-Craft Palettes
  - Metadata strip: 4 Core Modules · 2 Timed Studio Labs · Live Optical Proofs · Verified Audit Toolkit
- **Images**: `cover_prism_optics.jpg` (hero visual anchor on warm neutral paper; left quiet field carries typography cleanly)

#### Slide 02 - Workshop Roadmap & Warm-Up

- **Audience move**: Unoriented attendee → oriented learner who knows the four-step learning path, timing, and diagnostic warm-up question
- **Relationships**: Four sequential modules (`order`: 01 Physics & Eye → 02 Models & Context → 03 CVD & WCAG → 04 System & Toolkit) linked to two timed practice labs (`membership`), paired with one warm-up reflection prompt (`contrast` between intuition and measurement)
- **Composition**: Reference — horizontal four-stage architectural studio timeline across the upper working field with module durations and lab markers, anchored below by a full-width quiet warm-gray Warm-Up Poll strip.
- **Title**: Four Modules from Light Physics to Accessible Palettes
- **Core message**: By the end of 90 minutes, you will diagnose and repair real interface palettes using physics, perception, and WCAG math instead of guesswork.
- **Content**:
  - Learning objective callout: Diagnose broken palettes, pass WCAG AA/AAA, and build CVD-safe color hierarchies unaided.
  - Module 01 (20 min) — Light & Eyes: Visible spectrum bounds (~380–700 nm) and trichromatic S/M/L cone physiology.
  - Module 02 (20 min + Lab 1) — Models & Context: RGB vs. CMYK, HSL luminance pitfalls, simultaneous contrast, and Hokusai weight study.
  - Module 03 (30 min + Lab 2) — Inclusive Engineering: Red-green CVD prevalence, dual coding, WCAG 2.1/2.2 ratios, and live UI audit.
  - Module 04 (20 min) — Shipping Rules: 60-30-10 allocation, perceptually uniform ramps, and your 6-tool verification kit.
  - Warm-Up Prompt (3 min): Think of the last color you shipped—did you pick it by eye, by brand rule, or after checking luminance contrast?
- **Motion suggestion**: Progressive reveal of the four sequential modules from left to right, then warm-up prompt entrance.

#### Slide 03 - Visible Spectrum & Light Physics

- **Audience move**: Thinks "380–700 nm" is a rigid wall and color lives inside objects → understands visible light is a soft biological sensitivity band along electromagnetic wavelengths
- **Relationships**: Continuous visible wavelength spectrum (`order` 380 nm violet → 700 nm red flanked by UV and IR zones) contrasted with four textbook boundary definitions (`contrast`: physics facts vs. rounded textbook cutoffs)
- **Composition**: Reference — full-width calibrated optical spectrum ruler as the dominant studio centerpiece with soft tapered UV/IR edges, followed below by a two-column split comparing textbook boundary ranges on the left and a Claim Discipline callout (`FACT vs. CONVENTION`) on the right.
- **Title**: Visible Light Is a Soft Band Around 380–700 nm
- **Core message**: Color begins as electromagnetic wavelength—violet near 380 nm to red near 700 nm—but retinal sensitivity fades gradually at both ends rather than stopping at a sharp wall.
- **Content**:
  - Calibrated Optical Spectrum Strip: UV (<380 nm, invisible) → Violet (~380–450 nm) → Blue (~450–495 nm) → Green (~495–570 nm) → Yellow (~570–590 nm) → Orange (~590–620 nm) → Red (~620–700 nm) → Infrared (>700 nm, invisible), drawn with softly feathered ends.
  - Textbook Range Comparison (Physics Factbook): NASA Science (~380–700 nm), common physics variants (380–750 nm, 400–700 nm, 380–780 nm)—differences reflect where each source rounds a gradual biological roll-off.
  - Claim Discipline: Physical fact = light travels in continuous wavelengths; Convention = the rounded 380–700 nm cutoff cited in introductory charts.
- **Fact IDs**: F001, F002
- **Motion suggestion**: Calibrated spectral ruler serves as a Morph source candidate (`morph-spectrum-bar`) transitioning into the cone wavelength context on Slide 04.

#### Slide 04 - Human Eye: S, M, and L Retinal Cones

- **Audience move**: Assumes the eye sees every wavelength directly like a spectrometer → understands trichromatic vision compresses the whole spectrum into three overlapping cone signals (420, 534, 563 nm)
- **Relationships**: Anatomical light path into the fovea (`link`: light → lens → fovea) paired with quantitative peak wavelength comparison across three cone classes (`order` S 420 nm < M 534 nm < L 563 nm) and photoreceptor scale (`contrast`: ~6M cones vs. ~120M rods)
- **Composition**: Reference — left 44% pairs the transparent optical eye cross-section diagram with the ~6M cones vs. ~120M rods (~5%) fovea callout; right 56% showcases the calibrated native column chart of S/M/L peak absorbance wavelengths with direct annotation highlighting the tight 29 nm M–L spacing.
- **Title**: Three Retinal Cone Types Compress Light Into Trichromatic Vision
- **Core message**: Cones make up just ~5% of retinal photoreceptors (~6M cones vs. ~120M rods), yet their peak sensitivities at 420, 534, and 563 nm build every hue we see—and the tight 29 nm M–L gap sets up red-green CVD.
- **Content**:
  - Trichromatic Architecture: S (short-wavelength), M (medium-wavelength), and L (long-wavelength) cones concentrated in the central fovea for fine detail and color.
  - Photoreceptor Ratio: ~6 million cones vs. ~120 million rods (~5% of total photoreceptors).
  - Native Chart Data (Bowmaker & Dartnall, 1980, *J. Physiol.* 298): S-Cone peak ~420 nm, M-Cone peak ~534 nm, L-Cone peak ~563 nm (only 29 nm separating M and L).
  - Provenance Note: Full continuous spectral curves live in the Stockman & Sharpe (2000) CVRL / CIE 2° cone fundamentals dataset; this chart plots only the three cited peak wavelengths.
- **Visualization**: `cone-peak-wavelengths` (`chart/column_chart`): 3 vertical bars comparing mean photopigment peak absorbance in nanometers — S-Cone `420`, M-Cone `534`, L-Cone `563`
- **Native-ready**: `cone-peak-wavelengths=yes`
- **Images**: `optical_eye_diagram.png` (transparent-ground eye optical diagram)
- **Fact IDs**: F003, F004, F005, F006
- **Motion suggestion**: Morph destination (`morph-spectrum-bar`) shrinks the Slide 03 spectral strip into a compact wavelength header bar above the S/M/L peak chart; chart and fovea callout reveal sequentially.

### Part 2: Color Models, Perception & Visual Weight

#### Slide 05 - Additive RGB vs. Subtractive CMYK

- **Audience move**: Confused why vibrant RGB screen colors turn muddy in CMYK print → grasps that additive light and subtractive ink start from opposite grounds and are exact complements
- **Relationships**: Direct opposition and complement pairing (`contrast` and `link`: Additive RGB light from black ↔ Subtractive CMY pigment from white; R↔C, G↔M, B↔Y) structured alongside a multi-model comparison grid (`membership`)
- **Composition**: Reference — upper half displays twin side-by-side optical lab plates (dark-ground Additive RGB overlapping circles on left vs. crisp white-paper Subtractive CMY overlapping circles on right, linked by a complement bridge `R↔C · G↔M · B↔Y`); lower half presents the clean native comparison matrix across RGB, CMYK, and Perceptual spaces.
- **Title**: Screens Add Light from Black; Print Subtracts Light from White
- **Core message**: Additive RGB primaries and subtractive CMY primaries are exact complements of each other—each additive primary is a subtractive secondary mixture, explaining screen-to-print gamut shifts.
- **Content**:
  - Additive Plate (Screens, Phones, Projectors): Starts from black (no light); adds Red + Green + Blue light → full intensity produces White.
  - Subtractive Plate (Inkjet, Offset, Laser Print): Starts from white paper (reflected light); adds Cyan + Magenta + Yellow inks that absorb wavelengths → more ink yields darker tones (plus Black `K` ink for crisp darks).
  - Complement Bridge: Red ↔ Cyan · Green ↔ Magenta · Blue ↔ Yellow.
  - Native Semantic Comparison Matrix (3 models × 4 criteria): Model (`RGB Additive`, `CMYK Subtractive`, `HSL / OKLCH Perceptual`) × Starting Field, Primary Channels, Mixing Direction, Primary Medium.
- **Visualization**: `color-systems-matrix` (`table/comparison_matrix`): 3 rows × 4 columns comparing RGB, CMYK, and Perceptual Models
- **Native-ready**: `color-systems-matrix=yes`
- **Fact IDs**: F007, F008, F009, F010
- **Motion suggestion**: Reveal Additive RGB plate first, then Subtractive CMY plate and complement bridge, then the comparison matrix.

#### Slide 06 - Perceptual Color Spaces: Why HSL Fails Uniformity

- **Audience move**: Trusts HSL's `L=50%` slider to produce equally legible colors → sees mathematically and visually that green dominates perceived luminance while blue collapses, justifying perceptual spaces like Munsell, CIELAB, and OKLCH
- **Relationships**: Cause-and-effect link (`link`: sRGB relative luminance formula weights → dramatic 12.8× brightness gap at identical HSL L=50%) contrasted across six pure hues (`order` Yellow > Cyan > Green > Magenta > Red > Blue) and linked to perceptual space alternatives (`contrast`: cylindrical HSL vs. uniform Munsell/CIELAB/OKLCH)
- **Composition**: Reference — left 58% anchors the calibrated native column chart showing WCAG Relative Luminance (`%`) of six pure hues all set to identical HSL `S=100%, L=50%` (Yellow 92.8% down to Blue 7.2%); right 42% pairs the native Office Math relative luminance equation with concise guidance on why designers switch to Munsell, CIELAB, or OKLCH for predictable lightness.
- **Title**: Identical HSL Lightness Hides a 12.8× Brightness Gap
- **Core message**: HSL places yellow and blue at the exact same `L=50%`, yet WCAG relative luminance weights green nearly 10× heavier than blue—making yellow 12.8× brighter and proving legibility rides on luminance, not hue.
- **Content**:
  - HSL Geometry (W3C CSS Color 4): Hue angle 0–360° (Red 0°, Green 120°, Blue 240°), Saturation 0–100%, Lightness 0% black / 50% pure tone / 100% white.
  - Native Chart Proof (computed directly from WCAG sRGB luminance F012 at HSL S=100%, L=50%): Yellow `#FFFF00` `92.8%`, Cyan `#00FFFF` `78.7%`, Green `#00FF00` `71.5%`, Magenta `#FF00FF` `28.5%`, Red `#FF0000` `21.3%`, Blue `#0000FF` `7.2%`.
  - Relative Luminance Equation (WCAG 2.1): `L = 0.2126R + 0.7152G + 0.0722B` (gamma-linearized sRGB).
  - Practical Takeaway: Two colors can differ wildly in hue and still fail legibility if their luminance matches; perceptual spaces (Munsell, CIELAB, OKLCH in CSS Color 4) align equal numerical steps with equal human brightness.
- **Mathematical content**: `L = 0.2126R + 0.7152G + 0.0722B`
- **Visualization**: `hsl-luminance-disparity` (`chart/column_chart`): 6 vertical bars plotting exact WCAG relative luminance (%) of pure primary/secondary hues at HSL L=50% — Yellow `92.8`, Cyan `78.7`, Green `71.5`, Magenta `28.5`, Red `21.3`, Blue `7.2`
- **Native-ready**: `hsl-luminance-disparity=yes`
- **Fact IDs**: F010, F011, F012, F025
- **Motion suggestion**: Swatch specimen marker (`morph-specimen-swatch`) acts as Morph source candidate transitioning into the Simultaneous Contrast proof stage on Slide 07.

#### Slide 07 - Simultaneous Contrast: Live Optical Illusion

- **Audience move**: Believes a fixed HEX code looks identical wherever it sits → experiences firsthand that identical mid-gray squares shift dramatically in apparent brightness and warmth depending on their surround
- **Relationships**: Direct paired optical proof (`contrast`: identical `#8A857C` center squares inside dark charcoal `#1D2024` vs. pale warm paper `#EAE6DC` surrounds, resolved by a single continuous `#8A857C` proof bridge; plus warm/cool hue-shift pair on cobalt vs. amber grounds)
- **Composition**: Reference — uncluttered breathing studio gallery layout occupying 65% of the slide with two large side-by-side optical surround plates and identical center squares, a click-revealed continuous proof bar spanning between both centers, and a compact lower band showing secondary hue-shift induction plus the Bauhaus/contextual takeaway.
- **Title**: Your Eye Never Reads a Hex Code in Isolation—Only Its Contrast
- **Core message**: Both center squares are pixel-identical `#8A857C`, yet the dark surround pushes the left square luminous and the pale surround pulls the right square dark—proving context shifts every palette choice.
- **Content**:
  - Live Experiment A (Value Induction): Left surround `#1D2024` vs. Right surround `#EAE6DC`, each containing an identical `#8A857C` center square. Facilitator prompt: "Which center square is lighter?" → Click reveal: continuous `#8A857C` proof bridge connecting both squares seamlessly.
  - Live Experiment B (Chromatic Induction): Identical neutral warm-gray `#948F86` bars over Optical Cobalt `#1D4ED8` (appears warmer/amber-tinted) vs. Warm Amber `#D97706` (appears cooler/slate-tinted).
  - Studio Takeaway (Itten / Hard & Sivik): Never approve a swatch floating on white—always inspect colors inside their real neighboring surfaces and dark/light theme surrounds.
- **Fact IDs**: F024, F026
- **Motion suggestion**: Morph destination (`morph-specimen-swatch`) opens the optical proof stage; facilitator click reveals the `#8A857C` connecting proof bridge (`simultaneous-proof-bridge`) after audience voting, followed by Experiment B.

#### Slide 08 - Palette Harmony & Visual Weight: Specimen Study

- **Audience move**: Treats complementary/triadic wheel rules as scientific laws → recognizes harmony wheels as historical teaching conventions and learns to extract real palettes by proportion and value weight
- **Relationships**: Contrast between historical convention and contextual perception (`contrast`: Itten 1961 wheel vs. Munsell & Hard/Sivik 2001) grounded in a worked artwork extraction (`parent` → `membership`: Hokusai *The Great Wave* decomposed into 5 pixel-measured swatches and proportional weight shares)
- **Composition**: Reference — left 56% frames Hokusai's complete uncropped *The Great Wave* woodblock print above a full-width 5-swatch pixel-extracted proportional weight bar with exact HEX values; right 44% separates `CONVENTION (Itten / Munsell)` from `WORKED EXTRACTION` lessons in crisp editorial hierarchy.
- **Title**: Harmony Wheels Are Conventions—Proportion and Value Carry Real Works
- **Core message**: Itten's complementary and triadic wheels are useful Bauhaus teaching heuristics, not physical laws; masterful palettes work through disciplined area weight and luminance contrast, as seen in Hokusai's *The Great Wave*.
- **Content**:
  - Specimen Artwork: Katsushika Hokusai, *Under the Wave off Kanagawa* ("The Great Wave"), c. 1830–32, Edo period, The Metropolitan Museum of Art (Open Access CC0, 2017).
  - Pixel-Measured 5-Swatch Extraction Bar: Five exact dominant HEX colors and measured area percentages derived directly from the specimen image pixels (dominant warm paper/sky neutral, deep Prussian blue, mid indigo-slate, muted tan boat/horizon, dark ink contour).
  - Claim Discipline (`CONVENTION` vs. `FACT`): Johannes Itten's 12-hue wheel (*The Art of Color*, 1961; 1920s Bauhaus) catalogued contrasts as teaching conventions; Albert Munsell's perceptual system produces different complements; Hard & Sivik (2001) argue fixed harmony formulas cannot govern millions of distinguishable colors.
  - Practical Extraction Method: Sample the quiet dominant ground first (~50–60%), then structural midtones, then one dark anchor and one bright highlight.
- **Images**: `hokusai_great_wave.jpg` (authentic public-domain specimen from Wikimedia Commons / Met CC0 with visible inline attribution credit)
- **Fact IDs**: F024, F025, F026, F029, F030
- **Motion suggestion**: Reveal artwork first, then reveal the 5-swatch pixel-extracted proportion bar beneath it, then right-side Claim Discipline synthesis.

#### Slide 09 - Workshop Exercise 1: Diagnose & Fix a Broken Palette

- **Audience move**: Passive observer of color theory → active studio practitioner applying luminance, perceptual ordering, and hierarchy to repair a failing chart/slide specimen
- **Relationships**: Structured practice workflow (`order`: 1 Inspect broken specimen → 2 Name 3 root causes → 3 Compare against target fix) structured as a direct before-and-after comparison (`contrast`: rainbow/low-contrast failure vs. perceptually ordered accessible repair)
- **Composition**: Reference — visually distinct Workshop Lab frame with top architectural cobalt studio-lab banner (`STUDIO LAB 01 · 10 MIN · PAIRS`), left half showing the live "Broken Dashboard Specimen" with three deliberate defects (rainbow ordered scale, pale yellow label on cream, red/green-only status dots), and right half showing the numbered 3-step prompt above a click-revealed "Target Studio Fix" panel.
- **Title**: Lab 1 · Diagnose and Repair a Failing Dashboard Palette
- **Core message**: In 10 minutes with a partner, spot why this stakeholder palette fails physics and perception—and replace it with a single-hue luminance ramp, high-contrast labels, and dual-coded status cues.
- **Content**:
  - Lab Header: `STUDIO LAB 01 · 10 MIN · WORK IN PAIRS`
  - Broken Specimen (Scenario Demo): (1) Rainbow heatmap bar encoding 0→100% revenue growth (false yellow luminance spike at 60%), (2) Yellow `#EAB308` KPI note on `#FAF8F4` paper (~1.8:1 contrast fail), (3) Red `#DC2626` vs. Green `#16A34A` dots with no shape or text labels.
  - Your 3 Tasks: 1. Flag which chart encoding creates false visual bands (Borland & Taylor 2007). 2. Measure which text fails luminance separation (WCAG SC 1.4.3). 3. Propose a CVD-safe replacement palette and verify the hierarchy.
  - Facilitator Debrief / Click-Reveal Fix: (1) Replace rainbow with perceptually monotonic sequential ramp (Crameri et al. 2020); (2) Darken text to deep ink `#1D2024` or high-contrast accent (≥4.5:1); (3) Pair blue/orange hue shift with checkmark/warning icons and explicit labels.
- **Fact IDs**: F011, F027, F028
- **Data class: scenario**: Broken dashboard specimen revenue ramp (0–100%) and demo defect pairings are illustrative workshop exercise scenarios.
- **Motion suggestion**: Display lab header, broken specimen, and 3 tasks immediately for the 10-minute work window; facilitator click reveals the Target Studio Fix panel (`lab1-solution-reveal`) during debrief.

### Part 3: Accessibility & Inclusive Engineering

#### Slide 10 - Color Vision Deficiency (CVD)

- **Audience move**: Assumes color blindness is rare and only means "seeing in black and white" → understands ~8% of men have inherited red-green shifts (5% deuteranomaly alone) and adopts dual-coding by default
- **Relationships**: Quantitative population prevalence breakdown (`order` across CVD subtypes in men and women) linked to a concrete before/after design simulation (`contrast`: red/green failure under deuteranopia vs. safe dual-coded blue/vermilion + shape + text)
- **Composition**: Reference — left 54% carries the calibrated native horizontal bar chart of worldwide red-green CVD prevalence by subtype (men 5% / 1% / 1% / 1% = 8% total; women 0.5%) plus the rare tritan/achromatopsia footnote; right 46% displays a two-tier pure-vector Safe-Coding Simulation Lab comparing red/green collapse vs. accessible blue/vermilion + icons + labels.
- **Title**: 1 in 12 Men Have Red-Green CVD—Never Encode Meaning by Hue Alone
- **Core message**: Because M and L cones overlap closely, inherited red-green deficiency affects ~8% of men (~1 in 12) and ~0.5% of women (~1 in 200)—making redundant shape, luminance, and label cues mandatory.
- **Content**:
  - Headline Stat (NEI/NIH & Colour Blind Awareness): ~1 in 12 men (8%, rising to 10–11% in some Northern European populations) and ~1 in 200 women (0.5%) have red-green CVD; blue-yellow (tritan) and total color blindness (achromatopsia) are far rarer (~1 in 30,000–50,000).
  - Native Chart Data (Worldwide Red-Green Prevalence %): Deuteranomaly (Men) `5.0%`, Deuteranopia (Men) `1.0%`, Protanomaly (Men) `1.0%`, Protanopia (Men) `1.0%`, All Red-Green (Women) `0.5%`.
  - Safe-Coding Simulation Proof: Top strip (Fails CVD) shows red `#DC2626` vs. green `#16A34A` collapsing into nearly identical olive-brown tones under deuteranopia; Bottom strip (Passes CVD) pairs luminance-separated Cobalt `#2563EB` + Vermilion `#D9532F` with distinct circle/triangle markers and explicit text tags (`PASS` / `RISK`).
- **Visualization**: `cvd-prevalence-chart` (`chart/horizontal_bar_chart`): 5 horizontal bars showing worldwide red-green CVD prevalence (%) — Deuteranomaly (Men) `5.0`, Deuteranopia (Men) `1.0`, Protanomaly (Men) `1.0`, Protanopia (Men) `1.0`, Red-Green (Women) `0.5`
- **Native-ready**: `cvd-prevalence-chart=yes`
- **Fact IDs**: F020, F021, F022, F023
- **Motion suggestion**: Reveal prevalence chart first, then reveal the deuteranopia failure simulation, then reveal the dual-coded accessible fix.

#### Slide 11 - WCAG Contrast Engineering

- **Audience move**: Guesses whether text "looks readable enough" → applies exact WCAG 2.1/2.2 contrast math, strict non-rounding rules, and AA/AAA thresholds across text and UI graphics
- **Relationships**: Exact mathematical definition (`link`: contrast ratio formula → strict non-rounding threshold check) mapped onto a structured compliance lookup table (`membership`: SC 1.4.3, SC 1.4.6, SC 1.4.11) and verified live swatch specimens (`order`: 2.6:1 FAIL → 4.6:1 AA → 15.6:1 AAA)
- **Composition**: Reference — top-left hosts the native Office Math WCAG contrast formula and no-rounding rule (`4.499:1` fails `4.5:1`), top-right renders three live mathematically verified contrast swatch specimens on `#FAF8F4` (`2.61:1 FAIL`, `4.60:1 AA`, `15.59:1 AAA`), and the lower 58% presents the crisp native WCAG 2.1/2.2 Reference Table for post-workshop lookup.
- **Title**: WCAG Contrast Rules Measure Luminance Ratios, Not Taste
- **Core message**: Contrast runs from 1:1 to 21:1 via `(L1 + 0.05) / (L2 + 0.05)` with zero rounding up—4.5:1 is the AA floor for normal text, 3:1 covers large text and UI graphics, and 7:1 defines AAA.
- **Content**:
  - Formula & Strict Rule: `CR = (L1 + 0.05) / (L2 + 0.05)` (1:1 to 21:1); never round up—a computed `4.499:1` fails a `4.5:1` AA threshold.
  - Verified Live Swatch Specimens (exact contrast measured against `#FAF8F4`): `#9A9A9A` = `2.61:1` (FAIL), `#71717A` = `4.60:1` (AA Normal Pass), `#1D2024` = `15.59:1` (AAA Pass).
  - Native Semantic Reference Table (5 rows × 5 columns):
    - `SC 1.4.3` | Normal text (<18pt / <14pt bold) | `Level AA` | `≥ 4.5 : 1` | Body copy, buttons, form labels
    - `SC 1.4.3` | Large text (≥18pt or ≥14pt bold) | `Level AA` | `≥ 3.0 : 1` | Headings (~24px reg / ~18.5px bold)
    - `SC 1.4.11` | Non-text UI & graphics | `Level AA` | `≥ 3.0 : 1` | Icons, input borders, focus rings, chart lines
    - `SC 1.4.6` | Normal text (enhanced) | `Level AAA` | `≥ 7.0 : 1` | Long-form reading & low-vision comfort
    - `SC 1.4.6` | Large text (enhanced) | `Level AAA` | `≥ 4.5 : 1` | High-contrast display & signage headers
- **Mathematical content**: `\text{CR} = \frac{L_1 + 0.05}{L_2 + 0.05}`
- **Visualization**: `wcag-reference-table` (`table/record_table`): 5 rows × 5 columns WCAG 2.1/2.2 contrast threshold lookup table
- **Native-ready**: `wcag-reference-table=yes`
- **Fact IDs**: F013, F014, F015, F016, F017, F018, F019
- **Motion suggestion**: Live WCAG pass/fail badge strip (`morph-wcag-badge`) serves as Morph source candidate transitioning into the Live UI Audit Lab on Slide 12.

#### Slide 12 - Workshop Exercise 2: Accessible UI Audit

- **Audience move**: Knows WCAG numbers in the abstract → actively audits a realistic UI card, identifies 4 concrete contrast and CVD failures, and verifies the repaired values
- **Relationships**: Direct structured comparison (`contrast`: Before Failing UI Card with 4 measured defects vs. After Accessible UI Card meeting AA/AAA and CVD safety) linked by numbered defect tags (`link`: tags 1–4 mapping defects directly to their WCAG criteria)
- **Composition**: Reference — visually distinct Workshop Lab frame with top architectural cobalt studio-lab banner (`STUDIO LAB 02 · 12 MIN · AUDIT & REPAIR`), left half displaying an enlarged realistic interactive-style UI form/metric card with 4 numbered callout pins (`1` pale input border, `2` washed-out placeholder text, `3` low-contrast teal button text, `4` red/green-only status dot), and right half showing the 4-item audit prompt plus click-revealed Repaired Accessible Card with verified ratios.
- **Title**: Lab 2 · Audit and Fix Four Accessibility Bugs in a Live UI Card
- **Core message**: Spot all four WCAG and CVD violations on this product widget in 12 minutes—then verify every fix hits ≥3:1 for UI chrome, ≥4.5:1 for body text, and zero hue-only status encoding.
- **Content**:
  - Lab Header: `STUDIO LAB 02 · 12 MIN · INDIVIDUAL AUDIT + GROUP DEBRIEF`
  - Left — Failing UI Card Specimen (4 numbered pins, exact ratios against `#FFFFFF` card):
    - Pin 1: Input border `#D1D5DB` on `#FFFFFF` = `1.48:1` (Fails SC 1.4.11 ≥3:1)
    - Pin 2: Helper caption `#A1A1AA` on `#FFFFFF` = `2.58:1` (Fails SC 1.4.3 ≥4.5:1)
    - Pin 3: White text on bright cyan button `#06B6D4` = `2.53:1` (Fails SC 1.4.3 ≥4.5:1)
    - Pin 4: Bare red `#DC2626` / green `#16A34A` dots with no shape or label (Fails CVD & color-alone)
  - Right — Click-Reveal Repaired Accessible Card:
    - Fix 1: Darkened border `#737882` on `#FFFFFF` = `4.46:1` (Passes SC 1.4.11 ≥3:1)
    - Fix 2: Charcoal secondary caption `#575C66` on `#FFFFFF` = `6.66:1` (Passes AA ≥4.5:1)
    - Fix 3: Optical cobalt button `#1D4ED8` with `#FFFFFF` text = `6.70:1` (Passes AA ≥4.5:1)
    - Fix 4: Dual-coded badges (`#1F7A4D` + check `PASS`, `#B91C1C` + alert `ACTION`) legible in grayscale and CVD
- **Fact IDs**: F013, F018, F019, F021
- **Data class: scenario**: Mock SaaS UI card and its four before/after defect hex pairings are constructed workshop audit scenarios whose contrast ratios are mathematically computed using the exact F012/F019 WCAG formula.
- **Motion suggestion**: Morph destination (`morph-wcag-badge`) enters the Lab 2 audit frame; failing card and audit prompts stay visible for the 12-minute lab; facilitator click reveals the Repaired Accessible Card (`lab2-repaired-card`) during debrief.

### Part 4: Production Systems & Closing Toolkit

#### Slide 13 - 60-30-10 & Semantic Color Rules

- **Audience move**: Still wonders how to assemble colors across a full deck or product systematically → leaves with a repeatable 60-30-10 spatial discipline, perceptually uniform data-ramp standard, and four shipping checks
- **Relationships**: Hierarchical area allocation (`parent` → `membership`: 60% quiet canvas / 30% structural surface / 10% semantic accent) paired with a side-by-side data-scale proof (`contrast`: misleading rainbow scale vs. perceptually uniform sequential scale) and four parallel shipping rules (`order`)
- **Composition**: Reference — top architectural proportional band visualizing the 60% / 30% / 10% spatial split directly in true scale, middle comparison rail contrasting a broken rainbow bar against a perceptually uniform single-hue sequential scale (citing Borland & Taylor 2007 and Crameri et al. 2020), and bottom four-column shipping checklist.
- **Title**: Ship Reliable Palettes with 60-30-10 Proportion and Uniform Ramps
- **Core message**: Keep 90% of every canvas calm and neutral so your 10% semantic accents actually signal meaning—and never use rainbow scales for ordered data where luminance jumps distort truth.
- **Content**:
  - 60-30-10 Studio Heuristic (Convention, not physics): 60% quiet dominant canvas (`#FAF8F4`), 30% structural mid-surface & dark ink framing (`#F0EDE6` + `#1D2024`), 10% functional semantic signal (`#2563EB` / `#D9532F` / pass-fail states).
  - Data Scale Proof (Borland & Taylor 2007; Crameri, Shephard & Heron 2020, *Nature Communications*): Rainbow maps lack perceptual ordering, create false luminance bands, and break under CVD → switch to perceptually uniform sequential or diverging scientific colour maps.
  - Four Pre-Ship Checks: (1) Test in grayscale—does hierarchy survive on luminance alone? (2) Run WCAG contrast—4.5:1 normal, 3:1 large & UI? (3) Simulate deuteranopia—are states dual-coded? (4) Check surround context—does dark/light surface shift your accent?
- **Fact IDs**: F011, F013, F018, F027, F028
- **Data class: scenario**: 60-30-10 proportion percentages represent a widely taught studio layout heuristic (explicitly labeled as convention, not a physical constant).
- **Motion suggestion**: Reveal 60-30-10 proportional bar first, then rainbow-vs-uniform ramp comparison, then the 4 pre-ship rules.

#### Slide 14 - Workshop Toolkit & Key Takeaways

- **Audience move**: Finished learning concepts → equipped to verify every future color decision independently with three durable mental models and six bookmarked free tools
- **Relationships**: Three synthesized workshop takeaways (`membership`, mirroring Modules 1–4) paired with six categorized external verification utilities (`link` via live hyperlinks to primary web tools and databases) and a calm studio object visual anchor
- **Closing impact**: Binding takeaway — "Let luminance carry legibility, let context guide testing, and measure contrast instead of trusting your eye," anchored by six clickable studio tools participants can open immediately. Composition Reference: left 36% pairs the three bold takeaway pillars with the floating studio color-deck plate; right 64% presents a clean 2×3 architectural directory of six hyperlinked verification tools with concise use-case notes.
- **Title**: Your Color Studio Toolkit & Three Rules to Keep
- **Core message**: Take three physics-and-perception habits back to your team tomorrow—and bookmark six free, authoritative tools to measure every palette before it ships.
- **Content**:
  - Three Durable Takeaways:
    1. **Luminance carries legibility** — Test value before hue; WCAG ratios measure luminance, not aesthetic preference.
    2. **Context overrides hex codes** — Check every swatch inside its real surround and simulate red-green CVD.
    3. **Separate fact from convention** — Physics and WCAG thresholds bind; wheels and 60-30-10 are flexible studio heuristics.
  - Six Verified Free Tools (Live Hyperlinks):
    - **WebAIM Contrast Checker** — Compute exact WCAG AA/AAA text contrast ratios instantly (`https://webaim.org/resources/contrastchecker/`)
    - **W3C WCAG 2.2 Quick Reference** — Filterable official guide to every contrast and accessibility criterion (`https://www.w3.org/WAI/WCAG22/quickref/`)
    - **Coblis CVD Simulator** — Preview images and UI screens under deuteranopia, protanopia, and tritanopia (`https://www.color-blindness.com/coblis-color-blindness-simulator/`)
    - **ColorBrewer 2.0** — Choose perceptually uniform, CVD-safe sequential and diverging data ramps (`https://colorbrewer2.org/`)
    - **Adobe Color** — Build, extract, and test rule-based harmony palettes and contrast pairings (`https://color.adobe.com`)
    - **UCL CVRL Database** — Download primary Stockman & Sharpe (2000) cone fundamentals and CIE tables (`http://www.cvrl.org/`)
- **Hyperlinks**:
  - WebAIM Contrast Checker → `https://webaim.org/resources/contrastchecker/`
  - W3C WCAG 2.2 Quick Reference → `https://www.w3.org/WAI/WCAG22/quickref/`
  - Coblis CVD Simulator → `https://www.color-blindness.com/coblis-color-blindness-simulator/`
  - ColorBrewer 2.0 → `https://colorbrewer2.org/`
  - Adobe Color → `https://color.adobe.com`
  - UCL CVRL Database → `http://www.cvrl.org/`
- **Images**: `studio_color_deck_plate.png` (transparent-ground optical studio swatch fan and loupe)
- **Fact IDs**: F031, F032, F033, F034, F035, F036
- **Motion suggestion**: Reveal the three takeaway pillars, then the six-tool verification directory.

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/` (`notes/total.md` split into `notes/01_*.md` … `notes/14_*.md`)
- **Content**: Grounded in each slide's finalized SVG visual elements and cited sources; include explicit workshop timing cues (summing to 90 minutes), live facilitator scripts, audience polling prompts (especially on Slide 02 warm-up, Slide 07 simultaneous-contrast reveal, Slide 09 Lab 1 debrief, and Slide 12 Lab 2 debrief), click-animation timing markers, and clean module transitions.
- **Total duration**: 90 minutes (hands-on interactive workshop including two timed labs)
- **Notes style**: Interactive workshop facilitator guide — clear, encouraging, practically paced, anticipating participant questions and explicitly naming where simplifications end.
- **Presentation purpose**: Teach the practical mechanics of color—from light physics and retinal physiology to perceptual color spaces, simultaneous contrast, color-vision deficiency, and WCAG contrast engineering—through worked optical demonstrations and two hands-on studio exercises so participants can diagnose and build accessible palettes unaided.
