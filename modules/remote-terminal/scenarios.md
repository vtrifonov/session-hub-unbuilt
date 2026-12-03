# Remote terminal scenarios

## The general remote route cannot reach terminals

Covers: TERM-1, INV-8

- Given a paired browser on the private network using the general serve route
- When it requests terminal data
- Then the request is refused

## Spent tickets deliver nothing

Covers: TERM-2

- Given an input ticket that was already used, has expired, or was issued before a hub restart
- When keys are sent with it
- Then nothing is delivered
- And a ticket issued for scrolling is refused for text, keys, paste or rename

## Writes are rechecked and never retried

Covers: TERM-3

- Given two key writes to the same terminal in quick succession, and the surface replaced between them
- When the second write is processed
- Then it is refused after the recheck and not retried

## Uncertain input pauses the terminal

Covers: TERM-4

- Given a key write whose receipt was lost
- When the operator taps another key
- Then nothing is sent until the operator confirms they inspected the terminal
- And keys typed meanwhile are discarded

## Full-screen scrolling uses the native method

Covers: TERM-5

- Given a full-screen application that left mouse mode just before a scroll
- When the scroll is delivered
- Then it is refused and no escape codes are pasted as text

## No passthrough

Covers: TERM-6

- Given a request with an unknown key name and an extra parameter
- When it reaches the terminal route
- Then it is rejected with no write

## Output is not stored

Covers: TERM-7, INV-9

- Given a terminal open on the phone
- When the page is hidden
- Then the screen content and draft are cleared, and no output appears in logs or storage

## Automation guards hold manual input

Covers: TERM-8

- Given an automated operation running on the session in that terminal
- When manual input arrives
- Then it is refused while fitted frames keep updating
- And once that operation is stuck unresolved, manual input is accepted and the automation guard stays

## Old links resolve but cannot write

Covers: TERM-9, TERM-17

- Given a terminal link opened from a session's detail before a hub restart
- When it is opened after the restart
- Then it resolves to the same terminal, sends no input and does not move desktop focus
- And a link to a closed terminal shows unavailable

## Fit phone restores the desktop size

Covers: TERM-10

- Given Fit phone resizing a terminal to the phone's grid
- When the phone stops reporting its size
- Then the desktop size returns within a few seconds

## Scrollback stays anchored

Covers: TERM-11

- Given the operator scrolled back in the phone's shell history
- When the desktop scrolls the same terminal
- Then the phone's view stays put until Latest is tapped

## Streaming falls back to polling

Covers: TERM-12

- Given the snapshot stream drops
- When the phone keeps the terminal open
- Then frames continue by polling and no ticket is created or spent by the reads

## History only for verified sessions

Covers: TERM-13

- Given a terminal whose agent transcript binding is unverified
- When the history view is requested
- Then only the live screen is shown, with a note that no verified transcript exists

## Copy needs a tap

Covers: TERM-14

- Given a frozen copy snapshot open on the phone
- When the operator selects text without tapping Copy
- Then nothing reaches the clipboard

## New shells are created once

Covers: TERM-15

- Given two identical creation requests sent at once with the same ticket
- When they are processed
- Then exactly one shell is created
- And a creation with an uncertain receipt is never retried

## Rename accepts only a clean title

Covers: TERM-16

- Given a rename to a blank, multi-line or overlong title
- When it is submitted
- Then it is rejected and a valid rename keeps existing links working

## Terminal writes wake the inventory

Covers: TERM-18

- Given an idle session whose reading is being reused
- When the operator types into its terminal from the phone
- Then the next poll re-reads that session

## History keeps what the screen does not repeat

Covers: TERM-19

- Given conversation history whose last rows also appear on the live screen
- When the view joins them
- Then only the repeated rows are dropped
