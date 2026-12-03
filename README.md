# Bipartite entanglement harvesting with multiple detectors

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19609180.svg)](https://doi.org/10.5281/zenodo.19609180)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This repository contains the Mathematica notebooks for the numerical and analytical results of

> S. Salomaa, E. Keski-Vakkuri, and S. Nadal-Gisbert, *Bipartite entanglement harvesting with multiple detectors*,
> [Phys. Rev. D **114**, 125009 (2026)](https://doi.org/10.1103/h3tq-g5bk), [arXiv:2604.13869](https://arxiv.org/abs/2604.13869).

## Contents

| File | Description |
|---|---|
| `main_analysis.nb` | Numerical analysis: detector density-matrix elements, leading-order negativities, optimal detector configurations, and all figures and tabulated values of the paper. |
| `eigenvalue_solver.nb` | Symbolic verification of the closed-form eigenvalues used for the leading-order negativity (Eqs. (42)–(43) and (46)–(51)). |
| `supplementary/` | Animations of the leading-order negativity as the detector energy gap or the switching function is varied. |
| `CHANGELOG.md` | Changes between versions. |

The section titles in `main_analysis.nb` give the corresponding sections, equations and figures of the paper:

| Paper | Notebook section |
|---|---|
| Fig. 2, Eqs. (40)–(41) | Two detectors |
| Figs. 3–5, Eqs. (42)–(44) | Three detectors AA\|B |
| Figs. 6–7, Eqs. (45)–(53) | Four detectors AA\|BB |
| Fig. 8, Eqs. (54)–(55) | Four detectors AAA\|B |
| Fig. 9 | System size scale comparison |
| Figs. 10–12, App. D | Alternative linear chain |
| Figs. 13–14 | Comparison of results between different switching functions |
| Fig. 15, Table I | Matrix elements (App. C) and the "Error estimates" subsections |

## Requirements

- Wolfram Mathematica 14 or newer (tested with 15.0).
- The [MaTeX](https://github.com/szhorvat/MaTeX) package (installed on first use) and a LaTeX installation, used for the plot labels.

## Usage

1. Open `main_analysis.nb` and evaluate the initialization cells (*Evaluation > Evaluate Initialization Cells*).
2. In the section "Define the setup", choose `switchingType`: `"Gaussian"` for Secs. III B–III E, or `"TruncatedGaussian"` / `"CompactifiedPolynomial"` for Sec. III F. Re-evaluate the initialization cells after a change.
3. Evaluate the section of interest. Figures are saved to a folder `figures/` next to the notebook.

Cells marked "Extra" are auxiliary checks and are not needed for the figures. Evaluating the whole notebook with Gaussian switching takes about 35 minutes with 14 parallel kernels; most of this is the 2–50 detector chain of Fig. 12.

## Corrections to the published article

The following errors in Phys. Rev. D 114, 125009 (2026) do not affect any result. The notebooks use the correct expressions.

- **Eq. (49)**: the last term inside the maximum should read $`-sr\,X^+_{\sqrt{L^2+x^2}}`$.
- **Table I**: for the AABB configuration, the relative error $`|1-\tilde{\mathcal N}^{(2)}_{X_{ij}=X^+_{ij}}/\tilde{\mathcal N}^{(2)}|`$ is $`10^{-17}`$ (not $`10^{-13}`$), so the bound in the caption is $`\le 10^{-17}`$.
- **Appendix D**: the printed index formula holds only for an odd number of detectors $`N`$. For the labeling of Fig. 16 and any $`N`$, $`k(i,j)=\max\{(i-N_B)-j,\ j-(i-N_B)+1\}`$.

## Supplementary material

The animations are made by the two "Extra" animation cells of `main_analysis.nb`. Click a preview for the video.

**Three detectors:** the leading-order negativity $`\tilde{\mathcal N}^{(2)}`$ (as in Fig. 3) as the energy gap varies over $`19 \le \Omega T \le 30`$, on a fixed logarithmic color scale. Gray means no harvesting.

<p align="center"><a href="supplementary/three_detectors_animated.mp4"><img src="supplementary/three_detectors_animated.gif" width="400"></a></p>

**Compactified polynomial switching:** the comparison of Fig. 14 as the differentiability class $`\delta`$ varies from 0 to 30.

<p align="center"><a href="supplementary/cp_switching_animated.mp4"><img src="supplementary/cp_switching_animated.gif" width="700"></a></p>

## Citation

If you use these notebooks, please cite the paper:

```bibtex
@article{Salomaa:2026bipartite,
  author        = {Salomaa, Santeri and Keski-Vakkuri, Esko and Nadal-Gisbert, Sergi},
  title         = {Bipartite entanglement harvesting with multiple detectors},
  journal       = {Phys. Rev. D},
  volume        = {114},
  number        = {12},
  pages         = {125009},
  year          = {2026},
  doi           = {10.1103/h3tq-g5bk},
  eprint        = {2604.13869},
  archivePrefix = {arXiv}
}
```

and the notebooks themselves (see `CITATION.cff`). The Zenodo DOI [10.5281/zenodo.19609180](https://doi.org/10.5281/zenodo.19609180) always resolves to the latest version.

## License

This project is licensed under the MIT License (see `LICENSE`).
