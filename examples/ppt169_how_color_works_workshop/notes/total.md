# 01_cover
Welcome to How Color Works, a ninety-minute hands-on workshop built for designers, developers, and marketers who make color decisions every week. Across four guided acts and two live rescue labs, we trace color from visible light wavelengths and retinal cones all the way to WCAG contrast mathematics, color-vision-deficiency safety, and disciplined palettes grounded in W3C and CVRL references.

---

# 02_workshop_map
Here is our ninety-minute roadmap from optical physics to practical palette systems. Act One covers light, cones, and additive versus subtractive mixing in the first twenty minutes, and Act Two tackles color wheels, HSL lightness, WCAG luminance math, and color vision deficiency through minute forty-five. Act Three gives us twenty-five minutes in two hands-on rescue labs repairing a rainbow chart and three failing interface pairs, while Act Four closes with harmony conventions, Hokusai's Great Wave palette study, and five rules plus live tools. Whenever you revisit this deck as a reference, click any act row on the right to jump straight there.

---

# 03_act1_light_and_cones
Let us step into the optical darkroom for Act One. Color is not a physical substance painted onto objects; it begins as electromagnetic wavelengths between roughly three hundred eighty and seven hundred nanometers and finishes as a neural signal decoded by three classes of retinal cones. Over the next twenty minutes we will connect that biology directly to why digital screens emit additive light while physical print relies on subtractive ink.

---

# 04_light_and_cones
Every color we see enters the eye as light focused onto the fovea, where three cone photopigments peak at distinct wavelengths measured by Bowmaker and Dartnall in nineteen eighty: short-wavelength S cones around four hundred twenty nanometers, medium-wavelength M cones around five hundred thirty-four nanometers, and long-wavelength L cones around five hundred sixty-three nanometers. Notice that the visible spectrum has soft perceptual edges rather than a hard cutoff, which is why physics references quote ranges from three hundred eighty to seven hundred nanometers up to seven hundred eighty nanometers. Although cones make up only about five percent of retinal photoreceptors—roughly six million cones alongside one hundred twenty million rods—they carry sharp color vision, and the narrow twenty-nine-nanometer gap between M and L peaks sets up red-green color confusion later in Act Two. For anyone wanting full tabulated spectral sensitivity curves, the Stockman and Sharpe two-degree CIE cone fundamentals live at UCL's Colour and Vision Research Laboratory.

---

# 05_additive_vs_subtractive
That trichromatic physiology sits behind two inverse color-mixing worlds every practitioner navigates. Additive RGB mixing starts from a black screen emitting zero light and adds red, green, and blue energy until full intensity produces white on monitors, phones, and projectors. Subtractive CMY mixing starts from white paper reflecting the full spectrum and layers cyan, magenta, and yellow pigments plus black key ink, each absorbing wavelengths so adding ink drives results darker. Because every additive primary is a subtractive secondary and vice versa, highly saturated screen blues and greens often clip in print, and paint-mixing instincts break down inside CSS RGB values.

---

# 06_act2_models_and_legibility
With light physics and mixing mechanics established, Act Two turns to perceptual color models and the mathematics of legibility. Over the next twenty-five minutes you will see why hue catches attention while relative luminance carries readability, and why color-only signals fail roughly one in twelve men.

---

# 07_wheels_and_hsl
Teams often speak about complementary hues as though one universal color wheel exists, yet opposite pairs depend strictly on the model you choose rather than fixed physics. On Johannes Itten's nineteen sixty-one RYB pigment wheel, red opposes green, whereas on the W3C CSS HSL digital wheel—placing red at zero degrees, green at one hundred twenty degrees, and blue at two hundred forty degrees—red opposes cyan and blue opposes yellow. Separating hue, saturation, and lightness in HSL reveals what truly drives reading clarity. As the lower-right proof demonstrates, vivid red next to pure blue spans a massive hue jump yet collapses at a one-point-three-seven to one contrast ratio, whereas dark cobalt against pale ice blue shares zero hue difference and passes WCAG triple-A at nine-point-four-eight to one.

---

# 08_luminance_and_wcag
W3C codifies that perceptual fact directly inside WCAG two-point-one without any hue or saturation variable. Relative luminance weights gamma-linearized sRGB channels at zero-point-two-one-two-six red, zero-point-seven-one-five-two green, and zero-point-zero-seven-two-two blue—so green drives ten times more perceived brightness than blue, explaining why pure blue type on dark backgrounds fails so often. Contrast ratio then divides the lighter luminance plus zero-point-zero-five by the darker luminance plus zero-point-zero-five across a one-to-one to twenty-one-to-one range, and values must never be rounded up, meaning four-point-four-nine-nine to one fails a four-point-five to one threshold. Keep the table benchmarks handy: Level double-A requires at least four-point-five to one for normal text and three to one for large text of eighteen points regular or fourteen points bold, Level triple-A raises those to seven to one and four-point-five to one, and Success Criterion one-point-four-eleven requires three to one for UI borders, icons, and chart lines.

---

# 09_cvd_and_rainbow_trap
The narrow twenty-nine-nanometer M-to-L cone overlap from Act One carries measurable audience consequences. Worldwide, roughly one in twelve men—about eight percent, climbing to ten or eleven percent in parts of Northern Europe—experience red-green color vision deficiency compared with zero-point-five percent of women, breaking down into five percent deuteranomaly, one percent deuteranopia, one percent protanomaly, and one percent protanopia, while blue-yellow tritan deficiency and total achromatopsia remain far rarer at roughly one in thirty thousand to fifty thousand people. That physiology magnifies the three rainbow-scale defects documented by Borland and Taylor in two thousand seven and Crameri and colleagues in two thousand twenty: rainbows lack perceptual order because yellow spikes bright mid-scale, uncontrolled luminance bands fabricate false slopes, and red-green endpoints merge under CVD. Switching ordered data to a monotonic single-hue lightness gradient fixes both visual distortion and accessibility at once.

---

# 10_lab1_rainbow_rescue
Now let us practice in Hands-On Lab One. The left side presents an illustrative scenario dashboard cluttered with five competing rainbow hues and color-only traffic dots—take eight minutes to desaturate it mentally, notice how bright yellow quarter three outshines taller quarter four, and strip four decorative colors back to neutral gray. When you are ready to debrief as a group, click the Reveal Fix button to unveil the rescued luminance-first version on the right, where muted slate context bars frame one deep cobalt focal bar on quarter five and an explicit target seventy-five rule with an upward triangle callout eliminates red-green ambiguity.

---

# 11_lab2_contrast_rescue
Hands-On Lab Two puts the WCAG two-point-one luminance formula to work on three realistic interface contrast failures. Take eight minutes to audit Pair A, white text on bright teal at two-point-three-eight to one; Pair B, muted gray helper copy on light paper at two-point-three-seven to one; and Pair C, vivid red alert styling on pure blue at just one-point-three-seven to one despite dramatic hue separation. During debrief, click triggers A, B, and C one at a time to reveal each verified rescue: darkening teal to deep ocean passes double-A at six-point-one-six to one, deepening gray ink to charcoal slate achieves triple-A at eight-point-seven-six to one, and pairing crisp ivory with deep cobalt hits nine-point-nine-zero to one—confirming that adjusting lightness usually rescues accessibility while keeping brand hue intact.

---

# 12_harmony_as_convention
Entering Act Four, let us separate historical studio conventions from physical laws. Johannes Itten's nineteen sixty-one Bauhaus classic The Art of Color popularized complementary, analogous, and triadic schemes on a twelve-hue wheel as one of seven teaching contrasts rather than scientific axioms. Albert Munsell constructed a perceptually stepped system whose opposing pairs differ from Itten's wheel, and Hard and Sivik observed in two thousand one that because humans discern millions of colors, fixed predictive harmony formulas break down outside real context and proportion. Treat those geometric chords as rapid sketching heuristics, then let lightness hierarchy and surface proportion carry the composition.

---

# 13_hokusai_great_wave_study
Katsushika Hokusai's Edo-period woodblock print Under the Wave off Kanagawa from The Metropolitan Museum of Art Open Access collection—displayed intact in its complete rectangular frame—proves how restraint creates visual power. Sampling five swatches directly from the print pixels shows sixty-one percent quiet aged washi sky at zero-point-seven-four luminance, another twenty-four percent in warm timber ochre and misty slate horizon tones, and just fifteen percent combined across indigo and deep Prussian blue. Because seventy-six percent of the composition rests in calm warm neutrals, that concentrated fifteen percent of Prussian shadow hits a seven-point-six-zero to one triple-A contrast against the sky and makes one cool blue hue feel monumental.

---

# 14_palette_rules_toolkit
Let us wrap up our ninety minutes with five repeatable palette rules and six clickable reference tools you can bookmark immediately. Anchor every design on a neutral canvas with one or two chromatic leads, verify hierarchy in lightness and grayscale before fine-tuning hue, hit WCAG thresholds without rounding, pair every color signal with a label or shape for the eight percent of men with color vision deficiency, and use perceptually uniform sequential scales instead of rainbows on ordered data. Click any link on the lower right—WebAIM Contrast Checker, W3C WCAG QuickRef, Coblis Simulator, ColorBrewer, Adobe Color, or UCL's CVRL database—to carry these optics and accessibility checks directly into tomorrow's work.
