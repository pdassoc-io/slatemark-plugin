# Slatemark OpenAI plugin

**Check your risk before you take the trade.**

This plugin connects your AI client to Slatemark: the remote MCP server for
delayed market data, technical calculations, SEC filings, and macroeconomic
research, plus bundled analyst and workflow skills. Your private journal and
framework rules are optional context. Slatemark supplies factual tool results;
your AI client creates the response.

## Start here

Use the first Free research workflow at
<https://slatemark.ai/first-workflow>:

> What is AAPL's latest available price, and how much has it been moving
> each day?

It needs no journal entry, brokerage link, paid plan, or provider key. It does
require an authenticated, available Free connection, sufficient daily history,
and an available market-data source. Missing values or source failures remain
missing. For other research or recorded-trade tasks, use a focused skill:

- `$catalyst-map` for dated events around a name.
- `$regime-check` for the cross-asset backdrop. **Plus.**
- `$pre-trade-brief` for a ticker and horizon.
- `$trade-plan` to record a planned trade in your own words.
- `$position-review` for a position you already hold. **Plus.**
- `$relative-strength-read` to compare a stock with a peer you name. **Plus.**
- `$earnings-setup` for the next earnings event. **Plus.**
- `$post-mortem` for a trade you closed.

Each workflow uses only the data available on the user's plan, names any
unavailable section, and continues with the evidence it can retrieve. The
broader `$analytical-framework` skill provides optional methodology alongside
these focused workflows. Its generated frontmatter carries the published skill
version and content hash.

## Connection and plans

The plugin connects to `https://slatemark.ai/mcp` with OAuth. There are no
static credentials in the package. A Slatemark account is required. Free
includes one constrained MCP connection. Plus adds deeper research (option
chains, cross-symbol comparisons, and insider and institutional filings),
current brokerage Account Data, available past booked activity imported into
the trade journal, newly available booked activity imported periodically,
short interest history from FINRA, additional active AI-client connections,
and a higher fair-use limit.

## Boundaries

Brokerage, order, trading, and funds access is read-only. Slatemark never
places, modifies, or cancels an order; every trading decision is yours.
User-directed journal writes change only your Slatemark records; the Plus
booked-activity imports described above add brokerage activity to your trade
journal. Nothing here is personalized investment advice, and Slatemark is not
a registered investment adviser, broker-dealer, or fiduciary.

Market data is approximately 15 minutes delayed and labeled with its
freshness. Brokerage connections provide Account Data, not market data.
Option-chain snapshots are delayed, available only where listed, and use
indicative, non-executable marks. Their Greeks are model estimates computed
from the snapshot's implied volatility, not exchange values.

## Distribution status

This package is distributed through the public
`pdassoc-io/slatemark-plugin` git marketplace for Codex. Slatemark also
submits it to OpenAI's plugin directory, where ChatGPT and Codex users can
install it only after OpenAI approves it and Slatemark publishes it. Git
availability is not an OpenAI directory listing. The #202
combined-service gate is complete; the package must continue to preserve the
reviewed read-only, no-embedded-inference product shape.

## License / use

© 2026 PD&A LLC. This package is published solely for use with the
hosted Slatemark service. It is not open-source software. You may download,
install, and privately modify this package to connect to your Slatemark
account, but you may not redistribute it. See the LICENSE file for full usage
rights and disclaimers.
