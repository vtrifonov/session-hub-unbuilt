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
- **CLIENT-14** (MUST) (inferred) Answer owner questions in the menu bar and the phone app under the same rules as the web card, sending every answer with the card's revision, showing session text verbatim, and pointing to the web page when a question carries a diagram.
- **CLIENT-15** (MUST) (inferred) Let the menu bar change only these switches besides its own settings: the owner questions mode, the heavy-job limiter (enabling after a confirmation) and the global automatic-send and auto-merge switches; it still never sends a prompt, switches accounts or approves pairing.
- **CLIENT-16** (MUST) (inferred) Let the phone app set the per-session automatic-send and auto-merge switches and the per-pull-request and whole-stack auto-merge marks, showing a refusal only on the screen that caused it and the server's own reason codes.
- **CLIENT-17** (MUST) (inferred) Choose the phone app's route automatically: prefer a verified local-network route found by local service discovery and fall back to the private network, keeping one paired hub and device identity across routes so a route change never needs pairing again or clears the selected session.
- **CLIENT-18** (SHOULD) Keep the phone's terminal reading close to the desktop's: same monospace text, colours, wrapping and cursor, smooth paging through long output, selection kept until dismissed, and a clear return to live output.
- **CLIENT-19** (SHOULD) Raise a desktop alert, under the existing alert switch, when an observed pull request turns ready to merge, one per pull request and taking priority over a review alert in the same change, with a silent baseline.
- **CLIENT-20** (SHOULD) Order pull requests by session and creation date, group stacked pull requests, and offer a terminal button on rows with a linked session.
- **CLIENT-21** (SHOULD) Keep the menu bar idle when nothing changes: publish its view only on a real change and run per-second timers only while its panel is open.
- **CLIENT-22** (MAY) Show tabs for owner questions and heavy jobs with count badges, polling each only while it is visible.

## Excluded

- Session notifications, account switching, pairing approval or self-update from the menu bar.
- A transcript cache on disk; a cold launch reloads.
- Direct typing into the phone's terminal grid; input goes through the composer and key bar.
