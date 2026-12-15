# Understanding Intensity Saturation in Diffusion Models through Data Covariance

**ICLR 2027, under review.** Changsu Shin, Sungyoon Lee. Department of Artificial Intelligence, Hanyang University.

[Back to portfolio](../README.md) · [Code](https://github.com/SCS-hanyang/intensity-saturation) · [Publications and presentations](../PUBLICATIONS.md)

Presented as an oral at GITW 2026 (Waseda University, Japan) and as a poster at the Korean Artificial Intelligence Association Fall Conference 2026.

### A phenomenon seen across many papers

Diffusion models generate high-quality images, yet they often produce images in which broad regions are excessively bright or dark. This is not specific to one model or one sampling method. It is visible in the example images of many papers, from the original classifier-free guidance paper to recent methods that were designed to suppress guidance artifacts.

![Example images from eight earlier papers, each showing broad regions that are almost black or almost white](../assets/prior_work_examples.png)

*Examples from the figures of earlier papers. Broad near-black or near-white regions appear in all of them. Images are reproduced from the cited papers.*

Despite being so common, the phenomenon had no name and its cause had not been identified.

### Intensity saturation and its cause

We call this phenomenon **intensity saturation**, by analogy with sensor saturation in photography, and explain why it arises.

At moderate to high noise levels, the denoiser of a trained diffusion model behaves almost linearly, so sampling can be followed separately along each eigenvector of the data covariance. We show that along the leading eigenvectors, those with the largest eigenvalues, the coefficient of the final image remains approximately a linear function of its value in the initial noise. These eigenvectors represent broad brightness variations in natural images. An initial noise with a large coefficient along them therefore gives an image with a large coefficient, and a broad region of that image becomes too bright or too dark.

Saturation is thus already decided to a large extent by the initial noise. Saturated regions can even be predicted from the initial noise alone, without running the network.

![Generated samples, linearity against the eigenvalue, predicted saturated regions, and the density of initial coefficients](../assets/fig1_saturation_and_linearity.png)

*(a) Samples with intensity saturation. (b) The larger the eigenvalue, the more linear the relation between initial and final coefficients. (c) Saturated regions predicted from the initial noise, in red. (d) Initial coefficients along the top two eigenvectors and a random direction.*

### How guidance changes it

Guidance is widely used to improve sample quality, and it changes intensity saturation in two ways.

- **Without guidance**, large coefficients arise mainly along the top eigenvector, which represents the overall brightness of the image. Saturation is then mostly one-sided: an image has dark regions or bright regions.
- **With guidance**, coefficients along several leading eigenvectors grow on average. The saturated area increases, and dark and bright regions more often appear in the same image.

Guidance does not increase saturation in every sample, however. A linear analysis of classifier-free guidance shows that, depending on the class and the initial noise, guidance makes the coefficients along the leading eigenvectors larger or smaller. Saturation tends to increase where they grow and to decrease where they shrink. This explains why the same guidance increases saturation in some samples and reduces it in others.

![Saturated area against the initial coefficient for three classes at several guidance weights](../assets/fig6_cfg_initial_coefficients.png)

*Saturated area against the initial coefficient along the top eigenvector for three classes. Image pairs compare no guidance and guidance from the same initial noise.*

### A regulation step based on the analysis

The analysis points to a remedy: reduce the coefficients along the leading eigenvectors. These coefficients also carry the normal brightness structure of every image, so suppressing them altogether would hurt guidance. We therefore propose a regulation step that damps only the large coefficients during sampling and leaves the rest nearly unchanged.

The step needs no retraining, adds no network evaluations, and can be combined with various guidance methods, such as CFG, APG, CFG++ and guidance interval. Under every guidance method we tested, it reduces intensity saturation and improves the quality of saturated images, while largely preserving guidance performance. It also works on Stable Diffusion 3.5, a recent model based on flow matching.

![EDM2-XXL samples with CFG, APG and CFG++, without and with the regulation step](../assets/fig7_regulation_examples.png)

*Top: samples with CFG, APG and CFG++. Bottom: the same guidance methods, initial noise and class labels with the regulation step added.*
