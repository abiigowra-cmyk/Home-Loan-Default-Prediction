# Home Loan Default Prediction

## Project Overview
This project focuses on predicting the likelihood of home loan default using Machine Learning techniques. The objective is to help financial institutions identify potential high-risk loan applicants and support better lending decisions.

## Business Objective
- Analyze applicant financial and credit-related information.
- Identify key factors associated with loan default.
- Build predictive models to estimate default risk.
- Provide insights to support risk assessment and lending decisions.

## Dataset
The project uses the Home Credit dataset, including:
- application_train.csv
- bureau.csv
- bureau_balance.csv
- POS_CASH_balance.csv
- credit_card_balance.csv
- previous_application.csv
- installments_payments.csv

## Data Analysis
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Missing value treatment
- Feature engineering
- Correlation and feature importance analysis

## Machine Learning Algorithms
- Logistic Regression
- Decision Tree
- Random Forest
- Extra Trees
- XGBoost Classifier

## Best Model
XGBoost Classifier was selected based on model evaluation, with particular attention to ROC-AUC and Precision-Recall AUC because the target dataset is imbalanced.

## Model Performance
- ROC-AUC: 0.7764
- PR-AUC: 0.2719

## Tools & Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## Project Files
- `HomeLoanDefaultPrediction.ipynb` – Complete project notebook
- `Models/home_loan_default_xgboost.pkl` – Trained XGBoost model
- `Models/home_loan_preprocessor.pkl` – Preprocessing pipeline

## Conclusion
The project demonstrates how Machine Learning can support home loan default risk assessment. The developed model helps identify applicants who may require further financial and credit evaluation. Predictions should be used as decision-support information alongside established lending policies and human review.

## Author
Data Science Capstone Project – Home Loan Default Prediction
