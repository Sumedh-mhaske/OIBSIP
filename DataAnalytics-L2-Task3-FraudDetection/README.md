# Credit Card Fraud Detection

Machine learning pipeline with SMOTE for a highly imbalanced dataset (0.167% fraud).

**Tech:** Python, pandas, scikit-learn, imbalanced-learn, matplotlib, seaborn, Jupyter

**Models:** Logistic Regression, Random Forest

## Results (test set)
| Model | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.4086 | 0.8000 | 0.5409 | 0.9650 | 0.6866 |
| Random Forest | 0.9231 | 0.7579 | 0.8324 | 0.9789 | 0.8135 |

**Key point:** accuracy is misleading here. Recall is the priority, balanced against Precision.

**Run:** download `creditcard.csv` from Kaggle into this folder and run all cells.

## Graphs

### Class Distribution
![Class Distribution](outputs/class_distribution.png)

### Transaction Amounts
![Transaction Amounts](outputs/amount_distribution.png)

### Fraud Rate by Hour
![Fraud Rate by Hour](outputs/fraud_by_hour.png)

### ROC Curve
![ROC Curve](outputs/roc_curve.png)

### Confusion Matrices
![Confusion Matrices](outputs/confusion_matrices.png)

### Feature Importance (Logistic Regression)
![Feature Importance (Logistic Regression)](outputs/importance_Logistic_Regression.png)

### Feature Importance (Random Forest)
![Feature Importance (Random Forest)](outputs/importance_Random_Forest.png)
