---
name: catalyst-map
description: 'Lists upcoming dated events for a ticker or the market over a chosen window:
  earnings, company events, economic releases, and Fed meetings, each with its source and
  whether the date is confirmed or estimated. Use when the user asks what''s coming up or
  what events fall before a date. Flags gaps rather than claiming the list is complete.'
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

Run a Catalyst Map on the current request using the connected Slatemark tools.
Use the stated or saved window, then the installed analyst's default;
if none exists, label an exploratory swing window. Map available earnings,
guidance/product events, and relevant macro or FOMC releases, with source,
date, timezone, and estimated status. Do not claim exhaustive coverage.

Use `get_upcoming_events` for documentary calendar rows, inspecting
`enabled`, `coverage`, and `book_events_suppressed`. Its window includes
today plus `days`. Bound `get_high_impact_calendar` with `realtime_start`
and `realtime_end` to the requested dates.

If current options are relevant, state the expiration for each ATM
straddle/move proxy. A chain prices an expiration containing potentially
several events; do not assign its whole premium to each calendar event or
label the proxy a one-sigma forecast. No options source means no implied
move figure. Present dated facts and uncertainty, never trading direction.

End your answer with this line, worded exactly, even when a read failed or
you decline to say what to do. Use it in place of any other not-advice
wording:
*Not investment advice. This is research for you to weigh, and every trading decision is yours.*
