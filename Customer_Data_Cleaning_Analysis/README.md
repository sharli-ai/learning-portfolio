
# Customer Data Cleaning and Analysis

## Project Overview
This project focuses on cleaning, organizing, and analyzing customer data using Python and Pandas.

The objective is to prepare a dataset for analysis and extract useful business insights about customer purchases, membership categories, and locations.

## Tools Used
- Python
- Pandas
- Jupyter Notebook

## Dataset Information
- Total records: 11
- Total columns: 6
- Columns: Customer_ID, Name, Age, City, Purchase_Amount, Membership

## Data Cleaning Process
- Identified missing values.
- Filled missing Age values using the median.
- Filled missing Purchase_Amount values using the median.
- Identified an unrealistic age value of 150.
- Treated the invalid age as missing and replaced it using the median.
- Checked for missing values and duplicate rows.
- Exported the cleaned dataset to a CSV file.

## Business Analysis Findings

| Metric | Result |
|---|---:|
| Total Purchase Amount | 10,600 |
| Average Purchase Amount | 963.64 |
| Highest Purchase | 2,000 |
| Lowest Purchase | 450 |
| Gold Members | 5 |
| Silver Members | 4 |
| Bronze Members | 2 |

Surat had the highest customer representation, with 3 customers.

## Important Data Notes
Median-based values are statistical estimates, not verified customer information.

The dataset also contains some records where customer names or city information are marked as Unknown.

## Project Files
- Jupyter Notebook: Contains the cleaning and analysis workflow.
- cleaned_customer_data.csv: Contains the cleaned dataset.
- screenshots: For project preview images.

## Conclusion
This project demonstrates practical data-cleaning and basic data-analysis skills using Python and Pandas. The cleaned dataset provides a clearer view of customer purchasing patterns and membership distribution.

This is a practice project using sample customer data.
