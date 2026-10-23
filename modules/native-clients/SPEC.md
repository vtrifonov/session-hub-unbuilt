# Native desktop and phone clients

- **CLIENT-1** (MUST) (inferred) Let the desktop menu bar client read only through the owner-only local channel and change only its own settings and reveal a session; it never sends a prompt, answers a dialog, switches accounts or approves pairing.
- **CLIENT-2** (MUST) (inferred) Show in the menu bar icon a capped count of waiting sessions, a stale-quota mark, a dimmed glyph when the hub is down and a distinct mark when the hub's reply cannot be read, using the same waiting rule as push notifications.
- **CLIENT-3** (MUST) (inferred) Group sessions by multiplexer workspace in the multiplexer's order with waiting sessions first; clicking a row brings its surface forward, a row without a surface cannot be clicked, and a refused reveal shows a short failure.
- **CLIENT-4** (MUST) (inferred) Show per-account bars for both windows with reset countdowns, label stale readings stale rather than zero, and mark the advisor's recommendation.
- **CLIENT-5** (MUST) (inferred) Sign the phone client in only through the pinned private listener with system certificate trust, failing closed when the trust profile is missing.
- **CLIENT-6** (MUST) (inferred) Never retry a phone write that may have landed; hold the prompt, dialog or terminal control until the operator inspects and explicitly resumes.
- **CLIENT-7** (MUST) (inferred) On a warm return, show the last content, history, draft and scroll position at once with an updating status, allow no write until fresh readiness is confirmed, cancel obsolete reads on backgrounding, and clear retained sensitive content after a confirmed refusal.
- **CLIENT-8** (MUST) (inferred) Treat a temporary verification outage as its own error class that honors retry-after hints, shares one retry schedule across stream, poll and renewal, and never becomes a permanent stop.
- **CLIENT-9** (SHOULD) List the operator's open pull requests grouped by repository with verdict, checks, reviews, unresolved threads and linked live sessions, keeping the last good list with an error and time when a refresh fails.
- **CLIENT-10** (SHOULD) Offer review alerts, off by default, that fire only when a pull request's overall review decision changes to approved or changes-requested, with a silent baseline on first reading and on re-enabling.
- **CLIENT-11** (SHOULD) Poll pull requests at an adaptive pace and pause when the computer sleeps, locks or has been idle for a while.
- **CLIENT-12** (SHOULD) Cover the phone app's content in the app switcher and keep phone copies on the phone only.
- **CLIENT-13** (MAY) Show closed pull requests per repository in pages on the phone and offer opening the linked session from a pull request.

## Excluded

- Session notifications, account switching, pairing approval or self-update from the menu bar.
- A transcript cache on disk; a cold launch reloads.
- Direct typing into the phone's terminal grid; input goes through the composer and key bar.
