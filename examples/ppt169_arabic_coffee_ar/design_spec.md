<!-- ppt-master-schema: design-spec/v1 -->
# القهوة العربية — إرث الضيافة والكرم - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | القهوة العربية — إرث الضيافة والكرم |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | unrestricted |
| Page Count | 15 |
| Primary Language | ar-SA |
| Target Audience | جمهور محاضرة ثقافية عامة مهتم بالتراث العربي وفنون الضيافة |
| Communication Intent | تقديم عرض ثقافي موثّق للقهوة العربية من رمزية المجلس وطقوس التحضير وآداب التقديم إلى التراث غير المادي وزراعة البن الخولاني وإحصاءات الإنتاج السعودي |
| Desired Audience Outcome | استيعاب الدلالة الحضارية للقهوة العربية، والتمييز بين أدواتها وآدابها وتنوعها الإقليمي وبياناتها الرسمية الموثّقة |
| Core Message / Ask / Action | القهوة العربية نظام ضيافة حي وتراث إنساني موثّق يجمع بين طقس المجلس ومهارة التحميص وعراقة المدرجات الجبلية |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction |
| Narration Audio | disabled — default |
| Required Coverage | رمزية الكرم والمجلس؛ مراحل التحضير والمعاميل والدلال الثلاث والتنوع الإقليمي؛ آداب التقديم وهز الفنجان؛ ملف اليونسكو 2015 وتوسيع 2024 مع الأردن؛ البن الخولاني 2022 وعام القهوة السعودية 2022؛ إحصاءات الإنتاج الرسمي لوزارة البيئة 2025 في المناطق الخمس |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: narrative
- **Visual style**: custom
- **Visual Style References**: editorial, photo-editorial
- **Visual Style Behavior**: Majlis Editorial — an RTL Arabic hospitality magazine aesthetic alternating deep roasted-espresso spreads and warm sand-paper pages anchored by a continuous hammered-brass vertical spine on the right edge, crisp editorial serif/sans hierarchy, quiet hairline rules, and full-bleed or arch/oval-framed low-light photography with soft translucent scrims.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F6EFE6 | Warm sand paper primary canvas |
| Secondary background | #231610 | Deep espresso roast dark canvas for hero, dividers, and low-light scenes |
| Primary | #4A2C1D | Roasted coffee brown structural color and headings on light grounds |
| Accent | #C49A45 | Hammered brass gold right spine, ornamental rules, and dark-ground highlights |
| Secondary accent | #7D5A14 | Burnished dark bronze for accessible small labels, numbers, and links on warm sand (contrast ≥ 5.3:1) |
| Body text | #261811 | Primary Arabic body ink on warm sand |
| Secondary text | #665041 | Captions, citations, and muted metadata on warm sand |
| Divider | #D9C8B2 | Hairlines, subtle table borders, and editorial dividers |

## IV. Typography System

- **Title stack**: Times New Roman
- **Body stack**: Segoe UI

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 40 |
| Subtitle | 26 |
| Annotation | 15 |

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Meaning |
| --- | --- |
| `tabler-outline/coffee` | Arabic coffee, finjan, hospitality ritual |
| `tabler-outline/flame` | Roasting fire, hearth, al-kuwar |
| `tabler-outline/users` | Majlis gathering, guests, tribal council |
| `tabler-outline/feather` | Poetry and literary exchange in the majlis |
| `tabler-outline/scale` | Reconciliation, mediation, and balance |
| `tabler-outline/hand-grab` | Right-hand serving and receiving etiquette |
| `tabler-outline/award` | UNESCO Intangible Cultural Heritage recognition |
| `tabler-outline/world` | Multinational heritage dossier and global significance |
| `tabler-outline/mountain` | Mountain agricultural terraces of Jazan and Asir |
| `tabler-outline/seedling` | Shade-grown Khawlani coffee seedlings |
| `tabler-outline/tree` | Fruit-bearing coffee trees |
| `tabler-outline/leaf` | Cardamom, ginger, saffron, and aromatic spices |
| `tabler-outline/sun` | Natural sun-drying of hand-picked cherries |
| `tabler-outline/calendar` | Historical milestones and Year of Saudi Coffee 2022 |
| `tabler-outline/map-pin` | Producing regions and mountain governorates |
| `tabler-outline/external-link` | Official primary source hyperlinks |
| `tabler-outline/clock` | Slow simmering and patient cultivation cycle |
| `tabler-outline/sparkles` | Aroma, honor, and cultural identity |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| `dallah_hero.jpg` | Hammered brass dallah pouring golden Arabic coffee into a white finjan on a sadu cloth against deep roasted brown background | adaptive | user | Existing |
| `dallah_hero_blur.jpg` | Soft blurred atmospheric still life of brass dallah and finjan for tranquil closing or pause spread | adaptive | user | Existing |
| `finjan_hand.jpg` | Right hand presenting a white porcelain finjan with warm brass dallah glow behind, framed cleanly inside an oval portrait | adaptive | user | Existing |
| `roasting_tawa.jpg` | Iron tawa skillet over glowing embers with coffee beans transitioning from green to golden-brown and forged iron mihmas spoon | adaptive | user | Existing |
| `cardamom.jpg` | Fresh green cardamom pods and cracked black seeds beside coarsely ground roasted coffee and brass scoop on dark wood | adaptive | user | Existing |
| `three_dallahs.jpg` | Three hammered brass dallahs arranged right-to-left from largest (khumrah) to medium (talqimah) to smallest (mazallah) | adaptive | user | Existing |
| `terraces.jpg` | Misty mountain agricultural stone terraces in golden morning light with red coffee cherries in the foreground | adaptive | user | Existing |
| `terraces_duo.jpg` | Warm sepia monochrome photograph of mountain stone coffee terraces for heritage backdrop | adaptive | user | Existing |

## Forbidden

- No AI-generated images — reuse only the 8 provided photos in `images/` (user)
- Never print internal fact IDs (such as F001) or workspace source filenames (such as `.md` or `.facts.json`) in visible SVG text (user)
- Never combine the Feb 2024 Jazan branch production metric (>1000 tons) and the Oct 2025 MEWA five-region pure-coffee metric (870 tons) inside the same chart (user)
