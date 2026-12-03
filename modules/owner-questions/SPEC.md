# Owner questions

- **ASK-1** (MUST) (inferred) Let a hub-supervised session post a decision to the hub through a tool the agent calls, and keep working on what does not depend on it; the post carries the question, why it is asked, evidence with sources, two to four options with their effect, a recommendation, what is blocked and what continues.
- **ASK-2** (MUST) (inferred) Keep "ask me first" decisions (production writes, deleting data, messaging people, loosening security) out of the hub: refuse a post that does not declare it is none of these, or whose question or option starts with the ask-me-first marker, and let such questions reach the terminal dialog unchanged.
- **ASK-3** (MUST) (inferred) Turn the whole feature on and off with one switch that is read on every call, so a change applies to running sessions without a restart; off restores the terminal dialog for new questions while questions already posted stay answerable and deliverable.
- **ASK-4** (MUST) (inferred) Fail open to the terminal dialog: when the hub, its socket, the tool server or the pre-dialog hook is missing, slow or broken, the agent's own dialog appears, and a second dialog attempt shortly after a redirect always goes through.
- **ASK-5** (MUST) (inferred) Hold at most one undelivered question per session; a second post is refused with the open question's ID unless it explicitly replaces that question, and the check runs inside the same serialized write so two parallel posts give one winner.
- **ASK-6** (MUST) (inferred) Accept answers from the web card, the phone and the menu bar, and record on the question which transport received it, set by the receiving listener and never read from the request; show that source on the card and in the delivered text.
- **ASK-7** (MUST) (inferred) Give the agent no answer or dismiss verb: the tool server and the command line expose none, and the answer and dismiss commands refuse a message that carries session proof fields.
- **ASK-8** (MUST) (inferred) Deliver the answer into the asking session only through the guarded prompt path, only when that exact live session is idle with no dialog, permission prompt or delivery guard, and mark it delivered only on transcript proof or when the session reads it itself.
- **ASK-9** (MUST) (inferred) Never resend an answer whose delivery may have started; an unproven delivery becomes uncertain and is resent only by the owner's explicit Send again after the hub's history check.
- **ASK-10** (MUST) (inferred) Check immediately before each delivery attempt that the question, its answer revision and its delivery generation are unchanged, so a dismiss, a pull, a withdraw or a changed answer that lands meanwhile is never followed by a send of the old answer.
- **ASK-11** (MUST) (inferred) Keep an answer for an ended session on disk and deliver it if that conversation is resumed; never resume or start a session to deliver it.
- **ASK-12** (MUST) (inferred) Render every session-written field as inert text on every surface: no markup, no live links, sources shown as text.
- **ASK-13** (MUST) (inferred) Keep question text out of push payloads; a push names a session and a generic line, and rich text is fetched separately with a single-use token.
- **ASK-14** (MUST) (inferred) Refuse an answer, change or dismiss against a stale card revision, and reload the card while keeping the typed note.
- **ASK-15** (SHOULD) Offer a free-text answer as a final option alongside the session's options, separate from Ask back, which returns a follow-up question to the session.
- **ASK-16** (SHOULD) Let the owner change an answer until delivery starts, take it back, and dismiss an open or undelivered question after a confirmation.
- **ASK-17** (SHOULD) Move a delivered question out of the open queue at once, keeping its receipt, and record the agent's later acknowledgement separately; undelivered and uncertain answers stay open.
- **ASK-18** (SHOULD) Merge pushes for questions posted within a short window, hold them during the owner's quiet hours, and share the rate limiter used by waiting-session pushes.
- **ASK-19** (SHOULD) Group the list into sections such as stopped on you, holding up work, answered and session ended, with a done view of recent finished questions and an open-count badge on every surface.
- **ASK-20** (SHOULD) Cap the number of waiting questions and refuse new posts with a reason once the cap is reached.
- **ASK-21** (MAY) Show a recent transcript tail on the card on request, and draw an optional diagram the session supplies on the web page only.
- **ASK-22** (MAY) Add one line at session start, only while the feature is on, telling the agent to route decisions to the hub.

## Excluded

- Proof that the owner, rather than another local process on the same single-user computer, gave an answer.
- Question timeouts, threads, attachments and search.
- An answer that authorizes an "ask me first" action.
