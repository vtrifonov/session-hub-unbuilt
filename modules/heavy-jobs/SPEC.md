# Heavy jobs

- **SLOTS-1** (MUST) (inferred) Run at most a configured number of heavy jobs at once across every agent session, account profile and subagent on the computer, using a file-based limiter that needs no hub.
- **SLOTS-2** (MUST) (inferred) Recognise heavy commands (full test suites, type checks, lint, builds, browser and simulator runs) in the agent's pre-command hook and prefix them with a single slot-acquire step; leave every other command unchanged.
- **SLOTS-3** (MUST) (inferred) Admit waiting jobs in arrival order, so none starves under sustained load.
- **SLOTS-4** (MUST) (inferred) Hold jobs back while the short-term machine load is above a limit, with a bounded escape that admits the head of the queue after a few minutes so load alone never blocks it forever.
- **SLOTS-5** (MUST) (inferred) Deny a foreground main-session heavy command that cannot start now and tell the agent to rerun it in the background, where it waits up to about half an hour; never tell a subagent to use the background, and give it a short foreground wait instead.
- **SLOTS-6** (MUST) (inferred) Fail open: an off switch, a missing limiter, an unreadable state or any limiter error runs the command without a slot; only a deliberate deny or the agreed give-up exit code ever blocks one.
- **SLOTS-7** (MUST) (inferred) Reclaim slots and queue entries whose process is gone, checking process start time as well as process ID.
- **SLOTS-8** (MUST) (inferred) Keep the hub a reader: it shows slot use, the queue and load, but never hands out or releases slots.
- **SLOTS-9** (MUST) (inferred) Keep process IDs, start times and full paths out of the hub's general API; show labels, project names and the linked session only.
- **SLOTS-10** (MUST) (inferred) Stop a running holder only after an explicit owner approval from the phone; never stop one automatically.
- **SLOTS-11** (SHOULD) Raise a card when a slot is held longer than a threshold of about half an hour, or when a background job gave up after a real wait.
- **SLOTS-12** (SHOULD) Show the limiter on the dashboard as a strip with slots in use, waiting jobs and load, and on each session row as holding or queued.
- **SLOTS-13** (SHOULD) Offer a menu bar tab with running, waiting and recently given-up jobs, revealing a job's session on click, and a switch that turns the limiter on after a confirmation and off at once.
- **SLOTS-14** (SHOULD) Tell a waiting job the current holders on its first wait and report progress about every minute.
- **SLOTS-15** (MAY) Let waiting jobs re-read the limit on every poll, so raising it admits them without a restart.

## Excluded

- Time or memory caps that kill jobs.
- The hub as a broker for slots.
- Stopping a holder from anywhere but an approved phone action.
