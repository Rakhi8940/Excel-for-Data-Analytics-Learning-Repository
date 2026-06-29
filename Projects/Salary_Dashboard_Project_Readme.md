# 📊 Data Jobs Market Analysis in Excel

## 📖 Overview

This project is an exploratory analysis of the **2023 Data Science Job Market** completed as part of my **Excel for Data Analytics** learning journey. Using advanced Excel tools such as **Power Query, Power Pivot, PivotTables, DAX, and Pivot Charts**, I analyzed job postings to identify salary trends, in-demand skills, and the relationship between technical skills and compensation.

The objective of this project was to develop practical data analysis skills while uncovering meaningful insights from a real-world dataset.

---

## 📂 Project File

- **Workbook:** `2_Project_Analysis.xlsx`

---

# 🛠️ Skills Demonstrated

- 🔍 Power Query (ETL)
- 💪 Power Pivot
- 📊 Pivot Tables
- 📈 Pivot Charts
- 🧮 DAX (Data Analysis Expressions)
- 📉 Data Visualization
- 📋 Data Modeling
- 📊 Exploratory Data Analysis (EDA)

---

# 📁 Dataset

The dataset contains real-world **Data Science job market data (2023)** and includes information such as:

- 👨‍💼 Job Titles
- 💰 Annual Salaries
- 📍 Job Locations
- 🛠️ Required Skills
- 💼 Employment Type

---

# 🔍 Business Questions

This analysis focuses on answering four key questions:

1. Do more skills lead to higher salaries?
2. How do salaries vary across different regions?
3. Which technical skills are most in demand?
4. Which skills are associated with the highest salaries?

---

# 📊 Analysis

## 1️⃣ Do More Skills Lead to Higher Salaries?

### Tools Used

- Power Query
- Data Cleaning
- ETL Process

### Process

I used **Power Query** to import, clean, and transform the raw dataset before loading it into Excel for analysis. Separate queries were created for job information and job skills, allowing for a structured analysis.

### Key Findings

- Roles requiring a broader technical skill set generally offer higher median salaries.
- Senior Data Engineers and Data Scientists showed the strongest relationship between skill count and compensation.
- Entry-level and analyst positions typically required fewer skills and offered lower salaries.

**Takeaway:** Developing multiple technical skills can significantly improve earning potential in data-related careers.

---

## 2️⃣ Salary Comparison Across Regions

### Tools Used

- Power Pivot
- Pivot Tables
- DAX Measures

Example DAX Measure:

```DAX
Median Salary :=
MEDIAN(data_jobs_all[salary_year_avg])
```

### Key Findings

- US-based data professionals consistently earn higher median salaries than many international counterparts.
- Senior technical roles remain among the highest-paying positions regardless of location.
- Geographic location has a substantial impact on salary levels.

**Takeaway:** Understanding regional salary differences can support career planning and salary negotiations.

---

## 3️⃣ Most In-Demand Technical Skills

### Tools Used

- Power Pivot
- Data Modeling
- Relationships

A data model was created by linking the jobs and skills tables using the **job_id** field.

### Key Findings

The analysis identified the most frequently requested technical skills, including:

- Python
- SQL
- AWS
- Azure
- Excel

These technologies consistently appeared across a wide range of data-related job postings.

**Takeaway:** Building expertise in these tools can improve employability within the data industry.

---

## 4️⃣ Highest Paying Technical Skills

### Tools Used

- Pivot Charts
- Pivot Tables

A combination chart was created to compare:

- Median Salary
- Skill Demand (%)

### Key Findings

- Python, SQL, and Oracle were among the highest-paying technical skills.
- Office applications such as Word and PowerPoint were associated with lower salaries.
- Specialized technical skills provide greater earning potential than general productivity software.

**Takeaway:** Investing time in learning programming languages, databases, and cloud technologies can lead to higher-paying opportunities.

---

# 📈 Key Learnings

Through this project, I strengthened my ability to:

- Clean and transform raw datasets using Power Query
- Build relational data models with Power Pivot
- Create DAX measures for advanced calculations
- Analyze large datasets using PivotTables
- Design professional Pivot Charts
- Extract actionable insights from real-world data
- Communicate findings through data visualization

---

# 🎯 Conclusion

This project demonstrates how Microsoft Excel can be used for comprehensive data analysis beyond basic spreadsheets. By combining Power Query, Power Pivot, DAX, PivotTables, and interactive visualizations, I explored salary trends, regional differences, and skill demand within the data science job market.

Completing this project significantly improved my understanding of Excel's advanced analytics capabilities and strengthened my skills in data preparation, modeling, analysis, and visualization.

---

## 🙏 Acknowledgement

This project was completed as part of the **Excel for Data Analytics** course by **Luke Barousse**. The analysis, implementation, and insights presented here reflect my own work and learning based on the concepts taught throughout the course.
