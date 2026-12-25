<!-- ppt-master-schema: design-spec/v1 -->
# Attention Is All You Need - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | Attention Is All You Need |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 15 |
| Primary Language | en-US |
| Target Audience | Machine learning engineers, AI researchers, and technical practitioners seeking a rigorous architectural walkthrough of the 2017 Transformer paper |
| Communication Intent | Explain the problem the Transformer solved, its encoder-decoder architecture, scaled dot-product and multi-head equations, Table 1 complexity bounds, WMT 2014 empirical benchmarks, training recipe, ablations, and long-term impact |
| Desired Audience Outcome | Understand why pure self-attention eliminates sequential bottlenecks, trace Q/K/V and positional encoding math, verify BLEU and FLOPs dominance, and connect the 2017 paper to modern foundation models |
| Core Message / Ask / Action | Dispensing with recurrence and convolutions entirely via multi-head self-attention achieves O(1) sequential operations and path length while setting new WMT 2014 state of the art (28.4 EN-DE, 41.8 EN-FR BLEU) in 3.5 days on 8×P100 GPUs |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user request |
| Custom Animations | enabled — user request |
| Narration Audio | disabled — default |
| Required Coverage | All 8 Google authors & arXiv:1706.03762 (NeurIPS 2017); N=6 Base (65M) & Big (213M) architecture with native OMML equations; Paper Table 1 complexity bounds; WMT 2014 EN-DE/EN-FR BLEU & FLOPs; 8×P100 Noam training recipe, ablations & WSJ 92.7 F1 parsing; 2017–2026 legacy (250,000+ citations) |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: custom
- **Mode References**: instructional
- **Mode Behavior**: Rigorous academic paper architectural walkthrough combining first-principles mechanism explanation, native OMML equations, quantitative empirical benchmarks, and reproducible training specifications across all 15 sheets.
- **Visual style**: custom
- **Visual Style References**: blueprint
- **Visual Style Behavior**: Unified Prussian-Navy academic cyanotype drafting-sheet identity across all 15 slides (`#0B1F3A` deep navy ground, subtle transparent blueprint drafting grid, crisp thin hairline frames, coordinate registration ticks, open schematic breathing room, elevated `#15325A` formula/table bays, and restrained `#F5A623` amber-gold focal highlights).

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #0B1F3A | Deep Prussian-Navy cyanotype drafting sheet ground across ALL 15 slides (P01–P15) |
| Secondary background | #10284A | Secondary band and recessed blueprint panel (paired with #15325A elevated schematic plates, formula bays, and table headers) |
| Primary | #7FB3D5 | Cyanotype structural ink for blueprint outlines, connectors, and schematic geometry |
| Accent | #F5A623 | Warm amber-gold focal highlight reserved for key formulas, Transformer SOTA breakthroughs, and O(1) paths |
| Secondary accent | #38BDF8 | Electric cyan secondary accent for Q/K/V routing paths and secondary data series |
| Body text | #E8F1FA | High-contrast ice-white primary prose on dark Prussian navy |
| Secondary text | #B4CBE0 | Readable slate-ice captions, coordinates, and axis labels (WCAG AA >= 4.5:1 on #0B1F3A and #15325A) |
| Divider | #3C5A80 | Precision blueprint hairline rules and coordinate ticks (paired with #1D3E6B subtle grid, #4ADE80 positive, #F87171 negative/bottleneck) |

## IV. Typography System

- **Title stack**: Cambria, serif
- **Body stack**: Segoe UI, sans-serif
- **Code stack**: Consolas, monospace

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 38 |
| Subtitle | 26 |
| Annotation | 15 |
| Code | 16 |

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/cpu | Compute hardware and GPU throughput |
| tabler-outline/stack-3 | Layered encoder-decoder architecture stack |
| tabler-outline/network | Multi-head attention graph and routing |
| tabler-outline/math | Mathematical formulation and scaling |
| tabler-outline/chart-bar | Empirical translation benchmarks and metrics |
| tabler-outline/clock | Training time and sequential latency |
| tabler-outline/bolt | Parallel execution and efficiency speedup |
| tabler-outline/eye | Attention inspection and causal masking |
| tabler-outline/book-2 | Primary paper publication and archive |
| tabler-outline/compass | Blueprint navigation and architectural roadmap |
| tabler-outline/adjustments | Hyperparameters, ablations, and regularization |
| tabler-outline/git-branch | Residual paths and architectural lineage |
| tabler-outline/table | Complexity comparison matrix |
| tabler-outline/wave-sine | Sinusoidal positional encoding wavelengths |
| tabler-outline/lock | Causal leftward masking constraint |
| tabler-outline/alert-triangle | Sequential bottleneck and gradient saturation |
| tabler-outline/external-link | External arXiv archive link |
| tabler-outline/route | Maximum signal path length across tokens |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P09 | table | comparison_matrix | Paper Table 1 complexity bounds across 4 layer types |
| P10 | chart | horizontal_bar_chart | WMT 2014 EN-DE and EN-FR BLEU comparison against prior SOTA and ensembles |
| P11 | chart | scatter_chart | WMT 2014 EN-DE BLEU vs log10 Training FLOPs Pareto efficiency frontier |
| P12 | chart | line_chart | Deterministic Noam learning rate warmup and inverse-square-root decay curve |
| P13 | chart | column_chart | Source-verified ablation sensitivity and model scale impact deltas |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_transformer_blueprint.jpg | Prussian navy technical blueprint showing isometric 6-layer Transformer stack and 8-node bipartite attention graph | adaptive | user | Existing |

## IX. Content Outline

### Part 1: Problem & Architecture

#### Slide 01 - Cover: Attention Is All You Need

- **Audience move**: Anchor the paper's bibliographic identity and headline breakthrough immediately in an engineering blueprint frame.
- **Relationships**: none
- **Rhythm**: anchor
- **Title**: Attention Is All You Need
- **Core message**: Pure attention architecture replacing recurrence and convolutions, achieving 28.4 EN-DE and 41.8 EN-FR BLEU in 3.5 days on 8×P100 GPUs.
- **Cover impact**: Full-bleed Prussian blueprint hero featuring the 6-layer isometric stack and attention graph, paired with the three headline proof metrics (28.4 EN-DE, 41.8 EN-FR, 3.5d on 8×P100) and all eight Google authors.
- **Images (binding)**: `cover_transformer_blueprint.jpg`
- **Content**: NeurIPS 2017 · arXiv:1706.03762 (submitted June 12, 2017; v7 August 2, 2023). Authors: Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, Illia Polosukhin (Google). Headline metrics: 28.4 EN-DE BLEU, 41.8 EN-FR BLEU, 3.5 days on 8× NVIDIA P100 GPUs. Title nods to the Beatles' "All You Need Is Love." Fact IDs: F001, F002, F003, F012, F014, F020.
- **Composition**: Full-bleed `cover_transformer_blueprint.jpg` with subtle left Prussian scrim so left-half title sits cleanly between the artwork's horizontal dimension brackets while the right isometric blueprint remains unobstructed; bottom KPI strip on left zone.
- **Motion suggestion**: Morph anchor rail and sheet badge to Slide 02.

#### Slide 02 - Blueprint Index: Four-Part Technical Roadmap

- **Audience move**: Orient technical readers across the four architectural parts and enable direct slide jumps.
- **Relationships**: order (4 sequential roadmap parts); link (each part maps to its exact chapter entry slide)
- **Rhythm**: anchor
- **Title**: Blueprint Index: Four-Part Technical Roadmap
- **Core message**: Follow the paper from the sequential RNN bottleneck through attention mechanics, complexity and WMT benchmarks, to training and legacy.
- **Hyperlinks**: Part I card → `#slide-3`; Part II card → `#slide-5`; Part III card → `#slide-9`; Part IV card → `#slide-12`.
- **Content**: Part I (Slides 03–04): Problem & Architecture — breaking O(n) recurrence and the N=6 Encoder–Decoder blueprint. Part II (Slides 05–08): Core Attention Mechanics — Scaled Dot-Product, Multi-Head h=8, Three Attention Uses, FFN & Sinusoidal PE. Part III (Slides 09–11): Complexity & Benchmarks — Table 1 bounds, WMT 2014 EN-DE/EN-FR BLEU, and FLOPs dominance. Part IV (Slides 12–15): Training, Ablations & Legacy — 8×P100 Noam schedule, ablations & WSJ parsing, and 250,000+ citation lineage. Fact IDs: F003, F004, F009, F012, F014, F018.
- **Composition**: Unified Prussian-Navy cyanotype drafting-sheet index with four clean hairline blueprint plates arranged in a 2×2 architectural grid with coordinate indices and explicit `#slide-N` jump badges.
- **Motion suggestion**: Morph rail and sheet badge from Slide 01.

#### Slide 03 - Why Replace Recurrence? Breaking the O(n) Sequential Wall

- **Audience move**: Expose why sequential hidden states throttle parallel GPU hardware and long-range credit assignment, motivating pure self-attention.
- **Relationships**: contrast (Recurrent O(n) sequential chain vs Self-Attention O(1) parallel all-to-all mesh)
- **Rhythm**: breathing
- **Title**: Why Replace Recurrence? Breaking the O(n) Sequential Wall
- **Core message**: Self-attention collapses both sequential operations and maximum token-to-token path length from O(n) to O(1), unlocking parallel training.
- **Content**: Recurrent networks compute h_t from h_{t-1}, imposing O(n) sequential operations that block parallelization across positions and O(n) maximum path length that impedes long-range dependency learning. Self-attention connects every token pair in O(1) sequential steps and O(1) path length, and runs faster per layer than recurrence whenever sequence length n < d (typical for BPE/word-piece translation sentences). Fact IDs: F003, F009, F030.
- **Composition**: Split schematic blueprint comparing a constrained coral-highlighted RNN serial chain (left, with `after_effect: dim` target) against a clean Prussian/cyan/gold parallel all-to-all attention mesh (right) and a compact bottom path-length & n<d regime bar with zero overflow.
- **Motion suggestion**: Apply `after_effect: dim` on the RNN sequential bottleneck group after emphasis; Morph the parallel attention block into Slide 04.

#### Slide 04 - Transformer Architecture: N=6 Encoder–Decoder Blueprint

- **Audience move**: Map the complete end-to-end Transformer block topology, residual LayerNorm wrappers, and Base vs Big scale parameters.
- **Relationships**: parent (Encoder N=6 and Decoder N=6 stacks containing wrapped sub-layers); link (Encoder output feeds Decoder cross-attention)
- **Rhythm**: dense
- **Title**: Transformer Architecture: N=6 Encoder–Decoder Blueprint
- **Core message**: Identical N=6 encoder and decoder stacks wrap attention and feed-forward sub-layers in uniform d_model residual normalization blocks.
- **Mathematical content**: \mathrm{LayerNorm}(x + \mathrm{Sublayer}(x))
- **Content**: Encoder (N=6 layers): Multi-Head Self-Attention + Position-Wise FFN, each wrapped in LayerNorm(x + Sublayer(x)) with all sub-layers outputting d_model=512. Decoder (N=6 layers): Masked Multi-Head Self-Attention + Encoder–Decoder Cross-Attention + Position-Wise FFN, feeding Linear + Softmax output probabilities. Base model: N=6, d_model=512, h=8, d_k=d_v=64, d_ff=2048 (~65M params). Big model: N=6, d_model=1024, h=16, d_ff=4096 (~213M params). Fact IDs: F003, F004, F005, F024, F028.
- **Composition**: Left 65% native preset-and-connector schematic of the N=6 Encoder stack feeding the N=6 Decoder stack; right 35% specification title block with native OMML residual formula and Base vs Big parameter specs.
- **Motion suggestion**: Morph attention core from Slide 03; Morph the Scaled Dot-Product sub-layer callout into Slide 05.

### Part 2: Core Attention Mechanics

#### Slide 05 - Scaled Dot-Product Attention: Stabilizing Gradients with 1/√d_k

- **Audience move**: Trace the exact Q, K, V matrix flow, understand why 1/√d_k prevents softmax saturation, and inspect optional causal masking interactively.
- **Relationships**: order (MatMul QK^T → Scale 1/√d_k → Mask optional → Softmax → MatMul V)
- **Rhythm**: dense
- **Title**: Scaled Dot-Product Attention: Stabilizing Gradients with 1/√d_k
- **Core message**: Dividing raw dot products by √d_k keeps variance at unity so softmax avoids vanishing-gradient saturation for large d_k.
- **Mathematical content**: \mathrm{Attention}(Q, K, V) = \mathrm{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V ; \mathrm{Var}(q \cdot k) = d_k \;\Rightarrow\; \mathrm{Var}\!\left(\frac{q \cdot k}{\sqrt{d_k}}\right) = 1
- **Content**: Inputs Q (queries), K (keys), V (values) flow through MatMul(Q, K^T), Scale (1/√d_k), optional Mask (setting illegal future connections to −∞ before softmax), Softmax normalization, and MatMul with V. Without scaling, dot products grow in magnitude with d_k, pushing softmax into flat, tiny-gradient regions. Includes interactive click-to-inspect causal mask matrix showing allowed lower-triangular cells vs −∞ masked future positions. Fact IDs: F006, F022, F024.
- **Composition**: Left vertical native flow pipeline (presets + bound connectors) from Q/K/V inputs to weighted output; right upper native OMML equation plate; right lower variance diagnostic + interactive `trigger_shape` click button revealing the causal mask overlay panel.
- **Motion suggestion**: Morph from Slide 04 attention node; interactive `trigger_shape` click reveals causal mask detail panel; Morph attention unit into Slide 06.

#### Slide 06 - Multi-Head Attention: Parallel Subspace Projections

- **Audience move**: Show how splitting d_model=512 across h=8 parallel heads captures diverse dependencies at the same compute cost as a single full-width head.
- **Relationships**: parent (MultiHead splits into h=8 parallel projected attention heads then concatenates through W^O)
- **Rhythm**: dense
- **Title**: Multi-Head Attention: Parallel Subspace Projections
- **Core message**: Eight parallel d_k=d_v=64 heads jointly attend to different representation subspaces at nearly the same total cost as single-head full-dimension attention.
- **Mathematical content**: \mathrm{MultiHead}(Q, K, V) = \mathrm{Concat}(\mathrm{head}_1, \dots, \mathrm{head}_h) W^O ; \mathrm{head}_i = \mathrm{Attention}(Q W_i^Q, K W_i^K, V W_i^V)
- **Content**: Linear projections W_i^Q, W_i^K, W_i^V map d_model=512 into h=8 parallel subspaces of d_k = d_v = d_model / h = 64 (Big: h=16, d_model=1024). Outputs from all h heads are concatenated back to d_model and linearly mixed by W^O. Because each head operates in reduced dimension d_k=64, total FLOPs stay comparable to single-head attention at full d_model=512. Fact IDs: F004, F005, F007, F023.
- **Composition**: Wide bottom-to-top engineering schematic showing parallel projected heads converging into Concat + Linear W^O, paired with top-right OMML equation plate and dimension-budget readout (8 × 64 = 512).
- **Motion suggestion**: Morph single-head attention unit from Slide 05; Morph Q/K/V projection bus into Slide 07.

#### Slide 07 - Three Attention Uses: Routing Q, K, and V Across the Stack

- **Audience move**: Distinguish all three attention sites inside the Transformer by where Q, K, and V originate and which positions remain visible.
- **Relationships**: contrast (3 distinct Q/K/V routing topologies: Encoder Self-Attention, Masked Decoder Self-Attention, Encoder–Decoder Cross-Attention)
- **Rhythm**: breathing
- **Title**: Three Attention Uses: Routing Q, K, and V Across the Stack
- **Core message**: One attention primitive serves bidirectional encoding, causal auto-regressive decoding, and source-to-target alignment purely by routing Q, K, and V.
- **Content**: (1) Encoder Self-Attention: Q, K, V all come from the previous encoder layer; every position attends to every position in the source sequence. (2) Masked Decoder Self-Attention: Q, K, V come from the previous decoder layer; upper-triangular masking blocks leftward information flow to preserve auto-regressive generation. (3) Encoder–Decoder Cross-Attention: Q comes from the previous decoder layer while K and V come from the top encoder output, aligning every target token with all source positions. Fact IDs: F024.
- **Composition**: Three clean architectural blueprint lanes side-by-side, each containing a miniature bipartite routing diagram with color-coded Q (gold) and K/V (cyan) bound connectors plus causal lock callout on lane 2.
- **Motion suggestion**: Morph Q/K/V bus from Slide 06; staggered entrance across the three routing lanes.

#### Slide 08 - Position-Wise FFN & Sinusoidal Positional Encoding

- **Audience move**: Complete the Transformer layer mechanics with its per-token nonlinear capacity (FFN) and recurrence-free order injection (sinusoids).
- **Relationships**: membership (two complementary non-attention components inside every layer/input boundary)
- **Rhythm**: dense
- **Title**: Position-Wise FFN & Sinusoidal Positional Encoding
- **Core message**: Every layer pairs a two-layer d_ff=2048 ReLU feed-forward expansion with multi-frequency sinusoidal waves that let fixed offsets act as linear transforms.
- **Mathematical content**: \mathrm{FFN}(x) = \max(0, x W_1 + b_1) W_2 + b_2 ; \mathrm{PE}_{(pos,\, 2i)} = \sin\!\left(\frac{pos}{10000^{2i / d_{\mathrm{model}}}}\right) ; \mathrm{PE}_{(pos,\, 2i+1)} = \cos\!\left(\frac{pos}{10000^{2i / d_{\mathrm{model}}}}\right)
- **Content**: Position-wise FFN applies two linear transforms with ReLU independently to each token: 512 → 2048 → 512 (Big: 1024 → 4096 → 1024). Sinusoidal Positional Encoding injects order without recurrence via geometric-progression wavelengths from 2π to 10000·2π. Learned positional embeddings yielded nearly identical quality, but sinusoids were chosen because PE(pos+k) is a linear function of PE(pos) for any fixed offset k, aiding relative-position learning and sequence-length extrapolation. Fact IDs: F004, F005, F008, F016, F025, F026, F029.
- **Composition**: Asymmetric two-zone engineering spread: left column houses Position-Wise FFN bottleneck/expansion diagram + OMML formula; right column houses the two sinusoidal OMML formulas + deterministic multi-wavelength sine/cosine harmonic wave diagram spanning 2π to 10000·2π.
- **Motion suggestion**: Staggered reveal of FFN expansion followed by sinusoidal wavelength spectrum.

### Part 3: Complexity & Benchmarks

#### Slide 09 - Paper Table 1: Layer Complexity & Path-Length Bounds

- **Audience move**: Compare all four sequence-layer families rigorously across compute complexity, sequential bottlenecks, and long-range path length.
- **Relationships**: contrast (4 layer types compared across 3 asymptotic criteria)
- **Rhythm**: dense
- **Title**: Paper Table 1: Layer Complexity & Path-Length Bounds
- **Core message**: Self-attention is the only layer achieving simultaneous O(1) sequential operations and O(1) maximum path length while beating recurrence whenever n < d.
- **Native-ready**: `p09-complexity-table=yes`
- **Content**: Native Table 1 comparing Layer Type (Self-Attention, Recurrent, Convolutional, Self-Attention restricted window r) across Complexity per Layer (O(n²·d), O(n·d²), O(k·n·d²), O(r·n·d)), Sequential Operations (O(1), O(n), O(1), O(1)), and Maximum Path Length (O(1), O(n), O(log_k n), O(n/r)). Key regime callout: self-attention is faster per layer than recurrence whenever sequence length n < d, which holds for typical BPE/word-piece machine translation sentences. Fact IDs: F009, F030.
- **Composition**: Authoritative full-width native semantic Table 1 occupying upper two-thirds with highlighted Self-Attention row and semantic status cells, paired with a clean 3-column bottom asymptotic takeaway strip (Compute Regime n < d, Parallelism O(1), Long-Range Path O(1)).

#### Slide 10 - WMT 2014 Translation Benchmarks: New Single-Model SOTA

- **Audience move**: Quantify Transformer's accuracy jump over prior recurrent, convolutional, and multi-model ensemble systems on both WMT 2014 tasks.
- **Relationships**: contrast (Transformer Base & Big vs prior single models and ensembles across EN-DE and EN-FR BLEU)
- **Rhythm**: dense
- **Title**: WMT 2014 Translation Benchmarks: New Single-Model SOTA
- **Core message**: Transformer Big achieves 28.4 BLEU on EN-DE (+2.04 over the best prior ensemble) and 41.8 BLEU on EN-FR as a single model.
- **Native-ready**: `p10-ende-bleu-chart=yes; p10-enfr-bleu-chart=yes`
- **Content**: WMT 2014 EN-DE (newstest2014 BLEU): ByteNet 23.75, GNMT+RL 24.6, ConvS2S 25.16, MoE 26.03, GNMT+RL Ensemble 26.30, ConvS2S Ensemble 26.36, Transformer Base 27.3, Transformer Big 28.4. WMT 2014 EN-FR (BLEU): Transformer Base 38.1, Deep-Att+PosUnk 39.2, GNMT+RL 39.92, Deep-Att Ensemble 40.4, ConvS2S 40.46, MoE 40.56, GNMT+RL Ensemble 41.16, ConvS2S Ensemble 41.29, Transformer Big 41.8. Headline: single Transformer Big beats every prior ensemble on both benchmarks. Fact IDs: F010, F011, F012.
- **Composition**: Top KPI header badges (28.4 EN-DE, 41.8 EN-FR) paired with two side-by-side native horizontal bar charts (left: WMT14 EN-DE, right: WMT14 EN-FR) highlighting Transformer Big in drafting gold and Transformer Base in signal cyan.
- **Motion suggestion**: Morph the 28.4 BLEU Transformer Big badge directly into Slide 11.

#### Slide 11 - Compute Efficiency: Orders-of-Magnitude FLOPs Dominance

- **Audience move**: Prove that Transformer's accuracy gains did not come from brute-force compute, but from dramatically higher efficiency per FLOP.
- **Relationships**: contrast (Pareto frontier of BLEU vs log10 Training FLOPs across EN-DE architectures)
- **Rhythm**: dense
- **Title**: Compute Efficiency: Orders-of-Magnitude FLOPs Dominance
- **Core message**: Transformer Base surpasses prior ensembles at 55× fewer FLOPs than GNMT+RL Ensemble, while Transformer Big sets EN-FR SOTA at 52× lower compute than ConvS2S Ensemble.
- **Native-ready**: `p11-flops-pareto-chart=yes`
- **Content**: WMT 2014 EN-DE Pareto pairs (Training FLOPs, BLEU): Transformer Base 3.3×10^18 (27.3), ConvS2S 9.6×10^18 (25.16), MoE 2.0×10^19 (26.03), GNMT+RL 2.3×10^19 (24.6), Transformer Big 2.3×10^19 (28.4), ConvS2S Ensemble 7.7×10^19 (26.36), GNMT+RL Ensemble 1.8×10^20 (26.30). EN-FR training FLOPs context: Deep-Att+PosUnk 1.0×10^20 to ConvS2S Ensemble 1.2×10^21 vs Transformer Big 2.3×10^19 (~52× lower compute for higher BLEU). Fact IDs: F010, F011, F012.
- **Composition**: Left 64% native scatter chart plotting log10(Training FLOPs) vs EN-DE BLEU exposing the upper-left Pareto frontier; right 36% compute-ratio blueprint ledger comparing Base/Big against ensembles on both EN-DE and EN-FR.
- **Motion suggestion**: Morph Transformer Big highlight badge from Slide 10.

### Part 4: Training, Ablations & Legacy

#### Slide 12 - Training Recipe & Noam Learning-Rate Schedule

- **Audience move**: Deliver the exact reproducible training setup — data, batching, hardware, Adam hyperparameters, regularization, and Noam LR schedule.
- **Relationships**: order (4,000-step linear warmup followed by inverse-square-root decay across 100k/300k training steps)
- **Rhythm**: dense
- **Title**: Training Recipe & Noam Learning-Rate Schedule
- **Core message**: Trained on a single 8×P100 machine in 12 hours (Base) or 3.5 days (Big) using Adam, 4,000-step linear warmup, and label smoothing.
- **Mathematical content**: \mathrm{lrate} = d_{\mathrm{model}}^{-0.5} \cdot \min\!\left(\mathrm{step}^{-0.5},\; \mathrm{step} \cdot \mathrm{warmup}^{-1.5}\right)
- **Native-ready**: `p12-noam-lr-chart=yes`
- **Content**: Hardware & wall time: single machine with 8× NVIDIA P100 GPUs; Base 0.4 s/step × 100,000 steps ≈ 12 hours; Big 1.0 s/step × 300,000 steps ≈ 3.5 days. Data & batching: EN-DE ~4.5M sentence pairs (shared ~37k BPE vocab); EN-FR 36M sentences (32k word-piece vocab); ~25k source + ~25k target tokens per batch. Optimizer & regularization: Adam (β₁=0.9, β₂=0.98, ε=10⁻⁹), warmup=4,000 steps, residual dropout P_drop=0.1 (0.3 for Big EN-FR), label smoothing ε_ls=0.1. Fact IDs: F013, F014, F015, F027.
- **Composition**: Left 56% native line chart plotting exact deterministic Noam LR curves for d_model=512 (Base) and d_model=1024 (Big) with native OMML equation plate above; right 44% structured 3-block engineering specification ledger (Hardware/Time, Corpora/Batching, Adam/Regularization).

#### Slide 13 - Ablations & Generalization: Constituency Parsing

- **Audience move**: Show which architectural choices matter most under ablation and prove the Transformer transfers beyond machine translation.
- **Relationships**: contrast (Ablation/scaling Δ BLEU impacts alongside WSJ Section 23 constituency parsing generalization)
- **Rhythm**: dense
- **Title**: Ablations & Generalization: Constituency Parsing
- **Core message**: Multi-head diversity, adequate key width, model scale, and dropout each drive translation quality, while a 4-layer Transformer generalizes to 92.7 F1 on WSJ parsing.
- **Native-ready**: `p13-ablation-scale-chart=yes`
- **Content**: Key ablation findings: single-head attention (h=1) loses 0.9 BLEU vs the optimal multi-head setting; reducing key dimension d_k hurts compatibility quality; bigger models (Base 65M → Big 213M) improve BLEU by +1.1 (EN-DE) and +3.7 (EN-FR); dropout helps significantly; learned vs sinusoidal positional embeddings produce nearly identical results. Generalization to English Constituency Parsing (WSJ Section 23 F1): 4-layer Transformer reaches 91.3 F1 trained on WSJ only and 92.7 F1 semi-supervised (+1.4 F1). Fact IDs: F004, F005, F010, F011, F016, F017.
- **Composition**: Left 54% native column chart displaying source-verified translation deltas (h=1 vs optimal −0.9 BLEU, Big vs Base EN-DE +1.1, Big vs Base EN-FR +3.7) paired with compact ablation sensitivity checklist below; right 46% English Constituency Parsing (WSJ-23) blueprint panel highlighting 91.3 → 92.7 F1 with precision progress bar indicators.

#### Slide 14 - Architectural Lineage & Legacy (2017–2026)

- **Audience move**: Connect the 2017 translation architecture to the multimodal foundation-model era and its historic research impact.
- **Relationships**: order (chronological 2017→2024+ milestone lineage across language, vision, image, and video models)
- **Rhythm**: breathing
- **Title**: Architectural Lineage & Legacy (2017–2026)
- **Core message**: With over 250,000 citations by 2026, the Transformer became the shared backbone across language, vision, image synthesis, and video generation.
- **Content**: Impact scale: >250,000 citations as of 2026, placing it among the top ten most-cited papers of the 21st century; all eight authors subsequently left Google to lead AI organizations or found startups. Chronological lineage built on the Transformer: 2017 Transformer (NeurIPS), 2018 BERT (encoder lineage) & GPT series (decoder lineage), 2021 Vision Transformer / ViT & DALL-E (visual & multimodal leap), 2024 Stable Diffusion 3 & Sora (diffusion-transformer image and video generation). Fact IDs: F018, F019, F021.
- **Composition**: Crisp horizontal architectural timeline spanning 2017 → 2024+ using native bound connectors and milestone nodes, crowned by an impactful top-right `250,000+` citation architectural callout and author-legacy note along the lower rail.

#### Slide 15 - Closing Synthesis & Primary Archive

- **Audience move**: Consolidate the three durable engineering principles of the paper and give readers one-click access to the primary arXiv publication.
- **Relationships**: membership (3 core architectural takeaways converging on the primary paper archive)
- **Rhythm**: anchor
- **Title**: Attention Is All You Need — Architectural Takeaways
- **Core message**: Replacing recurrence with parallel multi-head self-attention unified O(1) signal paths, orders-of-magnitude training efficiency, and cross-modal scalability.
- **Images (binding)**: `cover_transformer_blueprint.jpg`
- **Hyperlinks**: Primary Archive button (`arXiv:1706.03762`) → `https://arxiv.org/abs/1706.03762`.
- **Content**: Takeaway 1 (Parallelism): O(1) sequential operations and O(1) max path length remove the recurrent bottleneck. Takeaway 2 (Efficiency): Multi-head scaled dot-product attention reaches 28.4 EN-DE / 41.8 EN-FR BLEU in 3.5 days on 8×P100 GPUs at 50×+ lower FLOPs than ensembles. Takeaway 3 (Generality): One uniform residual architecture transfers from translation and WSJ parsing (92.7 F1) to modern language, vision, and video foundation models. Primary source CTA: Vaswani et al., NeurIPS 2017 · Read full paper at https://arxiv.org/abs/1706.03762. Fact IDs: F001, F002, F009, F012, F014, F017, F018, F019.
- **Composition**: Deep Prussian blueprint finale mirroring P01's visual DNA with subtle right-framed `cover_transformer_blueprint.jpg` under a wide Prussian scrim, three crisp gold-accented architectural takeaway plates, and an unmistakable clickable arXiv archive button.

## Forbidden

- Never print internal Fact IDs (F001–F099) or source filenames in any slide SVG or speaker note (user)
- Never use literal `!!` inside any SVG `id` attribute (user)
- No AI-generated images — reuse only the supplied cover blueprint and pure native vector/chart/table/math elements (user)
