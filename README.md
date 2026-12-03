# session-hub

A private, phone-friendly control plane for coding-agent sessions running in a terminal multiplexer on one desktop computer. It shows which sessions are open right now, the real account each one uses and every account's usage limits. It keeps a clean view of each conversation, and offers a small set of narrowly guarded controls: send a prompt, answer a question, switch accounts, drive a terminal. It also pushes a notification when a session needs you. Sessions post the decisions they need to a question queue you answer from any device, heavy local jobs such as test suites take turns through a machine-wide limiter, and a short, owner-approved list of pull request chores runs without a click: review waves, check fixes, conflicts, clean-up after merge, and merges you marked.

It is for one developer who runs several agent sessions in parallel, often under more than one subscription account, and wants to keep them moving from a phone without risking a prompt sent twice, to the wrong session or by a stranger. Every control fails closed: when the hub cannot prove where an action will land or whether it already happened, it refuses and tells you why.

## Building it

This repository holds a spec, not code, in the [unbuilt](https://github.com/vtrifonov/unbuilt) format. Use that plugin's `/unbuilt:build` skill, or give your agent the plain prompt in its `prompts/build.md`, pointed at this directory. Extracted with unbuilt 0.1.0 at revision `717766dcd9bc`. Start with `BUILD.md`. Then read `SPEC.md` and `constraints.md`, and replace each point in `substitutions/` with what your environment offers.

Most requirements outside the session inventory and quota advisor were derived from the original's design records and marked `(inferred)`; read them as strong defaults rather than the author's word.

The sections below describe how the original implementation was put together, adapted from its own overview with every name replaced by a role word. They are a reading aid, not requirements: where they and a `SPEC.md` differ, the spec wins. The diagrams were written for this page and contain no code from the original.

## The parts and how they talk

```mermaid
flowchart TB
  subgraph Screens["Where you look"]
    Web["Web dashboard"]
    Ext["Browser extension<br/>on pull request pages"]
    Menu["Menu bar app"]
    Phone["Phone app"]
  end

  subgraph Hub["The hub (background service on the desktop computer)"]
    API["Web API"]
    Socket["Owner-only control socket"]
    Watcher["Session watcher"]
    Controls["Session controls<br/>send prompt, answer,<br/>switch account"]
    Questions["Owner questions"]
    Heavy["Heavy-job reader"]
    PRAuto["Pull request automation<br/>review waves, merge"]
    Notify["Notifications"]
  end

  subgraph Terminals["Terminal multiplexer"]
    Agent["Coding-agent sessions"]
  end

  Limiter[("Heavy-job limiter<br/>files on disk")]
  CodeHost[("Code host")]
  Push[("Push service")]

  Web -->|"HTTPS"| API
  Ext -->|"HTTP on loopback"| API
  Menu -->|"local socket"| Socket
  Phone -->|"HTTPS over the local network<br/>or the private network"| API

  Agent -->|"lifecycle hook writes<br/>observation files"| Watcher
  Watcher -->|"multiplexer API:<br/>read screen"| Terminals
  Controls -->|"multiplexer API:<br/>type text"| Terminals
  Agent -->|"question tool,<br/>local socket"| Socket
  Agent -->|"pre-command hook<br/>takes a slot"| Limiter
  Heavy -->|"read only"| Limiter

  Socket --> Questions
  Questions --> Controls
  PRAuto --> Controls
  PRAuto <-->|"code host's command-line tool"| CodeHost
  Questions --> Notify
  Watcher --> Notify
  Notify -->|"push"| Push --> Phone
```

- **Coding-agent sessions** run in multiplexer terminal tabs. A small hook in each session writes an observation file that the **session watcher** reads, so the hub knows which session is which and which account it really uses. Identity is never guessed from titles or process arguments.
- **Session controls** type into a session through the multiplexer's API, and only after reading its screen and transcript to check that it is safe; otherwise they refuse and say why.
- **The web dashboard, phone app and browser extension** talk to the hub's web API. **The menu bar app** and the sessions' question tool use a local socket that only the desktop user can open, with a fixed command set that never runs shell input.
- **Pull request automation** reads the code host through its command-line tool, and asks the session controls to send fix-up work to the session that wrote the pull request.
- **The heavy-job limiter** lives in files on disk and works without the hub; the hub only reads it.
- **Notifications** reach the phone through the platform's push service, with no question or transcript text in the payload.

## Owner questions

A session that needs a decision asks the hub instead of showing a dialog in its terminal. It keeps working on anything the answer does not block, and waits when it needs the answer to go on.

```mermaid
sequenceDiagram
  participant S as Agent session
  participant H as Hub
  participant Y as You (web, phone, menu bar)
  S->>H: post question, options, recommendation
  H-->>S: posted, carry on or wait
  H->>Y: question card and phone push
  Y->>H: pick an option or write an answer, add a note
  H->>S: answer delivered as a new prompt once the session is idle
  S->>H: acknowledge
```

Decisions that need the owner's direct confirmation (production writes, deleting data, messaging people, loosening security) never take this path; they stay terminal dialogs.

## Automatic review waves and auto-merge

Automatic sends keep a pull request moving through review; auto-merge merges it once the code host says it is ready. Automatic sends are switched per session; auto-merge per pull request, per stack, or for everything a session authored. Both switches are in the browser extension and the phone app, and each has a global off switch.

```mermaid
sequenceDiagram
  participant R as Reviewers and bots
  participant G as Code host
  participant H as Hub
  participant S as Agent session that wrote the pull request
  R->>G: review comments
  H->>G: check the pull request about every minute
  H->>S: review wave: "fix these review threads"
  S->>G: push fixes, reply to threads
  H->>G: auto-merge: squash-merge when clean, or arm the host's own auto-merge
  G-->>H: merged
  H->>S: clean up the branch
  H->>H: push notification to your phone
```

Auto-merge merges only the owner's own pull requests, merges stacks bottom-up, and backs off when anyone else pushes to the branch. A review by a person raises a card instead of a wave.

## Heavy jobs

```mermaid
flowchart LR
  Cmd["Agent runs a shell command"] --> Hook{"Heavy?"}
  Hook -->|no| Run["Runs unchanged"]
  Hook -->|yes| Slot{"Slot free<br/>and load OK?"}
  Slot -->|yes| Go["Takes a slot, runs,<br/>releases on exit"]
  Slot -->|"no, background"| Queue["Waits in arrival order,<br/>starts by itself"]
  Slot -->|"no, foreground"| Deny["Denied: rerun<br/>in the background"]
  Queue --> Go
```

## Running the original

- **Dashboard.** A loopback-only web server. A browser on the same computer pairs with a two-minute, one-use ticket created through the local socket; other browsers need the same ticket. Every data route needs an opaque, expiring session.
- **Persistent service.** A per-user background service, installed from a stable checkout through a read-only preview followed by an explicit apply, plus a private-network serve route for remote browsers.
- **Phone access.** A separate private HTTPS listener pinned to one phone on the private network, which signs that phone in without pairing and is the only route to the terminal view. The enrolled phone app can also reach the computer directly on the local network, with the private network as its fallback.
- **Local admin commands.** Pair, open, approve, list devices, revoke one device, revoke all, and enroll or revoke the phone key that signs remote approvals. All of them go through the owner-only socket.
- **Account switching.** A full stop and resume onto another account by default, with an opt-in live mode that changes only the serving credentials. Automatic failover is off by default, switches a fresh, corroborated quota wait once to the advisor's account, and never replays the failed prompt.
- **Quota-reset recovery.** It runs whether failover is on or off. When an account runs out, its verified open sessions are remembered, and a minute after the latest reset each gets one conditional resume message when idle with an empty composer and queue.
- **Upgrades.** Agent and multiplexer upgrades are judged per feature. An unknown agent build keeps monitoring and history, while guarded controls need proof of the current build; a missing multiplexer method disables only the controls that depend on it. A stored-contract test suite guards the outputs the hub reads, but passing it does not certify an unseen build.
- **Feasibility probes.** A fixed catalogue of bounded probes for diagnostics. They expose structural evidence only, never raw output, transcript paths, credentials or surface IDs.

## What the original also has, outside this spec

- **A work assistant** that watches the work tracker, pull requests, sessions and quota, and raises cards when they drift apart. It is left out of this spec.
- **Session compaction** (asking the agent to summarize and shrink a session's context) was built but never usable: no agent build was verified for it, so every request is refused. It is not specified here.
- **A relay through a public host** for networks that block direct local connections. It is left out because it conflicts with INV-8.

## How the original was built

Most features were built by agent sessions running a pipeline skill that takes a change from an idea to a merge-ready pull request with one approval checkpoint. These are the same sessions the hub watches, answers and shepherds.

```mermaid
flowchart LR
  A["Brainstorm<br/>design approved once"] --> B["Spec and plan<br/>checked by reviewer agents"]
  B --> C["Implement<br/>subagents, test-first"]
  C --> D["Code review<br/>and pre-push gates"]
  D --> E["Pull request<br/>fixed in waves until green"]
```

## Terms

The author asks you to tell them if you build it, and to never weaken the fail-closed guards.
