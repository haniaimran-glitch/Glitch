# Data Source and Data Dictionary

## Dataset Provenance

- **Original File:** `TABLE_12-2.xls`
- **Table Number:** 12
- **Table Title:** Sources of Monthly Household Receipts (Other than Income) by Quintiles, 2024–25
- **Source:** Pakistan Bureau of Statistics (PBS)
- **File Format:** Excel (.xls)
- **Unit:** Average monthly amount per household (PKR)

The dataset contains household income, expenditure, savings and other receipts across five income quintiles. It also includes data for Pakistan and its provinces, with overall, urban and rural divisions.

## Original Data Dictionary

| Original Column | Meaning |
|---|---|
| First Column | Category of household income, expenditure or other receipts |
| Total | Average amount across all income quintiles |
| 1st | Average amount for the first income quintile |
| 2nd | Average amount for the second income quintile |
| 3rd | Average amount for the third income quintile |
| 4th | Average amount for the fourth income quintile |
| 5th | Average amount for the fifth income quintile |

## Categories in the Original File

- Income Per Household (Rupees)
- Household Expenditure (Rupees)
- Household Saving (Rupees)
- Average other receipts by source
- Net Sale of Property
- Net Sale of Other Assets
- Net Borrowing
- Gratuity And Provident Fund
- Net Capital Transfers Received & Other Sources

The province and area headings are included within the rows of the original file rather than as separate columns.

## Cleaned Data Dictionary

After cleaning and reshaping the original data using Python and pandas, we created the following columns:

| Field | Meaning | Type |
|---|---|---|
| Region | Pakistan or the province | Text |
| Area | Overall, Urban or Rural | Text |
| Income Quintile | Household income group | Text |
| Category | Type of income, expenditure or receipt | Text |
| Value | Average monthly amount per household | Numeric (PKR) |

## Data Handling

The original Excel file was cleaned by removing unnecessary rows, handling missing category names and adding separate Region and Area columns.

The data was then converted into long format, with the income quintiles arranged in a separate column. The values were also converted into numeric format for analysis.

The final dataset contains average household figures, not individual household records.
