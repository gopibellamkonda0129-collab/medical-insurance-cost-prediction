# Medical Insurance Cost Prediction

**Gopi Bellamkonda** · Academic data science portfolio project

Regression models predicting medical insurance charges from demographic and lifestyle factors.

## Overview

This project performs EDA and preprocessing on the medical cost dataset, compares baseline and regression models, and identifies the strongest predictor via a Random Forest feature-importance plot.

## Approach

- Encoded categorical features and explored relationships with insurance charges.
- Compared mean, Linear Regression, Ridge Regression, and Random Forest regressors.
- Evaluated MAE, RMSE, R², residuals, and actual-versus-predicted plots.

## Key results

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Random Forest | 2560.2267 | 4601.8182 | 0.8636 |
| Linear Regression | 4181.1945 | 5796.2847 | 0.7836 |
| Ridge Regression | 4193.5853 | 5800.4342 | 0.7833 |
| Baseline (mean) | 9593.3385 | 12465.6104 | -0.0009 |

Metrics are reproduced from `portfolio/reports/model_metrics.csv`; full outputs are in the executed notebook.

## Repository layout

- `README.md` — project overview and reproduction steps
- `.gitignore` — excludes local raw data, notes, and generated files
- `portfolio/` — complete reproducible project package
  - `notebooks/` — source and executed notebooks
  - `docs/` — methodology, results, limitations, and references
  - `reports/` — metrics, figures, and run summary
  - `requirements.txt` — pinned analysis dependencies

## Reproduce

```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute insurance_cost_prediction.ipynb --output insurance_cost_prediction.executed.ipynb
```

## Data

Kaggle Medical Cost Personal Dataset. The raw CSV is retained locally and is not present in the current committed tree.

## Notes

The dataset is small and observational; model performance should not be interpreted as a production pricing system. Original local working materials are preserved outside Git; the committed tree is intentionally limited to documentation and reproducible code.

## Author

**Gopi Bellamkonda**
