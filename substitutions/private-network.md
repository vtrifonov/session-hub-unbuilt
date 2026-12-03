# Substitution: private network

## What the original used

A mesh private network with per-device node identities and keys. Its serve feature publishes the loopback hub on the network as the general remote route, and its local identity lookup maps a source address to a node identity and key, which the phone listener checks against the one pinned phone. On a shared local network, the native app finds the computer through the operating system's local service discovery and connects directly, with the private network as the fallback when away.

## What any replacement must provide

- Reach from the phone to the computer without any public exposure.
- For the local route: service discovery on the local network, and a server certificate the phone can tie to the paired hub rather than to a name or address.
- A way to prove, per request, which device sent it: a source address bound to a device identity the hub can look up locally.
- A way to revoke a lost device at the network level, since a pinned phone signs back in on its own.

## Known alternatives

Another mesh or point-to-point private network with a local identity query; mutual TLS with a per-device client certificate on a home network.

## How to tell the replacement is right

From the pinned phone, the dashboard and terminal open without pairing. From a second device on the same network with a copied cookie, the phone listener answers forbidden. With the identity lookup stopped, the phone keeps working for a few seconds, then gets unavailable.
