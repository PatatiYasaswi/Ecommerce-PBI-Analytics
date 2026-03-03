E-Commerce Sales Analytics Dashboard (Power BI)

Project Overview :
- This project focuses on transforming a messy e-commerce dataset into a professional executive-level interactive dashboard using Power BI.
- The dataset contained inconsistent formatting, missing values, combined columns, and business logic gaps. Using Power Query and DAX, the raw data was cleaned, transformed, and converted into meaningful business insights for decision-making.
- The final output is a single-page interactive dashboard designed for executive analysis.
  
  Tools & Technologies Used :
- Power BI Desktop
- Power Query (Data Cleaning & Transformation)
- DAX (Business Measures & KPIs)
- Excel / CSV Dataset

 Data Cleaning & Transformation (Power Query):
The following data preparation steps were performed
- Corrected data types (Date, Whole Number, Decimal)
- Trimmed and standardized text formatting
- Converted emails to lowercase
- Converted city names to proper case
- Split combined Product | Category column
- Replaced null discount values with 0
- Removed duplicate records
Created business logic columns:
- Total Amount = Quantity × Unit Price
- Discount Amount = Total Amount × (Discount / 100)
- Final Revenue = Total Amount – Discount Amount
- Extracted Month from Order Date

DAX Measures Created :
The following dynamic measures were implemented:
- Total Revenue = SUM('Ecommerce'[Final Revenue])
- Total Orders = COUNT('Ecommerce'[Order ID])
- Total Customers = DISTINCTCOUNT('Ecommerce'[Customer Name])
- Average Discount % = AVERAGE('Ecommerce'[Discount]) / 100
- These measures allow dynamic filtering through slicers and real-time KPI updates.

Dashboard Features :
The executive dashboard includes
- KPI Cards (Total Revenue, Total Orders, Total Customers, Average Discount)
- Revenue by City (Column Chart)
- Revenue by Category (Donut Chart)
- Monthly Revenue Trend (Line Chart)
- Top 5 Customers by Revenue
- Revenue by Product
- Discount Impact Analysis (Scatter Plot)
- Interactive slicers for City, Category, and Month

The dashboard follows clean design principles with consistent color themes, structured layout, and business-focused visual storytelling.
