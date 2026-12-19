# Zepto Sales Analysis (Excel Dashboard)

## Overview
An Excel analysis of Zepto quick-commerce orders (January to March 2025). The project cleans the raw order data and turns it into an interactive dashboard that shows which products, categories and cities drive sales, how delivery time varies by city, and which customer segments order the most.

## Business Questions
- Which products and SKUs sell the most, and which sell the least?
- How is total sales split across Bangalore, Delhi and Mumbai?
- Which product categories bring in the most revenue?
- On which weekdays do sales peak?
- How long do deliveries take in each city?
- Which customer segments (Bakery, Café, Cloud Kitchen, Household, Office, Tea Stall) contribute the most?

## Dataset
| Item | Detail |
|---|---|
| Sheet | `Orders_cleaning` (cleaned data) |
| Size | 1,498 orders, 20 columns, 200 SKUs, 300 customers |
| Period | 1 Jan 2025 to 1 Mar 2025 |
| Cities | Bangalore, Delhi, Mumbai |
| Categories | Baby, Bakery, Beverages, Dairy, Essentials, Frozen, Fruits, Veg, Snacks, Other |
| Key columns | Order_ID, Order_Date, Weekday, Customer_Type, Customer_Segment, City, Payment_Method, SKU, Product_Name, Category, Qty, Price, Discount, Subtotal, Tax, Delivery_Fee, Surge_Fee, Sales, Delivery_Time |

## Approach
1. **Cleaned the raw data:** standardized text values, handled missing and inconsistent entries, and prepared one order-level table (`Orders_cleaning`).
2. **Built KPIs:** calculated Total Sales, Total Orders, Total Products, Total SKUs and Average Delivery Time using SUM, AVERAGE, COUNTA and UNIQUE.
3. **Created Pivot Tables and charts:** analyzed sales by product, SKU, city, weekday, category and customer segment.
4. **Designed the dashboard:** combined the KPIs and charts in one report and added slicers for Customer Segment, Customer Type and Category.

## Key Insights
- **Overall:** 1,498 orders generated about ₹563.6K in sales, with an average order value of about ₹376.
- **Bulk customers dominate:** Bulk customers contributed about 83% of total sales (₹469.7K), while New and Returning customers each contributed about 8%.
- **Top categories:** Beverages (₹82.6K, 14.7%), Frozen (₹76.0K, 13.5%) and Veg (₹73.6K, 13.1%) lead sales. Bakery is the lowest at 5.2%.
- **Cities:** Bangalore leads with 36.6% of sales, followed by Delhi (32.7%) and Mumbai (30.7%).
- **Weekdays:** Sales peak on Thursday and Sunday and are lowest on Monday (11.2%) and Tuesday (12.3%).
- **Delivery time:** the average is about 24.7 minutes, and it is very similar across cities (Bangalore 24.5, Delhi 24.5, Mumbai 25.0).
- **Customer segments:** Office (18.4%), Café (17.0%) and Tea Stall (16.8%) are the top three, but all six segments are close, so no single segment depends on one customer type.

## Recommendations
- Focus promotions on Beverages, Frozen and Veg, and review low performers such as Bakery.
- Keep Bulk customers a priority, since they drive most of the revenue, and look for ways to convert more New customers into Returning ones.
- Plan stock and delivery capacity around Thursday and Sunday peaks, and run offers on Monday and Tuesday to lift low days.

## Tools and Skills Used
- Microsoft Excel: data cleaning, Pivot Tables, Pivot Charts, Slicers
- Formulas: SUM, AVERAGE, COUNTA, UNIQUE
- Dashboard and KPI design

## Workbook Structure
| Sheet | Purpose |
|---|---|
| Orders_cleaning | Cleaned order-level data |
| Kpi | Total Products, Total Sales, Total SKUs, Average Delivery Time, Total Orders |
| Charts | Pivot Tables and charts used for the analysis |
| Report | Final interactive dashboard with slicers |

## Dashboard Charts
1. Top 10 products by sales
2. Bottom 10 SKUs by sales
3. Contribution of sales by city
4. Sales over weekdays
5. Sales by category
6. Average delivery time by city

**Filters (slicers):** Customer Segment, Customer Type, Category

## Preview
![Dashboard](images/02_report.png)
![KPIs](images/01_kpi.png)

## How to Use
1. Download `excel/zepto_sales_cleaned.xlsx`.
2. Open it in Microsoft Excel on a computer (slicers need the desktop app).
3. Go to the Report sheet and click the slicers to filter the dashboard.

