---
name: valuation-from-price
description: Calculate market-based metrics (market cap, P/E, P/S, price to book, enterprise value, dividend yield) for a company from a share price, using the company's SEC figures through the stocks.team connector. Use when the user asks for a company's P/E, market cap or another valuation multiple, or gives a share price and asks what it implies.
---

# Valuation from a share price

stocks.team has no share prices. It calculates market metrics from a price that is passed in, together with the company's SEC figures.

1. **Get a real price.** Use a price the user gave you, or one from a source in this conversation that you may use, such as a quote tool the user connected. You need the latest closing price in US dollars of the exact listing, and that close's trading date. Never guess a price or reuse one from memory; if you have none, ask the user.
2. **Call `calculate_valuation_from_price`** with:
   - `identifier`: the ticker of that exact listing. Share classes are different listings (GOOGL is not GOOG). Use the common stock, never a preferred.
   - `price`: a plain decimal string, such as `"187.42"`.
   - `price_date`: the trading date of that close, as `YYYY-MM-DD`.
3. **Read the warnings first,** then report each metric with its inputs: market cap uses the shares outstanding on the cover page of the latest 10-K or 10-Q (every share class, with its as-of date); P/E uses diluted EPS over the trailing twelve months; enterprise value is market cap plus total debt minus cash and cash equivalents (preferred stock, noncontrolling interests and short-term investments are not included).
4. **Keep empty metrics empty.** A metric that can't be calculated, such as enterprise value when total debt is not served, is an empty cell with its code. Explain the code with `describe_codes`; don't work the number out some other way and present it as stocks.team's.
5. **Name the price and its date** in the answer: the metrics are only as current as that price. Cite the filings the answer lists, and close with one line that this is not investment advice.
