Lasso, Ridge, and Polynomial Regression Practice

This repository contains a set of hands-on practice exercises covering Ridge Regression, Lasso Regression, and Polynomial Regression. Each task is designed to build intuition around model fitting, feature selection, multicollinearity, and bias-variance trade-offs.

📂 Datasets

The datasets are provided as CSV files (links included in the questions). Each dataset is tailored to demonstrate specific behaviors of Ridge, Lasso, and Polynomial models.

📝 Practice Tasks
1. Ridge with Strong Multicollinearity (2 features)

Dataset: x1, x2, y

Task: Fit RidgeCV with alphas = logspace(-3, 3, 50).

Report: best alpha, coefficients, intercept, R² (test), RMSE (test).

2. Ridge with 10 Moderately Collinear Features

Dataset: x1..x10, y

Task: Fit RidgeCV with alphas = logspace(-3, 3, 50).

Report: best alpha, coefficients, intercept, R² (test), RMSE (test).

3. Lasso on High-Dimensional Sparse Data (30 features)

Dataset: x1..x30, y

Task: Fit LassoCV (5-fold).

Report: best alpha, selected features (non-zero coefficients), R² (test), RMSE (test).

4. Lasso with Grouped/Overlapping Signals

Dataset: xA, xB, xC, xD, xE, y

Task: Fit LassoCV (5-fold).

Report: alpha, coefficients, intercept, R² (test), RMSE (test).

Goal: Observe how Lasso tends to pick one variable from correlated pairs (xA/xB, xC/xD).

5. Quadratic Model vs Linear Baseline

Dataset: x, y

Tasks:

Fit a linear model (y ~ x), record test R² and RMSE.

Fit a polynomial model (degree=2, y ~ x + x²), record coefficients and test metrics.

Predict y at x = 1.5 using the polynomial model.

🚀 How to Use

Clone this repo and install dependencies:

pip install pandas numpy scikit-learn matplotlib


Download the datasets (links above).

Run the provided scripts or notebooks for each question.

🎯 Learning Outcomes

Understand how Ridge handles multicollinearity.

See how Lasso performs feature selection by zeroing out coefficients.

Compare linear vs polynomial regression performance.

Practice evaluating models using R² and RMSE.