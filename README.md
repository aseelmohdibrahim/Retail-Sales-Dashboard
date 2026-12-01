
# Retail Sales Analysis | Power BI Dashboard

## Project Overview

An end-to-end Business Intelligence project developed using Microsoft Power BI to analyze retail sales performance across different years, product categories, customer regions, and store types.

The project transforms raw retail sales data into an interactive dashboard, providing insights into sales performance, profitability, customer activity, and year-over-year growth.

## Tools & Technologies

- **Microsoft Power BI Desktop:** Data modelling, DAX calculations, and dashboard development.
- **Power Query:** Data cleaning, transformation, and preparation.
- **DAX (Data Analysis Expressions):** Measures, calculated tables, and time intelligence.
- **Power BI Data Model:** Dimensional modelling using a Star Schema.

---

## Project Workflow

### 1. Data Source

The project uses the following dataset:

- **Source file:** `Retail_Sales_Flat.csv

The original dataset was imported into Power BI using Power Query.

### 2. Data Preparation – Power Query

The original dataset was transformed into three dimension tables and one fact table using Power Query.

#### Dimension Tables

Three reference tables were created by duplicating the original `Retail_Sales_Flat` query. Each duplicated query was then transformed to retain only the attributes relevant to its corresponding dimension.

**DimStore**
- Duplicated the original dataset query.
- Retained store-related descriptive attributes.
- Removed duplicate `StoreID` values.
- Sorted `StoreID` in ascending order.

**DimCustomer**
- Duplicated the original dataset query.
- Retained customer-related descriptive attributes.
- Removed duplicate `CustomerID` values.
- Sorted `CustomerID` in ascending order.

**DimProduct**
- Duplicated the original dataset query.
- Retained product-related descriptive attributes.
- Removed duplicate `ProductID` values.
- Sorted `ProductID` in ascending order.

#### FactTable

The original dataset query was retained and transformed to prepare the fact table.

 Removed descriptive attributes already represented in dimension tables.

**Retained columns:**

| Category | Columns |
|---|---|
| Order Information | OrderID, OrderDate, ShipDate, ShipMode, PaymentMethod |
| Foreign Keys | CustomerID, ProductID, StoreID |
| Sales Information | Quantity, UnitPrice, Discount, SalesAmount, TotalCost, Profit |

The `OrderID` column was checked using Column Distribution, showing 1,000 distinct and 1,000 unique values.

---

### 3. Date Table Creation – DAX

A separate `DimDate` table was created using DAX to support time-based analysis.

The table was generated dynamically based on the earliest year in `OrderDate` and the latest year across `OrderDate` and `ShipDate`.

**DAX Calculation**

```dax
DimDate =

VAR _minYear = YEAR(MIN(FactTable[OrderDate]))

VAR _maxYear =
    YEAR(
        MAX(
            MAX(FactTable[OrderDate]),
            MAX(FactTable[ShipDate])
        )
    )

RETURN

ADDCOLUMNS(
    CALENDAR(
        DATE(_minYear, 1, 1),
        DATE(_maxYear, 31, 12)
    ),
    "Year", YEAR([Date]),
    "MonthNumber", MONTH([Date]),
    "DayNumber", DAY([Date]),
    "DayName", FORMAT([Date], "DDDD"),
    "DayNameShort", FORMAT([Date], "DDD"),
    "DayOfWeek", WEEKDAY([Date]),
    "MonthName", FORMAT([Date], "MMMM"),
    "MonthNameShort", FORMAT([Date], "MMM"),
    "Quarter", QUARTER([Date]),
    "QuarterName", "Q" & FORMAT([Date], "Q"),
    "WeekNumber", WEEKNUM([Date])
)
```

**Calculated Columns**

| Column | Description |
|---|---|
| Date | Continuous calendar date generated using `CALENDAR()` |
| Year | Calendar year |
| MonthNumber | Numerical month (1–12) |
| DayNumber | Day of the month |
| DayName | Full weekday name |
| DayNameShort | Abbreviated weekday name |
| DayOfWeek | Numerical weekday |
| MonthName | Full month name |
| MonthNameShort | Abbreviated month name |
| Quarter | Numerical quarter (1–4) |
| QuarterName | Quarter label (Q1–Q4) |
| WeekNumber | Week number of the year |

---

### 4. Data Modelling – Star Schema

A Star Schema was developed to organize the retail sales data and establish relationships between the fact and dimension tables.

The data model consists of:

- `FactTable`
- `DimStore`
- `DimCustomer`
- `DimProduct`
- `DimDate`

The dimension tables contain descriptive attributes, while `FactTable` contains transaction-level information, foreign keys, and sales-related values.

#### Star Schema Diagram

<img width="837" height="739" alt="Retail Sales Star Schema" src="https://github.com/user-attachments/assets/e121c1b2-592e-4fd7-8973-ba2595a3a20a" />




*Figure 1: Retail Sales Data Model – Star Schema*

#### Relationships

The following relationships were established:

| Dimension Table | Fact Table | Relationship |
|---|---|---|
| DimStore[StoreID] | FactTable[StoreID] | One-to-Many |
| DimCustomer[CustomerID] | FactTable[CustomerID] | One-to-Many |
| DimProduct[ProductID] | FactTable[ProductID] | One-to-Many |
| DimDate[Date] | FactTable[OrderDate] | One-to-Many (Active) |
| DimDate[Date] | FactTable[ShipDate] | One-to-Many (Inactive) |

---

### 5. DAX Measures

DAX measures were created to calculate key business performance indicators and support time intelligence analysis.

#### Core Measures

| Measure | Purpose |
|---|---|
| Total Sales | Calculates total sales revenue |
| Total Profit | Calculates total profit |
| Profit % | Calculates profit as a percentage of sales |
| Orders | Counts rows in FactTable |
| Avg Order Value | Calculates average sales per row |
| Customers | Counts distinct customers |

#### Time Intelligence Measures

| Measure | Purpose |
|---|---|
| Sales LY | Calculates sales for the equivalent period last year |
| YOY% | Calculates year-over-year sales growth |
| YOY Color | Returns conditional color codes based on YoY performance |

#### DAX Calculations

**Total Sales**
```dax
Total Sales =
SUM(FactTable[SalesAmount])
```

**Total Profit**
```dax
Total Profit =
SUM(FactTable[Profit])
```

**Profit %**
```dax
Profit % =
DIVIDE([Total Profit], [Total Sales])
```

**Orders**
```dax
Orders =
COUNTROWS(FactTable)
```

**Avg Order Value**
```dax
Avg Order Value =
DIVIDE([Total Sales], [Orders])
```

**Customers**
```dax
Customers =
DISTINCTCOUNT(FactTable[CustomerID])
```

**Sales LY**
```dax
Sales LY =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(DimDate[Date])
)
```

**YOY%**
```dax
YOY% =
DIVIDE(
    [Total Sales] - [Sales LY],
    [Sales LY]
)
```

**YOY Color**
```dax
YOY Color =
IF(
    [YOY%] >= 0,
    "#107C10",
    "#D13438"
)
```

---

## Dashboard Overview

The interactive dashboard provides an overview of retail sales performance through KPI cards, charts, a regional performance matrix, and interactive filters.

### Key Performance Indicators (KPIs)

- Total Sales
- Total Profit
- Profit Percentage
- Number of Orders
- Average Order Value
- Number of Customers

### Data Visualizations

**1. Monthly Sales Analysis**

A line chart comparing current sales with sales from the previous year across the months of the year.

**2. Sales by Category**

A horizontal bar chart showing sales contributions across different product categories.

**3. Regional Performance**

A matrix comparing sales, profit, profit percentage, and year-over-year growth across customer regions.

**4. Sales by Store Type**

A donut chart illustrating the distribution of sales across different store types.

### Interactive Filters

The dashboard includes slicers for:

- Year
- Product Category
- Customer Region

A reset button is also included to clear report filters.

---

## Dashboard Preview

### Overall Dashboard

<img width="1353" height="677" alt="Retail Sales Dashboard" src="https://github.com/user-attachments/assets/3094246d-c4bf-44b5-9c29-b4b7aaf16f1f" />


### 2025 Dashboard View

<img width="1362" height="687" alt="Retail Sales Dashboard -2025" src="https://github.com/user-attachments/assets/8cefd3f4-6c0b-43d9-ab8c-beb1b05286fe" />


---

## Key Findings – 2025

Based on the 2025 dashboard view:

| KPI | Result |
|---|---:|
| Total Sales | 5bn |
| Total Profit | 1.08bn |
| Profit Margin | 23.85% |
| Orders (FactTable rows) | 385K |
| Average Order Value | 11.80K |
| Customers | 20K |
| YoY Sales Growth | 15.99% |

Additional observations:

- Electronics recorded the highest sales among product categories.
- Greater Cairo contributed the largest regional sales.
- Online stores represented the largest share of sales by store type.
- Overall sales increased by approximately 15.99% compared with the equivalent period in the previous year.

---

## Project Outcomes & Learning

Through this project, I gained practical experience in:

- Cleaning and transforming data using Power Query.
- Preparing fact and dimension tables for analytical reporting.
- Building a Star Schema data model.
- Establishing and managing relationships between tables.
- Creating calculated date tables using DAX.
- Developing DAX measures for business performance analysis.
- Applying time intelligence functions for year-over-year comparisons.
- Designing interactive dashboards using KPI cards, charts, matrices, and slicers.
- Analyzing business performance and identifying trends across different dimensions.




