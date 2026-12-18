# Memorization Detection in Diffusion Models via Text Embedding Interpolation

**Changsu Shin**, Jinseong Park, Sungyoon Lee. *International Conference on Learning Representations (ICLR)*, 2027.<br>
Department of Artificial Intelligence, Hanyang University

[Back to portfolio](../README.md) · [Paper](https://openreview.net/forum?id=kz4LsXfdX1) · [Code](https://github.com/SCS-hanyang/condition-jacobian-memorization-detection) · [Publications and presentations](../PUBLICATIONS.md)

Presented as a poster at the ICML 2026 FoGen Workshop.

### Memorization and the difficulty of detecting it

Text-to-image diffusion models generate high-fidelity images from a text prompt, yet for certain prompts they reproduce a training image instead of generating a new one. This memorization raises privacy and copyright concerns, so it is important to detect such prompts before an image is generated.

A widely used approach measures the difference between the conditional and unconditional scores, which is unusually large for memorized prompts. However, the measured value varies strongly with the initial noise, so reliable detection usually requires averaging over several denoising steps and several initial noises. Several later methods were proposed to address these limitations, but they alleviate them only partially.

### The conditional score rises sharply near the prompt embedding

We view the score difference as a line integral along the linear interpolation from the unconditional embedding to the prompt embedding. The score difference is then the accumulation of the rate at which the conditional score changes along this path.

For non-memorized prompts, this rate stays roughly level over the whole path. For memorized prompts, it stays within the non-memorized range over most of the path and rises sharply only in a narrow interval near the prompt embedding. The large score difference of memorized prompts therefore comes from a localized rise, not from a rate that is high everywhere.

![First-order and normalized second-order variation of the score along the interpolation for memorized and non-memorized prompts](../assets/fig1_score_variation.png)

*Rate of change of the conditional score along the path from the unconditional embedding to the prompt embedding. For memorized prompts, it rises sharply near the prompt embedding.*

### The generated image switches to the training image in the same interval

The generated image shows a matching transition. Before the interval, memorized prompts give images that follow the meaning of the prompt, just as non-memorized prompts do. Across the interval, the image switches to the memorized training image.

The position of the transition depends on the type of memorization. When the whole image is reproduced, the transition lies close to the prompt embedding. When only a part of the image is reproduced, it occurs earlier, so a wider part of the path reproduces the training image.

![Rate of change, LPIPS and CLIP score along the interpolation, with generated images at three positions](../assets/fig2_transition.png)

*Images generated along the path for a non-memorized, a globally memorized and a locally memorized prompt. For memorized prompts, the image switches to the training image where the rate of change rises sharply.*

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
    <tr><td align="left">Ren&nbsp;et&nbsp;al.&nbsp;(2024)</td><td align="center">0.899&nbsp;±&nbsp;0.018</td><td align="center">0.263&nbsp;±&nbsp;0.056</td><td align="center">0.869&nbsp;±&nbsp;0.011</td><td align="center">0.000&nbsp;±&nbsp;0.001</td></tr>
    <tr><td align="left">Wen&nbsp;et&nbsp;al.&nbsp;(2024)</td><td align="center">0.947&nbsp;±&nbsp;0.032</td><td align="center">0.746&nbsp;±&nbsp;0.133</td><td align="center">0.941&nbsp;±&nbsp;0.034</td><td align="center">0.576&nbsp;±&nbsp;0.270</td></tr>
    <tr><td align="left">Hintersdorf&nbsp;et&nbsp;al.&nbsp;(2024)</td><td align="center">0.782&nbsp;±&nbsp;0.013</td><td align="center">0.363&nbsp;±&nbsp;0.025</td><td align="center">0.915&nbsp;±&nbsp;0.011</td><td align="center">0.488&nbsp;±&nbsp;0.069</td></tr>
    <tr><td align="left">Jeon&nbsp;et&nbsp;al.&nbsp;(2025)</td><td align="center">0.966&nbsp;±&nbsp;0.032</td><td align="center">0.824&nbsp;±&nbsp;0.111</td><td align="center">0.923&nbsp;±&nbsp;0.078</td><td align="center">0.552&nbsp;±&nbsp;0.273</td></tr>
    <tr><td align="left">Asthana&nbsp;&amp;&nbsp;Belagiannis&nbsp;(2026)</td><td align="center">0.947&nbsp;±&nbsp;0.032</td><td align="center">0.748&nbsp;±&nbsp;0.134</td><td align="center">0.946&nbsp;±&nbsp;0.033</td><td align="center">0.600&nbsp;±&nbsp;0.271</td></tr>
    <tr><td align="left">Ours&nbsp;(condition&nbsp;Jacobian&nbsp;only)</td><td align="center">0.994&nbsp;±&nbsp;0.003</td><td align="center">0.959&nbsp;±&nbsp;0.028</td><td align="center">0.989&nbsp;±&nbsp;0.006</td><td align="center">0.874&nbsp;±&nbsp;0.137</td></tr>
    <tr><td align="left"><b>Ours&nbsp;(joint)</b></td><td align="center"><b>0.998&nbsp;±&nbsp;0.001</b></td><td align="center"><b>0.980&nbsp;±&nbsp;0.012</b></td><td align="center"><b>0.997&nbsp;±&nbsp;0.003</b></td><td align="center"><b>0.971&nbsp;±&nbsp;0.028</b></td></tr>
  </tbody>
</table>

Mean ± standard deviation over 100 initial noises. Bold marks the best result. Averaging four initial noises raises the TPR of our joint detector to 0.995 on both models.
