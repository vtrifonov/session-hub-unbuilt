# Session inventory and verified identity

- **SESS-1** (MUST) Enumerate every window, workspace and terminal surface of the multiplexer on each poll, not only the focused workspace.
- **SESS-2** (MUST) Bind a session to its conversation and account only through an explicit lifecycle hook emitted by the coding agent; never infer identity or account from a title, folder, process ID, process arguments or email.
- **SESS-3** (MUST) Keep surface, conversation, process incarnation, account, launcher and display name as separate identity fields, so that a rename never changes identity.
- **SESS-4** (MUST) Mark data stale on a partial or failed poll instead of declaring sessions closed, and keep the last trustworthy values visible.
- **SESS-5** (MUST) Show ambiguous or missing evidence as such, and disable every mutating control for that session.
- **SESS-6** (MUST) Before any control action, revalidate the destination and reject it when it is closed, stale, duplicated or replaced.
- **SESS-7** (MUST) Keep monitoring and history working on an unknown agent build, require proof of the current build for guarded controls, and disable only the controls that depend on a missing multiplexer method.
- **SESS-8** (SHOULD) Poll the multiplexer on a short fixed interval of a few seconds and merge lifecycle events as they arrive.
- **SESS-9** (SHOULD) Correlate a session that was already running when the hook was installed on its next submitted prompt or stop event.
- **SESS-10** (SHOULD) Keep a stored-contract regression suite for the agent and multiplexer outputs the inventory reads; passing it does not certify an unseen build.
- **SESS-11** (MAY) Show which sessions have subagents running, with each subagent's name, type and elapsed time.
- **SESS-12** (MUST) (inferred) Keep a session's binding when a nested agent process in the same surface emits its own hook events; a nested run never takes over the surface's identity.
- **SESS-13** (SHOULD) (inferred) Reuse a quiet session's last screen reading until an activity signal (a hook event, a write the hub or the terminal view made to that surface, a turn) says it may have changed, so dozens of idle sessions cost little; still catch a new permission prompt within a couple of polls, probe at bounded concurrency, and keep a kill switch that restores probing every session.
- **SESS-14** (SHOULD) (inferred) Count an idle session that still runs background shells or background agents as working.

## Excluded

- A browser of saved or closed sessions. Only currently open, correlated sessions appear.
