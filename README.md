# HR-Employee-Attrition-SQL-Analysis
analysis of HR employee attrition (1,470 records) using MySQL Workbench.⁠
# HR Employee Attrition Analysis (SQL)

## Project Overview
This project analyzes an HR dataset of 1,470 employees using MySQL Workbench to identify the main drivers behind employee attrition (16.1% overall attrition rate) and provide actionable recommendations for management.

## Tools & Skills Used
- SQL (MySQL Workbench)
- Aggregations & Grouping (COUNT, AVG, GROUP BY, ORDER BY)
- Conditional Logic (CASE WHEN)
- Common Table Expressions (CTE) & Window Functions (DENSE_RANK)

## Key Insights
- Total Employees: 1,470 | Employees Left: 237 (16.1% attrition rate)
- OverTime Impact: Employees working overtime had an attrition rate of 30.53% (127 out of 416), nearly 3x higher than those without overtime (10.44%).
- Income Impact: The low-income group (< $3,000) recorded the highest attrition rate at 28.61%.
- Critical Risk Group (Income + OverTime): Low-income employees who work overtime showed a 56.14% attrition rate (64 out of 114 employees), compared to 17.44% for low-income employees without overtime.
- Top Affected Roles: Laboratory Technician (62) and Sales Executive (57).

## Recommendations
1. Address the Highest Risk Segment: Cap overtime hours and review compensation/allowances for low-income employees.
2. Role-Specific Retention: Improve workload distribution and conduct exit interviews for Laboratory Technicians and Sales Executives.
3. Support Early-Career Talent: Offer clearer career growth and mentorship programs for employees aged 28–31.

## Files Included
- HR Employee Attrition Analysis Nada Shehata 3.pdf: Full SQL query report, results, insights, and recommendations.

**Prepared by:** Nada Shehata Farhan
