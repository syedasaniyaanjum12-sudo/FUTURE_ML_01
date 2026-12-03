# Superstore Sales and Demand Forecasting

## 1. Project Overview

This project focuses on forecasting monthly sales using historical Superstore sales data and Machine Learning techniques.

The objective is to analyze historical sales patterns, build forecasting models, evaluate their performance, and predict future sales for business planning.

## 2. Dataset

- Dataset: Superstore Sales Dataset
- Source: [Kaggle – Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- Original records: 9,994 transactions
- Historical period: January 2014 – December 2017
- Forecasting observations: 48 monthly records
- Target variable: Monthly Sales

## 3. Data Preparation

The following preprocessing activities were performed:

- Checked and handled missing values.
- Checked duplicate records.
- Converted order dates into datetime format.
- Aggregated transaction-level sales into monthly sales.
- Created time-based features.

## 4. Exploratory Data Analysis

Explored sales distributions and monthly sales trends using visualizations.

## 5. Feature Engineering

Created the following forecasting features:

- Time index
- Month number
- Monthly sine feature
- Monthly cosine feature

These features help capture time trends and yearly seasonality.

## 6. Machine Learning Models

Two regression models were trained:

1. Linear Regression
2. Random Forest Regressor

The dataset was split chronologically:

- Training: January 2014 – December 2016 (36 months)
- Testing: January 2017 – December 2017 (12 months)

## 7. Model Evaluation

| Model | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| Linear Regression | 12,956.64 | 17,705.75 | 28.97% |
| Random Forest | 14,316.55 | 18,183.97 | 32.06% |

Linear Regression achieved lower errors across all three evaluation metrics and was selected for the final forecasting exercise.

## 8. Future Sales Forecast

The selected Linear Regression model was retrained using all 48 monthly observations.

It generated a six-month forecast for January–June 2018.

| Month | Predicted Sales |
|---|---:|
| January 2018 | 69,471.36 |
| February 2018 | 61,649.45 |
| March 2018 | 55,269.79 |
| April 2018 | 52,243.27 |
| May 2018 | 53,582.33 |
| June 2018 | 59,129.64 |

## 9. Business Insights

- Linear Regression performed better than Random Forest on the 2017 test period.
- The November 2017 actual sales peak was underestimated by both models.
- The forecast indicates a decline through April 2018, followed by a gradual recovery.
- Forecasts can support sales planning, inventory discussions, and resource allocation.

## 10. Project Limitations

- The dataset contains only 48 monthly observations after aggregation.
- The model uses time and seasonal features rather than product-level demand or external business factors.
- Forecasts are estimates and should not be treated as guaranteed sales.
- The forecast period is January–June 2018, based on historical data ending in December 2017.

## 11. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 12. Project Deliverables

- Exploratory data analysis
- Linear Regression forecasting model
- Random Forest comparison model
- Model evaluation metrics
- Actual vs predicted sales visualization
- Six-month sales forecast
- CSV result files
