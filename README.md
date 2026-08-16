# End-to-End Sales Analysis

## 📊 Project Overview

This project presents an end-to-end sales data analysis workflow using Python, Pandas, Excel, and Power BI.

The objective is to transform raw sales data into meaningful business insights through data cleaning, exploratory analysis, visualization, and interactive dashboard development.

---

## 🎯 Project Objectives

- Clean and prepare the sales dataset using Python and Pandas.
- Explore the dataset and identify important patterns.
- Analyze sales, profit, COGS, and units sold.
- Analyze performance by country, product, segment, and year.
- Create visualizations using Excel.
- Build an interactive Power BI dashboard.
- Identify key business findings.
- Provide data-driven recommendations.

---

## 🗂️ Dataset

The dataset contains **700 records and 16 columns** related to sales performance.

Important fields include:

- Country
- Segment
- Product
- Units Sold
- Sales
- COGS
- Profit
- Date
- Year
- Discount Band
- Discounts
- Gross Sales

The dataset covers sales information for **2013 and 2014**.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and cleaning |
| Pandas | Data manipulation |
| NumPy | Numerical analysis |
| Excel | Pivot Tables and visualization |
| Power BI | Interactive dashboard and DAX |

---

## 🧹 Data Cleaning

The dataset was cleaned using Pandas.

The following steps were performed:

- Checked dataset structure and data types.
- Removed unnecessary spaces from column names.
- Checked for duplicate records.
- Handled missing values in the `Discount Band` column.
- Validated the `Date` column.
- Cleaned text fields.
- Performed final validation.

### Final Dataset

- **Rows:** 700
- **Columns:** 16
- **Missing values after cleaning:** 0
- **Duplicate rows:** 0

---

## 📈 Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Sales | 118.73M |
| Total Profit | 16.89M |
| Total COGS | 101.83M |
| Total Units Sold | 1.13M |
| Profit Margin | 14.23% |

---

## 🔎 Key Findings

### Yearly Performance

Sales increased significantly from approximately **26.42M in 2013** to **92.31M in 2014**.

### Country Performance

The **United States of America** recorded the highest sales among the analyzed countries.

### Product Performance

**Paseo** was the leading product based on both sales and profit.

- Sales: approximately **33.01M**
- Profit: approximately **4.80M**

### Segment Performance

The **Government** segment generated the highest sales at approximately **52.50M**.

---

## 📊 Power BI Dashboard

The Power BI dashboard includes:

- Total Sales
- Total Profit
- Total COGS
- Total Units Sold
- Profit Margin
- Yearly Sales Trend
- Sales by Country
- Sales by Product
- Sales by Segment
- Profit by Product

### Interactive Filters

The dashboard includes slicers for:

- Year
- Country
- Product
- Segment

---

## 💡 Recommendations

1. Continue supporting high-performing products such as Paseo.
2. Focus marketing and customer-retention strategies on strong markets.
3. Investigate COGS and operational costs to improve profit margin.
4. Develop strategies for lower-performing customer segments.
5. Investigate the factors responsible for the strong sales growth in 2014.

---

## 📁 Project Structure

```text
week-4-end-to-end-sales-analysis/
│
├── End-to-End_Sales_Analysis_Report.pdf
├── Sales_Analysis_Results.xlsx
├── Sales_Cleaned.xlsx
├── Sample data (1).xlsx
├── Week_4_End_to_End_Sales_Analysis.ipynb
├── Sales_Analysis_Dashboard.pbix
└── README.md
