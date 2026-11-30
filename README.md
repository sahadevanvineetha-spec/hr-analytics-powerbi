
# HR Attrition Dashboard

A Power BI dashboard that shows which employees leave the company and why.

![Dashboard](hr-dashboard.png)

## Key Findings
- The company has **1,470 employees**, and **237 left**, an attrition rate of **16.1%**.
- **Sales** has the highest attrition among departments (**20.6%**), followed by Human Resources (19.0%) and Research & Development (13.8%).
- **Employees aged 18-25 leave the most (35.8%)**. Attrition falls to 9.2% for ages 36-45.
- **Lower pay means higher attrition.** Employees earning up to 5k leave at 21.8%, against only 3.8% for those earning 15k+.
- The workforce is 60% male and 40% female.

## Data Cleaning (Power Query)
- Removed duplicate employee records (kept one row per EmpID).
- Fixed an inconsistent label in BusinessTravel ("TravelRarely" changed to "Travel_Rarely").
- Removed columns with no analytical value (EmployeeCount, Over18, StandardHours, DailyRate, HourlyRate, MonthlyRate, EmployeeNumber).
- Created new columns: AttritionFlag, SalarySlabOrder, TenureBand and readable labels for coded ratings.
- Left 57 blank values in YearsWithCurrManager as they are, because averages ignore blanks and filling them would distort results.

## DAX Measures
Total Employees, Attrition Count, Attrition Rate %, Avg Monthly Income, Avg Tenure (Yrs), Company Attrition Rate

## Tools Used
Power BI, Power Query, DAX

## Data
HR Analytics dataset from Kaggle.
