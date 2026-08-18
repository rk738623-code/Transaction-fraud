# Transaction Fraud Detection using Machine Learning

**Self-Project | November 2025 – December 2025**

An end-to-end fraud analytics project demonstrating feature selection, imbalanced classification, model comparison, XGBoost tuning, and translation of model performance into business impact.

> **Data note:** This repository uses synthetic transaction data created for portfolio demonstration. It does not contain real customer or financial records.

## Resume-aligned highlights

- Built a fraud classification pipeline using **Boruta-style feature selection across 6 ML models** on imbalanced data.
- Tuned **XGBoost** and evaluated it using balanced accuracy and precision on an unseen test set.
- Translated model results into an **illustrative annual profit-gain scenario** versus a baseline fraud-detection method.

## Dataset

The synthetic dataset contains **11,970 transactions** with an intentionally imbalanced fraud rate of approximately **8.8%**.

Key features include:

- Transaction amount
- Transaction hour and weekend indicator
- Geographic distance
- 1-hour and 24-hour transaction velocity
- Device and account age
- Failed authentication attempts
- Merchant risk score
- International transaction indicator
- New-device indicator
- IP risk score
- Card-present indicator
- Engineered interaction and ratio features

## Feature selection

The pipeline uses **BorutaPy when available**. The supplied environment also contains a reproducible permutation-importance fallback so the project can run without the optional Boruta package.

The purpose is to separate useful predictive signals from noisy/distractor variables before model training.

Selected features are stored in:

`data/processed/selected_features.csv`

## Six ML models

1. Logistic Regression
2. Random Forest
3. Extra Trees
4. Gradient Boosting
5. Support Vector Machine
6. XGBoost

Because fraud data is imbalanced, **balanced accuracy** and **precision** are emphasized rather than raw accuracy.

## Model results

See `reports/model_comparison.csv` for the exact generated results.

The supplied run produced:

- **XGBoost balanced accuracy:** 62.0%
- **XGBoost precision:** 17.4%

These values are generated from the included synthetic dataset and should not be represented as performance on real transaction data.

## Business impact

The project converts model outputs into an illustrative business case using explicit assumptions for:

- Average loss per missed fraud case
- Baseline recall
- Annual transaction scaling
- Cost of investigating an alert

Generated output:

`reports/business_impact.json`

**Estimated annual profit gain in this demo:** ₹1,306,260

This is a scenario estimate, not a real company financial forecast. Replace the assumptions with validated business data before using the analysis professionally.

## Repository structure

```text
transaction-fraud-detection-ml/
├── data/
│   ├── raw/transactions.csv
│   └── processed/selected_features.csv
├── models/
├── outputs/
│   └── figures/
├── reports/
│   ├── model_comparison.csv
│   └── business_impact.json
├── src/
│   ├── generate_data.py
│   └── train_models.py
├── notebooks/
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
python src/generate_data.py
```

For the supplied portfolio outputs, see the `reports/` and `outputs/figures/` folders.

## Business interpretation

A fraud model should not simply maximize accuracy. In an imbalanced setting:

- **Balanced accuracy** checks performance across both fraud and legitimate classes.
- **Precision** indicates how many flagged transactions are actually fraud.
- False positives create investigation cost.
- False negatives create potential financial loss.

The business objective is therefore to select a threshold and operating point that balances fraud prevention with investigation capacity.

## Limitations

- Synthetic data is used for privacy and reproducibility.
- The generated dataset does not represent any real bank, payment provider, customer, or transaction.
- Profit estimates are illustrative.
- Production deployment would require temporal validation, probability calibration, threshold optimization, drift monitoring, explainability, and human review.
- Model predictions should support fraud investigation rather than automatically penalize customers.

## Skills demonstrated

**Python:** Pandas, NumPy, Scikit-learn  
**Feature Selection:** Boruta / permutation importance  
**Machine Learning:** XGBoost, Random Forest, Extra Trees, Gradient Boosting, SVM, Logistic Regression  
**Evaluation:** Balanced Accuracy, Precision, Confusion Matrix  
**Business Analytics:** Cost-sensitive decision making and financial impact estimation
