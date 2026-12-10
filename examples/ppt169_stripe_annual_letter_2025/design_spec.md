<!-- ppt-master-schema: design-spec/v1 -->
# Stripe 2025 Annual Letter Briefing - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ppt169_stripe_annual_letter_2025 |
| Canvas Format | ppt169 (1280×720) |
| Page Count | 10 |
| Primary Language | en-US |
| Target Audience | Business leaders, founders, investors, and payments/fintech operators who follow the internet economy and want Stripe's 2025 data and perspective in a compact briefing |
| Communication Intent | Inform first, then explain: recap the 2025 internet economy through Stripe's own letter — scale first, then the forces the letter names (the sorting machine and the 2025 startup class, global-by-default businesses, stablecoins, working capital, payments optimization, agentic commerce) — and close on the letter's policy argument about permission |
| Desired Audience Outcome | The audience can cite the headline figures ($1.9 trillion, +34%, ≈1.6% of global GDP), explain each force with one piece of evidence from the letter, and restate the closing argument that growth now depends on applying useful knowledge and on the permission to adopt it |
| Core Message / Ask / Action | In 2025 the sorting machine went into high gear: businesses on Stripe generated $1.9 trillion (+34%), new companies move faster and sell globally from day one, and the next gains come from better financial infrastructure — stablecoins, capital, optimized payments, agentic commerce — provided the "Republic of Permissions" lets it be adopted |
| Delivery Context | Presenter-led executive briefing of about 15 minutes; also circulated afterwards as a reader-led leave-behind |
| Artifact Afterlife | Shared and archived as a reference example; every figure traceable to the cited Stripe letter |
| Reading Mode | balanced |
| Content Strategy | Stay close to the source: re-architect the letter into a ten-page briefing, using only figures, names, and quotes stated in the ingested Stripe 2025 Annual Letter; no outside facts, no invented comparisons; derived complements (e.g. the non-B2B share) are labeled as such |
| Design Style | Stripe-editorial data briefing: alabaster paper field, deep slate ink, Stripe indigo accent, emerald growth marks, hairline grids, two deep-navy anchor pages |
| AI Image Acquisition Path | not applicable — zero AI images (user instruction) |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction (full 10-slide English notes) |
| Custom Animations | enabled — explicit user instruction (animated content groups on all 10 slides, with-previous beats, ≥3 deterministic Morph pairs) |
| Narration Audio | disabled — workflow default; not requested |
| Created Date | 2026-12-10 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | ppt169 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 64 px left/right, 24 px top (running head), 28 px bottom |
| Content Area | x 64–1216, y 176–640 (1152 × 464) below a running head and title block |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: pyramid
- **Mode Behavior**: Conclusion-first briefing that follows the letter's own chapter order: every page title states the finding, a one-line standfirst gives its strongest number, and the body shows the letter's evidence beneath it; the deck opens with scale, walks the letter's chapters as one argument about acceleration, and resolves on the letter's closing claim about permission. Figures are contextualized only with comparisons the letter itself makes.
- **Visual style**: custom
- **Visual Style References**: editorial, data-journalism
- **Visual Style Behavior**: Economist-meets-Stripe financial long-read. Alabaster paper field with deep-slate ink; a running chapter rail across the top of every chapter page with an indigo indicator that advances chapter by chapter; Cambria serif assertion headlines and hero numerals against a clean Arial body; charts are the page spine, laid on hairline grids with direct labels instead of boxed dashboards; KPI stacks separated by hairline rules rather than heavy cards; white panels only where a group must own its content; indigo marks focus, emerald marks growth, red only for decline; two deep-navy anchor pages (cover, close) give rhythm. Flat surfaces, no glow, no decorative shadow; muted source line on every data page.
- **Theme**: The letter as a data-journalism briefing — one chapter rail carries the reader through the letter's seven chapters, and each page lands one finding with Stripe's own numbers.
- **Tone**: Authoritative, precise, optimistic but evidence-led.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F8F9FB | Alabaster paper field on all chapter pages |
| Secondary background | #FFFFFF | White panels and table body where a group must own its content |
| Primary | #0A2540 | Deep slate ink: headlines, primary numerals, navy anchor fields |
| Accent | #635BFF | Stripe indigo: focus bars, chapter indicator, highlighted figures |
| Secondary accent | #00A878 | Emerald growth marks: positive bars and large growth numerals |
| Body text | #0A2540 | Body copy |
| Secondary text | #425466 | Standfirsts, captions, axis labels, source lines |
| Divider | #CBD5E1 | Rules between KPI rows and section separators |

Additional recurring roles (deck-level anchors, projected to the lock):

| Role | HEX | Purpose |
| --- | --- | --- |
| Grid | #E2E8F0 | Chart gridlines and table hairlines |
| Negative | #DF1B41 | Decline values only (e.g. loans under $1M, −5%) |
| Series alt | #B9B5FF | Comparison / context series tint of indigo |
| Navy text muted | #ADBDCC | Secondary text on the navy anchor fields |
| Positive text | #007A5A | Small-size growth text on light fields (AA-safe emerald) |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | editorial serif with lining figures | Cambria | — | serif |
| Body | neutral grotesque sans | Arial | — | sans-serif |
| Display | serif hero numerals | Cambria | — | serif |

- **Title stack**: Cambria, serif
- **Body stack**: Arial, sans-serif
- **Display stack**: Cambria, serif
- **Role rationale**: Display, hero number, and KPI hero numerals share the Cambria title family so numbers read as editorial headlines with lining figures; kicker and footnote stay on Arial.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 22 |
| Title | 38 |
| Subtitle | 28 |
| Annotation | 18 |
| Lead | 24 |
| Footnote | 14 |
| Kicker | 16 |
| KPI hero | 44 |
| Hero number | 72 |
| Cover title | 54 |
| Display | 150 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: running chapter rail → assertion headline → one-line standfirst with the strongest number → chart or table spine → sidebar evidence → muted source line.
- **Composition tendency**: asymmetric two-region pages (dominant chart or table + narrow evidence column) on chapter pages; navy full-field anchors for the cover and the close; one staircase construction for the five agentic levels.
- **Cross-page continuity**: the chapter rail and its indigo indicator recur on P03–P10 and advance one chapter at a time; the cover's $1.9 trillion hero numeral re-seats as the P02 lead KPI; the P05 stablecoin handoff becomes the P06 standfirst.
- **Spacing posture**: dense but grid-disciplined on chapter pages; generous on anchors.
- **Spacing anchors**: page margin 64 px; block gap 24 px; column gutter 40 px; corner radius 6 px; body leading 1.45×.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| icons/tabler-outline/world.svg | global reach, countries |
| icons/tabler-outline/rocket.svg | startups, launch velocity |
| icons/tabler-outline/robot.svg | agents, agentic commerce |
| icons/tabler-outline/coin.svg | stablecoins, money |
| icons/tabler-outline/trending-up.svg | growth |
| icons/tabler-outline/building-bank.svg | banks, lending |
| icons/tabler-outline/credit-card.svg | cards, authorization |
| icons/tabler-outline/wallet.svg | wallets |
| icons/tabler-outline/shield-check.svg | fraud prevention, trust |
| icons/tabler-outline/device-mobile.svg | apps |
| icons/tabler-outline/code.svg | developers, code |
| icons/tabler-outline/users.svg | people, users |
| icons/tabler-outline/bolt.svg | speed |
| icons/tabler-outline/shopping-cart.svg | checkout, commerce |
| icons/tabler-outline/scale.svg | regulation, balance |
| icons/tabler-outline/building-store.svg | businesses |
| icons/tabler-outline/receipt.svg | billing, revenue |
| icons/tabler-outline/git-commit.svg | code pushes |
| icons/tabler-outline/chart-line.svg | trends |
| icons/tabler-outline/world-dollar.svg | cross-border payments |
| icons/tabler-outline/pig-money.svg | capital, savings |
| icons/tabler-outline/cash-banknote.svg | funding |
| icons/tabler-outline/clock-hour-3.svg | time delay |
| icons/tabler-outline/gavel.svg | rules, permissions |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | chart | horizontal_bar_chart | Share of each market tier running on Stripe |
| P03 | chart | column_chart | Ecommerce vs brick-and-mortar real US sales growth over 3 years |
| P04 | chart | horizontal_bar_chart | 2025 acceleration signals in percent growth |
| P05 | chart | horizontal_bar_chart | Years from launch to the first international step |
| P06 | chart | donut_chart | Estimated B2B share of ~$400B stablecoin payments volume |
| P07 | chart | column_chart | Change in US business loans since 2010 by loan size |
| P08 | table | record_table | Payments-optimization evidence: business, change, measured result |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## IX. Content Outline

### Part 1: Scale

#### Slide 01 - Cover

- **Audience move**: from "another annual letter" → "2025 was an acceleration year, and here is the number that proves it"
- **Relationships**: none
- **Composition**: deep-navy full field; kicker, then the $1.9 trillion hero numeral as the dominant mark, the assertion title beneath, letter date and authorship at the foot
- **Title**: The sorting machine went into high gear
- **Core message**: Businesses on Stripe generated $1.9 trillion in 2025, up 34% — equivalent to roughly 1.6% of global GDP.
- **Content**: kicker "Stripe · 2025 Annual Letter" · hero "$1.9 trillion" · "total volume on Stripe in 2025 · up 34% from 2024 · ≈1.6% of global GDP" · "Letter from Patrick and John · February 24, 2026" · source credit
- **Cover impact**: the $1.9 trillion hero number (binding); composition as above (Reference)
- **Motion suggestion**: the hero numeral is the Morph candidate that re-seats as the lead KPI on Slide 02

#### Slide 02 - Scale across the economy

- **Audience move**: from a single big number → seeing Stripe as infrastructure under every tier of the internet economy
- **Relationships**: membership — the market tiers (Dow, Nasdaq 100, new Delaware corporations) as parts of Stripe's reach; KPIs are parallel facts
- **Composition**: left KPI stack led by the re-seated $1.9T numeral; right a horizontal bar chart of tier penetration
- **Title**: Stripe now runs under every tier of the internet economy
- **Core message**: More than 5 million businesses — from the top AI companies to 90% of the Dow — run on Stripe's programmable financial services.
- **Content**: $1.9T total volume, +34% · 5M+ businesses directly or via platforms · Link used by 200M+ people · 350+ product updates · Revenue suite on track for a $1B annual run rate · chart: 90% of the Dow Jones Industrial Average, 80% of the Nasdaq 100, 25% of all Delaware corporations created with Stripe Atlas
- **Visualization**: `market-reach` horizontal bar chart — three tiers in percent
- **Native-ready**: market-reach=yes
- **Motion suggestion**: hero numeral continues from Slide 01 (Morph candidate)

### Part 2: The sorting machine

#### Slide 03 - The sorting machine

- **Audience move**: from "growth is broad" → "growth is concentrating in a cohort that is pulling away"
- **Relationships**: contrast — ecommerce vs brick-and-mortar; membership — the profit-concentration facts as instances of one pattern
- **Composition**: dominant two-column chart with direct labels; evidence column of three concentration facts
- **Title**: Markets are now sorting winners from losers faster
- **Core message**: Winners are anointed more quickly and intensely; in US retail, ecommerce grew 30% over three years while brick-and-mortar grew 5%.
- **Content**: chart: real US sales growth over the past 3 years — ecommerce +30%, brick-and-mortar +5% · most profitable third of US public companies = two-thirds of total market cap, highest since 1963 · top 10% of the S&P 500 ≈ 59% of index profits · software, computers and data-center investment drove nearly half of US GDP growth in 2025
- **Visualization**: `retail-split` column chart — two categories, percent growth
- **Native-ready**: retail-split=yes
- **Motion suggestion**: the chapter-rail indicator first appears here at "Sorting machine" and advances on each later page

#### Slide 04 - The 2025 startup class

- **Audience move**: from macro concentration → "the newest companies on Stripe are the fastest ever"
- **Relationships**: membership — acceleration signals as parallel evidence of one expansion
- **Composition**: horizontal bar chart of acceleration signals beside a stack of cohort KPIs
- **Title**: The 2025 startup class is the fastest-moving cohort yet
- **Core message**: The 2025 cohort grew around 50% faster than the 2024 cohort, and twice as many companies reached $10M ARR within 3 months of launch.
- **Content**: KPIs: ~50% faster growth than the 2024 cohort · 2× companies reaching $10M ARR within 3 months · 57% of new companies based outside the US · 100,000+ claimable sandboxes · chart: iOS apps released Dec 2025 +60% YoY · GitHub pushes Q3 2024→Q3 2025 +41% (vs 10–12% in prior years) · Atlas company formations +41% · Atlas startups charging first customer within 30 days: 20% in 2025, up from 8% in 2020
- **Visualization**: `acceleration-signals` horizontal bar chart — three growth signals in percent
- **Native-ready**: acceleration-signals=yes
- **Motion suggestion**: chapter indicator holds at "Sorting machine" (same chapter)

### Part 3: Forces reshaping the internet economy

#### Slide 05 - Global by default

- **Audience move**: from "go global later" → "the domestic market is now the internet itself"
- **Relationships**: contrast — the old sequential playbook vs launching globally by default; order — years to first international step
- **Composition**: left bar chart of historical delays; right "now" evidence column; a handoff strip to stablecoins at the foot
- **Title**: Going global took decades; now it happens on day one
- **Core message**: The country-by-country model has melted away; among Stripe businesses with mostly international revenue, 30% comes from outside the home market and the top 10 economies.
- **Content**: chart: Coca-Cola 20 years (Cuba), McDonald's 27 (Canada), Starbucks 16 (Canada), Facebook 5 (international currency support), Google 4 (first GBP payment) · now: localized checkout in 100+ countries simultaneously · 120+ payment methods · 30% of revenue from the "long tail" of countries · Gamma's Indian revenue +22% the month it accepted UPI · handoff: Financial Accounts launched in 100+ countries on day one, largely thanks to stablecoins
- **Visualization**: `years-to-global` horizontal bar chart — five companies, years
- **Native-ready**: years-to-global=yes
- **Motion suggestion**: chapter indicator advances; the stablecoin handoff strip is the Morph candidate that becomes the Slide 06 standfirst

#### Slide 06 - Stable progress

- **Audience move**: from "crypto is volatile" → "stablecoin payments are real, growing infrastructure"
- **Relationships**: contrast — Bitcoin price down vs stablecoin volume doubling; membership — B2B share within total volume
- **Composition**: donut chart of the B2B share at left; right column with the divergence and Stripe's stablecoin stack; a Tempo strip
- **Title**: Crypto winter, stablecoin summer
- **Core message**: Stablecoin payments volume doubled to around $400 billion in 2025, an estimated 60% of it B2B, even as Bitcoin fell.
- **Content**: donut: est. 60% B2B · 40% other (derived complement) of ~$400B · Bitcoin now down 50% from October · Bridge volume more than quadrupled · Privy powers 110M+ programmable wallets · Phantom (20M MAU) rolling out stablecoin-backed cards via Bridge · Tempo: payments blockchain with dedicated payment lanes and sub-second finality; Bitcoin processes fewer than 10 transactions per second, while agents may need more than one million
- **Visualization**: `stablecoin-mix` donut chart — two parts of ~$400B
- **Native-ready**: stablecoin-mix=yes
- **Motion suggestion**: the stablecoin handoff from Slide 05 re-seats as this page's standfirst; chapter indicator advances

#### Slide 07 - Working capital's working

- **Audience move**: from "capital is a background condition" → "capital access measurably changes how fast businesses grow"
- **Relationships**: contrast — large loans up vs small loans down; link — capital access → growth (randomized study)
- **Composition**: left column chart of loan divergence with OECD context; right Stripe Capital evidence with one hero numeral
- **Title**: Small firms lack capital, and capital speeds growth
- **Core message**: Since 2010 US loans above $1M are up 68% while loans under $1M are down 5%; businesses that accepted Stripe Capital offers grew 27 percentage points faster.
- **Content**: chart: loans ≥ $1M +68%, loans < $1M −5% since 2010 · OECD GDP per capita growth 1.0% since 2008 vs 2.8% for 1961–2007 · US small-business loan approvals 41%, down from 50% in 2015 · Stripe Capital: funding volume +45% (2024→2025), 81,000+ businesses supported · +27 pp faster growth in a randomized study · low-credit-score businesses grew 11–18 pp faster
- **Visualization**: `loan-divergence` column chart — two loan sizes, percent change
- **Native-ready**: loan-divergence=yes
- **Motion suggestion**: chapter indicator advances

#### Slide 08 - Escaping low revenue mode

- **Audience move**: from "growth needs splashy campaigns" → "payments optimization is a near-guaranteed revenue lever"
- **Relationships**: contrast — award-winning ads vs payments optimization; membership — evidence rows
- **Composition**: narrow left sidebar on the ad examples; dominant evidence table at right
- **Title**: Optimized payments beat splashy ads as a growth lever
- **Core message**: Most businesses run in "low revenue mode"; optimizing payments is among the highest-ROI growth activities, with measured gains in acceptance, authorization and conversion.
- **Content**: sidebar: Gillette's Silver Lion ad (2019) → P&G $8B write-down · Indian Railways' Grand Prix campaign shut after 8 weeks with "no discernible increase in ticket sales" · table rows: Gatwick Airport +2.5 pp acceptance · FICO +1 pp authorization · Ro +2% auth rates, −3% disputes · Microsoft meaningful auth-rate increase, routing more volume to Stripe · BLIK in Poland +46% checkout conversion · Pix in Brazil +31% conversion uplift
- **Visualization**: `optimization-evidence` record table — business, change, measured result
- **Native-ready**: optimization-evidence=yes
- **Motion suggestion**: chapter indicator advances

#### Slide 09 - The five levels of agentic commerce

- **Audience move**: from "agentic commerce is hype" → "a staged ladder, with the industry at levels 1–2 and the rails being built now"
- **Relationships**: order — Level 1 → Level 5; membership — Stripe's four building blocks
- **Composition**: ascending five-step staircase with a "today" callout at levels 1–2; a strip of four building blocks below
- **Title**: Five levels of agentic commerce: we are at levels 1–2
- **Core message**: Agentic commerce builds up in small chunks from form-filling to anticipation; universal interoperability decides the ascent.
- **Content**: L1 Eliminating web forms — the agent types and clicks "buy" for you · L2 Descriptive search — you describe situations, not products · L3 Persistence — you stop reintroducing yourself · L4 Delegation — you stop choosing altogether · L5 Anticipation — there is no prompt · today: the edge of levels 1 and 2 · built in 2025: Agentic Commerce Protocol (with OpenAI) · Shared Payment Tokens · Agentic Commerce Suite · machine payments
- **Motion suggestion**: chapter indicator advances; the steps reveal in level order

### Part 4: Close

#### Slide 10 - A Republic of Permissions

- **Audience move**: from the evidence of acceleration → the letter's conclusion that permission, not possibility, is now the constraint
- **Relationships**: link — four "promise … but only if" conditions; none beyond that
- **Composition**: deep-navy anchor; quote block dominant, four condition rows, closing line and full source credit
- **Title**: A Republic of Permissions
- **Core message**: Growth is contingent on applying useful knowledge; synthetic impediments to adoption will become increasingly costly.
- **Content**: quote: "Today, we inhabit a Republic of Permissions: a filtering sieve of nonmarket aggregators." · AI drug discovery — only if clinical trials get faster and cheaper · European entrepreneurs — only if burdens such as the EU AI Act are curtailed · next-generation nuclear — only if vetocratic regimes are overhauled · autonomous transport — only if local ordinances don't harden into a blockade · close: "the next decade will look very different to those just gone by" · Source: Stripe 2025 Annual Letter (stripe.com/annual-updates/2025)
- **Closing impact**: takeaway that permission is now the binding constraint on the internet economy's next decade (binding); composition as above (Reference)
- **Hyperlinks**: "stripe.com/annual-updates/2025" → https://stripe.com/annual-updates/2025
- **Motion suggestion**: chapter indicator reaches the final chapter "Permissions"

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: one conclusion-first paragraph per slide plus supporting facts and a transition; every figure must come verbatim from the Stripe 2025 Annual Letter; attribute naturally ("the letter reports…")
- **Total duration**: about 15 minutes (≈90 seconds per slide)
- **Notes style**: formal, conversational briefing
- **Presentation purpose**: inform and explain the 2025 internet economy through Stripe's letter, closing on its argument about permission
