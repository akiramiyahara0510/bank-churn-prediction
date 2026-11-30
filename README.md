# bank-churn-prediction

# Bank Customer Churn Prediction

## Overview
Predict whether a bank customer will churn (leave) using machine learning.  
Achieved AUC 0.853 with Random Forest classifier.

## Dataset
- Source: [Kaggle - Bank Customer Churn](https://www.kaggle.com/datasets/shubhammeshram579/bank-customer-churn-prediction)
- 10,000 customers, 11 features

## Key Findings
- **Age** is the strongest predictor of churn (importance: 23%)
- Customers in **Germany** churn at ~32%, twice the rate of France/Spain
- Customers with **3-4 products** show dramatically higher churn rates
- **Inactive members** are significantly more likely to churn

## Models & Results
| Model | AUC |
|-------|-----|
| Logistic Regression | 0.775 |
| Random Forest | **0.853** |
| XGBoost | 0.829 |

## Tech Stack
- Python, pandas, scikit-learn, XGBoost, matplotlib, seaborn

## Files
- `Untitled.ipynb` : Full analysis notebook (EDA → preprocessing → modeling → insights)
