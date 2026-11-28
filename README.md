# Olist E-Commerce Sales Analysis

## 📌 Project Overview
This project analyzes the Olist Brazilian E-Commerce dataset (2016–2018) to uncover sales trends, top-performing product categories, and regional revenue distribution. The data was cleaned and analyzed in MySQL, then visualized in Power BI.

## 🎯 Business Questions
1. What was the total revenue, total orders, and average order value?
2. How did revenue trend year over year (2016–2018)?
3. Which product categories generated the most revenue?
4. Which cities and states drove the most sales?
5. What is the net revenue after subtracting shipping costs?

## 🗂️ Dataset
- **Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Tables used:** I created a view called "sales_summary" to get the exact tables i needed for the analysis
- **Time period:** 2016–2018

## 🛠️ Tools Used
| Tool | Purpose |
|------|---------|
| MySQL | Data cleaning, joins, EDA, views |
| Power BI | Dashboard and visualization |

## 🧹 Data Cleaning
- Loaded 8 CSV files into MySQL
- Handled null values in date columns
- Translated Portuguese product categories to English
- Created a `sales_summary` view joining more than 4 tables
- Filtered revenue to only `delivered` and `invoiced` orders

## 📊 Dashboard Preview

### Full Dashboard
![Dashboard Overview](imgs/power%20bi%20finished%20visuals.PNG)


### KPI Cards
![KPI Cards](imgs/power%20bi%20brazil%2004.png)




