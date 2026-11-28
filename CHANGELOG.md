# LabRI — Development history and changelog

This changelog records documented development milestones, newest first. Release-specific changes are listed separately from application capabilities and research evaluations. The preserved R Markdown implementations are identified by year because their scripts do not specify application version numbers.

## v5.5.4 — Reference interval verification and reporting (2026)

Version 5.5.4 follows v5.5.3, the previous local Shiny version in use. It improves how the reference interval (RI) verification module classifies results and presents its conclusions.

### Changes from v5.5.3

| Area | Change in v5.5.4 | Practical effect |
| --- | --- | --- |
| **Confidence interval figure** | The figure now distinguishes the width of the confidence interval for the upper reference limit (WCI<sub>URL</sub>) from that for the lower reference limit (WCI<sub>LRL</sub>). | Each width can be identified directly in the figure. |
| **Flagging rates · Table 28** | LabRI and comparative reference limits use the same rounding precision before results are classified. | In a two-sided analysis, leaving both comparative fields blank makes LabRI reuse its estimated limits, so the two rows report identical flagging rates. |
| **Threshold legend · Table 28** | The footnote uses **POTD** to match the column heading and identify the indicator associated with the 10% threshold. | The footnote maps the five thresholds to their indicators. Alerts apply when POTD > 10%, PBLRL > 5.7%, PAURL > 5.7%, DPORI > 4.7 percentage points, or PORI > 6.7%. |
| **Verification conclusions · Table 29** | The upper and lower reference limit rows state the second-level equivalence decision directly. The two flagging-rate conclusion cells are shaded gray and marked **Not applicable** when equivalence is established for all applicable limits. | The report shows when the second-level decision is sufficient. This requires equivalence of both limits for a two-sided RI and equivalence of the upper limit for a right-sided RI. |

### Workflow clarifications

- **Comparative RI.** As described in Note 15 of the Shiny interface, LabRI uses its own estimated interval as the comparator when the comparative fields are left blank. Enter the applicable limits to verify against an independent RI.
- **Age range and sex.** These fields document the population analyzed and support traceability. Define age or sex partitions before running LabRI, then estimate and verify the RI separately for each selected subgroup.

### Acknowledgments

We thank Dr. Fatma Demet Arslan for testing the reference interval verification module and providing the feedback that prompted the changes in this release.

[GitHub release v5.5.4](https://github.com/labrgrupo/LabRI_shiny/releases/tag/v5.5.4)

## v5.5.3 — Local Shiny application and BIC correction (2026)

### Fixed in v5.5.3

- Corrected the handling of degenerate cumulative BIC-gain profiles in the equal-variance (E) and variable-variance (V) Gaussian mixture models.
- When the total positive BIC gain is zero or non-finite, the Pareto and plateau criteria return one cluster, preventing the artificial two-cluster output caused by an undefined `0/0` calculation.
- Added finite-value filtering and fallback handling for the mode estimators used by the BIC-plateau criterion.

The overall multicriteria cluster-selection cascade still determines the final number of retained components. The correction can affect downstream estimation when it changes the number selected by that cascade.

### Analytical framework documented in v5.5.3

- Adaptive, data-source-agnostic workflow supporting datasets assembled from selected reference individuals or routine laboratory results, subject to appropriate population selection and curation.
- Preprocessing, assessment of distributional components, cluster-driven truncation, adaptive estimation, and reference-limit uncertainty assessment.
- For distributions retaining multiple components, consensus aggregation of candidate reference limits from `refineR` and `reflimR`, with an additional EM-based estimate when eligible. Two-stage winsorization limits the influence of discrepant candidates.
- A combined EM-parametric and nonparametric pathway for a single retained component.
- Three levels of verification covering statistical uncertainty, equivalence, and concordance. Concordance assessments include Lin’s concordance correlation coefficient, Fleiss’ kappa, and flagging rates.

### Local application and reporting documented in v5.5.3

- Shiny interface for dataset upload, column selection, study information, comparative reference limits, and analytical settings.
- Selection of 90%, 95%, or 99% confidence levels through the interface.
- Analytical code and HTML report generation in `LabRI_script.Rmd`.
- Saved configurations, background report generation, progress by analytical stage, detailed execution messages, and cancellation.
- Local figures, spreadsheets, intermediate files, and HTML reports, with report viewing and download through the interface.

The documented framework extends the early EM-based workflow with a consensus pathway, two-stage winsorization, and an explicitly organized three-level verification process. The Shiny interface lets users enter analysis settings through the application. The exact intermediate releases in which these capabilities first appeared are undocumented.

[GitHub release v5.5.3](https://github.com/labrgrupo/LabRI_shiny/releases/tag/v5.5.3)

## 2023 — R Markdown revision

### Changes from the preserved 2022 implementation

| Area | Documented change | Practical effect |
| --- | --- | --- |
| **Component retention** | Added exclusion of fitted mixture components with weights at or below 10%, in addition to the location-based retention rule. | Can change the retained components, truncation boundaries, and final reference limits. |
| **Subsampling** | Added `Maximum_sample_size` and random sampling without replacement. | Allows the number of analyzed observations to be limited, reducing computational demand. |
| **Randomness control** | Added explicit calls to `set.seed(200707042)` at the start and at multiple analytical stages. | Controls random operations for repeatability with the same inputs and computational environment. |
| **Input order** | The sampling operation also permutes observations when the full dataset is selected. | Can change the assignment of position-dependent perturbations used to break ties. |
| **Skewness alert** | Aligned the alert text with the generated skewness classification. | Corrects the corresponding reporting flag while retaining the skewness formula. |
| **Documentation** | Translated the report and input parameters into English, added explicit UTF-8 handling for table labels, and corrected the 10th-percentile label. | Improves report presentation and interpretation. |

### Retained analytical procedures

- Five initial Tukey filtering cycles using `k = 2` and the `resistant` method.
- Position-dependent perturbation of results to break ties.
- Adaptive comparison of Box–Cox `loglik` and `Guerrero` transformations, with rules based on skewness and kurtosis.
- Gaussian mixture modeling with EM, evaluation of one to seven components, and component-count selection using BIC-based criteria and modal information.
- Multicriteria selection of a central component, component-based truncation, and use of modes and antimodes.
- Combined parametric/empirical limits for one retained component, or empirical quantiles following truncation and final filtering for multiple retained components.
- Reference-limit confidence intervals presented at 90%, Bias Ratio, flagging rates, and confidence-interval/reference-interval width ratios.

The two preserved scripts document the same set of statistical evaluation procedures. Both implementations run as R Markdown documents and generate HTML reports.

## 2022 — Original LabRI implementation

### Estimation and implementation

- R Markdown implementation with study settings entered in the document and HTML report generation.
- Adaptive statistical pipeline combining Tukey filtering, Box–Cox transformation, Gaussian mixture modeling with EM, multicriteria component selection, and truncation.
- Estimation using parametric/empirical limits or nonparametric quantiles according to the retained-component structure.
- Reference-limit confidence intervals presented at 90%, Bias Ratio, flagging rates, and confidence-interval/reference-interval width ratios in the preserved script.
- Sex and age partitions prepared before analysis.

### Original development study

Alan Carvalho Dias documented the method in his 2022 MBA in Data Science & Analytics final project at USP/ESALQ, titled *Population reference intervals: an indirect approach based on mixture deconvolution and truncation points* (translated from Portuguese).

- Algorithm development and readjustment using datasets in Groups A and B, guided by Bias Ratios for the lower limit, midpoint, and upper limit, with a reference threshold of 0.375.
- Subsequent testing using Groups C and D, including scenarios with no relevant contamination and different degrees of contamination by abnormal results.
- External comparison of the adaptive LabRI pipeline with `kosmic` and `refineR`. Consensus aggregation across estimators was introduced in the later framework.
- Study-level evaluation using confusion matrices, accuracy, Cohen’s kappa, sensitivity, specificity, positive and negative predictive values, F1, and macro-averages. Consult the preserved main script to identify which calculations it implements.

The study’s percentage of abnormal results describes dataset contamination. The 10% threshold documented in the 2023 revision applies to the weights of fitted mixture components.

## Version associated with a publication

Identify the software version supporting published results by the archived code or release used to generate them. Retain that research record when publishing subsequent application updates.

## Future entries

For each new release, record the version, release date, and specific changes. Indicate which changes affect numerical results, interpretation, or application operation. Document changes to the statistical method separately from interface and documentation updates, and retain the source code corresponding to each release.
