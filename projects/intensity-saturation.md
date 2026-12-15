# Understanding Intensity Saturation in Diffusion Models through Data Covariance

**ICLR 2027, under review.** Changsu Shin, Sungyoon Lee. Hanyang University.

[Back to portfolio](../README.md) · [Code](https://github.com/SCS-hanyang/Intensity_Saturation) · [Publications and presentations](../PUBLICATIONS.md)

Presented as an oral at GITW 2026 (Waseda University, Japan) and as a poster at the Korean Artificial Intelligence Association Fall Conference 2026.

### Problem

Diffusion models often produce images in which broad regions are excessively bright or dark. This is visible in the examples of many papers, but its cause had not been identified.

### Saturation is partly decided by the initial noise

Along the leading eigenvectors of the data covariance, the coefficient of a generated image is approximately a linear function of its value in the initial noise. These eigenvectors represent broad brightness variations, so a large initial coefficient stays large in the final image. Saturated regions can therefore be predicted from the initial noise without running the network.

![Generated samples, linearity against the eigenvalue, predicted saturated regions, and saturated area against the initial coefficient](../assets/fig1_saturation_and_linearity.png)

### Guidance changes the type and the area of saturation

Under classifier-free guidance the saturated area grows on average, and dark and bright regions more often appear together. For a single sample guidance can also reduce saturation. A linear analysis of CFG, as a mean shift and a variance scaling along the top eigenvector, predicts the direction of the change from the class and the initial coefficient.

![Saturated area against the initial coefficient for three classes at several guidance weights](../assets/fig6_cfg_initial_coefficients.png)

### A regulation step that damps only large coefficients

At each sampling step the method shrinks the coefficients along the five leading eigenvectors of the unconditional covariance according to how large they are relative to their reference scale. Small coefficients are almost unchanged. The step adds no network evaluations.

![EDM2-XXL samples with CFG, APG and CFG++, without and with the regulation step](../assets/fig7_regulation_examples.png)

| Model | Guidance | ECA@10 ↓ | Precision ↑ | HPSv2.1 ↑ | FD-DINOv2 ↓ | Recall ↑ |
|---|---|---|---|---|---|---|
| EDM2-S | CFG | 8.83 | 0.79 | 24.74 | 94.5 | 0.37 |
| | CFG + ours | **6.26** | **0.80** | **24.94** | **92.3** | 0.36 |
| EDM2-XXL | CFG | 3.01 | 0.85 | 24.97 | 32.6 | 0.49 |
| | CFG + ours | **1.47** | **0.87** | **25.14** | 32.8 | 0.47 |
| DiT-XL/2 | CFG | 8.00 | 0.89 | 25.62 | 96.4 | 0.20 |
| | CFG + ours | **4.89** | **0.91** | **26.05** | **93.8** | 0.19 |

ImageNet 512×512, 50,000 images per setting. ECA@10 is the average image area saturated beyond 10% of the image, times 100. On Stable Diffusion 3.5 Medium with 30,000 MS-COCO captions the step lowers ECA@10 from 0.96 to 0.51.
