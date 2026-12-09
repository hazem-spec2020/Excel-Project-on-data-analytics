# 📊 Project 1: Data Job Salary Interactive Dashboard

## 📌 Executive Summary
> This project focuses on converting raw, multi-attribute data analyst compensation records into an **interactive executive dashboard** in Microsoft Excel. The goal of this analysis is to provide job seekers, hiring managers, and recruiters with clear insights into salary distributions, top-paying job titles, and geographical compensation benchmarks across the data analytics domain.

---
![alt text](<project_1(data science salary calaculator).gif>)

## 🎯 Business Problem & Key Questions
Understanding salary trends within the data ecosystem can be overwhelming due to variations in role titles, remote work options, experience levels, and locations. This dashboard answers critical career and market questions:
1. **What are the top-paying Data Analyst and related tech roles?**
2. **How does compensation vary by experience level and remote work status?**
3. **Which geographic locations offer the highest median salaries for data professionals?**
4. **How do core skills impact baseline earnings?**

---

## 🛠️ Technical Stack & Excel Features Used
- **Data Analysis & Aggregation:** PivotTables, PivotCharts, Summary Statistics.
- **Advanced Formulas:** `XLOOKUP`, `INDEX/MATCH`, `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, `IF`/`AND`/`OR` Logical Statements, Text Functions (`LEFT`, `RIGHT`, `MID`, `TRIM`).
- **Data Cleansing & Formatting:** Dynamic Excel Tables (`Ctrl + T`), Structured References, Conditional Formatting, Data Validation lists.
- **Dashboard UI/UX Design:** Interactive Multi-Field Slicers, Timeline Filters, Custom Chart Formatting, Dynamic KPI Cards.

---

## 📁 Repository Structure
```text
Project-1-Salary-Dashboard/
│
├── 📊 Data_Job_Salary_Dashboard.xlsx   # Main Excel Workbook (Data + Dashboard)
├── 🖼️ assets/                          # Dashboard Screenshots & Visuals
└── 📝 README.md                         # Project Documentation
```

---

## 🔍 Data Pipeline & Methodology

### 1. Data Cleaning & Preparation
- **Data Hygiene:** Identified and eliminated duplicate records, handled missing values across salary fields, and standardized text casing across job titles and locations.
- **Data Transformation:** Formatted fields into appropriate data types (Currency, Text, Date). Created helper columns using logical and text functions to categorize roles into standardized tiers (e.g., Senior, Mid, Entry Level).

### 2. Analytical Modeling
- Utilized `SUMIFS` and `AVERAGEIFS` for segmented metric calculations.
- Implemented modern lookup functions (`XLOOKUP`) to dynamically pull specific job title benchmarks into summary reporting tables.

### 3. Dashboard Architecture & Design
- **KPI Summary Block:** Built dynamic dynamic metrics displaying Total Job Openings Analyzed, Average Salary, Median Salary, and Top Location.
- **Visualizations:**
  - **Bar Charts:** Top 10 Data Roles sorted by Median Salary.
  - **Donut Chart / Column Chart:** Breakdown of Remote vs. On-site Position distribution.
  - **Geographic Overview:** Median Salary variations by Country/Region.
- **User Interactivity:** Connected universal Slicers (Job Title, Experience Level, Remote Status) across all PivotTables to enable seamless, instant filtering.

---

## 💡 Key Business Insights
- **Remote Premium:** Roles with flexible/remote options showed competitive median salaries comparable to major tech hubs when adjusted for cost-of-living factors.
- **Seniority Impact:** Senior-level Data Analysts command a **~35-45% salary increase** compared to mid-level counterparts, emphasizing high demand for advanced business intelligence expertise.
- **Role Hierarchy:** Specialized titles (e.g., Data Engineer, Machine Learning Analyst) consistently benchmark higher than generalist analytical roles.

---

## 🚀 How to Use
1. Clone or download this repository.
2. Open `Data_Job_Salary_Dashboard.xlsx` in **Microsoft Excel 2016 or newer** (for `XLOOKUP` compatibility).
3. Use the **Slicers on the left panel** to filter the entire dashboard by your target job title, experience level, or work arrangement.

---

## 👤 Author
* **Portfolio Maintainer:** Hazem Saeed Rezk
* **LinkedIn:** [Hazem Saeed Rezk](https://www.linkedin.com/in/)
* **GitHub:** [hazem-spec2020](https://github.com/hazem-spec2020)
* **Email:** [hazemsaeedrezk@gmail.com](mailto:hazemsaeedrezk@gmail.com)
* **Location:** Alexandria-Egypt / Remote Ready
