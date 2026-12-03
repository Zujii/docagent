# Analysis versus the Persistence Baseline

**Baseline definition:** next month’s median daily AQI is simply this month’s value (persistence).

---

## Overall Improvement

| Metric | Persistence | XGBoost | Absolute change | Relative change |
|--------|-------------|---------|-----------------|-----------------|
| **RMSE** | 7.68 | 5.39 | −2.29 | **−30 %** |
| **MAE** | 6.03 | 4.12 | −1.91 | **−32 %** |
| **R²** | 0.01 | 0.51 | +0.50 | — |
| Within ±5 AQI | 51.9 % | 68.9 % | +17 pp | — |
| Correct AQI category | 72.5 % | 81.9 % | +9.4 pp | — |

**Statistical significance (month-block bootstrap)**  
RMSE difference = −2.29 (95 % CI −3.22 to −1.37).  
The interval excludes zero; XGBoost is better in **100 %** of the 5 000 bootstrap resamples.

---

## Consistency Across Years

XGBoost beats persistence in **all six** test years (2020–2025). Relative RMSE reductions range from **23 % to 35 %**.

| Year | Approx. RMSE reduction | Comment |
|------|------------------------|---------|
| 2021 | 22.9 % | Weakest year |
| 2024 | 34.6 % | Strongest year |
| Others | 25–33 % | Typical |

**Excluding the COVID year (2020)**  
Improvement remains **30.0 %**. The result is not driven by the anomalous pandemic year.

![RMSE by year](../attachments/fig_rmse_by_year.png)

---

## How Much of the Gain Is “Just Seasonality”?

Persistence is a deliberately weak baseline (R² ≈ 0, or −0.12 when 2020 is removed). It explains essentially none of the variation.

| Model | Approx. RMSE reduction vs persistence |
|-------|---------------------------------------|
| Seasonal naïve | ~15 % |
| Ridge (lag-1 + lag-12 + seasonal) | ~26 % |
| **XGBoost** | **~30 %** |

The additional four percentage points of XGBoost over Ridge are **not statistically significant**.  

**Honest summary claim:**  
Models that incorporate seasonal information beat persistence by roughly 30 %. XGBoost is the strongest of these models, but the practical difference among the top contenders is modest.

---

## Where the Model Helps Most and Least

### By borough

| Borough | RMSE reduction | Notes |
|---------|----------------|-------|
| Manhattan | ~40 % | Largest gain |
| Richmond (Staten Island) | ~39 % | |
| Bronx | ~35 % | |
| Queens | ~35 % | |
| **Brooklyn (Kings)** | **~12 %** | Markedly smaller; RMSE remains high (~7.6) and R² only ~0.33 |

Brooklyn’s weaker performance should be investigated (data quality, local emission patterns, or station coverage) before any operational deployment.

### By calendar month

Largest gains occur at **seasonal turning points**:

| Month | Persistence RMSE | XGBoost RMSE | Observation |
|-------|------------------|--------------|-------------|
| September | 11.5 | 6.4 | Strong improvement |
| January | 5.1 | 2.7 | Strong improvement |
| August | 7.7 | 4.9 | Strong improvement |
| **May** | 4.35 | 4.95 | XGBoost *worse* |
| June / March | — | 7.7 / 5.8 | Largest absolute errors |

Each calendar month contains only ~30 rows, so these patterns should be treated as **hints**, not firm findings.

---

## Interpreting the Accuracy Numbers

- **Category accuracy** improves only from 72.5 % → 81.9 %. Most months fall in the “Good” or “Moderate” EPA categories, so even persistence rarely lands in the wrong category.
- **“Within ±5 AQI”** (52 % → 69 %) is the more informative practical metric for a continuous monthly forecast.

---

## What the Results Do *Not* Show

- Roughly half the variance remains unexplained (R² = 0.51).
- A typical absolute error is still ~4 AQI points on a monthly level that usually sits between 30 and 60.
- The evaluation is research evidence under a frozen protocol; it is not a production forecast system.

---

## Bottom Line

XGBoost (lag-1, lag-12, month) reduces RMSE by approximately **30 %** relative to a pure persistence baseline. The improvement is statistically significant, consistent across years (including and excluding 2020), and largely attributable to the capture of seasonal structure. Further gains from additional lags or prior-month weather are small and not reliably distinguishable from zero.
