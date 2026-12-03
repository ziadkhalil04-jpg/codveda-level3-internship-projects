# Zara Products Analytics: Machine Learning + Power BI

Codveda Data Analytics Internship, **Level 3 (Advanced)**: Task 1 (Predictive Modeling) and Task 2 (Power BI Dashboard), both built on the same Zara product dataset.

**Tools:** Python, pandas, scikit-learn, matplotlib, seaborn, Power BI Desktop, DAX

---

## Dataset
`data/zara.csv`: 250 Zara products (scraped 19 Feb 2024).

| Column | Description |
|---|---|
| `Product Position` | Aisle / End-cap / Front of Store |
| `Promotion`, `Seasonal` | Yes / No |
| `Sales Volume` | Units sold |
| `price` | Price in USD |
| `terms` | Product type (jackets, jeans, shoes, sweaters, t-shirts) |
| `section` | MAN / WOMAN |

Data quality: no missing values, no duplicate rows. `brand`, `currency` and `Product Category` have a single value, so they were dropped.

---

## Task 1: Predictive Modeling (Classification)
**Question:** can we predict whether a product is a *High Seller* (Sales Volume above the median) before it is sold?

**Notebook:** [`task1_classification/level3_task1_classification.ipynb`](task1_classification/level3_task1_classification.ipynb)

### Approach
1. Created the target `high_sales` (balanced 50/50 classes).
2. Features: position, promotion, seasonal, price, product type, section, name and description length. `Sales Volume` was excluded because the target is built from it (**data leakage**).
3. Stratified train/test split (80/20) **before** preprocessing, so nothing leaks from the test set.
4. Preprocessing inside a `Pipeline`: One-Hot Encoding for categorical columns, StandardScaler for numeric columns.
5. Models: Logistic Regression, Decision Tree, Random Forest, plus a Dummy baseline.
6. Metrics: Accuracy, Precision, Recall, F1-score, confusion matrices.
7. Hyperparameter tuning with `GridSearchCV` (5-fold, scoring = F1).

### Results (test set, 50 rows)
| Model | Stage | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|
| Dummy baseline | - | 0.50 | 0.00 | 0.00 | 0.00 |
| Logistic Regression | Before / after tuning | 0.50 | 0.50 | 0.68 | 0.58 |
| Decision Tree | Before tuning | 0.50 | 0.50 | 0.48 | 0.49 |
| Decision Tree | After tuning | 0.42 | 0.46 | 0.84 | 0.59 |
| Random Forest | Before / after tuning | 0.42 | 0.42 | 0.40 | 0.41 |

![Model comparison](task1_classification/images/02_model_comparison.png)

### Key finding
No model beats the 50% baseline. The available features (position, promotion, season, price, product type) **do not explain** whether a product sells above the median. For example, average sales with promotion are 1,824 units versus 1,821 without. The tuned Decision Tree's high recall comes from predicting "High" for most products, not from real predictive power. With only 250 products, small differences on a 50-row test set are noise.

**Next steps:** more data, add store / time / stock features, or model the raw `Sales Volume` with regression.

---

## Task 2: Power BI Dashboard
**File:** [`task2_powerbi/Zara_Sales_Dashboard.pbix`](task2_powerbi/Zara_Sales_Dashboard.pbix) (open with Power BI Desktop)

![Dashboard](task2_powerbi/screenshots/dashboard.png)

### What was built
- Imported and cleaned the data in Power Query, and created a calculated column `Revenue = price x Sales Volume`.
- KPI cards: Total Sales, Total Revenue, Total Products, Men's / Women's product counts.
- Charts: Sales Volume by Product Position, Revenue by Section, Revenue by Product Type, and a matrix of sales and revenue by gender.

### Insights
- **Jackets drive 67% of revenue** (138 of 250 products). Jeans are only 2%.
- **MAN is 91% of revenue** (216 products). All 34 WOMAN products are sweaters, so the catalog is unbalanced.
- **Aisle has the highest sales volume** (177K units), ahead of End-cap (149K) and Front of Store (129K).
- Total: 455,556 units sold and about $38.1M revenue.

---

## Overall conclusion
Both tasks point to the same story: in this dataset, **what a product is** (jackets, men's section) matters far more than **how it is promoted or placed**. The ML models confirm that placement, promotion and season carry almost no predictive signal.

## Repository structure
```
zara-ml-powerbi-project/
├── README.md
├── requirements.txt
├── data/zara.csv
├── task1_classification/
│   ├── level3_task1_classification.ipynb
│   ├── model_results.csv
│   └── images/
└── task2_powerbi/
    ├── Zara_Sales_Dashboard.pbix
    └── screenshots/
```

## How to run
```bash
pip install -r requirements.txt
cd task1_classification
jupyter notebook level3_task1_classification.ipynb
```
For the dashboard, open the `.pbix` file in Power BI Desktop.

## Author
**Ziad ElSayed** | Business Information Systems graduate | Data Analysis & BI
LinkedIn: <add your LinkedIn profile link>

#CodvedaJourney #CodvedaExperience #FutureWithCodveda #CodvedaProjects
