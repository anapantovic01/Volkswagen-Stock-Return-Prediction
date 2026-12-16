# Volkswagen Stock Return Prediction

## Overview

This project explores the application of machine learning methods in quantitative finance, focusing on the prediction of future stock returns of Volkswagen AG (VOW3.DE).

The main objective is to investigate whether historical stock returns, information from Volkswagen's supply chain and competitors, and selected macroeconomic and financial indicators provide predictive information about future stock price movements.

## Dataset

The analysis uses historical financial and macroeconomic data covering the period 2015–2024.

Data sources:

- Yahoo Finance
- Federal Reserve Economic Data (FRED)

The predictors include historical stock returns, lagged returns, rolling averages, rolling volatility, interest rates, inflation and selected market indicators.

## Methodology

Two predictive approaches are considered:

**Regression – predicting the magnitude of future returns:**

- Elastic Net
- Decision Tree Regressor
- XGBoost Regressor

**Classification – predicting the direction of future returns:**

- Logistic Regression
- Decision Tree Classifier
- XGBoost Classifier

The models are evaluated across five prediction horizons: 1, 5, 10, 15 and 20 trading days.

A rolling walk-forward evaluation approach is used to assess out-of-sample predictive performance while respecting the temporal structure of financial data.

## Key Findings

- None of the regression models outperformed the zero-return benchmark.
- Elastic Net achieved the best performance among the considered machine learning regression models.
- The Decision Tree Classifier achieved the highest balanced accuracy of approximately 58.8% at the 15-day prediction horizon.
- Classification showed some predictive potential at intermediate horizons, while short-term predictions remained close to random classification.

The results illustrate the challenges of financial return prediction and the importance of benchmark comparison, time series validation and cautious interpretation of predictive performance.

## Technologies

- Python
- Jupyter Notebook
- NumPy
- pandas
- XGBoost
- Matplotlib
- yfinance
- pandas-datareader

## Project Report

[Full project report with code, visualizations and results (in Serbian)](Volkswagen_Stock_Return_Analysis.html)

Download the HTML file and open it in a web browser to view the complete analysis.

## Authors

- Ana Pantović
- Marija Radovanović
- Marko Milinić

## Academic Context

This project was developed as part of the Statistical Software course at the Faculty of Mathematics, University of Belgrade.
