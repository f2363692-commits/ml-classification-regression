# Machine Learning: Classification and Regression

Two notebooks that go from exploring the data to comparing models and explaining the best one. Explanations are in Arabic.

## 1. Bank customer churn (classification)

`bank-churn/` predicts which customers will leave the bank. The classes are unbalanced, so F1 and ROC-AUC matter more than accuracy.

| Best model | F1 | ROC-AUC | Accuracy |
| --- | --- | --- | --- |
| XGBoost | 0.588 | 0.866 | 0.865 |

It finds about 47% of the customers who leave (recall 0.474), so it would miss about half of them at the default threshold.

## 2. Marketing and sales revenue (regression)

`marketing-revenue/` predicts revenue from ad spend and customer data.

| Best model | Test R² | MAE |
| --- | --- | --- |
| Random Forest | 0.931 | $768 |

Train R² is 0.976, so the model overfits slightly.

## Run

```bash
pip install -r requirements.txt
jupyter notebook
```

Open a notebook from its own folder so it finds its CSV file.
