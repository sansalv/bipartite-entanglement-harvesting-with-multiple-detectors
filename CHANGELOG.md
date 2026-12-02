# Changelog

## [2.0.0] - 2026-12-02

Version accompanying the published article, Phys. Rev. D 114, 125009 (2026). The notebook reproduces all figures and tabulated values of the published version.

### Changed to follow the published version of the paper
- Dimensionless quantities: the matrix elements include the factor $T^2$, so they are $g^{-2}P$, $g^{-2}C_{ij}$ and $g^{-2}X_{ij}$, and all negativity functions return $\tilde{\mathcal N}^{(2)}$, with $\mathcal N = g^2\tilde{\mathcal N}^{(2)} + \mathcal O(g^4)$.
- Non-smooth switching (Sec. III F, App. E): the truncated Gaussian is used with its boundary value subtracted (Eq. (57)), which removes the UV divergence caused by the hard cut-off. The compactified polynomial switching is Eq. (58).
- New analyses for the revised paper: the error estimates of Table I (App. C), the matrix elements with truncated Gaussian switching (Fig. 13), and the causal-communication ratios $C^-/C^+$ and $X^-/X^+$ (Fig. 15).

### `main_analysis.nb`
- Reorganised and documented: paper notation, section titles with the corresponding sections, equations and figures, and readable code layout. Stored outputs are removed.
- The $\tilde\rho_1$ block is built from the detector positions by a single function, which replaces the hand-written matrices of each configuration.
- The switching function is selected with `switchingType` (`"Gaussian"`, `"TruncatedGaussian"` or `"CompactifiedPolynomial"`).
- Optimal configurations are found with `FindMaximum` instead of fine grids, and all parameters and grids are exact or have 60-digit precision.
- Figures are saved to a folder `figures/` next to the notebook.
- Bug fixes:
  - undefined symbols in the auxiliary cells;
  - the 3+1 negativity returned 0 for 60-digit input;
  - an argument mismatch in the AAB plot;
  - definitions from a previous switching function were left active after a change of switching.

### `eigenvalue_solver.nb`
- Added a header and the corresponding paper equations, and removed stored outputs. The checks are unchanged.

### Corrections to the published article
- Eq. (49), the Table I entry for the AABB configuration, and the index formula of Appendix D; see the README. These do not affect any result.

## [1.0.1] - 2026-04-24
- Zenodo concept DOI and citation metadata.

## [1.0.0] - 2026-04-16
- Initial notebooks accompanying arXiv:2604.13869v1.
