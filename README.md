# LaTeX/TikZ export for Agent2Figure: evidence

What `a2f compile --tikz` (branch [`tikz-export`](https://github.com/mhmdaskari/Agent2Figure/tree/tikz-export)) was checked against. Figures: the 61 in `examples/` and `tests/fixtures/`. TeX: TeX Live 2026.

![Agent2Figure's picture above, the LaTeX version below](pictures/original-and-latex.png)

The same `figure.tikz` in a paper, with its font, a label, colors and line styles changed from the paper ([source](pictures/changed-from-the-paper.tex)):

![The figure changed from the paper](pictures/changed-from-the-paper.png)

## Results

- **Likeness:** compared with the SVG, 0.03% of the picture changes in the median figure and 2.41% at most. 0 problems in the logs.
- **Document classes:** 267 of 279 combinations of class, situation and engine pass, 0 fail, and 12 do not apply: there the class fails without any figure too.

| Class | Passed | Failed | Not applicable |
|---|---|---|---|
| IEEEtran | 24 | 0 | 0 |
| acmart | 21 | 0 | 3 |
| article | 24 | 0 | 0 |
| beamer | 24 | 0 | 0 |
| elsarticle | 24 | 0 | 0 |
| icml2027 | 12 | 0 | 9 |
| llncs | 24 | 0 | 0 |
| memoir | 24 | 0 | 0 |
| neurips_2026 | 21 | 0 | 0 |
| revtex4-2 | 24 | 0 | 0 |
| scrartcl | 24 | 0 | 0 |
| svjour3 | 21 | 0 | 0 |

A combination passes if the figures add no message to the log, look as they do alone, and leave the text around them unchanged. All of them are in [class-matrix.json](class-matrix.json).

### In another font

The boxes keep their size, so a label that becomes too wide is made smaller, down to a minimum size. Out of 1,282 labels:

| Laid out in | Paper's font | Made smaller | Smallest | Still too wide |
|---|---|---|---|---|
| Carlito (default) | as exported | 0 | 100% | 0 |
| Carlito (default) | Computer Modern | 41 | 86% | 2 |
| Carlito (default) | Times (newtx) | 6 | 93% | 0 |
| Carlito (default) | Helvetica | 14 | 91% | 0 |
| Times | Times (newtx) | 2 | 92% | 0 |
| Times | Computer Modern | 31 | 89% | 0 |
| Helvetica | Helvetica | 0 | 100% | 0 |

### Also checked

- **Overleaf, TeX Live 2020 to 2026.** Checked with an earlier version of the export. A paper with six figures, references in labels and restyled colors compiled without errors on Overleaf: TeX Live 2026 with all three engines, 2021 with pdfLaTeX and LuaLaTeX, and 2020 with pdfLaTeX. Figures matched those of TeX Live 2025 to within slight differences in edge pixels. In TeX Live 2020, a figure with pictures in a subfolder needs \graphicspath, because LaTeX learned only in October 2020 where an input file lies.
- **The default font is missing.** With Carlito hidden from TeX, all 61 figures still compile in three engines, without errors or lost characters. The log names the missing font. 7 labels are made smaller, to 90% at least. 14 were already at the smallest size allowed and stay too wide, by up to 14.6 pt; the log names each.
- **The text of the paper.** With pdfLaTeX and LuaLaTeX the text after the figures is identical pixel for pixel to that of the same paper without them. With XeLaTeX single letters move by about 0.01 pt, because its PDF writer rounds; figures kept in files of their own (external) shift by no more than that. The style file loads amsmath, which spaces formulas its own way: a paper that did not use amsmath before can change a little.
- **Known limits.** Figures are read with \input, not pasted into an argument, in French, Turkish and Czech papers. Matrices and long script letters can be up to about 6 pt wider than planned; the log names them. cleveref is loaded after a2f-tikz.

## Every figure

The original on the left, LaTeX on the right, with the share of the picture that differs. To compare them with a slider, download this branch and open `report/index.html`.

<details><summary>agent2figure-pipeline (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/agent2figure-pipeline-original.png) | ![](report/img/agent2figure-pipeline-latex.png) |

</details>

<details><summary>bio-protein-design (0.07%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/bio-protein-design-original.png) | ![](report/img/bio-protein-design-latex.png) |

</details>

<details><summary>hybrid-robot-worldmodel (0.24%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/hybrid-robot-worldmodel-original.png) | ![](report/img/hybrid-robot-worldmodel-latex.png) |

</details>

<details><summary>multimodal-transformer (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/multimodal-transformer-original.png) | ![](report/img/multimodal-transformer-latex.png) |

</details>

<details><summary>teaser-world-policy (0.01%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/teaser-world-policy-original.png) | ![](report/img/teaser-world-policy-latex.png) |

</details>

<details><summary>video-world-model (0.50%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/video-world-model-original.png) | ![](report/img/video-world-model-latex.png) |

</details>

<details><summary>coverage-container-variants (0.07%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/coverage-container-variants-original.png) | ![](report/img/coverage-container-variants-latex.png) |

</details>

<details><summary>coverage-images-artwork (0.42%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/coverage-images-artwork-original.png) | ![](report/img/coverage-images-artwork-latex.png) |

</details>

<details><summary>coverage-primitive-variants-a (0.02%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/coverage-primitive-variants-a-original.png) | ![](report/img/coverage-primitive-variants-a-latex.png) |

</details>

<details><summary>coverage-primitive-variants-b (0.04%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/coverage-primitive-variants-b-original.png) | ![](report/img/coverage-primitive-variants-b-latex.png) |

</details>

<details><summary>new-user-equation-tensor-panels (0.18%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/new-user-equation-tensor-panels-original.png) | ![](report/img/new-user-equation-tensor-panels-latex.png) |

</details>

<details><summary>new-user-glyph-coverage (0.93%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/new-user-glyph-coverage-original.png) | ![](report/img/new-user-glyph-coverage-latex.png) |

</details>

<details><summary>new-user-latex-equation (0.91%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/new-user-latex-equation-original.png) | ![](report/img/new-user-latex-equation-latex.png) |

</details>

<details><summary>new-user-tb-direction-probe (0.43%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/new-user-tb-direction-probe-original.png) | ![](report/img/new-user-tb-direction-probe-latex.png) |

</details>

<details><summary>new-user-tb-stack-pipeline (0.52%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/new-user-tb-stack-pipeline-original.png) | ![](report/img/new-user-tb-stack-pipeline-latex.png) |

</details>

<details><summary>new-user-tokenizer-trapezoid (0.02%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/new-user-tokenizer-trapezoid-original.png) | ![](report/img/new-user-tokenizer-trapezoid-latex.png) |

</details>

<details><summary>probe-card-headers (0.20%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/probe-card-headers-original.png) | ![](report/img/probe-card-headers-latex.png) |

</details>

<details><summary>probe-chart-negative-values (2.41%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/probe-chart-negative-values-original.png) | ![](report/img/probe-chart-negative-values-latex.png) |

</details>

<details><summary>probe-cold-read-detail-levels (0.12%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/probe-cold-read-detail-levels-original.png) | ![](report/img/probe-cold-read-detail-levels-latex.png) |

</details>

<details><summary>probe-fuzz-mixed-primitives (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/probe-fuzz-mixed-primitives-original.png) | ![](report/img/probe-fuzz-mixed-primitives-latex.png) |

</details>

<details><summary>probe-fuzz-small-font (0.07%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/probe-fuzz-small-font-original.png) | ![](report/img/probe-fuzz-small-font-latex.png) |

</details>

<details><summary>probe-module-icon (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/probe-module-icon-original.png) | ![](report/img/probe-module-icon-latex.png) |

</details>

<details><summary>probe-note-styles (0.11%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/probe-note-styles-original.png) | ![](report/img/probe-note-styles-latex.png) |

</details>

<details><summary>probe-op-stack-stretch (0.06%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/probe-op-stack-stretch-original.png) | ![](report/img/probe-op-stack-stretch-latex.png) |

</details>

<details><summary>probe-op-symbols (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/probe-op-symbols-original.png) | ![](report/img/probe-op-symbols-latex.png) |

</details>

<details><summary>probe-palette-roles (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/probe-palette-roles-original.png) | ![](report/img/probe-palette-roles-latex.png) |

</details>

<details><summary>probe-stopgrad-edges (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/probe-stopgrad-edges-original.png) | ![](report/img/probe-stopgrad-edges-latex.png) |

</details>

<details><summary>probe-tensor-shapes (0.01%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/probe-tensor-shapes-original.png) | ![](report/img/probe-tensor-shapes-latex.png) |

</details>

<details><summary>probe-token-seq-tags (0.02%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/probe-token-seq-tags-original.png) | ![](report/img/probe-token-seq-tags-latex.png) |

</details>

<details><summary>routing-alignment-snap (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-alignment-snap-original.png) | ![](report/img/routing-alignment-snap-latex.png) |

</details>

<details><summary>routing-all-edge-kinds (0.04%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-all-edge-kinds-original.png) | ![](report/img/routing-all-edge-kinds-latex.png) |

</details>

<details><summary>routing-arrow-pileup (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-arrow-pileup-original.png) | ![](report/img/routing-arrow-pileup-latex.png) |

</details>

<details><summary>routing-away-edges (0.13%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-away-edges-original.png) | ![](report/img/routing-away-edges-latex.png) |

</details>

<details><summary>routing-back-edges (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-back-edges-original.png) | ![](report/img/routing-back-edges-latex.png) |

</details>

<details><summary>routing-bidirectional (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-bidirectional-original.png) | ![](report/img/routing-bidirectional-latex.png) |

</details>

<details><summary>routing-container-edges (0.19%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-container-edges-original.png) | ![](report/img/routing-container-edges-latex.png) |

</details>

<details><summary>routing-cross-panel-header (0.29%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-cross-panel-header-original.png) | ![](report/img/routing-cross-panel-header-latex.png) |

</details>

<details><summary>routing-deep-nest-tb (0.12%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-deep-nest-tb-original.png) | ![](report/img/routing-deep-nest-tb-latex.png) |

</details>

<details><summary>routing-fanin (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-fanin-original.png) | ![](report/img/routing-fanin-latex.png) |

</details>

<details><summary>routing-fanout (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-fanout-original.png) | ![](report/img/routing-fanout-latex.png) |

</details>

<details><summary>routing-forced-port-sides (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-forced-port-sides-original.png) | ![](report/img/routing-forced-port-sides-latex.png) |

</details>

<details><summary>routing-frameless-primitives (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-frameless-primitives-original.png) | ![](report/img/routing-frameless-primitives-latex.png) |

</details>

<details><summary>routing-grid-mixed (0.01%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-grid-mixed-original.png) | ![](report/img/routing-grid-mixed-latex.png) |

</details>

<details><summary>routing-long-edge-labels (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-long-edge-labels-original.png) | ![](report/img/routing-long-edge-labels-latex.png) |

</details>

<details><summary>routing-long-row (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-long-row-original.png) | ![](report/img/routing-long-row-latex.png) |

</details>

<details><summary>routing-narrow-84mm (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-narrow-84mm-original.png) | ![](report/img/routing-narrow-84mm-latex.png) |

</details>

<details><summary>routing-row-stack (0.28%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-row-stack-original.png) | ![](report/img/routing-row-stack-latex.png) |

</details>

<details><summary>routing-row-tb-direction (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-row-tb-direction-original.png) | ![](report/img/routing-row-tb-direction-latex.png) |

</details>

<details><summary>routing-same-pair-multi-edge (0.03%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-same-pair-multi-edge-original.png) | ![](report/img/routing-same-pair-multi-edge-latex.png) |

</details>

<details><summary>routing-skip-connections (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-skip-connections-original.png) | ![](report/img/routing-skip-connections-latex.png) |

</details>

<details><summary>routing-stack-residual (0.27%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-stack-residual-original.png) | ![](report/img/routing-stack-residual-latex.png) |

</details>

<details><summary>routing-stress-dense-grid (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-stress-dense-grid-original.png) | ![](report/img/routing-stress-dense-grid-latex.png) |

</details>

<details><summary>routing-tiny-huge-nodes (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/routing-tiny-huge-nodes-original.png) | ![](report/img/routing-tiny-huge-nodes-latex.png) |

</details>

<details><summary>typography-math-probe (0.64%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/typography-math-probe-original.png) | ![](report/img/typography-math-probe-latex.png) |

</details>

<details><summary>typography-print-scale-fixpoint (0.10%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/typography-print-scale-fixpoint-original.png) | ![](report/img/typography-print-scale-fixpoint-latex.png) |

</details>

<details><summary>venue-nature-two-column (0.00%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/venue-nature-two-column-original.png) | ![](report/img/venue-nature-two-column-latex.png) |

</details>

<details><summary>visual-hybrid-asset-sublabel (0.43%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/visual-hybrid-asset-sublabel-original.png) | ![](report/img/visual-hybrid-asset-sublabel-latex.png) |

</details>

<details><summary>visual-hybrid-bio-placeholders (0.27%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/visual-hybrid-bio-placeholders-original.png) | ![](report/img/visual-hybrid-bio-placeholders-latex.png) |

</details>

<details><summary>visual-hybrid-robot-placeholders (0.05%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/visual-hybrid-robot-placeholders-original.png) | ![](report/img/visual-hybrid-robot-placeholders-latex.png) |

</details>

<details><summary>visual-live-code-pipeline (0.20%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/visual-live-code-pipeline-original.png) | ![](report/img/visual-live-code-pipeline-latex.png) |

</details>

<details><summary>visual-vector-pipeline-grid (0.01%)</summary>

| Original | LaTeX |
|---|---|
| ![](report/img/visual-vector-pipeline-grid-original.png) | ![](report/img/visual-vector-pipeline-grid-latex.png) |

</details>
