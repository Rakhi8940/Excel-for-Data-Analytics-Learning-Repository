# 📊 Excel Salary Dashboard

![Salary Dashboard](/0_Resources/Images/1_Salary_Dashboard_Final_Dashboard.gif)

## 📖 Overview

This project showcases an interactive **Excel Salary Dashboard** built as part of my learning journey in the **Excel for Data Analytics** course. The dashboard analyzes real-world data science job salaries and enables users to explore salary trends based on job title, country, and employment type.
The goal of this project was to strengthen my Excel skills by building a dynamic dashboard that transforms raw data into meaningful insights.

---

## 📂 Project File

- **Dashboard:** `1_Salary_Dashboard.xlsx`

---

## 🛠️ Skills Demonstrated

- 📊 Data Visualization
- 📉 Excel Charts
- 🧮 Advanced Formulas & Functions
- ❎ Data Validation
- 📋 Interactive Dashboard Design
- 📌 Data Analysis

---

## 📁 Dataset

The dataset contains real-world **Data Science job market data (2023)**, including:

- 👨‍💼 Job Titles
- 💰 Annual Salaries
- 📍 Job Locations
- 🛠️ Required Skills
- 💼 Employment Type

---

# 🚀 Dashboard Features

### 📊 Salary Comparison by Job Title

- Interactive horizontal bar chart
- Displays median salaries across different data-related roles
- Sorted for easier comparison

**Key Insight:**
Senior-level positions and engineering roles generally offer higher salaries than analyst positions.

---

### 🌍 Country Salary Analysis

- Interactive world map visualization
- Displays median salary by country
- Helps identify global salary trends

**Key Insight:**
Salary levels vary significantly across countries, highlighting regional differences in compensation.

---

### 🧮 Advanced Excel Formulas

The dashboard uses dynamic Excel formulas to calculate median salaries based on multiple criteria such as:

- Job Title
- Country
- Employment Type

Example:

```excel
=MEDIAN(
IF(
(jobs[job_title_short]=A2)*
(jobs[job_country]=country)*
(ISNUMBER(SEARCH(type,jobs[job_schedule_type])))*
(jobs[salary_year_avg]<>0),
jobs[salary_year_avg]
)
)
```

Additional formulas such as `FILTER()` were used to generate dynamic dropdown lists and improve dashboard interactivity.

---

### ✅ Interactive Filters

The dashboard includes data validation dropdowns that allow users to filter results by:

- Job Title
- Country
- Employment Type

This makes the dashboard easy to explore and provides customized salary insights.

---

# 📈 Key Learnings

Through this project, I gained practical experience in:

- Building interactive Excel dashboards
- Creating professional data visualizations
- Using advanced Excel formulas
- Applying data validation techniques
- Working with real-world datasets
- Presenting insights through dashboard design

---

# 🎯 Conclusion

This project demonstrates how Microsoft Excel can be used as a powerful data analysis and visualization tool. Building this dashboard helped me improve my analytical thinking, dashboard design, and Excel automation skills while working with real-world salary data.

---

## 🙏 Acknowledgement

This project was completed as part of the **Excel for Data Analytics** course by **Luke Barousse**. The dashboard represents my implementation and learning based on the concepts taught throughout the course.
