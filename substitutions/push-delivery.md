# Substitution: push delivery

## What the original used

Two channels. The phone operating system's native push service, reached with a provider key, for the native app; and standard web push with signed, end-to-end encrypted messages for the installed home-screen web app. Native goes first and suppresses web push for the same device.

## What any replacement must provide

- Delivery to a locked phone with a lifetime of about an hour.
- A payload small enough to stay generic, plus a way for the app to fetch rich text over the private listener afterwards.
- Clear answers for a dead subscription versus a transient failure.
- For approvals: a hardware-backed signing key on the phone, unlocked with a biometric check.

## Known alternatives

A self-hosted push relay reachable only over the private network; a desktop-only build can use local operating-system notifications instead.

## How to tell the replacement is right

Lock the phone, make a session wait for an answer, and a generic banner arrives within seconds; tapping it opens that session. The push provider's logs, if any, show no question text.
