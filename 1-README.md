# Retail Sales Dashboard — Power BI

An end-to-end Power BI report on a 9,994-row US retail sales dataset covering 2015 to 2018. Four interactive pages: an overview, product performance, customer behaviour, and trends.

## Dashboard

**Overview**
![Overview](images/page-1.png)

**Products**
![Products](images/page-2.png)

**Customers**
![Customers](images/page-3.png)

**Trends**
![Trends](images/page-4.png)

## Headline numbers

| Metric | Value |
| --- | --- |
| Total sales | $2.30M |
| Total profit | $286K |
| Profit margin | 12.47% |
| Orders | 5,009 |
| Units sold | 37,873 |
| Customers | 793 |
| Products | 1,862 |

## What the analysis found

**Furniture is a third of revenue and almost none of the profit.** Furniture brings in $742K, 32% of sales, but only $18K of profit, 6% of the total. Technology earns $145K of profit on 36% of sales, and Office Supplies $122K on 31%.

**Three sub-categories lose money.** Tables lose $17.7K on $207K of sales, Bookcases $3.5K on $115K, and Supplies $1.2K on $47K. Tables is the fourth-largest sub-category by sales, so this is the biggest single lever in the report.

**Growth is steady but the margin is flat.** Sales rose from $484K in 2015 to $733K in 2018, and profit from $49.5K to $93.4K. The margin stays in the low teens throughout.

**Seasonality is sharp.** November is the strongest month at $352K, then December at $325K and September at $308K. February is the weakest at $60K.

**Home Office customers spend the most per order.** Average order value is $472.67 for Home Office, $466.41 for Corporate and $449.11 for Consumer. The West moves the most units, 12,266, against 6,209 in the South.

## Dataset

9,994 rows and 21 columns: order ID and dates, ship mode, customer ID and name, segment, country, city, state, postal code, region, product ID, category, sub-category, product name, sales, quantity, discount and profit.

## Files

| File | Description |
| --- | --- |
| `SALES_REPORT.pbix` | The Power BI report |
| `data/Sales_dataset.xlsx` | Source data |
| `dashboard/sales_report.pdf` | The report exported, all four pages |
| `images/` | Page images used above |

## Tools

Power BI Desktop: data model, DAX measures, slicers by year, quarter and region, four report pages.
Excel for the source data.
