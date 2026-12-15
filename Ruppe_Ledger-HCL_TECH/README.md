# ArthLedger â€” Personal Expense Tracker & Budget Dashboard

> **Portfolio Alignment:** Row 9 â€” *Personal Expense Tracker and Budget Dashboard*  
> **Domain:** Banking & Finance | **Currency:** Indian Rupee (`INR â‚¹`) | **Horizon:** 12 Monthly Cycles (`2025-12` to `2026-11`)

## Project Links

- **GitHub Repository:** [https://github.com/RohitMishra102006/Rupee_ledger.git](https://github.com/RohitMishra102006/Rupee_ledger.git)
- **Demo Video Walkthrough:** [https://drive.google.com/file/d/1hS81H_oskQYtjdFEmWFLgIInfOpoBSa-/view?usp=sharing](https://drive.google.com/file/d/1hS81H_oskQYtjdFEmWFLgIInfOpoBSa-/view?usp=sharing)

ArthLedger is a complete, multi-stack Banking & Finance Data Analyst portfolio project that tracks personal INR (`â‚¹`) expenses, reconciles real-world data-quality edge cases to `â‚¹0.00` variance, audits monthly category budget breaches (`BREACHED >100%`, `NEAR_LIMIT 80â€“100%`, `WITHIN_BUDGET <80%`), and forecasts end-of-month spend via Ordinary Least Squares (OLS) linear regression.

---

## Star-Schema / ER Diagram

The Oracle analytical warehouse (`oracle_sql/01_ddl_schema.sql`) uses a Star Schema separating transaction events (`FACT_EXPENSES`), monthly budget ceilings (`FACT_MONTHLY_BUDGET`), conformed dimensions (`DIM_DATE`, `DIM_CATEGORY`, `DIM_MERCHANT`), and PL/SQL governance logs (`BUDGET_ALERT_LOG`).

![ArthLedger Star Schema ER Diagram](docs/er_star_schema.png)

> *Mermaid source:* [`docs/er_star_schema.mmd`](docs/er_star_schema.mmd) Â· Full architecture & ER breakdown: [`docs/PROJECT_DOCUMENTATION.md`](docs/PROJECT_DOCUMENTATION.md)

---

## Data Quality & Reconciliation

Every ETL run (`python_project/expense_pipeline.py`) and Oracle audit view (`VW_EDGE_CASE_AUDIT`) enforces four Banking & Finance data-quality controls before reporting:

| Control | Handling Rule | Verified 12-Month Result |
| :--- | :--- | :--- |
| **Missing / Uncategorised Expenses** | Keyword rules map blank and `"Uncategorised"` merchant rows to 8 categories; flagged with `WAS_UNCATEGORISED = 'Y'` | **48 rows auto-categorised** (`0` unmapped) |
| **Refund Credits** | Negative INR amounts preserved (`IS_REFUND = 'Y'`, `TRANSACTION_TYPE = 'REFUND'`) via check constraint & `BEFORE INSERT` trigger | **18 refunds preserved** (`â‚¹23,916` credits) |
| **Exact Duplicate Postings** | Removed on `(date, LOWER(TRIM(description)), ROUND(amount, 2))` and reconciled against raw totals | **14 duplicates removed** (`â‚¹21,166`) |
| **Month-End Boundaries (28/30/31st & Midnight Cutoff)** | Canonical date-only `YYYY-MM-DD` keys (`DIM_DATE.IS_MONTH_END = 'Y'`) prevent `23:59`/`00:00` month drift | **12 / 12 month-ends verified** (`19` rows, incl. `2026-02-28`) |
| **Source CSV Reconciliation** | `Cleaned Net âˆ’ (Raw Net âˆ’ Duplicate Value) == 0.00` validated for every calendar month | **â‚¹0.00 variance** across all 12 months (**PASS**) |

> See the full month-by-month source CSV reconciliation table in [`docs/DATA_QUALITY_REPORT.md`](docs/DATA_QUALITY_REPORT.md).

---

## Key Insights Summary

- **Annual Spend vs. Budget:** Gross spend of **â‚¹10,75,511** minus **â‚¹23,916** in refunds resulted in **â‚¹10,51,595** net spend against a **â‚¹10,56,000** annual ceiling (`99.6%` utilization, `-â‚¹4,405` variance).
- **Spend Concentration:** *Housing & Rent* (`31.0%`), *Groceries* (`19.2%`), and *Shopping* (`14.4%`) account for **64.6%** of total net household outflow.
- **Budget Breach Distribution:** Across 96 category-months evaluated by `sp_check_monthly_budget`, **32** were `BREACHED` (`>100%`), **36** were `NEAR_LIMIT` (`80%â€“100%`), and **28** were `WITHIN_BUDGET` (`<80%`), with **4 aggregate monthly breaches** (`2026-01`, `2026-03`, `2026-04`, `2026-10`).
- **Top Overrun Drivers:** Seasonal surges drove the highest single-month overruns in **2026-03 Entertainment & Travel (`+â‚¹18,399`)** and **2026-10 Shopping (`+â‚¹18,080`)**, while **Groceries (`7/12` months)** and **Transport & Fuel (`6/12` months)** had the highest breach frequency.
- **Forecasted Run-Rate:** OLS linear regression (`-â‚¹628/mo` slope, `RÂ² = 0.06`) projects end-of-month spend at **â‚¹83,172** (`94.5%` of the â‚¹88,000 monthly ceiling â€” `NEAR_LIMIT`).

---

## Repository Structure & Deliverables

```text
.
â”œâ”€â”€ oracle_sql/                                  # Oracle SQL & PL/SQL Star-Schema Warehouse
â”‚   â”œâ”€â”€ 01_ddl_schema.sql                        # DIM_DATE, DIM_CATEGORY, DIM_MERCHANT, FACT_EXPENSES, FACT_MONTHLY_BUDGET, BUDGET_ALERT_LOG
â”‚   â”œâ”€â”€ 02_load_data.sql                         # 8 categories, 365 dates, 39 merchants, 96 budgets, 510 cleaned INR rows
â”‚   â”œâ”€â”€ 03_plsql_budget_check.sql                # fn_get_category_net_spend, sp_check_monthly_budget, trg_fact_expenses_bi
â”‚   â”œâ”€â”€ 04_views_and_queries.sql                 # VW_MONTHLY_BUDGET_PERFORMANCE, VW_EDGE_CASE_AUDIT & 6 audit queries
â”‚   â””â”€â”€ 05_sample_reconciliation_and_breach_verify.sql # Uncategorised support, envelope breach verifier, trigger test & parity queries
â”œâ”€â”€ docs/
â”‚   â”œâ”€â”€ er_star_schema.png                       # High-resolution Star-Schema ER diagram
â”‚   â”œâ”€â”€ er_star_schema.mmd                       # Mermaid erDiagram source
â”‚   â”œâ”€â”€ DATA_QUALITY_REPORT.md                   # Edge-case audit & 12-month source CSV reconciliation report
â”‚   â”œâ”€â”€ INSIGHTS_SUMMARY.md                      # Spending trends, refund/uncategorised impact, boundary spikes & INR recommendations
â”‚   â”œâ”€â”€ DEMO_VIDEO_SCRIPT.md                     # Time-stamped 90â€“120s demo narration & screen walkthrough script
â”‚   â””â”€â”€ PROJECT_DOCUMENTATION.md                 # Business context, KPI formulas, star-schema ER & reconciliation specs
â”œâ”€â”€ powerbi/
â”‚   â””â”€â”€ POWERBI_DASHBOARD_SPEC.md                # Exact DAX measures, slicers, charts, breach drill-down matrix & .pbix guide
â”œâ”€â”€ python_project/                              # Standalone Python ETL, Reconciliation Suite & Dash/Plotly Dashboard
â”‚   â”œâ”€â”€ sample_expenses.csv                      # 4-month (81-row) INR edge-case dataset (dirty categories, refunds, 23:59/00:00 boundaries)
â”‚   â”œâ”€â”€ expense_pipeline.py                      # Cleans & reconciles CSVs (or 12-month seed), exports cleaned CSV, summary & expenses.db
â”‚   â”œâ”€â”€ reconcile_check.py                       # Standalone PASS/FAIL reconciliation & budget breach assertion verifier
â”‚   â”œâ”€â”€ dashboard_app.py                         # Dark-mode interactive Dash + Plotly dashboard with live Add Expense form
â”‚   â”œâ”€â”€ requirements.txt                         # Python dependencies
â”‚   â””â”€â”€ README.md                                # Python project quick-start guide
â”œâ”€â”€ server.ts                                    # Express API server (Cloud SQL PostgreSQL, Firebase Auth, Gemini AI routes)
â”œâ”€â”€ src/                                         # React + TypeScript + Tailwind dark-mode web application
â”‚   â”œâ”€â”€ components/                              # Overview charts, Future Projection card, Ledger Audit, AI Analyst, Budget Blitz
â”‚   â”œâ”€â”€ db/                                      # Drizzle ORM PostgreSQL schema & queries
â”‚   â”œâ”€â”€ lib/                                     # Firebase client/admin & Gemini client with retry/failover
â”‚   â””â”€â”€ utils/                                   # Deterministic ETL pipeline, OLS linear regression & KPI engine
â””â”€â”€ package.json                                 # Node.js scripts & dependencies
```

---

## Quick Start Guides

### 1. Python ETL, Reconciliation Verification & Dash Dashboard (`python_project/`)

```bash
cd python_project
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Option A: Clean & verify the multi-month edge-case CSV (sample_expenses.csv)
python expense_pipeline.py --input sample_expenses.csv
python reconcile_check.py --raw sample_expenses.csv --cleaned cleaned_expenses.csv

# Option B: Generate the full 12-month dataset, load SQLite (expenses.db), and launch Dash UI
python expense_pipeline.py
python dashboard_app.py          # Opens http://127.0.0.1:8050
```

### 2. Oracle SQL & PL/SQL Star Schema (`oracle_sql/`)

Execute the scripts in strict numerical order inside **Oracle SQL Developer**, **SQL\*Plus**, **SQLcl**, or **Oracle Live SQL** (Oracle 19c / 21c / 23ai / XE):

```sql
@oracle_sql/01_ddl_schema.sql
@oracle_sql/02_load_data.sql
@oracle_sql/03_plsql_budget_check.sql
@oracle_sql/04_views_and_queries.sql
@oracle_sql/05_sample_reconciliation_and_breach_verify.sql
```

### 3. Analytics Documentation & Demo Walkthrough (`docs/`)

- **Financial Insights & Recommendations:** [`docs/INSIGHTS_SUMMARY.md`](docs/INSIGHTS_SUMMARY.md)
- **Data Quality & Source CSV Reconciliation:** [`docs/DATA_QUALITY_REPORT.md`](docs/DATA_QUALITY_REPORT.md)
- **90â€“120s Demo Video Script:** [`docs/DEMO_VIDEO_SCRIPT.md`](docs/DEMO_VIDEO_SCRIPT.md)
- **Power BI DAX & Visual Spec:** [`powerbi/POWERBI_DASHBOARD_SPEC.md`](powerbi/POWERBI_DASHBOARD_SPEC.md)

### 4. Full-Stack Web Application (React + Express + PostgreSQL)

```bash
npm install
cp .env.example .env
npm run dev       # Dev server on http://localhost:3000
npm run build && npm start
npm run lint
npx tsx --test src/utils/analytics.test.ts src/utils/budgetGame.test.ts src/lib/gemini.test.ts
```
