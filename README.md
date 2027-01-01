# Music shop sales | Power BI time intelligence

Which months gained or lost sales volume compared with the same month a year earlier? Did those changes put the year ahead of the previous year's pace?

This Workintech portfolio project uses two Power BI report pages to answer those questions. **Total Sales counts units sold.** Revenue would require a separate calculation using the product price.

[Download the Power BI report (.pbix)](https://github.com/rersoy76-source/DAX-Time-Intelligence-Power-BI-NYU/raw/refs/heads/main/DAX-Time-Intelligence-Power-BI-NYU.pbix) and open it in Power BI Desktop to explore the saved visuals and year filters.

## Reading the report

1. **Trend and cumulative sales** — Select one year in the slicer. Compare monthly volume with the prior year, then use the growth line to identify declines. The area chart accumulates units from January 1 through each date and resets each January.
2. **Monthly comparison** — Light blue columns show prior-year units and dark blue columns show selected-year units. Labels above the dark columns show year-over-year growth. Red identifies a decline. A rounded 0% label can conceal a small change.

## Rebuild in Power BI Desktop

Use a local copy of the course data. Import the customers and products sheets from music_shop.xlsx and the sales table from sales.csv. Set sales[date] to Date and sales[quantity] to Whole Number. Enable Auto date/time for the current file.

| One side | Many side | Filter direction |
| --- | --- | --- |
| customers[customer_id] | sales[customer_id] | customers to sales |
| products[product_id] | sales[product_id] | products to sales |

Create the six measures in [measures.dax](measures.dax) individually on the sales table. Use the automatic hierarchy of sales[date] for both the year slicer and the time axes.

| Measure | Use |
| --- | --- |
| Total Sales | Sum quantity in the current filter context |
| Sales Last Year | Shift that context back one year |
| Sales YoY Growth | Divide the difference by prior-year units, leaving missing or zero baselines blank |
| Sales YTD | Accumulate selected-year units through the current date |
| Sales Last YTD | Compare with the same elapsed period a year earlier |
| YoY Color | Supply a hex color for the growth label |

For the clustered column chart, use Month on the X-axis and Sales Last Year followed by Total Sales on the Y-axis. Enable labels only for Total Sales. Set the label field to Sales YoY Growth, format as a percentage with display units set to None, and use YoY Color for field-based font color.

## Validation

- With a single year selected, compare the final December YTD value with the year's total units.
- Check an individual month by dividing the change in units by the prior-year quantity.
- Clear the year slicer to inspect the annual resets. Select one year again before comparing monthly columns.

The report includes imported data. The original Excel and CSV files are separate and are required only to refresh or rebuild the model.
