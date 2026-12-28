# E-commerce Sales Analysis

An end-to-end analysis of e-commerce sales data: data cleaning in Python, followed by data modeling and interactive dashboards in Power BI.

## Data source

Kaggle: [E-commerce Sales and Customer Analytics](https://www.kaggle.com/datasets/datascikhan/e-commerce-sales-and-customer-analytics)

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
└── powerbi/
    └── E-commerce.pbix               # Power BI: data model, measures, dashboard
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
