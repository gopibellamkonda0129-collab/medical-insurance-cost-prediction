# Medical Insurance Cost Prediction

Regression models predicting medical insurance charges from demographic/lifestyle factors (Random Forest best R² ~0.86).

## Problem
Predict individual medical insurance charges from demographic and lifestyle factors and identify key cost drivers.

## Approach
Performed EDA and preprocessing (one-hot encoding), trained Baseline/Linear/Ridge/Random Forest regressors, and evaluated with MAE/RMSE/R² plus residual/actual-vs-predicted plots.

## Results (from executed run)
| model | MAE | RMSE | R2 |
| --- | --- | --- | --- |
| Random Forest | 2560.2267 | 4601.8182 | 0.8636 |
| Linear Regression | 4181.1945 | 5796.2847 | 0.7836 |
| Ridge Regression | 4193.5853 | 5800.4342 | 0.7833 |
| Baseline (mean) | 9593.3385 | 12465.6104 | -0.0009 |

> Metrics are from the executed notebook run saved in `portfolio/reports/model_metrics.csv`. See the executed notebook for full outputs.

## Repository structure
- `portfolio/` — reproducible project package
  - `notebooks/insurance_cost_prediction.ipynb` — source notebook
  - `notebooks/insurance_cost_prediction.executed.ipynb` — executed notebook with outputs
  - `reports/` — metrics, summaries, and figures
  - `docs/` — methodology, results, limitations, references, data dictionary
  - `README.md` — detailed portfolio documentation
  - `CONTRIBUTION_STATEMENT.md` — authorship statement
- `README.md` — this file
- `LICENSE` — MIT license

## How to run
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute insurance_cost_prediction.ipynb --output insurance_cost_prediction.executed.ipynb
```

## Data
Kaggle Medical Cost Personal Dataset (`insurance.csv`, 1,338 rows). Source/licensing noted in portfolio README; verify terms before redistribution.

## Notes / limitations
- This is an academic/portfolio project; see `portfolio/docs/limitations.md` for full limitations.
- Original local working materials were kept locally but are excluded from GitHub to keep the repo clean.

## Author
**Gopi Bellamkonda**
