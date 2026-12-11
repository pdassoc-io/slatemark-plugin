# Slatemark plugin marketplace

**Check your risk before you take the trade.**

This public repository distributes Slatemark packages for supported Claude and
Codex clients. Both connect to the same OAuth-protected Slatemark MCP server
for delayed market data, technical calculations, SEC filings, and
macroeconomic research. Your private journal and the bundled methodology are
optional context. Slatemark supplies factual tool results; your AI client
creates each response.

Git marketplace availability is not a Claude or OpenAI directory listing. The
Claude provider plugin is not listed: at the 2026-10-01 developer-portal
readback its submission needed changes, and no public plugin listing URL has
been recorded. Claude's published connector-only listing remains separate. The
native OpenAI package is listed separately in
[OpenAI's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6ac2beb77334819185aecf580c3eebab).
OpenAI reviews each uploaded version before the listing shows it, so the
listing can show an earlier version than this repository.

## Install for Claude

Use the public Git marketplace for the full bundle while the Claude provider
plugin is not listed. Do not invent a provider-plugin deep
link. For connector-only setup, open the accepted
[Slatemark connector listing](https://claude.ai/directory/slatemark),
choose **Add** or **Connect**, and approve the sign-in. The connector does
not require this plugin or the skill.

**Claude Code:**

```text
claude plugin marketplace add pdassoc-io/slatemark-plugin
claude plugin install slatemark@slatemark-plugin
```

**Claude Desktop / claude.ai:** open **Customize → Plugins**, choose
**Add → Add marketplace**, then **Add from a repository**, and enter
`https://github.com/pdassoc-io/slatemark-plugin`. Then add **Slatemark** from
that marketplace. Adding the plugin does not sign you in: open its
**Connectors** tab, add or connect Slatemark there, and approve the sign-in.

The Claude package includes the connector, the `analytical-framework` skill,
and eight workflow commands. Claude Code and Cowork run them as typed
`/slatemark:*` commands; in Claude chat each loads as a skill. See
[`plugin/README.md`](plugin/README.md).

**Update an existing Claude Desktop / claude.ai install:** open
**Customize → Plugins** and select **Check for updates** on the marketplace
you added. You can also turn on **Sync automatically** for it.

**Update an existing Claude Code install:**

```text
claude plugin marketplace update slatemark-plugin
claude plugin update slatemark@slatemark-plugin
claude plugin list
```

A local Claude Code `2.1.178` check on 2026-09-29 moved the installed plugin
from `0.4.1` to `0.4.2` through this manual path. A fresh `plugin list` process
confirmed `0.4.2`; restart an already running session to use it. This
check leaves later-release `autoUpdate` and the shared claude.ai, Desktop,
and mobile install record unverified.

In a Claude Code terminal session, you can instead have Claude Code update
the plugin by itself: run `/plugin`, open the **Marketplaces** tab, select
`slatemark-plugin`, and turn on auto-update.

## Install for Codex

```text
codex plugin marketplace add pdassoc-io/slatemark-plugin
codex plugin add slatemark@slatemark-codex-plugin
```

Start a new Codex task after installation and authenticate when prompted. The
native package includes the connector, the `analytical-framework` skill, and
eight focused workflow skills. See
[`plugins/slatemark/README.md`](plugins/slatemark/README.md).

**Refresh an existing Codex install:**

```text
codex plugin marketplace upgrade slatemark-codex-plugin
codex plugin add slatemark@slatemark-codex-plugin
codex plugin list
```

On 2026-09-29, a local Codex CLI `0.158.0-alpha.2.1` marketplace upgrade and
plugin add installed the published `0.2.1` package. A fresh list showed it
enabled. This manual update does not verify a later automatic update or an
authenticated Slatemark workflow. Start a new Codex task to load a refreshed
package.

Neither git install is an OpenAI directory listing. Slatemark submits the
native package to OpenAI's plugin directory separately, as a ZIP, and that
listing is linked above.

## Connection and plans

The packages connect to `https://slatemark.ai/mcp` with OAuth. There is no
token to paste. A Slatemark account is required. Free includes one constrained
AI-client connection. Plus adds deeper research (option chains, cross-symbol
comparisons, and insider and institutional filings), current brokerage Account
Data, available past booked activity imported into the trade journal, newly
available booked activity imported periodically, short interest history from
FINRA, additional active AI-client connections, and a higher fair-use limit.
Sign up at <https://slatemark.ai>.

After installation, start with this Free research workflow in a supported
client. Copy the full question from <https://slatemark.ai/first-workflow>:

> What is AAPL's latest available price, and how much has it been moving
> each day?

It needs no journal entry, brokerage link, paid plan, or provider key. It does
require an authenticated, available Free connection, sufficient daily history,
and an available market-data source. Report missing values or source failures
as missing; do not invent a result.

## What this is and isn't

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

## License / use

© 2026 PD&A LLC. These plugins are published for use with the hosted
Slatemark service. The bundled methodology and workflow content is not
released under an open-source redistribution license. The Slatemark server
code is not distributed here.

> Maintainers: this repository is **generated** from the private
> `pdassoc-io/slatemark` sources under `marketplace/` and
> `codex-marketplace/`, with the bundled skills rendered at publish time
> from `skills/analytical-framework/` and the Claude commands. Do not
> hand-edit it; edit the sources and run
> `scripts/publish_plugin_marketplace.sh`.
