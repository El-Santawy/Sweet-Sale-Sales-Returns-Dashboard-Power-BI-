# Sweet Sale: Sales & Returns Dashboard (Power BI)

An interactive Power BI dashboard that analyzes a year of sweets sales across 61 stores and 26 products. It shows what sells, where it sells, when it sells and how much comes back as returns.

![Main dashboard](images/01-main-dashboard.png)

> I built this while following a YouTube tutorial: _add the video link here_. The analysis and findings below come from my own look at the data.

## Overview

The dashboard has three pages: a main page with the big numbers, a sales page that ranks stores, and a returns page that shows where returns come from. Beyond building the pages, I went through the data to answer a few practical questions: when do sales peak, which products and stores carry the business, how do discounts line up with sales, and where do returns concentrate.

## Questions this project answers

- How much did we sell and how much came back as returns?
- Which months are strong and which are weak?
- Which products and stores bring most of the sales?
- Which products and stores have the most returns?
- How do the monthly discounts relate to sales?

## The data

An Excel sheet of sales transactions: 4,066 lines covering January to December, 61 stores and 26 products (cakes, kunafa and other sweets). Each line has the store, date, product, quantity, price, a discount percentage and a sales code. A second small sheet links each sales code to a recipient.

## Dashboard walkthrough

### Main Dashboard

- **KPI cards:** Total Sales, Total Returns, Sold Quantity, number of stores and number of products.
- **Total Sales by Month:** a line chart of sales across the year.
- **Top products and top stores:** two lists ranked by sales.
- **Month slicer:** pick a month and every number on the page updates. January is shown in the second screenshot.
- **Navigation buttons** to move between pages.

### Sales Dashboard

Total sales with its share of the total, sold quantity, store and product counts, and two bar charts: the **Top 10 stores** and the **Bottom 10 stores** by sales.

### Returns Dashboard

Total returns, sold quantity, store and product counts, and two charts showing the **top 10 and bottom 10 products by returns**.

## KPIs explained

| KPI | How it is calculated | What it tells you |
|---|---|---|
| Total Sales | Sum of quantity x price. Return lines are negative, so this is net of returns and before discounts | What the stores bought, minus what came back |
| Total Returns | Sum of the return lines, shown as a positive number | The value of goods returned |
| Total Quantity | Sum of quantity | Units sold, net of returned units |
| Stores / Products | Distinct count | How wide the business is |
| Return Rate | Total Returns divided by Total Sales | How much of sales comes back |

## Key findings

### 1. The big picture

- Total sales are about **$20.5M** (net of returns, before discounts) and returns are **$1.63M**, which is **7.9%** of sales.
- Quantity is **33,354 units** net: 36,295 sold and 2,941 returned.
- After deducting the discounts (about $1.35M), sales come to roughly **$19.2M**.

### 2. Seasonality and discounts

| Month | Sales | Discount rate | Returns |
|---|---|---|---|
| Jan | $1.57M | 1% | $43K |
| Feb | $1.22M | 1% | $6K |
| Mar | $1.10M | 1% | $68K |
| Apr | $1.17M | 1% | $119K |
| May | $0.81M | 1% | $62K |
| Jun | $1.68M | 1% | $160K |
| Jul | $1.00M | 2% | $276K |
| Aug | $1.44M | 7% | $69K |
| Sep | $2.16M | 9% | $369K |
| Oct | $2.98M | 12% | $37K |
| Nov | $3.51M | 15% | $148K |
| Dec | $1.91M | 4% | $270K |

- **November is the peak** with $3.51M, 17% of the whole year. September to November together bring **42%** of annual sales. May is the lowest month at $0.81M.
- The discount rate follows the calendar: 1% from January to June, then it climbs to 15% in November and drops to 4% in December. Sales rise along with it, from $1.44M in August to $3.51M in November, then fall in December.
- About 80% of all discount value is given in September, October and November. The data can't separate the effect of the discount from the effect of the season, so this is a pattern, not proof.

### 3. Products

| Product | Sales | Share | Returns | Return rate |
|---|---|---|---|---|
| Caramel Cake | $5.75M | 28.0% | $493K | 8.6% |
| Chocolate Cake | $3.44M | 16.8% | $147K | 4.3% |
| Honey Cake | $2.18M | 10.6% | $178K | 8.1% |
| Toffee Cake | $2.15M | 10.5% | $274K | 12.8% |
| Vanilla Cake | $1.90M | 9.2% | $49K | 2.6% |
| Pistachio Cake | $1.88M | 9.2% | $75K | 4.0% |

- **Six cakes bring 84% of sales.** Caramel Cake alone is 28%.
- 12 of the 26 products sell under $25K each and together make about 0.2% of sales. Two of them (Cupcake and Cream Roll) have negative sales because their returns are bigger than their sales.
- Four cakes (Caramel, Toffee, Honey and Chocolate) account for $1.09M of the $1.63M in returns, which is two thirds. Toffee Cake has the highest return rate among the big sellers (12.8%), while Vanilla Cake returns very little (2.6%).
- Some kunafa items have high return rates (Berry Kunafa 26%, Caramel Kunafa 21%) but on small amounts.

### 4. Stores

| Store | Sales | Share | Returns | Return rate |
|---|---|---|---|---|
| Massa Store | $2.17M | 10.6% | $392K | 18.1% |
| Gold Store | $1.63M | 7.9% | $144K | 8.9% |
| Tasbeeh Store | $1.23M | 6.0% | $39K | 3.2% |
| Oxal Store | $1.18M | 5.8% | $215K | 18.2% |
| South Store | $1.15M | 5.6% | $21K | 1.8% |

- The **top 5 stores bring 36% of sales and the top 10 bring 51%**. The 10 smallest stores together bring only 1.2%, and 17 of the 61 stores sold under $100K.
- **Massa Store and Oxal Store return about 18% of what they buy**, and together they make 37% of all returns. Tasbeeh Store and South Store, which sell almost as much, return only 3% and 2%.

### 5. Returns over time

- July, September and December hold **56% of all returns** ($915K). In July returns were 28% of that month's sales.
- October, the second biggest sales month, had almost no returns (1.3%).

### 6. Sales codes

- The four sales codes are linked to four recipients. Two of them (5n and 5p) bring **70% of sales**, each around $7.1M to $7.3M, while code 5k brings 6.7% ($1.4M).
- Each code serves between 51 and 60 stores, so the codes don't split the stores into separate territories.

## What a manager should watch

1. **Plan for the last quarter.** Sales jump from September to November, so stock, production and delivery capacity matter most there. May and July are the weakest.
2. **Check what the deep discounts cost.** October and November discounts are 12% and 15% and cost about $885K. The data has no costs, so it can't show whether the extra sales were worth it.
3. **Look at returns by month and by store.** July, September and December, plus Massa Store and Oxal Store, deserve a closer look at quality, shelf life and order sizes.
4. **Watch the concentration.** Six cakes make 84% of sales and ten stores make half of them.
5. **Decide about the long tail.** 12 products make almost nothing and two lose money after returns. Promote them or drop them.
6. **Look at the weakest sales code (5k)** and the smallest stores to see what is holding them back.

## Data notes and limits

- Total Sales is quantity x price. It includes returns as negative lines and **does not deduct discounts**.
- The KPI cards round the numbers: $20.5M shows as $21M and $1.63M shows as $2M.
- The data has no costs or profit, so I can't say anything about margin.
- It covers a single year, so I can't tell whether the seasonal pattern repeats.
- Some products and stores have more returns than sales this year (for example Ice Cream, Cupcake, Cream Roll and Salem Store). That probably means they returned goods sold in an earlier period.
- The discount seems to be set by month, so its effect can't be separated from seasonal demand.
- Most small stores and products have only a few transactions, so treat their numbers as signals.

## Data model and preparation

The model has a sales table (`all sales`) and a small lookup table (`Sheet2`) linked by the sales code in a many-to-one relationship, plus an automatic date table.

Power Query steps:

- Loaded the Excel sheet, promoted headers and set the data types.
- Renamed the store column and converted the date column to real dates.
- Removed rows with no quantity.
- Added a net total column (quantity x price) and removed the original total.
- Set the discount column as a percentage.
- Added a returns column: the net value when it is negative, flipped to a positive number, and 0 otherwise.
- Added the month number and month name for the slicer.

## DAX

```DAX
Total Sales    = SUM ( 'all sales'[صافي الاجمالي] )
Total Returns  = SUM ( 'all sales'[المرتجعات ] )
Total Quantity = SUM ( 'all sales'[كمية] )
Return Rate    = [Total Returns] / [Total Sales]
```

The Arabic columns are: net total (صافي الاجمالي), returns (المرتجعات) and quantity (كمية).

## Tools

Power BI Desktop, Power Query, DAX

## Credits

Built while following a YouTube tutorial: _add the video link here_. The findings, the notes and this README are my own work.

## How to open

Download `Data_Analysis_Project.pbix` and open it in Power BI Desktop. The data is already loaded in the file. To refresh it, point the queries to your own copy of the Excel file.

## More screenshots

![Month filter applied](images/02-main-dashboard-january.png)
![Sales dashboard](images/03-sales-dashboard.png)
![Returns dashboard](images/04-returns-dashboard.png)
