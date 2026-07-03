<h1 align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&pause=1000&color=58A6FF&center=true&vCenter=true&width=700&lines=Hi%2C+I'm+Shreenivas+%F0%9F%91%8B;Data+Analyst+%7C+Python+%C2%B7+SQL+%C2%B7+Power+BI;Turning+Raw+Data+into+Business+Decisions+%F0%9F%93%8A" alt="Typing SVG" />
</h1>

<p align="center">
  <b>Data Analyst · MCA Data Science · Bangalore, India 🇮🇳</b><br/>
  <i>End-to-end analytics — from messy raw data to dashboards that drive real business decisions.</i>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shreenivas-s-b-22b48a31a/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:shreenivas467@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=ShreenivasSB&style=for-the-badge&color=58A6FF&label=PROFILE+VIEWS" />
</p>

---

## 🧭 About Me

I'm **Shreenivas**, a final-year MCA Data Science student at Dayananda Sagar University, Bangalore (graduating June 2026), actively seeking **Data Analyst / BI Analyst** roles — internships and full-time.

I build **end-to-end analytics systems**: raw data → Python cleaning & EDA → MySQL/BigQuery schema → dbt transformation pipeline → Power BI dashboards → actionable insight. Every project is grounded in real business questions, not just model accuracy.

- 📊 **Core strengths:** EDA, SQL analytics, Power BI dashboarding, RFM segmentation, cohort analysis, business KPI design
- 🗄️ **Data infrastructure:** Star schema design, SQLAlchemy ingestion, Google BigQuery, dbt (staging → intermediate → marts), window functions, CTEs
- 📈 **Statistical validation:** Chi-Square tests, T-tests, p-value interpretation for business decisions
- 🎯 **Goal:** A role where my analysis directly influences product, revenue, or operations strategy

---

## 🛠️ Tech Stack

**Languages & Querying**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Analytics Libraries**

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square&logo=python&logoColor=white)

**BI & Dashboarding**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)

**Data Infrastructure**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?style=flat-square&logo=googlebigquery&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-CC2927?style=flat-square&logo=python&logoColor=white)

**Dev Tools**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visual-studio-code&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

---

## 🚀 Featured Projects

### 🛒 [Customer Revenue Intelligence & Retention Analytics System](https://github.com/ShreenivasSB/customer-revenue-intelligence)
> **E-Commerce Analytics | Python · MySQL · Power BI · NovyPro**

Full-stack analytics system built on 779,407 cleaned transaction records (UCI Online Retail II dataset) to uncover customer revenue patterns and retention risk for an e-commerce business.

**What the analysis found:**
- 🏆 Top 2 RFM segments (Champions + Loyal) = **32% of customers driving 80.23% of revenue**
- ⚠️ **223 At-Risk customers** carry £982,122 in historical revenue — a quantified retention opportunity
- 📉 **79% of customers never return** after their first purchase — identified via cohort retention analysis
- 💰 Total customer revenue: **£17,374,804.25** | Guest checkout: **£3,229,538.96** (separate revenue stream analysis)

**Technical depth:**
- MySQL star schema (5 tables) with SQLAlchemy ingestion pipeline
- 20 SQL queries across 4 files — CTEs, window functions, LAG, RANK, NTILE
- Statistical validation: Chi-Square & T-tests with p-values
- 4-page Power BI dashboard published on NovyPro

---

### 🏦 [BFSI Loan Risk & Portfolio Analytics System](https://github.com/ShreenivasSB/BFSI-Loan-Analytics)
> **Banking & Financial Services Analytics | Python · MySQL · BigQuery · dbt · Power BI**

End-to-end risk analytics system built on **1,342,942** real Lending Club loan records, extended with a cloud data warehouse and dbt transformation pipeline.

**What the analysis found:**
- 📉 Grade G loans default at **49.50%** — 8.3× higher than Grade A (5.97%)
- ⚠️ High Risk tier defaults at **40.59%** vs Low Risk at 10.55% (3.8× multiplier)
- 🔴 Low income + DTI 25+ segment: **28.03% default rate** — highest-risk borrower cohort
- 📅 Peak default year: **2016 at 23.15%** — identified via year-over-year LAG analysis

**Technical depth:**
- 91-column feature set engineered in Python (loan_outcome, risk tiers, DTI/income bands)
- MySQL star schema (6 tables) + replicated in **Google BigQuery** via dbt
- **dbt pipeline:** staging → intermediate → marts | **37/37 data quality tests passing**  (not_null, unique, relationships, accepted_values)
- 6 analytical SQL queries: window functions, CTEs, LAG, cohort analysis, rolling averages
- 4-page Power BI dashboard reconnected to BigQuery — published on NovyPro
- **Stack:** Python · Pandas · MySQL · Google BigQuery · dbt 1.11 · Power BI · NovyPro

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.demolab.com/api?username=ShreenivasSB&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" width="48%" />
  <img src="https://github-readme-stats.demolab.com/api/top-langs/?username=ShreenivasSB&layout=compact&theme=tokyonight&hide_border=true" width="40%" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=ShreenivasSB&theme=tokyonight&hide_border=true" width="55%" />
</p>

---

## 🎯 Currently

- 📤 **Actively applying** to Data Analyst / BI Analyst roles in Bangalore and remote India
- 📚 Completing **Google Data Analytics Professional Certificate** (Coursera)
- 🎓 Final semester, MCA Data Science — graduating June 2026

---

## 💼 Open To

| Role | Type |
|------|------|
| Data Analyst | Internship / Full-Time |
| Business Intelligence Analyst | Internship / Full-Time |
| Junior Data Analyst | Full-Time (Fresher) |
| Analytics Associate | Full-Time |

📍 **Location:** Bangalore (Open to Remote / Hybrid)
📧 **Contact:** shreenivas467@gmail.com
🔗 **LinkedIn:** [shreenivas-s-b](https://www.linkedin.com/in/shreenivas-s-b-22b48a31a/)

---

<p align="center">
  <i>"Good analysis doesn't just describe what happened — it tells you what to do next."</i><br/><br/>
  ⭐ <b>If any of my projects helped you, a star on the repo means a lot!</b>
</p>
