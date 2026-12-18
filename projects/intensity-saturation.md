# Understanding Intensity Saturation in Diffusion Models through Data Covariance

**Changsu Shin**, Sungyoon Lee. *International Conference on Learning Representations (ICLR)*, 2027.<br>
Department of Artificial Intelligence, Hanyang University

[Back to portfolio](../README.md) · [Paper](https://openreview.net/forum?id=IulkmLt3Qk) · [Code](https://github.com/SCS-hanyang/intensity-saturation) · [Publications and presentations](../PUBLICATIONS.md)

Presented at GITW 2026 (Waseda University, Japan) and as a poster at the Korean Artificial Intelligence Association Fall Conference 2026.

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

![Samples from EDM2-XXL with CFG, APG and CFG++ and from Stable Diffusion 3.5 with CFG, without and with the regulation step](../assets/regulation_examples.png)

*Top: samples from EDM2-XXL with CFG, APG and CFG++, and from Stable Diffusion 3.5 with CFG. Bottom: the same guidance methods, initial noise, and class labels or prompts with the regulation step added.*

### Results

ECA@10 measures intensity saturation as how large the saturated area is. HPSv2.1 is a human preference score for image quality, and FD-DINOv2 is the distance between the generated and real image distributions. Each pair of columns compares a guidance method without and with the regulation step.

<table>
  <thead>
    <tr><th rowspan="2">Model</th><th rowspan="2" align="left">Metric</th><th colspan="2">CFG</th><th colspan="2">APG</th><th colspan="2">CFG++</th><th colspan="2">Guidance&nbsp;interval</th></tr>
    <tr><th>Base</th><th>+&nbsp;ours</th><th>Base</th><th>+&nbsp;ours</th><th>Base</th><th>+&nbsp;ours</th><th>Base</th><th>+&nbsp;ours</th></tr>
  </thead>
  <tbody>
    <tr><td rowspan="4" align="center"><b>EDM2-S</b></td><td>ECA@10&nbsp;↓</td><td align="center">8.83</td><td align="center"><b>6.26</b></td><td align="center">2.24</td><td align="center"><b>0.84</b></td><td align="center">9.66</td><td align="center"><b>6.82</b></td><td align="center">3.56</td><td align="center"><b>2.10</b></td></tr>
    <tr><td>Precision&nbsp;↑</td><td align="center">0.79</td><td align="center"><b>0.80</b></td><td align="center">0.83</td><td align="center"><b>0.84</b></td><td align="center">0.81</td><td align="center"><b>0.82</b></td><td align="center">0.80</td><td align="center"><b>0.81</b></td></tr>
    <tr><td>HPSv2.1&nbsp;↑</td><td align="center">24.74</td><td align="center"><b>24.94</b></td><td align="center">23.85</td><td align="center"><b>23.95</b></td><td align="center">24.50</td><td align="center"><b>24.76</b></td><td align="center">24.60</td><td align="center"><b>24.68</b></td></tr>
    <tr><td>FD-DINOv2&nbsp;↓</td><td align="center">94.5</td><td align="center"><b>92.3</b></td><td align="center">66.3</td><td align="center">68.5</td><td align="center">108.0</td><td align="center"><b>102.9</b></td><td align="center">55.4</td><td align="center">55.7</td></tr>
    <tr><td rowspan="4" align="center"><b>EDM2-XXL</b></td><td>ECA@10&nbsp;↓</td><td align="center">3.01</td><td align="center"><b>1.47</b></td><td align="center">1.77</td><td align="center"><b>0.61</b></td><td align="center">3.25</td><td align="center"><b>1.63</b></td><td align="center">2.01</td><td align="center"><b>0.94</b></td></tr>
    <tr><td>Precision&nbsp;↑</td><td align="center">0.85</td><td align="center"><b>0.87</b></td><td align="center">0.78</td><td align="center"><b>0.79</b></td><td align="center">0.87</td><td align="center"><b>0.88</b></td><td align="center">0.80</td><td align="center"><b>0.81</b></td></tr>
    <tr><td>HPSv2.1&nbsp;↑</td><td align="center">24.97</td><td align="center"><b>25.14</b></td><td align="center">23.36</td><td align="center"><b>23.52</b></td><td align="center">24.49</td><td align="center"><b>24.65</b></td><td align="center">24.03</td><td align="center"><b>24.12</b></td></tr>
    <tr><td>FD-DINOv2&nbsp;↓</td><td align="center">32.6</td><td align="center">32.8</td><td align="center">44.7</td><td align="center">46.0</td><td align="center">50.8</td><td align="center"><b>48.7</b></td><td align="center">32.2</td><td align="center">32.2</td></tr>
    <tr><td rowspan="4" align="center"><b>DiT-XL/2</b></td><td>ECA@10&nbsp;↓</td><td align="center">8.00</td><td align="center"><b>4.89</b></td><td align="center">5.73</td><td align="center"><b>3.17</b></td><td align="center">5.01</td><td align="center"><b>2.97</b></td><td align="center">3.64</td><td align="center"><b>1.15</b></td></tr>
    <tr><td>Precision&nbsp;↑</td><td align="center">0.89</td><td align="center"><b>0.91</b></td><td align="center">0.88</td><td align="center"><b>0.89</b></td><td align="center">0.88</td><td align="center"><b>0.90</b></td><td align="center">0.65</td><td align="center">0.65</td></tr>
    <tr><td>HPSv2.1&nbsp;↑</td><td align="center">25.62</td><td align="center"><b>26.05</b></td><td align="center">25.03</td><td align="center"><b>25.38</b></td><td align="center">25.72</td><td align="center"><b>25.98</b></td><td align="center">22.47</td><td align="center"><b>22.58</b></td></tr>
    <tr><td>FD-DINOv2&nbsp;↓</td><td align="center">96.4</td><td align="center"><b>93.8</b></td><td align="center">64.4</td><td align="center"><b>62.2</b></td><td align="center">76.2</td><td align="center">76.6</td><td align="center">83.3</td><td align="center">85.7</td></tr>
  </tbody>
</table>

ImageNet 512×512, 50,000 images per setting. Bold marks an improvement over the same guidance method without the regulation step. The paper also reports recall, which decreases slightly as a trade-off for the reduced intensity saturation.
