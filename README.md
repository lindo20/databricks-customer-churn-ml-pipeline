# Customer Churn Prediction & AI Analytics Platform

## Project Overview


<img width="1302" height="926" alt="Customer Churn Prediction   AI Analytics Dashboard" src="https://github.com/user-attachments/assets/7232509d-67b2-4853-9e05-e6767f1ce347" />


An end-to-end customer churn prediction and analytics platform built using Databricks, PySpark, Delta Lake, Machine Learning, MLflow and SHAP.

The project uses the IBM Telco Customer Churn dataset to identify customers who are likely to discontinue their telecommunications services.

## Objectives

- Build a data pipeline using the Medallion Architecture.
- Clean and transform raw customer data using PySpark.
- Engineer features for machine learning.
- Train and compare Logistic Regression and Random Forest models.
- Track experiments using MLflow.
- Predict customer churn probabilities.
- Classify customers into High, Medium and Low risk categories.
- Explain model predictions using SHAP.
- Generate evidence-based, rule-based retention recommendations.
- Export predictions and analytical results.
- Present insights through a Databricks SQL dashboard.

## Technology Stack

- Python
- PySpark
- Databricks
- Delta Lake
- Scikit-learn
- MLflow
- SHAP
- SQL
- Git and GitHub

## Architecture

Bronze → Silver → Gold → Machine Learning → Predictions → Explainability → Analytics Dashboard

## Project Structure

```text
databricks-customer-churn-ml-pipeline/
├── notebooks/
├── data/
├── dashboards/
├── architecture/
└── docs/
```

## Machine Learning Models

- Logistic Regression
- Random Forest Classifier

## Explainability

SHAP is used to identify the features contributing to individual customer churn predictions.

## Retention Recommendations

A rule-based component generates suggested retention actions based on the factors contributing to churn risk.

## Storage and Export

Processed datasets are stored in Delta tables, with predictions, evaluation metrics, SHAP explanations and retention recommendations exported as CSV files.

## Project Status

Machine learning pipeline and notebook development completed. Dashboard development and GitHub integration in progress.
