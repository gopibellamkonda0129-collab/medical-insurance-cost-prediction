# Theoretical Foundations

## Linear Regression
Linear regression estimates coefficients minimizing residual sum of squares:
$$\hat{y}=\beta_0 + \sum_{j=1}^{p}\beta_j x_j, \quad \hat\beta = \arg\min_\beta \|y-X\beta\|_2^2$$
**Assumptions (for inference):** linearity, independent errors, homoscedasticity, approximate normality of residuals. **Limitations:** sensitive to outliers, cannot capture complex interactions unless engineered.

## Ridge Regression
Ridge adds L2 penalty:
$$\hat\beta = \arg\min_\beta (\|y-X\beta\|_2^2 + \alpha\|\beta\|_2^2)$$
This shrinks coefficients, reducing variance/overfitting when features are correlated. Alpha controls strength.

## Random Forest Regression
An ensemble of decision trees built on bootstrap samples; each split considers a random feature subset. Prediction is the average of trees:
$$\hat{f}(x)=\frac{1}{B}\sum_{b=1}^{B} T_b(x)$$
**Advantages:** handles non-linearity/interactions, robust to scaling, provides feature importance. **Limitations:** less interpretable, can extrapolate poorly outside training range, importance can be biased for correlated features.

## Evaluation Metrics
- **MAE** = mean absolute error; robust and in original units.
- **RMSE** = root mean squared error; penalises large errors.
- **R²** = 1 - SS_res/SS_tot; proportion of variance explained (baseline-dependent).

## Why these methods
The dataset is small, tabular, and mixed-type. Linear/Ridge provide interpretable baselines; Random Forest tests non-linear interactions (notably smoker × BMI) without heavy tuning.
