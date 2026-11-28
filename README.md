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


### Yearly Revenue Trend

<table>
  <tr>
    <td><img src="imgs/power bi brazil 03.png" alt="2016 Revenue" width="100%"/></td>
    <td><img src="imgs/power bi brazil 02.png" alt="2017 Revenue" width="100%"/></td>
    <td><img src="imgs/power bi brazil 01.png" alt="2018 Revenue" width="100%"/></td>
  </tr>
  <tr>
    <td align="center"><b>2016</b></td>
    <td align="center"><b>2017</b></td>
    <td align="center"><b>2018</b></td>
  </tr>
</table>



### Top Product Categories
![Top Categories](imgs/brazil%20olist%20power%20bi%20product.png)


### Top Cities
![Top Cities](imgs/brazil%20olist%20power%20bi%20city.png)


## 🔍 Key Insights
- **Total Revenue:** R$13.28M from 96,790 completed orders
- **Total Customers:** 93,654
- **Average Order Value:** R$137.24
- **Top Category:** `health_beauty` generating over R$1.2M alone
- **Top City:** São Paulo dominates revenue across all categories followed by Rio De Janeiro
- **Yearly Growth:** Revenue grew ~20% from 2017 to 2018


### 📈 Yearly Revenue Performance

| Year | Total Revenue | Peak Month | Peak Month Revenue |
|------|---------------|------------|-------------------|
| 2016 | R$ 43,381.61 | October | R$ 43,235.74 |
| 2017 | R$ 5,990,719.59 | November | R$ 992,047.17 |
| 2018 | R$ 7,248,923.28 | May | R$ 984,371.59 |

### 📊 Key Observations

- **2018 was the strongest year**, generating R$ 7.25M in revenue—a 21% increase over 2017.
- **November 2017 was the single highest revenue month** (R$ 992K), likely driven by Black Friday and holiday shopping.
- **May 2018 was the peak month for 2018** (R$ 984K), but revenue declined steadily after May.
- **2016 was a partial year** (starting in September/October), which explains the significantly lower revenue.
- **Seasonal pattern:** Revenue tends to spike in November (Black Friday) and May (mid-year sales events).

