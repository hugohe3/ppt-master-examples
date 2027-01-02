<!-- ppt-master-schema: design-spec/v1 -->
# How Color Works: 90-Minute Hands-On Workshop - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | How Color Works: 90-Minute Hands-On Workshop |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 14 |
| Primary Language | en-US |
| Target Audience | Working designers, developers, and marketers who choose colors weekly but want grounded visual mechanics |
| Communication Intent | Teach color from physical light and human physiology through perceptual contrast, harmony conventions, accessibility standards, and hands-on palette repair |
| Desired Audience Outcome | Learners can diagnose failing contrast and CVD barriers, distinguish physical law from design convention, and build accessible palettes from real references |
| Core Message / Ask / Action | Color is a biological and contextual signal, not paint on a static wheel — let luminance hierarchy lead, test for CVD and WCAG, and treat harmony rules as conventions |
| Delivery Context | 90-minute live facilitator-led hands-on workshop with two timed 15-minute studio labs, also serving as a post-session reference deck |
| Artifact Afterlife | Reusable practitioner reference deck with clickable free tools, WCAG quick-reference card, and lab answer reveals |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Template Application | Adopt the installed `workshop-teaching` Style workspace (`templates/design_spec.style.workshop-teaching.md`) as a flat Style-scope guide: one concept or exercise per slide, explicit distinction between physical law / biology / standard / convention / simplification, visually distinct timed Studio Lab pages (`P09` & `P12`) keeping instructions and starting specimens together, side-by-side before/after common-mistake comparisons, and scannable reference cards |
| Template Reuse Scope | style |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Required Coverage | Visible spectrum (~380–700 nm soft edges) and S/M/L cones (420/534/563 nm); additive RGB vs subtractive CMY and HSL vs WCAG relative luminance (`0.2126R+0.7152G+0.0722B`); simultaneous contrast live reveal, RYB vs RGB harmony conventions with intact Hokusai palette extraction, CVD prevalence (8% men / 0.5% women), WCAG 2.1/2.2 thresholds, two timed cobalt-accented Studio Labs with click-reveals, rainbow vs scientific colormaps, and 6 live tool links |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style

- **Mode**: instructional
- **Visual style**: custom
- **Visual Style References**: swiss-minimal, editorial, data-journalism, sketch-notes
- **Visual Style Behavior**: Quiet optical-lab workshop grid on warm unbleached paper with strict achromatic slide chrome (charcoal ink, stone rules, recessed paper plinths) so saturated color appears exclusively inside optical physics demos, perceptual illusions, data specimens, CVD simulations, and artwork; reserve one quiet structural cobalt accent strictly for the two timed Studio Lab workbench slides (`P09` & `P12`), lab timer badges, and primary active links, following `workshop-teaching` functional callout and exercise-distinction discipline without ornamental clutter.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | `#FAF8F4` | Primary quiet optical-lab warm paper canvas |
| Secondary background | `#F0EDE6` | Recessed specimen plinths, reference bands, and neutral medallions |
| Primary | `#1D2024` | Deep charcoal ink for titles, primary structure, and axes |
| Accent | `#1E40AF` | Quiet structural cobalt reserved exclusively for Studio Lab workbenches (`P09`, `P12`), lab badges, and active links |
| Secondary accent | `#4B5563` | Neutral slate steel for secondary structural marks and neutral chart comparisons |
| Body text | `#1D2024` | High-contrast primary copy (15.42:1 on `#FAF8F4`) |
| Secondary text | `#525860` | Captions, axis labels, source attributions, and claim tags (6.77:1 on `#FAF8F4`) |
| Divider | `#D8D2C5` | Muted warm-stone hairline grid rules and borders |

## IV. Typography System

- **Title stack**: 'Space Grotesk', sans-serif
- **Display stack**: 'Space Grotesk', sans-serif
- **Body stack**: 'Inter', sans-serif
- **Code stack**: 'IBM Plex Mono', monospace

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 18 |
| Title | 34 |
| Subtitle | 20 |
| Display | 56 |
| Metric | 30 |
| Data | 17 |
| Annotation | 15 |
| Code | 15 |
| Footer | 12 |

## V. Layout Principles

- **Ambient Chrome Achromatic Discipline (binding)**: Keep ambient chrome (canvas, headers, rules, card mounts, footers) strictly within the achromatic warm-paper/charcoal/stone palette (`#FAF8F4`, `#F0EDE6`, `#1D2024`, `#525860`, `#D8D2C5`), introducing structural cobalt (`#1E40AF`) exclusively on Studio Lab workbenches (`P09`, `P12`), lab badges, and active link indicators. Saturated hues appear only inside teaching specimens, illusions, physics diagrams, data charts, CVD simulations, and artwork.
- **Fine-Art Integrity (binding)**: Display Katsushika Hokusai's *Under the Wave off Kanagawa* (`hokusai_great_wave.jpg`) intact (`no-crop`, `preserveAspectRatio="xMidYMid meet"`) inside a rectangular museum mount with zero decorative clipping and full calligraphy cartouche preserved.
- **Workshop Exercise Distinction (binding)**: Make timed Studio Lab slides (`P09`, `P12`) visually unmistakable from teaching slides through a top cobalt workbench ribbon, explicit timer badge, task instructions, starting broken specimen, and click-reveal repair panel on the same page.

### Layout Suggestions (Reference)

- Vary visual rhythm across the 14 slides: full-bleed prism cover (`P01`), solid chevron timeline roadmap (`P02`), wide optical spectrometer (`P03`), anatomical cutaway + native chart split (`P04`), side-by-side physics chambers + comparison table (`P05`), formula + luminance chart + grayscale proof strip (`P06`), spacious museum-stage illusion (`P07`), RYB/RGB theory + intact museum print & extracted swatches (`P08`), cobalt Studio Lab 1 workbench (`P09`), CVD chart + visual simulation (`P10`), formula + high-density WCAG lookup card (`P11`), cobalt Studio Lab 2 audit workbench (`P12`), 3-row colormap degradation proof (`P13`), and restrained `B527` circular-medallion closing toolkit (`P14`).

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| `tabler-outline/eye` | Vision, perception, and retinal cones |
| `tabler-outline/sun` | Light, wavelength, and luminance |
| `tabler-outline/palette` | Color models, harmony, and swatch systems |
| `tabler-outline/flask` | Timed Studio Lab workbench |
| `tabler-outline/checklist` | Audit checklist and success criteria |
| `tabler-outline/alert-triangle` | Failing contrast, CVD hazard, or caveat |
| `tabler-outline/check` | Passing WCAG or repaired state |
| `tabler-outline/link` | Reference link or cross-slide jump |
| `tabler-outline/compass` | Color wheel and historical convention |
| `tabler-outline/contrast` | Contrast ratio and grayscale check |
| `tabler-outline/book` | Research citation and primary source |
| `tabler-outline/layers-union` | Additive and subtractive overlap |
| `tabler-outline/clock` | Workshop timing and lab duration |
| `tabler-outline/tool` | Practical utility and simulator |
| `tabler-outline/chart-bar` | Data visualization and prevalence |
| `tabler-outline/shield-check` | Accessibility standard compliance |
| `tabler-outline/external-link` | Live external tool URL |
| `tabler-outline/microscope` | Optical measurement and physiology |
| `tabler-outline/target-arrow` | Learning objective and outcome |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 04 | chart | `chart/column_chart` | S/M/L human cone peak absorbance wavelengths (420, 534, 563 nm) |
| Slide 05 | table | `table/comparison_matrix` | Additive (RGB light) vs Subtractive (CMY pigment) mixing matrix |
| Slide 06 | chart | `chart/horizontal_bar_chart` | WCAG relative luminance L of 6 pure hues at identical HSL L=50% |
| Slide 10 | chart | `chart/horizontal_bar_chart` | Red-green CVD prevalence breakdown among men (5% / 1% / 1% / 1%) |
| Slide 11 | table | `table/record_table` | WCAG 2.1/2.2 contrast threshold quick-reference lookup card |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| `cover_prism_optics.jpg` | Minimalist glass prism dispersing white light into a clean spectrum on warm cream paper | adaptive | user | Existing |
| `optical_eye_diagram.png` | Clean anatomical cross-section of the human eye with RGB rays converging on foveal cones | no-crop | user | Existing |
| `hokusai_great_wave.jpg` | Katsushika Hokusai, *Under the Wave off Kanagawa* (c. 1830-32, Met Museum Open Access CC0) | no-crop | user | Existing |
| `studio_color_deck_plate.png` | Neutral and chromatic swatch fan deck beside a black optical loupe on transparent ground | no-crop | user | Existing |

## IX. Content Outline

### Part 1: Opening & Optics Foundation (Minutes 00–20)

#### Slide 01 - How Color Works: 90-Minute Hands-On Workshop

- **Audience move**: Shift from viewing color as arbitrary artistic taste to treating it as a measurable physical and perceptual craft.
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: Full-bleed physical glass prism dispersing light across warm cream studio paper, pairing monumental Swiss-lab typography in the quiet left half with real spectral optics on the right.
- **Composition**: Full-bleed `cover_prism_optics.jpg` with zero fake card overlay; left-aligned monumental display title, subtitle, and 4-act 90-minute workshop index anchored cleanly in the open left cream margin, letting the glass prism and refracted rainbow beam lead the right third untouched.
- **Title**: How Color Works
- **Core message**: A 90-minute hands-on workshop turning light physics, human vision, and WCAG accessibility into reliable everyday color decisions.
- **Content**: Subtitle: "A 90-Minute Hands-On Workshop for Designers, Developers, and Marketers"; four-act workshop strip: 01 Optics & Retina (00-20m) · 02 Luminance & Harmony (20-45m) · 03 CVD & WCAG Audit (45-70m) · 04 Data Maps & Toolkit (70-90m); includes two timed Studio Labs and live perceptual proofs.
- **Images (binding)**: `cover_prism_optics.jpg`

#### Slide 02 - Workshop Outcomes & 90-Minute Roadmap

- **Audience move**: Establish observable learning outcomes, session timing, and the claim-discipline tags before any theory begins.
- **Relationships**: Four ordered workshop acts (sequence: 01 Physics -> 02 Perception -> 03 Accessibility -> 04 Practice) linked to two timed Studio Labs (Lab 1 at min 40, Lab 2 at min 65) and four parallel claim categories (Law, Biology, Standard, Convention).
- **Rhythm**: anchor
- **Composition**: Left-to-right solid Office-preset `homePlate` + `chevron` 90-minute timeline spine across the upper half with clickable act jumps and cobalt lab pins, paired below with 4 measurable learner outcomes and the 4-tag Claim Discipline key (`LAW`, `BIOLOGY`, `STANDARD`, `CONVENTION`).
- **Title**: By Minute 90, You Will Build Accessible Palettes From First Principles
- **Core message**: Every rule in this workshop is labeled by what backs it — physics, biology, web standard, or historical convention.
- **Content**: Four observable learning outcomes (1. Trace light -> cones -> luminance; 2. Separate lightness contrast from hue; 3. Audit CVD & WCAG 2.1/2.2 ratios; 4. Extract & repair real palettes without rainbow soup). 90-minute timeline: Act I 00-20m Optics & Retina -> Act II 20-45m Luminance, Illusion & Harmony (+ Lab 1, 15m) -> Act III 45-70m CVD & WCAG Standards (+ Lab 2, 15m) -> Act IV 70-90m Scientific Colormaps & Free Toolkit. Four Claim Discipline tags distinguishing physical law, human physiology, W3C standard, and design convention.
- **Hyperlinks**: Act I chevron -> `#slide-3`; Act II chevron -> `#slide-6`; Act III chevron -> `#slide-10`; Act IV chevron -> `#slide-13`

#### Slide 03 - Visible Light Is a Narrow, Soft-Edged Band (~380–700 nm)

- **Audience move**: Replace the textbook myth of hard spectral boundaries with an accurate physical mental model of gradual eye sensitivity roll-off.
- **Relationships**: Continuous ordered wavelength axis from ultraviolet (<380 nm) through visible spectrum (violet ~380 nm to red ~700 nm) to infrared (>700 nm), with overlaid reference markers for S (420 nm), M (534 nm), and L (563 nm) peaks and a contrast callout comparing cited cutoff conventions.
- **Rhythm**: dense
- **Composition**: Full-width precision optical spectrometer across the center-top with soft faded spectral edges (no hard brick wall), calibrated nanometer ticks, and subtle S/M/L reference pins; three quiet physical takeaway columns below plus an explicit Simplification Note comparing NASA (380-700 nm) against broader textbook ranges (380-750, 400-700, 380-780 nm).
- **Title**: Visible Light Is a Narrow, Soft-Edged Band (~380–700 nm)
- **Core message**: "380–700 nm" is a convenient rounding — human sensitivity fades gradually at both ends, and authoritative references cite different cutoffs.
- **Content**: Visible wavelengths run roughly 380 nm (violet) to 700 nm (red) (NASA Science; Fact IDs: F001). Textbook cutoffs vary across 380-700, 380-750, 400-700, and 380-780 nm because retinal sensitivity rolls off smoothly rather than stopping at a physical wall (Physics Factbook; Fact IDs: F002). Claim tag: PHYSICAL LAW + SIMPLIFICATION NOTE.
- **Motion suggestion**: `p03-spectrum-ruler` stages a deterministic Morph handoff to `p04-spectrum-ruler` linking wavelength scale directly to retinal cone peak chart.

#### Slide 04 - Three Cone Types Sample the Spectrum — And Green/Red Overlap Heavily

- **Audience move**: Connect physical wavelengths to human trichromatic retina anatomy and reveal the biological overlap behind red-green CVD.
- **Relationships**: Optical ray path entering the eye to the fovea (anatomy) paired with three quantitative cone absorbance peak wavelengths (S 420 nm, M 534 nm, L 563 nm) emphasizing the narrow 29 nm M–L gap.
- **Rhythm**: dense
- **Composition**: Two-zone anatomical-to-data layout: intact `optical_eye_diagram.png` mounted left on a clean specimen stage with retina scale callouts (~6M cones vs ~120M rods = ~5% cones in the fovea), balanced right by a native Excel column chart of Bowmaker & Dartnall's three verified peak wavelengths plus an honest CVRL / Stockman & Sharpe (2000) data provenance note.
- **Title**: Three Cone Types Sample the Spectrum — And M/L Peaks Sit Just 29 nm Apart
- **Core message**: Human vision compresses a continuous spectrum into three cone signals (S, M, L), and the tight M/L proximity explains why red-green confusion is so common.
- **Content**: Trichromatic retina has S (short), M (medium), and L (long) cones (Fact IDs: F003). Bowmaker & Dartnall (1980) microspectrophotometry measured mean peak absorbance at ~420 nm (S), ~534 nm (M), and ~563 nm (L) — only 29 nm between M and L (Fact IDs: F004). Retina holds ~6M cones vs ~120M rods (~5% cones, concentrated in the fovea for color and fine detail; StatPearls; Fact IDs: F005). Authoritative full spectral curves live in the CIE-adopted Stockman & Sharpe (2000) 2-degree cone fundamentals at UCL CVRL (not interpolated here; Fact IDs: F006). Claim tag: BIOLOGY.
- **Images (binding)**: `optical_eye_diagram.png`
- **Native-ready**: `p04-cone-peaks-chart=yes`
- **Motion suggestion**: Deterministic Morph target `p04-spectrum-ruler` from `p03-spectrum-ruler`.

#### Slide 05 - Screens Add Light From Black; Print Subtracts Light From White

- **Audience move**: Resolve the everyday designer confusion between RGB screen color and CMY print pigment through exact complement symmetry.
- **Relationships**: Direct contrast and mutual complement mapping between Additive RGB (light from black -> white) and Subtractive CMY (pigment from white -> dark), connected by a two-way complement arrow and structured across 5 comparison criteria.
- **Rhythm**: dense
- **Composition**: Top visual specimen chamber comparing a deep optical-black RGB additive Venn field on the left against a bright paper-white CMY subtractive Venn field on the right linked by a native `leftRightArrow` complement bridge; bottom half carries a crisp native comparison matrix table across five practical dimensions.
- **Title**: Screens Add Light From Black; Print Subtracts Light From White
- **Core message**: Additive (RGB) and subtractive (CMY) systems are exact mirror complements — each system's primaries are the other's secondaries.
- **Content**: Additive mixing starts from black (no light) and combines Red, Green, and Blue light to reach white — powering every monitor, phone, and projector (Fact IDs: F007). Subtractive mixing starts from white reflected paper and layers Cyan, Magenta, and Yellow pigments that absorb wavelengths so more ink yields darker output — powering physical print (Fact IDs: F008). Each additive primary is a subtractive secondary mixture and vice versa: R↔C, G↔M, B↔Y (RMIT Colour Theory; Fact IDs: F009). Claim tag: PHYSICAL LAW.
- **Native-ready**: `p05-mixing-matrix=yes`

### Part 2: Perception, Luminance & Harmony Conventions (Minutes 20–45)

#### Slide 06 - Why Lightness — Not Hue — Carries Text Legibility

- **Audience move**: Break the habit of picking readable colors by HSL Lightness slider alone and prove why WCAG weights green 10x more than blue.
- **Relationships**: Quantitative comparison of 6 equal-HSL (L=50%) hues ranked by WCAG relative luminance, linked directly to the exact W3C luminance formula and a color-to-grayscale luminance strip.
- **Rhythm**: dense
- **Composition**: Upper-left houses the compact HSL (0-360° / 0-100% / 0-100%) note and an editable OMML block equation for WCAG relative luminance; upper-right plots a native horizontal bar chart of the 6 HSL L=50% hues (Yellow 0.928 down to Blue 0.072); bottom full-width proof strip aligns all 6 pure hues directly over their exact luminance-matched grayscale equivalents to visualize grayscale value hierarchy.
- **Title**: Why Lightness — Not Hue — Carries Text Legibility
- **Core message**: Six colors with identical HSL Lightness (50%) span a 12.8× range in real WCAG luminance because human vision weights green at 71.5% and blue at just 7.2%.
- **Content**: W3C CSS Color 4 defines HSL by Hue (0-360°: R 0°, G 120°, B 240°), Saturation (0-100%), and Lightness (0% black, 50% normal, 100% white) (Fact IDs: F010). WCAG SC 1.4.3 defines legibility purely from relative luminance with zero hue or saturation term (Fact IDs: F011). Relative luminance from gamma-linearized sRGB is L = 0.2126R + 0.7152G + 0.0722B (Fact IDs: F012). Exact L at HSL(H,100%,50%): Yellow 0.928, Cyan 0.787, Green 0.715, Magenta 0.285, Red 0.213, Blue 0.072. Vivid high-luminance hues belong on fills/graphics/dark grounds; light-ground text demands dark ink. Claim tag: STANDARD · WCAG 2.1.
- **Mathematical content**: `L = 0.2126\,R + 0.7152\,G + 0.0722\,B`
- **Native-ready**: `p06-hsl50-luminance-chart=yes`
- **Motion suggestion**: `p06-grayscale-strip` stages a deterministic Morph handoff to `p07-luminance-ruler`.

#### Slide 07 - Your Eyes Never Measure Absolute Color — Only Local Contrast

- **Audience move**: Experience firsthand that human color perception is relational, motivating context-based contrast testing rather than inspecting swatches in isolation.
- **Relationships**: Direct side-by-side optical contrast of two identical center gray patches (#8A8E94) embedded in dark (#262A30) vs light (#EFECE4) surrounds, resolved by a click-revealed proof bridge.
- **Rhythm**: breathing
- **Composition**: Spacious museum-stage optical chamber with generous negative space: two large opposing surround fields framing two mathematically identical `#8A8E94` inner squares; a centered facilitator click button (`p07-reveal-btn`) triggers an exact `#8A8E94` horizontal connecting proof bridge (`p07-proof-bridge`) across both patches, followed by a concise bottom takeaway band on testing colors against their actual adjacent ground.
- **Title**: Your Eyes Never Measure Absolute Color — Only Local Contrast
- **Core message**: Identical `#8A8E94` patches look light on charcoal and dark on warm paper — always judge value against the actual adjacent surface.
- **Content**: Live simultaneous contrast demonstration: Left outer surround `#262A30` (L=0.023) vs Right outer surround `#EFECE4` (L=0.844), both framing identical `#8A8E94` (L=0.268) inner patches. Click trigger reveals the unbroken `#8A8E94` bridge proving physical identity. Practical design rule: a brand swatch that reads well on light paper shifts dramatically in dark mode or inside tinted cards — verify contrast on the real rendered ground and check grayscale value hierarchy first. Claim tag: PERCEPTION · LIVE DEMO.
- **Motion suggestion**: Morph incoming `p07-luminance-ruler` from `p06-grayscale-strip`; interactive `trigger_shape` click on `p07-reveal-btn` reveals `p07-proof-bridge` via `entrance_wipe`.

#### Slide 08 - Harmony Rules Are Historical Conventions — Value Hierarchy Does the Work

- **Audience move**: Demystify traditional color-wheel schemes as useful teaching conventions rather than physics, then watch a complete 5-color palette extraction from a masterwork.
- **Relationships**: Contrast between RYB (Itten 1961 / Bauhaus) and RGB/Munsell wheels (convention vs physics), paired with a worked demonstration extracting 5 verified pigments and their value contrast from Hokusai's Great Wave.
- **Rhythm**: dense
- **Composition**: Left column contrasts a crisp 12-wedge RYB wheel against RGB complements (Red↔Green vs Red↔Cyan) with Itten/Munsell/Hard & Sivik evidence; right 60% displays Katsushika Hokusai's *Under the Wave off Kanagawa* intact (`no-crop`, rectangular museum mount, calligraphy preserved) above its 5 pixel-extracted pigment swatches, exact L values, and 8.63:1 Prussian-on-Washi value contrast strip.
- **Title**: Harmony Rules Are Historical Conventions — Value Does the Heavy Lifting
- **Core message**: Different wheels define different "complements"; real mastery comes from 1–2 chromatic lead hues anchored by decisive value contrast.
- **Content**: Johannes Itten's 12-hue RYB wheel (*The Art of Color*, 1961; 1920s Bauhaus) catalogued complementary/analogous/triadic schemes as teaching contrasts, not physical laws (Getty Research Institute; Fact IDs: F024). Albert Munsell divided hues into perceptually equal steps — because different spaces yield different complements, harmony schemes are model conventions (Fact IDs: F025). Hard & Sivik (2001) argue fixed harmony formulas fail as universal rules because humans distinguish millions of colors contextually (Fact IDs: F026). Worked Demo: Katsushika Hokusai, *Under the Wave off Kanagawa* (c. 1830-32, Edo period, Met Museum Open Access CC0 launched Feb 7, 2017; Fact IDs: F029, F030). Pixel-derived 5-swatch system: Prussian Deep `#293D56` (L=0.045), Indigo Mid `#3D5D74` (L=0.101), Seafoam Crest `#BECECC` (L=0.594), Boat Ochre `#E4CCA8` (L=0.625), Washi Cream `#F2E1C7` (L=0.769) — 8.63:1 deep-on-cream contrast using one dominant cool family + warm neutral paper. Claim tag: CONVENTION + WORKED DEMO.
- **Images (binding)**: `hokusai_great_wave.jpg`
- **Motion suggestion**: `p08-role-scale` stages a deterministic Morph handoff to `p09-role-scale`.

#### Slide 09 - Studio Lab 1 (15 min): Rescue a Rainbow-Soup Dashboard Palette

- **Audience move**: Apply value hierarchy and 1–2 lead-hue restraint firsthand by repairing a realistic failing multi-hue KPI dashboard.
- **Relationships**: Direct side-by-side before/after contrast between an uncontrolled RGB-soup KPI panel (failing light-ground contrast & grayscale hierarchy) and its click-revealed restrained cobalt-and-neutral repair.
- **Rhythm**: dense
- **Composition**: Distinct cobalt-ribbon Studio Lab workbench header (`LAB 01 · 15 MIN`); left half holds the 3-step participant instructions, success checklist, and the starting "Broken" rainbow-soup KPI dashboard (clashing red/green/amber/cyan small text); right half holds the facilitator click button (`p09-reveal-btn`) and the click-revealed "Repaired" dashboard (`p09-repaired-panel`) demonstrating neutral gray peer bars, `#1D2024` body ink (15.4:1), and vivid `#1E40AF` cobalt reserved strictly for the primary focal metric.
- **Title**: Studio Lab 1: Rescue a Rainbow-Soup Dashboard Palette
- **Core message**: Strip competing status hues to neutral grays, put dark ink on light paper, and reserve one vivid accent for the decision-driving mark.
- **Content**: Data class: scenario. Timed 15-minute hands-on lab. Task: (1) Cut 4 competing saturated hues down to 1 lead hue + neutral grays; (2) Replace failing `#06B6D4` (2.29:1) and `#F59E0B` (2.02:1) small text on `#FAF8F4` with `#1D2024` dark ink (15.42:1); (3) Check grayscale readability so the focal metric still pops without color. Click-reveal solution shows the rebuilt KPI panel using neutral slate comparison bars, crisp dark typography, and structural cobalt `#1E40AF` (8.22:1) exclusively on the focal target bar and active badge. Claim tag: STUDIO LAB 1 · 15 MIN.
- **Motion suggestion**: Morph incoming `p09-role-scale` from `p08-role-scale`; interactive `trigger_shape` click on `p09-reveal-btn` reveals `p09-repaired-panel` via `entrance_fade`.

### Part 3: Color Vision Deficiency & WCAG Accessibility (Minutes 45–70)

#### Slide 10 - 1 in 12 Men Read Red and Green Through Overlapping Cones

- **Audience move**: Translate the biological M/L cone overlap from Slide 04 into population scale and concrete UI encoding practices that never rely on color alone.
- **Relationships**: Quantitative breakdown of red-green CVD prevalence in men (5% deuteranomalous, 1% deuteranopes, 1% protanomalous, 1% protanopes = 8% total) paired with a before/after visual simulation of red/amber/green status chips under deuteranopia vs redundant shape+label encoding.
- **Rhythm**: dense
- **Composition**: Top three-stat telemetry strip (`~8% Men / 1 in 12` · `~0.5% Women / 1 in 200` · `1 in 30k–50k Blue-Yellow / Total`); lower-left plots a native horizontal bar chart of the 4 male red-green CVD subtypes in neutral slate with the 5% deuteranomaly lead highlighted; lower-right stacks a side-by-side "Trichromatic vs Simulated Deuteranopia" failure specimen above the CVD-safe redundant-encoding fix (icon + text + value contrast).
- **Title**: 1 in 12 Men Read Red and Green Through Overlapping Cones
- **Core message**: Roughly 8% of men experience red-green deficiency — never let red vs green carry status without a shape, icon, or label partner.
- **Content**: National Eye Institute reports ~1 in 12 men have color vision deficiency, far higher risk than women (Fact IDs: F020). Worldwide red-green CVD affects ~8% of men (~1 in 12, rising to 10-11% in parts of Scandinavia/Northern Europe) and ~0.5% of women (~1 in 200) (Colour Blind Awareness; Fact IDs: F021). Within the 8% of men: 5% deuteranomalous (most common), 1% deuteranopes, 1% protanomalous, 1% protanopes (Fact IDs: F022). Blue-yellow deficiency (tritanopia/tritanomaly) and total color blindness (achromatopsia) are far rarer at ~1 in 30,000-50,000 people (Fact IDs: F023). Visual specimen proves why red/green dots collapse under deuteranopia and how icon + direct text + luminance contrast preserve meaning. Claim tag: BIOLOGY · EPIDEMIOLOGY.
- **Native-ready**: `p10-cvd-prevalence-chart=yes`

#### Slide 11 - WCAG 2.1 / 2.2 Contrast Thresholds — Quick Reference Card

- **Audience move**: Equip participants with an exact, scannable, copy-ready accessibility standard lookup card and non-rounding compliance rule.
- **Relationships**: Exact contrast-ratio formula paired with a 5-row structured standard lookup grid mapping W3C Success Criteria, target elements, size definitions, and minimum pass ratios.
- **Rhythm**: dense
- **Composition**: Reference-card architecture: upper split pairs the editable OMML block contrast-ratio equation on the left with the strict non-rounding compliance callout (`1:1` to `21:1`; `4.499:1` fails `4.5:1`) on the right; central wide native record table lists all 5 WCAG 2.1/2.2 contrast thresholds cleanly for rapid lookup; bottom hairline strip states the vivid-accent separation takeaway.
- **Title**: WCAG 2.1 / 2.2 Contrast Thresholds — Quick Reference Card
- **Core message**: Minimum contrast depends on element role and text size — and ratios are never rounded up to pass a threshold.
- **Content**: Contrast ratio = (L1 + 0.05) / (L2 + 0.05) using lighter L1 and darker L2, spanning 1:1 to 21:1, with no rounding (4.499:1 fails 4.5:1; W3C WAI; Fact IDs: F019). Level AA SC 1.4.3 requires >= 4.5:1 for normal text (Fact IDs: F013) and >= 3:1 for large text (Fact IDs: F014), where large text is >= 18pt (~24px) regular or >= 14pt (~18.5px) bold or equivalent CJK visual size (Fact IDs: F015). Level AAA SC 1.4.6 requires >= 7:1 for normal text (Fact IDs: F016) and >= 4.5:1 for large text (Fact IDs: F017). Level AA SC 1.4.11 Non-text Contrast requires >= 3:1 against adjacent colors for UI components (borders, inputs, focus states) and essential graphical objects (icons, chart lines) (Fact IDs: F018). Claim tag: STANDARD · W3C WAI.
- **Mathematical content**: `\text{Contrast Ratio} = \frac{L_1 + 0.05}{L_2 + 0.05}`
- **Native-ready**: `p11-wcag-table=yes`
- **Motion suggestion**: `p11-threshold-badge` stages a deterministic Morph handoff to `p12-threshold-badge`.

#### Slide 12 - Studio Lab 2 (15 min): Audit & Repair a Failing UI Alert Card

- **Audience move**: Practice computing and fixing all three failure classes (body text, vivid-accent button/link text, and non-text borders + color-only status) on a realistic UI card.
- **Relationships**: Direct 1-to-1 before/after correspondence between a realistic failing billing UI card (3 numbered WCAG failures) and its click-revealed passing audit card.
- **Rhythm**: dense
- **Composition**: Matching cobalt-ribbon Studio Lab workbench header (`LAB 02 · 15 MIN`); left half shows the 3-item participant audit brief and the realistic "Broken UI Card" with numbered red/amber diagnostic callouts pointing at exact failing elements (`2.54:1` gray copy, `2.43:1` cyan button text, `1.24:1` faint border + color-only dot); right half houses the click button (`p12-reveal-btn`) and the click-revealed "Repaired UI Card" (`p12-repaired-card`) passing AA/AAA across every check (`7.18:1` body, `8.72:1` white-on-cobalt button fill, `4.83:1` input border, redundant icon + label).
- **Title**: Studio Lab 2: Audit & Repair a Failing UI Alert Card
- **Core message**: Don't muddy bright brand accents to force them onto white text — move vivid color to button fills and keep light-ground text in dark ink.
- **Content**: Data class: scenario. Timed 15-minute hands-on accessibility audit. Starting failing UI card contains three real failures on `#FFFFFF`: (1) `#9CA3AF` body caption = 2.54:1 (fails SC 1.4.3 4.5:1); (2) `#06B6D4` cyan action link/button = 2.43:1 (fails SC 1.4.3 4.5:1); (3) `#E5E7EB` field border = 1.24:1 (fails SC 1.4.11 3.0:1) plus color-only status dots. Click-reveal passing audit fixes all three: `#525860` body copy (7.18:1 AAA), vivid `#1E40AF` cobalt fill with `#FFFFFF` button text (8.72:1 AAA), `#6B7280` field border (4.83:1 AA UI), and explicit `check` / `alert-triangle` icons + status words. Claim tag: STUDIO LAB 2 · 15 MIN.
- **Motion suggestion**: Morph incoming `p12-threshold-badge` from `p11-threshold-badge`; interactive `trigger_shape` click on `p12-reveal-btn` reveals `p12-repaired-card` via `entrance_fade`.

### Part 4: Data Visualization & Practice Toolkit (Minutes 70–90)

#### Slide 13 - Why Rainbow Colormaps Distort Ordered Data — And What to Use Instead

- **Audience move**: Reject default rainbow/jet palettes for ordered data after seeing their erratic grayscale luminance jumps and CVD collapse side by side with a perceptually uniform ramp.
- **Relationships**: Parallel three-row perceptual test (Full Color, Exact Grayscale Luminance, Simulated Deuteranopia) contrasting a Rainbow colormap against a Perceptually Uniform Sequential ramp, followed by three data-scale encoding choices (Sequential, Diverging, Qualitative).
- **Rhythm**: dense
- **Composition**: Centerpiece dual-column optical test bench: Left column displays the 6-stop Rainbow scale across 3 aligned rows (Color → Exact Grayscale showing chaotic L bounces 0.11→0.64→0.17 → Deuteranopia showing red/green collapse); Right column displays a 6-stop Perceptually Uniform Sequential scale across the same 3 rows (Color → Monotonic Grayscale 0.02→0.76 → Clear Deuteranopia readability); bottom 3-column rule bar summarizes Sequential vs Diverging vs Qualitative selection.
- **Title**: Why Rainbow Colormaps Distort Ordered Data — And What to Use Instead
- **Core message**: Rainbow scales lack perceptual order, inject fake brightness bands, and break under CVD — use perceptually uniform scientific scales instead.
- **Content**: Borland & Taylor (2007, *IEEE Computer Graphics and Applications*) showed rainbow maps fail ordered data on three counts: no natural perceptual order, uncontrolled luminance jumps that obscure real structure, and false visual gradients that mislead readers (Fact IDs: F027). Crameri, Shephard & Heron (2020, *Nature Communications*) documented how rainbow and red-green scales persist in published science despite distorting data and excluding CVD viewers, advocating perceptually uniform "scientific colour maps" (Fact IDs: F028). Exact luminance check proves rainbow bounces wildly (L=0.107 -> 0.636 -> 0.167) while a Viridis-class sequential ramp rises monotonically (L=0.019 -> 0.759). Practitioner taxonomy: Sequential (ordered magnitude), Diverging (meaningful midpoint), Qualitative (distinct categories + direct labels). Claim tag: RESEARCH EVIDENCE.

#### Slide 14 - Keep Testing Every Palette: Your Six Free Color & Accessibility Tools

- **Audience move**: Leave the workshop with a permanent, clickable toolkit connecting every module of the 90-minute session to free primary web tools.
- **Relationships**: Six parallel live practitioner resources mapped directly back to workshop tasks (contrast check, WCAG reference, CVD simulation, data scales, harmony exploration, primary cone data).
- **Rhythm**: anchor
- **Composition**: Restrained `B527` circular-medallion split: left quiet circular optical stage (`#F0EDE6`) showcases `studio_color_deck_plate.png` (`no-crop`) beside a crisp 4-step recap ledger (`Optics -> Luminance -> CVD/WCAG -> Verify`); right two-column grid houses 6 clean clickable hairline tool cards (`<a href="...">`) with `tabler-outline/external-link` icons and exact live URLs.
- **Title**: Keep Testing Every Palette: Your Six Free Tools
- **Core message**: Great color judgment isn't guesswork — verify contrast, simulate CVD, and check data ramps with primary free tools on every project.
- **Content**: Six free live practitioner tools with direct clickable links: (1) WebAIM Contrast Checker — compute AA/AAA ratios for normal and large text (`https://webaim.org/resources/contrastchecker/`; Fact IDs: F031); (2) W3C WCAG 2.2 Quick Reference — filter every success criterion and technique (`https://www.w3.org/WAI/WCAG22/quickref/`; Fact IDs: F032); (3) Coblis CVD Simulator — upload any screen to simulate major CVD types (`https://www.color-blindness.com/coblis-color-blindness-simulator/`; Fact IDs: F033); (4) ColorBrewer 2.0 — choose sequential, diverging, and qualitative data palettes (`https://colorbrewer2.org/`; Fact IDs: F034); (5) Adobe Color — explore harmony conventions and extract image palettes (`https://color.adobe.com`; Fact IDs: F035); (6) CVRL Database (UCL) — inspect Stockman & Sharpe (2000) CIE cone fundamentals (`http://www.cvrl.org/`; Fact IDs: F036). Workshop recap: 1. Luminance leads legibility; 2. 1-2 lead hues + neutrals; 3. Never color alone; 4. Always test live.
- **Images (binding)**: `studio_color_deck_plate.png`
- **Hyperlinks**: WebAIM Contrast Checker -> `https://webaim.org/resources/contrastchecker/`; W3C WCAG 2.2 Quick Reference -> `https://www.w3.org/WAI/WCAG22/quickref/`; Coblis CVD Simulator -> `https://www.color-blindness.com/coblis-color-blindness-simulator/`; ColorBrewer 2.0 -> `https://colorbrewer2.org/`; Adobe Color -> `https://color.adobe.com`; CVRL Database (UCL) -> `http://www.cvrl.org/`

## X. Speaker Notes Plan (Reference)

- Write full 90-minute facilitator speaker notes across all 14 slides (`notes/total.md` split into per-slide `.md` files), written in warm, practical, workshop-facilitator prose with explicit minute stamps (`00–03 min`, `03–08 min`, etc.), live-demo facilitation cues (when to click the P07, P09, and P12 `trigger_shape` reveal buttons), learner questions to ask the room, and honest attribution of primary sources with zero internal `F0xx` IDs.

## Forbidden

- Do not generate new AI images; reuse only the four provided visual assets (user)
- Do not crop or apply decorative geometric clip masks to Katsushika Hokusai's *Under the Wave off Kanagawa* (`hokusai_great_wave.jpg`); keep intact `no-crop` framing preserving the full print and calligraphy cartouche (user)
- Do not leak internal `F0xx` research fact IDs into visible slides or speaker notes (user)
- Do not introduce ambient chromatic chrome or unmotivated RGB traffic-light accents outside teaching specimens, data proofs, CVD demos, and the quiet cobalt Studio Lab chrome on `P09` and `P12` (user)
- Do not fabricate intermediate spectral curve data points for the Stockman & Sharpe (2000) cone fundamentals; chart only verified Bowmaker & Dartnall (1980) peak wavelengths (user)
