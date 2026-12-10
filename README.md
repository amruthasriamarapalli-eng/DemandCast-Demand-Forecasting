# DemandCast – Demand Forecasting & Inventory Intelligence

## Project Overview

DemandCast is an AI-powered retail demand forecasting system designed to analyze historical sales data, identify demand patterns, and predict future product demand.

The project uses Machine Learning techniques to support better inventory planning, reduce overstocking, prevent product shortages, and improve data-driven business decisions.

## Objectives

- Analyze historical supermarket sales data.
- Identify daily and product-category-wise demand patterns.
- Perform data preprocessing and feature engineering.
- Build a Machine Learning model for demand forecasting.
- Evaluate model performance against a baseline.
- Develop an interactive dashboard for demand analysis and predictions.

## Dataset

**Dataset:** Supermarket Sales Dataset  
**Source:** Kaggle  
**Original Records:** 1,000  
**Original Features:** 17  
**Period:** January – March 2019  
**Target Variable:** Quantity

Transaction-level records are aggregated into daily demand for each product category.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Random Forest Regressor
- Gradio

## Project Workflow

1. Dataset collection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Daily demand aggregation
5. Feature engineering
6. Model training
7. Model evaluation
8. Interactive Gradio dashboard

## Machine Learning Approach

The project uses a Random Forest Regressor to learn demand patterns from historical data.

Important features include:
- Lag_1
- Lag_7
- Rolling_Mean_7
- Day
- Month
- DayOfWeek

A chronological train-test split is used to preserve the time order of the data.

## Model Evaluation

Initial experimental results:

| Metric | Random Forest |
|---|---:|
| MAE | 7.0087 |
| RMSE | 8.6760 |
| R² Score | -0.0889 |

Previous-day baseline:

| Metric | Baseline |
|---|---:|
| MAE | 8.5278 |
| RMSE | 11.3835 |
| R² Score | -0.8745 |

The Random Forest model achieved lower MAE and RMSE than the previous-day baseline in this experiment. The negative R² score indicates that further model improvement is required.

## Interactive Dashboard

The Gradio dashboard provides:

- Product category selection
- Demand KPI cards
- Daily demand trend visualization
- Product-category demand comparison
- Actual vs. predicted demand chart
- Prediction results table

## Future Enhancements

- LSTM-based demand forecasting
- Temporal Fusion Transformers
- Multi-horizon forecasting
- SHAP-based model explainability
- Inventory optimization
- Real-time dashboard deployment

## Project Outcome

DemandCast demonstrates an end-to-end Machine Learning workflow for retail demand analysis and forecasting, from data preprocessing to model evaluation and interactive visualization.

## Disclaimer

This project is an educational AI internship prototype. Predictions are experimental and should not be treated as guaranteed business forecasts.

## Author
A.Amrutha Sri
AI Internship Project – Glowlogics
