# Conversation view scenarios

## Only the newest window is read

Covers: CONV-1

- Given a transcript much larger than the read window
- When the conversation is opened
- Then only complete records from the newest window render
- And the view says older turns remain in the agent

## A foreign file is not quiet

Covers: CONV-1, INV-6

- Given a transcript file that cannot be parsed
- When the conversation is opened
- Then the view reports an unsupported transcript, not an empty conversation

## Abandoned branches are hidden

Covers: CONV-2

- Given a conversation where the user edited an earlier prompt, abandoning a branch
- When the conversation is shown
- Then only the chain leading to the newest turn renders, with tool calls collapsed and named

## A split secret is still redacted

Covers: CONV-3, INV-9

- Given a turn whose text contains an invented token split by a terminal escape sequence
- When the turn is rendered
- Then the token appears redacted and the escape sequence is gone

## Hostile markup stays text

Covers: CONV-4

- Given a turn that contains a script tag and a link with an unsafe scheme
- When the turn is rendered
- Then both appear as plain text and nothing runs

## A waiting session sorts first

Covers: CONV-5

- Given five sessions, one of them stopped on a question the hub cannot answer
- When the session list is shown
- Then that session is marked waiting, sorted first and counted in the header

## Declining sends only Escape

Covers: CONV-6

- Given a session stopped on a tool permission prompt
- When the operator declines it from the phone
- Then the hub sends a single Escape and nothing else
- And no key that could confirm the prompt is ever sent

## A changed question is refused

Covers: CONV-7

- Given a question shown on the phone
- When the question changes before the operator taps an option
- Then the answer is refused as dialog-changed and nothing is sent

## The server composes the answer

Covers: CONV-8

- Given an option whose label starts with a slash
- When the operator picks it
- Then the answer is refused and nothing reaches the terminal

## Unprobed builds get no control

Covers: CONV-9

- Given a session on an agent build with no recorded dialog behaviour
- When it stops on a question
- Then the question is shown and no answer control is offered

## A subagent's prompt is read-only

Covers: CONV-10

- Given a subagent stopped on a permission prompt
- When the session detail is opened
- Then the card names the tool, the subagent and the command, and offers no answer

## Live refresh keeps the reader in place

Covers: CONV-11, CONV-12

- Given an open conversation scrolled up with one tool detail expanded
- When new turns arrive
- Then the expanded detail stays open, the scroll position holds, and a new-activity jump appears

## Unreadable subagent state shows nothing

Covers: CONV-13

- Given a session whose subagent data cannot be read
- When the list is shown
- Then no subagent count appears, rather than zero

## Undelivered answers go to the composer

Covers: CONV-14, CONV-15

- Given a decline whose follow-up message could not be delivered
- When the result arrives
- Then the outcome reads declined but not delivered, and the follow-up text is placed in the composer for a manual send

## Markdown renders safely

Covers: CONV-16

- Given a turn with a heading, a list and a code block
- When it is rendered
- Then those render as safe elements and any other markup stays text
