<div align="center">

## Isomorphic Subgraph Matching Across *Drosophila* Connectomes

<code>N = 10,672 Neurons</code> &middot; Datasets: <code>banc</code>, <code>fafb</code>, <code>mcns</code>

<table align="center" width="100%">
  <tr>
    <td align="center" valign="middle" width="50%">
      <img src="assets/figures/fig1-network-hierarchy.png" height="200" alt="Directed network graph of the shared circuit in a radial layout">
    </td>
    <td align="center" valign="middle" width="50%">
      <img src="assets/figures/fig2-spatial-connectome.png" height="200" alt="3D mesh visualization of constituent neurons from Codex">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <sub><b>(A)</b> Figure 1. Directed Network Graph (Radial Layout)</sub>
    </td>
    <td align="center" valign="top">
      <sub><b>(B)</b> Figure 2. (Sample) Constituent Neurons as Codex 3D Meshes</sub>
    </td>
  </tr>
</table>

<br>

<table align="center">
  <tr>
    <td align="center"><img src="assets/swatches/optic.png" width="14" alt="Optic swatch"></td>
    <td>Optic Neurons</td>
    <td align="center"><img src="assets/swatches/descending.png" width="14" alt="Descending swatch"></td>
    <td>Descending Neurons</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/swatches/central.png" width="14" alt="Central swatch"></td>
    <td>Central Neurons</td>
    <td align="center"><img src="assets/swatches/visual_centrifugal.png" width="14" alt="Visual Centrifugal swatch"></td>
    <td>Visual Centrifugal Neurons</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/swatches/visual_projection.png" width="14" alt="Visual Projection swatch"></td>
    <td>Visual Projection Neurons</td>
    <td align="center"><img src="assets/swatches/sensory_ascending.png" width="14" alt="Sensory Ascending swatch"></td>
    <td>Sensory Ascending Neurons</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/swatches/sensory.png" width="14" alt="Sensory swatch"></td>
    <td>Sensory Neurons</td>
    <td align="center"><img src="assets/swatches/endocrine.png" width="14" alt="Endocrine swatch"></td>
    <td>Endocrine Neurons</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/swatches/ascending.png" width="14" alt="Ascending swatch"></td>
    <td>Ascending Neurons</td>
    <td align="center"><img src="assets/swatches/motor.png" width="14" alt="Motor swatch"></td>
    <td>Motor Neurons</td>
  </tr>
</table>

<br>

</div>

## Observations
Derived from the FAFB dataset, this 10,672-neuron circuit consists of approximately 74% optic lobe cells. It is heavily dominated by the repeating columnar types of the visual system, including photoreceptors (R), lamina (L), and medulla (Mi/Tm) neurons, alongside T4/T5 motion detector cells. Its most highly connected hub is an Mi1 neuron wired to all four T4 motion-detector subtypes and Tm3, which together form the canonical motion-detection circuit (Takemura et al., 2013; Maisak et al., 2013). Unsurprisingly, an isomorphic subgraph search returns this specific architecture because the optic lobe is the brain's most repetitive region, comprising roughly 800 near-identical columns (Fischbach & Dittrich, 1989; Matsliah et al., 2024).

## Hypothesis
The T4/T5 motion-detection pathway is the most structurally conserved circuit across *Drosophila* connectomes because the columnar optic lobe must provide rapid, reliable motion encoding. Therefore, I hypothesize that these ~800 repeating columns (Fischbach & Dittrich, 1989; Matsliah et al., 2024) constitute the most structurally invariant neuronal circuit pattern in *Drosophila*. This invariance is likely maintained by sustained selective pressure for obstacle avoidance, flight stabilization, and predator evasion enabled by fast motion vision.

## References
1. Dorkenwald, S. et al. (2024). Neuronal wiring diagram of an adult brain. *Nature.* [doi:10.1038/s41586-024-07558-y](https://doi.org/10.1038/s41586-024-07558-y)
2. Schlegel, P. et al. (2024). Whole-brain annotation and multi-connectome cell typing of *Drosophila*. *Nature.* [doi:10.1038/s41586-024-07686-5](https://doi.org/10.1038/s41586-024-07686-5)
3. Matsliah, A., Yu, S.-C. et al. (2024). Neuronal parts list and wiring diagram for a visual system. *Nature.* [doi:10.1038/s41586-024-07981-1](https://doi.org/10.1038/s41586-024-07981-1)
4. Fischbach, K.-F. & Dittrich, A. P. M. (1989). The optic lobe of *Drosophila melanogaster*. I. *Cell Tissue Res.* 258, 441–475. [doi:10.1007/BF00218856](https://doi.org/10.1007/BF00218856)
5. Takemura, S.-Y. et al. (2013). A visual motion detection circuit suggested by *Drosophila* connectomics. *Nature* 500, 175–181. [doi:10.1038/nature12450](https://doi.org/10.1038/nature12450)
6. Maisak, M. S. et al. (2013). A directional tuning map of *Drosophila* elementary motion detectors. *Nature* 500, 212–216. [doi:10.1038/nature12320](https://doi.org/10.1038/nature12320)
7. Borst, A., Haag, J. & Reiff, D. F. (2010). Fly motion vision. *Annu. Rev. Neurosci.* 33, 49–70. [doi:10.1146/annurev-neuro-060909-153155](https://doi.org/10.1146/annurev-neuro-060909-153155)

---
<sub>*Data/tools: FlyWire Codex ([codex.flywire.ai](https://codex.flywire.ai))*</sub>
