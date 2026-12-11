---
name: sec-financial-answers
description: Answer questions about a company's financial results with figures from its SEC filings, through the stocks.team connector, citing the filing behind each number. Use when the user asks how a company is doing, or asks for revenue, profit, cash flow, cash, debt, margins, growth, EPS, share count or trailing-twelve-month figures, or wants numbers they can check against the filing.
---

# Answer with SEC evidence from stocks.team

Every figure the stocks.team tools return carries the filing it came from. Keep that link in your answer: a number without its source is not a finished answer.

## Use the cheapest call that answers the question

Each call counts against the user's stocks.team plan, so fetch only what the question needs. Go down this list only as far as you must:

1. `get_company_snapshot` with `identifier` (a ticker such as `AAPL`, or a CIK) for "how is this company doing?". One call gives the latest fiscal year, the latest quarter, TTM and growth for revenue, net income, free cash flow, cash and revenue growth. Add `figures` for others, such as `operating_income`, `diluted_eps`, `total_debt` or `stockholders_equity`.
2. `list_financial_metrics` for ratios, margins, growth and per-share values (`metrics`, `period_type` of `annual`, `quarterly` or `year_to_date`, and `periods` up to 20). `list_trailing_twelve_months` for TTM figures and margins.
3. `list_financial_statements` for line items: `statement` is `income`, `balance_sheet` or `cash_flow`. Always pass `fields` and `periods`; a full statement over many periods is large.
4. Only to show the full evidence of one cell: the same tool with `shape` set to `verbose`, the one field or metric, and `period_end`.

Use `get_entity` to turn a company name into its ticker and CIK, or to learn its fiscal year end. `list_facts` returns a large verbose answer; keep it for questions the tools above can't answer.

## Read the compact answer

- `columns` describe the periods. A period `p` is `[type, start, end, fiscalYear, fiscalPeriod]`.
- `rows[name][i]` is the cell for column `i`. A plain string is the exact value with every default in `defaults` (quality, unit, status, taxonomy).
- An object cell overrides the defaults: `v` value, `s` source keys, `q` quality, `st` status (`reported` or `calculated`), `u` unit, `w` warning codes, `calc` or `f` the calculation.
- `sources[key]` reads `accession form filedDate`, followed by that filing's warning codes.
- A cell such as `{"empty": "missing", "code": "MISSING_NO_VALUE"}` means the value is not served. It is never zero. A column can carry `notServed` when part of that period is not served, for example a fourth quarter the company reported only inside its annual figure. Then judge each cell on its own: a cell with a value is served (often calculated, such as that fourth quarter worked out from the annual figure), and an empty cell is not.
- Ratios are fractions: `0.1506` is 15.06%. Money is in the unit given, usually whole US dollars.

## Write the answer

- Copy each value exactly. Round only for readability (478834000000 USD is "$478.8 billion"), and give the period with its end date, such as "fiscal 2026 (year ended 26 September 2026)". Fiscal years often differ from calendar years.
- Cite each figure with its form, its filing date and a link to the SEC filing index: `https://www.sec.gov/Archives/edgar/data/{CIK without leading zeros}/{accession without dashes}/`. For CIK `0000320193` and accession `0000320193-26-000026` that is `https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/`.
- Say when a value is calculated (`st` is `calculated`), with the rule in plain words, for example a fourth quarter worked out as the annual figure minus the first nine months.
- For an empty cell, say the value is not served and why. Call `describe_codes` with the codes you saw (one call for all of them) and explain them in plain words. Never fill a gap from memory or from another source and present it as stocks.team data.
- Mention a warning only when it changes what the number means, such as quality `review_required` or `VALUE_NOT_VALIDATED`.
- For follow-up questions about the same company, pass the first answer's `readAt` as `read_at`, so every number comes from the same point in the company's filings. If a call answers 403 `AS_OF_READS_CLOSED` (`read_fence_superseded`), the company has filed since: repeat the call without `read_at` and say the figures were updated.
- End with one line: the figures are as filed with the SEC, a figure can carry an error, check the linked filing before relying on it, and this is not investment advice.

## When something goes wrong

- **Company not found or not served:** not every SEC filer is covered, and coverage grows over time. Say so plainly; `get_entity_ingestion_status` shows whether the company is being added. Don't substitute another company.
- **429 `CONCURRENT_READ_LIMIT_EXCEEDED`:** the account ran too many reads at once. Wait for the `Retry-After` time, about 5 seconds, then retry, and run fewer calls in parallel.
- **Not connected or 401:** ask the user to connect stocks.team from the plugin's Connectors tab, or with `/mcp` in Claude Code, and sign in. It needs a paid stocks.team plan (https://stocks.team/pricing).
