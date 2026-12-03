# Remote terminal

- **TERM-1** (MUST) (inferred) Serve terminal routes remotely only on the private HTTPS listener pinned to one phone; the general private-network route and other browsers never reach them.
- **TERM-2** (MUST) (inferred) Require for every write (keys, paste, scroll, rename, new shell) a single-use ticket bound to the device and the terminal, lasting seconds, consumed before delivery and invalid after a restart.
- **TERM-3** (MUST) (inferred) Serialize writes per terminal and recheck the exact workspace, surface and browser authorization immediately before each write, with no write retries.
- **TERM-4** (MUST) (inferred) Pause input after a lost receipt until the operator explicitly resumes, and discard queued keystrokes on terminal change, page hide, sign-out or uncertain delivery.
- **TERM-5** (MUST) (inferred) Scroll full-screen applications only through the multiplexer's native wheel method after checking mouse mode, never by pasting escape codes as text.
- **TERM-6** (MUST) (inferred) Offer no generic passthrough: no arbitrary paths, commands or environment, and reject unknown keys, oversized text and extra parameters.
- **TERM-7** (MUST) (inferred) Keep terminal output in memory only: never logged, cached or stored, and cleared together with the draft when the page is hidden.
- **TERM-8** (MUST) (inferred) Refuse manual input while an automated operation on that conversation is pending or running, keep reads and sizing available, and allow manual input without releasing the automation guard once that operation is stuck unresolved.
- **TERM-9** (MUST) (inferred) Make navigation links opaque, non-writing and stable across restarts while identity holds, and show a stale or ambiguous target as unavailable instead of redirecting it.
- **TERM-10** (SHOULD) Fit the real terminal grid to the phone through expiring size reports, on by default for small screens, restoring the desktop size a few seconds after reports stop.
- **TERM-11** (SHOULD) Keep a bounded local scrollback of a few hundred lines that the desktop's own scrolling does not move, with a Latest control and a notice when history is capped.
- **TERM-12** (SHOULD) Stream changed snapshots over a bounded relay with heartbeats and reconnects, falling back to polling, where reading never mints or invalidates a ticket.
- **TERM-13** (SHOULD) Show readable conversation history above the live screen only for an exactly verified transcript binding, never a guessed one.
- **TERM-14** (SHOULD) Offer a frozen copy snapshot whose text reaches the clipboard only on an explicit tap.
- **TERM-15** (MAY) Create a default shell in a chosen workspace with a single-use creation ticket of about a minute, rechecking the workspace and never retrying an uncertain creation.
- **TERM-16** (MAY) Rename the exact tab to a short single-line title without sending any shell text.
- **TERM-17** (MAY) Link between a session's detail and its terminal in both directions, without sending input or moving focus.
- **TERM-18** (SHOULD) (inferred) Report every write the terminal view makes to a surface as an activity signal, so the inventory re-reads that session instead of reusing its last reading.
- **TERM-19** (SHOULD) (inferred) When joining conversation history above live output, drop only rows the live screen repeats and keep unmatched history.

## Excluded

- File transfer, workspace creation or deletion, custom launch commands and arbitrary mouse clicks.
- Persisting output, drafts or tickets in the browser.
