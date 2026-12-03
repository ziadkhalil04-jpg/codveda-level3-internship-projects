# Zara Sales Performance Dashboard (Power BI)

An interactive-style sales overview of 250 Zara products, built with Power BI Desktop as part of the **Codveda Data Analytics Internship (Level 3, Task 2)**.

![Dashboard preview](screenshots/dashboard.png)

## Objective
Give a quick, one-page view of how Zara products perform: how many units were sold, how much revenue they generated, and which product types, sections and store positions drive the results.

## Dataset
`zara.csv`: 250 products scraped on 19 Feb 2024 (one snapshot, no time series).

| Column | Used for |
|---|---|
| `Sales Volume` | Units sold |
| `price` | Unit price (USD) |
| `Revenue` | Calculated column: `price x Sales Volume` |
| `terms` | Product type: jackets, jeans, shoes, sweaters, t-shirts |
| `section` | MAN / WOMAN |
| `Product Position` | Aisle / End-cap / Front of Store |
| `Product ID` | Counting products |

## Data preparation (Power Query)
- Loaded the CSV and checked data types (numbers for `price` and `Sales Volume`).
- Removed columns with no analytical value: `brand`, `currency`, `Product Category` (single value each), plus text-only columns not used in the report.
- Confirmed there are no missing values and no duplicate rows.
- Created the `Revenue` column to measure business value, not just units.

## Dashboard contents

**KPI cards**
| Card | What it shows |
|---|---|
| Total Sales | Total units sold |
| Total Revenue | Total revenue (price x units) |
| Total Products | Number of products in the catalog |
| Men's Products | Products in the MAN section |
| Women's Products | Products in the WOMAN section |

**Visuals**
| Visual | Question it answers |
|---|---|
| Column chart: Sales Volume by Product Position | Which store position sells the most units? |
| Pie chart: Revenue by Product Type | Which product types generate the revenue? |
| Bar chart: Revenue by Section | How does revenue split between men and women? |
| Matrix: Sales and revenue by gender | Detailed numbers per section |

## Key insights
- **Total:** 455,556 units sold and about **$38.1M** in revenue across 250 products.
- **Jackets dominate:** they bring **67%** of revenue (138 of 250 products). Jeans contribute only about 2%.
- **Men's section leads:** MAN generates about **91%** of revenue (216 products, about $34.8M) versus about $3.3M for WOMAN.
- **Aisle sells the most:** 177K units, ahead of End-cap (149K) and Front of Store (129K).
- **Promotion makes little difference:** average sales per product are about 1,824 units with a promotion and 1,821 without.

## Limitations
- Single snapshot (one scrape date), so no trend or seasonality analysis is possible.
- Small sample (250 products).
- The WOMAN section contains only sweaters (34 products), so section comparisons are not like-for-like.

## How to open
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open `Zara_Sales_Dashboard.pbix`.
3. If Power BI asks for the data source, point it to `zara.csv`.

## Tools
Power BI Desktop, Power Query, DAX.

## Author
**Ziad ElSayed** | Business Information Systems graduate | Data Analysis & BI
LinkedIn: <add your LinkedIn profile link>

#CodvedaJourney #CodvedaExperience #FutureWithCodveda #CodvedaProjects
