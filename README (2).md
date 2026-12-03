# 🛒 Olist E-Commerce Analytics: End-to-End Data Analysis Project

> **From raw CSVs to business recommendations**: data mapping in Excel, business analysis in SQL, and cleaning, EDA and insights in Python, built on a real-world Brazilian e-commerce dataset.

![Excel](https://img.shields.io/badge/Excel-Data%20Mapping-217346?logo=microsoftexcel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-SQL%20Analysis-4479A1?logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20Seaborn-3776AB?logo=python&logoColor=white)

---

## 📌 Table of Contents
1. [Project Overview](#-project-overview)
2. [Business Problem](#-business-problem)
3. [Dataset](#-dataset)
4. [Tech Stack](#-tech-stack)
5. [Project Workflow](#-project-workflow)
6. [Key Findings](#-key-findings)
7. [Business Recommendations](#-business-recommendations)
8. [Skills Demonstrated](#-skills-demonstrated)

---

## 🎯 Project Overview

Olist is a Brazilian marketplace that connects small sellers with customers across the country. This project analyses **~99K orders, ~112K order items, ~3K sellers and ~33K products** to answer questions that an e-commerce business cares about: *Where does revenue come from? How reliable is delivery? What drives customer satisfaction? How do customers pay?*

The same dataset is analysed with **three tools**, each used for what it does best, so the project mirrors how analysis is handled in a real team:

| Phase | Tool | Purpose |
|---|---|---|
| 1. Data understanding | **Excel** | Data dictionary, key/relationship mapping, data-quality profile for all 9 tables |
| 2. Business analysis | **MySQL** | Relational schema, data loading, validation checks, 14 business queries |
| 3. Cleaning, EDA and storytelling | **Python** | Cleaning pipeline, exploratory analysis, KPI scorecard, geospatial distance analysis |

---

## 💼 Business Problem

Management needs a clear view of marketplace performance in order to:

- **Sales:** identify the strongest product categories, states and seasonal peaks
- **Customers:** understand repeat-purchase behaviour and revenue per customer by region
- **Sellers:** spot high performers and under-performing sellers
- **Operations:** measure delivery speed, lateness and the order pipeline
- **Experience:** find out what drives low review scores
- **Payments:** understand preferred payment methods and instalment behaviour

---

## 📂 Dataset

[Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce): 9 relational tables, 2016–2018.

| Table | Rows | Description |
|---|---:|---|
| `customers` | 99,441 | Customer IDs and location |
| `orders` | 99,441 | Order lifecycle and timestamps |
| `order_items` | 112,650 | Items, price and freight per order |
| `order_payments` | 103,886 | Payment type, instalments, value |
| `order_reviews` | 99,224 | Review scores and comments |
| `products` | 32,951 | Product attributes and category |
| `sellers` | 3,095 | Seller location |
| `geolocation` | 1,000,163 | Zip-code coordinates |
| `product_category_name_translation` | 71 | Portuguese → English categories |

### Entity-Relationship Diagram
![ER Diagram](02_SQL_Analysis/03_Olist_ER_Diagram.png)

---

## 🧰 Tech Stack

- **Excel**: data mapping, data-quality profiling
- **MySQL 8.0**: DDL, `LOAD DATA INFILE`, joins, CTE-style subqueries, window functions (`SUM() OVER()`), `COALESCE`, date functions
- **Python**: `pandas`, `numpy`, `matplotlib`, `seaborn` (Jupyter Notebooks)

---

## 🔄 Project Workflow

### 1️⃣ Excel: Data Mapping and Quality Profiling
Before writing any code, I documented the dataset in three sheets:
- **Data_Asset_Overview**: each table's description, grain (what one row represents) and intended analytical use
- **Data_Mapping**: every column with its data type, primary/foreign keys and referenced table
- **Data_Quality_Profile**: row count, column count, null % and duplicate % for all 9 tables, with a remark per table

Notable findings: `geolocation` had a **26.18% duplicate rate**, `order_reviews` had **21% nulls** (optional comment fields), and `orders` had **0.62% nulls** (mostly undelivered or cancelled orders).

### 2️⃣ SQL: Database Design and Business Analysis (MySQL)
**Setup and validation**
- Designed a normalised schema with **9 tables, primary keys, composite keys and foreign key constraints**
- Loaded the CSVs with `LOAD DATA INFILE`, converting empty strings to `NULL` with `NULLIF` so dates and numbers load cleanly
- Validated the load with row-count and column-count checks against `INFORMATION_SCHEMA`

**Business analysis** (each query is written with the business question and *"how it helps"* documented in the script)

| Area | Questions answered |
|---|---|
| **Sales and customers** | Revenue by category and state · monthly revenue and AOV trend · repeat vs one-time customers and their spend · states with many customers but low revenue per customer |
| **Products and sellers** | Revenue vs order count by category · high-volume but low-rated categories (min. 100 orders) · top sellers by revenue and volume · sellers with several products but low sales |
| **Delivery and operations** | Average delivery time by state and seller · approval-to-delivery time by state · order-status pipeline (% share) · payment methods and average transaction value |

### 3️⃣ Python: Cleaning, EDA and Insights

**Notebook 01: Data Cleaning and Preparation**
- Loaded and inspected all 9 raw datasets
- Handled missing values, fixed data types (dates → `datetime`)
- Removed **261,831 duplicate** geolocation rows (1,000,163 → 738,332)
- Flagged outliers in `price`, `freight_value` and `payment_value` with the **IQR method** but deliberately **kept them**, since high-value orders in e-commerce are genuine business events rather than errors
- Translated product categories to English and merged 7 tables into a single `master_df`

**Notebook 02: EDA and Business Analysis**
- Sales: revenue by category and monthly trend
- Delivery: delivery time, delay vs estimated date, delivery status vs review score
- Payments: payment-type mix, instalment behaviour, value by type (de-duplicated to avoid double counting after the merge)
- Satisfaction: review-score distribution, best and worst rated categories
- Geography: revenue, orders and delivery time by state

**Notebook 03: Insights and Visualisation**
- KPI scorecard
- Presentation-ready charts
- **Haversine buyer–seller distance** calculation using geolocation coordinates, correlated with delivery time
- Written business insights and recommendations

---

## 📊 Key Findings

### KPI Snapshot
| Metric | Value |
|---|---|
| Total orders | **99,441** |
| Average delivery time | **12.0 days** |
| Late-delivery rate (vs estimated date) | **6.3%** |
| Average review score | **4.09 / 5** |

### 1. Revenue is concentrated in a handful of categories and states
- Top categories by revenue: **health & beauty, watches & gifts, bed/bath/table, sports & leisure, computers & accessories**
- **São Paulo (SP)** alone accounts for **~42% of all orders**, and **SP + RJ + MG together ~67%**

### 2. Strong growth through 2017, then a plateau
- Monthly revenue climbed steadily from early 2017 and **peaked in November 2017** (consistent with Black Friday), then held a stable plateau through mid-2018
- The sharp drop after Aug 2018 reflects **incomplete data**, not a real decline

### 3. Late delivery is the clearest driver of bad reviews
| Delivery status | Avg review score |
|---|---:|
| On time / early | **4.21** |
| Slightly late (1–5 days) | **2.94** |
| Very late (6+ days) | **1.74** |

Roughly 58% of reviews are 5-star, but **~11.5% are 1-star**, and many of those trace back to delivery problems.

### 4. Delivery speed varies sharply by region
- Average delivery time: **SP ≈ 8.3 days** vs **BA ≈ 18.7 days**, more than double
- Buyer–seller distance (median ~432 km) has a **moderate correlation (0.39)** with delivery time, so distance matters but is not the whole story; carrier performance and regional infrastructure likely matter too

### 5. Customers love instalments
- **Credit card ≈ 74%** of payments, **boleto ≈ 19%**, voucher and debit card far less
- Credit card also has the **highest average transaction value (≈ R$163 vs R$145 for boleto)**, which suggests instalments support bigger baskets
- Most customers pay in one instalment, but a meaningful share split across 2–10

### 6. Some high-volume categories under-deliver on satisfaction
- Lowest rated (min. 100 orders): **office furniture (3.53)**, **men's fashion (3.55)**, **fixed telephony (3.67)**
- Highest rated: **books (4.44)**, **food and drink (4.32)**, **luggage accessories (4.30)**

---

## 💡 Business Recommendations

1. **Fix logistics in high-revenue, slow regions first.** Prioritise states where delivery time is long *and* order volume is high.
2. **Root-cause "very late" orders (6+ days).** They show the steepest fall in review scores, so reducing them has the largest customer-experience payoff.
3. **Pilot regional fulfilment hubs** for distant buyer–seller pairs, since distance is moderately correlated with delivery time.
4. **Set realistic delivery estimates** for slow regions so customer expectations match what logistics can deliver.
5. **Audit low-rated, high-volume categories** (e.g. office furniture) for product quality and listing accuracy.
6. **Keep instalment options prominent** at checkout, given their link with higher order values.

---

## 🧠 Skills Demonstrated

- **Data modelling:** ER design, primary/foreign keys, grain definition
- **SQL:** multi-table joins, aggregations, window functions, subqueries, data validation
- **Python:** data cleaning, outlier handling, EDA, feature engineering (delivery delay, haversine distance), visualisation
- **Data quality:** profiling, deduplication, null-handling decisions with clear reasoning
- **Business thinking:** every analysis is tied to a business question and ends with an actionable recommendation
