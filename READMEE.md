
# Employee Attrition and Performance Analysis

### TCS iON Industry Internship Project | Microsoft Power BI

An interactive, multi-page HR Business Intelligence dashboard built with Microsoft Power BI to evaluate employee turnover, workforce demographics, job satisfaction, performance metrics, and retention drivers.

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Core Objectives](#core-objectives)
3. [Dataset Overview & Preparation](#dataset-overview--preparation)
4. [Tools and Technologies](#tools-and-technologies)
5. [Report Architecture (4 Pages)](#report-architecture-4-pages)
6. [Interactive Dashboard Features](#interactive-dashboard-features)
7. [Key Analytical Insights](#key-analytical-insights)
8. [DAX Measures](#dax-measures)
9. [Quality Assurance & Testing](#quality-assurance--testing)
10. [Repository Structure](#repository-structure)
11. [Video Walkthrough](#video-walkthrough)
12. [Setup and Usage Guide](#setup-and-usage-guide)
13. [Project Deliverables](#project-deliverables)
14. [Conclusion](#conclusion)
15. [Author](#author)

---

## Executive Summary

Employee turnover is a critical operational challenge for modern organizations, directly impacting workforce stability, team productivity, hiring budgets, and long-term strategic planning.

This project applies business intelligence and data visualization techniques to examine employee attrition and performance patterns using the IBM HR Analytics Employee Attrition & Performance dataset.

By converting raw HR records into an interactive, four-page Power BI report, this solution helps stakeholders explore workforce demographics, uncover high-attrition segments, assess engagement metrics, and evaluate compensation fairness across job roles.

| Project Attribute | Details |
| :--- | :--- |
| **Project Title** | Employee Attrition and Performance Analysis |
| **Program Provider** | Tata Consultancy Services (TCS iON) |
| **Academic Institute** | Guru Nanak College of Arts, Science & Commerce |
| **Programme** | B.Sc. Information Technology (3rd Year) |
| **Project Duration & Effort** | 4 Weeks (13/11/2026 – 04/12/2026) \| 45 Hours |
| **BI Platform** | Microsoft Power BI Desktop |
| **Source Dataset** | IBM HR Analytics Employee Attrition & Performance (1,470 Records) |
| **Data Modeling & ETL** | Power Query and DAX |
| **Deliverable Format** | Interactive Multi-Page Power BI Dashboard (`.pbix`) & Project Documentation |

---

## Core Objectives

- Quantify organization-wide employee turnover, active headcount, and attrition percentages.
- Profile workforce demographics across age brackets, gender, department, and marital status.
- Pinpoint turnover trends across business units, job roles, and educational backgrounds.
- Investigate the correlation between working overtime and employee resignation rates.
- Evaluate workplace engagement metrics including job satisfaction, job involvement, and performance ratings.
- Assess monthly compensation distribution against employee performance appraisal scores.
- Engineer an interactive, self-service reporting interface with synchronized slicers and department-level drill-through views.

---

## Dataset Overview & Preparation

This solution is built on the **IBM HR Analytics Employee Attrition & Performance** dataset (`IBM_HR_Analytics_Employee_Attrition_Performance.csv`).

| Dataset Metric | Value |
| :--- | ---: |
| **Total Employee Records** | 1,470 |
| **Total Raw Columns / Features** | 35 |
| **Missing Cells / Duplicate Rows** | 0 |
| **Attrition = Yes (Departed)** | 237 (16.12%) |
| **Attrition = No (Active)** | 1,233 (83.88%) |
| **Mean Employee Age** | 36.92 Years |
| **Mean Monthly Income** | 6,502.93 Dataset Units |
| **File Format** | CSV |
| **Repository Source** | Kaggle |

### Data Cleaning & Transformation Workflow

Before designing the report visuals, the raw dataset underwent validation and transformation using Microsoft Excel and Power Query:

- Performed initial data profiling and schema verification across all 35 attributes, confirming zero null values and zero duplicate rows.
- Pruned three non-informative constant columns (`EmployeeCount`, `Over18`, and `StandardHours`) that carried identical values across every record.
- Standardized data types across categorical, numerical, and binary columns.
- Engineered conditional cohort columns for **Age Group** (`18–25`, `26–35`, `36–45`, `46–55`, `56–60`) and **Tenure Group** (`0–2 Years`, `3–5 Years`, `6–10 Years`, `11–15 Years`, `16–20 Years`, `21+ Years`) paired with numeric sort index columns (`Age Group Sort`, `Tenure Group Sort`) to preserve chronological axis ordering.
- Structured a streamlined single-table analytical model (`Employees`) centered on `EmployeeNumber` and disabled default summarization on identifier and index fields.

> **Data Disclaimer:** *This project utilizes the publicly available IBM HR Analytics sample dataset strictly for academic and portfolio purposes under the TCS iON framework. It does not represent actual Tata Consultancy Services (TCS) employee data or proprietary corporate records. Monthly income values reflect the original dataset units without an assumed currency symbol.*

**Dataset Link:** [IBM HR Analytics Employee Attrition & Performance Dataset on Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

---

## Tools and Technologies

| Tool / Technology | Role in Project |
| :--- | :--- |
| **Microsoft Power BI Desktop** | Interactive report design, data modeling, and visual storytelling |
| **Power Query Editor** | Data extraction, cleansing, column pruning, and conditional grouping |
| **DAX (Data Analysis Expressions)** | Custom calculated measures, ratios, and context-aware KPIs |
| **Microsoft Excel** | Preliminary dataset auditing and QA test case execution tracking |
| **CSV** | Raw and cleaned structured dataset storage |
| **GitHub** | Version control, deliverable packaging, and repository documentation |
| **Google Drive** | Cloud hosting for the recorded application walkthrough video |

---

## Report Architecture (4 Pages)

The Power BI report is organized into four interconnected analytical pages accessible via consistent left-hand navigation buttons:

### 1. HR Executive Overview

Delivers a high-level management summary of total headcount, active workforce, attrition severity, and compensation benchmarks.

**KPI Cards:**
- Total Employees (`1,470`)
- Active Employees (`1,233`)
- Attrition Rate (`16.1%`)
- Average Monthly Income (`6,503`)

**Visualizations:**
- Attrition by Age Group (Clustered Column Chart)
- Attrition Rate by Overtime (Clustered Column Chart)
- Attrition by Gender (Donut Chart displaying `237` total departures)
- Monthly Income by Department (Horizontal Bar Chart)
- Attrition by Department (Horizontal Bar Chart)

**Page Preview:**

![HR Executive Overview](Screenshots/01_HR_Overview.png)

---

### 2. Workforce Demographics & Attrition

Explores how personal and professional employee backgrounds influence turnover patterns across the organization.

**KPI Cards:**
- Total Employees (`1,470`)
- Average Age (`36.92`)
- Male Employees (`882`)
- Female Employees (`588`)

**Visualizations:**
- Employee Distribution by Age Group (Clustered Column Chart)
- Attrition Rate by Education Field (Horizontal Bar Chart)
- Employee Distribution by Gender (Donut Chart)
- Attrition Rate by Marital Status (Clustered Column Chart)
- Employee Distribution by Department (Horizontal Bar Chart)
- Attrition Rate by Job Role (Horizontal Bar Chart)

**Page Preview:**

![Workforce Demographics and Attrition](Screenshots/02_Demographics_Attrition.png)

---

### 3. Performance, Satisfaction & Retention

Evaluates employee engagement indicators, tenure milestones, compensation alignment, and performance ratings in relation to turnover.

**KPI Cards:**
- Average Job Satisfaction (`2.73`)
- Average Performance Rating (`3.15`)
- Average Job Involvement (`2.73`)
- Overtime Percentage (`28.3%`)

**Visualizations:**
- Attrition Rate by Job Satisfaction (Clustered Column Chart)
- Attrition Rate by Job Involvement (Clustered Column Chart)
- Employee Distribution by Performance Rating (Column Chart)
- Attrition Rate by Years at Company (Clustered Column Chart)
- Monthly Income vs. Performance Rating (Scatter Plot)

**Page Preview:**

![Performance and Retention](Screenshots/03_Performance_Retention.png)

---

### 4. Employee Details (Department Drill-Through)

Provides granular, row-level visibility into individual employee profiles via a department-based drill-through action.

**Dynamic Departmental KPIs & Breakdowns:**
- Total Employees, Attrition Count, Attrition Rate, and Average Monthly Income (filtered to the selected department)
- Female Employees by Job Role (Pie Chart)
- Job Level by Education (Pie Chart)

**Employee Records Table Attributes:**
- `EmployeeNumber`, `Age`, `Gender`, `Department`, `JobRole`, `MonthlyIncome`, `Attrition`, `YearsAtCompany`, and `PerformanceRating`

Users can right-click any department bar on earlier pages, select **Drill through > Employee Details**, inspect individual employee records, and use the navigation controls to return to summary views.

**Page Preview:**

![Employee Details](Screenshots/04_Employee_Details.png)

---

## Interactive Dashboard Features

- **Synchronized Slicers:** Filter selections for `Department`, `Gender`, `OverTime`, and `Age Group` remain synced across the three primary analytical pages while staying intentionally decoupled from the drill-through page.
- **Cross-Filtering & Highlighting:** Clicking any bar, slice, or data point dynamically filters all related visuals on the active canvas.
- **Department Drill-Through:** Enables single-click navigation from high-level departmental summaries down to individual employee profiles.
- **Custom Page Navigation:** Persistent sidebar navigation buttons allow smooth transitions across all four report views.
- **Dynamic KPI Cards:** Display real-time aggregated metrics that recalculate automatically under any slicer combination.

---

## Key Analytical Insights

Analysis of the 1,470 employee records highlights several critical workforce patterns:

- **Overall Turnover Baseline:** Out of **1,470** total employees, **237** recorded `Attrition = Yes` while **1,233** remained active, establishing an overall attrition rate of **16.12%**.
- **Departmental Variance:** **Sales** records the highest turnover rate at **20.63%** (`92` exits out of `446` employees), followed by **Human Resources** at **19.05%** (`12` of `63`), whereas **Research & Development** maintains the lowest rate at **13.84%** (`133` of `961`).
- **Overtime Workload Impact:** Employees working overtime experience an attrition rate of **30.53%**—nearly triple the **10.44%** rate among standard-hour staff.
- **Demographic & Role Risk Segments:** Turnover peaks among **Single** employees (**25.53%** vs. **12.48%** Married and **10.09%** Divorced), early-tenure staff in their **0–2 Years** bracket (**29.8%**), and **Sales Representatives** (**39.8%**).
- **Engagement & Performance Distribution:** Attrition drops from **33.7%** at Job Involvement Level 1 down to **9.0%** at Level 4. Performance ratings are split across Rating 3 (`1,244` employees) and Rating 4 (`226` employees), with an overall average monthly income of **6,502.93**.

*Note: These insights reflect statistical patterns within the public sample dataset and do not represent TCS or any actual organization.*

---

## DAX Measures

Custom DAX measures were engineered inside the `Employees` table to power all KPI cards and visuals dynamically:

```dax
Total Employees = DISTINCTCOUNT(Employees[EmployeeNumber])

Attrition Count = CALCULATE([Total Employees], Employees[Attrition] = "Yes")

Active Employees = CALCULATE([Total Employees], Employees[Attrition] = "No")

Attrition Rate = DIVIDE([Attrition Count], [Total Employees], 0)

Retention Rate = DIVIDE([Active Employees], [Total Employees], 0)

Average Monthly Income = AVERAGE(Employees[MonthlyIncome])

Average Age = AVERAGE(Employees[Age])

Average Tenure = AVERAGE(Employees[YearsAtCompany])

Male Employees = CALCULATE([Total Employees], Employees[Gender] = "Male")

Female Employees = CALCULATE([Total Employees], Employees[Gender] = "Female")

Overtime Employees = CALCULATE([Total Employees], Employees[OverTime] = "Yes")

Overtime Percentage = DIVIDE([Overtime Employees], [Total Employees], 0)

Overtime Attrition Rate = CALCULATE([Attrition Rate], Employees[OverTime] = "Yes")

Average Job Satisfaction = AVERAGE(Employees[JobSatisfaction])

Average Performance Rating = AVERAGE(Employees[PerformanceRating])

Average Job Involvement = AVERAGE(Employees[JobInvolvement])

```

---

## Quality Assurance & Testing

The finished Power BI dashboard underwent structured functional and data validation testing across 20 test cases to verify calculation accuracy and UI responsiveness.

### Validation Summary

| Testing Metric | Outcome |
| --- | --- |
| **Total Test Cases Executed** | 20 |
| **Test Cases Passed** | 20 |
| **Test Cases Failed** | 0 |
| **Defects Logged** | 0 |
| **Final QA Status** | Passed |

**Test Coverage Areas:**

* Sidebar page navigation button functionality across all 4 pages.
* Accuracy of unfiltered and filtered DAX KPI card values against dataset baselines.
* Departmental headcount (`R&D: 961`, `Sales: 446`, `HR: 63`) and attrition rate calculations.
* Single and multi-select slicer filtering (`Department`, `Gender`, `OverTime`, `Age Group`).
* Cross-page synchronized slicer persistence across the three main analytical pages.
* Department-level drill-through navigation (`Sales`, `HR`, `R&D`) into the Employee Details view.
* File save, reopen, and visual rendering stability in Power BI Desktop.

Complete test execution logs and defect tracking are available in the `Testing/` directory.

---

## Repository Structure

```text
Employee-Attrition-and-Performance-Analysis-/
│
├── README.md
│
├── Dashboard/
│   └── TCS_Employee_Attrition_Performance_Analysis.pbix
│
├── Dataset/
│   ├── IBM_HR_Analytics_Employee_Attrition_Performance.csv
│   └── IBM_HR_Analytics_Cleaned.csv
│
├── Documentation/
│   ├── Employee_Attrition_and_Performance_Analysis_Full_Report.pdf
│   └── Employee_Attrition_and_Performance_Analysis_5_Page_Summary_Report.pdf
│
├── Testing/
│   └── TCS_Employee_Attrition_Unit_Test_Results_and_Defect_Log.xlsx
│
├── Screenshots/
│   ├── 01_HR_Overview.png
│   ├── 02_Demographics_Attrition.png
│   ├── 03_Performance_Retention.png
│   └── 04_Employee_Details.png
│
└── Video/
    └── Demo_Video_Link.txt

```

*(Note: Ensure the filenames inside your GitHub folders match the paths above so all image previews and repository links render properly.)*

---

## Video Walkthrough

A complete functional walkthrough demonstrating the Power BI dashboard pages, interactive slicers, department drill-through workflow, underlying CSV datasets, and project documentation is available via Google Drive:

* **Video File:** `Employee_Attrition_and_Performance_Analysis_Dashboard_Demonstration.mp4`
* **Watch Demo Video:** [View Application Walkthrough on Google Drive](https://docs.google.com/videos/d/1DEsjCO8d9FOPyxwzM_n72HcXk20XmTP6SZIHN6rCXwQ/edit?usp=drive_link)

---

## Setup and Usage Guide

To run and explore the interactive Power BI dashboard locally:

1. **Prerequisites:** Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free version) on Windows.
2. **Clone or Download:** Clone this repository or download it as a `.zip` archive and extract all folders locally.
3. **Open the Report:** Navigate to `Dashboard/` and double-click `TCS_Employee_Attrition_Performance_Analysis.pbix`.
4. **Refresh Data Path (If Prompted):** If Power BI prompts for the source file path, click **Transform data > Data source settings**, select **Change Source**, and point it to `Dataset/IBM_HR_Analytics_Employee_Attrition_Performance.csv`.
5. **Explore:** Use the left sidebar buttons to switch pages, apply slicers on the canvas, or right-click any department bar to drill through into individual employee records.

---

## Project Deliverables

All deliverables required under the TCS iON Industry Project framework are included in this repository:

* [x] **Comprehensive Project Report (PDF):** Complete 18-section technical and analytical documentation (`Documentation/Employee_Attrition_and_Performance_Analysis_Full_Report.pdf`).
* [x] **5-Page Executive Summary Report (PDF):** Condensed management summary (`Documentation/Employee_Attrition_and_Performance_Analysis_5_Page_Summary_Report.pdf`).
* [x] **Executable Power BI File (`.pbix`):** Interactive 4-page dashboard (`Dashboard/TCS_Employee_Attrition_Performance_Analysis.pbix`).
* [x] **Source & Cleaned Datasets (`.csv`):** Benchmark HR records (`Dataset/`).
* [x] **Unit Test Results & Defect Log (`.xlsx`):** 20 executed test cases with 100% pass rate (`Testing/TCS_Employee_Attrition_Unit_Test_Results_and_Defect_Log.xlsx`).
* [x] **Application Demonstration Video:** Cloud-hosted walkthrough linked in `Video/Demo_Video_Link.txt`.

---

## Conclusion

This project successfully transforms a raw, 1,470-row HR dataset into an interactive four-page Business Intelligence solution in Microsoft Power BI. By combining structured Power Query transformations, context-aware DAX measures, synchronized slicers, and department-level drill-through reporting, the dashboard equips HR decision-makers to identify high-risk turnover drivers—such as chronic overtime, early-tenure attrition, and departmental disparities—and take targeted retention actions.

---

## Author

**Shivam Kumar Chaurasia**

B.Sc. Information Technology (3rd Year)

Guru Nanak College of Arts, Science & Commerce

TCS iON Remote Industry Internship Project (2026)

* **GitHub:** [@Shivam-Chaurasia](https://www.google.com/search?q=https://github.com/Shivam-Chaurasia)

```

```