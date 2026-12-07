# 📈 Project #2: Advanced Salary & Skill Analysis (Power Query, DAX & Dynamic Reporting)

> An end-to-end business intelligence study analyzing global tech compensation, skill demand, and market trends using Microsoft Excel, Power Query (ETL), and Power Pivot (DAX).

---

## 📌 Executive Summary

This project delivers an interactive data analysis of data analytics and engineering job postings. The goal was to identify high-value technical skills, evaluate how skill density impacts salary across key titles, and benchmark global compensation (focused on US vs. UAE markets).

<figure align="center">
![[\visuals\project_2( skill data analysis).gif](https://github.com/hazem-spec2020/Excel-Project-on-data-analytics/blob/main/PROJECT%202/visuals/project_2(%20skill%20data%20analysis).gif)](https://github.com/hazem-spec2020/Excel-Project-on-data-analytics/blob/main/PROJECT%202/visuals/project_2(%20skill%20data%20analysis).gif)

    
  <figcaption><i>Figure 1: Executive Dashboard — Dual-axis Combo Chart mapping median salary against skill demand likelihood.</i></figcaption>
</figure>

---

## 🔑 Key Features & Technical Highlights

* **Automated Data Pipelines (ETL):** Cleaned, restructured, and transformed multi-table data using **Power Query** and custom **M Language** formulas.
* **Dimensional Data Modeling:** Built a robust **Star Schema** with bi-directional relationships connecting job postings, skill lookups, and geographic dimensions.
* **Custom DAX Measures:** Implemented dynamic calculations (`CALCULATE`, `DIVIDE`, `ALL`, `FILTER`) for salary medians, skill frequency ratios, and regional benchmarks.
* **Interactive Visualizations:** Designed custom dual-axis combo charts, scatter plots with regression trendlines, horizontal ranking bars, and multi-slicer filtering controls.

---

## 📊 Deep-Dive Visual Analysis

### 1. Market Skill Demand & Frequency
Evaluates which technical tools appear most frequently in job descriptions across the global dataset.

<figure align="center">
  <img src="assets/skill-demand-bar-chart.gif" alt="Market Skill Demand Bar Chart" width="100%">
  <figcaption><i>Figure 2: Skill Frequency Ranking — Horizontal bar chart tracking requested skill volume across postings.</i></figcaption>
</figure>

---

### 2. Compensation vs. Skill Density Correlation
Analyzes whether requiring a higher number of technical skills correlates directly with increased pay across distinct job roles.

<figure align="center">
  <img src="assets/skills-vs-salary-scatter.gif" alt="Skills vs Salary Scatter Plot" width="100%">
  <figcaption><i>Figure 3: Correlation Analysis — Scatter plot with linear regression trendlines mapping requested skill counts to median salary.</i></figcaption>
</figure>

---

### 3. Regional Compensation Benchmarks (US vs. UAE)
Presents cross-border salary comparisons for key roles, allowing granular filtering by job title and location.

<figure align="center">
  <img src="assets/regional-salary-benchmark.gif" alt="Regional Salary Benchmark Table" width="100%">
  <figcaption><i>Figure 4: Regional Analysis — Multi-column Pivot Table comparing US vs. UAE median pay distributions.</i></figcaption>
</figure>

---

## 🛠️ Data Architecture & Methodology

### 1. Extract, Transform, Load (ETL) — Power Query & M
* Standardized text formats, trimmed whitespace, and resolved missing values.
* Unpivoted nested skill arrays to create normalized 1-to-many dimensional relationships.
* Merged data streams into optimized fact and lookup tables.

### 2. Data Modeling & Measures — Power Pivot & DAX
* Created explicit measures for **Median Pay**, **Skill Likelihood %**, and **Skill-to-Job Ratios**.
* Optimized performance by replacing implicit Excel calculations with structured DAX formulas.

---

## 💡 Key Business Insights

1. **High-ROI Skills:** SQL and Python lead in total posting volume while maintaining high median compensation across Data Analyst and Data Engineer roles.
2. **Specialized Tools Premium:** Cloud platforms (AWS, Azure) and Spark demonstrate higher salary premiums relative to total job volume.
3. **Skill Count Correlation:** Senior roles show a strong positive correlation between requested skill breadth and overall baseline pay.

---

## 📬 Contact & Connect

If you have questions about this project or want to connect:

* **LinkedIn:** [Hazem Saeed Rezk](https://www.linkedin.com/in/)
* **GitHub:** [hazem-spec2020](https://github.com/hazem-spec2020)
* **Email:** [hazemsaeedrezk@gmail.com](mailto:hazemsaeedrezk@gmail.com)
