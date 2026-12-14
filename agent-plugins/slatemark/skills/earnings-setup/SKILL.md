---
name: earnings-setup
description: 'Looks at a company''s next earnings report: the date and whether it''s confirmed,
  current option prices (the at-the-money straddle) for the expiration that covers it, and
  how the stock moved after past reports where history supports it. Use when the user asks
  about an upcoming earnings report or its expected move. Doesn''t predict the result or suggest
  a trade.'
---

<!-- Generated from marketplace/plugin/commands by scripts/build_plugin_skill.py; do not edit. -->

Use the current request as the workflow input. Ask for any required ticker or trade details it does not provide.

Whatever this review finds, its last line is the decision line given at
the end of these instructions.

Use only tools available on the user's plan. Read saved context before
asking for missing inputs. Name unavailable, stale, partial, or suppressed
evidence and continue independent authorized reads. An auth failure or
missing broker tool does not establish a manual journal workflow. Never
infer data that was not returned. Cite sources, dates, and coverage.
On an authorization or rate-limit failure, stop that affected path; do not
retry or use component calls to bypass the denial or throttle.

Run an Earnings Setup on the current request using the connected Slatemark tools.
Read the event date and whether its timing is estimated. For relevant
expirations, use `analyze_option_chain` for ATM straddle marks, IV term
structure, and skew; apply `get_rule("options-liquidity-gates")` to quoted
contracts. State the expiration and timestamp of each comparison.

The straddle premium/underlying is a move proxy for that expiration,
not a one-sigma range, success probability, or isolated earnings-day move.
The current chain does not provide historical IV rank, percentile, or
prior event-implied moves. Cite those only from a separate historical
options source. Dated underlying history can establish past price
reactions, but cannot reconstruct past option premiums.

Explain what the evidence supports, competing explanations, and missing
comparisons. Do not infer a premium-buying or selling advantage from IV
alone, predict the print, or instruct an order.

End your answer with this line, worded exactly, even when a read failed or
you decline to say what to do. Use it in place of any other not-advice
wording:
*Not investment advice. This is research for you to weigh, and every trading decision is yours.*
