# Data Jobs Salary & Skills Analysis — Excel Project

An Excel analytics project analyzing global data job market trends across salaries, in-demand skills, and the relationship between skill count and compensation. Built using Power Query (ETL), Power Pivot (data modeling & DAX), and Pivot Charts — covering 10 data job roles across multiple countries. The dataset covers real job postings sourced from LinkedIn, Indeed, ZipRecruiter, and other platforms, spanning 10 distinct data roles across countries worldwide. 

---

## Power Query ETL — Applied Steps

### Query 1 — `data_jobs_salary_actual` (11 Steps)
![Power Query Screenshot 1](Images/Power_Query_Screenshot_1.png)
| Step | Action |
|------|--------|
| Source | Connected to raw data source |
| Navigation | Selected target table |
| Promoted Headers | First row set as column headers |
| Changed Type | Data types assigned to all columns |
| Replaced Value | Cleaned inconsistent values |
| Changed Type1 | Secondary type correction |
| Inserted Multiplication | Calculated hourly → annual salary conversion |
| Reordered Columns | Organized column order for readability |
| Changed Type2 | Final type normalization |
| Inserted Month | Extracted month from job posted date |
| Added Index | Added row index for data modeling |

### Query 2 — `data_jobs_skills` (13 Steps)
![Power Query Screenshot 2](Images/Power_Query_Screenshot_2.png)
| Step | Action |
|------|--------|
| Source | Connected to skills raw data |
| Removed Other Columns | Kept only relevant columns |
| Replaced Value (x3) | Standardized skill name variations |
| Split Column by Delimiter | Split comma-separated skills into rows |
| Changed Type | Applied correct data types |
| Unpivoted Other Columns | Converted wide skill format to long format |
| Removed Columns | Dropped unnecessary columns |
| Trimmed Text | Removed leading/trailing whitespace from skills |
| Capitalized Each Word | Standardized skill name casing |
| Added Conditional Column | Flagged or categorized skill entries |
| Removed Columns1 | Cleaned up intermediate columns |
| Renamed Columns | Applied final clean column names |

#### Applied Steps: 

![Applied Steps 1](Images/Applied_Steps_1.png)  

![Applied Steps 2](Images/Applied_Steps_2.png) 

---

## Power Pivot 

### Power Pivot Window 
![Power Pivot Window](Images/Power_Pivot_Window.png)  

### Data Model 
![Data Model](Images/Data_Model.png)  

Two tables connected via a one-to-many relationship on `job_id`:

**Table 1 — `data_jobs_salary_actual`**
- 20 columns including: `job_id`, `job_title_short`, `job_title`,
  `job_location`, `job_via`, `job_schedule_type`,
  `job_work_from_home`, `search_location`, `job_posted_date`,
  `job_country`, `salary_rate`, `salary_year_avg`,
  `salary_hour_avg`, `company_name`, `job_skills`,
  `job_posted_month`
- DAX Measures: `Median Salary`, `Median Salary US`,
  `Median Salary Non-US`, `Job Count`

**Table 2 — `data_jobs_skills`**
- Columns: `job_id`, `job_skills`
- DAX Measures: `Skill Count`, `Skills Per Job`,
  `Median Salary (Skills)`, `Skill Likelihood`

--- 

## Charts & Analysis

### Chart 1 — What Are the Top Skills of Data Jobs?
![Top Skills Chart](Images/Pivot_Chart_3.png)

Horizontal bar chart ranking the top 10 skills by their frequency in job postings (Skill Count %):

| Rank | Skill | Job Posting Frequency |
|------|-------|-----------------------|
| 1 | SQL | ~53% |
| 2 | Excel | ~42% |
| 3 | Tableau | ~29% |
| 4 | Python | ~28% |
| 5 | SAS | ~19% |
| 6 | Power BI | ~16% |
| 7 | R | ~15% |
| 8 | Word | ~10% |
| 9 | PowerPoint | ~10% |
| 10 | Oracle | ~6% |

**Key Finding:** SQL and Excel dominate data job postings — appearing in over half and nearly half of all listings respectively, making them the most essential foundational skills in the data job market.

---

### Chart 2 — What's the Pay of the Top 10 Skills?
![Skills Pay Chart](Images/Pivot_Chart_1.png)

Dual-axis combo chart showing Median Salary (bars) and Skill Likelihood % (dots) for the top 10 skills:

| Skill | Median Salary | Skill Likelihood |
|-------|--------------|-----------------|
| Python | $97,000 | ~29% |
| Oracle | $96,500 | ~10% |
| Tableau | $92,000 | ~31% |
| Power BI | $90,000 | ~50% |
| SQL | $90,000 | ~22% |
| SAS | $90,000 | ~21% |
| R | $90,000 | ~20% |
| PowerPoint | $85,000 | ~11% |
| Excel | $85,000 | ~40% |
| Word | $82,000 | ~20% |

**Key Finding:** Python commands the highest median salary at $97,000 despite being in only ~29% of job postings — meaning it is a high-value, moderately selective skill. Power BI shows the highest skill likelihood (~50%) at a solid $90,000 salary, making it the best combination of demand and pay among the top skills.

---

### Chart 3 — Do More Skills Equal More Money?
![Skills vs Salary Chart](Images/Pivot_Chart_2.png)

Scatter plot with trend line plotting Average Skills Requested (y-axis) against Median Salary (x-axis) for 10 data job roles:

| Role | Median Salary | Avg Skills |
|------|--------------|------------|
| Business Analyst | $90,000 | 3.2 |
| Data Analyst | $90,000 | 4.0 |
| Senior Data Analyst | $110,000 | 3.5 |
| Cloud Engineer | $115,000 | 4.8 |
| Software Engineer | $125,000 | 5.1 |
| Data Engineer | $125,000 | 6.9 |
| Data Scientist | $130,000 | 5.0 |
| Machine Learning Engineer | $150,000 | 4.6 |
| Senior Data Engineer | $150,000 | 8.3 |
| Senior Data Scientist | $160,000 | 5.2 |

**Key Finding:** There is a positive correlation between skills requested and salary — but it is not perfectly linear. Senior Data Engineer is the clearest outlier, requiring the most skills (8.3 avg) at $150K, while Senior Data Scientist commands the highest salary ($160K) with fewer skills (5.2), suggesting experience and seniority outweigh raw skill count at the top of the market.

---

### Pivot Table — Median Salary by Role
![Salary Pivot Table](Images/Pivot_Table.png)

Interactive pivot table with Country slicer showing Median Salary US, Median Salary Non-US, and Overall Median Salary for all 10 roles:

| Role | Median US | Median Non-US | Overall |
|------|-----------|---------------|---------|
| Senior Data Scientist | $155,000 | $155,000 | $157,500 |
| Machine Learning Engineer | $150,000 | $101,029 | $89,100 |
| Senior Data Engineer | $150,000 | $147,500 | $147,500 |
| Data Scientist | $130,000 | $119,550 | $135,388 |
| Data Engineer | $125,000 | $123,500 | $147,500 |
| Software Engineer | $125,000 | $89,100 | $84,975 |
| Senior Data Analyst | $110,000 | $111,175 | $111,175 |
| Cloud Engineer | $115,000 | $89,100 | $89,100 |
| Data Analyst | $90,000 | $90,000 | $102,500 |
| Business Analyst | $90,000 | $75,000 | $89,100 |
| **Grand Total** | **$118,940** | **$111,175** | **$108,413** |

**Key Finding:** US salaries are consistently higher across all roles. The largest US premium is in Machine Learning Engineer ($150K US vs $101K Non-US). Data Analyst and Senior Data Analyst show the most globally consistent pay — nearly identical US vs Non-US compensation.

---

## Key Metrics at a Glance

| Metric | Value |
|--------|-------|
| Total Job Roles Analyzed | 10 |
| Overall Median Salary | $108,413 |
| Median Salary (US) | $118,940 |
| Median Salary (Non-US) | $111,175 |
| Highest Paid Role | Senior Data Scientist ($157,500) |
| Highest Paid US Role | Senior Data Scientist ($155,000) |
| Top Skill by Job Count | SQL (53%) |
| Highest Paying Skill | Python ($97,000 median) |

--- 

## Tools & Features Used

| Feature | Purpose |
|---------|---------|
| Power Query (ETL) | Data cleaning and transformation across 2 queries |
| Unpivot Columns | Converted wide skill format into analyzable long format |
| Split Column by Delimiter | Separated comma-delimited skills into individual rows |
| Inserted Multiplication | Calculated annualized salary from hourly rate |
| Power Pivot | In-memory data model connecting 2 tables via job_id |
| DAX Measures | Median Salary, Median Salary US/Non-US, Job Count, Skill Likelihood |
| Data Model Relationships | One-to-many join between salary and skills tables |
| DISTINCTCOUNT (DAX) | Job Count measure counting unique job postings |
| Pivot Tables | Salary comparison by role with Country slicer |
| Pivot Charts | Bar, combo (dual-axis), and scatter chart visuals |
| Country Slicer | Interactive filter on the salary pivot table |

---

## Files in This Repository

| File | Description |
|------|-------------|
| `Data_Jobs_Salary_and_Skills_Analysis.xlsx` | Main project file — Power Query, Power Pivot, DAX, Pivot Charts |
| `global_data_jobs_salary.xlsx` | Raw source dataset — job listings with salary and skill data |
| `Applied_Steps_1.png` | Power Query applied steps — data_jobs_salary_actual query |
| `Applied_Steps_2.png` | Power Query applied steps — data_jobs_skills query |
| `Data_Model.png` | Data model showing table relationship |
| `Power_Query_Screenshot_1.png` | Power Query Editor — salary table view |
| `Power_Query_Screenshot_2.png` | Power Query Editor — skills table view |
| `Power_Pivot_Window.png` | Power Pivot data view with DAX measure formula |
| `Pivot_Chart_1.png` | Chart: Top 10 skills pay (dual-axis bar + dot) |
| `Pivot_Chart_2.png` | Chart: Skills vs salary scatter plot |
| `Pivot_Chart_3.png` | Chart: Top skills by job posting frequency |
| `Pivot_Table.png` | Salary pivot table with US vs Non-US breakdown |

---

## Key Learnings

- How to design a two-table data model in Power Pivot and connect tables through a relationship rather than using VLOOKUP-style flat table joins
- Writing DAX measures for Median Salary, Skill Likelihood, and DISTINCTCOUNT to produce metrics that update dynamically with slicer selections
- Using Unpivot in Power Query to convert a wide, comma- separated skill column into a long format that can be counted, filtered, and joined properly
- Choosing the right chart type for each business question — a dual-axis combo for pay vs likelihood, a scatter for correlation, and a horizontal bar for ranking
- Reading a scatter plot's trend line critically: more skills does correlate with higher pay, but seniority and role type are stronger predictors than raw skill count alone

---

## 📄 License

This project is open source and available under the
[MIT License](LICENSE).

---

> *The project created for learning and portfolio purposes. The dataset contains real job posting data from public job boards and does not represent any single company or organization.*
