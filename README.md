# sales_and_profitability_dashboard

This is an interactive Excel dashboard that gives a quick view of sales performance
and profitability across European markets. It shows how much the business
sells, how much profit it keeps, and where that revenue comes from.

## Key metrics
- Total Revenue
- Total Gross Profit
- Gross Profit Margin
- Total Orders
- Total Units Sold
- Cost of Goods Sold (COGS)

## Reports
- Monthly revenue and gross profit
- Top 5 countries by revenue
- Revenue share by sales channel
- Revenue comparison by region
- Country-wise revenue map

## Filters
Slicers for Product Category, Country, and Quarter.

## Tools used
Microsoft Excel: PivotTables, PivotCharts, map chart, and slicers.

Key things : 
Map chart: Excel doesn't let you create a map chart directly from a PivotTable, so I copied the country and revenue columns into separate cells linked to the pivot, and built the map from those.
Number formatting: I used a custom number format to show values in thousands with a "K" suffix and no decimal places.
KPI cards: I linked text boxes to cells on the "pivot tables" sheet so the dashboard shows the KPIs from there. Before that, I turned off "Generate GetPivotData" under PivotTable Analyze.
PivotTable names: I gave each PivotTable its own name, which made them easy to identify.
Slicers: I used Report Connections to link the slicers to the PivotTables, so the whole dashboard updates when I filter.
