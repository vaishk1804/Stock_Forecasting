# Earnings Manipulation Detection

A machine learning and deep learning project that predicts potential earnings manipulation using company-level financial and forensic accounting indicators.

This project frames earnings manipulation detection as a binary classification problem and compares multiple models to support financial risk screening.

## Project Overview

The goal of this project was to build a classification workflow that can identify companies that may require deeper review for potential earnings manipulation.

The project uses accounting and forensic indicators as input features and trains machine learning models to classify whether a company shows signs of possible manipulation.

## Problem Statement

Earnings manipulation can distort a company's reported financial health and mislead investors, auditors, analysts, and regulators.

Manually reviewing every company in detail can be time-consuming. A machine learning model can support the first stage of review by flagging higher-risk companies for further investigation.

This project does not determine fraud by itself. Instead, it demonstrates how predictive modeling can be used as a screening tool for financial-risk analysis.

## Repository Structure

    Earnings-fraud-detection/
    ├── Earning manipulation detection.ipynb
    ├── Data.xlsx
    ├── DOCUMENTATION.pdf
    └── README.md

## Objective

The main objectives of this project were to:

- Build a binary classification model for earnings manipulation detection
- Compare traditional machine learning, ensemble, and neural-network models
- Handle class imbalance in a risk-detection setting
- Evaluate models using metrics beyond accuracy
- Interpret results from a financial-risk and audit-support perspective

## Dataset

The project uses company-level financial and forensic accounting indicators stored in:

    Data.xlsx

The dataset contains features related to company financial behavior and a target label indicating whether earnings manipulation may be present.

## Methodology

### 1. Data Loading and Exploration

- Loaded the financial dataset from Excel
- Reviewed feature types and target distribution
- Checked missing values and data quality
- Explored the relationship between accounting indicators and the target variable

### 2. Data Preprocessing

- Cleaned and prepared the dataset for modeling
- Handled missing or inconsistent values
- Prepared feature matrix and target variable
- Split the data into training and testing sets
- Applied preprocessing steps required by each model type

### 3. Class Imbalance Handling

Earnings manipulation detection is usually an imbalanced classification problem because manipulated cases are less common than non-manipulated cases.

The project considered imbalance-handling strategies such as:

- SMOTE
- Class weights
- Evaluation metrics focused on minority-class performance

### 4. Model Training

The project compared multiple models:

- Logistic Regression
- Random Forest
- XGBoost
- Feed-forward Neural Network

This allowed comparison between interpretable baseline models, tree-based ensemble methods, gradient boosting, and deep learning.

### 5. Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrix

## Why Accuracy Is Not Enough

For earnings manipulation detection, accuracy alone can be misleading because the dataset may be imbalanced.

A model could achieve high accuracy by mostly predicting the majority class while still missing the cases that matter most.

For this reason, the project emphasizes:

- **Recall:** Helps identify more potentially manipulated cases
- **Precision:** Helps reduce false alarms
- **F1-score:** Balances precision and recall
- **ROC-AUC:** Measures ranking ability across thresholds
- **Confusion matrix:** Shows the trade-off between missed cases and false positives

## Business Interpretation

This type of model is most useful as a risk-screening tool.

A financial analyst, auditor, or risk team could use model outputs to prioritize companies for deeper review. The model should not be treated as a final fraud decision system.

Potential uses include:

- Early warning screening
- Audit prioritization
- Financial-risk monitoring
- Analyst review support
- Internal control analytics

## Model Interpretation

Different models contribute different strengths:

### Logistic Regression

- Useful as an interpretable baseline
- Helps understand directional relationships between features and the target

### Random Forest

- Captures nonlinear patterns
- Provides feature-importance insights
- Handles mixed feature relationships well

### XGBoost

- Strong gradient-boosted model for tabular classification
- Often effective for imbalanced structured datasets
- Useful for risk-ranking problems

### Neural Network

- Provides a deep-learning comparison point
- Can capture complex nonlinear relationships
- Requires careful tuning and validation

## Tech Stack

**Language:** Python  
**Environment:** Jupyter Notebook  
**Data Source:** Excel dataset  
**Libraries:** pandas, NumPy, scikit-learn, XGBoost, TensorFlow/Keras, imbalanced-learn, Matplotlib, Seaborn, openpyxl  
**Methods:** Binary classification, SMOTE, class weighting, model comparison, ROC-AUC evaluation, financial-risk analytics

## How to Run

Clone the repository:

    git clone <your-repo-link>
    cd Earnings-fraud-detection

Install dependencies:

    pip install pandas numpy scikit-learn xgboost tensorflow imbalanced-learn matplotlib seaborn openpyxl jupyter

Launch Jupyter Notebook:

    jupyter notebook

Open and run:

    Earning manipulation detection.ipynb

## What I Focused On

- Building an end-to-end financial-risk classification workflow
- Preparing accounting-indicator data for machine learning
- Comparing classical ML, ensemble, gradient boosting, and neural-network models
- Handling class imbalance in a risk-detection context
- Evaluating models with precision, recall, F1-score, ROC-AUC, and confusion matrices
- Connecting technical model results to audit and financial-risk decision-making

## Highlights

- Built a binary classification workflow for financial-risk detection
- Used accounting and forensic indicators to identify potential earnings manipulation
- Compared Logistic Regression, Random Forest, XGBoost, and Neural Network models
- Addressed class imbalance using techniques such as SMOTE and class weights
- Evaluated models with business-relevant metrics beyond accuracy
- Framed model output as a screening tool for analysts, auditors, and risk teams
- Demonstrated applied machine learning, financial analytics, and model evaluation skills

## Responsible Use Note

This project is for educational and analytical purposes only.

The model should not be used as a final determination of fraud or misconduct. Any flagged company would require human review, additional evidence, and professional financial or audit analysis.

## Future Improvements

- Add final model comparison table directly to the README
- Add ROC and precision-recall curve images
- Add confusion matrix visualizations
- Add feature-importance and SHAP explainability
- Add threshold-tuning analysis for different risk tolerances
- Add a reusable prediction script for new company records
- Add `requirements.txt` for easier reproducibility
- Add a model-card style summary explaining limitations and intended use

## Status

Completed financial machine learning project. Built to demonstrate binary classification, imbalance handling, financial-risk analytics, and business-aware model evaluation for earnings manipulation detection.
