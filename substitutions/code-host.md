# Substitution: code host

## What the original used

A hosted code-review service, read through its own command-line tool with the desktop user's existing sign-in, for the pull request lists, and through its web page structure for the browser extension bar. Sibling pull requests are found by a work-tracker key in the title or branch name.

## What any replacement must provide

- A list of the operator's open pull requests with review decision, checks, unresolved threads and authorship.
- A way to tie a pull request to the agent session that authored it.
- For the extension: stable page anchors for review comments and checks, and typed numeric references for each.
- For automatic sends: reviews with their author and the head they were posted on, failed checks per head, and conflict state.
- For auto-merge: a merge read that reports whether the host would merge now, the head commit and its authors, a squash merge and a host-side auto-merge request that both take an expected head, and a way to withdraw that request.

## Known alternatives

Any code-review service with an API or command-line tool; a self-hosted review service.

## How to tell the replacement is right

A pull request the agent opened shows its session in the menu bar's pull request tab and in the extension bar, and a review comment sent from the bar reaches that session as a numeric reference, not as copied text.
