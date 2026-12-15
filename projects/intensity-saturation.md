# Understanding Intensity Saturation in Diffusion Models through Data Covariance

**ICLR 2027, under review.** Changsu Shin, Sungyoon Lee. Hanyang University.

[Back to portfolio](../README.md) · [Code](https://github.com/SCS-hanyang/intensity-saturation) · [Publications and presentations](../PUBLICATIONS.md)

Presented as an oral at GITW 2026 (Waseda University, Japan) and as a poster at the Korean Artificial Intelligence Association Fall Conference 2026.

### Problem

Diffusion models often produce images in which broad regions are excessively bright or dark. Such images appear among the examples of many earlier papers, but the cause had not been identified. We call the phenomenon intensity saturation, by analogy with sensor saturation in photography.

We count a pixel as saturated when all three RGB values are above 0.95 or all three are below −0.95 on the range [−1, 1]. The saturated area of an image is the fraction of its pixels that are saturated.

### Saturation comes from large coefficients along the leading eigenvectors

At moderate to high noise levels, the denoiser of a trained diffusion model is close to the optimal linear denoiser of a Gaussian fitted to the data. Under this linear model, sampling decomposes along the eigenvectors of the data covariance, and the coefficient of the sample along each eigenvector is a linear function of its value in the initial noise.

We show that this linearity survives to the final image along the leading eigenvectors, those with the largest eigenvalues, and weakens as the eigenvalue decreases. The leading eigenvectors represent broad brightness variations. A large initial coefficient along them therefore stays large in the final image and makes a broad region too bright or too dark.

Two consequences follow.

- Saturated regions can be predicted from the initial noise alone, without running the network. On samples whose saturated area is at least 10% of the image, the prediction reaches a precision of 0.80, against 0.26 for a matched random baseline.
- Without guidance, coefficients large enough to cause saturation arise mainly along the top eigenvector, which represents overall brightness. Saturation is then mostly one-sided, either dark or bright.

![Generated samples, linearity against the eigenvalue, predicted saturated regions, and the density of initial coefficients](../assets/fig1_saturation_and_linearity.png)

*(a) Samples generated without guidance. (b) Linearity between initial and final coefficients, and the error of the linear prediction, against the eigenvalue. (c) Saturated regions predicted from the initial noise. (d) Density of initial coefficients along the top two eigenvectors and a random direction.*

### Guidance changes the type and the area of saturation

Under classifier-free guidance, coefficient magnitudes along the leading eigenvectors increase on average. The eigenvectors after the first represent brightness contrasts between image regions, so the saturated area grows and dark and bright regions more often appear together.

The increase does not hold for every sample. A linear analysis of CFG splits its effect on a coefficient into a mean shift, which is the same for all initial noise of a class, and a variance scaling, which grows with the initial coefficient. Depending on the class and the initial coefficient, the two add up or cancel, so guidance makes the final coefficient larger or smaller. Saturation tends to increase where the coefficient magnitude increases and to decrease where it decreases. This explains why the same guidance increases saturation in some samples and reduces it in others.

![Saturated area against the initial coefficient for three classes at several guidance weights](../assets/fig6_cfg_initial_coefficients.png)

*Saturated area against the initial coefficient along the top eigenvector for three classes. Image pairs compare no guidance and CFG from the same initial noise.*

### A regulation step that damps only large coefficients

The analysis suggests reducing the coefficients along the leading eigenvectors. These coefficients also carry the normal brightness structure of every image, so removing them altogether would hurt guidance. The regulation step instead shrinks a coefficient according to how large it is relative to its reference scale, at every sampling step:

```
a_k  <-  a_k / sqrt(1 + w_k(sigma) * z_k^2 / z_max^2),      z_k = a_k / sqrt(lambda_k + sigma^2)
```

Here `a_k` is the coefficient of the current state along the k-th leading eigenvector of the unconditional covariance, `lambda_k` is its eigenvalue, and `w_k(sigma)` distributes the correction across noise levels. Small coefficients are almost unchanged. The step uses five eigenvectors, needs no retraining, and adds no network evaluations.

![EDM2-XXL samples with CFG, APG and CFG++, without and with the regulation step](../assets/fig7_regulation_examples.png)

*Top: EDM2-XXL samples with CFG, APG and CFG++. Bottom: the same guidance methods, initial noise and class labels with the regulation step added.*

### Results

We measure intensity saturation with ECA@10, the average image area that is saturated beyond 10% of the image, times 100.

| Model | Guidance | ECA@10 ↓ | Precision ↑ | HPSv2.1 ↑ | FD-DINOv2 ↓ | Recall ↑ |
|---|---|---|---|---|---|---|
| EDM2-S | CFG | 8.83 | 0.79 | 24.74 | 94.5 | 0.37 |
| | CFG + ours | **6.26** | **0.80** | **24.94** | **92.3** | 0.36 |
| EDM2-XXL | CFG | 3.01 | 0.85 | 24.97 | 32.6 | 0.49 |
| | CFG + ours | **1.47** | **0.87** | **25.14** | 32.8 | 0.47 |
| DiT-XL/2 | CFG | 8.00 | 0.89 | 25.62 | 96.4 | 0.20 |
| | CFG + ours | **4.89** | **0.91** | **26.05** | **93.8** | 0.19 |

ImageNet 512×512, 50,000 images per setting. The step also reduces saturation with APG, CFG++ and guidance interval. Recall decreases slightly, a trade-off the paper examines.

The same step applies to Stable Diffusion 3.5 Medium, a text-to-image model based on flow matching. On 30,000 MS-COCO captions it lowers ECA@10 from 0.96 to 0.51.
