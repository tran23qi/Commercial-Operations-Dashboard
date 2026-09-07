# 📊 Commercial Operations & Financial Reporting Dashboard

![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power_Query-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

> Excel reporting system for a consulting practice — **120 engagements · €38.6M pipeline · 10 European markets · FY2025**

[![Download the workbook](https://img.shields.io/badge/⬇_Download_the_workbook-.xlsx_63_KB-2ea44f?style=for-the-badge)](https://github.com/tran23qi/Commercial-Operations-Dashboard/raw/main/Commercial_Operations_Dashboard.xlsx)

---

## 🔍 What it found

**🔴 20% of the book destroys all the margin the rest earns.**
Delayed and At-Risk work — 24 projects — burns **€2.79M** of margin on €2.49M of revenue. Completed work runs **+36.6%**.

**⚠️ The headline margin is an artefact.**
Blended margin reads **−5.2%**, but 32 Pipeline projects carry €0 actual and 38 Active projects book cost ahead of revenue. Margin is reported by status instead.

**🌍 The biggest region is the least profitable.**
Nordics: €16.3M expected at **−11.8%**. France: €2.5M at **+22.2%**.

**👤 Risk and data quality sit with specific people.**
Three owners hold **57%** of at-risk value. Owner data-quality issue rates run from **0% to 57%**.

---

## 🛠️ Fix list

| # | Action |
|---|---|
| 1 | Report margin **by status**, not blended |
| 2 | Weekly at-risk review **by owner**, not portfolio-wide |
| 3 | Monthly finance reconciliation on **Missing Actuals** — the largest issue type |

---

## 📂 Workbook

`Dataset` → `Dashboard` · `Financial Reporting` · `Pipeline` · `Data Quality` · `Issue Log` · `Governance` · `Automation` · `Insights` · `Formula Reference`

Every sheet reads from **`Dataset`** via `SUMIFS` / `COUNTIFS` — change one value and all views recalculate.
**`Formula Reference`** shows each Excel formula next to its SQL equivalent.

---

📝 Simulated data. No real client information.
