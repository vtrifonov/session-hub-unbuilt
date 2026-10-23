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
