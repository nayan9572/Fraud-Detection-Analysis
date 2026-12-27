# Fraud Detection Analysis

**End-to-end ML case study on imbalanced bank-transaction fraud detection.**  
The key result is as much about diagnosis as modeling: high accuracy is misleading, SMOTE improves fraud recall, and stronger features matter more than model tuning on the current data.

🌐 **[Open the interactive report](https://nayan9572.github.io/Fraud-Detection-Analysis/)**

## Repository Contents

- `index.html` — single-page interactive project report
- `Fraud Detection analysis assignment.ipynb` — analysis, preprocessing, model training, tuning, and conclusions
- `Fraud Detection Presentation.pptx` — summary presentation
- `fraud_data.xlsx` — dataset used by the notebook

## Problem

Detect fraudulent transactions while minimizing disruption to legitimate customers. The fraud class is rare, so plain accuracy is not a useful target — fraud **recall** is the key business metric.

## Results

| Model | Data | Accuracy | Fraud Recall | Fraud F1 |
|---|---|---:|---:|---:|
| Logistic Regression | Original (imbalanced) | 95% | 0.00 | 0.00 |
| Logistic Regression | SMOTE-balanced | 57% | **0.60** | 0.12 |
| Random Forest | SMOTE-balanced | 93% | 0.00 | 0.00 |
| XGBoost | SMOTE-balanced | 92% | 0.00 | 0.00 |

- The 95% accuracy models completely missed fraud — the classic **accuracy trap**.
- SMOTE-balanced Logistic Regression was the only model that detected a meaningful share of fraud (recall 0.60).
- Tree models and tuned XGBoost did not reliably improve fraud detection on the existing features.

## Conclusion

The bottleneck is **the data/features, not model choice**. The recommended next step is to build stronger, context-rich features (e.g., transaction amount vs. the user's historical average) and improve data coverage.

## Run Locally

```bash
git clone https://github.com/nayan9572/Fraud-Detection-Analysis.git
cd Fraud-Detection-Analysis
pip install pandas numpy scikit-learn matplotlib seaborn imbalanced-learn xgboost openpyxl jupyter
jupyter notebook "Fraud Detection analysis assignment.ipynb"
```

The dataset `fraud_data.xlsx` is included. You can also open `index.html` directly in a browser for the report.
