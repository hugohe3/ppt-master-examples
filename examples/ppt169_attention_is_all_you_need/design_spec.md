<!-- ppt-master-schema: design-spec/v1 -->
# Attention Is All You Need - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 343_neon_attention_is_all_you_need_20270102 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 15 |
| Primary Language | en-US |
| Target Audience | Machine learning engineers, researchers, and technical practitioners seeking a rigorous architectural breakdown of the original 2017 Transformer paper |
| Communication Intent | Explain the Transformer architecture, mathematical mechanisms, computational complexity proof, training recipe, WMT 2014 empirical benchmarks, ablations, and post-2017 lineage |
| Desired Audience Outcome | Understand why dispensing with recurrence and convolutions unlocked O(1) parallel training and constant-length dependency routing, and retain exact dimensions, formulas, and empirical evidence |
| Core Message / Ask / Action | Self-attention replaces sequential recurrence with constant-depth parallel routing—delivering 28.4 BLEU on WMT 2014 EN–DE and 41.8 BLEU on EN–FR at a fraction of prior compute while establishing the architectural blueprint for modern AI |
| Delivery Context | Technical lecture presentation with complete spoken commentary, also serving as a navigable post-session reference deck with clickable roadmap jumps and arXiv link |
| Artifact Afterlife | Technical study reference, lecture deck, and reusable architectural benchmark artifact |
| Content Divergence | stay close |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user requirement |
| Custom Animations | enabled — explicit user requirement |
| Narration Audio | disabled — default |
| Required Coverage | Complete Transformer architecture and hyperparameters (Base 65M & Big 213M), exact Table 1 complexity matrix, five editable OMML equation groups (LayerNorm residual, Scaled Dot-Product + variance proof, Multi-Head, FFN + Sinusoidal PE, Noam LR), calibrated WMT 2014 EN–DE/EN–FR, FLOPs Pareto, Noam warmup, and ablation/parsing results, plus 2018–2024 post-Transformer lineage grounded exclusively in sources |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style (Reference)
- **Mode**: instructional
- **Visual style**: custom
- **Visual Style References**: blueprint, swiss-minimal, data-journalism, editorial
- **Visual Style Behavior**: Crisp architectural engineering blueprint on light technical drafting paper (#F7F9FC) bookended and punctuated by deep Prussian blueprint dark spreads (#0D223F), anchored by strict Swiss modular alignment, editorial typographic rules, calibrated data-journalism evidence panels, solid native schematic blocks, and monospace engineering coordinates—zero cluttered boxes or decorative noise.

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F7F9FC | Crisp technical drafting paper for light analytical and architectural spreads |
| Secondary background | #FFFFFF | Pure white figure plates, formula mounts, and data panels |
| Primary | #14355E | Dominant Prussian blueprint navy for structural headings, primary architecture mass, and Transformer Base series |
| Accent | #D99326 | Warm RYB-complementary drafting gold for attention weights, focal highlights, Transformer Big SOTA series, and dark-ground emphasis (graphics/fills/dark grounds only; never light-ground body text) |
| Secondary accent | #4A74A8 | Lighter tonal step of Prussian blueprint navy for secondary diagram layers, comparative structure, and Decoder tonal differentiation |
| Body text | #162231 | High-contrast cool drafting ink on light paper grounds |
| Secondary text | #4B5D73 | Measured slate ink for technical captions, axis labels, and source lines |
| Divider | #CBD5E1 | Crisp architectural hairlines, table rules, and subtle drafting grid ticks |

### Supporting Palette (Reference)
| Role | HEX | Purpose |
| --- | --- | --- |
| Dark ground | #0D223F | Deep Prussian blueprint paper for cover, Part IV dramatic pivot, and clipped aperture fills (matched to cover_transformer_blueprint.jpg) |
| Dark-ground linework | #91B3DB | Ice-blue schematic linework and secondary text on #0D223F |
| Dark-ground bright gold | #E8B252 | Luminous warm gold kickers, numerals, and active attention paths on #0D223F |
| Light navy wash | #E8EFF7 | Quiet blueprint surface wash for formula plates, Table 1 highlight band, and subtle zone grouping |
| Light gold wash | #FDF4E3 | Pale drafting-amber tint behind high-contrast dark ink for spotlight callouts |
| Baseline neutral gray | #94A3B8 | Achromatic steel gray for prior RNN/CNN benchmark baselines so Prussian Navy and Drafting Gold takeaways dominate in color and grayscale |
| Muted slate | #64748B | Secondary baseline slate for dimmed bottlenecks and negative ablation delta bars |

### AI Image Strategy (Reference)
- **Image Rendering**: blueprint

## IV. Typography System (Reference)

- **Title stack**: 'Space Grotesk', 'Arial', sans-serif
- **Body stack**: 'Inter', 'Arial', sans-serif
- **Mono stack**: 'IBM Plex Mono', 'Consolas', monospace

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 52 |
| Title | 34 |
| Subtitle | 20 |
| Body | 18 |
| Annotation | 14 |

## V. Layout Principles (Reference)

- Maintain a clean 12-column Swiss drafting grid (margin_x = 64 px, top header band y = 36..114 px, content field y = 126..664 px, quiet footer attribution at y = 688 px).
- Vary spatial compositions across adjacent slides—alternating dark full-bleed blueprint cover, recalled-study D-arch roadmap, horizontal bottleneck comparison, full-width semantic Table 1, dual-tower Encoder–Decoder schematic, equation-anchored focal diagrams, interactive causal mask matrix, dual-panel charts, scatter Pareto frontier, stepped-aperture dark legacy pivot, and quarter-circle closing synthesis.
- Pair crisp solid-mass native Office presets (`roundRect`, `snip1Rect`, `homePlate`, `rightArrow`, `downArrow`, `chevron`, `trapezoid`) with bound native connectors (`data-pptx-connect`) so diagrams hold physical presence without degenerate thin-line wireframes or boxed-card spam.
- Never place rectangular top accent bands onto top-chamfered shapes (`snip1Rect` / `snip2SameRect`).

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/adjustments | Hyperparameters, tuning, and ablation knobs |
| tabler-outline/bolt | Constant-time O(1) parallel speed and efficiency |
| tabler-outline/book-2 | Original NeurIPS 2017 publication and citations |
| tabler-outline/chart-bar | WMT 2014 empirical translation benchmarks |
| tabler-outline/clock | Sequential O(n) latency and GPU training duration |
| tabler-outline/compass | Roadmap navigation and return-to-index control |
| tabler-outline/cpu | NVIDIA P100 GPU compute and training FLOPs |
| tabler-outline/eye | Attention focus and interactive causal mask inspection |
| tabler-outline/filter | Residual connections, layer norm, and dropout regularization |
| tabler-outline/git-branch | Multi-head subspace splitting and concatenation |
| tabler-outline/layers-linked | N=6 stacked encoder and decoder layers |
| tabler-outline/link | Clickable slide jumps and external arXiv reference |
| tabler-outline/lock | Autoregressive causal masking blocking leftward flow |
| tabler-outline/math | Mathematical formulations and variance scaling proof |
| tabler-outline/network | All-to-all token routing in self-attention |
| tabler-outline/rocket | Post-2017 Transformer lineage and foundation models |
| tabler-outline/table | Paper Table 1 complexity comparison matrix |
| tabler-outline/target | State-of-the-art BLEU and WSJ F1 targets |
| tabler-outline/wave-sine | Sinusoidal positional encoding wavelengths |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 04 | table | table/comparison_matrix | Paper Table 1 per-layer complexity, sequential ops, and maximum path length matrix |
| Slide 10 | chart | chart/line_chart | Calibrated Noam learning-rate warmup (4,000 steps) and inverse-square-root decay curve |
| Slide 11 | chart | chart/horizontal_bar_chart | Calibrated WMT 2014 EN–DE and EN–FR BLEU benchmark comparisons |
| Slide 12 | chart | chart/scatter_chart | Training FLOPs vs. WMT 2014 EN–DE BLEU Pareto efficiency frontier |
| Slide 13 | chart | chart/horizontal_bar_chart | Verified paper ablation and scaling score deltas (Δ BLEU) |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_transformer_blueprint.jpg | Dark Prussian navy engineering blueprint showing an isometric 6-layer Transformer stack alongside an all-to-all bipartite attention graph highlighted in warm gold | adaptive | user | Existing |

## IX. Content Outline

### Part 1: Opening, Roadmap & Complexity Foundation

#### Slide 01 - Attention Is All You Need

- **Audience move**: Anchor the audience in the 2017 paradigm shift—dispensing with recurrence and convolutions entirely via a single self-attention blueprint.
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: Full-bleed dark Prussian engineering blueprint (`cover_transformer_blueprint.jpg`, `#P1-01`) preserving the intact right-hand isometric 6-layer stack and gold attention rays while setting architectural display typography inside the open left drafting field.
- **Composition**: Full-bleed `#P1-01` engineering plate on `#0D223F`; crisp left-aligned title stack, NeurIPS 2017 bibliographic tag, and three inline blueprint metric anchors occupy the quiet left half without encroaching on the isometric stack; right half showcases the intact 6-layer stack and warm gold attention paths.
- **Title**: Attention Is All You Need
- **Core message**: Vaswani et al. (Google, NeurIPS 2017) introduced the Transformer—a sequence transduction architecture built solely on attention, setting new WMT 2014 SOTA without recurrence or convolutions.
- **Content**: arXiv 1706.03762 (submitted June 12, 2017; v7 August 2, 2023), 31st NeurIPS (December 2017); all 8 Google authors (Vaswani, Shazeer, Parmar, Uszkoreit, Jones, Gomez, Kaiser, Polosukhin); headline WMT 2014 metrics: 28.4 BLEU EN–DE, 41.8 BLEU EN–FR, 3.5 days on 8× P100 GPUs. Fact IDs: F001, F002, F003, F012, F014.
- **Motion suggestion**: Preserve full blueprint image in a dedicated direct-root group `cover-blueprint-art` as the Morph departure anchor into Slide 02's D-arch aperture; clean title fade-in.

#### Slide 02 - Architectural Blueprint: Four-Act Technical Roadmap

- **Audience move**: Orient the reader across the four technical acts of the paper and give instant clickable navigation to any chapter.
- **Relationships**: order across four sequential lecture acts (Bottleneck & Complexity → Core Architecture → Training & Benchmarks → Ablations & Legacy)
- **Rhythm**: anchor
- **Composition**: Adopted recalled study `B506` (`horizontal-d-arch`) on crisp `#F7F9FC` paper: the left horizontal D-arch aperture frames the right-hand isometric stack and gold attention rays of `cover_transformer_blueprint.jpg`; the right column presents four aligned interactive chapter jump rows with crisp Prussian index numerals and subtle directional markers.
- **Title**: Paper Roadmap: Four Architectural Acts
- **Core message**: The paper progresses cleanly from why sequential models stall, through the modular attention stack, to compute-efficient SOTA benchmarks and enduring AI lineage.
- **Content**: Four navigable acts: 01 The Bottleneck & Complexity (Slides 03–04: O(n) sequential barrier & Table 1 proof); 02 Inside the Transformer (Slides 05–09: N=6 stack, scaled dot-product, multi-head, causal masking, FFN & sinusoidal PE); 03 Training & WMT 2014 SOTA (Slides 10–12: Noam schedule, EN–DE/EN–FR BLEU, FLOPs Pareto); 04 Ablations & Modern Legacy (Slides 13–15: ablation deltas, WSJ parsing, 250k+ citations & 2018–2024 lineage). Fact IDs: F003, F009, F010, F018, F019.
- **Hyperlinks**: Act 01 row → `#slide-3`; Act 02 row → `#slide-5`; Act 03 row → `#slide-10`; Act 04 row → `#slide-13`.
- **Motion suggestion**: Deterministic Morph transition from `01_cover` (`cover-blueprint-art` → `roadmap-blueprint-art`); staggered subtle wipe entrance of the four roadmap tracks.

#### Slide 03 - Why Recurrence Hits a Wall: Sequential O(n) vs. Parallel O(1)

- **Audience move**: Feel the structural constraint of recurrent models—why waiting step-by-step for hidden states caps parallelism and stretches long-range dependencies.
- **Relationships**: contrast between sequential recurrent chain (h_1 → h_2 → … → h_t, O(n) sequential dependency) and parallel self-attention all-to-all routing (O(1) constant path length)
- **Rhythm**: dense
- **Composition**: Split architectural comparison across two full-width horizontal tracks on `#F7F9FC`: top muted track renders a sequential RNN token chain locked in step-by-step dependencies via bound connectors (dimmed after entrance via `after_effect: dim`); bottom active track elevates the Transformer's parallel self-attention layer in Prussian Navy with luminous gold all-to-all routing arcs and a crisp right-side structural payoff ledger.
- **Title**: Why Recurrence Stalls: Sequential O(n) vs. Parallel O(1)
- **Core message**: Recurrent networks compute hidden states h_t strictly from h_{t−1}, precluding parallelization within training examples; self-attention links any two tokens in one parallel hop.
- **Content**: Recurrent bottleneck: sequential O(n) operations block within-example GPU parallelization and require O(n) path steps across distant tokens; Convolutional alternative still requires O(log_k n) stacked layers for distant tokens; Transformer dispenses with recurrence and convolutions entirely, achieving O(1) sequential operations and O(1) path length for global dependencies. Fact IDs: F003, F009, F030.
- **Motion suggestion**: Enter top RNN chain first, then apply `after_effect: {"type": "dim", "color": "#94A3B8"}` as the bottom parallel Transformer lattice wipes in with gold routing emphasis.

#### Slide 04 - Paper Table 1: Computational Complexity by Layer Type

- **Audience move**: Verify mathematically why self-attention dominates both path length and wall-clock speed for machine translation sentence lengths.
- **Relationships**: contrast across four layer types (Self-Attention, Recurrent, Convolutional, Self-Attention restricted) evaluated on three quantitative criteria
- **Rhythm**: dense
- **Composition**: Full-width borderless publication table (`data_visual_svg.py` `comparison_matrix`) anchored across the upper-middle drafting canvas with Self-Attention highlighted in soft `#FDF4E3` gold tint, paired below with a crisp three-part engineering synthesis bar explaining the `n < d` BPE regime (`d = 512` vs typical sentence length `n`) and restricted window `r` trade-off.
- **Title**: Table 1: Self-Attention Complexity Advantage
- **Core message**: Self-attention achieves O(1) sequential operations and O(1) maximum path length—and runs faster per layer than recurrence whenever sequence length n < representation dimension d.
- **Content**: Exact Table 1 values—Self-Attention: O(n²·d), O(1), O(1); Recurrent: O(n·d²), O(n), O(n); Convolutional: O(k·n·d²), O(1), O(log_k n); Self-Attention (restricted, window r): O(r·n·d), O(1), O(n/r). Insight: for word-piece/BPE MT sentences, n < d (d=512), making self-attention faster per layer than RNNs while connecting every token pair in one step. Fact IDs: F009, F030.
- **Native-ready**: `table-one-complexity=yes`

### Part 2: Inside the Transformer Architecture

#### Slide 05 - Encoder–Decoder Blueprint & Residual Stack

- **Audience move**: Grasp the complete macro architecture—how six identical encoder and decoder layers connect through uniform d_model = 512 residual rails.
- **Relationships**: parent-child decomposition of the Transformer into Encoder stack (N=6) and Decoder stack (N=6) with cross-attention bridge and residual LayerNorm wrapping every sub-layer
- **Rhythm**: dense
- **Composition**: Left two-thirds features a clean blueprint architectural diagram built from solid Office presets and bound connectors (`data-pptx-connect`) contrasting the 2-sublayer Encoder tower (`#14355E`) and 3-sublayer Decoder tower (`#4A74A8`) joined by a warm gold cross-attention conduit; right column mounts the editable LayerNorm OMML block formula plus a clean Base (65M) vs. Big (213M) specification ledger and a gold attention focus badge prepared to Morph into Slide 06.
- **Title**: Encoder–Decoder Blueprint: N = 6 Residual Stack
- **Core message**: Six identical encoder and decoder layers share a fixed d_model = 512 interface, wrapping every sub-layer in residual addition and layer normalization.
- **Content**: Encoder (N=6): multi-head self-attention + position-wise FFN; Decoder (N=6): masked multi-head self-attention + encoder–decoder cross-attention + FFN; residual wrapper LayerNorm(x + Sublayer(x)) outputs d_model = 512 throughout; Base config (N=6, d_model=512, h=8, d_k=d_v=64, d_ff=2048, ~65M params) vs Big config (N=6, d_model=1024, h=16, d_ff=4096, ~213M params). Fact IDs: F004, F005, F024, F028.
- **Mathematical content**: \mathrm{LayerNorm}(x + \mathrm{Sublayer}(x))
- **Motion suggestion**: Author dedicated gold focus group `arch-attention-focus` on the attention sub-layer callout as Morph departure anchor into Slide 06.

#### Slide 06 - Scaled Dot-Product Attention & the 1/√d_k Proof

- **Audience move**: Understand the exact attention equation and why dividing by √d_k prevents softmax gradient collapse at large dimensions.
- **Relationships**: order of operations (Q, K MatMul → Scale by 1/√d_k → optional Mask → Softmax → V MatMul) linked to the variance stabilization proof
- **Rhythm**: dense
- **Composition**: Left half traces the vertical Q–K–V computation flow with solid Office preset blocks and bound connectors highlighted in gold at the Scale step; right half pairs two crisp editable OMML formula plates—the canonical Attention(Q,K,V) equation above and the variance proof showing Var(q·k) = d_k → Var(q·k / √d_k) = 1 below—anchored by a subtle visual softmax saturation comparison.
- **Title**: Scaled Dot-Product Attention & 1/√d_k Scaling
- **Core message**: Dividing query–key dot products by √d_k restores unit variance, keeping softmax out of flat small-gradient regions when d_k is large.
- **Content**: Inputs Q, K (dimension d_k) and V (dimension d_v); Attention(Q,K,V) = softmax(QKᵀ / √d_k) V; for independent unit-variance components, dot products grow in magnitude with d_k and push softmax into vanishing-gradient saturation; scaling by 1/√d_k counteracts variance growth. Fact IDs: F006, F022.
- **Mathematical content**: \mathrm{Attention}(Q, K, V) = \mathrm{softmax}\!\left(\frac{Q K^{\top}}{\sqrt{d_k}}\right) V ; \mathrm{Var}(q \cdot k) = d_k \;\Rightarrow\; \mathrm{Var}\!\left(\frac{q \cdot k}{\sqrt{d_k}}\right) = 1
- **Motion suggestion**: Deterministic Morph transition from `05_architecture_overview` (`arch-attention-focus` → `sdp-attention-focus`); preserve `sdp-head-core` group to Morph into Slide 07's multi-head projection.

#### Slide 07 - Multi-Head Attention: Parallel Subspace Projections

- **Audience move**: See why splitting d_model = 512 into h = 8 parallel 64-dim heads enriches representation at the same compute budget as one full-dim head.
- **Relationships**: parent-child fan-out from Q, K, V through h=8 learned projections (W_i^Q, W_i^K, W_i^V) into parallel attention heads, then fan-in via Concat and W^O
- **Rhythm**: dense
- **Composition**: Center-left engineering schematic rendered with solid preset blocks and bound connectors fanning Q, K, V into parallel subspaces (h=8 heads, d_k=d_v=64, one active head illuminated in gold) converging into Concat and linear W^O; right column pairs both editable OMML Multi-Head formulas with a crisp compute-parity breakdown showing 8 × 64 = 512 preserves total FLOPs.
- **Title**: Multi-Head Attention: Parallel Representation Subspaces
- **Core message**: Running h = 8 attention heads in reduced dimension d_k = d_v = 64 lets the model jointly attend to different positions and subspaces at nearly identical cost to a single 512-dim head.
- **Content**: MultiHead(Q,K,V) = Concat(head_1, …, head_h) W^O where head_i = Attention(Q W_i^Q, K W_i^K, V W_i^V); Base uses h=8, d_k=d_v=d_model/h=64 (Big uses h=16, d_k=64); reduced head dimensionality keeps total compute similar to single-head full-dimensionality attention while enabling diverse syntactic and positional relations. Fact IDs: F004, F005, F007, F023.
- **Mathematical content**: \mathrm{MultiHead}(Q, K, V) = \mathrm{Concat}(\mathrm{head}_1, \dots, \mathrm{head}_h) W^{O} ; \mathrm{head}_i = \mathrm{Attention}(Q W_i^{Q}, K W_i^{K}, V W_i^{V})
- **Motion suggestion**: Deterministic Morph transition from `06_scaled_dot_product` (`sdp-head-core` → `mha-head-core`); sequential reveal of parallel heads, Concat block, and OMML equations.

#### Slide 08 - Three Attention Modes & Interactive Causal Masking

- **Audience move**: Distinguish all three ways attention operates inside the Transformer and inspect exactly how −∞ masking enforces autoregressive decoding.
- **Relationships**: membership of three distinct attention deployments (Encoder Self-Attention, Masked Decoder Self-Attention, Encoder–Decoder Cross-Attention) plus causal masking structure
- **Rhythm**: dense
- **Composition**: Upper band sets three crisp parallel architectural blueprints (Encoder bidirectional all-to-all, Decoder masked lower-triangular, Cross-Attention decoder Q querying encoder K/V) using solid preset nodes and directional connectors; lower zone pairs an interactive click control (`inspect-mask-btn`, zero hyperlinks) on the left with a dedicated reveal panel (`causal-mask-overlay`) displaying the 5×5 upper-triangular −∞ causal mask matrix blocking leftward information flow.
- **Title**: Three Attention Modes & Autoregressive Causal Masking
- **Core message**: Encoder self-attention is fully bidirectional, encoder–decoder attention bridges decoder queries to encoder memory, and masked decoder self-attention blocks leftward flow via −∞ logits.
- **Content**: (1) Encoder self-attention: Q, K, V all from previous encoder layer—every position attends to all positions; (2) Masked decoder self-attention: masks illegal future connections to −∞ before softmax to prevent leftward information flow and preserve auto-regressive generation; (3) Encoder–decoder attention: queries from previous decoder layer, keys and values from encoder output. Fact IDs: F024.
- **Motion suggestion**: Enter the three attention columns smoothly; bind `causal-mask-overlay` entrance (`entrance_wipe` / `entrance_fade`, `trigger: "on-click"`) to clicking the dedicated `inspect-mask-btn` control group via `trigger_shape`.

#### Slide 09 - Position-Wise FFN & Sinusoidal Positional Encoding

- **Audience move**: Complete the layer anatomy by pairing per-token nonlinear capacity (FFN) with geometry-based order injection (sinusoidal waves).
- **Relationships**: contrast and complementarity of two core modules—Position-Wise FFN (identical nonlinear projection per token) and Sinusoidal Positional Encoding (geometric multi-frequency position signals)
- **Rhythm**: dense
- **Composition**: Asymmetric two-column drafting spread divided by a crisp vertical hairline rule: Left column (42% width) presents the 512 → 2048 → 512 bottleneck-expansion diagram, editable FFN OMML formula, and role note; Right column (54% width) mounts both editable Sinusoidal PE OMML equations above a crisp precision-plotted SVG multi-frequency sinusoid wave diagram (geometric wavelengths from 2π to 10000·2π) and the linear-offset relative-position insight.
- **Title**: Position-Wise FFN & Sinusoidal Positional Encoding
- **Core message**: A two-layer ReLU FFN adds per-position capacity (d_ff = 2048), while geometric sinusoids inject token order so any fixed offset k is a linear transformation of PE(pos).
- **Content**: Position-wise FFN(x) = max(0, xW_1 + b_1)W_2 + b_2 applied identically to every position (d_ff = 2048 in Base, 4096 in Big); Sinusoidal PE(pos, 2i) = sin(pos / 10000^(2i/d_model)) and PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model)); wavelengths form a geometric progression from 2π to 10000·2π; PE(pos+k) is a linear function of PE(pos) aiding relative-position learning and extrapolation; learned positional embeddings performed nearly identically. Fact IDs: F004, F005, F008, F016, F025, F026, F029.
- **Mathematical content**: \mathrm{FFN}(x) = \max(0, x W_1 + b_1) W_2 + b_2 ; \mathrm{PE}_{(pos, 2i)} = \sin\!\left(\frac{pos}{10000^{2i/d_{\mathrm{model}}}}\right) ; \mathrm{PE}_{(pos, 2i+1)} = \cos\!\left(\frac{pos}{10000^{2i/d_{\mathrm{model}}}}\right)

### Part 3: Training Recipe & WMT 2014 Empirical Proof

#### Slide 10 - Training Recipe & Noam Warmup Schedule

- **Audience move**: Connect the optimization mathematics, regularization safeguards, and modest 8-GPU hardware budget that trained both models cleanly.
- **Relationships**: order of learning-rate phases (4,000-step linear warmup → inverse-square-root decay) paired with structured hardware, corpus, optimizer, and regularization parameters
- **Rhythm**: dense
- **Composition**: Left two-thirds pairs a calibrated native `line_chart` (`data_visual_svg.py`, `thousands: true`, gold warmup peak callout at step 4,000) directly above the editable Noam LR OMML formula plate; right third organizes the crisp engineering spec ledger (Corpora & BPE/WordPiece vocab, 8× NVIDIA P100 duration for Base 12h vs Big 3.5d, Adam β₁/β₂/ε, dropout & label smoothing).
- **Title**: Training Recipe & Noam Learning-Rate Schedule
- **Core message**: A 4,000-step linear warmup followed by inverse-square-root decay trained Transformer Base in 12 hours and Transformer Big in 3.5 days on a single 8× P100 node.
- **Content**: Data: WMT 2014 EN–DE ~4.5M sentence pairs (~37,000 shared BPE tokens), EN–FR 36M sentences (32,000 word-piece tokens), batches ~25,000 source + ~25,000 target tokens; Hardware: 1 node × 8 NVIDIA P100 GPUs (Base 0.4 s/step, 100k steps ≈ 12 h; Big 1.0 s/step, 300k steps ≈ 3.5 d); Optimizer: Adam (β₁=0.9, β₂=0.98, ε=10⁻⁹), lrate = d_model⁻⁰·⁵ · min(step⁻⁰·⁵, step · warmup⁻¹·⁵) with 4,000 warmup steps (peak ≈ 6.99×10⁻⁴ at d_model=512); Regularization: residual dropout P_drop=0.1 (0.3 for Big EN–FR), label smoothing ε_ls=0.1. Fact IDs: F013, F014, F015, F027.
- **Mathematical content**: \mathrm{lrate} = d_{\mathrm{model}}^{-0.5} \cdot \min\!\left(\mathrm{step}^{-0.5},\; \mathrm{step} \cdot \mathrm{warmup\_steps}^{-1.5}\right)
- **Native-ready**: `noam-lr-schedule=yes`

#### Slide 11 - WMT 2014 Translation SOTA: EN–DE & EN–FR Benchmarks

- **Audience move**: See unmistakable empirical dominance across both standard WMT 2014 translation suites—including beating massive prior ensembles with a single model.
- **Relationships**: contrast of BLEU quality across prior RNN/CNN single models, prior ensembles, Transformer Base, and Transformer Big on EN–DE and EN–FR
- **Rhythm**: dense
- **Composition**: Twin side-by-side publication panels on `#F7F9FC`: Left panel mounts the calibrated native `horizontal_bar_chart` for WMT 2014 EN–DE (`23.75` to `28.4` BLEU); Right panel mounts the calibrated native `horizontal_bar_chart` for WMT 2014 EN–FR (`38.1` to `41.8` BLEU). Both charts encode all prior baselines in neutral steel gray (`#94A3B8` / `#64748B`), Transformer Base in Prussian Navy (`#14355E`), and Transformer Big SOTA in warm Drafting Gold (`#D99326`), crowned by crisp top KPI callout strips (`28.4 BLEU · +2.04 over best ensemble` and `41.8 BLEU · single-model SOTA`).
- **Title**: WMT 2014 SOTA: Single Models Beat Prior Ensembles
- **Core message**: Transformer Big reaches 28.4 BLEU on EN–DE (+2.04 above the best prior ensemble) and 41.8 BLEU on EN–FR as a single model trained in 3.5 days.
- **Content**: WMT 2014 EN–DE (newstest2014): ByteNet 23.75, GNMT+RL 24.6, ConvS2S 25.16, MoE 26.03, GNMT+RL Ensemble 26.30, ConvS2S Ensemble 26.36, Transformer Base 27.3, Transformer Big 28.4. WMT 2014 EN–FR: Transformer Base 38.1, Deep-Att+PosUnk 39.2, GNMT+RL 39.92, Deep-Att Ensemble 40.4, ConvS2S 40.46, MoE 40.56, GNMT+RL Ensemble 41.16, ConvS2S Ensemble 41.29, Transformer Big 41.8. Fact IDs: F010, F011, F012.
- **Native-ready**: `wmt-ende-bleu=yes; wmt-enfr-bleu=yes`

#### Slide 12 - Compute Efficiency: The Training FLOPs Pareto Frontier

- **Audience move**: Appreciate that the Transformer did not merely score higher—it shifted the accuracy-versus-compute Pareto frontier by more than an order of magnitude.
- **Relationships**: contrast of accuracy (WMT 2014 EN–DE BLEU) against log10 training compute (FLOPs) separating prior single models, prior ensembles, and the Transformer frontier
- **Rhythm**: dense
- **Composition**: Left 66% displays a calibrated native `scatter_chart` (`data_visual_svg.py`) plotting `log₁₀(Training FLOPs)` on X against `EN–DE BLEU` on Y with two clean series—Prior Baselines & Ensembles (`#64748B`) vs Transformer Models (`#D99326` / `#14355E`)—annotated with exact FLOPs labels and a quiet reference highlight on the upper-left Pareto corner; Right 30% provides the numeric compute-reduction proof (54× fewer FLOPs than GNMT+RL Ensemble, 23× fewer than ConvS2S Ensemble) plus verified EN–FR ensemble compute magnitudes (`8.0×10²⁰` to `1.2×10²¹` FLOPs).
- **Title**: Compute Frontier: Higher BLEU at 10×–54× Fewer FLOPs
- **Core message**: Transformer Base (3.3×10¹⁸ FLOPs, 27.3 BLEU) outperforms every prior EN–DE ensemble while consuming 23× fewer FLOPs than ConvS2S Ensemble and 54× fewer than GNMT+RL Ensemble.
- **Content**: EN–DE FLOPs & BLEU pairs: Transformer Base 3.3×10¹⁸ (log10=18.52, 27.3 BLEU), ConvS2S 9.6×10¹⁸ (18.98, 25.16), MoE 2.0×10¹⁹ (19.30, 26.03), GNMT+RL 2.3×10¹⁹ (19.36, 24.60), Transformer Big 2.3×10¹⁹ (19.36, 28.40), ConvS2S Ensemble 7.7×10¹⁹ (19.89, 26.36), GNMT+RL Ensemble 1.8×10²⁰ (20.26, 26.30). EN–FR prior training costs spanned 1.0×10²⁰–1.5×10²⁰ (single) and 8.0×10²⁰–1.2×10²¹ (ensembles). Fact IDs: F010, F011, F012.
- **Native-ready**: `flops-pareto-ende=yes`

### Part 4: Ablations, Legacy & Synthesis

#### Slide 13 - Ablations & Generalization Beyond Translation

- **Audience move**: Validate which architectural decisions truly drive quality—and confirm the Transformer generalizes beyond machine translation to syntactic parsing.
- **Relationships**: contrast of verified BLEU deltas from paper ablations and model scaling paired with qualitative ablation verdicts and WSJ Section 23 constituency parsing generalization
- **Rhythm**: dense
- **Composition**: Left 56% mounts a calibrated native `horizontal_bar_chart` (`data_visual_svg.py`, signed zero-axis) of exact source-verified score deltas (`h=1` single head `−0.9`, Base→Big EN–DE `+1.1`, Big vs Prior Best Ensemble EN–DE `+2.04`, Base→Big EN–FR `+3.7`) using muted slate `#64748B` for the negative regression and Prussian Navy / Drafting Gold for positive scaling gains (zero red/green soup); Right 40% stacks a clean 3-row qualitative ablation ledger (`d_k` compatibility, dropout benefit, sinusoidal ≈ learned PE) above a dedicated WSJ Section 23 Parsing F1 evidence plate (`91.3` WSJ-only → `92.7` semi-supervised, 4-layer Transformer).
- **Title**: Ablations & Constituency Parsing Generalization
- **Core message**: Multi-head diversity, adequate key dimensionality, dropout, and scale drive quality—and a 4-layer Transformer transfers cleanly to English constituency parsing (92.7 F1).
- **Content**: Verified deltas: single-head attention (h=1) drops −0.9 BLEU vs best setting; scaling Base (65M) to Big (213M) adds +1.1 BLEU on EN–DE (27.3→28.4) and +3.7 BLEU on EN–FR (38.1→41.8); Big improves +2.04 BLEU over best prior EN–DE ensemble (26.36→28.4). Qualitative ablations: reducing d_k hurts quality; bigger models perform better; dropout helps; learned and sinusoidal positional encodings give nearly identical results. Generalization: English constituency parsing (WSJ Section 23 F1) reaches 91.3 trained on WSJ only and 92.7 semi-supervised using a 4-layer Transformer. Fact IDs: F010, F011, F016, F017.
- **Native-ready**: `ablation-scale-deltas=yes`

#### Slide 14 - From 2017 Blueprint to Modern AI Foundation

- **Audience move**: Step back from equations to appreciate the historic cultural and scientific inflection—how one 2017 MT paper became the universal backbone across language, vision, and video.
- **Relationships**: order along a 2018–2024 post-Transformer lineage connecting language, multimodal, image, and video milestones
- **Rhythm**: breathing
- **Composition**: Dramatic dark Prussian blueprint pivot (`#0D223F`) using adopted recalled study `studio:380` (`stepped-openings`): four tall architectural stepped apertures on the right slice continuously through `cover_transformer_blueprint.jpg` (`panorama=True`), while the open left column anchors a monumental warm gold `250,000+` citation figure (`Top 10 most-cited papers of the 21st century`) above a crisp horizontal/stepped 2018–2024 milestone rail (`BERT 2018 · GPT 2018+ · ViT 2021 · DALL-E 2021 · SD3 & Sora 2024`) and author diaspora note.
- **Title**: From 2017 Blueprint to Universal AI Backbone
- **Core message**: Cited over 250,000 times by 2026, the Transformer architecture expanded from machine translation to power language, vision, image synthesis, and video generation.
- **Content**: Citation milestone: >250,000 citations as of 2026—among the top ten most-cited papers of the 21st century; Post-2017 Transformer lineage: BERT (2018), GPT series (from 2018), Vision Transformer / ViT (2021), DALL-E (2021), Stable Diffusion 3 (2024), Sora (2024); People impact: all eight Google authors later departed to lead major research efforts or found AI startups. Fact IDs: F018, F019, F021.
- **Hyperlinks**: Quiet corner navigation badge → `#slide-2`.
- **Motion suggestion**: Calm reveal of the monumental `250,000+` numeral, followed by stepped directional wipe across the 2018–2024 lineage milestones while the stepped blueprint panorama frames the scene.

#### Slide 15 - Architectural Synthesis & Primary Reference

- **Audience move**: Close with three durable engineering lessons and immediate clickable access to the primary arXiv paper and deck roadmap.
- **Relationships**: membership of three enduring architectural principles distilled from the paper, anchored to full bibliographic provenance
- **Rhythm**: anchor
- **Composition**: Adopted recalled study `C003` (`quarter-circle-corner`) on crisp `#F7F9FC` technical paper: a sleek quarter-circle blueprint aperture fills the lower-right corner with the gold-accented Transformer stack of `cover_transformer_blueprint.jpg`, leaving an asymmetric architectural field across the top and left for the three distilled principles, complete 8-author NeurIPS 2017 bibliographic block, clickable `arXiv:1706.03762` external link button, and quiet `#slide-2` Roadmap return badge.
- **Title**: Why Attention Was All We Needed
- **Core message**: Replacing recurrence with parallel, constant-path self-attention turned compute scalability into the defining architectural lever of modern AI.
- **Content**: Three distilled principles: (1) Parallelism over Recurrence—O(1) sequential depth unlocks modern GPU scaling; (2) Constant-Path Routing—every token reaches every other token in O(1) hops across multi-head subspaces; (3) Simple, Transferable Inductive Bias—uniform residual blocks generalize across translation, parsing, vision, and generative media. Full citation: Vaswani, Shazeer, Parmar, Uszkoreit, Jones, Gomez, Kaiser, Polosukhin (Google, NeurIPS 2017; arXiv 1706.03762, v1 Jun 12, 2017 / v7 Aug 2, 2023). Fact IDs: F001, F002, F003, F018, F019.
- **Hyperlinks**: Primary arXiv button → `https://arxiv.org/abs/1706.03762`; Return to Roadmap badge → `#slide-2`.
- **Motion suggestion**: Calm fade-in of the closing thesis, staggered entry of the three principles, and subtle emphasis on the primary arXiv reference action.

## X. Speaker Notes Plan (Reference)

- Write 15 complete, conversational, technically rigorous lecture scripts in `notes/total.md` (`# 01_cover` … `# 15_closing_synthesis`), matching `instructional` mode register: explain intuition before notation, walk through why each equation works, cite exact WMT 2014 figures and FLOPs naturally without reciting every table cell, weave the Beatles title trivia ("All You Need Is Love") organically into Slide 01/03, and bridge smoothly across all four acts. Never vocalize `F0xx` IDs, coordinates, colors, or group names.

## Forbidden

- No AI-generated images (user)
- No 3-way RGB color soup — stay within dominant Prussian blueprint navy plus warm complementary drafting gold over technical neutrals (user)
- Never leak internal F0xx fact IDs into visible slides or speaker notes (user)
