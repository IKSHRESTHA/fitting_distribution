# Workers Compensation Claim Severity — Research Paper

**Author:** Krishna Kumar Shrestha
**Program:** MSPS — Actuarial Science, Middle Tennessee State University
**Course:** ACSI 6020 — Loss Models & Credibility
**Title:** *Fitting and Comparing Parametric Loss Models with Heavy-Tail Adjustment: A Spliced Lognormal–Generalized Pareto Approach to Workers' Compensation Claim Severity*

This folder contains a fully reproducible Quarto research paper.

## Files

| File                  | Purpose                                                      |
|-----------------------|--------------------------------------------------------------|
| `loss_models_paper.qmd` | The Quarto source. Contains all narrative + 23 Python chunks. |
| `references.bib`      | BibTeX bibliography (16 references).                        |
| `data.csv`            | Source data — Kaggle Actuarial Loss Estimation `train.csv`. |
| `README.md`           | This file.                                                  |

## Required setup

You need:

1. **Quarto** (≥ 1.4): https://quarto.org/docs/get-started/
2. **A LaTeX distribution** for PDF output. The simplest option is Quarto's bundled TinyTeX:
   ```bash
   quarto install tinytex
   ```
3. **Python 3.10+** with these packages:
   ```bash
   pip install pandas numpy scipy matplotlib jupyter
   ```

## Render the paper

From a terminal in this folder:

```bash
# PDF (recommended for submission)
quarto render loss_models_paper.qmd --to pdf

# HTML (recommended for browsing)
quarto render loss_models_paper.qmd --to html

# Both
quarto render loss_models_paper.qmd
```

The output (`loss_models_paper.pdf` or `loss_models_paper.html`) appears in the same folder.

## Paper structure (~6,500 words, 12 figures, 7 tables)

1. **Introduction** — motivation, three research questions, contribution, organisation
2. **Data** — Kaggle source description, tidy preprocessing
3. **Exploratory Analysis**
   - Summary statistics
   - Three-panel histogram (full / body / log)
   - ECDF and mean excess loss plot
   - Frequency by sub-population (2×2 bar charts with percentages)
   - Severity distribution by sub-population (2×2 boxplots)
   - Age effects in detail (KDE + mean/median severity by age)
   - Joint relationships with continuous covariates (2×2 hexbin scatter)
4. **Conventional Parametric Models**
   - Candidate distributions table
   - MLE fit table with AIC/BIC/K-S
   - Density and CDF overlay
   - Q-Q plots (2×2)
5. **Heavy-Tail Analysis with Extreme Value Theory**  *(new)*
   - GPD theory and Pickands–Balkema–De Haan theorem
   - Threshold selection via three diagnostics:
     - Empirical mean excess plot
     - Parameter-stability plot for ξ̂
     - Hill estimator with confidence bands
   - GPD MLE fit at d* = $25,000
   - Spliced Lognormal–GPD distribution construction
   - Density and survival-function comparison
6. **Actuarial Implications**
   - Limited Expected Value table
   - VaR and ES table at 90/95/99/99.5/99.9%
   - VaR comparison bar chart (5 confidence levels × 4 models)
   - Stop-loss premium table
7. **Discussion** — what EVT adds, why pure Pareto-II overestimates, practical use cases, limitations
8. **Conclusion**
9. **References** — 16 entries
10. **Appendix** — computational environment

## Reproducibility

All numerical results, tables, and figures are computed live by 23 Python code chunks
embedded in the `.qmd` file. Re-running the render will regenerate every output
from the raw `data.csv`.

## Key results

- **Best aggregate fit:** Lognormal (AIC = 1,069,855; K-S D = 0.041)
- **Best tail fit:** Spliced Lognormal–GPD with d* = $25,000
- **GPD parameters at d*:** ξ̂ = 0.41 (SE 0.020), β̂ = $28,595
- **Tail index:** α = 1/ξ ≈ 2.5 (finite mean and variance)
- **VaR at 99.5%:**
  - Empirical: $190,297
  - Pure Lognormal: $162,136 (15% low)
  - Pure Pareto-II: $282,280 (48% high)
  - **Spliced model: $188,272 (within 1%)**
