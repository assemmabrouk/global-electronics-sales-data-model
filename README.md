Global Electronics Retailer — Sales & Operations Analysis

This project analyzes 62,884 retail transactions ($55.76M in revenue across 26,326 orders) from 2016 to February 2021.
Instead of using flat spreadsheets and VLOOKUP, I built a relational data model in Excel using Power Query, Power Pivot, and DAX to answer four core business questions about product sales, customer locations, seasonality, shipping times, and online vs. in-store performance.
Note: GitHub doesn't support interactive Excel Data Models in the browser. To test the slicers and filters yourself, download Global_Electronics_Sales_Operations_Model.xlsx and open it in Excel.

Key Findings

• Top Products & Cities: Computers ($19M) and Home Appliances ($11M) bring in more than half of all revenue. By city, Toronto ($600.8K), New York ($492.4K), and Los Angeles ($468.0K) lead globally.
• Seasonal Trends: Sales consistently jump during the holiday season (December–February) and drop every spring (March–April) before picking back up in May. (Note: 2021 data ends on February 20).
• Faster Shipping Over Time: Only online orders require shipping (in-store purchases are taken home at checkout). Average online delivery times improved from over 8 days in early 2016 down to 4.53 days overall (stabilizing around 4.0–4.5 days from 2018 onward).
• In-Store vs. Online Order Value: Physical stores have a 4.6% higher Average Order Value ($2,137.82) than online orders ($2,043.79), showing room to grow online basket sizes through product bundles or free-shipping thresholds.

How I Built the Data Model

1. Data Cleaning (Power Query): Fixed data types, trimmed extra spaces, capitalized city names properly, and removed duplicate keys from the lookup tables (Customers, Products, Stores). I also created a continuous Date Table and combined Date + Currency into a composite key so the Exchange_Rates table could link cleanly to Sales.
2. Relationships (Power Pivot): Connected the central Sales table to Products, Customers, Stores, Date Table, and Exchange_Rates in a Star Schema. I kept Order Date as the active date relationship and Delivery Date as an inactive relationship.
3. Calculations (DAX): Added a Sales Channel column (Online vs. In-Store) and wrote custom DAX measures for revenue, orders, average order value, and delivery days:
dax
Total Revenue := 
SUMX(
    Sales,
    Sales[Quantity] * RELATED(Products[Unit Price USD])
)

Total Orders := DISTINCTCOUNT(Sales[Order Number])

Avg Order Value := DIVIDE([Total Revenue], [Total Orders])

Avg Delivery Days := 
AVERAGEX(
    FILTER(Sales, NOT(ISBLANK(Sales[Delivery Date]))),
    DATEDIFF(Sales[Order Date], Sales[Delivery Date], DAY)
)
Use code with caution.

Files in This Repo

• Global_Electronics_Sales_Operations_Model.xlsx — The full Excel workbook with Power Query steps, Power Pivot model, and interactive dashboard.
• images/ — Screenshots of the dashboard, Star Schema diagram, and DAX measures.
• README.md — Project summary and notes.
