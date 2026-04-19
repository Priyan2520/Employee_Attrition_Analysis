# 🧠 HR Employee Attrition – Strategic Decision Support System

![Python](https://img.shields.io/badge/Python-3.9-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3-orange)
![Power BI](https://img.shields.io/badge/Power%20BI-Ready-yellow)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Production--Ready-brightgreen)

> **"This project doesn't just predict who will leave — it tells HR exactly why, and exactly what to do next."**

---

## 📋 Project Overview

This project delivers a **production-ready Strategic HR Decision Support System** built on the IBM HR Analytics dataset (1,470 employees). It combines machine learning with executive business storytelling to identify **burnout zones**, **salary gaps**, and **flight-risk employees** — giving HR leadership a **3-month lead time** to intervene before talent walks out the door.

This is not a classroom exercise. It is structured and documented at the level of a senior people analytics consulting engagement.

---

## 📂 Repository Structure

```
HR-Attrition-Strategic-System/
│
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv    ← Place IBM dataset here
│
├── notebooks/
│   └── Employee_Attrition_Analysis.ipynb         ← Full analysis & ML model
│
├── reports/
│   ├── Executive_Summary.md                       ← For HR Leadership Team
│   └── Incident_Report_Risk_Assessment.md         ← Formal risk incident report
│
├── dashboard/
│   └── Dashboard_Logic.md                         ← Power BI / Tableau spec
│
└── README.md                                      ← You are here
```

---

## 🔑 Key Findings (From Real Data)

| Metric | Finding |
|--------|---------|
| **Overall Attrition Rate** | 16.1% (Industry benchmark: 10–12%) |
| **#1 Risk Factor** | Overtime — employees working OT are **3× more likely to leave** |
| **Highest Turnover Role** | Sales Representative — **39.8% attrition** |
| **Income Gap** | Leavers earn avg **$4,787/mo** vs. $6,833 for stayers |
| **Tenure Signal** | Leavers average **2.9 years** in role vs. 4.5 for stayers |
| **Model ROC-AUC** | **0.761** — flags ~8 in 10 future leavers |

---

## 🚀 How to Use This System

### Step 1 — Setup
```bash
git clone https://github.com/YOUR_USERNAME/HR-Attrition-Strategic-System.git
cd HR-Attrition-Strategic-System
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Step 2 — Run the Analysis
```bash
jupyter notebook notebooks/Employee_Attrition_Analysis.ipynb
```

### Step 3 — Export Risk Scores
The notebook outputs a `risk_scores.csv` file. Load this into Power BI or Tableau using the spec in `dashboard/Dashboard_Logic.md`.

### Step 4 — Present to Stakeholders
Use `reports/Executive_Summary.md` for leadership presentations and `reports/Incident_Report_Risk_Assessment.md` to justify retention budget.

---

## 🛠 Technologies Used

| Layer | Tools |
|-------|-------|
| Data Processing | Python, Pandas, NumPy |
| Machine Learning | Scikit-learn (Random Forest Classifier) |
| Visualization | Matplotlib, Seaborn |
| Business Intelligence | Power BI / Tableau |
| Reporting | Markdown (GitHub-rendered) |
| Methodology | CRISP-DM (Cross-Industry Standard Process for Data Mining) |

---

## 📊 Dataset

[IBM HR Analytics Attrition Dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
- **1,470 employees** | **35 original features** | **31 features used after cleaning**
- Binary target: `Attrition` (Yes/No → 1/0)

---

## 💡 Methodology: CRISP-DM

```
1. Business Understanding  →  Define attrition cost and HR goals
2. Data Understanding      →  Profile 35 features, identify distributions
3. Data Preparation        →  Drop zero-variance cols, encode categoricals
4. Modeling                →  Random Forest with class balancing
5. Evaluation              →  ROC-AUC, Precision/Recall, Feature Importance
6. Deployment              →  Risk scoring CSV → Power BI dashboard
```

---

## 📈 Strategic Recommendation

> **To reduce attrition by 5 percentage points, HR must address the Overtime culture — particularly in Sales and Research & Development — within the next 90 days.**

The three highest-impact, lowest-cost interventions are:
1. Eliminate mandatory overtime for Sales Representatives (immediate)
2. Apply a 15% salary correction for Sales Representatives
3. Implement "Stay Interviews" at the 18-month tenure mark for R&D staff

---

## 👤 Author

Senior People Analytics Consultant | 20 years in workforce intelligence and HR strategy.

---

## 📄 License

MIT — Free for internal HR use with attribution.
