# Employee Workforce & Attrition Insights

An interactive **HR Analytics dashboard** built with **Microsoft Power
BI** to explore employee demographics, workforce distribution, and
employee attrition patterns.

## Project Overview

Organizations need to understand their workforce and monitor employee
turnover to support effective HR planning. This project uses employee
data to present key workforce metrics and explore how attrition is
distributed across departments, job roles, age groups, overtime status,
and salary bands.

The dashboard is designed to help HR teams explore workforce patterns
and identify areas that may need further investigation. The
visualizations show associations and patterns; they do not, by
themselves, prove the causes of employee attrition.

## Objectives

-   Summarize the organization's workforce using key performance
    indicators (KPIs).
-   Explore employee distribution by department, age group, gender,
    education field, and job role.
-   Examine employee attrition across departments and job roles.
-   Compare attrition patterns across age groups, overtime status, and
    salary slabs.
-   Provide interactive filters so users can explore the data from
    different perspectives.

## Tools Used

-   **Microsoft Power BI** -- dashboard development and data
    visualization
-   **Power Query** -- data import and transformation, where applicable
-   **DAX** -- measures and calculated metrics, where applicable

## Dashboard Structure

The report contains three pages.

### 1. Home Page

-   Introduces the project and its purpose.
-   Provides navigation to the Employee Overview and Attrition Analysis
    pages.

### 2. Workforce Overview & Employee Insights

This page provides an overview of the employee population through:

-   KPI cards: Total Employees, Employees Left, Active Employees, and
    Attrition Rate
-   Employee distribution by department
-   Employee distribution by education field
-   Employee distribution by age group
-   Employee distribution by job role
-   Gender distribution

### 3. Employee Attrition & Retention Analysis

This page explores employee turnover through:

-   KPI cards: Average Monthly Income, Sum of Years at Company, Total
    Employees, Employees Left, and Attrition Rate
-   Attrition by department
-   Attrition by job role
-   Attrition by age group
-   Attrition by overtime status
-   Attrition by salary slab

Interactive slicers are provided for **Age Group**, **Overtime**, and
**Department** so users can filter the report and examine selected
employee groups.

## Key Metrics Shown

The dashboard displays the following headline figures:

  Metric               Dashboard value
  ------------------ -----------------
  Total Employees                1,470
  Employees Left                   237
  Active Employees               1,233
  Attrition Rate                16.12%

The attrition rate is calculated as:

``` text
Attrition Rate = (Employees Left / Total Employees) * 100
               = (237 / 1,470) * 100
               = 16.12%
```

Other displayed metrics include Average Monthly Income and Sum of Years
at Company. The latter is an aggregate total, not the average employee
tenure.

## Example Observations

Based on the figures displayed in the report:

-   Research & Development has the largest employee count among the
    three departments shown on the workforce overview page.
-   The 26--35 age group is the largest age segment in the workforce
    overview.
-   The dashboard shows different attrition counts across departments
    and job roles.
-   Attrition can also be explored by age group, overtime status, and
    salary slab.

These are descriptive observations from the dashboard. Further analysis
would be needed to establish why employees leave or whether a particular
factor causes attrition.

## How to Use the Dashboard

1.  Open the Power BI report.
2.  Start on the Home Page.
3.  Select **Employee Overview** to explore workforce demographics and
    distribution.
4.  Select **Attrition Analysis** to explore employee turnover patterns.
5.  Use the Age Group, Overtime, and Department slicers to filter the
    analysis.
6.  Compare the visuals and KPI values to identify patterns that may
    warrant further investigation.

## Data Validation Note

Before publishing the report, verify that all visuals use consistent
employee-count logic. The department distribution donut in the supplied
overview screenshot displays a total of **1,473**, while the KPI card
displays **1,470**. These values should be reconciled against the source
data and the intended counting method (for example, row count versus
distinct employee count).

Also confirm that KPI aggregations are appropriate: - Use a count or
distinct count for employee totals, depending on the dataset
structure. - Use an average for average tenure if the intention is to
show the typical employee's years at the company. - Keep the current
**Sum of Years at Company** label if the visual intentionally displays
the sum.

## Business Value

The dashboard turns employee-level HR data into an accessible overview
of workforce composition and attrition patterns. It can support HR teams
in:

-   Monitoring workforce size and employee turnover.
-   Identifying departments or job roles with comparatively high
    attrition counts.
-   Exploring attrition patterns across employee groups.
-   Deciding where additional investigation or employee-retention
    initiatives may be useful.

## Conclusion

The **Employee Workforce & Attrition Insights** project demonstrates how
Power BI can be used to organize HR data, communicate workforce metrics,
and explore employee attrition through interactive visualizations. It
provides a foundation for data-informed HR discussions and further
analysis of employee retention.

------------------------------------------------------------------------

*Note: Update this README with the dataset source, reporting period,
exact data-cleaning steps, and any DAX measures used before publishing
the project to a public portfolio or GitHub repository.*
