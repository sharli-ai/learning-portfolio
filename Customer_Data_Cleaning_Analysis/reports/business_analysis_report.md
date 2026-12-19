
# Customer Business Analysis Report

## 1. Project Overview

This report summarizes the findings from the cleaned customer dataset containing 11 customer records and 6 columns.

The analysis focuses on customer purchases, membership categories, and geographical distribution.

## 2. Purchase Analysis

| Metric | Result |
|---|---:|
| Total Purchase Amount | 10,600 |
| Average Purchase Amount | 963.64 |
| Highest Purchase Amount | 2,000 |
| Lowest Purchase Amount | 450 |

### Key Findings
- The total recorded purchase amount is 10,600.
- The average purchase amount is approximately 963.64.
- The highest purchase was recorded for Customer ID 105.
- The lowest purchase was recorded for Customer ID 104.

## 3. Membership Analysis

| Membership | Number of Customers |
|---|---:|
| Gold | 5 |
| Silver | 4 |
| Bronze | 2 |

Gold is the most common membership category in this dataset.

## 4. Geographical Analysis

| City | Number of Customers |
|---|---:|
| Surat | 3 |
| Mumbai | 2 |
| Ahmedabad | 2 |
| Delhi | 2 |
| Pune | 1 |
| Unknown | 1 |

Surat has the highest customer representation, with 3 customers.

## 5. Data Quality and Limitations

- The dataset contains 11 records and 6 columns.
- Missing Age and Purchase_Amount values were estimated using median values.
- An unrealistic age of 150 was identified, treated as missing, and replaced using the median.
- The dataset had zero missing values after cleaning.
- No completely duplicated rows were found.
- One customer name and one city remain recorded as Unknown.
- Median-estimated values are statistical estimates and have not been verified against original customer records.

**Important:** Purchase totals and averages are based on the cleaned dataset and may include estimated purchase values.

## 6. Conclusion

The analysis provides a basic overview of customer purchasing activity, membership distribution, and geographical representation.

These findings can help a business understand its available customer data and identify areas for further investigation.

This project demonstrates practical data cleaning and basic business analysis using Python and Pandas.
