# 📈 Project 2: Advanced Salary Analysis & Data Pipeline (Power Query & DAX)

## 📌 Executive Summary

This project establishes an **end-to-end analytical pipeline** built within Microsoft Excel using **Power Query** for automated ETL (Extract, Transform, Load) and **Power Pivot (DAX)** for relational data modeling and analytical metric calculations. The analysis processes multi-table tech job market datasets to discover compensation trends, evaluate skill-to-salary correlations, and measure global compensation dynamics.

![\visuals\project_2( skill data analysis).gif](https://github.com/hazem-spec2020/Excel-Project-on-data-analytics/blob/main/PROJECT%202/visuals/project_2(%20skill%20data%20analysis).gif)

## 🎯 Business Objectives

1. **Automate Data Integration:** Clean, transform, and merge disparate raw datasets (Job Postings, Skills Mapping, Company Demographics) into a single analytical engine.
2. **Quantify Skill Value:** Compute median compensation metrics for specific data roles (e.g., Data Analyst, Data Engineer, Data Scientist) based on required skill combinations.
3. **Regional Benchmarking:** Analyze geographic salary disparities to identify high-value international and domestic markets.
4. **Scalable Data Architecture:** Transition from traditional Excel cell formulas to an optimized, in-memory **Data Model** using **DAX Measures** and **Star Schema Relationships**.

## 🛠️ Technical Stack & Excel Architecture

* **ETL & Data Transformation:** Power Query Editor, M Code, Unpivoting Columns, Text/Date Normalization, Merge (Joins) & Append Operations.
* **Data Modeling:** Power Pivot, Relational Schema Design (1-to-Many Relationships), Fact vs. Dimension Table Architecture.
* **Analytical Expressions (DAX):** `CALCULATE`, `ALL`, `DIVIDE`, `SUM`, `AVERAGE`, `MEDIAN`, `FILTER`, Explicit Measures, Calculated Columns.
* **Reporting & Dashboards:** Power Pivot PivotTables, PivotCharts, Custom KPIs, Interactivity via Multi-Table Slicers.

## 📁 Repository Structure

```
Project-2-Salary-Analysis/
│
├── 📈 Salary_Analysis_PowerPivot_DAX.xlsx  # Main Data Model & Excel Workbook
├── 📁 raw_data/                             # Source CSVs / Data Files
├── 🖼️ assets/                               # Media & Visual Assets
└── 📝 README.md                             # Technical Documentation
```

## 🔄 Data Pipeline & ETL Workflow

### 1. Extract & Clean (Power Query)
* **Data Cleaning & Normalization:** Handled missing values, stripped whitespace, fixed inconsistent date formats, and removed duplicate job posting IDs.
* **Unpivoting Skills:** Converted wide-format skill matrices into long-format relational tables for efficient filtering and joining.
* **Merging Datasets:** Performed left outer joins between primary job postings and dimension lookup tables (Company Names, Country Codes, Skill Categories).

```m
// Sample M Code snippet for data transformation steps
let
    Source = Csv.Document(File.Contents("raw_job_postings.csv"),[Delimiter=",", Encoding=65001]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"salary_year_avg", type number}, {"job_posted_date", type date}}),
    #"Filtered Blank Salaries" = Table.SelectRows(#"Changed Type", each ([salary_year_avg] <> null))
in
    #"Filtered Blank Salaries"
```

### 2. Relational Modeling (Power Pivot)
* Constructed a **Star Schema** with `Fact_JobPostings` at the center surrounded by dimensional tables (`Dim_Skills`, `Dim_Company`, `Dim_Location`).
* Defined 1-to-Many ($1:*$) active relationships ensuring efficient filter context propagation across metrics.

### 3. DAX Metric Engineering
Created explicit DAX measures to keep calculations optimized and scalable:

* **Median Salary Measure:**
  ```dax
  Median Salary := MEDIAN(Fact_JobPostings[salary_year_avg])
  ```
* **Salary Premium vs. Market Average:**
  ```dax
  Salary Premium % := 
  VAR OverallMedian = CALCULATE(MEDIAN(Fact_JobPostings[salary_year_avg]), ALL(Fact_JobPostings))
  VAR CurrentMedian = [Median Salary]
  RETURN
      DIVIDE(CurrentMedian - OverallMedian, OverallMedian, 0)
  ```

## 💡 Key Findings & Market Insights

* **Top Salary Driver Skills:** Advanced data roles mentioning **Python**, **Spark**, and **Cloud Infrastructure (AWS/GCP)** commanded a **20-30% median salary premium** over roles requiring spreadsheet-only stacks.
* **Remote Flexibility Advantage:** Fully remote data positions offered competitive median salaries that match top-tier tech hubs without requiring high-cost-of-living relocation.
* **Data Engineer vs. Data Analyst Gap:** Data Engineering roles exhibited higher baseline starting salaries, whereas Senior Data Analyst roles with strong modeling (DAX/SQL) capabilities bridged the gap significantly.

## 🚀 How to Run

1. Clone or download this repository.
2. Open `Salary_Analysis_PowerPivot_DAX.xlsx` using **Microsoft Excel (Power Pivot enabled)**.
3. Access **Power Query Editor** under Data > Queries & Connections to inspect transformation steps.
4. Manage relations or view measures via Data > Go to Power Pivot Window.

## 📬 Contact & Links

* **LinkedIn:** [Your Name](https://www.linkedin.com/in/your-profile)
* **Email:** [your.email@example.com](mailto:your.email@example.com)
* **GitHub Portfolio Root:** [Main Portfolio Repo](../README.md)
