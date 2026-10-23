# Conversation view and dialog answering

- **CONV-1** (MUST) (inferred) Read only a bounded newest window of the agent's transcript, say explicitly that older turns remain, and never present a parse failure as a quiet session.
- **CONV-2** (MUST) (inferred) Render only the active branch of the conversation, with tool calls collapsed by default and each group naming its call; subagent side conversations stay out of the main chain.
- **CONV-3** (MUST) (inferred) Redact every rendered string before it leaves the machine, covering credentials, tokens and pairing tickets, and strip escape sequences before redacting so a split secret is still caught.
- **CONV-4** (MUST) (inferred) Render all transcript content as inert text: no markup is interpreted and only safe link schemes are allowed.
- **CONV-5** (MUST) (inferred) Show a session stopped on a question or pending dialog as waiting, sort it first and count it, even when the hub cannot answer it.
- **CONV-6** (MUST) (inferred) Send no key to a dialog other than Escape, and only when no readable composer is on screen.
- **CONV-7** (MUST) (inferred) Pin the operator's answer to a keyed digest of the projected question, and refuse with dialog-changed when the question changed between view and tap.
- **CONV-8** (MUST) (inferred) Accept only option indexes from the device; compose the answer on the server from the unredacted transcript, and refuse any answer line that starts with a command-like prefix or holds control characters.
- **CONV-9** (MUST) (inferred) Offer answering only on agent builds whose dialog behaviour under Escape was recorded by hand; offer no control on any other build.
- **CONV-10** (MUST) (inferred) Show a subagent's pending permission prompt with its tool, agent and command, but never offer to answer it remotely.
- **CONV-11** (SHOULD) Keep an open conversation current while the session works or waits, diffing turns by record so the reader's scroll position and opened details survive, with a bounded number of retries on transient errors.
- **CONV-12** (SHOULD) Offer a new-activity jump, follow the bottom only when the reader is already there, and show a working indicator.
- **CONV-13** (SHOULD) Show running subagents as a count and named chips, treating the count as a floor and showing nothing, never zero, when it cannot be read.
- **CONV-14** (SHOULD) When an answer cannot be delivered, put the redacted text into the composer for a manual send instead of replaying it.
- **CONV-15** (SHOULD) Report only a fixed set of answer outcomes: sent, queued, left the queue, declined, declined but follow-up not delivered, delivery unknown.
- **CONV-16** (MAY) Render the agent's markdown into a safe subset of elements.

## Excluded

- Paging backward into older history beyond the newest window.
- Questions beyond a small bound of about four questions and a dozen options; larger dialogs get no control.
- A dialog screen parser on the safety path.
