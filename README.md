# stocks.team SEC evidence for Claude

Company financials from SEC filings, with every figure linked to the filing it came from. This plugin connects Claude to the [stocks.team](https://stocks.team) hosted MCP server and adds skills that teach Claude to use it well: pick the cheapest call, read the compact answers, cite the filing behind each number, and explain a missing value instead of guessing one.

It works in Claude on the web, desktop and mobile, in Cowork, and in Claude Code.

## What you can ask

- "How is Apple doing?" Revenue, net income, free cash flow, cash and growth for the latest fiscal year, quarter and trailing twelve months.
- "Compare the operating margins of Microsoft, Alphabet and Amazon." A side-by-side table with each company's period and source.
- "Show me Nvidia's revenue and gross profit for the last 8 quarters." Statement line items by period.
- "What did Tesla file in its 8-Ks this month?" and "Are insiders buying at JPMorgan?" Events from 8-K and 6-K reports, and insider trades from Forms 3, 4 and 5.
- "Apple closed at 187.42 yesterday. What's its P/E?" Market cap, P/E, P/S, price to book, enterprise value and dividend yield from a price you supply. stocks.team has no share prices of its own.

## What's inside

| Part | What it does |
| --- | --- |
| Connector `stocks-team` | The stocks.team hosted MCP server at `https://stocks.team/mcp/remote`. Its tools only read data. |
| Skill `sec-financial-answers` | Financial figures with the filing behind each one, from the cheapest call that answers. |
| Skill `compare-companies` | Peer tables with periods lined up across different fiscal years. |
| Skill `sec-events-and-insiders` | Recent 8-K and 6-K events and insider trades, quoted as filed. |
| Skill `valuation-from-price` | Valuation multiples from a share price you supply. |

The plugin contains no code. It holds instructions for Claude and the address of the server.

## Set it up

You need a stocks.team account with a paid plan (Plus, Pro or Ultra; see [pricing](https://stocks.team/pricing)). There is no free tier.

**On claude.ai, in the Claude apps and in Cowork:** add the plugin under **Customize > Plugins**. Then open the plugin's **Connectors** tab, connect stocks.team, sign in to your stocks.team account and approve the connection. If you already added the stocks.team connector from the directory, it is the same server, so you see one set of tools.

**In Claude Code:**

```bash
claude plugin marketplace add SoloInvesting/stocks-team-plugin
claude plugin install stocks-team@stocks-team
```

Then run `/mcp` in a session, select `stocks-team` and sign in. The connection uses OAuth: you never paste an API key, and you can disconnect it at any time from the stocks.team dashboard.

## Data it sends

When Claude calls a stocks.team tool, the tool's arguments go over HTTPS to `https://stocks.team/mcp/remote` under your stocks.team account: a ticker or CIK, the figures, periods, dates or filters requested, and, for valuation, the share price and date you supply. Nothing goes anywhere else, and the plugin itself stores nothing. Each call counts against your plan's request quota, and stocks.team keeps usage records as its [Privacy Policy](https://stocks.team/privacy) describes.

## Data notice

stocks.team publishes figures as companies filed them with the SEC, and calculations from them, for your own analysis. Any figure can carry an error from the source, the mapping or a calculation, and a value that the filing doesn't prove is withheld. Check the cited filing before relying on a figure. Nothing here is investment advice or a recommendation to buy, sell or hold any security.

## Links

- [Integration guide](https://stocks.team/mcp)
- [Documentation](https://stocks.team/docs)
- [Terms of Use](https://stocks.team/terms) and [Privacy Policy](https://stocks.team/privacy)
- [Contact and support](https://stocks.team/contact)

## License

The files in this repository are under the MIT License (see `LICENSE`). Use of the stocks.team service and its data is governed by the stocks.team [Terms of Use](https://stocks.team/terms).
