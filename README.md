# Research Portfolio

**Changsu Shin** · M.S. student, Hanyang University

I study generative models, with a focus on diffusion models. I am interested in understanding why these models behave as they do, and in using that understanding to make them more reliable. My recent work analyses failure cases such as intensity saturation and the memorization of training data, and develops methods grounded in those analyses.

[Publications and presentations](PUBLICATIONS.md) · [Project pages](projects/README.md)

## Research

### Understanding Intensity Saturation in Diffusion Models through Data Covariance

**Changsu Shin**, Sungyoon Lee. *International Conference on Learning Representations (ICLR)*, 2027.

Diffusion models often produce images in which broad regions are excessively bright or dark. We call this intensity saturation and show that it arises when an image has large coefficients along the leading eigenvectors of the data covariance. Through linear analysis, we explain why these coefficients become large under the sampling dynamics, and when and how guidance makes them larger.

Based on this analysis, we propose a regulation step that needs no retraining and can be combined with various guidance methods, such as CFG, APG, CFG++ and guidance interval. Under every guidance method we tested, it reduces intensity saturation and improves the quality of saturated images, while largely preserving guidance performance. It also works on Stable Diffusion 3.5, a recent model based on flow matching.

[Project page](projects/intensity-saturation.md) · [Paper](https://openreview.net/forum?id=IulkmLt3Qk) · [Code](https://github.com/SCS-hanyang/intensity-saturation)

### Memorization Detection in Diffusion Models via Text Embedding Interpolation

**Changsu Shin**, Jinseong Park, Sungyoon Lee. *International Conference on Learning Representations (ICLR)*, 2027.

Text-to-image diffusion models sometimes reproduce a training image for certain prompts. We study how the conditional score changes along the interpolation from the unconditional embedding to the prompt embedding, and show that for memorized prompts it rises sharply in a narrow interval near the prompt embedding. Across the same interval, the generated image switches to the training image.

Based on this analysis, we propose a detector that measures the condition Jacobian at the prompt embedding and needs only the first denoising step. With a single initial noise, it raises the true positive rate at 1% false positive rate over the strongest baseline from **0.824 to 0.980** on Stable Diffusion v1.4 and from **0.600 to 0.971** on Stable Diffusion v2.0. Its accuracy also varies far less across initial noises than that of the baselines. It stays accurate at reduced latent resolutions, which lowers detection time and memory.

[Project page](projects/memorization-detection.md) · [Paper](https://openreview.net/forum?id=kz4LsXfdX1) · [Code](https://github.com/SCS-hanyang/condition-jacobian-memorization-detection)

## Publications

- **Changsu Shin**, Sungyoon Lee. "Understanding Intensity Saturation in Diffusion Models through Data Covariance." *International Conference on Learning Representations (ICLR)*, 2027.
- **Changsu Shin**, Jinseong Park, Sungyoon Lee. "Memorization Detection in Diffusion Models via Text Embedding Interpolation." *International Conference on Learning Representations (ICLR)*, 2027.

## Talks and Presentations

- **GITW 2026:** Understanding Intensity Saturation in Diffusion Models through Data Covariance. Waseda University, Japan, December 5, 2026.
- **Korean Artificial Intelligence Association Fall Conference 2026, poster:** Understanding Intensity Saturation in Diffusion Models through Data Covariance.
- **ICML 2026 FoGen Workshop, poster:** Memorization Detection in Diffusion Models via Text Embedding Interpolation.

[Full titles, summaries and links](PUBLICATIONS.md)
