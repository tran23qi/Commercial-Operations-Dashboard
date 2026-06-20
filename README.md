# Commercial Operations & Financial Reporting Dashboard

> Portfolio project simulating the work of a **Commercial Operations Specialist** supporting a regional consulting practice (Visa Consulting & Analytics — Nordics, Baltics, France, Belgium, Luxembourg).

## 📌 Overview

A simulated portfolio of **120 consulting engagements**, **10 European markets**, **5 client segments** and **€36M+ expected revenue** for FY2025. The workbook delivers the operational deliverables a junior commercial-ops / business-analyst role is expected to own: dashboards, financial reporting, pipeline tracking, data-quality governance, and an automation backlog.

## 🗂️ Repository Structure

```
.
├── README.md
├── data/
│   └── projects_dataset.csv          # 120-row simulated dataset
├── workbook/
│   └── Commercial_Operations_Dashboard.xlsx
├── docs/
│   ├── executive_summary.md
│   ├── governance_playbook.md
│   ├── automation_backlog.md
│   └── insights.md
└── sql/
    └── example_queries.sql
```

## 📊 What's in the workbook

| Sheet | Purpose |
|-------|---------|
| **Cover** | Executive summary and navigation |
| **Dataset** | 120 simulated projects (Excel table `tblProjects`) |
| **Dashboard** | Revenue, cost, margin, status, region & segment KPIs |
| **Financial Reporting** | Budget vs actual, revenue/cost/margin variance, monthly + quarterly |
| **Pipeline** | Weighted pipeline, forecast close, delayed & at-risk list |
| **Data Quality** | Issue mix, owner DQ scorecard, % clean records |
| **Issue Log** | 7 operational pain points with root cause, impact, action |
| **Governance** | Weekly operating rhythm + 3 process improvements |
| **Automation** | 7 Excel / Power Query / Power Automate / Python / GenAI ideas |
| **Insights & CV** | 5 business insights, 3 CV bullets, 60-second pitch |
| **Formula Reference** | Excel formulas + SQL equivalents side by side |

## 🛠️ Tools demonstrated

Excel · Power Query · Power BI (concept) · Power Automate (concept) · SQL · Python (pandas) · GenAI for reporting commentary.

## 🎯 Skills demonstrated

- Commercial operations governance
- Financial reporting (budget vs actual, variance analysis)
- Pipeline & forecast tracking
- Data quality monitoring
- Stakeholder reporting & self-service enablement
- Process improvement & automation design

## 🚀 How to use

1. Open `workbook/Commercial_Operations_Dashboard.xlsx`.
2. Start at the **Cover** sheet, then explore the dashboards.
3. All sheets read from **Dataset** via `SUMIFS` / `COUNTIFS` — change a value and the views recalculate.

## 📝 License

Sample/illustrative project. No real Visa data is used.
