# Session inventory scenarios

## Sessions in unfocused workspaces appear

Covers: SESS-1

- Given three agent sessions open in three different multiplexer workspaces, only one of them focused
- When the hub polls the multiplexer
- Then all three sessions appear in the inventory

## A session without a hook observation shows no account

Covers: SESS-2, SESS-5, INV-1

- Given a surface whose tab title and folder name both mention an account
- And no lifecycle hook observation exists for that surface
- When the inventory is shown
- Then the session shows its account as unverified, not the account named in the title
- And every mutating control for it is disabled

## A rename keeps identity

Covers: SESS-3

- Given a correlated session with a known conversation and account
- When its tab is renamed
- Then its display name changes and its conversation, account and incarnation stay the same

## A restart in the same pane is a new incarnation

Covers: SESS-3, SESS-6

- Given a correlated session and a control action prepared against it
- When the agent process in that pane exits and a new one starts there
- Then the inventory shows a new process incarnation for that surface
- And the prepared action is refused because its destination was replaced

## A failed poll marks data stale

Covers: SESS-4

- Given an inventory with four open sessions
- When the next multiplexer poll fails or returns a partial tree
- Then the four sessions stay visible with their last trustworthy values, marked stale
- And none of them is declared closed

## A closed destination is refused

Covers: SESS-6

- Given a prompt send prepared for a session
- When that session closes before the send is confirmed
- Then the send is refused with a reason naming the closed destination

## An unknown agent build keeps monitoring only

Covers: SESS-7, SESS-10

- Given a session running an agent build the hub has no proof for
- When the inventory is shown
- Then the session, its account and its history are visible
- And guarded controls for it are disabled with a reason naming the unverified build
- And the stored-contract suite still passes, without claiming that build is supported

## A missing multiplexer method disables only its controls

Covers: SESS-7

- Given a multiplexer version that lacks the rename method
- When the inventory is shown
- Then renaming is disabled and every other control remains available

## A session started before the hook was installed correlates later

Covers: SESS-9, SESS-2

- Given a session that was already running when the hook was installed
- When the user submits a prompt in it
- Then the session becomes correlated with its conversation and account

## Polling and events combine

Covers: SESS-8

- Given a session that starts between two polls
- When its start event arrives
- Then it is correlated by the next poll at the latest, a few seconds later

## Running subagents are visible

Covers: SESS-11

- Given a session with two subagents running
- When the session list is shown
- Then the session row marks that agents are out
- And its detail names each subagent with its type and elapsed time

## A nested run keeps the parent's identity

Covers: SESS-12

- Given a session bound to its conversation and account
- When a nested agent run in the same surface emits its own start and stop events
- Then the surface keeps the parent session's conversation and account

## Quiet sessions are not re-probed

Covers: SESS-13

- Given thirty idle sessions with no activity signal
- When several polls pass
- Then most sessions reuse their last reading and far fewer screen reads start
- And a permission prompt raised in one of them shows as waiting within a couple of polls

## Background work counts as working

Covers: SESS-14

- Given a session whose turn ended while a background shell still runs
- When the inventory classifies it
- Then it counts as working, not idle
