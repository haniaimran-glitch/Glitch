# Final Report: How Does Household Income Influence Consumption and Expenditure Patterns in Pakistan?

**Dataset:** HIES 2024–25, Pakistan Bureau of Statistics (PBS)

**Status:** Final Submission

## Executive Summary

This project investigates the relationship between household income and expenditure patterns across different income groups in Pakistan. We used HIES 2024–25 data from the Pakistan Bureau of Statistics to compare household income, expenditure and savings across five income quintiles, provinces and urban-rural areas.

Our analysis showed a very strong positive relationship between household income and expenditure. However, the proportion of income spent and the amount saved varied across income groups and provinces. We also used Linear Regression to estimate household expenditure based on income.

## Research Question

How does household income influence consumption and expenditure patterns across different income groups in Pakistan?

## Data and Method

The project used the original Excel file `TABLE_12-2.xls`, containing HIES 2024–25 data from the Pakistan Bureau of Statistics.

The original dataset contained 199 rows and 7 columns. We cleaned the data by removing unnecessary rows, handling missing category names and creating separate Region and Area columns. We then used `melt()` to convert the data into long format.

The final cleaned dataset contained 810 rows and 5 columns:

- Region
- Area
- Income Quintile
- Category
- Value

We prepared a separate analysis dataset containing household income, expenditure and savings.

Our analysis included:

- Descriptive statistics and summary tables.
- Comparisons across five income quintiles.
- Correlation analysis.
- Urban and rural comparisons.
- Provincial comparisons.
- Scatter plots, bar charts and a correlation heatmap.
- Linear Regression with an 80% training and 20% testing split.

## Example Findings

The analysis produced the following findings:

- The correlation between household income and expenditure was approximately 0.979, showing a very strong positive relationship.
- Average household income and expenditure generally increased across the five income quintiles.
- The highest income quintile had an average income of approximately PKR 136,175 and average expenditure of PKR 131,174.
- The third income quintile showed slightly negative average savings, meaning its reported average expenditure was higher than its reported income.
- The highest income quintile had the largest average savings, approximately PKR 5,001.
- Urban households generally had higher average income and expenditure than rural households across the provinces.
- Expenditure as a percentage of income differed across provinces. Some income groups in Balochistan and Sindh had expenditure ratios above 100%.

## Interpretation

The findings show that household expenditure generally increases with income. However, households do not spend the same proportion of their income across all income groups and provinces.

The highest income quintile had the largest average savings, while some lower and middle income groups had very small or negative average savings. Provincial comparisons also showed differences in expenditure patterns.

The correlation results show a strong association between income and expenditure, but they do not prove that higher income directly causes higher expenditure.

## Predictive Analysis

We used Linear Regression to examine whether household income could help estimate household expenditure.

Income was used as the independent variable, while expenditure was used as the dependent variable. We divided the data into 80% training data and 20% testing data.

The model generated predicted expenditure values, which we compared with actual expenditure values. Some predictions were close to the actual values, while others showed larger differences.

This provided an additional way to examine the relationship between income and expenditure.

## Limitations

- The dataset contains average monthly household figures, not individual household records.
- The analysis is based on regional and income-quintile averages.
- Correlation does not establish cause and effect.
- Some expenditure-to-income ratios were above 100%, but the dataset alone cannot explain the reasons behind these differences.
- The Linear Regression model provides estimates based on the available data and should not be treated as a reliable individual household prediction model.

## Conclusion

The project helped us understand how household income and expenditure patterns differ across income groups and provinces in Pakistan.

Overall, household expenditure showed a very strong positive relationship with income. However, savings and the proportion of income spent varied across quintiles and geographical areas.

Through this project, we completed the process of collecting, cleaning, analysing and visualizing real-world data, along with applying a basic predictive model. The findings are limited to the average figures provided in the HIES dataset.

## Team Contribution Statement

- **Member 1:** Hania Imran 36078 (Team Leader)
- **Member 2:** Nafeh Shaikh 36118 (Spokesperson)
- **Member 3:** Shanzah Mughal 36028
- **Member 4:** Mustafa Jafri 36123

All team members contributed to the project and reviewed the final report. Each member should be able to explain the analysis and findings.
