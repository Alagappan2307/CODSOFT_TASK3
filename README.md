# Bank Customer Churn Prediction

## Project Overview

This project uses machine learning to predict whether a bank customer is likely to leave the bank. It analyses customer information and banking behaviour to identify potential churn.

## Dataset

Bank Customer Churn Prediction dataset from Kaggle.

Dataset: https://www.kaggle.com/datasets/shantanudhakadd/bank-customer-churn-prediction

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Methodology

1. Loaded and explored the customer dataset.
2. Checked missing values and duplicate records.
3. Removed unnecessary identifier columns.
4. Analysed customer churn patterns.
5. Applied One-Hot Encoding to categorical features.
6. Scaled numerical features using StandardScaler.
7. Split the data into training and testing sets.
8. Trained Logistic Regression and Random Forest classifiers.
9. Evaluated both models using classification metrics and a confusion matrix.
10. Saved the final Random Forest model.

## Model Performance

### Logistic Regression
- Accuracy: 71.35%
- Churn precision: 39%
- Churn recall: 70%
- Churn F1-score: 0.50

### Random Forest
- Accuracy: 85.40%
- Churn precision: 67%
- Churn recall: 57%
- Churn F1-score: 0.61

Random Forest achieved higher overall accuracy and churn F1-score on the test dataset.

## Saved Model

- `bank_churn_model.pkl`

## How to Run

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
```

Open the notebook:

```bash
jupyter notebook bank_customer_churn_prediction.ipynb
```

Run the notebook cells sequentially.

## Author

CodSoft Machine Learning Internship – Task 3