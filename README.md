# Superstore Sales Dashboard (Power BI)

An interactive two-page Power BI dashboard built on 9,994 retail orders (2014 to 2017). It tracks sales and profit over time, shows where the business performs well or poorly by region, state, category and customer, and highlights the products that lose money.

**Tools:** Power BI Desktop, DAX, Power Query | **Dataset:** Sample Superstore (Kaggle)

---

## Dashboard Preview

**Page 1: Overview**

![Overview](images/overview.png)

**Page 2: Profit and Product Analysis**

![Profit Analysis](images/profit_analysis.png)

A PDF export is also available: [`superstore_dashboard.pdf`](superstore_dashboard.pdf).

## Business Problem

A retail manager wants to know:

- How are sales and profit growing year over year?
- Which regions, states and categories drive results, and where is margin weak?
- Which products lose money, and does discounting play a part?
- Who are the most profitable customers?

The dashboard answers these questions with filters for **Year**, **Region** and **Segment** so that managers can explore the data themselves.

## Dataset

- **Source:** [Superstore Dataset](https://www.kaggle.com/) (Kaggle), a sample retail dataset
- **Size:** 9,994 order lines, 5,009 orders, 793 customers
- **Period:** 2014 to 2017
- **Main columns:** Order ID, Order Date, Ship Date, Ship Mode, Customer ID and Name, Segment, Region, State, City, Category, Sub-Category, Product Name, Sales, Quantity, Discount, Profit
- **Currency:** US dollars

The raw dataset is not included in this repository; download it from Kaggle if you want to rebuild the report.

## Data Preparation

| Step | What was done |
|---|---|
| Load | Imported the Orders table with Get Data and renamed it `Orders` |
| Data types | `Order Date` and `Ship Date` set to Date; `Sales`, `Profit`, `Discount` set to Decimal; `Quantity` to Whole number; IDs to Text |
| Postal Code | Changed from number to Text so it is not summed |
| Row ID | Set to "Don't summarize" |
| Date table | Created a `Date` table with DAX (`CALENDAR`), added Year, Month and Month No columns, sorted Month by Month No, marked it as the date table |
| Relationship | `Date[Date]` to `Orders[Order Date]` (one-to-many, single direction) |

## DAX Measures

```DAX
Total Sales = SUM(Orders[Sales])
Total Profit = SUM(Orders[Profit])
Profit Margin % = DIVIDE([Total Profit], [Total Sales])
Total Orders = DISTINCTCOUNT(Orders[Order ID])
Total Customers = DISTINCTCOUNT(Orders[Customer ID])
Avg Order Value = DIVIDE([Total Sales], [Total Orders])
Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))
YoY Sales Growth % = DIVIDE([Total Sales] - [Sales LY], [Sales LY])
```

## Dashboard Pages

**Page 1: Overview**
- Slicers: Year, Region, Segment
- KPI cards: Total Sales, Total Profit, Profit Margin %, Total Orders, Total Customers
- Monthly Sales by Year (line chart)
- Sales by Category (bar chart)
- Top 10 States by Sales (bar chart)

**Page 2: Profit and Product Analysis**
- Profit by Sub-Category (bar chart with conditional colours: red for losses, teal for profits)
- Average Discount vs Profit Margin by Sub-Category (scatter chart)
- Top 5 Customers by Profit (table with Top N filter)
- Key Insights text box

## Key Results

Overall: **$2.30M sales, $286K profit, 12.5% profit margin, 5,009 orders, 793 customers.**

**By year**

| Year | Sales | Profit | Margin | Orders | Customers |
|---|---|---|---|---|---|
| 2014 | $0.48M | $50K | 10.2% | 969 | 595 |
| 2015 | $0.47M | $62K | 13.1% | 1,038 | 573 |
| 2016 | $0.61M | $82K | 13.4% | 1,315 | 638 |
| 2017 | $0.73M | $93K | 12.7% | 1,687 | 693 |

**By region**

| Region | Sales | Profit | Margin | Orders |
|---|---|---|---|---|
| West | $0.73M | $108K | 14.9% | 1,611 |
| East | $0.68M | $92K | 13.5% | 1,401 |
| Central | $0.50M | $40K | 7.9% | 1,175 |
| South | $0.39M | $47K | 11.9% | 822 |

**By segment**

| Segment | Sales | Profit | Margin | Orders | Customers |
|---|---|---|---|---|---|
| Consumer | $1.16M | $134K | 11.5% | 2,586 | 409 |
| Corporate | $0.71M | $92K | 13.0% | 1,514 | 236 |
| Home Office | $0.43M | $60K | 14.0% | 909 | 148 |

## Insights

1. **Sales grew steadily after 2015.** Sales were roughly flat between 2014 and 2015, then grew about 30% in 2016 and about 20% in 2017, reaching $0.73M. Profit nearly doubled from $50K to $93K over the four years.
2. **Margin is slipping.** Profit margin rose from 10.2% (2014) to 13.4% (2016) but fell to 12.7% in 2017, even though sales kept growing.
3. **The West leads, the Central region lags.** The West has the highest sales ($0.73M) and margin (14.9%). Central earns only 7.9% margin, well below the 12.5% overall figure.
4. **Consumers bring the volume, Home Office brings the margin.** The Consumer segment generates about half of all sales ($1.16M) and orders, but has the lowest margin (11.5%). Home Office is the smallest segment ($0.43M, about 19% of sales) with the highest margin (14.0%), and Corporate sits in between (13.0%). Technology is the top category in all three segments.
5. **Sales concentrate in a few states.** California is the top state with about $0.46M (roughly a fifth of all sales), followed by New York and Texas. Each region has its own leader: California (West), New York (East), Texas (Central), Florida (South).
6. **Only 3 of 17 sub-categories lose money:** Tables (-$18K), Bookcases (-$3K) and Supplies (-$1K).
7. **Furniture is the weak spot in the West.** In the West, Furniture sells as much as Technology ($0.25M) but earns only a 4.6% margin, compared with 17.6% for Technology and 23.8% for Office Supplies.
8. **Discounts matter, but they are not the whole story.** Tables and Bookcases combine average discounts above 20% with negative margins. However, Binders carry the heaviest average discount (about 37%) yet stay profitable, so discount policy should be reviewed product by product.
9. **Profit comes from a few products and customers.** Copiers ($56K), Phones ($45K) and Accessories ($42K) are the largest profit drivers. The top 5 customers (led by Tamara Chand with $9.0K profit) contribute about 11% of total profit.
10. **Sales rise toward the end of each year,** with peaks around September and November to December.

## Recommendations

- **Cap or review discounts** on Tables and Bookcases, which lose money at high discount levels.
- **Investigate Central region margin** (7.9%): check pricing, discounting and shipping costs in that region.
- **Review Furniture pricing and discounts in the West,** where sales are high but margin is only 4.6%.
- **Review pricing and discounts for the Consumer segment,** which is half of sales but has the lowest margin, and look for ways to grow Corporate and Home Office accounts, which earn higher margins.
- **Promote high-margin products** such as Copiers, Phones and Accessories.
- **Plan inventory and marketing for the year-end peak,** and protect top customers with loyalty offers.

## How to Open the Report

1. Download `superstore_dashboard.pbix` from this repository.
2. Open it in **Power BI Desktop** (free, Windows).
3. Use the Year, Region and Segment slicers, and click bars or chart points to cross-filter the page.

## Repository Structure

```
superstore-powerbi-dashboard/
├── README.md
├── superstore_dashboard.pbix
├── superstore_dashboard.pdf
└── images/
    ├── overview.png
    └── profit_analysis.png
```

## Limitations

- Superstore is a sample dataset, so the findings illustrate analysis techniques rather than a real company.
- Findings were read from the dashboard visuals, and some values are rounded.
- The dashboard describes 2014 to 2017 only.

## Author

**Chirag Vohra**
[LinkedIn](https://www.linkedin.com/in/chirag-vohra-4ba3793b2/) | [GitHub](https://github.com/Cv-cyber) | chiragdvohra@gmail.com
