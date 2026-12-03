# Substitution: agent lifecycle hooks

## What the original used

The coding agent's own hook mechanism. A small hook command runs on session start, prompt submit and stop, and on question and permission events. It writes a structured observation carrying the conversation ID, the account and the launcher to a local, owner-only location the hub reads. The same mechanism adds a line of context at session start, redirects the agent's own question dialog to the hub, and rewrites shell commands before they run to put a heavy-job slot step in front of them. A small tool server the agent loads gives sessions the tools to post, read, acknowledge and withdraw owner questions.

## What any replacement must provide

- An event emitted by the agent itself, not inferred by the hub, at least at session start and at each turn boundary.
- A conversation identifier that survives a rename and changes on a new conversation.
- The account the session is actually using, as the agent resolved it.
- A way to tie the event to the terminal surface it runs in, such as an environment value the multiplexer sets for that surface.
- For owner questions: a way to add tools the agent can call, and a hook before the agent's question dialog that can either let it through or refuse it with a reason the agent reads.
- For heavy jobs: a hook before each shell command that can rewrite the command or refuse it with a reason, and that tells a subagent apart from the main session.

## Known alternatives

Any agent that offers lifecycle hooks, plugins or a structured event log.

## How to tell the replacement is right

Start a session, rename its tab and submit a prompt. The hub shows the same conversation and account before and after, and refuses to show an account for a session whose hook never fired. With owner questions on, the session's question dialog is redirected to the hub; with the hook file broken, the dialog appears as before. A full test suite started in a session shows up in the heavy-job strip.
