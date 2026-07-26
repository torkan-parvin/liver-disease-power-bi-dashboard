# Liver Disease Analysis Dashboard

An interactive Power BI project for analyzing liver disease patients, identifying mortality-related patterns, and presenting clinical insights through a three-page dashboard.

## Project Overview

The dataset contains **623 patients** and **95 variables**, including:

- Demographic information
- Primary liver diagnosis
- Laboratory indicators
- Disease severity scores
- Alcohol and smoking status
- Infection-related variables
- Organ failure indicators
- Final patient status (alive or deceased)

The project focuses on data cleaning, feature engineering, DAX measures, and visual analysis of mortality and disease severity.

## Dashboard Pages

### 1. Overview

The first page summarizes the overall patient population using KPI cards and charts.

Key metrics include:

- Total patients: **623**
- Deaths: **219**
- Survival rate: **64.8%**
- Average MELD score: **16.89**
- Average CTP score: **10.71**
- Average length of stay: **7.77 days**

![Dashboard overview](assets/dashboard_overview.png)

### 2. Mortality Risk Factors

The second page examines the relationship between patient outcomes and selected risk factors, including:

- Alcohol use
- Smoking status
- Age group
- WBC group
- MELD risk group
- Diabetes status

The analysis suggests that higher MELD risk, older age, and continued alcohol use are associated with higher mortality, while WBC group differences are relatively limited in this dataset.

![Mortality risk factors](assets/dashboard_risk_factors.png)

### 3. Disease Severity and Organ Dysfunction

The third page explores the association between mortality and:

- ACLF severity
- Ascites
- Hepatic encephalopathy
- Primary diagnosis

Mortality rises substantially as the number of failed organs increases. Patients with hepatic encephalopathy also show a noticeably higher mortality rate.

![Disease severity dashboard](assets/dashboard_disease_severity.png)

## Data Preparation

Data preparation was completed in Power Query and included:

- Reviewing data types
- Checking key uniqueness
- Identifying duplicate and abnormal values
- Reviewing missing values
- Standardizing inconsistent values
- Replacing missing alcohol and smoking values with `Unknown`
- Renaming fields for readability
- Removing or hiding unnecessary columns

## Feature Engineering

The following calculated groups were created in Power Query:

### Age Group

```m
if [Age] < 30 then "<30"
else if [Age] < 40 then "30-40"
else if [Age] < 50 then "40-50"
else if [Age] < 60 then "50-60"
else "60+"
```

### WBC Group

```m
if [WBC-1] < 4 then "Low"
else if [WBC-1] <= 11 then "Normal"
else "High"
```

### MELD Risk Group

```m
if [MELD Score] < 10 then "Low"
else if [MELD Score] <= 19 then "Medium"
else "High"
```

## DAX Measures

```DAX
Deaths =
CALCULATE(
    COUNTROWS('Sheet1'),
    'Sheet1'[Living Status] = "Death"
)
```

```DAX
Alive =
CALCULATE(
    COUNTROWS('Sheet1'),
    'Sheet1'[Living Status] = "Alive"
)
```

```DAX
Mortality Rate =
DIVIDE(
    [Deaths],
    DISTINCTCOUNT('Sheet1'[Key])
)
```

```DAX
Survival Rate =
DIVIDE(
    [Alive],
    DISTINCTCOUNT('Sheet1'[Key])
)
```

## Key Findings

- Most patients were aged 50 or older.
- Alcohol-related liver disease was the most common primary diagnosis.
- MELD risk showed a clear relationship with mortality.
- Mortality increased sharply with greater ACLF severity and organ failure.
- Patients with hepatic encephalopathy had a higher mortality rate.
- The primary-diagnosis treemap shows death counts, not mortality rates, so group size must be considered when interpreting the chart.

## Tools and Skills

- Power BI
- Power Query
- DAX
- Data Cleaning
- Feature Engineering
- KPI Design
- Dashboard Design
- Healthcare Data Analysis
- Data Storytelling

## Repository Structure

```text
liver-disease-power-bi-dashboard/
├── assets/
│   ├── dashboard_overview.png
│   ├── dashboard_risk_factors.png
│   └── dashboard_disease_severity.png
├── liver_disease_analysis_dashboard.pbix
├── project_report_fa.pdf
└── README.md
```

## How to View

1. Download `liver_disease_analysis_dashboard.pbix`.
2. Open it using Power BI Desktop.
3. Use the slicers and dashboard pages to explore the analysis.

## Author

**Torkan Parvin**

- GitHub: https://github.com/torkan-parvin
- LinkedIn: https://www.linkedin.com/in/torkan-parvin/
