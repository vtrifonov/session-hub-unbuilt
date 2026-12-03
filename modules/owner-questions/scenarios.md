# Owner questions scenarios

## A session asks and keeps working

Covers: ASK-1, ASK-22

- Given the feature is on and a supervised session started after it was turned on
- When the session posts a decision with options, a recommendation and what it continues with
- Then the hub stores it as open and the card shows every field
- And the session receives a confirmation and goes on with independent work

## Ask-me-first decisions stay in the terminal

Covers: ASK-2

- Given the feature is on
- When a session calls the agent's dialog with a question starting with the ask-me-first marker
- Then the dialog appears in the terminal unchanged
- And a post to the hub that does not declare it is none of the guarded kinds is refused

## The switch applies at once

Covers: ASK-3

- Given one question is open and the feature is on
- When the owner turns the feature off
- Then the next dialog in any running session appears in the terminal
- And the open question can still be answered and delivered

## A broken hub falls back to the terminal

Covers: ASK-4

- Given the hub is stopped
- When a session calls the agent's dialog
- Then the dialog appears in the terminal
- And when the tool server is missing, the session's second dialog call after a redirect goes through

## One open question per session

Covers: ASK-5

- Given a session has an open question
- When it posts two new questions in parallel without naming the open one as replaced
- Then both are refused with the open question's ID
- And a post that names it as replaced supersedes it in the same write

## The answer records where it came from

Covers: ASK-6, ASK-12

- Given an open question whose evidence contains an invented link written as markup
- When the owner answers from the menu bar
- Then the card shows "Answered from: the menu bar" and the link as plain text
- And a request that claims a different source in its body is recorded with the real transport

## The agent cannot answer itself

Covers: ASK-7

- Given a session holds an open question
- When the session sends the answer command over the local socket with its own session proof fields
- Then the command is refused
- And the tool server lists no answer or dismiss tool

## Delivery waits for a clean, idle session

Covers: ASK-8

- Given an answered question whose session is running a turn
- When the delivery pass runs
- Then nothing is sent and the card says the session is busy
- And once the session is idle with no dialog and no guard, the answer is sent and marked delivered only after the transcript shows it

## An uncertain delivery is never resent by itself

Covers: ASK-9

- Given a delivery attempt whose write may have started and whose transcript proof never came
- When later passes run
- Then the question stays uncertain and nothing is resent
- And Send again appears only after the hub's history check finds no unresolved delivery

## A change during the attempt drops it

Covers: ASK-10

- Given a delivery pass has chosen an answered question
- When the owner changes the answer before the attempt is recorded
- Then that pass sends nothing
- And the next pass sends the new answer

## An ended session keeps its answer

Covers: ASK-11

- Given the session that asked has ended
- When the owner answers
- Then the card says the answer is kept and is delivered if the conversation is resumed
- And the hub starts no session

## Pushes carry no question text

Covers: ASK-13, ASK-18

- Given three questions posted within a few seconds outside quiet hours
- When the notifier runs
- Then one push names three waiting questions and carries no question text
- And inside quiet hours no push is sent until they end

## A stale card is reloaded

Covers: ASK-14, ASK-16

- Given two surfaces show the same open question
- When the second one answers after the first already did
- Then the second answer is refused as stale and the card reloads with the note kept
- And the owner can still change the answer until delivery starts

## A custom answer and Ask back are different

Covers: ASK-15

- Given an open question with three options
- When the owner picks the final custom row, types an answer and sends it
- Then the session receives it as an answer, not as a follow-up question

## Delivered questions leave the queue

Covers: ASK-17, ASK-19

- Given an answer was delivered and the session has not acknowledged it
- When the list loads
- Then the question is in the done view with its delivery receipt
- And the open badge no longer counts it

## The queue has a cap

Covers: ASK-20

- Given the cap of waiting questions is reached
- When a session posts another
- Then the post is refused with a reason telling it to ask in the terminal

## The transcript tail is on request

Covers: ASK-21

- Given an open question card on the web page
- When the owner expands the recent transcript
- Then a bounded tail is fetched for that card only
