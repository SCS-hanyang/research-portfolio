# Publications and Presentations

[Back to portfolio](README.md) · [Project pages](projects/README.md)

## Conference papers

### Understanding Intensity Saturation in Diffusion Models through Data Covariance

**Changsu Shin**, Sungyoon Lee. *International Conference on Learning Representations (ICLR)*, 2027.

Diffusion models often produce images with excessively bright or dark regions. The paper explains this intensity saturation through the linear dynamics of sampling along the leading eigenvectors of the data covariance, shows that saturated regions can be predicted from the initial noise, analyses how classifier-free guidance changes the type and the area of saturation, and proposes a regulation step that reduces excessive saturation under several guidance methods without extra network evaluations.

Earlier presentations of this work:

- Global Information and Telecommunication Workshop (GITW) 2026, Waseda University, Japan. December 5, 2026.
- Korean Artificial Intelligence Association Fall Conference 2026 (한국인공지능학회 추계학술대회). Poster presentation.

[Project page](projects/intensity-saturation.md) · [Paper](https://openreview.net/forum?id=IulkmLt3Qk) · [Code](https://github.com/SCS-hanyang/intensity-saturation)

### Memorization Detection in Diffusion Models via Text Embedding Interpolation

**Changsu Shin**, Jinseong Park, Sungyoon Lee. *International Conference on Learning Representations (ICLR)*, 2027.

Text-to-image diffusion models can reproduce training images for certain prompts. The paper expresses the score difference used for detection as a line integral along the interpolation from the unconditional embedding to the prompt embedding, shows that memorized prompts have a sharp rise of the conditional score in a narrow interval near the prompt embedding, and detects memorization at the first denoising step through the condition Jacobian. The detector reaches state-of-the-art accuracy on Stable Diffusion v1.4 and v2.0 and stays accurate at reduced latent resolutions.

Earlier presentation of this work:

- ICML 2026 FoGen Workshop. Poster presentation.

[Project page](projects/memorization-detection.md) · [Paper](https://openreview.net/forum?id=kz4LsXfdX1) · [Code](https://github.com/SCS-hanyang/condition-jacobian-memorization-detection)

## Talks and Presentations

| Date | Venue | Type | Title |
|---|---|---|---|
| 2026.12.05 | Global Information and Telecommunication Workshop (GITW), Waseda University, Japan | Talk | Understanding Intensity Saturation in Diffusion Models through Data Covariance |
| 2026 | Korean Artificial Intelligence Association Fall Conference (한국인공지능학회 추계학술대회) | Poster | Understanding Intensity Saturation in Diffusion Models through Data Covariance |
| 2026 | ICML FoGen Workshop | Poster | Memorization Detection in Diffusion Models via Text Embedding Interpolation |
