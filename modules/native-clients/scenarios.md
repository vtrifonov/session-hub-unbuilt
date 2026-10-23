# Native client scenarios

## The menu bar cannot act on sessions

Covers: CLIENT-1

- Given the menu bar client open on a waiting session
- When the operator looks for actions
- Then only reveal, open dashboard, restart hub and its own settings are offered
- And no prompt, answer, switch or pairing control exists

## The icon tells the state at a glance

Covers: CLIENT-2

- Given two sessions waiting and one account's reading stale
- When the menu bar polls
- Then the badge shows 2 and a stale mark appears
- And when the hub stops, the glyph dims; when its reply is unreadable, a distinct mark shows

## The desktop and the phone agree on waiting

Covers: CLIENT-2, NOTIFY-1

- Given a session the push notifier counts as waiting
- When the menu bar polls
- Then the same session is counted as waiting there

## Rows reveal their surface

Covers: CLIENT-3

- Given a session row in the second workspace and a row with no surface
- When the operator clicks each
- Then the first brings its surface forward and the second cannot be clicked

## Stale quota is not zero

Covers: CLIENT-4

- Given an account whose reading is stale
- When the usage tab is shown
- Then its bars carry a stale tag with their last values, and the advisor's account is marked

## The phone fails closed without trust

Covers: CLIENT-5

- Given a phone without the trust profile installed
- When the app connects
- Then it shows the missing-trust error and never falls back to an untrusted connection

## Uncertain writes hold

Covers: CLIENT-6

- Given a prompt reply lost on the way back to the phone
- When the operator returns to the composer
- Then it stays disabled until the operator leaves and reopens the session after inspecting it

## Warm return is instant but read-only

Covers: CLIENT-7

- Given the phone returns from the background to an open terminal
- When the view reappears
- Then the old content shows at once with an updating status
- And Send stays disabled until a fresh frame arrives

## Verification outages recover on their own

Covers: CLIENT-8

- Given the hub answers verification unavailable six times in a row
- When connectivity recovers
- Then the terminal resumes without being reopened

## The last good pull request list stays

Covers: CLIENT-9

- Given a pull request refresh that fails
- When the tab is opened
- Then the previous list shows with an error and its time, and session links are disabled until a refresh succeeds

## Review alerts start from a baseline

Covers: CLIENT-10

- Given review alerts just enabled
- When the first reading arrives
- Then no alert fires
- And when a pull request later becomes approved, exactly one alert fires
- And changes that happened while alerts were off are not replayed

## Polling pauses when away

Covers: CLIENT-11

- Given the computer locks
- When the next pull request check is due
- Then it is skipped until the computer is unlocked

## Content is hidden in the switcher

Covers: CLIENT-12

- Given the phone app showing a conversation
- When the operator opens the app switcher
- Then a privacy cover hides the content

## Closed pull requests page in

Covers: CLIENT-13

- Given a repository with many closed pull requests
- When the operator opens closed ones on the phone
- Then they load a page at a time
