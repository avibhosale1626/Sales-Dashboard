🛍️ Retail Sales Performance Dashboard (Power BI)

![image alt](https://github.com/avibhosale1626/Sales-Dashboard/blob/2b6c836cee5d0f5050bbf4ceb1e5d5e87bd90065/Screenshot%202026-12-09%20124819.png)


📌 Project Description

This interactive Retail Sales Performance Dashboard built in Microsoft Power BI Desktop provides an end-to-end view of sales revenue, profitability, discount impact, order volume, and customer demographics across three core product categories (Electronics, Clothing, and Beauty).

Built on a relational model featuring project_kappa sales (1,997 transaction rows), project_kappa customers, and Datetable, the report combines executive KPI cards, category performance comparisons, monthly and quarterly sales trends, profit margin breakdowns, and dynamic slicers (Period, Category, Age Group, and Gender) to uncover revenue drivers, seasonality trends, and post-discount profitability.

📊 Key Performance Indicators (KPIs)

KPI / Metric

Reported Value

Analytical Takeaway

Total Revenue

911.72K

Aggregate top-line sales across tracked transactions

Profit

423.46K

Gross profit realized prior to discount deductions

Profit After Discount

338.77K

Net profit retained after discounts (~84.69K discount impact)

Profit Margin

46.45%

Overall profitability ratio across categories

Total Quantity

5.02K

Total units sold across Electronics, Clothing, and Beauty

Total Orders

2K

Total customer order transactions

Average Order Value

456.54

Mean revenue generated per order

🔍 Key Analytical Insights

1. Category Revenue vs. Profitability

Top-Line Leader: Electronics (314K) generates the highest sales volume, narrowly ahead of Clothing (311K) and Beauty (287K).

Profit Leader: Clothing (144K) leads gross profit slightly over Electronics (142K) and Beauty (137K), demonstrating balanced contribution across all three verticals.

2. Seasonality & Demand Trends

Monthly sales remain steady between 21K and 29K early in the cycle before climbing in September (62K–68K) and sustaining elevated activity in Q4 (57K–73K).

Quarterly profit progresses across quarters (Q4: 144K, Q3: 113K, Q2: 88K, Q1: 78K—note: sort axis ascending Q1 to Q4 for chronological flow).

3. Customer Demographics

Gender Split: Revenue is nearly evenly distributed between Male (51.05% / 465.4K) and Female (48.95% / 446.32K) customers.

Age Segmentation: Dynamic Age Group filtering (Adult, Senior) enables targeted analysis of purchasing power and order behavior across demographics.

4. Discount Impact on Margins

Discounts reduce total profit from 423.46K to 338.77K, highlighting the trade-off between promotional incentives and net margin retention.

🧱 Data Model & Schema

project_kappa sales (Fact Table — 1,997 rows): transactions_id, sale_date, sale_time, customer_id, gender, age, category, quantiy (note: rename to quantity if desired), price_per_unit, cost, total_sale.

project_kappa customers (Customer Dimension / Metrics): customer_id, gender, age, Age Group, Avg_value, Profit, Profit After Discount, Total Orders, Total Revenue.

Datetable (Calendar & Time Intelligence): Date, Year, Quater (or Quarter), Month, month_number, year_month, plus supporting calculations (Profit_margin, Sum of age for 25).

🧮 DAX Measures & Calculations

Existing & Core Measures

Total Revenue =
SUM('project_kappa sales'[total_sale])

Avg_value =
AVERAGE('project_kappa sales'[total_sale])

Total Quantity =
SUM('project_kappa sales'[quantiy])

Profit_margin =
DIVIDE(
    [Profit],
    [Total Revenue],
    0
)

Profit After Discount =
[Profit] - SUM('project_kappa sales'[cost])

Recommended Additional Measures

Gross Cost =
SUM('project_kappa sales'[cost])

Average Unit Price =
AVERAGE('project_kappa sales'[price_per_unit])

Average Customer Age =
AVERAGE('project_kappa customers'[age])

(Note: Adjust measure references if Profit or Profit After Discount use custom discount/cost columns in your model.)

🎨 Dashboard Architecture & Visuals

Interactive Slicers: Period Hierarchy (Month, Quarter, Year), Category (Beauty, Clothing, Electronics), Age Group (Adult, Senior), and Gender (Female, Male).

Visuals Included:

KPI Cards: Profit, Total Revenue, Total Quantity (fix label spelling to Total Quantity), Profit After Discount, Average Order Value, Total Orders, and Profit Margin.

Revenue by Gender (Donut Chart): Compares Male vs. Female revenue share.

Total Sales & Profit by Category: Ranks Electronics, Clothing, and Beauty by sales and profit.

Total Sales by Quarter, Month, and Year (Line Chart): Tracks monthly sales trends across years.

Profit by Quarter (Area Chart): Displays quarterly profit figures.

Profit Margin by Category and Year: Compares margin percentages across categories and years.

Average Order Value by Category (Donut Chart): Displays average order value across categories (format to 2 decimal places).

🛠️ Tools & Skills Demonstrated

Microsoft Power BI Desktop: Multi-table data modeling, date table setup, cross-filtering slicers, and report design.

DAX (Data Analysis Expressions): Aggregations (SUM, AVERAGE), ratio metrics (DIVIDE), and profitability/discount measures.

Retail & Sales Analytics: Category performance analysis, seasonality tracking, customer segmentation, and margin evaluation.

📂 Repository Structure

├── README.md                    # Project documentation, schema, DAX measures, and insights
├── Sales_Dashboard.pbix         # Interactive Power BI report file
├── sales_dashboard_preview.png  # High-resolution dashboard screenshot
└── data/                        # Source / sample dataset (if applicable)

🚀 How to Use

Clone or Download this repository to your local machine.

Open Sales_Dashboard.pbix in Power BI Desktop.

Filter Dynamically using the slicers on the right to explore results by Period, Category, Age Group, and Gender.
