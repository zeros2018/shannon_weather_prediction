Weather Forecasting with Hybrid Time Series & Neural Networks

Case Study: Shannon Airport, Ireland










📌 Overview

This project is a master’s thesis–level data analytics study focused on weather forecasting for airport operations, using Shannon Airport (Ireland) as a real-world case study.

The project develops and evaluates hybrid forecasting models that combine:

Statistical time series models (ARIMA / SARIMA)

Recurrent Neural Networks (LSTM)

The objective is to improve short-term forecasts of critical meteorological variables relevant to aviation safety and operational planning.

🎯 Business & Research Objectives

Improve weather prediction accuracy for airport operations

Compare traditional statistical models vs deep learning models

Design hybrid models (sequential & parallel) for time series forecasting

Evaluate models using RMSE, MAE and R²

Provide practical insights for aviation decision-making

📂 Dataset

Source: Met Éireann (data.gov.ie)

Type: Hourly meteorological observations

Period: Last 3 years (filtered for realistic operational use)

License: CC BY 4.0

Key Variables

Visibility (vis)

Wind speed (wdsp)

Wind direction (encoded as sin / cos)

Rainfall (rain)

Temperature (temp)

Humidity, pressure and cloud indicators

🔍 Exploratory Data Analysis (EDA)

Time series decomposition and trend analysis

ACF / PACF analysis for seasonality detection

Outlier detection using IQR (retained as real weather events)

Circular transformation of wind direction

Correlation and hypothesis-driven analysis

Key insight:
Only temperature shows strong hourly seasonality → SARIMA applied; other variables modeled with ARIMA.

🧠 Modeling Approach
Models Implemented

ARIMA / SARIMA (baseline statistical models)

LSTM neural network

Hybrid Sequential Model
(ARIMA → LSTM on residuals)

Hybrid Parallel Model
(statistical features + raw variables as NN inputs)

Hyperparameter Tuning

Grid search on:

Window size

Epochs

Batch size

Optimizer

📊 Evaluation

Models are evaluated using:

RMSE

MAE

R² Score

Results show that hybrid models outperform standalone statistical and neural models, especially for complex and noisy variables such as rainfall and visibility.

🛠️ Tech Stack

Python

Pandas, NumPy

Matplotlib, Seaborn

Statsmodels (ARIMA / SARIMA)

TensorFlow / Keras (LSTM)

Scikit-learn

Jupyter Notebook

🚀 Practical Impact

This project demonstrates how data-driven hybrid models can support:

Flight planning

Runway selection

Safety risk assessment

Operational readiness at airports

👤 Author

Erwin Plaza Copajira
MSc Data Analytics
Data Analyst | Junior Data Scientist
📍 Ireland
