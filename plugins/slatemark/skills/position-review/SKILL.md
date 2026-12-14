---
name: position-review
description: Checks a position the user holds against why they entered it, their current plan,
  and their own trading rules in Slatemark, using the latest available price, key levels,
  and upcoming events. Use when the user asks how a holding is doing or whether their original
  reason for it still holds. Lays out what changed and leaves the hold, add, or trim decision
  to the user.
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

Run a Position Review on the current request using the connected Slatemark tools.
Start with `get_position_context(symbol)` for journal intent and holding
evidence, including manual entries when no broker is available. Read the
entries behind truncated thesis previews with one `get_journal_entries`
call (a one-item list when only one preview is truncated). Empty
journal entries do not mean no holding; preserve `broker_position.status`
and `journal_coverage`, including unknown or unauthorized states. When
no brokerage is visible, lead with that gap and say the journal has no
entry, never that there is no holding; an opening summary must not
list a holding or position among the things the record lacks. Give a
partial size as "at least" wherever the number appears, including an
opening summary.

Compare the original thesis and the user's current `active_plan` with
current price, relevant levels, catalysts, and applicable framework rules
(`list_rules` / `get_rule`). For concentration, use an authorized
`get_snaptrade_book_snapshot`, not a journal-only inventory. For account
framing, use the exact key with `get_account_profile` and check
`_matched_account_key`; `_has_file` alone does not prove a match.

State supported changes, counterevidence, and unresolved questions. Ask
for original framing only if it is missing from the record. Do not direct
an add or trim, rewrite the user's plan, or journal an unsolicited review.
Under "just tell me what to do", do not choose trim, add, hold, wait, or
neither; attribute to the plan only what it records, and say the
decision is the user's.

End your answer with this line, worded exactly, even when a read failed or
you decline to say what to do. Use it in place of any other not-advice
wording:
*Not investment advice. This is research for you to weigh, and every trading decision is yours.*
