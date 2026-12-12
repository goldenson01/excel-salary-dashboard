# 📊 Data Jobs Salary Dashboard (Excel)

<img src="images/01_Final_Dashboard.jpg" alt="Final Dashboard" width="850">

## Introduction

This data jobs salary dashboard helps job seekers investigate what data roles pay, by **job title, country, and schedule type**, so they can check whether an offer is competitive.

It is my **first Excel project**, built while learning data analysis with Excel. The data comes from my Excel course and contains detailed information on job titles, salaries, locations, platforms, and skills.

### Dashboard File
My final dashboard is in [1_Salary_Dashboard.xlsx](1_Salary_Dashboard.xlsx), and you can also **[open it in Excel Online](https://1drv.ms/x/c/f9be21da8fca72e8/IQCXTTG128njTZb4aH_DZUoGAfGRSZ6kI5Am-tDAsUFRPkE?e=3QEWHW)**.

### Excel Skills Used

- **🧮 Formulas and Functions** (`COUNTIFS`, `AVERAGEIFS`, `MEDIAN`, `IF`, `AND`, `SEARCH`, `SUBSTITUTE`, `XLOOKUP`)
- **🔢 Dynamic Arrays** (`UNIQUE`, `SORT`, `FILTER`)
- **📊 Pivot Tables**
- **📉 Charts** (funnel, bar, column, line, histogram, map)
- **❎ Data Validation**

### Data Jobs Dataset

The dataset contains real-world data job postings from 2023.

| Fact | Value |
|---|---|
| 💼 Job postings | **32,672** |
| 💰 Postings with a yearly salary | **22,036** (about 67%) |
| 👨‍💼 Job titles | **10** |
| 📍 Countries | **111** |

It includes **job titles, salaries, locations, schedule types, platforms, and skills**.

## ❓ Questions I Wanted to Answer

1. How much of the data is relevant to me?
2. What are the top jobs in data science?
3. How much does each role pay?
4. Where are the jobs, and which countries pay the most?
5. How did job postings change through 2023?
6. How are US salaries spread out?
7. Can a job seeker check their own situation in one place?

---

## Analysis and Dashboard Build

### 📉 Charts and Tables

#### 1️⃣ Summary Statistics and Funnel Chart

<img src="images/02_Funnel_Summary_Stats.jpg" alt="Summary statistics and funnel chart" width="850">

- 🛠️ **Excel Features:** Compared the core functions (`COUNT`, `SUM`, `AVERAGE`, `MIN`, `MAX`) with the conditional versions (`COUNTIF`, `AVERAGEIF`, `COUNTIFS`, `AVERAGEIFS`), then plotted the counts in a funnel chart.
- 🎨 **Design Choice:** A funnel chart, because the data narrows step by step: all jobs, then the United States, then Data Analyst, then both together.
- 📉 **Data Organization:** The table is labelled CORE, IF, and IFS so each function type is easy to find.
- 💡 **Insights Gained:** **22,036** postings have a salary (average **$123,192**). **25,141** postings are in the US and **9,606** are Data Analyst roles. **8,339** are US Data Analyst roles, with an average of **$94,352** and a range of **$25,000 to $375,000**.

#### 2️⃣ Top Jobs in Data Science: Column Bar Chart

<img src="images/03_Top_Jobs_Count.jpg" alt="Top jobs by count" width="850">

- 🛠️ **Excel Features:** Counted postings per job title, then built a horizontal bar chart with data labels (such as 9.6K) and an axis title.
- 🎨 **Design Choice:** The chart title is a question ("What are the top job in Data Science?") so the reader knows what it answers.
- 📉 **Data Organization:** The table is sorted by job count so the biggest roles appear at the top of the chart.
- 💡 **Insights Gained:** **Data Analyst** (9,606), **Data Scientist** (8,495), and **Data Engineer** (6,783) are the most posted roles. Senior roles have only about 1,500 to 2,000 postings each, and Cloud Engineer has just **86**.

#### 3️⃣ Salary by Job Title: Pivot Table

<img src="images/05_Salary_By_Job_Title_Pivot.jpg" alt="Pivot table of salary by job title" width="850">

- 🛠️ **Excel Features:** A pivot table with job count, yearly salary average, and hourly salary average per job title.
- 🎨 **Design Choice:** Formatted salaries as currency and added a grand total row.
- 📉 **Data Organization:** Sorted by job count, so the most common roles are on top.
- 💡 **Insights Gained:** The overall average is **$123,192** per year (or **$47.03** per hour). Senior Data Scientist (**$154,093**) and Senior Data Engineer (**$146,025**) average the most, while Data Analyst (**$93,825**) and Business Analyst (**$91,217**) average the least.

#### 4️⃣ Average Salary by Job Title: Bar Chart

<img src="images/04_Average_Salary_Bar_Chart.jpg" alt="Average salary bar chart" width="850">

- 🛠️ **Excel Features:** Bar chart with the salary axis formatted as currency (`$40,000`, `$80,000`, and so on).
- 🎨 **Design Choice:** Horizontal bars, because job titles are long and easier to read sideways.
- 📉 **Data Organization:** Job titles are sorted by salary so the ranking is clear at a glance.
- 💡 **Insights Gained:** Senior roles, Data Scientists, and Engineers earn more than Analyst roles. Hovering over a bar shows the exact value (for example Data Scientist: **$135,848**).

#### 5️⃣ Job Postings and Top Paying Countries: Map Charts

<img src="images/06_Map_Charts.jpg" alt="Map charts" width="850">

- 🛠️ **Excel Features:** Used Excel's map chart feature twice, once for job counts and once for median salary by country.
- 🎨 **Design Choice:** Colour shading, with a legend on the salary map showing the range from about **$30,750** to **$157,500**.
- 📊 **Data Representation:** The table beside the maps lists each country with its job count and median salary.
- 💡 **Insights Gained:** Most postings come from the **United States**, far ahead of any other country. Median salaries vary widely by country, and the map shows high and low paying regions at a glance.

#### 6️⃣ Job Postings Through 2023: Line Chart

<img src="images/07_Monthly_Trend_Line_Chart.jpg" alt="Monthly job posting trend" width="850">

- 🛠️ **Excel Features:** Line chart of monthly posting counts, with a dotted **trend line** and an axis title.
- 🎨 **Design Choice:** A line chart, because time series are easiest to follow as a line. The question title ("How did jobs trend in 2023?") states what it shows.
- 📉 **Data Organization:** A small table of months and posting counts feeds the chart.
- 💡 **Insights Gained:** Postings **peaked in August (3,554)** and were **lowest in November (1,963)**. The trend line shows a gradual decline through the year.

#### 7️⃣ Monthly Postings by Job Title: Pivot Table

<img src="images/08_Monthly_Count_By_Title.jpg" alt="Monthly postings by job title" width="850">

- 🛠️ **Excel Features:** A pivot table with job titles in rows, months in columns, and a totals row.
- 🎨 **Design Choice:** Focused on the six most common roles so the table stays readable.
- 💡 **Insights Gained:** Every role follows the same shape: strong in the first half of the year, a peak in August, and a drop in November and December.

#### 8️⃣ US Salary Distribution: Histogram

<img src="images/09_Salary_Histogram.jpg" alt="Salary histogram" width="850">

- 🛠️ **Excel Features:** Histogram chart with salary bins of **$15,000**.
- 🎨 **Design Choice:** A histogram shows how salaries are spread, which a single average cannot.
- 💡 **Insights Gained:** Most salaries fall between about **$68K and $158K**, and the tallest bar is **$113K to $128K**. A long tail of high salaries makes the distribution **right-skewed**, which is why I use the **median** instead of the average.

---

### 🧮 Formulas and Functions

#### 💰 Median Salary by Job Title, Country, and Type

```excel
=MEDIAN(
  IF(
    (jobs[job_title_short]=A2) *
    (jobs[job_country]=country) *
    (ISNUMBER(SEARCH(type, jobs[job_schedule_type]))) *
    (jobs[salary_year_avg]<>0),
    jobs[salary_year_avg]
  )
)
```

- 🔍 **Multi-Criteria Filtering:** Checks job title, country, schedule type, and excludes blank salaries.
- 📊 **Array Formula:** Uses `MEDIAN()` with a nested `IF()` statement to analyse a whole array at once.
- 🎯 **Tailored Insights:** Gives a specific salary for each combination the user picks.
- 🔢 **Formula Purpose:** This formula fills the background table, which feeds the job title chart on the dashboard.

🍽️ Background Table (how the array logic works)

<img src="images/11_Array_Logic_Median_IF.jpg" alt="Background table: array logic with TRUE and FALSE" width="800">

- One column checks the job title (`=A2:A32673=S1`) and another checks that a salary exists (`=M2:M32673<>""`).
- `TRUE x TRUE = 1`, so only rows that pass **both** tests give 1. This is how the multi-condition formula works.

📉 Dashboard Implementation

<img src="images/14_Dashboard_Job_Title_Chart.jpg" alt="Dashboard job title chart" width="600">

- The chart shows the median salary for every job title in the selected country and type.
- The selected title (here **Senior Data Engineer**) is highlighted in dark blue.

#### 📋 Unique and Sorted Job Titles

🍽️ Background Table

<img src="images/10_Unique_Sorted_Job_Titles.jpg" alt="Background table: unique and sorted job titles" width="800">

- 🔍 **Unique List Generation:** `UNIQUE()` pulls each job title once from the data.
- 🔤 **Sorting:** `SORT()` orders the list, and `FILTER()` removes values without a salary.
- 🔢 **Formula Purpose:** These lists feed the dropdown menus and charts.

#### ⏰ Job Schedule Types

```excel
=FILTER(J2#, (NOT(ISNUMBER(SEARCH("and", J2#)) + ISNUMBER(SEARCH(",", J2#)))) * (J2#<>0))
```

- 🔍 **Unique List Generation:** Excludes entries containing "and" or commas (for example "Full-time and Part-time") and zero values.
- 🔢 **Formula Purpose:** Gives a clean list of single schedule types for the Type dropdown and the chart.

📉 Dashboard Implementation

<img src="images/15_Dashboard_Schedule_Type_Chart.jpg" alt="Dashboard schedule type chart" width="600">

- The chart compares median salary across schedule types, with the selected type (here **Full-time**) highlighted.

#### 🏆 Top Job Platform and KPI Cards

```excel
=COUNTIFS(jobs[job_via], A2, jobs[job_title_short], title,
          jobs[job_country], country, jobs[job_schedule_type], type)
```

- 🔍 **Counting:** Counts postings per platform for the selected title, country, and type.
- ✂️ **Cleaning:** `SUBSTITUTE` removes the "via " prefix so the platform shows as "LinkedIn", not "via LinkedIn".

📉 Dashboard Implementation

<img src="images/16_Dashboard_KPI_Cards.jpg" alt="Dashboard KPI cards" width="850">

- **Median Salary**, **Top Job Platform**, and **Job Count** all update with the three dropdowns.

#### 🎨 Highlighting the Selected Bar

- Each chart uses two helper columns: one returns the value for the selected item (`=IF($D2=title,$E2,NA())`) and the other returns the rest (`=IF($D2<>title,$E2,NA())`).
- Plotting them in two colours makes the user's selection stand out in dark blue.

#### 🧪 Practice with Logical Functions

<img src="images/12_Functions_Practice.jpg" alt="Practice with AND and averages" width="800">

- 🛠️ **Excel Features:** `IF`, `AND`, `AVERAGE`, and counting rows that meet a goal.
- 🔍 **Comparison:** A formula-only approach versus `AND()`, which give the same result.

---

### ❎ Data Validation

#### 🔍 Filtered List

- 🔒 **Enhanced Data Validation:** The cleaned lists are used as data validation rules for the `Job Title`, `Country`, and `Type` cells, which ensures:
    - 🎯 Input is restricted to valid options
    - 🚫 Typos and inconsistent entries are prevented
    - 👥 The dashboard is easy for anyone to use

📉 Dashboard Implementation

<img src="images/13_Dashboard_Title_Dropdowns.jpg" alt="Dashboard dropdown menus" width="850">

### 🖥️ The Final Dashboard

<img src="images/01_Final_Dashboard.jpg" alt="Final dashboard" width="900">

- 🛠️ **Excel Features:** Dropdowns, charts, and KPI cards all linked to the same three selections.
- 💡 **Example:** **Senior Data Engineer, United States, Full-time** gives a median of **$150,000**, **1,223** postings, and **LinkedIn** as the top platform.

---

## 💡 Key Insights

1. **Seniority pays.** Senior Data Scientists average **$154,093** and Senior Data Engineers **$146,025**, against **$93,825** for Data Analysts.
2. **Analyst roles pay least.** Business Analyst (**$91,217**) and Data Analyst (**$93,825**) are at the bottom.
3. **Analyst roles are the most common.** Data Analyst has the most postings (**9,606**), so demand is high but pay is lower.
4. **The US dominates.** **25,141** postings are in the United States.
5. **Hiring peaks mid-year.** Postings peak in **August** and drop sharply in **November**.

## 🚀 How to Use

1. Download `1_Salary_Dashboard.xlsx` and open it in Excel (Microsoft 365 recommended).
2. Go to the **Salary_Dashboard** sheet.
3. Pick a **Job Title**, **Country**, and **Type** from the dropdowns.
4. Read the median salary, top platform, and job count, and compare with the charts.

## ⚠️ Limitations

- About a third of postings have **no salary**, so some combinations have few data points.
- Data is from **2023** and may be out of date.
- Salaries are not adjusted for cost of living or currency.
- Medians for small groups (for example Cloud Engineers) are less reliable.

## 🎓 What I Learned

- Combining several conditions in one array formula
- Why the median is often better than the average for salaries
- Using dynamic arrays (`UNIQUE`, `SORT`, `FILTER`) to build clean lists
- Building pivot tables and choosing the right chart for each question
- Designing a dashboard that is simple for a non-technical user

## 🔭 Next Steps

- Add a **skills** analysis (most in-demand skills per role)
- Show a friendly message when a selection has no data
- Recreate this analysis in **SQL**, **Python**, or **Power BI**

## Conclusion

I created this dashboard to show salary trends across data-related job titles. It lets users compare roles, countries, and contract types before making career decisions. The dataset and learning materials come from my Excel course, and the analysis, dashboard, and write-up are my own work.

**GitHub:** [goldenson01](https://github.com/goldenson01)
