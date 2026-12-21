# Beijing air-quality time-series analysis

This repository contains an executed notebook analyzing the Beijing Multi-Site Air-Quality dataset (2013–2017). It turns hourly station observations into daily station averages, then averages those values across stations to create a **city-wide daily PM2.5** series for the SARIMAX forecast. Other notebook sections explore hourly data and features; they are not predictors in this SARIMAX run.

## Committed notebook run

The notebook compares ARIMA(5,1,0) with SARIMAX(1,1,1)(1,1,1,m), selecting among seasonal periods 7, 12, 24, and 30 by AIC. The saved run selects **period 30** (AIC 12,099.05). Its chronological test set is 2016-05-12 through 2017-02-28 (293 days), following 1,168 training days.

| Model | MAE (µg/m³) | RMSE (µg/m³) | R² | MAPE |
|---|---:|---:|---:|---:|
| SARIMAX(1,1,1)(1,1,1,30) | 49.70 | 72.51 | -0.077 | 120.91% |

These are the **committed notebook output values**, not a fresh rerun. They do not support an improvement claim; the negative R² indicates worse performance than a test-set-mean prediction by that metric. MAPE is sensitive to low observed PM2.5. The figure below is the forecast plot saved in the notebook output; its plotted period and displayed MAE, RMSE, and R² correspond to this run. MAPE is reported in the table because the plot does not display it.

![Saved notebook forecast: period-30 SARIMAX, training and test comparison, and residuals](forecast-period-30.png)

The forecast is a univariate long-horizon comparison and omits meteorological regressors. The tested seasonal periods and one chronological split do not establish out-of-sample generalizability or operational forecast skill. Re-running the notebook requires the dataset at the path expected by its loading cell and its Python dependencies; outputs shown here are the committed saved run.

## Dataset and files

- Dataset: [Beijing Multi-Site Air-Quality Data on OpenML](https://www.openml.org/d/42933), hourly observations from 12 Beijing stations, 2013-03-01 to 2017-02-28.
- `ML2_WK3_Assgnmnt.ipynb`: data exploration, preprocessing, daily aggregation, feature engineering, time-series modeling, and saved outputs.
- `forecast-period-30.png`: exported from the executed notebook's saved forecast output.
