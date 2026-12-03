# Zara Products - High Seller Classification
Codveda Data Analytics Internship | Level 3 - Task 1: Predictive Modeling (Classification)

## Goal
Predict whether a Zara product is a **High Seller** (`Sales Volume` above the median) using
information known before sale: store position, promotion, seasonal flag, price, product type,
section (MAN/WOMAN), and name/description length.

## Pipeline
1. Load and inspect data (250 rows, no missing values, no duplicate rows; `brand`, `currency`, `Product Category` are constant and dropped)
2. Create target `high_sales` (balanced 50/50); `Sales Volume` is excluded from features to avoid data leakage
3. Stratified train/test split (80/20), then preprocessing inside a `Pipeline` (One-Hot Encoding + StandardScaler) so nothing leaks from the test set
4. Models: Logistic Regression, Decision Tree, Random Forest, plus a Dummy baseline
5. Metrics: Accuracy, Precision, Recall, F1-score, confusion matrices
6. Hyperparameter tuning with `GridSearchCV` (5-fold, scoring = F1)

## Results (test set, 50 rows)
See `model_results.csv` and `images/`. All models stay around the 50% baseline.

## Key finding
The available features do not predict whether a product sells above the median. Promotion, position,
season, price and category show almost no relationship with sales volume in this dataset
(e.g. average sales with promotion: 1824 vs without: 1821). With only 250 products, small test-set
differences are noise. Recommended next steps: more data, store/time/stock features, or regression on
the raw `Sales Volume`.

## Files
- `level3_task1_classification.ipynb` - Jupyter notebook with code, explanations and outputs
- `level3_task1_classification.py` - same code as a plain script
- `zara.csv` - dataset
- `model_results.csv` - metrics table
- `images/` - EDA, model comparison, confusion matrices, feature importance
