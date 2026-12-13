# Zepto Sales Analysis (Excel Dashboard)

## Overview
An Excel analysis of Zepto quick-commerce orders (January to March 2025).
The project cleans the raw order data and turns it into an interactive
dashboard that shows which products, categories and cities drive sales,
how delivery time varies by city, and which customer segments order the most.

## Business Questions
- Which products and SKUs sell the most, and which sell the least?
- How is total sales split across Bangalore, Delhi and Mumbai?
- Which product categories bring in the most revenue?
- On which weekdays do sales peak?
- How long do deliveries take in each city?
- Which customer segments (Bakery, Café, Cloud Kitchen, Household, Office,
  Tea Stall) have the most customers?

## Dataset
- Sheet: `Orders_cleaning` (cleaned data)
- 1,498 orders, 20 columns, 300 customers
- Period: 1 Jan 2025 to 1 Mar 2025
- Cities: Bangalore, Delhi, Mumbai
- Categories: Baby, Bakery, Beverages, Dairy, Essentials, Frozen, Fruits,
  Veg, Snacks, Other
- Key columns: Order_ID, Order_Date, Weekday, Customer_Type,
  Customer_Segment, City, Payment_Method, SKU, Product_Name, Category,
  Qty, Price, Discount, Subtotal, Tax, Delivery_Fee, Surge_Fee, Sales,
  Delivery_Time


## Tools and Skills Used
- Microsoft Excel: data cleaning, pivot tables, pivot charts, slicers
- Formulas: SUM, AVERAGE, COUNTA, UNIQUE
- Dashboard and KPI design

## Workbook Structure
| Sheet | Purpose |
|---|---|
| Orders_cleaning | Cleaned order-level data |
| Kpi | Total Products, Total Sales, Total SKUs, Average Delivery Time, Total Orders |
| Charts | Pivot tables and charts used for the analysis |
| Report | Final interactive dashboard with slicers |

## Dashboard Charts
1. Top 10 products by sales
2. Bottom 10 SKUs by sales
3. Contribution of sales by city
4. Sales over weekdays
5. Sales by category
6. Average delivery time by city

Filters (slicers): Customer Segment, Customer Type, Category

## Preview
![Dashboard](images/02_report.png)
![KPIs](images/01_kpi.png)


## How to Use
1. Download `excel/zepto_sales_cleaned.xlsx`
2. Open it in Microsoft Excel on a computer (slicers need the desktop app)
3. Go to the Report sheet and click the slicers to filter the dashboard
