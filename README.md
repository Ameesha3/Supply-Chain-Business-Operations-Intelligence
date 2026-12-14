
Supply Chain Analytics using Python and Power BI 
Inventory Monitoring, Demand Forecasting Evaluation, Warehouse Performance, Supplier Lead-Time and Product Profitability Analysis. 

Suggested topics: python, power-bi, supply-chain-analytics, data-analysis, business-intelligence, pandas, data-visualization.
The project transforms daily SKU–warehouse records into operational metrics, interactive dashboards, and evidence-based business recommendations.
Project Overview
This project analyzes one year of supply chain data covering product demand, inventory levels, reorder thresholds, supplier lead times, order quantities, pricing, promotions, and demand forecasts.

The analytical workflow is:

Python → Data Preparation & Analysis → Power BI → Business Insights
- Python: Data profiling, data-quality validation, feature engineering, exploratory analysis, statistical summaries, and business analysis.
- Power BI: KPI reporting, interactive filtering, demand and inventory monitoring, warehouse comparisons, supplier analysis, and product-level analysis.
- Business analysis: Translate observed patterns into practical monitoring priorities and recommendations while clearly identifying what the dataset cannot prove.
Dataset at a Glance
Dataset Check	Result
Total records	91,250
Total columns in prepared dataset	30
Original source columns	15
Derived analysis columns	15
Missing values in source columns	0
Missing values in derived columns	1,240
Exact duplicate rows	0
Duplicate business keys	0
Missing date values	0
Date range	2024-01-01 to 2024-12-30
Unique values in Stockout_Flag	1 (0 only)


Date scope: The source dataset ends on 2024-12-30. 2024-12-31 is not included in the supplied data and is outside the observed date range; it is not treated as a missing record in the analysis.

Important data-quality finding: Stockout_Flag is constant at 0 for every row. It does not provide usable variation for stockout-performance analysis. Therefore, this project does not claim that stockouts never occurred.
Business Objectives
- Monitor overall sales revenue, units sold, and estimated gross profit.
- Understand monthly demand and revenue patterns.
- Compare revenue and recorded order quantities across regions.
- Identify high-revenue and high-estimated-gross-profit SKUs.
- Compare inventory levels with reorder points across warehouses.
- Identify SKU–warehouse combinations with repeated exposure at or below reorder thresholds.
- Examine average inventory valuation by warehouse.
- Evaluate the accuracy of the supplied demand forecast against observed sales.
- Compare descriptive sales patterns for promotion and non-promotion records.
- Compare average supplier lead times without treating lead time as a direct measure of supplier reliability.
- Build interactive Power BI pages for management-level and operational analysis.
Tools & Technologies
Tool / Library	Purpose
Python	Data exploration, preparation, and analysis
Pandas	Data manipulation, aggregation, and cleaning
NumPy	Numerical calculations
Matplotlib	Data visualization
Seaborn	Statistical visualization
Jupyter Notebook	Python analysis environment
Power BI Desktop	Interactive dashboards and reporting
DAX	KPI and analytical measure calculations
GitHub	Version control and project documentation


Dataset Description
The original dataset contains 15 source fields.
Column	Description
Date	Observation date
SKU_ID	Product identifier
Warehouse_ID	Warehouse identifier
Supplier_ID	Supplier identifier
Region	Region associated with the record
Units_Sold	Units sold during the observation
Inventory_Level	Recorded inventory level
Supplier_Lead_Time_Days	Supplier lead time in days
Reorder_Point	Inventory threshold used for replenishment monitoring
Order_Quantity	Recorded order quantity
Unit_Cost	Unit product cost
Unit_Price	Unit selling price
Promotion_Flag	Promotion indicator (0 or 1)
Stockout_Flag	Stockout indicator; constant at 0 in this dataset
Demand_Forecast	Supplied demand forecast


The prepared dataset contains 15 additional derived analysis fields used for time-based analysis, inventory monitoring, forecast evaluation, revenue and margin calculations, and analytical reporting.
Project Workflow
1. Python — Data Exploration and Preparation
The Python workflow covers:
- Loading the source dataset and inspecting its structure.
- Reviewing dimensions, column names, data types, and descriptive statistics.
- Checking missing values in source fields.
- Checking exact duplicate rows and duplicate business keys.
- Validating date coverage and identifying the observed date range.
- Reviewing the distribution and usability of the stockout indicator.
- Examining inventory levels relative to reorder points.
- Investigating outliers without automatically treating them as errors.
- Creating derived fields for time-based and business analysis.
- Calculating revenue, estimated product cost, and estimated gross margin.
- Calculating forecast error and forecast accuracy metrics.
- Creating SKU-, warehouse-, region-, and supplier-level summaries.
- Exporting the prepared dataset for Power BI.
Data-quality approach: Outliers are treated as investigation points, not automatically deleted. The order-quantity field is zero-heavy, so an IQR rule is not suitable as a standalone basis for removing its observations.
2. Business Analysis — Operational and Commercial Questions
The analysis focuses on the following business questions:
1. Which regions generate the highest revenue?
2. Which SKUs contribute the most revenue and estimated gross profit?
3. How does revenue change over the observed months?
4. Which warehouses have higher average inventory levels?
5. How do inventory levels compare with reorder points?
6. Which SKU–warehouse combinations spend the most observed days at or below their reorder point?
7. What is the estimated average daily inventory value by warehouse?
8. How closely does the supplied forecast align with actual units sold?
9. Which suppliers have higher average recorded lead times?
10. How do average daily units sold differ between promotion and non-promotion records?
3. Power BI — Interactive Dashboard
The Power BI report is organized into three analytical pages.
Page 1 — Supply Chain Performance Overview
Purpose: Provide a management-level view of overall commercial performance.

KPI cards
- Total Revenue
- Total Units Sold
- Estimated Gross Profit
- Gross Margin
- Average Inventory
- Forecast WAPE %
Visuals
- Monthly Revenue Trend
- Revenue by Region
- Top 10 Products by Revenue
Slicers
- Date Range
- SKU ID
- Region
- Warehouse ID
Page 2 — Inventory & Warehouse Analysis
Purpose: Monitor inventory levels, reorder thresholds, warehouse differences, and replenishment exposure.

KPI cards
- Average Inventory
- Average Reorder Point
- Threshold Exposure %
Visuals
- Average Inventory by Warehouse
- Inventory Level vs Average Reorder Point
- Top 10 SKU–Warehouse Combinations by Threshold Exposure
- Average Daily Inventory Valuation by Warehouse
- SKU–Warehouse Operational Detail Table
- Recorded Order Quantity by Region
Slicers
- Date Range
- Region
- Warehouse ID
- SKU ID
Page 3 — Demand, Supplier & Product Analysis
Purpose: Examine forecast performance, supplier lead times, promotion patterns, and product-level commercial performance.

KPI cards
- Forecast MAE
- Forecast WAPE
- Average Supplier Lead Time
Visuals
- Actual vs Forecast Demand Trend
- Average Daily Units Sold: Promotion vs Non-Promotion
- Top 10 SKU by Estimated Gross Profit
- Average Lead Time by Supplier
- SKU Performance Detail Table
- Top 10 SKU by Forecast MAE
Slicers
- Date Range
- Supplier ID
- SKU ID
- Promotion Flag
Key Business Findings & Insights
1. Overall Commercial Performance
KPI	Result
Total Revenue	33,426,337.22
Total Units Sold	1,829,979
Estimated Gross Profit	11,088,201.23
Gross Margin	Approximately 33%
Average Inventory	471.52 units
Forecast WAPE	11.87%
Forecast MAE	2.38 units


Business Insight: The dataset records approximately 33.43 million in revenue and 1.83 million units sold over the observed period. Estimated gross profit is approximately 11.09 million, with an estimated gross margin of around 33%.

Business Implication: These KPIs provide a baseline for monitoring sales, product-level margin, and inventory performance. Revenue and estimated gross profit should be reviewed together because the highest-revenue product is not necessarily the product with the highest margin percentage.

Metric note: The dataset does not specify the currency. Revenue and profit values are therefore reported without assigning a currency symbol.
2. Regional Revenue Performance
Region	Units Sold	Revenue
North	459,849	8,411,171.01
East	459,961	8,398,382.40
South	456,954	8,320,450.82
West	453,215	8,296,332.99


Business Insight:
- North records the highest revenue.
- East records the highest units sold.
- West records the lowest revenue and units sold among the four regions.
- Revenue is relatively close across regions; the difference between North and West is approximately 114,838.
Business Implication: Regional performance is relatively balanced. Management can investigate the small revenue differences through product mix, pricing, and demand patterns rather than assuming that one region is substantially outperforming the others.
3. Product Revenue and Estimated Gross Profit
Top products by revenue
SKU	Units Sold	Revenue
SKU_38	36,739	1,057,641.51
SKU_40	36,443	923,848.62
SKU_11	36,358	888,870.07
SKU_48	36,597	846,494.22
SKU_31	36,742	827,241.09


Business Insight:
- SKU_38 is the highest-revenue SKU in the reported top-product analysis.
- SKU_38 also has the highest estimated gross profit in the supplied top-10 gross-profit analysis, approximately 368,630.97.
- SKU_39 has the highest estimated gross margin percentage within that top-10 gross-profit list, approximately 39.33%.
- SKU_4 records the highest units sold among the reported top-10 revenue SKUs, but it does not lead revenue.
Business Implication:
- Monitor SKU_38 closely because of its strong revenue and estimated gross-profit contribution.
- Review high-margin SKUs such as SKU_39 for opportunities to support profitable sales.
- Use revenue, units sold, estimated gross profit, and margin percentage together when prioritizing products.
Metric note: The gross-profit and margin values are estimates calculated from Units_Sold, Unit_Price, and Unit_Cost. They do not include operating expenses, logistics costs, storage costs, returns, or other overheads. They are not net profit.
4. Inventory and Warehouse Performance
Warehouse	Average Inventory	Units Sold
WH_2	491.49	366,078
WH_4	477.39	365,775
WH_5	467.12	365,114
WH_1	466.06	366,902
WH_3	455.56	366,110


Business Insight:
- WH_2 has the highest average inventory.
- WH_3 has the lowest average inventory.
- WH_1 records the highest total units sold.
- The differences in total units sold across warehouses are relatively small.
Business Implication: WH_2 can be prioritized for a closer inventory-efficiency review, while WH_1 can be examined in the context of its higher sales volume. However, average inventory alone is not enough to label a warehouse overstocked or understocked. A stronger assessment would require target service levels, inventory movements, and replenishment timing.
5. Reorder Threshold Exposure
The analysis evaluates how often each SKU–warehouse combination has an inventory level at or below its recorded reorder point.

Highest observed exposure
Warehouse	SKU	Days at or Below Reorder Point	Exposure
WH_5	SKU_18	24 of 365	6.58%
WH_1	SKU_20	23 of 365	6.30%
WH_2	SKU_14	23 of 365	6.30%
WH_4	SKU_8	23 of 365	6.30%
WH_3	SKU_38	23 of 365	6.30%


Business Insight: WH_5–SKU_18 has the highest observed threshold exposure, spending 24 of the 365 observed dates at or below its reorder point.

Business Implication: Use the highest-exposure SKU–warehouse combinations as a monitoring shortlist. Review their demand patterns, reorder settings, and replenishment processes before changing stock policies.

Important distinction: Threshold exposure is not a confirmed stockout measure. The Stockout_Flag is constant at 0, and the dataset does not contain a reliable stockout event history.
6. Inventory Valuation by Warehouse
Inventory valuation is estimated using:

Inventory_Level × Unit_Cost

The warehouse comparison uses average daily inventory valuation rather than summing daily snapshots and interpreting that sum as closing inventory or total capital invested.

Business Insight: WH_2 has the highest average inventory level and also leads the warehouse comparison in average daily inventory valuation.

Business Implication: Review inventory value alongside sales volume and reorder exposure. This can help identify where further investigation into inventory allocation or working-capital efficiency may be useful.

Metric note: This is an estimated value of recorded inventory snapshots, not an audited inventory balance or a measure of total cash tied up over the year.
7. Demand Forecast Accuracy
Metric	Result
Mean Absolute Error (MAE)	2.38 units
Root Mean Squared Error (RMSE)	2.99 units
Weighted Absolute Percentage Error (WAPE)	11.87%
Average Forecast Bias	0.0275 units


Forecast error is defined as:

Demand_Forecast - Units_Sold

A positive bias indicates overforecasting; a negative bias indicates underforecasting.

Business Insight:
- The supplied forecast has an overall WAPE of approximately 11.87%.
- Average forecast bias is close to zero and slightly positive, indicating a very small average overforecast under the stated sign convention.
- SKU-level MAE differences in the reported top-10 list are narrow.
Business Implication: Use WAPE and MAE as monitoring metrics, and review forecast errors by SKU and month to identify where forecast performance may need attention. Avoid prioritizing SKUs based on very small differences in MAE alone.

Limitation: This evaluates the supplied historical forecast against observed sales. It is not an independently trained forecasting model or an out-of-sample model validation.
8. Supplier Lead-Time Analysis
Business Insight:
- SUP_4 has the highest average recorded supplier lead time at approximately 8.64 days.
- SUP_8 follows at approximately 8.50 days.
- The overall average supplier lead time displayed in Power BI is approximately 7.98 days.
Business Implication: Suppliers with higher recorded lead times can be included in replenishment-planning reviews. Lead-time assumptions should be considered when reviewing reorder settings.

Limitation: The dataset does not include promised delivery dates, actual receipt dates, or late-delivery records. Average lead time alone cannot establish supplier reliability or on-time delivery performance.
9. Promotion vs Non-Promotion Performance
Promotion Flag	Records	Average Units Sold per Record	Total Units Sold	Revenue
0 — Non-Promotion	81,980	19.50	1,599,018	29,191,354.87
1 — Promotion	9,270	24.91	230,961	4,234,982.35


Business Insight:
- Promotion records have approximately 27.7% higher average units sold per record than non-promotion records.
- Promotion records account for approximately 10.16% of all records and 12.62% of total units sold.
- The average unit price is slightly higher in promotion records than in non-promotion records in this dataset.
Business Implication: Promotion periods are associated with higher average units sold per record in the observed data. The business could investigate promotion performance further by comparing product mix, region, timing, and margin.

Limitation: This is a descriptive comparison, not proof that promotions caused higher sales. The dataset does not provide discount percentages, promotion costs, or a controlled comparison.

Business Recommendations
The following are proposed actions based on the observed patterns. They are recommendations for further investigation, not claims that a business intervention has already been implemented.

Area	Evidence from Analysis	Recommended Action

Product prioritization	SKU_38 leads the reported revenue and estimated gross-profit lists	Monitor availability and sales trends for SKU_38; review its margin and demand profile.

Margin management	SKU_39 has the highest margin percentage within the reported top-10 gross-profit list	Investigate whether its margin profile can be maintained while monitoring demand.

Regional performance	North leads revenue; East leads units sold	Compare product mix and price realization across regions.

Warehouse monitoring	WH_2 has the highest average inventory	Review inventory allocation against sales and reorder exposure before concluding excess stock
Reorder monitoring	WH_5–SKU_18 has the highest threshold exposure	Review its reorder parameters and replenishment history.

Forecast monitoring	Overall WAPE is 11.87%	Track forecast error by SKU and month; investigate persistent high-error items.

Supplier planning	SUP_4 has the highest average recorded lead time	Review lead-time assumptions and obtain delivery-performance data.

Promotion evaluation	Promotion records show higher average units sold per record	Evaluate promotions using margin, discount, cost, and comparable product-period data.



KPI Definitions  

The following definitions describe the principal measures used in the report.  
KPI	Definition
 ** Total Revenue	Sum of Units_Sold × Unit_Price ** 
 
 ** Total Units Sold	Sum of Units_Sold **
 
 ** Estimated Product Cost	Sum of Units_Sold × Unit_Cost ** 
 
 ** Estimated Gross Profit	Total Revenue minus estimated product cost ** 
 
** Gross Margin %	Estimated Gross Profit divided by Total Revenue **

** Average Inventory	Average of recorded Inventory_Level observations **

 ** Average Reorder Point	Average of recorded Reorder_Point observations ** 
 
 ** Threshold Exposure %	Observations at or below reorder point divided by observed SKU–warehouse dates **
 
 ** Forecast MAE	Mean absolute difference between forecast and actual units sold **
 
 ** Forecast WAPE %	Sum of absolute forecast errors divided by sum of actual units sold **
 
 ** Average Supplier Lead Time	Average of Supplier_Lead_Time_Days ** 


## Core DAX Measures

The following DAX measures are used in the Power BI dashboard to calculate key supply chain performance indicators.

> **Note:** The examples use the table name `supply_chain_cleaned`. If your Power BI model uses a different table or column name, update the references accordingly.

### 1. Revenue and Sales Measures

**Total Revenue**
```dax
Total Revenue =
SUMX(
    'supply_chain_cleaned',
    'supply_chain_cleaned'[Units_Sold] *
    'supply_chain_cleaned'[Unit_Price]
)
```

**Total Units Sold**
```dax
Total Units Sold =
SUM('supply_chain_cleaned'[Units_Sold])
```

### 2. Cost and Profitability Measures

**Estimated Product Cost**
```dax
Estimated Product Cost =
SUMX(
    'supply_chain_cleaned',
    'supply_chain_cleaned'[Units_Sold] *
    'supply_chain_cleaned'[Unit_Cost]
)
```

**Estimated Gross Profit**
```dax
Estimated Gross Profit =
[Total Revenue] - [Estimated Product Cost]
```

**Gross Margin %**
```dax
Gross Margin % =
DIVIDE(
    [Estimated Gross Profit],
    [Total Revenue],
    0
)
```

### 3. Inventory Measures

**Average Inventory**
```dax
Average Inventory =
AVERAGE('supply_chain_cleaned'[Inventory_Level])
```

**Average Reorder Point**
```dax
Average Reorder Point =
AVERAGE('supply_chain_cleaned'[Reorder_Point])
```

### 4. Forecast Accuracy Measures

Forecast accuracy is evaluated by comparing actual demand (`Units_Sold`) with the supplied demand forecast (`Demand_Forecast`).

The calculations use the validated row-level forecast error fields created during Python analysis, or equivalent DAX calculations.

**Mean Absolute Error (MAE)**
```dax
Forecast MAE =
AVERAGE('supply_chain_cleaned'[Absolute_Forecast_Error])
```

**Weighted Absolute Percentage Error (WAPE)**
```dax
Forecast WAPE % =
DIVIDE(
    SUM('supply_chain_cleaned'[Absolute_Forecast_Error]),
    SUM('supply_chain_cleaned'[Units_Sold]),
    0
) * 100
```

> **Important:** Replace `Absolute_Forecast_Error` with the exact column name in your dataset if it differs. WAPE uses total actual units sold as its denominator, not average actual demand.

---

Use the validated Python-derived forecast error fields or equivalent row-level DAX calculations to calculate MAE and WAPE. Ensure the denominator for WAPE is total actual units sold, not the average actual value.
Dashboard Preview
The report contains three pages. Add the exported Power BI screenshots to the Dashboard/screenshots/ folder using the filenames below so the images render in GitHub.

Page 1 — Supply Chain Performance Overview

[Open Page 1 screenshot](https://github.com/Ameesha3/Supply-Chain-Business-Operations-Intelligence/blob/main/Supply%20Chain%20Performance%20Overview.png)

Page 2 — Inventory & Warehouse Analysis

[Open Page 2 screenshot](https://github.com/Ameesha3/Supply-Chain-Business-Operations-Intelligence/blob/main/Inventory%20%26%20Warehouse%20anlaysis.png)

Page 3 — Demand, Supplier and Product Analysis


[Open Page 3 screenshot](https://github.com/Ameesha3/Supply-Chain-Business-Operations-Intelligence/blob/main/Demand%20suppiler%20and%20perform%20analysis.png)

Repository Structure

Recommended structure (change the names to match the files actually present in your GitHub repository):

Supply-Chain-Analytics/

│ 
├── README.md 
│ 
├── Python/  
│   └── Supply_chain_data_profiling.ipynb  
│
├── Data/  
│   └── supply_chain_cleaned.csv  
│ 
├── PowerBI/  
│   └── Supply_Chain_Dashboard.pbix  
│
├── Dashboard/   
│
├── docs/  
│   └── business_insights.md  
│

Do not commit multiple copies of the same prepared dataset or temporary exports. If the source dataset has licensing or redistribution restrictions, document how to obtain it rather than uploading it.
Data Quality, Assumptions & Limitations
A reliable project should make clear what the data can and cannot support.
1. Stockout indicator: Stockout_Flag contains only 0. It cannot support a meaningful comparison of stockout and non-stockout performance.
2. Date coverage: The observed date range is 2024-01-01 to 2024-12-30. 2024-12-31 is not supplied and is not included in the analysis.
3. Derived missing values: The prepared dataset has 1,240 missing values across derived fields, while the 15 original source fields have no missing values. Derived missing values should be interpreted according to the calculation that produced them; they are not automatically missing source data.
4. Outliers: Outliers are not automatically errors. They should be validated against business rules before removal.
5. Inventory exposure: At-or-below-reorder-point observations are threshold exposure, not confirmed stockout events.
6. Inventory coverage: Any inventory-to-demand ratio is a rough proxy unless supported by a formally defined days-of-inventory methodology.
7. Supplier reliability: Lead time is available, but promised dates and actual delivery dates are not. On-time delivery and supplier reliability cannot be calculated.
8. Order quantities: Order_Quantity is a recorded order quantity. Without purchase-order identifiers and receipt records, it should not be treated as confirmed received quantity.
9. Profitability: Estimated gross profit excludes operating expenses, logistics, storage, returns, and other overheads. Net profit cannot be calculated.
10. Promotions: Promotion comparisons are descriptive. Discount rates, promotion costs, and causal impact are not available.
11. Forecast evaluation: The analysis compares the supplied forecast with actual recorded sales. It does not establish out-of-sample model performance.
12. Currency: The dataset does not identify the currency, so monetary values are shown without assigning one.
Business Value
This project demonstrates how operational and sales data can be converted into analysis that supports:
- Sales and revenue monitoring.
- Product-level revenue and estimated margin comparisons.
- Regional performance analysis.
- Warehouse inventory monitoring.
- Reorder-threshold exposure tracking.
- Demand forecast evaluation.
- Supplier lead-time monitoring.
- Descriptive promotion analysis.
- Interactive reporting for business stakeholders.
Future Improvements
- Add actual stockout events and inventory movement history.
- Add purchase-order IDs, promised delivery dates, and actual receipt dates.
- Validate reorder-point logic against service-level targets and replenishment lead times.
- Add discount percentages and promotion costs to evaluate promotion profitability.
- Build and validate a forecasting model using time-based train/test splits.
- Add inventory aging, holding costs, and carrying-cost information.
- Add a formal product-level ABC classification using a documented business rule.
- Automate data-quality checks and refresh validation.
Project Highlights
Python: Data Profiling, Data Cleaning, Feature Engineering, Exploratory Data Analysis, Forecast Evaluation, Business Analysis

Power BI: DAX Measures, KPI Cards, Interactive Slicers, Trend Analysis, Regional Analysis, Inventory Monitoring, Supplier and Product Analysis

Business Focus: Supply Chain Performance, Demand Planning, Inventory Threshold Monitoring, Warehouse Analysis, Product Profitability, Supplier Lead-Time Analysis
This project is an analytical portfolio exercise based on the supplied dataset. Findings and recommendations should be validated against operational systems before being used for real-world replenishment or commercial decisions.
