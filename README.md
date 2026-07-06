## 👥 HR Analytics – Employee Attrition Analysis

An interactive Power BI dashboard analyzing employee attrition patterns across departments, job roles, satisfaction levels, and work environment factors for a fictional company of 1,470 employees.

---

## 🎯 Business Problem

High employee turnover is costly — companies need to understand **why** employees leave and **who** is most at risk. This dashboard identifies the key drivers of attrition to help HR teams take proactive retention decisions.

---

## 📁 Dataset

- **Source:** IBM HR Analytics Employee Attrition & Performance — Kaggle
- **Size:** 1,470 employees, 35 columns
- **Type:** Cross-sectional HR data (no time series)

---

## 🛠️ Tools Used

- **Power BI Desktop** — data modeling, DAX measures, dashboard design
- **Power Query** — data cleaning and transformation
- **DAX** — custom measures (Attrition Rate, Attrition Count)

---

## 📊 Dashboard Pages

1. **Attrition Overview** — KPIs, attrition by department, age, gender, and education field
2. **Job Satisfaction** — Attrition by job role, years at company, job satisfaction score, and years since last promotion
3. **Work Environment** — Attrition by overtime, business travel, total working years, number of companies worked, and distance from home

---

## 📌 Key Insights

### 🔢 Overall
- Total employees: **1,470** | Employees who left: **237** | Attrition rate: **16.12%**
- Average age of employees: **37 years**

### 🏢 By Department
- **Research & Development** has the highest attrition count (133), though this reflects its larger headcount
- **Sales** follows with 92 employees leaving
- **Human Resources** has the lowest attrition (12)

### 👤 By Demographics
- Employees aged **25–35** show the highest attrition — younger employees are more likely to explore new opportunities
- **Male employees** account for 63.29% of attrition vs 36.71% female
- **Single employees** are significantly more likely to leave (54%) compared to married (35%) and divorced (10%)
- **Life Sciences** graduates represent the largest attrition group by education field

### 💼 By Job Role & Tenure
- **Laboratory Technicians** have the highest attrition among all job roles
- Employees with **1–2 years at the company** show the highest attrition — new hires are at highest risk
- Attrition is also elevated among employees who haven't been promoted in several years

### ⚠️ Work Environment — Strongest Predictors
- **Overtime is the single strongest predictor of attrition:** employees working overtime account for 46.41% (110) of all departures — nearly half of all attrition despite being a subset of the workforce
- **Frequent travelers** show higher attrition (29%) compared to non-travelers (66% of leavers are non-travelers, but travel frequency significantly raises individual risk)
- Employees who have worked at **0–1 previous companies** show the highest attrition count — likely entry-level employees with less loyalty

---

## 💡 Recommendations

1. **Address overtime immediately** — it's the strongest single driver of attrition. Consider workload redistribution or additional hiring in high-overtime departments.
2. **Focus retention efforts on the first 2 years** — onboarding programs, mentorship, and early career development can significantly reduce early departures.
3. **Review promotion timelines** — employees who haven't been promoted in years show elevated attrition, suggesting career stagnation is a key factor.
4. **Target Laboratory Technicians with specific retention programs** — they represent the highest-risk job role in the dataset.

---

*Built by Mohammed | Power BI Portfolio Project*
