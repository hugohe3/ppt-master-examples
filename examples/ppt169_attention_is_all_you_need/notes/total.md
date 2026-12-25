# 01_cover

Welcome to this technical architecture walkthrough of Attention Is All You Need, published by Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan Gomez, Lukasz Kaiser, and Illia Polosukhin at Google for the thirty-first NeurIPS conference in December 2017. Before this paper, state-of-the-art sequence transduction depended on recurrent or convolutional encoder-decoder networks coupled with an attention bridge. The authors proposed a much simpler design called the Transformer, built exclusively on parallel multi-head self-attention without any recurrence or convolution. That single architectural shift delivered 28.4 BLEU on WMT 2014 English-to-German and 41.8 BLEU on English-to-French after just three and a half days of training on eight NVIDIA P100 GPUs.

---

# 02_blueprint_index

We will inspect the paper across four engineering plates, and each card on this blueprint index links directly to its chapter opening. Part one examines why sequential recurrence hits a hardware and optimization wall, then lays out the full six-layer encoder-decoder blueprint for both Base and Big configurations. Part two zooms into the core attention equations: scaled dot-product attention, eight-head parallel subspaces, the three routing topologies across the stack, and the feed-forward and sinusoidal positional layers. Part three evaluates Paper Table 1 complexity bounds alongside WMT 2014 BLEU scores and training FLOPs efficiency. Finally, part four covers the eight-GPU Noam training recipe, architectural ablations, constituency parsing transfer, and the Transformer lineage through 2026.

---

# 03_why_replace_recurrence

Let us start with the bottleneck that motivated the entire design. Recurrent networks such as LSTMs compute each hidden state sequentially from the previous state, which means a sentence of length n requires order n serial steps that cannot be parallelized across tokens inside a batch. Just as critically, learning dependencies between distant words forces gradients to travel across order n sequential hops. Self-attention removes both obstacles at once: every token attends directly to every other token in a single parallel matrix operation, collapsing both sequential operations and maximum path length to constant order one. Moreover, whenever sequence length n is smaller than representation dimension d — which holds for typical byte-pair and word-piece translation sentences — self-attention is also faster per layer than recurrence.

---

# 04_transformer_architecture

With recurrence removed, the Transformer builds sequence transduction from two symmetrical towers of six identical layers each. Inside the encoder, every layer pairs multi-head self-attention with a position-wise feed-forward network expanding from 512 to 2,048 dimensions and back. Inside the decoder, a third sub-layer sits between masked self-attention and the feed-forward block to perform cross-attention using keys and values from the top encoder output before feeding a linear and softmax projection. Every sub-layer is wrapped in a uniform residual connection followed by layer normalization, LayerNorm of x plus Sublayer of x, keeping all internal outputs at dimension d_model. The paper evaluates two sizes: the 65-million-parameter Base model with d_model 512 and eight heads, and the 213-million-parameter Big model with d_model 1,024, sixteen heads, and 4,096 feed-forward width.

---

# 05_scaled_dot_product_attention

Zooming directly into the attention primitive reveals a five-stage pipeline: multiply queries Q against transposed keys K, divide by the square root of d_k, apply an optional causal mask, normalize with row-wise softmax, and weight the value vectors V. That one-over-square-root-of-d_k factor is mathematically essential. When query and key coordinates have unit variance, their dot product grows to variance d_k — sixty-four in the Base model — pushing softmax logits into flat saturation regions where gradients almost vanish. Dividing by eight restores unit variance and keeps optimization well conditioned. In the decoder, clicking the interactive mask inspector reveals how setting upper-triangular future logits to negative infinity drives their softmax weights to zero, enforcing strict auto-regressive generation without leftward leakage.

---

# 06_multi_head_attention

Rather than running a single attention function across all 512 dimensions, the Transformer linearly projects queries, keys, and values into eight parallel subspaces of dimension sixty-four each, runs scaled dot-product attention independently in every head, concatenates the eight outputs back to 512, and mixes them with a final output projection W_O. Running multiple heads lets the model attend simultaneously to different syntactic and semantic relationships at different positions without averaging them into one blurred weight map. Because each head operates on one-eighth of the dimensionality, the total computational cost of eight-head attention stays nearly identical to single-head attention at full model width.

---

# 07_three_attention_uses

One of the cleanest engineering properties of the Transformer is that the exact same multi-head primitive fulfills three distinct roles simply by changing where Q, K, and V originate. In encoder self-attention, queries, keys, and values all come from the previous encoder layer, allowing full bidirectional context across the entire source sentence. In masked decoder self-attention, all three inputs come from the previous decoder layer, but the negative-infinity causal barrier prevents each target position from peeking at future tokens. Finally, in encoder-decoder cross-attention, queries arrive from the decoder while keys and values arrive from the top encoder stack, enabling every target token to align dynamically across all encoded source positions.

---

# 08_ffn_and_positional_encoding

Two additional mechanisms complete each Transformer block. First, every encoder and decoder layer includes a position-wise feed-forward network — two linear transformations separated by a ReLU activation — expanding from 512 to 2,048 dimensions in Base and 1,024 to 4,096 in Big, applied identically and independently to each position. Second, because removing recurrence eliminates any built-in notion of token order, the authors inject sinusoidal positional encodings whose wavelengths form a geometric progression from two pi to ten thousand times two pi. Although learned positional embeddings achieved nearly identical translation quality, sinusoids allow any fixed offset PE of pos plus k to be expressed as a linear function of PE of pos, helping the network reason about relative positions and extrapolate to longer sequences.

---

# 09_complexity_table

Paper Table 1 summarizes the theoretical case for pure self-attention across four layer families. Comparing per-layer complexity, sequential operations, and maximum path length side by side shows why self-attention stands apart. Recurrent layers pay order n in both sequential depth and path length; convolutional layers achieve order one sequential depth but still need logarithmic path length and larger kernel cost; restricted window self-attention trims per-layer work at the expense of linear path growth. Standard self-attention is the only architecture delivering both constant order one sequential operations and constant order one maximum signal path length, while beating recurrent per-layer complexity whenever sentence length n stays below representation width d.

---

# 10_wmt2014_benchmarks

Turning from asymptotic theory to empirical benchmarks on WMT 2014 newstest2014 confirms the architectural advantage decisively. On English-to-German, Transformer Base reaches 27.3 BLEU, already beating every prior single model and multi-model ensemble including ConvS2S Ensemble at 26.36 and GNMT plus RL Ensemble at 26.30. Scaling up to Transformer Big pushes English-to-German to 28.4 BLEU — more than two full BLEU points above the strongest prior ensemble. On the much larger English-to-French benchmark, Transformer Big establishes a new single-model state of the art at 41.8 BLEU, outscoring every prior ensemble including ConvS2S Ensemble at 41.29 and GNMT plus RL Ensemble at 41.16.

---

# 11_compute_efficiency_flops

What makes those translation scores truly remarkable is that they did not require brute-force compute. Plotting WMT 2014 English-to-German BLEU against log-base-ten training FLOPs places Transformer Base and Big firmly on the upper-left Pareto frontier: higher quality at orders-of-magnitude lower cost. Transformer Base hits 27.3 BLEU in just 3.3 times ten to the eighteenth FLOPs — roughly fifty-five times fewer FLOPs than GNMT plus RL Ensemble while beating its score by a full BLEU point. On English-to-French, Transformer Big requires 2.3 times ten to the nineteenth FLOPs to reach 41.8 BLEU, about fifty-two times less compute than the 1.2 times ten to the twenty-first FLOPs spent by ConvS2S Ensemble.

---

# 12_training_recipe_noam

Reproducibility was equally clean. Both models trained on a single machine equipped with eight NVIDIA P100 GPUs: Base ran 100,000 steps at 0.4 seconds per step, finishing in about twelve hours, while Big ran 300,000 steps at one second per step in three and a half days. Training used roughly 4.5 million English-to-German pairs with a shared 37,000-token byte-pair vocabulary and 36 million English-to-French sentences with a 32,000 word-piece vocabulary, packed into batches of roughly 25,000 source and 25,000 target tokens. Optimization relied on Adam with beta-one 0.9, beta-two 0.98, and epsilon ten to the minus nine, paired with residual dropout of 0.1 — raised to 0.3 for Big English-to-French — label smoothing of 0.1, and the Noam schedule that warms up linearly for 4,000 steps before decaying inversely with the square root of the step number.

---

# 13_ablations_and_parsing

The paper's ablation studies verify which architectural ingredients matter most. Collapsing multi-head attention down to a single head drops translation quality by 0.9 BLEU relative to the optimal head count, while shrinking key dimension d_k also degrades compatibility scoring. Scaling from Base to Big adds 1.1 BLEU on English-to-German and 3.7 BLEU on English-to-French, residual dropout curbs overfitting, and learned positional embeddings perform nearly identically to sinusoids. To prove the design generalizes beyond translation, the authors evaluated a four-layer Transformer on English constituency parsing on Wall Street Journal Section 23 with minimal task-specific tuning, achieving 91.3 F1 on WSJ data alone and 92.7 F1 in the semi-supervised setting.

---

# 14_architectural_lineage

Few neural architectures have reshaped an entire field as rapidly as the 2017 Transformer. By 2026 the paper surpassed 250,000 citations, placing it among the ten most-cited scientific papers of the twenty-first century. In 2018 its encoder and decoder halves branched into BERT and the GPT series, launching modern language pretraining. By 2021 Vision Transformer extended self-attention to image patches while DALL-E bridged text and image generation. By 2024 diffusion-transformer backbones such as Stable Diffusion 3 and Sora brought the same building block to high-fidelity visual and video synthesis. Remarkably, all eight original Google authors later moved on to lead major AI organizations or found influential startups — extending the reach of a paper whose title playfully echoed the Beatles' All You Need Is Love.

---

# 15_closing_synthesis

To close, three enduring architectural principles explain why Attention Is All You Need remains foundational. First, pure self-attention collapses both sequential operations and maximum token path length to constant order one, turning sequence modeling into massively parallel matrix multiplication. Second, multi-head scaled dot-product attention achieved state-of-the-art WMT 2014 accuracy in three and a half days on eight P100 GPUs at over fifty times fewer FLOPs than prior ensembles. Third, one uniform residual blueprint generalized from machine translation and constituency parsing to power modern language, vision, and video foundation models. Click the golden archive button on the lower right to open the primary paper directly on arXiv at 1706.03762.
