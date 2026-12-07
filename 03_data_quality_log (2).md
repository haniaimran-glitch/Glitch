# Data Quality Log

## File Inspected

`TABLE_12-2.xls` — Original file contained 199 rows and 7 columns.

After cleaning and reshaping, the final dataset contained **810 rows and 5 columns**.

## Checks and Results

| Check | Method / Rule | Result | Decision |
|---|---|---|---|
| Row and column count | Inspect shape | Original: 199 × 7; Final: 810 × 5 | Recorded |
| Unnecessary rows | Check for headings and blank rows | First 5 rows and unnecessary heading rows removed | Removed |
| Missing values | Check category names and numerical values | One missing category name was filled; final values had no missing entries | Handled |
| Category names | Check extra spaces and missing labels | Category names cleaned and standardized | Accepted |
| Region and Area | Check geographical headings | Separate columns created for Region and Area | Added |
| Data types | Convert Value into numeric format | All 810 values converted to numeric | Accepted |
| Income quintiles | Check column labels | Total and five income quintiles identified | Accepted |

## Cleaning Decisions

- Removed unnecessary rows and headings from the original file.
- Added missing category names where needed.
- Removed blank rows with no numerical values.
- Created separate Region and Area columns.
- Converted the data into long format.
- Renamed and organized the columns.
- Converted the Value column into numeric format.

## Remaining Concerns

The dataset contains average monthly household figures, not individual household records. Therefore, the findings describe overall patterns and differences across income quintiles and geographical areas. They cannot be used to make predictions about individual households or establish cause-and-effect relationships.
