# 🛍️ E-Commerce Analytics — End-to-End Business Intelligence

> **A comprehensive EDA project merging 6 real-world datasets from Brazil's largest e-commerce platform (Olist) — covering customer behavior, product performance, payment trends, delivery efficiency, and customer satisfaction, with statistical hypothesis testing using ANOVA.**

---

## 📌 Project Overview

This project performs a **full-scale business intelligence analysis** on Olist — Brazil's largest e-commerce marketplace. By merging 6 relational datasets into a single analytical DataFrame, it uncovers the operational and behavioral drivers of customer satisfaction, revenue, and delivery performance — producing **22 structured business insights** and statistically validated recommendations.

**Analyst:** Jawad Khan — Aspiring Data Analyst  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jawad%20Khan-blue?logo=linkedin)](https://www.linkedin.com/in/jawad-khan-133755408)
[![GitHub](https://img.shields.io/badge/GitHub-jawad--khan710-black?logo=github)](https://github.com/jawad-khan710)

---

## 🎯 Problem Statement

E-commerce platforms generate massive volumes of customer, payment, delivery, and review data — but turning that data into decisions is hard. This project answers:

- What drives customer satisfaction and repeat purchases?
- Which product categories generate the most revenue?
- How does delivery performance affect ratings?
- Do installment payments lead to higher spending?
- Are there regional differences in customer value?

---

## 📂 Project Structure

```
ecommerce-analysis/
│
├── E-comerce_Analysis.ipynb              # Full analysis notebook (22 insights)
├── olist_orders_dataset.csv              # Order-level data
├── olist_order_items_dataset.csv         # Item-level data
├── olist_customers_dataset.csv           # Customer data
├── olist_order_payments_dataset.csv      # Payment data
├── olist_order_reviews_dataset.csv       # Review scores
├── olist_products_dataset.csv            # Product catalog
├── requirements.txt                      # Python dependencies
└── README.md                             # Project documentation
```

> ⚠️ **Dataset Note:** Datasets are from the [Kaggle — Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Download and place all CSVs in the root folder before running the notebook.

---

## 🗃️ Datasets Used (6 Merged)

| Dataset | Description |
|---------|-------------|
| `olist_orders_dataset` | Order status, timestamps, delivery dates |
| `olist_order_items_dataset` | Products per order, price, freight |
| `olist_customers_dataset` | Customer location and unique IDs |
| `olist_order_payments_dataset` | Payment type, installments, value |
| `olist_order_reviews_dataset` | Customer review scores (1–5) |
| `olist_products_dataset` | Product categories and dimensions |

All 6 datasets are merged into a single `final_df` for unified analysis.

---

## 🔧 Tech Stack

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-lightblue?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-1.26-orange?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-blueviolet)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13-teal)
![Plotly](https://img.shields.io/badge/Plotly-5.0-lightblue?logo=plotly)
![SciPy](https://img.shields.io/badge/SciPy-ANOVA%20Testing-blueviolet?logo=scipy)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

---

## 🔄 Project Workflow

```
6 CSV Datasets
      ↓
1. Data Merging
   • Left-joined all 6 datasets on order_id / customer_id / product_id
   • Dropped 19 irrelevant columns
      ↓
2. Data Cleaning
   • Removed 12,529 duplicate rows
   • IQR outlier clipping on all numerical columns
     (data not normally distributed → Z-score not appropriate)
   • Dropped remaining rows with missing values
      ↓
3. Business Overview KPIs
   • Total orders, customers, sellers, revenue, avg order value
   • Monthly order trend (2016–2018)
      ↓
4. Customer Behavior Analysis
   • Top 10 states by customer count
   • Distribution of customer order values
   • Repeat vs one-time customer revenue contribution
      ↓
5. Sales & Product Analysis
   • Top 10 revenue-generating categories
   • Top 10 most-ordered categories
   • Average order value by category
      ↓
6. Payment Behavior Analysis
   • Payment method distribution
   • Avg spending by installment count
   • Avg order value by payment type
      ↓
7. Delivery Analysis
   • Engineered: delivery_time & delay (in days)
   • Average delivery time distribution
   • Late delivery rate calculation
      ↓
8. Customer Satisfaction Analysis
   • Review score distribution
   • Delay vs review score relationship
   • Lowest-rated product categories
      ↓
9. Correlation & Pattern Analysis
   • Delivery time vs review score (boxplot)
   • Price vs review score
   • Payment type vs satisfaction
   • Correlation heatmap (delivery, delay, price, payment, review)
      ↓
10. Hypothesis Testing (ANOVA)
    • Do installments increase spending? ✅ Significant (p < 0.05)
    • Do regions generate different customer values? ✅ Significant (p < 0.05)
```

---

## 📊 Business KPIs Computed

| KPI | Value |
|-----|-------|
| Total Orders | Computed from merged dataset |
| Total Customers | Unique customer count |
| Total Revenue | Sum of all payment values |
| Average Order Value | Per-order mean payment |
| Late Delivery Rate | ~6.7% of all orders |
| Average Delivery Time | ~12 days |
| 5-Star Review Share | >60% of all reviews |

---

## 💡 Key Insights (22 Total)

| # | Insight |
|---|---------|
| 1 | Strong order growth from 2016–2018; major spike in late 2017 |
| 2 | State **SP** has the highest customer concentration |
| 3 | Revenue is unevenly distributed — most customers spend small amounts |
| 4 | Majority of revenue comes from **one-time customers** — loyalty gap identified |
| 5 | **cama_mesa_banho** is the highest revenue-generating category (~$1.3M) |
| 6 | Same category leads in order volume — explains its revenue dominance |
| 7 | PCs and portables have fewer orders but very high average spend |
| 8 | **Credit card** is the dominant payment method |
| 9 | Higher installment counts correlate with higher payment values |
| 10 | Credit card used for both small and large payments; others only for small |
| 11 | Average delivery time ~12 days; most orders within moderate window |
| 12 | **6.7% of orders are delivered late** — logistics improvement opportunity |
| 13 | >60% of reviews are 5-star — strong overall satisfaction |
| 14 | Delays of 6–13 days directly reduce review scores |
| 15 | Certain categories consistently receive low ratings |
| 16 | Higher review scores correlate with shorter delivery times |
| 17 | Weak relationship between price and review score |
| 18 | Debit card users report highest satisfaction scores |
| 19 | Delivery time and delay have the strongest negative impact on reviews |
| 20 | **ANOVA: Installments significantly increase spending** (p < 0.05) |
| 21 | **ANOVA: Region significantly affects customer value** (p < 0.05) |
| 22 | Delivery performance is the #1 operational driver of customer satisfaction |

---

## 🏪 Business Recommendations

- **Improve logistics** in underperforming regions to reduce the 6.7% late delivery rate
- **Target repeat customer campaigns** — most revenue comes from one-time buyers
- **Promote installment payment options** — statistically proven to increase order value
- **Monitor lowest-rated categories** for quality or fulfillment issues
- **Prioritize debit card infrastructure** — highest satisfaction scores observed

---

## 🚀 Future Improvements

- [ ] Build an **interactive dashboard** with Plotly Dash or Power BI
- [ ] Add **customer segmentation** using RFM (Recency, Frequency, Monetary) analysis
- [ ] Apply **time series forecasting** to predict monthly order volume
- [ ] Extend ANOVA with **post-hoc Tukey tests** for region comparisons
- [ ] Build a **delivery delay prediction model**

---

## ⚙️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/jawad-khan710/ecommerce-analysis.git
cd ecommerce-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download datasets from Kaggle
# https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
# Place all 6 CSV files in the root folder

# 4. Launch the notebook
jupyter notebook E-comerce_Analysis.ipynb
```

---

## 📬 Connect with Me

> *This project is part of my Data Analytics & Machine Learning learning journey.*  
> *Open to feedback, collaboration, and opportunities!*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/jawad-khan-133755408)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/jawad-khan710)
