# Quota observation and account advisor

- **QUOTA-1** (MUST) Show each account's short rolling window and weekly window independently, each with its used percentage, reset time, source and age.
- **QUOTA-2** (MUST) Keep an unknown reading unknown; never show or treat it as zero or unlimited.
- **QUOTA-3** (MUST) Keep a reading older than a freshness threshold of about ten minutes visible as a marked last-known value, and never use it for a recommendation or an automatic decision.
- **QUOTA-4** (MUST) Prefer the agent's own status-line limit readings; use any secondary cached source only as a last-known fallback.
- **QUOTA-5** (MUST) Attribute a reading to an account only after verifying that account's identity, and deduplicate aliases that resolve to the same account.
- **QUOTA-6** (MUST) Recommend an account only from fresh, identity-verified readings, and only among accounts eligible for the project, model and organization, within concurrent-session limits and net of in-flight destination reservations.
- **QUOTA-7** (MUST) Explain every recommendation with a reason code naming the deciding windows and resets, and break ties deterministically.
- **QUOTA-8** (MUST) Never activate paid extra usage or a paid faster mode automatically.
- **QUOTA-9** (SHOULD) Favor capacity that expires soon, so a window about to reset is used before one with a distant reset.
- **QUOTA-10** (SHOULD) Avoid comparing used percentages across different plans as equal amounts of work.
- **QUOTA-11** (SHOULD) Read the eligibility policy from a local file once at startup; an unreadable policy disables recommendations and reports why instead of guessing.
- **QUOTA-12** (MAY) Suggest the paid faster mode when it would help and the account is eligible for it, never enabling it.
- **QUOTA-13** (MUST) (inferred) Show a second coding agent's usage as its own entry wherever account usage is shown, built only from that agent's own verified reading and only for the windows it reports; never treat it as an account, a recommendation or a switch target, and never let it change stale marks or lowest-remaining summaries.
- **QUOTA-14** (MUST) (inferred) Never read an expired usage-limit error or a quota wait whose process has exited as a current limit.
- **QUOTA-15** (MUST) (inferred) After a session stops at a usage limit, send it one fixed continuation message once the reset time has passed plus a short margin, only to the same live process on the same account, only when it is idle with an empty composer and queue and no dialog or question, and only through the guarded send path; take the reset time only from the agent's structured limit record with an explicit time zone, anchored to that record's time, and leave anything unparseable to the operator.
- **QUOTA-16** (SHOULD) (inferred) When a whole account runs out (a structured limit record, or a fresh window at zero with an explicit future reset), remember its verified live sessions at that moment and, after the latest reset, send each one a neutral message that says to continue only if work was paused by the limit; later replies do not drop a session from that set, and each send still needs transcript proof of a completed turn or a limit stop.
- **QUOTA-17** (SHOULD) (inferred) Show for each account how many sessions are connected and how many are working.

## Excluded

- Cloud synchronization of usage data.
- Scraping a provider web page for quota.
