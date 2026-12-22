# RWE methods tutorials in R

Thirteen self-contained R Markdown tutorials. Each one:

- **simulates its own data with a known true effect**, so you can see whether the method recovers it;
- walks through the analysis in numbered steps with code;
- explains how to **interpret** each output and what values to expect;
- ends with **next steps and advanced ideas**, **method references** (papers, books, sites) and **publications that used the method**.

| # | File | Method | True effect built in |
|---|---|---|---|
| 01 | `01_SAP_and_estimands.Rmd` | SAP, estimand table, list of analyses (LOA), shell tables, blinded diagnostics, E-value | 2-year RD −0.047 |
| 02 | `02_sequential_target_trial_emulation.Rmd` | Sequential trials, ITT and per-protocol with IPCW, pooled logistic, standardised risk curves | 12-month RD −0.130 |
| 03 | `03_clone_censor_weight_active_comparator.Rmd` | Clone-censor-weight, A vs B with a 3-month grace period | 24-month RD −0.11 |
| 04 | `04_marginal_structural_models.Rmd` | IPTW marginal structural model, `WeightIt`, `cobalt` balance by time | Always vs never −3.96 |
| 05 | `05_g_methods_gformula_gestimation.Rmd` | Parametric g-formula, iterated conditional expectation, g-estimation; `gfoRmula`, `lmtp` | Always vs never −3.96 |
| 06 | `06_double_machine_learning.Rmd` | Cross-fitted AIPW by hand, `DoubleML` IRM and PLR | ATE 1.00 |
| 07 | `07_causal_ml_tmle_causal_forests.Rmd` | TMLE + SuperLearner, causal forest (`grf`), RATE, T- and DR-learners | RD −0.128; known individual effects |
| 08 | `08_comparative_effectiveness_new_user_active_comparator.Rmd` | Active-comparator new users: matching, IPTW, overlap weights, adjusted curves, `riskRegression::ate`, negative control | 2-year RD −0.047 |
| 09 | `09_time_to_event_competing_risks_rmst.Rmd` | Aalen–Johansen, cause-specific vs Fine–Gray, standardised risks, RMST | 3-year CV cumulative incidence 0.123 vs 0.170 |
| 10 | `10_longitudinal_mixed_gee_joint_models.Rmd` | LMM, GEE, joint model (`JMbayes2`), dynamic prediction, PBC data | Slope difference +0.8; association −0.08 |
| 11 | `11_clinical_prediction_models.Rmd` | Sample size, LASSO, splines, bootstrap optimism, external validation, recalibration, decision curves | Known true risks |
| 12 | `12_external_control_arms.Rmd` | Odds weighting to the trial population, multiple imputation, tipping point, power prior, robust MAP (`RBesT`) | 12-month RD −0.12 |
| 13 | `13_machine_learning_in_rwd_hdps.Rmd` | hdPS (Bross ranking), LASSO propensity score, instruments and Z-bias, negative control | RD −0.050 |

## Packages

```r
install.packages(c(
  "data.table", "survival", "knitr", "rmarkdown", "sandwich",
  "MatchIt", "WeightIt", "cobalt", "adjustedCurves", "riskRegression", "prodlim", "survRM2",
  "TrialEmulation", "SEQTaRget", "ccwr", "gfoRmula", "lmtp",
  "DoubleML", "mlr3", "mlr3learners", "ranger", "glmnet",
  "SuperLearner", "tmle", "grf",
  "lme4", "nlme", "geepack", "JMbayes2",
  "pmsampsize", "dcurves", "mice", "RBesT"))
```

On a Slurm cluster, knit one file per job:

```bash
Rscript -e 'rmarkdown::render("08_comparative_effectiveness_new_user_active_comparator.Rmd")'
```

Tutorials 02, 03 and 07 use bootstrap or MCMC loops that take several minutes. Lower `B` for a quick first run, then raise it for final results.

## Suggested order

01 → 08 → 09 → 03 → 02 → 04 → 05 → 06 → 07 → 13 → 11 → 10 → 12. This follows the learning path in the companion literature document.
