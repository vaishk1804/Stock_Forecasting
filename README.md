# Earnings Manipulation Detection (ML & DL)

Predict the likelihood that a company is engaging in earnings manipulation using a compact, end-to-end ML workflow with a deep-learning baseline.

## Overview
- **Task:** Binary classification of potential earnings manipulation.
- **Input:** Forensic/accounting indicators per company.
- **Output:** Probability of manipulation + class label.

## Approach
- **EDA & Cleaning:** Basic exploration, outlier-aware scaling.
- **Imbalance Handling:** SMOTE and/or class weights for minority class.
- **Data Split:** Stratified train/test holdout to preserve class ratios.

## Models
- **Classical:** Logistic Regression  
- **Ensembles:** Random Forest, XGBoost  
- **Deep Learning:** Feed-forward neural network

## Evaluation
- **Metrics:** Precision, Recall, F1, ROC–AUC (with confusion matrices).  
- **Guidance:** Prefer recall/F1 and threshold tuning over raw accuracy due to class imbalance.

## Key Takeaways
- Tree-based ensembles often deliver the strongest ranking performance (ROC–AUC).  
- Thresholds should reflect business costs (missed fraud vs. false alarms).
