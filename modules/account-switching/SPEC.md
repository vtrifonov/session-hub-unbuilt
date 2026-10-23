# Account switching and quota failover

- **SWITCH-1** (MUST) (inferred) Give every switch one owner: the local slash command, a phone request and automatic failover are all callers into the same durable operation journal, guarded by an exclusive controller lock.
- **SWITCH-2** (MUST) (inferred) Allow at most one live operation per conversation, and refuse a conversation that two sessions claim instead of choosing between them.
- **SWITCH-3** (MUST) (inferred) Run the switch as a phase machine (armed, requested, preflight, stopping, stop-requested, old-exited, starting, verifying, complete, with terminal failed, unknown, cancelled and expired) that never skips a phase, never leaves a terminal phase and never advances because a timeout passed.
- **SWITCH-4** (MUST) (inferred) Run every precondition before stopping anything: destination authentication, shared transcript, supported launch options, working directory, process identity, an empty composer and native queue, no undelivered prompt guard and no competing writer; a refusal before the stop has no side effects.
- **SWITCH-5** (MUST) (inferred) Never start the replacement while any process of the old process group survives.
- **SWITCH-6** (MUST) (inferred) Complete only on fresh proof of the replacement's exact process identity and destination account; a successful spawn is not proof.
- **SWITCH-7** (MUST) (inferred) End in unknown, a terminal phase that needs a human, whenever single-writer ownership can no longer be proven; never retry, cancel or start a second replacement blindly.
- **SWITCH-8** (MUST) (inferred) Allow cancellation only before anything has been stopped.
- **SWITCH-9** (MUST) (inferred) Preserve the conversation, its canonical transcript, the working directory and supported launch options across the switch, and never replay the prompt that hit the limit.
- **SWITCH-10** (MUST) (inferred) Keep automatic failover off by default; trigger it only on a confirmed subscription-limit wait corroborated by a fresh exhausted window, never on generic rate-limit, authentication, network, permission or free-text signals.
- **SWITCH-11** (MUST) (inferred) Claim each quota incident (serving account, generation, window and reset) durably before acting and attempt it at most once, including after a refusal or a restart; when no destination is eligible, leave the session waiting and keep normal waiting notifications.
- **SWITCH-12** (MUST) (inferred) Fail closed when the journal, the failover policy, the incident store or the screen cannot be read; an unreadable screen is never treated as empty.
- **SWITCH-13** (SHOULD) Offer a Now mode that interrupts at once and a Deferred mode that arms, waits for an idle boundary, may send a wrap-up instruction, and expires after a few hours.
- **SWITCH-14** (SHOULD) Let the operator name a destination, which overrides headroom and freshness gates, or ask the advisor, which keeps every gate and re-selects at execution time.
- **SWITCH-15** (SHOULD) Offer a global failover switch and method, with per-session inherit, on and off overrides that follow the global setting immediately when inheriting.
- **SWITCH-16** (SHOULD) Reconcile non-terminal records and live processes after a hub restart before admitting new requests.
- **SWITCH-17** (SHOULD) Allow a deliberate new switch after an unknown outcome only after fresh ownership proof, leaving the historical record unchanged.
- **SWITCH-18** (MAY) Offer opt-in live inference routing that keeps the same process and changes only the serving credentials; entering it costs one restart, it gives up the agent's native remote-control feature, and failover's live method never converts a native session.
- **SWITCH-19** (MAY) Bound the replay cost of a resumed conversation from its recorded usage, using a conservative transcript-size bound for a brand-new session.

## Excluded

- A cancel control on the phone; cancellation stays a local command.
- Credential refresh, and any bypass of authentication, quota enforcement or account permissions.
- Automatic downgrade of the journal format, and deleting the journal as a recovery step.
