# Customer Shopping Behavior Analysis

A data analytics project exploring customer shopping behavior using **Python (EDA)**, **SQL** (business-question queries), and **Power BI** (interactive dashboard).

The project analyzes 3,900 customer transactions to uncover insights into spending patterns, customer segments, product preferences, and subscription behavior to guide strategic business decisions.

## 📊 Project Overview

- **Dataset:** `customer_shopping_behavior.csv` — 3,900 rows, 18 columns covering customer demographics (age, gender, location, subscription status), purchase details (item, category, amount, season, size, color), and shopping behavior (discounts, previous purchases, review ratings, shipping type)
- **Exploratory analysis:** `customer_sales_behviour.ipynb` — Python notebook for data cleaning and EDA
- **SQL analysis:** `customer_query.sql` — 10 business questions answered with SQL
- **Dashboard:** `Customer_behaviour_Dashboard.pbix` — Power BI dashboard visualizing key findings

## 🧹 Data Cleaning & Preparation (Python)

- Loaded and inspected the dataset with `pandas` (`.info()`, `.describe()`)
- Imputed 37 missing values in `review_rating` using the median rating per product category
- Standardized column names to snake_case
- Engineered new features: `age_group` (binned ages) and `purchase_frequency_days`
- Checked `discount_applied` vs `promo_code_used` for redundancy and dropped the duplicate column
- Loaded the cleaned dataset into PostgreSQL for SQL analysis

## 🔍 Business Questions & Key Findings

| # | Question | Finding |
|---|----------|---------|
| 1 | Revenue by gender | Male customers generated **$157,890** in revenue vs. **$75,191** for female customers — roughly 2x |
| 2 | High-spending discount users | **839 customers** used a discount but still spent above the average purchase amount |
| 3 | Top 5 products by rating | Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), Skirt (3.78) |
| 4 | Standard vs. Express shipping | Express shipping customers spend slightly more on average (**$60.48** vs. **$58.46**) |
| 5 | Subscribers vs. non-subscribers | Non-subscribers generate far more total revenue (**$170,436** vs. **$62,645**), though average spend is close ($59.87 vs. $59.49) — subscribers are a much smaller base (1,053 vs. 2,847) |
| 6 | Most discount-dependent products | Hat (50%), Sneakers (49.7%), Coat (49.1%), Sweater (48.2%), Pants (47.4%) of purchases used a discount |
| 7 | Customer segmentation | **Loyal: 3,116** · Returning: 701 · New: 83 — the customer base is overwhelmingly loyal/repeat |
| 8 | Top 3 products per category | e.g., Jewelry/Sunglasses/Belt (Accessories), Blouse/Pants/Shirt (Clothing), Sandals/Shoes/Sneakers (Footwear), Jacket/Coat (Outerwear) |
| 9 | Repeat buyers & subscriptions | Of customers with 5+ previous purchases, most are **not** subscribed (2,518 vs. 958) — repeat purchasing doesn't strongly predict subscription |
| 10 | Revenue by age group | Fairly even across groups: Young Adult ($62,143), Middle-aged ($59,197), Adult ($55,978), Senior ($55,763) |

## 📈 Dashboard (Power BI)

Interactive dashboard with filters for subscription status, gender, category, and shipping type. Headline metrics: **3.9K customers**, **$59.76 average purchase amount**, **3.75 average review rating**, plus breakdowns of revenue and sales by category and age group, and the subscriber split (27% Yes / 73% No).

## 🛠️ Tools & Technologies

- **Python** (Pandas, Jupyter Notebook) — data cleaning, feature engineering, EDA
- **MySQL** — aggregate queries, subqueries, CTEs, window functions
- **Power BI** — interactive dashboard for visualizing trends

## 🚀 How to Explore This Project

1. **Notebook:** Open `customer_sales_behviour.ipynb` in Jupyter to see the data cleaning and EDA steps.
2. **MySQL:** Load `customer_shopping_behavior.csv` into a MySQL database (e.g., MySQL) as a table named `customer`, then run the queries in `customer_query.sql`.
3. **Dashboard:** Open `Customer_behaviour_Dashboard.pbix` in Power BI Desktop to interact with the visualizations.

## 💡 Business Recommendations

- **Boost subscriptions** — promote exclusive benefits, since subscribers currently make up only 27% of customers
- **Build loyalty programs** — reward repeat buyers to convert more of the "Returning" segment into "Loyal"
- **Review discount policy** — several products rely on discounts for ~50% of sales; balance promotional lift against margin
- **Feature top-rated products** (Gloves, Sandals, Boots) in marketing campaigns
- **Target high-revenue segments** — Young Adults and Express-shipping users skew toward higher spend

## 👤 Author

**Shalini Pandey**
[GitHub](https://github.com/Shalinipandey11)
