# HR Attrition Dashboard — Technical Requirements Document

**System:** Power BI / Tableau
**Version:** 1.0
**Date:** April 2026
**Audience:** HR Business Partners, HR Director, Department Heads
**Data Refresh:** Monthly (automated via Python ETL)

---

## 🎯 Dashboard Purpose

Provide real-time, actionable visibility into employee attrition risk. This dashboard is designed for **HR decision-making**, not passive reporting. Every visual must answer one of three questions:

1. **Where is the problem?** (Executive Overview)
2. **Why is it happening?** (Driver Analysis)
3. **What do we do next?** (Risk List & Intervention Tracker)

---

## 📡 Data Source & Pipeline

### Source
`WA_Fn-UseC_-HR-Employee-Attrition.csv` — Refreshed monthly from HRIS export

### ETL Flow
```
HRIS Export (CSV)
       ↓
Python Risk Scoring Script (Employee_Attrition_Analysis.ipynb)
       ↓
risk_scores_output.csv
       ↓
SQL Database (attrition_risk table)
       ↓
Power BI / Tableau Live Connection
```

### Key Fields Required in Dashboard Dataset

| Field | Source | Description |
|-------|--------|-------------|
| EmployeeID | HRIS | Unique identifier |
| Department | HRIS | HR, Sales, R&D |
| JobRole | HRIS | Sales Rep, Lab Tech, etc. |
| MonthlyIncome | HRIS | Current salary |
| OverTime | HRIS | Yes/No |
| Attrition | Historical | Historical exit flag |
| AttritionRiskScore | ML Model | 0.0–1.0 probability of leaving |
| TotalSatisfaction | Computed | Avg of 3 satisfaction scores |

---

## 📊 Dashboard Pages

---

### Page 1: Executive KPI Overview

**Audience:** HR Director, CHRO
**Purpose:** "Is the problem getting better or worse?"

#### Visuals

**KPI Card 1 — Current Attrition Rate**
- Value: `SUM(Attritions) / Total Headcount × 100`
- Current: **16.1%**
- Target: **<12%**
- Color rule: Green (<12%), Yellow (12–16%), Red (>16%)

**KPI Card 2 — Total Active Headcount**
- Value: Count of non-attrited employees
- Month-over-month delta indicator

**KPI Card 3 — Top Risk Department**
- Value: Department with highest current attrition rate
- Color: Red if attrition >18%, Yellow if 14–18%, Green if <14%

**KPI Card 4 — Estimated Annual Cost of Attrition**
- Formula: `(Headcount × AttritionRate × AvgSalary × 1.5)`
- Current: ~$2.1M

**Gauge Chart — Attrition vs. Industry Benchmark**
- Current rate vs. 10–12% benchmark band
- Needle chart showing position relative to target

**Trend Line — Monthly Attrition Rate (12-Month Rolling)**
- X-axis: Month | Y-axis: Attrition % | Reference line at 12%

---

### Page 2: Driver Analysis

**Audience:** HR Business Partners, Talent Team
**Purpose:** "What is causing attrition?"

#### Visuals

**Horizontal Bar Chart — Top 8 Attrition Drivers (Feature Importance)**
- Source: Random Forest model output
- Values:
  1. MonthlyIncome (0.073)
  2. Age (0.060)
  3. TotalWorkingYears (0.058)
  4. DailyRate (0.053)
  5. OverTime_Yes (0.044)
  6. YearsAtCompany (0.043)
  7. DistanceFromHome (0.041)
  8. TotalSatisfaction (0.038)
- Color: Top 3 in red, rest in blue

**Heatmap — Attrition Rate by Department × Overtime Status**
- Rows: Department | Columns: OverTime (Yes/No)
- Cell value: Attrition % | Color: Red-yellow-green scale
- Key insight: Sales + OT = highest risk cell

**Scatter Plot — Monthly Income vs. Years at Company**
- X: Years at Company | Y: Monthly Income
- Color: Attrition (Red = Yes, Blue = No)
- Highlight the "$5,000 / 3-year" danger zone quadrant

**Violin Plot — Monthly Income Distribution (Leavers vs. Stayers)**
- Two violins side-by-side
- Shows the "Danger Zone" clearly: $2,000–$5,000 range

---

### Page 3: Employee Risk List (Actionable)

**Audience:** HR Business Partners (by Department)
**Purpose:** "Which employees do I call this week?"

#### Visuals

**Risk Score Table**
| Column | Description |
|--------|-------------|
| Employee ID | HRIS identifier |
| Job Role | Current position |
| Department | Business unit |
| Monthly Income | Current salary |
| Overtime | Yes/No |
| Years in Role | Tenure in current position |
| Risk Score | ML probability (0.0–1.0) |
| Risk Tier | 🔴 High (>0.7) / 🟡 Medium (0.4–0.7) / 🟢 Low (<0.4) |
| Recommended Action | Auto-populated from rule engine |

**Recommended Action Rules:**
- Score >0.7 + Overtime Yes → "Immediate: Schedule retention meeting + review workload"
- Score >0.7 + Income <$5,000 → "Immediate: Flag for salary review"
- Score 0.4–0.7 + Tenure <2yr → "30-day: Stay interview at 18-month mark"
- Score <0.4 → "Monitor: No immediate action required"

**Filters:**
- Department selector
- Job Role multi-select
- Risk Score slider (0.0–1.0)
- Overtime toggle

**Export Button:** "Export to Excel" → Feeds HR retention outreach workflow

---

### Page 4: Intervention Tracker

**Audience:** HR Director, CHRO
**Purpose:** "Are our retention programs actually working?"

#### Visuals

**Line Chart — Attrition Trend: Actual vs. Predicted**
- X: Month | Y: Attrition Rate
- Line 1 (solid): Actual monthly attrition
- Line 2 (dashed): Model-predicted trend if no action taken
- Intervention markers: Vertical lines on months when programs launched

**Department Drop-Down → Department Scorecard**
When a department is selected, display:
- Current attrition rate vs. 3 months ago
- Number of high-risk employees reduced
- Actions taken (from Intervention Log)
- Projected attrition in 90 days

**Intervention Log Table**
| Date | Department | Action Taken | Owner | Status |
|------|-----------|--------------|-------|--------|
| Apr 2026 | Sales | Suspended mandatory OT | Sales VP | ✅ Complete |
| Apr 2026 | Sales | 15% salary correction approved | Finance | 🔄 In Progress |
| May 2026 | R&D | Stay Interview program launched | HR BP | ⏳ Planned |

---

## 🔒 Row-Level Security (RLS)

| Role | Visible Data |
|------|-------------|
| HR Director | All departments |
| HR Business Partner — Sales | Sales only |
| HR Business Partner — R&D | R&D only |
| HR Business Partner — HR Dept | Human Resources only |
| Executive (Read-Only) | Page 1 KPIs only |

---

## ⚙️ Technical Implementation Notes

1. **Python ETL Script** runs monthly on the 1st of each month, scoring all active employees through the Random Forest model and writing results to `attrition_risk` table in SQL.

2. **Power BI dataset** connects to SQL with DirectQuery for Page 3 (Risk List) to ensure scores are always current.

3. **Tableau alternative:** Use the same SQL source with a Live Connection. Dashboard spec is compatible with both tools.

4. **Performance:** Index the SQL table on `Department`, `JobRole`, and `AttritionRiskScore` for fast slicer response.

---

*This document is the single source of truth for the dashboard build. Any changes to the visual specifications must be reviewed by the People Analytics team before implementation.*
