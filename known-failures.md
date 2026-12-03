# Known failures

Entries for the session inventory and quota advisor were confirmed by the author, except the ones marked (later) under those headings. The rest, including every (later) entry, were collected from the source's design records, runbooks and commit history, and the author has not reviewed them one by one.

## Session inventory

- **Resume metadata as correlation.** The multiplexer exposes resume metadata for a surface, and it looked like a way to tie a surface to a conversation. It is not proof that the running process belongs to that conversation, so it was ruled out as an identity source.
- **Identity from titles, folders or process IDs.** Early correlation from tab titles, working folders and process arguments mislabeled sessions, and kept mislabeling them after renames and restarts. This is why an explicit, agent-emitted lifecycle hook became the only accepted identity source.
- **(later) Probing every session every poll.** With about thirty open sessions, re-reading every screen, capability list and process table every few seconds cost the hub, the multiplexer and the laptop's battery hours of processor time a day. Reusing a quiet session's reading until an activity signal arrives replaced it.

## Quota advisor

- **Readings past their reset.** A window whose reset time had already passed still carried its old percentage, so an account looked exhausted or full when it was neither. Such a window is now ineligible until a fresh reading arrives.
- **Model-scoped limits.** Per-model allowance windows were never read, so the advisor cannot claim a model's allowance permits use. Rather than guess, an account whose policy names specific models is treated as ineligible.
- **(later) Continuation keyed on the last turn.** Continuing only sessions whose latest turn was still the limit error missed a real limit stop followed by ordinary status replies. Treating the account's exhaustion as the event and remembering its live sessions replaced it.
- **(later) Old limit errors as waits.** An expired limit error, and a wait whose process had exited, kept sessions marked as waiting for quota.
- **(later) Polling usage to detect recovery.** Usage caches may refresh only while requests flow, so they cannot reliably show that a fully blocked account has recovered; the agent's own reset time is used instead.

## Account switching

- **Two owners.** A design where the launcher owned the switch and the hub granted it a lease behaved as two owners in practice; a design where the hub stopped and launched the agent itself produced the wrong process tree. One durable journal with the launcher as an executor replaced both.
- **A socket-based lock.** A controller lock built on unlinking and rebinding a socket let two controllers both believe they held it. A file-descriptor lock replaced it.
- **Requiring idle for Now.** Now first required the session to be idle; a stale working hint caused false refusals. Now checks the composer and queue instead.
- **Single-sample verification.** Verification sampled once and threw away the started process's identity, turning a normal late hook into a permanent unknown. It now keeps that identity and retries within the deadline; old unknown records cannot be repaired.
- **Gating a named destination on headroom.** Every ineligible destination was reported as exhausted, which refused exactly the operator who needed to switch. A named destination now overrides quota gates.
- **Live routing by default.** Routing every session through a local inference proxy broke the agent's native remote-control feature; removing the proxy's token did not help, because the custom endpoint itself disables it. Native full-profile switching became the default and live routing an opt-in.
- **Reading the hook's own screen.** The slash-command hook's transient screen was misread as unsupported. The hook now returns first and the hub waits about half a second before its preflight.

## Conversation view

- **Fixture-only parsing.** The first view showed every live session as unsupported: the parser accepted only the test fixture's schema and read the oldest window instead of the newest.
- **Driving dialogs with keys.** Answering by arrow keys and Enter after matching the screen to the transcript was abandoned: a permission prompt can pose as a question, and multi-question dialogs need long blind key sequences. Server-composed answers and Escape-only declines replaced it.
- **Composing answers on the phone.** That would have sent redacted placeholders as if the operator had typed them.
- **Subagents by file time.** Detecting running subagents by modification time alone over-reported finished ones.
- **Matching the chosen option by sentence.** Matching the agent's restating sentence marked the wrong option; the structured result is read instead.
- **No refresh during a wait.** A question fires no stop hook, so an open pane never re-read while the session waited; rebuilding the newest turn also closed details the reader had opened.

## Prompt delivery

- **One read after the write.** Reading the transcript once after a write treated not-yet-written as unprovable: for about a day every delivery came back unknown and stranded a guard. A short series of re-reads fixed it.
- **Pre-write timeouts as unknown.** A multiplexer read timing out before the paste stranded a guard that blocked every later send. Pre-write failures now abort the reservation.
- **An envelope around pasted prompts.** A new agent build wrapped pasted prompts, so exact matching failed and every send resolved unknown. Only that exact envelope is now unwrapped.
- **The agent's suggested prompt.** The agent's own suggested next prompt looks like a typed draft, so sends are refused as editor conflicts. A screen discriminator was not built, because the needed screen state was never captured; the rule is never to parse an unobserved screen.
- **Non-interactive secret-store calls.** Two documented non-interactive options still blocked on the authorization dialog when unattended; only an older call fails fast.
- **A latched readiness flag.** Reconciler readiness was set once at startup and read ready for hours while passes failed.

## Remote terminal

- **Pasting wheel codes.** Scrolling full-screen applications by pasting wheel escape codes arrived as text under bracketed paste. The native wheel method with a zero-movement probe replaced it.
- **Identity lookup under the service manager.** Without forcing command-line mode, the lookup opened the network client's interface instead of answering, and the pinned phone was denied.
- **Unadvertised methods.** The multiplexer did not advertise a scroll method it implements, hence a negotiation probe.
- **Revoking only the browser device.** A lost pinned phone signs back in on its own; the device must be disabled on the private network.

## Private access

- **Outage answered as forbidden.** A verification outage mid-request answered forbidden instead of unavailable.
- **Leftover lock after a crash.** A stale lock or socket blocked the next start; the recovery removes only those two files, never auth state.
- **Reinstall dropped an edit.** Regenerating the service definition silently dropped an operator's environment edit, including the approval kill switch.
- **Private network on the phone all day.** Keeping the private network running on the phone drained its battery, which is why the local-network route exists.
- **Networks that isolate clients.** On some shared networks, local discovery finds the computer but every direct connection to it is dropped. The local route cannot work there; a relay through a public host was considered and left out of this spec.

## Notifications

- **Lost tap targets.** The phone sometimes launched the installed app at its start page without running the click handler, which led to the worker-side record plus the hub's short-lived pending target.
- **Short lifetimes.** Pushes with a short lifetime were dropped for phones that had just locked.
- **A stale service worker** survived restarts and behaved like older code; its version is now traced.
- **Duplicate banners** came from web push records left under an older device identity.
- **Lost phone recovery.** Disabling network access does not stop pushes, and removing only native records exposes the richer web banner; every record and key must be removed.

## Native clients

- **Transient as fatal.** The phone app treated a temporary verification outage as a refusal and stopped its live loop after a few failures.
- **Cold returns.** Backgrounding wiped the terminal frame, history and draft, and a hung read could survive a background trip.
- **Signing mismatch.** Desktop notification setup failed because the signing identity did not match the app identity, and looked like a user denial.
- **Stale launch requirement.** After an upgrade, the desktop kept the previous executable's launch requirement until the login service was reloaded.
- **A busy menu bar.** The menu bar app republished an unchanged view every few seconds and ran per-second timers with its panel closed, using a noticeable share of the processor all day.

## Review extension

- **Silent held sends.** A blocked conversation turned every extension send into a held send that retried about every two seconds and would have expired silently; this led to the guard warning, release and send history.
- **One-click sends behind a queued one** were refused as editor conflicts, which led to holding timing refusals and sending them in order.
- **A green check is not mergeable.** The code host's passing-checks mark showed on pull requests that were unapproved, behind, conflicting or had open threads, which led to the strict mergeable rule.
- **A fixed hold between waves.** Holding the next automatic wave for a fixed hour either sent into a session still working or waited long after it finished; holding on evidence of progress replaced it.
- **Host-signed merges as foreign commits.** Merge commits the code host creates from its own web page were first read as commits by someone else and blocked auto-merge.
- **Clicks for every bot review.** Over one month the owner made hundreds of manual address, fix-check, conflict and clean-up clicks, most of them for bot reviews and minutes after they landed, which is why those events became automatic sends.

## Owner questions

- **Delivered answers stuck in the queue.** Delivered answers stayed open until the agent acknowledged them, so cards piled up; delivery now moves them to done and the acknowledgement is recorded separately.
- **A custom answer button nobody found.** A separate free-text button below the options was missed; it became the last row of the option list.
- **A missing history record proves nothing.** An answer whose delivery record was gone was first treated as never sent, but records can be deleted or pruned, so it is now uncertain and resent only by the owner.

## Heavy jobs

- **Foreground waits in the agent's turn.** A long wait inside a foreground command stalls the agent's turn; a foreground command that cannot start is now denied and rerun in the background.
- **Subagents in the background.** Subagents cannot run background commands reliably, so they get a short foreground wait and a retry-once rule instead.
