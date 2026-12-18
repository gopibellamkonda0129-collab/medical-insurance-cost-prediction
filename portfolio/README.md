# Predicting Medical Insurance Costs Using Machine Learning

## Project overview
This project builds and evaluates regression models to predict individual medical insurance charges from demographic and lifestyle variables. It is an academic portfolio reproduction/documentation project based on the materials in this folder.

## Research question
Can demographic and lifestyle factors (age, sex, BMI, number of children, smoking status, region) be used to predict medical insurance charges, and which factors are most associated with higher charges?

## Objectives
- Assess data quality and perform EDA.
- Train baseline and ML regression models.
- Evaluate with MAE, RMSE, and R².
- Interpret results and document limitations.

## Dataset
- **File:** `insurance.csv` (root project folder). Also `archive (20).zip`.
- **Size:** 1,338 rows × 7 columns.
- **Columns:** `age`, `sex`, `bmi`, `children`, `smoker`, `region`, `charges` (target).
- **Source (as noted in project materials):** Kaggle / "Medical Cost Personal Datasets" (mirichoi0218). Verify license/terms before redistribution.

## Methodology
- 80/20 train-test split (`random_state=42`).
- One-hot encoding for categorical features; numeric features passed through.
- Models: mean baseline, Linear Regression, Ridge Regression, Random Forest Regressor.
- Metrics: MAE, RMSE, R². Residual and actual-vs-predicted plots.

## Results (from executed run)
| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Random Forest | 2560.23 | 4601.82 | 0.8636 |
| Linear Regression | 4181.19 | 5796.28 | 0.7836 |
| Ridge Regression | 4193.59 | 5800.43 | 0.7833 |
| Baseline (mean) | 9593.34 | 12465.61 | -0.0009 |

*Results are from `portfolio/notebooks/insurance_cost_prediction.executed.ipynb` / `portfolio/reports/model_metrics.csv`.*

## Repository structure
- `insurance.csv` - original dataset
- `archive (20).zip` - original zip
- `Dataset.docx`, `Predicting Medical Insurance Costs using Machine Learning.docx`, `Review.docx` - original academic materials
- `portfolio/` - added portfolio package
  - `README.md`
  - `requirements.txt`
  - `CONTRIBUTION_STATEMENT.md`
  - `notebooks/` (source + executed notebook)
  - `reports/` (`model_metrics.csv`, `run_summary.json`, `figures/`)
  - `docs/` (research documentation)

## How to reproduce
```bash
python -m venv .venv
# Windows: .venv\Scriptsctivate
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute insurance_cost_prediction.ipynb --output insurance_cost_prediction.executed.ipynb
```

## Limitations
- Small educational dataset (1,338 rows); limited features.
- Associations are not causal.
- Single train/test split; no external validation.
- Potential heteroscedasticity for high-cost cases.

## Authorship / contribution
- **Original academic materials in folder:** proposal/review docs and dataset (preserved).
- **Portfolio implementation (2026-12-18):** notebook implementation, EDA/metrics/figures, and documentation by **Gopi Bellamkonda**. See `CONTRIBUTION_STATEMENT.md`.

## References
See `docs/references.md`.
