# Substitution: agent launcher

## What the original used

A small supervising launcher that starts the coding agent, stays its parent, and answers describe and execute requests from the hub over an owner-only local socket with an idempotency key. It is what lets the hub stop and resume a conversation under another account without owning the process tree itself. The agent's resume-by-conversation ability does the rest.

## What any replacement must provide

- A parent process the hub can ask to stop the agent, wait for its whole process group and start it again with another profile, the same conversation, directory and options.
- Exact process identity for the old and new agent, so completion can be proven.
- Idempotent requests, so a repeated request after a hub restart does not start a second agent.

## Known alternatives

A process supervisor with a control API; the multiplexer's own respawn feature, if it reports exact process identity.

## How to tell the replacement is right

Switch a session and inspect the process tree: exactly one agent runs for the conversation, under the new account, as a child of the launcher. Repeat the same request ID: nothing new starts.
