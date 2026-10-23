# Account switching scenarios

## A second request for the same conversation is refused

Covers: SWITCH-1, SWITCH-2, INV-5

- Given a conversation with a switch in the stopping phase
- When the local slash command asks to switch the same conversation again
- Then the request is refused and nothing else is stopped

## Phases never skip or advance on a timeout

Covers: SWITCH-3

- Given a switch waiting in the verifying phase
- When its deadline passes without proof of the replacement
- Then the switch ends in unknown, not complete, and its record lists every phase it passed through

## A refused precondition changes nothing

Covers: SWITCH-4

- Given a session whose composer holds an unsent draft
- When a Now switch is requested
- Then preflight refuses with a reason naming the draft
- And the agent process is still running with its draft intact

## The replacement waits for the old process group

Covers: SWITCH-5, INV-5

- Given a stop in which one child of the old process outlives the agent
- When relaunch is due
- Then nothing is relaunched until the old group is gone, or the switch ends in unknown

## A late binding still completes

Covers: SWITCH-6

- Given a replacement whose lifecycle hook arrives late but inside the verify deadline
- When verification retries against the retained process identity
- Then the switch completes on the destination account

## Lost ownership ends in unknown

Covers: SWITCH-7, SWITCH-17

- Given a switch whose replacement launch outcome is ambiguous
- When the deadline passes
- Then the switch ends in unknown and no second replacement starts
- And a later switch for that conversation is accepted only after fresh proof of its current owner, and the unknown record is unchanged

## Cancellation only before the stop

Covers: SWITCH-8

- Given one switch armed and another in stopping
- When the operator cancels each
- Then the armed one is cancelled and the stopping one refuses with an invalid-phase reason

## The conversation survives the switch

Covers: SWITCH-9, INV-4

- Given a session that hit its limit during a prompt, in a given working directory with supported launch options
- When the switch completes
- Then the same conversation continues on the new account in the same directory with the same options
- And the prompt that hit the limit was not sent again

## Failover fires only on corroborated quota waits

Covers: SWITCH-10, INV-7

- Given failover enabled and a session that stopped on a generic rate-limit error with no exhausted window
- When the scheduler ticks
- Then nothing switches
- And given instead a confirmed limit wait with a fresh exhausted window, one advisor-selected switch starts

## One attempt per incident

Covers: SWITCH-11

- Given a failover attempt for an incident that ended with no eligible destination
- When later ticks run and the hub restarts
- Then no new attempt is made for that incident and the session keeps sending waiting notifications
- And a new incident after the window resets is attempted once

## Unreadable state turns automation off

Covers: SWITCH-12, INV-6

- Given a damaged failover policy file
- When the scheduler ticks
- Then no failover runs and status names the damaged policy
- And manual switching, viewing and sending keep working

## Deferred mode waits for a quiet moment

Covers: SWITCH-13

- Given a Deferred switch armed with a wrap-up instruction
- When the session finishes its turn
- Then the wrap-up is sent once and the switch proceeds at the next idle boundary
- And if no idle boundary comes within a few hours, the switch expires and nothing is stopped

## Named and advisor destinations

Covers: SWITCH-14

- Given a named destination whose readings are stale
- When the operator confirms the switch
- Then it proceeds, since naming the destination overrides quota gates
- And an advisor switch in the same state chooses only among fresh, eligible accounts at execution time

## Per-session overrides

Covers: SWITCH-15

- Given two sessions, one inheriting and one explicitly off
- When the global failover setting is turned on
- Then the inheriting session follows at once and the explicit one stays off

## Restart reconciles before admitting

Covers: SWITCH-16

- Given a hub restart while a switch record is in starting
- When the hub comes back
- Then it reconciles that record against live processes before accepting any new switch request

## Live routing keeps the process

Covers: SWITCH-18

- Given a session already in live mode
- When it is switched with the live method
- Then the same process keeps running and only the serving account changes
- And a native session under the live failover method is left waiting, not converted

## Replay cost is bounded

Covers: SWITCH-19

- Given a brand-new session with no recorded usage and a small turn-free transcript
- When a switch preflight estimates the replay cost
- Then it uses the transcript size as a conservative bound instead of refusing
