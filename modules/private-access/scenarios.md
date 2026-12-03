# Private access scenarios

## The hub refuses a public bind

Covers: ACCESS-1, INV-8

- Given a start request asking to bind HTTP to an address other than loopback
- When the hub starts
- Then it refuses to start and names the bind address as unsupported

## Sessions expire

Covers: ACCESS-2

- Given a browser session idle past its idle limit, and another older than its absolute limit
- When each makes a request
- Then both are rejected as unauthorized
- And a mutation without the anti-forgery token or from another origin is rejected

## A challenge works once

Covers: ACCESS-3

- Given a pairing challenge created through the local socket
- When it is used once, then again, then a new one after its lifetime
- Then the first pairs the browser and the other two are rejected
- And the sixth failed exchange within a minute is rate-limited

## The local socket runs fixed commands only

Covers: ACCESS-4

- Given a request on the control socket naming an unknown command with shell text
- When it is handled
- Then it is refused and nothing runs

## Revocation is immediate

Covers: ACCESS-5

- Given two paired devices
- When one is revoked
- Then its next request is unauthorized and its page clears, while the other keeps working

## Only the pinned phone uses the phone listener

Covers: ACCESS-6

- Given a different device on the private network presenting a valid hub cookie to the phone listener
- When it requests the dashboard
- Then it is refused as forbidden
- And the pinned phone with an expired session is signed in again without pairing, with no extra device listed

## Identity outages fail closed after a short grace

Covers: ACCESS-7

- Given the private network's identity lookup times out
- When the pinned phone makes requests inside the grace and after it
- Then the first succeed on the last verified answer and the later ones are answered unavailable, not forbidden

## Forwarded requests are not local

Covers: ACCESS-8

- Given a request arriving through the serve route with headers claiming a loopback origin
- When local-only sign-in is attempted
- Then it is refused

## Install previews before changing anything

Covers: ACCESS-9

- Given the service is not installed
- When install runs without the apply flag
- Then the exact changes are listed and nothing on disk changes
- And when apply fails at the serve-route step, earlier artifacts are rolled back and a recovery phase is recorded

## Uninstall touches only matching artifacts

Covers: ACCESS-10

- Given a serve route that drifted from its recorded fingerprint
- When uninstall is applied
- Then it refuses to remove that route and keeps paired devices and history

## Helpers never print the secret

Covers: ACCESS-11

- Given the open-locally helper
- When it launches the browser
- Then the ticket travels only in the URL fragment and nothing secret is printed to the terminal

## Writes open last

Covers: ACCESS-12

- Given a hub starting while its history archive cannot be opened
- When a send arrives
- Then routes that write are not available and read routes report the reason

## Status hides identifiers

Covers: ACCESS-13

- Given a recovery-required install
- When status is read
- Then it reports the recovery-required category without device, session or path identifiers

## Orphaned locks are reclaimed, live ones are not

Covers: ACCESS-14

- Given a control socket left by a crashed hub, and separately a live hub already listening
- When a new hub starts in each case
- Then the orphan is reclaimed and the start succeeds, and the second start is refused without touching the live socket

## Same-machine sign-in

Covers: ACCESS-15, ACCESS-16

- Given a browser on the same machine connecting directly to loopback with matching host and origin
- When it opens the dashboard
- Then it is signed in as this machine without pairing
- And repeated sign-ins by the pinned phone never evict other devices' sessions

## Native enrollment for the local route

Covers: ACCESS-17, ACCESS-1

- Given the owner creates a one-use enrollment ticket at the computer
- When the phone app enrolls with a new access key and the owner confirms its fingerprint at the computer
- Then the device can use the local-network listener
- And a browser on the same network is refused there

## Discovery is not identity

Covers: ACCESS-18, INV-8

- Given another device on the network announces itself with the hub's name
- When the phone connects to it
- Then the certificate chain does not match the paired hub's authority and the phone refuses the route

## The local route survives the private network

Covers: ACCESS-19

- Given the private network is stopped and the computer's address changes after sleep
- When the phone returns to the app
- Then it reconnects over the local network
