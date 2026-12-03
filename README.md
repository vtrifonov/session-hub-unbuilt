# session-hub

A private, phone-friendly control plane for coding-agent sessions running in a terminal multiplexer on one desktop computer. It shows which sessions are open right now, the real account each one uses and every account's usage limits. It keeps a clean view of each conversation, and offers a small set of narrowly guarded controls: send a prompt, answer a question, switch accounts, drive a terminal. It also pushes a notification when a session needs you. Sessions post the decisions they need to a question queue you answer from any device, heavy local jobs such as test suites take turns through a machine-wide limiter, and a short, owner-approved list of pull request chores runs without a click: review waves, check fixes, conflicts, clean-up after merge, and merges you marked.

It is for one developer who runs several agent sessions in parallel, often under more than one subscription account, and wants to keep them moving from a phone without risking a prompt sent twice, to the wrong session or by a stranger. Every control fails closed: when the hub cannot prove where an action will land or whether it already happened, it refuses and tells you why.

## Building it

This repository holds a spec, not code, in the [unbuilt](https://github.com/vtrifonov/unbuilt) format. Use that plugin's `/unbuilt:build` skill, or give your agent the plain prompt in its `prompts/build.md`, pointed at this directory. Extracted with unbuilt 0.1.0 at revision `717766dcd9bc`. Start with `BUILD.md`, and see `design/architecture.md` for diagrams of how the original fits together. Then read `SPEC.md` and `constraints.md`, and replace each point in `substitutions/` with what your environment offers.

Most requirements outside the session inventory and quota advisor were derived from the original's design records and marked `(inferred)`; read them as strong defaults rather than the author's word.

## Terms

The author asks you to tell them if you build it, and to never weaken the fail-closed guards.
