#  Workforce Retention & Attrition Drivers Dashboard

[![Power BI]\([https://img.shields.io/badge/Power\_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)\](https://powerbi.microsoft.com/](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge\&logo=powerbi\&logoColor=black\)]\(https://powerbi.microsoft.com/))
[![DAX]\([https://img.shields.io/badge/DAX-Data\_Analysis\_Expressions-blue?style=for-the-badge)\](https://learn.microsoft.com/en-us/dax/](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-blue?style=for-the-badge\)]\(https://learn.microsoft.com/en-us/dax/))
[![Status]\([https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)\](#](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge\)](#))

An interactive, executive People Analytics dashboard developed in **Power BI** to evaluate voluntary employee attrition drivers, diagnose high-risk operational segments, and quantify the turnover impact of compensation and mandatory overtime policies across **1,470** employee records.

---

## Dashboard Preview

![Dashboard Screenshot](Asset/dashboard_preview.png)

---

## Business Problem & Context

In modern enterprise human resource management, unmitigated **talent turnover (*attrition*)** results in substantial recruiting replacement costs, workflow disruption, lost institutional knowledge, and diminished team morale.

HR leadership, People Analytics specialists, and department executives require a unified command center to:
1. Track macro headcount stability and benchmark operational attrition rates (**16.12%** actual vs. **$\le$ 10.0%** industry threshold).
2. Isolate specific burnout drivers by quantifying the exact impact of policy variables (such as mandatory overtime and early career stagnation).
3. Pinpoint fragile job roles and tenure cohorts (*Sales Representatives*, *Laboratory Technicians*, and *Early-Tenure* talent) to proactively prescribe targeted retention and compensation interventions.

---

## Key Portfolio Metrics (KPIs)

* **Total Workforce:** 1,470 employees
* **Overall Retention Rate (%):** 83.88% (1,233 Active Employees)
* **Overall Attrition Rate (%):** 16.12% *(Target: $\le$ 10.0% | +6.12% variance)*
* **Average Monthly Income:** $6,503 / month *(Median: $4,919)*
* **Average Job Satisfaction:** 2.73 / 4.00 *(Target: $\ge$ 3.50)*

---

## Data Transformation & Feature Engineering

To support multi-dimensional analysis (specifically the *Tenure Demographic Profiling* and *Risk Matrix*), several calculated columns and conditional transformations were implemented into the data model:

| Column Name              | Type / DAX Logic / Transformation                                                                                                           | Analytical Purpose & Function                                                                                                                   |
| :----------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| **`Tenure_Group`**       | `SWITCH(TRUE(), [YearsAtCompany] <= 2, "0-2 Years", [YearsAtCompany] <= 5, "3-5 Years", [YearsAtCompany] <= 10, "6-10 Years", ">10 Years")` | Segments employees into 4 distinct career longevity tiers to identify early-onboarding attrition risks.                                         |
| **`Tenure_Order`**       | `SWITCH(TRUE(), [YearsAtCompany] <= 2, 1, [YearsAtCompany] <= 5, 2, [YearsAtCompany] <= 10, 3, 4)`                                          | Serves as a numerical sort key (*Sort by Column*) to force chronological chart sorting (`0-2 Years` to `>10 Years`) rather than alphabetically. |
| **`Age_Group`**          | `SWITCH(TRUE(), [Age] < 25, "<25", [Age] <= 34, "25-34", [Age] <= 44, "35-44", [Age] <= 54, "45-54", "55+")`                                | Categorizes generational demographics to uncover early-career flight risks versus mid/late-career loyalty.                                      |
| **`Satisfaction_Label`** | `SWITCH([JobSatisfaction], 1, "1 - Low", 2, "2 - Medium", 3, "3 - High", 4, "4 - Very High")`                                               | Translates numerical sentiment scores into clear categorical string labels for visual storytelling.                                             |
| **`Salary_Tier`**        | `IF([MonthlyIncome] < 3000, "Entry (<$3K)", IF([MonthlyIncome] <= 7000, "Mid ($3K-$7K)", "Senior (>$7K)"))`                                 | Bins individual compensation into compensation bands to analyze wage disparity against attrition propensities.                                  |

---

## Key Insights & Analytical Findings

1. **Overtime Policies as the Primary Burnout Catalyst:**
* Employees working mandatory overtime (**`OverTime = Yes`**) exhibit a catastrophic **30.53% attrition rate**—nearly **3x higher** than non-overtime staff (**10.44%**). Overtime employees account for **53.6% of total company resignations** despite representing only 28.3% of the total workforce.
2. **Critical Vulnerability in Frontline Operational Roles:**
* **Sales Representatives** experience the highest risk, with an overall **39.76% attrition rate** that surges to **66.67%** when overtime is required.
* **Laboratory Technicians** record a **23.94% overall attrition rate**, spiking to **50.00%** under overtime conditions.
3. **The Early-Tenure Hazard Window:**
* Attrition heavily concentrates within the first 24 months of employment (**0–2 Years Tenure**), with turnover rates exceeding **30%**. Once employees surpass year 3, turnover stabilizes significantly, dropping below **10%** for tenures past 10 years.
4. **Compensation Disparity & Turnover Correlation:**
* Terminated employees earned an average monthly income of **$4,787**, compared to **$6,833** for retained employees, representing an immediate **$2,046 monthly compensation disparity (-30.0%)**.

---

## Data Pipeline & DAX Architecture

All operational calculations are centralized into isolated, optimized DAX measures:

```dax
// 1. Total Workforce Volume
Total Employees = COUNTROWS('WA\_Fn-UseC\_-HR-Employee-Attrition')

// 2. Formatted Total Volume for Single Display Cards
Total Employees Formatted = FORMAT([Total Employees], "#,##0")

// 3. Employee Retention Measures
Active Employees = 
CALCULATE(
    [Total Employees],
    'WA\_Fn-UseC\_-HR-Employee-Attrition'[Attrition] = "No"
)

Attrition Count = 
CALCULATE(
    [Total Employees],
    'WA\_Fn-UseC\_-HR-Employee-Attrition'[Attrition] = "Yes"
)

Attrition Rate % = 
DIVIDE([Attrition Count], [Total Employees], 0)

// 4. Operational Risk & Salary Gap Analysis
OverTime Attrition Rate % = 
CALCULATE(
    [Attrition Rate %],
    'WA\_Fn-UseC\_-HR-Employee-Attrition'[OverTime] = "Yes"
)

Avg Monthly Income = AVERAGE('WA\_Fn-UseC\_-HR-Employee-Attrition'[MonthlyIncome])

// 5. Employee Experience Index
Avg Job Satisfaction = AVERAGE('WA\_Fn-UseC\_-HR-Employee-Attrition'[JobSatisfaction])
```

---

## Strategic Recommendations

* **Mandatory Overtime Capping (Workload Flexing):** Enforce strict monthly overtime caps within *Sales* and *R&D Laboratory* units to directly mitigate frontline burnout, specifically targeting roles with >30% attrition.
* **Entry-Level Compensation Re-benchmarking:** Re-evaluate base pay and commission incentive tiers for roles earning below $3,000/month (*Sales Reps* and *Lab Techs*) to close the 30% exit salary gap and remain competitive.
* **Structured 24-Month Onboarding & Mentorship Framework:** Introduce targeted onboarding check-ins, buddy programs, and milestone career pathways during the critical **0–2 Years** hazard window to cut early attrition by an estimated 15–20%.
* **Automated Pulse Surveys:** Implement quarterly pulse sentiment surveys to flag declining `JobSatisfaction` and `WorkLifeBalance` scores early before voluntary resignations occur.

## How to Run the Project

1. Clone this repository:

   Bash

   ```
   git clone [https://github.com/your-username/ibm-hr-attrition-powerbi-dashboard.git](https://github.com/your-username/ibm-hr-attrition-powerbi-dashboard.git)

   ```
2. Download and install [Power BI Desktop](https://powerbi.microsoft.com/).
3. Open the file `workforce_retention_analytics.pbix`.
4. If prompted, refresh the dataset connection pointing to `data/WA_Fn-UseC_-HR-Employee-Attrition.csv`.

## Repository Structure

Plaintext

```
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv   # Raw HR dataset
├── assets/
│   └── dashboard_preview.png                   # Dashboard screenshot preview
├── workforce_retention_analytics.pbix          # Power BI project file
└── README.md                                   # Project documentation
```
