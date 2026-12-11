# Sales_Analytics_Overview_Dashboard🌟

Hi👋, I'm Sana. This is my end-to-end sales analytics project.
I took a plain sales CSV and turned it into a dashboard people can actually use, all inside Microsoft Fabric.

**What is this project?**

It started with one CSV file of sales orders. I wanted to take it all the way: bring the data in, clean it, organise it properly and finally show it in a Power BI dashboard that a sales team could open and understand in a minute.
Everything lives in one Microsoft Fabric workspace, so you can follow the data from the first file to the last chart.

# What the dashboard tells you?

**The dashboard is called Sales Analytics Overview, and it answers the questions a sales team asks first:**
How much did we sell? ₹13.6M (about $164.38K)
How many orders came in? 1,268
How many units went out? About 10.0K
What does an average order look like? Around ₹10.8K in revenue and 8.03 units

**Beyond those six numbers, a few things stood out while I built it:**

Electronics brings in the most revenue (₹9.0M), but Office Supplies sells the most units. It makes up almost 70% of everything sold.
North and West are neck and neck on revenue, at about ₹3.6M each. North also has the most orders (328).
The top customer, Vivek Chopra, spent ₹532,816 across 40 orders.

You can filter everything by date, month, quarter or year, and there's a button to reset it all.

I built a small **pipeline** in Fabric that does the heavy lifting. This is the journey the data takes:

The pipeline picks up the CSV and drops the raw file into the lakehouse.
A notebook loads it into a Delta table (my bronze layer), exactly as it arrived.
Another notebook cleans it up and fixes the data types (the silver layer).
A third notebook builds the gold layer: the tidy, business-ready tables.
The final step copies the finished tables into a warehouse, where Power BI can read them.

From there I built a semantic model and the Power BI report on top. The whole workspace runs on a **Microsoft Fabric trial capacity (F64)**.

# Data Model

I used a star schema. There's one fact table, fact_sales, with one row per order, and four dimension tables around it: customers, products, regions and dates. Each dimension connects to the fact table with a one-to-many relationship, which keeps the filters clean and the report fast.

**About the data**
File: sales_data.csv
Size: 1,525 rows and 8 columns
Period: January 2023 to December 2024
Covers: 40 customers, 4 regions (North, South, East, West) and 3 product categories (Electronics, Furniture, Office Supplies)
Columns: OrderID, OrderDate, CustomerName, Region, ProductCategory, Revenue, Quantity, Status

# Dashboard Image:
<img width="1151" height="728" alt="Screenshot 2026-12-11 110520" src="https://github.com/user-attachments/assets/b1a8e03a-42d4-4ab2-b57b-819fa9959a96" />

# What I learned along the way🎓:

The disappearing chart. My stacked column chart worked perfectly in Power BI Desktop, then showed up blank after I published it, while my other charts were fine. Fixing it taught me how the Power BI Service differs from Desktop, and how to troubleshoot fields, filters and visuals one step at a time.

Cleaning messy data. Power Query showed me that good analysis starts long before the first chart.

Storytelling with data. Choosing the right visual for the right question is harder than it looks, and I'm still learning it.

---
⭐ If you found this project helpful, please consider giving it a star. It means a lot!
