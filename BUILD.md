# Build order

Milestone 1 is the thinnest slice you can see run. Later milestones follow dependency order; reorder them if your environment makes another order easier.

## Milestone 1: Read-only inventory on loopback

Covers: SESS-1, SESS-2, SESS-3, SESS-4, SESS-5, ACCESS-1, ACCESS-4, INV-1 (SESS, ACCESS)

Done when: with two agent sessions open in two workspaces, a browser on the same computer shows both, each with its conversation and account taken from hook observations, and a session without a hook observation shows its account as unverified.

Effort: M

## Milestone 2: Pairing and sessions

Covers: ACCESS-2, ACCESS-3, ACCESS-5, ACCESS-11, ACCESS-12, ACCESS-13 (ACCESS)

Done when: a second browser pairs with a one-use challenge created from the local socket, sees the dashboard, and is signed out at once when revoked.

Effort: M

## Milestone 3: Quota tiles and the advisor

Covers: QUOTA-1, QUOTA-2, QUOTA-3, QUOTA-4, QUOTA-5, QUOTA-6, QUOTA-7, QUOTA-8, QUOTA-11 (QUOTA)

Done when: every account shows both windows with source and age, a reading left alone turns amber after the freshness threshold, and the advisor recommends one account with a reason code or explains why none is eligible.

Effort: M

## Milestone 4: Conversation view

Covers: CONV-1, CONV-2, CONV-3, CONV-4, CONV-5, CONV-11, CONV-12, SESS-11 (CONV)

Done when: opening a session shows its newest turns with tools collapsed, an invented secret in a turn appears redacted, and a session stopped on a question sorts first as waiting.

Effort: M

## Milestone 5: Guarded prompt send

Covers: SESS-6, SEND-1, SEND-2, SEND-3, SEND-4, SEND-5, SEND-6, SEND-7, SEND-8, SEND-9, SEND-10, SEND-11, SEND-12, SEND-13, INV-2, INV-3, INV-4, INV-10 (SEND)

Done when: a prompt sent to an idle session is reported sent only after the transcript shows it, a send interrupted after the write reports delivery unknown and blocks the composer, and the sent prompt appears in encrypted history.

Effort: L

## Milestone 6: Private network and the pinned phone

Covers: ACCESS-6, ACCESS-7, ACCESS-8, ACCESS-9, ACCESS-10, ACCESS-14, INV-8 (ACCESS)

Done when: the hub runs as a user service after a reboot, the pinned phone opens it over the private network without pairing, and another device on the same network is refused on the phone listener.

Effort: M

## Milestone 7: Dialog answering

Covers: CONV-6, CONV-7, CONV-8, CONV-9, CONV-10, CONV-13, CONV-14, CONV-15 (CONV)

Done when: from the phone, a question is answered by picking an option, a tool prompt is declined with only Escape sent, and a question that changes before the tap is refused.

Effort: M

## Milestone 8: Remote terminal

Covers: TERM-1, TERM-2, TERM-3, TERM-4, TERM-5, TERM-6, TERM-7, TERM-8, TERM-9, TERM-10, TERM-11, TERM-12 (TERM)

Done when: the pinned phone drives a shell with single-use tickets, a write with a lost receipt pauses input until resumed, and Fit phone resizes the real grid and restores it after the phone leaves.

Effort: L

## Milestone 9: Account switching

Covers: SWITCH-1, SWITCH-2, SWITCH-3, SWITCH-4, SWITCH-5, SWITCH-6, SWITCH-7, SWITCH-8, SWITCH-9, SWITCH-12, SWITCH-13, SWITCH-14, SWITCH-16, SWITCH-17, INV-5, INV-6 (SWITCH)

Done when: a session is switched from the phone to another account, the same conversation continues in the same directory with exactly one agent process, and a switch whose replacement cannot be proven ends in unknown with no second process.

Effort: L

## Milestone 10: Notifications

Covers: NOTIFY-1, NOTIFY-2, NOTIFY-3, NOTIFY-4, NOTIFY-5, NOTIFY-6, NOTIFY-7, NOTIFY-11, NOTIFY-12, NOTIFY-13, NOTIFY-14, INV-9 (NOTIFY)

Done when: a locked phone gets one generic banner when a session starts waiting, tapping it opens that session, and the payload carries no question text.

Effort: M

## Milestone 11: Automatic failover

Covers: SWITCH-10, SWITCH-11, SWITCH-15, INV-7 (SWITCH)

Done when: with failover on, a session that hits a confirmed limit with fresh exhausted readings moves once to the advisor's account, and a generic rate-limit error moves nothing.

Effort: M

## Milestone 12: Desktop menu bar client

Covers: CLIENT-1, CLIENT-2, CLIENT-3, CLIENT-4, CLIENT-9, CLIENT-10, CLIENT-11 (CLIENT)

Done when: the menu bar icon shows the waiting count the phone's pushes use, and clicking a row brings its terminal forward.

Effort: M

## Milestone 13: Native phone app

Covers: CLIENT-5, CLIENT-6, CLIENT-7, CLIENT-8, CLIENT-12, CLIENT-13, NOTIFY-8, NOTIFY-9, NOTIFY-10, NOTIFY-15 (CLIENT, NOTIFY)

Done when: the app returns from the background with its last content shown instantly and writes disabled until fresh, and an enrolled key's signed approval is accepted only after a live re-read of the dialog.

Effort: L

## Milestone 14: Review extension

Covers: PRBAR-1, PRBAR-2, PRBAR-3, PRBAR-4, PRBAR-5, PRBAR-6, PRBAR-7, PRBAR-8, PRBAR-9, PRBAR-10, PRBAR-11, PRBAR-12, PRBAR-13, PRBAR-14 (PRBAR)

Done when: on a pull request an agent opened, the bar finds its session, a review comment sent from the bar reaches the session as a template plus a numeric reference, and a blocked session shows its guard instead of silently holding sends.

Effort: M

## Milestone 15: Hardening and the remaining options

Covers: SESS-7, SESS-8, SESS-9, SESS-10, QUOTA-9, QUOTA-10, QUOTA-12, CONV-16, SEND-14, SEND-15, SEND-16, SEND-17, TERM-13, TERM-14, TERM-15, TERM-16, TERM-17, SWITCH-18, SWITCH-19, ACCESS-15, ACCESS-16 (all)

Done when: an unknown agent build keeps monitoring with guarded controls disabled, the stored-contract suite passes, and a stuck guard older than a day raises an alert in service status.

Effort: L

## Milestone 16: Owner questions

Covers: ASK-1, ASK-2, ASK-3, ASK-4, ASK-5, ASK-6, ASK-7, ASK-8, ASK-9, ASK-10, ASK-11, ASK-12, ASK-13, ASK-14, SEND-19, NOTIFY-16 (ASK)

Done when: with the feature on, a session's question dialog is redirected to the hub, the owner answers it on the phone, the answer reaches the session once it is idle and is marked delivered from the transcript, and with the hub stopped the next dialog appears in the terminal.

Effort: L

## Milestone 17: Heavy-job limiter

Covers: SLOTS-1, SLOTS-2, SLOTS-3, SLOTS-4, SLOTS-5, SLOTS-6, SLOTS-7, SLOTS-8, SLOTS-9, SLOTS-10, SLOTS-12 (SLOTS)

Done when: three sessions start full test suites under a limit of two, the third waits in the background and starts by itself, the dashboard strip shows two in use and one waiting, and an unreadable limiter state runs every command without a slot.

Effort: M

## Milestone 18: Pull request automation

Covers: PRBAR-15, PRBAR-16, PRBAR-17, PRBAR-18, PRBAR-19, PRBAR-25, PRBAR-26, INV-11 (PRBAR)

Done when: a bot review on a pull request's current head starts one review wave in the linked session with no click, a click on the same item afterwards is told it was already sent, and a list row shows why a pull request cannot merge.

Effort: L

## Milestone 19: Auto-merge

Covers: PRBAR-20, PRBAR-21, PRBAR-22, PRBAR-23, PRBAR-24, CLIENT-16 (PRBAR, CLIENT)

Done when: a marked stack of two merges bottom-up by squash once both are clean, a foreign commit on a marked head is refused with a needs-you item, and turning auto-merge off withdraws every request the hub armed.

Effort: L

## Milestone 20: Local-network route and quota recovery

Covers: ACCESS-17, ACCESS-18, CLIENT-17, QUOTA-13, QUOTA-14, QUOTA-15, SESS-12, CLIENT-14, CLIENT-15 (ACCESS, CLIENT, QUOTA, SESS)

Done when: the enrolled phone app reaches the hub over the local network with the private network stopped, a session stopped at a limit receives one continuation message after its reset, and the second agent's usage shows as its own entry.

Effort: L

## Milestone 21: Remaining options

Covers: ASK-15, ASK-16, ASK-17, ASK-18, ASK-19, ASK-20, ASK-21, ASK-22, SLOTS-11, SLOTS-13, SLOTS-14, SLOTS-15, SESS-13, SESS-14, SEND-18, QUOTA-16, QUOTA-17, NOTIFY-17, CLIENT-18, CLIENT-19, CLIENT-20, CLIENT-21, CLIENT-22, ACCESS-19, TERM-18, TERM-19, PRBAR-27, PRBAR-28, PRBAR-29, PRBAR-30, PRBAR-31, PRBAR-32, PRBAR-33, PRBAR-34 (all)

Done when: thirty idle sessions mostly reuse their readings while a new permission prompt still shows within a couple of polls, a delivered question leaves the open queue with its receipt, and the menu bar's heavy-jobs tab turns the limiter on after a confirmation.

Effort: L
