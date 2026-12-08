# Meditation and Depressive Symptoms Among Adults: Analysis Code and Data

Code and data for Simonsson et al., "Meditation and Depressive Symptoms Among
Adults: A Secondary Analysis of a Randomized Clinical Trial" (ClinicalTrials.gov:
NCT06165497).

- `depression_brief_practices_data.csv`: deidentified data for all 5049
  randomized participants (analysis variables only).
- `analysis.qmd`: reproduces all results reported in the manuscript.

To reproduce, keep both files in the same folder and render `analysis.qmd` with
Quarto. Required R packages: dplyr, mice, lavaan, knitr, tidyr, MASS, here.
