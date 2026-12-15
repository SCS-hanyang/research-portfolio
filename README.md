# Research Portfolio

**Changsu Shin** · M.S. student, Hanyang University

I study how diffusion models generate images, with a focus on the sampling dynamics that decide what a sample looks like. My recent work explains failure cases of these models, such as excessively bright or dark regions and the reproduction of training images, through quantities that can be measured early in sampling, and turns those explanations into methods that need no retraining.

[Publications and presentations](PUBLICATIONS.md) · [Project pages](projects/README.md)

## Projects

### Understanding Intensity Saturation in Diffusion Models through Data Covariance

**ICLR 2027, under review.** First author, with Sungyoon Lee.

Diffusion models often produce images in which broad regions are excessively bright or dark. We call this intensity saturation and trace it to the linear dynamics of sampling. Along the leading eigenvectors of the data covariance, the coefficient of a generated image is approximately a linear function of its value in the initial noise, so saturated regions can be predicted from the initial noise without running the network. On samples with a large saturated area the prediction reaches a precision of **0.80**, against **0.26** for a matched random baseline.

The same analysis explains how classifier-free guidance changes the type and the area of saturation, and leads to a regulation step that damps only large coefficients during sampling. The step adds no network evaluations and works with CFG, APG, CFG++ and guidance interval. On ImageNet 512×512 it lowers the saturation metric ECA@10 from **8.83 to 6.26** on EDM2-S and from **3.01 to 1.47** on EDM2-XXL, with precision, HPSv2.1 and FD-DINOv2 level or better. On Stable Diffusion 3.5 Medium it lowers ECA@10 from **0.96 to 0.51**.

[Project page](projects/intensity-saturation.md) · [Code](https://github.com/SCS-hanyang/Intensity_Saturation)

### Memorization Detection in Diffusion Models via Text Embedding Interpolation

**ICLR 2027, under review.** First author, with Jinseong Park and Sungyoon Lee.

Text-to-image diffusion models sometimes reproduce a training image for certain prompts. A common detection signal is the difference between the conditional and unconditional scores. We write this difference as a line integral along the path from the unconditional embedding to the prompt embedding, and find that for memorized prompts the conditional score rises sharply in a narrow interval near the prompt embedding. The generated image switches to the training image across the same interval.

We measure this rise with the condition Jacobian at the prompt embedding, at the first denoising step. With a single initial noise the detector reaches an AUC of **0.998** and a true positive rate of **0.980** at 1% false positive rate on Stable Diffusion v1.4, against 0.966 and 0.824 for the strongest baseline. It stays accurate at reduced latent resolutions, which lowers detection time on Stable Diffusion v2.0 from **1.346 s to 0.268 s** per prompt.

[Project page](projects/memorization-detection.md) · [Code](https://github.com/SCS-hanyang/Condition_Jacobian_Memorization_Detection)

## Publications

- **ICLR 2027, under review:** Understanding Intensity Saturation in Diffusion Models through Data Covariance. First author.
- **ICLR 2027, under review:** Memorization Detection in Diffusion Models via Text Embedding Interpolation. First author.

## Presentations

- **GITW 2026, oral:** Understanding Intensity Saturation in Diffusion Models through Data Covariance. Waseda University, Japan, December 5, 2026.
- **Korean Artificial Intelligence Association Fall Conference 2026, poster:** Understanding Intensity Saturation in Diffusion Models through Data Covariance.
- **ICML 2026 FoGen Workshop, poster:** Memorization Detection in Diffusion Models via Text Embedding Interpolation.

[Full titles, summaries and links](PUBLICATIONS.md)

The code repositories are private while the papers are under review and will be opened after the decisions.
