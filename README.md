# School Education Dashboard – Power BI (ConveGenius Case Study)

A 3-page Power BI dashboard built for a **Senior Data Analyst assignment at ConveGenius** (EdTech). It brings together school, teacher, student, assessment and attendance data to answer one question for education administrators: **where do schools need support?** It looks at staffing, learning outcomes and attendance.

<!-- TIP: add screenshots of each page here, e.g.  ![School Overview](images/school-overview.png) -->

---

## 🗂️ Report Pages

### 1. School Overview
| Visual | What it shows |
|---|---|
| KPI cards | Total Schools, Total Teachers, Total Students, Avg Teacher Experience, **PTR (Pupil–Teacher Ratio)**, School-to-Student ratio |
| District-wise school count | Schools per district, split by **PTR category** (to spot under-staffed districts) |
| Top 10 Schools by Infra | Schools ranked by infrastructure score |
| Teachers / Principals retiring in next 5 years | Retirements by year and staff type, for workforce planning |

### 2. Assessment Analysis
| Visual | What it shows |
|---|---|
| KPI cards | Avg Score (out of 100), Schools Participated, Students Participated |
| Performance-wise student count | Students grouped into performance categories |
| District → Block → School matrix | Drill-down of average score across the hierarchy |
| Learning Outcome (LO) performance | Score per learning outcome, with LO descriptions in tooltips |
| Bookmark navigator | Toggle between alternate views |

### 3. Attendance Analysis
| Visual | What it shows |
|---|---|
| KPI cards | % of schools marking teacher attendance, % marking student attendance, Avg teachers present, Avg students present |
| Attendance vs Performance scatter | Each student's attendance against their assessment result, showing whether attendance drives scores |
| District / Block / School matrix | Infra score, attendance and average student score side by side |

All pages share slicers for **District, Block, School, School Management, School Category and Session Type**.

## 🧱 Data Model

| Table | Role |
|---|---|
| `School Registry` | School master: district, block, management, category, session type, infra score |
| `Teacher Registry` | Teacher master: type, experience, retirement date |
| `Student Registry` | Student master |
| `Teacher Attendance Table`, `Student Attendance Table` | Daily attendance records |
| `Ass_Data Sheet`, `Ass_Test Ans` | Assessment responses and answer key |
| `Student_wise_score`, `Student_wise_attendance` | Calculated student-level summaries |
| `LO Performance` | Score by learning outcome |
| `PTR_Category` | Pupil–Teacher Ratio banding per school |
| `Measure table` | All DAX measures kept in one place |

**Key DAX measures:** `total_school`, `Total_teachers`, `Total_student`, `Average_teacher_ex`, `for_PTR_ratio`, `School_student_ratio`, `Average_Score`, `Total_student_participated`, `Teacher_att__mark`, `Student_att__mark`, `Avg_teacher_present`, `Avg_student_present`

## 🛠️ Skills Demonstrated
- **Data modeling** across 13 tables (registries, fact tables, derived summary tables)
- **DAX:** ratios (PTR, school-to-student), averages, participation and attendance-marking %
- **Calculated tables** for student-level scoring and PTR categorisation
- **Drill-down hierarchies** (District → Block → School) and date hierarchies
- **Interactive design:** cross-page slicers, bookmarks, tooltips

## ▶️ How to Open
1. Download [`ConveGenius_School_Education_Dashboard.pbix`](ConveGenius_School_Education_Dashboard.pbix) (~24 MB)
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)

## 🧰 Tools
Power BI Desktop · Power Query · DAX · Data Modeling

---
**Author:** Anil Kumar · [LinkedIn](https://www.linkedin.com/in/anil-prajapat-data)
