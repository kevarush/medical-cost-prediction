# Medical Cost Prediction Using Machine Learning

## Project Overview
Healthcare costs can vary significantly based on patient characteristics. This project aims to predict individual medical insurance costs using machine learning models and identify the key factors driving these costs.

## Objective
- Predict medical insurance charges using patient data
- Identify the most influential variables impacting cost
- Compare multiple regression models for performance

## Dataset
- Source: Kaggle Medical Cost Dataset
- Features include: age, BMI, smoking status, region, number of children

## Data Processing
- No missing values detected
- Categorical variables encoded using one-hot encoding
- Feature engineering:
  - BMI × Smoker interaction
  - Age squared (to capture non-linear effects)

## Exploratory Data Analysis
- Insurance charges are right-skewed
- Smokers have significantly higher costs
- BMI and age show positive relationships with charges

## Models Used
- Linear Regression
- Ridge Regression
- Lasso Regression

## Model Performance
| Model  | RMSE | MAE | R² |
|--------|------|-----|----|
| Linear | XXXX | XXXX | XXXX |
| Ridge  | XXXX | XXXX | XXXX |
| Lasso  | XXXX | XXXX | XXXX |

Ridge regression provided the best balance of accuracy and stability.

## Key Insights
- Smoking status is the strongest predictor of medical costs
- Higher BMI significantly increases costs, especially for smokers
- Age has a non-linear relationship with cost

## Tools & Technologies
- Python
- Pandas, NumPy
- Seaborn, Matplotlib
- Scikit-learn

## Conclusion
This project demonstrates how machine learning can be used to predict healthcare costs and uncover key drivers, which can support decision-making in insurance pricing and risk assessment.
