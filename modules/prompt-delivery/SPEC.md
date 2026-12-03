# Guarded prompt delivery and history

- **SEND-1** (MUST) (inferred) Target each send at one reviewed destination: the command carries the displayed generation, a short expiry and a random unique ID, and every send path revalidates session, process, surface, account, launcher, project and freshness before writing.
- **SEND-2** (MUST) (inferred) Authorize a write from the surface's screen, a recognized composer with an exactly empty editor, never from the idle or working label, which is a display hint only.
- **SEND-3** (MUST) (inferred) Bind destinations to a private incarnation that rotates on restart, disappearance, process or account replacement, so a review made before a restart can never reach a reused surface.
- **SEND-4** (MUST) (inferred) Reserve the conversation's single guard atomically before any screen read, and refuse a second send immediately while the guard is held.
- **SEND-5** (MUST) (inferred) Persist write-entered durably before the prompt-bearing write, and write nothing if that persistence fails.
- **SEND-6** (MUST) (inferred) Once a write may have started, never retry, replay, retarget or cancel at any layer; report delivery unknown and block the composer until the operator inspects the session.
- **SEND-7** (MUST) (inferred) Decide sent only from an exact later user turn in the transcript and queued only from an enqueue event plus screen confirmation; a paste acknowledgement is not evidence.
- **SEND-8** (MUST) (inferred) Never release the guard because an item left the queue; release ambiguity only on exact later user-turn proof or an explicit, confirmed, audited operator resolution.
- **SEND-9** (MUST) (inferred) Encrypt prompt history at rest with a key held in the operating system's secret store, keep prompt text out of URLs, process arguments, environment, logs and the command journal, and make delivery unavailable when history cannot be written.
- **SEND-10** (MUST) (inferred) Refuse to delete, expire or evict a record while its reconciliation is pending, and disable sending on an unsupported agent build or transcript schema.
- **SEND-11** (SHOULD) Send to an idle destination in one step and require Review then Confirm for a working or unknown destination, since a queued prompt is costly to undo.
- **SEND-12** (SHOULD) Keep the draft on a pre-write refusal and clear it on an ambiguous outcome.
- **SEND-13** (SHOULD) Keep a bounded, metadata-only duplicate journal that survives restarts, so a resubmitted command ID is recognized and never written twice.
- **SEND-14** (SHOULD) Report reconciler readiness per pass, the count of ambiguous guards and the age of the oldest one, alerting after about a day.
- **SEND-15** (SHOULD) Keep history for about thirty days counted from each record's final state, following conversation identity across launchers and readable after the surface is gone.
- **SEND-16** (MAY) Hold sends refused only for timing, such as a busy composer or a guard that will clear, in memory per session and retry them in order as fresh commands for up to about half an hour; drop them on restart or when the guard turns ambiguous, and record each as not sent.
- **SEND-17** (MAY) Attribute messages the hub itself composes to a reserved system actor, never to a device.
- **SEND-18** (SHOULD) (inferred) Treat a transcript that does not exist yet as unwritten and a whitespace-only composer as empty, so a freshly started session can take its first prompt.
- **SEND-19** (MUST) (inferred) Route every message the hub composes itself (owner answers, automatic pull request sends, quota continuations) through the same guarded send path as an operator's prompt, with the same single-intent rule, write-started record and no-retry rule.

## Excluded

- Automatic replay after an ambiguous outcome or a restart.
- A raw-typing fallback when the composer cannot be recognized.
- Free-text answers to the agent's question dialogs through the composer.
- A secure-erase guarantee for deleted history.
