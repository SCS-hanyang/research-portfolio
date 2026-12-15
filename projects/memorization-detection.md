# Memorization Detection in Diffusion Models via Text Embedding Interpolation

**ICLR 2027, under review.** Changsu Shin, Jinseong Park, Sungyoon Lee. Hanyang University.

[Back to portfolio](../README.md) · [Code](https://github.com/SCS-hanyang/condition-jacobian-memorization-detection) · [Publications and presentations](../PUBLICATIONS.md)

Presented as a poster at the ICML 2026 FoGen Workshop.

### Problem

Text-to-image diffusion models sometimes reproduce a training image for certain prompts. A widely used detection signal is the difference between the conditional and unconditional scores. Its value varies strongly with the initial noise, so reliable detection usually needs several denoising steps and several noise samples.

### The conditional score rises sharply near the prompt embedding

The score difference is a line integral along the interpolation from the unconditional embedding to the prompt embedding. For memorized prompts the rate of change of the conditional score stays within the non-memorized range over most of the path and rises sharply in a narrow interval near the prompt embedding.

![First-order and normalized second-order variation of the score along the interpolation for memorized and non-memorized prompts](../assets/fig1_score_variation.png)

### The generated image switches to the training image across the same interval

Up to the transition, memorized and non-memorized prompts both give images that follow the prompt. At the transition the rate of change peaks, the perceptual distance between neighbouring images spikes, and the image switches to the memorized training image. The transition sits farther from the prompt embedding for local memorization than for global memorization.

![Rate of change, LPIPS and CLIP score along the interpolation, with generated images at three positions](../assets/fig2_transition.png)

### Detection with the condition Jacobian

The detector uses the Frobenius norm of the condition Jacobian at the prompt embedding and the first denoising step, with an input-noise Jacobian term as a complementary feature. Both are estimated with Hutchinson probes from one shared backward pass.

| Method (one initial noise) | SD v1.4 AUC ↑ | SD v1.4 TPR@1%FPR ↑ | SD v2.0 AUC ↑ | SD v2.0 TPR@1%FPR ↑ |
|---|---|---|---|---|
| Ren et al. (2024) | 0.899 | 0.263 | 0.869 | 0.000 |
| Wen et al. (2024) | 0.947 | 0.746 | 0.941 | 0.576 |
| Hintersdorf et al. (2024) | 0.782 | 0.363 | 0.915 | 0.488 |
| Jeon et al. (2025) | 0.966 | 0.824 | 0.923 | 0.552 |
| Asthana & Belagiannis (2026) | 0.947 | 0.748 | 0.946 | 0.600 |
| Ours (condition Jacobian only) | 0.994 | 0.959 | 0.989 | 0.874 |
| Ours (joint) | **0.998** | **0.980** | **0.997** | **0.971** |

Mean over 100 initial noises. With four noises averaged, the joint detector reaches an AUC of 1.000 and a TPR of 0.995 on both models. On SD v2.0, reducing the latent side from 96 to 16 lowers detection time from 1.346 s to 0.268 s per prompt and peak memory from 3.393 GiB to 1.734 GiB per batch of four, with a TPR of 0.969.
