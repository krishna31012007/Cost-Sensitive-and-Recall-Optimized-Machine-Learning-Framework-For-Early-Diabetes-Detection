# Cost-Sensitive and Recall-Optimized ML Framework for Early Diabetes Detection

This project implements a cost-sensitive machine learning framework for early diabetes detection using the PIMA Indian Diabetes Dataset.

The project focuses on maximizing recall (sensitivity) to reduce dangerous false negatives in medical screening systems.

## Features
- Cost-sensitive learning
- Threshold tuning
- Recall optimization
- ROC-AUC analysis
- Precision-Recall analysis
- Stratified K-Fold Cross Validation
- Confusion matrix evaluation

## Models Used
- Logistic Regression
- SVM
- Decision Tree
- Random Forest

## Technologies Used
- Python
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Key Results
- Final Selected Model: Cost-Sensitive SVM
- Recall Achieved: 81.5%
- ROC-AUC: ~0.835
- Significant reduction in false negatives

## Files
- `Project1.ipynb` → Complete implementation
- `diabetes_detection_report.pdf` → Detailed project report

## Dataset
PIMA Indian Diabetes Dataset

## Objective
Traditional ML models optimize accuracy, but this project focuses on reducing costly medical misclassification errors using recall-optimized and cost-sensitive learning techniques.