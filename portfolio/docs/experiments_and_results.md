# Experiments and Results

## Setup
- Data: `insurance.csv` (1,338 rows × 7 columns).
- Split: 80% train (1,070) / 20% test (268), random_state=42.
- Preprocessing: one-hot encoding for sex/smoker/region; passthrough numeric age/bmi/children.

## Models compared
1. Baseline (mean)
2. Linear Regression
3. Ridge Regression (alpha=1.0)
4. Random Forest Regressor (n_estimators=300, random_state=42)

## Metrics (test set, from executed run)

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Random Forest | 2560.23 | 4601.82 | 0.8636 |
| Linear Regression | 4181.19 | 5796.28 | 0.7836 |
| Ridge Regression | 4193.59 | 5800.43 | 0.7833 |
| Baseline (mean) | 9593.34 | 12465.61 | -0.0009 |

## Key observations
- All trained models beat the mean baseline by a large margin.
- Random Forest performed best (lowest MAE/RMSE, highest R²), indicating non-linear/interaction effects.
- Smoker status and age/BMI-related interactions dominate feature importance (see `reports/figures/rf_feature_importance.png`).
- Residual plot shows larger errors at high charge values, consistent with skewed target distribution.

## Artifacts
- `reports/model_metrics.csv`
- `reports/run_summary.json`
- `reports/figures/*.png`
- `notebooks/insurance_cost_prediction.executed.ipynb`
