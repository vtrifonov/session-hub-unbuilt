# Constraints

- The hub MUST run as a single-user service on the same desktop computer as the multiplexer and the agent, under the user's own account, not as a system service.
- The general HTTP listener MUST bind to the loopback interface only; remote reach MUST go through the private network's own serve feature, the pinned phone's private listener, or the local-network listener that accepts enrolled native devices only.
- Agent hooks the hub installs (lifecycle observation, the question redirect, the heavy-job prefix) MUST fail open: a broken or slow hook leaves the agent's own behaviour unchanged, and each one is reversible through a preview-then-apply install.
- Every data route MUST require an opaque, expiring hub session; local administration MUST go through an owner-only local socket that accepts a fixed command set and never executes shell input.
- Every read of the multiplexer, the agent's transcripts or hook output MUST be bounded in size and time, and MUST expose only allowlisted fields.
- Secrets at rest, such as the prompt-history key and device secrets, MUST live in the operating system's secret store or in owner-only files, never in the repository.
- Tests and fixtures MUST be synthetic; they MUST contain no real prompt, transcript, credential or account data.
- Acceptance runs MUST use disposable sessions; existing work sessions MUST never be test targets.
- Changes to the user's agent configuration made for the hub SHOULD be recorded in one local setup document so they can be reapplied or rolled back.
- Install, merge, deploy and destructive cleanup SHOULD require an explicit apply step; a preview SHOULD be the default.
- The hub SHOULD keep working when the private network is down, as a loopback-only dashboard.
- The hub MAY run on any operating system that offers a per-user service manager, a secret store and the multiplexer's local API.
