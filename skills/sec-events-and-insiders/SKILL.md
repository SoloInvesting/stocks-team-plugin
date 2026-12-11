---
name: sec-events-and-insiders
description: Report what companies disclosed recently in SEC current reports (8-K, 6-K) and what their insiders bought or sold (Forms 3, 4 and 5), through the stocks.team connector. Use when the user asks what's new with a company or a watchlist, about earnings releases, executive changes or material agreements, or whether insiders are buying or selling.
---

# Recent SEC events and insider trades

## Events from 8-K and 6-K reports

- For one company, call `list_events` with `identifier`. For a watchlist, call `list_events_for_companies` once with up to 25 comma-separated `identifiers`, not one call per company.
- Narrow with `from` and `to` (UTC acceptance dates), `items` or `limit`. Common 8-K items: 2.02 results of operations (earnings releases), 5.02 officer or director changes, 1.01 material agreements, 2.01 acquisitions or disposals, 1.05 cybersecurity incidents, 7.01 Regulation FD disclosures, 8.01 other events.
- The headline is the company's own press release headline, exactly as written. Quote it as it is. When it is `null`, say no headline was found and give the link; never write your own summary and present it as the company's words.
- Give the acceptance time, in UTC or converted to the user's time zone (say which), the items with their plain labels, and the sec.gov link of each event. Tell the user to read the linked filing before relying on details.
- Identifiers listed under `unresolved` are not covered; say so.

## Insider trades from Forms 3, 4 and 5

- Call `get_insider_trades` with `identifier`. The default window is the last 90 days (`days` goes up to 730). Use `codes` of `P,S` for open-market buys and sells only, and `from` and `to` for dates.
- For "are insiders buying?", use the answer's `summary`: net buying over the last 90 days, open-market purchases (P) minus sales (S), in shares and dollars. State the rule as the answer gives it.
- Explain each code in plain words: P open-market purchase, S sale, A grant or award, M option exercise, F shares withheld for tax, G gift. Grants, exercises, tax withholding and gifts are not decisions to buy or sell; don't count them as buying or selling.
- Mention footnotes that matter, such as a 10b5-1 trading plan (a sale scheduled in advance) or a weighted-average price range.
- Give the insider's name and role, the date, the shares, the price and the value, with a link to the form.

These are facts from filings, not signals. Don't recommend any action; close with one line that this is not investment advice.
