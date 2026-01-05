# Fraud Detection Case Study – Accredian Internship

This repository contains a machine learning–based fraud detection case study
completed as part of the Accredian internship assessment.

The objective of this project is to analyze financial transaction data, identify
patterns associated with fraudulent behavior, and develop a predictive model
that can assist in proactive fraud detection. In addition to model development,
the project focuses on interpreting results and proposing practical prevention
strategies based on observed insights.

---

## Project Context

Fraud detection is a challenging problem for financial institutions due to the
highly imbalanced nature of transaction data, where fraudulent cases represent
only a very small fraction of all transactions. At the same time, the cost of
missing fraudulent activity is often significantly higher than incorrectly
flagging a legitimate transaction.

This case study aims to address these challenges by combining exploratory data
analysis, feature engineering, and machine learning techniques to build an
effective and interpretable fraud detection solution.

---

## Dataset Overview

The dataset used in this project consists of simulated financial transaction
records and includes information such as:

- Transaction amount
- Transaction type
- Sender and receiver account balances
- Fraud labels indicating whether a transaction is fraudulent

Due to size and confidentiality considerations, the dataset itself is not
included in this repository.

---

## Approach and Methodology

The project follows a structured, end-to-end machine learning workflow:

### 1. Data Cleaning and Preprocessing
- Verified the absence of missing values
- Checked for duplicate records
- Analyzed outliers with a focus on their relevance to fraud detection
- Examined multicollinearity among numerical features

### 2. Exploratory Data Analysis
- Studied the distribution of fraudulent versus non-fraudulent transactions
- Analyzed transaction amounts and balance behavior
- Explored correlations among numerical variables

### 3. Feature Engineering
- Created balance inconsistency features to capture abnormal transaction behavior
- Encoded categorical transaction types for model compatibility
- Removed high-cardinality identifier features that do not generalize to unseen data

### 4. Model Development
- Built a baseline Logistic Regression model with class weighting
- Trained a Random Forest model to capture non-linear relationships in the data

### 5. Model Evaluation
- Evaluated models using Precision, Recall, F1-score, and ROC-AUC
- Compared model performance using confusion matrices and ROC curves

---

## Key Findings

- Balance inconsistencies between expected and actual account updates are strong
  indicators of fraudulent activity.
- Fraudulent transactions are more likely to involve higher transaction amounts.
- Certain transaction types, particularly TRANSFER and CASH_OUT, exhibit a
  higher concentration of fraud cases.
- The Random Forest model significantly outperforms the baseline Logistic
  Regression model in identifying fraudulent transactions.

---

## Fraud Prevention Insights

Based on the model outputs and observed patterns, several practical prevention
measures are suggested:

- Real-time monitoring of high-risk and high-value transactions
- Stricter checks for transaction types associated with elevated fraud risk
- Use of a hybrid system combining rule-based checks with machine learning
  predictions
- Periodic retraining of models to adapt to evolving fraud patterns

---

## Conclusion

This case study demonstrates how machine learning techniques can be applied to
large, imbalanced transaction datasets to support fraud detection efforts.

Through careful data analysis, feature engineering, and model selection, the
Random Forest model achieved strong performance while maintaining a reasonable
level of interpretability. The insights derived from this analysis can support
financial institutions in improving fraud prevention strategies and strengthening
transaction monitoring systems.

---

## Repository Contents

- `Fraud_Detection_Accredian.ipynb`  
  Complete Jupyter Notebook containing data analysis, model development,
  evaluation, and business insights.

- `README.md`  
  Project overview and methodology description.

---

## Notes

This project was completed as part of an internship assessment and is intended
to demonstrate practical understanding of fraud detection, machine learning
workflows, and result interpretation rather than production deployment.
