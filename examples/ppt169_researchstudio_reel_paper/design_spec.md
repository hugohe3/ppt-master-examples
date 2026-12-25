<!-- ppt-master-schema: design-spec/v1 -->
# ResearchStudio-Reel Paper Reading - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | rebuild_researchstudio_reel_paper_20261225 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 18 |
| Primary Language | en-US |
| Target Audience | Researchers and engineers in a research lab group meeting and paper reading seminar |
| Communication Intent | Present ResearchStudio-Reel (arXiv:2607.04438v2) in constructive academic order — research gaps, prior work, five-skill architecture, benchmark results, qualitative comparison, operational costs, applications, and limitations — so peers can verify every claim against source evidence |
| Desired Audience Outcome | Understand the shared-grounding, native-editable, and experience-level convergence design, evaluate aesthetics-vs-comprehension and runtime trade-offs, and judge fit for lab dissemination or reading groups |
| Core Message / Ask / Action | ResearchStudio-Reel turns one paper PDF into a print-ready conference poster, narration-aligned talk video, and bilingual Word blog from one Paper2Assets bundle and binds them in Paper2Reel, leading automated poster aesthetics (3.56 vs 3.03 author ground-truth) while keeping every deliverable native-editable |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Template Application | Apply the installed academic-research style workspace for constructive research ordering (question, prior work, method, observed results, interpretation, limitations, conclusion), assertion-led titles verified against on-slide evidence, consistent condition-to-color encoding across all charts and tables, and decoration-free Swiss minimal geometry on a flat canvas |
| Template Reuse Scope | style |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit request |
| Custom Animations | enabled — explicit request |
| Narration Audio | disabled — default |
| Required Coverage | Last-mile gaps G1–G3 and prior-work capability audits (Tables 2–3); five-skill system (Figure 2) covering Paper2Assets, Paper2Poster with staged-fill loop (Figures 3–4), Paper2Video (Figure 5), Paper2Blog (Figure 7), and Paper2Reel (Figure 9); 100-paper Paper2Poster benchmark (Tables 1 & 5), aesthetics-vs-PaperQuiz frontier, qualitative comparison (Figure 10), per-stage runtime and token cost (Table 4), applications, failure modes L1–L5, and clickable verified source links |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: custom
- **Mode References**: instructional, pyramid
- **Mode Behavior**: Build the argument in the constructive order a research audience expects — question, prior work, system overview, five-skill decomposition, observed results, controlled analysis, operational profile, applications, limitations, and conclusion — while holding every slide to pyramid claim discipline with assertion titles backed directly by on-slide figures, charts, or tables.
- **Visual style**: swiss-minimal

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FFFFFF | Primary Swiss academic white canvas |
| Secondary background | #F3F5F8 | Subtle structured panels and table bands |
| Primary | #111827 | Structural headings, primary rules, and high-contrast ink |
| Accent | #1D4ED8 | Cobalt blue — Reel (Claude Code) series and primary semantic emphasis |
| Secondary accent | #0E9F8A | Teal — Reel (Codex) series and converged-state indicator |
| Body text | #1F2937 | Primary readable body copy |
| Secondary text | #526071 | Captions, Fig./Table annotations, axis ticks, and source lines |
| Divider | #D8E0EA | Hairline modular grid rules and table borders |

## IV. Typography System

- **Title stack**: Arial
- **Body stack**: Arial

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 18 |
| Title | 32 |
| Subtitle | 22 |
| Annotation | 14 |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| poster_beit.jpg | Paper2Poster deliverable showcase (BEiT conference poster example) | no-crop | user | Existing |
| video_frame_citransnet.jpg | Paper2Video deliverable frame (CITransNet slide with spotlight laser cue) | no-crop | user | Existing |
| blog_docx_en.jpg | Paper2Blog deliverable showcase (BEiT English Word DOCX page) | no-crop | user | Existing |
| fig2_pipeline.png | Fig. 2 — ResearchStudio-Reel five-skill end-to-end architecture pipeline | no-crop | user | Existing |
| fig3_poster_pipeline.png | Fig. 3 — Paper2Poster orthogonal composition, staged-fill loop, and finishing pipeline | no-crop | user | Existing |
| fig4a_fill_initial.png | Fig. 4a — Staged-fill loop initial draft showing 128% and 132% OVERFLOW verdicts | no-crop | user | Existing |
| fig4b_fill_progress.png | Fig. 4b — Staged-fill loop in progress showing Method 96% FULL and mid-panel adjustments | no-crop | user | Existing |
| fig4c_fill_done.png | Fig. 4c — Staged-fill loop completed showing 94%–98% FULL panels across right columns | no-crop | user | Existing |
| fig5_video_pipeline.png | Fig. 5 — Paper2Video narration pacing, ppt-master authoring, visual cues, and rendering pipeline | no-crop | user | Existing |
| fig7_blog_pipeline.png | Fig. 7 — Paper2Blog evidence map, bilingual EN/ZH drafts, and editorial QA loop | no-crop | user | Existing |
| fig9_reel_interaction.jpg | Fig. 9 — Paper2Reel interactive viewer: hover highlight state and synchronized video+blog modal | no-crop | user | Existing |
| fig10a_author_gt.jpg | Fig. 10a — Qualitative comparison panel: Author ground-truth poster | no-crop | user | Existing |
| fig10b_claude_max.jpg | Fig. 10b — Qualitative comparison panel: Claude Code (claude-opus-4.8), max reasoning | no-crop | user | Existing |
| fig10c_claude_48.jpg | Fig. 10c — Qualitative comparison panel: Claude Code (claude-opus-4.8), high reasoning | no-crop | user | Existing |
| fig10d_claude_47.jpg | Fig. 10d — Qualitative comparison panel: Claude Code (claude-opus-4.7), high reasoning | no-crop | user | Existing |
| fig10e_claude_46.jpg | Fig. 10e — Qualitative comparison panel: Claude Code (claude-opus-4.6), high reasoning | no-crop | user | Existing |
| fig10f_codex.jpg | Fig. 10f — Qualitative comparison panel: Codex (gpt-5.5), default effort | no-crop | user | Existing |

## IX. Content Outline

### Part 1: Problem, Positioning & System Overview

#### Slide 01 - ResearchStudio-Reel: Paper to Poster, Video, and Blog

- **Audience move**: Orient peers immediately to the paper's thesis, metadata, and the three concrete native-editable outputs generated from a single PDF.
- **Relationships**: membership (one paper PDF maps to three concrete native artifacts: poster PPTX, narrated video MP4/PPTX, bilingual Word DOCX)
- **Rhythm**: anchor
- **Cover impact**: Pair the Swiss architectural paper title, arXiv:2607.04438v2 metadata, and headline metric strip (3.56 vs 3.03 VLM aesthetics; 74% & 95% win rates) with a crisp triad preview of actual deliverables (`poster_beit.jpg`, `video_frame_citransnet.jpg`, `blog_docx_en.jpg`).
- **Title**: ResearchStudio-Reel: Automate the Last Mile of Research from Paper to Poster, Video, and Blog
- **Core message**: One paper PDF feeds five composable skills to produce native-editable poster, video, and bilingual blog packages bound into a single interactive viewer.
- **Content**: arXiv:2607.04438v2 [cs.CV], 19 Jul 2026; Hugo He, Lingao Xiao, Yalun Dai, Yangyu Huang, et al. (Microsoft Research, NUS, NTU, Tsinghua, PKU, SJTU, Westlake, CFAR A*STAR); deliverable triad: Poster (`poster_beit.jpg`), Talk Video (`video_frame_citransnet.jpg`), Bilingual Blog (`blog_docx_en.jpg`); MIT open-source project link.
- **Hyperlinks**: Project page -> https://aka.ms/ResearchStudio; Paper arXiv -> https://arxiv.org/abs/2607.04438

#### Slide 02 - Three Structural Gaps Block Last-Mile Research Dissemination

- **Audience move**: Shift from viewing outputs to diagnosing why stitching existing single-format generators still fails authors after acceptance.
- **Relationships**: contrast (three structural failure gaps G1–G3 mapped 1-to-1 against ResearchStudio-Reel architectural remedies)
- **Rhythm**: dense
- **Title**: Turning accepted papers into multi-format dissemination exposes three structural gaps
- **Core message**: Generating multiple formats is insufficient unless extraction is shared (G1), sources stay native-editable (G2), and finished artifacts converge interactively (G3).
- **Content**: Post-acceptance crunch across conference poster, virtual talk video, and social/lab blog; G1 Shared Grounding (avoid duplicated figure cropping & mismatched metadata via Paper2Assets); G2 Native Editability (deliver native PowerPoint & Word files authors revise without regenerating); G3 Experience-Level Convergence (bind poster regions, video clips, captions, and blog passages via Paper2Reel); three technical substrates: Claude Code & Codex skill runtimes, deterministic renderers (Playwright/Chromium, LibreOffice+ffmpeg, python-docx), and Edge TTS.

#### Slide 03 - Prior Systems Isolate Single Formats Without Native Alignment

- **Audience move**: Locate ResearchStudio-Reel precisely among commercial tools, single-artifact research pipelines, and concurrent multi-artifact suites.
- **Relationships**: contrast (capability audit across video tools Table 2 and four-bucket dissemination landscape positioning §5)
- **Rhythm**: dense
- **Title**: Existing tools isolate single formats, leaving editability and cross-artifact alignment unsolved
- **Core message**: Prior poster, video, and blog tools emit isolated outputs without combining shared grounding, native PPTX/DOCX editability, visual/layout gates, and interactive convergence.
- **Content**: Table 2 Paper2Video capability audit across Deck Tools (Gamma/Canva: PPTX only), Video Tools (Synthesia/HeyGen: Duration & Audio), VideoAgent [5] (PPTX, Duration, Audio), PaperTalker [4] (Visual Cue, Audio), Preacher [6] (Audio), PresentAgent [26,27] (Audio), and ResearchStudio-Reel (all 4: Visual Cue, PPTX, Duration, Audio); four-bucket landscape audit (§5 & Table 3): Poster systems (Paper2Poster/P2P/PosterGen), Video/Slide systems, Blog/Summary systems (TLDR/NotebookLM/Papers-to-Posts — none ship paired bilingual editable DOCX with rendered layout QA), and Multi-Artifact Suites (PaperX [11], concurrent OmniPresent [12]) vs. ResearchStudio-Reel's shared bundle + native PPTX/DOCX + Paper2Reel convergence.
- **Native-ready**: p03-video-capability-table=yes; p03-landscape-positioning-table=yes

#### Slide 04 - Five Composable Skills Share One Bundle and Converge at the Experience Layer

- **Audience move**: Establish the full system blueprint (Fig. 2) so peers can track where each skill sits across the next six deep-dive slides.
- **Relationships**: order (PDF -> Paper2Assets shared bundle -> parallel Paper2Poster / Paper2Video / Paper2Blog generators -> Paper2Reel interactive viewer)
- **Rhythm**: anchor
- **Title**: Five composable skills turn one PDF into three editable artifacts and one interactive viewer
- **Core message**: One upstream Paper2Assets pass grounds three independent native generators whose deliverables converge in Paper2Reel without re-parsing the PDF.
- **Content**: Full-width Fig. 2 (`fig2_pipeline.png`) illustrating Skills vs. Artifacts; explicit boundary of each skill (`Paper2Assets`, `Paper2Poster`, `Paper2Video`, `Paper2Blog`, `Paper2Reel`); invariant section IDs, figure handles, and claim anchors shared across all outputs; testable artifact-specific release gates.
- **Motion suggestion**: Introduce persistent 5-skill progression rail (`morph-skill-rail`) at overview state, preparing Morph glides across P04->P05->P06->P07->P08->P09->P10.

### Part 2: Five-Skill System Architecture

#### Slide 05 - Skill 1 · Paper2Assets Enforces Single-Owner Grounding (G1)

- **Audience move**: Understand how upstream single-owner extraction prevents downstream figure drift and repeated cleanup cost.
- **Relationships**: order (4 idempotent extraction stages feeding a single canonical bundle schema consumed verbatim by all downstream skills)
- **Rhythm**: dense
- **Title**: Paper2Assets eliminates duplicate cropping and locks cross-artifact section and figure IDs
- **Core message**: Running deterministic stripping plus visual-AI decaption and fresh-context verification once guarantees every downstream artifact cites identical clean figures and reading-order narration.
- **Content**: Four idempotent stages: (1) text, captions, and column-aware figure crops; (2) first-page/arXiv metadata + structured 9-section summary (Problem, Motivation, Contribution, Method, Dataset/Benchmark, Key Result, Ablation, Headline Numbers, Takeaway — each with essential, supplementary, and spoken script); (3) Wikimedia Commons institute logos, Wikidata venue logo (hidden if unresolved), and QR codes; (4) deterministic prefix + visual-AI tight crop + fresh-context sub-agent verifier (with raw backup & multi-figure split). Canonical bundle table mapping files (`paper.txt`, `figures/` & `figures.json`, `metadata.json`, `paper_spec.md`, `narration.json`, `logos/` & `qr/`) to downstream consumers.
- **Native-ready**: p05-assets-contract-table=yes
- **Motion suggestion**: Morph `morph-skill-rail` active bar from P04 Overview to Skill 1 (`Paper2Assets`).

#### Slide 06 - Skill 2 · Paper2Poster Replaces Template Banks with Orthogonal Composition

- **Audience move**: Grasp how Paper2Poster solves template explosion (A1), figure sizing (A4), and native PPTX fidelity (A5) before examining the fill loop.
- **Relationships**: membership (4 orthogonal build axes + author preference rules + live DOM-to-PPTX bridge producing 4 coupled poster deliverables)
- **Rhythm**: dense
- **Title**: Orthogonal composition and a DOM-to-PPTX bridge replace combinatorial poster templates
- **Core message**: Composing posters across four independent axes and converting live DOM geometry into native shapes, replaceable figures, and editable equations delivers print-ready and author-editable outputs together.
- **Content**: Fig. 3 (`fig3_poster_pipeline.png`) end-to-end poster flow; four orthogonal axes: column layout (full/half/3-col, switching to 3-col for >3 high-signal figures), 11 CSS themes, 5 header variants (uniform generous logo height), 1-QR/2-QR Scan-to-Read (dropped if crowded); venue formats (60×36 in ICML/NeurIPS/CVPR vs A0 portrait ACL) and light academic default; live DOM-to-PPTX bridge preserving bold/italic text frames, replaceable pictures, native equations, and styled cards; mandatory 4-artifact deliverables gate (HTML, PDF, PNG, PPTX) + optional audio.
- **Motion suggestion**: Morph `morph-skill-rail` active bar from Skill 1 to Skill 2 (`Paper2Poster`).

#### Slide 07 - Paper2Poster Staged-Fill Loop Converges Layouts Without Flooding Context

- **Audience move**: Verify how discrete categorical verdicts (A2) and snippet-only editing (A3) bring underfilled or overflowing drafts cleanly into the 90–98% band.
- **Relationships**: order (Fig. 4a initial overflow -> Fig. 4b active fill-loop edits -> Fig. 4c converged 94–98% FULL poster alongside 5 discrete verdict bands)
- **Rhythm**: dense
- **Title**: Discrete fill verdicts converge posters to 90–98% density without re-reading the full page
- **Core message**: Quantizing `fullRatio = h_content / h_card` into five categorical verdicts with snippet-only edits, figure height floors, and a ~12-round circuit breaker stabilizes convergence while render-time whitespace expansion finishes visual fill.
- **Content**: Fig. 4a–c triptych (`fig4a_fill_initial.png` 128%/132% OVERFLOW, `fig4b_fill_progress.png` Method 96% FULL, `fig4c_fill_done.png` 94%–98% FULL on Latent Diffusion Models poster); 5-band verdict table: EMPTY (<0.70, promote withheld/optional section), SPARSE (0.70–0.90, polish up prose/widget), FULL (0.90–0.98, target band untouched), SPILLAGE (0.98–1.10, tighten prose), OVERFLOW (>1.10, drop supplementary/optional block); anti-oscillation guards (signed pixel delta, no-repeat overshoot block, ~12-round circuit breaker, render-time whitespace expand toward 98% without moving column bottoms); figure-fill floor (≥90% of card on one axis in loop; ≥70% diagram spec); optional RRP reading-comprehension gate and canvas-size PDF check.
- **Native-ready**: p07-fill-verdict-table=yes
- **Motion suggestion**: Morph `morph-skill-rail` staying on Skill 2 (`Fill Loop` sub-tag).

#### Slide 08 - Skill 3 · Paper2Video Produces Editable, Cue-Aligned Media Bundles

- **Audience move**: See how Paper2Video turns `ppt-master` decks into duration-controlled, spotlight-guided, and section-addressable video packages (B1–B5).
- **Relationships**: order (Paper2Assets -> duration-planned script -> ppt-master SVG/PPTX deck -> audio/word timings & spotlight cues -> clean & captioned MP4s + package gate)
- **Rhythm**: dense
- **Title**: Duration-planned narration and spotlight laser cues yield an editable, addressable video bundle
- **Core message**: Delegating slide authoring to `ppt-master` while adding pre-TTS pacing, normalized `spotlight_laser` cues, dual captioned/clean MP4s, and `timeline.json` makes generated talk videos both revisable and seekable.
- **Content**: Fig. 5 (`fig5_video_pipeline.png`) overview + real delivered frame `video_frame_citransnet.jpg` showing `spotlight_laser` focus; three root deliverables (`video.pptx`, `video.mp4` burned-in captions, `video_no_subtitles.mp4` clean source for Paper2Reel); intermediates under `assets/` (`timeline.json`, `visual_cues.json`, per-section MP3s, word timings, duration reports); `check_video_package.py` deterministic gate verifying audio presence, tolerance-bounded duration without unsafe global speed-ups, non-identical subtitled vs raw MP4, rejection of word-sized highlight boxes, and rendered frame overflow/blank checks.
- **Motion suggestion**: Morph `morph-skill-rail` active bar from Skill 2 to Skill 3 (`Paper2Video`).

#### Slide 09 - Skill 4 · Paper2Blog Generates Paired EN/ZH Word Articles Under Layout QA

- **Audience move**: Inspect how Paper2Blog prevents bilingual factual drift and delivers editor-ready Word documents rather than raw markdown summaries (C1–C5).
- **Relationships**: order (shared evidence map -> separate EN research-blog & ZH WeChat outlines with 3–7 shared figures -> fixed-name DOCX assembly -> structural & rendered visual QA gate)
- **Rhythm**: dense
- **Title**: One shared evidence map produces native-register EN and ZH Word articles with visual QA
- **Core message**: Writing English and Chinese drafts separately from one shared evidence map and verifying numeric/figure parity plus rendered DOCX pagination yields editor-ready Word deliverables.
- **Content**: Fig. 7 (`fig7_blog_pipeline.png`) pipeline strip + delivered English Word document showcase (`blog_docx_en.jpg`, BEiT ICLR 2022); shared evidence map (hook, method, claims, numbers, limits, traceable paper/code links — omits missing facts rather than guessing); language-specific registers (restrained ZH WeChat public-account style vs. neutral EN technical blog) using the same 3–7 embedded figures; deterministic DOCX gate checking Latin/Chinese font declarations, absence of placeholder text, cross-language figure/number/term parity, underfilled images, orphan tails, and strict rendered-page inspection for near-blank or bottom-sparse pages.
- **Motion suggestion**: Morph `morph-skill-rail` active bar from Skill 3 to Skill 4 (`Paper2Blog`).

#### Slide 10 - Skill 5 · Paper2Reel Converges Deliverables at the Experience Level (G3)

- **Audience move**: Complete the system walkthrough by seeing how Paper2Reel turns three independent artifacts into one poster-first interactive viewer.
- **Relationships**: link (canonical `section_id` alignment sidecar binds poster block <-> slide thumbnails <-> raw video [t_start, t_end] & sidecar captions <-> EN/ZH blog block)
- **Rhythm**: dense
- **Title**: Paper2Reel binds poster sections, video moments, captions, and bilingual blogs into one viewer
- **Core message**: Rather than generating a fourth summary, Paper2Reel reads an explicit alignment sidecar to provide poster-first hover/modal navigation while keeping native PPTX, MP4, and DOCX files downloadable.
- **Content**: Full-width Fig. 9 (`fig9_reel_interaction.jpg`) showing (1) poster hover highlight dimming neighbors and (2) double-click synchronized split-pane modal (draggable splitter, raw `video_no_subtitles.mp4` + toggleable sidecar captions avoiding double subtitles, clickable slide thumbnails, EN/ZH blog toggle); bundle completeness (auto-invokes missing upstream skills on partial input; copies assets into `poster/`, `media/`, `slides/`, `blog/`, `downloads/`); static + headless-browser QA over a range-capable preview server plus direct file-protocol disk check.
- **Motion suggestion**: Morph `morph-skill-rail` active bar from Skill 4 to Skill 5 (`Paper2Reel`).

### Part 3: Empirical Evaluation, Ablations & Cost Profile

#### Slide 11 - Main Benchmark Results: Paper2Poster 100-Paper Quantitative Table (Table 1)

- **Audience move**: Inspect the complete, unvarnished quantitative evidence across all nine systems and human author ground-truth before interpreting trade-offs.
- **Relationships**: contrast (9 systems across Single-shot LLMs, Poster Pipelines, Reel Codex/Claude Code, and Author GT evaluated on Aesthetic, Information, PaperQuiz, and Pipeline Artifacts)
- **Rhythm**: dense
- **Title**: Reel (Claude Code) leads automated systems on aesthetics (3.56) and overall quality (3.69)
- **Core message**: Across 100 Paper2Poster benchmark papers scored by two VLM judges, Reel (Claude Code) achieves best automated scores on all three aesthetic sub-criteria and two of three information sub-criteria while emitting all four artifact formats.
- **Content**: Full Table 1 native data table (N=100 papers, mean of Claude-4.8 Opus and GPT-5.5 judges, ≤2560 px downscale, full-content render; bold = best automated system per column): Claude-4.8 Opus (Aes 2.92 / Info 3.91 / Det 69.86 / Und 93.67), GPT-5.5 (3.15 / **3.97** / 70.89 / 94.25; Lo **3.99**, Co **3.91**), Gemini-3.1 Pro (3.08 / 3.87 / 65.36 / 93.59), Paper2Poster Tool* (2.72 / 3.40 / 69.95 / 95.02; PPTX only), P2P* (2.72 / 3.80 / **75.40** / **95.60**; HTML only), PosterGen* (2.71 / 3.64 / 57.45 / 91.85; PPTX only), Reel (Codex) (3.27 / 3.67 / 55.55 / 92.01; all 4 ✓), Reel (Claude Code) (El **3.53**, En **3.17**, La **3.99**, Aes **3.56**, Lo **3.99**, Lg **4.03**, Co 3.41, Info 3.81, Det 56.79, Und 92.16; all 4 ✓; Avg **3.69**), Author GT (3.03 / 3.60 / 54.73 / 91.40; PDF ref). Head-to-head overall win rate vs Author GT: 74/100 (85% non-tied) under Claude judge, 95/100 (100% non-tied) under GPT judge.
- **Native-ready**: p11-benchmark-main-table=yes
- **Motion suggestion**: Introduce benchmark header banner (`morph-eval-banner`) anchoring P11->P12->P13 evaluation continuity.

#### Slide 12 - Aesthetics vs. PaperQuiz Frontier and Cross-Judge Consistency (Table 5)

- **Audience move**: Unpack why PaperQuiz rankings invert aesthetic rankings and verify that Reel's advantage holds independently under both VLM judges.
- **Relationships**: contrast (inverse frontier between VLM Aesthetics and PaperQuiz Detail accuracy across 9 systems + side-by-side Claude vs GPT judge agreement from Table 5)
- **Rhythm**: dense
- **Title**: Higher VLM aesthetics trade off against PaperQuiz density — Reel occupies the balanced frontier
- **Core message**: Dense verbatim-text systems maximize PaperQuiz at severe aesthetic cost, whereas Reel targets legible column fill (~17.5% above author aesthetics) and leads under both Claude and GPT judges independently.
- **Content**: Scatter chart (`p12-aesthetic-vs-quiz-scatter`) plotting Aesthetic Overall (1–5) vs PaperQuiz Detail (%) for all 9 systems: P2P (2.72, 75.40%) and Paper2Poster (2.72, 69.95%) pack prose/QA; Single-shot LLMs sit mid-high (2.92–3.15, 65.36–70.89%); Author GT (3.03, 54.73%) prunes detail; Reel (Claude Code) (3.56, 56.79%) and Reel (Codex) (3.27, 55.55%) push the aesthetic frontier above author GT without collapsing comprehension. Grouped column chart (`p12-per-judge-bars`, Table 5) comparing Claude-4.8 vs GPT-5.5 Aesthetic Overall across 5 conditions: Reel Claude Code (3.61 / 3.51), Reel Codex (3.29 / 3.25), GPT-5.5 single-shot (3.21 / 3.10), Author GT (3.12 / 2.93), Claude-4.8 single-shot (2.94 / 2.89). Explicit academic caveat: VLM scores are proxy signals, not objective proof of human aesthetic preference.
- **Native-ready**: p12-aesthetic-vs-quiz-scatter=yes; p12-per-judge-bars=yes
- **Motion suggestion**: Morph `morph-eval-banner` from P11 Quantitative Table to P12 Trade-off & Judge Analysis; introduce condition legend (`morph-cond-legend`) for P12->P13.

#### Slide 13 - Qualitative Comparison Across Harnesses, Models, and Reasoning Budgets (Fig. 10)

- **Audience move**: Visually verify the quantitative scores on a real benchmark paper across author ground-truth and five ResearchStudio-Reel runtime configurations.
- **Relationships**: contrast (6 side-by-side poster renders holding the skill fixed while varying harness, model generation, and reasoning effort vs Author GT)
- **Rhythm**: dense
- **Title**: The measured-fill loop transfers across Claude and Codex runtimes with consistent full-page structure
- **Core message**: Holding the skill and prompt fixed, all five automated configurations form balanced single-page posters differing in figure choice, density, and accent, while revealing the remaining bespoke-diagram gap to human authors.
- **Content**: Clean 3×2 gallery of Fig. 10 panels (`fig10a_author_gt.jpg` Author ground-truth; `fig10b_claude_max.jpg` Claude Code opus-4.8 max reasoning; `fig10c_claude_48.jpg` Claude Code opus-4.8 high; `fig10d_claude_47.jpg` Claude Code opus-4.7 high; `fig10e_claude_46.jpg` Claude Code opus-4.6 high; `fig10f_codex.jpg` Codex gpt-5.5 default); observation that Codex reaches 3.27 aesthetics (2nd overall) while Claude Code adds finer visual hierarchy; honest note on gap to human posters (authors add bespoke diagrams/icons not present in the paper PDF).
- **Motion suggestion**: Morph `morph-eval-banner` and `morph-cond-legend` from P12 into P13 Qualitative Gallery header.

#### Slide 14 - Operational Profile: Wall-Clock Runtime and Token Cost (Table 4)

- **Audience move**: Ground engineering feasibility by inspecting exact per-stage wall-clock duration, turns, distinct input tokens, cache reads, and output tokens.
- **Relationships**: membership (5-skill pipeline resource breakdown summing to 89.2 min, 675 turns, 2,568K distinct input, 108,546K cache, 276K output — mean over 5 papers on claude-opus-4-8)
- **Rhythm**: dense
- **Title**: A full four-artifact bundle averages 89.2 minutes and 2.57M distinct input tokens per paper
- **Core message**: Paper2Video (28.5 min, 29% output) and Paper2Poster's fill loop (14.8 min) dominate runtime while Paper2Blog leads distinct input tokens (30%); parallelizing the three generators cuts elapsed wall-clock latency.
- **Content**: Horizontal grouped bar chart (`p14-stage-cost-bars`) comparing `% of Pipeline Time`, `% of Distinct Input Tokens`, and `% of Output Tokens` across all 5 skills (`Paper2Assets` 9.6% / 18% / 12%; `Paper2Poster` 26.1% / 20% / 24%; `Paper2Video` 32.0% / 20% / 29%; `Paper2Blog` 18.7% / 30% / 23%; `Paper2Reel` 13.6% / 12% / 12%) + exact Table 4 native summary table (`p14-stage-cost-table`) listing heaviest sub-stage per skill (`extract & figures` 8.6m, `fill loop` 14.8m, `render & mux` 9.2m, `QA gate & revision` 10.0m, `Reel QA gate` 6.2m), Cache re-reads (108.5M, billed ~10% of fresh input), and note that LaTeX source bypasses heavy PDF extraction.
- **Native-ready**: p14-stage-cost-bars=yes; p14-stage-cost-table=yes
- **Motion suggestion**: Introduce operational/ablation accent rail (`morph-analysis-rail`) bridging P14 Cost Profile -> P15 Controlled Analysis.

#### Slide 15 - Controlled Ablation: Where the Fill Loop Gains and Trades Off

- **Audience move**: Isolate exactly which rubric dimensions improve when wrapping a frontier model in orthogonal composition and the staged-fill loop.
- **Relationships**: contrast (all 6 Paper2Poster rubric sub-criteria across Reel Claude Code, Reel Codex, Claude-4.8 Single-shot, and Author GT on matched 1–5 scale)
- **Rhythm**: dense
- **Title**: Measured-fill control lifts Claude-4.8 Layout by +1.02 points while trading raw prose density
- **Core message**: Wrapping `claude-opus-4.8` in composition and fill-loop control raises Aesthetic Overall from 2.92 to 3.56 (+0.64) and Layout from 2.97 to 3.99 (+1.02), while Content (3.41 vs 3.80) reflects deliberate pruning for poster legibility.
- **Content**: Grouped column chart (`p15-subcriterion-bars`) plotting all 6 sub-criteria on 1–5 scale (`Element`, `Engagement`, `Layout`, `Low-level`, `Logic`, `Content`) for `Reel (Claude Code)` (3.53, 3.17, 3.99, 3.99, 4.03, 3.41), `Reel (Codex)` (3.16, 3.03, 3.62, 3.95, 3.97, 3.09), `Claude-4.8 Single-shot` (3.10, 2.68, 2.97, 3.92, 4.01, 3.80), and `Author GT` (3.13, 2.60, 3.35, 3.45, 3.85, 3.50); right-side methodological notes: (1) Loop + prompting + inference budget change together (not a pure single-variable isolation); (2) Single-shot LLMs recover facts well (Appendix E) but fall flat on rigid unequal columns at A0 scale; (3) Cross-harness transfer under Codex (+0.12 aesthetics over single-shot GPT-5.5, 3.27 vs 3.15).
- **Native-ready**: p15-subcriterion-bars=yes
- **Motion suggestion**: Morph `morph-analysis-rail` from P14 Operational Profile to P15 Controlled Sub-Criterion Analysis.

### Part 4: Applications, Limitations & Conclusions

#### Slide 16 - Three Deployment Contexts Across Different Dissemination Cadences (§4)

- **Audience move**: Connect the technical architecture back to concrete lab, author, and classroom workflows where native editability is load-bearing.
- **Relationships**: membership (one shared pipeline instantiating three user cadences: single-paper author, continuous lab intake, periodic course batch)
- **Rhythm**: breathing
- **Title**: One shared pipeline serves individual authors, lab comms teams, and graduate reading groups
- **Core message**: Native PPTX/DOCX editability and a versioned Paper2Assets bundle shift dissemination from black-box generation into reusable draft-and-revise workflows across three distinct scales.
- **Content**: Three parallel deployment columns — (1) Author's Camera-Ready Last Mile (§4.1: 1 paper, days post-acceptance, single Claude Code session -> editable poster PPTX + video PPTX/MP4 + bilingual DOCX + `reel.html` co-author review surface); (2) Lab & Org Scientific Comms (§4.2: continuous publication-intake feed -> non-author comms team polishes editable drafts + ZH WeChat / EN blog + single review viewer); (3) Educational & Pedagogical Reuse (§4.3: weekly paper list -> lecture deck, async talk video, course blog + versioned Paper2Assets re-runs on updated PDFs).

#### Slide 17 - Honest Limitations, Recurring Failure Modes, and Validity Threats (§6 & Appendix A)

- **Audience move**: Scrutinize what the paper explicitly does NOT establish and which five engineering failure modes recur in real runs.
- **Relationships**: contrast (three structural validity limits alongside five runtime failure modes L1–L5 paired with engineered mitigations)
- **Rhythm**: dense
- **Title**: Proxy-bound evaluation, zero bespoke figure synthesis, and five runtime failure modes bound claims
- **Core message**: Quantitative evaluation covers ML/CV/NLP posters via VLM proxies only — leaving human comprehension, graded video/blog benchmarks, non-CS domains, and faithful diagram synthesis open.
- **Content**: Three validity boundaries: (1) Proxy tension — VLM aesthetics vs PaperQuiz pull in opposite directions without a controlled human reading-and-recall study; (2) Generative figure gap — reuses source paper figures only, no bespoke diagrams (synthesizing visuals reintroduces hallucination risk); (3) Evaluation & domain scope — poster scores only on ML/CV/NLP venues (video & blog audited by capability only; biomedicine/physics untested). Five recurring runtime failure modes (Appendix A): L1 Figure-cleanup residue (mitigated by visual-AI decaption + fresh verifier); L2 Fill-loop oscillation (circuit breaker + render-time expand); L3 Slide–narration referential drift (`timeline.json` QA rejection); L4 Bilingual blog drift (shared evidence map + DOCX parity gate); L5 Flat TTS narration (voice swap e.g. `en-US-GuyNeural`/`AriaNeural`). Provenance & ethics note (Appendix B: bundle checksums, model/voice metadata disclosure, inherited paper figure licenses).
- **Motion suggestion**: Introduce closing resolution accent bar (`morph-closing-bar`) bridging P17 Open Limitations -> P18 Conclusions & Future Work.

#### Slide 18 - Conclusions, Future Priorities, and Reproducible Sources (§6, §7, Appendix C)

- **Audience move**: Close the arc back to G1–G3 with evidence-bounded takeaways, concrete research directions, and direct links to inspect or run the repo.
- **Relationships**: link (G1–G3 resolution summary + 2 future research priorities + open-source MIT reproducibility stack & clickable references)
- **Rhythm**: anchor
- **Title**: Native editability and section alignment turn last-mile automation into a revisable workflow
- **Core message**: Keeping generated posters, talk videos, and bilingual blogs native-editable and section-aligned transforms dissemination from one-way automation into an auditable workflow, pointing next to human-recall loops and hallucination-gated figure synthesis.
- **Content**: Resolution of G1–G3 (Paper2Assets shared grounding; native PPTX & DOCX editability; Paper2Reel interactive convergence; 3.56 vs 3.03 VLM aesthetics, 74/100 & 95/100 win rates); Two priority future directions (§6: closed-loop human reading-and-recall evaluation; faithful, fact-gated bespoke figure synthesis); Reproducibility & Verified Sources (MIT license at `https://aka.ms/ResearchStudio`, paper `arXiv:2607.04438v2 [cs.CV] 19 Jul 2026`, `ppt-master` deck workflow `https://github.com/hugohe3/ppt-master`, system deps: `poppler-utils`, `libreoffice`, `ffmpeg`, headless Chromium, `edge-tts`).
- **Hyperlinks**: Code & Skills (MIT) -> https://aka.ms/ResearchStudio; Paper (arXiv:2607.04438v2) -> https://arxiv.org/abs/2607.04438; Deck Engine (ppt-master) -> https://github.com/hugohe3/ppt-master
- **Motion suggestion**: Morph `morph-closing-bar` from P17 Limitations panel into P18 Resolution & Future Work column.

## Forbidden

- No AI-generated images; reuse extracted paper figures verbatim without redrawing (user)
