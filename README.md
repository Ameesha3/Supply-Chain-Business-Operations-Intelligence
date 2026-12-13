
# Supply Chain Analytics | Python & Power BI

## Project Overview

This project analyzes supply chain operations to understand sales performance, inventory levels, warehouse activity, supplier lead times, demand forecast accuracy, and product profitability.

Using Python for data cleaning, validation, exploratory data analysis, and business analysis, followed by Power BI for interactive reporting, the project transforms daily supply chain records into business-focused insights.

The analysis focuses on identifying products and warehouse combinations requiring inventory attention, understanding regional and product revenue contribution, evaluating historical demand forecast performance, and comparing promotion and non-promotion sales activity.

## Business Objectives

- Evaluate overall sales and revenue performance.
- Identify high-performing products and regions.
- Monitor warehouse inventory against reorder thresholds.
- Identify SKU-warehouse combinations with repeated threshold exposure.
- Compare supplier lead times.
- Evaluate actual demand against supplied forecasts.
- Analyze estimated product gross profit and gross margin.
- Compare sales performance during promotion and non-promotion periods.

## Dataset Overview

| Attribute | Details |
|---|---|
| Dataset | Supply Chain Dataset |
| Time Period | 1 January – 30 December 2024 |
| Total Records | 91,250 |
| Original Source Columns | 15 |
| Derived Analysis Columns | 15 |
| Total Prepared Columns | 30 |
| SKUs | 50 |
| Warehouses | 5 |
| Regions | 4 |
| Suppliers | 10 |
| Observed Dates | 365 |

The dataset contains daily product and warehouse-level information, including sales, inventory, supplier lead time, reorder points, order quantities, costs, prices, promotions, and demand forecasts.

## Tools & Technologies

- **Python:** Data processing and analysis
- **Pandas & NumPy:** Data cleaning, transformation, feature engineering and aggregation
- **Matplotlib & Seaborn:** Exploratory data visualization
- **Power BI:** Interactive dashboards and KPI reporting
- **DAX:** Measures and calculated metrics
- **Jupyter Notebook:** Analytical workflow

## Project Workflow

### 1. Data Profiling and Validation — Python

- Inspected dataset structure, data types, unique values and descriptive statistics.
- Validated date coverage and daily SKU-warehouse combinations.
- Checked duplicate records and duplicate business keys.
- Examined inventory levels against reorder points.
- Investigated stockout and replenishment indicators.
- Identified missing values and statistically unusual observations.

### 2. Data Cleaning and Feature Engineering — Python

Created analytical fields including:

- Revenue Value = Units Sold × Unit Price
- Estimated Product Cost = Units Sold × Unit Cost
- Estimated Gross Margin = Revenue − Estimated Product Cost
- Forecast Error = Demand Forecast − Units Sold
- Absolute Forecast Error
- Forecast Error Percentage
- Month, Month Number, Quarter and Year
- Inventory Status and Replenishment Status
- Estimated Inventory Value

Undefined percentage values caused by zero denominators were retained as missing values rather than replaced with zero.

### 3. Exploratory Data Analysis — Python

Analyzed:

- Monthly revenue and unit sales trends.
- Regional sales and revenue contribution.
- SKU-level revenue performance.
- Warehouse inventory and recorded order quantities.
- Supplier average lead times.
- Inventory valuation by warehouse.
- SKU-warehouse reorder-threshold exposure.
- Actual versus forecast demand.
- Estimated product gross profit and margin.
- Promotion versus non-promotion sales.

### 4. Interactive Dashboard — Power BI

The Power BI report contains three pages:

**Page 1 — Supply Chain Performance Overview**
- Total Revenue
- Total Units Sold
- Estimated Gross Profit
- Gross Margin Percentage
- Average Inventory
- Forecast WAPE
- Monthly Revenue Trend
- Revenue by Region
- Top 10 Products by Revenue

**Page 2 — Inventory & Warehouse Analysis**
- Average Inventory
- Average Reorder Point
- Threshold Exposure Percentage
- Average Inventory by Warehouse
- Inventory Level versus Reorder Point
- Top SKU-Warehouse Combinations by Threshold Exposure
- Estimated Inventory Value by Warehouse
- Recorded Order Quantity by Region

**Page 3 — Demand, Supplier and Product Analysis**
- Forecast MAE
- Forecast WAPE
- Average Supplier Lead Time
- Actual versus Forecast Demand Trend
- Promotion versus Non-Promotion Sales
- Top SKUs by Estimated Gross Profit
- Average Lead Time by Supplier
- SKU-Level Performance
- Top SKUs by Forecast MAE

Interactive slicers allow users to explore the report by date, SKU, region, warehouse, supplier and promotion status, depending on the report page.

## Key Business Insights

### 1. Overall Sales and Financial Performance

- Total estimated revenue was **33.43 million**.
- Total units sold reached **1,829,979**.
- Estimated gross profit was **11.09 million**.
- Overall estimated gross margin was approximately **33.17%**.

**Business Implication:** These metrics establish a baseline for monitoring sales performance, product economics and operational activity.

### 2. Regional Performance

- North generated the highest revenue at **8.41 million**.
- East recorded the highest unit sales at **459,961 units**.
- Regional revenue was relatively close across the four regions.

**Business Implication:** Maintain balanced regional monitoring while investigating the factors behind differences in revenue per unit and sales volume.

### 3. Product Revenue Performance

- SKU_38 generated the highest revenue at **1.06 million**.
- It contributed approximately **3.16%** of total revenue.
- SKU_40 and SKU_11 were the next two highest-revenue products.

**Business Implication:** Include leading products in inventory planning and monitor their sales and stock positions regularly.

### 4. Inventory and Warehouse Monitoring

- WH_2 recorded the highest average inventory level at approximately **491.49 units**.
- WH_3 recorded the lowest average inventory level at approximately **455.56 units**.
- WH_5 / SKU_18 experienced the highest reorder-threshold exposure: **24 days out of 365 (6.58%)**.

**Business Implication:** Prioritize SKU-warehouse combinations with repeated reorder-threshold exposure for inventory review and replenishment monitoring.

### 5. Supplier Lead-Time Analysis

- SUP_4 recorded the highest average lead time at **8.64 days**.
- SUP_8 followed with an average of **8.50 days**.

**Business Implication:** Review supplier lead-time patterns when planning replenishment buffers and evaluating purchasing schedules.

### 6. Demand Forecast Performance

- Mean Absolute Error (MAE): **2.38 units**
- Root Mean Squared Error (RMSE): **2.99 units**
- Weighted Absolute Percentage Error (WAPE): **11.87%**
- Average Forecast Bias: approximately **+0.0275 units**

**Business Implication:** Use forecast error monitoring to identify products that may require closer demand-planning review.

### 7. Promotion Analysis

- Average units sold per record were approximately **19.50** for non-promotion records.
- Average units sold per record were approximately **24.91** for promotion records.
- Promotion records represented approximately **12.67%** of total revenue.

**Business Implication:** Promotion periods warrant further investigation for sales planning and product-level evaluation. The comparison is descriptive and does not establish that promotions caused higher sales.

### 8. Product Profitability

- SKU_38 generated the highest estimated gross profit at approximately **368,630.97**.
- SKU_39 had the highest gross margin percentage among the top 10 products by estimated gross profit, at approximately **39.33%**.

**Business Implication:** Evaluate product performance using both gross profit contribution and gross margin percentage rather than revenue alone.

## Data Quality and Validation Summary

| Validation | Result |
|---|---:|
| Total Records | 91,250 |
| Total Prepared Columns | 30 |
| Missing Source Values | 0 |
| Exact Duplicate Rows | 0 |
| Duplicate Business Keys | 0 |
| Missing Derived Values | 1,240 |
| Unique Stockout Flag Values | 1 |

The 1,240 missing derived values occur in percentage calculations for records with zero units sold. These percentages are undefined because their denominators are zero.

The dataset contains 365 observed dates from 1 January to 30 December 2024. The analysis uses this supplied coverage period.

## Business Recommendations

1. **Inventory monitoring:** Review SKU-warehouse combinations with repeated inventory levels at or below reorder points.
2. **Demand planning:** Monitor forecast error and bias at SKU level to identify products requiring additional review.
3. **Supplier planning:** Review higher average lead-time suppliers when setting replenishment buffers.
4. **Product strategy:** Evaluate both revenue contribution and estimated gross margin before prioritizing products.
5. **Promotion evaluation:** Investigate promotion performance by SKU, region and time period before making promotional decisions.
6. **Warehouse review:** Compare inventory levels, estimated inventory valuation and sales activity before considering stock redistribution.

## Limitations

- The `Stockout_Flag` column contains only the value 0, so actual stockout performance cannot be evaluated reliably.
- Inventory at or below the reorder point is used as a monitoring indicator, not proof of a stockout.
- Supplier reliability cannot be determined because actual delivery dates and promised delivery dates are unavailable.
- Recorded order quantities do not confirm that orders were received.
- Promotion comparisons are observational and do not establish causality.
- Estimated gross profit is calculated using unit price and unit cost. It excludes operating expenses and other costs, so it is not net profit.
- The dataset does not specify a currency.
- Forecast metrics evaluate the supplied forecast against observed sales; they do not represent an independently trained forecasting model.
- The dataset covers 1 January to 30 December 2024.

## Conclusion

This project demonstrates an end-to-end supply chain analytics workflow using Python and Power BI. It combines data validation, feature engineering, exploratory analysis, operational KPI evaluation and interactive business reporting.

The analysis highlights differences in product and regional performance, inventory threshold exposure, supplier lead times, forecast accuracy and estimated product profitability. The resulting dashboard provides a structured view of supply chain performance and supports further investigation into inventory planning, demand monitoring and operational decisions.

## Repository Structure

```text
Supply-Chain-Analytics/
│
├── data/
│   └── supply_chain_dataset1.csv
│
├── notebooks/
│   └── Supply_chain_data_profiling.ipynb
│
├── dashboard/
│   ├── Supply_Chain_Dashboard.pbix
│   └── screenshots/
│
├── README.md
└── requirements.txt
```

*Update the folder and file names above to match the actual GitHub repository before publishing.*
