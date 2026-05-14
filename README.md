# OPEC Basket Monthly Price Forecasting (ARIMA, R)

A full time-series analysis and forecasting project for monthly OPEC Basket crude oil prices using Box-Jenkins ARIMA methods in R. The workflow covers data cleaning, stationarity diagnostics, model identification, model comparison, residual checks, and out-of-sample forecasting with a 12-month holdout.

## Why This Topic
Algeria is an OPEC member, so OPEC Basket price movements are directly tied to export revenues, fiscal planning, and broader macroeconomic outcomes. That made this dataset both globally relevant and locally meaningful, and it is a good real-world case to practice rigorous time-series modeling.

## Project Highlights
- Monthly OPEC Basket series modeled as a time-indexed process.
- Stationarity assessment using ADF and KPSS tests.
- ARIMA candidate selection guided by ACF/PACF behavior and information criteria.
- Residual diagnostics with Ljung-Box tests, ACF, histogram, and Q-Q plot.
- Forecast evaluation using MAE, RMSE, and MAPE on a 12-month holdout.

## Data
- File: opec_basket_monthly.csv
- Frequency: monthly
- Format: semicolon-delimited; dates parsed as day-month-year.

## Repository Contents
- OPEC_Basket_Price_FINAL.ipynb: full analysis and modeling workflow.
- opec_basket_monthly.csv: raw monthly data used in the notebook.

## How to Run (R)
1. Open the notebook: OPEC_Basket_Price_FINAL.ipynb
2. Ensure packages are installed:
   - forecast
   - tseries
   - ggplot2
   - zoo
3. Run all cells in order.

## Outputs
- Visualizations of the price series, rolling statistics, and diagnostics.
- ARIMA model comparison table (AIC, AICc, BIC).
- Forecast plot with 95% prediction intervals and test-period comparison.
- Accuracy metrics (MAE, RMSE, MAPE).

## Key Takeaways
- The level series is non-stationary and requires differencing.
- ARIMA provides a transparent baseline and reasonable short-horizon forecasts.
- Large market shocks (2008, 2020) reduce forecast accuracy for univariate models.

## Limitations and Next Steps
This is a univariate baseline; it cannot incorporate external drivers like production levels, policy shifts, or geopolitical events. Future extensions could include seasonal ARIMA, intervention analysis, or models with exogenous variables.
