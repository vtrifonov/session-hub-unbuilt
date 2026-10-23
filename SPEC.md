# Session hub

## Product goal

One private, phone-friendly control plane for the coding-agent sessions running inside a terminal multiplexer on one desktop computer. The hub shows the sessions that are open right now, the real account each one uses, every account's usage limits, a clean view of each conversation, and a small set of narrowly guarded controls: send a prompt, answer a question, switch accounts, drive a terminal. The multiplexer and the coding agent stay the runtime and the source of truth; the hub observes them and acts through them, and never replaces either.

## Glossary

- **Session**: one coding-agent process running in one multiplexer terminal surface, correlated to one conversation and one account.
- **Surface**: a terminal pane or tab in the multiplexer, addressed by a stable ID.
- **Conversation**: the agent's own persistent transcript, which survives a process restart and an account switch.
- **Incarnation**: one process lifetime of a session; a restart in the same surface is a new incarnation.
- **Account**: one subscription the agent signs in to, with its own usage windows. A **profile** is the credential directory that selects it.
- **Usage window**: a limit with a used share and a reset time; each account has a short rolling window and a weekly window.
- **Observation**: a timestamped reading the hub received from a hook, the status line or the multiplexer. It is **fresh** inside its freshness threshold and **stale** after.
- **Guard**: a durable hold on a conversation that blocks further automated input until an ambiguous outcome is resolved.
- **Ticket**: a single-use, short-lived token that authorizes exactly one action.
- **Paired device**: a browser or app holding an opaque, expiring hub session issued after pairing.
- **Pinned phone**: the one phone device the private HTTPS listener accepts without browser pairing.

## Invariants

- **INV-1** (MUST) (inferred) Never infer session identity or account from a title, folder, process ID or email; only explicit observations emitted by the agent count.
- **INV-2** (MUST) (inferred) Hold at most one active hub-owned input intent per conversation.
- **INV-3** (MUST) (inferred) Persist that a prompt write has started before writing any prompt-bearing bytes to a surface.
- **INV-4** (MUST) (inferred) Never retry or replay a prompt once a write may have started, including after a restart; ambiguity is resolved only by later proof from the agent's own transcript or by an explicit, inspected human resolution.
- **INV-5** (MUST) (inferred) Never let two live processes write to the same conversation.
- **INV-6** (MUST) (inferred) Fail closed: a missing, stale, ambiguous or unsupported input disables the affected control and names the reason; it never falls back to a guess.
- **INV-7** (MUST) (inferred) Never switch accounts automatically on a generic error or on stale quota readings.
- **INV-8** (MUST) (inferred) Reach the hub remotely only over a private network; never over the public internet.
- **INV-9** (MUST) (inferred) Keep prompts, transcripts, credentials and tokens out of logs, process arguments, environment variables and push payloads.
- **INV-10** (MUST) (inferred) Never delete or modify the agent's own transcripts.

## Excluded

- Exposure on the public internet, or any tunnel that publishes the hub beyond the private network.
- Arbitrary remote procedure forwarding and direct filesystem access from the browser. Full shell input is allowed only through the separate terminal view, which does not inherit the guarded composer's restrictions.
- Automatic prompt replay after an ambiguous delivery or a restart.
- Automatic activation of paid extra usage or a paid faster mode.
- Cloud synchronization of transcripts, credentials or prompt history.
- Approving the agent's tool permission prompts by sending keystrokes. The only key the hub ever sends to a dialog is Escape; approval exists only as a separately signed reply from an enrolled phone key.
