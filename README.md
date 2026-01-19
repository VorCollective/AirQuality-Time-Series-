# Title: Air Quality Forecasting using Time Series Machine Learning Models

**Course:** Machine Learning 2 – Week 3 Assignment  
**Dataset:** Beijing Multi-Site Air-Quality Data (2013–2017)  
**Objective:** The objective of this project assignment is to develop a machine learning model that predicts future air quality levels based on historical air quality data and relevant environmental factors. Students will gain practical experience in time series analysis, feature engineering, model selection, and evaluation for air quality forecasting.

## Project Overview

This project analyzes hourly air quality data from **12 monitoring stations** in Beijing (March 2013 – February 2017) to:

- Clean and preprocess the multi-station time series
- Aggregate to city-wide **daily average PM2.5**
- Perform exploratory data analysis
- Engineer time-based, cyclical, lagged, rolling, and domain-specific features
- Build and compare univariate time series forecasting models (ARIMA and SARIMAX)
- Evaluate performance with emphasis on seasonality capture and extreme pollution events

Primary focus: **city-wide daily PM2.5 forecasting** using statistical time series methods.

## Dataset

- **Source**: Kaggle – Beijing Multi-Site Air-Quality Data
- **Time period**: 2013-03-01 to 2017-02-28
- **Frequency**: Hourly
- **Stations**: 12 (Aotizhongxin, Changping, Dingling, Dongsi, Guanyuan, Gucheng, Huairou, Nongzhanguan, Shunyi, Tiantan, Wanliu, Wanshouxigong)
- **Variables**:
  - Pollutants: PM2.5 (target), PM10, SO2, NO2, CO, O3
  - Meteorology: TEMP, PRES, DEWP, RAIN, wd (wind direction), WSPM (wind speed)
  - Time: year, month, day, hour
- **Challenges**: Significant missing values (~10–30% in some columns), outliers, strong seasonality

## Key Steps in the Notebook

1. **Data Loading & EDA**
   - Load ARFF format → Pandas DataFrame
   - Missing value analysis, data types, summary statistics

2. **Preprocessing**
   - Create proper datetime index
   - Outlier detection (basic Z-score – mainly illustrative)
   - Multi-level missing value imputation (station-wise forward-fill + median fallback)
   - Daily aggregation (mean for most variables, mode for wind direction, sum for rain)

3. **Feature Engineering** (for potential ML models)
   - Time decomposition: hour, month, dayofweek, season, weekend, heating season
   - Cyclical encoding: sin/cos for hour and month
   - Pollution ratios & AQI categories
   - Weather-derived features: cold days, dewpoint difference, calm wind, stagnation, rain indicators
   - Lagged features (1–24 hours) and rolling statistics (24h mean/max)
   - One-hot encoding of stations

4. **Time Series Modeling** (main focus – city-wide daily PM2.5)
   - Stationarity test (ADF)
   - Train/test split: ~80/20 time-based
   - ARIMA(5,1,0) baseline
   - SARIMAX with weekly seasonality (best: (1,1,1)(1,1,1,7))
   - Model selection via AIC across seasonal periods (7, 12, 24, 30)

5. **Evaluation & Visualization**
   - Metrics: MAE, RMSE, R², MAPE
   - Plots: actual vs forecast, zoomed test period, residuals with confidence bands

## Results Summary (Typical Values from Final Run)

| Model                          | MAE (µg/m³) | RMSE (µg/m³) | R²   | MAPE (%) |
|--------------------------------|-------------|--------------|------|----------|
| ARIMA(5,1,0)                   | ~19–21      | ~27–29       | ~0.48–0.52 | ~48–52 |
| SARIMAX(1,1,1)(1,1,1,7)        | **~15–16**  | **~21–23**   | **~0.67–0.71** | **~35–38** |

→ Weekly seasonality modeling significantly improves performance.

## Files in Repository
Code: ML2_WK3_Assgnmnt.ipynb      
**Dataset Link:** (https://www.openml.org/d/42933)             
README.md                   
