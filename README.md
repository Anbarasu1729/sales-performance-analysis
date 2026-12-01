# Sales Performance Dashboard

An interactive Excel dashboard built from the Sample Superstore dataset to analyse revenue trends, top products, and regional and category performance.

## Dataset
- Source: Sample Superstore (Kaggle)
- Rows: 9,994 (0 duplicates, 0 missing values)
- Period: 2014 to 2017

## Tools Used
Microsoft Excel (Power Query, Power Pivot, DAX, PivotTables, PivotCharts, Slicers), Git and GitHub.

## Project Structure
sales-performance-dashboard/
├── data/                 raw_sales_data.csv
├── dashboard/            sales_dashboard.xlsx
├── docs/
│   ├── business_questions.md
│   ├── data_cleaning_log.md
│   ├── kpi_definitions.md
│   ├── insights_report.md
│   ├── test_report.md
│   └── screenshots/
├── .gitignore
└── README.md

## Dashboard Features
- 5 KPI cards: Total Revenue, Total Orders, Avg Order Value, Total Profit, Profit Margin %
- Monthly revenue trend, Top 10 products, Revenue by region, Revenue share by category
- Slicers: Year, Region, Category (connected to all charts and KPI cards)

## KPI Summary
| KPI | Value |
|---|---|
| Total Revenue | 2,297,200.86 |
| Total Orders | 5,009 |
| Avg Order Value | 458.61 |
| Total Profit | 286,397.02 |
| Profit Margin % | 12.5% |

Formulas are in [KPI Definitions](docs/kpi_definitions.md).

## Key Findings
- West is the top region (31.6% of revenue); South is the lowest (17.1%).
- Technology is the top category (36.4% of revenue) with about 17% margin.
- Furniture has high sales (741,999.80) but only a 2% margin, versus about 17% for the other categories.
- Sales peak in November and dip in February.
- Revenue grew 51.4% from 2014 to 2017, with a small dip in 2015.
- Top product is Canon imageCLASS 2200 Advanced Copier.

Full details and recommendations: [Insights Report](docs/insights_report.md)

## Data Cleaning
- Order Date and Ship Date converted from text to Date using Locale (English US)
- Duplicates checked (0 found), missing values checked (0 found)
- Text columns trimmed and capitalised
- Helper columns added: Year, Month Number, Month Name, Quarter

See [Cleaning Log](docs/data_cleaning_log.md).

## Testing
9 test cases covering KPI accuracy, slicers, filter combinations, month order and chart formatting. See [Test Report](docs/test_report.md).

## Screenshots
### Full dashboard
![Dashboard](docs/screenshots/01_dashboard_full.png)

### Filtered by Region = West
![West filter](docs/screenshots/02_filter_region_west.png)

### Filtered by Year 2017 and Category Technology
![Year and Category filter](docs/screenshots/03_filter_year_category.png)

## Problems Faced and Solutions
- **Dates showed errors or stayed as text.** The file uses MM/DD/YYYY but Excel uses DD/MM/YYYY. Fixed with Change Type > Using Locale > English (United States).
- **Power Query showed "999+ rows".** It profiles only the top 1000 rows by default. Switched to "entire data set" profiling.
- **Months sorted alphabetically in the trend chart.** Fixed with Sort by Column (Month Number) in Power Pivot.
- **Extra Avg Order Value series appeared in the Region and Category charts.** Fixed by rebuilding the pivots with only Total Revenue.
- **Top 10 filter did not appear at first.**[fixed using Value Filters > Top 10 on the Product Name field.]

## How to Use
Open `dashboard/sales_dashboard.xlsx` in Excel and use the Year, Region and Category slicers to filter all charts and KPIs.
