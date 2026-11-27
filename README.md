# AIE231 Neural Networks — Bank Marketing Prediction

## 1. Problem Statement
This project assists a bank marketing team in predicting whether a client will subscribe to a term deposit (`y`: `yes` or `no`) using demographic, financial, and campaign contact records. A false positive wastes agent call time on uninterested clients, whereas a false negative misses a willing subscriber and loses potential deposit revenue.

## 2. Primary Metric & Justification
- **Primary Metric:** F1-score (positive class `yes`), supported by Recall and Precision.
- **Justification:** Because term deposit subscriptions form the minority class (~11–12%), standard accuracy is misleading; F1-score balances capturing actual subscribers (Recall) without flooding the call center with false leads (Precision).

## 3. Dataset
- **Source:** Bank Marketing Dataset (UCI Machine Learning Repository).
- **Setup:** Download the dataset and place `bank-full.csv` inside `data/` locally (raw CSV files are excluded via `.gitignore`).
