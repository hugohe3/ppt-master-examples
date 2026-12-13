# 01_cover

Welcome everyone to How Color Works, a ninety-minute hands-on studio workshop. Spend about two minutes here setting the ground rules. Most of us pick colors every week for dashboards, slide decks, marketing campaigns, or product interfaces, yet very few teams ever get taught the mechanics behind what makes a palette readable or trustworthy. Notice how calm and warm-neutral this opening slide looks. That is deliberate studio calibration: throughout all fourteen slides, our canvas stays quiet off-white paper and charcoal ink so the only saturated pixels on screen are the optical phenomena, specimens, and data encodings we are testing. Color is not pigment magic—it begins as light refracted through optics, interpreted by three retinal cones, shifted by its surrounding context, and governed by measurable contrast math.

---

# 02_roadmap_warmup

Take about five minutes on our roadmap and opening warm-up. Our goal for the next ninety minutes is practical and observable: by the end of this session, you will be able to diagnose failing interface palettes, verify WCAG AA and AAA contrast math, and build color-vision-safe hierarchies on your own. We move through four connected modules—starting with twenty minutes on light physics and retinal cones, moving into twenty minutes on color models, live illusions, and our first ten-minute studio lab, spending thirty minutes on color vision deficiency, WCAG engineering, and our second twelve-minute UI audit lab, and closing with twenty minutes on sixty-thirty-ten production rules and a six-tool reference kit. Advance once to reveal the warm-up poll, and ask the room for a quick show of hands: think of the last color you shipped this week—did you pick it by eye until it felt right, pull it straight from a brand sheet, or check its luminance contrast before shipping? Let two or three participants share briefly before moving into Module One.

---

# 03_visible_spectrum

Plan about six minutes for light physics. Every color decision starts with electromagnetic wavelength rather than physical paint atoms living inside an object. NASA Science places human visible light roughly from three hundred eighty nanometers at the short violet end to seven hundred nanometers at the long red end, flanked by invisible ultraviolet below three hundred eighty and infrared above seven hundred. Notice our claim discipline box on the right, because we will separate physical facts from design conventions all session long. The physical fact is that wavelengths form a smooth continuum. The rounded three-hundred-eighty-to-seven-hundred boundary is a convenient convention: compiled references in the Physics Factbook also quote four hundred to seven hundred, three hundred eighty to seven hundred fifty, and three hundred eighty to seven hundred eighty nanometers depending on where a textbook rounds off the eye's gradually fading edge sensitivity. Keep that physical spectrum in mind as we glide directly into the retina on the next slide.

---

# 04_human_eye_cones

Spend about seven minutes unpacking how the human eye compresses that entire spectrum. As our spectral strip docks cleanly above the chart, look at the eye diagram on the left: light refracts through the cornea and lens onto the tiny central fovea. Across the whole retina, we carry roughly one hundred twenty million rods for low-light vision against only about six million cones—meaning cones are just five percent of our photoreceptors, yet they handle all fine detail and color vision. On the right, Bowmaker and Dartnall's classic 1980 microspectrophotometry measurements show mean photopigment peaks for our three cone classes: S cones peak near four hundred twenty nanometers, M cones near five hundred thirty-four nanometers, and L cones near five hundred sixty-three nanometers. We deliberately plot only those three cited peak wavelengths here; the full continuous spectral curves live in the Stockman and Sharpe 2000 CVRL dataset adopted by the CIE. Notice the callout at the bottom right: M and L peaks sit only twenty-nine nanometers apart. Remember that tiny gap—it is the exact biological reason red-green color vision deficiency will dominate Module Three.

---

# 05_additive_subtractive

Allow about six minutes to bridge light physics into the two everyday production models. On the left, screens, phones, and projectors use additive RGB mixing: they begin from a black unlit panel and add red, green, and blue light until full intensity produces white. On the right, physical print uses subtractive CMYK mixing: it starts from bright white paper reflecting light and layers cyan, magenta, and yellow pigments that absorb wavelengths so each added ink drives the result darker, with black ink added for crisp shadows. Look at the center bridge: additive red, green, and blue and subtractive cyan, magenta, and yellow are exact complements of each other—each additive primary is a secondary mixture in the subtractive system. The comparison matrix below brings our authoring bridge into view: when bright neon screen blues look muted on printed flyers, nothing went wrong with your printer; reflective paper simply cannot emit light the way an RGB backlight does. That sets up our next question: if RGB and CMYK describe hardware, why do designers still stumble when picking colors in HSL?

---

# 06_perceptual_spaces

Take about seven minutes on one of the most eye-opening charts in the workshop. In CSS and most design tools, HSL gives us a friendly cylinder—hue from zero to three hundred sixty degrees, saturation, and lightness where fifty percent represents a color's pure normal tone. It is tempting to assume that setting six pure hues all to fifty percent lightness makes them equally bright and equally legible. The native column chart on the left proves how dramatically that assumption fails. Using the official WCAG 2.1 sRGB relative luminance formula displayed at the top right—L equals 0.2126 R plus 0.7152 G plus 0.0722 B—our eyes weight green nearly ten times heavier than blue. As a result, pure yellow lands at ninety-two point eight percent relative luminance while pure blue plunges to seven point two percent—a twelve-point-eight-times brightness gap at identical HSL lightness. Look at the grayscale equivalent strip beneath the chart: that brightness jump is why WCAG text contrast depends strictly on relative luminance, never hue or saturation. When you want numerical lightness steps that match human brightness across hues, reach for perceptually uniform spaces like Munsell, CIELAB, or CSS Color 4 OKLCH.

---

# 07_simultaneous_contrast

Budget about six minutes here, and do not click prematurely! Pause on this slide as the grayscale swatch bar morphs in, and run a live room poll: ask participants which center square looks lighter—the one inside the dark charcoal surround on the left, or the one inside the pale warm paper surround on the right. Virtually every hand in the room will vote for the left square. Hold the tension for five seconds, then click once to wipe in the proof bridge across the middle. Both center squares are pixel-identical hex 8A857C with zero luminance difference. Below the proof bar, Experiment B shows the same effect for hue: identical neutral gray bars look subtly warmer over optical cobalt and noticeably cooler over warm amber. Johannes Itten taught simultaneous contrast at the Bauhaus, and researchers Hard and Sivik later emphasized that color perception is always contextual. Take home one ironclad studio rule: never approve a brand color or UI token floating alone on white—always inspect it inside its real dark, light, and neighboring surfaces.

---

# 08_palette_harmony_specimen

Spend about seven minutes separating historical harmony myths from real-world palette craft. Most designers first learn complementary, analogous, and triadic schemes from Johannes Itten's twelve-hue color wheel in his 1961 book The Art of Color, rooted in his 1920s Bauhaus course. Remember our claim discipline: Itten catalogued these as teaching contrasts, not physical laws. Albert Munsell's perceptually spaced system yields completely different complements, and Hard and Sivik argued in 2001 that because humans distinguish millions of colors, no fixed wheel formula can universally predict harmony. Instead, look at Katsushika Hokusai's Edo-period woodblock print Under the Wave off Kanagawa from the Metropolitan Museum of Art. Click to reveal the five-color weight bar measured directly from this specimen's pixels. Even in one of history's most iconic blue artworks, seventy-three point five percent of the surface is calm warm paper and muted mist, while deep Prussian blue occupies just nine point two percent. Great palettes succeed through disciplined area weight and luminance contrast, not rigid wheel geometry.

---

# 09_exercise_1_palette_repair

Notice the visual shift into our cobalt-framed studio lab format—every hands-on exercise uses this layout so you can spot practice slides at a glance later. Set a visible ten-minute timer and pair up with a neighbor. Inspect the failing stakeholder dashboard specimen on the left, which is constructed scenario data containing three classic flaws: a rainbow heatmap bar spanning zero to one hundred percent growth, a yellow KPI headline on warm cream paper measuring just one point eight one to one contrast, and bare red and green status dots with no shape or text labels. Give pairs seven minutes to work through the three checklist questions—flagging why the rainbow bar invents a false bright band near sixty percent, why yellow fails luminance regardless of hue, and how to make the status dots safe under color vision deficiency. After pairs report out, click once to reveal the target studio repair on the right: a perceptually monotonic single-hue cobalt ramp grounded in Borland and Taylor's 2007 critique and Crameri, Shephard, and Heron's 2020 Nature Communications guidelines, dark charcoal ink hitting fifteen point four two to one AAA contrast, and dual-coded status badges pairing color with icons and text.

---

# 10_color_vision_deficiency

Plan about eight minutes to open Module Three on inclusive engineering. Connect back to the twenty-nine-nanometer M-to-L cone gap we saw on Slide Four: when M or L photopigments shift or go missing, red and green signals collapse together. According to the National Eye Institute and Colour Blind Awareness, roughly one in twelve men—eight percent worldwide, rising to ten or eleven percent in some Northern European populations—and about one in two hundred women, or zero point five percent, experience red-green color vision deficiency. Look at the horizontal bar chart on the left: within that eight percent of men, deuteranomaly accounts for five percent alone, with deuteranopia, protanomaly, and protanopia at roughly one percent each, while blue-yellow tritan deficiency and total achromatopsia are far rarer at around one in thirty thousand to fifty thousand people. Click once to reveal the top simulation card on the right: bare red and green status dots collapse into virtually identical olive-brown discs under deuteranopia. Click again to reveal the bottom card: shifting to luminance-separated optical cobalt and vermilion paired with distinct circle and triangle shapes plus explicit text labels guarantees clear reading for every viewer.

---

# 11_wcag_contrast

Spend about eight minutes walking through WCAG contrast engineering—our primary reference card for daily product work. Above left sits the exact WCAG 2.1 and 2.2 contrast ratio equation: relative luminance of the lighter color plus zero point zero five, divided by the darker color plus zero point zero five. Ratios run from one-to-one up to twenty-one-to-one, and the standard forbids rounding up—a computed four point four nine nine to one fails a four point five to one AA requirement. Look at the three live verified specimens on our warm paper at top right: light gray at two point six five to one clearly strains the eye and fails, slate gray at four point five six to one clears AA normal text, and our charcoal ink at fifteen point four two to one cruises past AAA. The native reference table below summarizes the five numbers every team should keep handy: SC 1.4.3 requires four point five to one for normal text and three-to-one for large text defined as eighteen point regular or fourteen point bold; SC 1.4.11 sets three-to-one for non-text icons, borders, focus rings, and chart lines; and SC 1.4.6 elevates AAA to seven-to-one for normal text and four point five to one for large text. Watch our contrast swatch strip carry straight into our second live lab.

---

# 12_exercise_2_wcag_audit

Budget fifteen minutes total here—twelve minutes for individual audit and pair comparison, plus three minutes for debrief. As the WCAG threshold banner locks in across the top of Studio Lab Two, have each participant inspect the scenario billing widget on the left and identify all four accessibility violations without peeking at the right side. Walk the room while participants evaluate Pin One's pale gray input border at one point four seven to one against SC 1.4.11, Pin Two's washed-out helper caption at two point five six to one against SC 1.4.3, Pin Three's white label on bright cyan at two point four three to one, and Pin Four's bare red and green status dots with zero text or icon cues. When the timer finishes, ask volunteers to share one fix each, then click once to reveal the repaired accessible card on the right. Point out that every fix remains clean and modern—darkening the input border to four point four three to one, grounding the caption at six point seven one to one, shifting the button to optical cobalt at six point seven zero to one, and converting bare dots into dual-coded ACTIVE and PAST DUE badges that read clearly even in grayscale.

---

# 13_rules_60_30_10

Take about six minutes to synthesize everything into repeatable team shipping rules. At the top, look at the sixty-thirty-ten spatial allocation—explicitly tagged as a studio convention rather than a law of physics. Reserving roughly sixty percent for a quiet dominant canvas and thirty percent for neutral ink and framing leaves ten percent for semantic accents that actually command attention, echoing the seventy-three-percent neutral ground we measured inside Hokusai's wave print. In the middle rail, reinforce the data-visualization boundary from Borland and Taylor and Crameri and colleagues: retire rainbow scales for ordered metrics because uneven luminance steps distort numbers and exclude CVD readers, and choose perceptually uniform sequential or blue-to-orange diverging ramps instead. Close the slide with the four rapid pre-ship checks along the bottom: preview in grayscale to verify luminance hierarchy, run WCAG math on text and UI borders, test under deuteranopia simulation with dual coding, and inspect accents inside their true dark and light surrounds.

---

# 14_toolkit_takeaways

Take the final five minutes to anchor three durable habits and hand participants their live reference toolkit. Left top recaps our entire ninety-minute arc in three rules you can apply tomorrow morning: let luminance carry legibility, remember that context overrides raw hex codes, and keep physical facts and WCAG floors distinct from flexible studio conventions. On the right sit six free, authoritative tools—and every card is a live clickable hyperlink inside PowerPoint slideshow mode. Bookmark WebAIM's Contrast Checker for instant AA and AAA ratio checks, the W3C WCAG 2.2 Quick Reference for official criteria filtering, Coblis for drag-and-drop CVD simulation, ColorBrewer 2.0 for perceptually safe map and chart scales, Adobe Color for exploring harmony conventions and theme extraction, and the UCL CVRL database whenever you want primary Stockman and Sharpe cone fundamentals data. Thank everyone for participating actively in both studio labs, and leave a minute or two open for final questions about applying these checks to their own projects this week.
