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
