# Feature Selection vs PCA on Tabular Data

This repository contains a lab on effective data representations for tabular data, using the Breast Cancer dataset from scikit-learn.

## Goal
The objective of this lab is to compare different data representation strategies for a classification task:
- Baseline model using original features
- Feature selection methods (Mutual Information and RFE)
- Dimensionality reduction using PCA

## Methods
- **Baseline**: Logistic Regression with standardized original features
- **Feature Selection**:
  - Filter method: Mutual Information
  - Wrapper method: Recursive Feature Elimination (RFE)
- **Dimensionality Reduction**:
  - Principal Component Analysis (PCA)

## Evaluation Protocol
- Stratified k-fold cross-validation
- Metrics: Accuracy, F1-score
- Mean training time

## Key Findings
- The baseline model already achieves strong performance.
- Feature selection preserves interpretability with minimal performance loss.
- PCA provides an excellent trade-off between dimensionality reduction and performance when using around 10 components.

## How to Run
Open the notebook using Google Colab or run it locally using Python and scikit-learn.

## Author
Djamila Toure

