# Prompt delivery scenarios

## The destination is revalidated

Covers: SEND-1

- Given a prompt reviewed against a session on the primary account
- When that session's account changes before the send is processed
- Then the send is refused, nothing is written and the draft stays

## The screen, not the label, authorizes

Covers: SEND-2

- Given a session labelled idle whose composer holds a suggested next prompt
- When a send arrives
- Then the send is refused as an editor conflict and nothing is typed

## A restart invalidates the review

Covers: SEND-3

- Given a prompt reviewed against a session
- When that session restarts in the same surface before the send
- Then the send is refused because the incarnation changed

## Two devices race

Covers: SEND-4, INV-2

- Given two devices sending to the same conversation at the same moment
- When both are processed
- Then exactly one reservation exists and the other is refused at once as queue full

## Write-entered comes first

Covers: SEND-5, INV-3

- Given a send whose write-entered record cannot be persisted
- When the send proceeds
- Then no bytes are written to the surface and the reservation is aborted

## A dropped connection after the write is not retried

Covers: SEND-6, INV-4

- Given a paste whose connection drops after the write began
- When the result is reported
- Then it reads delivery unknown, the guard stays, the composer is blocked and nothing is resent

## Only the transcript proves delivery

Covers: SEND-7

- Given a paste the multiplexer acknowledged
- When no matching user turn appears in the transcript
- Then the send is not reported as sent

## Leaving the queue does not release the guard

Covers: SEND-8

- Given a prompt queued into a working session and quickly pulled back by the user at the desk
- When the queue is read
- Then the result is left the queue and the guard stays held
- And the guard is released only by a typed confirmation that the operator inspected the session

## History is sealed and fails closed

Covers: SEND-9, INV-9

- Given a history archive that was tampered with
- When it is opened
- Then the read fails, the original bytes stay untouched, and sending is unavailable

## Pending records cannot be deleted

Covers: SEND-10

- Given a history record still under reconciliation
- When the operator deletes it
- Then the deletion is refused

## Deleting history never touches the transcript

Covers: INV-10

- Given a final history record for a prompt the agent received
- When the operator deletes it
- Then the hub's record is gone and the agent's own transcript is unchanged

## Working destinations need review

Covers: SEND-11, SEND-12

- Given a session in the middle of a turn
- When the operator taps Send
- Then a review step names the destination and the queue consequence before Confirm
- And a refusal before the write keeps the draft

## A resubmitted command is recognized

Covers: SEND-13

- Given a command ID the journal already holds
- When it is submitted again after a hub restart
- Then nothing is pasted and the original outcome is unchanged

## Stuck guards are visible

Covers: SEND-14

- Given an ambiguous guard older than a day
- When the service status is read
- Then it reports the guard count, the oldest age and an alert

## Retention counts from the final state

Covers: SEND-15

- Given a record created thirty-two days ago that reached its final state twenty-eight days ago
- When history is pruned
- Then the record is kept

## Held sends end visibly

Covers: SEND-16, SEND-17

- Given a held send waiting behind a guard that turns ambiguous
- When the next retry runs
- Then the held send ends as not sent and appears in history
- And a message the hub composed itself is attributed to the system actor

## A fresh session takes its first prompt

Covers: SEND-18

- Given a session started a moment ago with no transcript file yet and a composer holding only spaces
- When the operator sends a prompt
- Then the send proceeds instead of reporting an unreadable session

## Hub-composed messages use the guarded path

Covers: SEND-19

- Given an owner answer is due for a session with an unresolved earlier delivery
- When the hub tries to deliver it
- Then the send is refused by the same guard an operator's prompt would meet, and nothing is written
