# 01_cover

Welcome to this architectural walkthrough of Attention Is All You Need, the landmark paper first submitted to arXiv in June 2017 and published at the 31st NeurIPS conference in December 2017 by eight researchers at Google: Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, and Illia Polosukhin. Its title playfully echoes the Beatles song All You Need Is Love, and its engineering thesis is just as bold: you can build a state-of-the-art sequence transduction architecture based solely on attention mechanisms, dispensing with recurrence and convolutions entirely. By doing so, the authors reached 28.4 BLEU on WMT 2014 English-to-German and 41.8 BLEU on English-to-French in just three and a half days on eight NVIDIA P100 GPUs.

---

# 02_agenda

Before diving into equations, let us orient ourselves with a four-part roadmap of this blueprint. In Part One, we examine the sequential bottleneck of recurrent neural networks and unpack the complete six-layer Encoder-Decoder architecture. Part Two zooms directly into the mathematics: scaled dot-product attention with its one-over-square-root-of-d-k stabilizer, parallel multi-head projections, the three ways attention wires the model together, position-wise feed-forward networks, and sinusoidal positional encoding. Part Three turns from design to proof, walking through Paper Table 1 complexity bounds, the WMT 2014 translation benchmarks, compute efficiency in FLOPs, and the exact eight-GPU training recipe. Finally, Part Four reviews the paper's ablations, generalization to English constituency parsing, and the architectural legacy spanning more than 250,000 citations.

---

# 03_problem_bottleneck

To understand why the Transformer mattered so much in 2017, start with the bottleneck it removed. Classic recurrent models such as RNNs and LSTMs compute each hidden state h sub t as a function of the previous state h sub t minus 1. That inherent sequential dependency requires O of n sequential operations along a sentence of length n, which prevents parallelization within a single training example and forces long-range signals to travel across O of n steps. The Transformer dispenses with recurrence and convolutions entirely, letting every token attend directly to every other token in a single parallel pass: O of 1 sequential operations and O of 1 maximum path length. Even better for machine translation, self-attention layers are faster per layer than recurrent layers whenever sentence length n is smaller than representation dimensionality d, which is the everyday case for word-piece and byte-pair-encoded sentences at d equal to 512.

---

# 04_architecture

Here is the complete Transformer blueprint. On the left, the Encoder stacks six identical layers, each containing two sub-layers: Multi-Head Self-Attention and a Position-wise Feed-Forward Network. On the right, the Decoder also stacks six identical layers, inserting a third Encoder-Decoder cross-attention sub-layer that takes queries from the decoder and keys and values from the final encoder output, while masking its own self-attention to preserve auto-regressive generation. Every sub-layer across both stacks produces vectors of the same width d model and is wrapped by a residual connection followed by layer normalization, written LayerNorm of x plus Sublayer of x. The paper evaluates two scales: the Base model at about 65 million parameters with d model 512, 8 heads, key and value dimension 64, and feed-forward width 2,048, and the Big model at roughly 213 million parameters with d model 1,024, 16 heads, and feed-forward width 4,096. Next, let us zoom inside that highlighted attention sub-layer.

---

# 05_scaled_attention

At the heart of the Transformer sits Scaled Dot-Product Attention. Queries Q, Keys K of dimension d sub k, and Values V of dimension d sub v are packed into matrices so the entire attention operation executes via highly optimized matrix multiplication. First we multiply Q by K transpose to score every query against every key, then divide by the square root of d sub k, optionally apply a minus-infinity mask in the decoder, normalize rows with softmax, and finally multiply by V to compute the weighted output. Why is that scaling factor of one over the square root of d sub k essential? When d sub k is large, raw dot products grow large in magnitude and push the softmax function into flat regions with extremely small gradients. For d sub k equal to 64, dividing by 8 counteracts that variance growth and keeps gradients healthy throughout training.

---

# 06_multi_head

Rather than running a single attention pass across all 512 dimensions, the Transformer splits representation space into multiple parallel heads. Queries, Keys, and Values are linearly projected h times using learned parameter matrices into reduced dimensions d sub k equal to d sub v equal to d model divided by h, which is 64 in the Base model. All eight scaled dot-product heads execute simultaneously, allowing the network to attend jointly to distinct representation subspaces at different positions—syntax in one subspace, coreference in another. Their outputs are concatenated back to 512 dimensions and projected once more through W superscript O. Because each head operates in one-eighth the dimensionality, the total computational cost stays comparable to full-dimensional single-head attention.

---

# 07_three_attention_uses

One of the cleanest engineering insights in the paper is that the exact same Multi-Head Attention engine serves three distinct architectural roles simply by changing where Q, K, and V originate. In Encoder Self-Attention, Q, K, and V all come from the previous encoder layer, so every position attends bidirectionally across the entire source input. In Masked Decoder Self-Attention, Q, K, and V come from the previous decoder layer, and an upper-triangular causal mask sets illegal rightward logits to minus infinity before softmax so future tokens receive zero weight, blocking leftward information flow and preserving auto-regression. Finally, in Encoder-Decoder Cross-Attention, queries come from the previous decoder layer while keys and values arrive from the final encoder output, letting every target position attend across the complete encoded source sentence.

---

# 08_ffn_positional_encoding

Two additional mechanisms complete each recurrence-free Transformer layer. First, after attention mixes information across positions, a Position-wise Feed-Forward Network applies two linear transformations with a ReLU activation identically and independently to each token, expanding width fourfold from 512 to 2,048 and back to 512, using separate weights from layer to layer. Second, because pure attention has no built-in notion of token order, the authors add fixed sinusoidal positional encodings to the input and output embeddings. Using sine for even dimensions and cosine for odd dimensions, the wavelengths form a geometric progression from 2 pi to 10,000 times 2 pi. Learned positional embeddings yielded nearly identical translation accuracy, yet the authors favored sinusoids because for any fixed offset k, the encoding at position plus k is a linear function of the encoding at position, aiding relative-position learning and potential extrapolation to longer sequences.

---

# 09_complexity_table

Paper Table 1 summarizes why pure self-attention beats recurrent and convolutional alternatives on theoretical grounds. Comparing four layer types across three criteria, Self-Attention incurs O of n squared times d compute per layer while achieving O of 1 sequential operations and O of 1 maximum path length between any pair of positions. Recurrent layers require O of n times d squared compute, but pay O of n sequential operations and O of n maximum path length. Convolutional layers with kernel width k parallelize in O of 1 steps yet still need O of log base k of n path length to connect distant tokens, while window-restricted self-attention trades O of 1 path length for O of n over r. Because sentence length n is typically smaller than d in machine translation using BPE or word-piece vocabularies, unrestricted self-attention wins on both per-layer speed and constant long-range gradient paths.

---

# 10_wmt_benchmarks

Turning from complexity theory to empirical proof, Paper Table 2 evaluates WMT 2014 machine translation on newstest2014. On English-to-German, even the 65-million-parameter Transformer Base reaches 27.3 BLEU—already outperforming every previous single model and ensemble, including ConvS2S Ensemble at 26.36 and GNMT plus RL Ensemble at 26.30. Scaling up to Transformer Big pushes English-to-German to 28.4 BLEU, more than two full BLEU points ahead of the best prior results including ensembles. On the much larger English-to-French benchmark, Transformer Big establishes a new single-model state of the art of 41.8 BLEU after just three and a half days of training on eight GPUs, surpassing both single baselines and massive ensembles such as ConvS2S Ensemble at 41.29.

---

# 11_compute_efficiency

The BLEU gains become even more striking when plotted against training compute on a logarithmic FLOPs scale. On WMT 2014 English-to-German, Transformer Base and Transformer Big sit cleanly on the upper-left Pareto frontier—higher accuracy for dramatically less compute. Transformer Base achieves 27.3 BLEU using only 3.3 times 10 to the 18th FLOPs, which is more than 23 times less compute than ConvS2S Ensemble at 7.7 times 10 to the 19th FLOPs and over 54 times less compute than GNMT plus RL Ensemble at 1.8 times 10 to the 20th FLOPs. Meanwhile, Transformer Big matches the exact FLOPs budget of a single GNMT plus RL model at 2.3 times 10 to the 19th FLOPs while scoring 3.8 BLEU higher. On English-to-French, prior ensembles consumed over 10 to the 21st FLOPs, whereas Transformer Big achieved 41.8 BLEU in three and a half days on eight P100 GPUs.

---

# 12_training_recipe

How did the authors achieve those results so quickly? Every run trained on a single machine equipped with eight NVIDIA P100 GPUs. The Base model ran at 0.4 seconds per step for 100,000 steps—about 12 hours—while the Big model ran at 1.0 second per step for 300,000 steps, or roughly 3.5 days. Training used 4.5 million English-to-German sentence pairs with a shared 37,000-token BPE vocabulary and 36 million English-to-French sentences with a 32,000 word-piece vocabulary, packed into batches of roughly 25,000 source and 25,000 target tokens. Optimization used Adam with beta 1 equal to 0.9, beta 2 equal to 0.98, and epsilon equal to 10 to the minus 9, guided by a custom learning-rate schedule that ramps linearly for the first 4,000 warmup steps to a peak near 6.99 times 10 to the minus 4 for d model 512 before decaying proportionally to the inverse square root of step number. Residual dropout of 0.1—raised to 0.3 on Big English-to-French—and label smoothing of 0.1 regularized training.

---

# 13_ablations_parsing

To verify which architectural ingredients truly mattered, the authors ran systematic ablations on WMT 2014 English-to-German and tested generalization beyond translation. Five takeaways stand out: collapsing multi-head attention down to a single head loses 0.9 BLEU relative to the best setting; reducing key dimension d sub k degrades translation quality; bigger models consistently perform better; residual dropout is very helpful for preventing overfitting; and learned positional embeddings perform nearly identically to fixed sinusoids. Beyond machine translation, the paper tested a four-layer Transformer on Wall Street Journal Section 23 English constituency parsing with minimal task-specific tuning, achieving 91.3 F1 trained solely on WSJ and 92.7 F1 in the semi-supervised regime—demonstrating that pure self-attention generalizes naturally to hierarchical syntactic structure.

---

# 14_legacy_timeline

Nine years after its 2017 debut, Attention Is All You Need has accumulated more than 250,000 citations as of 2026, placing it among the top ten most-cited scientific papers of the 21st century. What began as an encoder-decoder translation model rapidly branched into the universal backbone of modern AI. In 2018, BERT scaled the encoder stack for bidirectional language understanding while the GPT series scaled the causal decoder stack for generative pre-training. By 2021, Vision Transformer brought self-attention directly to image patches and DALL-E extended autoregressive generation to images. In 2024, Stable Diffusion 3 and Sora adopted Transformer backbones for high-fidelity image and video synthesis. Fittingly, all eight original Google co-authors went on to leave Google to join major AI organizations or found startups across the ecosystem they helped launch.

---

# 15_closing

To close this blueprint, three enduring engineering principles summarize why Attention Is All You Need reshaped modern computing. First, constant-path parallelism: replacing O of n sequential recurrence with O of 1 self-attention aligned sequence modeling directly with parallel GPU hardware and short long-range gradient paths. Second, multi-subspace geometry: stabilizing dot products with one over the square root of d sub k and splitting width across h parallel heads captured richer relationships at single-head compute cost. Third, compute-efficient scaling: outperforming massive ensembles with twenty to fifty-four times fewer FLOPs in three and a half days on eight P100 GPUs established the scaling recipe behind today's foundation models. The complete paper, including its latest revision, remains archived at arXiv 1706.03762.
