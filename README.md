# Bike Sales Dashboard (Excel)

An interactive Excel dashboard that explores which customers buy a bike, built with pivot tables, slicers, KPI cards and charts.

![Dashboard](screenshots/dashboard.png)

## Objective
Find out which customer groups are most likely to buy a bike, so a sales team knows who to target.

## Dataset
- Bike Buyers sample dataset (publicly available practice data)
- 1,026 raw records, 13 columns: ID, Marital Status, Gender, Income, Children, Education, Occupation, Home Owner, Cars, Commute Distance, Region, Age, Purchased Bike

## Data cleaning
- Removed 26 duplicate customer IDs (1,026 to 1,000 records)
- Standardised labels: M/S to Married/Single and M/F to Male/Female
- Created an **Age Bracket** column with an IF formula: Young Adult (under 31), Middle Age (31 to 54), Old (55 and over)

## Dashboard features
- 3 KPI cards: Total Customers, Purchase Rate, Average Income
- Pivot-table-based charts: average income by gender and purchase status, purchases by age bracket, purchases by commute distance
- Slicers for Marital Status, Region and Education that filter the whole dashboard

## Key findings (all 1,000 customers, 48% bought a bike)
| Segment | Purchase rate |
|---|---|
| Middle Age (31 to 54) | 55% |
| Young Adult (under 31) | 36% |
| Old (55 and over) | 31% |
| Commute 0 to 1 miles | 55% |
| Commute 2 to 5 miles | 59% |
| Commute more than 10 miles | 30% |
| Pacific region | 59% |
| North America region | 43% |
| Single customers | 54% |
| Married customers | 43% |
| Partial High School education | 26% |

- Customers who bought a bike had a higher average income than those who did not, for both genders.
- Purchase rate is similar for women (49%) and men (47%).

## Tools used
Microsoft Excel: data cleaning, formulas, pivot tables, slicers, pivot charts

## Files
- `Bike_Sales_Dashboard.xlsx`: raw data, cleaned working table, pivot tables and dashboard
- `screenshots/`: images of the dashboard

> Open the workbook in desktop Excel to use the slicers.
