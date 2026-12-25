# 01_cover

Welcome to today's paper reading seminar on ResearchStudio-Reel, released in July 2026 on arXiv as 2607.04438 version two by Hugo He, Lingao Xiao, Yalun Dai, Yangyu Huang, and collaborators across Microsoft Research and seven partner universities. The paper asks a practical engineering question: how do we automate the last mile after paper acceptance so a single PDF yields a conference poster, a narrated talk video, and a bilingual blog without trapping authors in uneditable outputs? On the right you see actual deliverables emitted by the system—a BEiT conference poster, a CITransNet talk-video frame with spotlight highlighting, and an English Word article—all grounded in one shared extraction pass and linked inside an interactive viewer. Across one hundred benchmark papers, the Claude Code setup reaches three point five six on VLM aesthetics versus three point zero three for author ground-truth posters and wins overall quality on seventy-four and ninety-five papers under the two judges.

---

# 02_gaps_motivation

To understand why this workspace is structured as five skills rather than a single prompt, look at three structural gaps left open by prior tools. First, shared grounding: chaining separate poster, video, and blog systems repeats PDF parsing and figure cropping, causing captions and numbers to drift across formats. Second, native editability: even multi-format generators often emit flat pixels or rigid pages, so fixing one typo or updating a chart forces a full regeneration instead of a quick PowerPoint or Word edit. Third, experience-level convergence: parallel files stay disconnected, leaving readers unable to jump from a poster block straight into the matching video explanation and blog passage. ResearchStudio-Reel treats both native source files and the cross-artifact alignment sidecar as first-class deliverables, powered by Claude Code and Codex skills, deterministic renderers like Playwright, LibreOffice, ffmpeg, and python-docx, and credential-free Edge TTS narration.

---

# 03_related_work

Before unpacking the architecture, let us situate ResearchStudio-Reel against commercial tools and recent research pipelines using the paper's capability audits in Tables two and three. On the video side in Table two, commercial deck builders like Gamma and Canva export PowerPoint without narration or timing, while avatar video tools handle audio without editable slide decks; among academic baselines, VideoAgent lacks visual cue grounding and PaperTalker uses LaTeX slides without duration control. On the broader four-bucket landscape to the right, single-format poster, video, and blog tools—including Semantic Scholar TLDR, NotebookLM, and Papers-to-Posts—neither share an upstream asset bundle nor ship paired English and Chinese Word documents verified by rendered layout checks. Concurrent multi-artifact suites like PaperX and OmniPresent expand coverage, whereas ResearchStudio-Reel specifically combines shared grounding, native PowerPoint and Word deliverables, and interactive experience-level convergence.

---

# 04_system_overview

Figure two lays out the complete five-skill pipeline that answers all three gaps. A single paper PDF or link enters Paper2Assets once, producing a reusable asset bundle containing clean body text, verified figure crops, metadata, logos, QR codes, and a canonical reading-order narration script. Three independent generators—Paper2Poster, Paper2Video, and Paper2Blog—consume that exact bundle verbatim to output native-editable HTML, PDF, PNG, PowerPoint, MP4, and bilingual Word files, each protected by its own deterministic release gate. Finally, rather than re-summarizing the paper a fourth time, Paper2Reel binds the finished deliverables together through an alignment sidecar into one navigable HTML viewer. Watch the five-skill indicator at the top right as we step through each skill in sequence.

---

# 05_skill1_paper2assets

Skill one, Paper2Assets, owns Gap one by making PDF extraction a single-owner, idempotent upstream contract. Extraction runs in four isolated stages: first pulling page-break-preserving text and column-aware figure crops; second synthesizing metadata and a structured nine-section specification where every section carries essential copy, reserve supplementary copy, and a spoken script; third fetching official Wikimedia institute logos and Wikidata venue marks while hiding unresolved slots instead of shipping placeholders; and fourth running the heaviest step—deterministic chrome stripping followed by visual-AI tight cropping and a fresh-context sub-agent verifier that splits multi-figure rasters. Because raw extracts are backed up once before cropping, any failed step re-runs cleanly in isolation, and downstream skills never re-open the PDF.

---

# 06_skill2_paper2poster

Moving to Skill two, Paper2Poster avoids combinatorial template explosion by composing each poster along four orthogonal axes: column layout—automatically switching to three equal columns when a paper has more than three high-signal figures—eleven interchangeable CSS themes defaulting to a clean light academic surface, five header arrangements that scale institute logos to a uniform generous height, and a Scan-to-Read QR block dropped whenever the header gets crowded. Crucially, the DOM-to-PPTX bridge shown in Figure three rebuilds the PowerPoint slide directly from live headless-browser geometry rather than reverse-engineering pixels from a PDF. That preserves editable text frames with bold and italic emphasis, replaceable figure pictures, and native PowerPoint equations, shipped alongside HTML, print-resolution PDF, and PNG only after a mandatory canvas-size deliverables gate passes.

---

# 07_skill2_fill_loop

The core engineering contribution inside Paper2Poster is the discrete staged-fill loop illustrated in Figure four on the Latent Diffusion Models poster. Instead of asking a language model to optimize layout continuously—which oscillates wildly and overflows context on a hundred-kilobyte HTML file—the loop renders each pass in Chromium, computes each card's fill ratio, and quantizes it into five categorical verdicts from EMPTY below zero point seven zero to OVERFLOW above one point one zero. Each iteration inspects only verbatim snippets of off-target sections, applies signed pixel-delta moves with an overshoot ban and roughly twelve-round circuit breaker, and enforces a ninety-percent single-axis figure floor controlled strictly through figure height caps. Once every panel hits the loose ninety-percent gate, a single constrained render-time pass expands inter-row whitespace toward ninety-eight percent so the shipped poster looks visually full without burning extra agent turns.

---

# 08_skill3_paper2video

Skill three, Paper2Video, delegates editable slide authoring to the full ppt-master workflow and focuses on the media synchronization problems that turn a deck into an auditable talk video. Before running Edge TTS, the skill plans narration length and semantically rewrites the script to fit a target duration, reserving bounded speech-rate adjustments only for small residual drift. During rendering, semantic anchors resolve with word timings into normalized spotlight laser cues—visible on the CITransNet frame at the top right—and the exporter writes both a shareable burned-caption video and a clean subtitle-free video alongside timeline dot json so Paper2Reel never creates double subtitles. A deterministic package gate, check_video_package dot py, blocks release if audio is missing, speed-ups are unsafe, highlight boxes shrink down to single words, or rendered frames show blanks or text clipping.

---

# 09_skill4_paper2blog

Skill four, Paper2Blog, addresses the editorial side by generating paired English research-blog and Chinese WeChat public-account Word articles from one shared evidence map. Rather than translating sentence by sentence, each language follows its own register guide and outline while drawing identical claims, headline numbers, traceable links, and three to seven shared evidence figures from the evidence map, explicitly omitting missing facts like unverified venues or code links instead of guessing. The deliverable shown on the right is a fixed-filename Word file with embedded images and declared Latin plus Chinese fonts. Its deterministic QA gate verifies cross-language figure and numeric parity, and in strict mode renders both documents to page images to catch shrunk figures, single-word orphan tails, and near-blank pages before an editor opens the file.

---

# 10_skill5_paper2reel

Skill five, Paper2Reel, closes Gap three by converging all three deliverables at the experience level. As shown in Figure nine, the viewer opens poster-first because the conference poster is the most compact spatial map of a paper: hovering highlights the active panel while fading neighbors, and double-clicking launches a synchronized split-pane modal with a draggable divider. The left pane plays the subtitle-free video with toggleable sidecar captions and clickable slide thumbnails, while the right pane displays the aligned English or Chinese blog passage—all driven deterministically by the canonical section-ID alignment sidecar rather than filename heuristics. If invoked on a partial bundle, Paper2Reel runs any missing upstream skills first, and its release gate verifies both range-capable server playback in a headless browser and direct disk opening via the file protocol while keeping native PPTX, MP4, and DOCX files downloadable.

---

# 11_benchmark_table1

Now let us examine the empirical evidence in Table one on the one-hundred-paper Paper2Poster benchmark, where every poster is downscaled to at most twenty-five sixty pixels, rendered at true content size, and averaged across two vision-language judges, Claude four point eight Opus and GPT five point five. ResearchStudio-Reel running under Claude Code achieves the highest automated scores on all three aesthetic sub-criteria—three point five three on Element, three point one seven on Engagement, and three point nine nine on Layout, averaging three point five six versus three point zero three for author ground-truth—and leads or ties on two of three information axes, reaching the highest combined overall average of three point six nine. In head-to-head per-paper comparisons against the authors' own posters, it wins seventy-four of one hundred papers under the Claude judge and ninety-five under the GPT judge, representing eighty-five and one hundred percent of non-tied papers, while uniquely emitting all four deliverable formats.

---

# 12_tradeoff_judges

Looking closely at Table one reveals a striking inversion on PaperQuiz reading comprehension, plotted on the left scatter chart against VLM aesthetic scores. Prior pipelines like P2P at seventy-five point four percent and Paper2Poster at sixty-nine point nine five percent pack dense verbatim prose or benchmark QA directly onto the page, maximizing automated quiz accuracy while falling to the lowest aesthetic scores around two point seven two; human authors sit in the opposite corner, pruning heavily for visual clarity at fifty-four point seven three percent quiz accuracy. ResearchStudio-Reel deliberately occupies the balanced frontier—outperforming author ground-truth on aesthetics under both the Claude judge and GPT judge independently, as confirmed on the right chart from Table five. Crucially, the authors caution that VLM aesthetic scores are proxy preferences rather than objective proof that human readers prefer a given poster.

---

# 13_qualitative_fig10

Figure ten lets us inspect that quantitative behavior visually on one benchmark paper, holding the ResearchStudio-Reel skill and prompts fixed while varying the runtime harness, base model, and reasoning budget against the author ground-truth poster at top left. Across Claude four point eight at max and high effort, Claude four point seven, Claude four point six, and Codex driven by GPT five point five at bottom right, every automated run converges into a full, balanced single-page poster while differing naturally in figure choice, phrasing density, and color accent. Codex reaches three point two seven on aesthetics—second highest in the entire benchmark behind Claude Code—confirming that the measured-fill loop transfers across harnesses. At the same time, comparing panel a against panels b through f highlights a real remaining gap: human designers often invent bespoke overview diagrams or icons not contained in the original paper PDF.

---

# 14_operational_cost

For engineers evaluating deployment cost, Table four instruments timestamped API traces across five sampled papers on Claude four point eight Opus. Generating a complete four-artifact bundle from a raw PDF averages eighty-nine point two summed minutes, six hundred seventy-five agent turns, two point five seven million distinct input tokens, two hundred seventy-six thousand output tokens, and one hundred eight point five million cached re-reads billed at roughly ten percent of fresh input. As the left chart shows, Paper2Video accounts for the largest share of runtime at thirty-two percent and output tokens at twenty-nine percent, Paper2Poster spends fourteen point eight minutes inside its staged-fill loop, and Paper2Blog leads distinct input tokens at thirty percent due to bilingual layout QA. Two immediate engineering levers reduce latency in practice: running the three downstream generators in parallel cuts elapsed wall-clock time, and reading LaTeX figure sources when available avoids heavy PDF extraction.

---

# 15_ablation_subcriteria

To pinpoint where the skill architecture creates its gains, this chart compares all six rubric sub-criteria on a matched zero-to-five scale across Reel under Claude Code, Reel under Codex, single-shot Claude four point eight, and author ground-truth. Wrapping Claude four point eight in orthogonal composition and the staged-fill loop lifts Layout by a full one point zero two points—from two point nine seven to three point nine nine—and Aesthetic Overall by zero point six four points, while trading roughly zero point three nine points on raw Content density because the loop deliberately prunes text for scannability. The authors honestly note that this comparison varies prompting, turn count, and compute alongside the fill loop rather than isolating a single variable. Still, Appendix E confirms why single-shot frontier models lag: they extract paper facts accurately but collapse into rigid unequal columns at A0 print scale.

---

# 16_applications

Stepping back from benchmarks, Section four outlines three concrete deployment scales where native editability and shared extraction become load-bearing. First, an individual author in the tight window after camera-ready can run one session to produce editable PowerPoint and Word drafts plus an interactive reel to share with co-authors for review. Second, an industrial or academic lab can wire the pipeline into continuous publication intake so non-author communications teams review papers inside Paper2Reel and polish native English blog and Chinese WeChat articles without touching raw prompts. Third, graduate courses and reading groups can process weekly paper lists into editable lecture decks, asynchronous videos, and student briefing reels, reusing versioned Paper2Assets bundles whenever an updated arXiv PDF arrives.

---

# 17_limitations_failures

A rigorous reading group must weigh what the paper does not yet establish alongside its engineering mitigations. On the left, three structural limits bound current claims: evaluation remains proxy-bound between opposing aesthetic and PaperQuiz rubrics without a controlled human recall study; the system reuses only source paper figures and cannot synthesize bespoke conceptual diagrams without reintroducing hallucination risk; and quantitative scoring covers ML, CV, and NLP posters only, leaving video, blog, and non-CS domains like biomedicine untested. On the right, Appendix A candidly documents five recurring runtime failure modes—from figure-cleanup residue and fill-loop oscillation to slide-narration drift, bilingual blog divergence, and flat default TTS voices—alongside the deterministic verifiers and circuit breakers engineered to catch them, plus Appendix B's provenance logging recommendations.

---

# 18_conclusion_sources

In closing, ResearchStudio-Reel mirrors and resolves the three last-mile gaps we began with: Paper2Assets locks shared grounding, native PowerPoint and Word deliverables preserve author editability, and Paper2Reel converges poster, video, and bilingual blog into one section-aligned viewer, outperforming automated baselines and author ground-truth on VLM aesthetics while shipping auditable release gates. Looking ahead, the authors identify two high-leverage research directions: replacing density-gameable proxies with a closed-loop human reading-and-recall signal, and extending deterministic gate discipline from layout geometry to factual verification of synthesized overview diagrams. On the right you can click directly through to the MIT-licensed repository at aka dot ms slash ResearchStudio, the arXiv paper, and the underlying ppt-master slide workflow, along with the system dependencies needed to reproduce the pipeline locally. Thank you, and let us open the floor for discussion.
