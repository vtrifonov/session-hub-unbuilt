# Private access, pairing and persistent service

- **ACCESS-1** (MUST) (inferred) Bind the general HTTP listener to the loopback interface only and refuse any other bind address; the private network's serve route is the only supported general remote path, and the local-network listener of ACCESS-17 serves enrolled native devices only.
- **ACCESS-2** (MUST) (inferred) Require an opaque, expiring hub session on every data route, HTTP-only and strict same-site, with an idle limit and an absolute limit, plus an exact origin check and an anti-forgery token on every mutation.
- **ACCESS-3** (MUST) (inferred) Pair a browser only with a high-entropy, single-use challenge that lives for a couple of minutes and can be created only through the local control socket; rate-limit failed exchanges and cap pending records.
- **ACCESS-4** (MUST) (inferred) Accept local administration only on an owner-only local socket with a fixed command set (pair, open, approve, list devices, revoke one, revoke all), never executing shell input.
- **ACCESS-5** (MUST) (inferred) Invalidate a revoked device's sessions immediately, so its next request is unauthorized and the client clears what it was showing.
- **ACCESS-6** (MUST) (inferred) Accept on the separate private HTTPS listener only the pinned phone, whose source address, node identity and node key all match the private network's current map; refuse every other device even with a valid cookie, and sign the pinned phone in automatically.
- **ACCESS-7** (MUST) (inferred) When the phone's identity cannot be checked, keep the last verified answer only for a short grace timed on both monotonic and wall clocks, then answer unavailable; a definite negative answer revokes at once.
- **ACCESS-8** (MUST) (inferred) Never let forwarding headers make a proxied request count as a direct local one.
- **ACCESS-9** (MUST) (inferred) Make service install, upgrade and uninstall a read-only preview by default and change anything only on an explicit apply that records durable phases, resumes after interruption and rolls back only the artifacts it owns.
- **ACCESS-10** (MUST) (inferred) Uninstall only artifacts whose recorded fingerprints still match, keeping devices, history and observations.
- **ACCESS-11** (SHOULD) Offer a QR helper and an open-locally helper that carry the ticket in the URL fragment and never print the secret.
- **ACCESS-12** (SHOULD) Start in a fail-closed order: take the lock, prove ownership, open the archive, reconcile, and only then expose routes that write.
- **ACCESS-13** (SHOULD) Report service status in fixed categories only, never identifiers.
- **ACCESS-14** (SHOULD) Reclaim an orphaned control socket or lock left by a crash, but never one with a live listener.
- **ACCESS-15** (MAY) Sign in a browser on the same machine automatically on a direct loopback connection with matching host and origin and no proxy headers, accepting that any local process can do the same.
- **ACCESS-16** (MAY) Give the pinned phone its own small session cap so repeated sign-ins cannot push out other devices.
- **ACCESS-17** (MUST) (inferred) Serve the native phone app on a separate local-network HTTPS listener only to devices enrolled with a dedicated access key: a one-use ticket of a couple of minutes from the local control path, possession proof, a fingerprint the owner confirms at the computer, a durable enrollment record with its own revocation, and a key separate from the biometric approval key.
- **ACCESS-18** (MUST) (inferred) Never trust a discovered name or address as identity: the phone accepts the local route only after normal certificate validation, a chain that belongs to the paired hub's own certificate authority and the hub's stable identity, and keeps origin checks, anti-forgery tokens and terminal authorization on that route.
- **ACCESS-19** (SHOULD) Keep the hub running and the local-network route usable while the private network is stopped, through restarts, sleep, address changes and network changes.

## Excluded

- Public internet exposure, public tunnels, direct port forwarding and relays through a public host.
- Local-network access for browsers; only the enrolled native app uses that route.
- Changes to network-wide access policy; the pin is enforced by the hub.
- Changes to operating-system trust stores, and automatic deletion of conflicting files during install.
