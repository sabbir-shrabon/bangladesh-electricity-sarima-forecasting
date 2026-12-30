# Bangladesh Electricity Generation Forecasting — SARIMA

Forecasting Bangladesh's **daily peak electricity generation** from ten years of
PGCB data, using SARIMA time-series models with weekly seasonality.

![Actual vs Forecast — last 30 days](figures/fig02_cell30.png)

## Data

- Source: PGCB hourly generation/demand data ([`PGCB_date_power_demand.xlsx`](PGCB_date_power_demand.xlsx), included in this repo)
- Coverage: 19 Apr 2015 – 17 Jun 2025
- Size: 92,650 hourly records × 15 columns (generation, demand, load shedding,
  fuel mix, and imports from India/Nepal)
- Target: `generation_mw`, resampled to a **daily peak (max)** series of 3,713 days

## Method

1. **Cleaning** — found and removed an impossible outlier (64,526,500 MW on
   2023-01-15); cleaned daily peak range is 5,413–16,603 MW. Interpolated 21
   missing days (Jan–Feb 2017).
2. **Stationarity** — ADF test on levels: p = 0.184 (non-stationary);
   after first differencing: p < 0.001 (stationary), so d = 1.
3. **Split** — chronological: 3,683 train days, last 30 days as test.
4. **Baseline** — seasonal naive (same weekday last week, shift 7).
5. **Models** — SARIMA grid search with weekly seasonality (s = 7),
   compared by AIC, MAE and RMSE; residual diagnostics with Ljung–Box,
   Q–Q plot and correlogram.

## Results (30-day test)

| Model | MAE (MW) | RMSE (MW) | AIC |
|---|---:|---:|---:|
| Seasonal naive baseline | 1,138.73 | 1,371.12 | — |
| SARIMA(1,1,1)(1,1,1,7) | 778.96 | 963.20 | 56,178.8 |
| SARIMA(1,1,2)(2,1,1,7) — best MAE | **697.18** | 810.52 | 56,378.3 |
| SARIMA(2,1,1)(2,1,1,7) — best AIC | 768.17 | 953.86 | **56,042.6** |

Note: the best-MAE configuration showed a convergence warning during fitting,
so the best-AIC model is the more defensible choice; both are reported honestly.

![Next 14 days forecast](figures/fig04_cell33.png)

## Figures

All plots from the notebook are in [`figures/`](figures/): the cleaned daily
peak series, differenced series, ACF/PACF, actual-vs-forecast, residual
diagnostics, and the 14-day forecast with 95% confidence intervals.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook sarima.ipynb
```

The dataset `PGCB_date_power_demand.xlsx` is included in this repo, next to
the notebook; update the file path in the data-loading cell to point to it
(it currently points to a Google Colab path).

## Next steps

- SARIMAX with exogenous variables (temperature, fuel mix, imports)
- Hybrid SARIMA–LSTM comparison
- Monthly-peak modelling for annual seasonality

## Author

**Md Sabbir Hassan** — Statistics student, Shahjalal University of Science and
Technology (SUST), Sylhet.
[LinkedIn](https://www.linkedin.com/in/md-sabbir-hassan-51b708452/) ·
[GitHub](https://github.com/sabbir-shrabon)
