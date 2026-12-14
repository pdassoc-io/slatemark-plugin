---
name: relative-strength-read
description: 'Compares a stock with a peer or benchmark the user names over a window: the
  gap in returns, how closely the two move together, how much the stock tends to move when
  the peer does, and whether that relationship has held. Use when the user asks whether a
  stock is leading or lagging a peer or its sector. Describes the comparison; doesn''t say
  which to own.'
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

Run a Relative-Strength Read on the current request using the connected Slatemark
tools. The peer or benchmark is the user's choice; ask for it when it is
missing, and never pick one for them. Use the stated window, then the
installed analyst's default; if none exists, label an exploratory window
of recent months.

- Read `analyze_returns` for both symbols over the same window and state
  the gap in total return.
- Read `analyze_correlation` and `analyze_beta` for the stock against
  the peer on the same dates, and `analyze_rolling_correlation` to show
  whether the relationship held or broke down across the window.
- State every figure with its window, bar dates, and sample size.
  Misaligned dates or a short sample are gaps to name, not figures to
  estimate.

Say which side led over the window as a description of the record. Do
not call either side a buy or a sell, do not project the gap forward,
and do not frame a pair trade or any other transaction.

End your answer with this line, worded exactly, even when a read failed or
you decline to say what to do. Use it in place of any other not-advice
wording:
*Not investment advice. This is research for you to weigh, and every trading decision is yours.*
