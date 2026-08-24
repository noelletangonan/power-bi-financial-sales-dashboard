# Power BI Financial Sales Dashboard

## Project Overview

This is my first Power BI dashboard project. The goal was to analyse sales, profit, units sold, product performance, country performance, and sales trends using Microsoft's Financial Sample dataset.

## Tools Used

- Power BI Desktop
- Power Query
- DAX

## Dataset

The project uses the Microsoft Financial Sample dataset available through Power BI.

## Dashboard

The Executive Summary page includes:

- Total Sales
- Total Profit
- Profit Margin %
- Total Units Sold
- Monthly sales trend
- Sales by product
- Profit by country
- Segment slicer

## Key Measures

```DAX
Total Sales = SUM(financials[Sales])
Total Profit = SUM(financials[Profit])
Profit Margin % = DIVIDE([Total Profit], [Total Sales])
Total Units Sold = SUM(financials[Units Sold])
Average Sale Price = AVERAGE(financials[Sale Price])

What I Learned
How to work with data in Power BI
How to use Power Query
How to create a Date table
How relationships connect tables
How to create basic DAX measures
How to create KPI cards
How to visualise monthly trends
How to create interactive slicers
How to build an executive dashboard