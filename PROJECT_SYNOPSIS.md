# PROJECT SYNOPSIS

## Title
**Bitcoin Price Prediction using LSTM Neural Networks: A Study on Random Variables in Cryptocurrency**

---

## Executive Summary
This project applies Long Short-Term Memory (LSTM) neural networks to analyze and predict Bitcoin cryptocurrency prices by treating price movements as a random variable. The study utilizes historical Bitcoin-USD exchange data spanning from September 2014 to the present, encompassing 2,748 trading days with features including Open, High, Low, Close, and Volume data.

---

## Objective
The primary objectives of this project are:
1. To understand the stochastic (random) nature of cryptocurrency price movements
2. To develop a machine learning model capable of predicting future Bitcoin prices
3. To analyze temporal dependencies in cryptocurrency data using deep learning
4. To evaluate model performance on financial time-series data
5. To create a comprehensive visualization dashboard of cryptocurrency market metrics

---

## Problem Statement
Bitcoin and other cryptocurrencies exhibit high volatility and complexity in their price movements. Traditional statistical models often fail to capture the non-linear patterns and temporal dependencies inherent in cryptocurrency markets. This project addresses the challenge of predicting Bitcoin prices by leveraging LSTM neural networks, which are specifically designed to learn from sequential data and long-term dependencies.

---

## Methodology

### Data Source
- **Dataset**: BTC-USD Historical Price Data
- **Time Period**: September 17, 2014 - Present
- **Total Records**: 2,748 trading days
- **Features**: Date, Open, High, Low, Close, Adjusted Close, Volume
- **Data Cleaning**: Applied preprocessing to remove missing values and normalize features

### Approach
1. **Data Preprocessing**: Normalization and feature scaling using Min-Max scaling
2. **Feature Engineering**: Creating sequences for LSTM input (lag features, moving averages)
3. **Model Architecture**: LSTM-based sequential neural network with multiple layers
4. **Training Strategy**: Time-series cross-validation with train-test split
5. **Evaluation Metrics**: MAE, RMSE, R² Score for regression performance

### Random Variable Analysis
The project treats Bitcoin price as a random variable influenced by:
- **Exogenous factors**: Market sentiment, regulatory news, macroeconomic conditions
- **Endogenous factors**: Historical price patterns, trading volume, volatility clustering
- **Temporal dependencies**: Auto-correlation and ARIMA-like patterns

---

## Key Features of the Project

### 1. Dashboard Analytics
- Total Trading Volume: 41 Trillion USD
- Highest Bitcoin Price: $68,790
- Current Price Range: $171.51 - $67,570
- Volume trends across years (2015-2021)
- Quarterly performance metrics
- Price trend visualization with moving averages

### 2. Machine Learning Model
- **Algorithm**: Long Short-Term Memory (LSTM) Neural Network
- **Framework**: TensorFlow/Keras
- **Architecture**: 
  - Input layer with time-series sequences
  - Multiple LSTM layers with dropout for regularization
  - Dense output layer for price prediction
  - ReLU activation functions

### 3. Statistical Analysis
- Distribution analysis of returns and prices
- Volatility calculation and clustering
- Autocorrelation analysis
- Stationarity testing (ADF Test)

---

## Expected Outcomes
1. A trained LSTM model capable of predicting short-term Bitcoin price movements
2. Performance metrics demonstrating model accuracy
3. Identification of key patterns in cryptocurrency data
4. Insights into the random nature of price movements
5. Recommendations for model improvement and future work

---

## Technical Stack
- **Language**: Python 3.x
- **Libraries**: 
  - TensorFlow/Keras (Deep Learning)
  - Pandas & NumPy (Data Processing)
  - Scikit-learn (Preprocessing & Metrics)
  - Matplotlib & Seaborn (Visualization)
  - Statsmodels (Time-series Analysis)
- **Tools**: Jupyter Notebook, Power BI/Tableau (Dashboard)

---

## Project Structure
```
cryptocurrency-lstm-project/
├── data/
│   └── BTC-USD_cleaned.csv
├── notebooks/
│   └── lstm_model_training.ipynb
├── models/
│   └── lstm_model.h5
├── visualizations/
│   ├── dashboard.png
│   ├── price_trends.png
│   └── model_performance.png
├── reports/
│   ├── PROJECT_SYNOPSIS.md
│   ├── PROJECT_REPORT.md
│   └── results_summary.csv
└── README.md
```

---

## Limitations & Future Scope
### Limitations:
- Model trained on historical data; market conditions may change
- Cryptocurrency markets influenced by unpredictable external events
- Limited by computational resources for real-time predictions
- Data dependent on selected timeframe

### Future Improvements:
- Ensemble methods combining LSTM with other algorithms
- Integration of sentiment analysis from news/social media
- Multi-step ahead forecasting
- Real-time prediction API deployment
- Analysis of multiple cryptocurrencies simultaneously

---

## Conclusion
This project demonstrates the application of advanced deep learning techniques to financial time-series forecasting. By treating cryptocurrency prices as random variables and using LSTM networks to capture temporal dependencies, we provide a foundation for understanding and predicting market behavior. The comprehensive dashboard and detailed analysis offer insights into cryptocurrency market dynamics that are valuable for traders, analysts, and researchers.

---

**Project Completion Date**: May 2026  
**Institution/Author**: Data Science & AI Analysis  
**Supervisor/Mentor**: [Optional]
