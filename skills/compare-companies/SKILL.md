---
name: compare-companies
description: Compare two or more companies side by side on figures and ratios from their SEC filings, through the stocks.team connector. Use when the user names several tickers or companies, asks which one is bigger, more profitable, faster growing or more indebted, or wants a peer or competitor table.
---

# Compare companies on SEC figures

Build one table from the same measures for every company, with the period and source of each figure. Follow the `sec-financial-answers` skill for reading cells, citing filings and explaining empty cells.

## Steps

1. **Settle the list and the measures.** Up to 10 companies is a readable table; for more, ask which matter most. Map the question to metric names:
   - Profitability: `gross_margin`, `operating_margin`, `net_margin`
   - Growth: `revenue_growth`, `net_income_growth`, `diluted_eps_growth`
   - Debt and liquidity: `debt_to_equity`, `net_debt`, `interest_coverage`, `current_ratio`
   - Cash: `free_cash_flow`, `free_cash_flow_margin`, `cash_conversion`
   - Returns: `return_on_equity`, `return_on_assets`, `return_on_capital_employed`
   - Size: revenue and net income from `list_trailing_twelve_months` or `get_company_snapshot`
2. **Fetch the same thing for each company.** One `list_financial_metrics` call per company, with the same `metrics`, `period_type` and `periods`. Run at most 3 calls at a time: each stocks.team account has a limit of reads running at once (4, 6 or 8 by plan), shared with the user's other tools.
3. **Line up the periods.** Fiscal years end on different dates; one company's fiscal 2026 may end in June and another's in December. Show each company's period end in the table. When fiscal calendars differ, prefer TTM figures from `list_trailing_twelve_months` and say so.
4. **Build the table.** One row per company, one column per measure, plus a period column and a source column (form and filing date, linked to the SEC filing index). Write ratios as percentages. An empty cell is "not served" with its reason, never 0 and never a guess.
5. **Explain briefly.** Two or three sentences on what the numbers show. Note calculated values and `review_required` quality. Some measures don't apply to every business: for banks and insurers, gross margin and similar ratios are often not calculated, and the empty cell's code says why.

Describe; don't recommend. Close with one line that the figures are as filed with the SEC, may carry errors, and are not investment advice.
