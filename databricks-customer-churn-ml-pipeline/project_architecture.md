# Customer Churn Platform Architecture

## End-to-End Architecture

```mermaid
flowchart TD
    A["IBM Telco Customer Churn Dataset"]
    B["Databricks Data Ingestion"]
    C["Bronze Layer - Raw Data"]
    D["Silver Layer - Cleaned Data"]
    E["Gold Layer - Engineered Features"]
    F["MLflow Experiment Tracking"]
    G["Logistic Regression"]
    H["Random Forest"]
    I["Model Evaluation"]
    J["Churn Predictions and Risk Classification"]
    K["SHAP Explainability"]
    L["Rule-Based Retention Recommendations"]
    M["Databricks SQL Dashboard"]
    N["Delta Lake Storage and CSV Exports"]   
```

## Technology Stack

- Databricks
- PySpark
- Delta Lake
- Python
- Scikit-learn
- MLflow
- SHAP
- Databricks SQL
- GitHub

## Architecture Description

The platform ingests telecommunications customer data into Databricks and processes it using the Medallion Architecture.

Machine learning models are trained and evaluated using MLflow. Customer churn probabilities are generated and classified into risk categories.

SHAP provides individual prediction explanations, while a rule-based component generates retention recommendations.

Results are stored in Delta tables, exported as CSV files and presented through an interactive Databricks SQL dashboard.
