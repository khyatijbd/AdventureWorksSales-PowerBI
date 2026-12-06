# AdventureWorksSales

An editable Power BI Desktop project for the Module 1 Internet Sales case study. Four visuals use the same measure, `SUM(FactInternetSales[SalesAmount])`.
 
[Download the complete Power BI project ZIP](AdventureWorksSales_Submission.zip).

| Visual | Category | Value |
|---|---|---|
| Sales by day of the Week | DimDate[EnglishDayNameOfWeek] | Total Sales Amount |
| Sales by Calendar Quarter | DimDate[CalendarQuarter] | Total Sales Amount |
| Sales by country | DimSalesTerritory[SalesTerritoryCountry] | Total Sales Amount |
| Sales by commute distance | DimCustomer[CommuteDistance] | Total Sales Amount |

Titles are centered. The quarter pie uses red, blue, yellow, and green for quarters 1 through 4. The map uses country-level geography and total sales for bubble size. Three many-to-one relationships link the Internet Sales fact table to its date, customer, and sales-territory dimensions.

The model includes **60,398 fact rows** and totals **29,358,677.22** in native SalesAmount units. The [check totals](Sales_Check_Totals.csv) provide an independent comparison for all four visuals.

## Desktop and data source

Extract the ZIP and open `AdventureWorksSales.pbip` in a current Windows version of Power BI Desktop. Keep both companion folders beside the project file. Refresh to load the embedded data. The map requires internet access and Power BI map visuals to be enabled.

The embedded data comes from [Microsoft’s AdventureWorksDW installation-script exports](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/adventure-works/data-warehouse-install-script). The project imports the report fields from four source tables. Customer names, addresses, email addresses, and phone numbers are excluded from the embedded extract.

For a direct AdventureWorksDW database import, set `UseSqlServer` to true in Power Query, enter the SQL Server instance and database name in `SqlServerInstance` and `SqlServerDatabase`, then apply the changes. That configuration requires a local or accessible SQL Server with AdventureWorksDW installed. The included project defaults to the embedded extract.

The project uses the PBIP format. For a submission that specifically requires a PBIX, open it in Power BI Desktop, refresh, and use **File → Save as** to save `AdventureWorksSales.pbix`. The report JSON definitions and numerical totals were validated outside Desktop.
