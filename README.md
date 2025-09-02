# Swiggy Delivery Time Prediction Analysis

This project is a comprehensive data science analysis aimed at predicting food delivery times for Swiggy. The goal is to understand the key factors that influence delivery duration and to build a machine learning model that provides accurate time estimates.

## Key Analysis & Features
* **Exploratory Data Analysis (EDA):** Visualized relationships between delivery time and factors like time of day, weather, and traffic.
* **Feature Engineering:** Created new features such as Haversine distance between the restaurant and customer, hour of the day, and day of the week to improve model performance.
* **Predictive Modeling:** Trained and evaluated both a baseline Linear Regression model and an advanced XGBoost Regressor model.
* **Model Interpretation:** Analyzed feature importances from the final model to identify the most significant predictors of delivery time.

## Key Findings
* The final **XGBoost model** achieved a **Mean Absolute Error (MAE) of approximately 2-3 minutes**, proving to be highly effective.
* The most important features for predicting delivery time were found to be **restaurant preparation time**, **distance**, and **traffic conditions**.

## Technologies Used
* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* Matplotlib & Seaborn
* Jupyter Notebook
