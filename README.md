<img src="logo_LabRI.png" width="140" alt="LabRI logo" />

# LabRI Shiny

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-0078B4?style=flat)](./LICENSE.txt)
[![Last commit](https://img.shields.io/github/last-commit/labrgrupo/LabRI_shiny/main?style=flat&label=last%20commit&color=2ea44f)](https://github.com/labrgrupo/LabRI_shiny/commits/main/)
[![Version: 5.5.4](https://img.shields.io/badge/version-5.5.4-0078B4?style=flat)](https://github.com/labrgrupo/LabRI_shiny/releases/tag/v5.5.4)

<div align="justify">

LabRI is an R/Shiny application for estimating and verifying laboratory reference intervals (RIs). It runs locally in RStudio and saves analytical outputs and HTML reports on your computer.

**[Download LabRI v5.5.4](https://github.com/labrgrupo/LabRI_shiny/releases/tag/v5.5.4)** · [Quick start](#quick-start) · [How to cite LabRI](#how-to-cite-labri) · [Version history](#version-history)

On the release page, expand **Assets** and select `LabRI_tool_v5.5.4.zip`.

## Quick start

Install [R](https://cran.r-project.org/) first, then [RStudio Desktop](https://docs.posit.co/ide/user/download.html). An internet connection is required to download LabRI and install its R packages.

1. Extract the entire ZIP to a writable folder and keep the folder structure intact.
2. Open `Project_LabRI_Shiny.Rproj` in RStudio.
3. Open `Install_packages.Rmd` and run its installation chunks in order. After installation finishes, close the document and keep RStudio open.
4. Open `app.R` in the same project and click **Run App**. Keep the R session running while you use LabRI.

For subsequent runs, open the project, open `app.R`, and click **Run App**. LabRI calls `LabRI_script.Rmd` to run the analysis and generate the report.

## Run an analysis

Enter the analyst’s name under **Name of the Responsible Specialist**. Under **Define the Dataset**, upload a `.csv`, `.xls`, or `.xlsx` file and select the results column. Review the study settings and comparative reference limits, if applicable, before starting the analysis. The progress indicator shows the current stage.

<details>
<summary>View the LabRI Shiny interface</summary>

![LabRI Shiny interface showing specialist information, dataset selection, and analysis settings](www/Interface_Shiny.png)

</details>

## Local outputs

| Folder | Contents |
| --- | --- |
| `3_Outputs/Figures/` | Analytical figures |
| `3_Outputs/Spreadsheets/` | Spreadsheets and tabular results |
| `4_Report_HTML/` | HTML reports |

LabRI also retains intermediate analytical files. Record the application version and retain the input dataset and relevant outputs for reproducibility.

## Analytical workflow

**Estimation module.** LabRI is a data-source-agnostic, multi-method statistical consensus framework. Its rule-based workflow comprises initial data preprocessing, optimal cluster-number determination, and cluster-driven truncation. With one retained cluster, it uses the hybrid EM-parametric and nonparametric approach (`EMP_and_NP`) or the nonparametric percentile procedure for Low-Count Datasets (`NPLC`). With two to seven retained clusters, it combines candidate RIs from modified `refineR` and `reflimR` fitted before and after data cleaning, with an additional candidate when eligible. Two-stage winsorization harmonizes the candidate reference limits, and their centroid defines the final RI. The `MC_paramboot_CI` procedure estimates reference-limit confidence intervals using a model-based plug-in parametric bootstrap.

**Verification module.** When a comparative reference (CR) is provided, the module assesses statistical uncertainty using the WCI/WRI ratio and practical equivalence using equivalence limits (EL) and the reporting range. For possible or probable equivalence, it evaluates concordance across numerical results, categorical interpretations, and flagging rates. The published study evaluates the estimation module and outlines the verification workflow.

## How to cite LabRI

The article below formally introduces LabRI and describes the evaluation of its multi-method framework for laboratory reference interval estimation. If you use LabRI in published work, please cite this article and report the software version used.

> A.C. Dias, L.M.F. Vieira, D. De Oliveira, C.M.M. Dias, J.R. Campos, D.G.R. Canalli, T.F. De Almeida, A. Felício. LabRI: A data-source-agnostic, multi-method statistical consensus framework for laboratory reference interval estimation. *Clinica Chimica Acta* 595 (2027), 122983. [https://doi.org/10.1016/j.cca.2026.122983](https://doi.org/10.1016/j.cca.2026.122983)

## Version history

For release changes and development milestones, click **[CHANGELOG.md](./CHANGELOG.md)** in the file list on the repository’s **Code** tab. Use the [Releases](https://github.com/labrgrupo/LabRI_shiny/releases) page to find the ZIP for a specific published version. To reproduce published results, use the archived code and settings associated with the study.

## Hosted version, documentation, and support

- Use the [public demo](https://labrgroup-labri.share.connect.posit.cloud/) to run LabRI in a browser or see [LabRI Shiny Connect](https://github.com/labrgrupo/LabRI_shiny_connect) for deployment guidance. The hosted version provides session-specific downloads.
- Find installation and usage tutorials on the [Grupo Lab R website](https://grupolabr.com/) and study datasets and reports in the [supplementary material repository](https://github.com/labrgrupo/Supplementary_Material_CCA_LabRI).
- Report reproducible issues through [GitHub Issues](https://github.com/labrgrupo/LabRI_shiny/issues). Include the LabRI version, R version, operating system, and error message. Contact [Alan Carvalho Dias](mailto:alancdias@hotmail.com) or [Grupo Lab R](mailto:labrgrupo@gmail.com).

## License

Developed by Alan Carvalho Dias and Grupo Lab R. Distributed under the [GPL-3.0 license](./LICENSE.txt).

</div>
