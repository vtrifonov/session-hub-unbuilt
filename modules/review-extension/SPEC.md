# Pull request browser extension

- **PRBAR-1** (MUST) (inferred) Talk only to the hub on loopback; refuse requests that arrive through a proxy, the private network or the wrong host, and send no cross-origin headers.
- **PRBAR-2** (MUST) (inferred) Trust exactly one pinned extension identity; mint a bearer token only for it, keep the token in the extension's background memory, and let it work on extension routes only. With no valid key, every extension route reports the feature off with a reason.
- **PRBAR-3** (MUST) (inferred) Let no text scraped from the page reach a prompt: the extension sends typed IDs, and the hub composes every prompt from fixed templates, validated numbers and the operator's own note.
- **PRBAR-4** (MUST) (inferred) Tell the agent in every template that comment and log text is untrusted, keep work inside the pull request's scope, and have the agent verify the referenced item belongs to this pull request and stop if a comment was edited after the operator saw it.
- **PRBAR-5** (MUST) (inferred) Send only through a popover the operator opens and confirms, never in one click, and refuse messages that start with a slash on both client and hub.
- **PRBAR-6** (MUST) (inferred) Match a session to a pull request by authorship only, and show discovering with no action buttons while the session inventory is incomplete.
- **PRBAR-7** (MUST) (inferred) Never retry an uncertain delivery; when an ambiguous delivery guard blocks the session, refuse new sends at once, show what blocks, and offer release only through a two-step confirmation that resends nothing.
- **PRBAR-8** (MUST) (inferred) End every send attempt as a history row with a final status (sent, queued, waiting, uncertain or not sent), offering Send again only on not-sent rows and as a new command.
- **PRBAR-9** (SHOULD) Record a sent mark per session for item sends and warn before sending the same item again; never mark free-text messages.
- **PRBAR-10** (SHOULD) Keep check and conflict prompts from replying to, resolving or reacting to code-host threads; only the address-comment prompt may reply to and resolve the threads it handled.
- **PRBAR-11** (SHOULD) Look native to the code host, brand every control so none passes as the code host's own assistant, and collapse the bar to a pill that never hides a result.
- **PRBAR-12** (SHOULD) Repeat the session lookup every several seconds while the tab is visible and right after a send, and offer a picker when several sessions match.
- **PRBAR-13** (MAY) List sibling pull requests that share the work tracker's key in their title or branch, with their state and a reveal button for the session owning each.
- **PRBAR-14** (MAY) Offer resolve-conflicts only where the code host offers its own, and a clean-up action after merge.

## Excluded

- Remote, private-network or paired-device use of the extension.
- Direct calls to the work tracker.
- Matching beyond authorship.
