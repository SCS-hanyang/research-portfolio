# Memorization Detection in Diffusion Models via Text Embedding Interpolation

**ICLR 2027, under review.** Changsu Shin, Jinseong Park, Sungyoon Lee. Hanyang University.

[Back to portfolio](../README.md) · [Code](https://github.com/SCS-hanyang/condition-jacobian-memorization-detection) · [Publications and presentations](../PUBLICATIONS.md)

Presented as a poster at the ICML 2026 FoGen Workshop.

### Memorization and the difficulty of detecting it

Text-to-image diffusion models generate high-fidelity images from a text prompt, yet for certain prompts they reproduce a training image instead of generating a new one. This memorization raises privacy and copyright concerns, so it is important to detect such prompts before an image is generated.

A widely used approach measures the difference between the conditional and unconditional scores, which is unusually large for memorized prompts. However, the measured value varies strongly with the initial noise, so reliable detection usually requires averaging over several denoising steps and several initial noises. Several later methods were proposed to address these limitations, but they alleviate them only partially.

### The conditional score rises sharply near the prompt embedding

We view the score difference as a line integral along the linear interpolation from the unconditional embedding to the prompt embedding. The score difference is then the accumulation of the rate at which the conditional score changes along this path.

For non-memorized prompts, this rate stays roughly level over the whole path. For memorized prompts, it stays within the non-memorized range over most of the path and rises sharply only in a narrow interval near the prompt embedding. The large score difference of memorized prompts therefore comes from a localized rise, not from a rate that is high everywhere.

![First-order and normalized second-order variation of the score along the interpolation for memorized and non-memorized prompts](../assets/fig1_score_variation.png)

*Score variation along the interpolation at the first denoising step, over 100 memorized and 100 non-memorized prompts. Left: first-order variation on a log scale. Right: normalized second-order variation.*

### The generated image switches to the training image in the same interval

The generated image shows a matching transition. Before the interval, memorized prompts give images that follow the meaning of the prompt, just as non-memorized prompts do. Across the interval, the image switches to the memorized training image.

The position of the transition depends on the type of memorization. When the whole image is reproduced, the transition lies close to the prompt embedding. When only a part of the image is reproduced, it occurs earlier, so a wider part of the path reproduces the training image.

![Rate of change, LPIPS and CLIP score along the interpolation, with generated images at three positions](../assets/fig2_transition.png)

*Left: rate of change of the score, perceptual distance between neighbouring images (LPIPS), and CLIP score along the path for a non-memorized, a globally memorized and a locally memorized prompt. Right: images generated at three positions on the path for the same prompts.*

### A detector based on the analysis

The analysis suggests that memorization can be detected by measuring the sharp rise directly at the prompt embedding, instead of the score difference accumulated over the whole path. We therefore propose a detector that measures the condition Jacobian, the sensitivity of the conditional score to the text embedding, at the prompt embedding. A second feature from the Jacobian with respect to the input noise complements it.

The detector needs only the first denoising step and a single initial noise. Its accuracy varies far less across initial noises than that of the baselines. It also stays accurate at reduced latent resolutions, which lowers detection time and memory.

### Results

AUC is the area under the ROC curve, and TPR is the true positive rate at 1% false positive rate. Each method uses a single initial noise.

<table>
  <thead>
    <tr><th rowspan="2" align="left">Method</th><th colspan="2">Stable&nbsp;Diffusion&nbsp;v1.4</th><th colspan="2">Stable&nbsp;Diffusion&nbsp;v2.0</th></tr>
    <tr><th>AUC&nbsp;↑</th><th>TPR&nbsp;↑</th><th>AUC&nbsp;↑</th><th>TPR&nbsp;↑</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">Ren&nbsp;et&nbsp;al.&nbsp;(2024)</td><td align="center">0.899</td><td align="center">0.263</td><td align="center">0.869</td><td align="center">0.000</td></tr>
    <tr><td align="left">Wen&nbsp;et&nbsp;al.&nbsp;(2024)</td><td align="center">0.947</td><td align="center">0.746</td><td align="center">0.941</td><td align="center">0.576</td></tr>
    <tr><td align="left">Hintersdorf&nbsp;et&nbsp;al.&nbsp;(2024)</td><td align="center">0.782</td><td align="center">0.363</td><td align="center">0.915</td><td align="center">0.488</td></tr>
    <tr><td align="left">Jeon&nbsp;et&nbsp;al.&nbsp;(2025)</td><td align="center">0.966</td><td align="center">0.824</td><td align="center">0.923</td><td align="center">0.552</td></tr>
    <tr><td align="left">Asthana&nbsp;&amp;&nbsp;Belagiannis&nbsp;(2026)</td><td align="center">0.947</td><td align="center">0.748</td><td align="center">0.946</td><td align="center">0.600</td></tr>
    <tr><td align="left">Ours&nbsp;(condition&nbsp;Jacobian&nbsp;only)</td><td align="center">0.994</td><td align="center">0.959</td><td align="center">0.989</td><td align="center">0.874</td></tr>
    <tr><td align="left"><b>Ours&nbsp;(joint)</b></td><td align="center"><b>0.998</b></td><td align="center"><b>0.980</b></td><td align="center"><b>0.997</b></td><td align="center"><b>0.971</b></td></tr>
  </tbody>
</table>

Mean over 100 initial noises. Bold marks the best result. Across initial noises, the standard deviation of the TPR is 0.012 on Stable Diffusion v1.4 and 0.028 on Stable Diffusion v2.0, against 0.111 and 0.271 for the strongest baseline on each model. Averaging four initial noises raises the TPR to 0.995 on both models.
