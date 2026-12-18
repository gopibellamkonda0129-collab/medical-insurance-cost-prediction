# Methodology

## Data
- Source file: `../insurance.csv` (1,338 rows, 7 columns).
- Target: `charges` (continuous).
- Features: age, sex, bmi, children, smoker, region.

## Preprocessing
- Verified no missing values/duplicates handling needed (none found).
- One-hot encoded categorical variables (`sex`, `smoker`, `region`, drop-first).
- Numeric features passed through.
- Train/test split: 80/20, random_state=42.

## Models
- DummyRegressor(mean) baseline.
- Linear Regression (OLS).
- Ridge Regression (L2, alpha=1.0).
- Random Forest Regressor (300 trees, random_state=42).

## Evaluation
- MAE, RMSE, R² on held-out test data.
- Actual-vs-predicted and residual plots.
- Random Forest feature importances (associational).

## Reproducibility
- Fixed random seed (42).
- Dependencies listed in `portfolio/requirements.txt`.
- Executed notebook saved as `insurance_cost_prediction.executed.ipynb`.
