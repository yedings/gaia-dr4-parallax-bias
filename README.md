# Gaia DR4 Astrometric Systematics: Two Complementary Validation Studies

This repository introduces two complementary studies of **Gaia DR4 astrometric systematics**. The first uses multiple reference populations to assess parallax and proper-motion systematics across a broad range of source properties. The second focuses on **independent geometric parallaxes**, with particular attention to the bright regime.

Both studies compare Gaia DR3, uncorrected Gaia DR4, and bias-corrected DR4 parallaxes, denoted as **DR4-corr**. The corrected parallax is defined as

$$
\varpi_{\mathrm{DR4\text{-}corr}} = \varpi_{\mathrm{DR4}} - Z_{\mathrm{DR4}}.
$$

Here, $Z_{\mathrm{DR4}}$ is the catalog-provided bias, `tentative_parallax_bias`.

The central question is whether improved astrometric precision is accompanied by improved absolute accuracy, and how consistently the catalog-provided correction performs across different reference samples.

## Study 1 — A Multi-benchmark Validation of the Gaia DR4 astrometric systematics

### Scope

We investigate the global parallax zero point, dependencies on magnitude and color, spatial variations, and proper-motion offsets using complementary reference samples:

- **Quasars (QSOs):** an absolute parallax reference and a test of proper-motion offsets at faint magnitudes, including spectroscopically confirmed and Galactic-plane subsets.
- **Wide binaries:** differential parallax tests between components at approximately the same distance.
- **Large Magellanic Cloud (LMC) stars:** spatial residuals relative to an adopted external distance in a dense stellar field.
- **Globular-cluster members:** internal parallax trends after subtracting the mean parallax of each cluster.
- **Stars with model-based parallaxes:** red giants, red-giant-branch stars, EW-type eclipsing binaries, red-clump stars, and RR Lyrae variables.

### Main findings

The QSO sample shows a more negative uncorrected parallax zero point in DR4 than in DR3, with weighted means of approximately **−49 μas** and **−21 μas**, respectively. At the same time, several diagnostics show narrower astrometric distributions, weaker differential-parallax structures, and improved spatial uniformity in DR4.

The DR4 bias correction brings the QSO and LMC residuals much closer to zero and reduces several magnitude- and color-dependent trends in wide binaries. Its performance is not uniform across all populations: residual structure remains in Galactic-plane QSOs, globular-cluster differential measurements, and several model-based stellar samples.

These results distinguish **internal consistency and precision** from **absolute zero-point accuracy**. Model-based stellar distances provide useful complementary tests, but some calibrations depend on earlier Gaia parallaxes and therefore do not constitute fully independent absolute references. Likewise, lower angular power alone does not isolate reduced spatially correlated calibration errors, because measurement noise and sampling also contribute.

## Study 2 — An Independent Test of the Gaia DR4 Parallax Bias at Bright Magnitudes

### Scope

This study extends the analysis of **Ding et al. (2025, AJ, 169, 211; D25)** to DR4. It uses the orbital-parallax catalog compiled in D25 and the external VLBI and HST reference samples used in that work. Particular attention is given to sources brighter than **G = 8** and to the selected “good” subset of orbital binaries.

The three reference types are:

- **Orbital parallaxes:** distances obtained by combining visual and double-lined spectroscopic orbital measurements.
- **VLBI parallaxes:** annual parallactic motion measured with very long baseline interferometry.
- **HST parallaxes:** independent optical astrometric measurements with the Hubble Space Telescope.

Residuals are defined as

$$
\Delta\varpi = \varpi_{\mathrm{Gaia}} - \varpi_{\mathrm{ext}}.
$$

These measurements provide a distance reference independent of the Gaia parallax scale, while retaining their own observational and modeling uncertainties.

### Main findings

The catalog correction improves mean agreement with the VLBI and HST references. The corrected weighted residuals are approximately **−13 μas for VLBI** and **0 μas for HST**.

Orbital binaries show a different response: the corrected weighted residual is approximately **+45 μas** for the full sample and **+27 μas** for the “good” subset. The persistence of a positive residual warrants further investigation, but does not uniquely identify a failure of the correction. Unresolved orbital motion, the quality of the external orbital solutions, and differences in sample coverage can influence the comparison.

The normalized binary residuals also show excess scatter relative to the quoted uncertainties. This indicates that the adopted error budget does not fully describe the observed dispersion; it does not, by itself, establish a universal multiplicative correction to Gaia uncertainties.

Larger orbital-parallax samples, more precise orbital distances, and simulations appropriate to the DR4 observing window are needed to resolve the remaining bright-end discrepancy.

## Relationship Between the Studies

The multi-tracer study establishes the broader behavior of DR4 across source populations and sky regions. The geometric-reference study provides a focused external test, especially at bright magnitudes where quasars offer limited coverage.

The analyses use common sources for release-to-release comparisons, with quality criteria applied to each release. Absolute reference residuals and internal differential residuals are interpreted separately: subtracting a binary component or a cluster mean largely removes a shared zero point.

Together, the studies show that **the effectiveness of the DR4 parallax-bias correction must be evaluated for the relevant source population and parameter range**.

## Manuscripts and Citation

<!-- Add the public PDF, arXiv, journal, or Zenodo links for each manuscript here. -->
<!-- Add the final BibTeX entries when the manuscript metadata are available. -->

Public manuscript links and citation metadata will be added when available. Numerical summaries should be checked against the linked manuscript version once provided.

For the preceding orbital-parallax study, see **Ding et al. (2025), The Astronomical Journal, 169, 211**.

## Contact

**Ye Ding**  
Shanghai Astronomical Observatory, Chinese Academy of Sciences  
Email: [yeding@shao.ac.cn](mailto:yeding@shao.ac.cn)
