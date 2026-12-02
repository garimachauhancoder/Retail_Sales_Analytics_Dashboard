# Retail Sales Analytics

A Power BI Project (PBIP) for exploring retail sales, profitability, customers, products, stores, returns, payments, delivery, and order status. The report contains 14 pages, from **Executive Overview** and **Customer Behavior and Segmentation** to **Data Notes**.

## Open the report

1. Keep the project folder and `Data\big_data_retail_sales_data.csv` together. The default `DataFilePath` parameter points to `C:\RetailSalesAnalytics\Data\big_data_retail_sales_data.csv`. If you move the project, update that parameter in Power BI Desktop under **Home > Transform data > Manage parameters**.
2. Open `RetailSalesAnalytics.pbip` in Power BI Desktop.
3. Refresh the model to load the CSV and populate the report.

The PBIP contains the report and semantic model definitions; it does not include a portable copy of the loaded model data. The CSV is the model's source.

## Project layout

- `RetailSalesAnalytics.pbip` — project entry point.
- `RetailSalesAnalytics.Report/definition/` — report definition in PBIR format, including the 14 report pages.
- `RetailSalesAnalytics.Report/StaticResources/RegisteredResources/RetailPulseTheme.json` — report theme.
- `RetailSalesAnalytics.SemanticModel/definition/` — semantic model in TMDL format.
- `Data/big_data_retail_sales_data.csv` — source dataset.

## Data preparation

The Power Query definitions are in `RetailSalesAnalytics.SemanticModel/definition/expressions.tmdl`:

- `Raw_Sales` reads the CSV using the `DataFilePath` parameter and assigns column types.
- `Clean_Sales` trims selected text fields, keeps the first row for each transaction ID, filters invalid ages, quantities, and shipping times, labels TXN/ORD source feeds, and creates a product key from category, subcategory, and product name.
- `DataQuality` records the source, duplicate, invalid-row, loaded-row, and reused-customer-ID counts for the **Data Notes** page.
- The `Customer` table is grouped from cleaned sales. It derives order counts, lifetime sales and profit, first and last order dates, purchase frequency, CLV tier, and a profile check for IDs used with multiple customer names.

Adjustable parameters include `MaxValidAge` (100), `MaxValidQuantity` (50), `MaxValidDaysToShip` (30), `ClvHighPercentile` (0.8), and `ClvMediumPercentile` (0.5). Age must also be at least 18, quantity at least 1, and days to ship at least 0.

## Model and report

The semantic model uses `Sales` as its fact table, with many-to-one relationships to `Date` (order date), `Store` (store name), `Product` (natural product key), and `Customer` (customer ID). The `_Measures` table contains 70 DAX measures. Sort columns support report categories such as age group, discount tier, shipping speed, order status, purchase frequency, and CLV tier.

Report pages:

1. Customer Behavior and Segmentation
2. Product and Sales Performance
3. Discount and Profitability Analysis
4. Store and Regional Performance
5. Delivery and Customer Satisfaction
6. Return Pattern Analysis
7. Sales Trend and Seasonality
8. Customer Lifetime Value Analysis
9. Cost Analysis
10. Order Status Analysis
11. Payment Method and Transaction Behavior
12. Customer Retention and Repeat Purchase
13. Data Notes
14. Executive Overview
