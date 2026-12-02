# Retail Sales Analytics - Power BI Project (PBIP)

## Open it (3 steps)
1. Copy this folder to `C:\RetailSalesAnalytics` (the CSV is in `Data\`). If you keep it elsewhere, change the
   **DataFilePath** parameter (Home > Transform data > Manage parameters) to the full path of the CSV.
2. Double-click `RetailSalesAnalytics.pbip`. If Desktop asks, enable the preview features
   *Power BI Project (.pbip) save option*, *Store semantic model using TMDL format* and
   *Store reports using enhanced metadata format (PBIR)* (File > Options > Preview features), then reopen.
3. Click **Refresh**. A PBIP stores no data, so visuals fill after the first refresh.

## Structure
- `RetailSalesAnalytics.SemanticModel/definition/` - TMDL: `expressions.tmdl` (parameters + Raw_Sales + Clean_Sales Power Query),
  `tables/*.tmdl` (Sales, Date, Store, Product, Customer, DataQuality, _Measures), `relationships.tmdl`
- `RetailSalesAnalytics.Report/definition/` - PBIR: 14 pages, 238 visuals; theme in `StaticResources/RegisteredResources/RetailPulseTheme.json`
- `Data/big_data_retail_sales_data.csv` - your dataset, unchanged

## Model
Star schema: Sales (fact) -> Date (Order Date), Store (Store Name), Product (Product Key), Customer (Customer ID); all many-to-one, single direction.
70 DAX measures in `_Measures` (display folders); all sort order attributes, segmentation bands, and customer tiers are pre-materialized in Power Query for optimal refresh and zero circular dependencies.

## Power Query cleaning (editable parameters)
1. Trim text; remove duplicate Transaction IDs (first row kept).
2. Remove rows with age > MaxValidAge (100), quantity > MaxValidQuantity (50) or days_to_ship > MaxValidDaysToShip (30).
3. Add Source System (TXN Feed / ORD Feed) and a natural Product Key (product_id is reused for different products in the file).
4. Customer table recalculates orders, lifetime sales/profit, repeat flag and CLV tier (percentile parameters) from the cleaned rows.
The Data Notes page shows the live cleaning log.

## Expected headline values (cleaned data, computed independently in Python)
Rows 12,034 | Net Sales 203,534,091.97 | Profit 11,311,110.53 | Margin 5.56% | Customers 11,947 | Return rate 7.62%
Repeat customers 86 (0.72%) | High/Medium/Low CLV customers 2,391 / 3,583 / 5,973 | Weekend sales share 27.85%
