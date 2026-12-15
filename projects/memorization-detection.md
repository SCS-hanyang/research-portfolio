# Memorization Detection in Diffusion Models via Text Embedding Interpolation

**ICLR 2027, under review.** Changsu Shin, Jinseong Park, Sungyoon Lee. Hanyang University.

[Back to portfolio](../README.md) · [Code](https://github.com/SCS-hanyang/condition-jacobian-memorization-detection) · [Publications and presentations](../PUBLICATIONS.md)

Presented as a poster at the ICML 2026 FoGen Workshop.

### Problem

Text-to-image diffusion models sometimes reproduce a training image for certain prompts, which raises privacy and copyright concerns. A widely used detection signal is the difference between the conditional and unconditional scores. Its value varies strongly with the initial noise, so reliable detection usually needs several denoising steps and several noise samples.

### The conditional score rises sharply near the prompt embedding

We write the score difference as a line integral over text embedding space. Along the interpolation `c_λ = (1 − λ) c_∅ + λ c` from the unconditional embedding to the prompt embedding,

```
s(x_t, t, c) − s(x_t, t, c_∅)  =  ∫ ∂_λ s(x_t, t, c_λ) dλ      (λ from 0 to 1)
```

so a large score difference requires the rate of change `r_λ = ‖∂_λ s‖` to be large along at least part of the path. For non-memorized prompts `r_λ` stays roughly level over the whole path. For memorized prompts it stays within the non-memorized range over most of the path and rises sharply only in a narrow interval near the prompt embedding, typically around λ ≈ 0.7. The large score difference of memorized prompts therefore comes from a localized increase, not from a rate that is high everywhere.

![First-order and normalized second-order variation of the score along the interpolation for memorized and non-memorized prompts](../assets/fig1_score_variation.png)

*Score variation along the interpolation at the first denoising step, over 100 memorized and 100 non-memorized prompts. Left: first-order variation on a log scale. Right: normalized second-order variation.*

### The generated image switches to the training image across the same interval

We generate an image at each point of the path and follow the rate of change `r_λ`, the perceptual distance (LPIPS) between neighbouring images, and the CLIP score between image and prompt. Up to the transition, memorized and non-memorized prompts both give images that follow the prompt. At the transition `r_λ` peaks, LPIPS spikes, and the image switches to the memorized training image.

The position of the transition depends on the type of memorization. Under global memorization, where the whole image is reproduced, it sits near λ = 1. Under local memorization, where only a region is reproduced, it peaks near λ = 0.8, so a wider part of the path reproduces the training image. This gives an embedding-space view of why local memorization is reported to be harder to mitigate.

![Rate of change, LPIPS and CLIP score along the interpolation, with generated images at three positions](../assets/fig2_transition.png)

*Left: `r_λ`, LPIPS and CLIP score along λ for a non-memorized, a globally memorized and a locally memorized prompt. Right: images generated at λ = 0.6, 0.8 and 1.0 for the same prompts.*

### Detection with the condition Jacobian

By the chain rule, `∂_λ s = J_c (c − c_∅)`, where `J_c = ∂s / ∂c` is the condition Jacobian. The detector uses its Frobenius norm at the prompt embedding and the first denoising step. A second feature from the input-noise Jacobian `J_x` complements it.

```
n_c = || J_c(x_T, T, c) ||_F          n_x = || J_x(x_T, T, c) + I ||_F
```

- Memorized prompts show elevated sensitivity across a broad range of embedding directions, which supports summarizing `J_c` by its Frobenius norm.
- The distance `‖c − c_∅‖` is left out of the feature, so the feature cannot be inflated by extrapolating the embedding.
- Both squared norms are estimated with Hutchinson probes from one shared backward pass, so the full Jacobians are never formed.
- The joint detector classifies the pair `(n_x, n_c)` with a linear rule.

### Results

Detection on Stable Diffusion v1.4 and v2.0 with a single initial noise (mean over 100 noises). TPR is the true positive rate at 1% false positive rate.

| Method | SD v1.4 AUC ↑ | SD v1.4 TPR ↑ | SD v2.0 AUC ↑ | SD v2.0 TPR ↑ |
|---|---|---|---|---|
| Ren et al. (2024) | 0.899 | 0.263 | 0.869 | 0.000 |
| Wen et al. (2024) | 0.947 | 0.746 | 0.941 | 0.576 |
| Hintersdorf et al. (2024) | 0.782 | 0.363 | 0.915 | 0.488 |
| Jeon et al. (2025) | 0.966 | 0.824 | 0.923 | 0.552 |
| Asthana & Belagiannis (2026) | 0.947 | 0.748 | 0.946 | 0.600 |
| Ours (condition Jacobian only) | 0.994 | 0.959 | 0.989 | 0.874 |
| Ours (joint) | **0.998** | **0.980** | **0.997** | **0.971** |

- **Averaging four noises.** The joint detector reaches an AUC of 1.000 and a TPR of 0.995 on both models.
- **Robustness to the initial noise.** The standard deviation of the TPR across noises is 0.012 on SD v1.4 and 0.028 on SD v2.0, against 0.111 and 0.271 for the strongest baseline on each model.
- **Reduced latent resolution.** On SD v2.0, reducing the latent side from 96 to 16 lowers detection time from 1.346 s to 0.268 s per prompt and peak memory from 3.393 GiB to 1.734 GiB per batch of four, with a TPR of 0.969.
- **Matched negatives.** When each memorized prompt is paired with non-memorized prompts from the same corpus that are close in meaning or in text embedding, the AUC stays at 0.995 or above.
- **Calibration without memorized examples.** With a threshold set on 500 non-memorized prompts only, the detector finds 99.4% of memorized prompts on SD v1.4 and 97.7% on SD v2.0 when four noises are averaged.
- **End-to-end mitigation.** Paired with an existing mitigation method on 1,735 MemBench prompts, the detector misses 13 of 7,483 memorized outputs, against 173 for the baseline with the highest recall.
