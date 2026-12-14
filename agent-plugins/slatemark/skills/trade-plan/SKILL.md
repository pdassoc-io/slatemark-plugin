---
name: trade-plan
description: 'Puts a trade the user is planning on record before they place it: their entry,
  stop, size and reason, with the stop measured against the stock''s normal daily range and
  the share count worked out from the dollar risk they state. Use when the user wants to write
  down a planned trade or re-check saved plans. Doesn''t choose the entry, stop or size, write
  the reason, or tell them to trade.'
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

Run a Trade Plan for the current request using the connected Slatemark tools.
Read `list_journal_entries` first. If a planned entry for the symbol
exists, show it and ask whether to re-check it or record a new plan;
never create a second record for the same plan.

The entry price, stop price, dollar risk, horizon, and reason are the
user's. Ask for any that are missing. Never propose a value for them,
and never write, complete, or reword the reason.

- Measure the stop against the stock's normal daily range: the average
  true range from `run_technical_analysis` on daily bars from
  `get_price_history`. State the stop's distance from the entry in
  dollars, in percent, and in multiples of that range, with the bars'
  dates. Name a short or stale sample as a gap.
- Work out the share count as the stated dollar risk divided by the
  entry-to-stop distance, rounded down, and show the arithmetic.
- These are measurements of the user's own numbers. Do not call a stop
  too tight or too wide or a size too large or too small, and do not
  suggest other values.

Then show the plan exactly as it will be saved: symbol, side, entry,
stop, quantity, horizon, dollar risk, and the reason in the user's
words. Preflight with `validate_journal_entry`. Save only on a clear yes
in this conversation, with `record_journal_entry(status="planned", ...)`,
passing the user's reason verbatim as `thesis` and their stop and risk
as `stop_price` and `planned_risk`. On no, or no answer, save nothing.

To re-check saved plans, read each planned entry and state, with dates,
how far the latest available price is from its entry and how many
multiples of the current average true range separate it from its stop.
Report changes as facts; do not revise the plan for the user.

A saved plan is a journal record, not an order. Never place, stage, or
suggest an order, and never prompt the user to trade.

End your answer with this line, worded exactly, even when a read failed or
you decline to say what to do. Use it in place of any other not-advice
wording:
*Not investment advice. This is research for you to weigh, and every trading decision is yours.*
