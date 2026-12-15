# Research Portfolio

**Changsu Shin** · M.S. student, Hanyang University

I study how diffusion models generate images, with a focus on the sampling dynamics that decide what a sample looks like. My recent work explains failure cases of these models, such as excessively bright or dark regions and the reproduction of training images, through quantities that can be measured early in sampling, and turns those explanations into methods that need no retraining.

[Publications and presentations](PUBLICATIONS.md) · [Project pages](projects/README.md)

## Projects

### Understanding Intensity Saturation in Diffusion Models through Data Covariance

**ICLR 2027, under review.** First author, with Sungyoon Lee.

Diffusion models often produce images in which broad regions are excessively bright or dark. We call this intensity saturation and explain it through a linear analysis of the sampling dynamics and a linear analysis of guidance. Saturation arises when the coefficients of an image along the leading eigenvectors of the data covariance are large, because these eigenvectors represent broad brightness variations. Without guidance, the linear analysis of the dynamics shows that these coefficients stay approximately linear in their initial values up to the final image, so initial noise with a large coefficient leads to saturation. With guidance, the linear analysis of guidance shows that saturation tends to increase when guidance enlarges these coefficients and to decrease when guidance shrinks them.

Based on this analysis, we propose a regulation step that damps large coefficients along the leading eigenvectors at each sampling step and leaves small ones nearly unchanged. It needs no retraining and no extra network evaluations, and it can be combined with CFG, APG, CFG++ and guidance interval. We measure intensity saturation with **ECA@10**, the average image area that is saturated beyond 10% of the image. On ImageNet 512×512 the step lowers ECA@10 from **8.83 to 6.26** on EDM2-S and from **3.01 to 1.47** on EDM2-XXL, while precision and HPSv2.1 improve slightly. On Stable Diffusion 3.5 Medium it lowers ECA@10 from **0.96 to 0.51**.

[Project page](projects/intensity-saturation.md) · [Code](https://github.com/SCS-hanyang/intensity-saturation)

### Memorization Detection in Diffusion Models via Text Embedding Interpolation

**ICLR 2027, under review.** First author, with Jinseong Park and Sungyoon Lee.

Text-to-image diffusion models sometimes reproduce a training image for certain prompts. A common detection signal is the difference between the conditional and unconditional scores. We write this difference as a line integral along the path from the unconditional embedding to the prompt embedding, and find that for memorized prompts the conditional score rises sharply in a narrow interval near the prompt embedding. The generated image switches to the training image across the same interval.

We measure this rise with the condition Jacobian at the prompt embedding, at the first denoising step. With a single initial noise the detector reaches an AUC of **0.998** and a true positive rate of **0.980** at 1% false positive rate on Stable Diffusion v1.4, against 0.966 and 0.824 for the strongest baseline. It stays accurate at reduced latent resolutions, which lowers detection time on Stable Diffusion v2.0 from **1.346 s to 0.268 s** per prompt.

[Project page](projects/memorization-detection.md) · [Code](https://github.com/SCS-hanyang/condition-jacobian-memorization-detection)

## Publications

- **ICLR 2027, under review:** Understanding Intensity Saturation in Diffusion Models through Data Covariance. First author.
- **ICLR 2027, under review:** Memorization Detection in Diffusion Models via Text Embedding Interpolation. First author.

## Presentations

- **GITW 2026, oral:** Understanding Intensity Saturation in Diffusion Models through Data Covariance. Waseda University, Japan, December 5, 2026.
- **Korean Artificial Intelligence Association Fall Conference 2026, poster:** Understanding Intensity Saturation in Diffusion Models through Data Covariance.
- **ICML 2026 FoGen Workshop, poster:** Memorization Detection in Diffusion Models via Text Embedding Interpolation.

[Full titles, summaries and links](PUBLICATIONS.md)

The code repositories are private while the papers are under review and will be opened after the decisions.
