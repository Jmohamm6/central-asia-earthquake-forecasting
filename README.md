# Forcasing Magnitude and in Depth of Earthquakes using evidence from three Central Asian Countries with the most Earthquake 

Time-series forecasting study of earthquake frequency, magnitude, and depth in Central Asia using a U.S. Geological Survey-derived earthquake dataset. The analysis focuses on the three countries with the highest recorded event frequency in the sample: Uzbekistan, Kyrgyzstan, and Tajikistan.

This repository is curated as a portfolio project for applied forecasting, spatial risk analysis, economics, urban planning, and investment/portfolio risk contexts.

## Project Question

Can historical seismic activity be used to compare forecasting models for monthly earthquake frequency, magnitude, and depth across the most active Central Asian countries in the dataset?

## Why This Matters

Earthquake risk affects infrastructure resilience, urban development, insurance exposure, sovereign and project finance risk, logistics planning, and long-horizon portfolio allocation. The project does not claim deterministic earthquake prediction. Instead, it demonstrates how noisy geophysical event data can be transformed into country-level monthly indicators and evaluated with transparent forecasting methods. The study employs a comparative appraoch to test and compare preformace of various models in predicting seismeic activities. 

## Repository Structure

```text
.
├── data/
│   └── raw/
│       └── Central-Asian-earthquake-dataset.csv
├── docs/
│   └── METHODS.md
├── notebooks/
│   └── central_asia_earthquake_forecasting.ipynb
├── reports/
│   └── figures/
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Methods

The notebook follows the following workflow:

- Clean and validate earthquake event records (e.g., data cleaning and outlier detection)
- Aggregate event data into monthly country-level targets (e.g., seasonality and null hypotheses) 
- Select the top three countries by earthquake frequency.
- Explore spatial distribution, magnitude, depth, and outlier behavior.
- Test stationarity and split data chronologically for evaluation.
- Compare statistical, machine learning, and deep learning forecasting approaches.
- Evaluate model performance with RMSE, MAE, and MAPE.
- Generate future forecasts from the best evaluated models.

Models considered include naive baselines, linear regression, ARIMA/Auto ARIMA, Random Forest, XGBoost where available, GARCH-style volatility diagnostics, and LSTM where TensorFlow is available.

## Key Data Facts

- Time span: 2019-01-01 to 2023-05-28
- Raw records: 5,290 earthquake observations
- Top countries by frequency:
  - Uzbekistan: 3,620 events
  - Kyrgyzstan: 1,021 events
  - Tajikistan: 448 events
- Magnitude range: 1.2 to 6.6
- Depth range: 0.0 to 391.0 km

## Example Outputs

Selected exploratory figures are stored in `reports/figures/`, including seismic activity over time, magnitude/depth distributions, correlation diagnostics, and depth-magnitude scatter plots.

![Seismic rate over time](reports/figures/seismic_rate_over_time.png)

## How To Run

1. Create and activate a Python environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```bash
jupyter lab notebooks/central_asia_earthquake_forecasting.ipynb
```

The notebook reads data from `data/raw/Central-Asian-earthquake-dataset.csv`.

## Portfolio Relevance

This project demonstrates:

- Time-series feature engineering from event-level data.
- Forecast model comparison under limited and noisy data.
- Spatial risk framing for planning and infrastructure decisions.
- Quantitative storytelling for nontechnical audiences.
- Reproducible notebook organization and model evaluation discipline.

## Limitations

Earthquake forecasting is scientifically difficult, and short historical samples limit predictive power. Results should be interpreted as exploratory model comparison and risk-indicator forecasting, not as operational earthquake prediction.

## Data Attribution

The dataset is described as Central Asian earthquake data derived from U.S. Geological Survey earthquake records. See `data/README.md` for source and use notes.
