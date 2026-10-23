# Substitution: agent lifecycle hooks

## What the original used

The coding agent's own hook mechanism. A small hook command runs on session start, prompt submit and stop, and on question and permission events. It writes a structured observation carrying the conversation ID, the account and the launcher to a local, owner-only location the hub reads.

## What any replacement must provide

- An event emitted by the agent itself, not inferred by the hub, at least at session start and at each turn boundary.
- A conversation identifier that survives a rename and changes on a new conversation.
- The account the session is actually using, as the agent resolved it.
- A way to tie the event to the terminal surface it runs in, such as an environment value the multiplexer sets for that surface.

## Known alternatives

Any agent that offers lifecycle hooks, plugins or a structured event log.

## How to tell the replacement is right

Start a session, rename its tab and submit a prompt. The hub shows the same conversation and account before and after, and refuses to show an account for a session whose hook never fired.
