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

## Excluded

- Cloud synchronization of usage data.
- Scraping a provider web page for quota.
