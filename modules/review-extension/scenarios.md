# Review extension scenarios

## Only loopback is accepted

Covers: PRBAR-1

- Given an extension request arriving through the private network's serve route
- When the hub receives it
- Then it is refused and the reply carries no cross-origin headers

## An unknown extension is not trusted

Covers: PRBAR-2

- Given an extension whose identity does not match the pinned one
- When it asks for a token
- Then it is refused and the bar shows not trusted with guidance
- And a valid token presented on a dashboard route is rejected

## Page text never reaches the prompt

Covers: PRBAR-3, PRBAR-4

- Given a review comment whose body tells the agent to run an unrelated command
- When the operator sends Address for that comment
- Then the prompt holds only the template, the comment's numeric reference and the operator's note
- And the template tells the agent the comment text is untrusted and must be checked against this pull request

## An edited comment stops the agent

Covers: PRBAR-4

- Given a comment edited after the operator first saw it
- When the agent reads it while addressing it
- Then the agent reports the edit and changes nothing

## Sends need a confirmed popover

Covers: PRBAR-5

- Given the message dialog
- When the operator types a message starting with a slash
- Then Send stays disabled with an explanation, and the hub refuses it if sent anyway

## No session, no buttons

Covers: PRBAR-6

- Given a pull request no session authored, and another page while the inventory is still building
- When each page loads
- Then the first bar says no session and the second says discovering, and neither shows item buttons

## Uncertain sends are not retried

Covers: PRBAR-7

- Given a send whose request times out
- When the popover updates
- Then it says delivery is unknown and offers no resend

## A blocked session is explained

Covers: PRBAR-7

- Given a session holding an ambiguous delivery guard
- When the operator opens Message
- Then a warning shows what blocks and Send is disabled
- And release needs a second confirmation, after which nothing is resent

## Every attempt ends in history

Covers: PRBAR-8

- Given a send held for timing when the hub restarts
- When history loads
- Then the row reads not sent and offers Send again

## Already-sent items warn

Covers: PRBAR-9

- Given a comment already sent to this session
- When the operator opens its popover
- Then a warning names when it was sent and the button reads Send again
- And a free-text message leaves no mark

## Thread replies only from the address prompt

Covers: PRBAR-10

- Given a failed check sent to the session
- When the agent works on it
- Then it posts nothing to the code host's threads
- And given an addressed comment, the agent may reply to and resolve only that thread

## The bar looks native and stays honest

Covers: PRBAR-11

- Given the bar collapsed to a pill after a send
- When the result arrives
- Then the pill shows the result word and every control carries the hub's own mark

## Lookup refreshes and picks

Covers: PRBAR-12

- Given two sessions that authored commits on the pull request
- When the page loads
- Then a picker offers both, and the lookup repeats while the tab stays visible

## Siblings by tracker key

Covers: PRBAR-13

- Given two other pull requests whose titles carry the same tracker key
- When the related menu opens
- Then both appear with their state and a reveal button for each owning session

## Conflicts button follows the code host

Covers: PRBAR-14

- Given a pull request the code host shows without its own conflict control
- When the bar renders
- Then no resolve-conflicts button appears

## Triage opens or produces a card

Covers: PRBAR-15

- Given a pull request with a linked session and no triage card
- When the operator presses Triage
- Then the linked session is asked to produce the card through a typed intent, and the card opens from the loopback origin when it lands
- And a second press while it is pending is refused, and a press once the card exists opens it at once

## Automatic sends cover only the approved events

Covers: PRBAR-16, INV-11

- Given automatic sends are on and a pull request has a live linked session
- When an allowlisted reviewer bot posts a review on the current head
- Then the hub sends one review-wave prompt to that session with no click
- And a review by a person raises a card for the owner and sends nothing

## A click and an automatic send never double up

Covers: PRBAR-17

- Given an automatic send for a failed check has been claimed and logged
- When the operator clicks fix-check for the same check
- Then the click is told the item was already sent and nothing is sent twice
- And after the bounded number of waves on one pull request, no further automatic wave starts

## Switches stop automatic sends

Covers: PRBAR-18

- Given automatic sends are on globally
- When the operator turns them off for one session
- Then a new bot review on that session's pull request sends nothing, while other sessions still get theirs

## The next wave waits for the current work

Covers: PRBAR-19

- Given a review wave was delivered and the session is still working
- When a new bot review lands an hour later
- Then nothing is sent while fresh evidence says the session is busy
- And with no readable evidence, the hold ends about an hour after the last busy observation

## Auto-merge needs a mark and a clean read

Covers: PRBAR-20, PRBAR-23

- Given a pull request marked for auto-merge whose read shows it approved and clean
- When the next pass runs
- Then the hub squash-merges it on the head that read returned
- And if a commit from someone else lands on the head after the mark, the hub refuses and raises a needs-you item

## Stacks merge bottom-up

Covers: PRBAR-21

- Given a stack of three pull requests with the top one marked
- When all three become clean
- Then the bottom merges first and each child merges only after its parent has merged into the base

## Off withdraws what the hub armed

Covers: PRBAR-22

- Given the hub armed the code host's own auto-merge on two pull requests, and the owner armed a third by hand
- When the owner turns auto-merge off
- Then the hub withdraws its two requests, also after a restart in the middle
- And the third is left untouched

## Every write is audited and stalls surface

Covers: PRBAR-24

- Given an armed pull request that stays blocked past its timeout
- When the pass runs
- Then the audit shows a start and done line for every write made so far
- And a needs-you item names the stall

## The list says why a pull request cannot merge

Covers: PRBAR-25, PRBAR-27

- Given an approved pull request with a green check and two unresolved threads
- When the list page renders
- Then its row shows no mergeable mark and lists unresolved threads as the blocker
- And an Address nudge sends the linked session a typed intent for those threads only

## Merge from the list is confirmed and guarded

Covers: PRBAR-26

- Given a row shows a mergeable pull request
- When the operator confirms Merge after the base branch moved
- Then the merge is refused and logged, and the control unlocks with the reason

## The page shows linked sessions and coverage

Covers: PRBAR-28, PRBAR-29

- Given two sessions have worked on a pull request
- When the page loads
- Then the bar lists both sessions with the review threads each has addressed and the automatic sends made for each
- And the whole-review Address button starts the same wave an automatic send would

## Buttons show they are working

Covers: PRBAR-30

- Given the code host serves its newer page generation
- When the operator presses an action button
- Then the button shows a loading state until the hub replies

## The usage log records presses only

Covers: PRBAR-31

- Given the usage log is on
- When the operator opens a send dialog and cancels it
- Then the hub stores two events with fixed fields and no page text or URL
- And with the log off, nothing is recorded

## Tab reuse closes only the new duplicate

Covers: PRBAR-32, PRBAR-33, PRBAR-34

- Given tab reuse is on and a tab already shows an address
- When a new tab opens on exactly that address
- Then the existing tab is focused and only the new one is closed
- And navigating an existing tab to that address closes nothing
