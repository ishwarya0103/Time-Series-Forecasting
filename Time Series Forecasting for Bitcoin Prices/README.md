# Bitcoin Price Prediction

This project aims to predict Bitcoin's closing price using various machine learning models, including ARIMA, XGBoost, and LSTM. The goal is to compare the performance of each model and determine which yields the best predictions for Bitcoin's volatile market.

## Project Overview

The project includes several stages:
- **Data Collection & Preprocessing:** Raw Bitcoin price data is collected and preprocessed.
- **Model Development:** Various models, including ARIMA, XGBoost, and LSTM, are applied to forecast Bitcoin prices.
- **Model Evaluation:** The performance of each model is evaluated using common metrics like MAE, MSE, RMSE, MAPE, and R².

## Models Used
1. **ARIMA (Auto-Regressive Integrated Moving Average)**
   - ARIMA is used for time-series forecasting based on past values, differencing, and past forecast errors. The ARIMA model helps in capturing the linear dependencies in the data.
   
2. **XGBoost (Extreme Gradient Boosting)**
   - XGBoost is a powerful tree-based model that handles non-linear relationships and is known for its high predictive power and performance.

3. **LSTM (Long Short-Term Memory)**
   - LSTM, a type of recurrent neural network (RNN), is utilized for its ability to capture long-term dependencies in sequential data, which is ideal for time-series forecasting like Bitcoin prices.

## Key Features
- **Data Preprocessing:** The dataset is cleaned, and missing values are handled. Features such as daily price variations (highs, lows) are extracted.
- **Evaluation Metrics:** The models are evaluated based on:
  - Mean Absolute Error (MAE)
  - Mean Squared Error (MSE)
  - Root Mean Squared Error (RMSE)
  - Mean Absolute Percentage Error (MAPE)
  - R-squared (\( R^2 \))

## Conclusion
This project explores the application of ARIMA, XGBoost, and LSTM for predicting Bitcoin prices. While LSTM delivered the best performance due to its ability to capture long-term dependencies, XGBoost also provided strong results by handling non-linear relationships. ARIMA, though effective for capturing linear trends, was less suitable for Bitcoin's high volatility


