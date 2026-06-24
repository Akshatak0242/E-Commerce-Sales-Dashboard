# 📊 E-Commerce Sales Analytics Dashboard — Power BI

An end-to-end Power BI project analyzing e-commerce order data — order trends, profitability, payment behavior, and regional performance — built with a star-schema data model and custom DAX measures.

## 🔍 Overview

This dashboard answers core retail-analytics questions:
- How are sales and profit trending month over month?
- Which categories and sub-categories drive revenue vs. profit?
- How does payment mode affect order behavior?
- Which states/cities contribute most to sales?

The report started as a stakeholder-style **dashboard audit** (fixing untitled visuals, missing KPI trend context, and duplicate labels) and was then extended with custom **DAX measures** for trend analysis and KPI cards with conditional formatting.

## 🗂️ Data Model

Two tables joined on `Order ID` (one-to-many):

**`orders.csv`** (500 rows) — one row per order
| Column | Description |
|---|---|
| Order ID | Unique order identifier (e.g. `B-26055`) |
| Order Date | Date the order was placed (2018) |
| CustomerName | Customer full name |
| State | Indian state |
| City | City |

**`order_details.csv`** (1,500 rows) — one row per line item
| Column | Description |
|---|---|
| Order ID | Foreign key to `orders.csv` |
| Amount | Order line revenue (₹) |
| Profit | Order line profit (₹) |
| Quantity | Units sold |
| Category | Product category (Electronics / Furniture / Clothing) |
| Sub-Category | Product sub-category |
| PaymentMode | COD / EMI / Credit Card / Debit Card / UPI |

A `Calendar` table was added to the model for proper time-intelligence (month-over-month DAX measures).

## ⚙️ Key DAX Measures

- **Month-over-Month trend indicators** — base measures + arrow/label measures built on the Calendar table
- **Profit Margin % KPI card** with conditional formatting (red/green thresholds)
- Standard aggregations: Total Sales, Total Profit, Order Count, Avg Order Value

## 🛠️ Tech Stack

`Power BI` · `DAX` · `Data Modeling (Star Schema)` · `Power Query`

## 📁 Repo Structure

```
├── Report.pbix          # Power BI report file
├── data/
│   ├── orders.csv
│   └── order_details.csv
└── screenshots/         # Dashboard page exports (PNG)
```

## ▶️ How to Use

1. Clone the repo
2. Open `Report.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/)
3. If prompted, repoint the data source to the `data/` folder

## 📌 Notes

Dataset covers FY2018, 19 states, 3 product categories. This is a practice/portfolio dataset — no real customer data is included.

---
**Author:** Akshat Khandelwal | Data Analyst
