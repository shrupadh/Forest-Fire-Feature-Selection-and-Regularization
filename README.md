# Forest-Fire-Feature-Selection-and-Regularization
Statistical regression analysis comparing linear regression, best subset, stepwise selection, Ridge, and Lasso using LOOCV on the Forest Fires dataset.

## Overview

This project compares statistical regression and model-selection methods using the **Forest Fires dataset**.

The response variable was transformed to **log(area + 1)**, and `month` was treated as a categorical predictor. Models were evaluated using **Leave-One-Out Cross-Validation (LOOCV)** and test MSE.

## Models

- Full Linear Regression
- Best Subset Selection
- Forward Stepwise Selection
- Backward Stepwise Selection
- Ridge Regression
- Lasso Regression

## Results

| Model | LOOCV Test MSE |
|---|---:|
| Full Linear Regression | 2.0658 |
| Best Subset | 1.9355 |
| Forward Stepwise | 1.9355 |
| Backward Stepwise | 1.9355 |
| Ridge | 1.9284 |
| **Lasso** | **1.9124** |

Best subset, forward, and backward selection selected the same predictors: **X, DMC, DC, temp, wind, and month**.

- **Best Ridge alpha:** 10,000
- **Best Lasso alpha:** 0.1

## Conclusion

**Lasso regression performed best**, producing the lowest LOOCV test MSE (**1.9124**) while shrinking most coefficients to zero.

## Model Comparison

![LOOCV Test MSE Comparison](Figures/model_mse_comparison.png)

## Tools

Python • pandas • NumPy • scikit-learn • statsmodels • Matplotlib • Seaborn
