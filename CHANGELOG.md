# Changelog

## [2.0.0] - 2026-12-03

Version accompanying the published article, Phys. Rev. D 114, 125009 (2026). The notebooks reproduce all its figures and tabulated values.

- Dimensionless quantities: the matrix elements include the factor $T^2$, and the negativities are given as $\tilde{\mathcal N}^{(2)}$, with $\mathcal N = g^2\tilde{\mathcal N}^{(2)} + \mathcal O(g^4)$.
- The UV divergence of non-smooth switching is removed by subtracting the boundary value of the truncated Gaussian (Eq. (57)).
- New analyses for the revised paper: error estimates (Table I), truncated Gaussian matrix elements (Fig. 13) and causal-communication ratios (Fig. 15).
- The notebooks are documented with references to the paper, and `main_analysis.nb` is reorganised: the switching is chosen with `switchingType`, optimal configurations are found with `FindMaximum`, and several bugs are fixed.
- The supplementary animations are regenerated with $\tilde{\mathcal N}^{(2)}$, and the three-detector animation is renamed `three_detectors_animated.*`.
- Corrections to the published article are listed in the README.

## [1.0.1] - 2026-04-24
- Zenodo concept DOI and citation metadata.

## [1.0.0] - 2026-04-16
- Initial notebooks accompanying arXiv:2604.13869v1.
