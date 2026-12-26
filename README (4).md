# Customer Churn and Revenue at Risk, Egypt Telco

A churn analysis of an Egyptian telecom customer base, packaged as a Power BI dashboard, a 15 slide stakeholder deck and the customer dataset. The angle is money: how much revenue sits with the customers who leave, which drivers account for it, and what a recovery plan would look like.

## Files

| File | What it is |
| --- | --- |
| `Customer Churn & Revenue Risk Analytics.pbix` | Power BI dashboard, three pages: Overview, Churn Driver, Geography |
| `Customer_Churn_Recovery_Plan.pptx` | 15 slides: the situation, six churn drivers, geographic concentration, seven recovery plays, financial impact, 90 day roadmap |
| `Telco_customer_churn_Egypt.xlsx` | Three sheets: `Customer Churn` (the customer table), `Meta Data` (a column dictionary) and `Table1` |

## The data

The `Customer Churn` sheet has one row per customer. Columns: CustomerID, Count, Country, State (governorate), City, Zip Code, Lat Long, Latitude, Longitude, Gender, Senior Citizen, Partner, Dependents, Tenure Months, Phone Service, Multiple Lines, Internet Service, Online Security, Online Backup, Device Protection, Tech Support, Streaming TV, Streaming Movies, Contract, Paperless Billing, Payment Method, Monthly Charges, Total Charges, Churn Label, Churn Value, Churn Score, CLTV and Churn Reason.

The `Meta Data` sheet documents each column and says the dataset was built with data quality problems on purpose: missing values, duplicate rows, inconsistent text and casing, negative values in tenure and charges, numbers stored as text with commas or currency symbols, and outliers. Cleaning is part of the work, not a preprocessing detail.

## What the deck reports

A base of 7,018 accounts in Egypt with a 26.6% churn rate, and 2.87 million dollars of historical revenue tied to customers who churned, 18% of the total. Average CLTV is put at 4,421 dollars.

The six drivers, in the deck's order:

1. Month to month contracts, at 43% churn, against 15 times lower for two year contracts.
2. Electronic check payments, at 44.4% churn.
3. Fibre optic service, at 41% churn against 19% for DSL and 7% for no internet.
4. No security or tech support add-ons, at roughly three times the churn of customers who have them.
5. First year tenure, where 46% of customers leave, against 6% after five years.
6. Seniors, single customers and customers without dependents.

Geographically, Giza carries the largest at-risk revenue at 333 thousand dollars with 29.3% churn, and the deck lists Damietta, Alexandria, North Sinai, Port Said and Luxor as the highest churn governorates.

## The recovery plan

Seven plays, each mapped to a driver: contract migration, autopay nudge, fibre onboarding, add-on bundling and the rest. The deck models 1.43 million dollars reclaimed in 12 months and a churn rate down from 26.6% to a 17% target by Q4, then sets a 90 day roadmap with owners.

## How to open it

Power BI Desktop for the `.pbix`, PowerPoint for the deck, Excel for the workbook.
