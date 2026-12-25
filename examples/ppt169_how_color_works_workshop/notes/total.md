# 01_cover

Welcome to How Color Works, a ninety-minute optical-lab workshop built for designers, engineers, and data authors. Before we dive into light physics, notice one deliberate visual choice across this entire room and slide deck: the canvas stays calm, warm neutral paper with deep charcoal ink so that the only highly saturated pixels on screen belong to the optical phenomena, color specimens, and data encodings we are studying. Over the next ninety minutes, we will move from physical wavelength and human retinal cones through perceptual traps, live optical illusions, color-vision safety, and exact WCAG contrast math, finishing with two timed studio labs and a field toolkit you can use tomorrow.

---

# 02_roadmap_poll

Here is how our ninety minutes unfold across four modules and two hands-on studio labs. We open with twenty minutes on light physics and retinal cone biology, spend thirty minutes on color models, simultaneous contrast, Hokusai's visual weight, and a ten-minute paired dashboard repair lab, then devote forty-two minutes to red-green color vision deficiency, WCAG 2.1 and 2.2 contrast formulas, and a twelve-minute individual billing card audit, before wrapping up with twenty minutes on production palette rules and live free tools. Our concrete goal is straightforward: by the end of this session, you will be able to diagnose failing palettes, pass WCAG AA and AAA luminance math, and build color-vision-safe hierarchies unaided. Let us kick off with a quick three-minute warm-up poll by a show of hands: think of the very last color you shipped in a slide, chart, or interface—did you pick it by eye, straight from a brand sheet, or after checking luminance contrast?

---

# 03_visible_spectrum

Module one begins with physics, where our first habit is separating hard physical facts from convenient conventions. Color does not exist as discrete paint-like atoms stored inside objects; it starts as a continuous electromagnetic wavelength spectrum that objects emit or reflect, and human retinal sensitivity tapers off smoothly toward ultraviolet below 380 nanometers and infrared above 700 nanometers. Look at the comparison ruler below the spectrometer: NASA Science quotes 380 to 700 nanometers, compact textbooks round to 400 to 700, optics textbooks extend to 380 to 750, and wide CIE tables trace the far-red tail to 780 nanometers. Those differing numbers are not errors—they prove that visible light ends in a gentle biological roll-off rather than a sharp cliff, so remember that continuous wavelength is physics fact while 380 to 700 nanometers is a soft practical convention.

---

# 04_retinal_cones

Once those wavelengths enter the cornea and lens, they converge onto the central fovea of the retina, where roughly six million cones—just five percent of our photoreceptors—handle color and crisp detail alongside roughly one hundred twenty million peripheral rods that drive low-light vision. Microspectrophotometry measurements by Bowmaker and Dartnall show three mean cone absorbance peaks along the spectrum: short-wavelength S cones peak near 420 nanometers, medium M cones peak near 534 nanometers, and long L cones peak near 563 nanometers. Pause on the gap between those last two bars: M and L peaks sit just twenty-nine nanometers apart. That tight biological overlap is the direct physiological reason red-green color vision deficiency is overwhelmingly the most common form of color blindness, and we will trace its design consequences in module three.

---

# 05_rgb_cmyk_models

Moving into module two, every device you design for manipulates those three cone channels in one of two opposite ways. Additive RGB starts from a black zero-light chamber and adds emitted red, green, and blue light until full RGB produces white on monitors, phones, and projectors. Subtractive CMYK starts from white reflective paper and lays down cyan, magenta, and yellow pigments that absorb wavelengths so more ink produces darker tones, assisted by K black ink for crisp shadows in offset, inkjet, and packaging print. Notice the exact complements linking both chambers—red pairs with cyan, green with magenta, and blue with yellow—which immediately explains why vivid screen blues dull noticeably once printed on reflective paper. In day-to-day digital work, HSL and newer perceptual models like OKLCH and CIELAB map human-facing authoring axes onto sRGB for CSS, interfaces, and charts.

---

# 06_hsl_luminance_trap

Here is the trap that catches almost everyone who designs by HSL sliders alone. Every bar in this chart represents a pure hue set to the exact same HSL saturation of one hundred percent and lightness of fifty percent, yet when we evaluate them with the WCAG 2.1 relative luminance equation—L equals 0.2126 times red plus 0.7152 times green plus 0.0722 times blue—human vision weights green nearly ten times heavier than blue. As a result, yellow hits 92.8 percent relative luminance while blue sits down at 7.2 percent, a massive twelve-point-eight-fold brightness cliff despite identical fifty-percent lightness settings. Because HSL is simple cylinder math rather than human vision, and because WCAG contrast inspects luminance L exclusively, two saturated hues can still fail readability whenever their luminance collides; whenever you need uniform perceived brightness across hues, step up to perceptual models such as Munsell, CIELAB, or CSS Color 4 oklch.

---

# 07_simultaneous_contrast

Even when you know a color's luminance value, human vision never measures isolated hex codes—it constantly computes differences against surrounding surfaces. Look closely at Experiment A on the left: the center square floating in dark charcoal looks noticeably brighter and warmer than the center square sitting inside pale warm paper, yet click now to reveal the proof bar bridging both shapes and watch the illusion vanish—both squares share the exact same hex value 8A857C with zero luminance difference. On the right, Experiment B shows the chromatic counterpart documented by Johannes Itten and Hard and Sivik: identical neutral gray bars shift subtly warm over optical cobalt and cool over warm amber. Take this straight into studio practice: never judge a hex swatch isolated on a white artboard; always evaluate it inside real dark, light, and neighboring UI surfaces.

---

# 08_hokusai_weight

Before our first studio lab, let us separate classical color-wheel heuristics from what actually makes a palette sing. Johannes Itten's twelve-hue complementary and triadic wheels came from 1920s Bauhaus teaching and remain useful starting sketches, not laws of physics—Munsell's perceptual space yields different complements, and Hard and Sivik point out that millions of colors defy any rigid wheel formula. Look instead at actual pixel area weights measured directly from Katsushika Hokusai's Great Wave off Kanagawa from the Metropolitan Museum's open collection: even in one of history's most iconic blue prints, warm paper sky at 53.3 percent and mist foam at 20.2 percent combine for 73.5 percent quiet neutral ground, while the famous deep Prussian blue occupies only 9.2 percent alongside 9.6 percent slate and 7.8 percent mid indigo. Sample quiet dominant grounds first, then deploy concentrated chromatic anchors sparingly.

---

# 09_studio_lab1_dashboard

Time for Studio Lab One—ten minutes working in pairs. Look at the Before panel on the left, which packs three deliberate dashboard defects into one screen: a rainbow scale encoding ordered zero-to-one-hundred-percent growth, a yellow KPI callout on warm paper reading only 1.81 to 1, and three bare red and green status dots for Regions A, B, and C. With your partner, answer the three steps along the top strip: explain why the rainbow scale distorts magnitude order, bring the KPI headline to at least 4.5 to 1 AA contrast, and specify a color-vision-safe replacement for the status dots. After ten minutes, click to reveal our verified debrief repair on the right: replace the false bright yellow-cyan band with a smooth monotonic single-hue luminance ramp grounded in Borland and Taylor and Crameri et al., ground the KPI in dark charcoal at 15.42 to 1 AAA, and upgrade the bare dots to dual-coded badges combining luminance-separated cobalt and vermilion with distinct circle and triangle shapes plus explicit PASS and RISK text.

---

# 10_cvd_dual_coding

Module three turns directly to color vision deficiency, bringing us back to that narrow twenty-nine-nanometer overlap between M and L cones. According to the National Eye Institute and Colour Blind Awareness, red-green color vision deficiency affects roughly eight percent of men—about one in twelve, climbing to ten or eleven percent in Northern Europe—and roughly half a percent of women, whereas blue-yellow tritan deficiency and total achromatopsia are far rarer at around one in thirty thousand to fifty thousand. The chart on the left shows that deuteranomaly alone accounts for five percent of men, with deuteranopia, protanomaly, and protanopia adding one percent each. Look at the live simulation on the right: bare red and green dots collapse into nearly indistinguishable muddy olive-brown under deuteranopia, whereas luminance-separated cobalt blue versus vermilion orange paired with circle versus triangle shapes and explicit PASS and RISK labels remain unmistakable under both typical vision and deuteranopia.

---

# 11_wcag_contrast

To turn accessibility from guesswork into repeatable engineering, WCAG 2.1 and 2.2 define contrast ratio using relative luminance values L1 and L2: CR equals L1 plus 0.05 divided by L2 plus 0.05, spanning 1 to 1 through 21 to 1. One crucial legal and engineering rule: ratios are never rounded up, so a measured 4.499 to 1 fails a 4.5 to 1 AA requirement. On our warm paper ground, mid-gray 9A9A9A lands at 2.65 to 1 and fails AA, grounded slate 71717A clears AA at 4.56 to 1, and our primary charcoal ink 1D2024 achieves 15.42 to 1 AAA. Keep the five-row reference table on the right handy whenever auditing interfaces: SC 1.4.3 sets 4.5 to 1 for normal text and 3.0 to 1 for large text at AA, SC 1.4.11 requires 3.0 to 1 for non-text UI borders, icons, and chart lines, and enhanced SC 1.4.6 raises text floors to 7.0 to 1 for normal copy and 4.5 to 1 for large display headings.

---

# 12_studio_lab2_billing

Now put that reference table directly to work in Studio Lab Two—twelve minutes for an individual audit followed by group debrief. Examine the Plan Billing Status card on a pure white surface on the left and verify all four measured failures: marker one flags a pale input border at 1.47 to 1 failing SC 1.4.11; marker two flags a washed-out helper line at 2.56 to 1 failing SC 1.4.3; marker three flags white CTA text on bright cyan at 2.43 to 1 failing SC 1.4.3; and marker four flags bare red and green status dots failing color-vision safety. Once everyone finishes auditing, click to inspect the repaired card on the right: darkening the input border raises non-text contrast to 4.43 to 1, grounding the helper copy in slate hits 6.71 to 1, switching the primary button to optical cobalt with white text hits 6.70 to 1, and replacing bare dots with dual-coded ACTIVE and PAST DUE badges clears 6.32 to 1 and 6.47 to 1 while encoding shape and text cleanly.

---

# 13_production_rules

In our final module, let us translate everything we proved into a compact production system you can apply before any deck, chart, or interface ships. Start with the 60-30-10 spatial allocation—explicitly tagged here as a studio convention rather than physics—dedicating sixty percent to quiet dominant canvas that prevents simultaneous-contrast noise, thirty percent to structural typography and hairlines, and ten percent to focused semantic signals and calls to action. For quantitative charts, retire rainbow ramps permanently in favor of perceptually uniform sequential or blue-to-orange diverging scientific color maps validated by Borland and Taylor and Crameri, Shephard, and Heron. Finally, run four mandatory pre-ship checks on every release: strip hue in grayscale to verify luminance hierarchy, check WCAG 4.5 to 1 text and 3.0 to 1 UI math, run a deuteranopia simulator while ensuring shape and text back up every hue, and inspect every accent inside real dark and light surrounds.

---

# 14_closing_toolkit

To wrap up our ninety minutes, keep three everyday habits close at hand: let luminance carry legibility because WCAG measures L alone, remember that surrounding context always overrides isolated hex codes, and separate binding physics and WCAG math from helpful heuristics like color wheels. Every one of the six cards on the right is a live clickable link to a free reference tool you can bookmark today: WebAIM Contrast Checker for instant AA and AAA ratios, the official W3C WCAG 2.2 Quick Reference for filterable criteria, Coblis for uploading screenshots into CVD simulations, ColorBrewer 2.0 for color-blind-safe sequential and diverging scales, Adobe Color for harmony extraction and testing, and the UCL CVRL database for primary Stockman and Sharpe cone fundamentals. Thank you for exploring light, perception, and craft in the optical lab today.
