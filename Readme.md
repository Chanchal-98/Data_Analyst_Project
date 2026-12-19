## E-commerce Data Analysis Project

===========================================================================================

## How to Use This Project
1. Open Ecommerce_Unclean_Project.xlsx to view the original dataset.
2. Open data_analyst.ipynb in Jupyter Notebook.
3. Run the notebook cells to perform the data-cleaning steps and generate Clean_Ecommerce.csv.
4. Configure your local MySQL connection, then run the notebook's database export step if required.
5. Run the SQL analysis queries in MySQL.
6. Open data_analyst_ecommerce.pbix in Power BI Desktop to view the report.

===========================================================================================

## Project Overview
This project analyzes e-commerce order data using Microsoft Excel, Python (Pandas and NumPy), MySQL, and Power BI. The workflow starts with the raw Excel dataset, cleans and prepares the data in Python, stores the cleaned data in MySQL, and uses the data for analysis and dashboard reporting.


## Tools and Technologies
- Microsoft Excel – Original dataset and spreadsheet work
- Python – Data cleaning and preparation
- Pandas – Data loading, inspection, transformation, and export
- NumPy – Handling invalid values and missing data
- MySQL – Storing and querying the cleaned e-commerce data
- Power BI – Data visualization and dashboard reporting


## Project Files
# #File	                                ## Description
1. Ecommerce_Unclean_Project.xlsx   	Original e-commerce dataset before cleaning
2. data_analyst.ipynb	                Jupyter Notebook containing the Python data-cleaning workflow
3. Clean_Ecommerce.csv	                Cleaned dataset exported from Python
4. data_analyst_ecommerce.pbix	        Power BI report file for the e-commerce project

## Dataset
The original Excel workbook contains 524 rows and 15 columns. The fields include:
- Order ID and order dates
- Customer name, email, and phone
- City and state
- Product and category
- Quantity, unit price, and discount
- Payment mode and order status
- Delivery date

## The cleaned CSV contains 380 rows and 21 columns. Python also adds calculated and date-related fields such as Sales, Net_amount, Profit, Month, Year, and WeekDay.

===========================================================================================

## Python Data Cleaning
The Jupyter Notebook uses Pandas and NumPy to:
1. Load the original Excel dataset.
2. Inspect dataset information, summary statistics, and shape.
3. Check for missing values and duplicate records.
4. Remove duplicate records.
5. Replace invalid values such as N/A, NULL, and empty strings with missing values.
6. Remove extra spaces and standardize customer names, cities, and states.
7. Keep records with valid email-format entries containing @.
8. Convert order and delivery dates to datetime format.
9. Convert quantity, unit price, and discount columns to numeric values.
10. Remove records where quantity is zero or negative.
11. Fill selected missing values in discount, phone, and delivery date.
12. Calculate sales, net amount, and profit.
13. Extract month, year, and weekday from the order date.
14. Export the cleaned dataset to Clean_Ecommerce.csv.
15. Load the cleaned DataFrame into the MySQL ecommerce database table.


## Calculated Columns
- Sales = Qty * Unit_Price
- Net_amount = Sales - (Sales * Discount / 100)
- Profit = Net_amount * 0.20

==========================================================================================

## MySQL Analysis
The cleaned data is stored in the ecommerce database, in a table named ecommerce.

## The SQL analysis includes:
- Viewing records using SELECT
- Counting total orders
- Calculating total sales
- Finding product-wise sales
- Summarizing monthly sales
- Finding product-wise profit
- Analyzing payment mode distribution
- Filtering cancelled orders

===========================================================================================

## Power BI
The Power BI report file is data_analyst_ecommerce.pbix. Open it using Power BI Desktop to view the report and its visuals.


