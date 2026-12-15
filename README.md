## Bank--analysis
## Bank Loan Portfolio Analysis
End-to-end analysis of a bank’s loan portfolio (2007-2011) using Power Query, MySQL, Excel, Power BI and Tableau.
## Project Overview
This project analyses a loan portfolio of 39,717 loans worth ₹446M, issued between 2007 and 2011. It looks at loan growth, borrower grades, verification status, home ownership, state-wise loans and repayment performance. Two finance datasets were merged and then analysed with SQL and three dashboard tools.

**Data:** `Finance_1` and `Finance_2`, merged into one table (`MERGE_FINANCE_TABLES`).
## Key Metrics
| Total Loans | Total Loan Amount | Total Last Payment | Avg Interest Rate | Good Loans | Bad Loans | |—|—|—|—|—|—| | 39,717 | 446M | 106M | 12.02% | 85.83% | 14.17% |

Power BI also shows total payment of 482.70M, made up of 388.96M principal recovered and 89.91M interest received.
## Tools Used
| Tool | What was done | |—|—| | Power Query | Combined the two finance datasets into one | | MySQL | Wrote queries for year-wise loans, grade and sub grade balances, verification status, state-wise loan status and home ownership, including a stored procedure | | Excel | Pivot tables, charts, KPI cards and slicers (year, grade, verification status, home ownership) | | Power BI | Dashboard with KPI cards, 6 charts, a state map and slicers | | Tableau | Dashboard with KPI tiles, 5 charts, a state-wise top 10 and filters |
## Dashboards
# Excel Dashboard
 <img width="1226" height="536" alt="Screenshot 2026-12-15 120527" src="https://github.com/user-attachments/assets/3373a6fa-c284-4c05-a12a-4d0bf64ee0ef" />
 
## Power BI Dashboard

<img width="1227" height="601" alt="Screenshot 2026-12-15 120551" src="https://github.com/user-attachments/assets/f83ca509-ea4c-4442-a552-24484d6e3fe3" />

