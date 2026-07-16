# Methods

## Study Design

The study converts event-level earthquake records into monthly country-level time series. The primary targets are:

- Monthly earthquake frequency, measured as event counts.
- Average monthly magnitude.
- Maximum monthly magnitude.
- Average monthly depth.

The analysis focuses on the top three countries by recorded event frequency so that each modeled series has enough observations for meaningful comparison.

## Data Preparation

The workflow:

- Combines date and time fields into a timestamp.
- Converts latitude, longitude, depth, and magnitude into numeric fields.
- Removes or diagnoses missing and invalid values.
- Creates monthly aggregation windows.
- Produces derived variables such as log depth and capped values for diagnostic comparison.

## Model Families

The notebook compares several forecasting approaches:

- Baseline models: naive and simple trend-based forecasts.
- Statistical models: ARIMA and Auto ARIMA when available.
- Machine learning models: Random Forest and XGBoost when available.
- Volatility diagnostics: GARCH-style modeling on ARIMA residuals.
- Deep learning: LSTM when TensorFlow is installed.

## Evaluation

Models are evaluated on chronological train/test splits to avoid look-ahead bias. Metrics include:

- RMSE for scale-sensitive forecast error.
- MAE for average absolute forecast miss.
- MAPE for percentage error where the target supports it.

The best evaluated model for each country-target pair is used to generate future monthly forecasts.

## Scientific Caveat

The project is designed as comparative forecasting research, not deterministic earthquake prediction. The appropriate interpretation is risk-indicator modeling under uncertainty.
