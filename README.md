# 🛒 Retail Sales Analysis SQL Project

## 📌 Project Overview
This project performs a comprehensive Exploratory Data Analysis (EDA) on a retail sales data warehouse to uncover key business insights. The analysis focuses on understanding sales trends, customer demographics, and product performance using **SQL Server**.

The analysis covers:
- **Database Exploration**: Checking schema structure and data integrity.
- **Dimensional Analysis**: Analyzing customers by country and gender.
- **Performance Metrics**: Identifying top-selling products and high-value customers.

## 📂 Project Structure
- **`sql_scripts/`**: Contains the SQL codes for database creation and analysis.
- **`datasets/`**: Raw CSV files (Customers, Products, Sales).
- **`assets/`**: Query outputs and visualization screenshots.

## 📊 Key Insights & Findings

### 1. KPI Report
The business has generated significant revenue over the analyzed period (Dec 2010 - Jan 2014).
- **Total Sales**: **$29,356,250**
- **Total Items Sold**: **60,423**
- **Avg. Selling Price**: **$486**
- **Total Orders**: **27,659**

![KPI Report](assets/kpi_summary_report.png)

### 2. Category Performance
The **Bikes** category is the primary revenue driver, significantly outperforming other categories.
- **Bikes Revenue**: **$28.3 Million** (approx. 96% of total sales).
- **Components & Clothing**: Generated lower revenue but contribute to sales volume.

![Category Revenue](assets/revenue_by_category.png)

### 3. Customer Demographics
- **Top Country**: The **United States** leads with **7,482 customers**, followed by Australia (3,591) and the UK (1,913).
- **Gender Balance**: The customer base is nearly evenly split between Male (9,341) and Female (9,128).

![Customer Distribution](assets/customer_distribution_country.png)

### 4. Top Performers
- **Best Selling Product**: `Mountain-200 Black-46` with **$1.37M** in total revenue.
- **Top Customer**: **Jordan Turner**, who has generated **$15,998** in sales.

**Top Products by Revenue:**
![Top Products](assets/top_selling_products.png)

**Top 10 Customers by Revenue:**
![Top Customers](assets/top_10_customers_revenue.png)

## 🛠️ Technical Skills Demonstrated
- **SQL Functions**: `AGGREGATE` (SUM, AVG, COUNT), `WINDOW` (ROW_NUMBER, OVER), `JOIN` (LEFT JOIN).
- **Data Warehousing**: Schema creation (`gold`), Bulk Inserts, and Dimensional Modeling.
- **Data Quality**: Handling NULL values with `COALESCE`.

## 🚀 How to Run
1.  **Setup Database**: Run `sql_scripts/01_database_setup.sql` in SSMS.
    - *Note: Update the CSV file paths in the script to your local directory.*
2.  **Run Analysis**: Execute `sql_scripts/02_eda_queries.sql` to view the insights.

---
**Author**: Sanjay Elagandula
**Tools**: SQL Server Management Studio (SSMS), Excel