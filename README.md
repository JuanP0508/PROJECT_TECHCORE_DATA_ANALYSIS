## TechCore Sales Dashboard - Power BI

#### Project Description

## (DISCLAIMER: The contents of the files may be in Spanish; they will be translated soon) 

TechCore is a retail chain specializing in the sale and distribution of computers across all price ranges, with locations in several cities across Colombia. TechCore is experiencing rapid growth. This project consists of an interactive analytical report designed for TechCore. The objective is to monitor business KPIs, analyze performance by branch, and identify purchasing patterns for technology products. 



#### What will you find in these folders?



Here you will find everything related to the project, its progress divided into folders, as well as the README file, which details the completed project. 



#### Project Steps



1. Cleaning the “sales” dataset



To begin the project, the “sales” dataset was cleaned using Power Query. During this process, we performed normalization, data replacement, creation of custom columns with their respective measures, renaming of columns to maintain a consistent structure, column format changes, and correction of null/empty data errors. The dataset was exported using M code to an Excel workbook, from which it was finally exported to CSV. 



2\. Data Modeling 



Data modeling consisted of importing the CSV generated from the “sales” dataset as “sales_cleaned” in Python. With this, the respective tables for the proposed data model for the company were created using Pandas and its DataFrames (df). The tables created were: branches, cities, customers, products, salespeople, payment_method, sales (transactions), and sales_details. Each of these tables was created with its respective primary key and interconnected with one or more foreign keys, depending on the table. Upon completing the Python script, it was exported to an Excel workbook (.xlsx) using the openpyxl library


3. Dashboard and Data Presentation



After creating the necessary tables for the data model, the ModeloRelacional.xlsx file was imported into the Power BI platform. We began by organizing the relational model and inserting a final calendar table into the model, in which the dates to be used were arranged hierarchically. We also reviewed the cardinalities of each table and corrected some errors. Finally, we performed calculations and measures in DAX, such as total sales, average ticket, top 5 sales, and others, for use in cards and filters. The dashboard was built using native Power BI tools. Filters were used and aesthetically modified, along with timelines, bar charts, and scatter plots for intuitive data visualization. Finally, a two-color scheme was used in the presentation—black and blue—for titles, filters, and dashboards.





#### Model Architecture


Unlike a simple flat table, a Star Schema was implemented to optimize performance and scalability:

\- Fact Tables: Sales and SalesDetails.

\- Dimension Tables: Customers, Products, Branches, Calendar, PaymentMethod, Cities, Salespeople

\- Relationships: One-to-many relationships (1:\*) correctly mapped.



#### Key DAX Measures

Explicit measures were created to ensure data integrity:

\- Average Receipt: DIVIDE(SUM(Sales), DISTINCTCOUNT(Invoices)) - Allows you to see the actual cost per transaction.

\- Products Sold: SUM(SalesDetails\[Quantity]) - Calculated from the details table for exact precision.

\- Total Sales: Total Sales = SUM(Sales\[TotalAmount]) - Calculates the total historical sales 

\- Number of Products Sold: Products Sold = SUM(SalesDetails\[Quantity]) - Shows how many products were sold

\- Among other metrics such as Average Price per Product, Current Month Sales, and Top Product by Sales, which were also used in the dashboard





#### Tools Used



\- Power Query: For data cleaning and transformation (ETL)

\- Python 3.11.9: for building the relational model

\- Perplexity: support for Power Query exports

\- Visual Studio Code: Python runtime environment

\- DAX: For creating complex calculated measures.

\- Power BI Desktop: For modeling, visualization, and DAX calculations.#### Key DAX Measures

Explicit measures were created to ensure data integrity:

\- Average Receipt: DIVIDE(SUM(Sales), DISTINCTCOUNT(Invoices)) - Allows you to see the actual cost per transaction.

\- Products Sold: SUM(SalesDetails\[Quantity]) - Calculated from the details table for exact precision.

\- Total Sales: Total Sales = SUM(Sales\[TotalAmount]) - Calculates the total historical sales 

\- Number of Products Sold: Products Sold = SUM(SalesDetails\[Quantity]) - Shows how many products were sold

\- Among other metrics such as Average Price per Product, Current Month Sales, and Top Product by Sales, which were also used in the dashboard



#### Tools Used



\- Power Query: For data cleaning and transformation (ETL)

\- Python 3.11.9: for building the relational model

\- Perplexity: support for Power Query exports

\- Visual Studio Code: Python runtime environment

\- DAX: For creating complex calculated measures.

\- Power BI Desktop: For modeling, visualization, and DAX calculations.




#### Dashboard Features

1\. Dynamic Segmentation: Filters by brand, gender, age, date range, products, payment methods, etc.

2\. Geographic Analysis: Bubble map to visualize sales intensity by city, line chart to visualize sales over time, bar charts to view sales metrics, and cards to create more general charts 

3\. Interactions: All charts are connected (cross-filtering) to drill down into the data with a click.



#### 

#### Key Findings

\- Medellín is the leading city: The capital of Antioquia has established itself as the strongest market in terms of sales

\- Payment Preference: 66% of revenue comes from cards (credit and debit), with credit being the #1 option 

\- Most Profitable Brands: Lenovo leads the market with 265 million in sales, closely followed by HP

\- Customer Behavior: The average transaction value is $46.14 million



---

Project completed as part of the Data Analysis Portfolio.

Author: Juan Pablo Peña Gutiérrez


