# Bike Rental Demand Prediction

Machine learning project to predict daily bike rental demand using Python.

## Dataset
- 731 days of bike-sharing data, 11 input features
- Features: season, month, weather, temperature, humidity, wind speed, working day

## What I did
- Data cleaning and EDA with Pandas, Matplotlib and Seaborn
- Trained 4 models: Linear Regression, Decision Tree, Random Forest, Gradient Boosting
- Compared models using MAE, RMSE and R2 score
- 5-fold cross-validation and GridSearchCV hyperparameter tuning
- Saved the final model with Joblib

## Results
- Best model: Gradient Boosting (R2 = 0.89, MAE about 463 rentals on test data)
- Temperature was the most important feature
- Rentals on clear-weather days were about 2.7x higher than on bad-weather days

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook
