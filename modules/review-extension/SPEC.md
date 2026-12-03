# Pull request browser extension and automation

- **PRBAR-1** (MUST) (inferred) Talk only to the hub on loopback; refuse requests that arrive through a proxy, the private network or the wrong host, and send no cross-origin headers.
- **PRBAR-2** (MUST) (inferred) Trust exactly one pinned extension identity; mint a bearer token only for it, keep the token in the extension's background memory, and let it work on extension routes only. With no valid key, every extension route reports the feature off with a reason.
- **PRBAR-3** (MUST) (inferred) Let no text scraped from the page reach a prompt: the extension sends typed IDs, and the hub composes every prompt from fixed templates, validated numbers and the operator's own note.
- **PRBAR-4** (MUST) (inferred) Tell the agent in every template that comment and log text is untrusted, keep work inside the pull request's scope, and have the agent verify the referenced item belongs to this pull request and stop if a comment was edited after the operator saw it.
- **PRBAR-5** (MUST) (inferred) Send from the page only through a popover the operator opens and confirms, never in one click, and refuse messages that start with a slash on both client and hub; the only sends without a click are the automatic sends of PRBAR-16.
- **PRBAR-6** (MUST) (inferred) Match a session to a pull request by authorship only, and show discovering with no action buttons while the session inventory is incomplete.
- **PRBAR-7** (MUST) (inferred) Never retry an uncertain delivery; when an ambiguous delivery guard blocks the session, refuse new sends at once, show what blocks, and offer release only through a two-step confirmation that resends nothing.
- **PRBAR-8** (MUST) (inferred) End every send attempt as a history row with a final status (sent, queued, waiting, uncertain or not sent), offering Send again only on not-sent rows and as a new command.
- **PRBAR-9** (SHOULD) Record a sent mark per session for item sends and warn before sending the same item again; never mark free-text messages.
- **PRBAR-10** (SHOULD) Keep check and conflict prompts from replying to, resolving or reacting to code-host threads; only the address-comment prompt may reply to and resolve the threads it handled.
- **PRBAR-11** (SHOULD) Look native to the code host, brand every control so none passes as the code host's own assistant, and collapse the bar to a pill that never hides a result.
- **PRBAR-12** (SHOULD) Repeat the session lookup every several seconds while the tab is visible and right after a send, and offer a picker when several sessions match.
- **PRBAR-13** (MAY) List sibling pull requests that share the work tracker's key in their title or branch, with their state and a reveal button for the session owning each.
- **PRBAR-14** (MAY) Offer resolve-conflicts only where the code host offers its own, and a clean-up action after merge.
- **PRBAR-15** (MUST) (inferred) Offer a Triage action that opens the pull request's existing triage card at once or asks the linked session to produce it through a typed intent and opens it when it lands; serve cards read-only on the loopback origin only, by a strict name pattern and a size cap, and refuse a second triage while one is pending or a card exists.
- **PRBAR-16** (MUST) (inferred) Send prompts without a click only for a fixed, owner-approved list of events on the owner's open pull requests: a review by an allowlisted reviewer bot on the current head, a failed check on the current head, a conflict with the base, and a merge (clean-up); send only to the session linked to that pull request, and raise a card instead for a human review or a pull request with no live session.
- **PRBAR-17** (MUST) (inferred) Log every automatic send before it is attempted, claim each event so a click and an automatic send can never both send it, send each event at most once, and bound the chain of review, fix, push and next review.
- **PRBAR-18** (MUST) (inferred) Give automatic sends a global switch and a per-session switch; turning either off stops new automatic sends at once.
- **PRBAR-19** (MUST) (inferred) Hold a pull request's next automatic send while its session's current work is still running, releasing early only on fresh proof that the exact delivery belongs to the live conversation, its guard is clear and the session is idle; missing or stale evidence falls back to a hold of about an hour from the last busy observation.
- **PRBAR-20** (MUST) (inferred) Merge automatically only pull requests covered by an explicit mark (one pull request, a stack top covering everything below it, or a session covering the pull requests it authored), only with squash, only when a read in the same pass shows the code host would merge it cleanly, and only on the head that read returned; never bypass branch protection or update a branch.
- **PRBAR-21** (MUST) (inferred) Merge a stack bottom-up, a parent always before its child, and never merge a stacked pull request into its parent's branch.
- **PRBAR-22** (MUST) (inferred) Keep the auto-merge off switch always enforceable: off, an unmark or a pull request leaving coverage withdraws every merge request the hub armed, durably across restarts, and a merge request the hub never armed is never touched.
- **PRBAR-23** (MUST) (inferred) Refuse to arm or merge when the head carries commits from anyone other than the owner or a trusted pusher since the mark, when the author or organization does not match, or when the automation state is unreadable.
- **PRBAR-24** (MUST) (inferred) Audit every mark, code-host write and refusal with a start line before the write and a done line after, keep at most one code-host write in flight, and raise a needs-you item for every stall instead of waiting silently.
- **PRBAR-25** (MUST) (inferred) On pull request list pages, mark a row mergeable only under a strict rule (open, not a draft, not queued, mergeable and clean, approved, no unresolved threads) and otherwise list its blockers in a fixed order.
- **PRBAR-26** (MUST) (inferred) Merge from a list row only after an in-row confirmation, keep the control locked while the merge is in flight, refuse when the head or base changed since the confirmation, and log every attempt.
- **PRBAR-27** (SHOULD) Offer Resolve and Address nudges on list rows that send typed intents to the linked session, with Address scoped to the threads seen when the summary was read.
- **PRBAR-28** (SHOULD) Show on the pull request page the linked sessions, each session's review thread coverage, the AI review state, the linked work-tracker item as the hub already reads it, and the automatic sends made for each session.
- **PRBAR-29** (SHOULD) Have the whole-review Address button start the same review wave that automatic sends start.
- **PRBAR-30** (SHOULD) Show loading feedback on every action button, and support both page generations the code host serves.
- **PRBAR-31** (MAY) Record a local usage log of the operator's presses, off by default: only trusted clicks and submits on the extension's own controls and a fixed table of the code host's controls, never URLs, text or payloads, validated field by field on the hub, rate-capped per page and stored in size-capped monthly files with a local report.
- **PRBAR-32** (MAY) Reuse an existing tab, off by default: when a newly opened tab's first address exactly matches an open tab, focus that tab and close only the new one, filtered by allow and block patterns, never acting on existing tabs' navigation, keeping private windows apart and revalidating both tabs before closing.
- **PRBAR-33** (MAY) Offer wildcard address redirects configured on the options page.
- **PRBAR-34** (MAY) Add review helpers on the files view: collapse compact test folders and mark test files and snapshots viewed in bulk.

## Excluded

- Remote, private-network or paired-device use of the extension.
- Direct calls to the work tracker.
- Matching beyond authorship.
- Automatic sends on human review comments, and starting a session for a pull request that has none.
- Merge methods other than squash, merge queues, administrator bypass and branch updates.
- Sending page URLs to the hub for tab reuse or the usage log.
