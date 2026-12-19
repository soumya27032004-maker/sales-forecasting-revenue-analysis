# Power BI Setup & DAX Formulas Guide

## Step 1: Data Import
1. Open Power BI Desktop → **Get Data** → **Text/CSV**.
2. Load `Sales_Data_24_Months.csv`.
3. Verify data types in Power Query:
   - `Date`: Date
   - `Month_Index`, `Year`, `Sales_INR`: Whole Number
   - `Region`, `Product`, `Quarter`: Text

## Step 2: Essential DAX Measures
```dax
Total Revenue = SUM(Sales_Data_24_Months[Sales_INR])

Revenue 2024 = CALCULATE([Total Revenue], Sales_Data_24_Months[Year] = 2024)

Revenue 2025 = CALCULATE([Total Revenue], Sales_Data_24_Months[Year] = 2025)

YoY Growth % = DIVIDE([Revenue 2025] - [Revenue 2024], [Revenue 2024], 0)

Avg Monthly Revenue = AVERAGEX(VALUES(Sales_Data_24_Months[Month_Label]), [Total Revenue])
```

## Step 3: Recommended Visuals
- **KPI Cards:** Total Revenue, 2025 Revenue, YoY Growth %, Avg Monthly Revenue.
- **Line Chart (with Forecast):** X-axis = `Date`, Y-axis = `Total Revenue`. Go to Analytics Pane → turn on **Forecast** (Forecast length: 6 months, Confidence interval: 95%).
- **Clustered Column Chart:** Revenue by Region (`Region` vs `Total Revenue`).
- **Clustered Bar Chart:** Revenue by Product (`Product` vs `Total Revenue`).
- **Slicers:** Add `Year`, `Region`, and `Product` slicers for interactivity.
