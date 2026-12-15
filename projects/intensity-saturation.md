# Understanding Intensity Saturation in Diffusion Models through Data Covariance

**ICLR 2027, under review.** Changsu Shin, Sungyoon Lee. Department of Artificial Intelligence, Hanyang University.

[Back to portfolio](../README.md) · [Code](https://github.com/SCS-hanyang/intensity-saturation) · [Publications and presentations](../PUBLICATIONS.md)

Presented as an oral at GITW 2026 (Waseda University, Japan) and as a poster at the Korean Artificial Intelligence Association Fall Conference 2026.

### A phenomenon seen across many papers

Diffusion models generate high-quality images, yet they often produce images in which broad regions are excessively bright or dark. It appears across models and sampling methods. Examples can be found in the figures of many papers, from the original classifier-free guidance paper to recent methods that were designed to suppress guidance artifacts.

![Example images from eight earlier papers, each showing broad regions that are almost black or almost white](../assets/prior_work_examples.png)

*Examples from the figures of earlier papers. Broad near-black or near-white regions appear in all of them.*

Despite being so common, the phenomenon had no name and its cause had not been identified.

### Intensity saturation and its cause

We call this phenomenon **intensity saturation**, by analogy with sensor saturation in photography. We find that it arises when an image has large coefficients along the leading eigenvectors of the data covariance, which are the directions of broad brightness variation in natural images.

### Without guidance, the initial noise makes these coefficients large

At moderate to high noise levels, the denoiser of a trained diffusion model behaves almost linearly. We show that, as a result, the coefficient of the final image along each leading eigenvector remains approximately a linear function of its value in the initial noise. An initial noise that happens to have a large coefficient along these eigenvectors therefore gives an image with a large coefficient, and a broad region of that image becomes too bright or too dark.

Saturated regions can thus be predicted from the initial noise alone, without running the network. Large coefficients arise mainly along the top eigenvector, which represents the overall brightness of the image, so saturation without guidance is mostly one-sided, with either dark regions or bright regions in an image.

![Generated samples, linearity against the eigenvalue, predicted saturated regions, and saturated area against the initial coefficient](../assets/fig1_saturation_and_linearity.png)

*(a) Samples with intensity saturation. (b) The larger the eigenvalue, the more linear the relation between initial and final coefficients. (c) Saturated regions predicted from the initial noise, in red. (d) Mean saturated area (red) against the initial coefficient along the top two eigenvectors and a random direction, with the distribution of the coefficient in gray.*

### With guidance, the coefficients grow or shrink

Guidance is widely used to improve sample quality. When guidance enlarges the coefficients along the leading eigenvectors on average, the saturated area increases, and when it reduces them, the saturated area decreases. Classifier-free guidance usually enlarges them along several leading eigenvectors, so dark and bright regions more often appear in the same image.

Guidance does not increase saturation in every sample, however. A linear analysis of classifier-free guidance shows that, depending on the class and the initial noise, guidance makes the coefficients along the leading eigenvectors larger or smaller. Saturation tends to increase where they grow and to decrease where they shrink. This explains why the same guidance increases saturation in some samples and reduces it in others.

![Saturated area against the initial coefficient for three classes at several guidance weights](../assets/fig6_cfg_initial_coefficients.png)

*Saturated area against the initial coefficient along the top eigenvector for three classes. Image pairs compare no guidance and guidance from the same initial noise.*

### A regulation step based on the analysis

The analysis suggests that intensity saturation can be reduced by reducing the coefficients along the leading eigenvectors. These coefficients also carry the normal brightness structure of every image, so suppressing them altogether would hurt guidance. We therefore propose a regulation step that damps only the large coefficients during sampling and leaves the rest nearly unchanged.

The step needs no retraining, adds no network evaluations, and can be combined with various guidance methods, such as CFG, APG, CFG++ and guidance interval. Under every guidance method we tested, it reduces intensity saturation and improves the quality of saturated images, while largely preserving guidance performance. It also works on Stable Diffusion 3.5, a recent model based on flow matching.

![EDM2-XXL samples with CFG, APG and CFG++, without and with the regulation step](../assets/fig7_regulation_examples.png)

*Top: samples with CFG, APG and CFG++. Bottom: the same guidance methods, initial noise and class labels with the regulation step added.*

### Results

ECA@10 measures intensity saturation as the average image area that is saturated beyond 10% of the image, times 100. HPSv2.1 is a human preference score for image quality. Each pair of columns compares a guidance method without and with the regulation step.

| Model | Metric | CFG | + ours | APG | + ours | CFG++ | + ours | Guidance interval | + ours |
|---|---|---|---|---|---|---|---|---|---|
| EDM2-S | ECA@10 ↓ | 8.83 | **6.26** | 2.24 | **0.84** | 9.66 | **6.82** | 3.56 | **2.10** |
| | Precision ↑ | 0.79 | **0.80** | 0.83 | **0.84** | 0.81 | **0.82** | 0.80 | **0.81** |
| | HPSv2.1 ↑ | 24.74 | **24.94** | 23.85 | **23.95** | 24.50 | **24.76** | 24.60 | **24.68** |
| EDM2-XXL | ECA@10 ↓ | 3.01 | **1.47** | 1.77 | **0.61** | 3.25 | **1.63** | 2.01 | **0.94** |
| | Precision ↑ | 0.85 | **0.87** | 0.78 | **0.79** | 0.87 | **0.88** | 0.80 | **0.81** |
| | HPSv2.1 ↑ | 24.97 | **25.14** | 23.36 | **23.52** | 24.49 | **24.65** | 24.03 | **24.12** |
| DiT-XL/2 | ECA@10 ↓ | 8.00 | **4.89** | 5.73 | **3.17** | 5.01 | **2.97** | 3.64 | **1.15** |
| | Precision ↑ | 0.89 | **0.91** | 0.88 | **0.89** | 0.88 | **0.90** | 0.65 | 0.65 |
| | HPSv2.1 ↑ | 25.62 | **26.05** | 25.03 | **25.38** | 25.72 | **25.98** | 22.47 | **22.58** |

ImageNet 512×512, 50,000 images per setting. Bold marks an improvement over the same guidance method without the regulation step. The paper also reports FD-DINOv2, which improves in some settings and worsens in others, and recall, which decreases slightly.
