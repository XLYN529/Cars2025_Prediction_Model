# Problem Statement

## Goal
Predict the price of a car (USD) based on technical specifications such as engine capacity, horsepower, top speed, acceleration, and seating capacity.

## Type of Problem
Supervised regression (continuous price prediction).

## Success Metrics
- Primary: RMSE (Root Mean Squared Error) to minimize large price errors.
- Secondary: MAE (Mean Absolute Error, interpretable in $) and R² (goodness of fit).

## Constraints
- Dataset limited to ~1500 cars from 2025 model year.
- Missing values (~12 total) must be imputed or handled.

## Risks and Ethics
- Dataset may over-represent some car companies, biasing results.
- Price predictions may not generalize across regions (different taxes, supply/demand).
- Predictions should **not** be used for financial or legal decisions (e.g., loans, insurance).

## Out of Scope
- No causal inference (model does not prove relationships).
- Not a production-ready pricing system—educational/demonstration purposes only.
