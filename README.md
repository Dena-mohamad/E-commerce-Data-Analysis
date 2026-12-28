# E-commerce Sales Analysis

An end-to-end analysis of e-commerce sales data: data cleaning in Python, followed by data modeling and interactive dashboards in Power BI.

## Data source

Kaggle: [E-commerce Sales and Customer Analytics](https://www.kaggle.com/datasets/datascikhan/e-commerce-sales-and-customer-analytics)

## Key findings

Full presentation: [`presentation/E-commerce_Key_Findings.pptx`](presentation/E-commerce_Key_Findings.pptx)

1. **Electronics leads product categories** with 41M in net sales, about 21% of the total.
2. **Sales peak at the end of the year.** November has the highest MoM growth (+47%), and December is the highest sales month.
3. **The 60+ age segment is the most valuable** customer group. Customers under 20 are the lowest.
4. **Customer acquisition cost is falling**, but new customers are falling too. The cause needs checking before it is treated as a win.
5. **Amazon Supplier has the highest product demand.**
6. **Organic search is the top marketing channel** by net sales.

## Business questions

The Power BI report answers the following questions.

**Sales & Revenue Analytics**
1. Product Category Performance: Which product categories generate the highest sales?
2. Sales Trends: How have sales performance evolved over time?
3. Customer Segment Contribution: Which customer segments contribute the most to overall sales?
4. MoM Growth: What is the month-over-month sales growth, and how does it change over time?

**Customer Acquisition Analytics**
1. High-Value Customer Identification: Who are the highest-value customers, and which customers contribute the most to overall business revenue?
2. Revenue by Country: Which countries generate the highest revenue, and how is revenue distributed across different markets?
3. Customer Acquisition Cost (CAC) Trends: How does CAC change over time, and what trends can be observed throughout the reporting period?

**Product, Category & Brand Analytics**
1. Sales Performance by Product Category: Which product categories account for the largest share of total sales, and how does sales performance vary across categories?
2. Revenue Contribution by Brand: Which brands generate the highest revenue, and how do they compare in terms of their contribution to overall business performance?
3. Supplier Demand Analysis: Which suppliers are associated with the highest product demand?

**Marketing & Orders Analytics**
1. Sales Channel Performance: Which sales channels generate the highest revenue, and how does each channel contribute to overall sales performance?
2. Marketing Channel Effectiveness: Which marketing channels drive the highest revenue, and how does revenue contribution vary across different marketing channels?
3. Shipping Method Analysis: Which shipping methods are most frequently used by customers?

## Dashboard

The report has five pages: an overview page with the business questions, and four analysis pages.

### Report Overview
The page introduces the report and lists the business questions above.

![Report Overview](dashboard/01_report_overview.png)

### Sales Analysis
Net sales, total profit and profit margin, with sales by year, quarter and month, MoM growth, sales by product category and by customer segment. Filters: country and delivery state.

![Sales Analysis](dashboard/02_sales_analysis.png)

### Customer Analysis
Net sales and profit by country and age segment, customer count, CAC metrics, CAC and new customers by year, and net sales by customer state. Filters: country and customer segment.

![Customer Analysis](dashboard/03_customer_analysis.png)

### Product Analysis
Product category and subcategory performance, average rating, net sales and quantity by supplier, and net sales and profit by brand. Filter: product subcategory.

![Product Analysis](dashboard/04_product_analysis.png)

### Orders Analysis
Net sales and profit by sales channel, shipping method, delivery status, order status, and marketing channel, plus the number of customers by related sales count. Filters: country and customer segment.

![Orders Analysis](dashboard/05_orders_analysis.png)

## Data model

The Power BI model connects the sales and orders tables to the customers and products tables, with two calendar tables for dates.

![Data model](dashboard/06_data_model.png)

## Project structure

```
.
├── data/
│   ├── raw/
│   │   └── E-commerce_dasic.zip      # Original Kaggle files (customers, orders, products, sales)
│   └── processed/
│       └── sales_cleaned.csv         # Cleaned sales table used by Power BI
├── notebooks/
│   └── E-commerce_Sales_Analysis.ipynb   # Python: loading, exploration, cleaning
├── dashboard/                        # Screenshots of the Power BI report pages and data model
├── presentation/
│   └── E-commerce_Key_Findings.pptx  # Findings and recommendations deck
└── powerbi/
    └── E-commerce.pbix               # Power BI: data model, visuals, report pages
```

## Workflow

### 1. Data cleaning (Python)
Implemented in `notebooks/E-commerce_Sales_Analysis.ipynb` using pandas and NumPy.

- Loaded the sales, customers, orders and products tables and checked their dimensions and types.
- Checked for missing values in every table.
- Merged the customer, order and product attributes into the sales table, keeping only the columns needed for analysis.
- Converted `order_date` to datetime (invalid values coerced to `NaT`).
- Checked for duplicate rows and confirmed the counts of unique orders and customers.
- Handled missing values in the optional columns (returns, coupons, campaigns, reviews, delivery).
- Exported the result to `sales_cleaned.csv`.

### 2. Data modeling and visualization (Power BI)
Implemented in `powerbi/E-commerce.pbix`.

- Built the data model on the cleaned sales table.
- Designed five report pages: Report Overview, Sales Analysis, Customer Analysis, Order Analysis and Product Analysis.

## Tools

- **Python:** pandas, NumPy, Matplotlib, Seaborn, Jupyter
- **Power BI:** Power Query, data modeling, visualization

## How to reproduce

1. Unzip `data/raw/E-commerce_dasic.zip` if you want to rerun the cleaning steps from the original files.
2. Open `notebooks/E-commerce_Sales_Analysis.ipynb` in Jupyter. Update the file paths in the "Load all datasets" cell, because the notebook was written for a local Windows path.
3. Open `powerbi/E-commerce.pbix` in Power BI Desktop. If the data source path is different on your machine, update it under **Transform data → Data source settings**.

## Author

Dena Mohamad: [GitHub](https://github.com/Dena-mohamad) · [LinkedIn](https://linkedin.com/in/dena-mohamad)
