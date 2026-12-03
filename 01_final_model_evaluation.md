# Final Model Evaluation

**Task:** Predict next month’s median daily AQI for each NYC borough, using only information available at the end of the current month.

---

## Protocol

| Setting | Detail |
|---------|--------|
| **Backtest design** | Rolling-origin. For each test year 2020–2025 the models are fit on *all earlier months only* and scored on that year. |
| **Sample size** | ~360 out-of-sample borough-months (instead of a single 110-row hold-out). |
| **Eligibility filter** | Rows are borough-months whose target month *and* previous month were observed (same filter used in training). Lags are calendar-correct. |
| **Hyper-parameters** | Frozen to the repository’s existing values. No tuning or feature selection on test data. |
| **Uncertainty** | Month-block bootstrap (the five boroughs in a month move together). Effectively ~72 independent months. |

Test years include the COVID year 2020; results are also reported with 2020 excluded.

---

## Models Compared

| Model | Features |
|-------|----------|
| **Persistence (baseline)** | Last month’s AQI |
| **Seasonal naïve** | Same month last year (falls back to persistence when lag-12 is missing) |
| **Ridge** | lag-1, lag-12, month sine/cosine |
| **Random Forest** | lag-1, lag-12, month number |
| **XGBoost** | lag-1, lag-12, month number *(repository recommended configuration)* |
| **XGBoost + 12 lags** | lags 1–12 + month number *(fairness check vs. the CNN’s 12-month window)* |
| **XGBoost + weather** | lag-1, lag-12, month + prior-month weather |

---

## Pooled Results (2020–2025)

| Model | MAE | RMSE | R² | Within ±5 AQI | Correct AQI category |
|-------|-----|------|----|---------------|----------------------|
| **XGBoost + 12 lags** | 4.00 | **5.21** | **0.54** | 70.8 % | 83.1 % |
| **XGBoost** | 4.12 | 5.39 | 0.51 | 68.9 % | 81.9 % |
| XGBoost + weather | 4.17 | 5.47 | 0.50 | 68.9 % | 80.8 % |
| Ridge | 4.30 | 5.68 | 0.46 | 70.0 % | 80.8 % |
| Random Forest | 4.38 | 5.76 | 0.44 | 66.7 % | 79.7 % |
| Seasonal naïve | 4.91 | 6.53 | 0.28 | 65.3 % | 78.3 % |
| Persistence (baseline) | 6.03 | 7.68 | 0.01 | 51.9 % | 72.5 % |

<img width="2400" height="630" alt="fig_headline_metrics" src="https://github.com/user-attachments/assets/84adc8d0-6177-45e8-9f31-cc4c068403d2" />


*Lower is better for RMSE / MAE; higher is better for R².*

---

## Which Model to Call “Final”

**Recommended final model: XGBoost (lag-1, lag-12, month).**

Reasons:

- It is the repository’s existing recommended configuration.
- It is simple and transparent.
- It ranks among the top three models.
- “XGBoost + 12 lags” is nominally best, but the 95 % confidence interval on its RMSE advantage versus plain XGBoost is **−0.43 to +0.11**, which includes zero. Selecting it solely because it scored highest on this particular test set would be data-driven model selection on the test results.

The 12-lag variant can be described as a *promising extension*.

---

## Model-to-Model Comparisons

| Comparison | RMSE difference | 95 % interval | Interpretation |
|------------|-----------------|---------------|----------------|
| Random Forest vs XGBoost | +0.37 | +0.20 to +0.55 | Random Forest is significantly worse |
| Ridge vs XGBoost | — | −0.07 to +0.62 | Not distinguishable; added value of non-linearity is small |
| XGBoost + weather vs XGBoost | +0.08 | not significant | Prior-month weather does not help |
| XGBoost + 12 lags vs XGBoost | — | −0.43 to +0.11 | Edge is not statistically reliable |

**CNN note.** XGBoost with 12 lags produces a mean RMSE of ~5.19, essentially matching the repository CNN (~5.26). The benefit appears to come from the 12-month history itself rather than from convolutional structure.

---

## RMSE by Test Year

<img width="1350" height="675" alt="fig_rmse_by_year" src="https://github.com/user-attachments/assets/d3a69649-11a9-42cb-82f7-9f5cb99b02fe" />


All models improve over persistence in every year. The relative ranking of the top models is stable across the COVID year and the post-COVID period.

---

## Limitations

- Effective sample size is modest (~72 independent months after accounting for within-month correlation).
- No hyper-parameter tuning was performed.
- 2020 is an anomalous year; results excluding it are essentially unchanged, but the year should still be flagged.
- These figures constitute research evidence, not an operational forecast system.

---

## Reproducibility

All numbers above are produced by the frozen script:

```bash
python final_evaluation.py --root /path/to/Air-Pollution --out final_results
```

Key artefacts written by the script:

- `rolling_predictions.csv` – every out-of-sample prediction
- `summary_overall.csv`, `summary_by_year.csv`, …
- `bootstrap_differences.csv` – month-block bootstrap intervals
- `run_manifest.json` – exact configuration used
