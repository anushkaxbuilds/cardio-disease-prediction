# AI-Based Cardiovascular Disease Prediction Using Comparative ML and Neural Network Classification

Compares four classifiers (Decision Tree, Naive Bayes, KNN, Artificial Neural Network) for predicting
cardiovascular disease from patient health records.

**Dataset:** [Cardiovascular Disease dataset (Kaggle)](https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset), 70,000 records

## Contents
- `cardiovascular-disease-prediction.ipynb`: full project notebook
- `requirements.txt`: dependencies

## How to run
1. Download `cardio_train.csv` from the Kaggle link and place it in this folder (or run the notebook on Kaggle).
2. `pip install -r requirements.txt`
3. Open the notebook in Jupyter and run all cells.

## What is covered
- Data understanding, EDA and risk factor analysis
- Cleaning (impossible blood pressure, height and weight values), age in years, BMI, encoding, scaling inside a Pipeline
- Stratified 80/20 split, 5-fold cross-validation, hyperparameter tuning (Decision Tree depth, KNN k)
- Metrics: Accuracy, Precision, Recall, F1-Score, ROC-AUC, confusion matrices
- Feature importance (Decision Tree and permutation importance)
- Strengths, weaknesses and limitations of each model
- Conceptual healthcare risk-prediction system based on the best model

**Author:** Anushka Singh, B.Tech CSE (AI & ML), Sanskriti University
