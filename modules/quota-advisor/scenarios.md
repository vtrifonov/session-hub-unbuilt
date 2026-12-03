# Quota advisor scenarios

## Both windows are shown independently

Covers: QUOTA-1

- Given an account at a low share of its short window and a high share of its weekly window
- When the account tile is shown
- Then both windows appear with their own percentage, reset time, source and age

## Unknown is not zero

Covers: QUOTA-2

- Given an account with no reading for its weekly window
- When the account tile is shown
- Then the weekly window reads unknown, not 0% and not unlimited
- And the advisor marks the account ineligible because a window is unknown

## A stale reading is shown but not used

Covers: QUOTA-3

- Given an account whose last reading is about fifteen minutes old
- When the dashboard and the advisor run
- Then the tile shows the value as last-known with its age and a warning color
- And the advisor marks the account ineligible because its reading is stale

## The native reading wins over the fallback

Covers: QUOTA-4

- Given a fresh status-line reading and an older cached reading for the same account that disagree
- When the account tile is shown
- Then it shows the status-line value and names that source

## An unverified reading is not attributed

Covers: QUOTA-5

- Given a status-line reading from a session whose account identity is not verified
- When readings are merged
- Then the reading is not attributed to any account
- And two aliases signed in to the same account show as one account

## Recommendation from fresh, eligible accounts only

Covers: QUOTA-6, QUOTA-7

- Given three accounts: one with stale readings, one excluded for the current project, one fresh with headroom
- When a recommendation is requested
- Then the fresh account is recommended with a reason naming its windows and resets
- And the other two are listed with the reason codes for stale reading and project exclusion

## Reservations and concurrency limits count

Covers: QUOTA-6

- Given an account at its concurrent-session limit and another account reserved as the destination of an in-flight switch
- When a recommendation is requested
- Then neither account is recommended, each with its own reason code

## Ties break deterministically

Covers: QUOTA-7

- Given two accounts with identical windows and resets
- When a recommendation is requested several times
- Then the same account is recommended every time

## Paid usage is never enabled

Covers: QUOTA-8, QUOTA-12

- Given every account exhausted and paid faster mode available on one of them
- When a recommendation is requested
- Then no account is recommended and nothing enables paid usage
- And the paid mode may be mentioned as a suggestion only

## Soon-expiring capacity is preferred

Covers: QUOTA-9

- Given two eligible accounts with similar headroom, one resetting in thirty minutes and one in three days
- When a recommendation is requested
- Then the account resetting soon is recommended

## Different plans are not compared by percentage alone

Covers: QUOTA-10

- Given a small-plan account at a low percentage and a large-plan account at a higher percentage
- When a recommendation is requested
- Then the explanation does not treat the two percentages as equal amounts of work

## An unreadable policy disables recommendations

Covers: QUOTA-11

- Given an eligibility policy file that cannot be parsed at startup
- When a recommendation is requested
- Then every candidate carries the unsupported-policy reason and no account is offered
- And the service status reports the policy as unsupported, not as exhaustion

## The second agent's usage is shown apart

Covers: QUOTA-13

- Given the second coding agent reports one weekly window
- When the usage tiles render
- Then a separate entry shows that window only
- And it is never recommended, never offered as a switch target and does not change the lowest-remaining summary

## Old limit errors are not current limits

Covers: QUOTA-14

- Given a session's last turn was a usage-limit error whose reset passed an hour ago
- When the inventory classifies it
- Then it is not shown as waiting for quota

## A limited session continues after the reset

Covers: QUOTA-15, INV-11

- Given a session stopped at a limit whose structured record names a reset time with a time zone
- When the reset time plus a short margin has passed and the session is idle with an empty composer
- Then the hub sends one fixed continuation message through the guarded send path
- And a session with a typed draft, a pending question or a reset written in an unsupported form gets nothing

## Every session of an exhausted account is told

Covers: QUOTA-16

- Given an account runs out while three of its sessions are open, one of them idle
- When the latest reset passes
- Then each of the three receives one neutral message once its transcript shows a completed turn or a limit stop

## Session counts per account

Covers: QUOTA-17

- Given an account with four connected sessions, two of them working
- When its tile renders
- Then it shows four connected and two working
