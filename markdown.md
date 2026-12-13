# Supply Chain Analytics | Python & Power BI

## Project Overview

This project analyzes supply chain operations across products, warehouses, regions and suppliers using Python and Power BI.

The objective is to evaluate sales performance, inventory levels, reorder-point exposure, demand forecast accuracy, supplier lead times and estimated product profitability.

The analysis transforms raw operational data into business insights that can support inventory monitoring, demand planning, supplier planning and product-performance decisions.

## Business Objectives

- Analyze overall revenue and sales performance.
- Identify high-performing products and regions.
- Evaluate inventory levels against reorder points.
- Identify SKU–warehouse combinations with higher reorder-threshold exposure.
- Measure demand forecast accuracy.
- Compare supplier lead times.
- Analyze estimated product profitability.
- Compare sales performance during promotion and non-promotion periods.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data profiling, cleaning, validation and exploratory analysis |
| Pandas & NumPy | Data manipulation and calculations |
| Matplotlib & Seaborn | Exploratory data visualization |
| Power BI | Interactive dashboard and business reporting |
| DAX | KPI calculations and analytical measures |

## Dataset Overview

| Attribute | Details |
|---|---|
| Total records | 91,250 |
| Total columns | 30 |
| Original source columns | 15 |
| Derived analysis columns | 15 |
| Date range | 01 January 2024 – 30 December 2024 |
| Products | 50 SKUs |
| Warehouses | 5 |
| Regions | 4 |

### Data Quality Summary

- No missing values in the 15 original source columns.
- No exact duplicate records.
- No duplicate business keys.
- No missing date values.
- One calendar date, 31 December 2024, is outside the dataset's observed date range and was excluded.
- The stockout flag contains only one unique value (`0`), making it unsuitable for stockout-performance analysis.
- Derived columns contain 1,240 missing values. These are distinguished from missing values in the original source data.

## Python Analysis Workflow

### 1. Data Profiling and Quality Assessment
- Inspected dataset dimensions, column names and data types.
- Checked missing values and duplicate records.
- Validated business keys and date coverage.
- Examined numerical distributions and potential outliers.
- Evaluated the usability of operational flags.

### 2. Data Cleaning and Feature Engineering
- Prepared the dataset for analysis.
- Created derived analytical fields.
- Calculated revenue, estimated product cost and estimated gross profit.
- Derived forecast error and absolute forecast error.
- Created time-based fields for monthly and quarterly analysis.
- Calculated inventory and reorder-threshold indicators.

### 3. Exploratory Data Analysis

**Sales and Revenue Analysis**
- Revenue and units sold by region.
- Monthly revenue trends.
- Product-level sales performance.

**Inventory Analysis**
- Average inventory by warehouse.
- Inventory comparison with reorder points.
- Reorder-threshold exposure.
- Estimated inventory valuation.

**Demand Forecast Analysis**
- Mean Absolute Error (MAE).
- Weighted Absolute Percentage Error (WAPE).
- SKU-level forecast error analysis.
- Forecast bias.

**Supplier Analysis**
- Average lead time by supplier.
- Supplier lead-time comparisons.

**Product Profitability**
- Estimated gross profit by SKU.
- Estimated gross margin percentage.
- Top-performing products.

**Promotion Analysis**
- Average units sold during promotion and non-promotion periods.
- Revenue and unit-sales comparisons.

## Power BI Dashboard

The interactive Power BI report contains three analytical pages.

### Page 1: Supply Chain Performance Overview

**KPIs**
- Total Revenue
- Total Units Sold
- Estimated Gross Profit
- Gross Margin %
- Average Inventory
- Forecast WAPE %

**Visualizations**
- Monthly Revenue Trend
- Revenue by Region
- Top 10 Products by Revenue

**Purpose:** Provides an executive-level view of overall business performance, regional contribution and product revenue.

### Page 2: Inventory & Warehouse Analysis

**KPIs**
- Average Inventory
- Average Reorder Point
- Threshold Exposure %

**Visualizations**
- Average Inventory by Warehouse
- Inventory Level vs Average Reorder Point
- Top 10 SKU–Warehouse Combinations by Threshold Exposure
- Average Daily Inventory Valuation by Warehouse
- Recorded Order Quantity by Region

**Purpose:** Helps identify inventory patterns, compare warehouse positions and prioritize SKU–warehouse combinations for reorder-threshold monitoring.

### Page 3: Demand, Supplier & Product Analysis

**KPIs**
- Forecast MAE
- Forecast WAPE
- Average Supplier Lead Time

**Visualizations**
- Actual vs Forecast Demand Trend
- Average Daily Units Sold: Promotion vs Non-Promotion
- Top 10 SKUs by Estimated Gross Profit
- Average Lead Time by Supplier
- Top 10 SKUs by MAE
- SKU-level analytical table

**Purpose:** Evaluates historical forecast accuracy, supplier lead times, product profitability and promotion-period sales patterns.

## Key Business Insights

### 1. Regional Performance
- North generated the highest regional revenue at approximately 8.41M.
- East recorded the highest sales volume at 459,961 units.
- Revenue performance across regions was relatively close.

**Business implication:** Regional performance should be evaluated using both revenue and sales volume rather than relying on a single metric.

### 2. Product Performance
- SKU_38 generated approximately 1.06M in revenue.
- It also recorded the highest estimated gross profit among the products analyzed, at approximately 368.63K.
- SKU_39 had the highest estimated gross margin percentage among the top 10 products by estimated gross profit, at approximately 39.33%.

**Business implication:** Monitor high-revenue products and high-margin products separately when reviewing product and inventory priorities.

### 3. Inventory and Warehouse Performance
- WH_2 had the highest average inventory at approximately 491.49 units.
- WH_3 had the lowest average inventory at approximately 455.56 units.
- The overall reorder-threshold exposure was approximately 5.52%.

**Business implication:** Compare inventory levels with warehouse demand and reorder thresholds before making stock allocation decisions.

### 4. Reorder-Threshold Exposure
- WH_5–SKU_18 was the highest-exposure combination in the reviewed risk table.
- Its inventory was at or below its reorder point on 24 of 365 observed days, representing approximately 6.58% of observed days.

**Business implication:** Include this combination in a regular inventory monitoring shortlist. Threshold exposure is a monitoring indicator, not proof of an actual stockout.

### 5. Demand Forecast Accuracy
- Forecast MAE: approximately 2.38 units.
- Forecast WAPE: approximately 11.87%.
- Average forecast bias: approximately 0.0275 units, indicating a very small average overforecast under the forecast-minus-actual convention.

**Business implication:** Review SKU-level forecast errors periodically to identify products that may require closer demand-planning attention.

### 6. Supplier Lead Time
- SUP_4 recorded the highest average supplier lead time at approximately 8.64 days.
- Supplier lead-time differences can affect replenishment planning.

**Business implication:** Consider lead-time differences when setting replenishment buffers. Actual supplier reliability requires delivery-performance data.

### 7. Promotion Performance
- Average units sold per record during promotion periods were approximately 24.91.
- Average units sold per record during non-promotion periods were approximately 19.50.
- Promotion-period average sales were approximately 27.7% higher.

**Business implication:** Investigate promotion performance by SKU, region and month before making decisions about promotional investment. This comparison is descriptive and does not establish causation.

## Recommended Business Actions

| Area | Recommendation |
|---|---|
| Inventory | Monitor SKU–warehouse combinations with higher reorder-threshold exposure. |
| Product planning | Track high-revenue and high-margin SKUs separately. |
| Demand planning | Review SKU-level forecast errors and investigate recurring deviations. |
| Warehouse operations | Compare average inventory with demand and reorder requirements before reallocating stock. |
| Supplier planning | Consider supplier lead-time differences when planning replenishment. |
| Promotions | Evaluate promotional performance across product and time segments. |
| Profitability | Use estimated gross margin alongside revenue when reviewing product performance. |

## Limitations

- The stockout flag is constant at zero and cannot support stockout analysis.
- No actual supplier delivery dates or promised delivery dates are available to measure supplier reliability.
- No purchase-order identifiers or confirmed receipt quantities are available to validate replenishment fulfillment.
- Estimated gross profit excludes operating expenses and other costs; it is not net profit.
- Promotion comparisons are descriptive and do not establish a causal relationship.
- Forecast metrics compare supplied historical forecasts with actual demand; they do not represent an out-of-sample forecasting model evaluation.
- Inventory coverage calculated from same-day inventory and sales is only a proxy, not formal days-on-hand.
- The dataset does not include 31 December 2024.

## Conclusion

This project demonstrates an end-to-end analytics workflow using Python and Power BI, from data quality assessment and feature engineering to business analysis and interactive reporting.

The analysis highlights differences in regional sales performance, high-performing products, warehouse inventory patterns, reorder-threshold exposure, forecast accuracy and supplier lead times.

The resulting dashboard provides a consolidated view of supply chain performance and identifies areas that may benefit from closer operational monitoring and further investigation.

## Skills Demonstrated

Python | Pandas | NumPy | Exploratory Data Analysis | Data Cleaning | Data Validation | DAX | Power BI | KPI Development | Data Visualization | Business Analysis | Supply Chain Analytics