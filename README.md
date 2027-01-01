# Superstore Sales and Profitability Dashboard

## Project Overview
A 3-page interactive Power BI dashboard showing where a US retail business makes money, where it loses it, and how its customers and shipping perform.

## Dashboard Preview

### Executive Overview
![Executive Overview](Screenshots/Executive%20Overview.png)

### Product and Profitability
![Product and Profitability](Screenshots/Product%20and%20Profitability.png)

### Customers and Shipping
![Customers and Shipping](Screenshots/Customers%20and%20Shipping.png)

## Business Questions
- How are sales and profit changing year over year?
- Which categories and sub-categories make or lose money?
- How does discount relate to profit margin?
- Who are the top customers, and which states are profitable?
- Which shipping mode is used most?

## Dataset
[Superstore Dataset on Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final): 9,994 rows of US retail orders from 2014 to 2017.

## Tools Used
- Power BI Desktop
- Power Query
- DAX

## Process
1. Cleaned the data and set data types in Power Query.
2. Created a date table and linked it to the orders table.
3. Wrote DAX measures for sales, profit, margin, year-over-year growth, order value and shipping days.
4. Designed three pages with slicers, conditional formatting and page navigation.

## Dashboard Pages
| Page | What it shows |
| --- | --- |
| Executive Overview | Sales, profit, margin, growth, monthly trend, segment, category and region |
| Product and Profitability | Sub-category profit, top 10 products, discount vs margin, category performance |
| Customers and Shipping | Customers, order value, shipping days, state profit, top customers, ship mode |

## Key Insights (2017)
- Sales reached $733K, up 20.4% on 2016, with $93K profit (12.7% margin).
- Technology earned $50.7K, about 54% of total profit (18.7% margin).
- Furniture sold $215K but earned only $3K (1.4% margin).
- Tables, Machines, Bookcases and Supplies made losses.
- West and East earned far more profit than South and Central.
- Consumer was the largest segment (45% of sales).
- 693 customers placed orders, with an average order value of $435.
- Standard Class handled 990 of 1,687 orders (about 59%), and average shipping time across all modes was 3.9 days.

## Recommendations
- Review discounting on Tables and Machines, which have high discounts and negative margins.
- Check pricing and costs for Supplies, which loses money despite low discounts.
- Investigate the reasons for low profit in the South and Central regions.

## How to Use
1. Download `Superstore Sales and Profitability Dashboard.pbix`.
2. Open it in Power BI Desktop.
3. Use the slicers to filter, and Ctrl + click the buttons to change pages.

A static copy is available in `Superstore Sales and Profitability Dashboard.pdf`.
