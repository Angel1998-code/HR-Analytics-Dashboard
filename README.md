HR Analytics Dashboard using Excel, SQL & Power BI
Project Overview

This project is an end-to-end HR analytics dashboard developed using Excel, SQL, and Power BI. The purpose of this project is to analyze employee workforce data, employee turnover, departmental performance, employee satisfaction, recruitment effectiveness, and workforce trends using business intelligence and data analytics techniques.

The project demonstrates the complete analytics workflow:

data cleaning in Excel
KPI analysis in SQL
dashboard creation in Power BI
business insight generation

Dataset

Dataset Used:

HR Analytics Dataset (Kaggle)

The dataset contains:

Employee information
Salary details
Department information
Employee performance scores
Recruitment sources
Employee engagement scores
Employee satisfaction ratings
Employee attrition information
Absence and lateness metrics
Tools & Technologies Used
Tool	Purpose
Excel	Data cleaning and preprocessing
SQLite SQL	KPI calculations and workforce analysis
Power BI	Dashboard development and visualization
GitHub	Project documentation and portfolio showcase
Data Cleaning Process (Excel)

The HR dataset was cleaned and standardized before analysis.

Cleaning Steps Performed
Validated duplicate employee records using EmpID
Standardized date formats
Cleaned text formatting using TRIM
Handled missing termination dates
Created employee status indicators
Validated numeric columns
Prepared dashboard-ready CSV dataset
Date Columns Standardized

The following date columns were cleaned and formatted:

DOB
DateofHire
DateofTermination
LastPerformanceReview_Date

Date format used:

dd-mm-yyyy
Employment Status Formula

An employee status column was created in Excel using:

=IF(LEN(TRIM(W2))=0,"Active","Terminated")

This formula identified:

Active employees
Terminated employees

based on the availability of termination dates.

SQL Analysis

The cleaned dataset was imported into SQLite for business analysis and KPI generation.

SQL Analysis Performed
Employee count analysis
Attrition analysis
Salary analysis
Department analysis
Recruitment source analysis
Employee turnover calculations
Workforce KPI generation
Key HR KPIs
KPI	Value
Total Employees	312
Active Employees	207
Terminated Employees	104
Attrition Rate	33.65%
Average Salary	68,799.46
Attrition Rate Definition

Attrition Rate represents the percentage of employees who left the organization.

Formula:

(Terminated Employees ÷ Total Employees) × 100

This KPI helps organizations understand:

workforce turnover
employee retention
organizational stability
Power BI Dashboard Development

An interactive HR analytics dashboard was built in Power BI.

Dashboard Pages
1. Executive HR Dashboard

This dashboard provides an overview of organizational workforce metrics.

Includes:
Total Employees
Active Employees
Terminated Employees
Attrition Rate
Average Salary
Department-wise Employee Distribution
Gender Distribution
2. Performance & Satisfaction Dashboard

This dashboard analyzes employee productivity and engagement.

Includes:
Performance Score Analysis
Employee Satisfaction Analysis
Engagement Survey Analysis
Salary vs Performance Analysis
Absence Analysis
Employee Productivity Metrics
3. Attrition & Recruitment Dashboard

This dashboard focuses on employee turnover and recruitment effectiveness.

Includes:
Attrition by Department
Recruitment Source Analysis
Employee Turnover Analysis
Attrition by Gender
Attrition Trends
Workforce Stability Metrics
Business Insights Generated
The organization has an attrition rate of 33.65%.
104 employees have left the company.
Average employee salary is approximately 68.8K.
Workforce turnover analysis helps identify employee retention challenges.
Recruitment source analysis helps evaluate hiring effectiveness.
Employee engagement and satisfaction metrics support workforce performance evaluation.
HR analytics dashboards improve workforce planning and organizational decision-making.
Skills Demonstrated
Excel
Data cleaning
Date formatting
Text preprocessing
Formula creation
Data validation
SQL
KPI calculations
Workforce analysis
Attrition analysis
Aggregate functions
Business intelligence analysis
Power BI
Dashboard design
HR KPI reporting
Data visualization
Interactive reporting
Business storytelling
HR analytics visualization


Raw HR Dataset
        ↓
Excel Data Cleaning
        ↓
SQL KPI Analysis
        ↓
Power BI Dashboard Development
        ↓
Business Insights & Reporting

Conclusion

This project demonstrates a complete HR analytics workflow from raw employee data cleaning to interactive dashboard development.

The project highlights practical business intelligence skills including:

workforce analytics
employee turnover analysis
KPI reporting
HR dashboard development
data storytelling
organizational performance analysis

The final dashboard provides actionable insights into:

employee retention
workforce stability
departmental performance
employee engagement
recruitment effectiveness

This project reflects real-world HR business intelligence and analytics practices.

Author

Rome Angel Joseph
