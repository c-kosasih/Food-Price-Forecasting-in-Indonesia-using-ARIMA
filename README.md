# 🍚 Food Price Forecasting in Indonesia using ARIMA
This project applies ARIMA time series modeling to predict food prices across all Indonesian provinces.
> The goal is to provide accurate forecasts that can support decision-making in agriculture, supply chain, and policy planning.

- Achieved strong accuracy with MAPE = 5.847%.
- Implemented walk-forward validation to simulate real-world forecasting and ensure robustness.
- Covers the full workflow: data preprocessing, EDA, ARIMA modeling, evaluation, and visualization.

📂 [Dataset Link](https://www.kaggle.com/competitions/comodity-price-prediction-penyisihan-arkavidia-9/data)

## ⚙️ Methodology
**1. 🧹 Data Preprocessing**
- Collected food price data across Indonesian provinces.
- Handled missing values and prepared data for time series modeling.

**2. 🔍 Exploratory Data Analysis (EDA)**
- Understanding the data distribution, checking for missing values, and visualizing price trends over time.
- Stationarity Test: Using the Augmented Dickey-Fuller (ADF) test to check if the time-series data is stationary.
  
**3. 🧠 Modeling with ARIMA**
- Building an ARIMA (Autoregressive Integrated Moving Average) model for each food commodity. The model parameters (p, d, q) are selected based on ACF and PACF analysis.

**4. 🎯 Validation**
- Applied walk-forward validation for realistic performance measurement.
- Calculated error metrics (MAPE) at each step.

**5. 📊 Evaluation**
- Achieved MAPE = 5.847%, indicating high forecasting accuracy.

## 👥 Contributors
- Clarissa Beatrice Kosasih
- William Darma Wijaya

### *🏆 This project was developed for Arkavidia 9.0 Datavidia Machine Learning Tournament. Please do not directly copy or redistribute the contents without proper credit or permission.*
