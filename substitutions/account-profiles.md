# Substitution: account profiles

## What the original used

Several subscription accounts for the same coding agent, each in its own credential directory, launched through one alias per account. Projects, settings, tool-server definitions, commands, hooks, skills, plugins, agents and memory are shared between the profiles through links, so only the credentials differ. One default alias resolves to whichever organization it is signed in to and is deduplicated against the matching named profile.

## What any replacement must provide

- Isolated credentials per account, selectable at launch.
- Everything else shared, so a conversation resumed under another account sees the same project state, hooks and history.
- A way for the session hooks to report which account a session actually resolved to.

## Known alternatives

Separate operating-system users, per-account environment variables pointing at different config directories, or an agent feature for multiple sign-ins if one exists.

## How to tell the replacement is right

Start one session per account in the same project. Each reports its own account through the hooks, and all of them see the same project memory and hooks. Resuming a conversation under a different account continues the same conversation.
