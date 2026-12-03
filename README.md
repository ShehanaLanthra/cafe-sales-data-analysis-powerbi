# Cafe Sales Data Analysis & Business Intelligence Dashboard

## Project Overview

This project focuses on analysing cafe transaction data from 2023 to identify sales trends, customer purchasing patterns, product performance, and operational inefficiencies.

The project was developed as an individual Level 05 academic assignment for the Data Analysis module. Microsoft Power BI was used to transform raw transactional data into meaningful business insights through data cleaning, relational data modelling, DAX calculations, and interactive visualisations.

## Project Objectives

- Clean and transform raw cafe transaction data using Power Query.
- Develop a structured relational Star Schema data model.
- Create DAX measures to calculate key business performance indicators.
- Build an interactive Power BI dashboard for business analysis.
- Identify operational patterns and data quality issues to support management decisions.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Star Schema Data Modelling
- ETL (Extract, Transform, Load)
- Data Visualisation

## Dataset

The selected dataset contains cafe sales transactions from 2023, including information about:

- Transaction IDs
- Transaction dates
- Product and menu items
- Quantities
- Payment methods
- Fulfilment channels
- Location classifications
- Transaction amounts

The dataset provided an opportunity to explore data quality challenges and analyse business performance across different dimensions.

## Data Processing and Modelling

Power Query was used to perform the ETL process, including:

- Cleaning and transforming raw transaction records.
- Handling missing and uncategorised values.
- Standardising data fields and formats.
- Preparing data for analytical modelling.

A Star Schema data model was designed to organise the transactional data and establish relationships between the relevant tables.

## DAX Measures

Four dedicated DAX measures were created to calculate the main business performance indicators.

| Measure | Purpose |
|---|---|
| Total Revenue | Calculates the total adjusted sales revenue |
| Total Quantity | Measures the total quantity of products sold |
| Total Transactions | Counts distinct customer transactions |
| Average Order Value | Calculates average revenue per transaction |

**DAX Formulas**

```dax
Total Revenue =
SUM('CafeSales(FactTable)'[Adjusted Total Spent])
```

```dax
Total Quantity =
SUM('CafeSales(FactTable)'[Quantity])
```

```dax
Total Transactions =
DISTINCTCOUNT('CafeSales(FactTable)'[Transaction ID])
```

```dax
Average Order Value =
DIVIDE([Total Revenue], [Total Transactions], 0)
```

## Dashboard Visualisation

The Power BI dashboard was designed with an executive summary section and an operational analysis section.

It provides an interactive way to explore sales performance, product rankings, transaction volumes, and fulfilment channel distribution.

### Dashboard Preview

![Power BI Dashboard](Visualization.png)

## Key Findings and Business Insights

The analysis revealed several notable patterns:

### 1. Unknown Data Anomaly

- The Unknown category represented 35.75% of the location share.
- Unknown entries also appeared prominently in product item counts.
- This suggests possible data validation or recording issues within the POS system.

### 2. Product Performance

- Juice, Sandwiches, and Smoothies were among the leading product categories by volume, excluding uncategorised entries.
- Coffee and Cookies showed comparatively lower performance in the analysed data.
- These findings could help management review menu positioning and product strategies.

### 3. Fulfilment Channel Distribution

The known revenue distribution showed relatively similar shares across the two main fulfilment channels:

- In-store dining: 32.37%
- Takeaway: 31.88%

This suggests that both channels are important contributors to cafe operations.

## Business Value

The project demonstrates how business intelligence tools can support:

- Better understanding of sales performance.
- Identification of data quality issues.
- More informed menu and product decisions.
- Improved operational planning.
- Data-driven management decisions.

## Learning Outcomes

Through this project, I gained practical experience in:

- Data cleaning and transformation using Power Query.
- Designing relational Star Schema data models.
- Writing DAX measures for business performance analysis.
- Building interactive dashboards in Power BI.
- Interpreting analytical results and communicating business insights.

## Project Information

- **Module:** COMP50063 – Data Analysis
- **Level:** 05
- **Project Type:** Individual Academic Assignment
- **Academic Batch:** COM2521
- **Analysis Period:** 2023
- **Tool:** Microsoft Power BI Desktop
