# Electronics Sales Analysis

## Objective
Analyse electronics retail sales by customer, gender, store and product category, using an Excel Data Model with related tables and PivotTables.

## Dataset
Source tables: Sales (fact table), Customers, Products, Stores, plus a Data Dictionary.
Relationships: CustomerKey, ProductKey and StoreKey.
Total Sales = Quantity x Unit Price (USD).
Period: 1 January 2016 to 20 February 2021.

## Tools Used
- Microsoft Excel (Data Model, PivotTables, PivotCharts)

## Analysis Performed
1. Total Sales by Customer, by year
2. Total Sales by Gender, by country
3. Total Sales by Store, by year (plus Total Sales by store country)
4. Total Sales by Category and Subcategory, by year

## Key Insights
- Total sales reached $55.76M from 26,326 orders and 11,887 customers.
- 2019 was the peak year ($18.3M, 33% of sales). 2020 then fell by 49%, which is worth investigating.
- Computers lead with 34.6% of sales; with Home Appliances they make up 54%, so revenue depends heavily on two categories.
- US stores generate 42.6% of sales. Online is the second biggest channel (20.5%), and its share grew from 16.8% in 2016 to 22.3% in 2020.
- Men account for 50.8% of sales and women 49.2%, so the gap is small.
- The top 10 customers represent only 0.76% of sales, so there is no dependence on a few big accounts.

## Data Limitations
- 2021 contains only 1 January to 20 February, so it cannot be compared with full years.
- The brief covers sales only. Product cost (Unit Cost USD) exists in the Products table, so profit analysis could be added as a next step.
- Customers are grouped by CustomerKey, because 100 names are shared by more than one customer (11,887 customers vs 11,783 distinct names).
- In Total Sales by Gender, "country" is the customer's country, while in the store analysis it is the store's country (including Online).

## Files
- `Electronics_Analysis.xlsx`: the main project file (Data Model and 4 PivotTable sheets)
- `Electronics_Dashboard.xlsx`: a styled dashboard with key insights (static values)
- `Data/`: the source CSV files
- `Requirements/`: the project brief from the instructor- `Dashboard/`: screenshot of the dashboard
