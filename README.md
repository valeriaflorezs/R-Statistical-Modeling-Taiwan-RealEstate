# R Statistical Modeling: Model Selection for Real Estate Prices

**English** · [Español](README.es.md)

**Multiple linear regression** analysis of the Taiwan real estate price dataset, focused on variable selection. The full analysis is a reproducible R Markdown report, also rendered to HTML.

## Methods

| Method | Criterion | Implementation |
|---|---|---|
| Stepwise search | Akaike information criterion (AIC) | `stepAIC()`, forward and backward |
| All possible regressions | Adjusted R² and Mallows' Cp | `olsrr` |
| Nested model comparison | ANOVA p-value | Checks whether a reduced model is significantly worse than the full model, to justify dropping variables such as `latitude` |

Also covered: dummy variables for categorical predictors, and residual diagnostics (multicollinearity, normality and homoscedasticity).

## Tech stack

R · R Markdown · tidyverse · MASS (`stepAIC`) · olsrr · fst

## Getting started

Open `TallerFinal_ME_VFS.html` in a browser to read the report, or open `TallerFinal_ME_VFS.Rmd` in RStudio to re-run it.

## Project structure

```
TallerFinal_ME_VFS.Rmd    # full reproducible analysis
TallerFinal_ME_VFS.html   # rendered report
Paso_a_Paso_Taiwan.R      # step-by-step manual variable removal with ANOVA
taiwan_real_estate.fst    # dataset
```

## Author

**Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
