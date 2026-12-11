# Global Store Sales Dashboard

An interactive Power BI dashboard for exploring sales, profit, order volume, product performance, customer segments, shipping modes, geography, and historical sales trends in the Global Superstore dataset.

## Project files

- [Power BI report](<Global Store Sales Dashboard With Forcast.pbit.pbix>) - open with Power BI Desktop.
- [Dashboard PDF](Dashboard.pdf) - two-page exported preview.
- [Source dataset](Global_Superstore_DataSet.csv) - CSV used by the report.

## Dashboard overview

The report has two pages.

### Sales overview

- A country slicer at the top of the page lets viewers filter the overview by country.
- Monthly sales and profit trends by year.
- Sales breakdowns by category, sub-category, customer segment, and ship mode.
- Sales, quantity, and profit summary cards.
- A state and city map.

### Regional analysis and forecast

- Sales comparison across 13 regions.
- Historical order-date sales with a forecast overlay and uncertainty band.

## Dataset

The supplied CSV contains **51,290 records** and **24 columns**.

| Dataset detail | Value |
| --- | --- |
| Source | [Global Superstore Dataset on Kaggle](https://www.kaggle.com/datasets/fatihilhan/global-superstore-dataset) |
| Order date range | 2011-01-01 to 2014-12-31 |
| Distinct orders | 25,035 |
| Distinct customers | 1,590 |
| Countries | 147 |
| Markets | 7 |
| Regions | 13 |

The report uses fields including Order Date, Ship Date, Order ID, Ship Mode, Segment, Country, Market, Region, Category, Sub-Category, Sales, Quantity, Discount, Profit, and Shipping Cost.

### Data quality and interpretation

- Row ID is unique across all 51,290 records, and no fully duplicated rows were found.
- Postal Code is blank in 41,296 records and populated in 9,994 records. The map uses geographic fields such as State and City.
- The CSV has no currency code or exchange-rate field. This README therefore reports amounts in the numeric units supplied by the dataset. A country filter changes which records are included, but does not by itself convert Sales or Profit into each country's local currency. Confirm the source documentation before adding a currency symbol or claiming currency conversion.

## Data preparation and tools

- Excel was used for initial data cleaning and measure preparation.
- Power BI Desktop's Transform Data (Power Query) was used for further data transformation before building the report.
- Power BI visuals display sales, profit, and quantity aggregations, with the country slicer filtering the overview page.
- The forecast is a practice exercise based on historical sales in the dataset. It is exploratory, and no forecast-accuracy or backtesting results are included in the supplied project files.

## Metrics

For the unfiltered CSV, the main totals are:

| Metric | Total |
| --- | ---: |
| Sales | 12,642,501.91 |
| Profit | 1,467,457.29 |
| Quantity | 178,312 |

The overview page's values respond to the country slicer. The supplied PDF was exported with **India** selected, so its cards show approximately 589.65K in Sales, 5,758 in Quantity (rounded to 6K), and 129.07K in Profit. The regional chart on page two shows the full dataset.

## Findings from the unfiltered dataset

- Sales increased from 2,259,450.90 in 2011 to 4,299,865.87 in 2014, a 90.3% increase across the period.
- Technology contributed the largest category share of sales at 37.5%.
- The Consumer segment contributed 51.5% of sales.
- Central was the highest-sales region at 2,822,302.52, or 22.3% of total sales.
- Tables recorded a net loss of 64,083.39 on sales of 757,041.92. This category is a useful area for further profit and discount analysis.

These results are calculated from the full dataset without country filters. Results shown in the dashboard can differ when a country is selected.

## Open the project

1. Download or clone the repository.
2. Open the Power BI report file in Power BI Desktop.
3. If Power BI asks for the source file location when refreshing, select Global_Superstore_DataSet.csv.
4. Use the country slicer on the sales overview page to explore different countries.

## Known limitation

The map in the current PDF shows a Power BI notice that the legacy map visual is being retired. Microsoft provides a conversion path to Azure Maps. If the upgrade option is blocked and Power BI asks you to contact an administrator, the tenant administrator may need to enable Azure Maps for the organization. See Microsoft's [map conversion guide](https://learn.microsoft.com/en-us/azure/azure-maps/power-bi-visual-conversion) and [Azure Maps admin settings](https://learn.microsoft.com/en-us/azure/azure-maps/power-bi-visual-manage-access). If you cannot enable Azure Maps, replace the map with a regional bar chart.

## Dataset license

The Kaggle source link is listed above. Check the license and terms shown on that page before redistributing the CSV in a public repository. The license details were not included in the supplied project files.

