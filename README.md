# House Price Prediction

## Internship Project – Week 1

## Project Overview

This project focuses on predicting house prices using Machine Learning techniques. The objective is to analyze housing data, identify the factors that influence property prices, and develop predictive models capable of estimating house values based on property characteristics.

The project includes data exploration, preprocessing, visualization, model training, performance evaluation, and business insights.

---

## Dataset Information

**Dataset:** Housing Prices Dataset

The dataset contains information about residential properties, including:

* Area
* Bedrooms
* Bathrooms
* Stories
* Parking
* Air Conditioning
* Furnishing Status
* Main Road Access
* Basement Availability
* Preferred Area
* House Price (Target Variable)

---

## Project Workflow

### Task 1 – Data Loading & Exploration

* Loaded the dataset using Pandas
* Displayed the first 10 records
* Analyzed dataset dimensions and structure
* Identified features and target variable
* Checked for missing values

### Task 2 – Data Cleaning

* Verified data quality
* Checked for duplicate records
* Applied One-Hot Encoding to categorical variables
* Prepared the dataset for machine learning

### Task 3 – Model Building

* Split data into training and testing sets (80:20)
* Trained a Linear Regression model
* Trained a Random Forest Regressor
* Evaluated models using:

  * Mean Absolute Error (MAE)
  * Root Mean Squared Error (RMSE)
  * R² Score

### Task 4 – Data Visualization

Created visualizations including:

* House Price Distribution
* Correlation Heatmap
* Actual vs Predicted Price Comparison
* Feature Importance Analysis

### Task 5 – Insights & Summary

* Identified key price-driving features
* Compared model performance
* Generated business recommendations

---

## Technologies Used

Programming Language

• Python


Libraries & Frameworks

• Pandas

• NumPy

• Matplotlib

• Seaborn

• Scikit-learn


Development Environment

• Visual Studio Code (VS Code)


Notebook Environment

• Jupyter Notebook

---

## Key Findings

* Property area is the strongest predictor of house price.
* Bathrooms, parking facilities, and air conditioning significantly impact property value.
* Linear Regression achieved the best overall performance on this dataset.
* House prices show strong relationships with property size and amenities.

---

## Repository Structure

```text
HousePricePrediction_Anusha/

├── analysis.ipynb
├── Housing.csv
├── summary.pdf
└── charts/
    ├── price_distribution.png
    ├── correlation_heatmap.png
    ├── actual_vs_predicted.png
    └── feature_importance.png
```

---

## Conclusion

This project demonstrates how machine learning can be applied to real estate price prediction. The analysis provides valuable insights into the factors influencing housing prices and highlights the potential of data-driven decision-making in the real estate industry.

---

### Author

**Anusha Kummari**

Internship Project Submission – Week 1
