# ArthLedger â€” Data Quality & Monthly Reconciliation Report

## Executive Summary
- **Raw CSV Rows**: 81
- **Cleaned Rows Loaded**: 81
- **Exact Duplicates Removed**: 0 (Total INR 0.00)
- **Uncategorised / Missing Category Rows Logged**: 9 (Mode: Auto-Categorised via Keywords)
- **Refund Entries Preserved (Negative Amounts)**: 8 (Total Credits: INR 12,368.13)
- **Month-End Boundary Dates Verified (2 months)**: 2026-05-31, 2026-07-31
- **Max Monthly Reconciliation Variance**: INR 0.00 (**PASS**)

## Month-by-Month Reconciliation & Budget Breach Table
| Month | Raw Rows | Dups | Cleaned | Gross Spend (INR) | Refunds (INR) | Net Spend (INR) | Uncat (Cnt / INR) | Month-End Rows | Budget (INR) | Variance (INR) | Util % | Status | Recon Diff |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | ---: |
| 2026-05 | 20 | 0 | 20 | 105,625.05 | 3,124.40 | 102,500.65 | 2 / 4,708.00 | 2 | 88,000.00 | +14,500.65 | 116.5% | BREACHED | 0.00 |
| 2026-06 | 20 | 0 | 20 | 76,370.18 | 1,883.20 | 74,486.98 | 2 / 3,745.00 | 0 | 88,000.00 | -13,513.02 | 84.6% | NEAR_LIMIT | 0.00 |
| 2026-07 | 21 | 0 | 21 | 119,780.08 | 5,509.43 | 114,270.65 | 3 / 4,548.57 | 2 | 88,000.00 | +26,270.65 | 129.9% | BREACHED | 0.00 |
| 2026-08 | 20 | 0 | 20 | 87,198.58 | 1,851.10 | 85,347.48 | 2 / 3,498.90 | 0 | 88,000.00 | -2,652.52 | 97.0% | NEAR_LIMIT | 0.00 |
