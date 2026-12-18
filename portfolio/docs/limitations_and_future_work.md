# Limitations and Future Work

## Limitations
- **Data size/scope:** 1,338 rows and 6 predictors; lacks clinical, socioeconomic, and plan-design variables.
- **Single split:** Results based on one hold-out split; no k-fold cross-validation uncertainty estimates.
- **Heteroscedasticity/outliers:** High-cost cases produce larger residuals; linear assumptions are imperfect.
- **Association not causation:** Predictions reflect correlations in the dataset, not causal effects.
- **Generalizability:** Educational dataset; may not represent other populations/insurance systems.
- **Fairness/privacy:** `sex` and `region` are sensitive attributes; deployment would require fairness auditing and governance.

## Future work
- Cross-validation and hyperparameter tuning (e.g., GridSearchCV).
- Log-transform or Gamma/Tweedie regression for skewed charges.
- Gradient boosting (XGBoost/LightGBM) with careful validation.
- Uncertainty estimation (prediction intervals / conformal prediction).
- Fairness analysis across demographic groups.
- External validation on independent datasets.
