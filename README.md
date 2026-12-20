# 🏥 Hospital Emergency Room – Performance Dashboard

![Status](https://img.shields.io/badge/Project_Status-Completed-success?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power_Query-F2C811?style=for-the-badge)
![Power Pivot](https://img.shields.io/badge/Power_Pivot-217346?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge)
![Pivot Tables](https://img.shields.io/badge/Pivot_Tables-217346?style=for-the-badge)

<p align="center">
  <img src="images/logo.png" alt="Hospital Logo" width="400">
</p>

> **An end-to-end Excel dashboard that turns 9,216 Emergency Room records into monthly KPIs on admissions, wait times, patient satisfaction, demographics and department referrals.**

---

## 📌 Table of Contents
- [Overview](#overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Tools & Technologies](#tools--technologies)
- [Project Structure](#project-structure)
- [Data Processing & Modeling](#data-processing--modeling)
- [Dashboard](#dashboard)
- [Key Findings](#key-findings)
- [Workflow](#workflow)
- [How to Open This Project](#how-to-open-this-project)
- [Results & Conclusion](#results--conclusion)
- [Recommendations](#recommendations)
- [Author & Contact](#author--contact)

---

<h2 id="overview">📖 Overview</h2>

This project analyses the operational data of a Hospital Emergency Room in Excel. Power Query connects and cleans the data and builds a calendar table. Power Pivot holds the data model, and DAX adds calculated columns for age group and patient attend status. 13 pivot tables feed an interactive dashboard with Month and Year slicers, built to monitor patient flow and find where efficiency and patient satisfaction can improve.

The dataset covers April 2023 to October 2024. **Every figure in this README comes from the January 2024 view of the dashboard (513 patients), unless it says otherwise.**

---

<h2 id="business-problem">🎯 Business Problem</h2>

Hospital managers need a clear view of how patients move through the Emergency Room and where service slows down. This dashboard helps stakeholders monitor, analyse and make better decisions about managing patients and improving services. It aims to:
- **Track Patient Flow:** Show how many patients are admitted and not admitted, and how patient volume changes day by day.
- **Measure Timeliness:** Report average wait time and the percentage of patients seen within the 30-minute target.
- **Monitor Patient Satisfaction:** Report the average satisfaction score and its daily trend.
- **Understand Demand:** Break patients down by age group and gender, and show which departments receive the most referrals.
- **Support Monthly Reporting:** Let stakeholders filter the whole dashboard by month and year.

---

<h2 id="dataset">🗂️ Dataset</h2>

- **Source:** [Hospital ER Dataset](https://drive.google.com/file/d/1tSAlOjV-6XFjJpfE9C4u38uU4iD-tNVf/view?usp=drive_link), saved in this repo as `data/hospital_emergency_room_data.csv`.
- **Size:** 9,216 records, one row per patient, from April 2023 to October 2024.
- **Fields:** patient ID, admission date, first and last name, gender, age, race, department referral, admission flag, satisfaction score, wait time, and a second admission flag column (12 columns in total).

---

<h2 id="tools--technologies">🛠️ Tools & Technologies</h2>

| Category | Tools & Technologies Used |
| :--- | :--- |
| **Data Connection & Cleaning** | Excel, Power Query |
| **Data Modeling** | Power Pivot (data model with calendar table) |
| **Calculations** | DAX (calculated columns, distinct patient count) |
| **Analysis** | Excel Pivot Tables (13) |
| **Data Visualization** | Excel Charts, KPI Cards, Month and Year Slicers |
| **Version Control** | GitHub |

---

<h2 id="project-structure">📂 Project Structure</h2>

```text
Healthcare-ER-Analysis-Excel/
│
├── README.md                                  # Project documentation and findings
│
├── data/
│   └── hospital_emergency_room_data.csv       # Raw ER dataset
│
├── dashboard/
│   └── hospital_er_dashboard.xlsx             # Excel workbook with the model, pivots and dashboard
│
└── images/
    ├── dashboard.png                          # Dashboard screenshot
    ├── logo.png                               # Project logo
    ├── charts.png                             # Key charts and visualizations
    ├── kpis.png                               # Core KPIs
    └── project_steps.png                      # Project workflow
```

**Sheets inside `hospital_er_dashboard.xlsx`:**

| Sheet | Contents |
| :--- | :--- |
| **Pivot Report** | The 13 pivot tables behind every KPI and chart |
| **Dashboard** | The final interactive dashboard with Month and Year slicers |
| **Daily trend in ER** | Daily patient count chart |
| **Average wait time daily trend** | Daily average wait time chart |
| **Average satisfaction score** | Daily average satisfaction score chart |

---

<h2 id="data-processing--modeling">🧹 Data Processing & Modeling</h2>

**Power Query cleaning steps:**
* **Gender:** Standardised the gender field, which was entered as M, F, Male and Female, into Male and Female.
* **Patient Name:** Merged first name and last name into one Patient Name column.
* **Admission Flag:** Removed the duplicate admission flag column and relabelled the remaining one from TRUE/FALSE to Admitted and Not Admitted.
* **Admission Date:** Split the admission date and time into separate columns and sorted the rows by date.
* **Missing Values:** Satisfaction scores are left blank when a patient gave none, so the average only counts patients who responded.

**Modeling and calculations:**
* **Calendar Table:** Built a 731-day calendar table in Power Query, starting on 1 January 2023. The Month and Year slicers use its date fields.
* **Data Model:** Loaded the ER data and calendar table into Power Pivot, with a distinct count of patients as the patient measure.
* **DAX Columns:** Added calculated columns for age group (10-year bands from 0-9 to 70-79) and patient attend status (Ontime or Delay against the 30-minute target, where exactly 30 minutes counts as on time).
* **Pivot Tables:** Built 13 pivot tables covering patient count, admission status, wait time, satisfaction, age group, gender, department referrals and attend status.

---

<h2 id="dashboard">📊 Dashboard</h2>

**Dashboard Features:**

* KPI cards for Number of Patients, Average Wait Time and Average Satisfaction Score.
* Month and Year slicers that filter the whole dashboard.
* Daily trend charts for patient count, average wait time and average satisfaction score.
* Admission Status chart (Admitted vs. Not Admitted).
* Patient Age Group chart and Gender chart.
* Department Referral chart.

<br>

**Key Charts & Visualizations:**

<img src="images/charts.png" alt="Charts" width="700">

<br>

**Core Key Performance Indicators (KPIs):**

<img src="images/kpis.png" alt="KPIs" width="700">

<br>

**Executive View:**

![Hospital ER Dashboard](images/dashboard.png)

---

<h2 id="key-findings">📈 Key Findings</h2>

These findings are for the **January 2024** view of the dashboard.

| Metric | January 2024 |
| :--- | :--- |
| **Patients** | 513 |
| **Admitted / Not Admitted** | 269 (52.4%) / 244 (47.6%) |
| **Average Wait Time** | 36.3 minutes |
| **Seen Within 30 Minutes** | 38.4% (197 patients) |
| **Average Satisfaction Score** | 4.96 (from 147 patients who gave a score) |

1. **Patient Volume:** The ER saw 513 patients in January 2024, between 10 and 25 a day.
2. **Admissions:** A slight majority of patients (269) were admitted for further treatment, and 244 were not admitted.
3. **Wait Times:** Only 38.4% of patients were seen within the 30-minute target, and 61.6% waited longer. The daily average wait ranged from 27.7 to 43.5 minutes.
4. **Patient Satisfaction:** The average score was 4.96, on scores that run from 0 to 10 in the data. Only 147 of the 513 patients (29%) gave a score, so this average covers a minority of patients.
5. **Demographics:** The age groups were fairly evenly spread, with the most patients (72) in the 0-9 bracket and the other brackets between 57 and 68. There were 272 male (53.0%) and 241 female (47.0%) patients.
6. **Referrals:** Most patients (299, or 58.3%) needed no referral. Among the 214 who did, General Practice was the most common department (103), followed by Orthopedics (65).

For comparison, across all 9,216 records (calculated from the raw CSV), the average wait time is 35.3 minutes, 50.0% of patients were admitted and 40.7% were seen within 30 minutes.

---

<h2 id="workflow">🏗️ Workflow</h2>

The project follows an end-to-end Excel workflow, from gathering requirements to producing the final dashboard.

<br>

<img src="images/project_steps.png" alt="Project Steps" width="700">

---

**Workflow Breakdown:**

- **1. Business Requirement Gathering:** Defined the KPIs and charts the dashboard needs.
- **2. Understanding of Data:** Reviewed the ER dataset and its fields.
- **3. Data Connection:** Imported the data into Excel with Power Query.
- **4. Data Cleaning & Quality Check:** Cleaned the data and checked its quality in Power Query.
- **5. Calendar Table:** Created a calendar table in Power Query.
- **6. Data Modeling:** Built the data model in Power Pivot.
- **7. Calculated Columns:** Added the required columns with DAX in Power Pivot.
- **8. Pivots & Dashboard Layout:** Created the pivot tables and laid out the dashboard.
- **9. Charts Development & Formatting:** Built and formatted the charts.
- **10. Dashboard Development:** Assembled the final dashboard with slicers.
- **11. Insights Generation:** Summarised the findings.

---

<h2 id="how-to-open-this-project">⚙️ How to Open This Project</h2>

**1. Clone the repository:**

```bash
git clone https://github.com/Swayanshu-Jena/Healthcare-ER-Analysis-Excel.git
cd Healthcare-ER-Analysis-Excel
```

**2. Open the workbook:**

* Open `dashboard/hospital_er_dashboard.xlsx` in desktop Excel with Power Pivot available. The slicers and data model need desktop Excel.
* Go to the **Dashboard** sheet and use the Month and Year slicers to change the view.
* The **Pivot Report** sheet shows the pivot tables behind each chart.

**3. Note on refreshing data:**

* The data is already loaded in the workbook, so the slicers and pivots work as they are. The Power Query connection points to the CSV's original location on the author's computer, so a data refresh needs the query pointed to your copy of `data/hospital_emergency_room_data.csv`.

---

<h2 id="results--conclusion">✅ Results & Conclusion</h2>

This project delivers an interactive Excel dashboard that gives stakeholders a monthly view of ER patient flow, wait times, satisfaction, demographics and referrals. In the January 2024 view, wait times stand out as the main area for improvement: 61.6% of patients waited longer than the 30-minute target.

**Limitations:**
- The findings cover January 2024 only, not the full 19 months in the dataset.
- Satisfaction scores are missing for 71% of January patients, so that average should be read with care.

---

<h2 id="recommendations">💡 Recommendations</h2>

Based on the January 2024 figures:

* **Focus on Wait Times:** Review the busiest days first, since the daily average wait ranged from 27.7 to 43.5 minutes in January.
* **Plan for Referral Demand:** General Practice and Orthopedics account for 168 of the 214 referrals (78.5%), so these departments need the most capacity.
* **Collect More Satisfaction Scores:** With 71% of scores missing, a higher response rate would make the satisfaction KPI more reliable.

---

<h2 id="author--contact">👨‍💻 Author & Contact</h2>

**Swayanshu Jena -** *Data Analyst | B.Tech CSE Graduate*

📧 **Email:** swayanshu.j00@gmail.com

🔗 **LinkedIn:** [linkedin.com/in/swayanshu-jena](https://www.linkedin.com/in/swayanshu-jena)

💻 **GitHub:** [github.com/Swayanshu-Jena](https://github.com/Swayanshu-Jena)

*❤️ Thank you for viewing my project! I welcome any questions, feedback or opportunities to collaborate.*
