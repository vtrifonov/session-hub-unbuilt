# Design

Five surfaces share one hub API: a phone-first web dashboard, a web terminal, a desktop menu bar client, a native phone app, and a browser extension on pull request pages. No images are included; the descriptions are enough to build from. Diagrams of how the parts connect are in [architecture.md](architecture.md).

Every surface shows unknown, stale and refused states in words, never as zero, empty or silence.

## Web dashboard

- **Pairing.** Purpose: connect a new browser. Elements: device name, challenge entry. States: invalid or expired challenge, rate-limited.
- **Header.** Purpose: overall health. Elements: connection badge, global status, refresh, sign out. States: hub unreachable, signed out after revocation.
- **Account tiles.** Purpose: quota at a glance. Elements: both windows per account with percentage, reset countdown, source and age. States: stale (amber, last-known), unknown, no accounts observed yet.
- **Advisor card.** Purpose: which account to use next. Elements: recommended account, reason, reading age, ineligible accounts with reason codes. States: unsupported policy, no eligible account.
- **Settings.** Purpose: push and failover. Elements: subscribe, unsubscribe, send test, global failover switch and method. States: push unavailable outside the installed app, permission denied.
- **Session list.** Purpose: which sessions need you. Elements: header counts of total, waiting and unresolved; rows with state, account, workspace, subagent chips; compact switch control. States: no open sessions, nothing verified yet, synthetic-fixture banner, stale inventory.
- **Session detail.** Purpose: read and act on one session. Elements: reveal, open terminal, rename, switch controls with phase, conversation with collapsed tools and a new-activity jump, dialog card, composer naming its destination with review and confirm, sent-from-hub history. States: loading conversation, no turns yet, unsupported transcript, delivery uncertain hold, dialog changed, session ended.

## Web terminal

- **Terminal overview.** Purpose: pick a terminal. Elements: tabs grouped by workspace with state and verified account, new shell. States: no open terminals, no workspaces, loading.
- **Live terminal.** Purpose: drive one terminal. Elements: screen, collapsible panel, Fit phone, wrap, live or history view, text size, Latest, key bar and composer, copy, rename. States: history capped notice, no verified transcript (live only), input refused with reason, input paused after an uncertain write with a resume control, terminal closed.
- **Dialogs.** Copy snapshot (frozen, explicit copy) and new terminal (workspace picker).

## Desktop menu bar

- **Icon.** Waiting count badge, stale dot, dimmed when the hub is down, a distinct mark for an unreadable reply.
- **Sessions tab.** A waiting-on-you section, then workspace groups; truncated with an and-more line.
- **Usage tab.** Bars with countdowns, stale tags, advisor mark.
- **Pull requests tab.** Summary counts, repository groups of collapsible rows, linked sessions. States: loading, none open, no linked session, error with last list, hub too old.
- **Footer and settings.** Health line, open dashboard, restart hub, quit; alert switch, activity status, permission or setup error. States: hub not running, version mismatch, restart failed.

## Native phone app

- **Sessions.** Waiting and needs-attention first; last-updated time when offline.
- **Session detail.** Transcript, composer with a review-for-queue sheet, dialog cards, sent history, open terminal. States: session ended, updating after a warm return.
- **Terminals.** Workspace-grouped list with attention dots and new shell; live view with conversation, terminal and grid modes, Fit phone, text size. States: updates held, input uncertain, terminal closed.
- **Pull requests.** Needs-you badge, closed drill-down. States: code-host tool missing, sign-in expired, rate limited, no answer.
- **Settings.** Hub origin, send test, build and last banner outcome, registration status.
- **Global errors.** Trust profile missing, phone not verified, unreachable, sign-in failed.
- **Banners.** Generic or rich text; expanded answer buttons behind a biometric check.

## Browser extension

- **Bottom bar.** States: loading, unreachable with retry, not trusted, feature off, hub error, discovering, no session, one or several sessions, cannot send with reason, result after send, blocked by guard. Collapses to a pill that mirrors the state.
- **Item buttons.** Address comment, fix check, resolve conflicts, clean up after merge; a green mark when already sent to this session.
- **Send popover.** Context line, summary, optional note, show full prompt, error banner, Send or Send again.
- **Message dialog.** Free-text message, guard warning with two-step release, send history with status chips.
- **Related menu.** Sibling pull requests by tracker key, shown only when it has items.
- **Options page.** Hub port, identity display, troubleshooting, tab reuse switch with allow and block patterns, address redirects, usage log switch with the list of what it records.
- **Triage button.** Opens the card tab or shows producing with a time limit. States: no linked session, pending, card ready, failed.
- **Automation controls.** Per-session automatic-send switch, auto-merge switch for the pull request or the stack, a needs line naming what auto-merge waits on, and automatic sends listed on each session row. States: off globally, refused with reason, waiting for the agent.
- **Linked panel.** Linked sessions with their review thread coverage, the AI review state and the linked work-tracker item.
- **List page rows.** Mergeable mark or ordered blockers, Resolve and Address nudges, Merge with an in-row confirmation. States: queued, closed or merged (nothing shown), merging, refused with reason, held after merge.

## Owner questions

- **Web questions page and section.** Sections stopped on you, holding up work, answered and session ended, a done view, and an open-count chip in the header and the tab icon. A card shows question, why, evidence with sources, options with effects and the recommendation, a custom answer row, what is blocked and what continues, the session line, an optional diagram and a collapsed transcript tail. Actions: send, Ask back, Change answer, Take back, Send again, Dismiss with a confirmation. States: delivered, waiting with the reason, uncertain, stale card reloaded, queue full, feature off.
- **Menu bar Questions tab.** Rows with question, session, age and state, the on/off switch, and the same answer view without the transcript tail; points to the web page for diagrams.
- **Phone Questions tab.** Second tab with an open-count badge, the web page's sections and full answer parity.
- **Settings.** An owner questions on/off switch on the web page.

## Heavy jobs

- **Dashboard strip.** Slots in use of the limit, waiting count and load; busy and hot states; off and hidden states.
- **Session badge.** Holding a slot with label and age, or queued with position.
- **Menu bar Heavy Jobs tab.** Running jobs, waiting jobs with their mode, recent give-ups and the last load escape, the limit switch with an enable confirmation; a click reveals the job's session.
- **Card.** Long holder or gave up, with a stop action that needs phone approval.

## Additions to other surfaces

- **Usage.** A separate entry for the second coding agent with its own windows, greyed when signed out; connected and working counts per account.
- **Menu bar settings.** Global switches for automatic sends (with a note on what they send) and for auto-merge.
- **Phone automation.** A per-session automation menu with automatic-send and auto-merge switches, a whole-stack switch, needs chips and stacked pull request groups; a terminal button on pull request rows.
- **Phone settings.** Local-network enrollment by pasted payload with a fingerprint to compare; the failing local-network step named.
