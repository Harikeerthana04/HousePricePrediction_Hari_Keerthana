# House Price Prediction

## Project Overview

This project predicts house prices using machine learning techniques. The Housing dataset was cleaned, preprocessed, and analyzed to identify factors affecting house prices. Linear Regression and Random Forest models were trained and evaluated to determine the best-performing model.

## Dataset

Dataset Name: Housing Prices Dataset

Source: Kaggle

File Used: `Housing.csv`

## Objectives

* Load and explore the housing dataset.
* Clean and preprocess the data.
* Train regression models to predict house prices.
* Compare model performances.
* Visualize trends and relationships in the data.
* Derive insights and recommendations.

## Technologies Used

* Python 3.x
* Jupyter Notebook
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

## Project Structure

```
HousePricePrediction_HariKeerthana/

├── analysis.ipynb
├── Housing.csv
├── summary.pdf
└── charts/
    ├── price_histogram.png
    ├── heatmap.png
    └── actual_vs_predicted.png
```

## Models Used

### Linear Regression

A basic regression model used for predicting house prices.

### Random Forest Regressor

An ensemble learning model that generally provides better prediction accuracy.

## Evaluation Metrics

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

## Visualizations

* Histogram of House Prices
* Correlation Heatmap
* Actual vs Predicted Price Scatter Plot

## Key Findings

Area, bathrooms, bedrooms, parking spaces, and air conditioning were among the most influential factors affecting house prices. The Random Forest model performed better than Linear Regression, producing more accurate predictions.

## Author

Hari Keerthana
