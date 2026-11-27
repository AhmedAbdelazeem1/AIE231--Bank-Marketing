# AIE231 Neural Networks — Bank Marketing Prediction

## 1. Problem Statement
This project assists a bank marketing team in predicting whether a client will subscribe to a term deposit (`y`: `yes` or `no`) based on client demographics, financial indicators, and campaign contact history. False positives waste call-center time on uninterested clients, while false negatives miss willing subscribers and reduce deposit conversions.

## 2. Task Formulation & Primary Metric
- **Input:** Tabular client and campaign features (numeric and categorical attributes after leak-free preprocessing).
- **Output:** Binary subscription outcome (`yes` = 1, `no` = 0).
- **Loss Function:** Binary cross-entropy (for binary classification).
- **Primary Metric:** **F1-score** on the positive class (`yes`), tracked alongside **Recall** and **Precision**.
- **Justification:** Term deposit subscriptions make up a small minority of records (class imbalance), so high accuracy can be misleading. F1-score balances finding actual subscribers (Recall) against avoiding wasted outreach calls (Precision).

## 3. Dataset
- **Dataset:** Bank Marketing (UCI Machine Learning Repository).
- **Local Setup:** Download the dataset CSV (such as `bank-full.csv`) and place it inside `data/` locally. Raw dataset files are ignored in Git via `.gitignore`.

## 4. Repository Structure
- `configs/` — experiment and base configuration files.
- `data/` — dataset notes and local raw data folder (excluded from Git).
- `notebooks/` — exploratory data analysis (`01_eda.ipynb`) and results notebooks.
- `src/` — modular Python code for data loading, leak-free preprocessing, baselines, and models.

## 5. Setup & Usage
```bash
python -m venv .venv

# Windows:
.venv\Scripts\activate

# Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
