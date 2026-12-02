# HR Attrition Dashboard

A Power BI dashboard that shows which employees leave the company and why.

## Page 1: Overview
![Overview](hr-dashboard.png)

## Page 2: Why Employees Leave
![Why Employees Leave](hr-dashboard-page2.png)

## Key Findings
- The company has **1,470 employees**, and **237 left**, an attrition rate of **16.1%**.
- **Sales** has the highest attrition among departments (**20.6%**).
- **Employees aged 18-25 leave the most (35.8%)**.
- **Lower pay means higher attrition.** Employees earning up to 5k leave at 21.8%, against 3.8% for those earning 15k+.
- **Overtime is the strongest driver.** Employees working overtime leave at **30.5%**, compared with **10.4%** for those who do not.
- **Sales Representatives have the highest attrition of any role (39.8%)**, followed by Laboratory Technicians (23.9%) and Human Resources (23.1%).
- **Frequent travellers leave at 24.9%**, compared with 8.0% for those who do not travel.

## Recommendations
- Review overtime workloads, especially in Sales, where overtime and high attrition overlap.
- Improve pay and career progression for entry-level and young employees, who leave most.
- Offer retention support for Sales Representatives, such as incentives, mentoring or a clearer promotion path.
- Limit frequent travel where possible, or offer compensation or flexibility.

## Data Cleaning (Power Query)
- Removed duplicate employee records (kept one row per EmpID).
- Fixed an inconsistent label in BusinessTravel ("TravelRarely" changed to "Travel_Rarely").
- Removed columns with no analytical value (EmployeeCount, Over18, StandardHours, DailyRate, HourlyRate, MonthlyRate, EmployeeNumber).
- Created new columns: AttritionFlag, SalarySlabOrder, TenureBand and readable labels for coded ratings.
- Left 57 blank values in YearsWithCurrManager as they are, because averages ignore blanks and filling them would distort results.

## Tools Used
Power BI, Power Query, DAX

## Data
HR Analytics Dataset on Kaggle (uploaded by anshika2301): https://www.kaggle.com/datasets/anshika2301/hr-analytics-dataset

License: Public Domain (CC0). The raw data file is not included. Please download it from the Kaggle link above.

