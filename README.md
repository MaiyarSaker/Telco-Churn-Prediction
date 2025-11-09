# Telco Customer Churn Prediction

> **Edit**  
> This project was developed as part of the *IBM Data Science Professional Certificate*.  
> The objective is to predict telecom customer churn using supervised machine learning models and to analyze the main factors driving customer retention.

---

## Overview

The project focuses on predicting whether a customer will leave the company based on demographic and service usage data.  
It uses the **Telco Customer Churn dataset** from [Kaggle](https://www.kaggle.com/blastchar/telco-customer-churn).

- **Goal:** Binary classification (`Churn = Yes/No`)  
- **Scope:** End-to-end data science workflow — from data cleaning to model evaluation  

---

## Workflow

### 1. Data Cleaning
- Handled missing and inconsistent values (`TotalCharges`)
- Converted categorical variables using `OneHotEncoder`

### 2. Exploratory Data Analysis (EDA)
- Correlation analysis (Pearson for numerical, Cramer’s V for categorical)
- Visualization of churn patterns with `matplotlib` and `seaborn`

### 3. Feature Engineering
- Split numerical and categorical features
- Scaled numeric features using `StandardScaler`

### 4. Modeling
| Model | Description |
|:------|:-------------|
| `LogisticRegression` | Linear baseline, interpretable |
| `DecisionTreeClassifier` | Simple non-linear model |
| `RandomForestClassifier` | Ensemble of trees, robust |
| `XGBClassifier` | Gradient boosting, high performance |
| `VotingClassifier` | Combined ensemble for comparison |

- Hyperparameter tuning performed with **RandomizedSearchCV** (faster than GridSearchCV)

### 5. Evaluation
- Metrics: **ROC-AUC**, **F1-score**, **Precision**, **Recall**  
- Threshold optimization based on ROC and Precision-Recall curves  

---

## Tools & Libraries

`Python` • `pandas` • `numpy` • `scikit-learn` • `xgboost` • `matplotlib` • `seaborn` • `Folium` • `SQL`

---

## Results

- **Best model:** XGBoost (after RandomizedSearchCV tuning)  
- **Performance:** Strong ROC-AUC and balanced Recall/Precision tradeoff  
- **Key insight:**  
  Customers with *month-to-month contracts*, *electronic payments*, and *higher monthly charges* are more likely to churn.

---

## Additional Analysis

- SQL used for data aggregation and exploration  
- Interactive map of customer distribution built with **Folium**
