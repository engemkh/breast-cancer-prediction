# Breast Cancer Diagnosis Prediction

A machine learning project that predicts whether a breast tumor is **malignant (M)** or **benign (B)** from measurements of cell nuclei.

## Dataset
- **Breast Cancer Wisconsin (Diagnostic)** from the UCI Machine Learning Repository (also available on Kaggle)
- 569 samples, 30 numeric features, no missing values
- File: `breast_cancer_wisconsin.csv`

## Notebook
- `breast_cancer_ml.ipynb` (Google Colab)
- Steps: data exploration, train/test split (80/20), feature scaling, training Logistic Regression and Random Forest, evaluation

## Results
- Logistic Regression: 96.5% test accuracy, 98.1% 5-fold cross-validation accuracy
- Random Forest: 96.5% test accuracy, 95.4% 5-fold cross-validation accuracy

## How to run
1. Open the notebook in Google Colab.
2. Run all cells and upload `breast_cancer_wisconsin.csv` when asked.

*Student project, not a real medical tool.*
