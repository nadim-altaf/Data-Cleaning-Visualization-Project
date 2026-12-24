# Data Cleaning and Visualization Project

Cleaning a raw employee dataset with Pandas and presenting the findings with Matplotlib and Seaborn.

![Dashboard](dashboard.png)

## Cleaning steps
1. Removed 1 exact duplicate row
2. Treated 3 salaries above twice the median as entry errors
3. Merged 11 repeated records (same name, join date and department)
4. Filled 6 salaries with the department median and 3 ages with the overall median

Result: 43 raw rows became 31 employees.

## Key findings
- HR is the largest department (15 employees); Finance and IT have 8 each
- IT has the highest median salary (76,000) and Finance the lowest (66,000)
- Age and salary show almost no relationship (correlation -0.08)
- Most employees in the data joined in 2022 or 2023

## Assumptions
The data has no employee ID, so repeated people were identified by name, join date and department. This is a small sample, and some values are filled estimates.

## Run
Open `data_cleaning.ipynb` in VS Code or Google Colab (upload `raw_data.csv` too), then run all cells.
