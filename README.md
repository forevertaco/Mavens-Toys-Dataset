Mavens Toys Sales & Inventory Analysis – Power BI Project

This repository contains a complete Power BI project analyzing the sales performance, product catalogue, store operations, and inventory health of Mavens Toys. The project combines four core datasets — sales, products, stores, and inventory — to build a unified analytical model that supports data-driven decisions.

📂 Dataset Overview

The project uses four datasets:

1. sales.csv

Contains all recorded transactions.
Key Columns:

Sale_ID

Date

Store_ID

Product_ID

Units

2. products.csv

Contains product-level information.
Key Columns:

Product_ID

Product_Name

Product_Category

Product_Cost

Product_Price

3. stores.csv

Information about each store location.
Key Columns:

Store_ID

Store_Name

Store_City

Store_Location (Residential, Commercial, Downtown)

Store_Open_Date

4. inventory.csv

Shows store-level stock availability.
Key Columns:

Store_ID

Product_ID

Stock_On_Hand

📊 Project Objectives

This Power BI report aims to provide clear insights into:

Total sales performance across years

Store-level and city-level revenue contribution

Product categories driving the highest demand

Units sold and profitability patterns

Inventory availability and potential stockout risks

Seasonal sales trends and customer purchasing behavior

📈 Key KPIs

Total Sales Amount

Total Units Sold

Gross Profit (using Product Price – Product Cost)

Profit Margin %

Average Units per Transaction

Inventory Levels & Stock-Out Flags

🧮 DAX Measures Used
Total Sales = SUMX(Sales, Sales[Units] * RELATED(Products[Product_Price]))

Total Cost = SUMX(Sales, Sales[Units] * RELATED(Products[Product_Cost]))

Total Profit = [Total Sales] - [Total Cost]

Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)

Total Units Sold = SUM(Sales[Units])

Stock Status = IF(SUM(Inventory[Stock_On_Hand]) > 0, "In Stock", "Out of Stock")

📊 Dashboard Features

Interactive sales trends by year, month, product, and city

Store performance comparison

Product category contribution analysis

Inventory vs. demand visuals

Drillthrough pages for stores and products

Filterable slicers for:

Year

Store

Product Category

City

🛠 Tools & Technologies

Power BI Desktop

Power Query for cleaning & transformations

DAX for calculations

Data Modeling (Star Schema)

📁 Repository Contents
File	Description
Mavens_Toys_Sales.pbix	Full Power BI dashboard
sales.csv	Transaction data
products.csv	Product catalogue
inventory.csv	Store-level stock information
stores.csv	Store directory
README.md	Project documentation

🚀 How to Use
Download the .pbix file.

Open it in Power BI Desktop.

Explore insights using slicers, drilldowns, and interactive visuals.

📬 Contact

Feel free to reach out for improvements, collaboration, or deeper analysis.
