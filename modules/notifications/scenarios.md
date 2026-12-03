# Notification scenarios

## One push per wait

Covers: NOTIFY-1

- Given a session that starts waiting for an answer and stays waiting past the confirmation period
- When the notifier runs repeatedly
- Then exactly one push is sent for that wait
- And a session that leaves and re-enters waiting inside the cooldown gets no second push

## A burst is capped

Covers: NOTIFY-1

- Given many sessions starting to wait at the same moment
- When the notifier runs
- Then pushes stop at the burst cap and the rest are counted as suppressed

## Startup waits are a baseline

Covers: NOTIFY-2

- Given a session already waiting when the hub starts
- When the notifier runs
- Then it is never announced
- And a push whose send failed is not retried

## Payloads carry no content

Covers: NOTIFY-3, INV-9

- Given a question whose text contains crafted markup and an invented secret
- When the waiting push is sent
- Then the payload holds only generic text and an opaque link

## Rich text needs a device-bound token

Covers: NOTIFY-4, NOTIFY-14

- Given a delivered banner whose phone fetches its rich text
- When another device presents the same token, or the owning device presents it a second time
- Then both get not found
- And the text the owning device received had escape characters stripped and secrets redacted

## Web push needs the installed app

Covers: NOTIFY-5

- Given the phone browsing the hub in a normal tab
- When the operator looks for the subscribe control
- Then subscribing is offered only after installation to the home screen
- And an endpoint on an unknown host is rejected

## Native push suppresses web push

Covers: NOTIFY-6

- Given a device with both native and web subscriptions
- When the native push service accepts a push
- Then no web push goes to that device
- And when the native host is unreachable, the web push goes out

## A tap opens the session even if the click is lost

Covers: NOTIFY-7

- Given the phone opens the installed app at its start page without running the tap handler
- When the app asks the hub for a pending target
- Then it receives the waiting conversation once, and a second claim or another device gets nothing

## Enrolling a key needs the computer

Covers: NOTIFY-8

- Given an approval-key ticket exchanged by the phone
- When no one confirms at the computer
- Then the key stays unapproved and no browser session or device is created
- And enrolling past the key cap is refused, keeping the existing keys

## Approvals are signed and rechecked

Covers: NOTIFY-9

- Given an approval with a stale signature, from an unenrolled key, for a dialog that changed, or for a risky tool
- When it reaches the hub
- Then it is refused and nothing reaches the multiplexer

## The kill switch fails closed

Covers: NOTIFY-10

- Given the approval kill switch set to an unrecognized value
- When an approval arrives
- Then it is refused, while a decline and an option answer still work

## Dead subscriptions are removed, flaky ones kept

Covers: NOTIFY-11

- Given a push service answering gone for one subscription and timing out for another
- When pushes are sent
- Then the first subscription is removed and the second is kept

## A second wait alerts again

Covers: NOTIFY-12, NOTIFY-13

- Given a banner for a session's first wait still on the lock screen
- When the same session starts a second wait after the cooldown
- Then a new banner alerts, and the waiting push stays deliverable for about an hour

## Banner answers need a fresh biometric

Covers: NOTIFY-15

- Given an expanded banner offering options
- When the operator picks one
- Then a fresh biometric check is required before it is sent, and a watch offers no approve action

## Each push kind has its own line

Covers: NOTIFY-16

- Given a push for an owner question
- When it is sent to the native app
- Then it carries the question link pattern and the fixed question alert line
- And a link that matches no known pattern opens the session list

## A tap reuses the open page

Covers: NOTIFY-17

- Given the dashboard is already open on the phone
- When the operator taps a push
- Then the open page moves to the target instead of opening another page
