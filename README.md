# SAP Bikes Data Warehouse & Business Intelligence

A SQL Server data warehouse and Power BI reporting solution built for SAP bike sales data. The project extracts raw sales, product, customer, employee, location, and date information, transforms and validates it, loads a dimensional warehouse, and exposes an analytical sales data mart for BI reporting.

## Key Features

- SQL Server staging layer for raw SAP-style data
- Data extraction from CSV and JSON source files
- Data transformations, trimming, currency standardization, and date conversion
- Star-schema data warehouse with dimensions and a sales fact table
- Sales data mart view for reporting and Power BI consumption
- Primary, unique, and foreign-key constraints
- Duplicate, referential-integrity, amount, and source-to-fact validations
- Power BI dashboard file for sales analysis

## Architecture

```text
Raw Data (CSV + JSON)
        |
        v
Staging Schema (stg)
        |
        v
Transformations and Data Quality Checks
        |
        v
Data Warehouse (dw)
  - Dim_Date
  - Dim_Product
  - Dim_Customer
  - Dim_Location
  - Dim_Employee
  - Fact_Sales
        |
        v
Sales Data Mart (dm)
  - vw_Sales_Management
        |
        v
Power BI Dashboard
```

## Technology Stack

- Microsoft SQL Server
- T-SQL
- SQL Server Management Studio (SSMS)
- Microsoft Power BI Desktop
- CSV and JSON source data

## Repository Structure

```text
02_SQL_ETL/
  01_Create_Database.sql
  02_Create_Staging_Tables.sql
  03_Extract_Load_Staging.sql
  04_Data_Quality_Checks.sql
  05_Transform_Data.sql
  06_Load_Dimensions.sql
  07_Load_Fact.sql
  08_ETL_Validation.sql

03_Data_Warehouse/
  01_Create_DW_Tables.sql..sql
  02_Create_Keys_Constraints.sql
  03_Create_Indexes.sql

04_Data_Mart/
  Sales_Data_Mart.sql

Raw_Data/
  Addresses.csv
  BusinessPartners.csv
  Employees.csv
  ProductCategories.csv
  ProductCategoryText.csv
  ProductTexts.csv
  Products.json
  SalesOrders.csv
  SalesOrderItems.csv

DWBI_dashboards.pbix
```

## Data Model

### Dimension Tables

| Table | Description |
| --- | --- |
| `dw.Dim_Date` | Calendar attributes derived from order and delivery dates |
| `dw.Dim_Product` | Product, category, and product-description attributes |
| `dw.Dim_Customer` | Customer and business-partner information |
| `dw.Dim_Location` | Customer and employee addresses with geographic coordinates |
| `dw.Dim_Employee` | Employee identity and contact attributes |

### Fact Table

`dw.Fact_Sales` uses one row per sales-order item. It contains order and delivery date keys, product, customer, location, and employee keys, sales status attributes, gross/net/tax amounts, and quantity measures.

## Source Data

| Source | Format | Approximate Rows |
| --- | --- | ---: |
| Sales Orders | CSV | 334 |
| Sales Order Items | CSV | 1,930 |
| Addresses | CSV | 54 |
| Business Partners | CSV | 40 |
| Employees | CSV | 14 |
| Products | JSON | 42 |
| Product Categories | CSV | 9 |
| Product Category Text | CSV | 9 |
| Product Texts | CSV | 44 |

## Getting Started

### Prerequisites

- Microsoft SQL Server
- SQL Server Management Studio or another SQL Server client
- Microsoft Power BI Desktop
- Permission to create a database and enable local file access where required

### 1. Create the Database

Run:

```text
02_SQL_ETL/01_Create_Database.sql
```

This creates the `SAP_Bikes_DW` database and the `stg`, `dw`, and `dm` schemas.

### 2. Configure Source Paths

Before running `02_SQL_ETL/03_Extract_Load_Staging.sql`, update the file paths in the `BULK INSERT` and `OPENROWSET` statements to match the location of this repository on your computer.

The scripts currently contain a project-specific absolute path and must be changed before loading data on another machine.

### 3. Run the Staging and Warehouse Scripts in Order

Execute the SQL scripts in the following sequence:

1. `02_SQL_ETL/02_Create_Staging_Tables.sql`
2. `02_SQL_ETL/03_Extract_Load_Staging.sql`
3. `02_SQL_ETL/04_Data_Quality_Checks.sql`
4. `02_SQL_ETL/05_Transform_Data.sql`
5. `03_Data_Warehouse/01_Create_DW_Tables.sql..sql`
6. `03_Data_Warehouse/03_Create_Indexes.sql`
7. `02_SQL_ETL/06_Load_Dimensions.sql`
8. `02_SQL_ETL/07_Load_Fact.sql`
9. `03_Data_Warehouse/02_Create_Keys_Constraints.sql`
10. `04_Data_Mart/Sales_Data_Mart.sql`
11. `02_SQL_ETL/08_ETL_Validation.sql`

This ordering creates the dimensions and fact table before loading them, and adds warehouse constraints after successful fact loading.

### 4. Open the Power BI Report

Open `DWBI_dashboards.pbix` in Power BI Desktop, then update the SQL Server connection settings to connect to `SAP_Bikes_DW`.

## ETL and Validation

The project includes checks for:

- Duplicate sales orders and sales-order items
- Missing products, categories, addresses, and sales orders
- Missing critical business keys
- Negative and inconsistent sales amounts
- Duplicate fact rows
- Invalid fact foreign keys
- Missing or invalid date references
- Source-to-fact row count and financial total reconciliation

The main analytical view is:

```sql
SELECT *
FROM dm.vw_Sales_Management;
```

It combines the sales fact data with date, product, customer, location, and employee dimensions.