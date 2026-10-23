# Substitution: quota source

## What the original used

Two sources. The primary one is the coding agent's status-line hook, which receives the native rate-limit readings for the running account on every turn and writes a sanitized observation the hub reads. The fallback is a sanitized cache kept by a third-party account-switching tool, used only as a last-known value.

## What any replacement must provide

- For each account: the used percentage and reset time of each limit window, with the time the reading was taken.
- The account the reading belongs to, verifiable against the identity the session hooks report.
- No credentials, tokens or raw provider responses in what the hub stores.

## Known alternatives

A provider usage API, if the provider offers one per account; the agent's own usage command, parsed from a bounded read; or any local cache that records the same fields with a timestamp.

## How to tell the replacement is right

Run a session until its short window rises by a few percent. The hub shows the new value within one poll, with its age, under the right account; stop the source and the value turns amber as last-known after the freshness threshold, and the advisor stops recommending from it.
