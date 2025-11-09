Telco Customer Churn Prediction

This project aims to predict customer churn for a telecom company using the Telco Customer Churn dataset from Kaggle. The goal is to identify key factors influencing customer attrition and build machine learning models to anticipate churners.

Project Overview

Objective: Predict whether a customer will leave the company (binary classification).

Dataset: Telco Customer Churn - Kaggle

Target Variable: Churn (Yes/No)

Key Steps

Data Cleaning:

Handling missing and inconsistent values (TotalCharges column).

Converting categorical variables into numerical form using OneHotEncoder.

Exploratory Data Analysis (EDA):

Correlation analysis (Pearson, Cramer’s V).

Visualizations with seaborn and matplotlib.

Feature Engineering:

Separation of numerical and categorical variables.

Standardization of numeric features with StandardScaler.

Modeling:

Baseline: LogisticRegression()

Tree-based models: DecisionTreeClassifier(), RandomForestClassifier()

Boosting model: XGBClassifier() (tuned with RandomizedSearchCV)

Ensemble: VotingClassifier() for model comparison.

Evaluation:

Metrics: ROC-AUC, F1-score, Precision, Recall.

Threshold tuning via ROC and Precision-Recall curves.

Tools & Libraries

Python, pandas, numpy, scikit-learn, xgboost, matplotlib, seaborn

Results

Best performing model: XGBoost, tuned with RandomizedSearchCV.

Achieved strong ROC-AUC performance with a balanced Recall/Precision tradeoff on churn prediction.

Additional Analysis

A geographical visualization of customer locations was created using Folium, and SQL was used for preliminary data exploration and aggregation.

Key Insights

Customers with month-to-month contracts, electronic payment methods, and higher monthly charges show a significantly higher likelihood of churn.
