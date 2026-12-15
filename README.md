# Enterprise Data Reconciliation

A Python and SQL pipeline that merges three messy sources on a simulated
fintech dataset: a user database, raw server logs and daily exchange rates.
Completed as the capstone of the iStudio Data Analytics Internship (2026).

## Problem
Build the data behind a financial audit dashboard from three systems:
1. **User database (SQLite):** a historical log where users appear many times.
2. **Server logs (100,000 lines):** transaction data buried inside raw text.
3. **Exchange rates (CSV):** daily EUR to USD rates with no values on weekends.

## Approach
| Step | What I did |
|---|---|
| Latest user status | SQL window function `ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY updated_at DESC)` to keep each user's most recent record, then filtered to Active users (14,183 users) |
| Log parsing | Removed ERROR logs (5,098) and extracted date, user ID, product ID and euro value with a regex, leaving 94,902 valid transactions |
| Weekend rates | The rates file has 104 missing days (weekends). Forward-filled them so weekend transactions are not dropped |
| Merge | Joined transactions to exchange rates by date, converted EUR to USD, then joined to the active users |
| Dashboard | Monthly USD revenue and Top 5 customers (Matplotlib and Seaborn) |

## Results
- Monthly revenue in 2023 ranged from about $11.4M (February) to $12.8M (January).
- The top 5 customers each spent roughly $38.6K to $40.1K.

## Limitations
- The data is simulated and was provided by the program.
- Revenue counts only users whose latest status is Active.
- Runtime was not benchmarked.

## Tech stack
Python, Pandas, Regex, SQLite, SQL (window functions), Matplotlib, Seaborn

## Files
- `enterprise_data_reconciliation.ipynb`: the full analysis with outputs
- `data/`: input files (see note on data sharing)